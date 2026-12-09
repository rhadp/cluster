# Cluster Operations

Temporary collection of fixes and manual operations performed on clusters.

## Login loop after restarting a young cluster (pending kubelet CSRs)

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

#### Intermittent `Unauthorized` during the kube-apiserver rollout

After the node returns, `kube-apiserver` rolls out a new revision across the
masters one at a time (`oc get co kube-apiserver` shows
`NodeInstallerProgressing: N nodes are at revision X`). Until it finishes,
`oc login` / `oc login --web` can succeed and the next command still fail
with `error: You must be logged in to the server (Unauthorized)`.

The token is valid. A restarting apiserver instance is briefly reachable
through the API load balancer before its token check is ready, so a few
requests fail during each restart (in one test, 1 of 20 `oc whoami` calls
failed). Rerun the command; there is no need to log in again. This stops
once `kube-apiserver` is no longer `Progressing`.

`oc login` with the installer kubeconfig
(`~/.openshift/<cluster_name>-<cloud>/auth/kubeconfig`) adds a token context
and makes it current. To get back to the `system:admin` client certificate,
which doesn't depend on OAuth, use `oc ... --context admin` or
`oc config use-context admin`.

Repeat this after any restart while the cluster is less than ~24h old.
