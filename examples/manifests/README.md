# Test manifests for automated checks

This directory contains minimal Kubernetes manifests used to verify the manifest-level checks listed in [docs/standards-mapping.md](../../docs/standards-mapping.md).

- `good/`: compliant manifests (`pod-security.yaml`, `rbac-least-privilege.yaml`) that pass all checks.
- `bad/`: one manifest per criterion, each introducing a single misconfiguration so the corresponding check is confirmed to fail.

## How to run

### kube-linter (0.8.3)

```bash
CHECKS="latest-tag,run-as-non-root,privileged-container,privilege-escalation-container,no-read-only-root-fs,drop-net-raw-capability,host-network,host-pid,host-ipc,sensitive-host-mounts,docker-sock,unset-cpu-requirements,unset-memory-requirements,cluster-admin-role-binding,default-service-account,non-isolated-pod,env-var-secret"

# Good manifests (expected: 0 errors)
kube-linter lint --do-not-auto-add-defaults --include "$CHECKS" examples/manifests/good

# Bad manifests (expected: each file triggers its target check)
for f in examples/manifests/bad/*.yaml; do
  kube-linter lint --do-not-auto-add-defaults --include "$CHECKS" "$f"
done
```

### Kubescape (4.0.21, NSA framework)

```bash
# Good manifests (expected: 100% compliance, 0 failed resources)
kubescape scan framework nsa examples/manifests/good --compliance-threshold 100

# Bad manifests (expected: failures on the corresponding controls)
kubescape scan framework nsa examples/manifests/bad
```

## Observed results

Verified with `kube-linter 0.8.3` and `Kubescape 4.0.21` (NSA framework):

- `good/`: **0** `kube-linter` errors; **100%** Kubescape NSA compliance (0 failed resources across 5 resources).
- `bad/` check matrix:

| File | Criterion | `kube-linter` check triggered | Kubescape NSA control triggered |
|---|---|---|---|
| `img-03-latest-tag.yaml` | IMG-03 | `latest-tag` | — |
| `img-04-run-as-root.yaml` | IMG-04 | `run-as-non-root` | `C-0013` |
| `wl-01-privileged.yaml` | WL-01 | `privileged-container` | `C-0057` |
| `wl-02-priv-escalation.yaml` | WL-02 | `privilege-escalation-container` | `C-0016` |
| `wl-03-writable-rootfs.yaml` | WL-03 | `no-read-only-root-fs` | `C-0017` |
| `wl-04-capabilities.yaml` | WL-04 | `drop-net-raw-capability` | `C-0046` |
| `wl-05-host-access.yaml` | WL-05 | `host-network`, `host-pid`, `host-ipc`, `docker-sock` | `C-0038`, `C-0041` |
| `wl-06-no-limits.yaml` | WL-06 | `unset-cpu-requirements`, `unset-memory-requirements` | `C-0270`, `C-0271` |
| `iam-01-cluster-admin.yaml` | IAM-01 | `cluster-admin-role-binding` | — (RBAC evaluated at cluster scope) |
| `iam-02-default-sa.yaml` | IAM-02 | `default-service-account` | `C-0034` |
| `sec-01-secret-env.yaml` | SEC-01 | `env-var-secret` | `C-0012` |
