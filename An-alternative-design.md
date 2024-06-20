In the following, _"attestation"_ is a shorthand for _"attestation about the handshake signing key (TIK)"_.

An "attestation about the TIK" means a trustworthy statement made by a root-of-trust that the TIK is held in a secure and confidential environment.  For example: a confidential computing workload, a secure enclave, an HSM.

# Negotiation

## Client

A client can, in one go, tell the server what it can provide (attestation offer) and what it expects (attestation solicit).

### What client can offer

The client makes an "attestation offer" as follows:

* I can give you attestation evidence
  * in one of these formats and nonce sizes
* I can give you attestation results
  * in one of these formats, signed by these verifiers

Formally:

```cddl
attestation-offer-CH = non-empty<{
  ? evidence: {
    formats-and-nonce-sizes: [ + ( media-type, [ + nonce-size ] ) ]
  }
  ? attestation-result: {
    formats-and-verifiers: [ + ( media-type, verifier-id ) ]
  }
}>
```

### What client expects

The client solicits the server as follows:

* I'd like attestation evidence from you
  * in one of these formats
  * using this nonce-seed (see binding)
* I'd like attestation results from you
  * in one of these formats
  * signed by these verifiers

Formally:

```cddl
attestation-solicit-CH = non-empty<{
  ? evidence: {
    formats: [ + media-type ]
    nonce-seed: bytes
  }
  ? attestation-result: {
    formats: [ + media-type ]
    verifiers: [ + verifier-id  ]
  }
}>
```

### Client Hello Extension Bundle

A single attestation extension bundles (optional) offer and solicit requests:

```cddl
attestation-CH = non-empty<{
  ? offer: attestation-offer-CH
  ? solicit: attestation-solicit-CH
}>
```

## Server

### What server picked from client's offer

The server replies selecting at most one among the choices offered by the client:

* Give me evidence
  * in this format
  * using this nonce-seed (see binder)

OR

* Give me attestation results
  * in this format
  * signed by this verifier

The server indicates that there is no match (i.e., it can't deal with any of the offered attestations) by returning an empty attestation-offer.

The server indicates it doesn't care about client evidence by not including the offer payload in the returned attestation extension.

Formally:

```cddl
attestation-offer-SH = {
  ? ( evidence: {
    format: media-type
    nonce: bytes
  } // attestation-result: {
    format: media-type
    verifier: verifier-id
  } )
}
```

### What the server chose among the client's requests

The server replies by selecting at most one among the requests made by the client:

* I will give you attestation evidence
  * in this format
  * (using the nonce that the client supplied)

OR

* I will give you attestation results
  * in this format
  * signed by this verifier

The server indicates that there is no match (i.e., it can't produce attestation in any of the requested formats) by returning an empty attestation-solicit.

Formally:

```cddl
attestation-solicit-SH = {
  ? ( evidence: {
    format: media-type
  } // attestation-result: {
    format: media-type
    verifier: verifier-id
  } )
}
```

### Server Hello Extension Bundle

Again, a single attestation extension bundles (optional) offer and solicit responses:

```cddl
attestation-SH = non-empty<{
  ? offer: attestation-offer-SH
  ? solicit: attestation-solicit-SH
}>
```

## Protocol sketch

Message flow for full TLS handshake including attestation.

PSK, RPK and certified keys are negotiated as per usual TLS 1.3.

When attestation is successfully negotiated, the party's signing key is also attested.

In such case a *new* message type `Attestation` which contains the negotiated attestation format is sent in flight 2 and/or 3.

The `Attestation` message is basically a CMW.

```
       Client                                              Server

Key  ^ ClientHello
Exch | + key_share*
     | + signature_algorithms*
     | + psk_key_exchange_modes*
     | + attestation*
     v + pre_shared_key*         -------->
                                                       ServerHello  ^ Key
                                                      + key_share*  | Exch
                                                 + pre_shared_key*  v
                                             {EncryptedExtensions}  ^  Server
                                                    + attestation   |  Params
                                             {CertificateRequest*}  v
                                                    {Attestation*}  ^
                                                    {Certificate*}  |
                                              {CertificateVerify*}  | Auth
                                                        {Finished}  v
                                 <--------     [Application Data*]
     ^ {Attestation*}
     | {Certificate*}
Auth | {CertificateVerify*}
     v {Finished}                -------->
       [Application Data]        <------->      [Application Data]

              +  Indicates noteworthy extensions sent in the
                 previously noted message.

              *  Indicates optional or situation-dependent
                 messages/extensions that are not always sent.

              {} Indicates messages protected using keys
                 derived from a [sender]_handshake_traffic_secret.

              [] Indicates messages protected using keys
                 derived from [sender]_application_traffic_secret_N.
```

# Binding

In order to tie **one** background check attestation session to **one** TLS handshake, the evidence produced by the attester must be cryptographically bound to the handshake. To contend with the limitation on user-provided data in attestation APIs, a new binder token must be created to allow the attester to produce evidence that is bound both to the challenge coming from the Verifier, and to the TLS handshake. The proposed binder token has the following form:

```
attestation_channel_binder = {
  &(nonce: 1) => bstr .size (8..64)
  &(channel_binder: 3) => bstr .size (16..64)
}
```

In this context, `nonce` is the challenge from the Verifier and `channel_binder` is a value tying the evidence to the handshake. The attester takes a hash (using the hash algorithm negotiated during handshake) of the `attestation_channel_binder` and uses that as the challenge when issuing attestation evidence.

The channel binder (`channel_binder`) is a value obtained through a new extension of the typical TLS handshake key schedule. It is computed using Derive-Secret from Master Secret, using the messages up to and including ServerHello as the Handshake Context, and with 'attestation-binder' as the label. Computation of this value using the notation from RFC8446 looks as follows:

```
channel_binder = Derive-Secret(Master Secret, "attestation-binder", ClientHello..ServerHello)
```
  
**NOTE:** An extension to the key schedule is required for computing 'channel_binder' due to shortcomings in the design of TLS exporters. Given the need for the binder to be unique to the current handshake, it must either incorporate a handshake secret or a transcript of the handshake which includes the entire key exchange. Thus, the guarantees of the Early Exporter are insufficient (as it only covers the ClientHello). At the same time, the binder is required before the Finished message, therefore the TLS-Exporter interface is not available for its generation.

## Invasive approach

We could add a new `handshake_exporter_secret` derivation:

```
                  [...]
                    |
                    v
     (EC)DHE --> HKDF-Extract = Handshake Secret
                    |
                  [...]
                    |
                    +-----> Derive-Secret(., "h exp master",
                    |                     ClientHello...ServerHello)
                    |              = handshake_exporter_secret
                    v
               Derive-Secret(., "derived", "")
                    |
                    v
                  [...]
```

And use it as a new exporter secret to derive the nonce used in the remote attestation session via `TLS-Exporter("attestation-binder", nonce-seed, nonce-size)`:

```
attestation_binder = 
    HKDF-Expand-Label(Derive-Secret(handshake_exporter_secret, "attestation-binder", ""),
                      "exporter", Hash(nonce-seed), nonce-sizelength)
```
