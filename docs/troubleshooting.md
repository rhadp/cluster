# Troubleshooting

Known problems and how to fix them. Examples use `<cluster_name>-<cloud>` for the cluster ID, for example `rhas-aws`.

- [Login loop after restarting a new cluster](#login-loop-after-restarting-a-new-cluster)
- [`Unauthorized` errors after a successful login](#unauthorized-errors-after-a-successful-login)
- [Cloud resources remain after `destroy.sh`](#cloud-resources-remain-after-destroysh)
- [Additional AWS workers do not appear](#additional-aws-workers-do-not-appear)
- [The OpenShift installer does not start](#the-openshift-installer-does-not-start)

## Login loop after restarting a new cluster

This happens when a cluster is shut down within about 24 hours of its creation and then restarted. Approving the pending node certificates fixes it.

### Symptoms

- Logging in to the web console (htpasswd or Keycloak) succeeds at the
  password prompt, but the browser bounces straight back to
  `oauth-openshift.apps.<cluster>/oauth/authorize?...` with a new `state`.
- `oc login` fails as well.
- The admin kubeconfig still works:
  `export KUBECONFIG=~/.openshift/<cluster_name>-<cloud>/auth/kubeconfig`
  (user `system:admin`).

### Diagnosis

- `oc get nodes`: one control-plane node is `NotReady`
  (`Kubelet stopped posting node status`) even though the cloud instance is
  running. Its last heartbeat matches the time the cluster was shut down.
- `oc get co`: `authentication` and `openshift-apiserver` are
  `Available=False` (`"oauth.openshift.io.v1" is not ready ... 503`). `etcd`,
  `kube-apiserver` and others are degraded because the master is not ready.
- Replacement `apiserver` / `oauth-openshift` pods are `Pending`. They have
  to run on a control-plane node and each needs a different one.
- `oc get csr`: several `kubernetes.io/kube-apiserver-client-kubelet` CSRs
  stay `Pending` (a new one about every 15 min). Decode one to confirm it
  belongs to the dead node:

  ```bash
  oc get csr <name> -o jsonpath='{.spec.request}' | base64 -d | openssl req -noout -subject
  # subject=O=system:nodes, CN=system:node:<dead-node>
  ```

- Console logs show `oauth success`. After that, token checks against
  `user.openshift.io` time out or return `Unauthorized`, so the console
  drops the session and redirects back to login.

### Root cause

The cluster was shut down within its first ~24h, before the kubelets swapped
their short-lived first client certificates for long-lived ones. On restart,
the node's client certificate had expired, so the kubelet fell back to
bootstrap CSRs. The machine-approver does not auto-approve those for a node
that already exists. The control-plane node stays offline, the oauth and
openshift API servers lose a member, and token checks fail.

### Fix

Approve the pending CSRs. The serving-cert CSRs that follow are usually
approved automatically. If not, approve them the same way.

```bash
export KUBECONFIG=~/.openshift/<cluster_name>-<cloud>/auth/kubeconfig
oc get csr --no-headers | awk '$NF=="Pending"{print $1}' | xargs oc adm certificate approve
# after ~1 min, check for follow-up serving CSRs and repeat if needed
oc get csr | grep Pending
oc get nodes -w   # node should go Ready
oc get co         # wait until all operators are Available, not Progressing/Degraded
```

The node returned to `Ready` within a few minutes. The pending pods were
scheduled and `kube-apiserver` rolled out a new revision. Retry login once
`authentication` reports `Available=True`.

Repeat the fix after any restart while the cluster is less than about 24 hours old.

## `Unauthorized` errors after a successful login

### Symptoms

`oc login` succeeds, but some of the commands that follow fail with
`error: You must be logged in to the server (Unauthorized)`.

### Root cause

`kube-apiserver` is rolling out a new revision, for example after the login
loop fix above. It restarts on one control-plane node at a time. A restarting
instance can receive requests before it is ready to check tokens, so a few
requests fail. In one test, 1 of 20 `oc whoami` calls failed. The token is
valid.

### Fix

Rerun the command. There is no need to log in again. The errors stop when
`oc get co kube-apiserver` no longer reports `Progressing`.

To avoid token checks altogether, use the administrator certificate. `oc login`
with the installer kubeconfig makes a token context current; switch back with
`oc config use-context admin`, or add `--context admin` to a single command.

## Cloud resources remain after `destroy.sh`

### Symptoms

The output of `destroy.sh` contains a failed `destroy the openshift cluster`
task marked `...ignoring`, and the cloud console still shows machines, load
balancers or DNS records of the cluster.

### Root cause

`destroy.sh` deletes the local installer state even if the installer failed.
Running it again cannot find the cluster.

### Fix

If you have a copy of the state directory, restore it and run the script again:

```bash
cp -R ~/rhas-aws-backup ~/.openshift/rhas-aws
./destroy.sh
```

Without a copy, delete the resources in the cloud console. On AWS they carry
the tag `kubernetes.io/cluster/<cluster_name>-<random suffix>`.

## Additional AWS workers do not appear

### Symptoms

`CLUSTER_ARM_NODES` or `CLUSTER_BAREMETAL_NODES` is `true`, but the nodes never
join. With bare-metal nodes, the installation waits for up to an hour and then
fails.

### Diagnosis

```bash
oc get machines -n openshift-machine-api
oc describe machine <name> -n openshift-machine-api
```

### Fix

If the machine reports an invalid image, the configured image does not exist in
your region. The defaults are for `eu-central-1`. Set `aws_arm_ami_id` and
`aws_metal_ami_id` as described in
[Additional worker nodes](configuration.md#additional-worker-nodes-aws).

If it reports insufficient capacity or an exceeded quota, request more quota or
choose another machine type.

## The OpenShift installer does not start

### Symptoms

The `create cluster` task fails with `cannot execute binary file` or
`Exec format error`.

### Root cause

The downloaded installer is for another platform. The default is an Apple
Silicon Mac.

### Fix

Set `INSTALLER_ARCHITECTURE` as described in
[Your machine](configuration.md#your-machine). Then delete the old download,
which would otherwise be reused:

```bash
rm bin/openshift-install-*
```
