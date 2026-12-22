# Architecture

The repository is a set of Ansible roles that run on your machine. They call the OpenShift installer to create a cluster, then configure it through the Kubernetes API.

- [How a run works](#how-a-run-works)
- [Installation stages](#installation-stages)
- [Authentication](#authentication)
- [Certificates](#certificates)
- [GitOps](#gitops)
- [Node labels](#node-labels)
- [Local state](#local-state)
- [The `install-operator` role](#the-install-operator-role)
- [Limitations](#limitations)

## How a run works

Each script exports the settings file as environment variables and runs a playbook with two inventory files:

- `inventory/main.yml` maps the environment variables to Ansible variables and sets their defaults.
- `inventory/arch-<topology>-<cloud>.yml` holds the values that depend on topology and cloud, such as the storage class. The script picks it from `CLUSTER_TOPOLOGY` and `CLOUD_PROVIDER`.

All plays run on `localhost`. Nothing connects to the nodes over SSH.

## Installation stages

`install.yml` runs these roles in order. The order matters: Keycloak logins need trusted certificates, and the certificates need a running cluster.

| Stage | Role | Result |
|---|---|---|
| 1 | `gather-cluster-facts` | Sets the cluster ID and file paths. Reads the DNS zone if a cluster exists. |
| 2 | `installer-binary` | Downloads the matching `openshift-install` to `bin/`, unless it is there |
| 3 | `create-cluster` | Generates an SSH key and `install-config.yaml`, creates the cluster, labels the nodes |
| 4 | `gather-cluster-facts` | Runs again to read the DNS zone of the new cluster |
| 5 | `setup-worker-nodes-aws` | Adds arm64 and bare-metal workers and OpenShift Virtualization, if enabled. AWS only. |
| 6 | `setup-cert-manager` | Installs cert-manager and replaces the ingress certificate |
| 7 | `setup-auth` | Creates groups, installs Keycloak, configures login, removes `kubeadmin` |
| 8 | `finish-setup` | Installs GitOps and Pipelines, creates the default Argo CD application |

`destroy.yml` runs `gather-cluster-facts`, `installer-binary` and `destroy-cluster`. `info.yml` runs `gather-cluster-facts` and prints the console address.

Several stages use fixed pauses, 22 minutes in total, to let services settle.

## Authentication

OpenShift offers two login options:

- **OpenShift** checks a password file with two accounts, the administrator and `nobody`. It works when Keycloak is down.
- **AutomotiveSuite** uses OpenID Connect with the Keycloak realm `openshift`. OpenShift takes group membership from the `groups` claim.

Keycloak runs in the `keycloak` namespace with a PostgreSQL database on a 10 GiB volume. Its address is `https://keycloak-keycloak.apps.<cluster>.<domain>`, and the console's application menu links to it.

The realm allows self-registration without email verification. New users join `platform-users` and `jumpstarter-users`. To close registration, turn off **User registration** in the realm settings of the Keycloak administration console.

These OpenShift groups are created:

| Group | Purpose |
|---|---|
| `cluster-admins` | Has the `cluster-admin` role. Contains the administrator. |
| `platform-admins` | RHAS administrators. Contains the administrator. |
| `platform-users` | RHAS users. May view cluster status and create projects. |
| `jumpstarter-admins`, `jumpstarter-users` | Reserved for Jumpstarter |

The default Argo CD application grants further roles to `platform-admins` and `platform-users`.

## Certificates

cert-manager requests a certificate for `apps.<cluster>.<domain>` and `*.apps.<cluster>.<domain>` from Let's Encrypt. It proves domain ownership with a DNS record in Route 53 or Cloud DNS, using the cloud credentials from the settings file. The default ingress controller serves the certificate, which covers the console, Keycloak and all applications.

The API endpoint, `api.<cluster>.<domain>`, keeps the certificate that OpenShift generated.

The `openshift-routes` Helm chart is installed too, so that individual routes can request their own certificates through annotations.

## GitOps

`finish-setup` creates an Argo CD project named `rhas` and one application, `ep-defaults`. The application syncs `manifests/defaults` from [rhadp/manifests](https://github.com/rhadp/manifests): namespaces, cluster roles and role bindings. Self-healing is on, so Argo CD reverts manual changes to these resources.

The `rhas` project allows any source repository, namespace and resource type, so grant the right to create applications in it only to administrators.

## Node labels

RHAS components use labels to choose nodes. `<prefix>` is `RHAS_PLATFORM_PREFIX`, by default `auto`.

| Label | Applied to |
|---|---|
| `<prefix>.node-role/infra=true` | Initial workers; control plane nodes in a compact cluster |
| `<prefix>.node-role/builder=true` | arm64 nodes that run applications |
| `<prefix>.node-role/metal=true` | Bare-metal workers |
| `<prefix>.node-role/virt` | `true` on bare-metal workers, `false` on additional arm64 workers |
| `aib=true` | Initial arm64 nodes that run applications |

In a compact cluster with a bare-metal worker, the other nodes are set to `builder=false` so that builds run on bare metal.

## Local state

Files are stored under `<cluster name>-<cloud>`; [`install.sh`](cli.md#installsh) lists them. The OpenShift installer can only delete a cluster with the state in `~/.openshift/<cluster name>-<cloud>/`, and the repository keeps no other copy.

During a run, `bin/.env-<cluster name>-<cloud>.sh` holds the cloud credentials for the installer. It is removed after a successful installation. A failed run leaves it behind; Git ignores it.

## The `install-operator` role

The other roles use `install-operator` to install operators from the OpenShift catalog. It creates the namespace, optionally an `OperatorGroup`, and the `Subscription`, then waits up to 10 minutes for the operator's deployment. It does not uninstall operators.

```yaml
- name: install the GitOps operator
  include_role:
    name: roles/install-operator
  vars:
    operator_name: "openshift-gitops-operator"
    operator_subscription_name: "openshift-gitops-operator"
    operator_namespace: "openshift-gitops-operator"
    operator_group_name: "openshift-gitops-operator"
    create_operator_group: true
```

| Variable | Default | Description |
|---|---|---|
| `operator_name` | required | Package name in the catalog |
| `operator_subscription_name` | required | Name of the `Subscription` |
| `local_kubeconfig_file` | required | Kubeconfig path, set by `gather-cluster-facts` |
| `operator_namespace` | `openshift-operators` | Namespace to install into |
| `create_operator_namespace` | `true` | Create the namespace |
| `create_operator_group` | `false` | Create an `OperatorGroup`. Needed outside `openshift-operators`. |
| `operator_group_name` | none | Name of the `OperatorGroup`. Required if one is created. |
| `manage_all_namespaces` | `true` | Watch all namespaces instead of only `operator_namespace` |
| `operator_deployment_name` | from the operator | Deployment to wait for |
| `wait_for_operator` | `true` | Wait until the deployment is available |
| `subscription_channel` | `latest` | Update channel |
| `subscription_starting_csv` | empty | First version to install |
| `install_plan_approval` | `Automatic` | `Automatic` or `Manual`. With `Manual`, approve the install plan yourself while the role waits. |
| `source` | `redhat-operators` | Catalog |
| `source_namespace` | `openshift-marketplace` | Namespace of the catalog |

With `Automatic` approval, operators update themselves within their channel. The starting version is not a permanent pin.

## Limitations

- Azure is not supported. Some roles contain Azure templates, but there are no Azure inventory files or credential settings.
- Additional arm64 and bare-metal workers are available on AWS only.
- An installation cannot be resumed, and settings cannot be reapplied to a running cluster.
