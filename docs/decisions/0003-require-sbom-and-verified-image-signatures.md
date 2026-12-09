# 0003. Require an SBOM and verified image signatures

Status: accepted

## Context

The container image is the unit that reaches the cluster. Without a software bill of materials (SBOM), a new vulnerability disclosure cannot be matched quickly to the images that are running. Without a signature check, the cluster cannot confirm that an image came from the approved pipeline, so a tampered or replaced image can be deployed.

## Options considered

1. **Registry access control only.** Simple, but a user with push rights, or a compromised pipeline, can still publish an image that the cluster accepts.
2. **Add SBOM and signature criteria, verified with open-source tools.** Syft generates SBOMs in SPDX or CycloneDX. cosign signs and verifies images. Kubescape checks signatures in a scan, and Kyverno can enforce verification at admission.
3. **Require SLSA Build Level 3 now.** The strongest option, but it needs a hardened, isolated build platform that most teams do not have yet.

## Decision

Use option 2:

- `IMG-05`: every deployed image has an SBOM in SPDX or CycloneDX, generated during the build and attached to the image.
- `IMG-06`: every image is signed, and the signature is verified before the image is admitted to the cluster.

Build provenance under SLSA is deferred to a later criterion. It can be added once the build platform supports it.

## Consequences

- The build needs a signing identity. Keyless signing with an OIDC identity is preferred over long-lived keys.
- An SBOM must be regenerated whenever the image changes. A rebuild produces a new SBOM and signature.
- Admission verification needs a policy engine. Kyverno is the planned tool, and its rules belong in `k8s-policy-as-code`.
- SLSA Build Level 3 is not required yet. A future criterion can raise the bar when the build platform supports it.
