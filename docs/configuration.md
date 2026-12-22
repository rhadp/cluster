# Configuration

A cluster is described by a settings file in `inventory/secrets/`, by default `.env`. Start from [`.env.example`](../inventory/secrets/.env.example). Less common options are set in the Ansible inventory.

- [Cluster](#cluster)
- [Topology](#topology)
- [Additional worker nodes (AWS)](#additional-worker-nodes-aws)
- [AWS](#aws)
- [Google Cloud](#google-cloud)
- [Certificates](#certificates)
- [Users and passwords](#users-and-passwords)
- [Your machine](#your-machine)
- [GitOps repository](#gitops-repository)
- [Advanced settings](#advanced-settings)

Settings take effect when the cluster is created. Changing them later does not change a running cluster.

The settings file is a shell script. Quote values that contain spaces or special characters.

## Cluster

| Setting | Default | Description |
|---|---|---|
| `CLOUD_PROVIDER` | required | `aws` or `gcp` |
| `CLUSTER_TOPOLOGY` | required | `default` or `compact`, see [Topology](#topology) |
| `CLUSTER_VERSION` | required | OpenShift version, for example `4.22.25` |
| `CLUSTER_BASE_DOMAIN` | required | DNS domain hosted in your cloud account |
| `RHAS_CLUSTER_NAME` | `rhas` | Cluster name. The cluster address is `<name>.<base domain>`. |
| `RHAS_PLATFORM_PREFIX` | `auto` | Prefix of the [node labels](architecture.md#node-labels) |

## Topology

`default` has separate control plane and worker nodes. `compact` has no worker nodes: the three control plane nodes also run applications, which costs less but leaves less capacity.

| Cloud | Control plane (both topologies) | Workers (`default` only) |
|---|---|---|
| AWS | 3 x `m8g.2xlarge`, arm64, 8 vCPU, 32 GiB | 3 x `m6a.xlarge`, amd64, 4 vCPU, 16 GiB |
| Google Cloud | 3 x `t2a-standard-8`, arm64, 8 vCPU, 32 GiB | 3 x `t2a-standard-8`, arm64, 8 vCPU, 32 GiB |

To use other machine types, see [Advanced settings](#advanced-settings).

## Additional worker nodes (AWS)

These settings work on AWS only and are ignored on Google Cloud.

| Setting | Default | Description |
|---|---|---|
| `CLUSTER_ARM_NODES` | `false` | Add three arm64 workers (`m8g.xlarge`), one in each of the zones a, b and c |
| `CLUSTER_BAREMETAL_NODES` | `false` | Add one arm64 bare-metal worker (`m6g.metal`) in zone a |
| `CLUSTER_VIRT` | `false` | Install OpenShift Virtualization. Requires `CLUSTER_BAREMETAL_NODES=true`. |

The machine images for these nodes are set for `eu-central-1`. In any other region, also set `aws_arm_ami_id` and `aws_metal_ami_id` as described in [Advanced settings](#advanced-settings). The defaults file lists images for some other regions as comments.

## AWS

| Setting | Default | Description |
|---|---|---|
| `AWS_ACCESS_KEY_ID` | required | Access key |
| `AWS_SECRET_ACCESS_KEY` | required | Secret key |
| `AWS_REGION` | required | Region, for example `eu-central-1` |

The credentials are also stored in the cluster, where they are used to prove domain ownership to Let's Encrypt. Certificate renewal fails if you revoke them.

## Google Cloud

| Setting | Default | Description |
|---|---|---|
| `GCP_SERVICE_ACCOUNT_KEY_FILE` | required | Absolute path of the service account key file (JSON) |
| `GCP_PROJECT_ID` | required | Project ID |
| `GCP_DEFAULT_REGION` | required | Region. It must offer `t2a` machines. |
| `GCP_SERVICE_ACCOUNT_EMAIL` | empty | Currently unused |
| `GCP_ORGANIZATION_ID` | empty | Currently unused |

As on AWS, the key is also stored in the cluster for certificate renewal.

## Certificates

| Setting | Default | Description |
|---|---|---|
| `LETSENCRYPT_EMAIL` | `email@example.com` | Contact address of the Let's Encrypt account. Set a real one. |

Certificates last 90 days and are renewed 7 days before they expire. Let's Encrypt limits how many certificates it issues for the same names, so avoid recreating a cluster with the same name many times in a week.

## Users and passwords

**Change these passwords for any cluster that is not a short-lived test.** The defaults are public. The administrator password opens the OpenShift console and the Keycloak administration console. The Keycloak database is exposed through a cloud load balancer.

| Setting | Default | Description |
|---|---|---|
| `DEFAULT_ADMIN_USER` | `admin` | Cluster administrator, also the initial Keycloak administrator |
| `DEFAULT_ADMIN_PASSWORD` | `openshift` | Password of the administrator |
| `DEFAULT_ADMIN_EMAIL` | `admin@example.com` | Currently unused |
| `DEFAULT_NOBODY_USER` | `nobody` | Local account without extra rights |
| `DEFAULT_NOBODY_PASSWORD` | `noone` | Password of that account |
| `KEYCLOAK_DB_USER` | `admin` | Keycloak database user |
| `KEYCLOAK_DB_PASSWORD` | `openshift` | Keycloak database password |
| `KEYCLOAK_CLIENT_SECRET` | `openshiftkc` | Secret shared by OpenShift and Keycloak |

## Your machine

| Setting | Default | Description |
|---|---|---|
| `INSTALLER_ARCHITECTURE` | `mac-arm64` | Platform you run the scripts on: `mac`, `mac-arm64`, `linux` or `linux-arm64` |
| `PULL_SECRET_FILE` | `inventory/secrets/pull-secret.txt` | Path of the Red Hat pull secret |

## GitOps repository

The cluster applies its base namespaces and access rules from the `manifests/defaults` directory of [rhadp/manifests](https://github.com/rhadp/manifests). Argo CD keeps them in sync, so changes to that directory reach the running cluster automatically.

To control these changes yourself, fork the repository, keep the directory, and edit `inventory/main.yml` before you install:

```yaml
platform_gitops_repo_url: "https://github.com/your-org/manifests"
platform_gitops_repo_revision: "main"
```

On a running cluster, change the source of the Argo CD application instead:

```bash
oc patch applications.argoproj.io ep-defaults -n openshift-gitops --type merge \
  -p '{"spec":{"source":{"repoURL":"https://github.com/your-org/manifests","targetRevision":"main"}}}'
```

## Advanced settings

Machine types, node counts, operator versions and similar values are Ansible variables. Their defaults are in `roles/<role>/defaults/main.yml`. To change one, add it under `vars` in `inventory/main.yml`, which takes precedence:

```yaml
all:
  vars:
    aws_worker_instance_type: "m6a.2xlarge"
    aws_worker_instance_count: 4
```

| Variables | Defined in |
|---|---|
| Machine types and node counts | [`create-cluster`](../roles/create-cluster/defaults/main.yml) |
| Additional AWS workers, OpenShift Virtualization | [`setup-worker-nodes-aws`](../roles/setup-worker-nodes-aws/defaults/main.yml) |
| Certificate lifetime, cert-manager version | [`setup-cert-manager`](../roles/setup-cert-manager/defaults/main.yml) |
| Keycloak version | [`setup-auth`](../roles/setup-auth/defaults/main.yml) |
| GitOps and Pipelines versions | [`finish-setup`](../roles/finish-setup/defaults/main.yml) |

These variables are already in `inventory/main.yml`:

| Variable | Default | Description |
|---|---|---|
| `remove_kubeadmin` | `true` | Delete the installer's `kubeadmin` user |
| `remove_self_provisioning` | `true` | Stop users from creating projects unless they are in `platform-users` |
| `remove_installer_binary` | `false` | Delete the downloaded installer after use |

To offer GitHub as a login option in Keycloak, define `github_oauth_client_id` and `github_oauth_client_secret`. Do not commit the secret.
