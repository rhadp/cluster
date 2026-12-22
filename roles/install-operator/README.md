# install-operator

Installs an operator from the OpenShift catalog and waits until it is running. The other roles in this repository use it for cert-manager, Keycloak, GitOps, Pipelines and OpenShift Virtualization.

```yaml
- name: install the Pipelines operator
  include_role:
    name: roles/install-operator
  vars:
    operator_name: "openshift-pipelines-operator-rh"
    operator_subscription_name: "openshift-pipelines-operator"
```

All variables and defaults are described in [Architecture](../../docs/architecture.md#the-install-operator-role).
