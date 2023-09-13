## Rationale

Using attestation results (AR) as credentials has scalability and performance advantages over using evidence.

In fact, compared to evidence in "background-check" mode, an AR "passport" credential signed by a trusted Verifier can be reused over multiple interactions (in particular, TLS handshakes).

For that reason, it is important that we enable exchanging AR alongside attestation evidence in attested TLS.

## Design

TODO(tho)

