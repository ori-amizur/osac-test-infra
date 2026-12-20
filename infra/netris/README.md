# Netris Backend

Ansible automation to deploy OCP SNO on a [Netris Spectrum-X simulated lab](https://github.com/danmanor/netris-lab) and exercise the deployment scenarios advertised by the backend.

Unless a section says otherwise, backend-only Make targets in this guide run
from `infra/netris/`. Repository orchestration targets such as `make e2e`,
`make setup-suite`, and `make run-tests` run from the `osac-test-infra` root.

> **Using this backend from `osac-test-infra`:** run a complete suite from the
> repository root with `make e2e INFRA=netris DEPLOY_SUITE=<suite>`. `DEPLOY_SUITE` chooses
> the deployment scenario and OSAC profile; `TEST_SUITE` chooses the test
> target independently. Netris-specific overlays live in the OSAC checkout at
> `osac-installer/values/<profile>/netris.yaml`. See the root README's [deployment scenario
> and test selection overview](../../README.md#deployment-and-test-selection)
> for the generic orchestration contract. The [Netris scenario table below](#netris-deployment-scenarios-test-targets-and-profiles)
> lists this backend's profiles, targets, and defaults. The `make deploy*`
> commands in this backend guide are provisioning building blocks; they do not
> run the OSAC pytest suite.

For the complete per-target Make inputs, environment variables, `EXTRA_VARS`,
and Ansible variable mapping, see the [Netris target and option reference](targets.md).

## Architecture

The [netris-lab](https://github.com/danmanor/netris-lab) deploys a full simulated Spectrum-X GPU cluster network on a single bare-metal host using KVM/libvirt:

- **Netris controller** on K3s — manages all network devices via REST/gRPC API
- **~13 switch VMs** (Cumulus Linux) — leaf/spine fabric for North-South connectivity
- **4 softgate VMs** — provide NAT/L4LB and BGP peering for internet access
- **4 server VMs** (hgx-00 to hgx-03) — simulated GPU servers, managed by Netris

This repo takes the first server (hgx-00), resizes it for OCP, configures Netris networking (VPC, VNet, Subnet), and installs OpenShift SNO on it using the Assisted Installer. CaaS and MaaS use the remaining three servers as BMaaS-managed worker VMs. BMaaS provides the BareMetalHosts; the OSAC cluster order provisions and assigns only the requested worker count.

```
Bare-metal host
└── netris-lab (~15 VMs)
    ├── Netris controller (K3s)
    ├── Switches (leaf/spine fabric)
    ├── Softgates (NAT → internet)
    ├── hgx-00 (resized: 20 vCPU, 64G RAM)
    │   ├── VPC/VNet/Subnet configured via Netris API
    │   ├── OCP SNO installed via Assisted Installer
    │   └── OSAC deployed on top
    └── hgx-01..03 (BMaaS worker VMs)
        ├── Registered as BareMetalHosts and sized by the CaaS/MaaS setup
        └── Selected by BareMetalInstanceType when the OSAC cluster order runs
```

Internet access for OCP image pulls flows through: hgx-00 → NS VNet → softgate SNAT → host iptables masquerade → internet.

## Prerequisites

- **Bare-metal host** running a RHEL-family distribution (RHEL, Rocky Linux, CentOS Stream, or Fedora) with KVM support
- **System packages** — `dnf install -y git make python3-pip ansible-core && /usr/bin/python3 -m pip install --ignore-installed ansible`. `make setup-infra` then installs the rest of the BM bootstrap (`sshpass`, `tmux`, `policycoreutils-python-utils`), EPEL from the Fedora URL (required on RHEL), and the Python dependencies into the Ansible interpreter's environment.
- **Resources**: ~32+ CPU cores, 128+ GB RAM (lab VMs + OCP SNO VM)
- **Storage**: ~400GB+ for OCP disk images, K3s, and containers. If the root partition is smaller, use a secondary data disk and enable automatic provisioning with `disk_setup_enabled=true` in `EXTRA_VARS`. Run `make disk-setup` standalone or pass the variable during setup: `make setup-infra EXTRA_VARS="disk_setup_enabled=true"`
- **Netris license key** — place at `infra/netris/license.key`
- **OSAC/AAP license** — place at `infra/netris/license.zip`
- **OpenShift pull secret** — place at `/root/pull-secret` (or set `OSAC_PULL_SECRET_PATH` to a path accessible to deployment and tests; download from [console.redhat.com](https://console.redhat.com/openshift/downloads))
- **Config file** — place `infra/netris/config` (INI format, gitignored) with your lab name, AWS credentials, and Quay username/password. The Quay account must have pull access to `quay.io/osac-project/cluster-flavors` for the snapshot flavor download to work. AWS credentials can be obtained from the [CI vault](https://vault.ci.openshift.org/ui/vault/secrets/kv/kv/selfservice%2Fosac%2Fpacket-osac). See Quick Start below. `lab_name` is the first DNS label of `ocp_base_domain`: use a hostname-compatible label of at most 63 characters (ASCII letters, digits and hyphens, a letter or digit at each end; no underscores, for example `qa-lab-1`). The IAM user needs `route53:ChangeResourceRecordSets`, `route53:ListHostedZones`, and `route53:GetChange` permissions on the hosted zone.

All system packages, tools, and SSH keys are installed automatically by `make setup-infra`. A pre-flight check validates all required files, KVM support, and minimum memory before deploying.

## Resource footprint

CPU, memory and storage per deployment scenario, measured on a real lab, with the inventory script
to re-measure it on another one: [`docs/netris-lab-resource-footprint.md`](../../docs/netris-lab-resource-footprint.md).

Short version: `vmaas` with the storage endpoint configures **87 vCPU / 275 GiB** across 16 domains
and needs roughly 305 GiB of host disk (it leaves the three HGX worker slots idle), while `full` with
storage wants **~96 vCPU / 320 GiB** over the `caas` workers, roughly 400 GiB of host disk, and a
larger `ocp_lvm_disk_gb`; the "32+ cores, 128+ GB RAM" above only covers the smallest scenario. The
operators differ per scenario too — MCE and Metal3 add ~2 vCPU / ~8 GiB of requests inside the same
64 GiB SNO that KubeVirt already fills — and a live lab **cannot** be flipped from one scenario to
another (the fulfillment service refuses to enable CaaS/BMaaS once VirtualNetworks exist), so size
for the scenario before the first install.

## Quick Start

This section describes the standalone Netris backend workflow: it deploys the
lab and OSAC, but does not run the OSAC mono-repo test suites. To provision and
run tests in one pipeline, use `make e2e INFRA=netris DEPLOY_SUITE=<suite>` from the
`osac-test-infra` repository root. The backend targets below are useful when
you want deployment and CaaS provisioning as separate steps.

```bash
git clone --recurse-submodules https://github.com/osac-project/osac-test-infra.git
cd osac-test-infra/infra/netris

# Place prerequisites
cp /path/to/license.key ./license.key
cp /path/to/license.zip ./license.zip
cp /path/to/pull-secret /root/pull-secret

# Create config (unique lab name, AWS credentials, and Quay credentials)
# lab_name becomes a subdomain under the shared hosted zone (e.g., jsmith.ecoeng-osac-ci.devcluster.openshift.com)
cat > config << EOF
[default]
lab_name = <unique-lab-name>
aws_access_key_id = <your-key>
aws_secret_access_key = <your-secret>
aws_region = us-east-1
netris_password = <your-netris-password>
quay_username = <your-quay-username>
quay_password = <your-quay-password>
EOF

# Install prerequisites and cache images (shared, run once)
make setup-infra

# Provision the lab, restore OCP from the SNO snapshot, and install OSAC
# from the selected profile (this does not run pytest)
make deploy DEPLOY_SUITE=caas

# Optional: prepare and create a CaaS cluster directly
make setup-caas    # CaaS setup: prepare BMaaS worker VMs and register the CaaS prerequisites
make deploy-caas   # CaaS: create cluster
```

### Command order

For an end-to-end test run, start in the repository root. `IMG` holds the
branch-built images and the `osac_branch` that the run installs (see
[VMaaS with the Netris Fabric Manager](#vmaas-with-the-netris-fabric-manager)):

```bash
IMG='osac_branch=<branch> fulfillment_service_image=<reg>/fulfillment-service:<tag> osac_operator_image=<reg>/osac-operator:<tag> osac_aap_image=<reg>/osac-aap:<tag>'
```

Then run:

```bash
make e2e INFRA=netris DEPLOY_SUITE=full TEST_SUITE=stretched EXTRA_VARS="$IMG"
```

The root target runs these steps in order:

1. `setup-infra` — install backend prerequisites and cache the OCP SNO image.
2. `deploy-infra` — provision the Netris lab.
3. `deploy-ocp` — configure OCP networking and restore the SNO cluster.
4. `deploy-osac` — install OSAC using the profile derived from `DEPLOY_SUITE`.
5. `prepare-suite` — run `setup-<DEPLOY_SUITE>` for the selected deployment
   (plus `setup-storage` when the VAST appliance is running).
6. `run-tests` — validate the test environment and run `test-<TEST_SUITE>`.

The lab storage endpoint is **not** part of that pipeline; for it, run
`deploy-storage` and `verify-storage` between steps 4 and 5. The
[storage cycle](README.md#full-cycle-with-the-storage-endpoint) lists the full
order and what each step depends on.

To run those steps individually, use the same selectors and options on each
root command: `make setup-infra`, `make deploy-infra`, `make deploy-ocp`,
`make deploy-osac`, `make setup-suite`, then `make run-tests`, each with
`INFRA=netris DEPLOY_SUITE=...` and, when needed, `TEST_SUITE=...`.
Alternatively, the backend-only `make deploy` target runs steps 2–4 from
`infra/netris/`; it does not run `setup-suite` or pytest.

After deployment, the kubeconfig is at `/root/.kube/config` by default; set
`KUBECONFIG` to use another path throughout the backend. The default
`DEPLOY_SUITE=caas` deploys the CaaS OSAC profile. Then `make setup-caas` and
`make deploy-caas` prepare and create a CaaS cluster. This backend-only flow
does not run pytest; use the root `make e2e` command for the complete pipeline.

## Make Targets

### Deploy

| Target | Description | Time |
|--------|-------------|------|
| `make deploy` | Provision the lab, restore OCP from the SNO snapshot, and install OSAC from the selected profile | ~2-3 hrs |
| `make setup-infra` | Install prerequisites, cache images and the OCP SNO snapshot, build tools | ~10 min |
| `make deploy-infra` | Deploy netris-lab (K3s, topology, VMs, connectivity) | ~12 min |
| `make deploy-ocp` | Configure Netris networking and restore OCP SNO from the OCP-only snapshot | ~15 min |
| `make deploy-osac` | Prepare profile values and install OSAC with Helm | ~30-60 min |

### CaaS (run after deploy)

The `caas` and `maas` suites use BMaaS-backed workers and the persistent
cluster roles.

| Target | Description | Time |
|--------|-------------|------|
| `make setup-caas` | Prepare BMaaS worker VMs, register worker types, DiskImage, Netris ExternalIPPool, and catalog | ~30 min |
| `make deploy-caas` | Create the CaaS catalog cluster with one `ci-worker` BareMetalInstanceType | ~60 min |
| `make setup-maas` | Configure all three BMaaS worker VMs as 10 vCPU / 20GiB `g5` hosts; deploy-maas requests two | ~30 min |
| `make deploy-maas` | Create the MaaS catalog cluster with two `g5` BareMetalInstanceTypes and template defaults | ~60 min |
| `make deploy-suite DEPLOY_SUITE=caas` or `DEPLOY_SUITE=maas` | Run setup, shared pytest tenant fixtures, tenant Netris networking, and persistent cluster deployment | setup + deploy |
| `make deploy-suite DEPLOY_SUITE=bmaas` | Run BMaaS setup, shared pytest tenant fixtures, and create one persistent BMI in each tenant | setup + provisioning |
| `make e2e INFRA=netris DEPLOY_SUITE=caas TEST_SUITE=caas_networking` (or `maas`) from the repo root | Run setup and then the OSAC pytest suite when it exists; the suite fixtures will create tenants | varies |

CaaS and MaaS setup do not add a router to worker management DHCP leases.
A full `redeploy-fresh` recreates the management VM and its DHCP file; a partial
redeployment that retains the VM may retain an older injected router line.
The tenant VNet DHCP should supply the worker default gateway. Cluster API and
ingress use the Netris external-access flow configured in AAP; the shared
ExternalIPPool is used for tenant egress. The guest network task restores
`routingViaHost: false` only if an older cluster has it set to true, then waits
for the Network operator. Fresh clusters keep their default setting. The OCP
data uplink is discovered from the live Netris topology; `eth10` remains the
VMaaS EVPN underlay when enabled.

### Netris deployment scenarios, test targets, and profiles

The following commands are run from the `osac-test-infra` repository root.
`make e2e` performs provisioning, deployment, test prerequisite setup, and tests. A
`make test-*` target skips provisioning and runs tests against an already
prepared cluster.

`DEPLOY_SUITE` names the deployment scenario. It drives the Netris setup path,
Ansible behavior, and derived OSAC profile. `TEST_SUITE` selects the OSAC test
path and defaults to `DEPLOY_SUITE`. Netris networking tests live under
`tests/e2e/networking/` in the OSAC mono-repo.

| Deployment `DEPLOY_SUITE` | Derived OSAC profile and Netris overlay in the OSAC checkout | Target run by `make prepare-suite` | Default `TEST_SUITE` / test target |
|---|---|---|---|
| `caas` | `caas-ci` (no Netris overlay) | `setup-caas` | `caas` / `test-caas` |
| `maas` | `caas-ci` (no Netris overlay) | `setup-maas` | `maas` / `test-maas` |
| `vmaas` | `vmaas-ci` + `osac-installer/values/vmaas-ci/netris.yaml` | `setup-vmaas` | `vmaas` / `test-vmaas` |
| `bmaas` | `bmaas-ci` + `osac-installer/values/bmaas-ci/netris.yaml` | `setup-bmaas` | `bmaas` / `test-bmaas` |
| `full` | `full-ci` + `osac-installer/values/full-ci/netris.yaml` | `setup-full` | `full` / `test-full` |

The test-suite targets are:

| `TEST_SUITE` | Make target | OSAC test path |
|---|---|---|
| `caas` | `test-caas` | `tests/e2e/caas/` |
| `maas` | `test-maas` | Dedicated OSAC path, when it exists |
| `vmaas` | `test-vmaas` | `tests/e2e/networking/vmaas/test_vmaas_networking.py`, then its billing files |
| `bmaas` | `test-bmaas` | `tests/e2e/networking/bmaas/` |
| `bmaas-sanity` | `test-bmaas-sanity` | `tests/e2e/bmaas/sanity/` |
| `full` | `test-full` | `tests/e2e/` minus `networking/vmaas`, `networking/bmaas`, and `networking/caas`, serial |
| `stretched` | `test-stretched` | `tests/e2e/networking/stretched/` |

The PR E2E commands use the same split:

| PR command | Deployment `DEPLOY_SUITE` | `TEST_SUITE` | OSAC profile | Check |
|---|---|---|---|---|
| `/test vmaas-netris` | `vmaas` | `vmaas` | `vmaas-ci` | `E2E / VMaaS Netris Full Install` |
| `/test bmaas-netris` | `bmaas` | `bmaas` | `bmaas-ci` | `E2E / BMaaS Netris Full Install` |
| `/test bmaas-sanity-netris` | `bmaas` | `bmaas-sanity` | `bmaas-ci` | `E2E / BMaaS Sanity Netris Full Install` |
| `/test caas-netris` | `caas` | `caas_networking` | `caas-ci` | `E2E / CaaS Netris Full Install` (manual-only) |
| `/test netris-vast` | `vmaas` | `vmaas` | `vmaas-ci` | `E2E / Netris VAST Full Install` |

`netris-vast` and `caas-netris` are manual-only in the policy (checkbox or `/test <suite>`); no pull request runs them
automatically. `netris-vast` also runs twice a day from `e2e-vmaas-netris-vast-caller.yml` (06:12 and 18:12 UTC).

`bmaas-sanity-netris` is manual-only in the policy (checkbox or `/test bmaas-sanity-netris`) and never blocks a pull request; it also runs nightly at 03:12 UTC from `e2e-bmaas-sanity-netris-full-install-caller.yml`.

This table describes the root orchestration targets. Later backend-only target
examples in this guide assume the working directory is `infra/netris/`; from
the repository root, use orchestration targets such as `make e2e`,
`make prepare-suite`, and `make run-tests` with `INFRA=netris`.

`TEST_SUITE` may differ from the deployment `DEPLOY_SUITE`. For example,
`DEPLOY_SUITE=full TEST_SUITE=stretched` deploys the full-ci profile and runs only the
shared-subnet test at `tests/e2e/networking/stretched/`. Do not set
`OSAC_PROFILE`; the backend derives it from `DEPLOY_SUITE`.

The variables select different parts of the run:

- `INFRA=netris` selects this backend.
- `DEPLOY_SUITE=...` selects the deployment scenario and therefore backend setup,
  Ansible behavior, and OSAC profile. The profile is derived from the suite
  (`vmaas` → `vmaas-ci`, `bmaas` → `bmaas-ci`, `full` → `full-ci`).
- `TEST_SUITE=...` selects the test target independently. It defaults to
  `DEPLOY_SUITE`; use `TEST_SUITE=stretched` with `DEPLOY_SUITE=full` to run only the
  shared-subnet VMaaS↔BMaaS test against a full-ci deployment, or
  `TEST_SUITE=bmaas-sanity` with `DEPLOY_SUITE=bmaas` to run only the BMaaS
  sanity suite.
- `EXTRA_VARS=...` passes Ansible variables, such as the image overrides and
  `osac_branch` below. Common overrides are shown below; the [target reference](targets.md)
  lists all supported variables and which targets consume them.

The commands below run from the repository root of a checkout of this branch on the lab host. `IMG` holds the branch-built images (the same value in all three commands); the guard in `check_images.yml` requires them for `vmaas` and `full`, and the PR branch needs its own images for `bmaas` too.

```bash
IMG='osac_branch=<branch> fulfillment_service_image=<reg>/fulfillment-service:<tag> osac_operator_image=<reg>/osac-operator:<tag> osac_aap_image=<reg>/osac-aap:<tag>'
make e2e INFRA=netris DEPLOY_SUITE=vmaas EXTRA_VARS="$IMG"                      # VMaaS networking
make e2e INFRA=netris DEPLOY_SUITE=bmaas EXTRA_VARS="$IMG"                      # BMaaS networking
make e2e INFRA=netris DEPLOY_SUITE=full TEST_SUITE=stretched EXTRA_VARS="$IMG"  # stretched VM/BM
```

Add `osac_repo=https://github.com/<fork>/osac.git` to `IMG` when the branch lives on a fork. `DEPLOY_SUITE=bmaas` runs the slow cross-tenant class unless `TEST='not TestCrossTenantBmaasNetworking'` is added, as CI does. Never pass `TEST=` (a `-k` filter) to `DEPLOY_SUITE=vmaas`: `tests/e2e/networking/vmaas/` is one ordered module. `SUITE=` and `OSAC_DEPLOY_MODE=` stop `make` with an error; see [`targets.md`](targets.md) for the old-to-new names, the full mapping and every variable.

Use Make variables for backend selectors and paths; use `EXTRA_VARS` for
Ansible role settings. For example, `KUBECONFIG=/path/to/kubeconfig` maps to
the Ansible task environment, while `OSAC_PULL_SECRET_PATH=/path/to/pull-secret`
sets the same path for deployment and `.env.infra`. In CI, a step's `env:` is
only how the shell receives a value; the backend explicitly maps it to Make,
Ansible, or test runtime as needed. The comprehensive [target reference](targets.md)
documents those mappings and precedence.

To run only tests after the cluster and OSAC are ready, use the target mapped
from `TEST_SUITE`. For example, `make test-vmaas` selects Netris VMaaS
networking tests. In the pipeline, use:

```bash
make run-tests INFRA=netris DEPLOY_SUITE=vmaas
```

This loads the environment saved by `deploy-osac` and invokes `test-vmaas`.
For stretched tests against a full-ci deployment, use
`make run-tests INFRA=netris DEPLOY_SUITE=full TEST_SUITE=stretched`.

The Netris VMaaS and full paths use the single-node OCP 4.22 OVNKubernetes cluster with the `None` platform type. For `DEPLOY_SUITE=vmaas` or `DEPLOY_SUITE=full`, `deploy-infra` reuses h00's Netris-managed leaf-1 link (`eth10` ↔ `swp1s0`) for the `/30` underlay and enables underlay on that link; leaf-0's `eth9` link remains the `br-ex` data path. h00's Linux interface names are resolved from the MAC addresses correlated across Netris, the leaf interface, and the libvirt tunnel, so the guest NIC enumeration may change without changing which path carries data or underlay. It sets h00's server ASN and keeps its Netris server role at `generic`; the server ASN and the underlay-enabled link are unchanged, so the role is the only rendered Terraform difference and the fabric-side BGP inputs stay the same. `deploy-ocp` validates the OpenShift inputs and writes an ignored, site-specific `infra/netris/.evpn-values.yaml`; the fresh `deploy-osac` path passes those values to `osac-installer` `install-infra`, which configures OVN route advertisements, NMState, the unmanaged VTEP, node uplink addresses, and OCP-side FRR. The separate Netris deployment configures the fabric side; this flow does not install or rely on the Netris host agent. No standalone VLAN-backed BGP object is created for the routed `/30`. `vmaas-ci` enables VMaaS only; `full-ci` enables every service, so VM and bare-metal instances can attach to one subnet. BMaaS continues to use the Netris server-port names and its separate per-BMH MAC mapping for `eth9`/`eth10`; assigning h00's `eth10` to the underlay does not change h01–h03 provisioning NIC selection. `setup-bmaas` publishes the configured BMI guest interface name as `OSAC_BMI_NETWORK_INTERFACE`; BMaaS and stretched networking tests consume that value instead of embedding a server-port name in the test code.

The lab pins the Netris controller at 4.16.0 (chart `2.8.1`). Netris documents the explicit unmanaged-VTEP contract — Role `Generic` plus at least one underlay-enabled switch link, with the server AS Number defining the BGP session toward the device — starting with 4.21.0 ([Unmanaged EVPN VTEP](https://www.netris.io/docs/en/latest/unmanaged-evpn-vtep.html)). The 4.16.x inventory documentation instead calls `Generic` the agentless generic-node role and documents automatic EVPN/BGP configuration for `EVPN-VTEP` servers that run the Netris EVPN-on-Host agent; this lab installs no host agent under either role, so `generic` is the correct server role, and `evpn_vtep` applies only when Netris manages the host VTEP. This change leaves the server AS Number (`ocp_underlay_ocp_asn`) and the underlay-enabled `eth10` link in place, so the rendered Terraform differs only in the role and the fabric-side BGP inputs are unchanged. A live 4.16.x controller was not available while preparing this change, so verify the `ocp-evpn-underlay` E-BGP session after apply; the pre-OCP E-BGP wait already excludes that session from its required set.

These optional EVPN BGP modes require an `osac-infra` chart revision that
accepts the matching `evpn.bgp` keys (`activeActive`, `activeBackup`,
`bfdProfile`) and uplink keys (`unnumbered`, `role`). The chart validates its
values against `values.schema.json`, so an older `osac` checkout rejects the
generated `.evpn-values.yaml` during `install-infra`. Merge or pin an installer
revision with that support (for example through `osac_branch`) before enabling
any of these settings.

BFD for the OCP-to-Netris BGP session is opt-in. Enable BFD on the matching
Netris E-BGP peer first, then set `ocp_evpn_bfd_profile` to a profile name when
running `deploy-ocp`; for example,
`EXTRA_VARS='ocp_evpn_bfd_profile=bfd-fastest'`. The generated
`.evpn-values.yaml` passes the profile name and timer values to the installer.
The default timers are 300 ms receive/transmit with a detect multiplier of 3;
override them only when the Netris switch supports the selected intervals.

Unnumbered BGP is also opt-in. Set `ocp_evpn_bgp_unnumbered=true` when running
`deploy-ocp` to generate an uplink with `unnumbered: true`; the generated
`.evpn-values.yaml` then omits `address` and `peerAddress`, and the installer
configures FRR to peer by the local interface name. The matching fabric port
must already support unnumbered BGP and provide the required link-local
underlay. Leave this setting false for the existing numbered `/30` contract.
For unnumbered neighbors the IPv4 unicast policy comes from the frr-k8s
generated `<peer>-in`/`<peer>-out` route-maps for the interface, which are the
only ones FRR keeps attached in `address-family ipv4 unicast`. frr-k8s still
generates its `<peer>-allowed-ipv6`/`<peer>-inpl-dual` deny prefix-lists;
leave them in place. They filter IPv6 unicast routes only, so neither the RFC
5549 IPv4 routes nor their IPv6 link-local next hops are affected by them.

Active/active EVPN is opt-in. Set `ocp_evpn_bgp_active_active=true` when
running `deploy-ocp`; it is mutually exclusive with active-backup and the role
rejects enabling both. The generated values set `activeActive: true`, so the
installer renders `bgp bestpath as-path multipath-relax` and
`maximum-paths 16` for IPv4 unicast. The setting enables the multipath policy
only: the fabric must present multiple equal-cost underlay paths, for example
more than one EVPN leaf peer. The default lab topology keeps a single underlay
uplink, so with that topology the policy is rendered but no second path is
installed.

Active/backup EVPN uplinks are opt-in and mutually exclusive with
`ocp_evpn_bgp_active_active`. Set `ocp_evpn_bgp_active_backup=true` and point
the backup link at a second underlay-enabled port on a different leaf:
`ocp_evpn_backup_server_port` (`eth12`), `ocp_evpn_backup_leaf_port` (`swp1s2`),
`ocp_evpn_backup_leaf_index` (`0`) and `ocp_evpn_backup_p2p_cidr`
(`192.0.3.0/30`, leaf `.1`, OCP `.2`). The generated
`.evpn-values.yaml` sets `activeBackup: true` and tags the primary uplink
`active` and the backup uplink `backup`, so the installer renders
`local-preference 200` on the active peer and `local-preference 100` plus a
triple AS-path prepend on the backup peer. frr-k8s attaches its own per-neighbor
`<peer>-in`/`<peer>-out` maps in `address-family ipv4 unicast` and applies them
after the chart's raw block, so the installer merges a `permit 1` entry into
those generated maps: the inbound entry matches the reserved VTEP loopbacks
(`EVPN-REMOTE-VTEPS`) and sets local preference 200/100, and the backup
outbound entry prepends the node ASN. The L2VPN EVPN address family uses
dedicated `EVPN-ACTIVE-IN`/`EVPN-ACTIVE-OUT` and
`EVPN-BACKUP-IN`/`EVPN-BACKUP-OUT` route-maps. Unnumbered BGP applies to both
uplinks when it is enabled, and frr-k8s's generated IPv6 deny prefix-lists stay
in place: they only filter IPv6 unicast routes, so IPv4 routes and their IPv6
link-local next hops are unaffected. When the mode is enabled, `deploy-infra`
wires the selected backup endpoint with underlay enabled. If a server link
already occupies that leaf port, it moves to the first free server-facing
port below the fabric uplink ranges. With the defaults this moves h02's
leaf-0 link to `swp2s0`; larger server counts and backup-port overrides use
the actual port occupancy. The topology rejects taking h00's existing leaf
endpoints, invalid fabric endpoints, and configurations with no spare port
for a displaced link. The role resolves the backup guest Linux interface
name from the Netris port's MAC, just like
the data and primary underlay interfaces, so the generated values do not
depend on guest NIC enumeration. It also rejects a resolved backup port whose
Netris link lands on a leaf other than `ocp_evpn_backup_leaf_index`.

Netris/CUDN EVPN settings are overlays inside the existing OSAC service profile
directories: `osac-installer/values/vmaas-ci/netris.yaml`,
`osac-installer/values/bmaas-ci/netris.yaml`, and
`osac-installer/values/full-ci/netris.yaml`. The backend layers the selected
overlay after the base profile and generates `netris-runtime.yaml` with lab
controller, site, VPC, and credential values. The stretched test suite runs
against the `full-ci` deployment and overlay.

`full-ci` enables all four OSAC services (CaaS, VMaaS, BMaaS, and MaaS).
`setup-full` runs `setup-caas`, `setup-bmaas`, and `setup-vmaas`. `TEST_SUITE=full`
runs `tests/e2e/` serially. It ignores `tests/e2e/networking/vmaas` (one ordered
module) and `tests/e2e/networking/bmaas` (its `PROTOCOL_ICMP` rules are rejected
with cudn_evpn), and `tests/e2e/networking/caas` (the dedicated CaaS Netris
suite), includes the shared-subnet stretched test, and deselects the cases
listed in `FULL_TEST_FILTER` of the root Makefile, among them the ExternalIP
tests that need a separately provisioned return path.

### VMaaS with the Netris Fabric Manager

`vmaas-ci` runs `tests/e2e/networking/vmaas/test_vmaas_networking.py` (selected by module, not by markers; the target uses `-x` because the tests depend on each other: the run stops at the first failure, and the gather steps still run), then the billing files in a second pytest run. The VMaaS and stretched tests do not use `virtctl`: they reach guests through a helper Pod (`osac-e2e-ssh-helper`, created per VM namespace) and `kubectl exec`. The pytest host needs `kubectl` or `oc`, `ssh` and `ssh-keygen`. The helper image defaults to the digest-pinned OSAC execution-environment image (`ghcr.io/osac-project/osac-aap`), which the cluster already pulls for AAP jobs. The lab exports nothing; set `OSAC_E2E_SSH_HELPER_IMAGE` to the deployed tag or a mirror (an image with an ssh client and a passwd entry for uid 65534) only when ghcr.io is unreachable. The pytest identity must be allowed to create Pods running as uid 65534 in the VM namespaces.

VMaaS EVPN runs the OSAC Netris Fabric Manager (`osac.templates.netris`) and the `cudn_evpn` Kubernetes Manager from the networking contract of the OSAC installer chart (`global.networking`, `aap.instanceGroups.networkFulfillment`). The installer chart renders both registrations (`osac-network-fabric-manager-netris`, `osac-network-k8s-manager-cudn-evpn`, immutable) and creates the default NetworkClass; nothing is applied by hand. `prep-osac` writes these values to `values/<profile>/netris-runtime.yaml` (mode 0600) and leaves the committed profile alone. `values/<profile>/netris.yaml` selects the managers:

| Value | Source |
|-------|--------|
| `global.networking.provisioningEnabled` | `networking_provisioning_enabled` in inventory/EXTRA_VARS (default: `true`) |
| `fabricManager: netris` | `netris-runtime.yaml`, generated after the optional profile overlay for all deployment suites |
| `global.networking.k8sManager` | `netris.yaml`: `cudn_evpn` for vmaas and full, `""` for bmaas; caas-ci's profile value otherwise (prep-osac asserts vmaas, full and bmaas) |
| `global.networking.networkClass.defaults` | `virtualNetworkIPv4CIDR` and `subnetIPv4CIDR` from `netris_tenant_network_cidr` / `netris_tenant_subnet_cidr` (`192.168.101.0/24`, the CaaS tenant default network) |
| `global.networking.excludedIpv4Cidrs` | computed: all of `10.0.0.0/8` (the Netris private allocation; tenant networks must not use 10.x, the E2E suites use 172.16-172.31 except 172.27 and 172.30), the bare-metal resolver `/32` (`dns_server`, handed to bare metal by the Netris default DHCP option set), OCP SNAT/DNAT `/32`, node subnet, `192.168.16.0/20`, BMC network, provisioning SNAT range, then from `.evpn-values.yaml` the VTEP CIDR, the Netris loopbacks (`acceptPrefixes`) and the node uplink networks, plus `netris_extra_excluded_cidrs` |
| `aap.instanceGroups.networkFulfillment.config` | `NETRIS_CONTROLLER_URL` (HTTP NodePort), `NETRIS_USERNAME`, `NETRIS_VALIDATE_CERTS: "false"`, `NETRIS_SITE_ID`, `NETRIS_TENANT_ID: "1"`, `NETRIS_TENANT_NAME`, `NETRIS_MGMT_VPC_ID`, `NETRIS_MGMT_VPC_NAME`, `NETRIS_BM_PROVISIONING_VNET`, `NETRIS_RESOURCE_CLASS_MAP` (the FabricDomain needs it). There is no DNS key: OSAC has no per-resource DNS |
| `aap.instanceGroups.clusterFulfillment.config` | CaaS profiles only: `NETWORK_CLASS: netris` and `NETWORK_STEPS_COLLECTION: netris.steps` (the controller URL, TLS and CA are bridged from `networkFulfillment.config` by the chart). Other keys: `NETRIS_USERNAME`, `NETRIS_SITE_ID`, `NETRIS_TENANT_ID`, `NETRIS_TENANT_NAME`, `NETRIS_MGMT_VPC_ID`, `NETRIS_MGMT_VPC_NAME`, `NETRIS_RESOURCE_CLASS_MAP` |
| `aap.instanceGroups.networkFulfillment.secret.NETRIS_PASSWORD` | `netris-runtime.yaml`, passed to `install-osac` through `INSTANCE_VALUES_EXTRA` |
| `aap.instanceGroups.clusterFulfillment.secret.NETRIS_PASSWORD` | only when the profile enables CaaS: `netris-runtime.yaml`, with the AWS and SSH secrets |
| `aap.configAsCode.projectGitUri` / `projectGitBranch` | `osac_repo` / `osac_branch` unless `aap_project_git_uri` / `aap_project_git_branch` are set |

`osac_aap_image` sets both `aap.bootstrap.image` and `aap.configAsCode.eeImage` (with `eeImagePull: missing` for a `localhost/` image). The bootstrap job runs `osac.config_as_code.configure` from `aap.bootstrap.image`, so a `main` image registers main's job templates. A job whose playbook sits next to `osac-aap/collections` (`osac-aap/playbook_osac_*.yml`) loads the collections from the project checkout, but a job whose playbook sits inside a collection (`osac-publish-templates`) loads them from the execution environment, so a `main` execution environment publishes templates with main's code. `osac_repo` must point at a repository AAP can clone (for example `EXTRA_VARS="osac_repo=https://github.com/<user>/osac.git osac_branch=<branch>"`).

The lab needs an osac (#2051) commit that has the DNS removal (no `CUDN_EVPN_DNS_RESOLVERS` or Netris DNS SNAT requirement in the NetworkClass step) and the `security_group_icmp` capability (the Netris registration declares `eastWestEthernet,security_group_icmp`, which `setup-vmaas` asserts); use that commit for `osac_branch` and build the operator, fulfillment-service and AAP images from it. `prep-osac` also patches the cloned aap chart to accept the lab's plain-HTTP Netris controller URL (task "Allow HTTP Netris controller URL in the isolated lab", which fails when the chart text changes). `KUBECONFIG` may be non-default: `restore-ocp` also writes `/root/.kube/config`, which many roles read.

Images from the PR branch are required. The profile's operator, fulfillment-service and AAP bootstrap images are ghcr `:latest`/`:main`. For an install of `DEPLOY_SUITE=vmaas` or `full`, `deploy-setup` and `deploy-infra` fail early on a lab host (`_check-osac-images`; it is skipped under GitHub Actions, where the images are built after `deploy-ocp`) and `prep-osac` checks again, unless `fulfillment_service_image`, `osac_operator_image` and `osac_aap_image` are set to a tagged image (a tag, not a `@sha256` digest) other than `:latest` or `:main`. Konflux builds them for each PR commit as `quay.io/redhat-user-workloads/osac-tenant/{osac-operator,fulfillment-service,osac-aap}:on-pr-<full commit sha>` (expire after 5 days); take the sha from `git rev-parse origin/<branch>`. The hub pull secret (`pull_secret_path`) must be able to pull from `quay.io/redhat-user-workloads`; this repository does not configure that registry anywhere, so verify it before the run.

`setup-vmaas` checks the registrations (`immutable`, `ansible_role == osac.templates.netris`, `network_types` containing `evpn`) and waits through the private API until the default NetworkClass is `NETWORK_CLASS_STATE_READY` with `fabric_manager=netris` and `k8s_manager=cudn_evpn`.

DNS: OSAC has no per-resource DNS. VMs on the primary UDN use the cluster DNS that OVN-K DHCP hands out. Bare metal gets an installation-level resolver (`dns_server`, default `8.8.8.8`) from the Netris default DHCP option set. `configure-netris` (run by `deploy-ocp` for every deployment suite) writes it through `/api/v2/dhcp-option-set` and fails when the default option set is missing. This is the lab's copy of the provider install step; it is not OSAC code. Bare metal without internet access needs no DNS reachability.

Prerequisites outside this repository:

- D-1/D-2: the Netris controller reachable from AAP at the HTTP NodePort URL.
- The helper Pod image (`OSAC_E2E_SSH_HELPER_IMAGE`) pullable by the cluster (see above).
- NAT and ExternalIP tests (`test_09` to `test_13`, and the ExternalIP pool fixture check) use the routed `198.51.100.24/29` pool (`connectivity_mode: isolated`) and run without `ocp_vmaas_external_ip_*`. The billing files use the same routed pool. No test of the current osac tree uses the `172.27.0.0/16` pool: only older checkouts with `external_ip/` and `references/` directories (outside the job) do, and for those, set `ocp_vmaas_external_ip_tests_enabled` and `ocp_vmaas_external_ip_return_path_acknowledged` to true (then `setup-vmaas` exports `OSAC_NETRIS_VM_EXTERNAL_PATH_ENABLED=true` into `.env.infra`) and provide the `172.27.0.0/16` return path.

Release gate: `make test-vmaas` runs the ordered module `tests/e2e/networking/vmaas/test_vmaas_networking.py`, then the billing files in a second pytest run, and every kept test decides the job; none is non-gating. The module stops at the first failed test (`-x`): later tests of the module do not run after a failure, and the fixture finalizers clean up what the stopped run left, and they are safe to run again after a partial teardown. Helper Pods, Secrets and NetworkPolicies that an aborted run leaves behind carry the label `osac-e2e/ssh-helper=true`; `make destroy-vmaas` deletes them (nothing found is fine). The tests are `test_00` to `test_14`. The ExternalIP pool check is a fixture check, so a bad pool errors the first test that needs it. The ICMP capability gate and the second-tenant automatic ExternalIP garbage collection are removed E2E requirements, not covered by an equal E2E check.

Billing files: after the module, `make test-vmaas` runs `test_external_ip_billing.py`, `test_external_ip_reattach_billing.py` and `test_nat_gateway_billing.py` from `tests/e2e/networking/vmaas/` as a second pytest run, also with `-x`, so the first failed billing test stops the remaining billing files. The second run starts even when the module failed, so a module failure cannot hide them, and it appends to `e2e.log`; its JUnit file is `vmaas-billing.xml`. A failure of either run fails the target, with the module's exit code first. A listed file that the osac checkout does not have is skipped with a message, so this target and the osac change can merge in either order. These tests send no traffic and need no helper Pod. They use the routed pool and the metering echo adapter, and they skip, so they give no signal, when no adapter is found. By hand, from the mono-repo, after sourcing `infra/netris/.env.infra`: `METERING_ADAPTER_URL=<echo adapter URL> uv run pytest tests/e2e/networking/vmaas/test_external_ip_billing.py tests/e2e/networking/vmaas/test_external_ip_reattach_billing.py tests/e2e/networking/vmaas/test_nat_gateway_billing.py -x -n 0 -v`. The former `external_ip/` and `references/` cases moved to lower tiers; `docs/INTEGRATION-TESTING.md` in the osac repository names them.

Expected results of `make e2e INFRA=netris DEPLOY_SUITE=vmaas`, by test number in `test_vmaas_networking.py`:

| Test | Expected result |
|---|---|
| `test_00` to `test_03` | Connectivity and isolation. Should pass once the helper Pod reaches the VMs over SSH |
| `test_04` | Cluster DNS from OVN-K DHCP |
| `test_05` to `test_07` | SecurityGroup allow, deny and update |
| `test_08` | Cross-tenant isolation |
| `test_09` to `test_13` | NAT egress and ExternalIP ingress for two tenants. All passed on osac run 41286626064 (commit b14d40dfa, the Netris pool now has a common subnet), with `test_00` to `test_14` and the ExternalIP billing test; none is expected to fail. The probe findings below are the earlier state |
| `test_14` | The teardown, one test that deletes everything in stage order and checks nothing is left. A stop at the first failure skips it, and the fixture finalizers clean up |

Removed from the job: node service isolation (the behavior is in `docs/agent-context/networking-decisions.md` in the osac repository), the ICMP capability gate, the second-tenant automatic ExternalIP test, and the separate ExternalIP pool test (now a fixture check). The four teardown tests are merged into `test_14`.

The Netris gateway stays on `gateway_ipv4` (`.1`) of the EVPN Subnets (the lab underlay steps are unchanged). The module is ordered; its run time is not yet measured after the rework. The test step of the VMaaS workflow has a 120 minute limit (180 for `full`).

VMaaS artifact layout (the `*-netris-artifacts` artifact): `e2e/` (`e2e.log`, `results-*.jsonl`, `failures/<worker>/<nn>-<test>/`, copied from `OSAC_E2E_OUTPUT_DIR`, default `/tmp/test-output`, by `scripts/gather-osac-logs.sh`), `mgmt-cluster/vmaas/` (written by `make gather-vmaas`: hub CRs, workload VMs/VMIs/UDN/NADs, SSH helper Pods, OSAC operator logs; VMs and VMIs are exported through an allow-list that leaves out cloud-init user data; read-only), `mgmt-cluster/namespaces/<ns>/pods/` (container logs: 100000 lines for the OSAC namespaces, 5000 elsewhere), `cudn-evpn/`, `lab/` and `reports/`. Setting `OSAC_E2E_FABRIC_SNAPSHOT_CMD` (written to `.env.infra` as `infra/netris/scripts/fabric-snapshot.sh`) makes the tests store a read-only Netris VPC/VNet/subnet/NAT snapshot as `fabric.json` next to each failure; it reads the controller login from the Secret `network-fulfillment-ig` and must run as a user that can read the k3s kubeconfig: `NETRIS_K3S_KUBECONFIG`, default `/etc/rancher/k3s/k3s.yaml`. `fabric.json` also has `captured_at` and `softgates`: the output of `scripts/softgate-read.sh`, each softgate's clock, NAT rules, HTTPS conntrack entries and last 15 minutes of Netris agent journal, read over SSH as root with the lab host's key, so a rule the API has deleted but the data plane still applies is visible. At the end of the job `lab/netris/softgates.txt` holds the same with four hours of journal. For BMaaS, each host VM's serial console is kept in `lab/libvirt/qemu/<vm>-serial.log` (every boot, cloud-init and sshd start), `mgmt-cluster/bmaas/bmh-status.json` holds the BareMetalHosts without the last-applied annotation and with the BMC Secret name replaced, and the Ironic and BMF operator logs are timestamped and cover the run.

Lab probe findings (2026-10-29, one-off Netris API and FRR probe, an earlier state): the Netris API assigned VNIs (VPC 11, V-Net 14, V-Net with gateway 17) but none of them, nor the probe VPC VRF, appeared on any leaf or SoftGate, with or without a gateway. Netris appears to deploy a V-Net/VRF only where member ports exist (the probe V-Nets had none); a bare-metal V-Net member made the earlier spike work. The probe asked whether, with the hub as underlay (no V-Net member port), Netris builds the VPC VRF on the leaves and SoftGate; this is needed for routed/NAT/ExternalIP traffic (`test_09` to `test_13`), not for `test_00` to `test_08`. Since then NAT egress and ExternalIP ingress passed with the hub attached (osac run 41286626064). Whether the leaves import `0:<VNI>` remains open. Explicit `vxlanID` values are honoured, 44-character VPC and V-Net names are accepted (47 characters, `osac-natgw-<uuid>`, untested), and Netris exposes no route-target field.

The focused BMaaS Netris networking invocation is:

`make e2e INFRA=netris DEPLOY_SUITE=bmaas EXTRA_VARS="$IMG"`

`DEPLOY_SUITE=bmaas` (profile `bmaas-ci`, `k8sManager: ""`) runs `tests/e2e/networking/bmaas` by directory. The standard BMaaS suite does not select that directory; it runs as its own `bmaas-sanity` test suite (`/test bmaas-sanity-netris`) against the same deployment. The networking directory is valid only with `DEPLOY_SUITE=bmaas`: its `PROTOCOL_ICMP` rules are rejected with cudn_evpn.

The focused CaaS Netris networking invocation is:

`make e2e INFRA=netris DEPLOY_SUITE=caas TEST_SUITE=caas_networking EXTRA_VARS="$IMG"`

It runs `tests/e2e/networking/caas`, which creates a tenant network and a BMaaS-backed CaaS cluster on it.

The stretched VMaaS↔BMaaS Netris invocation is:

```bash
make e2e INFRA=netris DEPLOY_SUITE=full TEST_SUITE=stretched EXTRA_VARS="$IMG"
```

`DEPLOY_SUITE=full TEST_SUITE=stretched` uses the `full-ci` profile, prepares CaaS, BMaaS and VMaaS prerequisites plus the CUDN EVPN underlay, and runs only `tests/e2e/networking/stretched`. The same test is also included in `TEST_SUITE=full`. Both contracts require the BMI guest interface name published by BMaaS setup.

The full-profile invocation is:

```bash
make e2e INFRA=netris DEPLOY_SUITE=full EXTRA_VARS="$IMG"
```

`DEPLOY_SUITE=full` uses the `full-ci` OSAC profile and configures the same h00 underlay and CUDN EVPN prerequisites. `setup-full` prepares BMaaS-backed CaaS prerequisites, reapplies BMaaS defaults, then runs the VMaaS prerequisite check. `test-full` runs the serial OSAC mono-repo E2E set with its configured exclusions; it ignores `tests/e2e/networking/vmaas` (an ordered module) and `tests/e2e/networking/bmaas` (its `PROTOCOL_ICMP` rules are rejected with cudn_evpn) and includes the shared-subnet stretched test. The Netris PR workflows expose `bmaas-netris`, `vmaas-netris`, and the manual-only `caas-netris`; the stretched suite runs only by hand. The CaaS networking tests are also excluded from `test-full`; they run in the dedicated `caas-netris` suite.

Suite fixtures create their own tenant `VirtualNetwork`, `Subnet`, `SecurityGroup`, and `ExternalIPPool` resources. Lab setup owns the cluster/fabric prerequisites and must not pre-create fixture-owned tenant resources. PodNetwork route advertisements support shared-subnet VMaaS/BMaaS traffic. Only the out-of-job `external_ip/` and `references/` tests of older osac checkouts require a separately provisioned and acknowledged route/return path for `172.27.0.0/16`; enable `ocp_vmaas_external_ip_tests_enabled` only after verifying that path. The NAT and ExternalIP tests of the main module and the billing files use the routed `198.51.100.24/29` pool and do not.

To collect diagnostics from an existing deployment, run `make gather-suite INFRA=netris DEPLOY_SUITE=vmaas`. The CUDN EVPN captures are written under `infra/netris/logs/cudn-evpn/`. Collection is read-only and best-effort; unavailable APIs or peers get an explicit marker in the output. Captured Kubernetes YAML, FRR logs, and Netris responses are scrubbed for credential-like values before they are written.

### Bare-metal prerequisites

`bare_metal_services` is derived from `DEPLOY_SUITE` (`BARE_METAL_SERVICES`): true for `caas`, `maas`, `bmaas`, and `full`, false for `vmaas`. A value in `EXTRA_VARS` has no effect. It prepares the Metal3 `Provisioning` resource with `watchAllNamespaces: true`, starts `sushy-tools`, and reserves the OCP VM's BMC address.

VM-backed tests require `KUBECONFIG`, `OSAC_NAMESPACE`, and
`OSAC_VM_KUBECONFIG` in `.env.infra`; the VMaaS, full, and stretched test
contracts check these variables. For a single-cluster profile, the VM kubeconfig
may point to the hub kubeconfig. Configure a separate path when tests use a
separate workload cluster.

`setup-bmaas` adds `OSAC_BMH_SSH_HOSTS`, `OSAC_BMI_INSTANCE_TYPE`, and
`OSAC_BMI_NETWORK_INTERFACE` to `.env.infra`. The BMaaS, full, and stretched
contracts require these values; the root `run-tests` target checks them after
the selected deployment scenario has been prepared.

### Destroy

| Target | Description |
|--------|-------------|
| Root `make destroy-suite DEPLOY_SUITE=<scenario>` | Safely dispatch a deployment-scenario cleanup; rejects `DEPLOY_SUITE=full` because that would destroy the entire lab |
| `make destroy-full` | Tear down everything: OSAC + OCP artifacts + netris-lab |
| `make destroy-ocp` | Reset OCP for reinstall: delete cluster, recreate disk, boot VM; then sweep the OSAC-owned Netris objects and, when the VAST appliance runs, the OSAC-owned VAST objects |
| `make destroy-infra` | Tear down netris-lab (VMs, K3s, topology) and the lab storage endpoint (VAST domain, `br-vast`, forward units and host firewall/VIP-route state); base and golden images stay |
| `make destroy-caas` | Delete the named OSAC cluster and retain reusable BMaaS hosts |
| `make force-destroy-caas` | Force-clean stuck orders, remove worker BMHs, wipe worker VMs, and sweep Netris orphans |
| `make destroy-maas` | destroy-caas with MaaS cluster/host-type overrides |
| `make force-destroy-maas` | force-destroy-caas with MaaS overrides |
| `make destroy-bmaas` | BMaaS teardown: remove BMH/K8s resources, stop BMaaS VMs, clean disks, delete BMH namespace |

### Recovery and Utilities

| Target | Description |
|--------|-------------|
| `make connectivity` | Re-run lab connectivity (VPN, BGP, softgates) without full redeploy |
| `make run-osac-setup` | Run the infrastructure and application Helm installs after prep-osac |
| `make prep-osac` | Ansible-only OSAC prep (clone, generate `netris-runtime.yaml`, copy secrets) — no Helm install |
| `make vendor-update` | Refresh vendored Ansible collections |
| `make lint` | Run ansible-lint |
| `make gather-infra` | Gather diagnostic info from the cluster |

### Typical Workflows

**First deployment on a fresh server:**
```bash
make setup-infra    # install prerequisites, cache images and OCP SNO snapshot
make deploy         # deploy lab + restore OCP + install OSAC (~2-3 hrs)
```

**Deploy with an image override (test a PR build):**
```bash
make deploy EXTRA_VARS="fulfillment_service_image=quay.io/osac/fulfillment-service:pr-123"
```

**Deploy OSAC with BMaaS values and image overrides:**
```bash
make deploy-ocp DEPLOY_SUITE=bmaas
make deploy-osac DEPLOY_SUITE=bmaas \
  EXTRA_VARS="osac_operator_image=quay.io/dmanor/osac-operator:tag bmf_operator_image=quay.io/dmanor/bare-metal-fulfillment-operator:tag aap_project_git_branch=my-feature-branch"
make setup-bmaas
```

> `aap_project_git_branch` (and `aap_project_git_uri`) point the AAP config-as-code project
> at a specific branch, so AAP syncs osac-aap playbooks/collections from that branch at
> runtime. This is separate from `osac_branch`, which only controls the mono-repo clone used
> for the installer Helm charts — to fully test a PR whose changes include osac-aap Ansible,
> set both `osac_branch` and `aap_project_git_branch` to the PR branch.

**Re-deploy OSAC after code changes:**
There is no OSAC-only teardown: the installer's uninstall leaves the namespace
Terminating (the operator's finalizers are already gone), so the reset is a
full OCP one:

```bash
make destroy-ocp   # reset OCP (also sweeps OSAC-owned Netris/VAST objects)
make deploy-ocp
make deploy-osac
```

**Re-install OCP (e.g., different version):**
```bash
make destroy-ocp    # delete cluster, recreate disk
make deploy-ocp     # reinstall
```

**Fix lab connectivity issues (e.g., softgate/E-BGP):**
```bash
make connectivity   # re-runs VPN, socat, ISP FRR, softgate agents
```

**Deploy CaaS after OSAC is up:**
```bash
make setup-caas     # prepare BMaaS workers and register CaaS prerequisites
make deploy-caas    # create cluster
```

**Deploy MaaS after OSAC is up:**
```bash
make setup-maas     # h01–h03 use 10 vCPU / 20GiB and are registered as g5 BMaaS hosts
make deploy-maas    # create a 2-worker cluster; optional template defaults apply
```

**Rebuild from scratch:**
```bash
make destroy-full   # tear down everything
make deploy         # provision again and install OSAC from the selected profile
```

**Bare-metal host redeployment pipeline (`redeploy-server.sh`):**
```bash
# CaaS deployment (default)
make redeploy-fresh

# MaaS deployment
make redeploy-fresh DEPLOY_SUITE=maas

# BMaaS deployment
make redeploy-fresh DEPLOY_SUITE=bmaas
```

### Bare-Metal Lab Deployment (from laptop)

For persistent bare-metal servers behind NAT (e.g., Red Hat lab infrastructure), use the remote deploy workflow. This handles image caching, bootstrapping, and resilient multi-step deploys from your laptop.

**One-time setup:**
```bash
git clone --recurse-submodules https://github.com/osac-project/osac-test-infra.git
cd osac-test-infra/infra/netris

# Create env file from template (one per server, gitignored)
cp scripts/env.sh.example scripts/env.sh
# Edit scripts/env.sh with: SERVER IP, PASSWORD, LAB_NAME, NETRIS_PASSWORD, secrets paths, AWS keys
# For private snapshot flavor pulls, also set QUAY_USERNAME and QUAY_PASSWORD
# OSAC_PULL_SECRET_PATH (default /root/pull-secret) is where the pull secret lands on the server and what the deploy reads
```

**Deploy:**
```bash
source scripts/env.sh && make deploy-jump
```

`NETRIS_PASSWORD` is required by `deploy-jump` and is written to the remote `config` file. Keep it in the gitignored env file; the script sends the generated config over SSH rather than placing the password in the SSH command.

For a private snapshot flavor pull, set both `QUAY_USERNAME` and `QUAY_PASSWORD` in that env file. `deploy-jump` writes them to the remote `config`; the snapshot cache role uses them to create a temporary Skopeo auth file, so a separate Quay `skopeo login` on the worker is unnecessary. They can be left empty when no private flavor pull is needed.

This single command:
1. Pre-caches container images on your laptop (with retries, avoids rate limits)
2. Rsyncs the repo + cached images to the server
3. Bootstraps packages (EPEL, Ansible, pip deps)
4. Sets up data disk (partition, mount, symlinks, SELinux)
5. Destroys any previous deployment
6. Runs the full pipeline: setup-infra → deploy-infra → deploy-ocp → deploy-osac → post-install → suite setup → suite workload (including tenant and network preparation) → access-doc

**Monitor:**
```bash
ssh root@$SERVER -t tmux attach -t deploy
ssh root@$SERVER tail -f /root/deploy.log
```

**Multiple servers:** Create one env file per server (`scripts/env-mylab.sh`), then:
```bash
source scripts/env-mylab.sh && make deploy-jump
```

**BM-specific make targets (run on server):**

| Target | Description |
|--------|-------------|
| `make redeploy-fresh` | Destroy + wipe progress + full pipeline (`DEPLOY_SUITE`) |
| `make redeploy-continue` | Resume failed redeploy from last incomplete step |
| `make disk-setup` | Auto-detect and mount data disk |
| `make post-install` | Publish the forwarded endpoints and generate the access document |
| `make access-doc` | Generate the access document only |
| `make health-check` | Quick status verification |

`redeploy-server.sh` steps: `setup-infra` → `deploy-infra` → `deploy-ocp` → `deploy-osac` → `post-install` → `setup-caas|setup-maas|setup-bmaas` → `deploy-caas|deploy-maas|deploy-bmaas` → `access-doc`. OSAC is always a fresh Helm install; `--snapshot` was removed and exits with an error.

`post-install` generates the initial access document before workload setup. The final `access-doc` step refreshes it with workload-cluster details.

See the PR description for known issues and workarounds specific to BM/RHEL environments.

## Accessing OCP Routes

After `make deploy-osac`, a socat forwarder on port 9444 provides access to OCP routes (OSAC UI, Keycloak, AAP UI, OCP console, fulfillment API) from external browsers. Port 443 is intercepted by K3s svclb (Netris controller), so 9444 is used instead. Keycloak advertises its issuer with `:9444` too, so the OSAC UI signs users in through the forwarded route.

`deploy-osac` runs the forward when `INGRESS_FORWARD` is `true`, the default outside CI. In CI (`CI=true`, which GitHub Actions sets) it defaults to `false`: the E2E suites reach OSAC through the portless issuer the install starts with, and the forward moves the issuer for every consumer after the install, so a consumer it misses fails when it next restarts (the BMF operator and the AAP `publish-templates` jobs have). Pass `INGRESS_FORWARD=true` or `false` to choose explicitly; `make ingress-forward` still applies it to a running lab.

Add to your local `/etc/hosts`:
```
<server-ip>  osac-ui-osac-devel.apps.ocp-sno.osac.local
<server-ip>  keycloak-keycloak.apps.ocp-sno.osac.local
<server-ip>  osac-aap-osac-devel.apps.ocp-sno.osac.local
<server-ip>  console-openshift-console.apps.ocp-sno.osac.local
<server-ip>  fulfillment-api-osac-devel.apps.ocp-sno.osac.local
```

Then browse to `https://osac-ui-osac-devel.apps.ocp-sno.osac.local:9444` (accept the self-signed cert).

| Service | URL |
|---------|-----|
| OSAC UI | `https://osac-ui-osac-devel.apps.ocp-sno.osac.local:9444` |
| Keycloak | `https://keycloak-keycloak.apps.ocp-sno.osac.local:9444` |
| AAP UI | `https://osac-aap-osac-devel.apps.ocp-sno.osac.local:9444` |
| OCP Console | `https://console-openshift-console.apps.ocp-sno.osac.local:9444` |
| Assisted Installer UI | `http://<server-ip>:8080` |
| Netris Controller | `http://<server-ip>:9443` |
| VAST UI | `https://<server-ip>:9445` (self-signed; appliance `admin`) |

`make ingress-forward` reconciles the forwarded endpoints on a running cluster. It points Keycloak (`KC_HOSTNAME`) and every issuer consumer at `:9444`, adds a host alias so the UI, fulfillment, operator and bundled OpenBao pods resolve the Keycloak route to the lab host, and allows the forwarded callback on the `osac-ui` Keycloak client. `make deploy-osac` and `make post-install` run it, and it is idempotent.

`ingress_forward_alias_deployments` remains a list of deployment names in `osac_namespace`. Additional namespace-aware targets are configured with `ingress_forward_extra_alias_deployments`, a list of mappings with `namespace` and `deployment` keys. Its default targets `osac-infra/openbao`; absent deployments are skipped. Set it to `[]` when no additional targets are wanted. The OpenBao entry also sets `keycloak_issuer_container: bootstrap`, which updates that container's `KEYCLOAK_ISSUER_URL` together with the host alias in one pod-template patch. This keeps OIDC discovery coherent when the bootstrap sidecar runs again after the rollout, without changing CA trust or the initial Helm installation order. A target may name other issuer variables in `keycloak_issuer_env` (default `[KEYCLOAK_ISSUER_URL]`). The BMF operator entry sets `OSAC_INSTALLATION_API_ISSUER_URL` and `OSAC_SECRET_API_ISSUER_URL` on its `manager` container: BMF compares the advertised issuer with them at every start and exits on a mismatch, so a BMF restart after the forward would otherwise crash-loop. Alias reconciliation, rollout waiting and verification use the same combined target list.

## Lab storage endpoint (VAST)

The lab's storage-over-SNAT tests run against a VAST 5.4 loopback appliance. It
is the only lab storage backend; the earlier vendor-neutral NFS endpoint was
retired. This is a lab fixture: one VM on the lab host, not a supported
deployment.

### What runs

One libvirt VM (`vast-5-4`) on the lab host:

| Item | Value |
|---|---|
| Sizing | 32 vCPU, 128 GiB, 1 TiB virtio disk (`lab_vast_vcpu` and friends) |
| Management / API / UI | `192.168.16.60` on `br-mgmt` |
| Data | `192.168.124.11` on the lab's own `br-vast` bridge (`192.168.124.0/24`) |
| VIP pool | `192.168.124.20`–`192.168.124.23`, gateway `.1` |
| Console creds | `centos` / `centos` |
| Appliance API/UI creds | `admin` / `123456` |

Inside the guest: `registry` (local image cache), `vast_vms` and `mcvms`
(management planes), and four platform containers
`vast_platform_11.0.0.1-4100…4400` that simulate two CNodes and two DNodes.

### How OSAC uses VAST

[`vast-storage.md`](vast-storage.md) explains the whole model: the VAST and
OSAC objects and how they map, the two setup steps (tenant onboarding and
per-cluster storage), the two request paths, VIP pools, why VM disks use the
file tier, every service and tier combination, and how this lab connects
tenants to the appliance. In short:

- `StorageBackend` and `StorageTier` create nothing on VAST. Tenant onboarding
  creates the VAST tenant, its own VIP pool and a tenant-only login; each
  workload cluster then gets one view and one StorageClass per tier.
- All PVCs and VM disks use **VAST's own CSI driver** (`csi.vastdata.com` and
  `block.csi.vastdata.com`, installed through the VAST CSI operator). OSAC's
  CSI meta-driver (`osac-csi-driver`) is not fully implemented and is not
  deployed or used.
- VM disks (VMaaS) go through the tier's StorageClass and the VAST CSI driver.
  A standalone `Volume` goes through the operator, which calls the vendor CSI
  controller over gRPC (block only).
- Proven here: VMs booted through OSAC on both tiers (NFS with a `Filesystem`
  PVC, block with a `Block` PVC and a 10 GiB LUN), and a standalone block
  Volume (with the vendor controller installed by hand, OSAC-4252). CaaS
  cluster storage is not tested; BMaaS has no storage integration.

### Prerequisites

1. The appliance image is a one-time lab artifact, not in git:
   `/var/lib/libvirt/images/vast/vast_5_4.qcow2`, sha256
   `be2cbdab375760873aa50d2e6a8aca16cf61bc2f4453605b15b4a35ed0186dd7`
   (`qemu-img info` 1 TiB virtual, ~23 GiB on disk). Copy it from a developer
   machine once.
2. The lab host needs at least `lab_vast_min_free_mem_mb` (64 GiB) of headroom
   after the appliance's own allocation; the role refuses to boot below it. That
   assertion counts every running VM, so no host has to be shut off first.
3. The lab OSAC install should already exclude `192.168.124.0/24` from tenant
   networks (`netris_storage_endpoint_enabled=true` before `prep-osac`).

### Targets

| Target | What it does |
|---|---|
| `make deploy-storage` | Full appliance deploy, or a clone when a golden image exists |
| `make verify-storage` | Cluster ONLINE, management DB ready, client observation active, NFSv4 lab-tenant export |
| `make destroy-storage` | Revert `deploy-storage`: undefine the domain, remove the deploy overlay and marker, the UI forward unit and port, `br-vast` and its trusted-zone entry, and the `OSAC_STORAGE_*` lines in `.env.infra` (base and golden stay). `destroy-full` and `destroy-infra` run it first |
| `make capture-golden` | Re-check green, stop the VM, flatten the overlay into the golden image |
| `make vast-ui-forward` | (Re)install the browser forward on `:9445` |
| `make vast-vip-routes` | Re-align the appliance's VIP policy routes once; the host timer runs the same task every 60 s |
| `make setup-storage` | Register the `vast-lab` StorageBackend and the NFS/BLOCK tiers through the private API and publish `OSAC_VAST_NFS_TIER`/`OSAC_VAST_BLOCK_TIER`. `prepare-suite` runs it when the appliance is up; it needs an installed OSAC |
| `make clean-netris` | Delete the tenant Netris objects a test run created (NAT, VNet, IPAM subnet/allocation, VPC) and keep `osac-pool-*`, so the installed cluster stays usable for the next run |
| `make netris-orphan-sweep` | Delete every OSAC-prefixed Netris object, including `osac-pool-*`. `destroy-ocp` runs it so a fresh install does not collide with the previous ExternalIPPool CIDR |
| `make clean-vast` | Delete the OSAC-owned objects on the appliance (tenants, VIP pools, logins, views, quotas, volumes) and keep the lab's own. `destroy-ocp` runs it too. `DRY_RUN=1` lists them. See [cleanup](vast-storage.md#cleanup-what-a-reset-leaves-on-the-appliance) |

The backend is opt-in: `netris_storage_endpoint_enabled` defaults to `false`,
so scheduled and PR CI install OSAC with no storage endpoint and no VAST
configuration. It is an **install-time** switch, and it does three things in
`prep-osac`: adds `netris_storage_endpoint_cidr` (192.168.124.0/24) to
`global.networking.excludedIpv4Cidrs`, sets
`operator.vendorControllers.vast`, and enables the `storageFulfillment` AAP
instance group with the VIP-pool supernet and gateway. Pass it on
`deploy-osac`; changing it later needs a reinstall. `setup-storage` refuses to
run when the install did not have it, pointing at the flag.

The default stays `false` deliberately: CI installs OSAC without an appliance,
so enabling it there would add a vendor controller and an instance group that
can never be satisfied. The lab passes it explicitly (see the
[full cycle](#full-cycle-with-the-storage-endpoint)).

`deploy-storage` writes the endpoint to `.env.infra` (and `deploy-osac`
rewrites it while the appliance is running):

```
OSAC_STORAGE_NFS_SERVER=192.168.124.20
OSAC_STORAGE_NFS_EXPORT=/lab-storage
OSAC_STORAGE_SSH_HOST=centos@192.168.16.60
OSAC_STORAGE_SSH_IDENTITY=/root/.ssh/lab-vast
OSAC_STORAGE_LOG_PATH=/var/log/osac-vast-clients.log
```

`setup-storage` then appends the two VAST tier names:

```
OSAC_VAST_NFS_TIER=vast-nfs
OSAC_VAST_BLOCK_TIER=vast-block
```

Only `make test-vmaas-storage` maps them onto `OSAC_STORAGE_TIER`/`OSAC_STORAGE_BLOCK_TIER`.
The regular suite (`run-tests`) also loads `.env.infra` and keeps the installer's `local`
tier: with the VAST tier there, every one of its VMs copied a 20 GiB boot disk into the
appliance, on the disk the SNO's etcd shares, and the control plane stalled.

### Full cycle with the storage endpoint

The canonical order, which is what this lab was built with:

```bash
cd infra/netris
make setup-infra \
  EXTRA_VARS="netris_storage_endpoint_enabled=true lab_vast_golden_ref=quay.io/osac-project/osac-vast-golden:latest"
                                      # prerequisites, OCP SNO image cached, and the
                                      # published golden pulled (~20 min on the lab)
make deploy-infra                     # netris-lab, ~12 min
make deploy-ocp                       # restore OCP + DNS, ~15 min
make deploy-osac DEPLOY_SUITE=vmaas \
  EXTRA_VARS="netris_storage_endpoint_enabled=true ..."   # appliance can stay off
make deploy-storage EXTRA_VARS="lab_vast_golden_ref=quay.io/osac-project/osac-vast-golden:latest"
                                      # appliance: clone of the golden, ~6 min
make verify-storage                   # ONLINE, management DB, NFSv4 export
make prepare-suite DEPLOY_SUITE=vmaas  # setup-vmaas, then setup-storage (appliance running)
```

Why that order, and what actually constrains it:

- **`setup-infra` pulls the golden; `deploy-storage` only checks for it.** The
  pull runs only with both `netris_storage_endpoint_enabled=true` and a
  `lab_vast_golden_ref`. Pass the same ref to `deploy-storage`: with a ref set and
  no local golden it fails with "run `make setup-infra`" instead of quietly doing
  the ~2.5 h full install. The registry credentials come from `quay_username` /
  `quay_password` in `config` (or `lab_vast_golden_registry_config`). A host that
  already has `vast_5_4-golden.qcow2` skips the pull.

- **`deploy-osac` must be told `netris_storage_endpoint_enabled=true`.** That is
  what makes `prep-osac` add `192.168.124.0/24` to
  `global.networking.excludedIpv4Cidrs`, so no tenant network can capture the
  storage range. It does not need the appliance to be running, and this lab ran
  the install with VAST shut off.
- **`deploy-storage` after `deploy-osac`** keeps the appliance's 32 vCPU / 128
  GiB off the host during the Helm install. The reverse order also works —
  `deploy-osac` re-adds the `OSAC_STORAGE_*` lines to `.env.infra` when the
  appliance is already running — but it puts the load on the install.
- **`verify-storage` before anything consumes the endpoint**, and before
  `capture-golden` (which re-checks green itself).
- **`setup-storage` runs after OSAC is up**, because it registers the backend
  and tiers through the private API. `prepare-suite` runs `setup-<suite>` and
  then `setup-storage` when the appliance is running, so a `make e2e` flow that
  has already deployed the storage needs no extra step.
- **Use `prepare-suite`, not `setup-suite`.** The root `make setup-suite` maps
  to the backend `setup-<DEPLOY_SUITE>` only; it does **not** register the
  storage backend and tiers. After `make setup-suite` a tenant selecting
  `vast-nfs` fails with an unknown tier. `make prepare-suite` (or the backend
  `make setup-vmaas` followed by `make setup-storage`) is the one that leaves
  the tiers registered.
- **`make e2e INFRA=netris` does not deploy the storage endpoint.** The root
  pipeline is setup-infra → deploy-infra → deploy-ocp → deploy-osac →
  prepare-suite → run-tests; storage is opt-in. Run `deploy-storage` and
  `verify-storage` between `deploy-osac` and `prepare-suite` (or before the
  `make e2e` call) and the suite preparation picks the tiers up.

```bash
# from any tenant guest on the SNAT path (a ComputeInstance or a test Pod)
mount -t nfs -o vers=4.1,noresvport 192.168.124.20:/lab-storage /mnt
echo probe > /mnt/probe.txt
# on the appliance: the write lands in the lab view, and
# /var/log/osac-vast-clients.log records the client
```

For the BLOCK tier, create a standalone Volume from the tier and confirm it
reaches `AVAILABLE` with a `vendorVolumeId`, then check the subsystem on the
appliance. Note the known gap below: the product does not deploy the BLOCK
vendor controller yet.

### Resetting test objects (`clean-netris`)

A test run creates tenant VPCs, VNets, Subnets, NAT gateways and ExternalIP
allocations in Netris, not on the OCP cluster, so destroying the workload
leaves them behind.

- `make clean-netris` deletes those and **keeps** the `osac-pool-*` the
  installed cluster owns, so the cluster stays installed and ready for another
  run (`--preserve-external-ip-pool`).
- `make netris-orphan-sweep` deletes everything OSAC-prefixed, including
  `osac-pool-*`. It is the pre-reinstall reset that `destroy-ocp` runs.
- Both sweeps only match the `osac-natgw-`, `osac-sn-`, `osac-vn-`,
  `osac-pool-` and `osac-eip-` prefixes, never touch `Default`, `ocp-sno` or
  `bm-provisioning`, and are safe to repeat.
- Preview with
  `infra/netris/scripts/netris-orphan-sweep.py --config config --dry-run`.
- They read the controller through the host's K3s kubeconfig
  (`NETRIS_K3S_KUBECONFIG`, default `/etc/rancher/k3s/k3s.yaml`) because the OCP
  kubeconfig no longer exists during `destroy-ocp`.

### What has been proven

- **NFS**: a `ComputeInstance` (`vm-9ghnk`) booted from a 20 GiB VAST NFS
  volume; the appliance showed the `20GiB` quota, view `107`, ~628 MiB used.
- **VMs through OSAC (both tiers)**: `osac create computeinstance
  --boot-disk-storage-tier vast-nfs` and `... vast-block` each produced a
  Running VM with a Running VMI; the NFS VM's PVC was `Filesystem` with a view
  on the appliance, the block VM's was `Block` with an exactly 10 GiB LUN.
- **BLOCK**: a standalone Volume reached `AVAILABLE` with
  `vendorVolumeId=vol-6lh4d` (10 GiB) in subsystem
  `view-tenant1-7441de20-vast-block`.
- **Still open (OSAC-4252)**: the product does not deploy the
  `osac-csi-backends` vendor controller for a standalone BLOCK Volume. The
  block proof above required a manual
  `helm install /opt/osac/osac-csi-driver/charts/csi-backends` with
  `vast.config.plugin=block`, `vmsHost=<appliance data IP>` and
  `verifySsl=false`. Until that is automated, only the NFS path is hands-off.

### Host wiring the role adds

- **Data-bridge isolation**: iptables rules (chain `OSAC-VAST-DATA`) allow only
  the tenant SNAT slice plus `ocp_snat_ip`/`ocp_dnat_ip` from `br-public` into
  `br-vast`, DROP everything else, and MASQUERADE the appliance's own traffic
  out to the fabric. `deploy-storage` asserts the rules exist. They are
  deliberately not firewalld direct rules: the first runtime direct rule makes
  firewalld flush every iptables table, which erased the lab's own masquerade
  and cut the fabric off the internet. This is what keeps a
  VirtualNetwork without a NATGateway off the storage path (FR5-02) while still
  letting the SNO node mount a volume for its virt-launcher pods.
- **VIP route timer**: tenant VIP pools are created by OSAC during tenant
  onboarding, after `deploy-storage` ran, and each VIP needs its policy-routing
  table repointed at `eth1`. `osac-vast-vip-routes.timer` runs
  `/usr/local/sbin/osac-vast-vip-routes` every 60 s; `make vast-vip-routes` runs
  it once immediately.
- **DNS**: the host's dnsmasq binds only `lo`, so `configure-dns` writes
  `/etc/dnsmasq.d/netris-lab-mgmt.conf` with `interface=br-mgmt`. Pass
  `EXTRA_VARS="dns_server=<host br-mgmt address>"` so OCP, bare metal and the
  VAST guest resolve through the host instead of the `8.8.8.8` default. One
  variable covers all three: `lab_vast_dns_servers` follows `dns_server`.
- **Syncing a checkout to the lab**: use
  `infra/netris/scripts/sync-lab.sh user@host:/path/to/osac-test-infra`. It
  rsyncs without any delete, so the lab-only `config`, `.env.infra`,
  licenses and logs survive; never sync while a playbook runs.

### Full install

`make deploy-storage` with no golden image runs the real install (~2.5 h on this
host) and is idempotent:

1. Verify the base image and create a copy-on-write deploy overlay.
2. Boot the overlay once on IDE, rebuild its initramfs inside the guest (the
   shipped VMware initramfs has no `virtio_blk`), then define it on virtio.
3. Install docker in the guest (lab DNS, `ip_resolve=4`, insecure local
   registry) and run `/home/centos/install.sh` as `centos`.
4. Repair the management plane: the registry hostname (`None` in the image),
   the empty nginx `listen` block, supervisor services, and the VMS `ip1`.
5. Create the loopback cluster and wait for `ONLINE`, then for the
   management-DB copy and replication (the VMS rejects writes until then).
6. Create the lab tenant, the shared VIP pool, the view policy, the exported
   view, align the VIP policy routes with the data NIC, and start the client
   observation.

The cluster's 1 TiB loopback format and the DB copy are CPU-bound, which is why
32 vCPU is the default on this host.

### Golden image: fast redeploys

After `make verify-storage` is green:

```bash
make capture-golden          # stops the VM, ~5 min, 114 GB artifact
make destroy-storage         # removes the deploy overlay and host wiring, keeps the golden
make deploy-storage          # clone: ~6 min to verify-storage green
```

The clone is a copy-on-write overlay backed by
`/var/lib/libvirt/images/vast/vast_5_4-golden.qcow2`, with a `.meta` file
(`build`, `uuid`, cluster, captured objects). It skips the install, the format
and the DB copy, starts the containers (the VMS containers are removed on
shutdown and are recreated with `vman start --force`), and reconciles the
captured ONLINE cluster. It **keeps the captured cluster identity** (GUID, SSH
host keys, DB) — intended for one sequential lab VM.

- Force a full install: `make destroy-storage && make deploy-storage
  EXTRA_VARS='lab_vast_use_golden=false'`.
- Against an existing golden-backed overlay the flag is refused unless you
  destroy first (backing mismatch), by design.
- A stale golden (new build) or a missing/corrupt `.meta` is refused; recapture
  with `make capture-golden`.
- **The golden expires with the appliance license: 30 days from the install it
  was captured from** (the current one expires 2026-12-25; the management
  certificate lasts to 2028-06-08). `make golden-info` reports the dates and
  fails under 14 days; `make build-golden` rebuilds and publishes, and
  `deploy-storage` pulls the published ref when the local golden is missing.
  See [`vast-storage.md`](vast-storage.md#golden-image-freshness-a-periodic-rebuild-is-required).

  Registry credentials: oras reads `~/.docker/config.json`; on this lab pass
  `LAB_VAST_REGISTRY_CONFIG=/run/user/0/containers/auth.json` (podman's login)
  to `push-golden`/`build-golden`, and `lab_vast_golden_registry_config` to
  `deploy-storage` for the pull.
### Browser access

The VAST UI is published on the lab host like the OCP ingress (`:9444`) and the
Netris controller (`:9443`): a `vast-ui-forward.service` runs
`socat TCP-LISTEN:9445,fork TCP:192.168.16.60:443`, and firewalld opens 9445.

```
https://<lab-host>:9445/     # self-signed; admin / 123456
```

### Operational notes

- **Never sync while an `ansible-playbook` against the appliance is running.**
  Templates and included files are read at run time.
- The guest's VMS containers (`vast_vms`, `mcvms`) are removed on shutdown;
  only `registry` and the platform envs have restart policies.
- VAST puts every VIP in a policy-routing table whose default route points at a
  dummy interface; `vip_routes.yml` repoints each table at `eth1` for
  `192.168.124.0/24` and the lab NAT pool, or VIP replies never leave the guest.
- The data bridge can come up with no carrier after a boot; the role re-attaches
  the domain's tap to `br-vast`.
- The tenants' export is `/lab-storage`, a view of the `lab` tenant. VAST
  serves a client only views of the tenant its VIP pool belongs to, and
  `lab-pool` is the `lab` tenant's, so the appliance's default `/` view (default
  tenant) is mounted as an empty NFSv4 pseudo-root with no data access.
- A view's `NFS` protocol is NFSv3 only; NFSv4.1/4.2 is `NFS4`. An NFSv4 export
  also needs `NFS4` on every view above it, including the default `/` view, or a
  `vers=4.1` mount fails with `Operation not permitted`. The role enables both,
  and `verify-storage` checks them.
- Mount from a tenant guest:
  `mount -t nfs -o vers=4.1,noresvport 192.168.124.20:/lab-storage /mnt`.
- The appliance mounts that export read-only at the same path
  (`lab-storage.mount`): the suite proves the probe file reached the export by
  reading it on the storage server, and VAST has no local path for a view. The
  data subnet is therefore a read-only client of the lab tenant, while the
  SNAT range keeps the write access.
- Sequential use only: one clone at a time (same MACs, addresses, VIPs, UUID).

## How deploy-ocp Works

`make deploy-ocp` restores OCP SNO from the OCP-only `sno-4-22` VM snapshot. It uses a golden qcow2 disk image (cached during `make setup-infra`) and regenerates the cluster's identity (certificates, hostname, IP, domain) using [recert](https://github.com/rh-ecosystem-edge/recert). OSAC is installed separately by `make deploy-osac`.

The flow runs three Ansible roles in sequence:

1. **`configure-netris`** — discovers h00's Netris server ports by correlating Netris links, leaf-interface MAC addresses, and libvirt tunnel endpoints. It preserves a verified OCP VNet attachment or chooses an unused verified data port, excluding underlay links. It then configures the VPC/VNet and SNAT/DNAT rules.
2. **`configure-dns`** — creates Route 53 DNS records and local dnsmasq config for the cluster domain
3. **`restore-ocp`** — creates copy-on-write disk overlays, grows the OS and LVM disks (the h00 OS disk to `ocp_snapshot_disk_gb` for every suite), and writes pre-boot config. At boot, the recert service finds each guest NIC by its discovered MAC, applies the OCP address and default route to the data NIC, and verifies gateway reachability through the management path before continuing over DNAT SSH. It then waits for cluster health.

The server-side Netris port names (for example, `eth9` for data and `eth10` for underlay) are not Linux interface names inside h00. The deployment discovers the guest MAC for each port from Netris, the leaf interface, and libvirt, then resolves the current guest interface name by MAC. It also resolves the management interface from its IP before applying reverse-path filtering. It fails closed if a port, tunnel, or guest MAC mapping is ambiguous. Cloudsim's `/root/.cloudsim_aliases` provides the management IP; set `ocp_vm_mgmt_ip` only if those aliases are unavailable.

The snapshot flavor is pulled and cached during `make setup-infra` (one-time ~60GB download). Subsequent deploys use copy-on-write overlays, so only changed blocks are written.

## How deploy-osac Works

`make deploy-osac` runs in three phases:

1. **`prep-osac`** (Ansible) — clones the OSAC mono-repo, validates the selected profile and its Netris overlay, resolves the OCP release CLI image, and writes the generated lab-specific values to `values/<profile>/netris-runtime.yaml`. That file includes credentials, is mode `0600`, and is ignored by Git. The `Allow HTTP Netris controller URL` task patches the cloned aap chart (`osac-aap/charts/aap/templates/config-as-code-secret.yaml`) to accept the lab's plain-HTTP controller URL. The role also copies the license and pull secret into the profile directory and sets up a socat forwarder for OCP ingress on port 9444. It deliberately leaves the issuer values at the chart defaults: the controller, UI and AAP jobs fetch an issuer token during startup, and no pod can reach `:9444` until the Keycloak host alias exists.

2. **`run-osac-setup`** (shell) — runs `make install-infra` and then `make install-osac` in `osac-installer`. It passes `OSAC_PROFILE` plus the profile's static `netris.yaml` and generated `netris-runtime.yaml` overlays. The infrastructure install deploys the required operators and prerequisites; the OSAC install deploys the application chart and runs its hooks.

3. **`ingress-forward`** (Ansible, only when `INGRESS_FORWARD` is `true`; see [Accessing OCP Routes](#accessing-ocp-routes)) — reconciles what the installer's own `--set` flags override: `KC_HOSTNAME` and `KC_HOSTNAME_BACKCHANNEL_DYNAMIC` on Keycloak, the `osac-ui` ConfigMap issuer, the operator issuer ConfigMap, the fulfillment auth flags, the Keycloak host alias on the OSAC workloads, and the `osac-ui` client callback. It verifies the advertised issuer, the UI route and the aliases.

## Configuration

The [Netris target and option reference](targets.md) is the comprehensive
reference for Make targets, Make variables, environment/config inputs, and
Ansible `EXTRA_VARS`. It maps each target to the playbooks and variables it
uses. Defaults are maintained in
[`inventory/group_vars/all.yml`](inventory/group_vars/all.yml).

The deployment and test selectors have separate jobs:

- `DEPLOY_SUITE` chooses the deployment scenario and derives the OSAC profile.
  Supported values are `caas`, `maas`, `bmaas`, `vmaas`, and `full`.
- `TEST_SUITE` chooses the pytest target. It defaults to `DEPLOY_SUITE`, but
  can differ; for example, `DEPLOY_SUITE=full TEST_SUITE=stretched` deploys
  `full-ci` and runs only the stretched networking suite.
- `EXTRA_VARS` passes Ansible variable overrides to the playbook run by each
  target. Use space-separated `key=value` entries or a JSON object.

Common overrides:

| Option | Example | Use |
|---|---|---|
| `dns_server` | `EXTRA_VARS="dns_server=<reachable-dns-server>"` | The bare-metal resolver, which the Netris default DHCP option set hands to bare metal, and the lab resolver. Change it when public DNS is unavailable. Default: `8.8.8.8`. Set it permanently as `dns_server` in [`inventory/group_vars/all.yml`](inventory/group_vars/all.yml); a per-run `EXTRA_VARS` value has the highest precedence. |
| `lab_apt_mirror` | `EXTRA_VARS="lab_apt_mirror=http://mirror.example.com/ubuntu"` | The Ubuntu mirror the lab VMs (mgmt-server, softgates, ISP) install packages from on first boot, for both the main archive and the security pocket. Default `auto`: the EC2 regional mirror (`http://<region>.ec2.archive.ubuntu.com/ubuntu`) when the lab host is an EC2 instance and that mirror answers, otherwise none; `""` uses none. apt tries this mirror first, then `archive.ubuntu.com` (`security.ubuntu.com` for the security pocket), then five public full mirrors, and fetches each file from the next mirror when one fails or stalls. The list is in `aptMirrorLists` in [`netris-cloudsim/templates.go`](netris-lab/netris-cloudsim/templates.go). The deploy log shows the choice as `Lab VM apt mirror: ...`. Default set in [`netris-lab/group_vars/all.yml`](netris-lab/group_vars/all.yml). |
| `osac_branch` | `EXTRA_VARS="osac_branch=my-branch"` | Install OSAC charts from a mono-repo branch. When setting `networking_provisioning_enabled=false`, use a branch with the shared setting and Fulfillment checks; `main` includes them from OSAC PR #1989. |
| `networking_provisioning_enabled` | `EXTRA_VARS='{"networking_provisioning_enabled": false}'` | Set the installation-time shared provider-networking provisioning flag (default: `true`). Fulfillment saves it on first startup; changing it requires reinstalling with a fresh Fulfillment database. |
| `fulfillment_service_image` | `EXTRA_VARS="fulfillment_service_image=quay.io/osac/fulfillment-service:pr-123"` | Override a component image for a build under test. |

For example, combine common options in one `EXTRA_VARS` value:

```bash
make e2e INFRA=netris DEPLOY_SUITE=full TEST_SUITE=stretched \
  EXTRA_VARS="$IMG dns_server=<reachable-dns-server>"
```

The comprehensive reference explains which targets consume each option and how
the config file and environment variables supply credentials. `DEPLOY_SUITE`
derives the OSAC profile; do not set `OSAC_PROFILE` directly, and do not set
`bare_metal_services` in `EXTRA_VARS`, which the Makefile derives.

## CaaS tenant networks and persistent workloads

On an installed OSAC lab, `deploy-suite` runs setup, pytest tenant fixtures,
suite networking, and the persistent workload in the required order:

```bash
make deploy-suite DEPLOY_SUITE=caas CAAS_WORKER_COUNT=1
make deploy-suite DEPLOY_SUITE=maas MAAS_WORKER_COUNT=2
make deploy-suite DEPLOY_SUITE=bmaas
```

`deploy-suite` runs setup, then the deploy playbook runs a small OSAC monorepo
pytest to activate the shared E2E fixtures. They ensure tenant1 and tenant2,
their test users, memberships, and default subnets. The CaaS/MaaS deploy playbook
then configures tenant1's Netris network before creating the cluster. BMaaS
instead deploys one BMI in each tenant with a reusable shared DiskImage and a
BMI type matched to its BMHs. `destroy-bmaas` deletes these named BMIs and waits
for their BMHs to be released before tearing down BMaaS; it keeps the shared
DiskImage for reuse. The tenants remain after pytest exits.
To retry the deployment after setup, run
`make deploy-suite DEPLOY_SUITE=maas SUITE_STAGE=workload` (choose the suite in use).
That stage reruns tenant preparation and, for CaaS/MaaS, the Netris network
check before creating resources. It requires the /opt/osac checkout installed
by deploy-osac and the CI profile's Keycloak test users. `make e2e` runs
setup and then the monorepo suite; its fixtures create tenants when suite tests
exist. Missing CaaS/MaaS Netris test paths cause an error rather than a
successful run.
If an earlier deployment used `test-infra-tenant`, first remove its cluster with
`make force-destroy-maas OSAC_TEST_TENANT_NAME=test-infra-tenant` (or the CaaS
variant). This force cleanup scans all remaining orders and is not isolated
to the named tenant. Switching the default does not delete that tenant or its
cluster.

CaaS tenant network preparation uses tenant1's default network. The
Helm values set `netris_tenant_network_cidr` and `netris_tenant_subnet_cidr` to
`192.168.101.0/24`. These defaults also apply to newly onboarded BMaaS tenants;
they do not change the management or BMaaS provisioning networks, or migrate
existing tenant networks.

During `deploy-caas` or `deploy-maas`, `configure-caas-tenant-network` reserves
ingress `192.168.101.28` by setting the tenant V-Net DHCP range to
`192.168.101.100`–`192.168.101.254`, before workers are attached. The settings
are `caas_netris_ingress_ip`, `caas_tenant_dhcp_start`, and
`caas_tenant_dhcp_end`. It refuses to change DHCP on an already populated V-Net.

The CaaS/MaaS deploy playbook resolves the tenant Subnet and VirtualNetwork to
the Netris V-Net `osac-sn-<Subnet id>` and VPC `osac-vn-<VirtualNetwork id>`
when configuring DHCP. Separate isolated VPCs can reuse `.28`, but two clusters
in the same subnet need distinct ingress VIPs.

Existing tenants with a different subnet require network recreation or a fresh
deployment. Merely rerunning setup does not migrate their CIDR.

## Testing OSAC Components

All components live in the osac mono-repo. Override `osac_branch` to test a specific branch, and use image variables to override container images.

The backend Makefile selects `values/<OSAC_PROFILE>/instance.yaml` as the base
values file and layers the Netris overlay from the same profile directory when
one exists. `DEPLOY_SUITE` supplies the profile default shown in the scenario table.

### Examples

**Test a feature branch:**
```bash
make destroy-ocp && make deploy-ocp
make deploy-osac EXTRA_VARS='{"osac_branch": "feature-x"}'
```

**Test with image overrides:**
```bash
make destroy-ocp && make deploy-ocp
make deploy-osac EXTRA_VARS='{"osac_operator_image": "quay.io/osac-project/osac-operator:pr-42", "osac_aap_image": "quay.io/osac-project/osac-aap-ee:pr-99"}'
```

**Test BMaaS with custom operator images:**
```bash
make destroy-ocp && make deploy-ocp
make deploy-osac DEPLOY_SUITE=bmaas \
  EXTRA_VARS="osac_operator_image=quay.io/dmanor/osac-operator:tag bmf_operator_image=quay.io/dmanor/bare-metal-fulfillment-operator:tag"
```

### Netris server labels for BMaaS workers

`prepare-caas-bmaas` installs `test-infra-netris-agents.service` on the hypervisor.
It maps the configured worker VMs' hardware UUIDs to their Netris server names and
sets `netris.server/name` on matching Agents in the OSAC namespace. It runs after
setup exits, so replacement Agents and later scale-out workers receive the label.

The `test-infra-netris-agent-identity` ValidatingAdmissionPolicy blocks binding
only those configured Agents until their label is correct. This prevents the
OSAC controller and AAP networking job from outrunning the label synchronizer.
The policy uses the stable `admissionregistration.k8s.io/v1` API. If the service
is unavailable, those workers wait; inspect it with
`journalctl -u test-infra-netris-agents -n 50`. Setup must run before deployment.
The service and policy remain across cluster teardown for reuse.

BMaaS owns worker power, disks and discovery; setup only reconfigures VMs whose
persistent hardware/disk configuration differs. Existing claimed, deleting, or
non-available BMHs are rejected before VM mutation. Standalone BMaaS retains its
existing defaults; CaaS passes an explicit list of VMs needing reconfiguration.
