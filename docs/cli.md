# Commands

Three scripts manage the life of a cluster. Run them from the repository root.

- [Common behavior](#common-behavior)
- [`install.sh`](#installsh)
- [`info.sh`](#infosh)
- [`destroy.sh`](#destroysh)
- [Managing several clusters](#managing-several-clusters)

## Common behavior

```
./<script>.sh [settings-file]
```

`settings-file` is the name of a file in `inventory/secrets/`. The default is `.env`. Pass only the name, not a path:

```bash
./install.sh my-cluster.env
```

Each script activates `venv`, loads the settings file and runs the Ansible playbook of the same name. There are no other options; everything else is a [setting](configuration.md).

| Exit code | Meaning |
|---|---|
| `0` | The playbook finished |
| `1` | The settings file does not exist |
| Other | The exit code of `ansible-playbook` |

## `install.sh`

Creates a cluster and configures it. Takes 60 to 90 minutes.

The script always starts by creating a cluster. It cannot resume a failed run or apply changed settings to a running cluster. If creation fails, run `destroy.sh` before trying again.

It writes these files, where `<id>` is `<cluster name>-<cloud>`, for example `rhas-aws`:

| Path | Content |
|---|---|
| `~/.kube/<id>` | Administrator kubeconfig |
| `~/.openshift/<id>/` | Installer state. **`destroy.sh` needs it.** |
| `inventory/secrets/ssh/<id>` | SSH key pair for the nodes |
| `bin/openshift-install-*` | Installer, reused by later runs |

## `info.sh`

Prints the web console address. It changes nothing.

The address comes from your settings, so it is printed even if the cluster does not exist or cannot be reached.

## `destroy.sh`

Deletes the cluster, its cloud resources and the local files listed above, except the installer. It does not ask for confirmation.

**Check the output before you walk away.** If the OpenShift installer fails to delete the cluster, the script carries on, deletes the local state and exits with `0`. The remaining cloud resources then have to be removed by hand. To be safe, copy the state first:

```bash
cp -R ~/.openshift/rhas-aws ~/rhas-aws-backup
./destroy.sh
```

If the removal failed, see [Cloud resources remain after `destroy.sh`](troubleshooting.md#cloud-resources-remain-after-destroysh).

## Managing several clusters

Create one settings file per cluster and give each a different `RHAS_CLUSTER_NAME`:

```bash
./install.sh team-a.env
./install.sh team-b.env
./destroy.sh team-a.env
```

Local files are stored by cluster name and cloud. Two clusters with the same name on the same cloud overwrite each other's state, even if their domains differ.
