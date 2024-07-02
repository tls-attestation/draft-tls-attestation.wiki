# What is Transport Layer Security

To securely exchange data over the internet, two peers need to establish a secure communication channel.
This involves ensuring privacy and authenticity during the establishment process and safeguarding the confidentiality and integrity of the exchanged data using cryptographic methods.
For instance, when interacting with a bank online, it's crucial to verify the bank's identity and ensure that sensitive financial information remains confidential and unaltered.

The Transport Layer Security (TLS) protocol achieves this goal. It consists of two main components: the TLS handshake protocol, which sets up the secure channel, and the TLS record protocol, which uses the channel to transmit data securely.

## TLS Handshake

The TLS Handshake allows a client (the initiator of the protocol) to bootstrap a secure channel together with a server. The role of the handshake is to provision a shared cryptographic framework while verifying the identity and trustworthiness of the peers. Shown below is a sequence diagram of the protocol. The handshake enables the peers (through its messages):

* to negotiate details regarding the handshake and secure channel, e.g., encryption algorithms and protocols (ClientHello, ServerHello, EncryptedExtensions)
* to establish shared cryptographic material for encrypting and decrypting data (ClientHello, ServerHello, Finished)
* to authenticate each other (CertificateRequest, Certificate, CertificateVerify)

```mermaid
sequenceDiagram
    Client->>Server: ClientHello
    Server->>Client: ServerHello, EncryptedExtensions,<br/>CertificateRequest (optional), Certificate,<br/>CertificateVerify, Finished
    Client->>Server: Certificate (optional),<br/>CertificateVerify (optional), Finished
    Note over Client,Server: Secure channel established
```

### Authentication

Authentication is one of the core purposes of the TLS handshake, as the security of a communication channel only makes sense if you can be assured of the identity of your peer. In the case of TLS, the identity of an entity rests with a cryptograhic key pair. During the handshake the entity provides a credential certifying the link between a public key and the logical identity of the owner, who then proves possession of the corresponding private key by signing a transcript. Peers must be able to verify the credential and the signature, completing the authentication and allowing the secure channel to be established.

Traditionally, X.509 certificates are the credential of choice. Certificates are issued by a Certification Authority (CA) which allows any relying party that trusts the CA to verify the certificate. Even though the CA can perform checks to ensure the security stance of the entity before issuing a certificate, the static nature of the credential limits the guarantees offered. For example, the certificate does not reflect the current state of its owner.

Even though the authentication mechanisms stand out as a discrete component of the handshake, their integration within the protocol flow must be cryptographically robust against specific types of attacks. In the diagram below Mallory is able to impersonate Bob by relaying messages between them. The TLS handshake is generally secure against this attack.

```mermaid
sequenceDiagram
    Alice->>Mallory: ClientHello
    Mallory-->>Bob: ClientHello
    Bob-->>Mallory: ServerHello, EncryptedExtensions,<br/>Certificate, CertificateVerify, Finished
    Note over Mallory,Bob: Connection dropped<br/>Mallory forwards the messages from Bob
    Mallory->>Alice: ServerHello, EncryptedExtensions,<br/>Certificate, CertificateVerify, Finished
    Alice->>Mallory: Finished
    Note over Alice,Mallory: Secure channel established
```

# What is Attestation ?

An entity (be it a device or a compute environment), sometimes needs to make verifiable claims about its security characteristics. These claims needs to be appraised/assessed as a prerequisite step before any secure interaction can be undertaken with the entity. For example, a Relying Party prior to admitting the device in a network or releasing some sensitive resources (data and code) into its compute environment, needs to assess the trustworthiness of the entity.
The means by which an entity can be evaluated for trustworthiness is known as _Attestation_. Stated alternatively, attestation is the system by which an entity produces evidence about itself that another party can use to evaluate the trustworthiness of that entity.

## Process of Attestation
Broadly speaking, attestation is a matched pair of the following operations: 

* **Endorsements** – this is the process by which supply chain actors (including hardware providers, firmware providers and software providers) define and publish the authoritative properties of a valid system. These properties can take various forms. The unique identity of a manufactured device might be an example of an endorsement. Such an identity might take the form of a certified public key. Another example of an endorsement might be the measurement (hash or checksum) of a firmware binary within the platform. The firmware provider would be able to publish the expected measurements of known-good firmware binaries. 

* **Verification** – this is the process by which an actual target compute system is checked and evaluated against the known endorsements. Bundles of evidence from the entity are obtained at runtime. 

Although endorsement and verification are a matched pair, they are usually performed by different entities/actors, and at different points in time. 

### Need for an Attestation Verifier

Evaluation or appraisal of evidence for trustworthiness can be rather complex.
This is because it requires a priori knowledge about correct Endorsements for the entity prior to performing the appraisal. Hence it is deemed unrealistic that every Relying Party is capable of the appraisal of Evidence. Hence that burden is typically offloaded to an Attestation Verifier. 

Endorsement and verification are a matched pair, entwined in a producer-consumer relationship. There can be no verification without endorsement because endorsement provides the reference and the source of truth against which a running system can be compared. Verification is fundamentally a process of comparison. Verification cannot happen in a vacuum, because then there would be no point of reference, and hence nothing to compare against. 
 
An attestation verifier’s role is to see whether this evidence constitutes a trustworthy system. When verification passes, the entity is deemed suitable for use, at which point a secure interaction with the entity can be undertaken.

## Attestation Interactions
For the sake of completeness two interactions of the Entity (here shown as Attester, as per RATS Architecture document), with the Relying Party and the Verifier is shown below.

* **Passport Model**

In this model, an Attester conveys Evidence to a Verifier, which compares the Evidence against its appraisal policy. The Verifier then gives back an Attestation Result which the Attester treats as opaque data.

The Attester does not consume the Attestation Result, but might cache it. The Attester can then present the Attestation Result to a Relying Party, which makes trust decisions about the Attester based on the contents of Attestation Results and its own appraisal policy. The Attester may also present the same Attestation Result to other Relying Parties.

~~~~ aasvg
       .------------.
       |            | Compare Evidence
       |  Verifier  | against appraisal policy
       |            |
       '--------+---'
           ^    |
  Evidence |    | Attestation
           |    | Result
           |    v
       .---+--------.              .-------------.
       |            +------------->|             | Compare Attestation
       |  Attester  | Attestation  |   Relying   | Result against
       |            | Result       |    Party    | appraisal policy
       '------------'              '-------------'
~~~~

* **Background Check Model**

In this model, an Attester conveys Evidence to a Relying Party, which treats it as opaque and simply
forwards it on to a Verifier.  The Verifier compares the Evidence against
its appraisal policy, and returns an Attestation Result to the Relying Party.
The Relying Party then makes trust decisions about the Attester based on the contents of Attestation Results and its own appraisal policy.

~~~~ aasvg
                                .-------------.
                                |             | Compare Evidence
                                |   Verifier  | against appraisal
                                |             | policy
                                '--------+----'
                                     ^   |
                            Evidence |   | Attestation
                                     |   | Result
                                     |   v
   .------------.               .----|--------.
   |            +-------------->|---'         | Compare Attestation
   |  Attester  |   Evidence    |     Relying | Result against
   |            |               |      Party  | appraisal policy
   '------------'               '-------------'
~~~~

# Need for combining TLS with Attestation

As described previously, TLS provides end point authentication using keys which are exchanged during channel establishment prior to communication between end points.

During the handshake the receiver (for example a client) obtains from the Certificate message a certificate with the public key of the sender (the server), and from the CertificateVerify message, a proof-of-possession of the associated private key. It can then check the certificate and the signature to ensure the identity of the peer. However this does not guarantee that stored secret credentials and the operating environment of the sender (the server) pertaining to the shared key have not been compromised.

Remote Attestation of the sender (the server) allows a receiver (the client) to verify that the key and the operating environment is in a trustworthy state.
 
## Various ways of combining TLS Protocol with Attestation

To leverage remote attestation as an authentication mechanism, the timing and overlap between TLS handshake and remote attestation session can take different shapes:

* pre-handshake (pre-HS) attestation: the attester collects evidence (and potentially exchanges them for attestation results) before beginning the TLS handshake
* intra-HS attestation: both the evidence collection by the attester and the appraisal by the verifier (either kicked-off by attester or by relying party) is nested within the TLS handshake
* post-HS attestation: collection of evidence and/or appraisal happens after the TLS handshake

Designs exist for all three options. Our internet draft takes the middle approach - it embeds the remote attestation session as an authentication mechanism within the TLS handshake. A comparison between these approaches is given below.

## Benefits of our approach

The following sections cover the pros and cons of the three approaches described above. The following symbols are used throughout:

* **privEK** = Server's private identity key
* **privAK** = Attestation key (used to sign attestation evidence)

### Pre-HS attestation (e.g., Intel's RA-TLS)

* Lacks negotiation: the attester and relying party must have a pre-established relationship that allows them to exchange evidence or attestation results without agreement during the handshake
* Without leaking privEK:
    * Replay: Attacker can replay evidence but not succeed in establishing the connection. Such proposals are potentially vulnerable to replay attacks at the "attestation layer". 
    * Potentially DoS: Depending on how much time it takes to verify the evidence, we can probably make a case for DoS attack for "Client as Attester".
* With leaking privEK (The protocol provides no guarantees when privEK is leaked or compromised):
    * Attacker can replay evidence and also succeed in establishing the connection.

### Post-HS attestation (e.g., SCONE)

* High Latency: Additional round-trip (or at least half round-trip if the TLS Client nonce, rather than an independent attestation nonce, is used in the exporter): nice graphs in Carsten's paper
* Apparently no security issues

### Intra-HS attestation (e.g., our I-D)

* Even with leaking privEK: Attacker cannot replay evidence (since it is signed by privAK) as the additional freshness check at the client side will fail (assuming Server as Attester). 
* Multiple failed connections may also help the client detect that privEK has been leaked.
* Low latency compared to post-HS attestation (since evidence is within Certificate message in intra)