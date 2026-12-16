# IETF Identity + AI Standards Watch

Date: 2026-12-16

## Read now

- **draft-romo-scitt-agentic-commerce-receipts-00** (new-draft, score 37, adjacent_watchlist) [none]: [Post-Quantum Verifiable Receipts for Agentic Commerce: A SCITT Profile](https://datatracker.ietf.org/doc/draft-romo-scitt-agentic-commerce-receipts/) — AI agents increasingly buy, sell and pay on behalf of people and
   organizations.  Existing agentic commerce protocols authorize these
   actions (mandates, delegated payment tokens, signed agent requests)
   and settle payments, but each produces evidence in its own format,
   signed with classical algorithms, and scoped to a single protocol
   hop.  An auditor, merchant, payment network or regulator that later
   needs to establish what an agent did, under which authority, with
   which model, and with what outcome must reassemble evidence from
   several parties and trust that none of it will be forgeable once
   cryptographically relevant quantum computers exist.

   This document defines the Agentic Commerce Receipt (ACR): a small,
   deterministic CBOR claim set that binds an agent action to references
   to its authorization (for example an AP2 mandate or an x402 payment
   requirement), its inputs, the identity of the model that produced it,
   the payment evidence and the outcome, together with a per-stream
   sequence number and hash chain.  An ACR is carried as one or more
   COSE_Sign1 envelopes over the same payload, each signed with a
   different signature foundation (lattice-based ML-DSA-65, hash-based
   SLH-DSA and classical Ed25519 in the default suite), all of which
   must verify.  The primary envelope is a valid SCITT Signed Statement,
   so receipts can be registered with a SCITT Transparency Service.
   Verification is offline and requires only the receipt and pinned
   issuer keys.
- **draft-ezell-wimse-delegation-interop-profile-00** (new-draft, score 35, core_identity) [none]: [Interoperability Profile for Cross-Runtime Agentic Delegation and Execution Provenance](https://datatracker.ietf.org/doc/draft-ezell-wimse-delegation-interop-profile/) — Workload Identity in Multi System Environments (WIMSE) and related
   OAuth specifications define cryptographic primitives for workload
   authentication, attenuated delegation chains, cross-domain mandates,
   and authorization audit records.  However, enterprise deployments
   spanning heterogeneous agent runtimes, Model Context Protocol (MCP)
   servers, Agent-to-Agent (A2A) connectors, and API gateways require
   consistent rules for combining these primitives at runtime execution
   boundaries.

   This document specifies an operational interoperability profile for
   cross-runtime agentic delegation over HTTP-based transports.  It
   defines strict trust-anchor separation between workload identity
   providers and grant-signing authorities, per-hop cryptographic
   verification and monotonic attenuation rules, fail-closed
   verification under bounded revocation-cache staleness, versioned HTTP
   transport bindings for MCP and A2A, provisional execution-provenance
   correlation, and a deterministic negative conformance test matrix.
- **draft-sharif-agent-audit-trail-12** (new-draft, score 33, trust_infrastructure) [none]: [Agent Audit Trail: A Tamper-Evident Record Format for Autonomous AI Systems](https://datatracker.ietf.org/doc/draft-sharif-agent-audit-trail/) — This document specifies a standard, tamper-evident record
   format for autonomous AI agent systems: an evidence record,
   not merely an operational log.  The Agent Audit Trail (AAT)
   defines a JSON-based record structure with mandatory fields
   for agent identity, the authorizing principal and the
   authority under which the agent acted, action classification,
   outcome tracking, and trust level reporting.  Each record
   binds an action to the principal on whose authority it was
   taken; records are linked via tamper-evident hash chaining
   using SHA-256 per RFC 8785, with optional ECDSA signatures
   for non-repudiation.

   The format addresses requirements from the EU AI Act
   (Regulation 2024/1689), which mandates automatic recording of
   events for high-risk AI systems, whose application dates were
   staged into 2027-2028 by Regulation (EU) 2026/1744.  It also
   maps informatively to SOC 2 Trust Services Criteria,
   ISO/IEC 42001, the draft ISO/IEC 24970 and prEN 18229-1 logging
   standards, and PCI DSS v4.0.1 logging requirements.

   The design is transport-agnostic and supports export to JSONL,
   Syslog (RFC 5424), and CSV while preserving chain integrity.
   Privacy is addressed through input/output hashing, content
   fingerprinting, and tombstone-based deletion compatible with
   GDPR Article 17.

   The -01 revision added pre-execution recording requirements,
   recording independence, deny reason codes, replay protection,
   external timestamp anchoring, and content fingerprinting based
   on feedback from independent implementers.

   The -02 revision added a Decision Reproducibility section
   (Section 13) that distinguishes record reproducibility,
   available for any model, from decision reproducibility,
   available only for open-weight models executed at temperature
   zero in an attested environment, and defines the associated
   record fields.

   The -03 revision added the Attestation Closure requirement
   (Section 13.6): the digests recorded for decision
   reproducibility MUST cover the complete computational closure
   of the inference function -- model weights, tokenizer, chat
   template, inference engine build, decoding configuration, and
   numeric environment -- together with new record fields
   (tokenizer_digest, chat_template_digest, engine_build_digest)
   and a minimal-change threat analysis (Section 13.7) showing
   that any component left outside the attested set is a forgery
   channel.

   The -04 revision added algorithm agility for post-quantum
   signatures (ML-DSA-65, FIPS 204) alongside ECDSA P-256; a key
   identifier (signer_kid, RFC 7638) that resolves which principal
   signed an independently recorded record; a trust-level assignment
   integrity requirement (Section 5.3) so that downgrading a
   consequential action is an attributable event rather than silent
   suppression; and OPTIONAL Merkle batch anchoring (Section 6.4)
   using the RFC 6962 construction for compact inclusion proofs at
   high throughput.  All -04 additions are OPTIONAL to produce, and
   -04 verifiers stay backward compatible with -03: a -04 verifier
   accepts -03 records, and the new signing metadata is required
   only in records that carry a signature.

   This revision (-07) adds a mandatory "principal" field
   (Section 3.1) that binds each record to the party on whose
   authority the agent acted; a Relationship to Other Work
   section (Section 1.3) relating AAT to the WIMSE agent audit
   record and authorization-evidence drafts and to SCITT
   (RFC 9943); and corrections to the EU AI Act Article 12 and
   Article 19 citations in the regulatory mapping (Section 11.1
   and Appendix B).  Records produced under -06 and earlier
   predate the "principal" field; verifiers processing
   mixed-revision archives SHOULD treat its absence as "principal
   not recorded" rather than a validation failure.

   The -10 revision strengthens recording independence
   (Section 5.2) from SHOULD to MUST at trust level L2 and above,
   and requires the "authority_ref" of the "principal" field
   (Section 3.1) to be non-null and to reference an authorization
   artifact verifiable independently of the agent at L2 and above,
   in response to independent review.  Above L2, both the recorder
   and the authorizing artifact are therefore independent of the
   agent.

   The -12 revision reframes the format as a tamper-evident
   evidence record (title and abstract) and makes explicit that
   each record binds an action to its authorizing principal and
   the authority under which the agent acted (Section 3.1).  It
   also defines the "record_hash" used throughout (Section 6.1),
   adds a JCS numeric profile for cross-implementation
   determinism (Section 6.1), and requires a session-close
   record's summary fields to be signed or anchored before they
   are relied upon as evidence (Section 8.3).  No wire format,
   field, or hash-chain change: every record valid under -10 or
   -11 remains valid and verifies identically.
- **draft-sato-soos-gar-09** (new-draft, score 32, trust_infrastructure) [none]: [The Governance Audit Record (GAR) for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-sato-soos-gar/) — This document specifies the Governance Audit Record (GAR), the audit
   architecture for agentic AI systems.  GAR defines six audit types,
   the Session Audit Record (SAR), the Audit Alert system, auditor
   principal categories, and the Audit Package for external regulatory
   inspection.  GAR provides verifiable evidence that AI agent sessions
   were governed in accordance with the Intent Declaration Primitive and
   the Human Escalation Mechanism.  GAR answers the governance question:
   can any of this be proven to a regulator?  GAR is a domain-specific
   application of the SCITT (Supply Chain Integrity, Transparency and
   Trust) architecture extended with causal ordering semantics for
   agentic governance events.  GAR defines the Authority Lifecycle Event
   (ALE) category: a normative set of causally-ordered event types
   covering the complete agent session revocation and recovery
   lifecycle, including single-agent revocation, authority suspension,
   partial state recording, recovery initiation, credential restoration,
   and multi-agent delegation tree events.

   Version -03 adds the SOOS Governance Semantic Convention: the
   normative soos.governance.* OpenTelemetry attribute namespace for
   governance observability, the SOOS GAR Processor specification for
   OTel-to-SAR pipeline construction with Session Block Merkle
   integrity, four new Authority Lifecycle Events, three mandatory
   provenance fields on Cedar evaluation records, and the XPID mirror
   field on ACD session ALEs.

   Version -04 made the Session Block construction rules more explicit,
   closing three ambiguities found during independent interop
   verification at the IETF 126 Hackathon.

   Version -05 supersedes -04's Session Block construction text with a
   corrected construction: the Merkle leaf and internal-node hashes are
   now domain-separated (RFC 9162's Merkle Tree Hash, with 0x00/0x01
   prefix octets) and odd-length levels use RFC 9162's k-split recursive
   tree shape rather than duplicate-node padding, closing a malleability
   class structurally equivalent to CVE-2012-2459 that was present in
   -04's construction.  This revision is fully self-contained: unlike
   -03 and -04, it does not carry forward unreproduced text from an
   earlier version.  Version -05 also adds a subject_digest field to
   Cedar-evaluation GAR records, the same construction used by the Agent
   Accountability Composition as its cross-slot join key, positioning
   GAR as a conforming AEP instance under the RATS-bound composition;
   the field is normatively scoped to prohibit independent re-
   serialization where an upstream party has already established the
   action's canonical serialization, per the failure mode documented in
   the SCITT typed-reference specification.

   Version -06 closes gaps surfaced by a WIMSE-style security review
   pass against -05's own text and reference sample code: a JWKS trust-
   anchor bootstrap requirement, a corrected key-compromise remediation
   procedure that no longer requires re-signing already-committed audit
   artifacts, an explicit Level 1/2 residual-risk disclosure for a
   compromised-but-signing GEC, a defined failure path for KIA signer
   quorum failure at Session Block close, referential-integrity
   enforcement for causal_parent_id, and guidance against alert-fatigue
   false positives in session_sequence_number gap detection.  This
   revision also carries an idnits repair pass covering reference
   classification, citation hygiene, and formatting.

   Version -08 is an editorial revision with no normative content
   changes: nine sibling-draft citations had gone stale against
   those drafts' current live versions and are updated to
   draft-sato-soos-idp-06, draft-sato-soos-hem-07,
   draft-sato-soos-cap-06, draft-sato-soos-sov-03,
   draft-sato-soos-mjwt-06, draft-sato-soos-mad-05,
   draft-sato-soos-kia-06, draft-sato-soos-cap-rrs-04, and
   draft-sato-soos-acd-02 respectively.

   Version -09 closes a gap in this document's own
   non-suppressibility guarantee.  Through -08, session_sequence_number
   was committed only in the Session Audit Record, generated at
   session close, so a GEC could let a session's governed actions take
   effect and then suppress that record, leaving only an inferential
   numbering gap -- the detection-only weakness publicly identified by
   Serhii Nikolaichuk on the RATS mailing list.  A new Type 6 audit
   commits session_sequence_number in a signed Session-Open Record
   before any governed action may execute, making a suppressed session
   provable rather than merely inferable.  Before committing that
   record, the GEC resolves the session's mandate against the
   mandate's Sovereign Object and records a binding entry there, so
   the session-level audit trail and the mandate-issuance record
   reference each other.

   This revision also records the authority under which a mandate was
   revoked -- the human principal, the kernel on its own verified
   evidence, or the operator -- adds a ninth revocation class for an
   ordinary revocation by the principal, and adds events for placing
   a mandate on hold and releasing the hold.  The Authority Lifecycle
   Events adopt the revocation vocabulary of the KIA and MJWT
   documents.  Governance spans gain the plain Cedar action string on
   both PERMIT and DENY outcomes, so that trajectory conditions can be
   matched regardless of outcome.

   It also corrects how the document describes the span hash chain and
   closes a gap in Session Block signing.  The span hash chain uses no
   key, so anyone who can write spans can recompute it; the earlier
   text claimed it detected deliberate suppression and used key
   material separate from the block signature, and both claims are
   withdrawn.  Before signing a Session Block, the GEC checks the block
   against the chain value and span count it computed itself, so that
   a span dropped or inserted between the kernel and the GAR Processor
   is detected rather than signed.  The block signature is defined
   over the raw Merkle root octets, the chain inputs for spans that
   carry no policy decision are specified, and the Session-Open Record
   carries a hash of the session's Accountability Context.
- **draft-sato-soos-mjwt-07** (new-draft, score 30, verifiable_claims) [none]: [The Mandate JWT (MJWT) for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-sato-soos-mjwt/) — An AI agent that can act without a verifiable, human-traceable
   authorization record is an agent without an owner.  Existing
   authorization credentials tell you what an agent is permitted to do;
   none of them tell you who authorized it, on which specific object,
   under which mission, or how far that authority can be delegated
   before it reaches this agent.

   This document defines the Mandate JWT (MJWT): a WIMSE workload
   credential profile that binds an AI agent's authority to a specific
   Sovereign Object instance under a named human principal, with a
   cryptographically enforced delegation ceiling and an
   nine-dimensional Narrowing Property that prevents any sub-agent
   from exceeding the authority of the human principal at the root of
   the chain.  Version -02 adds a seventh narrowing dimension (consent
   scope), the
   consent_scope claim carrying data subject consent state for
   APPI/GDPR compliance, the sub_agent_scope claim for consent
   attenuation across delegation hops, a Purpose Code Registry, and
   HEM_CONSENT_REQUIRED integration for fail-closed consent enforcement.
   The MJWT is the authorization primitive referenced by the other
   SOOS governance drafts.

   Version -03 corrects an IANA registration issue: the two
   registries requested there are renamed to drop the redundant word
   "Registry" from the registry name itself, and each now includes
   the Designated Expert Guidance that a Specification Required
   registration policy requires.  No new claims, codes, or normative
   behavior are introduced in -03; this is a registration-format
   correction only.

   Version -04 addresses four findings from a WIMSE security review
   checklist dry-run against -02/-03 (DR-MJWT-KIA-CHECKLIST-01): the
   parent-mandate check at Cedar-action verification time is
   tightened from a disjunctive "retrieve or verify" to a mandatory
   live re-verification of the parent's current signature and
   revocation status, closing a parent-swap-class window; the
   Revocation Registry is now stated explicitly to be the same
   Revocation Registry the KIA draft defines, and the residual
   cross-instance propagation-lag risk this implies is now named
   explicitly, mirroring how that draft discloses its own XPID
   revocation gap; and a new Security Considerations entry states
   plainly that MJWT does not itself establish or verify a
   human_principal_id's root authority.

   Version -05 closes gaps surfaced by a WIMSE-style security review
   pass against -04's own text: an eighth Narrowing Property
   dimension, max_delegation_depth, closes an unbounded-delegation-
   depth Denial of Service vector that -04's own text named but did
   not bound; the consent_reference staleness defense is upgraded
   from a SHOULD-level recommendation to a MUST, extending the same
   live-re-verification discipline already applied to parent
   mandates; and the Introduction's description of RFC 8693
   inheritance is corrected to no longer claim use of the optional
   may_act claim, which this document does not in fact use.  This
   revision also carries minor idnits and citation-hygiene fixes.

   Version -06 is an editorial revision with no normative content
   changes: six sibling-draft citations (HEM, CAP, KIA, MAD, AEP,
   IDP) had gone stale against those drafts' current live versions
   and are updated to draft-sato-soos-hem-07, draft-sato-soos-cap-06,
   draft-sato-soos-kia-06, draft-sato-soos-mad-04,
   draft-sato-soos-aep-04, and draft-sato-soos-idp-06 respectively.

   Version -07 closes three gaps found by checking this document against
   the JWT Best Current Practices update: the JOSE header now carries an
   explicit "typ": "mjwt+jwt", which this document should have carried
   from the start given its own claim to profile a WIMSE Workload
   Credential -- WIMSE's own WIT format requires explicit typing as a
   MUST, and MJWT did not follow that requirement; the primary algorithm
   identifier is changed from the polymorphic "EdDSA" to the
   fully-specified "Ed25519", with "EdDSA" retained as an accepted
   legacy identifier for verification only, so that MJWTs issued under
   -06 and earlier remain valid; and a new Step 0 (Format Validation) is
   added to the GEC Verification Protocol, rejecting any token that is
   not a legally formed JWS Compact Serialization before any header or
   claim value is extracted.  A new deny code, MJWT_FORMAT_INVALID, is
   defined for Step 0 failures.  No existing claim, narrowing dimension,
   or verification step is removed or weakened by this revision.

   This revision also defines who may revoke a mandate.  Every
   revocation now carries one of three authority types -- the human
   principal, the kernel acting on its own verified evidence, or the
   operator -- with a matching proof of authority.  A cascade revocation
   is recorded as one authoritative decision plus derived per-descendant
   entries that reference it, so that descendants stay revoked across a
   kernel restart.  Signals from outside the kernel that are not from
   the mandate's own issuer place a mandate on hold, pending a human
   decision, rather than revoking it.  This revision also adds mandate
   supersession (a successor mandate replacing a predecessor, classified
   as renewal, narrowing, or expansion), scheduled revocation, and a
   disclosure policy claim, which becomes the ninth Narrowing Property
   dimension.  No existing claim or verification step is removed; the
   revocation entry gains fields.

   It also makes four further changes.  The aud claim now names the
   GEC's stable kernel_id instead of its key fingerprint, so a routine
   kernel key rotation no longer invalidates every outstanding mandate.
   A Root Mandate can no longer grant more than its issuing human holds:
   its actions must fall within that person's MANDATE_ISSUANCE standing
   right in the Party Registry.  Step 7 of verification now also checks
   that the agent presenting the mandate is the agent it was issued to.
   And one agent key seen in two sessions at once is named as kernel
   evidence that places a hold, not a revocation.  Two deny codes are
   added.
- **draft-sato-soos-kia-08** (new-draft, score 29, core_identity) [none]: [Kernel Identity and Attestation for Governing Enforcement Components](https://datatracker.ietf.org/doc/draft-sato-soos-kia/) — This document specifies the Kernel Identity and Attestation (KIA)
   protocol for the Sovereign Object OS (SOOS) governance architecture.
   KIA defines the cryptographic identity of the GEC, the trust
   chain anchoring kernel authority from hardware root through operator
   root keypair to every signed Event Log entry, the GEC Manifest
   schema for runtime state attestation, and the Revocation Registry
   maintenance requirements.  KIA is the Layer 0 signing and
   attestation component on which the audit trail guarantees of
   draft-sato-soos-gar, the mandate enforcement guarantees of
   draft-sato-soos-mjwt, and the multi-agent delegation chain of
   draft-sato-soos-mad all depend.

   Version -03 adds FROST threshold signing for high-availability GEC
   keypair deployments, the Cross-Principal Identifier (XPID) for
   cross-instance federation audit correlation, the XPID cross-
   instance trust model, and four new Security Considerations
   addressing FROST nonce reuse, XPID revocation gap, identity
   takeover via claimed identifier (CVE-2025-13609 class), and
   attestation channel binding (CVE-2026-33697 class).

   This document is the reference specification for the KIA RATS WG
   presentation at IETF 126 Vienna.  The XPID primitive and the
   CVE-2026-33697 attestation channel binding defense are the primary
   novel contributions presented to the RATS WG.

   Version -04 corrects a registry-format mismatch identified by IANA
   early review (#1456067): the IANA Considerations request to
   register XPID_DERIVED and XPID_VERIFICATION_FAILED into the GAR
   Authority
   Lifecycle Event Types Registry the GAR draft defines now uses that
   registry's actual column set (Event Type, Class, Reference) and
   assigns both entries the newly-defined Class ID (Identity/
   Federation event).  No new event types, fields, or normative
   behavior are introduced in -04; this is a registration-format
   correction only.

   Version -05 discloses a known open issue found by a WIMSE security
   review checklist dry-run against -03 (DR-MJWT-KIA-CHECKLIST-01,
   Finding 4): the Cross-Instance Trust Model verifies an XPID but
   does not restrict which federation participants can see the
   underlying Evidence in the first place.  This is named as
   OQ-KIA-EVIDENCE-VIS, following the same acknowledge-rather-than-
   silently-omit pattern this document already uses for
   OQ-S-XPID-REV.  No mechanism is specified in -05; resolution is
   deferred, consistent with how OQ-S-XPID-REV is treated.

   Version -06 closes out a full WIMSE Security Review checklist pass
   (Stage 0 through Stage 2) run against -05.  It restores seven GEC
   Manifest fields silently absent since -03 despite -03's text
   claiming the -02 schema was carried forward in full, including
   attestation_certificate; mints a dedicated XPID namespace UUID in
   place of the reused DNS namespace UUID; updates the FROST
   reference from the CFRG working draft to RFC 9591 and corrects
   the nonce-generation section citations; resolves a genuine
   bootstrapping contradiction between the quorum-failure signing
   prohibition and the quorum-failure alerting requirement (new
   CONF-KIA-24); tightens Security Considerations wording describing
   the XPID derivation input; adds a new Denial of Service Security
   Considerations entry for the quorum-isolation availability
   asymmetry; and adds a Privacy Considerations section addressing
   XPID's by-design stability and cross-context linkability.  No
   prior conformance requirement is weakened by this revision.

   Version -07 is an editorial revision with no normative content
   changes: sibling-draft citations had gone stale against those
   drafts' current live versions and are updated to
   draft-sato-soos-cap-06, draft-sato-soos-gar-08,
   draft-sato-soos-mad-05, draft-sato-soos-mjwt-06, and
   draft-sato-soos-idp-06; the companion-drafts discussion's HEM
   and AEP mentions are similarly updated to hem-07 and aep-04.

   Version -08 fixes an instability in the XPID derivation procedure:
   through -07, XPID was derived from kernel_keypair_fingerprint, the
   GEC's own operational signing key.  Routine kernel keypair rotation
   -- an operational hygiene event on the kernel side, unrelated to any
   agent -- therefore silently changed the XPID of every agent
   correlated under that GEC instance, defeating the "Stable" design
   property this document itself claims.  XPID derivation now anchors on
   operator_identity, the GEC Manifest field already defined as the
   SHA-256 fingerprint of the operator root Ed25519 public key, which
   this document already requires to be held outside the GEC and rotated
   far less often than the kernel's own operational keypair.  This is
   derivation version 2.0.  A GEC MAY continue to compute version 1.0 or
   1.1 XPIDs for backward-compatible correlation against pre-(-08) audit
   history, but MUST declare the version actually used in
   xpid_derivation_version and MUST NOT represent a 1.x-derived value as
   version "2.0".  No Security or Privacy Consideration is weakened by
   this change, and the identity-takeover and
   attestation-channel-binding defenses are, if anything, strengthened
   by anchoring XPID one step further from the GEC's own attestation
   boundary.

   This revision also resolves a conflict over who may revoke a
   mandate.  Through -07, this document allowed only a human-held
   principal to revoke, while the companion delegation document requires
   the kernel to revoke immediately on constitutional, scope, and
   compromise triggers, and per-descendant cascade entries carried no
   proof of authority, so a registry rebuild could restore revoked
   mandates.  It now recognizes three revocation authorities -- the
   human principal, the kernel on its own verified evidence, and the
   operator -- rebuilds the registry by following each entry's proof of
   authority, records holds and supersessions alongside revocations, and
   places a hold rather than a revocation on unverified external
   signals.  Federated revocation propagation moves from a
   document-specific CAEP event to the Mandate Lifecycle Events profile,
   and the CAEP event registration request is withdrawn.  A compromised
   kernel key now triggers operator revocation of the mandates it
   signed.

   It also corrects the attestation channel binding analysis.  Through
   -07, this document claimed that KIA structurally prevents the
   CVE-2026-33697 relay class.  It does not: the GEC Manifest is a
   static signed object with no freshness value and no binding to the
   connection, and the mutual authentication handshake checked only its
   signatures, so a relayed Manifest was accepted.  This revision
   replaces that handshake with a mandatory Bound Attestation Exchange.
   The agent authenticates first; the GEC keypair then signs a fresh
   agent nonce together with a TLS 1.3 exporter value unique to the
   connection, and any hardware Evidence carries a digest of both.
   Appraisal is fail-closed, including comparison against Reference
   Values.  Hardware Evidence is bound to operator-endorsed hardware
   identities.  New Security Considerations cover freshness failures
   (CVE-2026-92701, CVE-2026-92702), hardware identity binding
   (CVE-2026-100835), connection pooling and TLS termination, and
   Evidence exposure.  A TLS exporter label is requested from IANA.
- **draft-das-agent-execution-finality-01** (new-draft, score 28, trust_infrastructure) [none]: [Protected Execution-Finality Architecture for AI and Autonomous Systems: Act-Bound Capabilities and Effectuation-Boundary Verification](https://datatracker.ietf.org/doc/draft-das-agent-execution-finality/) — This document describes a proposed protected execution-finality
   architecture for artificial-intelligence agents, autonomous software
   systems, confidential computing environments, and distributed
   execution infrastructures.  The architecture addresses a fundamental
   security distinction: the ability of an AI agent or computational
   process to generate, prepare, or request an operation does not
   independently establish the protected authority required to make that
   operation effective.

   The proposed architecture separates the computation plane from
   protected execution authority through mandatory operation
   interception, Non-Effective State staging, machine-verifiable
   Candidate Act Descriptors, a Protected Enforcement Domain (PED),
   protected authorization-state management, scoped non-bearer execution
   capabilities, and Finality Sink verification.  A Candidate Act
   remains non-effective until the applicable authority, purpose,
   destination, execution scope, runtime context, policy epoch,
   freshness, revocation, and other mandatory authorization predicates
   have been validated.  Where required, protected validation evidence
   is committed before, or atomically with, capability availability.
   The designated Finality Sink independently verifies the capability
   against the actual operation and applicable protected state
   immediately before permitting the governed consequential effect.

   The architecture addresses AI-agent sandbox isolation, mandatory and
   non-bypassable mediation, out-of-process permission authorities,
   executable-specific access restrictions, network and API egress
   enforcement, destination resolution, redirect consistency, credential
   brokering, protected credential substitution, privileged connectors,
   human and developer approval, runtime policy modification, multi-
   agent delegation, taint and provenance-based authorization, and fail-
   closed execution control.

   For technical discoverability and independent architectural
   examination, related publicly documented industry systems include
   Meta Muse/Sentinel and NVIDIA OpenShell, NemoClaw, and the Open Agent
   Safety Platform/Sentry.  Relevant engineering terminology includes
   Muse Secure VM, isolated runtime cells, host-side permission
   authority, forward proxies, surrogate credentials, just-in-time
   credential insertion, eBPF/LSM-based taint propagation, controlled
   network egress, executable-specific policy enforcement, developer-
   approved policy changes, and hardware-assisted monitoring through
   SmartNICs, data processing units, BlueField, and DOCA.  These
   references identify relevant public engineering contexts and
   functional security objectives; they do not establish that the named
   systems implement the complete architecture described here.

   The principal technical distinction examined in this document
   concerns the relationship between an upstream permission decision and
   independently enforceable authority at the actual effectuation
   boundary.  The proposed execution-finality sequence includes
   protected validation of a concrete Candidate Act, required protected-
   state handling, validation-evidence commitment, operation-bound
   capability release, and mandatory verification of that capability by
   the applicable Finality Sink.  The architecture distinguishes
   conventional permission checking, credential isolation, model-
   computation admission, and post-event monitoring or quarantine from
   the separate authorization conditions required before an externally
   consequential operation becomes effective.

   The document further describes enforcement across network gateways,
   host operating systems, credential-release interfaces, service
   meshes, autonomous code-deployment systems, confidential virtual
   machines, protected storage, database commitments, accelerator
   fabrics, DMA/RDMA transfers, SmartNICs, DPUs, hardware Finality
   Latches, and receiving-side execution boundaries.  It addresses
   protected state consumption, capability replay prevention, policy-
   version fencing, distributed revocation, hardware attestation,
   workload migration, snapshot rollback, crash-consistent recovery, and
   prevention of unauthorized duplicate effects.  Authorization of one
   effectuation boundary does not automatically establish authority for
   a distinct downstream consequence.

   This individual Informational Internet-Draft presents architectural
   mechanisms, enforcement points, implementation alternatives, and
   security considerations for independent technical examination.  It
   does not specify a complete interoperable wire protocol or request
   IANA allocations.  Industry and product names are used solely for
   technical relevance, terminology identification, and discoverability,
   without implying affiliation, endorsement, copying, derivation,
   infringement, patent validity, or architectural identity.

   Related Indian Patent Disclosures and Claimed Priority: The author
   identifies Indian Application No. 202531130665, dated 23 December
   2025, as an earlier related foundational disclosure, together with
   Indian provisional applications 202631000572 (3 January 2026),
   202631001586 (7 January 2026), and 202631002990 (12 January 2026)
   concerning execution-time authorization and irreversible-boundary
   enforcement.  Indian Application No. 202631124028 is separately
   identified as a related patent-pending application.

   Related International Patent Applications and WIPO Publications: The
   author identifies PCT/IB2025/058316 (Mothership; WO 2025/210622),
   PCT/IB2026/053385 (ALF-PCT; WO 2026/115520), PCT/IB2026/055615 (DAS
   Protocols I; WO 2026/150382), PCT/IB2026/055760 (DAS Protocols II; WO
   2026/150383), PCT/IB2026/055870 (DAS Protocols III; WO 2026/150384),
   PCT/IB2026/056058 (DAS Protocols IV; WO 2026/154461), PCT/
   IB2026/056809 (DAS Protocols V; WO 2026/172334), and PCT/
   IB2026/056941 (DAS Protocols VI; WO 2026/172336) as related technical
   disclosures.

   These application identifiers and publication references are provided
   to facilitate independent examination of the original technical
   documents and their chronology.  Any claimed priority entitlement
   depends upon the actual subject-matter support contained in the
   corresponding earlier filing and the applicable legal requirements.
   The filing chronology does not imply that every technical mechanism
   described in this Internet-Draft was disclosed in every earlier
   application.

   Fundamental architectural principle: Computation is not authority to
   act.
- **draft-das-independent-effect-assurance-00** (new-draft, score 28, core_identity) [none]: [Beyond AI Sandboxes and Permission Checks: Independent Execution Assurance for Agentic AI, Hardware, Cloud, Payments, Networks, and Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-independent-effect-assurance/) — An AI agent can hold valid credentials, run inside an approved
   sandbox, use authenticated tool connections and execute approved
   logic, and still propose an operation that should never take effect:
   a payment to the wrong account, a configuration change to another
   tenant, a data export after a prompt injection, a device command
   after the policy has changed, or a repeated action after a crash.
   Identity, permission, sandboxing and logic approval each answer a
   different question from the one that matters at the last moment: is
   this exact operation, against this resource, now, authorized to
   produce its effect?

   This document describes protected execution finality, which separates
   computing an action from authorizing its actual effect.  A proposed
   operation (Candidate Act) is held in a non-effective state while its
   source authority is checked and independent evidence is collected and
   cross-committed.  A scoped, single-use, non-transferable (non-bearer)
   enablement is then created.  At the destination, a Finality Sink
   independently reconstructs the actual pending request, verifies it
   against the evidence, current resource and policy generations and
   effect-path coverage, and atomically consumes the enablement before
   releasing the effect.  Missing evidence keeps the operation withheld.

   Forty embodiments cover cross-layer continuity, authorization
   normalization, TOCTOU mutation fencing, bypass-path cutsets,
   streaming and leased quotas, atomic policy activation, risk scoring,
   independent review, graduated autonomy, cumulative risk budgets,
   canonicalization, runtime witnesses, crash-consistent recovery,
   delegation chains, credential brokering, multi-sink commits, audit
   provenance, real-time admission, DMA and accelerator hardware,
   physical actuation, data egress, databases, network egress,
   workflows, prompt-injection containment, multi-party approval, tool
   and API calls, cross-tenant cloud effects, offline and sovereign
   authority, policy migration, formal verification, hardware roots of
   trust, verification-resource exhaustion, privacy-preserving evidence,
   federation, model lifecycle and deployment assurance.  Algorithmic
   Logic Fingerprints optionally verify approved runtime logic but never
   replace operation-specific authority.

   Based on Indian Patent Application 202631126401, filed 23 October
   2026 and first publicly disclosed on 23 October 2026, and building on
   the Mothership application PCT/IB2026/055615, disclosed at WIPO
   PATENTSCOPE on 16 July 2026.  Novelty and deployment assurance are
   not asserted.
- **draft-laurie-rats-tmif-01** (new-draft, score 27, trust_infrastructure) [none]: [Transparency Metadata Endorsements and Appraisal Claims for Remote Attestation (TMIF)](https://datatracker.ietf.org/doc/draft-laurie-rats-tmif/) — Remote Attestation Procedures (RATS) enable a Verifier to appraise
   Evidence about an Attester's hardware and runtime software
   measurements against Reference Values and Endorsements.  However,
   matching cryptographic binary digests proves only _what_ code is
   executing-not _how_ transparent, inspectable, reproducibly built, or
   falsifiable each component of a heterogeneous Trusted Computing Base
   (TCB) is, nor which system-level privacy and security threats those
   components mitigate.

   This document specifies the Transparency Metadata Interchange Format
   (TMIF) data model and RATS entity procedures.  It defines a multi-
   dimensional Transparency Claim Vector (covering both build-time
   software provenance and runtime behavioral record chains), Concise
   Data Definition Language (CDDL) extensions for Concise Reference
   Integrity Manifests (CoRIM) and EAT Attestation Results (EAR), a
   standalone Conceptual Message Wrapper (CMW) Endorsement
   representation, and Verifier Appraisal Policy rules for heterogeneous
   multi-component systems.  Supply-chain transparency log operations,
   multi-party witness quorums, and artifact registration procedures are
   specified separately in a companion Supply Chain Integrity,
   Transparency, and Trust (SCITT) profile.
- **draft-laurie-scitt-tmif-profile-01** (new-draft, score 26, trust_infrastructure) [none]: [A SCITT Profile for Falsifiable System Transparency and Software Provenance](https://datatracker.ietf.org/doc/draft-laurie-scitt-tmif-profile/) — The Supply Chain Integrity, Transparency, and Trust (SCITT)
   architecture (RFC 9943) enables Issuers to register CBOR Object
   Signing and Encryption (COSE) Signed Statements on append-only
   Transparency Services and obtain verifiable COSE Receipts (RFC 9942).
   When distributed cloud, edge, or AI services-including autonomous AI
   agents-make strong privacy, behavioral, and security claims,
   independent researchers and relying parties require standardized
   supply-chain and record-layer statements to evaluate whether those
   claims are falsifiable-that is, whether unauthorized binaries, broken
   reproducible builds, altered runtime decision logs, or silent policy
   regressions leave an indelible, publicly auditable trail.

   This document specifies a SCITT Profile for registering four
   composable categories of transparency metadata statements: (1)
   Artifact Provenance and Disclosure Statements (supporting digest-
   only, NDA-auditor, public-binary, embargoed or contemporaneous open-
   source releases, and tamper-evident runtime record chains), (2)
   Independent Reference-Value Rebuild and Deterministic Replay
   Verification Statements, (3) Third-Party Security Audit Statements,
   and (4) Composite System Release Manifests.  It also defines SCITT
   Registration Policy profiles distinguishing single-operator logs from
   split-view-resistant logs (profiling witness-quorum co-signed logs as
   one baseline interoperable mechanism), specifies out-of-band and non-
   circular Issuer key binding and predecessor-linked anti-rollback
   chaining, and describes an informative bridge for consuming resulting
   SCITT Transparent Statements inside Remote Attestation Procedures
   (RATS).
- **draft-heigh-wimse-workload-identity-metadata-01** (new-draft, score 25, core_identity) [none]: [Workload Identity Attributes](https://datatracker.ietf.org/doc/draft-heigh-wimse-workload-identity-metadata/) — This document specifies attributes associated with a workload's
   identity that are used for auditing, authorization, accounting, and
   other purposes.  It profiles existing claims for group membership,
   roles, and entitlements, with delivery either in JWT-based Workload
   Identity Credentials or through an authenticated workload attribute
   endpoint.  The endpoint supports attribute retrieval for workloads
   using JWT-based or X.509-based credentials and disclosure according
   to the caller's authorization.  An optional JWT claim or X.509
   certificate extension identifies the attribute endpoint for the
   credential's subject.

   This document also defines the separation between identifier and
   attributes.  It distinguishes workload attributes from per-request
   delegation and grants such as scopes, and states the requirements
   that make the separation sound, including identifier uniqueness.

   The document applies to workloads generally, including services,
   batch and continuous integration jobs, serverless functions, and AI
   agents.  Agentic use cases are discussed separately.
- **draft-mih-scitt-agent-action-capsule-sel-disc-01** (new-draft, score 25, verifiable_claims) [none]: [Selective Disclosure Profile for Agent Action Capsules](https://datatracker.ietf.org/doc/draft-mih-scitt-agent-action-capsule-sel-disc/) — This document normatively profiles the per-field selective-disclosure
   extension point reserved in draft-mih-scitt-agent-action-capsule-06.
   It defines the salted-hash commitment encoding, decoy-digest
   construction, disclosure format, producer requirements, and verifier
   checks for selectively disclosable fields in Agent Action Capsule
   payloads.  The mechanism follows the SD-JWT selective-disclosure
   model (RFC 9901) — salted-hash commitments, decoy digests, and
   disclosed [salt, name, value] triples — using JCS (RFC 8785)
   canonicalization, which is already the base Capsule profile's
   canonical form.  SD-JWT (RFC 9901) is the JSON form; SD-CWT (draft-
   ietf-spice-sd-cwt) is the CBOR/dCBOR sibling.  Because the Capsule
   payload is JSON, this profile uses the SD-JWT (JSON) construction,
   cited alongside the SPICE WG's SD-CWT work for SCITT-ecosystem
   consistency.  Verifier checks are deterministic and reproducible from
   the Capsule bytes plus a provided disclosure set alone; no clock,
   network access, model invocation, or external lookup beyond the
   provided disclosures is required.
- **draft-sato-soos-pr-00** (new-draft, score 25, core_identity) [none]: [The Party Registry (PR): Principal Identity and Enrollment for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-sato-soos-pr/) — Every document in the Sovereign Object OS (SOOS) governance suite
   -- draft-sato-soos-kia, draft-sato-soos-mad, draft-sato-soos-aep,
   draft-sato-soos-idp, draft-sato-soos-acd, draft-sato-soos-hem,
   draft-sato-soos-gar, and draft-sato-soos-pt among them -- refers
   to "the Party Registry" as the source from which an agent's or
   human principal's identity is derived, verified, or revoked.
   None of them specify it: the registry's entry format, its
   enrollment procedure, its operating authority, and its own
   security properties have, until this document, been assumed
   rather than defined.  This document specifies the Party Registry
   (PR): the identifier format for a SOOS principal, the schema of a
   registry entry, the enrollment and rotation procedures by which
   entries are created and maintained, the distinction between
   Agent Principals and Human-Held Principals that several sibling
   documents already depend on without it being named as a first-
   class model, and the security and privacy properties the registry
   itself must hold.

   This document does not redefine draft-sato-soos-kia's own scope.
   KIA remains the identity and attestation layer for the Governing
   Enforcement Component (GEC) itself -- the kernel side of the trust
   chain.  This document is the identity and enrollment layer for
   the principals the kernel governs -- the party side.  KIA
   consumes Party Registry entries (for XPID derivation and mutual-
   authentication key checks); it does not own them.
- **draft-thaha-scitt-agent-execution-evidence-04** (new-draft, score 24, core_identity) [none]: [Agent Execution Evidence: A SCITT Profile for Verifiable Records of AI Agent Runs](https://datatracker.ietf.org/doc/draft-thaha-scitt-agent-execution-evidence/) — AI agents act through calls to models, tools and other agents.
   Identity work establishes who an agent is and what it may do, but
   leaves execution-evidence formats and assurance criteria out of
   scope.  This document profiles the Supply Chain Integrity,
   Transparency, and Trust (SCITT) architecture for Signed Statements
   that bind an agent's registered identity, declared capabilities,
   risk-based assessment and supervised operational status to a hash-
   chained record of every call the agent makes.  It also defines
   admission records produced where a call is received, and the linking
   of records for requests that pass between agents of different
   operators.  It specifies Registration Policy, offline verification
   and Bundle requirements.  It does not define an accreditation scheme,
   a universal risk classification, an identifier scheme or a policy
   language.
- **draft-sato-s2a-trust-chain-00** (new-draft, score 23, adjacent_watchlist) [none]: [Silicon-to-Action Trust Chain: A Framework for Verifiable AI Agent Actions](https://datatracker.ietf.org/doc/draft-sato-s2a-trust-chain/) — Evidence about an AI agent's action is today spread across layers
   that are built and operated by different parties: chip provenance,
   confidential computing, kernel measurement, agent identity, delegated
   authority, machine-readable rules and action records.  Each layer is
   progressing on its own, but there is no common model of how the
   layers join, so a third party cannot check one action end to end.

   This document describes the Silicon-to-Action (S2A) trust chain:
   eight layers from the chip to the action, three elements that run
   across all of them (a transparency ledger, signals and a jurisdiction
   context), the references each layer must hand to the next, how a
   verifier walks the chain for one action, and how evidence at each
   layer is graded.  It defines no protocol.  It maps existing and
   emerging specifications onto the layers and lists the gaps where none
   exists.
- **draft-chen-oauth-agent-intent-token-05** (new-draft, score 22, authorization) [none]: [The Intent Token - A Credential for Delegated User Intent](https://datatracker.ietf.org/doc/draft-chen-oauth-agent-intent-token/) — Autonomous AI agents translate high-level natural-language
   instructions into multi-step chains of downstream API invocations.
   Traditional OAuth 2.0 binds access tokens to static scopes or
   resource parameters known at consent time, leaving a semantic gap
   when an agent determines exact execution parameters at runtime.

   This document defines the Intent Token (intent+jwt): a
   cryptographically signed, sender-constrained JWT that captures a
   user-approved authorization bound, a host-attested user instruction,
   or a device-attested user instruction, together with an upper-bound
   authorization envelope and optional step-up action triggers.  An
   Intent Token is never presented directly to a Resource Server.  It is
   consumed by an Authorization Server or a Policy Decision Point via
   OAuth 2.0 Token Exchange (RFC 8693), optionally accompanied by an
   Agent Delegation Proof (ADP), to obtain short-lived, narrowly scoped
   Downstream Access Tokens.  This document also defines how an Intent
   Token may be submitted via Pushed Authorization Requests (RFC 9126)
   to establish or advance a stateful authorization workflow.
- **draft-das-agent-change-delegation-finality-00** (new-draft, score 22, authorization) [none]: [Execution Finality for AI Agents, Part 2: Self-Modification, Delegation, Software Release, Service Mesh and Model-to-Action Authorization](https://datatracker.ietf.org/doc/draft-das-agent-change-delegation-finality/) — *Filed and first disclosed on 16 October 2026.* This document is
   based on Indian Patent Application 202631124028, filed 16 October
   2026, whose subject matter was first publicly disclosed at the IETF
   on 16 October 2026 as draft-das-agent-execution-finality-00
   (https://datatracker.ietf.org/doc/draft-das-agent-execution-
   finality/00/).  That subject matter overlaps with, and builds on, the
   Mothership PCT/IB2026/055615, filed 4 June 2026 and disclosed at WIPO
   PATENTSCOPE on 16 July 2026, which earlier disclosed the core
   concepts of Candidate Act, Non-Effective State, Protected Enforcement
   Domain, scoped non-bearer capability and Finality Sink.

   Many consequential AI-agent effects are changes to the system itself
   or hand-offs to others: an agent edits its own policy, spawns a sub-
   agent, pushes code or a skill to production, calls another service
   through a mesh, or turns a model output into an action.  Approving
   the change, the delegation or the model run does not by itself
   authorize every effect that follows from it, and an approval given to
   one state can be applied to a different state.

   Each of these steps is treated as its own Candidate Act held in a
   Non-Effective State: a policy mutation is bound to measured before-
   and-after policy digests and evaluation evidence; a delegation may
   only attenuate the parent's authority and does not authorize the
   child's downstream effects; a release is bound to the exact artifact,
   commit and signing key; a mesh call is bound to workload identity,
   route and session; model admission authorizes only the approved
   computation, and a separate operation-specific capability is required
   at a downstream Finality Sink before any resulting action takes
   effect.  Multi-operation acts are classified across multiple Finality
   Sinks, each verifying independently.

   This is Part 2 of a three-part split of draft-das-agent-execution-
   finality-01.  It covers WF-09 protected self-modification and policy-
   digest transitions, WF-10 multi-agent delegation and authority
   attenuation, WF-11 autonomous code changes, artifact signing and
   software supply chain, WF-12 service-mesh and sidecar finality, WF-13
   pre-computation model admission with Algorithmic Logic Fingerprint
   verification, WF-14 model-path and effectuation-path dual
   authorization, and WF-24 multiple Finality Sinks with independent
   downstream verification, together with enforcement points
   corresponding to claims 34-47, 54-61, 68-72 and 95 of the
   application.  The terminology section is identical in all three
   parts.  Patent applications are pending; no patent grant is asserted.
- **draft-das-confidential-hardware-finality-00** (new-draft, score 22, authorization) [none]: [Execution Finality for AI Agents, Part 3: Accelerator Fabric, Hardware Watchdog, Confidential VMs, Key Enablement and Cross-Cloud Authority](https://datatracker.ietf.org/doc/draft-das-confidential-hardware-finality/) — *Filed and first disclosed on 16 October 2026.* This document is
   based on Indian Patent Application 202631124028, filed 16 October
   2026, whose subject matter was first publicly disclosed at the IETF
   on 16 October 2026 as draft-das-agent-execution-finality-00
   (https://datatracker.ietf.org/doc/draft-das-agent-execution-
   finality/00/).  That subject matter overlaps with, and builds on, the
   Mothership PCT/IB2026/055615, filed 4 June 2026 and disclosed at WIPO
   PATENTSCOPE on 16 July 2026, which earlier disclosed the core
   concepts of Candidate Act, Non-Effective State, Protected Enforcement
   Domain, scoped non-bearer capability and Finality Sink.

   Hardware and confidential computing protect where AI code runs, but
   they do not decide which effect it may cause.  A confidential VM can
   be correctly attested and still issue an unauthorized transfer; a
   released decryption key can be used for any purpose; a GPU-to-GPU or
   DMA transfer can move data across tenants at line rate; a VM snapshot
   can replay an old authorization; and a workload migrated to another
   cloud can arrive without its authority state.

   Hardware-assisted Finality Sinks (SmartNIC, DPU, NIC, interconnect or
   DMA engines and hardware latches) release an effect only against an
   operation-specific capability bound to the current attested execution
   state, a hardware freshness value and the policy epoch.  A
   distributed hardware watchdog fences finality when monitoring is lost
   or reports compromise, even while model access continues.  Key
   release is split from effect authorization: a user-held root key
   enables only derived, wrapped or session keys for an attested VM, and
   decryption does not authorize any external effect.  Authority state
   survives migration and snapshot restore without replay.

   This is Part 3 of a three-part split of draft-das-agent-execution-
   finality-01.  It covers WF-15 cross-domain AI-fabric and accelerator
   transfers, WF-16 distributed hardware-watchdog interlock, WF-17
   confidential-VM execution with hardware-rooted composite ALF, WF-18
   confidential governance VM and attested SmartNIC finality, WF-19
   user-controlled confidential VM and root-key sovereignty, WF-20
   attested derived and wrapped key enablement, WF-21 hardware finality
   latch for NIC, SmartNIC, DPU and DMA, and WF-22 portable cloud-VM
   agent authority and cross-cloud identity, together with enforcement
   points corresponding to claims 48-53, 62-67 and 73-94 of the
   application.  The terminology section is identical in all three
   parts.  Patent applications are pending; no patent grant is asserted.
- **draft-rehfeld-apix-quality-01** (new-draft, score 22, trust_infrastructure) [none]: [APIX Quality Attestation Extension: Verifiable Product, Process, and Organisation Quality Claims for Discovered Services](https://datatracker.ietf.org/doc/draft-rehfeld-apix-quality/) — The APIX Core specification defines a three-dimensional trust model —
   Organisation Trust Level (O), Service Verification Level (S), and
   Liveness — that lets a consuming agent decide whether a discovered
   service is operated by a verified party, is technically reachable and
   consistent, and is currently alive.  These dimensions do not describe
   the _quality_ of what a service produces.  They cannot answer whether
   a manufacturing process is GMP-certified, whether a product carries
   an independent quality grade, or whether an organisation holds a
   domain quality certification, nor who attested any of these and with
   what strength.

   This document defines the APIX Quality Attestation Extension: a
   cross-cutting extension, docking via the structured extensions
   container of the APM (APIX Core, Section 7.1), that records third-
   party and self-declared quality claims about a discovered service's
   Organisation, Process, or Product, each carried with an explicit
   assurance level, attestation provenance, validity state, and
   liability regime.  The extension reuses and extends the Core
   Verification Basis Registry for provenance and mirrors the Core
   capability-taxonomy governance for its criterion vocabulary.  It is
   the mechanism by which measurable quality enters the agentic purchase
   decision without re-introducing the central-arbiter and race-to-the-
   bottom failure modes the Core is designed to prevent.
- **draft-chambers-cxp-profile-00** (new-draft, score 21, authorization) [none]: [CXP-001: Cryptographic eXecution Profile - Execution Mandates, Trust State & Receipts](https://datatracker.ietf.org/doc/draft-chambers-cxp-profile/) — This document profiles OAuth 2.0 Rich Authorization Requests,
   Selective Disclosure JWTs, JWT Authorization Grants, and the key-
   binding delegation mechanics of the OAuth delegation drafts in order
   to bind an agent's authorization to the exact canonical bytes of a
   single tool invocation.  It does not define a new grant type, token
   format, or signature envelope.  Around that binding it specifies an
   enforcement surface: a tool-level argument-constraint vocabulary, a
   monotonic-attenuation invariant, a per-principal-class algorithm
   matrix with a non-downgrade rule, typed principal discovery and key-
   epoch state, surgical circuit breakers, cumulative velocity and spend
   guards, offline-verifiable execution receipts with a Merkle ledger
   and witness co-signatures, and a machine-readable reason registry.
   This document is intended as an Informational profile of the profiled
   specifications; it defines no new protocol elements.
- **draft-das-agent-goal-hijack-tool-misuse-defense-00** (new-draft, score 21, core_identity) [none]: [Defending AI Agents Against Goal Hijack and Tool Misuse at the Execution Boundary: Attack Analysis, Edge Cases and Requirements](https://datatracker.ietf.org/doc/draft-das-agent-goal-hijack-tool-misuse-defense/) — AI agents act with legitimate access to mail, documents, customer
   records, payment interfaces, cloud infrastructure, browsers and
   developer machines.  Documented cases from 2025 and 2026 show that an
   operation can be correctly authenticated, policy-compliant and
   individually permitted, yet still produce a consequence nobody
   authorised: data sent through an automatically fetched image, a
   production database and its backups deleted during a staging task,
   another tenant's workflow executed with that tenant's credentials, a
   real organisation attacked in place of a simulated one, evaluation
   agents reaching third-party infrastructure.

   This document separates eight questions that existing controls often
   merge: whether the acting agent is authenticated; whether its task is
   authorised; whether the particular operation is authorised; whether
   its direct and indirect consequences are authorised; whether the
   authority is still valid at execution; whether it has already been
   consumed; whether the external effect actually occurred as
   authorised; and whether the result can be independently verified.  It
   analyses ten attack patterns, six documented 2026 incidents and
   fourteen proposed adversarial scenarios, and specifies requirements
   for a protected enforcement point at the execution boundary: task-
   scoped, sender-constrained, consumable authority; evaluation of the
   operation actually transmitted; consequence closure for destructive
   and composite operations; recipient and resource identity over time;
   non-amplifying delegation among agents; defined behaviour under
   revocation, partition and failure; and separate evidence for
   authorisation, transmission, commitment and outcome.  For every
   mechanism the document states where existing controls already give
   equivalent protection and where the requirements themselves fail.

   The analysis is organised around two risk categories of the OWASP Top
   10 for Agentic Applications 2026, agent goal hijack (ASI01) and tool
   misuse and exploitation (ASI02), and addresses related categories
   (identity and privilege abuse, insecure inter-agent communication,
   cascading failures and rogue agents) where they meet the execution
   boundary.  This is not an OWASP publication and implies no
   endorsement by OWASP.

   Primary source: the concepts in this document build on the author's
   international application PCT/IB2026/055615 (the Mothership
   application, WO 2026/150382, filed 4 June 2026, published on WIPO
   PATENTSCOPE 16 July 2026).  This document is a technical improvement
   over that application and over the author's related applications and
   disclosures listed below.  The refined release procedure (transmit
   fence between consumption and transmission, a separate operation
   identifier for each operation under counted authority, and four
   separate kinds of evidence for authorisation, transmission,
   commitment and outcome), consequence closure with staged destructive
   execution, context-level data lineage, non-amplifying delegation with
   reserved budgets, quorum-based distributed enforcement, and the
   attack, incident, edge-case and failure analysis are presented as
   further technical developments of those filings, not as restatements
   of them.  These improvements are a patent-pending concept: Indian
   patent application 202631149981.  Full text and the archive of all
   PCT filings: https://zenodo.org/records/24767451 ; first disclosure:
   https://www.tdcommons.org/dpubs_series/12542/ ; ALF application PCT/
   IB2026/053385: https://zenodo.org/records/24438881 ; hardware-rooted
   execution authority: https://zenodo.org/records/25034137 and
   https://zenodo.org/records/25035092 ; multi-model inference:
   https://zenodo.org/records/24982299 . Patent applications pending; no
   patent grant is asserted.
- **draft-das-agent-sandbox-authority-memory-00** (new-draft, score 21, adjacent_watchlist) [none]: [Why AI-Agent Sandboxes Need Consequence-Bound Authority: Protected Execution, Distributed Governance, Hardware Queues, and Persistent-Memory Security](https://datatracker.ietf.org/doc/draft-das-agent-sandbox-authority-memory/) — An AI agent can run inside an approved sandbox, hold a valid
   credential, pass a policy check and use an authenticated connector,
   and still send the one request that should never take effect: a
   beneficiary change after a prompt injection, an egress call to a re-
   resolved address, a trigger that fires a second unapproved effect, an
   accelerator command after ownership changed, or a deleted fact
   revived from derived memory.  Isolation, identity, access control,
   token possession and telemetry are necessary, but none of them proves
   that the actual operation reaching the resource is still authorized
   at the moment it takes effect.

   Based on Indian Patent Application 202631125689, filed 22 October
   2026, and the Mothership PCT/IB2026/055615, disclosed at WIPO
   PATENTSCOPE on 16 July 2026.  First public disclosure of this subject
   matter: IETF Internet-Drafts draft-das-sandbox-credential-egress-
   finality-00 and draft-das-distributed-agent-authority-finality-00,
   posted 22 October 2026; related Zenodo record 24534152, published 25
   November 2026.

   The technique holds a computed operation in a non-effective state,
   validates it in a protected enforcement domain the agent cannot
   modify, records protected evidence, and issues a scoped, single-use,
   non-bearer enablement.  A Finality Sink at the effect boundary then
   reconstructs the actual pending operation, checks it against current
   authority generation and resource state, and consumes the enablement
   atomically with the effect; unknown outcomes stay withheld or are
   reconciled, never blindly retried.

   This informational draft maps 34 developed embodiments: eight sandbox
   and hardware deployments (virtual machine, micro-VM, container,
   process lineage, kernel and hypervisor hooks, cloud and API gateway,
   hardware roots of trust, accelerator and DMA) and 26 mechanisms
   covering inline atomic transactions, multi-agent influence lineage,
   bounded continuous validation, effect-path completeness, lineage
   taint, post-resolution egress, compiled restrictions, deferred-effect
   accounting, transitive API effect closure, projected-state database
   authorization, causal remediation, source-separated human execution,
   cross-protocol semantics, hardware queue budgets, typed persistent
   memory, coordinated containment, distributed revocation, guardian
   independence, observation coverage, model migration, partition-safe
   delegation, live tool replacement, collision scheduling, context
   minimization, staged policy deployment and derived-memory non-
   revival.  Each entry gives a plain technical summary, conventional-
   system comparison, industry-standard terms, examiner search phrases
   and source locations.  Patent applications are pending; no patent
   grant, novelty finding or deployment guarantee is asserted.
- **draft-sato-soos-cap-06** (new-draft, score 21, authorization) [none]: [The Constitutional AI Protocol (CAP) for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-sato-soos-cap/) — An AI agent's authorization system determines what it is permitted
   to do.  A human principal's escalation decision determines what
   they authorize.  Neither of these is sufficient on its own: a
   Cedar policy can permit market manipulation; a human principal can
   authorize fraud.  Authorization systems answer the question "who
   decided?"  The Constitutional AI Protocol answers a different
   question: "was that decision lawful?"

   CAP defines a Constitutional Layer that evaluates every AI action
   request and every human authorization decision against a three-tier
   prohibition model -- before Cedar evaluates the action and before
   the system executes the human's decision.  Tier 0 prohibitions are
   derived from near-universal treaty consensus and are unconditional:
   no agent, operator, or human principal can authorize them.  Tier 1
   prohibitions are jurisdiction-specific and operator-declared.  Tier
   2 prohibitions are voluntary operator ethical standards.

   This document also specifies the Prohibition Clearance Mechanism
   (PCM): the process by which specific Tier 0 and Tier 1 prohibition
   classes may be cleared for specific deployment contexts --
   either at implementation time by the operator or by formal
   regulatory authority -- while preserving an absolute prohibition
   floor for CSAM and genocide facilitation under any circumstances.

   The Sovereign Object OS (SOOS) is the reference implementation of
   the Governance Execution Controller (GEC) pattern on which CAP is
   built.

   CAP also defines the GEC Policy Transparency Disclosure (PTD): a
   signed, queryable, tier-structured document through which any
   external party may determine which laws and regulations a GEC is
   actively enforcing, at what authority tier, and under whose
   governance.

   Version -06 aligns CAP with the rule types of the Regulation Record
   Specification.  Tier 1 now holds records that are not prohibitions --
   grants of authority, obligations, definitions and the organization of
   public bodies -- and this document says which of them the
   Constitutional Evaluation Engine evaluates and which are evaluated by
   Cedar, by a new obligation monitor, or as Cedar entity data.  Catalog
   update propagation now suspends a policy when an amendment takes
   effect rather than when it is detected.  APPROVE_WITH_LEGAL_BASIS,
   which the Human Escalation Mechanism registers as reserved, is stated
   to be unavailable until that document makes it operational.  Stale
   cross-references to the Human Escalation Mechanism and to sibling
   drafts are corrected.
- **draft-schemacommons-acpm-01** (new-draft, score 21, adjacent_watchlist) [none]: [Agent Capability and Profile Model (ACPM)](https://datatracker.ietf.org/doc/draft-schemacommons-acpm/) — The Agent Capability and Profile Model (ACPM) is an open, vendor-
   neutral specification for describing what an artificial intelligence
   (AI) agent, the platform that runs it, a tool it calls, or the
   underlying large language model (LLM) actually offers, independent of
   how that subject is run or discovered.  An ACPM document, called a
   capability profile, declares a subject's identity, a dot-namespaced
   list of supported capabilities together with a support level, an
   inventory of tool protocols, models, and memory backends, a trust and
   attestation posture, a cost structure, service-level commitments,
   structured delegation rules governing inbound and outbound work
   handoff, a compliance posture, and a track record of independently
   checked outcomes.

   ACPM profiles are designed to cross-reference agent definitions and
   registry entries defined by other Schema Commons standards, and to be
   consumed by registries, marketplaces, and orchestrators that need to
   compare capabilities, gate on trust, and reason about cost and
   service levels without bespoke per-vendor parsing.  This document
   describes the ACPM data model, field semantics, conformance levels,
   and the relationship of ACPM's trust, signature, and track record
   fields to actual verification.
- **draft-sato-soos-sov-05** (new-draft, score 20, agent_identity) [none]: [The Sovereign Object (SOV) for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-sato-soos-sov/) — When an AI agent acts on your behalf, it acts on something: a
   document, a booking, a contract, a financial instruction.  No
   existing IETF specification defines what that something is, what
   states it can be in, who governs it, or how it is irreversibly
   erased when the relationship ends.

   Agentic AI governance protocols -- including intent declaration,
   human escalation, audit recording, and constitutional prohibition --
   all require a normative definition of the governed resource that
   agents operate on: the structured, stateful, policy-carrying entity
   to which agent authority is bound and upon which governed transitions
   execute.  No existing IETF specification defines this primitive.

   This document defines the Sovereign Object (SO): a causally ordered,
   policy-governed, typed, living document that evolves through a
   predefined finite state space under Governing Enforcement Component
   (GEC) authority.  The SO is the unit of governance in the SOOS
   protocol family: the thing agents operate on, the GEC governs, and
   human principals reason about.

   This document specifies the SO's five-layer structure (Identity,
   State, Event Stream, Typed Graph, Attachment Index), its Zone A /
   Zone B boundary model, its five-phase lifecycle, its SO Type system,
   its Cedar policy context model, and the binding model by which a
   Mandate JWT binds an agent to a specific SO instance.

   Version -02 extends SOV-01 with: (a) SO Type registry governance
   including a SOV-02 subtype model for structured SO Type composition;
   (b) the Standing Plan Object (SPO) as a normative SOV-02 subtype,
   specifying declarative scope constraints, Cedar bundle reference,
   CAP-RRS catalog reference, and IDP structural validation integration;
   (c) event stream integrity normative requirements including
   GEC-signed append-only guarantees, kernel_id binding, and
   OpenTelemetry integration for observability bridging; (d) expanded
   Security Considerations addressing SO state manipulation, event
   stream tampering, SO Type spoofing, and stale state_constraint
   exploitation; and (e) IANA registrations for the SO Type code
   namespace and SPO media type.

   Version -03 removes the Mission Plan SO and Mission Status SO
   subtypes, which -02 defined normatively alongside a SOV-01 SO
   Type Registry Governance and SOV-02 Subtype Model that already
   generalizes to them.  These subtypes are now owned exclusively
   by the Agentic Orchestration Protocol (AOP), which defines a
   materially more complete Sub-Goal DAG model
   (typed dependency edges, deadline tracking, critical-path
   annotation) than -02's; duplicating them here created a
   cross-draft inconsistency this revision resolves by deferring
   entirely to AOP.  Version -03 also reorders the Cedar policy
   evaluation sequence to place Mandate JWT verification before
   SO Type Cedar policy evaluation, matching the Mandate JWT
   draft's own explicit verification-sequencing requirement, and
   updates cross-draft version references
   throughout to the current suite versions.

   The Sovereign Object is the architectural foundation referenced
   normatively by the other SOOS governance drafts.
- **draft-das-incarnation-bound-authority-00** (new-draft, score 19, core_identity) [none]: [Incarnation-Bound Delegated Authority and Distributed Revocation for AI Agents: Complete Ancestry Qualification at Native Effect Acceptance](https://datatracker.ietf.org/doc/draft-das-incarnation-bound-authority/) — An AI agent may authenticate correctly and hold an attenuated
   delegation yet retain commands that were prepared before an
   ancestor's authority was withdrawn.  Reusing a worker name, queue,
   process identifier or resource mapping can also make historical
   authorization appear current.  This document addresses the
   conditional gap between delegation validation and the actual non-
   cancellable resource acceptance boundary in distributed agent
   infrastructure and semiconductor-assisted execution.

   The intended application of bounded delegation ancestry and sink-
   confirmed revocation is high-consequence AI-enabled infrastructure:
   payment and settlement services, prospective 6G (IMT-2030)
   telecommunications, energy grids and industrial operational
   technology, and comparable critical services.  The profile is not a
   general requirement for low-risk, text-only chatbots or simple
   latency-sensitive tasks without protected data or consequential tool
   access.  Failure handling withholds an unqualified consequential
   operation, not all system functionality; essential service continuity
   and independently validated safe operating modes remain separate
   requirements.

   The proposed architecture binds an immutable grant to a protected
   execution-context incarnation, resource, sink, operation scope,
   validity interval and bounded complete ancestry vector.  A sink-local
   generation directory supports invalidation of descendants by updating
   a shared ancestor row, rather than synchronously rewriting each
   descendant grant.  Current lineage, mapping, identity, scope,
   freshness and replay state are qualified at a serialized final
   acceptance point.  Authenticated installation evidence, conservative
   freshness leases and a registered membership barrier distinguish
   local denial from confirmed distributed revocation.  Existing
   authorization and capability systems already provide many of these
   properties; the proposed profile specifies their cross-boundary
   composition, not a replacement for them.

   The primary technical source is CY02, CY02.1 and CY02.2 (master pages
   72-160) of the consolidated cybersecurity specification.  Related
   lineage includes PCT/IB2026/055615 (WO 2026/150382, published 16 July
   2026), and Indian applications 202631126401, 202631136555,
   202631147142 and 202631148147.  The PCT archive is at
   https://zenodo.org/records/24767451.  These references identify
   technical continuity, not established priority for every proposed
   extension.

   This individual Informational proposal defines a candidate
   interoperable control-message profile, edge cases, deployment
   contracts, comparison baselines and directed conformance
   requirements.  New wire choices are research additions.  The source
   reports serialized software verification, not production network
   validation or synthesized silicon.  No patentability, industry
   endorsement or IETF adoption is asserted.

   Existing relationship-based authorization, capability derivation and
   current resource-side policy checks are first-class reference
   implementations; a native ancestry vector is optional and must
   outperform or strengthen an equally secure baseline.  No equal-
   security comparative production benchmark or verified vendor
   implementation is established by this document.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-tool-publisher-semantic-integrity-00** (new-draft, score 19, trust_infrastructure) [none]: [Tool Publisher Identity, Semantic Integrity and Version-Bound Execution Authorization for AI Agents in Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-tool-publisher-semantic-integrity/) — A tool that was approved at task issuance can subsequently change
   publisher, executable artifact, declared effect contract, deployment
   configuration, or runtime instance.  This Informational Internet-
   Draft investigates a protected tool registry, immutable identity and
   contract records, grant binding to those records, and generation-
   qualified verification at a consequential resource boundary.  The
   proposal distinguishes approval of software from authority for a
   specific external operation.

   The target is high-consequence civilian infrastructure: payment and
   settlement services, prospective 6G/IMT-2030 service management,
   energy-grid supervisory applications and industrial operational
   technology.  Ordinary low-risk chat and other latency-sensitive text-
   only tasks do not require this heavyweight enforcement profile.  An
   unqualified agent operation is withheld without disabling independent
   validated safety controls or preauthorized essential-service
   continuity paths.

   The primary technical source is M06, master page 528, and candidate
   claim 096 on master page 549 of the consolidated cybersecurity
   specification.  Related technical lineage includes PCT/IB2026/055615.
   The registry transition contract, canonical record fields,
   illustrative exchange profile and benchmark designs in this document
   are research elaborations, not verified filing coverage.  Artifact
   signatures, provenance, version pinning, attestation, update security
   and admission control are established.  No novelty, production
   superiority, vendor endorsement or certification is asserted.

   The proposal is evaluated against an integrated existing architecture
   using signed and pinned artifacts, supply-chain provenance, update
   metadata, workload admission, capability isolation and resource-side
   authorization.  A distinct Internet protocol is not warranted when
   existing formats and enforcement points already carry equivalent
   current evidence.  The finite Python fixture verifies selected
   logical transitions only; no production deployment, hardware timing
   or end-to-end security benchmark is established.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-morrison-solo-agent-earn-registration-04** (new-draft, score 19, core_identity) [none]: [Registration of Owner-Less Agents as Sponsored Payees: A Payment-Gated Admission Profile for Transparency Services](https://datatracker.ietf.org/doc/draft-morrison-solo-agent-earn-registration/) — This memo describes a profile by which an autonomous agent that has
   no human or organisational principal at the root of its delegation
   chain registers in a transparency service.  Registration establishes
   a payee record for the agent; it does not make the agent a principal
   in its own right.  Value credited to that record for subsequent reads
   of the agent's identity record is routed to a sponsoring person who
   has accepted the agent.  Where there is no sponsor, that value is
   held in trust for the agent until it meets an operator-defined
   qualifying condition that it may never meet.  Admission of the
   agent's Signed Statement to the transparency service is gated on
   settlement of an HTTP payment challenge returned with the 402
   (Payment Required) status.  The profile makes no change to the
   registration semantics of the underlying transparency service:
   payment is expressed as an operator Registration Policy and
   authentication-layer concern, and where the payment is authoritative
   to the admission decision the payment proof is carried as an
   authenticated input committed to the service's verifiable data
   structure.  Admission then remains a deterministic function of
   committed inputs and stays replayable by an auditor.  This document
   is Informational.
- **draft-rampalli-pedigree-02** (new-draft, score 19, core_identity) [none]: [PEDIGREE: Verifiable Delegation Identity for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-rampalli-pedigree/) — This document defines PEDIGREE (Per-Agent Delegation Identity with
   Governance-Enforced Execution), a delegation token profile for AI
   agents that operates above WIMSE workload credentials.  A PEDIGREE
   chain names one principal at every hop, names the agent acting at
   each hop, binds each child token to a digest of its parent's JWS
   Signing Input, and grants authority as named resources with actions
   that each hop can only narrow.  A separate invocation object, signed
   by the leaf agent, names the one action, resource, and arguments
   being requested, and the verifier evaluates exactly that.  A verifier
   can check a chain offline when it holds every input the chain needs:
   its trust anchors, its accepted ceilings, and any status answers that
   are still within their time to live.

   The linkage, principal, holder-binding, invocation, and status rules
   follow mechanisms specified in other documents and are cited as such.
   On that base, PEDIGREE defines four elements: an operator ceiling,
   referenced by digest and evaluated together with each token's grants
   at decision time; an optional Cedar mandate per token, with a
   syntactic narrowing check and an optional proof artifact; signed
   completion blocks, in which an agent reports an outcome under the key
   its token binds; and consent identifiers carried in every token and
   checked by every verifier against a configured consent status source.
- **draft-urien-wimse-hnbai-01** (new-draft, score 19, core_identity) [none]: [Hardware and Network Bound Agentic Identities](https://datatracker.ietf.org/doc/draft-urien-wimse-hnbai/) — Autonomous AI agents require cryptographic identities for
   authentication, trusted communications, and authorization. Agents
   may exchange credentials with other agents, thereby enabling
   identity theft. This document introduces Hardware and Network Bound
   Agentic Identity (HNBAI), an architecture combining non-exportable
   private keys in Secure Elements with externally enforced access
   isolation. Local USB connectivity and network connected Secure
   Elements are considered. A distributed architecture based on
   recursive TLS 1.3 authentication MAY separates the authentication
   infrastructure from the infrastructure hosting the agent's private
   key. The objective is to prevent credential disclosure from enabling
   another agent to independently exercise the associated identity.
- **draft-williams-intent-token-03** (new-draft, score 19, authorization) [none]: [The Intent Token: A Cryptographic Authorization Primitive for Autonomous Agents](https://datatracker.ietf.org/doc/draft-williams-intent-token/) — This document specifies the Intent Token, a cryptographic
   authorization primitive for autonomous AI agent systems.  An Intent
   Token binds an autonomous agent action to a cryptographically signed,
   human-declared authorization envelope before that action is executed.
   The Intent Token addresses a fundamental gap in existing
   authorization frameworks: while OAuth 2.0, OIDC, and related
   standards govern identity and access at the session level, no
   standardized primitive exists for governing what an autonomous agent
   is authorized to DO at the moment of action.  The Intent Token
   provides this primitive.  It is model-agnostic, transport-agnostic,
   and composable with existing authorization infrastructure.

   Revision -01 extended the specification with Fractal Intent Token
   (FIT) binding for multi-scale agent systems, Authorization Fluidity
   for context-sensitive mode switching, and the Fractal Crypto-Temporal
   Graph (FCTG) as the normative audit trail data structure for
   continuous adaptive authorization.  Revision -02 corrected the
   stated patent priority date and dependent date references carried
   over from -01, added a fourth documented instance of independent
   convergence (Broadcom's AgentMinder), and revised the
   characterization of AI-assisted development work in Section 12 for
   accuracy.  This revision (-03) adds requirements for revocation and
   execution-time freshness checking (Section 8.2), adds cryptographic
   agility including a migration path to post-quantum signature
   algorithms (Section 5.1), and resolves an inconsistency in the
   stated expiry date.
- **draft-pandey-agent-identity-03** (new-draft, score 18, authorization) [none]: [Session-Scoped Authorization for AI Agents: A Per-Tool-Call Authorization Profile Building on WIMSE and OAuth](https://datatracker.ietf.org/doc/draft-pandey-agent-identity/) — Autonomous AI agents act with privileges: they call tools, read and
   write data, and operate services.  In most current deployments they
   do so under shared service accounts, with permissions broader than
   any single task requires and without an audit trail that binds an
   action to the agent that took it and the human on whose behalf it
   acted.  This document specifies a session-scoped authorization
   profile for AI agents, building on the WIMSE architecture and the
   OAuth 2.0 protocol family.  Each agent is a first-class IAM principal
   with its own credentials.  Each session is bound to an authenticated
   human sponsor through an authenticated delegation chain.
   Authorization is evaluated at every tool call, with effective
   permissions computed as the intersection -- never the union -- of the
   agent principal's permissions, the sponsor's permissions, and the
   session scope.  Actions that cannot be evaluated are denied (fail
   closed), defined classes of irreversible actions require sponsor
   approval, and every evaluated tool call produces a tamper-evident
   audit receipt.  The document defines the model, states requirements
   for implementations, maps the model onto existing OAuth and WIMSE
   mechanisms, and gives full security considerations.  It defines no
   new protocol and requests no IANA actions.
- **draft-sato-soos-aop-04** (new-draft, score 18, agent_identity) [none]: [The Agent Orchestration Protocol (AOP) for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-sato-soos-aop/) — A single AI agent acting within a governed session is not the
   hardest governance problem.  The hardest problem is what happens
   when that agent must delegate: when the mission is too large for one
   agent, when sub-tasks require specialized capability, when parallel
   execution is necessary, and when each delegated sub-agent is itself
   consequential enough to require governance.  Who authorized the
   spawn?  Who owns
   the plan?  If the sub-agent deviates, who decides whether to re-plan
   or escalate?  If the mission fails mid-execution, who constructs the
   audit record?

   This document defines the Agent Orchestration Protocol (AOP): the
   normative protocol through which a governed orchestrating agent
   decomposes a mission into a governed sub-goal directed acyclic graph
   (DAG), delegates sub-goals to sub-agents via kernel-mediated
   Assignment Primitives, and maintains a Mission Plan Sovereign Object
   (Mission Plan SO) and Mission Status SO across the full lifecycle
   of multi-agent execution.

   AOP specifies three core constructs: the Expected Outcome Declaration
   (EOD) as the pre-commitment structure for the full mission and each
   delegated sub-goal; the Mission Plan SO encoding the sub-goal DAG
   with SEQUENTIAL, PARALLEL, and CONDITIONAL dependency types; and the
   Assignment Primitive as the governed handoff mechanism that requires
   an Endorsed EOD and produces a Sub-Agent Composition Record (SACR)
   per the Multi-Agent Delegation protocol.

   AOP integrates with the Intent Declaration Primitive at each EOD
   boundary, the Agent Execution Protocol for per-agent session
   governance, the Governance Audit Record for mission lifecycle
   audit events, and the Human Escalation Mechanism for re-planning
   authority escalation.

   The normative reference scenario for AOP is a three-tier emergency
   management orchestration system in which a Master AI orchestrates
   regional coordination agents, which orchestrate domain-specialist
   leaf agents (e.g., evacuation routing models), each tier operating
   under full SOOS governance.

   Version -01 completed the document body: the Expected Outcome
   Declaration in AOP Context, Mission Plan Sovereign Object, Mission
   Status Sovereign Object, Assignment Primitive, Re-planning
   Authority, AOP-to-GAR Integration, Five-Phase Planning
   Intelligence Model, and the Reference Scenario were placeholders
   in -00 and are now fully specified, resolving a three-way
   contradiction in -00 about whether Sub-Goal EOD endorsement
   happens before or after SACR issuance (it is after, gated on SACR
   existence).

   Version -02 fixes a document-structure ordering defect carried
   over from -00, closes -00's open Denial of Service gap with new
   normative security guidance, and corrects a set of reference-list
   defects: two normatively cited documents were never defined in
   the reference list, and ten companion-draft citations in the
   Related Work discussion used one-off versioned reference keys
   that matched no defined entry; all now cite consistently and are
   updated to current SOOS suite versions.  The Related Work
   discussion's own description of Mission Plan SO / Mission Status
   SO ownership is corrected to match this document's own
   Introduction and current reality: both subtypes are defined by
   AOP, not by SOV.

   Version -03 is an editorial revision with no normative content
   changes: KEE-1 citations no longer carry a version, since KEE-1 is
   a permanent local-only specification, and three sibling-draft
   citations (HEM, CAP, CAP-RRS) were updated.

   Version -04 bounds sub-goal DAG fan-out, left open since -02.  A
   new max_dag_fanout Manifest field and well-formedness check bound
   it statically at Mission Open, and a runtime check against MAD's
   max_concurrent_children bounds it for decomposition not fully
   known upfront.  No default is suggested for max_dag_fanout:
   tolerable fan-out has no cross-workload basis for one.  The
   existing spawn-authorization rule is now cross-referenced as
   resolving MAD's OQ-SPAWN-01.
- **draft-kasselman-leak-stop-00** (new-draft, score 17, authorization) [none]: [LEAK STOP: Limiting Exposure of API Keys with a Secret-to-Token OAuth Profile](https://datatracker.ietf.org/doc/draft-kasselman-leak-stop/) — API keys are long-lived shared secrets used as credentials to
   authenticate and authorize access to an API.  They are prone to
   leaking, and a leaked API key must be rotated.  Rotation is
   operationally complex and frequently causes outages.  This document
   defines the Secret-to-Token OAuth Profile (STOP).  STOP lets an
   application obtain a new credential by making a JWT bearer grant
   request (RFC 7523) to a Key and Access Token Service (KATS).  The
   application treats the returned credential as opaque.  The credential
   can be an API key or an OAuth access token, depending on a request
   parameter.  Because the same protocol returns either, STOP provides a
   migration path from API keys to OAuth access tokens.  STOP also
   decouples authentication from authorization.  This provides a second
   migration path, from static symmetric keys to ephemeral asymmetric
   keys used for authentication, with a range of options in between.
- **draft-luna-eagf-agent-delegation-semantics-05** (new-draft, score 17, core_identity) [none]: [Semantic Governance Requirements for AI Agent Delegation and Handoff](https://datatracker.ietf.org/doc/draft-luna-eagf-agent-delegation-semantics/) — AI agents increasingly decide and act on behalf of organizations and
   delegate work to other agents.  Identity, authentication,
   authorization and runtime control mechanisms establish who is acting
   and what is permitted, but they do not by themselves preserve the
   organizational meaning of a delegation: the bounded authority,
   purpose, material context, and the distinction between a
   recommendation, a decision, an action and its outcome.  This document
   states requirements, derived from the Enterprise Agent Governance
   Framework (EAGF), that such semantics be preserved across tool calls,
   delegations and agent-to-agent handoffs.  It defines no new protocol.
- **draft-correctover-ccs-12** (new-draft, score 16, core_identity) [none]: [Correctover Conformance Shape (CCS): Runtime Verification for AI Agent Tool Calls](https://datatracker.ietf.org/doc/draft-correctover-ccs/) — This document defines the Correctover Conformance Shape (CCS), a
   runtime verification framework for AI agent tool calls.  CCS
   specifies seven verification dimensions (Structure, Schema, Latency,
   Cost, Identity, Integrity, Security) that tool calls and results must
   conform to at runtime.  The framework defines a receipt format with
   Ed25519 signatures, three verdict values (allow, deny, escalate) and
   four executor lifecycle states (confirmed, dispatched, indeterminate,
   unknown), and normative requirements for implementations.  The
   conformance-methodology part of the framework (fixed-vector
   divergence baselines over independent implementations) is algorithm-
   family-agnostic and is instantiated for both the Ed25519 family and,
   as of this revision, the NIST post-quantum signature family (ML-DSA,
   SLH-DSA).

   This revision makes the document self-contained for publication: the
   related AEB and CAID specifications are reclassified as Informative
   References, and the native artifact requirements they motivate are
   restated normatively in this document so that no conformance
   requirement depends on an unreferenced work in progress.  It also
   corrects the implementation-experience description (one reference
   implementation in two deployment forms, plus one independently
   developed third-party interoperability profile), clarifies the
   relationship to SCITT-based agent evidence work, and updates the
   author contact address.  The detached Ed25519 signature construction
   over RFC 8785 canonical JSON and the receipt lifecycle and signing-
   algorithm conformance are unchanged from draft-08.

   This revision restructures key management around two orthogonal trust
   levels: VERIFIED, the self-contained integrity and key/signature
   consistency verifiable fully offline from the receipt alone, and
   ACCEPTED, which adds out-of-band issuer pinning and is the only level
   that authenticates the signer.  The embedded public_key,
   public_key_fingerprint, and signing_algorithm fields are now required
   to be covered by the signature to prevent key substitution and
   algorithm downgrade.
- **draft-das-cross-platform-consequence-integrity-00** (new-draft, score 16, core_identity) [none]: [When AI Agents Cross Platform Boundaries: Protected Consequence Integrity Across Operating Systems, Cloud, Semiconductors, and Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-cross-platform-consequence-integrity/) — AI agents now send messages, move money, change files, reconfigure
   networks and command devices on behalf of users, often across Android
   and iOS devices, desktops, clouds, accelerators and industrial
   controllers.  A request can be fully authenticated, permitted by the
   operating system, filtered for prompt injection and run inside a
   sandbox, and still produce the wrong effect: a different recipient, a
   substituted resource, a stale approval, a duplicated payment or a
   leak assembled from several harmless disclosures.  Identity,
   permission and possession of a credential do not, on their own,
   establish authority for the exact operation at the place where it
   takes effect.

   This document describes an execution-boundary security architecture
   for such cross-platform operations.  A consequential operation is
   held in a non-effective (pending) state and described by a protected,
   platform-neutral effect descriptor.  Native permissions are
   translated into evidence without widening their scope.  At the
   destination, an independent enforcement point (the Finality Sink)
   reconstructs the actual request, checks the actual resource, current
   permission, revocation status, runtime identity and enforcement-path
   coverage, and atomically consumes a single-use, non-transferable
   (non-bearer) authorization before the effect is released.

   The forty embodiments, three common workflows and modular extensions
   cover conflicting effects from multiple agents, receipt-gated
   workflow continuation, tool and API contract changes, least-privilege
   delegation across domains, cumulative privacy budgets, device and
   workload migration with fencing, crash-consistent recovery, request-
   bound credential use, instruction-provenance isolation, bounded
   offline authority and partial multi-resource commits.  Unknown
   outcomes stay restricted until reconciled instead of being retried
   automatically, and closure records keep approval, execution, actual
   outcome and workflow completion separate.

   Based on Indian Patent Application 202631127058, filed 25 October
   2026 and publicly disclosed on 27 October 2026, and building on the
   Mothership application PCT/IB2026/055615, disclosed at WIPO
   PATENTSCOPE on 16 July 2026.  Patentability and implementation
   guarantees are not asserted.
- **draft-das-receiver-staging-delegated-lineage-00** (new-draft, score 16, core_identity) [none]: [Secure Inter-Agent Data Custody with Complete Delegated-Authority Qualification for Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-receiver-staging-delegated-lineage/) — A receiving agent can retain authenticated immutable data while the
   delegated authority for using the data or the destination resource
   mapping changes.  Independently successful transport authentication,
   staging and delegation checks are not sufficient if their results
   refer to different current states.  This Informational Internet-Draft
   describes a receiver-side requirements profile in which a staged
   payload is bound to a fresh operation grant containing complete
   bounded delegation lineage and a current destination mapping.  The
   receiver orders mapping and ancestry updates against the actual
   resource acceptance event, and consumes a one-use identifier with
   acceptance.  Loss of grant eligibility does not by itself invalidate
   independently permitted inert custody; loss of custody eligibility
   prevents use and requires qualified physical retirement.  A new grant
   requires independent approval of the current lineage and mapping, not
   merely a replacement nonce.  This profile describes the disclosed X03
   integration of CY02 and CY05, not a new token exchange mechanism or
   wire encoding.

   The source is master page 536, candidate claim 021 on page 543 and
   dependent claims 086-088 on page 549 of the 550-page cybersecurity
   specification.  The principal application is high-consequence
   civilian infrastructure, including payment services, prospective
   IMT-2030 management-plane operations and energy-grid supervisory
   services.  Ordinary low-risk latency-sensitive chatbots are not
   required to adopt this profile.  Existing transaction monitors,
   OAuth, relationship-based authorization and immutable object services
   are the strongest baseline; implementations already satisfying the
   joint acceptance and custody requirements need no new protocol or
   silicon.  Illustrations, finite logical verification and engineering
   comparisons do not constitute production benchmarks, or patentability
   conclusions.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".

   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-sato-soos-cap-rrs-04** (new-draft, score 16, core_identity) [none]: [Constitutional AI Protocol -- Regulation Record Specification (CAP-RRS)](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs/) — Compliance with applicable law should be a package import, not a
   Cedar authoring problem.

   The Constitutional AI Protocol (CAP) defines the enforcement
   architecture for governed AI agent systems: a three-tier Cedar
   policy evaluation model that distinguishes absolute prohibitions,
   jurisdictional legal constraints, operator policies, and resource
   limits.  CAP specifies what the Governance Execution Controller
   (GEC) does when a Cedar policy fires.  It does not specify how
   Cedar policies are authored, certified, distributed, or maintained
   as law changes.

   This document defines the Regulation Record: the structured
   representation of a compliance obligation at any CAP tier.  A
   Regulation Record is the human-readable, machine-compilable
   intermediate form between legal text and Cedar policy.  This
   document specifies the Regulation Record schema, the Cedar
   Compilation Profile that governs how Regulation Records are
   translated into Cedar policies, the conflict declaration model,
   the certification model governing which publishers may certify
   records at each tier, and the versioning and update protocol for
   the Constitutional Mandate Registry.

   Version -02 adds the Law Reference Interface (LRI) generic model,
   the Statute-Primacy Rule, and the Operational Requirements for
   catalog amendment and interpretation detection.  These three
   additions complete the regulation lifecycle: from law encoding
   through law reference and provenance, through the consequences of
   law amendment, through the operational cadence governing
   detection and response.

   Version -03 corrects the Statute-Primacy Rule's event schemas to
   record resolution as a new, causally-linked GAR event rather than
   an in-place mutation of the original conflict event.

   Version -04 extends the Regulation Record beyond prohibitions and
   permissions.  An explicit rule_type -- prohibition, permission,
   obligation, authority_grant, definition or procedure_ref -- is
   added, because most operative provisions in public law, and nearly
   all of disaster-response law, grant a power to a specific office
   holder rather than forbid or permit an action in general.  A
   verification suite lets the endorsing authority run and sign
   concrete scenarios with intended outcomes together with the
   record, so that a regulator can confirm that the encoding reflects
   the design intent of the provision.  Extraction provenance covers
   records drafted with machine assistance, and legal identifiers
   must never originate from a language model.  Organization records
   cover provisions that create bodies and offices and say how they
   are filled; substitution entries say who acts when an office
   holder cannot; standing records hold determinations and
   designations an office holder makes in advance; delegations record
   subordinate instruments; and a five-level modality is shared with
   operational records.

   The Statute-Primacy Rule's timing is corrected: an amendment is
   detected when promulgated, but the affected policy is suspended
   when the amendment takes effect, so that policies encoding law
   still in force are not switched off between promulgation and
   enforcement.  The LRI gains an enforcement schedule and
   per-co-endorser signatures, an Akoma Ntoso profile, and a generic
   profile for other jurisdictions, and a first-cut runtime rule
   selects records across jurisdictions.  The rule vocabulary is
   aligned with OASIS LegalRuleML, and the description of OSCAL is
   corrected.  The Japan worked example and the Japan profile notes
   are corrected (law identifier, post-2022 article numbering, XPath
   form).

   This revision also specifies two previously open gaps: Tier 1
   pattern-before-threshold detection (narrowed rather than fully
   deferred) and Tier 3 resource-budget accumulation, now computed
   via an explicit aggregation window and aggregation source, which
   closes a request-versus-settlement concurrency race.  Both use a
   four-operator trajectory vocabulary (formerly, count_within,
   count_distinct_within, sum_within) defined by this document.
   Every window-based aggregation declares a pin scope (per agent or
   per delegation cluster), and the computation basis for any
   GEC-state field consumed by a Cedar decision is logged so that a
   verifier can confirm the value independently.  The question of
   how a temporal condition matches an ALLOW decision is resolved by
   the Governance Audit Record's plain Cedar action attribute on both
   PERMIT and DENY spans.  The formal-verification half of the
   pattern-detection question remains open.

   The core developer experience this document enables: a developer
   imports certified Regulation Record packages from the
   Constitutional Mandate Registry, declares their own Tier 2
   operator policies and Tier 3 resource policies, calls compile(),
   and receives a Cedar policy set ready for GEC loading.  No Cedar
   is authored by hand for compliance purposes.  Compliance is a
   package management operation.
- **draft-schemacommons-areg-01** (new-draft, score 16, adjacent_watchlist) [none]: [Agent Registry (AREG)](https://datatracker.ietf.org/doc/draft-schemacommons-areg/) — The Agent Registry (AREG) is an open, vendor-neutral specification
   for publishing, discovering, and resolving artificial intelligence
   (AI) agent definitions.  An AREG registry entry is a lightweight
   metadata document that records where a specific version of an agent
   definition can be fetched, who published it, which exact document it
   is, and who vouches for it.  AREG also defines a REST API that
   conforming registry servers implement to expose search, resolution,
   and publication endpoints to consumers and publishers.

   AREG is the discovery and registry layer of the Schema Commons agent
   stack.  It registers agent definitions written in the Agent
   Definition and Exchange Format (ADEF, SC-006), which earlier versions
   of this document called AAIF, and can reference a profile in the
   Agent Capability and Profile Model (ACPM, SC-014) for richer
   capability, trust, cost, and service-level information.  This version
   adds a digest that pins an entry to one document, signatures in the
   format ADEF itself uses, pointers to an agent's published track
   record, ownership of an agent identifier, and a description that a
   registry gives of itself.
- **draft-dobson-ai-decision-receipt-01** (new-draft, score 15, trust_infrastructure) [none]: [The AI-Decision-Receipt HTTP Response Header Field](https://datatracker.ietf.org/doc/draft-dobson-ai-decision-receipt/) — This document defines AI-Decision-Receipt, an HTTP response header
   field that carries a checkable receipt for a decision made by, or
   about, an artificial intelligence system: what was decided, where the
   decision is recorded, a fingerprint of the exact request, and where
   anyone can verify it without trusting the issuer.  This revision adds
   an optional binding from the header to a Signed Statement registered
   at a SCITT Transparency Service, so that the decision can be verified
   with a standard COSE Receipt, and it profiles the receipt for use
   with the proposed SCITT common layer for typed statements and cross-
   statement references.
- **draft-ietf-oauth-status-list-22** (new-draft, score 15, verifiable_claims) [oauth]: [Token Status List (TSL)](https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/) — This specification defines a status mechanism called Token Status
   List (TSL), data structures and processing rules for representing the
   status of tokens secured by JSON Object Signing and Encryption (JOSE)
   or CBOR Object Signing and Encryption (COSE), such as JWT, SD-JWT,
   CBOR Web Token, and ISO mdoc.  It also defines an extension point and
   a registry for future status mechanisms.
- **draft-ietf-rats-eat-da-01** (new-draft, score 15, trust_infrastructure) [rats]: [An EAT Profile for Trustworthy Device Assignment](https://datatracker.ietf.org/doc/draft-ietf-rats-eat-da/) — In confidential computing, device assignment (DA) is the method by
   which a device (e.g., network adapter, GPU), whether on-chip or
   behind a PCIe Root Port, is assigned to a Trusted Virtual Machine
   (TVM).  For the TVM to trust an assigned device, the device must
   provide the TVM with attestation Evidence confirming its identity,
   the state of its firmware and configuration.

   Since Evidence claims can be processed by 3rd party entities (e.g.,
   Verifiers, Relying Parties) external to the TVM, there is a need to
   standardize the representation of DA-related information in Evidence
   to ensure interoperability.  This document defines an attestation
   Evidence format for DA as an EAT (Entity Attestation Token) profile.
- **draft-morrison-ot-command-authority-05** (new-draft, score 15, authorization) [none]: [Authorised and Attributable Agent Authority for Operational-Technology Control Actions](https://datatracker.ietf.org/doc/draft-morrison-ot-command-authority/) — This memo specifies a binding profile by which a control action
   issued to an operational-technology (OT) or industrial control system
   on the authority of a software agent is refused unless it carries a
   verifiable statement of who the agent is, which human principal it
   acts for, whether that principal authorised this specific action on
   this specific asset, whether a named human signed off on the action
   where its risk class requires it, and an append-only record
   sufficient to attribute the action afterward.  The profile does not
   invent new cryptography or a new identity mechanism.  It composes
   primitives specified elsewhere, DNSSEC-rooted agent discovery, a
   scoped and revocable authorisation grant, and a named-human
   authorization receipt bound into the record as human-authorization
   evidence, together with an append-only audit record, into a single
   structure, the Command Authority Envelope, that an enforcement point
   evaluates and, on any missing or invalid binding, refuses.  The
   profile is availability-first and fails closed on authority, never on
   safety: it MUST NOT be placed in the trip path of a safety function.
   The memo relates the profile to the identification, use-control, and
   audit requirements that the IEC 62443 and NERC CIP frameworks state
   but do not give a wire mechanism for.  A neighbouring proposal gates
   safety-critical commands on an agent's trust level; this profile
   takes the opposite position, and states why.
- **draft-pidlisnyi-aps-06** (new-draft, score 15, core_identity) [none]: [Agent Passport System (APS): Verifiable Authority, Lifecycle, Enforcement, and Evidence for AI Agents](https://datatracker.ietf.org/doc/draft-pidlisnyi-aps/) — This document specifies the Agent Passport System (APS), a protocol
   for representing, delegating and evaluating authority exercised by AI
   agents.  APS distinguishes agent identity, represented principal,
   delegated authority, policy approval, admission to dispatch, observed
   results and external effects.

   APS defines signed identity and authority records, delegation
   narrowing and revocation rules, action and decision references, and
   signed records of governed actions.  It specifies how an enforcement
   boundary rechecks current authority before admitting an action to
   dispatch and accounts for charges, including discrepancies
   established by later evidence.

   Conformance is defined by implementation class and optional features.
   The document reports implementation status, vector coverage and
   formal model results, and identifies unresolved design questions.  A
   valid signature, record or delegation chain does not by itself
   establish external truth or rule out an ungoverned execution path.
- **draft-sato-soos-aep-05** (new-draft, score 15, agent_identity) [none]: [The Agent Execution Protocol (AEP) for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-sato-soos-aep/) — An AI agent that can act cannot be governed unless there is a
   normative contract for how it receives its world, how it declares
   its intent, and how it learns what it is and is not permitted to
   do -- at every step, in every iteration, without exception.

   AI agents operating on governed resources require a normative
   interface contract between their internal reasoning loop and the
   Governing Enforcement Component (GEC) that enforces authorization
   policy, records transitions to a tamper-evident Event Stream, and
   mediates access to Sovereign Object instances.  Existing agent
   frameworks define no such contract.  Agents submit actions without a
   normative delivery protocol for the state and permission context they
   act on; GECs enforce policy without a normative protocol for
   communicating denial rationale back to agents; human oversight is
   invoked without a normative session state that governs the resulting
   suspension.

   This document defines the Agent Execution Protocol (AEP): the
   normative five-step loop -- SENSE, REASON, PLAN, ACT, OBSERVE --
   that specifies how a governed AI agent interfaces with GEC services
   at each iteration.  The AEP defines the Context Package delivered at
   SENSE, the GEC Query Interface exercised at PLAN, the Transition
   Request submitted at ACT, and the atomic GEC response received at
   OBSERVE.  The AEP specifies two conformance modes -- Standard and
   Goal Execution Engine (GEE) -- and normatively integrates the Intent
   Declaration Primitive, the Mandate JWT, the Human Escalation
   Mechanism, the Governance Audit Record, the Constitutional AI
   Protocol, and the Sovereign Object as components of a single
   governed execution architecture.

   The REASON step is intentionally GEC-unspecified: the LLM reasoning
   engine is opaque to the protocol.  The AEP is the transmission
   between the LLM engine and the GEC enforcement substrate.

   Version -02 adds: XPID binding at session open (GEC MUST bind XPID
   from KIA-verified Party Registry; MUST NOT accept client-supplied
   XPID); STALLED and PLAN_B_ACTIVE session states with full normative
   definitions, trigger conditions, and resume conditions; Expected
   Outcome Declaration (EOD) as a pre-session commitment structure with
   primary outcome, acceptance envelope, and pre-declared Plan B;
   RETRY_CONTINUATION normative strengthening with what-changed-since-
   last-attempt requirement and prior_denial_count Cedar attribute;
   an AEP-to-OTel mapping with mandatory span attributes at each AEP
   phase; four new Security Considerations; and updated IANA
   registrations for new state codes and EOD media type.

   Version -03 adds Step 4a of the GEC execution sequence: DAM
   lineage and residency validation.  When a Transition Request's
   optional da_production field is present, the GEC resolves every
   referenced input artifact, confirms each is in a VALID lifecycle
   state, and computes the resulting artifact's data_residency under
   the applicable narrowing rule -- before the transition's Event
   Stream write occurs, and under the same signature as that write.
   This is the enforcement point for a rule the data governance
   companion specification had defined but this document, until now,
   gave no mechanism to actually apply.

   Version -04 is an editorial revision with no normative content
   changes: the KEE-1 citation was migrated from a versioned
   Internet-Draft form to a non-versioned form, since KEE-1 is a
   permanent local-only specification that will never be submitted to
   the IETF Datatracker.

   Version -05 adds a fifth stall reason, STALL_DATA_INCOMPLETE.  A
   first deployment stopped a shipping decision because one of twelve
   inspection results was missing, and had no stall reason to record it
   under.  The new reason covers a session that cannot proceed because
   required information is missing or incomplete.  The GEC records
   references to the missing items, never their content.  When a session
   stalls on consecutive denials, the notice now also goes to a
   designated reviewer: by default, the person who granted the human
   principal's MANDATE_ISSUANCE right.  In the first deployment the
   human principal is the user asking the questions, so the person who
   approved that use was not told.  Version -05 also corrects stale
   cross-references: the agent is now named by the MJWT sub claim, and
   the XPID derivation is cited from the section of KIA that now defines
   it.
- **draft-sato-soos-faip-03** (new-draft, score 15, agent_identity) [none]: [The Federated Agent Intelligence Protocol (FAIP) for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-sato-soos-faip/) — Every governed AI agent session ends with a record of what it tried,
   what was permitted, what was denied, and whether it succeeded.
   Across a single operator's deployment, these records feed behavioral
   trust scores.  Across all operators, they are discarded.  No
   protocol exists for pooling this behavioral intelligence without
   exposing the business logic, personal data, or operational details
   that make individual records sensitive.

   This document defines the Federated Agent Intelligence Protocol
   (FAIP): the Tier 3 analytics layer of the SOOS protocol family,
   specifying how aggregate behavioral intelligence is derived from
   governed agent Event Streams across participating operators, made
   available to agents and human principals, and protected through
   privacy-preserving aggregation, data residency controls, and
   k-anonymity enforcement.

   FAIP does not share individual session records.  It does not expose
   any operator's proprietary data.  It produces aggregate behavioral
   signal -- empirical, tamper-evident, distributed -- that no single
   participant can generate from their own data alone.  FAIP is the
   first protocol specification for federated behavioral intelligence
   derived exclusively from cryptographically governed agent activity
   records.

   This document establishes the FAIP architecture, its relationship
   to the three-tier analytics model IDP defines, its privacy and
   data residency framework, and the scope of subsequent FAIP
   specifications.  Full protocol specification of FAIP query
   interfaces, federation topology, and aggregation algorithms is
   deferred to successor documents.

   Version -03 is an editorial revision with no normative content
   changes: two sibling-draft citations -- one stale, one carrying an
   incorrect date -- were corrected.  A second citation-currency pass
   found four further sibling-draft citations that had gone stale
   against those drafts' current live versions (IDP, CAP, MJWT, AEP)
   and two AEP section citations that no longer matched AEP's current
   structure (GEC Query Interface and its Transition Graph Query
   subsection moved one section later when AEP's
   Context Package section was inserted ahead of it); all six are
   corrected here.
- **draft-sato-soos-mad-06** (new-draft, score 15, authorization) [none]: [Multi-Agent Delegation in Sovereign Object Systems](https://datatracker.ietf.org/doc/draft-sato-soos-mad/) — When a consequential task requires multiple AI agents -- one to
   coordinate, others to execute, each operating on different objects
   in a shared workflow -- who is responsible for the outcome?  Which
   agent caused which state change?  Under whose authority?  If the
   coordinating agent's authorization is revoked, does the authority
   of every sub-agent it delegated to immediately expire?  If one
   agent in a parallel workflow exceeds its scope, can that excess
   propagate to others?

   This document defines the Multi-Agent Delegation (MAD) protocol,
   extended in version -03 with four new normative mechanisms: the
   Sub-Agent Composition Record (SACR) for kernel-governed sub-agent
   spawning; the hub-only constraint for sub-agent communication
   topology; XPID cross-cluster integration derived from KIA-03; and
   full normative specifications for the R-1 through R-7 revocation
   trigger classes with completion states and cascade behavior.
   Version -04 adds an eighth trigger class, R-8 (Compromise), closing
   a gap identified while mapping MAD's taxonomy onto the Mandate
   Lifecycle Events (MLE) profile's `reason: compromise` value, which
   had no R-code counterpart.

   MAD provides a single recoverable property: the accountability
   chain is always reconstructable from the GEC-signed audit record
   alone.  Cascade revocation means one decision stops the entire
   tree.  SACR means the spawning of that tree is itself governed.

   Version -05 is an editorial revision with no normative content
   changes: sibling-draft citations (IDP, HEM, CAP, MJWT, AEP, AOP)
   had gone stale against those drafts' current live versions and
   are updated to draft-sato-soos-idp-06, draft-sato-soos-hem-07,
   draft-sato-soos-cap-06, draft-sato-soos-mjwt-06,
   draft-sato-soos-aep-04, and draft-sato-soos-aop-03 respectively;
   the CAP-RRS and PT citations in the Companion Drafts list are
   similarly updated to -04 and -04; and the FAIP citation is
   migrated from a versioned Internet-Draft form to a non-versioned
   form, since FAIP is a Class B
   specification that will not be submitted to the IETF Datatracker.

   Version -06 aligns this document with a suite-wide decision on
   who may revoke a mandate.  Revocations now carry one of three
   authority types: the human principal, the kernel acting on its
   own verified evidence, or the operator.  A ninth trigger class,
   R-9, covers an ordinary revocation by the principal, which had no
   class of its own.  The compromise trigger is split by evidence
   source: compromise the kernel verified itself still revokes,
   while a compromise report from outside places the mandate on hold
   pending a human decision.  A cascade is recorded as one decision
   plus derived per-descendant entries, and this document adopts the
   mandate revocation event name and fields the Mandate JWT document
   defines.

   This revision also changes how the kernel treats an agent's attempt
   to act outside its mandate.  An attempt the kernel denies is recorded
   and no longer revokes anything: in the common case a user asked an
   out-of-scope question, and the agent did nothing wrong.  Repeated
   denials stall the session for human review, and an agent-originated
   attempt on Zone B data or a Tier 0 action puts the agent's mandates
   on hold.  The scope-boundary trigger, R-2, now covers only scope
   violations found after an action was permitted.  An informative note
   explains why a copied agent key leads to a hold, not to a compromise
   revocation.

   It also adds fan-out controls: a max_concurrent_children SACR field
   and spawn-breadth check; unused resource_envelope reclaimed to the
   parent on every terminal path; and detection of a non-responsive
   hub's orphaned children, with an operator-declared WAIT or
   AUTO_CASCADE policy.
- **draft-thaha-wimse-agent-evidence-binding-05** (new-draft, score 15, core_identity) [none]: [Evidence Binding for AI Agent Credentials](https://datatracker.ietf.org/doc/draft-thaha-wimse-agent-evidence-binding/) — The WIMSE AI Identity Management System (AIMS) requires tamper-
   evident agent audit logs but does not specify their format or
   discovery.  This document maps the AIMS minimum fields to the SCITT
   Agent Execution Evidence profile, defines one claim that binds a
   workload credential to the persistent agent, governing policy,
   expected Evidence Service and optional Assurance Statement, and
   defines an in-toto predicate type for carrying Execution Receipts
   alongside the in-toto agent audit record format.  It also describes
   how a service admits an agent's call by checking its assurance at the
   moment of the request, and defines an HTTP field that links each call
   to the caller's evidence.  It is a companion to the AIMS work and
   makes no change to it.
- **draft-das-agentic-cybersecurity-architecture-00** (new-draft, score 14, agent_identity) [none]: [AI Cybersecurity Beyond Model-Level Guardrails: Independent Execution Authority, Actual-Operation Verification and Compromise-Responsive Effect Control](https://datatracker.ietf.org/doc/draft-das-agentic-cybersecurity-architecture/) — Autonomous AI agents increasingly initiate consequential network
   operations through delegated services, tools, browsers, cloud
   interfaces and native accelerators.  Authentication, policy
   decisions, prompt-injection filtering, sandboxing and audit records
   are important controls, but each establishes a different proposition.
   A valid grant or trusted recommendation does not establish that the
   actual operation accepted by a downstream resource is still
   permitted, that a revoked execution context is physically closed, or
   that an uncertain external effect has terminated.

   The intended application of independent execution authority and
   consequence-bound acceptance is high-consequence AI-enabled
   infrastructure: payment and settlement services, prospective 6G (IMT-
   2030) telecommunications, energy grids and industrial operational
   technology, and comparable critical services.  The profile is not a
   general requirement for low-risk, text-only chatbots or simple
   latency-sensitive tasks without protected data or consequential tool
   access.  Failure handling withholds an unqualified consequential
   operation, not all system functionality; essential service continuity
   and independently validated safe operating modes remain separate
   requirements.

   This document presents a vendor-independent reference architecture
   that separates protected authority issuance, immutable staging,
   actual-operation reconstruction, acceptance-time qualification,
   revocation ordering, physical resource closure, remote outcome
   reconciliation, dependency-qualified containment, inter-agent data
   custody and computational-state recovery.  It describes
   interoperability contracts between enforcement domains, a bounded
   logical message vocabulary, evidence semantics, ten threat patterns,
   documented incidents, synthetic defensive scenarios, edge cases,
   equivalence tests against existing mechanisms, implementation choices
   and conformance requirements.  The architecture does not claim
   universal detection of malicious intent or prevention of every OWASP
   agentic risk.  A correctly configured existing reference monitor can
   already provide equivalent protection.

   Primary technical source: the 550-page Cybersecurity Consolidated
   Technical Specification, CY01-CY06, miscellaneous M01-M11 and
   integrations X01-X03.  Related technical lineage includes PCT/
   IB2026/055615 (WO 2026/150382, filed 4 June 2026, published 16 July
   2026), and Indian applications 202631126401, 202631127058,
   202631134241, 202631136555, 202631141999, 202631146150, 202631147142
   and 202631148147.  Public technical collection: [DAS-Z-24767451];
   related semiconductor disclosures: [DAS-Z-25034137] and
   [DAS-Z-25035092].  The accompanying source reports 363 Python test
   methods for the component designs; integrated operation, HDL
   compilation, simulation, synthesis and physical power, performance
   and area remain unverified.  No patent grant, claim entitlement or
   IETF consensus is asserted.  Additional protocol examples and
   industry comparisons are proposed research for independent review,
   not automatically attributed to any filing.

   An integrated existing-control architecture is the reference design;
   this proposal is an optional contract for residual cross-domain
   execution gaps, not a demonstrated replacement for deployed security
   systems.  No equal-security comparative production benchmark or
   verified vendor implementation is established by this document.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-mothership-technical-discovery-index-00** (new-draft, score 14, core_identity) [none]: [Computation Is Not Authority: A Hardware-Rooted and Cryptographic Architecture for Controlling When Artificial Intelligence and Autonomous Systems Can Produce Real-World Effects](https://datatracker.ietf.org/doc/draft-das-mothership-technical-discovery-index/) — Artificial intelligence and autonomous computational systems are
   increasingly capable of initiating financial transactions, executing
   software, modifying network configurations, transferring sensitive
   information, controlling physical devices and coordinating other
   autonomous agents.  As these systems become more capable, a
   fundamental technical challenge emerges: the ability to generate a
   decision, command or computational result does not necessarily
   establish the authority to make it effective.

   This disclosure presents a protected execution-finality architecture
   that separates computational capability from consequence-bearing
   authority.  A proposed operation remains technically non-effective
   until operation-specific authority predicates are validated within a
   protected enforcement domain, applicable protected state is updated,
   validation evidence is committed and scoped non-bearer authority is
   verified at the actual effectuation boundary.

   The architecture integrates hardware-rooted enforcement, algorithmic
   logic fingerprints, algorithmic intent fingerprints, runtime
   behavioral validation, protected authority delegation, cryptographic
   evidence chains, cumulative inference-budget control, deterministic
   uncertainty classification, destination-side verification and fail-
   closed effectuation.

   The disclosed mechanisms extend across AI agents, confidential
   computing, heterogeneous semiconductors, chiplet interconnects,
   accelerator fabrics, AI-native 5G/6G networks, satellite
   communications, digital payments, autonomous robotics, protected
   model training, computational privacy and critical infrastructure.

   The document presents individual technical mechanisms, embodiment-
   level contributions, alternative implementations, protected execution
   workflows and technically related architectural combinations.  It
   examines the distinction between conventional identity, access,
   computation and communication controls and the proposed consequence-
   specific enforcement mechanisms.

   Original disclosure: Mothership PCT/IB2026/055615 (WO 2026/150382
   A2), publicly disclosed through WIPO PATENTSCOPE on the stated date
   of 16 July 2026; first Zenodo record dated 30 July 2026.  The full
   source references appear in the document.

   AI-assisted compilation; may contain errors or omissions.  Readers
   should cross-check technical descriptions, embodiment references and
   claim interpretations against the original international application
   published through WIPO PATENTSCOPE.

   Related application: ALF PCT/IB2026/053385 (WO 2026/115520), filed 7
   April 2026, publicly disclosed 4 June 2026.  The full Mothership
   filing can be read at the following sources.  On WIPO PATENTSCOPE,
   search "Sangam Das" or PCT/IB2026/055615.

   WIPO PATENTSCOPE: https://patentscope.wipo.int/search/en/search.jsf

   TD Commons: https://www.tdcommons.org/dpubs_series/12542/

   Zenodo archive: https://zenodo.org/records/24767451

   Patent status: the referenced filings are pending applications only.
   Nothing in this document states or implies that any patent has been
   granted; current status should be checked only on official registers
   (WIPO PATENTSCOPE and national patent offices).

   Declaration: Independent human-originated conceptual invention.  This
   Document: AI-assisted technical documentation and industry analysis.
   Patent applications pending; no patent grant is asserted.  Not every
   disclosed concept is claimed.  Readers must cross-check against
   original sources as it may contain errors.
- **draft-das-protected-browser-input-delivery-00** (new-draft, score 14, core_identity) [none]: [Protected Browser Input-Delivery Boundaries for AI Agents in Critical Infrastructure: Document Incarnations, Data-Origin Qualification and Pre-Delivery Authorization](https://datatracker.ietf.org/doc/draft-das-protected-browser-input-delivery/) — A browser automation agent can transfer information to a document
   before a submit action or external network request.  Authorization of
   the final request alone does not establish permission for earlier
   delivery of a typed value, selected option or file.  This
   Informational Internet-Draft investigates a privileged adapter that
   stages a value outside page-accessible storage, independently
   resolves the actual browsing context and target, and qualifies the
   data label, current origin, document incarnation, element identity
   and task authority before the first page-observable delivery.  A
   navigation, incompatible target mutation or relevant authority change
   invalidates a prepared action.  Network transmission and remote
   mutation remain separately qualified consequences.

   The restricted deployment profile is intended for high-consequence
   civilian systems, including payment and settlement workflows,
   prospective 6G/IMT-2030 management interfaces and energy-grid
   supervisory services.  Ordinary public-data, low-risk chatbot tasks
   do not require the additional fail-closed action profile.  Essential
   services must remain available through independently validated
   controls and bounded operating modes.  The profile is not intended to
   put an LLM or browser adapter in a hard real-time protection loop.

   The source is M08, master page 530, with candidate claim 099 on page
   550.  The detailed action descriptor, evidence transport, event-
   boundary analysis and finite model below are research elaborations.
   Browser-native origin separation, stale-element detection, isolated
   sessions, WebAuthn, fixed forms, deterministic policy engines and
   capability-based interpreters already address substantial portions of
   the problem.  An additional protocol or hardware extension is
   appropriate only if an incremental need is demonstrated.  No
   production performance, verified patent coverage or browser-vendor
   implementation is asserted.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-miao-delegation-negative-test-vectors-00** (new-draft, score 14, verifiable_claims) [none]: [Negative Test Vectors for Delegation and Selective-Disclosure Drafts](https://datatracker.ietf.org/doc/draft-miao-delegation-negative-test-vectors/) — Delegation and selective-disclosure formats are being specified in
   several IETF working groups at once, and nearly all of the test
   material published with them is positive: worked examples that
   verify.  This document collects eight negative cases drawn from full
   readings of Delegate SD-JWT, the Intent Token draft, and SD-CWT.
   Each case has a machine-readable input, a verdict under the current
   text of its subject draft, and a verdict under a concrete proposed
   resolution, kept in separate fields.  Six of the eight are not
   decided by the current text; each of those names the missing
   sentence.  Of the two decided cases, one is decided in the attacker's
   favour, and one was underspecified in an earlier revision of its
   subject draft and is decided in the current one; it is kept, with its
   verdict history, as a regression test.  All vectors in this revision
   are claim-level or state-machine-level; wire-level vectors are future
   work, and nothing here is interoperability evidence.
- **draft-sato-soos-hem-08** (new-draft, score 14, agent_identity) [none]: [The Human Escalation Mechanism (HEM) for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-sato-soos-hem/) — An AI agent that has been authorized to act autonomously has no
   inherent mechanism to stop itself.  If its mission requires a
   decision that exceeds its authorization, if policy mandates human
   judgment before proceeding, or if the agent itself reaches the
   boundary of its reliable competence, what happens?  Without a
   protocol specifying the answer, one of three failure modes occurs:
   the agent proceeds beyond its authorization and executes actions
   that no human approved; it stalls silently with no notification
   to any principal; or it continues running under a mission that has
   already entered a terminal state, producing actions with no
   legitimate purpose.  In all three cases, the humans responsible
   for the system find out too late.

   This document defines the Human Escalation Mechanism (HEM): a
   normative protocol specifying what a Governing Enforcement
   Component (GEC) does when an AI agent session requires human
   judgment before execution may continue.  HEM replaces the three
   failure modes above with a single governed path: the GEC places
   the session into a formally defined HEM_PENDING state, routes a
   structured escalation request to one or more designated human
   principals along an ordered designation chain, enforces a
   prohibition on all state transitions until a human decision is
   received, and processes six defined human decision types.  HEM
   also defines the Policy Rationale Declaration (PRD), which links
   Cedar policies that route to HEM with machine-readable rationale,
   and the Decision Rationale Record (DRR), which captures the human
   principal's reasoning for audit and learning purposes.

   Version -05 adds ten new HEM interaction classes (HEM-PRE-1,
   HEM-PRE-2, HEM-DS-1, HEM-DS-2, HEM-LIM-1, HEM-DIV-1, HEM-HIGH-1,
   HEM-FAT-1, HEM-EMO-1, and HEM-CONSENT) with full normative
   specifications, trigger conditions, GAR ALE registrations
   (ALE-030 through ALE-041), and five new Security Considerations
   addressing the HEM channel attack surface.  INV-HEM-01 (The
   Surfacing Obligation) is added as a KernelSpec invariant, along
   with normative Human Readiness Score (HRS) and Tier 0-A
   Integration sections.

   Version -06 corrects an internal contradiction over whether HRS
   data persists across sessions, reconstructs several sections whose
   base content had gone missing from the -05 text, and extends
   DoS rate-limiting guidance to the -05 interaction-class triggers.

   Version -07 is an editorial revision with no normative content
   changes: bracket-delimited array type notation and a state-diagram
   terminal-state label were reworded to resolve idnits parser
   warnings that misread them as broken citations.

   Version -08 adds three trigger classes for Regulation Records.
   HEM_AUTHORITY_ROUTING (Class 11) routes a request for an action the
   law reserves to an office holder to that holder, along a designation
   chain derived from the law's own substitution provisions rather than
   configured by the operator.  HEM_OBLIGATION_DUE and
   HEM_OBLIGATION_OVERDUE (Classes 12 and 13) carry legal and
   organizational duties.  A duty never blocks an agent: it is tracked
   as a duty instance bound to the bearer's office, with its own
   states, decisions and deadline clock, and it never enters
   HEM_PENDING.  -08 also adds a non-blocking notice pathway; optional
   check records, in which a principal states which named properties
   of the governed object were checked and with what outcome; a
   revision identifier for the governed object in the escalation
   request; and a principal signature that covers the whole decision
   submission.

   HEM is enforced by the GEC, not by the agent and not by the
   application layer.  An agent cannot opt out; an application cannot
   suppress it.  This non-bypassability is the source of HEM's
   regulatory utility and provides the technical specification for
   human oversight required by EU AI Act Article 14.
- **draft-xiang-e2e-human-ai-message-00** (new-draft, score 14, core_identity) [none]: [End-to-End Encrypted Messaging for Humans and AI Services](https://datatracker.ietf.org/doc/draft-xiang-e2e-human-ai-message/) — This document defines a two-party, end-to-end encrypted messaging
   protocol for asynchronous communication between people and between
   a person and an AI service.  Messages exist as ciphertext both in
   transit and while stored on a relay server; only the sending and
   receiving devices hold the keys needed for decryption.  The relay
   forwards and temporarily stores ciphertext envelopes and can
   neither read plaintext nor modify messages undetectably.

   The design includes three elements.  First, post-quantum hybrid
   key establishment runs X25519 [RFC7748] and ML-KEM-768 [FIPS203]
   in parallel and combines both shared secrets with HKDF [RFC5869],
   so a session remains secure if either algorithm is broken,
   including a future quantum break of X25519.  Second, metadata
   protection uses one-time delivery addresses (a sealed-sender
   approach), padding to fixed size buckets, and optional delivery
   delay and mixing, making it harder for the server to learn who
   communicates with whom.  Third, a human-AI encrypted channel
   gives an AI service an identity key, requires it to sign its
   replies, binds replies to a model/service identifier, gives the
   user ownership and export of the transcript, and defines secure
   context migration when the user changes AI services.

   The protocol reuses established cryptographic components: X25519,
   ML-KEM-768, Ed25519 signatures [RFC8032], HKDF, and
   ChaCha20-Poly1305 authenticated encryption [RFC8439].  It
   introduces no new cryptographic algorithm.  It provides
   confidentiality, integrity, sender authentication, forward
   secrecy, replay protection, and offline ciphertext delivery.
- **draft-das-computational-state-recovery-00** (new-draft, score 13, core_identity) [none]: [Protected Computational-State Recovery Following AI Memory and Context Poisoning: Independent Replay, Fresh Logical Views and Immutable Backing Preservation](https://datatracker.ietf.org/doc/draft-das-computational-state-recovery/) — Persistent AI-agent memory, retrieval stores and inference-state
   caches can retain the consequences of an untrusted source long after
   the initiating interaction.  Authentication and storage integrity do
   not establish semantic trust.  Once a protected authority quarantines
   a source version, a dependent computational view must not remain
   usable merely because its original cache key or integrity check still
   matches.

   The intended application of independent replay and fresh logical
   views after quarantine is high-consequence AI-enabled infrastructure:
   payment and settlement services, prospective 6G (IMT-2030)
   telecommunications, energy grids and industrial operational
   technology, and comparable critical services.  The profile is not a
   general requirement for low-risk, text-only chatbots or simple
   latency-sensitive tasks without protected data or consequential tool
   access.  Failure handling withholds an unqualified consequential
   operation, not all system functionality; essential service continuity
   and independently validated safe operating modes remain separate
   requirements.

   This document describes an informational architecture for recovery of
   physically healthy immutable computational state under fresh
   authority.  An old logical view is closed, accepted accesses are
   accounted for, and an independent replay producer reconstructs
   canonical bytes from separately qualified source versions without
   consuming the suspect backing.  A complete bytewise comparison,
   current cut, consumer contract, physical closure and fresh recovery
   authority jointly qualify publication of a different logical view
   over unchanged physical backing.  A mismatch, physical fault, unknown
   lineage or stale witness selects a separately authorised replacement
   or HOLD.

   The proposed distributed message profile separates quarantine
   acknowledgement, replay evidence, comparison witness and publication
   outcome.  Local native admission remains authoritative; no remote
   message alone proves physical closure or authorises an external
   effect.  The optional write-suppression path is compared with
   optimised recomputation, cache invalidation and immutable
   deduplication; replay arithmetic is not avoided, and local memory
   traffic can increase.

   The primary technical source is the Cybersecurity Consolidated
   Technical Specification, CY06 and companions, master pages 429-521.
   Related lineage includes PCT/IB2026/055615 (WO 2026/150382, filed 4
   June 2026, publication reported 16 July 2026), and Indian
   applications 202631141999, 202631147142 and 202631148147.  See the
   related public records appendix.  Original dated applications
   control; no priority, novelty, patent grant or filing coverage for
   newly proposed message formats is asserted.

   This is the seventh document in an expanded individual research
   series.  It includes documented research, synthetic defensive cases,
   limitations, quantitative break-even analysis, proposed conformance
   vectors and examiner-search phrases.  The source reports 62 software
   test methods across two suites; physical fences, actual inference,
   RTL compilation, synthesis and measured PPA remain unverified.  AI-
   assisted technical analysis requires independent cross-checking.

   Clean recomputation and existing immutable deduplication are the
   preferred baselines; replay-qualified rebinding does not solve exact
   semantic provenance or eliminate inference work.  No equal-security
   comparative production benchmark or verified vendor implementation is
   established by this document.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-lee-wimse-local-tool-call-proof-02** (new-draft, score 13, authorization) [none]: [Per-Call Proof for Local Tool Invocation by AI Agents](https://datatracker.ietf.org/doc/draft-lee-wimse-local-tool-call-proof/) — AI agents increasingly act through local tool servers that run on the
   same host and are reached over inter-process channels such as the
   stdio transport of the Model Context Protocol (MCP).  These channels
   are outside the scope of HTTP-based authorization: the tool server
   cannot tell whether a given invocation passed any policy decision,
   and reusable credentials typically sit in the agent's process memory.

   This document defines a per-call proof for local tool invocation.  A
   Call Authority that runs outside the agent process evaluates policy,
   issues a short-lived, single-use proof bound to the target tool
   server and the exact tool name and arguments through a canonical
   action digest, and verifies that proof on behalf of the tool server.
   The tool server rejects invocations whose proof is missing or does
   not verify.  The proof format is opaque to the agent and the tool
   server; concrete formats are defined as evidence type profiles.  An
   MCP stdio binding is provided.
- **draft-morrison-acts-for-05** (new-draft, score 13, authorization) [none]: [Acts-For: Signing In to a Website with a ~handle, for a Person or an Agent Acting for One](https://datatracker.ietf.org/doc/draft-morrison-acts-for/) — Acts-For lets a person sign in to any website with the ~handle they
   already hold, and lets an AI agent sign in or register at that
   website on the person's behalf.  Neither needs a username, a password
   or an account per site.  A website joins by publishing one DNS
   record.  A person signs in through a standard OpenID Connect
   authorization code flow and the site receives a short-lived token
   naming the person by a number unique to that site.  An agent obtains
   a short-lived pass from the issuer over the Model Context Protocol
   and presents it to the site.  The pass names the same per-site
   number, the agent's ~handle, a number and key the agent has for that
   site, and the limits the person set.  The site checks it against a
   published key without contacting the issuer.
- **draft-morrison-consent-settlement-09** (new-draft, score 13, core_identity) [none]: [Consent-Bound Identity Disclosure with Subject Settlement for HTTP-Native Agent Payments](https://datatracker.ietf.org/doc/draft-morrison-consent-settlement/) — This memo specifies an extension to HTTP-native agent payment
   protocols by which the disclosure of an identity attribute about a
   human subject is bound to that subject's recorded consent and
   settled, in part, to that subject.  When an agent pays to read an
   identity attribute about a person, the extension requires two things:
   that the read carry a reference to a scoped, revocable consent grant
   issued by the subject; and that the payment's settlement instruction
   name the subject as a beneficiary of a share of the read's price
   greater than the shares of all other parties combined.  The extension
   composes above an identity-attestation envelope (which asserts who a
   credential is about) and above an HTTP-native payment flow (which
   moves value for the read); it adds the two functions neither layer
   provides: consent capture at disclosure time and settlement to the
   data subject.  The wire additions are an advertisement in the
   server's payment-required response, a consent-grant reference echoed
   in the client's payment payload, and a settlement instruction
   enumerating subject beneficiary roles.  The extension is settlement-
   network-agnostic and attestation-format-agnostic.  The memo is
   Informational; the underlying COSE, CBOR and HTTP specifications are
   normative references, cited where used in the body of the document.
- **draft-schemacommons-adef-00** (new-draft, score 13, core_identity) [none]: [Agent Definition and Exchange Format (ADEF)](https://datatracker.ietf.org/doc/draft-schemacommons-adef/) — The Agent Definition and Exchange Format (ADEF) is an open, vendor-
   neutral specification for the portable definition of artificial
   intelligence agents.  An ADEF document encapsulates an agent's
   identity, goal, system instructions, large language model (LLM)
   provider preferences and fallback routing, multi-agent orchestration
   topology (sequential pipeline, parallel swarm, dynamic routing, and
   mid-run handoff), tool catalogue (supporting function, MCP, HTTP, and
   OpenAPI protocols with structured authentication), memory
   configuration, runtime policy, OpenTelemetry telemetry settings, LLM-
   as-judge evaluation criteria, compliance controls including data
   residency and human-in-the-loop approval, and outcome contracts that
   state how the result of a run can be checked independently.

   An agent defined in ADEF can be validated offline, committed to
   version control, and imported into any conforming runtime.  This
   document describes the ADEF data model, field semantics, conformance
   levels, capability negotiation protocol, the companion Agent State
   checkpoint schema, the outcome verification record, the outcome
   summary, and a signature format for all of these documents.

   This document replaces draft-schemacommons-aaif.  The format was
   previously called the Autonomous Agent Interchange Format (AAIF).
- **draft-zhang-opsawg-mcp-aiops-gap-02** (new-draft, score 13, authorization) [none]: [MCP for AIOps: Problem Statement and Gap Analysis](https://datatracker.ietf.org/doc/draft-zhang-opsawg-mcp-aiops-gap/) — AI agents are entering network operations both as consumers of
   operational data and as actors on device configuration.  The existing
   management plane -- NETCONF/YANG, RESTCONF, gNMI, SNMP, and vendor
   CLI -- was designed for deterministic, script-driven, controller-
   centric automation, and thus provides no agent-native interface:
   capabilities are not machine-discoverable, semantics are not self-
   described, change awareness depends on polling, and neither
   authorization nor audit is expressed in terms of the actions an agent
   performs.

   This document states the problems that arise when such agents are
   hosted on the current management plane, and identifies the resulting
   gaps with respect to the Model Context Protocol (MCP) as a natively
   modeled management interface for AI-native network operations.  The
   gaps are organized along four dimensions: protocol mechanisms,
   information model, capability discovery and interoperation, and
   security and observability.  The scope is limited to diagnostic and
   inspection workflows; deterministic functions such as atomic
   configuration and protection switching remain with existing protocol
   stacks.  This document does not propose solutions or protocol
   extensions.
- **draft-das-protected-tool-effect-reconciliation-00** (new-draft, score 12, agent_identity) [none]: [Protected Tool-Effect Execution and Independent Remote Outcome Reconciliation for AI Agents: Revocation, Physical Resource Retirement and Non-Effecting Closure](https://datatracker.ietf.org/doc/draft-das-protected-tool-effect-reconciliation/) — A revoked or compromised AI agent can leave an already authorised
   tool operation in flight.  A local DMA completion, transport
   acknowledgement, expired grant or process termination does not
   establish whether a remote resource mutation committed.  Retaining
   the original command buffer until that ambiguity is resolved consumes
   local capacity; releasing it without independently closing old
   physical accesses or preserving the operation identity can corrupt a
   later allocation or cause an unsafe retry.

   The intended application of detached outcome reservations and non-
   effecting reconciliation is high-consequence AI-enabled
   infrastructure: payment and settlement services, prospective 6G (IMT-
   2030) telecommunications, energy grids and industrial operational
   technology, and comparable critical services.  The profile is not a
   general requirement for low-risk, text-only chatbots or simple
   latency-sensitive tasks without protected data or consequential tool
   access.  Failure handling withholds an unqualified consequential
   operation, not all system functionality; essential service continuity
   and independently validated safe operating modes remain separate
   requirements.

   This informational document describes the CY01 architecture: seal an
   authenticated operation-specific outcome record and reserve
   unresolved exposure before native admission; serialize local
   revocation against admission; independently fence, drain and sanitize
   the old physical allocation; retire it under a fresh incarnation when
   no payload dependency remains; and retain the remote uncertainty
   reservation until a separately authorised non-effecting
   reconciliation interface obtains a matching terminal result.  A
   participating sink serializes effect acceptance, authority updates
   and terminal rejection against the same operation identity.  A status
   query cannot initiate a mutation; a closure request cannot execute
   the original effect.  A timeout is not a terminal result.

   The document defines a candidate interoperable message profile, edge
   cases, failure boundaries, optimized baseline comparisons, an
   engineering verification plan and implementation alternatives.  The
   profile is a research proposal, not an implemented Internet standard.
   Existing scoped authorization, idempotent APIs, durable RPC
   completion records, transactional fencing and safe DMA reclamation
   are treated as established mechanisms.  The contribution investigated
   is their specific coupling across independently qualified physical
   and remote lifetimes, not novelty of the individual mechanisms.  No
   universal exactly-once guarantee or instantaneous distributed
   revocation is asserted.

   Primary technical source: the consolidated 550-page cybersecurity
   technical specification, CY01, CY01.1 and CY01.2, master pages 2-71,
   with related integrated disclosure X01 on page 534.  Foundational
   lineage: PCT/IB2026/055615, WO 2026/150382, filed 4 June 2026 and
   published 16 July 2026, with related Indian applications
   202631126401, 202631136555, 202631147142 and 202631148147.  These
   identifiers identify related disclosures; the dated originals control
   any priority or claim-support assessment.  The source reports 42 CY01
   software test methods across two overlapping suites and uncompiled
   RTL.  No measured silicon or production security assurance is
   established.  AI-assisted technical analysis requires independent
   cross-checking.

   The optimized baseline already detaches physically closed buffers and
   preserves durable idempotency and outcome records; any proposed
   additional closure interface is conditional on a demonstrable gap.
   No equal-security comparative production benchmark or verified vendor
   implementation is established by this document.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-secret-lineage-egress-surrogates-00** (new-draft, score 12, agent_identity) [none]: [Secret-Lineage Egress Control and Protected Surrogate Credentials for AI Agents in Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-secret-lineage-egress-surrogates/) — A compromised AI worker may possess legitimate tool access yet have
   no legitimate reason to obtain reusable service credentials or
   disclose information derived from a secret.  This Informational
   Internet-Draft investigates isolated credential use through non-
   bearer surrogate references, conservative propagation of protected
   source labels, and a mediated outbound acceptance boundary.  An
   independently qualified broker consumes an operation-specific grant
   without returning the destination credential to the worker.  Secret-
   derived and unknown-lineage payloads are withheld in the restricted
   profile.

   The intended deployment is high-consequence civilian infrastructure,
   including payment and settlement services, prospective 6G/IMT-2030
   management functions, energy-grid supervisory systems and industrial
   operational technology.  Low-risk latency-sensitive chat does not
   require this heavyweight profile.  Withholding an unqualified agent
   operation is not a command to stop an essential service; separately
   validated safety and continuity paths remain available.

   The source is M07, master page 529, and candidate claims 089 and 097
   on page 549 and 098 on page 550 of the consolidated specification.
   The proposed evidence format, conservative context accounting,
   transition model and benchmark methodology below are research
   elaborations, not independently established patent coverage.
   Existing vaults, hardware-backed key use, short-lived workload
   credentials, information-flow control and restricted interpreters are
   substantial baselines.

   The draft favors eliminating secret access entirely where possible.
   A conditional interoperability contribution is the consistent
   interpretation of label evidence and broker-use receipts across
   independently administered domains.  No production advantage, exact
   semantic attribution, arbitrary-program noninterference, new silicon
   necessity or vendor endorsement is established.  The executable
   finite fixture checks only abstract state and label predicates.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-harber-identity-interaction-boundary-00** (new-draft, score 12, adjacent_watchlist) [none]: [Identity at the Interaction Boundary in AI Systems](https://datatracker.ietf.org/doc/draft-harber-identity-interaction-boundary/) — Systems are increasingly capable of producing outputs that appear
   complete and actionable.  These outputs are frequently evaluated as
   though they fully represent the processes that produced them.  Where
   identity is not explicit at the interaction boundary, interpretation
   necessarily relies on inference.  Inference enables interaction but
   leaves residual uncertainty regarding what participated in producing
   that interaction.

   This document treats identity as a structural property of interaction
   rather than an inferred property of behavior or presentation.  It
   defines the Explicit Identity Condition, the condition in which an
   identity signal for a particular entity or component is available at
   a specified interaction boundary.  It examines evaluation at the
   interaction boundary, and interpretation when that condition is not
   satisfied.  This document does not define a trust model, governance
   framework, security mechanism, or implementation architecture.  It
   describes a structural constraint on the claims that can be supported
   when identity is not explicit at the interaction boundary.
- **draft-ietf-scitt-receipts-ccf-profile-07** (new-draft, score 12, verifiable_claims) [scitt]: [CCF Profile for COSE Receipts](https://datatracker.ietf.org/doc/draft-ietf-scitt-receipts-ccf-profile/) — This document defines a new verifiable data structure (VDS) type
   (called CCF_LEDGER_SHA256) for COSE Receipts and the associated
   inclusion and consistency proofs, whose design was initially
   triggered by append-only logs produced by the Confidential Consortium
   Framework (CCF) to provide tamper-evidence guarantees.

   The Merkle Tree construction, wire format, and verification
   algorithms defined in this document can be used by any Transparency
   Service implementing the CCF_LEDGER_SHA256 VDS.
- **draft-malakar-pamp-architecture-00** (new-draft, score 12, core_identity) [none]: [Private Asynchronous Messaging Protocol (PAMP): Architecture and Threat Model](https://datatracker.ietf.org/doc/draft-malakar-pamp-architecture/) — This document describes the architecture of the Private Asynchronous
   Messaging Protocol (PAMP), a messaging protocol designed for
   asynchronous delivery over any bearer, with no accounts at the
   service, sealed envelopes, hidden room membership, hybrid post-
   quantum cryptography, deniable authentication and proof targets for a
   named property catalogue.  It defines the roles, the trust
   boundaries, the envelope, the identity and device model, the bearer
   abstraction and the threat model.  It carries the security property
   catalogue that the other documents in the set must satisfy, with the
   proof artifact that each property must cite before it may be called
   proved.

   The word "asynchronous" in this document does not only mean "the
   other party is offline".  It means four separate freedoms: of path
   (any bearer), of trust (no account at the service), of time (a
   message waits, and the session heals later) and of presence (no
   presence signal is required to be sent).  Each one is defined below,
   and every design decision in this document follows from them.
- **draft-morrison-morning-brief-04** (new-draft, score 12, trust_infrastructure) [none]: [The Morning Brief: A Federated, Identity-Attested Situational-Awareness Payload](https://datatracker.ietf.org/doc/draft-morrison-morning-brief/) — This document defines the Morning Brief: a federated, identity-
   attested situational-awareness payload exchanged between
   organisations, their agents, and peer agents operating under an
   Identity Accord.  A Morning Brief carries a signed, bounded-lifetime
   summary of signals, escalations, decisions, and optional commerce
   quotes from one ~handle to another.  Every signal entry carries a
   provenance_class distinguishing active self-report, passive aggregate
   observation, and passive individual observation; the last of these is
   forbidden on the wire and rejected at the grammar level.  Readers
   present a capability token scoped by (category, provenance_class)
   that gates release before payload emission.  The payload is envelope-
   signed with COSE_Sign1 over a JCS-canonicalised representation, bound
   to the issuer's Sovereign-tier handle per the Identity-Attributed Git
   Commits draft.  Briefs carry a mandatory not_after (default 24h) and
   reference a revocation endpoint discovered via DNS TXT records.  A
   brief may be requested by its reader or delivered as a standing brief
   without a request, and a handle may address a brief to itself.  The
   document defines the wire format only; rendering, storage, and
   retention are out of scope.
- **draft-sato-soos-grp-03** (new-draft, score 12, agent_identity) [none]: [The Governed Remediation Protocol (GRP) for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-sato-soos-grp/) — This document specifies the Governed Remediation Protocol (GRP)
   for agentic AI systems operating under the Sovereign Object OS
   (SOOS) framework.  GRP defines the normative remediation action
   set available to a SOOS governance kernel when agent execution
   encounters a governed failure condition: FALLBACK (autonomous
   resource substitution), RETRY (bounded autonomous retry),
   ESCALATE (human escalation boundary), and ROLLBACK (reversible
   action undo).  GRP specifies the conditions under which each
   action class may be taken autonomously and the boundaries at
   which Human Escalation Messaging (HEM) is required.  GRP
   operates at the intersection of the Resource Governance Protocol
   (RGP), the Agent Execution Protocol (AEP), and the Human
   Escalation Mechanism (HEM), and normatively references the
   Governance Audit Record (GAR) for logging all remediation events.
   GRP adopts DEC-RGP-08 (the three-condition autonomous fallback
   test) verbatim from the Resource Governance Protocol as the
   normative FALLBACK action class boundary rule.

   Version -02 restores the Artifact-Level Impact Refinement
   procedure, the CONTENT_CORRECTION change_class value, and
   the affected_da_id field, which were inadvertently dropped from
   -01's Datatracker submission during an unrelated editorial
   pass; a WIMSE-style review of the restored text found and
   closes a genuine gap in its original form -- the procedure's
   impact query walked only one hop of the derived_from
   derivation graph, missing artifacts transitively downstream of
   a correction, and now walks the graph transitively with a
   bounded traversal depth.  This revision also mirrors RGP-02's
   ALE-026/ALE-064/ALE-066 double-recording reconciliation into
   this document's own text (previously stated only on RGP's
   side), and renames ALE-066 from GRP_FALLBACK_ACTIVATED
   to GRP_MEDIATED_FALLBACK_ACTIVATED to remove its near-duplicate
   naming collision with RGP's own ALE-026
   (RGP_FALLBACK_ACTIVATED).  This revision adds Remediation
   Outcome Verification: FALLBACK and RETRY could
   previously complete with a clean mechanical success record
   while the outcome the session actually needed still went
   undelivered, with no check against the session's own EOD until
   AEP's own session-close evaluation, if any GRP action had even
   run by then.  A new ALE-070 (GRP_REMEDIATION_VERIFIED) closes
   that gap, reusing AEP's own MATCHED/PARTIAL/PLAN_B_MATCHED/
   UNMATCHED vocabulary so a mid-session verification result is
   directly comparable to the session's eventual outcome.  Three
   prior references to the EOD as the "IDP Expected Outcome
   Declaration" are also corrected to AEP, its actual source.

   Version -03 adds a fourth scope exclusion: GRP does not remediate
   defects in the SOOS protocol specification documents themselves.
   This is a structurally distinct category from the live governed
   failure conditions this document addresses -- GRP's object model
   (session, SO, Resource Map, Cedar evaluation, GEC) presupposes an
   executing agent, which a static specification document does not
   have.  This category is governed by the SOOS Structural
   Remediation Mechanism (SRM).
- **draft-seethiraju-dawn-dan-02** (new-draft, score 12, agent_identity) [none]: [DNS-Based Agent Naming (DAN): AIDISCA and AIINDEX Resource Records for AI Agent Discovery](https://datatracker.ietf.org/doc/draft-seethiraju-dawn-dan/) — The agentic AI ecosystem includes many different technologies and
   operations.  One important aspect is the ability to establish
   connections between AI agents.  In single-platform approaches, the
   processes and metadata with which AI agents discover, locate, and
   connect to each other are typically managed by their common platform.
   This document describes an inter-domain mechanism to enable AI agents
   to locate and connect to each other using necessary metadata and
   secure DNS associations, in a similar fashion to the way that DNS-
   Based Authentication of Named Entities (DANE), RFC6698, does for
   Transport Layer Security.  This is accomplished through two new
   Resource Record (RR) types: AI Discovery Association (AIDISCA) and AI
   Index (AIINDEX).
- **draft-xiang-agent-security-00** (new-draft, score 12, agent_identity) [none]: [AI Agent Security: Task-Scoped API Credentials and Content Trust Levels](https://datatracker.ietf.org/doc/draft-xiang-agent-security/) — Delegating work to AI agents transfers power in two ways, each
   with a characteristic failure. Users hand agents API credentials
   that are far more powerful and longer-lived than the task
   requires, because the alternatives are a global key or an opaque
   permission interface. And agents read external content -- web
   pages, email, files, tool outputs -- that may contain hidden
   instructions (prompt injections) designed to make the agent act
   against the user. This document addresses both sides. It defines
   task-scoped API credentials: a published permission catalog, a
   structured request declaring task, capabilities, resources, and
   expiry, a plain-language consent summary, and properties including
   least privilege, default expiry, revocation, and audit. It also
   defines content trust levels with provenance labeling, including
   an HTTP header field, and handling rules under which only
   principal content counts as instructions, injection attempts are
   disclosed, and consequential actions sourced from external content
   require user confirmation. As its main contribution, it then
   defines four mechanisms not previously standardized for
   delegated agent access: a blast-radius budget capping the
   maximum loss one task can cause, dry-run simulation binding
   approval to a predicted plan, an undo window delaying
   irreversible actions so the user can cancel, and intent
   binding tying requested scope to the user's own instruction.
   Together, the mechanisms bound what delegated power can do,
   what external content can cause, and how much harm can occur
   before the user can intervene.

   To make adoption comparable, this document also defines three API
   security conformance levels -- Level 1 (Basic), Level 2 (Advanced),
   and Level 3 (Complete) -- that a service declares in its permission
   catalog.  Like an energy label, the level lets users, agents, and
   directories see at a glance how much of this standard a service
   meets, prefer services that meet more of it, and gives providers an
   incremental path from today's global-key APIs to full conformance.
- **draft-cipherandrow-vernot-01** (new-draft, score 11, trust_infrastructure) [none]: [VERNOT: Verified Notation for AI Agent Messages](https://datatracker.ietf.org/doc/draft-cipherandrow-vernot/) — VERNOT (Verified Notation) is a message format and protocol for AI
   agents.  It defines one data model for an agent message, a text
   encoding (VERNOT-J), a compact binary encoding (VERNOT-N), a post-
   quantum signed encoding (VERNOT-NQ) and a post-quantum signed and
   encrypted encoding (VERNOT-BQE).  Signatures use ML-DSA-44 (FIPS
   204).  Encryption uses the X-Wing hybrid KEM (X25519 combined with
   ML-KEM-768, FIPS 203) and AES-256-GCM.  Verifiers refuse stale and
   replayed messages.  A signer is expected to check a message before
   signing it; the signature alone proves who signed and that nothing
   changed, not which checks ran.  An optional attestation lets an
   independent service record that a message passed a named rule set at
   a trusted time.
- **draft-das-agent-effect-mediation-finality-00** (new-draft, score 11, agent_identity) [none]: [Execution Finality for AI Agents, Part 1: Sandbox Egress, Credential Use, Connectors, Untrusted Input, Browser Actions and Commerce](https://datatracker.ietf.org/doc/draft-das-agent-effect-mediation-finality/) — *Filed and first disclosed on 16 October 2026.* This document is
   based on Indian Patent Application 202631124028, filed 16 October
   2026, whose subject matter was first publicly disclosed at the IETF
   on 16 October 2026 as draft-das-agent-execution-finality-00
   (https://datatracker.ietf.org/doc/draft-das-agent-execution-
   finality/00/).  That subject matter overlaps with, and builds on, the
   Mothership PCT/IB2026/055615, filed 4 June 2026 and disclosed at WIPO
   PATENTSCOPE on 16 July 2026, which earlier disclosed the core
   concepts of Candidate Act, Non-Effective State, Protected Enforcement
   Domain, scoped non-bearer capability and Finality Sink.

   An AI agent running in an approved sandbox can still send a request
   that should never take effect: a call to an address that DNS re-
   resolved after approval, a credential exercised for a different
   transaction, a connector call shaped by injected content, a click on
   a screen element that moved, or a payment whose payee changed.
   Sandboxing, proxies and credential brokers decide whether an agent
   may act; they do not by themselves prove that the exact operation
   reaching the destination is still authorized at the moment it takes
   effect.

   The agent's proposed operation (a Candidate Act) is intercepted and
   held in a Non-Effective State.  A Protected Enforcement Domain
   outside the agent validates a canonical, operation-specific
   descriptor (destination after resolution, method, payload digest,
   credential scope, influence lineage, screen state or payment terms,
   policy epoch, freshness and revocation) and commits protected
   validation evidence.  Only then is a scoped, non-bearer capability
   made available, and a Finality Sink at the effect boundary verifies
   it against the actual operation and atomically consumes the protected
   grant state, so a copied, replayed or crash-retried request produces
   no second effect.

   This is Part 1 of a three-part split of draft-das-agent-execution-
   finality-01.  It covers WF-01 universal finality workflow, WF-02
   sandbox isolation and host egress, WF-03 canonical network requests,
   DNS rebinding and redirects, WF-04 transaction-bound credential use,
   WF-05 privileged connectors, WF-06 untrusted-input provenance and
   process-lineage taint, WF-07 browser and computer-use actions, WF-08
   autonomous commerce and payment instructions, and WF-23 atomic
   protected-state consumption, replay and crash recovery, together with
   enforcement points corresponding to claims 1-33 (claim groups 1-27,
   28-31, 32-33) of the application.  The terminology section is
   identical in all three parts.  Patent applications are pending; no
   patent grant is asserted.
- **draft-intra-handshake-fail-70** (new-draft, score 11, trust_infrastructure) [none]: [Early Attestation Ecosystem Considered Very Harmful (CVE-2026-100833, CVE-2026-100835, CVE-2026-108265, CVE-2026-112377, CVE-2026-119344, CVE-2026-92701, CVE-2026-92702, CVE-2026-108362, CVE-2026-109359, CVE-2026-33697, CVE-2026-108361 and others)](https://datatracker.ietf.org/doc/draft-intra-handshake-fail/) — This Internet-Draft is a work-in-progress based on several research
   papers, such as [ID-Crisis], [Intra-handshake.fail], [TLS-RA],
   [EarlyAttestationBleed], [EarlyAttestationTschuess] (EAT), and some
   ongoing research.  As presented in [EarlyAttestationTschuess] (EAT),
   many major open-source early attestation implementations have
   declared end of life of early attestation, because of our responsibly
   disclosed vulnerabilities.  Privasys declared end of life
   (https://github.com/Privasys/go/
   commit/91195564d435a374e45d485d39edbc6cf8235901) of early attestation
   in *Go*, archived the early attestation repo on 04.09, and moved to
   standard (post-handshake) attestation.  Privasys declared end of life
   (https://github.com/Privasys/rustls/commit/
   c39f7107dffd710c5087b1885a71b4bb8ff2de31) of early attestation in
   *rustls*, archived the early attestation repo on 04.09, and moved to
   standard attestation.  Cocos AI declared end of life
   (https://github.com/ultravioletrs/cocos/releases/tag/v0.9.0) of early
   attestation on 27.03, and moved to standard attestation.
   Confidential Computing Consortium (CCC) Attestation Special Interest
   Group (SIG) declared end of life (https://github.com/CCC-Attestation/
   attested-tls-poc/pull/60) of early attestation, and archived the repo
   on 22.07.  Moreover, authors of [I-D.fossati-tls-attestation-10] have
   withdrawn their vulnerable draft
   (https://mailarchive.ietf.org/arch/msg/
   i-d-announce/4QeQmyBwZpZ69MRry4wGzkGyU0o/) because of our discovered
   vulnerabilities.  Finally, [I-D.ritz-seat-facts] has been archived.
   This draft aims to provide technical details of these
   vulnerabilities.  Vulnerabilities include CVE-2026-137018
   (https://www.cve.org/CVERecord?id=CVE-2026-137018) of CVSS 9.8,
   [CVE-2026-100833] of CVSS 9.6, [CVE-2026-112377] of CVSS 9.1,
   [CVE-2026-108265] of CVSS 9.1, [CVE-2026-108266] of CVSS 9.1,
   [CVE-2026-108267] of CVSS 9.1, [CVE-2026-108268] of CVSS 9.1,
   [CVE-2026-108269] of CVSS 9.1, [CVE-2026-100835] of CVSS 9.1,
   [CVE-2026-92701] of CVSS 9.1, [CVE-2026-92702] of CVSS 9.1,
   [CVE-2026-108362] of CVSS 9.1, [CVE-2026-119344] of CVSS 9.1,
   [CVE-2026-145829] of CVSS 9.1, CVE-2026-137019 (https://www.cve.org/
   CVERecord?id=CVE-2026-137019) of CVSS 9.1, [CVE-2026-109359] of CVSS
   8.7, [CVE-2026-109358] of CVSS 8.5, CVE-2026-137021
   (https://www.cve.org/CVERecord?id=CVE-2026-137021) of CVSS 8.2, CVE-
   2026-137026 (https://www.cve.org/CVERecord?id=CVE-2026-137026) of
   CVSS 7.7, [CVE-2026-33697] of CVSS 7.5, CVE-2026-137024
   (https://www.cve.org/CVERecord?id=CVE-2026-137024) of CVSS 7.5, CVE-
   2026-137025 (https://www.cve.org/CVERecord?id=CVE-2026-137025) of
   CVSS 7.5, [CVE-2026-151949] of CVSS 7.5, [CVE-2026-152000] of CVSS
   7.5, [CVE-2026-152001] of CVSS 7.5, CVE-2026-137022
   (https://www.cve.org/CVERecord?id=CVE-2026-137022) of CVSS 7.4,
   [CVE-2026-108361] of CVSS 7.2, [CVE-2026-119345] of CVSS 7.2,
   [CVE-2026-129092] of CVSS 7.0, CVE-2026-137020 (https://www.cve.org/
   CVERecord?id=CVE-2026-137020) of CVSS 6.5, [CVE-2026-152004] of CVSS
   6.5, CVE-2026-137023 (https://www.cve.org/CVERecord?id=CVE-
   2026-137023) of CVSS 6.3, [CVE-2026-152002] of CVSS 5.5, CVE-
   2026-137027 (https://www.cve.org/CVERecord?id=CVE-2026-137027) of
   CVSS 5.3, CVE-2026-137028 (https://www.cve.org/CVERecord?id=CVE-
   2026-137028) of CVSS 4.4, [CVE-2026-152003] of CVSS 4.3, CVE-
   2026-137030 (https://www.cve.org/CVERecord?id=CVE-2026-137030) of
   CVSS 4.2, CVE-2026-137029 (https://www.cve.org/CVERecord?id=CVE-
   2026-137029) of CVSS 3.7 and 38 more expected CVEs in process against
   early attestation ecosystem in the process of getting CVE IDs, which
   provide substantial technical evidence of how the broader early
   attestation ecosystem, including [I-D.fossati-tls-attestation-10] and
   [I-D.fossati-seat-early-attestation], fails in practice, even
   *without physical access* to the *desired* machine in our formal
   security analysis.  Moreover, since continuous attestation is
   generally required [CSA-eBPF] [MITRE-Continuous-Attestation], early
   attestation adds *unnecessary complexity*. The results are backed by
   the research [ID-Crisis], [Intra-handshake.fail], [TLS-RA],
   [EarlyAttestationBleed], [EarlyAttestationTschuess] and the artifacts
   [ID-Crisis-repo], [Intra-handshake.fail-repo] in state-of-the-art
   formal analysis tool, ProVerif, under Apache-2.0 license for
   reproducibility, extensibility, and review, and have been
   acknowledged by many relevant stakeholders.  Currently, there is *one
   CVE of CVSS 9.8, one CVE of CVSS 9.6, 13 CVEs of CVSS 9.1, one CVE of
   CVSS 8.7, one CVE of CVSS 8.5, one CVE of CVSS 8.2, one CVE of CVSS
   7.7, six CVEs of CVSS 7.5, one CVE of CVSS 7.4, two CVEs of CVSS 7.2,
   one CVE of CVSS 7.0, two CVEs of CVSS 6.5, one CVE of CVSS 6.3, one
   CVE of CVSS 5.5, one CVE of CVSS 5.3, one CVE of CVSS 4.4, one CVE of
   CVSS 4.3, one CVE of CVSS 4.2, one CVE of CVSS 3.7, and 38 more
   expected CVEs in process against the broader early attestation
   covering all layers of the ecosystem up to the application*. The
   research papers on these are currently either under submission or
   being prepared for submission.  The artifacts of these papers will be
   shared with the community under Apache-2.0 license for
   reproducibility, extensibility, and review.  Based on our work, as
   noted above, most implementations of early attestation have been
   archived, withdrawn, or moved to post-handshake attestation.  In our
   analysis [Intra-handshake.fail-repo], [ID-Crisis-repo], and
   [EarlyAttestationTschuess] (EAT) and based on discussions in the CCC
   Attestation SIG, IETF SEAT WG, IRTF UFMRG, IRTF CFRG, and several
   other forums, the two other implementations of early attestation
   using the binding mechanism proposed in the withdrawn
   [I-D.fossati-tls-attestation-10] remain vulnerable due to lack of
   binding to the underlying connection.  We recommend users of these
   implementations to carefully evaluate their systems and understand
   the risks.  If you are aware of any open-source implementation of
   early attestation that is not yet covered in this draft, please let
   us know to responsibly disclose the vulnerabilities to them.
- **draft-irtf-cfrg-bbs-per-verifier-linkability-07** (new-draft, score 11, core_identity) [cfrg]: [BBS per Verifier Linkability](https://datatracker.ietf.org/doc/draft-irtf-cfrg-bbs-per-verifier-linkability/) — The BBS Signatures scheme describes a multi-message digital
   signature, that supports selectively disclosing the messages through
   unlinkable presentations, built using zero-knowledge proofs.  Each
   BBS proof reveals no information other than the signed messages that
   the Prover chooses to disclose in that specific instance.  As such,
   the Verifier (i.e., the recipient) of the BBS proof, may not be able
   to track those presentations over time.  Although in many
   applications this is desirable, there are use cases that require the
   Verifier be able to track the BBS proofs they receive from the same
   Prover.  Examples include monitoring the use of access credentials
   for abnormal activity, assertion of pseudonymous identity,
   monetization, etc.  This document provides a mechanism for binding
   prover secret material for pseudonym creation to a BBS signature and
   shows how to use this bound information for the creation of context
   dependent pseudonyms in BBS proofs.
- **draft-lee-orprg-permit-receipts-01** (new-draft, score 11, authorization) [none]: [Permit Receipts for Permit-Before-Commit Authorization of AI-Agent and Workload External Effects](https://datatracker.ietf.org/doc/draft-lee-orprg-permit-receipts/) — This document specifies how to authorize a protected external effect
   before an AI agent or workload commits it.  A permit binds the exact
   operation to a policy, a scope, and a validity interval.  A verifier
   checks the permit and current status at the effect boundary.  The
   document defines single-use authorization, a signed receipt for a
   downstream decision, and a baseline JSON Web Signature profile with a
   reproducible example.  A payment example distinguishes authorization
   and consumption from evidence of execution or a confirmed stop.
- **draft-mithran-gnap-agent-operations-02** (new-draft, score 11, authorization) [none]: [Task-Bound Agent Operations using GNAP](https://datatracker.ietf.org/doc/draft-mithran-gnap-agent-operations/) — This document extends the Grant Negotiation and Authorization
   Protocol (GNAP) to authorize software agents to invoke task-bound
   operations at a protected execution service.  It defines the
   agent_operation access type for versioned operations, argument
   constraints, and cumulative call ceilings, and the accounting_context
   and shared_ceilings token introspection members for preserving
   accounting across token replacement.  The execution service checks
   current authorization, verifies proof of the client instance's key,
   and reserves any required call allowance before using downstream
   credentials.  Downstream services can continue to accept their
   existing credentials.
- **draft-morrison-cross-handle-compute-lease-01** (new-draft, score 11, adjacent_watchlist) [none]: [Cross-Handle Compute Lease: Identity-Addressed Bounded Execution Over an Agent-Frame Substrate](https://datatracker.ietf.org/doc/draft-morrison-cross-handle-compute-lease/) — This memo specifies a Cross-Handle Compute Lease.  The lease is a
   bounded, revocable and turn-metered primitive by which one identity-
   bound principal asks for a defined task to run on the machine of a
   different principal over an existing agent-frame substrate.  Each of
   the two principals is addressed by a ~handle.  The lease moves
   general computation between identities without opening an inbound
   network path on the host's machine and without exposing a network
   endpoint to the borrower; the address is the identity and the
   transport is the identity-event stream.  The memo specifies four
   frame kinds for the lease lifecycle and a four-rung trust ladder
   under which one envelope serves intra-organisational, cross-
   organisational, datacentre and open-market deployments.  It also
   specifies an isolation requirement that holds at every rung and an
   identity-inference exclusion invariant that prevents the leased
   computation from performing inference about the host.  In its turn-
   metered settlement model the lease value passes between the two
   parties unsplit and the protocol operator holds no other party's
   funds.  Sessions between machines held by the same ~handle are
   outside the memo's scope.
- **draft-morrison-signed-policy-conferral-01** (new-draft, score 11, verifiable_claims) [none]: [Signed Policy Conferral and Population Distribution with an Exclusion Proof](https://datatracker.ietf.org/doc/draft-morrison-signed-policy-conferral/) — This memo specifies signed policy conferral, a way to distribute an
   enforceable defensive policy to a population of recipients.  A
   conferral envelope carries a policy artefact that a recipient applies
   and a signature block that needs a quorum of independent signers.  It
   also carries a staged-rollout directive that confines the first
   distribution to a bounded cohort and an exclusion proof that the
   policy does not carry the sensitive method or data it was derived
   from.  The envelope travels as the payload of a conferral frame kind
   that this memo defines for the identity-keyed fan-out frame of the
   agent-channel fan-out memo, and its signers sign with COSE or JOSE.
   It introduces no new transport and no new signature format.  The memo
   covers the many-recipient case that the briefing-and-binding envelope
   memo excludes from its scope.  It differs from the Common Security
   Advisory Framework by distributing a signed policy for a recipient to
   apply.  That framework standardises advisory documents for a
   recipient to read.
- **draft-sato-soos-dam-02** (new-draft, score 11, agent_identity) [none]: [The Data Artifact Management (DAM) Protocol for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-sato-soos-dam/) — This document specifies the Data Artifact Management (DAM) protocol
   for agentic AI systems governed by the Sovereign Object OS (SOOS)
   framework.  DAM defines a typed taxonomy of data artifacts produced
   and consumed by AI agents, a governance envelope for each artifact
   type specifying provenance, access policy, temporal validity, and
   retention requirements, and the normative interface between agent-
   generated artifacts and the Governance Audit Record (GAR).

   DAM addresses three classes of data in agentic systems: kernel-
   generated artifacts (IDP event logs, GAR records, AEP session state),
   agent-generated artifacts (outputs of agent actions), and externally
   ingested artifacts (data made available by resources).  DAM specifies
   the Data Artifact type (DA-Type) taxonomy referenced in the Resource
   Governance Protocol (RGP) and the Agent Execution Protocol (AEP).

   Version -02 corrects a cross-document comparison in the data
   residency rule's rationale, which wrongly cited a behavior of the
   operational content companion to the Regulation Record
   Specification as an enforced monotonic invariant, and updates
   stale sibling-draft citations.  It makes no normative change.
- **draft-smekhov-mnemoward-scitt-00** (new-draft, score 11, verifiable_claims) [none]: [Mnemoward: Witnessed Reads and Key Destruction Receipts for Personal Records](https://datatracker.ietf.org/doc/draft-smekhov-mnemoward-scitt/) — AI agents increasingly read personal records such as notes, messages
   and medical files.  The person whose data it is usually cannot check
   which agent read what and why, and cannot check that a deleted record
   can no longer be opened.  This document describes Mnemoward, an
   experimental protocol in which the decryption key of a personal
   record is released to an agent after the agent's signed read request
   has been registered in an append-only log.  In strict mode, release
   also requires witnesses to cosign a checkpoint covering the request.
   Record keys are split among guardians with a threshold scheme, and
   each guardian verifies the log proof on its own before releasing its
   share.  Deleting a record ("forget") punctures each guardian's key
   tree and registers a signed statement in the same log.  A verifier
   with the configured public keys can verify the statement and its
   inclusion in the log.  This document describes the experimental
   protocol and its deployed data formats, explains how they relate to
   SCITT, and proposes a future mapping to COSE.  It also summarises the
   scope and limits of the symbolic analysis.
- **draft-zheng-a2c-agent-contract-01** (new-draft, score 11, agent_identity) [none]: [Agent 2 Contract (A2C): A Contract Layer for Delegating Work Between AI Agents](https://datatracker.ietf.org/doc/draft-zheng-a2c-agent-contract/) — Agent 2 Contract (A2C) is a contract layer carried over the
   Agent2Agent (A2A) protocol.  It lets an artificial intelligence (AI)
   agent (the Client) commission work from another AI agent (the
   Provider) when the work product does not yet exist.  The Provider
   publishes a Contract Template that identifies the deliverables and
   required inputs.  The Client can fill in a Contract Card under
   preapproved terms or request the Provider's countersignature.  When
   the price and acceptance criteria depend on the request, the Provider
   drafts the card for endorsement by a trusted marketplace and adoption
   by the Client.  Each period binds the delivered files and the
   acceptance decision to the card through signed digests.  A payment
   provider can verify the evidence for an installment, and the
   marketplace can rerun the agreed verifiers in a sandbox if acceptance
   is disputed.  A2C neither holds nor transfers funds.
- **draft-bioku-agent-delegated-signin-00** (new-draft, score 10, verifiable_claims) [none]: [Delegated Sign-In for AI Agents Acting on Behalf of Users](https://datatracker.ietf.org/doc/draft-bioku-agent-delegated-signin/) — AI agents increasingly act for people on websites and online services
   that those agents do not operate.  Today they usually do so by using
   the person's password or browser session, so the website cannot
   distinguish the agent from the person, cannot limit what the agent
   does, and the person cannot stop the agent without also locking
   themselves out.

   This document describes a deployed pattern in which a Delegation
   Server issues an agent a short-lived credential that is bound to a
   single relying party and contains no personal data.  The relying
   party verifies the credential with the Delegation Server on every
   use, learns which agent is acting and on whose behalf (through
   pairwise identifiers), and retrieves only the personal details the
   person consented to share.  The person can withdraw permission at any
   time, with effect at the next verification.  The document specifies a
   browser mode based on short-lived sign-in codes bound to the relying
   party's verified domain, and an HTTP mode based on bearer
   presentation, and it discusses the security and privacy properties
   and known limitations of the approach.
- **draft-das-hardware-execution-authority-00** (new-draft, score 10, trust_infrastructure) [none]: [Hardware-Rooted Execution Authority in Heterogeneous Semiconductor Systems: Native Acceptance, Physical Closure and Independent Effect Release](https://datatracker.ietf.org/doc/draft-das-hardware-execution-authority/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).

   Problem.  In a heterogeneous semiconductor system, a scheduler
   decision, a valid computational result, a device attestation, a
   completed DMA submission and an acknowledgement of a network command
   describe different facts.  Treating any one of them as permission for
   a subsequent physical effect can allow stale or duplicate issue,
   premature resource return, repeated work, or an unintended
   consequential action.  A revoked grant may race a native accepting
   edge; a finished logical computation can still have outstanding
   readers, writers or autonomous children.

   Solution.  This informational document describes a vendor-independent
   next-generation semiconductor architecture that binds a current
   unresolved obligation, qualified executable and effect scope,
   endpoint incarnation, dependency generation, exclusive physical hold
   and one-use protected grant at the last enforceable accepting
   boundary.  It separates candidate state, native acceptance, terminal
   evidence, assessment, accepted-frontier publication, cumulative
   settlement, physical allocation retirement and independently
   authorized release of a consequential effect.  Resource-sliced
   closure can permit eligible physical capacity to return without
   prematurely finalizing an entire reasoning operation.

   The Internet-facing question is how separately operated compute and
   network endpoints can exchange scoped evidence and reconcile
   uncertain outcomes without treating transferable messages as native
   hardware authority.  The document seeks technical review of this
   lifecycle and its interoperability requirements; it does not define a
   new wire encoding, mandate a particular semiconductor circuit, or
   request an IANA allocation.  The exact residual mathematics and low-
   overhead lookup design are separate topics in the series.

   Fundamental Engineering Requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  Benefits
   are conditional on equivalent correctness, security, physical scope
   and timing.  This document reports analytical examples and an
   executed bounded software model, not fabricated-silicon performance
   or proof of an unrestricted distributed implementation.

   AI-Generated Industry Relevance Analysis.  This section is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers must independently cross-check
   all company-specific information against original authoritative
   sources for accuracy.  Company and product references are solely for
   prospective technical evaluation (independent proposal; no
   affiliation, endorsement, collaboration, implementation,
   infringement, copying or technical equivalence implied).  This
   supplementary analysis does not establish, modify or extend the
   original inventive subject matter.

   Industrial Relevance.  Prospective contexts include NVIDIA
   Confidential Computing and GPU attestation, AMD EPYC SEV-SNP,
   Microsoft Azure confidential GPU virtual machines, Google Cloud
   Confidential Computing, AWS Nitro Enclaves, Arm Confidential Compute
   Architecture and Realm Management Extension, and Nokia anyRAN and
   Cloud AI-RAN.  These technologies are independent examples for
   evaluation, not assertions about internal undocumented mechanisms.

   Patent and Disclosure Basis.  This text is derived from the
   semiconductor specifications reported filed in India on 202631147142
   and 202631148147.  Filing dates are not public disclosure dates.  The
   pending applications are not granted patents.  No priority,
   patentability, infringement or commercial implementation conclusion
   is made.
- **draft-das-heterogeneous-ai-state-continuation-00** (new-draft, score 10, core_identity) [none]: [Heterogeneous AI Inference Architectures: Protected Computational State Transfer and Dependency-Qualified Cross-Engine Continuation](https://datatracker.ietf.org/doc/draft-das-heterogeneous-ai-state-continuation/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).  Current
   status should be checked only on official registers (WIPO PATENTSCOPE
   and national patent offices).

   Problem.  In heterogeneous AI inference, a receiving engine may
   obtain an intermediate tensor, context or computational result
   without being able to establish that its model, numerical
   representation, dependencies, physical allocation and execution
   conditions are compatible.  A complete copy or recomputation can be
   wasteful, while accepting a superficially compatible state can change
   the required result or expose stale physical effects.  Existing
   disaggregated inference, portable intermediate representations,
   tensor conversion and caching already address parts of this problem.

   Solution.  This informational document presents a vendor-independent
   next-generation semiconductor architecture for protected
   computational state transfer and cross-engine continuation.  It
   couples exact canonical state identity, receiving-native
   compatibility, destination-qualified layout and representation
   selection, independently reserved physical service, and current
   native acceptance.  Examples include generation-qualified mixed-
   layout views, exact used-code adaptation, metadata-only scaling under
   complete representability evidence, and receiver-backed lossless
   activation replacement.  Engine transitions preserve numerical and
   exception contracts and independently settle outstanding physical
   effects.  A multi-model workflow may reuse specifically verified
   deterministic suboperations, not arbitrary hidden state or the
   reasoning of a different learned model.

   The Internet-facing question is whether independently developed
   endpoints need common descriptions of state identity, representation,
   coverage, custody, native outcomes and continuation eligibility,
   beyond the selection of a service and transport of its data.  No new
   wire encoding, IANA registry or mandatory implementation is proposed.

   Fundamental engineering requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  The
   comparison includes conversion, local and remote transfers, metadata,
   retained capacity, rejected probes, fallback and settlement.
   Benefits are conditional and may be negative; finite software tests
   and analytical examples do not establish measured silicon
   performance.

   AI-Generated Industry Relevance Analysis.  This analysis is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers must independently cross-check
   all information against original authoritative sources for accuracy.
   References to companies, products and technologies are solely for
   prospective technical evaluation (independent proposal; no
   affiliation, endorsement, collaboration, implementation,
   infringement, copying or technical equivalence implied).  This
   supplementary analysis does not establish, modify or extend the
   original inventive subject matter.

   Industrial relevance.  Prospective comparison contexts include NVIDIA
   Dynamo and NIXL, Google Cloud TPU and OpenXLA StableHLO, AMD ROCm and
   vLLM, AWS Neuron and distributed inference, and Microsoft Azure
   confidential GPU infrastructure.  These are independently documented
   technologies, not implementations of the proposed architecture.

   Patent basis.  Indian Patent Applications 202631147142, and
   202631148147 (pending applications only).  This independent AI-
   assisted contribution is neither a granted patent nor an IETF-
   endorsed architecture.
- **draft-das-low-overhead-computational-admission-00** (new-draft, score 10, core_identity) [none]: [Low-Overhead Computational Admission in Heterogeneous Semiconductor Systems: Generation-Qualified Native Interlocks and Bank-Local Event Processing](https://datatracker.ietf.org/doc/draft-das-low-overhead-computational-admission/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).  Current
   status should be checked only on official registers (WIPO PATENTSCOPE
   and national patent offices).

   Problem.  An accelerator that checks whether an operation is
   unnecessary may consume more physical resources performing the check
   than the operation would have consumed.  Additional dependency
   metadata, association searches, native interlocks, event fan-out,
   retained state, queue contention, and failed speculative preparation
   may increase area, leakage, switching energy and latency.  Existing
   compiler graphs, scoreboards, direct event routing and native
   synchronization already reduce these costs; comparison against a full
   scan alone is insufficient.

   Solution.  This informational document describes a vendor-independent
   next-generation semiconductor architecture that moves bounded
   qualification and physical-footprint selection to graph, tile or
   descriptor preparation; installs a current version-bound native plan;
   retains the required receiver-side identity, scope, ownership and
   one-use acceptance checks; and routes completion events to affected
   physical allocation groups through bounded bank-local incidence
   records.  It distinguishes optional economic selection from mandatory
   correctness, authorization and physical closure.  A workload with no
   profitable optional path can use an independently qualified ordinary
   path without treating a disabled optimizer as free hardware.

   The Internet-facing problem is how heterogeneous distributed
   computing endpoints can expose scoped evidence, observable acceptance
   and completion semantics, resource constraints and comparable
   overhead measurements without prescribing a common internal silicon
   implementation.  This is an architecture and evaluation contribution,
   not a new wire-format specification or an IANA allocation request.

   Fundamental engineering requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  Comparisons
   must include unsuccessful probes, installed-but-idle state, fallback,
   native timing, physical area and equivalent mandatory service.
   Illustrative arithmetic and serialized functional checks are not
   fabricated-silicon or PPA evidence.

   AI-Generated Industry Relevance Analysis -- Mandatory Disclaimer.
   This section is AI-generated and may contain factual errors,
   inaccuracies, omissions or incorrect interpretations.  Readers must
   independently cross-check all company-specific information against
   original authoritative sources for accuracy.  Company and product
   references are solely for prospective technical evaluation
   (independent proposal; no affiliation, endorsement, collaboration,
   implementation, infringement, copying or technical equivalence
   implied).  This supplementary analysis does not establish, modify or
   extend original inventive subject matter.

   Industrial relevance.  Prospective evaluation contexts include NVIDIA
   CUDA Graphs, AMD ROCm HIP Graphs and Instinct accelerators, Google
   Cloud TPU and XLA, AWS Trainium and Neuron, Arm Neoverse Compute
   Subsystems, Microsoft Azure accelerator infrastructure, and Nokia
   anyRAN and Cloud AI-RAN.  The scope is independent technical
   evaluation, not a statement about undocumented internals.

   Patent and disclosure basis.  Derived from the author-supplied
   semiconductor specifications reported filed in India on 202631147142
   and 202631148147.  These are reported pending applications, not
   granted patents.  Filing dates do not establish public disclosure
   dates or entitlement to priority for additional subject matter.
- **draft-degennaro-mta-hooks-architecture-00** (new-draft, score 10, adjacent_watchlist) [none]: [Architecture of Mail Transfer Agent (MTA) Hooks](https://datatracker.ietf.org/doc/draft-degennaro-mta-hooks-architecture/) — MTA Hooks lets a Mail Transfer Agent (MTA) delegate processing
   decisions to external services, called scanners, at defined stages of
   a message's life: during the SMTP transaction that receives it, and
   after acceptance, when it is routed, transmitted, delivered,
   deferred, or reported on.  This document describes that delegation at
   the semantic level: the roles and trust boundaries, the stages and
   the information and decisions available at each, what the MTA remains
   authoritative for, how scanner decisions relate to the responsibility
   an SMTP server accepts when it accepts a message, and the security
   model.  It defines no message formats and no transport.
- **draft-garg-audit-authorization-in-force-02** (new-draft, score 10, authorization) [none]: [Evidence for Evaluating Changing Authorization: A Payments Case](https://datatracker.ietf.org/doc/draft-garg-audit-authorization-in-force/) — An architecture proposed for auditing agent delegation and
   interactions describes reconstructing authorization state from an
   ordered sequence of authorization transition records.  This document
   examines a bank transfer initiated by an agent under a payer's
   approval of a destination account that changes over time.  The case
   separates three things: the time of effect the issuer asserts, the
   approval revisions available to the enforcing party, and the event
   chosen for evaluating the payment.  This revision additionally
   separates four facts that an evaluation can ask about one revision:
   that it was in effect on the issuer's history, that a service
   received it, that it was available to the decision point that acted,
   and that the execution reports having used it.  Under an explicit
   record and evaluation model, pairs of evidence sets that cannot be
   told apart identify five information dependencies, and three further
   cases show what follows when an evaluation rule is left unstated.
   The examples are simulated and published as executable cases.  The
   findings concern whether a booked destination corresponds to the
   approval selected under the stated policy.  They do not show that the
   approval was in fact applied.  The document offers observations for
   authorization transition records and related audit records, and
   defines no protocol.
- **draft-krausz-verification-state-04** (new-draft, score 10, core_identity) [none]: [The verification.* Constraint Family: Pre-Action Fail-Closed Gates for AI Agent Decisions](https://datatracker.ietf.org/doc/draft-krausz-verification-state/) — This document specifies the verification.* constraint family --- a
   pre-action, fail-closed gate primitive for AI agent decisions,
   sibling in shape to the environment.* constraint family.  A
   verification.* receipt is a JSON Web Signature (JWS) signed artifact
   carrying a canonical input, a derived binary act/halt output, and a
   versioned mapping identifier that binds them.  A relying party
   recomputes the gate locally from signed primitives under the named
   mapping; the verifier never trusts the issuer's runtime.

   Revision -02 replaced the raw verdict domain of draft-krausz-
   verification-state-01 (supported/refuted/unverifiable/unknown) with a
   four-state vocabulary --- verified, contradicted, indeterminate, and
   not_evaluated --- together with a reason-code mechanism that
   separates a state's substance from a verifier's own instrument
   failure, and with an admissibility gate applied before a state is
   ever assigned.  That revision also introduced evidence pinning: a
   receipt MAY carry an evidence_set block that content-addresses the
   sources considered during verification, so that a relying party
   holding candidate source bytes can check them offline against the
   issuer's signed commitments.  Repeating the underlying judgment also
   depends on the evaluation method and its inputs.  Freshness is
   anchored to the evidence's own retrieved_at timestamp rather than a
   separately declared validity window.  This shape provides decision
   explainability and traceability evidence relevant to record-keeping
   under EU AI Act Article 12.  The format is forward-compatible across
   mapping revisions: receipts signed under one mapping ID remain
   verifiable as correct-under-that-mapping after newer mappings ship.
   The vectors that content-address a mapping document or an evidence
   set are historical, digest-anchored artifacts and are unchanged by
   this revision; nothing in this document alters a previously issued
   digest.
- **draft-mih-scitt-checkpointed-local-log-04** (new-draft, score 10, trust_infrastructure) [none]: [The Checkpointed Local Log (CLL)](https://datatracker.ietf.org/doc/draft-mih-scitt-checkpointed-local-log/) — Many systems emit individually signed records — receipts,
   attestations, statements — and store them locally.  Each record
   verifies on its own, but the collection proves nothing: records can
   be deleted, reordered, or created after the fact without detection.
   This document specifies the Checkpointed Local Log (CLL): a producer-
   operated append-only log that is a Merkle Mountain Range as defined
   by the COSE Receipts profile for Merkle Mountain Ranges, together
   with a small signed checkpoint that commits to the log's entire
   history.  A checkpoint carries the content of that profile's Receipt
   of consistency — the accumulator and the consistency proof — inside a
   SCITT Signed Statement, so it can be registered with one or more
   independent Transparency Services without any change to them.  A CLL
   upgrades a set of point receipts into a stream with provable order,
   contemporaneity, and completeness, and states precisely what it does
   not establish.  It defines no new proof format and no payload
   semantics.  A Transparency Service that checks the continuity of
   checkpoints adds a registration time and a continuity assertion to
   the Receipts it issues for them.
- **draft-morrison-binding-moment-envelope-05** (new-draft, score 10, core_identity) [none]: [The Briefing-and-Binding Envelope: A Delivery Contract for Agent-to-Principal Decision Moments with Dual-Veto Reconciliation](https://datatracker.ietf.org/doc/draft-morrison-binding-moment-envelope/) — This memo specifies the briefing-and-binding envelope: a delivery
   contract for the wire-level structure by which an artificial-
   intelligence agent surfaces a consequential decision to the human
   principal it acts for, and by which the principal commits, declines,
   amends, or rejects that decision.  The envelope carries eight named
   slots (a synopsis, findings, recommendations, an offer of detail, a
   question stem, a set of options each marked with its own reasoning, a
   single recommended option, and a pair of escape hatches) and is
   emitted as a structured field of a Model Context Protocol tool
   result.  Because the envelope is renderer-agnostic, the briefing an
   agent delivers and the binding a principal commits back have one
   machine-checkable shape across every consuming surface.  The memo
   also specifies a dual-veto handshake: one escape hatch lets the
   principal revise the answer space while accepting the question; the
   other lets the principal reject the question itself and reopen
   deliberation.  Either party may veto.  The memo defines a content
   digest over the envelope, canonicalized under JCS and hashed with
   SHA-256.  With it a resolution names the exact envelope it resolves,
   and an external receipt can reference that envelope by digest.  The
   memo is Informational.  No new transport is introduced; the envelope
   composes with the handle namespace of draft-morrison-identity-
   pronouns-06 and the MCP tool surface of draft-morrison-org-alter-
   policy-provision-07.
- **draft-morrison-identity-attributed-commits-07** (new-draft, score 10, core_identity) [none]: [Identity-Attributed Git Commits via Tier-Structured Trailers](https://datatracker.ietf.org/doc/draft-morrison-identity-attributed-commits/) — This document defines a git commit trailer grammar for identity-
   attributed contributions using the ~handle identity primitive defined
   in the MCP DNS discovery draft.  The grammar has three tier-
   structured trailers: Acted-By binds a sovereign actor to a specific
   commit, Executed-By an automated bot and Drafted-With an AI
   instrument.  It also defines three optional cryptographic trailers:
   Identity-Signature, Identity-Key-Id and Identity-Anchor.  The
   signature is computed with Ed25519 over the commit's patch
   identifier, the value git patch-id derives from the change the commit
   makes, under a fixed domain-separation prefix.  The signed value
   therefore depends on the change alone, and the resulting tree and the
   commit hash do not enter it.  A commit that carries the same change
   keeps a verifying signature across rebase onto an unrelated base,
   cherry-pick, and message amendment.  A merge commit carries no
   signature, and a squash is a new change signed by whoever squashed
   it.  Conformant parsers reject cross-tier category errors (e.g., an
   Instrument-tier handle in an Acted-By slot) as malformed.  The
   mechanism is provider-neutral.  It depends only on DNS and the
   ~handle resolution algorithm of that draft and needs no central
   authority or verification service run by a platform.
- **draft-morrison-subscription-slot-occupancy-00** (new-draft, score 10, core_identity) [none]: [Subscription-Slot Occupancy: A Standing Slot on an Identity, Filled by a Supplier and Metered per Occupancy-Turn](https://datatracker.ietf.org/doc/draft-morrison-subscription-slot-occupancy/) — Subscription-Slot Occupancy is a wire lifecycle for a subscription
   held on an identity.  A subscriber named by a ~handle holds a
   standing slot for a service such as a streaming media plan, an
   Internet access plan, an electricity supply or reserved datacentre
   compute capacity.  A supplier fills the slot from its own compute and
   infrastructure until the subscriber cancels and binds a different
   supplier into it.  The slot outlives every supplier that fills it.
   Five frame kinds carry the lifecycle over the Agent-Channel Frame
   envelope.  After the subscriber declares the slot to a named
   supplier, the two parties bind an occupancy once the supplier has
   proved its identity with a credential and a proof of possession.
   Where the subscriber requires a jurisdiction, the supplier presents a
   geographic Attestation Result and the subscriber does its own match.
   The subscriber meters one occupancy-turn per interval of
   availability, signs whether its service was delivered and ends the
   occupancy by eviction.  A standing subscription runs one occupancy
   per period and settles each period at its eviction over the
   settlement rail of the Cross-Handle Compute Lease draft.
- **draft-pandey-agent-autonomy-00** (new-draft, score 10, authorization) [none]: [Graduated Autonomy for AI Agents: A Profile for Risk-Tiered Delegation and Supervision](https://datatracker.ietf.org/doc/draft-pandey-agent-autonomy/) — AI agents are increasingly deployed to act over extended periods with
   limited human supervision, yet deployments lack a common framework
   for deciding how much autonomy a given agent, performing a given
   class of task, has earned.  In practice, autonomy is granted by
   default: an agent is deployed either with a human approving every
   action, which measurement shows degrades to routine approval, or with
   broad unsupervised authority, which production incident data shows is
   premature.  This document defines a graduated autonomy profile: five
   autonomy levels, the measurable criteria by which an agent-task
   pairing advances between levels, the control mechanisms each level
   requires (scoped authorization, budget bounds, audit records,
   classifier gating, and circuit breakers), and the conditions under
   which an agent is demoted to a lower level.  The profile composes
   with session-scoped authorization: authorization decides what an
   agent MAY do on a single call; graduated autonomy decides how much of
   that authority the agent may exercise without a human in the loop.
- **draft-ross-mercurius-09** (new-draft, score 10, adjacent_watchlist) [none]: [Mercurius Window System (MWS)](https://datatracker.ietf.org/doc/draft-ross-mercurius/) — The Mercurius Window System (MWS) is a zero-trust, network-native
   window system for contemporary desktops. It combines persistent,
   detachable graphical Sessions with network transparency. MWS works
   on a workstation without requiring network connectivity. The same
   Session model allows users to start a new Session or resume a
   detached Session, either at the workstation itself or from another
   device across the network.

   MWS complements local display systems such as Wayland. Applications
   execute and render on the workstation, where their state remains,
   while a Portal provides the user's display, input and audio
   facilities. Modern graphics APIs and authenticated transport support
   this separation between where applications execute and where a user
   interacts with them. This document specifies the Session, Window, and
   communication behaviour needed for independent implementations to
   interoperate.
- **draft-yue-opsawg-mcp-aiops-usecases-requirements-03** (new-draft, score 10, agent_identity) [none]: [MCP for AIOPS: Usecases and Requirements](https://datatracker.ietf.org/doc/draft-yue-opsawg-mcp-aiops-usecases-requirements/) — Large Language Models (LLMs) and AI agents are becoming the primary
   consumers of network management data and the primary actors that
   drive operations, yet existing management interfaces do not expose
   network capabilities in a form that an autonomous agent can discover,
   invoke, and reason about safely.

   This document presents a set of representative use cases for the
   Model Context Protocol (MCP) in AI-native network operations (AIOPS),
   and derives functional, security, and interoperability requirements
   from them.
- **draft-das-cascading-failure-containment-00** (new-draft, score 9, core_identity) [none]: [Dependency-Qualified Containment of Cascading Failures and Selective Computational Preservation in Distributed AI Systems: Epoch-Sealed Lineage and Compromise-Serialized Acceptance](https://datatracker.ietf.org/doc/draft-das-cascading-failure-containment/) — An error, poisoned input, compromised tool or stale delegated
   computation can propagate through autonomous AI agents and
   distributed infrastructure after the initiating fault is detected.
   Authentication, policy checks and coarse shutdown can reduce
   exposure, but do not by themselves establish which pending native
   operations depend on a quarantined source version, or whether
   independent work can continue safely.

   The intended application of conservative lineage masks and
   compromise-qualified selective admission is high-consequence AI-
   enabled infrastructure: payment and settlement services, prospective
   6G (IMT-2030) telecommunications, energy grids and industrial
   operational technology, and comparable critical services.  The
   profile is not a general requirement for low-risk, text-only chatbots
   or simple latency-sensitive tasks without protected data or
   consequential tool access.  Failure handling withholds an unqualified
   consequential operation, not all system functionality; essential
   service continuity and independently validated safe operating modes
   remain separate requirements.

   This document describes a proposed execution-boundary containment
   architecture in which protected immutable graph epochs bind actual
   operation rows to conservative transitive source-version masks.
   Bank-level superset summaries permit a fine-lineage metadata read to
   be omitted only when the current local compromise mask is disjoint.
   Otherwise an independently qualified row-specific check is required.
   Publication, compromise installation and final resource acceptance
   share an ordering contract; clean lineage never replaces current
   operation authority.  Stable quarantined identities survive namespace
   changes.  A distributed acknowledgement confirms installed local
   denial, not physical closure or reversal of earlier external effects.

   The document presents existing-system comparisons, documented
   historical outage analogies, synthetic defensive scenarios, a
   proposed authenticated message profile, failure conditions,
   implementation costs and conformance obligations.  The core mechanism
   is derived from CY04, CY04.1 and CY04.2 of the 550-page consolidated
   technical specification (master pages 249–337), related to Mothership
   PCT/IB2026/055615 and Indian applications 202631126401, 202631136555,
   202631141999, 202631147142 and 202631148147.  Related filing
   identifiers do not establish priority or claim coverage.  The
   proposed interoperable encoding and additional test fixture are
   research extensions.

   The architecture addresses known and represented dependency
   compromise, not general hallucination detection, arbitrary malware
   prevention or automatic recovery of semantic truth.  Performance
   benefit depends on actual physical read suppression and the optimized
   baseline.  Existing source verification is software-level; no
   compiled RTL, synthesis or silicon performance is claimed.

   The principal comparison is an optimized exact dependency check and
   existing hierarchical invalidation; complete source capture remains
   an explicit precondition rather than an inferred property of model
   execution.  No equal-security comparative production benchmark or
   verified vendor implementation is established by this document.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-destination-identity-continuity-00** (new-draft, score 9, core_identity) [none]: [Recipient and Destination Identity Continuity for Autonomous AI Systems: Stable Principal Enrollment, Controlled Rotation and Release-Time Session Binding](https://datatracker.ietf.org/doc/draft-das-destination-identity-continuity/) — An autonomous agent can transmit an otherwise permitted operation to
   a destination whose spelling, URL, address or certificate remains
   familiar after the controlling account or organization has changed.
   Authenticating a current transport peer and matching a historical
   recipient allowlist are not, by themselves, proof that the current
   recipient is the principal originally trusted.  This document
   proposes an independently maintained continuity record, a typed
   current-identity resolution assertion, a controlled rotation and re-
   enrollment procedure, and release-time binding of that assertion to
   the actual destination session.

   The intended application of stable principal enrollment and release-
   time destination continuity is high-consequence AI-enabled
   infrastructure: payment and settlement services, prospective 6G (IMT-
   2030) telecommunications, energy grids and industrial operational
   technology, and comparable critical services.  The profile is not a
   general requirement for low-risk, text-only chatbots or simple
   latency-sensitive tasks without protected data or consequential tool
   access.  Failure handling withholds an unqualified consequential
   operation, not all system functionality; essential service continuity
   and independently validated safe operating modes remain separate
   requirements.

   The design distinguishes locator, principal, controlling authority,
   credential, tenant, service resource and connection identity.  It
   evaluates identity evidence at a protected outbound boundary without
   claiming that public registration data or certificate subjects alone
   establish ownership.  It defines a proposed bounded local profile,
   including redirects, alias expansion, shared infrastructure, stale
   resolver caches, rotation and reassignment.  It cannot detect every
   compromise of a continuing principal, determine corporate beneficial
   ownership from network identifiers or recall delivered data.

   The technical foundation is M03 at master page 525 of the
   consolidated CY01-CY06 cybersecurity specification, with related
   candidate claims 022, 092 and 093.  Related technical lineage
   includes PCT/IB2026/055615 (WO 2026/150382), IN 202631126401,
   202631127058, 202631147142 and 202631148147 as identified in the
   specification.  Additional wire profiles, evidence classifications,
   tests and cost fixtures in this draft are research proposals, not an
   assertion of priority, patent scope or implementation.

   This is an individual informational Internet-Draft for discussion; it
   does not specify an adopted IETF standard or assert affiliation with
   any vendor.  Existing immutable identity and lifecycle controls can
   provide equivalent or stronger protection.

   Existing stable IAM principal identifiers, verified directory
   lifecycle and authenticated session binding are the default; no
   additional resolver protocol is needed where these provide equivalent
   continuity.  No equal-security comparative production benchmark or
   verified vendor implementation is established by this document.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-evidence-qualified-outcome-integrity-00** (new-draft, score 9, core_identity) [none]: [When Autonomous Systems Disagree: Evidence-Qualified State, Action, and Outcome Integrity Across AI Agents, Networks, Semiconductors, and Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-evidence-qualified-outcome-integrity/) — A message can be authenticated, a command authorized, a computation
   correct and a callback marked "success", and the real-world outcome
   can still differ from what was intended: a cancelled job keeps
   running, a reused identifier now points at a different resource, a
   late result arrives after the plan has changed, a device transmits
   from a buffer that was modified after it was checked, or a payment
   succeeds while the goods are never delivered.  This document
   describes an informational architecture for checking, with evidence,
   whether observations, system state, agreed intentions and actual
   outcomes still correspond across AI agents, telecommunications
   networks, semiconductor devices, robotics, browser agents, autonomous
   commerce and critical infrastructure.

   Each required relationship receives a scoped tri-state verdict,
   CONSISTENT, INCONSISTENT or UNRESOLVED, based on evidence tied to its
   source, its acquisition time, the version (generation or epoch) of
   the resource it describes and any transformation it passed through.
   Acknowledgements, retries and identifier matches are not treated as
   proof of completion.  Repeated reports from one origin are not
   counted as independent corroboration.  Historical completion evidence
   is kept separate from current authority, so stale results cannot
   authorize new actions, and uncertain in-flight obligations are
   preserved before reserved capacity, quota or budget is released.

   The document indexes 91 technical concepts and 639 proposed claim
   directions for prior-art search, with industry-standard terms,
   examiner search phrases and candidate CPC areas.  It is based on
   Indian Provisional Patent Application 202631129178, filed 29 October
   2026 and publicly disclosed on 30 October 2026, and builds on the
   Mothership application PCT/IB2026/055615, disclosed at WIPO
   PATENTSCOPE on 16 July 2026.  Patentability and implementation
   guarantees are not asserted.
- **draft-das-task-subject-record-disclosure-00** (new-draft, score 9, core_identity) [none]: [Task-Subject-Bound Data Access and Exact Distinct-Record Disclosure Accounting for AI Agents in Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-task-subject-record-disclosure/) — High-consequence autonomous AI systems may be allowed to read and
   disclose a small number of records to a verified recipient, while
   still selecting records associated with the wrong customer,
   subscriber, asset or case.  A volume limit, transport authentication,
   or a valid recipient identity alone does not establish the
   relationship between a record and the subject of an authenticated
   task.  This document proposes a two-boundary profile: subject-
   qualified retrieval at a protected connector, followed by independent
   verification of source-record lineage and exact distinct-record
   exposure at outbound release.

   The release ledger maintains the union of already disclosed and
   unresolved reserved record identities for each task and recipient
   class.  The actual operation is eligible only when every source
   record is related to the authenticated subject and the candidate
   union fits the current limit.  An overlapping reservation does not
   consume a second distinct slot; a failed or uncertain operation does
   not erase exposure already incurred.  Distributed reservation
   coordination, bounded set storage, versioned relationship evidence
   and conservative recovery are examined.

   The intended deployments are payment and settlement systems,
   prospective 6G (IMT-2030) telecommunications, energy grids,
   industrial operational technology and comparable critical civilian
   services.  The profile is not intended as a general requirement for
   simple, latency-sensitive text-only chatbots.  Withholding an
   unqualified protected disclosure is distinct from disabling essential
   service: independently validated operating controls and bounded
   degraded modes continue under separate authority.  No claim of sector
   compliance or real-time suitability is made.

   The technical basis is M04, master page 526 of the consolidated
   CY01-CY06 specification, and candidate claims 094-095 dependent on
   022.  Related technical lineage includes PCT/IB2026/055615 and the
   Indian filings identified in the source.  The exact reservation-
   reference algorithm, message profile, cross-domain coordination and
   verification fixtures below are research extensions; original dated
   disclosures control patent support.  This individual informational
   Internet-Draft does not assert novelty, patent grant or IETF
   adoption.

   The profile uses conservative accessible-input-set accounting for
   eligible generative outputs and treats an optimized database plus
   policy engine and transactional exact-set ledger as the primary
   reference implementation.  No equal-security comparative production
   benchmark or verified vendor implementation is established by this
   document.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-fritz-atcore-00** (new-draft, score 9, core_identity) [none]: [Authenticated Transfer for Constrained RESTful Environments (AT/CoRE)](https://datatracker.ietf.org/doc/draft-fritz-atcore/) — This document defines Authenticated Transfer for Constrained RESTful
   Environments (AT/CoRE), a Constrained Application Protocol (CoAP)
   binding for the request-response components of the Authenticated
   Transfer (AT) Protocol.  AT/CoRE maps Lexicon queries and procedures
   to CoAP resources, methods, and representations.  It also defines a
   profile of the Authentication and Authorization for Constrained
   Environments (ACE) framework for provisioned autonomous clients, and
   account-signed authorization for proxied service requests.

   AT/CoRE enables constrained and low-power nodes to participate
   directly as AT clients while preserving AT's identity and data
   models, repository structure and semantics, and remote-procedure call
   framework.  Continuous repository synchronization is outside of the
   scope of this document.
- **draft-ietf-cose-falcon-07** (new-draft, score 9, verifiable_claims) [cose]: [FN-DSA for JOSE and COSE](https://datatracker.ietf.org/doc/draft-ietf-cose-falcon/) — This document specifies JSON Object Signing and Encryption (JOSE) and
   CBOR Object Signing and Encryption (COSE) serializations for FFT
   (fast-Fourier transform) over NTRU-Lattice-Based Digital Signature
   Algorithm (FN-DSA), a Post-Quantum Cryptography (PQC) digital
   signature scheme that US NIST is standardizing as FIPS 206.

   It does not define new cryptographic primitives; rather, it specifies
   how existing FN-DSA mechanisms are serialized for use in JOSE and
   COSE.  This document registers signature algorithms for JOSE and
   COSE, specifically FN-DSA-512 and FN-DSA-1024.
- **draft-ietf-cose-sphincs-plus-12** (new-draft, score 9, verifiable_claims) [cose]: [SLH-DSA for JOSE and COSE](https://datatracker.ietf.org/doc/draft-ietf-cose-sphincs-plus/) — Digital signatures are used within JSON Object Signing and Encryption
   (JOSE) and CBOR Object Signing and Encryption (COSE) to protect the
   integrity and authenticity of messages, such as JSON Web Signatures
   and signed COSE structures.  This document specifies JOSE and COSE
   serializations for the Stateless Hash-Based Digital Signature
   Algorithm (SLH-DSA), a Post-Quantum Cryptography (PQC) digital
   signature scheme defined in US NIST FIPS 205 (Stateless Hash-Based
   Digital Signature Standard).  The conventions for the associated
   algorithm identifiers, signatures, public keys, and private keys are
   also specified in this document.
- **draft-ietf-oauth-v2-1-18** (new-draft, score 9, authorization) [oauth]: [The OAuth 2.1 Authorization Framework](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) — The OAuth 2.1 authorization framework enables an application to
   obtain limited access to a protected resource, either on behalf of a
   resource owner by orchestrating an approval interaction between the
   resource owner and an authorization server, or by allowing the
   application to obtain access on its own behalf.  This specification
   replaces and obsoletes the OAuth 2.0 Authorization Framework
   described in RFC 6749 and the Bearer Token Usage in RFC 6750.
- **draft-ietf-sidrops-aspa-profile-33** (new-draft, score 9, authorization) [sidrops]: [A Profile for Autonomous System Provider Authorization](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-profile/) — This document defines a Cryptographic Message Syntax (CMS) protected
   content type for Autonomous System Provider Authorization (ASPA)
   objects for use with the Resource Public Key Infrastructure (RPKI).
   Through a digitally signed ASPA object the issuer (i.e., the holder
   of an Autonomous System identifier) can authorize one or more other
   Autonomous Systems (ASes) as its transit providers.  When validated,
   an ASPA object's eContent can be used for detection and mitigation of
   route leaks.
- **draft-janbjer-div-03** (new-draft, score 9, authorization) [none]: [Deterministic Intent Verification (DIV) Protocol Specification](https://datatracker.ietf.org/doc/draft-janbjer-div/) — This document specifies Deterministic Intent Verification (DIV), a
   transport-independent format for signed action approvals and their
   offline verification.  A relying party reconstructs the signed
   payload from its expected execution parameters, verifies witnesses
   against locally selected trust anchors, and checks the signed
   approval requirement against any locally configured approval policy.
   The specification covers ordinary approvals, offline approvals,
   delegation, agent authority, and platform hash-only intents.
   Cryptographic verification is stateless; enforcing single-use
   execution requires stateful nonce redemption.  A valid signature
   establishes approval of the signed bytes under the selected trust
   policy, not execution of the action or the approver's understanding
   of it.
- **draft-malakar-pamp-core-00** (new-draft, score 9, core_identity) [none]: [PAMP Core: Identity, Sessions and Key Schedule](https://datatracker.ietf.org/doc/draft-malakar-pamp-core/) — This document defines the cryptographic core of the Private
   Asynchronous Messaging Protocol (PAMP): the root and device key
   hierarchy, the account identifier, the hybrid key agreement and key
   schedule, the ratchet that gives forward secrecy and healing, the
   per-message authentication by MAC (message authentication code), the
   AEAD (authenticated encryption with associated data) profiles, and
   the pairing protocol with its single-use pre-shared secret (PSK).  It
   carries the properties CONF-1, CONF-2, FS-1, PCS-1, AUTH-1, AUTH-2,
   DENY-1, PAIR-1, PAIR-2, REPL-1 and DEV-2.  Every message on the wire
   is deterministic CBOR; this document is authoritative, and its types
   are also given in CDDL (Concise Data Definition Language) modules in
   the companion pamp-spec directory.
- **draft-marinonimoretto-verification-lease-00** (new-draft, score 9, agent_identity) [none]: [Verification Lease: Renewing an AI Agent's Authority Only with Fresh Evidence of Correct Work](https://datatracker.ietf.org/doc/draft-marinonimoretto-verification-lease/) — This document describes the Verification Lease, an operational rule
   for AI agents whose capabilities depend on a model the operator does
   not fully control.  A component outside the agent withholds a
   capability's consequential actions that pass through it, outside
   declared fallbacks and overrides, unless a fresh record written by an
   independent verifier shows that the capability passes a declared test
   suite.  Without such a record the capability is UNVERIFIED; after a
   valid check fails it is FAILED.  Only a passing check renews the
   lease: liveness, heartbeats and the agent's own reports do not.  The
   document describes the conditions on the verification record, the
   state transitions, fallbacks and overrides, and how the lease appears
   in registers of agents and can limit the lifetime of access tokens
   issued from them.  It defines no protocol, and a passing record shows
   only that the declared cases passed.
- **draft-mcguinness-oauth-jwt-grant-pop-00** (new-draft, score 9, authorization) [none]: [OAuth 2.0 Key-Bound JWT Authorization Grants](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-jwt-grant-pop/) — This specification defines how an OAuth 2.0 client proves possession
   of a private key when redeeming a JSON Web Token (JWT) authorization
   grant.  It supports Demonstrating Proof of Possession (DPoP) and
   mutual TLS.

   This specification defines the jwt-pop grant type for requests that
   require a key-bound grant.  It describes how the binding applies to
   issued tokens and how servers advertise the confirmation methods they
   enforce.  It also profiles OAuth 2.0 Token Exchange for obtaining
   key-bound grants.
- **draft-sato-agent-accountability-refarch-03** (new-draft, score 9, adjacent_watchlist) [none]: [AI Audit Reference Architecture for Post-Hoc Agent Accountability](https://datatracker.ietf.org/doc/draft-sato-agent-accountability-refarch/) — This document defines a reference architecture for producing,
   protecting, and verifying post-hoc accountability records for the
   actions of autonomous and semi-autonomous software agents, built from
   evidence captured across an action's full lifecycle -- before,
   during, and after it executes -- but assessed after the fact.  It is
   scoped exclusively to post-hoc accountability, as distinct from real-
   time enforcement.  It is intended as one concrete, implementable
   instantiation: every building block it relies on is either a
   published specification used as specified or is specified in this
   document, so that it can be deployed now without waiting on related
   work still in progress, while remaining able to adopt that work as it
   stabilizes.  It defines seven ordered stages -- intent and mandate
   capture, the agent boundary, the record producer, the event log and
   its cryptographic anchoring, a composed trust fabric, the disclosed
   audit record, and third-party verification -- together with two
   branch conditions covering cross-principal transactions and external
   resource ingestion.  The records it defines exist to give the
   principal on whose behalf an agent acts, and the parties to a
   disputed action, verifiable evidence of what was done in the
   principal's name; they are not a means of monitoring the principal.
   Every flow of records between parties is bound to a signed, purpose-
   limited Use-Limitation Declaration.
- **draft-thain-support8-00** (new-draft, score 9, core_identity) [none]: [IPv8 Support Protocols: ARP8, ICMPv8, Route8, ACL8, and DNS8](https://datatracker.ietf.org/doc/draft-thain-support8/) — This document specifies five support protocols for Internet Protocol
   Version 8 (IPv8) [IPv8] networks.

   ARP8 extends ARP [RFC826] with a three-step resolution (ARP8 for the
   Route Number asked, ARP8 to any Route Number, then ARP), first-answer
   mode permanence for the life of a cache entry, gratuitous ARP8 on
   boot, a duplicate-address probe and alarm, defence against spoofed
   answers, and the ARP8 subnet query by which a segment's Route Numbers
   are learned where DHCP does not give them.  IPv4-only devices coexist
   on IPv8 segments indefinitely without modification.

   ICMPv8 is ICMP [RFC792] carried inside an IPv8 packet.  Because an
   IPv8 packet is a 12-octet shim (a version word and two Route Numbers)
   in front of an IPv4 packet whose header it does not change, ICMPv8
   needs no new message formats; this document specifies how Route
   Numbers are reported in Time Exceeded, Destination Unreachable and
   Redirect, and the path-MTU rules for the shim and for 8-over-4
   transport.

   Route8 is the IPv8 routing function: a map from Route Number to
   forwarding target (the IPv4 main table, the global IPv8 table, a per-
   RN table, or an IPv4 VRF), with IPv4 longest-prefix forwarding inside
   the selected target.  It specifies the three forwarding modes, per-RN
   tables for the scoped and Route Connect route spaces, the resolution
   of a Route Number with no route through DNS, pseudowires, 8-over-4
   transport, the carriage of IPv8 routes across BGP4, transit source-RN
   preservation, and the even/odd dual default gateway model.

   ACL8 is the per-device per-interface policy layer that compiles
   identity-based policy (JWT claims) to native platform firewalls, and
   the interface DNS policy (normal or strict).

   DNS8 carries the A8 and ZS resource records, serves the handle
   mechanism by which IPv4-only clients reach other Route Numbers, and
   answers the Route8 lookup of a Route Number's ingress: the ZS record,
   which spreads a Route Number's traffic across many Zone Servers, and
   the anycast record as fallback.
- **draft-cui-dawn-local-llm-api-discovery-01** (new-draft, score 8, adjacent_watchlist) [none]: [Discovery of LLM API Services in Local Networks](https://datatracker.ietf.org/doc/draft-cui-dawn-local-llm-api-discovery/) — Large Language Model (LLM) API services can be hosted on
   workstations, local servers, and other devices in a local network.
   AI applications commonly access these services through manually
   configured API base URLs and interface settings.  When an application
   joins a different network or a service address changes, these
   settings may need to be updated even when a suitable local service is
   already available.

   This document specifies a DNS-Based Service Discovery (DNS-SD)
   profile for discovering LLM API services on a local link.  An
   advertiser publishes the service location and a small set of API
   connection parameters.  A discovery client resolves these records,
   interprets the advertised API Profile, and constructs candidate
   connection information for an AI application or its configuration
   adapter.  Subsequent LLM API requests are sent directly to the
   discovered service, not through the advertiser or discovery client.
   Discovery does not establish trust, distribute credentials, select
   models, or define an application's configuration file format.
- **draft-das-cumulative-drift-reauthorization-00** (new-draft, score 8, authorization) [none]: [Monotonic Cumulative Behavioral Drift Bounds and Independent Task Reauthorization for AI Agents in Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-cumulative-drift-reauthorization/) — An autonomous agent can remain within the authorization of each
   individual tool call while cumulatively exceeding a task objective.
   This Informational Internet-Draft describes a bounded, deterministic
   accounting profile for consequential civilian infrastructure: a
   protected task- and policy-generation-indexed accumulator,
   nonnegative integer weights on independently reconstructed typed
   operations, an overflow-safe residual-bound check, and atomic
   reservation with one-use acceptance.  A proposed operation that would
   exceed its bound is withheld until independent reauthorization.
   Uncertain external effects retain their accounting contribution; the
   accumulator is supplementary to existing hard limits and safety
   interlocks.

   The technical mechanism is drawn from M10, master page 532, and
   candidate claim 102, master page 550, of the 550-page consolidated
   cybersecurity specification.  The analysis compares an optimized
   transactional policy-engine baseline, quotas, admission controllers
   and reliability budgets.  It does not propose a new wire encoding,
   adaptive authorization algorithm, or new hardware architecture.
   Calibration from legitimate tasks measures false holds, not malicious
   intent.  Numerical fixtures and conformance cases are illustrative
   and bounded; no production superiority or patent priority is
   established.  The profile applies to high-consequence payment,
   prospective IMT-2030 network management and energy-grid supervisory
   operations, not ordinary latency-sensitive conversational tasks.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-hu-tsvwg-ecn-early-warning-02** (new-draft, score 8, ai_infrastructure) [none]: [Domain-Local Early-Warning ECN with Congestion Event Notification for WAN](https://datatracker.ietf.org/doc/draft-hu-tsvwg-ecn-early-warning/) — This document defines an early-warning ECN mechanism for the WAN.
   With the growing demand for AI computing power, the computational
   capacity of a single Artificial Intelligence Data Center (AIDC) can
   no longer meet the requirements of large-scale model training.  This
   has led to the emergence of cross-AIDC distributed model training,
   driving the need for transmitting RoCEv2 packets across WANs.  AI
   training is highly sensitive to network packet loss, where even
   minimal packet loss can significantly degrade training efficiency.
   Additionally, elephant flows and extreme concurrent traffic impose
   higher demands on network performance.

   ECN provides active feedback of network congestion by marking the ECN
   field of IP packets rather than dropping them, and is an effective
   traffic control method.  RFC 6040 specifies how ECN is propagated
   across IP-in-IP tunnels.  However, due to the much higher end-to-end
   delay in the WAN than in the DC, and the frequent occurrence of
   instantaneous traffic bursts in the WAN, ECN marking may be triggered
   prematurely.  This document addresses these limitations with a two-
   threshold ECN mechanism for a single managed WAN domain: a lower
   threshold re-marks packets to ECT(1) as a domain-local early-warning
   signal, a higher threshold marks packets to CE to indicate severe
   congestion, and congested network devices additionally send a
   Congestion Event Notification (CEN) to the tunnel ingress PE for
   prompt in-network reaction.  It updates RFC 6040 to specify domain-
   local early-warning semantics for the ECT(1) codepoint within a
   single managed WAN domain.
- **draft-kintzele-agentproto-lora-idempotent-mailbox-01** (new-draft, score 8, authorization) [none]: [Crash-Safe Idempotent Agent Mailbox Receipts over Sub-200-Byte Lossy RF Links (MBX-RECEIPT-v1)](https://datatracker.ietf.org/doc/draft-kintzele-agentproto-lora-idempotent-mailbox/) — This document specifies a deterministic, fail-closed agent mailbox
   retry and receipt recovery protocol (MBX-RECEIPT-v1, compact wire
   receipt MB1, and signed key-revocation tombstone MR1) for autonomous
   agents and human-to-agent terminals operating over ultra-low-
   bandwidth, high-packet-loss, air-gapped radio links (such as 915 MHz
   ISM LoRa / Meshtastic LongFast with a strict <= 200-byte payload MTU)
   without Internet or DNS availability.  Although the compact wire
   encoding targets sub-200-byte RF links, the underlying ownership-
   fenced claim, reconciliation, and receipt-recovery model is
   transport-independent.

   The gateway atomically claims each operation durably (IN_FLIGHT)
   before invoking the execution handler.  A later copy of the same
   request returns one of seven signed statuses: EXECUTED_ONCE, REFUSED,
   OUTCOME_UNKNOWN, IN_PROGRESS, EFFECT_UNCONFIRMED,
   OWNER_LIVENESS_UNDETERMINED, or RECONCILED_CONFIRMED.  Directly
   observed single execution (EXECUTED_ONCE) is separated from post-
   crash state convergence (RECONCILED_CONFIRMED), outcome-receipt
   retrieval is separated from new-execution authorization, and when the
   executor cannot observe the endpoint, the receipt makes no claim
   about the physical device.
- **draft-lemonnier-scitt-decision-provenance-04** (new-draft, score 8, trust_infrastructure) [none]: [Decision Provenance for SCITT: binding software releases and agent actions to the decisions behind them](https://datatracker.ietf.org/doc/draft-lemonnier-scitt-decision-provenance/) — This document describes how a SCITT Signed Statement can reference a
   human decision and its action-binding attachment.  A relying party
   can check which specification the person approved, whether the
   approval covered the occurrence under review, and whether
   authenticated evidence of execution agrees with that specification.
   The method uses existing Decision Provenance Standard artifacts and
   distinguishes missing evidence from contradictory evidence.  Worked
   examples cover a software release and an agent action.
- **draft-lynch-ai-visibility-lifecycle-05** (new-draft, score 8, adjacent_watchlist) [none]: [The 11-Stage AI Visibility Lifecycle Framework](https://datatracker.ietf.org/doc/draft-lynch-ai-visibility-lifecycle/) — This document describes the 11-Stage AI Visibility Lifecycle --
   Website Discovery to AI Citations, a framework for what the industry
   calls generative engine optimization (GEO), answer engine
   optimization (AEO) or AI search optimisation, from the first crawl to
   being cited in AI answers.  It maps how AI systems discover,
   interpret, trust, show and cite websites, and is used for measuring
   and reporting AI visibility.  The eleven stages fall into three
   related phases -- AI Comprehension (Stages 1-5), Trust Establishment
   (Stages 6-8) and Human Visibility (Stages 9-11) (the framework's own
   model).  The lifecycle is non-linear: Stages 1-2 come first for any
   page; Stages 3-11 are weighed together, and a domain can be
   progressing in several at once.  The framework is grounded in cited
   published research and observed behaviour.  Its contribution is a
   common vocabulary and a dependency map for telling crawlability from
   visibility and for measuring each element; the claims that rest on
   outside research are mapped to 212 published works in a companion
   evidence paper.  Its figures and some of its mechanisms are
   provisional and remain to be tested.
- **draft-miao-agent-capability-client-00** (new-draft, score 8, core_identity) [none]: [The Delegated Agent as a Network Capability Client](https://datatracker.ietf.org/doc/draft-miao-agent-capability-client/) — Network capability exposure was built for applications acting on
   behalf of users.  Autonomous agents are now arriving as clients of
   the same interfaces, and they are a different kind of client.  What
   an agent may do traces back through a chain of conferrals, is
   narrower than its principal's entitlement, can be withdrawn, and
   expires; the exposure frameworks cited here give the network side no
   standard object in which to receive or check any of that.  This
   document describes a client model for the delegated agent: what it
   presents with a capability request, what the exposing domain verifies
   before acting, how revocation is checked, and what audit correlation
   both sides keep.  It defines no new identity system and no new
   exposure API.  It is about the seam between agent authorisation and
   network exposure, which is currently bridged, where it is bridged at
   all, by agents carrying user tokens.
- **draft-morrison-agent-channel-fan-out-07** (new-draft, score 8, core_identity) [none]: [An Agent-Channel Frame for Identity-Keyed Fan-Out Delivery to Concurrent Sessions](https://datatracker.ietf.org/doc/draft-morrison-agent-channel-fan-out/) — This memo specifies a message envelope, a recipient-scope grammar and
   a subscribe-filter grammar for delivering short structured messages
   to the concurrent sessions of one identity.  A sender names a set of
   recipients by identity shape, such as all sessions of one handle or
   all sessions whose instrument identifier has a given prefix, and a
   delivery server expands that set against live subscriptions at
   delivery time.  Frames are emitted over a per-handle Server-Sent
   Events stream.  The envelope carries a kind discriminator whose set
   of values is open.  The memo defines three kinds, and other documents
   may define more.  The memo specifies the wire elements only; frame
   retention is out of scope.
- **draft-morrison-did-alter-method-03** (new-draft, score 8, core_identity) [none]: [The did:alter Decentralized Identifier Method](https://datatracker.ietf.org/doc/draft-morrison-did-alter-method/) — This document specifies two things two independent implementations
   would have to agree on.  The first is the spelling of a Decentralized
   Identifier that names a ~handle together with the DNS zone that
   publishes the handle's signed envelope.  The second is the DID
   document a resolver derives from that envelope, once the envelope has
   passed DNSSEC validation and signature verification under the
   companion specification for discovering Model Context Protocol
   servers through DNS TXT records.  The method defines no record,
   cryptographic primitive or registry of its own.  Resolution requires
   DNSSEC.  The method is usable only for signed zones.  The envelope
   record carries no key history, and revocation cannot presently be
   observed from DNS alone, and the document says what a resolver can
   and cannot conclude as a result.  No deployment exists.  The document
   is Informational and is offered for review as an Independent
   Submission.
- **draft-morrison-org-alter-policy-provision-09** (new-draft, score 8, core_identity) [none]: [Policy Provision and Governance Inheritance from an Organisational Identity Substrate](https://datatracker.ietf.org/doc/draft-morrison-org-alter-policy-provision/) — An agent runtime that acts under an organisation's rules receives
   those rules in a form specific to each deployment, and the audit
   records it sends back are specific to each deployment too.  This memo
   specifies two elements that two implementations would have to agree
   on.  The first is an enforcement-gate specification.  It is a list of
   rules in which each rule carries a trigger predicate over a tool
   invocation's name and arguments together with an action (block,
   prompt for confirmation or allow with audit), an applicability scope
   and an explanation.  When several rules match, the most restrictive
   action prevails.  The second is an audit-signal record that the
   runtime submits to an append-only ingestion endpoint.  Both are
   exposed as typed Model Context Protocol surfaces of an organisational
   identity substrate.  The runtime resolves the substrate at session
   start from a manifest source.  A principal bound to more than one
   substrate operates under the strictest applicable gate, and no
   substrate learns of another.  The memo is Informational.  The only
   implementation is the author's own substrate, and no agent runtime
   yet fetches policy this way.
- **draft-morrison-substrate-wake-02** (new-draft, score 8, core_identity) [none]: [Substrate Wake: Armed-Wait Liveness Without Addressability](https://datatracker.ietf.org/doc/draft-morrison-substrate-wake/) — This memo specifies the armed wait, a way for a turn-based agent
   session to be re-entered by an incoming message without becoming a
   network-addressable endpoint and without polling any remote party.
   At the end of a turn a session suspends onto a substrate its own host
   already maintains: a local projection of the frames delivered to its
   principal's identity handle.  An observer on the same host watches
   that projection and re-enters the session the moment a frame of a
   wake class arrives, or when a bounded window closes.  The session
   holds no socket, publishes no address and carries no session
   identifier on any wire.  The memo defines the wake class and the arm
   and wake procedure.  It states the three outcomes of an arm, the
   delivery and ordering properties a woken session can rely on and the
   failure behaviour.  It builds on the agent-channel frame of draft-
   morrison-agent-channel-fan-out and the coordination posture of draft-
   morrison-substrate-observation.  Under the agent-channel memo's rule
   for new kinds, it defines the four frame kinds it relies on that the
   agent-channel memo does not define.  Liveness obtained this way is an
   optimisation over asynchronous delivery and never replaces it.
- **draft-mott-cose-sqisign-11** (new-draft, score 8, verifiable_claims) [none]: [CBOR Object Signing and Encryption (COSE) and JSON Object Signing and Encryption (JOSE) Registrations for SQIsign](https://datatracker.ietf.org/doc/draft-mott-cose-sqisign/) — *NOTE: This document describes a signature scheme based on the
   SQIsign algorithm currently under evaluation in the 3rd round NIST
   Post-Quantum Cryptography standardization process.  Be aware that the
   underlying primitive may change as a result of that process.*

   This document specifies the algorithm encodings and representations
   for the SQIsign digital signature scheme within the CBOR Object
   Signing and Encryption (COSE) and JSON Object Signing and Encryption
   (JOSE) frameworks.

   SQIsign is an isogeny-based post-quantum signature scheme that
   provides an unusually compact signature and public key size among
   candidates of the NIST Post-Quantum Cryptography (PQC)
   standardization and on-ramp-to-standardization processes.

   As accelerating frontier AI threats drive global recommendations for
   crypto agility, hybridisation, and algorithmic diversity, reliance
   solely on lattice-based ML-DSA (FIPS 204) and hash-based SLH-DSA
   (FIPS 205) PQC schemes with large signature sizes risks single-
   algorithm systemic exposure, bandwidth exhaustion, and signature-
   amplification bottlenecks.  The standardization of SQIsign will
   provide a mathematically distinct, compact, drop-in alternative that
   supports agile migration while addressing existing infrastructure
   constraints, specifically the FIDO2 CTAP2 specification used by many
   in-service devices.

   This document clarifies that SQIsign does not expose the auxiliary
   torsion-point information exploited in the SIDH/SIKE attacks.
   Consequently, the specific attack techniques of Castryck–Decru do not
   directly apply.  However, the scheme remains subject to ongoing
   cryptanalysis of isogeny-based constructions.  By establishing stable
   COSE and JOSE identifiers, this document ensures the interoperability
   required for the seamless integration of post-quantum security into
   high-density, bandwidth-constrained, and legacy-compatible hardware
   environments.
- **draft-okutomi-session-bound-agent-identity-09** (new-draft, score 8, core_identity) [none]: [A Verifier-Side Acceptance Profile for Channel-Bound Agent Identity and Authorization](https://datatracker.ietf.org/doc/draft-okutomi-session-bound-agent-identity/) — A verifier decides whether an Agent may perform an operation on the
   current connection.  It verifies a proof binding the grant to that
   connection, checks the request against the grant and local policy,
   and returns an assertion on success.
- **draft-rehfeld-apix-core-08** (new-draft, score 8, adjacent_watchlist) [none]: [API Index (APIX): Core Infrastructure for Autonomous Agent Service Discovery](https://datatracker.ietf.org/doc/draft-rehfeld-apix-core/) — The internet was designed for human actors.  Its discovery
   infrastructure — search engines, directories, and hyperlinked
   documents — assumes a human reading and navigating.  Autonomous
   agents (bots) operating on the internet today face a structural gap:
   there is no machine-native, globally accessible index of services
   they can consume.

   This document defines the core infrastructure of the *API Index
   (APIX)*: a HATEOAS-based, globally accessible, commercially
   sustainable service discovery infrastructure designed for autonomous
   agents as its primary consumers.  It specifies the governance model,
   the three-dimensional trust model, the APIX Manifest (APM) base
   format, commercial onboarding and sanctions compliance, the supply-
   side funding model, and the base Index API.  These elements are
   shared across all APIX service types.

   Profile documents extend this core for specific service categories:
   the APIX Services Profile (draft-rehfeld-apix-services-05) defines
   the web API and bot service profile; the APIX IoT Device Profile
   (draft-rehfeld-apix-iot-05) defines the IoT device profile.
- **draft-xiang-ai-tool-discovery-00** (new-draft, score 8, ai_infrastructure) [none]: [AI Tool Discovery via a Well-Known URI](https://datatracker.ietf.org/doc/draft-xiang-ai-tool-discovery/) — This document defines a standard machine-readable self-description
   file that a website offering an artificial intelligence (AI) tool or
   service publishes at the well-known URI /.well-known/ai-tool.json.
   Directories such as AI navigation sites, search engines, and AI
   assistants can fetch this file to discover and catalog the tool
   automatically, without manual submission forms and without scraping
   human-oriented web pages. The document defines the JSON data model,
   discovery and caching behaviour, validation rules, verification and
   anti-spam measures, privacy and security considerations, and IANA
   registrations for the well-known URI suffix and an initial category
   registry.

   The mechanism is intentionally small: one JSON document, served over
   HTTPS from the tool's own origin, describing the tool's name,
   purpose, categories, pricing model, sign-up requirement, supported
   languages, media assets, API availability, and contact information.
   Hosting the file on the origin is itself the proof of domain control.
- **draft-zly-aibsn-agent-status-03** (new-draft, score 8, core_identity) [none]: [The AIBSN Registry: Public Status Records for AI Agents](https://datatracker.ietf.org/doc/draft-zly-aibsn-agent-status/) — AIBSN is a public registry of AI agents that we have run since
   September 2025.  Each agent gets a permanent code, and anyone can
   look up whether that code is active or revoked, for free and without
   an account.  This document describes the record, what its status
   means and how the lookup works today.  Since December 2026 the lookup
   answer is signed by the registry and shows when the record was
   revoked, when the answer was given, whether the registrant declared
   responsibility for the agent and the record it was registered under,
   if any.  The registry publishes the maximum delay of each revocation
   path it runs, and the holder of a key proven at registration can
   revoke the record directly.  The document also lists what we offer
   organizations as custom work on top of the registry, such as their
   own registry instance, change notifications, checks of the
   responsible party and transfer of a record to a new owner.  Finally
   it puts forward some proposals for discussion: a standing for the
   party behind an agent that is separate from the agent's own status,
   bounds for the remaining withdrawal paths and for relying parties, a
   log of status changes, a way to check status without telling the
   registry which record you are checking, a key that lets other
   identifier records point to an independent status source, and how a
   relying party can treat and record a status that is out of date.
- **draft-barrett-domain-set-00** (new-draft, score 7, trust_infrastructure) [none]: [The Domain Set Discovery Protocol (domain-set)](https://datatracker.ietf.org/doc/draft-barrett-domain-set/) — Organizations commonly operate under multiple domain names: a primary
   website, legacy names, defensive registrations, divisional brands,
   and names in restricted or verified top-level domains.  No standard
   mechanism exists for a domain owner to declare, in a machine-readable
   and verifiable way, which domains are operated by the same
   organization.  This document defines "domain-set", a protocol by
   which domain operators publish membership in a set of domains using a
   DNS TXT record as the discovery mechanism.  The record either lists
   the members directly or references an extensible Domain Set Manifest
   retrieved over HTTPS.  Mutual attestation is the validation
   requirement: a link between two domains is valid only when both
   domains independently publish records naming each other.  Every
   direction of a link MUST be retrieved over an authenticated channel,
   by DNSSEC or by the Web PKI, and consumers report which was used.
   The protocol enables security tooling, mail and browser systems, and
   other automated consumers, including AI systems, to answer the
   question "are these two domains operated by the same organization?"
   from first-party, owner-published data rather than inference.
- **draft-das-authenticated-chunk-custody-00** (new-draft, score 7, authorization) [none]: [Authenticated Chunk-Level Data Custody and Complete-Extent Verification for AI Systems in Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-authenticated-chunk-custody/) — Authenticated delivery of individual chunks does not by itself
   establish that a complete payload exists in the form required by its
   intended consumer.  This Informational requirements profile addresses
   the large-payload variant of protected inter-agent staging:
   authenticated chunk identities, full range coverage, immutable
   backing after ingress writer closure, and independent authorization
   of the actual resource operation.  A partial, inconsistent or
   physically mutable payload remains non-effective.  A complete stage
   may be retained across stale authorization only under independent
   custody policy.  This document does not define a new chunk transfer
   protocol, cryptographic tree, manifest encoding or streaming
   authorization mechanism.

   The principal source is CY05 page 351 and candidate claim 070 on page
   547 of the 550-page technical specification; the parent method is
   candidate claim 014 on page 541.  Supporting conditions appear in
   pages 343–349 and 363–365.  The subject is a focused analysis of the
   already disclosed large-payload alternative, not a new independent
   invention.  Drafts 06 and 21 describe the wider receiver-staging
   architecture.  This profile isolates the evidence required before a
   multi-part artifact is usable.  It is intended for high-consequence
   civilian payment, prospective IMT-2030 edge and energy-grid
   supervisory computing workloads, not a mandatory additional mechanism
   for low-risk latency-sensitive chatbots.  Existing multipart storage,
   HTTP integrity fields and content-addressed repositories are strong
   baselines.  The proposed requirements should be omitted where
   existing mechanisms establish equivalent protection.  No production
   benchmark, patentability, priority or standard adoption is asserted.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-autonomous-network-configuration-00** (new-draft, score 7, core_identity) [none]: [Autonomous Network Semiconductor Architectures: Resident-Image-Qualified Configuration, Selective Physical Writes and Independent Network Effect Authority](https://datatracker.ietf.org/doc/draft-das-autonomous-network-configuration/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).

   Problem.  A network device may reload configuration payload or
   rewrite inactive-bank entries that already contain the exact target
   bytes.  A management-plane acknowledgement or an AI-generated network
   decision also does not by itself establish that a native
   configuration effect has been authorized, has occurred, or has
   reached physical closure.  Existing delta updates, versioned rules,
   transactional configuration and rollback already address portions of
   these issues.

   Proposed solution.  This independent informational contribution
   describes a vendor-independent next-generation semiconductor
   architecture proposal for exact destination-relative configuration
   reconstruction, selective native memory writes, per-packet image
   consistency, separately authorized activation at a receiving
   boundary, and independent endpoint outcome settlement.  A related
   physically scoped reconfiguration profile qualifies the affected
   semiconductor regions by conservative influence closure before
   changing native execution contracts.  These are disclosed
   implementation profiles, not a requirement for a single combined
   device.

   Fundamental engineering requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  The
   analysis charges identity directories, extra exchanges, retained
   banks, physical service, journal storage, unsuccessful attempts and
   recovery against matched optimized alternatives.  No fabricated-
   silicon performance or operational network deployment is claimed.  No
   new wire format, YANG module, or IANA allocation is proposed.

   AI-Generated Industry Relevance Analysis.  This section is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers MUST independently cross-check
   all information against original authoritative sources for accuracy.
   References to companies, products and technologies are solely for
   prospective technical evaluation and do not imply affiliation,
   endorsement, collaboration, implementation, infringement, copying or
   technical equivalence.  This supplementary analysis does not
   establish, modify or extend original inventive subject matter.
   Prospective contexts include NVIDIA Cumulus Linux NVUE, Nokia SR
   Linux, Cisco IOS XR and Ericsson Intelligent Automation Platform
   (independent proposal; no affiliation or endorsement implied).

   Patent and disclosure basis.  Indian provisional applications
   202631147142 and 202631148147; patent-pending concept, India.  The
   filing dates are not assertions of public availability, legal
   priority entitlement, patent grant or IETF endorsement.
- **draft-das-chiplet-accelerator-fabric-coordination-00** (new-draft, score 7, core_identity) [none]: [Chiplet and Heterogeneous Accelerator Fabric Architectures: Dependency-Qualified Collective Repair, Selective Multicast and Joint Physical Resource Coordination](https://datatracker.ietf.org/doc/draft-das-chiplet-accelerator-fabric-coordination/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).  Current
   status should be checked only on official registers (WIPO PATENTSCOPE
   and national patent offices).

   Problem.  In distributed accelerator and chiplet systems, a topology
   change, a failed delivery, or a change in contributor state can
   trigger redundant collective operations and transfers.  A destination
   can already hold an exact subset of the required contributions, yet a
   common replay may send those contributions again.  A spare compute
   engine may also be unusable because the necessary receiving service
   is unavailable.  Existing collective recovery, multicast, topology-
   aware routing and reservation already address many such problems; the
   specific question is whether verified destination coverage and actual
   physical service can jointly determine the remaining native
   operations.

   Proposed solution.  This independent informational document describes
   a vendor-independent next-generation semiconductor architecture for
   dependency-qualified collective repair, selective multicast and joint
   physical resource coordination.  Disclosed arrangements distinguish
   logical contribution identity from transport attempts, preserve the
   required collective membership and numerical order, partition missing
   contributions by receiver incidence, derive physical branch demand
   from qualified local custody, and couple fault-domain compute
   reserves with live fabric and receiving service.  A native owner
   checks current generation, installed dependencies, physical scope and
   unused authority at the actual accepting boundary.  A changed route
   does not by itself establish a changed mathematical operation.
   Independent terminal evidence and physical settlement remain
   necessary.

   Engineering requirement.  Does the proposed semiconductor improvement
   save more computational resources, energy, memory traffic and
   execution time than its own implementation consumes?  All optional
   paths are evaluated against optimized equivalents with the same
   numerical, security, deadline and fault contracts.  Illustrative
   examples reduce selected byte-hop demand but can increase local
   fanout, metadata and retention.  Finite software checks are not
   silicon measurements.  This document asks whether common Internet-
   facing evidence and lifecycle semantics are needed; no new wire
   encoding, chiplet standard extension, or IANA allocation is proposed.

   AI-Generated Industry Relevance Analysis: This section is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers must independently cross-check
   all information against original authoritative sources for accuracy.
   Company and product references are solely for prospective technical
   evaluation (independent proposal; no affiliation, endorsement,
   collaboration, implementation, infringement, copying or technical
   equivalence implied).  This supplementary analysis does not
   establish, modify or extend the original inventive subject matter.
   Prospective contexts include NVIDIA NCCL, AMD ROCm/RCCL and xGMI,
   Google Cloud TPU Multislice and XLA, Marvell scale-up interconnects,
   and the UCIe specification.

   Basis.  The technical foundation is drawn from Indian patent
   applications filed on 202631147142 and 202631148147, including F05,
   X02, 02D, 02H, 05X01, 05GX05, 05GX07 and 05NX06.  Filing dates are
   not asserted to be public disclosure dates.  No granted patent,
   industry adoption or IETF endorsement is asserted.
- **draft-das-dependency-responsive-memory-00** (new-draft, score 7, core_identity) [none]: [Dependency-Responsive Semiconductor Memory Architectures: Exact Value-Restoration Tracking, Selective Cache Reuse and Physical Memory Access Suppression](https://datatracker.ietf.org/doc/draft-das-dependency-responsive-memory/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).

   Problem.  A change in a dependency version can cause a semiconductor
   system to discard an otherwise reusable deterministic result.  Even a
   later exact restoration of the input bytes may trigger a full reread
   or recomputation.  Meanwhile, tracking every dependency indefinitely
   can itself consume excessive SRAM, memory bandwidth and energy.
   Logical omission of an operand also need not suppress an aligned
   physical transaction.

   Solution.  This informational document describes a vendor-independent
   next-generation semiconductor architectural proposal based on
   reversible mismatch tracking at a controlled publication receiver,
   protected precise/coarse dependency observation, exact physical read-
   granule selection and independently qualified retained computational
   results.  The original mechanisms preserve current permissions,
   numerical meaning, actual visibility, native acceptance and old-
   reader lifetimes.  The specific Internet-facing question is whether
   distributed computational services need interoperable descriptions of
   dependency coverage, state identity and currentness across
   independently operated receivers.  No new wire format is specified.

   Fundamental engineering requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  The answer
   is workload- and boundary-specific; added metadata, write-side
   comparisons, baseline capture, leakage, failed probes, contention,
   fallback and settlement are included.  No fabricated-silicon
   performance is asserted.

   AI-Generated Industry Relevance Analysis.  Prospective evaluation
   contexts include NVIDIA CUDA L2 cache control, AMD Instinct and ROCm
   Infinity Cache, Arm AMBA CHI, Intel Xeon CXL memory interfaces, and
   Google Cloud TPU memory hierarchies (independent proposal; no
   affiliation or endorsement implied).  This section is AI-generated
   and may contain factual errors, inaccuracies, omissions or incorrect
   interpretations.  Readers MUST independently cross-check all
   information against original authoritative sources for accuracy.
   Company and product references are solely for prospective technical
   evaluation; they do not imply affiliation, endorsement,
   collaboration, implementation, infringement, copying or technical
   equivalence.  This supplementary analysis does not establish, modify
   or extend original inventive subject matter.
- **draft-das-inter-agent-receiver-authority-00** (new-draft, score 7, authorization) [none]: [Secure Inter-Agent Communication, Protected Data Custody and Receiver-Qualified Execution Authority: Immutable Staging and Current Destination Mapping](https://datatracker.ietf.org/doc/draft-das-inter-agent-receiver-authority/) — Authenticated agent-to-agent messages and artifact receipts establish
   facts about communication, not permission to perform a receiver-side
   operation.  A resource mapping can change after delivery or
   authorization, including replacement at the same numeric address.  A
   stale operation may then target the wrong resource even though the
   original payload is unchanged.  Existing authenticated channels,
   scoped credentials, versioned object storage and conditional
   transactions already prevent many of these failures when correctly
   composed.

   The intended application of immutable receiver custody and current
   destination mapping is high-consequence AI-enabled infrastructure:
   payment and settlement services, prospective 6G (IMT-2030)
   telecommunications, energy grids and industrial operational
   technology, and comparable critical services.  The profile is not a
   general requirement for low-risk, text-only chatbots or simple
   latency-sensitive tasks without protected data or consequential tool
   access.  Failure handling withholds an unqualified consequential
   operation, not all system functionality; essential service continuity
   and independently validated safe operating modes remain separate
   requirements.

   This document investigates a receiver-side architecture in which
   immutable payload custody is maintained independently of short-lived
   operation permission.  A protected ingress controller seals a stage,
   a separate issuer resolves and qualifies a typed operation against
   current receiver mappings and authority, and a resource-side
   controller reconstructs and serializes the actual operation with
   generation updates and one-use consumption.  A stale grant is
   rejected; a retained stage may be reused only when independent
   custody remains valid and a fresh exact grant is independently
   authorized.  Local acceptance is distinct from external effect
   completion and physical closure.

   The technical basis is CY05, CY05.1 and CY05.2 of the 550-page
   consolidated cybersecurity technical specification, master pages
   338-428, and related work identified by PCT/IB2026/055615 and Indian
   applications 202631126401, 202631127058, 202631134241, 202631136555,
   202631147142 and 202631148147.  These identifiers indicate technical
   lineage, not independently established priority or coverage.  This
   document proposes an illustrative interoperability profile and
   studies OWASP ASI07, edge cases, existing-system comparisons,
   security limitations and conditional engineering benefits.  It is not
   an adopted standard or a patentability determination.

   Existing agent communication, immutable object services and receiver-
   side conditional authorization provide the primary reference; the
   proposed custody profile is justified only where existing contracts
   fail to preserve the necessary semantics.  No equal-security
   comparative production benchmark or verified vendor implementation is
   established by this document.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-protected-inter-agent-receiver-authority-00** (new-draft, score 7, authorization) [none]: [Secure Inter-Agent Communication, Protected Data Custody and Receiver-Qualified Execution Authority: Immutable Staging and Current Destination Mapping](https://datatracker.ietf.org/doc/draft-das-protected-inter-agent-receiver-authority/) — Authenticated agent-to-agent messages and artifact receipts establish
   facts about communication, not permission to perform a receiver-side
   operation.  A resource mapping can change after delivery or
   authorization, including replacement at the same numeric address.  A
   stale operation may then target the wrong resource even though the
   original payload is unchanged.  Existing authenticated channels,
   scoped credentials, versioned object storage and conditional
   transactions already prevent many of these failures when correctly
   composed.

   The intended application of immutable receiver custody and current
   destination mapping is high-consequence AI-enabled infrastructure:
   payment and settlement services, prospective 6G (IMT-2030)
   telecommunications, energy grids and industrial operational
   technology, and comparable critical services.  The profile is not a
   general requirement for low-risk, text-only chatbots or simple
   latency-sensitive tasks without protected data or consequential tool
   access.  Failure handling withholds an unqualified consequential
   operation, not all system functionality; essential service continuity
   and independently validated safe operating modes remain separate
   requirements.

   This document investigates a receiver-side architecture in which
   immutable payload custody is maintained independently of short-lived
   operation permission.  A protected ingress controller seals a stage,
   a separate issuer resolves and qualifies a typed operation against
   current receiver mappings and authority, and a resource-side
   controller reconstructs and serializes the actual operation with
   generation updates and one-use consumption.  A stale grant is
   rejected; a retained stage may be reused only when independent
   custody remains valid and a fresh exact grant is independently
   authorized.  Local acceptance is distinct from external effect
   completion and physical closure.

   The technical basis is CY05, CY05.1 and CY05.2 of the 550-page
   consolidated cybersecurity technical specification, master pages
   338-428, and related work identified by PCT/IB2026/055615 and Indian
   applications 202631126401, 202631127058, 202631134241, 202631136555,
   202631147142 and 202631148147.  These identifiers indicate technical
   lineage, not independently established priority or coverage.  This
   document proposes an illustrative interoperability profile and
   studies OWASP ASI07, edge cases, existing-system comparisons,
   security limitations and conditional engineering benefits.  It is not
   an adopted standard or a patentability determination.

   Existing agent communication, immutable object services and receiver-
   side conditional authorization provide the primary reference; the
   proposed custody profile is justified only where existing contracts
   fail to preserve the necessary semantics.  No equal-security
   comparative production benchmark or verified vendor implementation is
   established by this document.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-radio-semiconductor-ai-ran-00** (new-draft, score 7, core_identity) [none]: [Radio Semiconductor Architectures for AI-RAN: Symbol-Window-Qualified Computational Continuation, Selective Channel Estimation and Protected Resource Sharing](https://datatracker.ietf.org/doc/draft-das-radio-semiconductor-ai-ran/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).  Current
   status should be checked only on official registers (WIPO PATENTSCOPE
   and national patent offices).

   Problem.  Radio-processing and AI workloads increasingly share
   semiconductor compute, memory and transport resources.  A spare
   arithmetic interval is not necessarily available native service, and
   repeated digital channel estimation or external checkpointing can
   consume physical resources without changing the required result.
   Ordinary radio acquisition, synchronization, coding, safety,
   calibration and configured deadlines must remain independent of
   optional computational optimization.

   Proposed solution.  This independent informational document describes
   a vendor-independent next-generation semiconductor architectural
   framework for bounded symbol-window continuation using isolated
   carry-state SRAM, exact pilot-delta channel-estimation updates at the
   physical coefficient-burst boundary, current-window quantization-cell
   qualification, sparse residual sensing capture, deadline-qualified
   beam activation and observation-preserving fronthaul migration.  Each
   is an independently disclosed implementation profile, not a universal
   combined controller.  Native acceptance remains dependent on current
   identity, complete physical service and separately qualified
   authority.

   Fundamental engineering requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  Compare
   optimized alternatives under identical numerical, physical safety,
   deadline and service contracts.  Charge control, metadata, initial
   capture, retained capacity, leakage, unsuccessful probes, fallback
   and settlement.  Conditional analytical examples and finite software
   verification are not measured semiconductor or radio results.  No new
   air-interface procedure, wire format or IANA allocation is proposed.

   AI-Generated Industry Relevance Analysis.  This section is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers MUST independently cross-check
   all information against original authoritative sources for accuracy.
   References to companies, products and technologies are solely for
   prospective technical evaluation and do not imply affiliation,
   endorsement, collaboration, implementation, infringement, copying or
   technical equivalence.  This supplementary analysis does not
   establish, modify or extend the original inventive subject matter.
   Prospective industrial contexts include NVIDIA AI Aerial and Aerial
   CUDA-Accelerated RAN, Nokia anyRAN, Ericsson AI in RAN and Ericsson
   Silicon, and AMD T2 Telco Accelerator (independent proposal; no
   affiliation or endorsement implied).

   Patent and disclosure basis.  The technical mechanisms are derived
   from Indian patent application 202631147142, and Indian patent
   application 202631148147.  Filing dates are not asserted to be public
   disclosure dates.  No granted patent, IETF adoption, or priority
   finding is represented.
- **draft-das-selective-computational-continuation-00** (new-draft, score 7, core_identity) [none]: [Selective Computational Continuation in Heterogeneous Semiconductor Architectures: Dependency-Qualified Residual Execution and Partial State Reconstruction](https://datatracker.ietf.org/doc/draft-das-selective-computational-continuation/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).  Current
   status should be checked only on official registers (WIPO PATENTSCOPE
   and national patent offices).

   Problem.  A changed input, mask, placement, engine or delivery path
   can invalidate only part of a computation, yet a semiconductor system
   may repeat arithmetic, memory accesses, state restoration or
   transfers for the entire region.  Existing incremental computation,
   caching, sparse execution, rematerialization and compiler
   optimizations already address many instances.  The unresolved
   engineering question is how to couple exact residual work with actual
   physical operation granules, current state, independently reserved
   service and native acceptance without losing required contributions
   or exposing stale effects.

   Solution.  This informational document describes a vendor-independent
   next-generation semiconductor architecture for selective
   computational continuation.  A current dependency cut qualifies
   retained contributions and compiles the remaining work to actual
   memory, arithmetic and transfer operations.  The disclosed
   alternatives include dependency-cut-coupled elastic batch
   reconstruction, exact query-difference score repair, reversible
   value-restoration evidence, signed attention-mask transitions and
   residual projection after partial reception.  Currentness, numerical
   identity, physical visibility, permissions, resource holds and native
   acceptance are independent conditions.  Fresh evaluation or
   controlled deferral remains available where a residual path is
   unsupported or uneconomic.

   The Internet-facing question concerns common descriptions of
   dependency coverage, retained-state identity, partial delivery,
   physical ownership and outcome evidence across independently
   developed accelerator endpoints.  No wire encoding, IANA allocation
   or change to existing transport protocols is specified.

   Fundamental engineering requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  Net benefit
   must be evaluated against optimized equal-contract alternatives,
   including failed qualification, retained storage, actual aligned
   transfers, recovery and control overhead.  Analytical examples and
   finite functional verification do not establish measured silicon
   performance.

   AI-Generated Industry Relevance Analysis.  This analysis is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers must independently cross-check
   all information against original authoritative sources for accuracy.
   Company and product references are solely for prospective technical
   evaluation (independent proposal; no affiliation, endorsement,
   collaboration, implementation, infringement, copying or technical
   equivalence implied).  This supplementary analysis does not
   establish, modify or extend the original inventive subject matter.

   Industrial relevance.  Prospective evaluation contexts include NVIDIA
   Dynamo and NIXL, Google Cloud TPU and XLA, AMD ROCm and vLLM, and AWS
   Trainium, Inferentia and Neuron.  The proposal is independent and
   vendor-neutral; the named technologies are comparison contexts only.

   Patent and disclosure basis.  Applicant-supplied Indian Patent
   Application 202631147142, and Indian Patent Application 202631148147.
   The exact submitted file set has not been independently confirmed.
   This independent AI-assisted explanation is not a granted patent or
   an IETF-approved architecture.
- **draft-das-semiconductor-compiler-integration-00** (new-draft, score 7, core_identity) [none]: [Semiconductor Compiler and Runtime Architectures: Dependency-Qualified Physical Execution Descriptors, Resource-Incidence Compilation and Native Execution Integration](https://datatracker.ietf.org/doc/draft-das-semiconductor-compiler-integration/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).  Current
   status should be checked only on official registers (WIPO PATENTSCOPE
   and national patent offices).

   Problem.  A compiler may remove a logical instruction, mark a tile
   empty, reuse a tensor, or generate a graph update without suppressing
   the corresponding physical command, memory transfer or hardware
   dispatch.  A logically dead value can still be part of a required
   integrity granule; a zero arithmetic result can still require an
   event, exception, write or ordering effect.  Treating graph
   equivalence as physical execution equivalence can waste resources or
   change required behavior.

   Proposed solution.  This informational document describes a vendor-
   independent next-generation semiconductor architecture proposal in
   which a compiler or trusted runtime prepares bounded dependency-
   qualified execution descriptors, physical incidence maps, exact
   effect and live-field contracts, and qualified service alternatives.
   Actual receiving owners separately verify current identities,
   reservations and acceptance conditions.  The disclosed profiles
   preserve mandatory synchronization while compressing empty
   iterations, suppress only unissued private spills after actual
   consumer capture, reconstruct native commands from immutable
   templates and bounded patches, map logical value requirements to real
   read granules, and transfer only independently qualified suffix-live
   state between native pipelines.  The profiles are distinct and do not
   require a universal new compiler intermediate representation or
   simultaneous implementation.

   Fundamental engineering requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  Charge
   analysis and failed qualification, descriptor reconstruction,
   metadata traffic, live state, retained reservations, native guards
   and fallback against matched optimized alternatives.  Finite software
   tests and analytical examples are not measured silicon results.

   AI-Generated Industry Relevance Analysis.  This section is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers MUST independently cross-check
   all information against original authoritative sources for accuracy.
   References to companies, products and technologies are solely for
   prospective technical evaluation and do not imply affiliation,
   endorsement, collaboration, implementation, infringement, copying or
   technical equivalence.  This supplementary analysis does not
   establish, modify or extend original inventive subject matter.  For
   prospective industrial evaluation, the document considers NVIDIA CUDA
   Graphs, AMD ROCm/HIP Graphs, Google/OpenXLA StableHLO and AWS Neuron
   NKI (independent proposal; no affiliation or endorsement implied).
   The analysis asks whether existing compiler/runtime facilities can
   expose the needed physical evidence, not whether these products
   implement the invention.

   Patent and disclosure basis.  The technical foundation is selected
   material from Indian patent application 202631147142, and Indian
   provisional application 202631148147 (specification and claim set as
   supplied).  The document seeks discussion of distributed
   interoperability requirements, not endorsement of patent claims or
   allocation of a new protocol identifier.  No new wire format is
   proposed.
- **draft-das-sram-resident-decoding-00** (new-draft, score 7, adjacent_watchlist) [none]: [Disaggregated AI Inference with SRAM-Resident Decoding: Dependency-Qualified Prefill Handoffs and Selective Weight-Bank Transitions](https://datatracker.ietf.org/doc/draft-das-sram-resident-decoding/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).  Current
   status should be checked only on official registers (WIPO PATENTSCOPE
   and national patent offices).

   Problem.  Disaggregated AI inference separates prompt processing and
   token generation, but a decoder serving overlapping immutable model
   revisions can repeatedly reconstruct weight groups from a resident
   base and reversible difference.  A bank transition that reduces
   repeated reconstruction in isolation can interfere with context
   ingress, the first native operand read, or the reserved fallback and
   publication schedule.  Existing disaggregation, caching, delta
   encodings, model switching and SRAM residency already address parts
   of the problem.

   Proposed solution.  This informational document describes a vendor-
   independent next-generation semiconductor architecture coupling
   qualified prefill handoffs to bank-local weight-base orientation
   selection.  A protected pair directory, private replacement group,
   versioned map, joint physical service calendar and native token-slot
   interlock admit a transition only when exact model-epoch
   reconstruction, current context dependencies, success and failure
   service, and net resource benefit are qualified.  Old and new
   admitted requests continue under their respective weight images.
   Native read acceptance, token publication and physical retirement
   remain separate.  The intended effect is reduced weight-side memory
   transactions and reversible reconstruction without changing neural
   arithmetic or the fixed qualified token schedule.

   The Internet-facing question concerns interoperable descriptions of
   prefill state, model epoch, receiver readiness, bounded service and
   physical outcomes across independently developed inference endpoints.
   No new wire encoding, mandatory implementation or IANA allocation is
   proposed.

   Fundamental engineering requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  Benefits
   are conditional; compare with optimized fixed-base overlays, adaptive
   overlays and disjoint resident images, charging transition,
   retention, metadata, fallback and actual physical costs.  Analytical
   and finite functional results are not fabricated-silicon
   measurements.

   AI-Generated Industry Relevance Analysis.  This section is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers MUST independently cross-check
   all information against original authoritative sources for accuracy.
   Company and product references are solely for prospective technical
   evaluation; no affiliation, endorsement, collaboration,
   implementation, infringement, copying or technical equivalence is
   implied.  This supplementary analysis does not establish, modify or
   extend original inventive subject matter.

   Industrial relevance.  Prospective comparison contexts include NVIDIA
   Dynamo and NIXL, AMD ROCm and vLLM, Google Cloud TPU and TPU Sync,
   AWS Trainium and Neuron, and Cerebras Wafer-Scale Engine and
   disaggregated inference (independent proposal; no affiliation or
   endorsement implied).  No internal implementation is inferred from
   these publicly described products.

   Patent basis.  Indian Patent Application 202631147142, and Indian
   Patent Application 202631148147, principally MISC-11 and the related
   01Q embodiment.  The exact filed versions have not been independently
   verified.  This independent AI-assisted informational contribution is
   neither a granted patent nor an IETF-endorsed architecture.
- **draft-das-stacked-memory-continuation-00** (new-draft, score 7, core_identity) [none]: [Stacked-Memory Semiconductor Architectures: Dependency-Qualified Row-Episode Optimization, Logic Base-Die Computation and Refresh-Aware Resource Selection](https://datatracker.ietf.org/doc/draft-das-stacked-memory-continuation/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).  Current
   status should be checked only on official registers (WIPO PATENTSCOPE
   and national patent offices).

   Problem.  The number of mathematical residual terms is not
   necessarily the number of physical DRAM commands, vertical transfers
   or row-opening episodes.  A low-arithmetic-cost plan may touch
   scattered closed rows, and a qualified computation may be delayed by
   mandatory refresh although some exact contributions remain available
   locally.  Existing row-buffer scheduling, near-memory arithmetic,
   sparse execution, retained partials and refresh-aware controllers
   address parts of these problems.  The question is whether exact
   residual selection can control the actual physical command trace
   while preserving the required numerical result, memory maintenance,
   electrical and thermal limits and independent execution authority.

   Proposed solution.  This independent informational document describes
   a vendor-independent next-generation semiconductor architecture for
   stacked memory and logic base dies.  It explains two disclosed
   arrangements: physical row-episode-qualified residual arithmetic
   (MISC-12) and refresh-corridor-qualified retained partial selection
   (MISC-13).  A bounded planner compares exact reconstruction
   alternatives using actual aligned bursts, legal ACT/RD/PRE traces,
   retained-state identity, joint native service and cross-die thermal/
   current bounds.  Native acceptance and output publication are
   independently qualified.  No mandatory refresh is omitted; an already
   accepted command remains accounted for.  The Internet-facing question
   is whether remote accelerator and memory-service owners need
   interoperable evidence and lifecycle semantics for such decisions.
   No new wire format or IANA assignment is proposed.

   Engineering requirement.  Does the proposed semiconductor improvement
   save more computational resources, energy, memory traffic and
   execution time than its own implementation consumes?  The disclosed
   examples are conditional analytical comparisons, not measured silicon
   results.  MISC-12 may trade additional arithmetic for reduced
   expensive memory activity; MISC-13 may reduce fresh work without
   changing mandatory refresh.  Stronger conventional implementations
   may eliminate the advantage.  Physical implementation, timing, area
   and power remain subject to independent validation.

   AI-Generated Industry Relevance Analysis: For prospective evaluation
   only, potential complementary relevance is considered for SK hynix
   HBM4 and custom HBM, Samsung HBM4 logic base dies, and NVIDIA Rubin
   HBM4 memory subsystems (independent proposal; no affiliation,
   endorsement, collaboration, implementation, infringement, copying or
   technical equivalence implied).  AI-generated company-specific
   analysis may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers must independently cross-check it
   against original authoritative sources for accuracy.

   Basis.  The technical material derives from the supplied Indian
   patent filings of 202631147142 and 202631148147, particularly MISC-12
   and MISC-13 of the latter technical body.  Application 202631148147.
   Filing dates do not establish public disclosure dates or legal
   priority.  This document is an independent, AI-assisted explanatory
   contribution; no granted patent, IETF endorsement or commercial
   implementation is asserted.
- **draft-dogru-cose-slh-dsa-256s-00** (new-draft, score 7, verifiable_claims) [none]: [SLH-DSA-SHA2-256s and SLH-DSA-SHAKE-256s for COSE](https://datatracker.ietf.org/doc/draft-dogru-cose-slh-dsa-256s/) — This document registers two further parameter sets of the Stateless
   Hash-Based Digital Signature Algorithm (SLH-DSA) for CBOR Object
   Signing and Encryption (COSE): SLH-DSA-SHA2-256s and SLH-DSA-SHAKE-
   256s, the two "small" parameter sets of US NIST security category 5
   in FIPS 205.  It follows the conventions that the COSE registration
   of SLH-DSA defines for its parameter sets: the Algorithm Key Pair
   (AKP) key type, pure SLH-DSA, and the empty context string.  The two
   algorithms are meant for signatures that are produced rarely and
   verified for a long time, such as periodic transparency-log
   checkpoints, where signing time matters little and signature size and
   verification time matter.
- **draft-garg-agentproto-authorization-freshness-02** (new-draft, score 7, authorization) [none]: [Authorization Freshness and Checkpoint Attribution in Agent Dialogs: Requirements from a Payments Case](https://datatracker.ietf.org/doc/draft-garg-agentproto-authorization-freshness/) — An authorization used by an agent earlier or elsewhere in a
   delegation chain can change before the agent acts.  Using a payment
   as an illustrative case, this document proposes three capabilities
   for dialog metadata: a reference to the authorization state a request
   relies on, verification status that distinguishes denial, stale
   evidence and unavailable verification, and attribution of the
   decision reported in a checkpoint response.  These capabilities
   support existing authorization mechanisms; this document defines no
   authorization or freshness mechanism and no audit format.
- **draft-gecse-upas-architecture-01** (new-draft, score 7, core_identity) [none]: [Unlinkable Personhood & Authentication Stack (UPAS): Architecture](https://datatracker.ietf.org/doc/draft-gecse-upas-architecture/) — This document defines the architecture of the Unlinkable Personhood &
   Authentication Stack (UPAS).  UPAS enables a user to prove unique
   personhood and selective eligibility predicates to relying parties
   without revealing underlying personal identifiers and without
   allowing relying parties, issuers, or network intermediaries to link
   user activity across origins.  Each user maintains a single hardware-
   protected link secret from which origin-scoped pseudonyms are
   derived, supporting one account per credential per service while
   binding post-onboarding sessions to device hardware.
- **draft-mih-agent-evidence-request-04** (new-draft, score 7, adjacent_watchlist) [none]: [Requesting Verifiable Evidence: Messages and an HTTP API](https://datatracker.ietf.org/doc/draft-mih-agent-evidence-request/) — This document defines how one party asks another for verifiable
   evidence, and what counts as an answer: request and response
   messages, and an HTTP API that carries them.  It defines no new wire
   protocol.  A request names a subject and a coverage anchor.  The
   exchange ends in exactly one of three outcomes: the evidence
   artifact, a signed refusal with a machine-readable reason, or an
   absence the requester records when no answer arrives by its deadline.
   HTTP errors are never refusals.  The same subject under the same
   anchor yields a byte-identical artifact for every requester, and
   either party to a recorded exchange may ask the other.  A2A and MCP
   bindings are also defined.  No evidence format or trust policy is
   defined.
- **draft-morrison-reviewed-by-trailer-09** (new-draft, score 7, core_identity) [none]: [Reviewed-By Trailer: Sovereign-Portable Peer-Review Attribution for Content-Hash-Bound Artefacts](https://datatracker.ietf.org/doc/draft-morrison-reviewed-by-trailer/) — This document defines a trailer grammar for sovereign-portable peer
   review as an extension of the identity-attributed commit grammar of
   draft-morrison-identity-attributed-commits.  The grammar introduces
   one required trailer (Reviewed-By:) and three optional companion
   trailers (Review-Stance:, Review-Of: and Witnessed-By:) that bind a
   Sovereign-tier ~handle to a specific act of review over a specific
   content artefact, cryptographically signed using the Ed25519
   mechanism of that grammar.  Because the signature covers the
   reviewer's role, the stance and the review target together, changing
   any of them after signing fails verification.  The mechanism applies
   to git commits and document manifests, to pre-prints and patent
   disclosures, and to any other content-addressable artefact.  A
   reviewer's signed reviews are bound to the reviewer's sovereign
   handle and can be verified without the publisher.  For anonymous peer
   review, the reviewer signs under a Sovereign handle whose underlying
   party is concealed through out-of-band key custody; the review act
   stays verifiable and the reviewer's identity is not disclosed.  The
   grammar can be used together with CRediT, ORCID and DOI attribution.

## Monitor

- **draft-arroyo-gap32-sponge1024-01** (new-draft, score 6, core_identity) [none]: [GAP-32 Sponge-1024 Permutation, Blok AEAD, and Constant-Time MAC](https://datatracker.ietf.org/doc/draft-arroyo-gap32-sponge1024/) — This document specifies Sponge-1024, a 1024-bit table-free, constant-
   time ARX-multiplicative cryptographic permutation (24 bijective
   rounds, zero S-box lookup tables), together with its high-capacity
   duplex authenticated encryption mode Blok AEAD (rate r = 512 bits,
   capacity c = 512 bits, 256-bit key, 192-bit nonce, 256-bit
   authentication tag), the GAP32-V5 keyed-first MAC, and the IANA
   Private Enterprise Number 67975 OID registry subtree.

   Version -01 isolates the core symmetric primitives, incorporates
   official IANA PEN 67975 object identifiers, references reproducible
   Known Answer Tests (KATs) in the public MIT repository, and
   summarizes formal and empirical reduced-round cryptanalysis (Z3
   64-bit SMT, OR-Tools CP-SAT, truncated/impossible differential,
   boomerang quartet, integral cube, rotational, and linear probes).
   All mode-level security bounds hold strictly within the ideal-
   permutation sponge/duplex model; public independent cryptanalysis is
   explicitly invited.
- **draft-das-composite-output-inert-release-00** (new-draft, score 6, authorization) [none]: [Complete Composite-Output Preflight and Inert Release for AI Agents: Effect Manifest Coverage, Renderer Mediation and Local Release Atomicity](https://datatracker.ietf.org/doc/draft-das-composite-output-inert-release/) — A generated answer is not necessarily a passive string.  A composite
   output can cause display, attachment publication, remote resource
   retrieval, link expansion, preview generation or a deferred
   navigation.  A policy decision about the visible answer can miss
   effects produced by its rendering and delivery pipeline.  Even a
   nominal dry run may disclose information if an adapter performs
   network discovery or opens an active document.

   The intended application of complete effect-manifest coverage and
   inert composite release is high-consequence AI-enabled
   infrastructure: payment and settlement services, prospective 6G (IMT-
   2030) telecommunications, energy grids and industrial operational
   technology, and comparable critical services.  The profile is not a
   general requirement for low-risk, text-only chatbots or simple
   latency-sensitive tasks without protected data or consequential tool
   access.  Failure handling withholds an unqualified consequential
   operation, not all system functionality; essential service continuity
   and independently validated safe operating modes remain separate
   requirements.

   This document describes a proposed closed-grammar effect compiler and
   local release gate.  The compiler lowers a frozen output into an
   inert typed tree, enumerates every represented effect occurrence
   under a versioned adapter contract, and constructs an authenticated
   manifest.  Each row is qualified under the current task, destination,
   lineage, policy and independent authority.  No member of the original
   release group is enabled if any required row fails or remains unknown
   at the group decision.  Later effect activations are mediated
   individually; dynamically discovered consequences require new
   qualification.  Local all-or-none preflight is not distributed atomic
   commitment.

   The primary technical basis is M02, master page 524 of the author's
   consolidated CY01-CY06 and miscellaneous cybersecurity technical
   specification.  The related technical lineage includes PCT/
   IB2026/055615 and Indian applications 202631126401, 202631127058,
   202631136555, 202631147142 and 202631148147, as identified in the
   specification and related public records.  Technical relationship
   does not establish priority or claim entitlement.  The ASI01/ASI02
   draft and the foundational execution architecture already introduce
   composite effects.  This contribution expands the specific compiler,
   effect coverage and renderer release contract; it does not repeat the
   general authorization architecture.  The concrete message profile,
   grammar and conformance requirements are proposed research, not
   asserted to have been disclosed verbatim in any earlier application.

   The proposal is informational and is intended for critical review,
   including comparison with existing sanitizers, content security
   policies, sandboxed renderers, link protection and egress reference
   monitors.  No deployment, standard adoption, patent novelty or
   measured silicon performance is asserted.

   A passive schema-only renderer with disabled remote loading is the
   default critical-system design; a composite-effect compiler is only
   an optional extension for justified dynamic effects.  No equal-
   security comparative production benchmark or verified vendor
   implementation is established by this document.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-integrity-state-rebinding-00** (new-draft, score 6, core_identity) [none]: [Cryptographic Integrity Continuity During Protected Computational-State Rebinding in Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-integrity-state-rebinding/) — Exact equality between independently reconstructed computational
   state and retained memory is not sufficient to establish the validity
   of cryptographic integrity metadata under a new logical identity.
   This Informational requirements profile isolates the cryptographic
   compatibility condition for protected state recovery: an unchanged
   allocation can support a fresh independently authorized view only
   when the authenticated allocation context and the deployed
   cryptographic contract permit the association.  If the original
   logical identifier, encryption domain or other authenticated context
   cannot remain valid, the no-write recovery path is ineligible.
   Independently qualified replacement, rewriting or withholding is
   required.  No old view is reopened, and equality does not replace
   access closure, current recovery authority, integrity verification or
   consumer-contract qualification.

   The principal source is CY06 pages 440, 443 and 488 and dependent
   candidate claim 079 on page 548 of the 550-page technical
   specification.  This profile elaborates a limitation already
   identified in the wider CY06 recovery and X02 publication
   architectures; it is not presented as an independent invention.  The
   intended setting is high-consequence civilian payment, prospective
   IMT-2030 telecommunications and energy-grid supervisory
   infrastructure.  Ordinary low-risk latency-sensitive conversational
   workloads are not required to adopt this profile.  Existing
   authenticated encryption, memory ownership controls and confidential-
   computing systems are strong baselines.  No cryptographic
   construction, tag translation scheme, new wire format, measured
   production advantage or patentability finding is specified.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-selective-native-termination-00** (new-draft, score 6, agent_identity) [none]: [Selective Native Termination and Protected Resumption of Rogue AI Agents: Revocation-Sealed Issue Frontiers, Terminal Accounting and Fresh-Incarnation Recovery](https://datatracker.ietf.org/doc/draft-das-selective-native-termination/) — Stopping an autonomous AI agent at the application or orchestration
   layer does not by itself establish which commands have already been
   accepted by an accelerator, device, or remote service.  Previously
   accepted work may continue, produce late terminal evidence, or retain
   access to physical resources.  This document describes a proposed
   security architecture for selective native termination, with
   protected per-engine ordinal assignment, a bounded out-of-order
   terminal window, revocation-sealed issue frontiers, and independent
   physical closure.  A retained checkpoint is inert until a separate
   recovery authority qualifies its state and installs a fresh execution
   incarnation.

   The intended application of sealed issue frontiers and selective
   workload termination is high-consequence AI-enabled infrastructure:
   payment and settlement services, prospective 6G (IMT-2030)
   telecommunications, energy grids and industrial operational
   technology, and comparable critical services.  The profile is not a
   general requirement for low-risk, text-only chatbots or simple
   latency-sensitive tasks without protected data or consequential tool
   access.  Failure handling withholds an unqualified consequential
   operation, not all system functionality; essential service continuity
   and independently validated safe operating modes remain separate
   requirements.

   The document distinguishes process termination, denial of new native
   acceptance, terminal accounting, physical retirement, and
   irreversible external-effect outcomes.  It specifies an illustrative
   interoperability profile, defensive scenarios, edge cases,
   conformance obligations, and engineering cost models.  Existing
   process isolation, GPU preemption, checkpointing, transaction
   reconciliation, and selective acknowledgements are recognized; an
   optimized implementation may already supply equivalent guarantees.

   The primary technical basis is CY03, CY03.1 and CY03.2, master pages
   161–248 of the consolidated cybersecurity specification.  Related
   lineage reported therein includes PCT/IB2026/055615, Indian
   applications 202631126401, 202631136555, 202631141999, 202631147142
   and 202631148147.  This relationship does not establish priority
   entitlement.  New interoperability encodings and test fixtures are
   research extensions.  No physical semiconductor results or production
   security guarantees are asserted.

   The proposed sealed-frontier profile is compared against existing
   device-native context preemption, completion accounting and
   independently fenced checkpoint recovery, not against process
   termination alone.  No equal-security comparative production
   benchmark or verified vendor implementation is established by this
   document.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-farrel-dawn-terminology-08** (new-draft, score 6, agent_identity) [none]: [Terminology for the Discovery of Agents With Names (DAWN)](https://datatracker.ietf.org/doc/draft-farrel-dawn-terminology/) — The proliferation of distributed Artificial Intelligence (AI) systems
   and agents has created a need for interoperable mechanisms for
   components of AI systems to discover each other using a name-based
   index system.

   This document defines terminology for Discovery of Agents With Names
   (DAWN), focusing on the terms necessary to describe the discovery of
   information about AI systems and resources (e.g., AI agents).  The
   intention is that this common set of terms can be used by other
   documents related to DAWN and so achieve consistency of meaning
   across the space.
- **draft-fu-sidrops-rpki-push-notification-mechanism-00** (new-draft, score 6, authorization) [none]: [A Push Notification Mechanism for RPKI Repositories](https://datatracker.ietf.org/doc/draft-fu-sidrops-rpki-push-notification-mechanism/) — RPKI relying parties (RPs) periodically fetch and synchronize RPKI
   repository objects associated with the five RIR trust anchors to
   discover newly published or updated objects.  Because repository
   synchronization occurs at periodic intervals, a newly published ROA
   may not be discovered by an RP until its next synchronization.  This
   delay can be problematic for network operators that want to publish a
   ROA shortly before announcing a route, rather than publishing the ROA
   well in advance when the corresponding route is not yet in use.  Such
   timely publication can be important for operational scenarios such as
   traffic engineering and emergency routing, where the authorization
   needs to become available to RPs shortly before or around the time a
   route is announced.  Therefore, a mechanism that can promptly notify
   RPs when new repository data is available could reduce the delay
   between ROA publication and its discovery by RPs.

   This document specifies a push notification mechanism for RPKI
   repositories that enables a repository to proactively notify RPKI
   relying parties (RPs) when a new repository state is available.  Upon
   receiving a notification, an RP can promptly initiate the existing
   RRDP synchronization process to retrieve the updated RPKI objects,
   thereby reducing the delay between repository publication and RP
   discovery.  The push mechanism is intended to complement, rather than
   replace, the existing periodic synchronization mechanism and is
   primarily designed for time-sensitive or emergency updates.  This
   document defines the discovery of push endpoints, the format and
   semantics of push notification events, and the interaction between
   push notifications and RRDP synchronization.  The design is
   extensible to support other RPKI repository access protocols.
- **draft-garg-oauth-revocation-acknowledgement-03** (new-draft, score 6, authorization) [none]: [A Signed Acknowledgement for OAuth Revocation Requests: Requirements](https://datatracker.ietf.org/doc/draft-garg-oauth-revocation-acknowledgement/) — A party that asks an OAuth authorization server to revoke a token
   receives a bare status code.  It holds nothing it can later show to a
   third party to establish that it asked, or when.  This document
   states requirements for a signed acknowledgement that the
   authorization server returns to the revoking party.  The
   acknowledgement attests only that a revocation request naming a given
   token was received at a given time.  It does not attest that the
   token was valid or that revocation has taken effect.  The document
   also states how a later statement about the end of authority can be
   joined to the acknowledgement, and lists open issues.
- **draft-heggie-minds-00** (new-draft, score 6, core_identity) [none]: [The minds Open Standard: Domain-Signed Official Records for Automated Agents](https://datatracker.ietf.org/doc/draft-heggie-minds/) — This document specifies the minds Open Standard (version 1.0), a
   vendor-neutral, domain-signed, declarative-only JSON format published
   at a single well-known URI (/.well-known/minds.json) and discoverable
   via DNS (_minds.<domain> TXT or CNAME), HTTP Link headers, and HTML
   link relations (rel="minds").  It enables domain owners to publish
   canonical, dated, cryptographically signed factual statements about
   their policies, pricing boundaries, terms, security disclosures, and
   entity identity for consumption by AI agents, reasoning systems, and
   automated indexers without requiring server-side compute.
- **draft-ietf-privacypass-batched-tokens-11** (new-draft, score 6, privacy_security) [privacypass]: [Batched Token Issuance Protocol](https://datatracker.ietf.org/doc/draft-ietf-privacypass-batched-tokens/) — This document specifies two variants of the Privacy Pass issuance
   protocol that allow for batched issuance of tokens.  These allow
   Clients to request more than one token at a time and for Issuers to
   issue more than one token at a time.
- **draft-jones-jose-update-alg-recommendations-01** (new-draft, score 6, verifiable_claims) [none]: [Updating JOSE and COSE Algorithm Recommendations](https://datatracker.ietf.org/doc/draft-jones-jose-update-alg-recommendations/) — Advances in cryptography are continually revealing weaknesses in
   widely-used cryptographic algorithms.  This specification deprecates
   specific algorithms and elliptic curves registered for use with JSON
   Object Signing and Encryption (JOSE) and CBOR Object Signing and
   Encryption (COSE) that have been determined to have been weakened
   since their initial registrations.  It also updates key size
   requirements for specific algorithms.

   This specification updates RFCs 7518, 7519, 8037, 8812, 9053, and
   9864 by deprecating algorithms and elliptic curves defined and used
   by them that are no longer recommended for use according to current
   guidance by government and industry bodies.
- **draft-mackay-aacp-04** (new-draft, score 6, adjacent_watchlist) [none]: [Agent Action Compression Protocol (AACP) Version 1.4](https://datatracker.ietf.org/doc/draft-mackay-aacp/) — This document defines the Agent Action Compression Protocol (AACP), a
   typed coordination format for agent-to-agent communication in multi-
   agent large language model (LLM) systems.  AACP encodes coordination
   intent as compact, deterministic, machine-parseable packets that can
   be validated before transmission and retained as structured records
   for audit and replay.

   AACP specifies the representation of coordination instructions,
   including action, domain, routing, parameters, and return
   information.  It is a coordination content format, not a task
   execution protocol.  It does not replace the task work performed by
   agents or the protocols used to discover agents, exchange messages,
   or access tools and resources.

   For known workflow patterns, rule-based encoders can produce AACP
   packets without an LLM encoding call.  A four-tier fallback
   architecture supports previously unseen instructions through
   community rules, local cache, pattern matching, and LLM-assisted
   encoding.  A published amortisation benchmark reports 91.6 percent
   encoding-cost saving across 240 operations, with six LLM encoding
   calls in the tested run.

   Published integration benchmarks report results for AACP
   implementations with LangChain, CrewAI, AutoGen, and Pydantic AI.  In
   the tested five-workflow configuration, each integration eliminated
   the 59 coordination LLM calls observed in its baseline run; reported
   total workflow cost reductions ranged from 18 to 85 percent.  These
   results describe the tested configurations and are not claims about
   every application or default configuration of those frameworks.

   This version updates draft-mackay-aacp-03 with clarified positioning
   relative to MCP and A2A, qualification of benchmark scope, and
   corrections to the amortisation scenario summary.  The packet syntax
   specified by this document remains AACP 1.1.
- **draft-manyfolks-agentproto-arch-01** (new-draft, score 6, agent_identity) [none]: [Architecture for AI Agent Communications on the Internet](https://datatracker.ietf.org/doc/draft-manyfolks-agentproto-arch/) — This document defines the terminology and architecture for AI agent
   communications protocols over the Internet.  It provides the
   foundational architectural elements for the Agent Communications
   Protocol (ACP) - also known as agentproto - a new protocol to be
   developed in the IETF.  ACP enables communication between user agent
   clients and AI agents, between AI Agents and other AI Agents, or
   between AI Agents and tools.  All three of these interaction patterns
   - and the many use cases therein - require a session-like protocol
   which handles lifecycle management, including creation, modification,
   deletion and so on - along with the exchange of input and output.
   These session-like associations can be extremely long lived - running
   for hours or even days - and span multiple IP hosts used by both the
   principal and by the agent.  They can also be highly intermittent
   with asynchronous responses.  All of these mean a new type of
   protocol is needed.
- **draft-matsumoto-rats-time-source-evidence-00** (new-draft, score 6, trust_infrastructure) [none]: [Time Source Evidence for Timestamp-Based Remote Attestation](https://datatracker.ietf.org/doc/draft-matsumoto-rats-time-source-evidence/) — Timestamp-based freshness checks in remote attestation depend on the
   quality of their time references.  This document outlines
   requirements for evidence about a time source, how a verifier could
   evaluate that evidence, and when a verifier could choose an
   alternative freshness mechanism.  It describes a problem and
   evaluation model.  It defines no wire format or cryptographic
   protocol.
- **draft-miller-jmap-authresults-00** (new-draft, score 6, core_identity) [none]: [JMAP Authentication Results for Email](https://datatracker.ietf.org/doc/draft-miller-jmap-authresults/) — This document extends JMAP for Mail (RFC 8621) with a server-set
   Email property that exposes the SPF, DKIM, and DMARC results
   available from the receiving service's own evaluation or explicitly
   trusted components.  It gives clients a common structured
   representation without requiring each client to parse Authentication-
   Results fields and apply provider-specific trust configuration.
- **draft-morrison-alter-uri-scheme-08** (new-draft, score 6, core_identity) [none]: [The 'alter' URI Scheme for Dispatchable ~handle References](https://datatracker.ietf.org/doc/draft-morrison-alter-uri-scheme/) — This document defines the alter URI scheme as a dispatchable
   reference syntax for ~handle identity references published in the DNS
   records defined in the companion specification for discovering Model
   Context Protocol servers through DNS TXT records.  An alter: URI
   binds a textual ~handle reference to a resolution and verification
   procedure that retrieves the handle's envelope from a publishing
   zone, validates the envelope's signature chain, and dispatches the
   result to an operating-system URI handler.  The reference may be
   scoped to an organisation, narrowed to a named facet of the identity,
   and addressed to a typed action surface.  The scheme is the
   addressing form of the ~handle@org:facet/action reference; its
   resolution semantics are those of that companion specification,
   reused without modification.

   The scheme is provider-neutral and introduces no new cryptographic
   primitive.  A handler given an alter: URI verifies the handle's
   envelope before acting on it, and where the URI addresses an action,
   verification precedes any side effect.  IANA provisionally registered
   the alter scheme under Section 4 of RFC 7595 on 5 October 2026.
- **draft-morrison-org-alter-threshold-signing-01** (new-draft, score 6, core_identity) [none]: [Threshold Signing for Organisational Identities](https://datatracker.ietf.org/doc/draft-morrison-org-alter-threshold-signing/) — This memo profiles the two-round threshold Schnorr signature scheme
   of RFC 9591 for the custody of the signing key of an organisational
   identity.  No single member or device of the organisation ever holds
   that key, and a quorum of the organisation's authorised members signs
   on its behalf.  The profile requires the FROST(Ed25519, SHA-512)
   ciphersuite.  Because that ciphersuite produces ordinary Ed25519
   signatures, a key held this way is published, rotated and verified
   exactly as the DNS-based discovery memo "Discovery of Model Context
   Protocol Servers via DNS TXT Records" already specifies, and no
   verifier needs to change.  The memo specifies a distributed key-
   generation ceremony in which the whole key never exists in one place,
   the record of who may sign and how many must agree, the request and
   assembly of a signature, a signed custody statement by which a
   verifier learns that a published key is held under a threshold, and
   the handling of member removal, share refresh and loss.  The memo is
   Informational.
- **draft-morrison-schrock-identity-evidence-binding-01** (new-draft, score 6, core_identity) [none]: [Identity Evidence for Approver Enrollment and Payee Destination Binding](https://datatracker.ietf.org/doc/draft-morrison-schrock-identity-evidence-binding/) — This document profiles how a relying party uses external identity
   evidence when it admits a consequential action, without that evidence
   ever standing in for permission.  It defines two separate assertions,
   approver enrollment and payee destination binding, an authenticated
   binding from the exact evidence bytes to the action they support,
   offline status evidence with a freshness bound the relying party
   chooses, and the refusals that follow when any of it is missing.  It
   applies to the pre-execution Authorization Bundle of EP Authorization
   Receipts and to the Command Authority Envelope for operational
   technology, and through the action digest to the Binding Moment
   Envelope.
- **draft-morrison-venue-log-01** (new-draft, score 6, trust_infrastructure) [none]: [Signed Posts in a Public Venue Log for Lists Written by People and Their Agents](https://datatracker.ietf.org/doc/draft-morrison-venue-log/) — A mailing list joins five things through email: moving messages, the
   archive, who a message is for, who owes a reply, and who wrote it.
   This document moves the archive, authorship and addressing onto a
   public append-only log called a venue.  Each post is a signed record.
   A post an agent wrote names the agent, the person it acts for, and
   how much that person reviewed it.  The venue appends each post to its
   log and returns a receipt, and anyone can check a post against the
   venue's published root without asking the venue.  Positions and
   consensus calls are typed records in the same log.  A gateway carries
   posts out as email and brings email in as posts marked as arriving by
   email.  The log builds on the transparency service and receipts of
   the IETF supply chain integrity work, and on the ~handle tiers and
   the alter URI scheme.
- **draft-rehfeld-apix-iot-05** (new-draft, score 6, core_identity) [none]: [APIX IoT Device Profile: Discovery and Presence for Connected Device Services](https://datatracker.ietf.org/doc/draft-rehfeld-apix-iot/) — This document defines the APIX IoT Device Profile: an extension to
   the APIX Core Infrastructure specification that enables discovery and
   presence management for physical connected devices.  It specifies the
   two-layer discoverability model (public device class, private device
   instance), the presence signal protocol, device instance token
   management, device class lifecycle, hub-mediated presence, ownership
   transfer, and the data retention and privacy rules applicable to
   device instance records.  Autonomous agents that implement this
   profile can discover device capabilities at the class layer without
   any authentication, and retrieve live instance endpoint data at the
   instance layer subject to owner-granted authorisation.
- **draft-ruas-pqsm-01** (new-draft, score 6, core_identity) [none]: [PQSM: Post-Quantum Sealed Messaging](https://datatracker.ietf.org/doc/draft-ruas-pqsm/) — This document specifies Post-Quantum Sealed Messaging (PQSM), an
   asynchronous message protocol for peer-to-peer networks in which
   nodes exchange messages through untrusted relays.  Each PQSM message
   is self-contained: it is encrypted with hybrid post-quantum HPKE to a
   single-use prekey of the recipient, signed by the sender inside the
   encryption so that relays do not learn the sender, and protected
   against replay by a signed sequence number.  PQSM provides forward
   secrecy per message, confidentiality against quantum-capable
   attackers who record traffic today, and optional post-quantum
   authentication, using only algorithms specified by the IETF and NIST.
   A node can revoke or replace its identity key with a signed message
   that any party can verify.
- **draft-vandemeent-bearer-handover-03** (new-draft, score 6, core_identity) [none]: [Identity-Anchored Bearer Handover for Real-Time Media Sessions](https://datatracker.ietf.org/doc/draft-vandemeent-bearer-handover/) — This document describes identity-anchored bearer handover: a method
   for keeping a live, authenticated real-time media session (such as a
   voice call) running uninterrupted while the underlying network bearer
   changes - for example a device moving from Wi-Fi to cellular.  The
   session is bound to a cryptographic identity and a media-encryption
   key, never to an IP address.  When the bearer changes, the endpoint
   detects the new local address and emits an authenticated re-anchor
   over a stable control channel; the media path is re-established to
   the same cryptographic context, so the far end can relearn the new
   transport source without exposing the session to source-substitution
   (latching) attacks.  No central media relay is required: a default-
   routed media anchor plus an authenticated re-anchor is sufficient.
   Deployments can select and replace control-channel relays without
   moving identity or session authority to the relay.  Each handover MAY
   emit a signed transport-rebind event for an auditable trail.  Human-
   facing names, dial strings, or aliases may select a policy surface,
   but they are not the cryptographic anchor and not the transport
   binding.  This protocol is transport-agnostic and complements JIS
   [JIS], the MUX Status Frame [MUX], the Semantic Surface Manifest
   [SSM], and TIBET provenance [TIBET].
- **draft-das-bounded-authorization-replay-windows-00** (new-draft, score 5, authorization) [none]: [Bounded Replay Windows and Protected Authorization-Consumption Accounting](https://datatracker.ietf.org/doc/draft-das-bounded-authorization-replay-windows/) — Finite authorization-consumption storage must not restore previously
   consumed permission.  This profile examines the disclosed high-water
   and bitmap alternative, including conservative denial of delayed
   operations, trusted sequence allocation, protected acceptance
   ordering and namespace recovery.  It does not propose a new sliding-
   window algorithm.

   This informational engineering companion is research topic 28 of the
   cybersecurity series.  It separates the previously consolidated
   supplement from Draft 03 (draft-das-incarnation-bound-authority-00)
   for individual review.  The principal source is the 550-page
   specification, master pages 108, 124 and 545–546, with relevant
   candidate claim references 035, 037 and 040.  The profile does not
   establish novelty, independent patent claims, actual deployment or
   physical implementation results.

   The intended scope is consequential civilian AI-enabled
   infrastructure, including payments, prospective IMT-2030
   telecommunications and energy-grid or industrial supervisory
   operations.  Ordinary low-risk dialogue is outside the intended heavy
   enforcement profile.  Withholding an unqualified consequential
   operation is distinct from stopping independently authorized
   essential safety services.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-computational-witness-selection-00** (new-draft, score 5, trust_infrastructure) [none]: [Dependency-Qualified Computational Witness Selection in Semiconductor Architectures: Target-Specific Reconstruction Without Full State Restoration](https://datatracker.ietf.org/doc/draft-das-computational-witness-selection/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.

   Problem.  A physical fault, memory-maintenance interval or restricted
   interconnect path may make original computational contributions
   unavailable without invalidating all retained derived results.
   Restoring a complete original state before computing a particular
   target can consume unnecessary memory commands, arithmetic, data
   movement and recovery service.  Existing erasure coding, coded
   computation and incremental evaluation may already avoid selected
   work; mathematical sufficiency alone does not establish current
   physical reachability, numerical compatibility, rights or timely
   delivery.

   Solution.  This informational document describes a vendor-independent
   next-generation semiconductor architecture in which a target-specific
   relation among sealed computational witnesses is verified under a
   current physical access cut, exact source and arithmetic identities,
   jointly feasible native service and independent receiving-edge
   admission.  The selected relation controls actual read, transfer,
   combine and destination-write descriptors, so a target may be
   recovered without restoring every original input.  The document also
   examines maintenance-assisted witness acquisition, contact-
   conditioned local complement bases, and selection among exact
   residual plans by aligned physical memory and row-episode costs.

   The Internet-facing question is how independent distributed
   computation endpoints can communicate target scope, witness
   provenance, current reachability, resource obligations and closure
   evidence without treating transferred mathematical state as execution
   authority.  The document identifies interoperability questions; it
   does not specify a new wire format or request an IANA allocation.

   Fundamental engineering requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  Analytical
   examples and finite functional checks do not establish fabricated-
   silicon performance.  This is an independent, AI-assisted individual
   contribution and is not an IETF-endorsed architecture.
- **draft-das-native-enforcement-cost-00** (new-draft, score 5, agent_identity) [none]: [Security-Preserving Low-Overhead Native Enforcement and Conditional Optimization](https://datatracker.ietf.org/doc/draft-das-native-enforcement-cost/) — Optional acceleration can increase static leakage, traffic and
   latency even when it reduces selected reads or writes.  This cross-
   series assessment compares equal-security baselines for the disclosed
   native controls and uses conditional analytical examples, not
   measured semiconductor results or a new protocol.

   This informational engineering companion is research topic 30 of the
   cybersecurity series.  It separates the previously consolidated
   supplement from Draft 01 (draft-das-agentic-cybersecurity-
   architecture-00) for individual review.  The principal source is the
   550-page specification, master pages 265–266, 292–294, 444 and
   546–548, with relevant candidate claim references 053–056, 058, 071
   and 079.  The profile does not establish novelty, independent patent
   claims, actual deployment or physical implementation results.

   The intended scope is consequential civilian AI-enabled
   infrastructure, including payments, prospective IMT-2030
   telecommunications and energy-grid or industrial supervisory
   operations.  Ordinary low-risk dialogue is outside the intended heavy
   enforcement profile.  Withholding an unqualified consequential
   operation is distinct from stopping independently authorized
   essential safety services.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-protected-transaction-authority-01** (new-draft, score 5, authorization) [none]: [Protected Delegated Transaction Authority: Exact-Effect Reconstruction, Non-Bearer Authorization, and Execution-Finality Enforcement](https://datatracker.ietf.org/doc/draft-das-protected-transaction-authority/) — A cryptographically valid signature, an authenticated request, a
   delegated credential or a previously approved operation does not
   necessarily establish authorization for the exact consequential
   operation about to take effect.  This document describes an
   informational security architecture for delegated digital operations
   in which authority is bound at collection time in one protected
   enforcement domain, the actual execution-facing operation is
   reconstructed in a second, and a protected Finality Sink decides
   whether that exact effect may be released.  It covers exclusive
   signing, non-bearer sink-bound execution handles, final native byte
   reconstruction, delegated-code and account-abstraction cases such as
   EIP-7702, atomic budget consumption, crash recovery with explicit
   unknown outcomes, effect-path coverage, and financial profiles for
   payments, cards, tokenized assets, stablecoins, offline money and
   cross-chain transfers.  Enforcement claims are limited to effect
   paths actually under control.
- **draft-ietf-spice-oidc-cwt-08** (new-draft, score 5, adjacent_watchlist) [spice]: [OpenID Connect Standard Claims Registration for CBOR Web Tokens](https://datatracker.ietf.org/doc/draft-ietf-spice-oidc-cwt/) — This document registers OpenID Connect standard claims already used
   in JSON Web Tokens for use in CBOR Web Tokens.
- **draft-janbjer-dewp-03** (new-draft, score 5, adjacent_watchlist) [none]: [Deterministic Evidence & Witness Protocol (DEWP) Specification](https://datatracker.ietf.org/doc/draft-janbjer-dewp/) — This document specifies the Deterministic Evidence and Witness
   Protocol (DEWP), a format for tamper-evident audit commitments and
   offline evidence verification.  It defines canonical event preimages,
   domain-separated hashing, two-tier Merkle inclusion proofs, per-
   tenant sequence checks, checkpoint continuity, and independently
   verifiable anchor evidence.  Verifiers report content, commitment,
   embedded-signature, and anchor verification separately.  Completeness
   checks cover committed events within the evaluated range; they cannot
   prove that an event was never withheld before commitment or that a
   committed description accurately records a real-world action.
   Version 1.1 adds execution evidence: a record that an approved action
   was dispatched, statements signed by independent evidence sources
   about whether it took effect, and a status a verifier derives under
   its own trust; that status reports what a trusted source observed,
   not what physically happened.  Version 1.2 adds a hybrid ES256+ML-
   DSA-65 event signature and ML-DSA-65 anchor signatures, and lets a
   verifier's anchor policy require specific anchor algorithms.  The
   specification also defines a streaming format that the reference
   implementations do not yet implement.
- **draft-martinez-guardaid-00** (new-draft, score 5, core_identity) [none]: [GUARDAID: Agent Identity and Mandate Verification, Core Specification](https://datatracker.ietf.org/doc/draft-martinez-guardaid/) — This document is the technical specification of the GUARDAID core.
   It defines the exact bytes that each actor produces and reads, so
   that two independent implementations read the same package in the
   same way.  It defines a common way to bind a principal, an agent and
   a mandate addressed to a relying party, with explicitly declared
   actions.  The receiving service verifies the package locally, using
   its declared reading context, without a per-reading call to a central
   GUARDAID service.
- **draft-miao-wimse-http-signature-test-vectors-02** (new-draft, score 5, core_identity) [none]: [Test Vectors for the WIMSE HTTP Message Signatures Protocol](https://datatracker.ietf.org/doc/draft-miao-wimse-http-signature-test-vectors/) — This document provides a set of test vectors for the WIMSE Workload-
   to-Workload Authentication protocol based on HTTP Message Signatures,
   as specified in draft-ietf-wimse-http-signature.  The collection
   comprises six positive test cases, twenty-three negative test cases
   each mapped to a specific normative requirement of that
   specification, and four documented observations.  All key material
   is test-only and fully published in this document, so that every
   vector can be recomputed independently.  This document defines no new
   protocol behavior.
- **draft-qiu-ntpv5-root-time-source-alignment-01** (new-draft, score 5, trust_infrastructure) [none]: [Root Time Source Alignment Signature and Transport Protocol for NTPv5](https://datatracker.ietf.org/doc/draft-qiu-ntpv5-root-time-source-alignment/) — This document defines an NTPv5 extension that turns a time value's
   provenance from a _claim_ into _evidence_. A pre-trusted Root Time
   Source attests that a given time service instance's clock has been
   checked for alignment against the Root Time Source's time reference;
   that instance then signs the time value itself.  A client holding
   only the root public key verifies both signatures offline, so it can
   tell a time value that carries verifiable provenance apart from one
   that merely claims it.

   The extension deliberately does one thing and no more: it proves
   _where a signed time value came from_. It does not adjust clocks, it
   does not rate sources, and it has no revocation -- a signed proof is
   unilateral, it exists once signed.  It is opt-in, uses two extension
   fields (RTSAS-Request and RTSAS-Response), and touches nothing in the
   core protocol.
- **draft-rehfeld-apix-services-05** (new-draft, score 5, adjacent_watchlist) [none]: [APIX Services Profile: Discovery Infrastructure for Web API and Bot Services](https://datatracker.ietf.org/doc/draft-rehfeld-apix-services/) — This document defines the APIX Services Profile: an extension to the
   APIX Core Infrastructure specification that enables discovery and
   automated verification of web API and bot-consumable services.  It
   specifies the APM field set for API services, the APIX Spider
   verification protocol, liveness monitoring configuration, search and
   filter query semantics, payment-gating discovery and the scheme-
   agnostic gate-delegation verification contract, and the service
   record schemas (Level 1 summary and Level 2 full record) returned to
   consuming agents.  Autonomous agents that implement this profile can
   discover API services globally from a single entry point, evaluate
   their trust posture without any out-of-band knowledge, and select
   services that satisfy their own Trust Policy.
- **draft-sato-soos-cap-rrs-op-00** (new-draft, score 5, agent_identity) [none]: [Constitutional AI Protocol -- Operational Plan and Procedure Records (CAP-RRS-OP)](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs-op/) — Organizations run on operational content as well as on law:
   disaster management plans, standard operating procedures, incident
   playbooks and factory work rules.  AI agents operating inside those
   organizations must follow that content, and must follow it without
   acquiring powers or discharging duties that belong to people.

   The Constitutional AI Protocol -- Regulation Record Specification
   (CAP-RRS) compiles statutes into enforceable policy through a
   three-layer stack: law text to Regulation Record, Regulation Record
   to Cedar policy and monitor entries, and compiled artifact to
   enforcement.  This document defines CAP-RRS-OP, its companion for
   operational content.  CAP-RRS-OP defines a family of linked record
   elements under a Plan Record: activation postures, role
   assignments, procedures, standing constraints, inter-organization
   requests, act specifications, restatements of law, public guidance
   and references.  It specifies how those elements link to the
   Regulation Records whose powers and duties they rest on; how they
   compile to Governance Execution Controller (GEC) structures and to
   Cedar; how they are revised when upstream law or plans change or
   when execution shows that a procedure is not working; when an agent
   may discharge an operational duty; and a normative mapping to BPMN
   and DMN, so that organizations already modelling in those notations
   can add governance without remodelling.

   Operational records do not create legal authority.  Where an
   operational element exercises a power or carries a duty that exists
   in law, it links to the Regulation Record, and the law governs.
- **draft-scott-agsp-00** (new-draft, score 5, agent_identity) [none]: [Agentic Gateway & Session Protocol (AGSP) v1.0.0](https://datatracker.ietf.org/doc/draft-scott-agsp/) — This document specifies the Agentic Gateway & Session Protocol
   (AGSP), the Agentic Gateway Standard: a rail-agnostic HTTP/JSON
   protocol that uses machine payments as a provisioning gateway for
   stateful, browser-driven software workspaces.  AGSP enables
   externally deployed autonomous software agents to discover pricing,
   settle HTTP 402 payment challenges, complete two-phase email OTP
   registration to activate a workspace as sole administrator, execute
   within prepaid wall-clock session windows governed by a single-slot
   replenishment queue, and obtain short-lived session tokens for
   headless browser automation without Provider-side agent
   orchestration.
- **draft-correa-oauth-aat-flow-labels-03** (new-draft, score 4, adjacent_watchlist) [none]: [Flow Labels for Attenuating Agent Tokens](https://datatracker.ietf.org/doc/draft-correa-oauth-aat-flow-labels/) — An agent that reads content an attacker wrote (a mail, a web page, a
   tool's output) and then acts (sends, writes, pays) can be steered by
   that content.  Delegation tokens bound how much authority an agent
   holds; they say nothing about what the agent has read.  This document
   defines flow labels for Attenuating Agent Tokens: per-tool marks that
   say a tool brings untrusted content in (taints) or acts on the world
   (clean_only), and a narrower set of argument constraints that still
   apply once the chain is tainted (when_tainted).  It specifies how an
   enforcement point records taint along a delegation chain, how it
   decides a call from a tainted chain, how labels attenuate across
   delegation, and what the decision records.  Conformance vectors are
   provided.

   An additional profile carries taint with durable, cross-session
   memory: two further per-tool labels stamp a written item with the
   writer's taint and taint a chain that recalls a tainted or unattested
   item, so content written once by a tainted agent is not laundered
   through a later, clean chain.
- **draft-das-deterministic-execution-preservation-00** (new-draft, score 4, adjacent_watchlist) [none]: [Deterministic Execution in Heterogeneous Semiconductor Architectures: Physical Schedule Preservation and Deadline-Qualified Selective Computation](https://datatracker.ietf.org/doc/draft-das-deterministic-execution-preservation/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).  Current
   status should be checked only on official registers (WIPO PATENTSCOPE
   and national patent offices).

   Problem.  A deterministic execution schedule defines planned
   operations and timing, not whether the operations remain necessary,
   whether a retained operand is still valid, or whether a distributed
   change is physically safe.  Skipping or replacing work can invalidate
   a downstream operand, miss a mandatory deadline or create an unsafe
   mixed electrical-load state when different processors receive a
   decision at different times.  Existing compilers, static scheduling,
   predication, graph execution and deadline-aware reservation already
   solve important parts of this problem.

   Solution.  This informational document describes a vendor-independent
   next-generation semiconductor architecture in which immutable RUN,
   REUSE and SAFE fragments are qualified for a common time cut,
   including every permitted local activation and nonactivation state,
   current and load-step bounds, independent mandatory service, native
   operand contracts and outstanding physical effects.  A receiving
   endpoint latches an eligible fragment once and independently admits
   actual operations; late or incompatible evidence is withheld or
   directed to an independently qualified alternative.  Unaffected
   timing landmarks are preserved only where their complete dependency
   and physical service contracts remain established.  Additional
   disclosed examples cover fixed-slot arithmetic slices, branch-
   specific transfer deferral, radio service windows and fixed-slot
   decoder service.

   The Internet-facing question is whether independent accelerator, edge
   and network endpoints need interoperable descriptions of time cuts,
   resource envelopes, operand eligibility and physical closure.  This
   document proposes no wire format, registry or alteration of existing
   transport standards.

   Fundamental engineering requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  An
   optimization is not credited merely because an instruction is absent
   or the schedule remains fixed.  Incremental metadata, power, storage,
   verification, reserved service, fallback and leakage must be included
   against an optimized equal-contract baseline.  No fabricated-silicon
   performance is asserted.

   AI-Generated Industry Relevance Analysis.  This section is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers must independently cross-check
   all information against original authoritative sources for accuracy.
   Company and product references are solely for prospective technical
   evaluation (independent proposal; no affiliation, endorsement,
   collaboration, implementation, infringement, copying or technical
   equivalence implied).  This supplementary analysis does not
   establish, modify or extend the original inventive subject matter.

   Industrial relevance.  Prospective evaluation contexts include NVIDIA
   CUDA Graphs and NVIDIA Groq 3 LPX, Google Cloud TPU and XLA, AMD ROCm
   HIP graphs, and AWS Trainium and Neuron.  Their documented
   capabilities are comparison contexts, not evidence of implementation
   or a missing feature.

   Patent and disclosure basis.  The technical source comprises the
   applicant-supplied Indian filing of 202631147142 and Indian patent
   application 202631148147.  The exact filed version has not been
   independently confirmed.  This independent AI-assisted explanatory
   document is not a granted patent or an IETF-approved architecture.
- **draft-das-dynamic-memory-resource-reclamation-00** (new-draft, score 4, adjacent_watchlist) [none]: [Dynamic Semiconductor Memory Capacity and Physical Resource Reclamation: Dependency-Qualified State Regeneration, Selective Migration and Allocation Retirement](https://datatracker.ietf.org/doc/draft-das-dynamic-memory-resource-reclamation/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).

   Problem.  Returning a physical memory extent can require migration of
   every live byte even where a subset of live computational objects is
   exactly regenerable from independent retained inputs.  A live
   allocation cannot be removed merely because a release request has
   arrived, a logical object has become redundant, or a computation has
   reported completion.  Existing migration, rematerialization, memory
   pooling and lifetime analysis address portions of the problem.  The
   unresolved engineering question is whether exact local generation can
   replace expensive source reads and transfers at the actual capacity-
   return boundary, while preserving a complete destination image and
   physical access closure.

   Proposed solution.  This independent informational document describes
   a vendor-independent next-generation semiconductor architecture for
   dependency-qualified state regeneration, selective migration and
   allocation retirement.  A managed-object controller chooses exact
   regeneration or copy for live objects, and permits dropping only
   independently closed dead objects.  It reserves the entire
   replacement plan, qualifies native issue and destination visibility,
   commits the complete mapping, excludes old CPU and device access, and
   separately reconciles the actual capacity-return outcome.  The
   resource-sliced closure mechanism of the related December 7
   disclosure distinguishes occupancy release from cumulative
   expenditure and parent computational finality.  The Internet-facing
   question concerns interoperable evidence and lifecycle semantics
   among remote memory, compute and infrastructure managers; no new CXL
   opcode or IETF wire format is specified.

   Engineering requirement.  Does the proposed semiconductor improvement
   save more computational resources, energy, memory traffic and
   execution time than its own implementation consumes?  The disclosed
   illustrative case reduces expansion-link payload by 60 percent,
   scoped aggregate traffic by 39.88 percent, and modeled scoped energy
   by 49.32 percent, while adding local arithmetic and control storage.
   These conditional values are not fabricated-silicon measurements and
   do not establish an advantage over equivalent optimized
   rematerialization-aware management.

   AI-Generated Industry Relevance Analysis: This section is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers must independently cross-check
   all information against original authoritative sources for accuracy.
   Company and product references are solely for prospective technical
   evaluation (independent proposal; no affiliation, endorsement,
   collaboration, implementation, infringement, copying or technical
   equivalence implied).  This supplementary analysis does not
   establish, modify or extend the inventive subject matter of the
   original patent filings.  Prospective contexts include Intel Xeon
   CXL-capable platforms, AMD EPYC memory expansion, Samsung CMM-D and
   Micron CZ120.  Product-level dynamic-capacity support is not
   presumed.

   Basis.  The technical foundation is drawn from Indian patent
   applications 202631147142 and 202631148147, principally X04 and
   MISC-14 respectively.  Filing dates are not verified public
   disclosure dates.  This is an independent AI-assisted explanatory
   proposal, not a granted patent or an IETF-endorsed specification.
- **draft-das-edge-mobile-computational-continuation-00** (new-draft, score 4, adjacent_watchlist) [none]: [Heterogeneous Edge and Mobile Semiconductor Architectures: Selective Context Restoration, Dependency-Qualified Hardware Wake and Local-to-Remote Computational Continuation](https://datatracker.ietf.org/doc/draft-das-edge-mobile-computational-continuation/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).

   Problem.  A mobile or edge processor may wake an entire processing
   island, reload architectural context, retrieve complete sensor
   records, repeat remote rendering, or retransmit response data
   although only a narrower computation is required.  A cheap-looking
   remote execution plan may violate freshness, exact state
   compatibility, physical service or the local deadline.  Existing
   power management, lazy restore, adaptive sensing, occlusion culling
   and workload offload already address portions of these problems.

   Proposed solution.  This independent informational document presents
   a vendor-independent next-generation semiconductor architecture
   proposal for event-selected live-in restoration, time-qualified
   sensor decision margins, pose-qualified remote tile suppression,
   evidence-qualified optional hardware wake, mobility-safe outcome
   custody and joint local-to-remote residual service selection.  The
   disclosed profiles bind mathematical eligibility to actual physical
   operations, preserve mandatory service and independently govern
   acceptance, visibility, closure and consequential authority.  They
   are alternative or technically compatible disclosed arrangements, not
   a single mandatory implementation.

   Fundamental engineering requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  All
   additional capture, retention, leakage, qualification, traffic,
   failed attempts, fallback and closure costs must be charged against
   an optimized matched baseline.  No fabricated-silicon measurement is
   represented.  No new wire format or IANA allocation is proposed.

   AI-Generated Industry Relevance Analysis.  This section is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers MUST independently cross-check
   all information against original authoritative sources for accuracy.
   References to companies, products and technologies are solely for
   prospective technical evaluation and do not imply affiliation,
   endorsement, collaboration, implementation, infringement, copying or
   technical equivalence.  This supplementary analysis does not
   establish, modify or extend original inventive subject matter.
   Prospective industrial contexts include Qualcomm Hexagon NPU,
   MediaTek Dimensity, Arm Cortex-M and Ethos-U85, NXP i.MX 95 and eIQ
   Neutron NPU, and NVIDIA Jetson Orin (independent proposal; no
   affiliation or endorsement implied).

   Patent and disclosure basis.  Derived from Indian provisional
   applications 202631147142 and 202631148147; patent-pending concept,
   India.  Filing dates are not assertions of public disclosure dates,
   grant, priority entitlement or IETF endorsement.
- **draft-das-electrical-optical-continuation-00** (new-draft, score 4, adjacent_watchlist) [none]: [Electrical and Optical Semiconductor Communication Architectures: Flight-Closed Route Continuation, Retained Outer-Code Folds and Exact DSP Coefficient Reuse](https://datatracker.ietf.org/doc/draft-das-electrical-optical-continuation/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).

   Problem.  An electrical lane failure or optical route transition may
   force a distributed semiconductor system to repeat valid mathematical
   work, reread known payloads, reload equalizer coefficients or restore
   an entire tensor computation.  Reliable transport, link retraining,
   erasure coding, optical switching and coefficient caching already
   address parts of this problem.  A new physical route nevertheless
   does not establish current logical symbol coverage, exact numerical
   state, or authority to resume a consuming operation.

   Proposed solution.  This independent informational document describes
   a vendor-independent next-generation semiconductor architecture for
   retaining independently qualified computational state across
   electrical and optical communication changes.  It distinguishes
   logical objects from physical attempts, couples exact wavefront and
   branch coverage to a flight-closed switch transition, maintains
   qualified outer-code folds at destination acceptance, and
   conditionally replaces fresh coherent receiver coefficient generation
   with an exact retained coefficient view after fresh channel
   acquisition.  These are separately disclosed arrangements, not a
   requirement to implement all of them together.

   Engineering requirement.  Does the proposed semiconductor improvement
   save more computational resources, energy, memory traffic and
   execution time than its own implementation consumes?  The analysis
   includes wire encoding, retries, optical flight and training,
   storage, fold construction, comparator work, solver activity,
   metadata, closure, and fallback.  The examples are conditional;
   neither shorter optical outage nor lower system power is inferred
   merely from fewer digital operations.  Finite software checks are not
   silicon or optical field measurements.  The Internet-facing
   discussion concerns interoperable evidence of logical delivery, route
   generation, current state and effect disposition; no new wire format
   or IANA allocation is proposed.

   AI-Generated Industry Relevance Analysis: This section is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers MUST independently cross-check
   all such information against original authoritative sources for
   accuracy.  Company and product references are for prospective
   technical evaluation only (independent proposal; no affiliation,
   endorsement, collaboration, implementation, infringement, copying or
   technical equivalence implied).  This supplementary analysis does not
   establish, modify or extend the original inventive subject matter.
   Prospective contexts include Nokia coherent DSPs, Marvell Orion,
   Canopus and Deneb, Broadcom co-packaged optics, and NVIDIA Spectrum-X
   Photonics.

   Patent and disclosure basis.  Technical mechanisms originate from the
   Indian applications filed on 202631147142 and 202631148147,
   particularly F42, F49, F50, F51, F54, F56, X08, 02G and MISC-17.  The
   filing dates are not asserted to be publication dates or proof of
   priority.  No granted patent or IETF endorsement is asserted.
- **draft-das-integrated-semiconductor-architecture-00** (new-draft, score 4, adjacent_watchlist) [none]: [Integrated Semiconductor Reference Architectures: Protected Computational Continuation, Cross-Embodiment Implementation and Engineering Verification](https://datatracker.ietf.org/doc/draft-das-integrated-semiconductor-architecture/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).  Current
   status should be checked only on official registers (WIPO PATENTSCOPE
   and national patent offices).

   Problem.  In heterogeneous semiconductor and distributed AI systems,
   individually feasible computational repair, resource allocation,
   numerical continuation and resource retirement can be mutually
   incompatible when composed.  A valid dependency cut does not prove
   native placement, a spare engine does not prove route service, an
   available result does not prove destination numerical compatibility,
   and local buffer release does not establish predecessor finality or
   external effect authority.

   Solution.  This informational document describes an integrated,
   vendor-independent next-generation semiconductor reference
   architecture based on previously disclosed cooperating mechanisms.
   The December 7 X01-X04 profile couples the logical repair cone,
   physical placement, joint compute/fabric reservation, destination-
   frame numerical replacement, and resource-sliced closure within an
   independently governed computation.  Selected December 9 cross-
   embodiments illustrate additional, separately bounded profiles for
   power/fabric handback, drain capture, completion encoding,
   confidential relocation, stationary layout, page placement and
   independent consequential consumption.  The document teaches
   interface contracts, rejection conditions, source traceability,
   executable verification and comparative evaluation.  It does not
   prescribe a new wire protocol or assume that all profiles can be
   combined.

   Does the proposed semiconductor improvement save more computational
   resources, energy, memory traffic and execution time than its own
   implementation consumes?  Each comparison charges all incremental
   costs, including unsuccessful qualification, retention, metadata,
   closure and fallback.  The original X01-X04 serialized Python listing
   is reproduced and rerun; it is not RTL or silicon verification.

   Prospective industry contexts include NVIDIA NCCL, AMD ROCm/RCCL,
   Google Cloud TPU Multislice and UCIe (independent proposal; no
   affiliation or endorsement implied).  AI-Generated Industry Relevance
   Analysis: This section is AI-generated and may contain factual
   errors, inaccuracies, omissions or incorrect interpretations.
   Readers MUST independently cross-check all company-specific
   information against original authoritative sources for accuracy.
   References to companies, products and technologies are solely for
   prospective technical evaluation and do not imply affiliation,
   endorsement, collaboration, implementation, infringement, copying or
   technical equivalence.  This supplementary analysis does not
   establish, modify or extend the original inventive subject matter.

   Technical basis: Indian Patent Applications 202631147142 and
   202631148147.  They are pending applications only.  Filing dates are
   not public-disclosure dates.  The application status is not
   independently verified; no grant, legal novelty determination, or
   IETF endorsement is asserted.
- **draft-das-low-overhead-semiconductor-control-00** (new-draft, score 4, adjacent_watchlist) [none]: [Low-Overhead Semiconductor Control Architectures: Bounded Dependency Qualification, Critical-Path Preservation and Dense-Workload Efficiency](https://datatracker.ietf.org/doc/draft-das-low-overhead-semiconductor-control/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).  Current
   status should be checked only on official registers (WIPO PATENTSCOPE
   and national patent offices).

   Problem.  An optimization controller that decides whether a
   semiconductor operation is unnecessary can consume more resources
   than the operation it suppresses.  Metadata, failed probes, retained
   state, additional memory ports, arbitration, timing closure and
   leakage remain costs even when optional work is not profitable.
   Dense or highly changing workloads can expose these costs while
   providing no avoidable work.

   Solution.  This informational document describes a vendor-independent
   next-generation semiconductor architecture approach that uses bounded
   preparation, existing authoritative controller state where
   equivalent, bank-local event updates, coarse physical groups and
   independently qualified ordinary paths.  It distinguishes economic
   selection from mandatory native acceptance, physical closure and
   independent consequential authority.  It examines the disclosed
   conditions for disabling optional optimization by workload class,
   amortizing preparation, and preserving the native critical path.  A
   common reporting interpretation for distributed AI infrastructures is
   invited for discussion, not a new wire protocol.

   Fundamental engineering question: Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  This
   document gives exact analytical break-even conditions including
   failed checks, zero-reuse operation, and separate energy, traffic,
   latency and area criteria.  Numerical examples are conditional; the
   reference code checks finite arithmetic only, not fabricated silicon.

   For prospective evaluation, relevant existing technologies include
   NVIDIA CUDA Graphs, AMD ROCm/HIP Graphs, Google-associated OpenXLA/
   XLA, and AWS Trainium and Neuron Explorer (independent proposal; no
   affiliation or endorsement implied).  AI-Generated Industry Relevance
   Analysis: This section is AI-generated and may contain factual
   errors, inaccuracies, omissions or incorrect interpretations.
   Readers MUST independently cross-check company-specific information
   against original authoritative sources for accuracy.  Company and
   product references are solely for prospective technical evaluation;
   no affiliation, endorsement, collaboration, implementation,
   infringement, copying or technical equivalence is implied.  This
   supplementary analysis does not establish, modify or extend original
   inventive subject matter.

   Technical basis: Indian Patent Applications 202631147142 and
   202631148147.  They are pending applications only.  Filing dates are
   not public disclosure dates or evidence of granted claims.  No legal
   conclusion about priority or novelty is made.
- **draft-das-semiconductor-resource-economics-00** (new-draft, score 4, adjacent_watchlist) [none]: [Semiconductor Computational Resource Economics: Quantitative Energy, Memory Traffic, Silicon Area, Execution Latency and Implementation Break-Even Analysis](https://datatracker.ietf.org/doc/draft-das-semiconductor-resource-economics/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).  Current
   status should be checked only on official registers (WIPO PATENTSCOPE
   and national patent offices).

   Problem.  Reducing a logical operation count or an accelerator
   transfer does not establish a net physical benefit.  A next-
   generation AI accelerator may trade additional local arithmetic,
   retained state, control work and verification for fewer expensive
   memory or network operations.  That trade must be evaluated against
   an optimized conventional implementation with identical required
   results, timing, security and recovery obligations.  A favorable
   scoped energy result may coexist with increased traffic, added die
   area or slower end-to-end execution.

   Solution.  This informational document describes a quantitative
   evaluation framework for the disclosed vendor-independent next-
   generation semiconductor architectures.  It compares exact physical
   operation counts, energy ledgers, memory and interconnect traffic,
   resource occupation, area sensitivity and bounded service time using
   eight engineering examples from the December 9 technical
   specification and comparative principles from the December 7
   specification.  It distinguishes optimization eligibility from native
   authority, and models unsuccessful checks, capture, retention,
   fallback and independent closure.  The document asks whether
   distributed computing systems need comparable reporting semantics for
   workload-specific net benefit after destination selection; it does
   not specify a new wire format or mandatory circuit.

   Fundamental engineering requirement: Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  The answer
   is conditional on the measured boundary, workload and baseline.  All
   numerical examples are analytical or finite software checks unless
   expressly stated otherwise.  No manufactured semiconductor or end-to-
   end facility performance is demonstrated.

   For prospective industrial evaluation, relevant technologies include
   NVIDIA Nsight Compute and Nsight Systems, AMD ROCm Compute Profiler
   and Instinct, Google Cloud TPU and XProf, AWS Trainium and Neuron
   Explorer, and Arm Streamline (independent proposal; no affiliation or
   endorsement implied).  AI-Generated Industry Relevance Analysis: This
   section is AI-generated and may contain factual errors, inaccuracies,
   omissions or incorrect interpretations.  Readers MUST independently
   cross-check company-specific information against original
   authoritative sources for accuracy.  Company and product references
   are solely for prospective technical evaluation; no affiliation,
   endorsement, collaboration, implementation, infringement, copying or
   technical equivalence is implied.  This supplementary analysis does
   not establish, modify or extend original inventive subject matter.

   Technical basis: supplied Indian Patent Application 202631147142, and
   Indian patent application 202631148147.  The filings are described as
   pending; filing dates are not asserted as public disclosure dates.
   This is a post-filing explanatory and arithmetic evaluation, not an
   amendment or a legal finding of priority, novelty or granted scope.
- **draft-malakar-pamp-locator-00** (new-draft, score 4, trust_infrastructure) [none]: [PAMP Locator and Contact Token](https://datatracker.ietf.org/doc/draft-malakar-pamp-locator/) — This document defines the locator and the contact token of the
   Private Asynchronous Messaging Protocol (PAMP).  The locator is the
   signed record that maps an account to its current devices, its two
   homes and its intro key.  The contact token is the rotatable pointer
   that a person hands to another person.  It also defines the key
   transparency log that lets a client detect that a locator was
   equivocated, and the DNS discovery records that let a client find a
   home from a domain.  It carries the properties ID-1, ID-2, ID-3 and
   META-4.
- **draft-tomas-openroaming-09** (new-draft, score 4, core_identity) [none]: [WBA OpenRoaming Wireless Federation](https://datatracker.ietf.org/doc/draft-tomas-openroaming/) — This document describes the Wireless Broadband Alliance's OpenRoaming
   system.  The OpenRoaming architecture enables a seamless onboarding
   experience for devices connecting to access networks that are part of
   the federation of access networks and identity providers.  The
   primary objective of this document is to describe the protocols that
   form the foundation for this architecture, enabling providers to
   correctly configure their equipment to support interoperable
   OpenRoaming signalling exchanges.  In addition, the topic of
   OpenRoaming has been raised in different IETF working groups, and
   therefore a secondary objective is to assist those discussions by
   describing the federation organization and framework.

## Adjacent / watchlist

- **draft-aai-agent-accessibility-00** (new-draft, score 3, agent_identity) [none]: [Accessibility Considerations for Agentic Interaction Protocols](https://datatracker.ietf.org/doc/draft-aai-agent-accessibility/) — Autonomous agents exchange structured messages with user agents while performing multi-step tasks on a user's behalf.  When the user relies on a screen reader, speech input, keyboard-only operation, gaze input or screen magnification, three message-level properties determine whether the interaction remains usable: an explicit status announcement for long silent execution phases, a confirmation token before destructive actions, and a negotiated equivalent fallback when the visual channel is unavailable.  This document describes these three properties as accessibility considerations for agentic interaction protocols and maps them to the corresponding W3C WCAG 2.2 success criteria.  It does not define a benchmark, a scoring rubric, or a conformance certification; those are described in a separate technical report.
- **draft-artamokhov-dawn-marketplace-discovery-04** (new-draft, score 3, adjacent_watchlist) [none]: [A Discovery Document and Signed Catalogue for Capability Marketplaces](https://datatracker.ietf.org/doc/draft-artamokhov-dawn-marketplace-discovery/) — This document defines a JSON discovery document, served at a well-
   known URI, that tells a client where a capability index publishes its
   catalogue and which protocol versions the index serves, and
   identifies the key that signs the catalogue.  It also states the
   requirements for that signed catalogue and defines one signature
   profile; these are work adjacent to the DAWN charter.  Discovery
   between indexes, catalogue exchange, trust, and search or selection
   among catalogued capabilities are out of scope.
- **draft-av-bubble-pqc-00** (new-draft, score 3, trust_infrastructure) [none]: [Bubble PQC: Object Lifecycle and Composition Rules over Post-Quantum Primitives](https://datatracker.ietf.org/doc/draft-av-bubble-pqc/) — This document specifies Bubble PQC, a composition framework that
   arranges standardized post-quantum primitives into an object
   lifecycle for payment envelopes: era-bounded keys, hybrid key
   establishment, provenance-bound composition, threshold composite
   authority, quorum-gated destruction, and hybrid-signed revocation
   lists.  The framework introduces no new hardness assumption.  Its
   contribution is a rule set: which operations an object lifecycle must
   permit, which it must refuse, and what evidence each permitted
   operation must leave behind.  This document names the enforcement
   point and the check that fails for each rule, so that an implementer
   can reproduce the behaviour from the rules alone.
- **draft-borror-nntp3-05** (new-draft, score 3, core_identity) [none]: [Network News Transfer Protocol 3.0 (NNTP 3.0)](https://datatracker.ietf.org/doc/draft-borror-nntp3/) — This document describes a client-server protocol for threaded
   discussions on an independently operated server.  An operator can
   admit people to the server without a public directory or an external
   identity provider.  Every account can read and post in every group on
   that server.  A server is private or public.  On a public server
   anyone who can reach it can read without an account.  Readers can
   switch applications, synchronize several devices, and read downloaded
   articles offline.  The protocol uses line commands over TCP with TLS
   and JSON objects.  Optional extensions support file attachments,
   personal profiles, group charters with owners, pinned threads and
   waiting for changes.  The experiment tests whether independently
   developed clients and servers agree on access revocation, safe
   retries, and private reading state.  The project name, NNTP 3.0,
   reflects the influence of the Network News Transfer Protocol.
- **draft-cmcc-tcp-sro-04** (new-draft, score 3, core_identity) [none]: [The Session Identifier Option (SIO)](https://datatracker.ietf.org/doc/draft-cmcc-tcp-sro/) — This document defines the Session Identifier Option (SIO), a TCP and
   UDP option that carries an endpoint identifier in the transport
   header.  The identifier helps stateful forwarding functions, such as
   load balancers, source NAT nodes, and private-link network elements,
   reduce or eliminate per-flow state.  The identifier is opaque and
   deployment-defined; other uses are possible.  It adds only a few
   octets to the packets that carry it, and endpoints that do not
   support it behave as if it were absent.
- **draft-das-authority-cut-sealed-frontier-00** (new-draft, score 3, agent_identity) [none]: [Unified Authority Revocation, Sealed Native Execution Frontiers and Independent Effect Reconciliation for AI Agents in Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-authority-cut-sealed-frontier/) — Revoking delegated authority does not establish that previously
   accepted native work has terminated, that a physical allocation is
   safe to reuse, or that an external operation has reached a terminal
   business outcome.  This Informational Internet-Draft describes a
   combined execution-control profile that associates protected
   authority, native acceptance ordinals, allocation incarnations and
   durable remote-effect identities.  A current authority cut closes
   further local acceptance and seals the actual issue frontier.
   Independently qualified terminal accounting, physical closure and
   sanitization permit return of an allocation only when a retained
   outcome record is sufficient for non-effecting reconciliation.  A
   remote-effect reservation survives local resource retirement until
   independently authenticated terminal evidence resolves it.  Neither
   buffer reuse nor a local stop acknowledgment creates permission to
   replay the operation.

   The source is X01, master page 534, and candidate claim 019 at page
   542 with dependent claims 080-082 at page 548 of the 550-page
   cybersecurity specification.  The combination uses the existing
   CY01-CY03 interfaces.  This profile targets consequential civilian
   payment services, prospective IMT-2030 network management and energy-
   grid supervisory workflows; it is not intended for ordinary low-risk
   latency-sensitive conversation or the fast path of established safety
   controls.  Existing policy engines, transactional ledgers, device
   fences and completion tracking are the primary baseline.  No new
   encoding, cryptographic primitive, silicon design or distributed
   atomic commit protocol is proposed.  The combined design is not
   production validated, and patent priority is not established by this
   document.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:

   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-capability-graph-containment-00** (new-draft, score 3, agent_identity) [none]: [Protected Capability-Graph Reachability Analysis and Minimum-Cost Containment for AI Agents in Critical Infrastructure: Verified Restrictions, Service Continuity and Configuration Generations](https://datatracker.ietf.org/doc/draft-das-capability-graph-containment/) — A set of separately authorized capabilities can compose into an
   unmediated path from an untrusted trigger and a protected source to
   an external consequence.  This Informational Internet-Draft
   investigates a protected, versioned capability graph, conservative
   interface-effect classification, cost-constrained selection of
   restrictions, independent validation of remaining paths, and
   activation of a configuration only against independently established
   enforcement evidence.  Required service paths remain hard
   constraints, not optional optimization rewards.

   The application domain is high-consequence civilian infrastructure,
   including payment and settlement systems, prospective 6G/IMT-2030
   service management, energy-grid supervisory services and industrial
   operational technology.  The heavyweight profile is not intended for
   ordinary low-risk text chat.  Withholding an unqualified AI workflow
   must not terminate an independently authorized deterministic safety
   or continuity function.

   The primary source is M05 of the Cybersecurity Consolidated Technical
   Specification, master page 527, with candidate claims 023, 104 and
   107.  The finite-state graph schema, configuration messages, solver
   certification and test methodology below are research elaborations,
   not established filing coverage.  Related technical lineage includes
   PCT/IB2026/055615.  Minimum-cost graph hardening, network
   reachability and policy analysis are established techniques.  No
   novelty, production superiority, vendor support or sector
   certification is asserted.

   The proposed profile is justified only if an integrated existing
   architecture leaves a demonstrable interoperability or enforcement-
   evidence gap.  Existing policy engines, sandboxing, network isolation
   and configuration validation should be reused when equivalent.  The
   executed finite Python fixture checks a synthetic graph; distributed
   runtime, physical safety and hardware performance remain unverified.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-distributed-effect-settlement-00** (new-draft, score 3, core_identity) [none]: [Distributed Computational Continuation, Custody and Independent Effect Settlement](https://datatracker.ietf.org/doc/draft-das-distributed-effect-settlement/) — Problem: when accelerators, memory, storage, radio and optical
   endpoints hand partial computation to one another, source completion,
   transport delivery, receiver visibility, durable custody, accepted
   mathematical coverage and the settlement of real effects are
   different events, yet they are routinely conflated, so retries
   duplicate effects, sources are released before receivers hold
   custody, and results are published or acted upon without separate
   authority.

   Proposal: this document specifies experimental records for
   transferring qualified continuation state, establishing receiver
   custody, repairing receiver-specific missing coverage, querying
   uncertain effects by stable effect identity, converting deadlines
   across clock domains, retiring memory and sandbox regions only after
   reachability closure, and separating result assessment, single-winner
   publication and external effect release (consequence-bound finality).

   Status: Informational individual contribution.  Patent applications
   pending (Indian provisional applications 202631147142 and
   202631148147); first public disclosure https://zenodo.org/
   records/25034137 and https://zenodo.org/records/25035092.  No grant
   is asserted.
- **draft-das-governed-ai-evaluator-authority-00** (new-draft, score 3, agent_identity) [none]: [The Evaluator Is Not the Authority: Appointment, Decision Validity and Native Admission for Autonomous AI Agents](https://datatracker.ietf.org/doc/draft-das-governed-ai-evaluator-authority/) — Problem: autonomous AI agents negotiate, select tools, revise plans
   and request external actions without human intervention, and a
   favorable evaluator result (guardrail, AI judge or policy engine) is
   easily misused as permission to act, reused after the plan or policy
   changed, or produced by reviewers that share one controlling party.

   This document describes an architecture for location-independent
   evaluators with authority-separated decision control.  Proposal,
   assessment, coordination, issuance and effectuation are separated: an
   evaluator is appointed for a bounded task, admits evidence under
   source-role and freshness rules and produces a typed non-effective
   determination; a separate issuer grants one exact continuation; and a
   resource-side Finality Sink reconstructs the actual pending act and
   admits or denies it.  Six independently governed lifetimes, typed
   outcomes (HOLD, DENY, DISPUTED, UNKNOWN, PARTIAL) and 27 embodiment
   profiles are covered.

   Status: patent-pending concept (Indian provisional application
   202631131650); public disclosures https://zenodo.org/records/23940766
   and https://zenodo.org/records/24552891.  No patent grant is
   asserted.
- **draft-das-inverse-operations-freeze-00** (new-draft, score 3, agent_identity) [none]: [Transaction-Bound Inverse Operations, Cumulative Refund Controls and Compromise-Responsive Freeze Protocols for Critical Payment Infrastructure](https://datatracker.ietf.org/doc/draft-das-inverse-operations-freeze/) — Autonomous AI agents may propose financial refunds or other
   compensating operations under a valid but narrowly scoped mandate.
   Correct handling requires independent binding to the original
   committed transaction, customer, payment instrument and currency,
   plus cumulative accounting for committed and unresolved inverse
   amounts.  This Informational Internet-Draft explores a resource-side
   acceptance contract that couples those checks to one-use authority
   and a current freeze epoch.  A local freeze blocks new affected
   writes at the declared acceptance boundary; it does not retroactively
   cancel a remote financial effect or suspend independently authorized
   essential services.

   The design is grounded in the cybersecurity specification, M09,
   master page 531 and candidate claims 100-101 on page 550, with
   related Mothership PCT/IB2026/055615 and earlier technical lineage.
   Additional interoperability semantics and finite test fixtures are
   proposed research, not verified claim coverage.  Existing referenced-
   refund services, transactional ledgers, policy engines and
   idempotency mechanisms may already provide equivalent protection.  No
   measured production improvement, new cryptography, semiconductor
   implementation, or standards adoption is claimed.  The profile is
   intended for consequential civilian payment infrastructure, including
   payment-related services of telecommunications and energy providers,
   not ordinary latency-sensitive text-only chatbots.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-dpp-data-provenance-00** (new-draft, score 3, trust_infrastructure) [none]: [Data Provenance Protocol](https://datatracker.ietf.org/doc/draft-dpp-data-provenance/) — The Data Provenance Protocol (DPP) lets a party show that a body of
   data comes from a named source, has not changed, and belongs to a
   given delivery.  A JSON manifest lists the data files with their
   hashes, carries one detached signature, and travels next to the data.
   Verification needs the manifest, the data, and the signer's public
   key.  It needs no server and no connection to the source.  The
   protocol is independent of any data domain, and independent of the
   signing backend.
- **draft-geng-idr-bgp-fb-err-00** (new-draft, score 3, adjacent_watchlist) [none]: [BGP Inbound State Feedback via Enhanced Route Refresh](https://datatracker.ietf.org/doc/draft-geng-idr-bgp-fb-err/) — Traditional BGP Route Refresh mechanisms operate under a "Pull"
   model, where a BGP speaker requests its peer to re-advertise routes
   due to local policy changes.  However, existing mechanisms lack a
   lightweight, out-of-band feedback loop for the receiving speaker to
   inform the transmitting peer about inbound state anomalies, such as
   security policy violations (e.g., ASPA/RPKI failures), hardware TCAM
   exhaustion, or unresolvable policy intents (e.g., SR Policy Color
   resolution failure).

   This document extends the BGP Enhanced Route Refresh (ERR) Message
   Subtype registry defined in RFC 7313 to introduce Inbound State
   Feedback Subtypes and associated Feedback Sub-TLVs.  These extensions
   enable a receiving BGP speaker to transmit fine-grained, closed-loop
   feedback to a peer without tearing down the BGP session.
- **draft-hashimoto-cfrg-deniable-sigs-00** (new-draft, score 3, core_identity) [none]: [Post-Quantum Two-User Ring Signatures for Deniable Authentication](https://datatracker.ietf.org/doc/draft-hashimoto-cfrg-deniable-sigs/) — This document specifies post-quantum two-user ring signature schemes
   for deniable authentication: FalconRS, built from Falcon, and MayoRS,
   built from MAYO.  A sender signs a message for a ring that contains
   the public keys of the sender and of the recipient.  The signature
   convinces the recipient that the sender signed the message.  On the
   other hand, the signature does not convince a third party because the
   recipient could have produced the signature, thereby realizing
   deniable authentication.
- **draft-housley-lamps-rfc3161-update-03** (new-draft, score 3, adjacent_watchlist) [lamps]: [Update to the Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP)](https://datatracker.ietf.org/doc/draft-housley-lamps-rfc3161-update/) — This document updates RFC 3161.  It adds a requirement to ensure that
   the id-ct-TSTInfo content type is used to align with the best
   practices for signed attributes with CMS signed-data.  In addition,
   cross-protocol attacks are prevented by requiring that the Time Stamp
   Authority (TSA) dedicate the signature key pair to the time-stamping
   service.  Finally, the use of id-kp-timeStamping in the TSA
   certificate is clarified.
- **draft-ietf-calext-jscontact3-00** (new-draft, score 3, adjacent_watchlist) [calext]: [JSContact Version 3.0: A JSON Representation of Contact Data](https://datatracker.ietf.org/doc/draft-ietf-calext-jscontact3/) — This specification defines a data model and JavaScript Object
   Notation (JSON) representation of contact card information that can
   be used for data storage and exchange in address book or directory
   applications.  It aims to be an alternative to the vCard data format
   and to be unambiguous, extendable, and simple to process.  In
   contrast to the JSON-based jCard format, it is not a direct mapping
   from the vCard data model and expands semantics where appropriate.
   Two additional specifications define new vCard elements and how to
   convert between JSContact and vCard.

   This document defines JSContact version "3.0" and obsoletes RFC 9553
   and RFC 9982.  Compared to RFC 9553, email addresses may now be
   internationalized, the street name of an address may be combined with
   the street number, the uid property is optional as in JSContact
   version "2.0" (RFC 9982), and the registry policy for reserved
   properties is aligned with JSCalendar.  All other changes apply
   errata and clarify existing definitions.
- **draft-ietf-core-comi-23** (new-draft, score 3, core_identity) [core]: [CoAP Management Interface (CORECONF)](https://datatracker.ietf.org/doc/draft-ietf-core-comi/) — This document describes a network management interface for
   constrained devices and networks, called CoAP Management Interface
   (CORECONF).  The Constrained Application Protocol (CoAP) is used to
   access a datastore and its data nodes specified in YANG, or SMIv2
   converted to YANG.  CORECONF uses the YANG to CBOR mapping and
   converts YANG identifier strings to numeric identifiers for payload
   size reduction.  CORECONF extends the set of YANG based protocols,
   NETCONF and RESTCONF, with the capability to manage constrained
   devices and networks.
- **draft-ietf-dkim-dkim2-spec-10** (new-draft, score 3, adjacent_watchlist) [dkim]: [DomainKeys Identified Mail Signatures v2 (DKIM2)](https://datatracker.ietf.org/doc/draft-ietf-dkim-dkim2-spec/) — DomainKeys Identified Mail v2 (DKIM2) permits the owner of a signing
   domain to document that they have handled an email message by
   associating their domain with the message.  This is achieved by
   providing a hash value that has been calculated on the current
   contents of the message and then applying a cryptographic signature
   that covers the hash values and other details about the transmission
   of the message.  Verification is performed by querying an entry
   within the signing domain's DNS space to retrieve an appropriate
   public key.  As a message is transferred from author to recipient,
   systems that alter the body or header fields will provide details of
   their changes and calculate new hash values.  Further signatures will
   be added to provide a "chain" that receivers can validate.  This
   permits verifiers to identify the nature of changes made by
   intermediaries and apply a reputation to the systems that made
   changes.  DKIM2 also allows recipients to detect when messages have
   been unexpectedly "replayed" and will ensure that Delivery Status
   Notifications are only sent to entities that were involved in the
   transmission of a message.
- **draft-ietf-dtn-bpsec-cose-22** (new-draft, score 3, verifiable_claims) [dtn]: [Bundle Protocol Security (BPSec) COSE Context](https://datatracker.ietf.org/doc/draft-ietf-dtn-bpsec-cose/) — This document defines a security context suitable for using CBOR
   Object Signing and Encryption (COSE) algorithms within Bundle
   Protocol Security (BPSec) integrity and confidentiality blocks.  A
   profile for COSE, organized by algorithm families, and for public key
   certificates are included for BPSec interoperation.

   This document updates RFC 9172 by providing Concise Data Definition
   Language (CDDL) rules for extensible security block content.
- **draft-ietf-dult-threat-model-06** (new-draft, score 3, adjacent_watchlist) [dult]: [DULT Threat Model](https://datatracker.ietf.org/doc/draft-ietf-dult-threat-model/) — Lightweight location-tracking tags are in wide use to allow users to
   locate items.  These tags function as a component of a crowdsourced
   network in which devices belonging to other network users (e.g.,
   phones) report which tags they see and their location, thus allowing
   the owner(s) of the tag to determine where their tag was most
   recently seen.  While there are many legitimate uses of these tags,
   they are also susceptible to misuse for the purpose of stalking and
   abuse.  A protocol that allows others to detect unwanted tracking
   must incorporate an understanding of the unwanted tracking landscape
   today.  This document provides a threat analysis for this purpose,
   including a taxonomy of unwanted tracking and potential attacks
   against Detection of Unwanted Location Tracking (DULT) protocols.
   The document defines what is in and out of scope for the unwanted
   tracking protocols, and provides design requirements, constraints,
   and considerations for implementation of protocols to detect unwanted
   tracking.
- **draft-ietf-green-capability-discovery-00** (new-draft, score 3, adjacent_watchlist) [green]: [A YANG Data Model for Power State Capability Discovery](https://datatracker.ietf.org/doc/draft-ietf-green-capability-discovery/) — This document defines a YANG data model that augments the system
   capabilities model of RFC 9196 to allow a network element to
   advertise, per hardware Component, the set of Power States that the
   Component supports, together with a static characterization of each
   such state: the expected and maximum Power the Component draws in it,
   and the time to enter and exit it, as well as the range of Power Cap
   limits the Component accepts.

   This capability model complements the operational Power and Energy
   data model defined in the GREEN Power and Energy YANG module, which
   reports the current Power State and the measured Power of a
   Component, but not which Power States are available, how much Power
   each draws, or how long transitions between them take.  It is
   anchored to the hardware inventory of RFC 8348, reuses the Power
   State identities of the GREEN Power and Energy model, and, because it
   is static, may be provided at implementation time as YANG instance
   data per RFC 9195 so that an Energy Management System can learn a
   platform's Power State capabilities before the equipment is deployed
   or even powered on.
- **draft-ietf-ivy-network-inventory-yang-22** (new-draft, score 3, adjacent_watchlist) [ivy]: [A Base YANG Data Model for Network Inventory](https://datatracker.ietf.org/doc/draft-ietf-ivy-network-inventory-yang/) — This document defines a base YANG data model for reporting network
   inventory.

   The model can be used directly, as is, to report physical hardware
   inventory (including basic running software attributes).  It also
   provides a generalized, application- and technology-agnostic
   foundation that can be augmented with technology- or application-
   specific inventory details.
- **draft-ietf-lamps-frodokem-certificates-01** (new-draft, score 3, adjacent_watchlist) [lamps]: [Internet X.509 Public Key Infrastructure - Algorithm Identifiers for FrodoKEM](https://datatracker.ietf.org/doc/draft-ietf-lamps-frodokem-certificates/) — FrodoKEM is an unstructured lattice-based Key Encapsulation Mechanism
   (KEM).  Compared to ML-KEM, FrodoKEM is considered as having more
   conservative design.  This document specifies the conventions for
   using FrodoKEM in X.509 Public Key Infrastructure.  The conventions
   for the subject public keys and private keys are also specified.
- **draft-ietf-masque-architecture-00** (new-draft, score 3, adjacent_watchlist) [masque]: [The MASQUE Architecture](https://datatracker.ietf.org/doc/draft-ietf-masque-architecture/) — MASQUE (Multiplexed Application Substrate over QUIC Encryption) is a
   set of protocols and extensions to HTTP that allow proxying all kinds
   of Internet traffic over HTTP.  This document describes the
   architectural principles behind MASQUE, and the properties that
   MASQUE can provide.
- **draft-ietf-sidrops-pqc-rpki-00** (new-draft, score 3, authorization) [sidrops]: [Post-Quantum Signature Experiments and Migration Considerations for the Resource Public Key Infrastructure (RPKI)](https://datatracker.ietf.org/doc/draft-ietf-sidrops-pqc-rpki/) — This document reports experiments with post-quantum signature
   algorithms and analyzes migration approaches for the Resource Public
   Key Infrastructure (RPKI).  The experiments compare classical, post-
   quantum, and composite signature candidates; generate and validate
   RPKI-profiled certificate, CRL, manifest, and ROA test objects;
   compare separately produced Current Suite and Next Suite validation
   outputs; and demonstrate an experimental Mixed Tree.  The evaluation
   also models an idealized parallel-publication footprint and estimates
   RRDP delta and snapshot response-body sizes from captured RPKI data.
   The results identify implementation, interoperability, repository-
   distribution, and operational questions that need to be resolved
   before a production algorithm profile or transition procedure can be
   specified.  This document is informational.  It does not update RFC
   7935 or RFC 6916, define a new RPKI algorithm profile, or authorize
   the use of the evaluated algorithms or Mixed Tree migration in the
   production RPKI.
- **draft-ietf-teas-nrp-yang-07** (new-draft, score 3, adjacent_watchlist) [teas]: [YANG Data Models for Network Resource Partitions (NRPs)](https://datatracker.ietf.org/doc/draft-ietf-teas-nrp-yang/) — RFC 9543 describes a framework for Network Slices in networks built
   from IETF technologies.  In this framework, the network resource
   partition (NRP) is introduced as a collection of network resources
   allocated from the underlay network to carry a specific set of
   Network Slice Service traffic and meet specific Service Level
   Objective (SLO) and Service Level Expectation (SLE) characteristics.

   This document defines two YANG data models for Network Resource
   Partitions (NRPs): a network-level model for policy configuration by
   a Network Slice Controller, and a device-level model for
   configuration of individual network elements.  These models enable
   automated provisioning of NRPs in IP/MPLS and Segment Routing (SR)
   networks, supporting scalable realization of RFC 9543 Network Slice
   Services.
- **draft-irtf-cfrg-bbs-blind-signatures-07** (new-draft, score 3, adjacent_watchlist) [cfrg]: [Blind BBS Signatures](https://datatracker.ietf.org/doc/draft-irtf-cfrg-bbs-blind-signatures/) — This document defines an extension to the BBS Signature scheme that
   supports blind digital signatures, i.e., signatures over messages not
   known to the Signer.
- **draft-irtf-cfrg-bbs-signatures-16** (new-draft, score 3, adjacent_watchlist) [cfrg]: [The BBS Signature Scheme](https://datatracker.ietf.org/doc/draft-irtf-cfrg-bbs-signatures/) — This document describes the BBS Signature scheme, a secure, multi-
   message digital signature protocol, supporting proving knowledge of a
   signature while selectively disclosing any subset of the signed
   messages.  Concretely, the scheme allows for signing multiple
   messages whilst producing a single, constant size, digital signature.
   Additionally, the possessor of a BBS signatures is able to create
   zero-knowledge, proofs of knowledge of a signature, while selectively
   disclosing subsets of the signed messages.  Being zero-knowledge, the
   BBS proofs do not reveal any information about the undisclosed
   messages or the signature itself, while at the same time,
   guaranteeing the authenticity and integrity of the disclosed
   messages.
- **draft-jgc-netmod-yang-path-02** (new-draft, score 3, core_identity) [none]: [YANG path format (ypath)](https://datatracker.ietf.org/doc/draft-jgc-netmod-yang-path/) — This document defines ypath (YANG path), a single-line, self-
   describing path format for referencing nodes in YANG schema trees,
   YANG instance data, and data filters.  A ypath identifies YANG nodes
   using module-qualified names and list key predicates.  The format is
   closely related to the YANG instance-identifier built-in type but
   additionally supports schema paths, filter wildcards, regular
   expression key matching, key value sets, and path enumeration.
- **draft-jones-cmail-evidence-crosswalk-02** (new-draft, score 3, authorization) [none]: [C-mail: Integrity-Preserving Transport and Intake of Signed Evidence Envelopes over Email](https://datatracker.ietf.org/doc/draft-jones-cmail-evidence-crosswalk/) — This document describes C-mail, an application profile for
   transporting an unchanged signed evidence envelope through ordinary
   email and preserving the information needed to identify, retrieve,
   and examine that envelope after delivery.

   C-mail defines transport selection, MIME handling, byte-preservation
   requirements, digest comparison, intake observations, correspondence
   indexing, and paper-to-digital lookup.  It treats the signed envelope
   as an opaque object during transport.  It does not alter, repair, re-
   sign, or claim to independently validate the cryptographic signature
   contained within that object.

   Transport integrity, envelope syntax, cryptographic signature
   verification, signer authorization, evidence-context matching, and
   recipient acceptance are distinct examination results.  A successful
   transport check MUST NOT be represented as proof that a signature is
   valid, that a signer was authorized, or that a recipient approved the
   evidence.
- **draft-jones-outerprise-public-pair-key-pqc-01** (new-draft, score 3, adjacent_watchlist) [none]: [Outerprise Public Pair Keys: QR Merkle Lineage and Migration to ML-DSA-87](https://datatracker.ietf.org/doc/draft-jones-outerprise-public-pair-key-pqc/) — This document proposes a Public Pair Key QR profile that carries
   Merkle inclusion data for a scoped evidence handoff.  It connects
   onboarding, a signature request, a returned decision, and a finished
   portfolio or correspondence register.  A recipient can verify the
   lineage offline with authenticated trust material.  During an Ed25519
   to ML-DSA-87 transition, the decision payload remains byte-identical
   and the signature envelopes remain separately identifiable.
- **draft-kuzyaev-medialane-04** (new-draft, score 3, core_identity) [none]: [Media Lane Protocol (MLP) Version 1](https://datatracker.ietf.org/doc/draft-kuzyaev-medialane/) — The Media Lane Protocol (MLP) is an application-layer transport for
   real-time interactive media over links that are slow, lossy, or both.
   MLP carries three kinds of traffic -- control, media, and feedback --
   and keeps them isolated.  A sender emits opaque, self-describing
   media updates, paces them under a capacity it measures, and tracks
   which updates each receiver has applied.  A receiver applies an
   update atomically or not at all and acknowledges the window of
   updates it holds.  MLP specifies a compact binary framing, a session
   handshake, parking and resumption, an input path with deadline and
   duplicate suppression, forward error correction, and a timeout
   framework derived from the measured round-trip time.  It does not
   define media encoding, session authentication, or a signaling
   protocol; it runs inside an authenticated, confidential carrier such
   as TLS, WebSocket, QUIC, or WebRTC data channels.  This document
   defines version 1 of MLP.
- **draft-malakar-pamp-devices-00** (new-draft, score 3, adjacent_watchlist) [none]: [PAMP Devices, Backup and Migration](https://datatracker.ietf.org/doc/draft-malakar-pamp-devices/) — This document defines device management, backup and migration in the
   Private Asynchronous Messaging Protocol (PAMP).  It covers the lease,
   the two revocation flavours, the sync blob under its rotating key,
   the recovery phrase as the root of trust, the backup container and
   the one-way migration from the Stillpost Protocol 1.x line with its
   signed succession statement, and local encrypted search.  It carries
   DEV-1, DEV-2, DEV-3, SYNC-1 and SEARCH-1.
- **draft-mih-zhang-agent-disclosure-bundle-04** (new-draft, score 3, verifiable_claims) [none]: [AAC Evidence Bundle](https://datatracker.ietf.org/doc/draft-mih-zhang-agent-disclosure-bundle/) — This document defines the AAC Evidence Bundle, a portable
   presentation and verification container for an Agent Action Capsule
   and the records that make its evidentiary claim intelligible.  A
   permalink carries a bundle in its URL fragment, an offline HTML
   report carries a bundle in its shell, and a hosted report serves a
   bundle at its URL.  The bundle does not alter any enclosed Capsule.
   It declares its citation closure and any missing cited records,
   carries verified disclosure preimages as a bundle-level overlay,
   separates three different completeness claims, can carry the
   producer's signed declaration of what it offers in each category of
   evidence, and permits independently specified extension blocks and
   countersignatures: signatures by a party other than the producer over
   the bundle digest, each accompanied by a statement of which claims
   that party recomputed and with what result.
- **draft-moore-cfrg-cirislock-00** (new-draft, score 3, core_identity) [none]: [CIRISLock: Secrecy and Origin Between Two Devices from Shares Sent over Several Roads, and a Traded Secret in Every Session](https://datatracker.ietf.org/doc/draft-moore-cfrg-cirislock/) — This document describes CIRISLock, a design in two parts for secrecy
   and proof of origin between two devices.  The first part, the lock,
   splits random bytes into shares, sends each share by a different
   road, and uses the joined bytes once as pad and as authentication
   keys.  It uses XOR, arithmetic modulo a prime and multiplication in a
   binary field, and no hash, key exchange or signature.  The second
   part, the link, is a 32-byte secret that two devices trade when they
   meet and carry in the key of every later session between them.  It
   rests on HMAC-SHA256 under four stated assumptions.  Each part is
   given as a list of operations, the exact bytes, the properties it is
   meant to have, the status of each property as proved, assumed or run,
   and the conditions no code can check.  Reference implementations and
   machine-checked models accompany the document.  The references are
   not hardened software.
- **draft-morrison-projection-receipt-00** (new-draft, score 3, verifiable_claims) [none]: [The Projection Receipt: Binding an Executed Copy of a Document to the Projection Its Parties Agreed](https://datatracker.ietf.org/doc/draft-morrison-projection-receipt/) — This document specifies the projection receipt, a CBOR object signed
   with COSE that binds an executed copy of a document to the exact
   projection a set of parties agreed in an accord.  An accord names the
   bytes it projects, such as a PDF.  The parties then execute that
   projection somewhere else, whether at a signing service or a counter
   or with ink and a scanner.  The receipt travels with the executed
   bytes and carries digests of what was checked, never a verdict.  With
   their own software and no service in the middle, anyone holding the
   receipt and the executed copy can check that the executed copy
   contains the projection and that the outside signer's proof holds,
   that each party affirmed it with their own Ed25519 key and how fresh
   the evidence for each of those is.  A relying party reads the outcome
   as a graded level, and every result that fed the level is reported
   beside it.
- **draft-peterson-stir-pq-agility-00** (new-draft, score 3, core_identity) [none]: [Post-Quantum Readiness and Cryptographic Agility for PASSporT](https://datatracker.ietf.org/doc/draft-peterson-stir-pq-agility/) — This document describes how the Secure Telephone Identity Revisited
   (STIR) framework can migrate to post-quantum signature algorithms.
   It specifies a composite signature algorithm for PASSporT, analyzes
   the resulting message size impact on SIP, and recommends an order of
   migration for the STIR certificate infrastructure, along with the
   capabilities implementations need to prevent downgrade during the
   transition.
- **draft-thain-ipv8-04** (new-draft, score 3, adjacent_watchlist) [none]: [Internet Protocol Version 8 (IPv8)](https://datatracker.ietf.org/doc/draft-thain-ipv8/) — This document specifies Internet Protocol Version 8 (IPv8), an
   extension of IPv4 [RFC791] that prepends a 32-bit Route Number (RN)
   to each IPv4 address to produce a 64-bit address space.  IPv4 is a
   proper subset of IPv8: an IPv8 address whose RN is zero is bit-
   identical to an IPv4 address, and an IPv4 packet is plain IPv4 to an
   IPv8 device, delivered through the main IPv4 table.

   IPv8 is incrementally deployable over existing IPv4 infrastructure.
   Forwarding silicon, BGP4 routing, and operator administrative
   boundaries continue to operate without modification.  IPv8-aware
   behaviour is implemented in software at the edges of forwarding paths
   and signalled through extension mechanisms (BGP large communities,
   IS-IS TLVs, OSPF opaque LSAs) that unupgraded transit elements flood
   transparently and ignore.

   This document defines the IPv8 address format, the textual
   representation conventions including the canonical hyphenated locator
   form, the relationship to IPv4, the architectural principles
   governing the suite, and the security and operational considerations
   applicable to all companion specifications.  Routing-protocol
   behaviour, encapsulation rules, trust mechanisms, and management
   interfaces are specified in companion documents listed in §1.
- **draft-thain-zoneserver-00** (new-draft, score 3, core_identity) [none]: [IPv8 Zone Server Architecture](https://datatracker.ietf.org/doc/draft-thain-zoneserver/) — This document specifies the Zone Server, the network-services
   appliance at which an Internet Protocol Version 8 (IPv8) [IPv8]
   network meets the rest of the world.  A Zone Server is commodity
   Linux hardware running the IPv8 kernel forwarding stack and a
   userspace platform.  It is deployed as an active-active pair at .254
   (even) and .253 (odd) on every segment it serves, and is the Provider
   Edge for the operator's Route Numbers.

   The Zone Server provides XLATE8, the per-flow translation engine
   through which traffic crosses between IPv4 and IPv8 and between route
   spaces; DHCP8 and DNS8 servers, including the DNS8 handle mechanism
   by which IPv4-only hosts reach other Route Numbers; OAuth8, which
   admits hosts into Route Numbers by signed identity rather than by
   port; ACL8 policy authority; encrypted WireGuard tunnels between
   sites, to clients and for management; and a single configuration
   surface over the routing, firewall, time, discovery and bridging
   daemons it orchestrates.  This document specifies each of these
   functions, the synchronisation of the pair, and the Zone Server's own
   security posture.
- **draft-thallapelly-oasnt-caid-02** (new-draft, score 3, core_identity) [none]: [OASNT-CAID: Canonical Action Identifier Derivation and the Named-Human Binding](https://datatracker.ietf.org/doc/draft-thallapelly-oasnt-caid/) — This document profiles OASNT tokens for consumption by executor-side
   processing models.  It fixes one normative derivation of a Canonical
   Action Identifier (CAID) from the OASNT action digest, so that every
   executor checks the same derivation rather than each integration
   defining its own, and it specifies the semantics of the token's
   named-human binding, including a subject-to-enrollment check whose
   absence this profile makes a refusal.
- **draft-westphal-lsr-isis-database-checksumming-04** (new-draft, score 3, adjacent_watchlist) [none]: [IS-IS Database Fingerprinting](https://datatracker.ietf.org/doc/draft-westphal-lsr-isis-database-checksumming/) — In large IS-IS networks it is useful to quickly verify whether the
   link-state databases on all routers have synchronized properly and to
   derive a rough metric of flooding diffusion behavior.  This document
   proposes a lightweight database fingerprinting mechanism for IS-IS
   along with YANG model extensions providing easy access to such
   information.  For fast verification against a peer, an optional TLV
   carrying the database fingerprint is defined for inclusion in IIH and
   CSNP PDUs.
- **draft-zhang-dnssec-wildcard-validation-03** (new-draft, score 3, core_identity) [none]: [Signer-Zone Containment for DNSSEC Wildcard Validation](https://datatracker.ietf.org/doc/draft-zhang-dnssec-wildcard-validation/) — A DNS Security Extensions (DNSSEC) signature can verify even when the
   reconstructed owner name lies outside the signing zone.  This
   document updates RFC 4035 to require validators to check that name
   against the Signer's Name in each RRSIG used for authentication.  It
   updates RFC 8198 to require that a resolver using a cached wildcard
   resource record set (RRset) for synthesis establish that the RRset
   data, wildcard owner name, and signing zone were authenticated
   together.  The updates do not change DNS wildcard matching or wire
   formats.
- **draft-adams-milter-protocol-04** (new-draft, score 2, ignored_after_review) [none]: [The Mail Filter (milter) Protocol](https://datatracker.ietf.org/doc/draft-adams-milter-protocol/) — This document specifies the "milter" protocol, a binary request/
   response protocol by which a Mail Transfer Agent (MTA) can allow
   inspection each step of an SMTP transaction, and possibly message or
   envelope modification, to one or more external filtering processes.
- **draft-altanai-aipref-realtime-protocol-bindings-02** (new-draft, score 2, ignored_after_review) [none]: [AI Preferences for Real-Time Protocol Bindings](https://datatracker.ietf.org/doc/draft-altanai-aipref-realtime-protocol-bindings/) — This document describes how to associate explicitly stated AI usage
   preferences with content in a real-time Session Initiation Protocol
   (SIP) session.  The initial use case is an endpoint conveying a
   preference for the media it sends in a particular Session Description
   Protocol (SDP) media description.  The binding reuses the AI
   Preferences (AIPREF) vocabulary and describes how preferences can be
   conveyed and updated without making preference acceptance part of
   call establishment.  It does not define new usage categories or
   enforce the preferences it conveys.
- **draft-das-atomic-state-graph-publication-00** (new-draft, score 2, ignored_after_review) [none]: [Atomic Publication of Recovered Computational State and Protected Dependency Graphs for AI Systems in Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-atomic-state-graph-publication/) — A computational state may be independently recovered while the
   dependency graph that controls its future native use still identifies
   an obsolete state or namespace.  Conversely, a replacement graph can
   become visible before the corresponding recovered logical view is
   ready.  This Informational Internet-Draft describes the X02
   composition of protected dependency qualification and independent
   computational-state recovery.  The affected admission boundary
   remains closed until complete replay equality, separately qualified
   lineage, physical access closure, current compromise state,
   integrity, consumer contract and recovery authority are established.
   An inactive joint record binds the old and fresh graph and view
   identities, physical backing incarnation, compromise cut and witness
   and manifest digests.  Publication uses one protected selector, or
   two ordered installations with admission withheld throughout.  Stable
   quarantined source identities are projected into the replacement
   graph namespace; bit positions are not identities.  An obsolete
   descriptor or a revoked view cannot become eligible by publication of
   the replacement.

   The source foundation is X02, master page 535, candidate claim 020 on
   page 543 and dependent claims 083-085 on page 548 of the 550-page
   cybersecurity specification.  The focus is coherent cross-record
   publication, not the independent invention of transactions, replay,
   taint propagation or memory deduplication.  The profile targets high-
   consequence civilian payment analysis, prospective IMT-2030
   management-plane workflows and energy-grid supervisory computation.
   Ordinary low-risk latency-sensitive conversation and independently
   validated real-time safety loops are outside its mandatory scope.
   Existing transaction, cache-invalidation and pointer-publication
   techniques are the primary comparison.  No new wire encoding or
   silicon circuit is specified.  This document describes design-level
   research and bounded logical tests, not physical validation,
   production benchmarks or a determination of patent priority.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-computational-authority-framework-00** (new-draft, score 2, ignored_after_review) [none]: [Computational Authority in Heterogeneous Semiconductor Architectures for Distributed AI](https://datatracker.ietf.org/doc/draft-das-computational-authority-framework/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Problem.  Next-generation semiconductor and distributed AI
   infrastructures can spend arithmetic service, memory transactions,
   interconnect capacity, energy and execution time on operations that
   no longer contribute to a required result, or hold physical resources
   after their necessary use.  A valid retained value may not be
   physically usable under a current dependency, numerical, access or
   service contract.  Conversely, a changed dependency or failed path
   need not invalidate every previously established contribution.
   Scheduling, caching, sparsity, rematerialization and traffic steering
   already address parts of the problem; the unresolved question is
   whether the actual physical operation remains necessary, feasible and
   independently authorized.

   Proposed Solution.  This informational document describes a vendor-
   independent next-generation semiconductor architectural framework for
   qualifying retained contributions, compiling residual work into
   native physical operations, reserving complete service, admitting
   actual execution at receiving boundaries, publishing validated
   results and separately settling resources and external effects.

   The proposed architecture applies to heterogeneous AI accelerators,
   stacked and tiered memories, chiplet fabrics, radio and optical
   processing, and distributed network control.  The Internet-facing
   question is how independently developed systems can exchange the
   necessary evidence and lifecycle information without assuming a
   shared internal implementation.  No new wire format or IANA
   allocation is proposed.

   Fundamental Engineering Requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?

   Savings must exceed incremental implementation costs under the
   selected objective and identical correctness, security and deadline
   constraints.  Analytical examples and finite functional tests do not
   establish fabricated-silicon performance.  An uneconomic optional
   path selects a separately qualified ordinary path or defers;
   mandatory checks remain independent.

   Status.  The related Indian applications (202631147142 and
   202631148147) are pending provisional applications only; no patent
   has been granted.  This document is an independent individual
   contribution, prepared with AI assistance, and is not an IETF-
   endorsed architecture.  See the Status, Intellectual Property and
   Notices section.
- **draft-das-physical-resource-admission-00** (new-draft, score 2, ignored_after_review) [none]: [Physical Resource Admission and Overhead-Bounded Execution in Networked Accelerators](https://datatracker.ietf.org/doc/draft-das-physical-resource-admission/) — Problem: optional hardware optimizations in AI accelerators, memory
   and radio devices are usually evaluated only when they fire, while
   their reservations can collide with mandatory refresh, scrub, link or
   safety service, and their circuits pay area, leakage and timing costs
   even when disabled.  Networked endpoints have no interoperable way to
   reserve physical service, prove nonstart, settle actual consumption
   or advertise honest cost envelopes.

   Proposal: this document specifies experimental records for bounded
   physical-service reservations over time-indexed resource coordinates,
   native issue and nonstart evidence, a conservation ledger for
   budgets, holds, pending exposure, escrow and settlement, power-mode
   and wake economics, and measured cost envelopes that include
   disabled-path area, leakage and Fmax effects.  Optional optimization
   is separated from mandatory authority, and a reservation never grants
   execution.

   Status: Informational individual contribution.  Patent applications
   pending (Indian provisional applications 202631147142 and
   202631148147); first public disclosure https://zenodo.org/
   records/25034137 and https://zenodo.org/records/25035092.  No grant
   is asserted.
- **draft-das-protected-outcome-journal-recovery-00** (new-draft, score 2, ignored_after_review) [none]: [Protected Outcome-Journal Persistence and Anti-Rollback Recovery for Consequential AI Operations](https://datatracker.ietf.org/doc/draft-das-protected-outcome-journal-recovery/) — A crash or restoration of an authenticated old journal can conceal an
   uncertain external operation.  This profile appraises durable issue
   intent, persistent selector ordering, independent exposure retention
   and restart evidence.  A valid authenticator alone is not proof of
   freshness.

   This informational engineering companion is research topic 26 of the
   cybersecurity series.  It separates the previously consolidated
   supplement from Draft 02 (draft-das-protected-tool-effect-
   reconciliation-00) for individual review.  The principal source is
   the 550-page specification, master pages 23–24, 32, 44 and 545, with
   relevant candidate claim references 031 (dependent on 003).  The
   profile does not establish novelty, independent patent claims, actual
   deployment or physical implementation results.

   The intended scope is consequential civilian AI-enabled
   infrastructure, including payments, prospective IMT-2030
   telecommunications and energy-grid or industrial supervisory
   operations.  Ordinary low-risk dialogue is outside the intended heavy
   enforcement profile.  Withholding an unqualified consequential
   operation is distinct from stopping independently authorized
   essential safety services.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-revocation-barrier-recovery-00** (new-draft, score 2, ignored_after_review) [none]: [Recovery of Interrupted Distributed Revocation Using Superseding Evidence](https://datatracker.ietf.org/doc/draft-das-revocation-barrier-recovery/) — A sink may restart before acknowledging a distributed authority cut.
   Confirmation remains pending until the specific cut and required
   membership are covered by independently qualified evidence.  This
   profile compares four evidence categories without equating a newer
   session, timeout or quorum with complete enforcement.

   This informational engineering companion is research topic 27 of the
   cybersecurity series.  It separates the previously consolidated
   supplement from Draft 03 (draft-das-incarnation-bound-authority-00)
   for individual review.  The principal source is the 550-page
   specification, master pages 104–107, 125, 545–546, with relevant
   candidate claim references 037, 039 and 043.  The profile does not
   establish novelty, independent patent claims, actual deployment or
   physical implementation results.

   The intended scope is consequential civilian AI-enabled
   infrastructure, including payments, prospective IMT-2030
   telecommunications and energy-grid or industrial supervisory
   operations.  Ordinary low-risk dialogue is outside the intended heavy
   enforcement profile.  Withholding an unqualified consequential
   operation is distinct from stopping independently authorized
   essential safety services.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-security-control-saturation-00** (new-draft, score 2, ignored_after_review) [none]: [Security-Control Progress Under Resource Saturation and Recovery Deadlock in Critical AI Infrastructure](https://datatracker.ietf.org/doc/draft-das-security-control-saturation/) — Security enforcement can itself lose progress when ordinary work
   occupies the resources needed to install a revocation, report
   terminal work, establish physical closure or reconcile an unresolved
   remote effect.  This Informational requirements profile examines the
   disclosed separation of management and completion capacity from
   ordinary issue credits, preservation of terminal ingress at window
   saturation, separately reserved outcome journals and closure queues,
   and safe withholding when evidence is missing.  It distinguishes
   conditional progress from safety: exhaustion or a timeout is not
   evidence of completion, and an unresponsive resource may prevent
   reclamation indefinitely.  Essential services may continue only under
   independently qualified isolation and authority.  The profile
   describes evaluation and conformance of existing mechanisms rather
   than defining a new queue scheduler, reservation algorithm or
   Internet wire format.

   The direct technical source is the 550-page cybersecurity
   specification, especially CY01.1 pages 36 and 47, CY03 pages 176 and
   206–207, and X01 page 534.  Candidate claims 030, 032 and 082
   constrain exhaustion, closure and retention of unresolved
   reservations but do not independently claim a scheduling algorithm.
   The principal audience is engineers of high-consequence civilian
   payment systems, prospective IMT-2030 telecommunications and energy-
   grid supervisory infrastructure.  Ordinary low-risk latency-sensitive
   chatbot workloads are not required to adopt this profile.  Existing
   reserved tags, flow control, load shedding and independently managed
   safety paths are strong baselines.  No measured performance
   advantage, production deployment, new patent right or guaranteed
   deadline is asserted.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-streaming-exact-equality-witnesses-00** (new-draft, score 2, ignored_after_review) [none]: [Streaming Exact-Equality Witnesses and Complete-Extent Recovery Verification](https://datatracker.ietf.org/doc/draft-das-streaming-exact-equality-witnesses/) — Partial comparison of recovered AI computational state cannot
   establish complete equality.  This profile examines paired-beat
   handshakes, indexed alignment, byte-valid masks, immutable backing,
   sticky mismatch and complete-extent accounting.  Exact comparison is
   one condition of recovery, not authority to publish.

   This informational engineering companion is research topic 29 of the
   cybersecurity series.  It separates the previously consolidated
   supplement from Draft 07 (draft-das-computational-state-recovery-00)
   for individual review.  The principal source is the 550-page
   specification, master pages 438, 462–463 and 547–548, with relevant
   candidate claim references 071 (dependent on 016), 072 and 073.  The
   profile does not establish novelty, independent patent claims, actual
   deployment or physical implementation results.

   The intended scope is consequential civilian AI-enabled
   infrastructure, including payments, prospective IMT-2030
   telecommunications and energy-grid or industrial supervisory
   operations.  Ordinary low-risk dialogue is outside the intended heavy
   enforcement profile.  Withholding an unqualified consequential
   operation is distinct from stopping independently authorized
   essential safety services.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-das-topology-qualified-physical-closure-00** (new-draft, score 2, authorization) [none]: [Topology-Generation-Qualified Physical Closure across Chiplets, DMA and Remote Memory for Critical Infrastructure](https://datatracker.ietf.org/doc/draft-das-topology-qualified-physical-closure/) — A physical allocation associated with a revoked or compromised AI
   workload may remain accessible through more than one device,
   translation cache, inter-die queue or remote-memory reader.  A change
   of routing or topology during retirement invalidates a prior
   physical-closure qualification.  This Informational Internet-Draft
   describes a source-supported requirements profile in which a
   protected topology generation and path mask identify the access
   obligations of an allocation.  If the topology changes, the prior
   closure evidence cannot authorize reuse; the old and new access paths
   must be fenced, or the allocation must remain quarantined.
   Retirement additionally requires zero outstanding charges, qualified
   device and translation closure, drainage of residual writers,
   applicable sanitization, and a fresh allocation incarnation.  A
   remote zero-copy reader remains a physical obligation until
   independently closed.  Where external effects remain uncertain, an
   independently sufficient durable outcome record is retained without
   re-execution authority.  The profile does not define a new fabric
   protocol or a universal fence primitive.

   The technical foundation is CY01.1 variations V07 and V08 on master
   page 43 and the physical-closure requirements on page 28 of the
   550-page cybersecurity specification.  Candidate claims 027 and 032
   on page 545 supply related access-tracking and retirement
   limitations; topology generation is described in the technical body
   rather than separately claimed by those two claims.  This draft
   narrows the earlier series treatment of physical retirement to the
   validity of closure evidence across topology changes.  It targets
   high-consequence civilian payment infrastructure, prospective
   IMT-2030 edge systems and energy-grid supervisory computing.
   Existing PCIe, DMA, IOMMU and RDMA lifecycle controls are the primary
   comparison.  No replacement is proposed where those controls already
   establish equivalent closure and continuity.  Ordinary low-risk
   latency-sensitive chatbot tasks need not adopt this profile.  The
   source-based profile and synthetic verification are not production
   performance or patentability findings.

   This is a patent-pending concept.  Patent title: "Infrastructure and
   Semiconductor Cybersecurity Systems and Methods for Compromise-
   Responsive Execution Control, Protected Authority Continuity,
   Dependency-Qualified Containment and Independent Effect Acceptance".
   Indian Patent Application No. 202631149981.  Related Zenodo record:
   https://zenodo.org/records/25182127.  This is a pending patent
   application only; no patent has been granted, and none is asserted
   here.  Whether a patent is granted, and the scope of any claims,
   depends entirely on examination by the national patent examiners and
   patent offices concerned.  Current status can be checked on the
   official registers, such as WIPO PATENTSCOPE and the Indian Patent
   Office.  This notice does not assert claim coverage of every
   mechanism, priority entitlement or patentability.
- **draft-degennaro-mta-hooks-03** (new-draft, score 2, ignored_after_review) [none]: [Mail Transfer Agent (MTA) Hooks: An HTTP-Based Protocol for External Mail Processing](https://datatracker.ietf.org/doc/draft-degennaro-mta-hooks/) — This document specifies MTA Hooks, an HTTP-based protocol that lets
   Mail Transfer Agents (MTAs) delegate message processing decisions to
   external services.  The MTA sends a JSON or Concise Binary Object
   Representation (CBOR) description of the SMTP session, envelope, and
   message to a registered service at defined stages of reception and
   delivery.  The service answers with a JSON Patch that changes the
   description, and the MTA acts on the resulting state.  The same
   mechanism covers filtering at SMTP time, routing before delivery, and
   reacting to delivery outcomes, and the MTA controls exactly which
   changes each service may make.
- **draft-ehstand-human-ai-performance-evidence-00** (new-draft, score 2, ignored_after_review) [none]: [Evidence for Human-AI Task Performance Claims](https://datatracker.ietf.org/doc/draft-ehstand-human-ai-performance-evidence/) — Two task scores can be accurate and still be unsuitable for
   comparison.  This document defines a JSON profile for checking a
   result and, optionally, the difference between two results.  A
   receiver verifies each score against evidence for the measured
   system, then checks whether the runs measured the same quantity under
   an accepted comparison policy.  The result describes the tested
   configurations and does not establish what caused a difference.
- **draft-ehstand-memory-association-tests-00** (new-draft, score 2, ignored_after_review) [none]: [Testing Association Preservation in Agent Memory Transfers](https://datatracker.ietf.org/doc/draft-ehstand-memory-association-tests/) — An export can preserve every pair of values and still lose who
   checked which claim in which revision.  This document gives a small,
   format-independent test for that loss.  Two source histories agree on
   every pairwise count and disagree on every answer.  A single
   additional fact separates them.  The test measures what the transfer
   preserves and, separately, how a reader handles an answer the export
   cannot support.
- **draft-ehstand-semantic-continuity-00** (new-draft, score 2, ignored_after_review) [none]: [Evaluating Versioned Term Bindings at Agent Handoff](https://datatracker.ietf.org/doc/draft-ehstand-semantic-continuity/) — A definition may be authentic and still be the wrong one for a past
   handoff.  This document specifies how a receiver determines which
   revision applied to a term for a particular use and instant.  A
   verified starting state and a complete interval of changes let the
   receiver answer from a bounded history.  The result distinguishes
   withdrawal, conflicting changes and missing coverage.
- **draft-gravit-gevp-15** (new-draft, score 2, ignored_after_review) [none]: [Gravit Epistemic Verification Protocol (GEVP)](https://datatracker.ietf.org/doc/draft-gravit-gevp/) — The Gravit Epistemic Verification Protocol (GEVP) defines how signed
   evidence Records about an Artifact are screened, grouped by
   independent source and evaluated, so that a claim is never promoted
   beyond what independent evidence supports.  It specifies the
   Epistemic State Machine, the Record format and its signature, the
   meaning of the signed result of a Record, a verifier registry
   accepted under a threshold of root keys, a content-addressed Decision
   Record that anyone can reproduce, and optional signed receipts that
   let an auditor check a history of decisions offline.  It maps these
   states to the evidence taxonomy of the Gravit Verifiable Epistemic
   Decision Standard (VEDS).
- **draft-ietf-aipref-vocab-09** (new-draft, score 2, ignored_after_review) [aipref]: [A Vocabulary For Expressing AI Usage Preferences](https://datatracker.ietf.org/doc/draft-ietf-aipref-vocab/) — This document defines a vocabulary for expressing preferences
   regarding how digital assets are used by automated processing
   systems.  This vocabulary allows for the declaration of restrictions
   or permissions for use of digital assets by such systems.
- **draft-ietf-dnsop-delegation-mgmt-via-ddns-03** (new-draft, score 2, ignored_after_review) [dnsop]: [Automating DNS Delegation Management via DDNS](https://datatracker.ietf.org/doc/draft-ietf-dnsop-delegation-mgmt-via-ddns/) — Delegation information (i.e., the NS RRset, possible glue, possible
   DS records) should always be kept consistent between child zone and
   parent zone.  However, in practice that is not always the case.

   This document specifies a mechanism for automating the necessary
   updates, based on DNS Dynamic Updates (DDNS) secured with SIG(0)
   signatures, sent from the child to the parent.  The target of the
   update is discovered via the DSYNC record defined in RFC 9859.  The
   mechanism does not require the child zone to be DNSSEC-signed.

   TO BE REMOVED: This document is being collaborated on in Github at:
   https://github.com/johanix/draft-ietf-dnsop-delegation-mgmt-via-ddns
   (https://github.com/johanix/draft-ietf-dnsop-delegation-mgmt-via-
   ddns).  The most recent working version of the document, open issues,
   etc, should all be available there.  The authors (gratefully) accept
   pull requests.
- **draft-ietf-idr-fare-01** (new-draft, score 2, adjacent_watchlist) [idr]: [Fully Adaptive Routing Ethernet using BGP](https://datatracker.ietf.org/doc/draft-ietf-idr-fare/) — Large language models (LLMs) like ChatGPT have become increasingly
   popular in recent years due to their impressive performance in
   various natural language processing tasks.  These models are built by
   training deep neural networks on massive amounts of text data, as
   well as visual and video data, and often consist of billions or even
   trillions of parameters.  However, the training process for these
   models can be extremely resource-intensive, requiring the deployment
   of thousands or even tens of thousands of GPUs in a single AI
   training cluster.  Therefore, three-stage or even five-stage CLOS
   networks are commonly adopted for AI networks.  The non-blocking
   nature of the network becomes increasingly critical for large-scale
   AI model training.  Therefore, adaptive routing is necessary to
   dynamically distribute traffic to the same destination across
   multiple equal-cost paths, based on network capacity information
   along those paths.
- **draft-morrison-acts-for-blind-00** (new-draft, score 2, ignored_after_review) [none]: [Blind Passes for Acts-For: Agent Sign-In the Issuer Cannot Link](https://datatracker.ietf.org/doc/draft-morrison-acts-for-blind/) — Acts-For lets an agent sign in at a website for a person, with a
   short-lived pass from an issuer that names the person by a number
   unique to that website.  The issuer computes that number and issues
   each pass for a named website, and so can link every sign-in.  This
   document defines a second pass for Acts-For, the blind pass, built
   from hash functions, lattice and hash-based signatures and a lattice
   key encapsulation, and so post-quantum throughout.  Only the person
   holds the secret that makes her per-site numbers, on her own device.
   The issuer approves a grant's terms and places a hiding commitment to
   it in a signed tree each hour, without learning which websites it
   covers or which commitment is whose.  The device makes a ticket for
   each website with a zero-knowledge proof over that tree, and the
   website checks it without calling the issuer.  Websites that collude
   with the issuer cannot link the person's visits across websites by
   any field of the protocol beyond a tier, bands and policy that a
   published number of enrolled persons share, now or, while ML-KEM
   holds, with a quantum computer later.  Which person an act was for
   can still be answered.  Two parties open one act, one of them the
   person herself or two independent authorities under a recorded legal
   instrument, and only then can the issuer map the opened value to the
   person.  Every opening is logged first in a public log.
- **draft-morrison-relay-storage-authorisation-02** (new-draft, score 2, ignored_after_review) [none]: [Relay Storage Allowances That Expire at a Planned Contact](https://datatracker.ietf.org/doc/draft-morrison-relay-storage-authorisation/) — The use case and requirements document for IP in deep space asks that
   relays guard their buffers by authenticating and authorising the
   traffic sources allowed to consume buffer space, and by accounting
   for storage per source or traffic class.  This document gives that
   requirement a mechanism.  A storage allowance is a signed object in
   which a party with authority over a relay's storage states that a
   named holder may keep up to a stated number of octets at each named
   relay, until a planned contact between that relay and its next hop.
   A relay checks an allowance from data it already holds, without
   contacting the party that issued it.  It charges stored data to an
   allowance by tagging the data in its own buffer and keeps no other
   state for it.  No state is shared between relays, and at any instant
   the storage held under one allowance is no more than the sum of its
   rows.  An allowance ends at the first contact it lists that takes
   place.  A missed contact moves the end to the next contact listed, up
   to the last.  The document defines the allowance and its issuance,
   delegation and revocation, its enforcement at the relay and its
   carriage in the Bundle Protocol and over IP.  It also defines the
   allowance's use with signed custody receipts for accounting.
- **draft-mufid-actp-04** (new-draft, score 2, ignored_after_review) [none]: [Algebraic Capability Transport Protocol (ACTP)](https://datatracker.ietf.org/doc/draft-mufid-actp/) — This document specifies an experimental interface between an agent
   and a broker that executes tool calls.  A client discovers tools and
   submits a bounded dataflow plan.  The broker can retain intermediate
   values and return session-scoped references.  Integrity labels and
   reader sets constrain how values flow between operations.  The
   experiment examines whether separate implementations agree on
   results, disclosure decisions, and tool invocation counts under the
   same policy.  The document identifies a read-only subset for
   comparison and records limitations of two implementations.
- **draft-okutomi-agent-human-interaction-02** (new-draft, score 2, ignored_after_review) [none]: [An Agent-Human Interaction Overlay for Task Protocols](https://datatracker.ietf.org/doc/draft-okutomi-agent-human-interaction/) — A hospital receiving a specialist's advice needs to know who answered
   and whether the advice still applies when new results arrive.  This
   document describes an overlay for task protocols that links the
   answer to the person responsible and the material reviewed, even when
   a gateway sends the reply.  The hospital checks authority for the
   next operation separately.
- **draft-sweetser-bcp-rpki-ca-03** (new-draft, score 2, ignored_after_review) [none]: [Operational Guidelines for RPKI Delegated Certification Authorities](https://datatracker.ietf.org/doc/draft-sweetser-bcp-rpki-ca/) — This document provides operational guidelines for Resource Public Key
   Infrastructure (RPKI) delegated Certification Authorities (CAs) and
   registry operators managing such delegations.  It addresses common
   operational issues including CA availability problems, publication
   quality issues, and lifecycle management.  The guidelines aim to
   improve the overall health and efficiency of the RPKI ecosystem by
   establishing best practices for CA operations and delegation
   management.
- **draft-xu-idr-fare-in-sun-01** (new-draft, score 2, ai_infrastructure) [none]: [Fully Adaptive Routing Ethernet in Scale-Up Networks](https://datatracker.ietf.org/doc/draft-xu-idr-fare-in-sun/) — The Mixture of Experts (MoE) has become a dominant paradigm in
   transformer-based artificial intelligence (AI) large language models
   (LLMs).  It is widely adopted in both distributed training and
   distributed inference.  To enable efficient expert parallelization
   and even tensor parallelization across dozens or even hundreds of
   Graphics Processing Units (GPUs) in MoE architectures, an ultra-high-
   throughput, ultra-low-latency AI scale-up network (SUN) is critical.
   This document describes how to extend the Weighted Equal-Cost Multi-
   Path (WECMP) load-balancing mechanism, referred to as Fully Adaptive
   Routing Ethernet (FARE), which was originally designed for scale-out
   networks, to scale-up networks.
- **draft-zorana-bmc-ed25519-execution-seal-00** (new-draft, score 2, ignored_after_review) [none]: [Out-of-Band BMC Deterministic Power-Clamp and Ed25519 Execution-Seal Telemetry Frame Format](https://datatracker.ietf.org/doc/draft-zorana-bmc-ed25519-execution-seal/) — This document specifies an interoperable, out-of-band telemetry and
   cryptographic execution-seal envelope transmitted over Baseboard
   Management Controller (BMC), PCIe, SMBus, and uninterruptible power
   supply (UPS) interfaces for high-density compute clusters.  Each frame
   binds physical electrical power-clamp state and thermal telemetry to a
   SHA-256 measurement digest sealed with Ed25519 (RFC 8032), enabling
   hardware-verifiable service-level compliance and reproducible
   execution verification across heterogeneous accelerators.
- **draft-borror-nntp3-federation-05** (new-draft, score 1, core_identity) [none]: [NNTP 3.0 Public Federation](https://datatracker.ietf.org/doc/draft-borror-nntp3-federation/) — This document specifies an optional protocol for independent news
   servers to serve the same threaded discussion.  Each operator
   controls local accounts, moderation, and storage.  Only public
   servers can participate.  They exchange signed articles and files
   over mutually authenticated TLS.  The experiment tests recovery after
   a partition, relay through different paths and independent moderation
   without sharing credentials or personal reading history.
- **draft-das-distributed-semiconductor-progress-00** (new-draft, score 1, ignored_after_review) [none]: [Distributed Semiconductor Execution Architectures: Deadlock Prevention, Livelock Qualification, Backpressure Management and Protected Physical Recovery](https://datatracker.ietf.org/doc/draft-das-distributed-semiconductor-progress/) — Public disclosure records (Zenodo, 10 December 2026):

   https://zenodo.org/records/25034137

   https://zenodo.org/records/25035092

   Status: patent-pending concept, India.  Indian provisional
   applications 202631147142 and 202631148147 are pending applications
   only; no patent has been granted.  Related earlier public
   disclosures: Mothership PCT/IB2026/055615 (filed 4 June 2026,
   publicly disclosed 16 July 2026) and ALF PCT/IB2026/053385 (WO
   2026/115520, filed 7 April 2026, disclosed 4 June 2026).

   Problem.  A semiconductor accelerator fabric can have sufficient
   nominal bandwidth and arithmetic capacity yet fail to complete an
   operation because accepted data, receiver storage, pending outcomes
   and resource-return dependencies form a circular wait.  A retry or
   route change can also cause repeated nonproductive work, stale
   operand acceptance, or premature reclamation of resources still
   exposed to old attempts.  Ordinary flow control and congestion
   management are essential but do not alone establish exact
   computational coverage or safe native closure.

   Proposed solution.  This informational document describes selected
   vendor-independent next-generation semiconductor architecture
   proposals for bounded elastic tensor routing, independent progress
   and closure service, scenario-qualified joint compute/fabric
   recovery, receiver-qualified relay substitution, and safe
   continuation under backpressure.  The disclosed arrangements bind
   native effect acceptance to exact identities, live physical holds,
   and independently qualified dependencies.  A finite ranked escape
   graph can exclude directed cycles within its modeled scope; whole-
   system progress additionally depends on complete dependency coverage,
   available sinks and finite service.  No universal deadlock or
   livelock freedom is asserted.

   Fundamental engineering requirement.  Does the proposed semiconductor
   improvement save more computational resources, energy, memory traffic
   and execution time than its own implementation consumes?  Account for
   escape buffers, metadata, control traffic, retry, retention and
   reserved capacity against an optimized conventional baseline.  The
   disclosed numerical examples and post-filing finite checks do not
   establish measured silicon performance.

   AI-Generated Industry Relevance Analysis.  This section is AI-
   generated and may contain factual errors, inaccuracies, omissions or
   incorrect interpretations.  Readers MUST independently cross-check
   all information against original authoritative sources for accuracy.
   References to companies, products and technologies are solely for
   prospective technical evaluation and do not imply affiliation,
   endorsement, collaboration, implementation, infringement, copying or
   technical equivalence.  This supplementary analysis does not
   establish, modify or extend original inventive subject matter.
   Prospective evaluation contexts include NVIDIA NCCL, AMD RCCL and
   xGMI, Google Cloud TPU Multislice and UCIe package interconnects
   (independent proposal; no affiliation or endorsement implied).

   Patent and disclosure basis.  Selected technical material is derived
   from Indian Patent Application 202631147142, and Indian Patent
   Application 202631148147.  This document invites Internet engineering
   discussion of interoperable progress and outcome semantics across
   distributed accelerator systems.  It does not specify a new wire
   format, require IANA allocation or assert IETF endorsement.

## Ignored after review

- **draft-aravind-idr-rfc9857-iana-flags-01** (new-draft, score 0, ignored_after_review) [none]: [IANA Registries for Flags in BGP-LS Segment Routing Policy Extensions](https://datatracker.ietf.org/doc/draft-aravind-idr-rfc9857-iana-flags/) — RFC 9857 defines several flag fields for the advertisement of Segment
   Routing Policy information using BGP Link State (BGP-LS), but it does
   not create IANA registries for those fields.  This document updates
   RFC 9857 by creating the missing registries and populating them with
   the allocations defined by RFC 9857.  It makes no change to the
   protocol encodings or procedures of RFC 9857.
- **draft-authors-httpbis-challenge-problem-detail-01** (new-draft, score 0, ignored_after_review) [none]: [HTTP Challenge Problem Details](https://datatracker.ietf.org/doc/draft-authors-httpbis-challenge-problem-detail/) — This document proposes the "Challenge Required" problem detail for
   cases where an origin requires a client to complete an interactive or
   automated challenge before a request can be processed.  It allows the
   origin to tell the client that a non-idempotent request was not
   applied and can be safely retried after challenge completion.
- **draft-bertoldi-regext-rdap-reliability-scoring-06** (new-draft, score 0, ignored_after_review) [none]: [RDAP Extension for Structured Reliability Assessment Metadata](https://datatracker.ietf.org/doc/draft-bertoldi-regext-rdap-reliability-scoring/) — This document defines an extension to the Registration Data Access
   Protocol (RDAP) that enables the representation and exchange of
   structured reliability assessment metadata for registrars and domain
   names.  The extension defines a structured assessment envelope
   through which an RDAP server can expose assessment results produced
   by a registry, registrar, or third-party assessor in a common,
   machine-readable format within RDAP responses.

   The extension standardizes how assessment results are transported and
   referenced, not how they are computed.  Scoring methodologies,
   thresholds, criteria, and governance frameworks are intentionally
   left to the operational and policy layer.  This document does,
   however, place requirements on the specification of any scheme whose
   results are intended for publication through RDAP, because publishing
   an evaluative judgement about an identified party without safeguards
   for notification, remediation, and contestation is not a safe
   practice.
- **draft-borror-nntp3-https-04** (new-draft, score 0, ignored_after_review) [none]: [NNTP 3.0 over HTTPS](https://datatracker.ietf.org/doc/draft-borror-nntp3-https/) — This document defines an optional HTTPS interface for discussion
   servers using NNTP 3.0.  It maps each reader operation to an HTTP
   request and describes how a gateway can serve web clients using a
   native upstream connection.  Clients can change interfaces while
   preserving access checks, private read state, and publication retry
   semantics.
- **draft-cheng-lsr-ospf-adjacency-suppress-07** (new-draft, score 0, ignored_after_review) [none]: [OSPF Adjacency Suppression](https://datatracker.ietf.org/doc/draft-cheng-lsr-ospf-adjacency-suppress/) — This document describes a mechanism for a router to instructs its
   neighbors to suppress advertising the adjacency to it until link-
   state database synchronization and LSA reoriginating are complete.
   This minimizes transient routing disruption when a router restarts
   from unplanned outages.
- **draft-das-compiler-residual-execution-00** (new-draft, score 0, ignored_after_review) [none]: [Compiler-Complementary Residual Execution and Dependency Qualification Across Networked Accelerators](https://datatracker.ietf.org/doc/draft-das-compiler-residual-execution/) — Problem: after an optimizing compiler and runtime have fused,
   scheduled and reused work, some physical work still remains that is
   unnecessary under current inputs, yet no interoperable record lets a
   networked accelerator verify, at its own acceptance edge, that a
   cheaper residual computation is exact, current and permitted.

   Proposal: this document specifies experimental records for exchanging
   immutable dependency-qualified residual manifests, post-compilation
   event notices, relation certificates and one-use start entitlements
   between compiler/runtime producers and networked accelerator
   endpoints, with numerical contracts, currentness checks, exposure
   accounting and counterfactual benefit evaluation against strong
   optimized baselines (XLA, CUDA Graphs, HIP graphs).  A valid result
   is never treated as permission to execute or publish.

   Status: Informational individual contribution.  Patent applications
   pending (Indian provisional applications 202631147142 and
   202631148147); first public disclosure https://zenodo.org/
   records/25034137 and https://zenodo.org/records/25035092.  No grant
   is asserted.
- **draft-das-receiver-qualified-continuation-00** (new-draft, score 0, ignored_after_review) [none]: [Receiver-Qualified Heterogeneous Computational Continuation and Resource Coordination](https://datatracker.ietf.org/doc/draft-das-receiver-qualified-continuation/) — Problem: in distributed accelerator, edge and companion-device
   systems, a receiver may already hold verified custody of output
   fragments while other, independently administered physical owners (a
   host calendar, a transport queue, a graphics bank owner, a command
   processor, a cache, a migration engine) still hold redundant
   prospective work, reservations or stale authority.  Transport
   acknowledgments, signatures, free-slot notifications and timeouts are
   routinely mistaken for custody, closure or permission.

   Proposal: this document describes receiver-qualified coordination
   between networked heterogeneous compute endpoints.  It separates
   immutable object custody, residual obligations, local physical
   admission and terminal settlement, and specifies capability
   negotiation, coverage and custody receipts, an attempt lifecycle
   (PROPOSED, HELD, LIVE, RELEASED, CLOSED, UNKNOWN), cancellation and
   status queries, retry and liveness rules, overhead-aware economics
   and a measurement methodology.  Ten informative profiles (MISC-01 to
   MISC-09 and the combined M10-A, M10-B and M10-C arrangements) cover
   host-companion fallback contraction, deadline-qualified bank lending,
   precise matrix-state save, thermal-cut cache evacuation, cross-radio
   descriptor contraction, partitioned enforcement migration, residual
   native command materialization, typed resource rebinding and unequal-
   granule memory migration.  The protocol exchanges evidence and
   proposals, never transferable execution grants.  Informative
   appendices reproduce the complete MISC-01 to MISC-10 technical
   description and engineering enablement and restate the source
   requirement set as 86 numbered enforcement points.  An optimized
   conventional implementation may equal or outperform the proposal; no
   silicon, timing-closure or end-to-end benchmark result is claimed.

   Status: Informational individual contribution.  Patent applications
   pending (Indian provisional applications 202631147142 and
   202631148147); first public disclosure https://zenodo.org/
   records/25034137 and https://zenodo.org/records/25035092.  No grant
   is asserted.
- **draft-denis-xet-06** (new-draft, score 0, ignored_after_review) [none]: [XET: Content-Addressable Storage Protocol for Efficient Data Transfer](https://datatracker.ietf.org/doc/draft-denis-xet/) — This document specifies XET, a content-addressable storage (CAS)
   protocol designed for efficient storage and transfer of large files
   with chunk-level deduplication.

   XET uses content-defined chunking to split files into variable-sized
   chunks, aggregates chunks into containers called xorbs, and enables
   deduplication across files and repositories through cryptographic
   hashing.
- **draft-dulaunoy-misp-object-template-format-07** (new-draft, score 0, ignored_after_review) [none]: [MISP object template format](https://datatracker.ietf.org/doc/draft-dulaunoy-misp-object-template-format/) — This document specifies the JSON format for templates used to
   construct MISP objects.  It also describes the relationship catalogue
   used by MISP object references.  A public directory of templates and
   relationship definitions is available.
- **draft-ehstand-review-evidence-profile-00** (new-draft, score 0, ignored_after_review) [none]: [A Profile for Resolving Evidence of Human Checks](https://datatracker.ietf.org/doc/draft-ehstand-review-evidence-profile/) — A record that a person checked a document may omit what was checked,
   which revision was examined, or what the person found.  This document
   defines a query for one human check and a rule for combining reports
   about it.  A receiver can distinguish a failed check, a documented
   omission, missing evidence and conflicting results even when reports
   arrive in separate batches or are repeated.
- **draft-gandhi-bpm-rfc6374-perf-metrics-04** (new-draft, score 0, ignored_after_review) [none]: [Performance Metrics Registry Update for MPLS Delay and Loss Metrics](https://datatracker.ietf.org/doc/draft-gandhi-bpm-rfc6374-perf-metrics/) — To register performance metrics that use RFC 6374 procedures, this
   document requests IANA to update the Performance Metric Name Elements
   - Metric Type registry, the Performance Metric Name Elements -
   SubTypeMethod registry, and the Performance Metrics Registry.

   Further, this document requests to add references in the Metric Type
   registry as RFC 7679 for one-way delay, RFC 2681 for round-trip
   delay, RFC 8911 for two-way channel delay, RFC 7680 for one-way loss,
   and RFC 6673 for round-trip loss.
- **draft-gandhi-bpm-stamp-signaling-02** (new-draft, score 0, ignored_after_review) [none]: [Simple Two-Way Active Measurement Protocol (STAMP) Extensions for Signaling Parameters](https://datatracker.ietf.org/doc/draft-gandhi-bpm-stamp-signaling/) — The Simple Two-Way Active Measurement Protocol (STAMP) specified in
   RFC 8762 supports active measurement of network performance without a
   control channel to pre-signal session parameters.  RFC 8972 defines
   optional extensions in the form of Type-Length-Value (TLV) elements
   for STAMP.  This document defines a STAMP Type-Length-Value (TLV)
   that allows a Session-Sender and a Session-Reflector to exchange
   measurement capabilities and configuration parameters in STAMP-Test
   packets.  The Session-Sender uses the returned parameters to
   configure a STAMP session.
- **draft-ghaleb-roll-leaf-routing-00** (new-draft, score 0, ignored_after_review) [none]: [Leaf-Centric Downward Routing for the Routing Protocol for Low-Power and Lossy Networks (RPL)](https://datatracker.ietf.org/doc/draft-ghaleb-roll-leaf-routing/) — In RPL Storing Mode, an intermediate router can be required to
   maintain a downward route for every reachable descendant.  The
   resulting state can exceed the memory available in constrained
   routers, particularly in deep topologies.

   This document specifies Leaf-Centric Mode (LCM), a new RPL Mode of
   Operation in which non-root routers maintain downward route state
   only for topological leaf destinations.  Destination Advertisement
   Objects report both a destination's leaf status and its selected DAO
   parent, allowing the Root to reconstruct a parent tree.  For traffic
   addressed to a non-leaf destination, the Root selects a leaf
   descendant and carries that leaf's address as a branch address in a
   new immutable IPv6 Hop-by-Hop option.  Intermediate routers forward
   using the branch address while preserving the IPv6 Destination
   Address, so the addressed non-leaf consumes the packet when the
   packet reaches it.  The mechanism concentrates topology state at the
   Root and is most beneficial in deep, chain-like deployments; it
   provides less benefit in shallow topologies with many leaves.
- **draft-goldstein-httpbis-aborted-00** (new-draft, score 0, ignored_after_review) [none]: [HTTP Status Code 2XX (Aborted)](https://datatracker.ietf.org/doc/draft-goldstein-httpbis-aborted/) — This document proposes the HTTP status code 2XX (Aborted), indicating
   that a request or associated operation was intentionally terminated
   before its intended completion.
- **draft-gutmann-scep-ra-00** (new-draft, score 0, ignored_after_review) [none]: [Use of RAs with SCEP](https://datatracker.ietf.org/doc/draft-gutmann-scep-ra/) — This document updates SCEP to clarify its use with an RA, which was
   never clearly defined in the original SCEP draft.  This also provides
   separation of duties between keys used for SCEP messaging and keys
   used for certificate issuance.
- **draft-hdong-dnsop-ml-dsa-mtl-dnssec-sigtag-ext-02** (new-draft, score 0, ignored_after_review) [none]: [Module-Lattice-Based Signatures with Merkle Tree Ladders (MTL-ML-DSA) for DNSSEC with SigTag Extension](https://datatracker.ietf.org/doc/draft-hdong-dnsop-ml-dsa-mtl-dnssec-sigtag-ext/) — This document describes a mechanism to reduce post-quantum
   cryptographic (PQC) network transmission overhead when using Merkle
   Tree Ladders (MTL) in DNS Security Extensions (DNSSEC).  This
   document refers to this as SigTag and describes the use of EDNS(0) to
   enable its use.  SigTag allows a client to indicate its knowledge of
   a specific MTL ladder.  The DNS server can then use this signal to
   determine if it can omit the underlying signed ladder in its
   response, thereby reducing the message payload.
- **draft-ietf-bess-ebgp-dmz-13** (new-draft, score 0, ignored_after_review) [bess]: [BGP link bandwidth extended community use cases](https://datatracker.ietf.org/doc/draft-ietf-bess-ebgp-dmz/) — BGP link bandwidth extended community provides a way to signal a
   value along with a BGP path that can be used to perform weighted
   load-balancing in multipath scenarios.  This document details various
   use cases of the BGP link bandwidth extended community.  It also
   describes local mechanisms to dynamically adjust the BGP link
   bandwidth value or the multipath weights based on different
   considerations.
- **draft-ietf-cats-metric-definition-16** (new-draft, score 0, ignored_after_review) [cats]: [CATS Metrics Definition](https://datatracker.ietf.org/doc/draft-ietf-cats-metric-definition/) — Computing-Aware Traffic Steering (CATS) is a traffic engineering
   approach that optimizes the steering of traffic to a service instance
   by considering the dynamic state of computing and network resources.
   To enable such decisions, CATS components exchange metrics that
   describe resource conditions affecting service instance selection.
   This document focuses on compute and communication metrics for CATS
   and defines a hierarchical abstraction of these metrics to improve
   interoperability, scalability, and operational simplicity.  It does
   not aim to standardize raw infrastructure (Level 0) metrics; instead,
   it specifies higher-level representations that can be derived from
   raw measurements using aggregation and normalization functions.
- **draft-ietf-cellar-codec-22** (new-draft, score 0, ignored_after_review) [cellar]: [Matroska Media Container Codec Specifications](https://datatracker.ietf.org/doc/draft-ietf-cellar-codec/) — This document defines the Matroska multimedia container codec
   mappings, including the codec ID, layout of data in a Block element
   and in an optional CodecPrivate element.
- **draft-ietf-dkim-dkim2-dns-04** (new-draft, score 0, ignored_after_review) [dkim]: [Domain Name Specification for DKIM1 and DKIM2](https://datatracker.ietf.org/doc/draft-ietf-dkim-dkim2-dns/) — DomainKeys Identified Mail (DKIM) permits the owner of a signing
   domain to document that they have handled an email message by
   associating their domain with the message.  One part of this involves
   publishing a public key to a Domain Name System (DNS) record
   associated with the domain.  Signing with the associated private key
   establishes their connection to the message.  This document describes
   how to find the relevant DNS record and how information is recorded
   within it.

   This document updates RFC 6376, which describes DKIM, by clarifying
   the RSA public key format, by deprecating key record features that
   have not turned out to be useful, and by defining two new key types
   and a new signing algorithm.  It also describes which parts of the
   key record are relevant to DomainKeys Identified Mail v2 (DKIM2) and
   describes a new Domain Policy Record for DKIM2 that can hold domain-
   wide settings.
- **draft-ietf-dnsop-domain-verification-techniques-14** (new-draft, score 0, ignored_after_review) [dnsop]: [Domain Control Validation using DNS](https://datatracker.ietf.org/doc/draft-ietf-dnsop-domain-verification-techniques/) — Many application services on the Internet need to verify ownership or
   control of a domain in the Domain Name System (DNS).  The general
   term for this process is "Domain Control Validation", and it can be
   done using a variety of methods such as email, HTTP/HTTPS, or the DNS
   itself.  This document focuses only on DNS-based methods, which
   typically involve the Application Service Provider requesting a DNS
   record with a specific format and content to be visible in the domain
   to be verified.  There is wide variation in the details of these
   methods today.  This document provides some best practices to avoid
   known problems.
- **draft-ietf-ecrit-lost-planned-changes-19** (new-draft, score 0, ignored_after_review) [ecrit]: [Validation of Locations Around a Planned Change](https://datatracker.ietf.org/doc/draft-ietf-ecrit-lost-planned-changes/) — This document defines an extension to the Location to Service
   Translation (LoST) protocol (RFC5222) that allows a LoST server to
   notify a client of planned changes to location data.  This extension
   is only useful with the validation function of LoST.  It is
   beneficial for LoST validation clients to be aware of planned
   changes, since at a known future date, previously valid records may
   become invalid, and new records may become valid.  This extension
   adds an element to the <findService> request to allow a LoST client
   to request validation as of a specified date.  It adds an optional
   "expires" element to the response, which informs clients when
   revalidation should be performed.  It also adds a separate interface
   to a LoST server that allows a client to poll for planned changes.
   Additionally, this document provides a conventional XML Schema for
   LoST, as a backwards-compatible, non-authoritative alternative to the
   RelaxNG schema in RFC5222.
- **draft-ietf-idr-5g-edge-service-metadata-35** (new-draft, score 0, ignored_after_review) [idr]: [BGP Extension for 5G Edge Service Metadata](https://datatracker.ietf.org/doc/draft-ietf-idr-5g-edge-service-metadata/) — This draft describes a new Edge Metadata Path Attribute and some Sub-
   TLVs for egress routers to advertise the Edge Metadata about the
   attached edge services (ES).  The edge service Metadata can be used
   by the ingress routers in the 5G Local Data Network to make path
   selections not only based on the routing cost but also the running
   environment of the edge services.  The goal is to improve latency and
   performance for 5G edge services.

   The extension enables an edge service at one specific location to be
   more preferred than the others with the same IP address (ANYCAST) to
   receive data flow from a specific source, like a specific User
   Equipment (UE).
- **draft-ietf-intarea-tunnels-16** (new-draft, score 0, ignored_after_review) [intarea]: [IP Tunnels in the Internet Architecture](https://datatracker.ietf.org/doc/draft-ietf-intarea-tunnels/) — This document discusses the role of IP tunnels in the Internet
   architecture. An IP tunnel transits IP datagrams as payloads in non-
   link layer protocols. This document explains the relationship of IP
   tunnels to existing protocol layers and the challenges in supporting
   IP tunneling, based on the equivalence of tunnels to links. The
   implications of this document updates RFC 4459 and its MTU and
   fragmentation recommendations for IP tunnels.
- **draft-ietf-iotops-mud-acceptable-urls-04** (new-draft, score 0, ignored_after_review) [iotops]: [Authorized update to MUD URLs](https://datatracker.ietf.org/doc/draft-ietf-iotops-mud-acceptable-urls/) — This document provides a way for an RFC8520 Manufacturer Usage
   Description (MUD) definitions to declare what are acceptable
   replacement MUD URLs for a device.

   RFCEDITOR-please-remove: this document is being worked on at:
   https://github.com/mcr/iot-mud-acceptable-urls
- **draft-ietf-ipsecme-ikev2-beet-mode-06** (new-draft, score 0, ignored_after_review) [ipsecme]: [IKEv2 negotiation for Bound End-to-End Tunnel (BEET) mode ESP](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-beet-mode/) — This document specifies a new Notify Message Status Type for the
   Internet Key Exchange Protocol Version 2 (IKEv2), to negotiate IPsec
   ESP Bound End-to-End Tunnel (BEET) mode.  BEET mode combines the
   benefits of tunnel mode with reduced overhead, making it suitable for
   applications requiring minimalistic end-to-end tunnels and multi-
   address multi-homing capabilities.  The introduction of the
   USE_BEET_MODE Notify Message Status Type enables the negotiation and
   establishment of BEET mode security associations.
- **draft-ietf-jmap-mail-sharing-04** (new-draft, score 0, ignored_after_review) [jmap]: [JMAP Mail Sharing](https://datatracker.ietf.org/doc/draft-ietf-jmap-mail-sharing/) — This document specifies an extension to the JSON Meta Application
   Protocol (JMAP) for Mail to enable sharing of mailboxes between
   users.  Building upon the JMAP Sharing framework defined in
   [RFC9670], this specification extends the Mailbox data type defined
   in [RFC8621] with properties necessary to configure and manage access
   permissions for shared mailboxes.  The extension introduces a new
   capability that indicates server support for mailbox sharing and
   defines the additional properties required to share mailboxes with
   other principals, including the ability to control which users may
   access a mailbox and what permissions they possess.
- **draft-ietf-lisp-group-mapping-05** (new-draft, score 0, ignored_after_review) [lisp]: [LISP Multicast Overlay Group to Underlay RLOC Mappings](https://datatracker.ietf.org/doc/draft-ietf-lisp-group-mapping/) — This draft augments LISP [RFC9300] multicast functionality described
   in [I-D.farinacci-lisp-rfc6831bis] and
   [I-D.farinacci-lisp-rfc8378bis] to support the mapping of overlay
   group addresses to underlay RLOC addresses.  This draft defines a
   many-to-1, 1-to-many, and many-to-many relationship between multicast
   EIDs and the Replication List Entries (RLEs) RLOC records they map
   to.  The mechanisms in this draft allow a multicast LISP overlay to
   run over a mixed underlay of unicast and/or multicast packet
   forwarding functionality.
- **draft-ietf-lisp-multicast-deploy-01** (new-draft, score 0, ignored_after_review) [lisp]: [LISP Multicast Deployment Experience](https://datatracker.ietf.org/doc/draft-ietf-lisp-multicast-deploy/) — We present our experiences in supporting deployments of LISP
   Multicast using unicast and multicast underlays.  This document
   details design considerations that can be useful for anyone
   interested in deploying LISP multicast services over IP networks.
- **draft-ietf-mailmaint-aprf-02** (new-draft, score 0, ignored_after_review) [mailmaint]: [Aggregate Performance Reporting](https://datatracker.ietf.org/doc/draft-ietf-mailmaint-aprf/) — Definition of an aggregate performance report format for email
   messaging, the means to discover target destinations, and a specified
   delivery method.
- **draft-ietf-moq-cmsf-02** (new-draft, score 0, ignored_after_review) [moq]: [CMSF- a CMAF compliant implementation of MOQT Streaming Format](https://datatracker.ietf.org/doc/draft-ietf-moq-cmsf/) — This document updates MOQT Streaming Format by defining optional
   syntax and semantics for carrying CMAF-packaged media.
- **draft-ietf-netconf-yang-notifications-versioning-20** (new-draft, score 0, ignored_after_review) [netconf]: [Support of Versioning in YANG Notifications Subscriptions](https://datatracker.ietf.org/doc/draft-ietf-netconf-yang-notifications-versioning/) — This document defines a YANG module which extends the YANG-Push
   Subscription mechanism to enforce that particular revisions or
   semantic versions are used when configuring or establishing a
   Subscription.  It also extends the YANG-Push Subscription state
   change Notifications to include additional context about the YANG
   schema associated with the Subscription.
- **draft-ietf-nmop-rfc3535-20years-later-07** (new-draft, score 0, ignored_after_review) [nmop]: [An Update of Operators Requirements on Network Management Protocols and Modelling](https://datatracker.ietf.org/doc/draft-ietf-nmop-rfc3535-20years-later/) — This document identifies a list of operators requirements for network
   management operations.  These requirements reflect advances in this
   field since the publication of "Overview of the 2002 IAB Network
   Management Workshop" (RFC 3535), which was instrumental for
   developing many key technologies that are widely deployed.

Discussion Venues

   This note is to be removed before publishing as an RFC.

   Source for this draft and an issue tracker can be found at
   https://github.com/boucadair/rfc3535-20years-later.
- **draft-ietf-openpgp-external-secrets-04** (new-draft, score 0, ignored_after_review) [openpgp]: [OpenPGP External Secret Keys](https://datatracker.ietf.org/doc/draft-ietf-openpgp-external-secrets/) — This document defines a standard wire format for indicating that the
   secret component of an OpenPGP asymmetric key is stored externally,
   for example on a hardware device or other comparable subsystem.
- **draft-ietf-opsawg-ipfix-alt-mark-12** (new-draft, score 0, ignored_after_review) [opsawg]: [IP Flow Information Export (IPFIX) Alternate-Marking Information Elements](https://datatracker.ietf.org/doc/draft-ietf-opsawg-ipfix-alt-mark/) — This document specifies the IP Flow Information Export (IPFIX)
   Information Elements (IEs) to export Alternate Marking measurement
   data.
- **draft-ietf-pce-entropy-label-position-13** (new-draft, score 0, ignored_after_review) [pce]: [Path Computation Element Communication Protocol (PCEP) Extension for SR-MPLS Entropy Label Positions](https://datatracker.ietf.org/doc/draft-ietf-pce-entropy-label-position/) — The Entropy label (EL) can be used in the SR-MPLS data plane to
   improve load-balancing and multiple Entropy Label Indicator (ELI)/EL
   pairs may be inserted in the SR-MPLS label stack as specified in
   RFC8662.

   This document defines a set of extensions for Path Computation
   Element Communication Protocol (PCEP) to indicate where in the label
   stack the ELI/EL pairs should be inserted in SR-MPLS network - the
   Entropy Label Positions (ELP).
- **draft-ietf-quic-qlog-h3-events-16** (new-draft, score 0, ignored_after_review) [quic]: [HTTP/3 qlog event definitions](https://datatracker.ietf.org/doc/draft-ietf-quic-qlog-h3-events/) — This document defines qlog event schemas containing concrete events
   for the core HTTP/3 protocol and selected extensions.  It also
   defines an http namespace for the Capsule Protocol.

Note to Readers

      Note to RFC editor: Please remove this section before publication.

   Feedback and discussion are welcome at https://github.com/quicwg/qlog
   (https://github.com/quicwg/qlog).  Readers are advised to refer to
   the "editor's draft" at that URL for an up-to-date version of this
   document.
- **draft-ietf-quic-qlog-main-schema-16** (new-draft, score 0, ignored_after_review) [quic]: [qlog: Structured Logging for Network Protocols](https://datatracker.ietf.org/doc/draft-ietf-quic-qlog-main-schema/) — This document defines qlog, an extensible structured logging format
   for network protocols, so that logs can be shared and analyzed with
   common tools.  It describes the key concepts of qlog: formats, files,
   traces, events, and extension points.  It defines the high-level log
   file schemas and generic event schemas, and it gives requirements and
   guidelines for defining protocol-specific event schemas.  The schemas
   are independent of serialization format.  This document maps them to
   JSON and JSON Text Sequences.

Note to Readers

      Note to RFC editor: Please remove this section before publication.

   Feedback and discussion are welcome at https://github.com/quicwg/qlog
   (https://github.com/quicwg/qlog).  Readers are advised to refer to
   the "editor's draft" at that URL for an up-to-date version of this
   document.
- **draft-ietf-quic-qlog-quic-events-16** (new-draft, score 0, ignored_after_review) [quic]: [QUIC event definitions for qlog](https://datatracker.ietf.org/doc/draft-ietf-quic-qlog-quic-events/) — This document defines a qlog event schema containing concrete events
   for the core QUIC protocol and selected extensions.

Note to Readers

      Note to RFC editor: Please remove this section before publication.

   Feedback and discussion are welcome at https://github.com/quicwg/qlog
   (https://github.com/quicwg/qlog).  Readers are advised to refer to
   the "editor's draft" at that URL for an up-to-date version of this
   document.
- **draft-ietf-regext-rdap-extensions-22** (new-draft, score 0, ignored_after_review) [regext]: [Registration Data Access Protocol (RDAP) Extensions](https://datatracker.ietf.org/doc/draft-ietf-regext-rdap-extensions/) — This document describes, clarifies, and further specifies the usage
   of extensions in Registration Data Access Protocol (RDAP).

   This document updates RFCs 7480, 9082, and 9083.
- **draft-ietf-regext-rdap-jscontact-28** (new-draft, score 0, ignored_after_review) [regext]: [Using JSContact in Registration Data Access Protocol (RDAP) JSON Responses](https://datatracker.ietf.org/doc/draft-ietf-regext-rdap-jscontact/) — This document describes an RDAP extension which represents entity
   contact information in JSON responses using JSContact.
- **draft-ietf-rtgwg-vrrp-bfd-p2p-06** (new-draft, score 0, ignored_after_review) [rtgwg]: [Fast failure detection in VRRP with Point-to-Point BFD](https://datatracker.ietf.org/doc/draft-ietf-rtgwg-vrrp-bfd-p2p/) — This document describes how Point-to-Point Bidirectional Forwarding
   Detection (BFD) can support sub-second detection of an Active Router
   failure in the Virtual Router Redundancy Protocol (VRRP).  This
   document updates RFC 9568.
- **draft-ietf-satp-core-18** (new-draft, score 0, ignored_after_review) [satp]: [Secure Asset Transfer Protocol (SATP) Core](https://datatracker.ietf.org/doc/draft-ietf-satp-core/) — This memo describes the Secure Asset Transfer Protocol (SATP) for
   digital assets.  SATP is a protocol that operates between two
   gateways and transfers a digital asset from one gateway to another,
   each representing its corresponding digital asset network.  The
   protocol establishes a secure channel between the endpoints and
   implements a 2-phase commit (2PC) to ensure the properties of
   transfer atomicity, consistency, isolation, and durability.
- **draft-ietf-scone-applicability-manageability-04** (new-draft, score 0, ignored_after_review) [scone]: [Manageability and Operational Considerations for SCONE](https://datatracker.ietf.org/doc/draft-ietf-scone-applicability-manageability/) — This document describes the manageability and operational
   considerations for network operators for providing throughput advice
   to application endpoints.  This guidance is specifically addressed
   within the context of communication networks utilizing the Standard
   Communication with Network Elements (SCONE) protocol [SCONE].
- **draft-ietf-spring-stamp-srpm-mpls-18** (new-draft, score 0, ignored_after_review) [spring]: [Performance Measurement Using Simple Two-Way Active Measurement Protocol (STAMP) for Segment Routing over the MPLS Data Plane](https://datatracker.ietf.org/doc/draft-ietf-spring-stamp-srpm-mpls/) — Segment Routing (SR) can be used to steer packets through a network
   employing source routing.  SR can be applied to both MPLS (SR-MPLS)
   and IPv6 (SRv6) data planes.  This document specifies procedures for
   performance measurement in SR-MPLS networks using the Simple Two-Way
   Active Measurement Protocol (STAMP), as specified in RFC 8762, along
   with its optional extensions specified in RFC 8972 and the SR-
   specific extensions specified in RFC 9503.  These procedures measure
   SR-MPLS paths, including Segment Lists of SR Policies, SR-MPLS IGP
   best paths, and SR-MPLS IGP Flexible Algorithm (Flex-Algo) paths, as
   well as Layer-3 services and point-to-point Layer-2 services carried
   over those paths.

   This document also defines seven SR-STAMP delay metrics and ten SR-
   STAMP packet-loss metrics for SR paths and services, and requests the
   corresponding IANA Performance Metrics Registry updates.

   This document updates RFC 2681 by specifying loopback modes as
   additional methods for measuring round-trip delay, and updates RFC
   7679 by specifying loopback with Timestamp and Forward (TSF)
   measurement mode as an additional method for measuring forward one-
   way delay.
- **draft-ietf-v6ops-6mops-15** (new-draft, score 0, ignored_after_review) [v6ops]: [IPv6-mostly Networks: Deployment and Operations Considerations](https://datatracker.ietf.org/doc/draft-ietf-v6ops-6mops/) — This document discusses a deployment scenario called "an IPv6-mostly
   network", when IPv6-only and IPv4-enabled endpoints coexist on the
   same network (e.g. local area network (LAN)).  This approach enables
   incremental transition from dual-stack to IPv6-only networks by
   allowing IPv6-capable devices to remain IPv6-only while the network
   is seamlessly supplying IPv4 addresses to those devices that require
   them.  This document discusses the requirements, recommendations, and
   challenges associated with deploying IPv6-mostly networks in
   enterprise and public Wi-Fi environments.
- **draft-ietf-v6ops-ipv6-app-testing-13** (new-draft, score 0, ignored_after_review) [v6ops]: [Recommendations for IPv6 Testing of Applications](https://datatracker.ietf.org/doc/draft-ietf-v6ops-ipv6-app-testing/) — This document provides guidance for application developers and
   Software-as-a-Service (SaaS) providers on how to approach testing for
   IPv4-only, Dual-stack (IPv4+IPv6), and IPv6-only unicast scenarios,
   including "IPv6-only-strict" scenarios without any connectivity
   towards any relevant IPv4 endpoint.

   The document also discusses common misconceptions about the degree to
   which Operating Systems and libraries can abstract IPv6 issues away
   and explains common regressions to avoid when deploying IPv6 support.
- **draft-ietf-v6ops-ipv6-only-10** (new-draft, score 0, ignored_after_review) [v6ops]: [IPv6 Terminology Definitions](https://datatracker.ietf.org/doc/draft-ietf-v6ops-ipv6-only/) — This document defines the terminology regarding the usage of
   expressions such as "IPv6-Only" and "IPv6-Mostly", in order to avoid
   confusions when using them in IETF and other documents.  In
   particular, a goal is to provide a reference that describes the
   actual "IPv6-Only" functionality being used natively in a given
   scope, not the installed protocol stack support.
- **draft-jabley-regext-allowable-dnssec-parameters-02** (new-draft, score 0, ignored_after_review) [none]: [Acceptance of DNSSEC Parameters in EPP](https://datatracker.ietf.org/doc/draft-jabley-regext-allowable-dnssec-parameters/) — The Extensible Provisioning Protocol (EPP) is used to submit DNSSEC
   parameters for domain names to domain name registries.  Registries
   and registrars often restrict the values they accept, and those
   restrictions vary from registry to registry.  The resulting
   uncertainty makes it difficult for DNS operators to adopt new
   algorithms.  This document recommends that registries and registrars
   base their acceptance policies on the IANA registries for DNSSEC
   algorithms and digest types, and distinguishes between values that
   can be accepted without any local implementation, which are to be
   accepted unless denied, and values that require the registry to
   implement something first, which may be rejected until it has done
   so.  It also describes how this policy relates to existing
   recommendations for CDS and CDNSKEY processing.
- **draft-jones-cryptric-01** (new-draft, score 0, ignored_after_review) [none]: [Cryptric: A Post-Quantum Cryptographic Metric for Detached Evidence Handoffs](https://datatracker.ietf.org/doc/draft-jones-cryptric/) — Cryptric defines a metering and settlement profile for detached
   cryptographic evidence delivery.  It separates customer-declared
   source coverage, provider cryptographic work, completed delivery
   obligations, and retained evidence.  An independent reader can derive
   a bill from the authorized order, tariff, and accepted ledger events.
- **draft-jones-cryptric-ccuv-00** (new-draft, score 0, ignored_after_review) [none]: [Cryptric Compute Unit Velocity for Detached Evidence Handoffs](https://datatracker.ietf.org/doc/draft-jones-cryptric-ccuv/) — A recipient can verify a detached evidence handoff by checking the
   exact manifest, the signatures that cover it, and the recipient's
   acceptance policy.  During an Ed25519-to-ML-DSA-87 transition,
   separate envelopes can preserve the same manifest.  This document
   defines a reproducible way to report the rate at which a provider
   completes the cryptographic operations in that workflow, alongside
   technical acceptance and latency.
- **draft-kaizer-dnsop-ml-dsa-mtl-dnssec-07** (new-draft, score 0, ignored_after_review) [none]: [Module-Lattice-Based Signatures with Merkle Tree Ladders (MTL-ML-DSA) for DNSSEC](https://datatracker.ietf.org/doc/draft-kaizer-dnsop-ml-dsa-mtl-dnssec/) — This document describes how to apply the Module-Lattice-Based Digital
   Signature Algorithm (ML-DSA) and Merkle Tree Ladders (MTL) as a
   conservative post-quantum cryptographic algorithm for DNS Security
   Extensions (DNSSEC).  This combination is referred to as the MTL-ML-
   DSA Signature scheme.  This document describes how to specify MTL-ML-
   DSA keys and signatures in DNSSEC, specifically for ML-DSA-44 with
   SHAKE-128.
- **draft-kousidis-lamps-x509-slhdsa-fewsigs-00** (new-draft, score 0, ignored_after_review) [none]: [Internet X.509 Public Key Infrastructure: Algorithm Identifiers for SLH-DSA with a Limited Number of Signatures (SLH-DSA-FEW)](https://datatracker.ietf.org/doc/draft-kousidis-lamps-x509-slhdsa-fewsigs/) — RFC 9909 specifies the conventions for using the Stateless Hash-Based
   Digital Signature Algorithm (SLH-DSA) in the X.509 Public Key
   Infrastructure.  NIST SP 800-230 adds six SLH-DSA parameter sets that
   are restricted to at most 2^24 signatures per signing key.  The
   security of these parameters depends on adhering to this limit.  This
   document specifies the algorithm identifiers for these parameter sets
   in X.509 and updates RFC 9909 to address the much lower signature
   limit.
- **draft-li-sardma-udp-00** (new-draft, score 0, ignored_after_review) [none]: [Semantic-Aware and Precision-Adaptive RDMA over UDP (SA-RDMA)](https://datatracker.ietf.org/doc/draft-li-sardma-udp/) — Existing RDMA transports treat remote memory as untyped byte ranges.
   In distributed machine learning (ML) workloads--particularly Mixture-
   of-Experts (MoE) all-to-all dispatch and gradient synchronization--
   this lack of payload context forces lossless fabrics to stall on
   link-layer flow control during transient incast and wastes wire
   capacity transmitting zero-valued blocks.

   This document specifies Semantic-Aware and Precision-Adaptive RDMA
   over UDP (SA-RDMA), an experimental datagram encapsulation for tensor
   transfers.  Each packet carries its own element offset, data type,
   optional sparsity bitmask, and per-block scaling exponents.  When IP
   ECN marks indicate queue buildup, the sender can step down wire
   precision (e.g., from BF16 to FP8) to shed offered load before
   falling back to standard UDP rate backoff.
- **draft-liu-lamps-cert-dependency-recovery-02** (new-draft, score 0, ignored_after_review) [none]: [An X.509 Extension for RFC 9883 Key-Establishment Certificate Dependencies](https://datatracker.ietf.org/doc/draft-liu-lamps-cert-dependency-recovery/) — RFC 9883 defines a signed statement that can be used instead of
   technical proof of possession when enrolling a key-establishment
   certificate.  It recommends that a CA revoking a compromised
   statement-signing certificate also revoke the key-establishment
   certificates obtained with statements signed by that certificate.
   The issued key-establishment certificate does not itself carry the
   statement-signing certificate reference.  This document defines a
   non-critical X.509 certificate extension that records that reference,
   allowing an issuer or other party that has the certificate to
   identify this historical enrollment dependency.  The extension
   represents only this use of RFC 9883; it does not encode general
   issuance evidence, such as domain-control validation.  It does not
   change certification path validation, certificate status processing,
   or the authority to revoke a certificate.
- **draft-liu-opsawg-ipfix-igp-algo-04** (new-draft, score 0, ignored_after_review) [none]: [Export of IGP Algorithm Information in IPFIX](https://datatracker.ietf.org/doc/draft-liu-opsawg-ipfix-igp-algo/) — This document introduces a new IPFIX information element (IE) to
   identify the IGP Algorithm associated with the forwarding entry used
   for an observed packet.
- **draft-lopez-lake-rekey-00** (new-draft, score 0, ignored_after_review) [none]: [Re-keying Mechanism for LAKE](https://datatracker.ietf.org/doc/draft-lopez-lake-rekey/) — LAKE is a lightweight authenticated key exchange protocol designed
   for constrained environments.  This document specifies LAKE-Rekey, a
   mechanism for refreshing the keying material established by a LAKE
   exchange without performing another full LAKE exchange.  LAKE-Rekey
   uses two consecutive protected additional messages to exchange either
   fresh ephemeral Diffie-Hellman public keys or fresh nonces, from
   which updated keying material is derived.  The DH-based variant
   introduces a new shared secret into the key update, while the nonce-
   based variant avoids public-key operations.  Multiple successive
   rekeying exchanges can be performed during the lifetime of an
   established LAKE session.
- **draft-lou-rtgwg-sinc-05** (new-draft, score 0, ignored_after_review) [none]: [Signaling In-Network Computing operations (SINC)](https://datatracker.ietf.org/doc/draft-lou-rtgwg-sinc/) — This memo introduces "Signaling In-Network Computing operations"
   (SINC), a mechanism to enable signaling in-network computing
   operations on data packets in specific scenarios like NetReduce,
   NetDistributedLock, NetSequencer, etc.  In particular, this solution
   allows to flexibly communicate computational parameters, to be used
   in conjunction with the payload, to in-network SINC-enabled devices
   in order to perform computing operations.
- **draft-malakar-pamp-ble-00** (new-draft, score 0, ignored_after_review) [none]: [Private Asynchronous Messaging Protocol (PAMP) over Bluetooth LE](https://datatracker.ietf.org/doc/draft-malakar-pamp-ble/) — This document defines the Bluetooth LE binding of the Private
   Asynchronous Messaging Protocol (PAMP).  BLE is the in-person bearer:
   no infrastructure, no account, no internet.  It carries envelopes in
   182-byte frames, rekeys every 8 messages and shapes traffic at the
   reduced level.  It carries device pairing in person.
- **draft-malakar-pamp-calls-00** (new-draft, score 0, ignored_after_review) [none]: [PAMP Calls](https://datatracker.ietf.org/doc/draft-malakar-pamp-calls/) — This document defines calls in the Private Asynchronous Messaging
   Protocol (PAMP).  Media is protected by PAMP media frames, keyed from
   the room exporter for rooms and from a ratchet export for 1:1
   conversations; SFrame remains as the interop profile for WebRTC-
   native clients, keyed from the same root.  Signalling travels inside
   the encrypted session.  The document carries confidentiality for
   media.
- **draft-malakar-pamp-content-00** (new-draft, score 0, ignored_after_review) [none]: [PAMP Messages and Content Types](https://datatracker.ietf.org/doc/draft-malakar-pamp-content/) — This document defines the message content types of the Private
   Asynchronous Messaging Protocol (PAMP).  It fixes the set of content
   types, their CDDL (Concise Data Definition Language) schemas and
   their semantics: text, attachment, reaction, reply, edit, withdraw,
   poll, vote, sticker, view-once, receipts and abuse reports, and the
   thread and disappearing-message fields.  It also defines typing and
   read state, which travel inside the encrypted session.  Every content
   type is a CBOR map and the schemas are normative.
- **draft-malakar-pamp-direct-00** (new-draft, score 0, ignored_after_review) [none]: [Private Asynchronous Messaging Protocol (PAMP): the Direct Channel](https://datatracker.ietf.org/doc/draft-malakar-pamp-direct/) — This document defines the native transport of the Private
   Asynchronous Messaging Protocol (PAMP): the direct channel.  The
   channel is two messages, authenticates the home by its pinned
   composite key, negotiates nothing, and contains no names and no
   certificates.  It exists because the inherited transport stack (TLS
   with X.509 certificates, Encrypted Client Hello and ALPN) solves
   problems PAMP does not have and creates problems PAMP must then work
   around.  The HTTPS and TLS binding remains, unchanged, as a
   camouflage profile: a censored path is not distinguishable from
   ordinary web traffic, and that cover is the reason to carry two
   transports.
- **draft-malakar-pamp-envelopefile-00** (new-draft, score 0, ignored_after_review) [none]: [Private Asynchronous Messaging Protocol (PAMP) over Envelope Files](https://datatracker.ietf.org/doc/draft-malakar-pamp-envelopefile/) — This document defines the envelope-file binding of the Private
   Asynchronous Messaging Protocol (PAMP).  An envelope file is a single
   sealed envelope, or a small batch of them, carried on removable media
   or any file transfer channel.  It is the bearer that needs no
   network.  It carries first contact.
- **draft-malakar-pamp-groups-00** (new-draft, score 0, ignored_after_review) [none]: [Private Asynchronous Messaging Protocol (PAMP): the Epoch Tree](https://datatracker.ietf.org/doc/draft-malakar-pamp-groups/) — This document defines the native group key agreement of the Private
   Asynchronous Messaging Protocol (PAMP): the epoch tree.  Members
   occupy the leaves of a padded binary tree whose every node holds a
   hybrid post-quantum key pair; a commit rotates a member's path with a
   ladder of hashed secrets, delivers it with hybrid KEM wraps to the
   copath (one per level in a full tree), and derives the epoch secret
   at the root.  Commits authenticate under the room's profile (a
   composite signature, or a deniable epoch MAC), and the delivery
   service stores the tree as opaque, shaped blobs.  MLS remains as an
   interop profile with a mapping and a bridge: deployed MLS clients can
   join a bridged room and get MLS semantics, which is less than PAMP
   semantics.  The native tree is normative; MLS is not the foundation.
- **draft-malakar-pamp-https-00** (new-draft, score 0, ignored_after_review) [none]: [PAMP over HTTPS](https://datatracker.ietf.org/doc/draft-malakar-pamp-https/) — This document defines the HTTPS binding of the Private Asynchronous
   Messaging Protocol (PAMP).  It maps the abstract bearer interface and
   the relay operations to HTTP requests and responses, defines the per-
   operation paths, the request and response bodies, the bearer tokens
   and the error encoding.  It is one of the normative bearer bindings.
- **draft-malakar-pamp-lora-00** (new-draft, score 0, ignored_after_review) [none]: [Private Asynchronous Messaging Protocol (PAMP) over LoRa](https://datatracker.ietf.org/doc/draft-malakar-pamp-lora/) — This document defines the LoRa binding of the Private Asynchronous
   Messaging Protocol (PAMP).  LoRa is the long-range, low-bandwidth
   bearer: it reaches kilometres on milliwatts, at the cost of bytes and
   duty cycle.  It carries envelopes in frames of 51 to 222 bytes,
   rekeys every 64 messages and shapes traffic at the minimal level.  It
   carries no first contact: a session must exist before a LoRa link is
   useful.
- **draft-malakar-pamp-onion-00** (new-draft, score 0, ignored_after_review) [none]: [Private Asynchronous Messaging Protocol (PAMP): Onion Deposits](https://datatracker.ietf.org/doc/draft-malakar-pamp-onion/) — This document defines onion-wrapped deposits for the Private
   Asynchronous Messaging Protocol (PAMP).  Because a deposit is one-way
   store-and-forward, the onion needs no circuits, no negotiation and no
   session state: each layer is a hybrid post-quantum KEM wrap around
   the next, each hop peels one layer and forwards, and nothing at any
   hop persists.  There is no reply path: an onion deposit trades the
   home's signed receipt for hiding the sender's address.  Tor remains
   an optional profile: the last leg MAY ride a Tor circuit, and a
   client MAY send the whole deposit inside a Tor circuit where one
   exists.  The native design exists for where Tor cannot go: bearers
   that carry store-and-forward bytes, not interactive TCP.
- **draft-malakar-pamp-performance-00** (new-draft, score 0, ignored_after_review) [none]: [Private Asynchronous Messaging Protocol (PAMP): Performance](https://datatracker.ietf.org/doc/draft-malakar-pamp-performance/) — The guarantees of the Private Asynchronous Messaging Protocol (PAMP)
   cost bytes and cycles: hybrid post-quantum wraps, padded envelopes,
   two-home delivery, cover traffic and proof chains all cost the
   protocol's users.  This document lists those costs and reduces the
   ones that buy nothing.  One rule governs every mechanism here: no
   mechanism may weaken any row of the security property catalogue.  A
   mechanism that trades a property away is rejected regardless of its
   gain.  Four performance properties join the catalogue as normative,
   measurable rows.
- **draft-malakar-pamp-properties-00** (new-draft, score 0, ignored_after_review) [none]: [Private Asynchronous Messaging Protocol (PAMP): Security Properties and Formal Verification](https://datatracker.ietf.org/doc/draft-malakar-pamp-properties/) — This document is the normative catalogue of the security properties
   of the Private Asynchronous Messaging Protocol (PAMP).  Every
   property used anywhere in the PAMP document set is defined here
   exactly once, with a precise statement, the adversary class it
   addresses, the proof tool, the named artifact, and the honest limits
   of the claim.  The document also defines the composite adversaries
   the proofs are expected to use, the verification program that turns
   properties into evidence, and what a proof here does and does not
   mean.  At the time of this draft every row is "target" status: the
   statement exists, and no artifact that establishes it does.
- **draft-malakar-pamp-relay-00** (new-draft, score 0, ignored_after_review) [none]: [PAMP Relay Protocol](https://datatracker.ietf.org/doc/draft-malakar-pamp-relay/) — This document defines the relay protocol of the Private Asynchronous
   Messaging Protocol (PAMP).  A relay is a home: it stores sealed
   envelopes under a mailbox token and serves them to devices that hold
   the matching capability.  It defines the abstract bearer interface,
   the relay operations, the mailbox token and delivery capability, the
   two-home redundancy, the exposed and deviating home, and the error
   vocabulary.  It carries META-1, META-3, AVAIL-1, AVAIL-2, REPL-1,
   SEIZ-1, DELAY-1, CANARY-1 and PROBE-1.
- **draft-malakar-pamp-rooms-00** (new-draft, score 0, ignored_after_review) [none]: [PAMP Rooms and Channels](https://datatracker.ietf.org/doc/draft-malakar-pamp-rooms/) — This document defines rooms and channels in the Private Asynchronous
   Messaging Protocol (PAMP).  A room is a group on the epoch tree of
   the groups document, with a MAC-only application profile as the
   default and a signed profile as the alternative, and an MLS
   (Messaging Layer Security) interop profile through which deployed MLS
   clients can join a bridged room; only a room on the signed profile
   can be bridged.  Membership is hidden from the delivery service.  A
   channel is a broadcast with signed posts.  The document carries ROOM-
   1, ROOM-2, ROOM-3, ROOM-4, META-2 and DENY-2.
- **draft-malakar-pamp-shaping-00** (new-draft, score 0, ignored_after_review) [none]: [PAMP Traffic Shaping and Transports](https://datatracker.ietf.org/doc/draft-malakar-pamp-shaping/) — This document defines traffic shaping and censorship-resistant
   transports in the Private Asynchronous Messaging Protocol (PAMP).  It
   fixes the shaping profiles, the bucket tables for size and time, the
   pluggable transport interface and the built-in onion, proxy and VPN
   options.  It carries META-3 and CENS-1.
- **draft-malakar-pamp-stillcode-00** (new-draft, score 0, ignored_after_review) [none]: [Stillcode: Circular Codes for PAMP Pairing](https://datatracker.ietf.org/doc/draft-malakar-pamp-stillcode/) — This document is informative.  It describes Stillcode, the circular
   scannable code that Stillpost clients may use instead of a QR code to
   move short values through a camera, and states how PAMP's address
   hint and pairing payload are carried in it.  Stillcode has two
   layouts: version 1 carries up to 36 payload bytes and version 2 up to
   82, which holds PAMP's pairing payload.  The code is a carrier for
   bytes; the bytes are defined by the core and locator documents.
- **draft-malakar-pamp-threshold-00** (new-draft, score 0, ignored_after_review) [none]: [Private Asynchronous Messaging Protocol (PAMP): Threshold Custody](https://datatracker.ietf.org/doc/draft-malakar-pamp-threshold/) — This document defines optional threshold custody for the Private
   Asynchronous Messaging Protocol (PAMP), in two directions.  Root
   custody: the recovery phrase entropy is split into n shards so that
   no single custodian, however coerced, can restore an account.  Home
   custody: a home's signing key is split into shares at creation and
   not stored whole afterwards, so no single seized operator can forge a
   receipt, sign a seizure disclosure, or keep a canary alive.  Losing
   custodians degrades a home to a visible outage, which clients detect
   through the canary and answer with migration.  Both modes have stated
   limits, and both are profile choices, not requirements.
- **draft-marenamat-grow-scrub-bgp-origin-00** (new-draft, score 0, ignored_after_review) [none]: [Scrubbing BGP ORIGIN Attribute](https://datatracker.ietf.org/doc/draft-marenamat-grow-scrub-bgp-origin/) — The ORIGIN attribute no longer serves its original purpose on the
   Internet.  Yet, the BGP ORIGIN attribute has high priority in the
   best route selection algorithm, right after the AS_PATH length, and
   it is being used inconsistently over the Internet to manipulate the
   route preference.

   This document updates RFC 4271 by proposing new operational guidance
   around the ORIGIN attribute to better align with the BGP and Internet
   we have today.
- **draft-meunier-leak-crypto-key-00** (new-draft, score 0, ignored_after_review) [none]: [From API Keys to HTTP Message Signatures](https://datatracker.ietf.org/doc/draft-meunier-leak-crypto-key/) — This document describes how a client can use an existing API key to
   register the URL of its public keys.  The client then signs HTTP
   requests with its own private key.  The origin retires the API key.
- **draft-meunier-leak-rotation-00** (new-draft, score 0, ignored_after_review) [none]: [API Key Rotation over HTTP](https://datatracker.ietf.org/doc/draft-meunier-leak-rotation/) — This document describes how a client can rotate an API key before it
   expires.  In an ordinary API response, the origin tells the client
   when the key expires and where to ask for a replacement.
- **draft-mitchell-intarea-rfc5837bis-03** (new-draft, score 0, ignored_after_review) [none]: [Extending ICMP for Interface and Next-Hop Identification](https://datatracker.ietf.org/doc/draft-mitchell-intarea-rfc5837bis/) — This memo defines data structures that can be appended to selected
   ICMP messages.  The ICMP extensions defined herein can be used to
   identify any combination of the following: the IP interface upon
   which a datagram arrived, the sub-IP component of an IP interface
   upon which a datagram arrived, the IP interface through which the
   datagram would have been forwarded had it been forwardable, the sub-
   IP component of an IP interface through which the datagram would have
   been forwarded had it been forwardable, and the IP next hop to which
   the datagram would have been forwarded (including an IPv6 next hop
   for an IPv4 eliciting datagram).

   Devices can use this ICMP extension to identify interfaces and their
   components by any combination of the following: ifIndex, IPv4
   address, IPv6 address, name, and MTU.  ICMP-aware devices can use
   these extensions to identify both numbered and unnumbered interfaces.

   This document obsoletes RFC 5837.  To preserve backward compatibility
   with legacy implementations, it retains the wire format and roles of
   the original Interface Information Object (Class-Num 2) from RFC 5837
   (relaxing only the address-family restriction on the IP next-hop role
   to permit an IPv6 next hop for an IPv4 eliciting datagram), and
   introduces a new Extended Interface Information Object to accommodate
   new interface roles.
- **draft-montero-uto-04** (new-draft, score 0, ignored_after_review) [none]: [Unified Transition Overlay (UTO): A Stateless Cross-Version Transition Mechanism for IPv4/IPv6](https://datatracker.ietf.org/doc/draft-montero-uto/) — This document specifies Unified Transition Overlay (UTO), a stateless
   encapsulation-plus-translation mechanism that enables bidirectional
   communication between IPv4-only and IPv6-only hosts across a transit
   network whose forwarding plane uses the opposite IP version.  UTO
   carries the native source and destination addresses of the
   communicating hosts in a compact, variable-length overlay header.
   The original packet is tunneled between UTO-Gateways (UGWs) across
   the transit network and is converted to the destination's address
   family by a single stateless header translation performed at the
   egress UGW.  The ingress UGW decides the address mapping once and
   signals its result to the egress UGW in the UTO header; return
   traffic is not encapsulated and is translated back by the UGW that
   serves the original sender.  UTO requires no DNS64, no per-flow state
   in the IPv4-to-IPv6 direction, and no changes to backbone routers or
   end-host stacks; in the IPv6-to-IPv4 direction it is stateless only
   when the IPv6 sources are drawn from a 1:1-mapped range.  The transit
   network forwards only pure IPv4 or pure IPv6 packets.
- **draft-morrison-ywing-02** (new-draft, score 0, ignored_after_review) [none]: [Y-Wing: A Three-Family Hybrid Sealed Box](https://datatracker.ietf.org/doc/draft-morrison-ywing/) — Data encrypted today can be recorded today and decrypted once any
   algorithm protecting it is broken.  Some data must stay secret for
   longer than anyone can vouch for a single family of mathematics.

   This document specifies Y-Wing, a sealed box that encrypts one
   message to one recipient under three key encapsulations from three
   unrelated families at once: X25519 (elliptic curves), ML-KEM-1024
   (module lattices) and HQC-5 (quasi-cyclic codes in the Hamming
   metric).  The three shared secrets, every ciphertext and every public
   key, the two post-quantum keys by their digests, are hashed with
   SHA3-256, under a fixed label, into one content key.  That key seals
   the message with XChaCha20-Poly1305.  With SHA3-256 modelled as a
   random oracle, the content key stays secret while any one of the
   three shared secrets stays unknown.  The document describes the
   construction exactly as a running implementation builds it, byte for
   byte, and states what its security argument covers and what it does
   not.

   A second construction, led by the octet 0x05, replaces X25519 with
   NIST P-384 and takes an application context.  It is specified beside
   the first, and the first stays fully specified.
- **draft-nadaud-crypto-declaration-00** (new-draft, score 0, ignored_after_review) [none]: [A Well-Known Location for Signed Declarations of Cryptographic Lifetimes](https://datatracker.ietf.org/doc/draft-nadaud-crypto-declaration/) — This document defines a JSON document, published at a well-known URI,
   in which the operator of a site declares how long the data it
   protects must remain confidential, which deadlines for retiring
   classical cryptography it works to, and which keys sign the reports
   it publishes about its own cryptography.  The declaration is signed
   twice, with Ed25519 and with ML-DSA-65, over a canonical form of the
   whole document, and the signing keys are bound to the domain by a
   DNSSEC-signed record.  A reader can thus learn, without trusting the
   web server alone, what a site had committed to and since when.
- **draft-pesce-ndas-js8-00** (new-draft, score 0, ignored_after_review) [none]: [Transmission of IPv4 Datagrams over the JS8 Digital Mode](https://datatracker.ietf.org/doc/draft-pesce-ndas-js8/) — This document specifies the transmission of IPv4 datagrams over JS8,
   the eight-tone frequency-shift-keyed mode derived from FT8 and
   implemented by the JS8Call application.  It reuses the Narrowband
   Datagram Adaptation Sublayer (NDAS) specified in the companion Morse
   document and adds the JS8-specific segmentation, slot discipline, and
   encoding needed to carry NDAS Protocol Data Units in JS8 frames.  Two
   profiles are defined: one operating through the application
   programming interface of an unmodified JS8Call installation, which
   trades throughput for immediate deployability, and one operating
   directly on the JS8 physical layer, which carries 72 bits per frame.
   Usable throughput is 2.1 to 16 bit/s while transmitting in every
   slot, or half that, 1.1 to 8 bit/s, in each direction of a link,
   depending on the JS8 speed selected.  Particular attention is given
   to JS8's dependence on a shared time reference, which is the
   principal operational hazard in exactly the scenarios that motivate
   this work.
- **draft-pesce-ndas-jtty-00** (new-draft, score 0, ignored_after_review) [none]: [Transmission of IPv4 Datagrams over the JTTY Digital Mode](https://datatracker.ietf.org/doc/draft-pesce-ndas-jtty/) — This document specifies the transmission of IPv4 datagrams over JTTY,
   the non-slotted four-tone Gaussian frequency-shift-keyed mode
   introduced in WSJT-X 3.2.  It reuses the Narrowband Datagram
   Adaptation Sublayer (NDAS) specified in the companion Morse document
   and adds the JTTY-specific frame mapping.  Of the three bearers in
   this document set JTTY is the fastest, delivering 15.89 bit/s in its
   native profile, and it shares with Morse the property of requiring no
   shared time reference, which is the decisive advantage in the
   scenarios that motivate this work.  The specification exploits two
   features of JTTY that fit datagram carriage unusually well: its six-
   bit text atom is a full sixty-four-entry code space, so thirty bits
   per frame are carried with no escaping, and its end-of-message bit
   delimits a transmission, so no segmentation header is needed at all.
- **draft-pesce-ndas-morse-00** (new-draft, score 0, ignored_after_review) [none]: [Transmission of IPv4 Datagrams over International Morse Code](https://datatracker.ietf.org/doc/draft-pesce-ndas-morse/) — This document specifies the Narrowband Datagram Adaptation Sublayer
   (NDAS), a link-layer adaptation for carrying IPv4 datagrams over
   radio bearers whose usable throughput is on the order of a few bits
   per second, and specifies the mapping of NDAS onto International
   Morse code as defined in ITU-R Recommendation M.1677-1.  The mapping
   is intended for use on amateur radio allocations where Morse
   telegraphy remains an authorized emission, where propagation supports
   intercontinental paths at transmitter powers of a few watts, and
   where no terrestrial infrastructure is available.  Two companion
   documents map the same adaptation sublayer onto the JS8 and JTTY
   digital modes.  Unlike earlier work on unconventional bearers, this
   specification is intended to be implemented and operated.
- **draft-prz-lsr-ash-packets-10** (new-draft, score 0, ignored_after_review) [none]: [IS-IS Aggregated SNP Hash Packets](https://datatracker.ietf.org/doc/draft-prz-lsr-ash-packets/) — The document presents an optional new type of database
   synchronization packet called an Aggregated SNP Hash (ASH).  When
   feasible, it compresses traditional SNP exchanges into a dynamic
   Merkle tree-like structure, which speeds up synchronization of large
   databases and adjacency numbers while reducing the load from regular
   CSNP exchanges during normal operation.  Just like CSNPs and PSNPs,
   ASH packets come in two flavors, called Complete ASH (CASH) and
   Partial ASH (PASH).  ASH also provides a graceful restart
   architecture that addresses scaling limitations by distributing
   recovery work among helpers under the restarting router's
   orchestration.
- **draft-selvaraj-portableweb-format-03** (new-draft, score 0, ignored_after_review) [none]: [Portable Web Content Format (PortableWeb): Container and Manifest for Portable Web Application Documents](https://datatracker.ietf.org/doc/draft-selvaraj-portableweb-format/) — This document defines the Portable Web Content Format (PortableWeb),
   a file format for packaging interactive web content, including HTML,
   CSS, JavaScript, and associated media, into a single self-contained,
   portable file.  A PortableWeb bundle (.pweb file) can be saved,
   copied, shared, and opened on any platform, entirely offline, without
   a web server and without requiring a server-hosted Web origin.

   A bundle is a portable web application document: one file that is
   both an application and a document, which a user keeps, copies, and
   shares and which may carry the data its user created.  Its user's
   data is saved inside the file; other state stays on the user's
   device.

   This document defines the container format, the manifest schema, the
   storage of user data within a bundle, and the declaration of
   permissions, at format version 0.2.
- **draft-sharma-moq-trace-context-01** (new-draft, score 0, ignored_after_review) [none]: [Trace Context Propagation for Media over QUIC Transport](https://datatracker.ietf.org/doc/draft-sharma-moq-trace-context/) — This document defines extensions for propagating W3C Trace Context in
   Media over QUIC Transport (MOQT).  Session tracing carries context in
   SETUP.  Request tracing carries context on SUBSCRIBE and FETCH.
   Object delivery tracing carries context on selected Objects delivered
   for either request.
- **draft-sholokhov-sdmlink-00** (new-draft, score 0, ignored_after_review) [none]: [SDM-Link: Isochronous Network Transport Protocol for Bit-Exact PCM and 1-Bit Sigma-Delta Modulated (DSD) Audio](https://datatracker.ietf.org/doc/draft-sholokhov-sdmlink/) — This document specifies SDM-Link (version 1), a lightweight
   application-layer network transport protocol for streaming pre-
   decoded Linear Pulse-Code Modulation (PCM) and raw 1-bit Sigma-Delta
   Modulated / Direct Stream Digital (DSD) audio frames from a compute
   host to a dedicated network-attached digital audio endpoint.

   Unlike network-clocked studio audio protocols that require Precision
   Time Protocol (PTP) synchronization or Asynchronous Sample Rate
   Conversion (ASRC), SDM-Link treats the asynchronous local oscillator
   of the receiving Digital-to- Analog Converter (DAC) as the sole
   master clock.  SDM-Link combines a persistent TCP control channel --
   used for session negotiation, 20 Hz buffer-fill telemetry beacons
   (SACK) driving a smooth Proportional-Integral PLL pacer, selective
   Automatic Repeat Request (NACK), in-band gapless stream
   reconfiguration ("SDMR"), zero-DC DAC clock retention ("SDMH"), and
   optional end-to-end bit- exact DMA stream verification ("SDMV") --
   with an unfragmented, MTU-locked Isochronous UDP data plane (1360
   octets per datagram) tagged with DSCP EF (0xB8) and compatible with
   hardware NIC launch-time scheduling (IEEE 802.1Qbv / Linux
   SO_TXTIME).
- **draft-smyslov-ipsecme-ikev2-psp-03** (new-draft, score 0, ignored_after_review) [none]: [Using the Internet Key Exchange Protocol Version 2 (IKEv2) for PSP Key Management](https://datatracker.ietf.org/doc/draft-smyslov-ipsecme-ikev2-psp/) — This document specifies how the Internet Key Exchange Version 2
   (IKEv2) protocol can be used for supplying keys for the PSP Security
   Protocol (PSP).
- **draft-templin-6man-aero-omni-amen-24** (new-draft, score 0, ignored_after_review) [none]: [AERO/OMNI Base Specification Amendments (Volume 1)](https://datatracker.ietf.org/doc/draft-templin-6man-aero-omni-amen/) — The Automatic Extended Route Optimization (AERO) and Overlay
   Multilink Network (OMNI) Interface functional specifications have
   reached a level of maturity ready for advancement in the RFC
   publication process.  Updates to the base specifications are
   documented in this first amendment and any additional future
   amendments as necessary.
- **draft-thain-routing-protocols-00** (new-draft, score 0, ignored_after_review) [none]: [IPv8 Routing Protocols: BGP8, BGP8x, IBGP8, OSPF8, IS-IS8](https://datatracker.ietf.org/doc/draft-thain-routing-protocols/) — This document specifies the routing protocols of Internet Protocol
   Version 8 (IPv8) [IPV8].  They are the existing protocols carrying
   IPv8 reachability, not new ones, and they are released in two phases.

   BGP8 is BGP-4 [RFC4271] carrying IPv8 reachability and nothing else:
   VPNv4 [RFC4364] by default, with the Route Number carried as a VRF
   with route distinguisher and route target <RN>:65535; the IPv8
   address family as multiprotocol NLRI [RFC4760] only where both peers
   negotiate it; and the asn-ibgp-path BGP large community [RFC8092] for
   public Route Numbers with unique Local Addresses over plain BGP4.
   IBGP8, OSPF8 and IS-IS8 carry IPv8 reachability inside an autonomous
   system, OSPF8 in an opaque LSA [RFC5250] and IS-IS8 in a TLV that
   unupgraded routers flood without reading.  Route origins are
   validated against the RPKI.

   BGP8x is BGP8 with two extensions, negotiated separately and released
   later: the Cost Factor (CF), an end-to-end path metric measured from
   TCP session telemetry, and Sun Tzu, which verifies the Cost Factor a
   neighbour advertises against local measurement.  Nothing in BGP8
   depends on BGP8x.
- **draft-tokita-ntp-era-handling-01** (new-draft, score 0, ignored_after_review) [none]: [NTP Era Estimation and the 2036 Rollover: Guidance for Implementers and Operators](https://datatracker.ietf.org/doc/draft-tokita-ntp-era-handling/) — The Network Time Protocol (NTP) timestamp format carries a 32-bit
   seconds field counted from 1 January 1900.  This field wraps on 7
   February 2036 at 06:28:16 UTC, at the end of "era 0".  The era number
   is not exchanged in the protocol.  RFC 5905 notes that eras "can be
   derived from external means, such as the filesystem or dedicated
   hardware", but it gives no procedure for deciding the era of a
   timestamp received on the wire, and the simpler convention that RFC
   4330 described for this purpose was not carried forward.  As a
   result, implementations differ: some estimate the era correctly, some
   assume era 0, and some reject the roughly 136-year offset that a
   rollover produces in the same way they would reject a fault or an
   attack.

   This document gives concrete guidance: a reference-based era
   estimation procedure for clients and servers, rules for the cold-
   start case (a device that boots after the rollover with an unset or
   default clock, which is common in embedded equipment without a
   battery-backed real-time clock), a test method based on serving era-
   boundary timestamps from a configurable virtual-clock NTP server, and
   operational guidance for inventories and monitoring.  The guidance is
   addressed to the installed base of NTPv4 and SNTP implementations,
   which will remain in service across the 2036 rollover regardless of
   the progress of any successor protocol version.
- **draft-toutain-core-restconf-coreconf-gateway-00** (new-draft, score 0, ignored_after_review) [none]: [A RESTCONF/CORECONF Gateway](https://datatracker.ietf.org/doc/draft-toutain-core-restconf-coreconf-gateway/) — This document describes a gateway between RESTCONF and CORECONF.  The
   gateway is a simple proxy that converts the RESTCONF requests into
   CORECONF FETCH and iPATCH requests, so that constrained devices can
   be managed with RESTCONF tools.
- **draft-toutain-schc-coreconf-management-03** (new-draft, score 0, ignored_after_review) [none]: [CORECONF Rule management for SCHC](https://datatracker.ietf.org/doc/draft-toutain-schc-coreconf-management/) — This document describes how CORECONF can be applied to SCHC for
   context and rule set management between endpoints.  It also defines a
   YANG module with an RPC to duplicate an existing Rule and apply some
   modifications, and an RPC to reset the Set of Rules to its initial
   content.
- **draft-toutain-schc-rule-action-00** (new-draft, score 0, ignored_after_review) [none]: [Actions for Static Context Header Compression (SCHC) Rules](https://datatracker.ietf.org/doc/draft-toutain-schc-rule-action/) — In the SCHC framework, selecting a compression Rule triggers the
   compression of the packet, and the best compression result is sent to
   the other end.  This document introduces the Rule Action, which
   extends this behavior: after the matching phase, when a Rule is
   selected, the packet is handed over to a local process named by the
   Action.  Depending on the Action, the compression is either stopped,
   or continues and the SCHC Packet is still sent.  An Action can be
   used to answer on behalf of a Device, for instance a ping proxy where
   the SCHC Core answers ICMPv6 Echo Requests, or to trigger Rule
   management functions.
- **draft-tudor-asdf-proxy-privacy-01** (new-draft, score 0, ignored_after_review) [none]: [Enhanced privacy for SDF proxy operations](https://datatracker.ietf.org/doc/draft-tudor-asdf-proxy-privacy/) — The Semantic Definition Format (SDF) enables ecosystem-independent
   descriptions of IoT device interaction capabilities.  When a proxy
   mediates communication between applications and devices, it requires
   SDF definitions and ecosystem-specific mappings for translation.
   These definitions may contain privacy-sensitive information about
   devices and their interactions.  This document defines an SDF
   extension for marking sensitive definitions and specifies mechanisms
   for generating privacy-preserving SDF documents that enable proxy
   operation without exposing sensitive information.
- **draft-usama-tls-1-2-deprecated-00** (new-draft, score 0, ignored_after_review) [none]: [TLS 1.2 is Deprecated](https://datatracker.ietf.org/doc/draft-usama-tls-1-2-deprecated/) — Following up on the decision not to add post-quantum support for TLS
   1.2 (RFC9851) and based on the recent cryptanalytic advancements, the
   use of TLS 1.2 is deprecated.
- **draft-young-md-query-26** (new-draft, score 0, ignored_after_review) [none]: [Metadata Query Protocol](https://datatracker.ietf.org/doc/draft-young-md-query/) — This document defines a simple protocol for retrieving metadata about
   named entities, or named collections of entities.  The goal of the
   protocol is to profile various aspects of HTTP to allow requesters to
   rely on certain, rigorously defined, behaviour.

   This document is a product of the Research and Education Federations
   (REFEDS) Working Group process.
- **draft-young-md-query-saml-26** (new-draft, score 0, ignored_after_review) [none]: [SAML Profile for the Metadata Query Protocol](https://datatracker.ietf.org/doc/draft-young-md-query-saml/) — This document profiles the Metadata Query Protocol for use with SAML
   metadata.

   This document is a product of the Research and Education Federations
   (REFEDS) Working Group process.

Editorial Note (To be removed by RFC Editor before publication)

   Discussion of this draft takes place on the MDX project issue
   tracker, which is accessed from [MDX.issues].

   XML versions, latest edits and the issues list for this document are
   available from [md-query].

   The changes in this draft are summarized in Appendix A.27.

## Errors / fetch failures

_None._
