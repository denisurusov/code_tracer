```yaml
provenance:
  conversationId: finos-osera-project-lookup
  timestamp: 2026-07-16T00:00:00Z
review: accepted
```
# Edges

Single typed edge table (konspekt serialization v1). `from` / `to` are
`type:id`. `provenance` and `review` are the file-level defaults above.
`weight` is meaningful only for `relates`. Edge kinds: `decomposes`,
`mentions`, `relates`, `produces`, `notes`, `marks`, `supersedes`.

| id | kind | from | to | weight |
|----|------|------|----|--------|
| e-dec-gate-ingest | decomposes | node:goal-admission-gate | node:investigation-ingest-classes | |
| e-dec-gate-thegate | decomposes | node:goal-admission-gate | node:goal-the-gate | |
| e-dec-gate-domains | decomposes | node:goal-admission-gate | node:investigation-domain-map | |
| e-dec-thegate-compiler | decomposes | node:goal-the-gate | node:task-layout-compiler | |
| e-dec-thegate-rego | decomposes | node:goal-the-gate | node:task-rego-policy | |
| e-dec-thegate-resolver | decomposes | node:goal-the-gate | node:task-attestation-resolver | |
| e-dec-thegate-harness | decomposes | node:goal-the-gate | node:task-acceptance-harness | |
| e-dec-thegate-tracker | decomposes | node:goal-the-gate | node:task-exposure-tracker | |
| e-prod-gate-arch | produces | node:goal-admission-gate | artifact:artifact-architecture | |
| e-mark-kickoff-gate | marks | waypoint:waypoint-kickoff | node:goal-admission-gate | |
| e-mark-kickoff-arch | marks | waypoint:waypoint-kickoff | artifact:artifact-architecture | |
| e-prod-gate-lifecycle | produces | node:goal-admission-gate | artifact:artifact-product-lifecycle | |
| e-rel-arch-lifecycle | relates | artifact:artifact-architecture | artifact:artifact-product-lifecycle | 0.9 |
| e-prod-gate-datamodel | produces | node:goal-admission-gate | artifact:artifact-data-model | |
| e-rel-lifecycle-datamodel | relates | artifact:artifact-product-lifecycle | artifact:artifact-data-model | 0.95 |
| e-rel-arch-datamodel | relates | artifact:artifact-architecture | artifact:artifact-data-model | 0.85 |
| e-prod-gate-purl | produces | node:goal-admission-gate | noteworthy:noteworthy-purl-namespace | |
| e-notes-purl-datamodel | notes | noteworthy:noteworthy-purl-namespace | artifact:artifact-data-model | |
| e-notes-purl-arch | notes | noteworthy:noteworthy-purl-namespace | artifact:artifact-architecture | |
| e-prod-gate-sbom | produces | node:goal-admission-gate | noteworthy:noteworthy-sbom-format | |
| e-notes-sbom-datamodel | notes | noteworthy:noteworthy-sbom-format | artifact:artifact-data-model | |
| e-notes-sbom-arch | notes | noteworthy:noteworthy-sbom-format | artifact:artifact-architecture | |
| e-prod-gate-candkey | produces | node:goal-admission-gate | noteworthy:noteworthy-candidate-key | |
| e-notes-candkey-datamodel | notes | noteworthy:noteworthy-candidate-key | artifact:artifact-data-model | |
| e-prod-gate-ledger | produces | node:goal-admission-gate | noteworthy:noteworthy-ledger-substrate | |
| e-notes-ledger-datamodel | notes | noteworthy:noteworthy-ledger-substrate | artifact:artifact-data-model | |
| e-notes-ledger-arch | notes | noteworthy:noteworthy-ledger-substrate | artifact:artifact-architecture | |
| e-dec-gate-ri | decomposes | node:goal-admission-gate | node:goal-reference-implementation | |
| e-dec-ri-fixtures | decomposes | node:goal-reference-implementation | node:task-fixtures | |
| e-dec-ri-ui | decomposes | node:goal-reference-implementation | node:task-lifecycle-ui | |
| e-rel-ri-thegate | relates | node:goal-reference-implementation | node:goal-the-gate | 0.9 |
| e-prod-ri-artifact | produces | node:goal-reference-implementation | artifact:artifact-reference-implementation | |
| e-prod-ri-stack | produces | node:goal-reference-implementation | noteworthy:noteworthy-ri-stack | |
| e-rel-riart-arch | relates | artifact:artifact-reference-implementation | artifact:artifact-architecture | 0.85 |
| e-notes-ristack-arch | notes | noteworthy:noteworthy-ri-stack | artifact:artifact-architecture | |
| e-notes-ristack-riart | notes | noteworthy:noteworthy-ri-stack | artifact:artifact-reference-implementation | |
| e-rel-fixspec-fixtures | relates | artifact:artifact-ri-fixtures-spec | node:task-fixtures | 0.95 |
| e-rel-fixspec-riart | relates | artifact:artifact-ri-fixtures-spec | artifact:artifact-reference-implementation | 0.85 |
| e-prod-gate-referent | produces | node:goal-admission-gate | noteworthy:noteworthy-referent-binding | |
| e-notes-referent-fixspec | notes | noteworthy:noteworthy-referent-binding | artifact:artifact-ri-fixtures-spec | |
| e-notes-referent-arch | notes | noteworthy:noteworthy-referent-binding | artifact:artifact-architecture | |
| e-dec-ri-mockup | decomposes | node:goal-reference-implementation | node:task-lifecycle-mockup | |
| e-prod-gate-conformance | produces | node:goal-admission-gate | noteworthy:noteworthy-conformance-binary | |
| e-notes-conformance-arch | notes | noteworthy:noteworthy-conformance-binary | artifact:artifact-architecture | |
| e-dec-gate-issuer | decomposes | node:goal-admission-gate | node:goal-issuer-side | |
| e-dec-issuer-authoring | decomposes | node:goal-issuer-side | node:task-contract-authoring | |
| e-dec-issuer-issuance | decomposes | node:goal-issuer-side | node:task-contract-issuance | |
| e-dec-issuer-registry | decomposes | node:goal-issuer-side | node:task-verifier-registry | |
| e-rel-issuer-compiler | relates | node:goal-issuer-side | node:task-layout-compiler | 0.9 |
| e-prod-issuer-contractlc | produces | node:goal-issuer-side | artifact:artifact-contract-lifecycle | |
| e-rel-contractlc-lifecycle | relates | artifact:artifact-contract-lifecycle | artifact:artifact-product-lifecycle | 0.95 |
| e-rel-contractlc-arch | relates | artifact:artifact-contract-lifecycle | artifact:artifact-architecture | 0.85 |
| e-rel-contractlc-datamodel | relates | artifact:artifact-contract-lifecycle | artifact:artifact-data-model | 0.8 |
| e-rel-contractlc-issuance | relates | artifact:artifact-contract-lifecycle | node:task-contract-issuance | 0.9 |
| e-prod-issuer-twosited | produces | node:goal-issuer-side | noteworthy:noteworthy-two-sited-scope | |
| e-notes-twosited-arch | notes | noteworthy:noteworthy-two-sited-scope | artifact:artifact-architecture | |
| e-prod-issuer-compiler | produces | node:goal-issuer-side | noteworthy:noteworthy-compiler-siting | |
| e-notes-compiler-arch | notes | noteworthy:noteworthy-compiler-siting | artifact:artifact-architecture | |
| e-notes-compiler-task | notes | noteworthy:noteworthy-compiler-siting | node:task-layout-compiler | |
| e-prod-issuer-trustroot | produces | node:goal-issuer-side | noteworthy:noteworthy-trust-root-ownership | |
| e-notes-trustroot-arch | notes | noteworthy:noteworthy-trust-root-ownership | artifact:artifact-architecture | |
| e-notes-trustroot-datamodel | notes | noteworthy:noteworthy-trust-root-ownership | artifact:artifact-data-model | |
| e-notes-trustroot-registry | notes | noteworthy:noteworthy-trust-root-ownership | node:task-verifier-registry | |
| e-prod-issuer-threshold | produces | node:goal-issuer-side | noteworthy:noteworthy-threshold-everywhere | |
| e-notes-threshold-arch | notes | noteworthy:noteworthy-threshold-everywhere | artifact:artifact-architecture | |
| e-rel-threshold-ledger | relates | noteworthy:noteworthy-threshold-everywhere | noteworthy:noteworthy-ledger-substrate | 0.8 |
| e-notes-conformance-contractlc | notes | noteworthy:noteworthy-conformance-binary | artifact:artifact-contract-lifecycle | |
| e-notes-conformance-authoring | notes | noteworthy:noteworthy-conformance-binary | node:task-contract-authoring | |
| e-prod-gate-bundle | produces | node:goal-admission-gate | artifact:artifact-evidence-bundle | |
| e-rel-bundle-arch | relates | artifact:artifact-evidence-bundle | artifact:artifact-architecture | 0.9 |
| e-rel-bundle-datamodel | relates | artifact:artifact-evidence-bundle | artifact:artifact-data-model | 0.85 |
| e-rel-bundle-lifecycle | relates | artifact:artifact-evidence-bundle | artifact:artifact-product-lifecycle | 0.8 |
| e-rel-bundle-resolver | relates | artifact:artifact-evidence-bundle | node:task-attestation-resolver | 0.9 |
| e-notes-twosited-bundle | notes | noteworthy:noteworthy-two-sited-scope | artifact:artifact-evidence-bundle | |
| e-notes-trustroot-bundle | notes | noteworthy:noteworthy-trust-root-ownership | artifact:artifact-evidence-bundle | |
| e-prod-issuer-governance | produces | node:goal-issuer-side | noteworthy:noteworthy-governance-modes | |
| e-notes-governance-arch | notes | noteworthy:noteworthy-governance-modes | artifact:artifact-architecture | |
| e-notes-governance-contractlc | notes | noteworthy:noteworthy-governance-modes | artifact:artifact-contract-lifecycle | |
| e-notes-governance-datamodel | notes | noteworthy:noteworthy-governance-modes | artifact:artifact-data-model | |
| e-prod-issuer-translog | produces | node:goal-issuer-side | noteworthy:noteworthy-transparency-log | |
| e-notes-translog-bundle | notes | noteworthy:noteworthy-transparency-log | artifact:artifact-evidence-bundle | |
| e-notes-translog-arch | notes | noteworthy:noteworthy-transparency-log | artifact:artifact-architecture | |
| e-prod-gate-bundlefmt | produces | node:goal-admission-gate | noteworthy:noteworthy-bundle-format | |
| e-notes-bundlefmt-bundle | notes | noteworthy:noteworthy-bundle-format | artifact:artifact-evidence-bundle | |
| e-prod-gate-authform | produces | node:goal-admission-gate | noteworthy:noteworthy-authoritative-form | |
| e-notes-authform-arch | notes | noteworthy:noteworthy-authoritative-form | artifact:artifact-architecture | |
| e-rel-authform-sbom | relates | noteworthy:noteworthy-authoritative-form | noteworthy:noteworthy-sbom-format | 0.8 |
| e-prod-gate-freshness | produces | node:goal-admission-gate | noteworthy:noteworthy-bundle-freshness | |
| e-notes-freshness-bundle | notes | noteworthy:noteworthy-bundle-freshness | artifact:artifact-evidence-bundle | |
| e-notes-freshness-arch | notes | noteworthy:noteworthy-bundle-freshness | artifact:artifact-architecture | |
| e-prod-gate-revocation | produces | node:goal-admission-gate | noteworthy:noteworthy-revocation-semantics | |
| e-notes-revocation-datamodel | notes | noteworthy:noteworthy-revocation-semantics | artifact:artifact-data-model | |
| e-notes-revocation-arch | notes | noteworthy:noteworthy-revocation-semantics | artifact:artifact-architecture | |
| e-rel-revocation-trustroot | relates | noteworthy:noteworthy-revocation-semantics | noteworthy:noteworthy-trust-root-ownership | 0.9 |
| e-prod-issuer-quorum | produces | node:goal-issuer-side | noteworthy:noteworthy-quorum-parameters | |
| e-notes-quorum-arch | notes | noteworthy:noteworthy-quorum-parameters | artifact:artifact-architecture | |
| e-notes-quorum-contractlc | notes | noteworthy:noteworthy-quorum-parameters | artifact:artifact-contract-lifecycle | |
| e-rel-quorum-threshold | relates | noteworthy:noteworthy-quorum-parameters | noteworthy:noteworthy-threshold-everywhere | 0.9 |
| e-prod-gate-topology | produces | node:goal-admission-gate | artifact:artifact-deployment-topology | |
| e-rel-topology-arch | relates | artifact:artifact-deployment-topology | artifact:artifact-architecture | 0.9 |
| e-rel-topology-bundle | relates | artifact:artifact-deployment-topology | artifact:artifact-evidence-bundle | 0.8 |
| e-prod-gate-ecosystem | produces | node:goal-admission-gate | noteworthy:noteworthy-ecosystem-generalization | |
| e-notes-ecosystem-arch | notes | noteworthy:noteworthy-ecosystem-generalization | artifact:artifact-architecture | |
| e-rel-ecosystem-purl | relates | noteworthy:noteworthy-ecosystem-generalization | noteworthy:noteworthy-purl-namespace | 0.95 |
| e-prod-gate-index | produces | node:goal-admission-gate | noteworthy:noteworthy-attestation-index | |
| e-notes-index-topology | notes | noteworthy:noteworthy-attestation-index | artifact:artifact-deployment-topology | |
| e-notes-index-resolver | notes | noteworthy:noteworthy-attestation-index | node:task-attestation-resolver | |
| e-rel-index-bundlefmt | relates | noteworthy:noteworthy-attestation-index | noteworthy:noteworthy-bundle-format | 0.9 |
| e-prod-gate-paper | produces | node:goal-admission-gate | artifact:artifact-paper-outline | |
| e-rel-paper-arch | relates | artifact:artifact-paper-outline | artifact:artifact-architecture | 0.85 |
| e-prod-gate-bundlesplit | produces | node:goal-admission-gate | noteworthy:noteworthy-bundle-split | |
| e-notes-bundlesplit-bundle | notes | noteworthy:noteworthy-bundle-split | artifact:artifact-evidence-bundle | |
| e-notes-bundlesplit-topology | notes | noteworthy:noteworthy-bundle-split | artifact:artifact-deployment-topology | |
| e-notes-bundlesplit-datamodel | notes | noteworthy:noteworthy-bundle-split | artifact:artifact-data-model | |
| e-notes-bundlesplit-resolver | notes | noteworthy:noteworthy-bundle-split | node:task-attestation-resolver | |
| e-rel-bundlesplit-freshness | relates | noteworthy:noteworthy-bundle-split | noteworthy:noteworthy-bundle-freshness | 0.95 |
| e-rel-bundlesplit-bundlefmt | relates | noteworthy:noteworthy-bundle-split | noteworthy:noteworthy-bundle-format | 0.9 |
| e-prod-gate-coremanifest | produces | node:goal-admission-gate | noteworthy:noteworthy-core-manifest | |
| e-notes-coremanifest-bundle | notes | noteworthy:noteworthy-core-manifest | artifact:artifact-evidence-bundle | |
| e-notes-coremanifest-topology | notes | noteworthy:noteworthy-core-manifest | artifact:artifact-deployment-topology | |
| e-notes-coremanifest-datamodel | notes | noteworthy:noteworthy-core-manifest | artifact:artifact-data-model | |
| e-rel-coremanifest-bundlesplit | relates | noteworthy:noteworthy-core-manifest | noteworthy:noteworthy-bundle-split | 0.95 |
| e-rel-coremanifest-bundlefmt | relates | noteworthy:noteworthy-core-manifest | noteworthy:noteworthy-bundle-format | 0.9 |
| e-rel-coremanifest-authform | relates | noteworthy:noteworthy-core-manifest | noteworthy:noteworthy-authoritative-form | 0.85 |
| e-prod-gate-nouns | produces | node:goal-admission-gate | noteworthy:noteworthy-lifecycle-nouns | |
| e-notes-nouns-lifecycle | notes | noteworthy:noteworthy-lifecycle-nouns | artifact:artifact-product-lifecycle | |
| e-notes-nouns-contractlc | notes | noteworthy:noteworthy-lifecycle-nouns | artifact:artifact-contract-lifecycle | |
| e-notes-nouns-datamodel | notes | noteworthy:noteworthy-lifecycle-nouns | artifact:artifact-data-model | |
| e-notes-nouns-arch | notes | noteworthy:noteworthy-lifecycle-nouns | artifact:artifact-architecture | |
| e-rel-nouns-candkey | relates | noteworthy:noteworthy-lifecycle-nouns | noteworthy:noteworthy-candidate-key | 0.95 |
| e-rel-nouns-governance | relates | noteworthy:noteworthy-lifecycle-nouns | noteworthy:noteworthy-governance-modes | 0.9 |
| e-rel-nouns-ecosystem | relates | noteworthy:noteworthy-lifecycle-nouns | noteworthy:noteworthy-ecosystem-generalization | 0.85 |
| e-notes-referent-bundle | notes | noteworthy:noteworthy-referent-binding | artifact:artifact-evidence-bundle | |
| e-prod-gate-inbound | produces | node:goal-admission-gate | noteworthy:noteworthy-inbound-asymmetry | |
| e-notes-inbound-arch | notes | noteworthy:noteworthy-inbound-asymmetry | artifact:artifact-architecture | |
| e-rel-inbound-paper | relates | noteworthy:noteworthy-inbound-asymmetry | artifact:artifact-paper-outline | 0.85 |
| e-prod-gate-recdigest | produces | node:goal-admission-gate | noteworthy:noteworthy-record-digest | |
| e-notes-recdigest-arch | notes | noteworthy:noteworthy-record-digest | artifact:artifact-architecture | |
| e-notes-recdigest-fixspec | notes | noteworthy:noteworthy-record-digest | artifact:artifact-ri-fixtures-spec | |
| e-notes-recdigest-bundle | notes | noteworthy:noteworthy-record-digest | artifact:artifact-evidence-bundle | |
| e-rel-recdigest-referent | relates | noteworthy:noteworthy-record-digest | noteworthy:noteworthy-referent-binding | 0.95 |
| e-prod-gate-interop | produces | node:goal-admission-gate | noteworthy:noteworthy-interop-stance | |
| e-notes-interop-arch | notes | noteworthy:noteworthy-interop-stance | artifact:artifact-architecture | |
| e-notes-interop-bundle | notes | noteworthy:noteworthy-interop-stance | artifact:artifact-evidence-bundle | |
| e-rel-interop-purl | relates | noteworthy:noteworthy-interop-stance | noteworthy:noteworthy-purl-namespace | 0.9 |
| e-rel-interop-ecosystem | relates | noteworthy:noteworthy-interop-stance | noteworthy:noteworthy-ecosystem-generalization | 0.85 |
| e-rel-interop-twosited | relates | noteworthy:noteworthy-interop-stance | noteworthy:noteworthy-two-sited-scope | 0.9 |
| e-prod-issuer-signerverify | produces | node:goal-issuer-side | noteworthy:noteworthy-signer-verification | |
| e-notes-signerverify-arch | notes | noteworthy:noteworthy-signer-verification | artifact:artifact-architecture | |
| e-notes-signerverify-contractlc | notes | noteworthy:noteworthy-signer-verification | artifact:artifact-contract-lifecycle | |
| e-sup-signerverify-quorum | supersedes | noteworthy:noteworthy-signer-verification | noteworthy:noteworthy-quorum-parameters | |
| e-rel-signerverify-governance | relates | noteworthy:noteworthy-signer-verification | noteworthy:noteworthy-governance-modes | 0.95 |
| e-rel-signerverify-revocation | relates | noteworthy:noteworthy-signer-verification | noteworthy:noteworthy-revocation-semantics | 0.85 |
| e-prod-gate-adoptrebuild | produces | node:goal-admission-gate | noteworthy:noteworthy-adoption-rebuild | |
| e-notes-adoptrebuild-arch | notes | noteworthy:noteworthy-adoption-rebuild | artifact:artifact-architecture | |
| e-notes-adoptrebuild-bundle | notes | noteworthy:noteworthy-adoption-rebuild | artifact:artifact-evidence-bundle | |
| e-notes-adoptrebuild-lifecycle | notes | noteworthy:noteworthy-adoption-rebuild | artifact:artifact-product-lifecycle | |
| e-notes-adoptrebuild-topology | notes | noteworthy:noteworthy-adoption-rebuild | artifact:artifact-deployment-topology | |
| e-rel-adoptrebuild-signerverify | relates | noteworthy:noteworthy-adoption-rebuild | noteworthy:noteworthy-signer-verification | 0.95 |
| e-rel-adoptrebuild-coremanifest | relates | noteworthy:noteworthy-adoption-rebuild | noteworthy:noteworthy-core-manifest | 0.9 |
| e-prod-gate-opmodel | produces | node:goal-admission-gate | artifact:artifact-operating-model | |
| e-rel-opmodel-issuer | relates | artifact:artifact-operating-model | node:goal-issuer-side | 0.9 |
| e-rel-opmodel-arch | relates | artifact:artifact-operating-model | artifact:artifact-architecture | 0.9 |
| e-rel-opmodel-contractlc | relates | artifact:artifact-operating-model | artifact:artifact-contract-lifecycle | 0.95 |
| e-rel-opmodel-lifecycle | relates | artifact:artifact-operating-model | artifact:artifact-product-lifecycle | 0.95 |
| e-rel-opmodel-bundle | relates | artifact:artifact-operating-model | artifact:artifact-evidence-bundle | 0.85 |
| e-rel-opmodel-topology | relates | artifact:artifact-operating-model | artifact:artifact-deployment-topology | 0.9 |
| e-rel-opmodel-datamodel | relates | artifact:artifact-operating-model | artifact:artifact-data-model | 0.8 |
| e-rel-opmodel-mockup | relates | artifact:artifact-operating-model | node:task-lifecycle-mockup | 0.8 |
| e-notes-signerverify-opmodel | notes | noteworthy:noteworthy-signer-verification | artifact:artifact-operating-model | |
| e-notes-adoptrebuild-opmodel | notes | noteworthy:noteworthy-adoption-rebuild | artifact:artifact-operating-model | |
| e-notes-governance-opmodel | notes | noteworthy:noteworthy-governance-modes | artifact:artifact-operating-model | |
| e-notes-trustroot-opmodel | notes | noteworthy:noteworthy-trust-root-ownership | artifact:artifact-operating-model | |
| e-prod-issuer-solodist | produces | node:goal-issuer-side | noteworthy:noteworthy-solo-distribution | |
| e-notes-solodist-arch | notes | noteworthy:noteworthy-solo-distribution | artifact:artifact-architecture | |
| e-notes-solodist-opmodel | notes | noteworthy:noteworthy-solo-distribution | artifact:artifact-operating-model | |
| e-notes-solodist-datamodel | notes | noteworthy:noteworthy-solo-distribution | artifact:artifact-data-model | |
| e-rel-solodist-governance | relates | noteworthy:noteworthy-solo-distribution | noteworthy:noteworthy-governance-modes | 0.95 |
| e-rel-solodist-trustroot | relates | noteworthy:noteworthy-solo-distribution | noteworthy:noteworthy-trust-root-ownership | 0.95 |
| e-rel-solodist-signerverify | relates | noteworthy:noteworthy-solo-distribution | noteworthy:noteworthy-signer-verification | 0.85 |
| e-prod-gate-successor | produces | node:goal-admission-gate | noteworthy:noteworthy-successor-project | |
| e-notes-successor-lifecycle | notes | noteworthy:noteworthy-successor-project | artifact:artifact-product-lifecycle | |
| e-notes-successor-contractlc | notes | noteworthy:noteworthy-successor-project | artifact:artifact-contract-lifecycle | |
| e-notes-successor-opmodel | notes | noteworthy:noteworthy-successor-project | artifact:artifact-operating-model | |
| e-rel-successor-nouns | relates | noteworthy:noteworthy-successor-project | noteworthy:noteworthy-lifecycle-nouns | 0.9 |
| e-rel-successor-candkey | relates | noteworthy:noteworthy-successor-project | noteworthy:noteworthy-candidate-key | 0.85 |
| e-prod-issuer-slparams | produces | node:goal-issuer-side | noteworthy:noteworthy-service-level-parameters | |
| e-notes-slparams-opmodel | notes | noteworthy:noteworthy-service-level-parameters | artifact:artifact-operating-model | |
| e-notes-slparams-lifecycle | notes | noteworthy:noteworthy-service-level-parameters | artifact:artifact-product-lifecycle | |
| e-rel-slparams-successor | relates | noteworthy:noteworthy-service-level-parameters | noteworthy:noteworthy-successor-project | 0.95 |
| e-rel-slparams-freshness | relates | noteworthy:noteworthy-service-level-parameters | noteworthy:noteworthy-bundle-freshness | 0.8 |
| e-prod-issuer-failvote | produces | node:goal-issuer-side | noteworthy:noteworthy-failure-vote | |
| e-notes-failvote-opmodel | notes | noteworthy:noteworthy-failure-vote | artifact:artifact-operating-model | |
| e-notes-failvote-contractlc | notes | noteworthy:noteworthy-failure-vote | artifact:artifact-contract-lifecycle | |
| e-rel-failvote-signerverify | relates | noteworthy:noteworthy-failure-vote | noteworthy:noteworthy-signer-verification | 0.9 |
| e-rel-failvote-conformance | relates | noteworthy:noteworthy-failure-vote | noteworthy:noteworthy-conformance-binary | 0.85 |
| e-prod-gate-repoproducts | produces | node:goal-admission-gate | noteworthy:noteworthy-repository-products | |
| e-notes-repoproducts-topology | notes | noteworthy:noteworthy-repository-products | artifact:artifact-deployment-topology | |
| e-rel-repoproducts-interop | relates | noteworthy:noteworthy-repository-products | noteworthy:noteworthy-interop-stance | 0.95 |
| e-rel-repoproducts-bundleformat | relates | noteworthy:noteworthy-repository-products | noteworthy:noteworthy-bundle-format | 0.85 |
| e-prod-gate-recordstores | produces | node:goal-admission-gate | noteworthy:noteworthy-bank-record-stores | |
| e-notes-recordstores-topology | notes | noteworthy:noteworthy-bank-record-stores | artifact:artifact-deployment-topology | |
| e-rel-recordstores-ledger | relates | noteworthy:noteworthy-bank-record-stores | noteworthy:noteworthy-ledger-substrate | 0.95 |
