```yaml
id: noteworthy-repository-products
type: noteworthy
title: Decision — either Nexus or Artifactory at every repository position; optional intake screen; Fulcio hosted by the Linux Foundation
status: active
review: accepted
summary:
  origin: machine
  pinned: true
  updatedAt: 2026-12-27T00:00:00Z
provenance:
  conversationId: konspekt-delivery-map
  timestamp: 2026-12-27T00:00:00Z
createdAt: 2026-12-27T00:00:00Z
updatedAt: 2026-12-27T00:00:00Z
```
# Decision: either repository product, an optional intake screen, and Fulcio hosting

**Decision.** Three siting questions are settled together, because all three
came from drawing every store on one map.

1. **Either product, everywhere.** The alliance artifact store, the bank's
   quarantine registry, the OCI bundle store and the golden repo each work with
   Sonatype Nexus Repository or JFrog Artifactory. The design names no preferred
   product. Harbor (quarantine, bundle store) and zot (bundle store) stay valid
   where the topology already listed them.
2. **An intake screen may precede quarantine.** A bank that runs Sonatype
   Repository Firewall or JFrog Curation places it between the alliance artifact
   store and quarantine. It is optional, and no admission rule reads its result.
3. **The Linux Foundation hosts Fulcio.** This closes the UNDECIDED marker on
   Fulcio siting in `artifact-deployment-topology` §3.

**Why either product.** Members already run one or the other, and
`noteworthy-interop-stance` commits the design to the tools a bank already has.
Naming one would make a purchasing decision a condition of adoption.

**What the bundle store requires.** `noteworthy-bundle-format` attaches the
attestation set as OCI referrers, so the registry must implement the OCI 1.1
Referrers API. Checked against vendor documentation on 2026-12-27:

| Product | Referrers API |
|---|---|
| Nexus Repository | yes, in the native OCI repository format introduced in 3.94.0 (July 2026), Community and Pro |
| Artifactory | yes; the vendor announced OCI 1.1 conformance in September 2024 |

A bank on Nexus older than 3.94.0 upgrades before using it as the bundle store.
The quarantine and golden positions hold ecosystem-native packages and do not
have this requirement.

**Why the intake screen carries no authority.** Its verdict rests on live vendor
intelligence, which a regulator cannot replay from the bundle. It can block a
package early. Passing it contributes nothing to admission.

**Rejected: naming one reference product.** Simpler to document, and it would
exclude members on the other product.

**Rejected: making the intake screen mandatory.** Members without a licence could
not adopt, and all sixteen rules are decidable without it.

**Binds:** §3, §5 and §7 of `artifact-deployment-topology`.
**Open:**
1. Whether "hosted by the Linux Foundation" means the public Sigstore instance or
   a dedicated one. This affects embargo handling: a public instance records
   certificate issuance in a public log.
2. Whether a mirror from one product to the other preserves referrers. Untested.
