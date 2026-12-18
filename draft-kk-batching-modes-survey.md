---
title: "A Survey of Message Batching Modes of Authentication"
abbrev: "Message Batching Modes Survey"
category: info
date: 2026-12-16
ipr: trust200902
pi: [toc, sortrefs, symrefs]
docname: draft-kk-batching-modes-survey-latest
submissiontype: IETF
v: 3
# area: SEC
# workgroup: WG Working Group

author:
 -
    fullname: Burt Kaliski
    organization: Verisign
    email: bkaliski@verisign.com
 -
    fullname: Suresh Krishnan
    organization: Cisco
    email: suresh.krishnan@gmail.com

normative:

informative:
  FIPS204:
    title: Module-Lattice-Based Digital Signature Standard
    author:
      org: National Institute of Standards and Technology
    date: 2024-08
    seriesinfo:
      FIPS PUB: "204"
      DOI: 10.6028/NIST.FIPS.204
    target: https://doi.org/10.6028/NIST.FIPS.204
  FIPS205:
    title: Stateless Hash-Based Digital Signature Standard
    author:
      org: National Institute of Standards and Technology
    date: 2024-08
    seriesinfo:
      FIPS PUB: "205"
      DOI: 10.6028/NIST.FIPS.205
    target: https://doi.org/10.6028/NIST.FIPS.205
  PQWS:
    title: "IAB Workshop on Accelerating the Deployment of Post-Quantum Authentication (pqws)"
    author:
      org: Internet Architecture Board
    date: 2026-10
    target: https://datatracker.ietf.org/group/pqws/about/
  I-D.aklpdw-dnsop-zonemd-incremental:
  I-D.fregly-dnsop-slh-dsa-mtl-dnssec:
  I-D.harvey-cfrg-mtl-mode:
  I-D.harvey-cfrg-mtl-mode-considerations:
  I-D.ietf-plants-merkle-tree-certs:
  I-D.ietf-tls-batch-signing:
  RFC4033:
  RFC6962:
  RFC8032:
  RFC8391:
  RFC8554:
  RFC9162:

...

--- abstract

A message batching mode of authentication applies an authentication mechanism, usually an underlying signature scheme, to a compact representative of a message batch rather than to each individual message. It pairs each message with evidence of batch membership. Merkle tree constructions are the primary example. These modes can reduce the number of signatures generated, sent, and verified, which can be particularly important for post-quantum cryptography due to the larger signature sizes of in the initially standardized signature schemes.

This document explores various message batching modes targeted towards IETF protocols. It attempts to describe them using a common framework and terminology. It goes on to categorize their use cases and proposes criteria for comparing their functionality and operational properties.

--- middle

# Introduction {#intro}

Post-quantum signature schemes often produce substantially larger signatures than the classical algorithms they replace. For example, an ML-DSA-44 signature {{FIPS204}} is 2420 bytes long compared to 64 bytes for Ed25519 {{RFC8032}}. Protocol implementations that carrying multiple signatures per transaction, storing large numbers of signatures, and signing at high rates are particularly affected.

The IAB Workshop on Accelerating the Deployment of Post-Quantum Authentication {{PQWS}} (Prague, October 2026) discussed some approaches to tackle these issues. One family of approaches uses Merkle trees or similar structures so that a single signature can cover multiple messages. These include constructions such as those defined for Merkle Tree Ladder (MTL) mode {{I-D.harvey-cfrg-mtl-mode}} and Merkle Tree Certificates (MTC) {{I-D.ietf-plants-merkle-tree-certs}}, as well as the Certificate Transparency (CT)'s Merkle Tree construction {{RFC9162}}, which MTC's is based on.

This document treats these constructions conceptually as "message batching modes of authentication". A message batching mode applies an underlying authentication mechanism, typically a signature scheme, to "message batch representatives" rather than to individual messages. A message is authenticated by the combination of (a) a signature or other authentication of a message batch representative and (b) evidence that the message is indeed a member of the associated message batch.

Message batching modes aid post-quantum deployment of a signature scheme by reducing the number of underlying signatures required to be generated, sent, and verified. Whether a given mode fits a given deployment depends greatly on the goals and constraints of the use case.

The primary goal of this document is to help the protocol designers evaluate these constructions for specific protocols and applications. We start off by defining a general framework and common terminology ({{terminology}} and {{framework}}). We then look at different categories of use cases based on their operational goals ({{use-cases}}). We survey some of these constructions ({{survey}}) and compare them ({{comparison}}) with our proposed evaluation criteria ({{criteria}}).

## Scope {#scope}

The initial scope of this document covers constructions where the representative is input to a (post-quantum) signature algorithm. Following initial discussions, this document treats a signature as one of several ways to authenticate the representative; it may instead be distributed out of band or embedded in a larger signed structure. This broader scope covers signatureless "landmark-relative" certificates {{I-D.ietf-plants-merkle-tree-certs}}.

Hash-based signature schemes that use Merkle Trees internally---such as XMSS {{RFC8391}}, LMS {{RFC8554}}, and SLH-DSA {{FIPS205}}---are standalone signature schemes rather than modes of operation. Thus, they are out of scope except when used as the underlying signature scheme.

# Conventions and Terminology {#terminology}

This document is informational and does not use normative requirements language.

## Terms {#terms}

## Notation {#notation}


## Mapping of Terminology to Surveyed Documents {#term-mapping}



# Framework {#framework}

## Model {#model}


## Operations {#operations}


## Authenticating the Representative {#auth-rep}


## Presentation Forms {#presentation-forms}

## Security Goals {#security-goals}

## Cryptographic Details {#crypto-details}


# Categories of Use Cases {#use-cases}

In each use case, a set of messages is organized as a batch. The batch may be fixed or may evolve over time.

## Category 1: Fixed Batch, Selective Verification {#cat-1}

The batch is fixed and its message batch representative is signed once. Individual messages in the batch, a signed message batch representative and the evidence of the message's batch membership are sent to one or more verifiers so that the messages can be authenticated individually. The signer does not retain the batch.

* Operational goal: Reduce the number of underlying signatures generated by the signer.

* Examples: Dynamic DNSSEC signing for concurrent queries; batch signing of concurrent TLS handshakes {{I-D.ietf-tls-batch-signing}}.

Since each verifier still receives and verifies one underlying signature, batching reduces signer computation but not wire size.

## Category 2: Fixed Batch, Full Verification {#cat-2}

The batch is fixed and its message batch representative is signed once. The batch of messages, the signed message batch representative and the evidence of the messages' batch membership are sent to one or more verifiers so that the full batch can be authenticated. The signer does not retain the batch.

* Operational goals: Reduce the number of underlying signatures generated by the signer, and sent to, verified by, and potentially stored by the verifier.

* Example: Dynamic DNSSEC signing of multiple RRsets in one DNS response.

## Category 3: Evolving Set, Selective Verification {#cat-3}

The batch may be updated over time and an updated message batch representative is signed periodically. Individual messages in the batch, the evidence of the messages' batch membership and, as needed, a signed message batch representative are sent to multiple verifiers over time, so that the messages can be authenticated individually. The signer retains the batch.

* Operational goals: Reduce the number of underlying signatures generated and stored by the signer, and potentially the number sent to, verified by, and stored by the verifier.

* Examples: Pre-generated static DNSSEC signatures updated over time; certificates presented by many servers to many relying parties.

Verifier-side benefits depend on verifiers holding a message batch representative compatible with the evidence they receive.

## Category 4: Evolving Set, Multiple Verifiers over Time {#cat-4}

The batch may be updated over time and an updated message batch representative is signed periodically. The batch of messages, the signed message batch representative and the evidence of the messages' batch membership are sent to multiple verifiers over time that the full updated batch can be authenticated. The signer retains the batch.

* Operational goals: Reduce the number of underlying signatures generated and stored by the signer, and sent to, verified by, and stored by the verifier.

* Examples: Static DNSSEC signatures in a distributed zone file; monitors downloading a full certificate issuance log.

## Logging and Transparency {#cat-transparency}

Independently of Categories 1-4, an application may use the batch as an auditable log with split-view detection and public availability. This aligns most closely with Categories 3 and 4.

## Individual Interactive Messages {#cat-iim}

When one message (e.g., a handshake transcript) must be authenticated immediately to one verifier, there is no batch to amortize over, so a batching mode still needs one underlying signature per message. {{I-D.harvey-cfrg-mtl-mode}} notes that MTL mode is poorly suited here.

# Survey of Constructions {#survey}

This section summarizes each surveyed construction in the common framework; detailed mappings to the framework will be added for each of the surveyed constructions.

| Construction and document | Rev. | Status |
| :--- | :--- | :--- |
| MTL mode {{I-D.harvey-cfrg-mtl-mode}} | -09 | Individual |
| MTL mode integration {{I-D.harvey-cfrg-mtl-mode-considerations}} | -03 | Individual |
| MTC {{I-D.ietf-plants-merkle-tree-certs}} | -09 | PLANTS WG |

## Merkle Tree Ladder (MTL) Mode {#survey-mtl}

MTL mode {{I-D.harvey-cfrg-mtl-mode}} uses an underlying signature scheme to authenticate an evolving message series. The signer appends messages sequentially to a Merkle "node set" and signs a "Merkle tree ladder"---a set of "rungs" (roots of perfect binary subtrees) covering all appended messages. Each message carries an authentication path to a rung, and the ladder is signed with the underlying scheme (instantiated with ML-DSA {{FIPS204}} and SLH-DSA {{FIPS205}}).

{{I-D.harvey-cfrg-mtl-mode-considerations}} covers application integration (message grouping, ladder signing cadence, caching, and signature formation). {{I-D.fregly-dnsop-slh-dsa-mtl-dnssec}} applies SLH-DSA in MTL mode to DNSSEC.

## Merkle Tree Certificates (MTC) {#survey-mtc}

MTC {{I-D.ietf-plants-merkle-tree-certs}} defines X.509 certificates with public logging---like Certificate Transparency {{RFC6962}} {{RFC9162}}---built into issuance. A CA maintains append-only issuance logs, and cosigners (including the CA) sign "subtrees" covering aligned entry intervals. Each certificate carries a subtree inclusion proof.

## Other Candidate Constructions {#survey-candidates}

* Batch Signing for TLS {{I-D.ietf-tls-batch-signing}} (expired TLS WG draft) signs the Merkle root of concurrent TLS signing inputs (Category 1).

* Certificate Transparency {{RFC6962}} {{RFC9162}} uses signed tree heads with inclusion and consistency proofs. Though a precursor to MTC logging, each entry still carries its own signed timestamp.

* The MERKLE3 Incremental Scheme for ZONEMD {{I-D.aklpdw-dnsop-zonemd-incremental}} "uses a Merkle tree to enable parallelism and incremental computation" of a zone digest.

* The Messaging Layer Security Protocol {{RFC9420}} uses a Ratchet Tree construction.

# Evaluation Criteria {#criteria}

The criteria below compare constructions against each other and against use case needs, derived from where the surveyed constructions agree or diverge.

## Functional Criteria {#crit-func}

F1. Batch model:
: Fixed or evolving? Who appends messages, in what order, and is there a maximum batch size?

F2. Representative form:
: Single root or multiple values (e.g., ladder rungs, two covering subtrees)? What is R's size and how does it scale?

F3. Evidence size:
: How large is e_i, how does it scale, and what else does it carry besides hashes (e.g., randomizers, indices, interval bounds)?

F4. Representative authentication:
: Is the message batch representative signed directly, inside a larger structure, cosigned, or distributed out of band ({{auth-rep}})?

F5. Presentation forms:
: Are both self-contained and reference forms supported, and how are missing representatives handled?

F6. Extension:
: Does it provide append consistency, evidence compatibility, or both?

F7. Underlying algorithms:
: Which signature schemes and hash functions are specified, and how are they identified and negotiated?

## Operational Criteria {#crit-ops}

O1. Signer cost:
: How many underlying signatures per message (amortization), and what is the impact on HSM load?

O2. Bytes on the wire:
: How many bytes per message are needed in each presentation form?

O3. Verifier cost:
: How many signature verifications and hash computations are needed per message?

O4. Signer state:
: What state does the signer need to maintain? What happens if it is lost or rolled back?

O5. Verifier state:
: What state must the verifiers store? What happens if it is lost or rolled back?

O6. Latency:
: What is the delay that is added between message creation and verifiable authentication? Are extra round trips required?

O7. Distribution infrastructure:
: What services are required to distribute representatives, evidence, or batch contents?

O8. Protocol impact:
: Is it a drop-in signature replacement, or does it require modification or addition of new messages?

O9. Lifetime and revocation:
: How does the batching impact expiry and revocation?

## Security Criteria {#crit-sec}

S1. Assumptions:
: What hash properties are required, and what output length results?

S2. Privacy:
: Are batch members that are not presented kept confidential?

S3. Transparency:
: Is the batch publicly auditable with split-view resistance?


## Deployment Criteria {#crit-deploy}

D1. Applicability:
: Which use case categories ({{use-cases}}) does it address, and which does it not?

D2. Maturity Level:
: What is the standardization status? Is there implementation and deployment experience?

D3. Coexistence:
: Can it be combined with other mechanisms (e.g., another construction at a different layer)?

# Summary Comparison {#comparison}

This section applies the evaluation criteria to some of the surveyed documents as a starting point for discussion.

| Criterion | MTL mode | MTC |
| :--- | :--- | :--- |
| Batch model (F1) | Evolving; signer appends | Evolving; CA appends to its issuance log |
| Representative (F2) | Ladder (set of rungs) | Subtree hash |
| Evidence (F3) | Authentication path with randomizer | Subtree inclusion proof |
| Representative authentication (F4) | Signed by signer | Cosigned (CA and others), or predistributed landmark |
| Self-contained form (F5) | Full signature | Standalone certificate |
| Reference form (F5) | Condensed signature | Landmark-relative certificate |
| Extension (F6) | Evidence compatibility | Append consistency |

(TODO) Entries should be verified against the latest draft revisions and reviewed by each document's authors.

# Application Examples from IETF Protocols {#examples}

This section maps protocol applications to the categories in {{use-cases}}; details will be expanded.

## DNSSEC {#ex-dnssec}

{{I-D.fregly-dnsop-slh-dsa-mtl-dnssec}} applies MTL mode to DNSSEC. Static zone signing maps to Categories 3 and 4 (pre-signed RRsets served to resolvers over time, and full zones distributed to secondaries), while dynamic signing maps to Categories 1 and 2. The RRSIG signature field carries an authentication path and optionally the signed ladder, and resolvers can request a full signature in band.

## Web PKI and TLS {#ex-webpki}

MTC maps to Category 3 for relying parties receiving individual certificates over time, and Category 4 with transparency for monitors downloading the full log. Standalone certificates serve relying parties without current landmarks; signatureless landmark-relative certificates serve up-to-date relying parties.

## Handshake Authentication {#ex-handshake}

Per-handshake signatures in TLS 1.3, EDHOC, and IKEv2 fall into the ({{cat-iim}}) case. Batch signing across concurrent handshakes {{I-D.ietf-tls-batch-signing}} is a Category 1 approach that cuts signer load but not handshake size.

# Operational Considerations {#ops-considerations}

Signer state:
: Evolving batches require accurate signer state. MTL mode forbids reusing message indices; MTC requires an append-only CA log and recommends starting a new log after operational failures.

Batch formation and latency:
: Larger batches amortize more signatures but increase latency. Applications select triggers such as message count, time windows, or application events.

Representative distribution and caching:
: Reference presentations require compatible verifier-held representatives, obtained on demand, in band, or via update channels, with varying state footprints.

Fallback:
: Verifiers lacking a compatible representative need a fallback (self-contained presentation, in-band request, or service fetch). Signaling held representatives can raise privacy issues ({{privacy-considerations}}).

Lifetime and revocation:
: A representative's lifetime bounds verifier retention. Revocation may operate over batch index ranges.

Key management:
: Lower signing rates reduce HSM load and help stay within underlying scheme usage limits.

Algorithm agility:
: Applications must identify and transition between underlying signature schemes, hash functions, and batching constructions.

# Security Considerations {#security-considerations}

This document surveys existing constructions and each of the surveyed documents specify their own security considerations. Because one authenticated representative vouches for the entire batch, compromising the authenticating key or a hash weakness allowing a forged message to match the message batch representative affects every message in the batch. Constructions using target collision resistance depend on secure randomizer generation, and evolving batches depend on accurate signer state.

When the message batch representative is distributed out of band, authenticity depends on the channel's security and any validation checks performed before trusting it.

# Privacy Considerations {#privacy-considerations}


# IANA Considerations {#iana-considerations}

This document has no IANA actions.

--- back


# Acknowledgments {: numbered="false"}

The authors would like to thank the participants of the IAB Post-Quantum Authentication Workshop for their ideas and insights that led to the creation of this document.
