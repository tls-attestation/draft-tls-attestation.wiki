## Rationale

Using attestation results (AR) as credentials has scalability and performance advantages over using evidence.

In fact, compared to evidence in "background-check" mode, an AR "passport" credential signed by a trusted Verifier can be reused over multiple interactions (in particular, TLS handshakes).

For that reason, it is important that we enable exchanging AR alongside attestation evidence in attested TLS.

## Design

_Very rough, to be (massively) refined_

* A sender that can process AR must include a list of trusted verifiers (e.g., using SKI)
* If there is a match, the receiver sends an AR signed by one of the verifiers trusted by the peer.

```mermaid
sequenceDiagram
  participant V
  participant A
  participant RP

  A->>V: evidence{PAT, KAT}
  V->>A: AR_V(evidence{PAT, KAT})
  loop TLS handshake  
    RP->>A: ..., trusted_verifiers(V, W, X)
    A->>RP: attestation_result(AR_V(evidence{PAT, KAT}))
    RP->>RP: verify AR_V, verify HS signature, ...
  end
```
