# Plan: move the nvme-lab boot scenarios into dracut's TEST-73-NVMF

State 2026-12-13. Written for doing the work on another machine. Everything referenced is upstream or on
igaw/nvme-lab `main` (a28d5f4).

## Where things stand

| what | state |
|---|---|
| dracut-ng #2893 TEST-73-NVMF | merged 2026-12-10: QEMU server VM (nvmet over `-netdev dgram`, dnsmasq), client boots `root=LABEL=nvmfroot` with `rd.nvmf.discover=` + `ip=dhcp`; 2 cases |
| dracut-ng #2931 (devkontrol) | open: `nbft.pl` (after `TEST-70-ISCSI/ibft.pl`, `-acpitable`), NBFT static + DHCP cases, TEST-73 on openSUSE too; green on arch/debian/fedora/opensuse/ubuntu |
| dracut-ng #2825 (ours) | open, 2fc0faa3: pre-OS model (owner `pre-os`, shutdown disconnect, networkd MAC match, NM default, `rd.nvmf.nm=0`) |
| Daniel's comment on #2931 (12-13) | our tests go in after #2931 is merged, so we don't duplicate work |

Each CI container ships its own nvme-cli version. That decides which scenarios can run where:

| container | nvme-cli (repology 12-13) | pre-OS model | NM / networkd |
|---|---|---|---|
| arch:latest | 3.3 | yes | both |
| opensuse:latest (Tumbleweed) | 3.2 | no (3.0–3.2 host NQN bug for NBFT) | NM, network-legacy |
| fedora:latest | 2.16 | no | NM |
| debian:latest | 2.13 | no | both |
| ubuntu:rolling | 2.16 | no | both |

No distro ships a NetworkManager with !2597 yet (first tag 1.59.2-dev). In CI the pre-OS NM default therefore
always falls back to renaming. "NM reads the NBFT with libnvme 3" stays a lab-only test (`--nm nm-libnvme3`).

## How the checks work in TEST-73

The lab root's `/init` (nvme-lab `boot/mkroot.sh`) prints a report, and `[expect]` in the scenario TOML compares it.
TEST-73's `client-init.sh` writes one `nvmf-OK dev fstype opts` line to the marker disk (1 MiB, not on NVMe).

Step 1 is to make `client-init.sh` write the same report as mkroot.sh as `key value` lines after the `nvmf-OK` line:
- `ctrl NAME TRANSPORT SUBSYSNQN state= trsvcid= ctrl_loss_tmo= hostnqn= host_iface=` (from /sys/class/nvme)
- `iface-name nbftN LINK` (`ip -o link show dev nbftN`)
- `registry NAME owner=` (/run/nvme/registry)
- `pre-os-conf FILE LINE` (/run/nvme/pre-os.conf.d)
- `initqueue-timeout yes` if the journal or console has "starting timeout scripts". A boot that only gets through the
  timeout fallback must not count as a pass (that was the lab's `initqueue_timeout = false` lesson).

`client_test` then gets optional expectations, e.g. `expect_line "registry .* owner=pre-os"` and
`expect_no_line "iface-name nbft0 nbft0"`. That's small bash helpers, no TOML.

Gates in `client_run`, like `run-qemu --supports -acpitable` in #2931:
- pre-OS: `nvme connect-all --help 2>&1 | grep -q pre-os`, the same probe the module uses
- nvme-cli 3 config: `connect-all --help | grep -q "INI configuration"`
- NBFT host NQN checks only if the nvme-cli version is not 3.0–3.2
- Print `CLIENT TEST: ... [SKIPPED]` like #2931 does

## Phases

### Phase 0: prerequisites
1. Wait for #2931 to merge (Daniel's call). Rebase onto it, reuse `nbft.pl` and the `acpitable_file` argument of
   `client_test`.
2. `nbft.pl` gaps found while mapping the scenarios: discovery descriptor (nbft-discovery), several SSNS with
   `nonboot`/`unavailable` flags (nbft-nonboot, nbft-unavailable, nbft-missing), a second HFI/port (multipath).
   VLAN already exists. Either send these to devkontrol for #2931 or add them as the first commit of our PR.
   The lab's generator `nvmelab/nbft.py` (`nbft_table`, SSNS flags `extra,nonboot`) is the reference for the bits.
3. libnvme 1.x crashes on an SSNS secondary-HFI list with a zero entry. #2931 already repeats the primary HFI; keep
   doing that (fixed in libnvme 3, b16f345d).

### Phase 1: legacy model, independent of #2825 (one PR after #2931)
Server changes in `server-init.sh`: a second port (4421) for multipath, a second subsystem `nqn.2009-06.dracut:extra`
(non-boot), optional VLAN 10 on the server NIC (`ip link add link enx525400123456 name vlan10 type vlan id 10`, own
/24 + dnsmasq range).

| lab scenario | TEST-73 case | gate |
|---|---|---|
| cmdline, cmdline-two | `rd.nvmf.discover=` with one and two subsystems | — |
| multipath-cmdline | both ports on the command line, check 2 ctrls | — |
| vlan | `rd.nvmf.discover=` + `vlan=` | network supports vlan |
| nbft (static/DHCP) | #2931's cases, plus the report checks | acpitable |
| nbft-multipath | NBFT with 2 SSNS for the root, 2 ctrls live | acpitable |
| nbft-nonboot | extra subsystem `nonboot`, root boots, extra connected | acpitable |
| nbft-unavailable, nbft-missing | extra SSNS unavailable / not on the server, root still boots without the timeout | acpitable |
| nbft-discovery | discovery descriptor, root via the DC | acpitable + nvme-cli ≥ 2.10 |
| nbft-vlan | NBFT HFI with vlan=10 | acpitable |
| nbft-hostnqn | container host NQN differs from the NBFT's, ctrl uses the NBFT's | not 3.0–3.2 |
| nbft-nm-reader | `rd.nvmf.nm` with nvme-cli 2 + NM ≥ 1.54, no rename | NM in container, nvme-cli 2 |
| static-hostonly, static-host-section | `-i nvme-fabrics.conf /etc/nvme/...` in the initrd, no cmdline | INI configuration probe |
| network-legacy, network-legacy-mac, nm | run the network cases with `USE_NETWORK` | see CI |

CI: give `network-nvmf` a `network:` matrix like `network-iscsi` (network-manager, systemd-networkd,
network-legacy where the container has dhcp-client). Ask the maintainers about the runtime first: TEST-73 has a 10 min
timeout; measure what each added boot costs.

### Phase 2: pre-OS model (after #2825 is merged)
Runs only where the pre-OS probe matches (arch today, Tumbleweed once it has 3.3).

| lab scenario | TEST-73 check |
|---|---|
| pre-os-cmdline | `registry * owner=pre-os`, `pre-os-conf` lines present |
| pre-os-ctrl-loss-tmo, pre-os-nbft-ctrl-loss-tmo | `ctrl_loss_tmo=-1` on the root ctrls |
| pre-os-nbft (networkd) | no `iface-name nbft0 nbft0`, `host_iface=` is the MAC-matched name |
| pre-os-nbft-vlan | VLAN interface `nbft0.10`, base keeps its name |
| pre-os-nbft-network-legacy (+vlan) | `iface-name nbft0 nbft0` (renamed) |
| pre-os-nbft-nm-off | NM + `rd.nvmf.nm=0`: renamed |
| pre-os-nbft-nm | NM without !2597: renamed (fallback). Flip the expectation once a distro has NM ≥ 1.59.2 |
| pre-os-multipath | both paths owned by pre-os |
| (new) shutdown disconnect | a test-only shutdown hook (`-i` into `/usr/lib/dracut/hooks/shutdown/99-...`) writes `nvmf-shutdown <ctrls left>` to the marker disk with `dd oflag=direct` after `nvmf-shutdown.sh` ran; expect none left |

### Phase 3: stays in nvme-lab (say so in the PR text)
- hand-over to nvme-discoverd in a full Debian root (handover-*), shutdown-* guest scenarios: these need a real OS
  with systemd units and nvme-discoverd
- NVMe/FC via fcloop (handover-fc): needs the fcloop module in the CI kernel, not checked
- faults at runtime (multipath-path-refused, nbft-root-refused, nbft-multipath-port-removed/-inaccessible): need
  nvmf-failover during the boot. Inaccessible ANA could be set statically in server-init.sh later
- the nvme-cli version matrix including master/PR builds, and NM built from a branch (`--nm`)
- nbft-disabled (`rd.nvmf.nonbft`): only boots through the initqueue timeout, too slow for CI

## Order of work
1. After #2931 merges: commit "test(NVMF): report the NVMe-oF state of the client root" (client-init.sh report +
   expect helpers, no new cases). The existing cases gain checks.
2. nbft.pl extensions (unless they went into #2931).
3. Phase 1 cases in small commits grouped by server feature (multipath, extra subsystem, VLAN, static config), each
   checked locally with `make -C test/TEST-73-NVMF` in the CI containers (`test/test-container.sh`).
4. CI network matrix (separate commit, maintainers decide).
5. Phase 2 cases as a follow-up PR once #2825 is merged.

Local runs: `./test/test-container.sh TEST-73-NVMF 73` needs podman/docker with /dev/kvm. On the nvme lab host:
docker + kvm are there (lab `ci` host). The workstation's podman is broken (newuidmap caps).

## Style (dracut)
Conventional commits `test(NVMF): ...`, short messages that carry the why, no Link: trailers, no Claude trailer.
Keep `client-init.sh` busybox-clean (shellcheck + shfmt from the repo config; `busybox sh -n`).
