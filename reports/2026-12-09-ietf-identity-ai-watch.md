# IETF Identity + AI Standards Watch

Date: 2026-12-09

## Read now

- **draft-das-preaction-authz-00** (new-draft, score 27, verifiable_claims) [none]: [A Framework for Pre-Action Capability Authorization: One-Time Capability Tokens Released by a Protected Enforcement Point](https://datatracker.ietf.org/doc/draft-das-preaction-authz/) — Authentication tells a system who is asking, and permission checks
   tell it what a role may generally do.  Neither decides, at the moment
   an action would take effect, whether this specific action may happen
   now.  For AI agents, telephony, mobile networks, satellites and
   payments, that gap matters because a wrong action cannot always be
   undone.  This document describes a framework in which a candidate
   action has no effect until a protected enforcement point validates a
   set of predicates (identity scope, purpose, time window, freshness,
   quota, key binding and revocation state), atomically consumes the
   authorization state, and releases a one-time capability token to the
   component that causes the effect.  It then lists eight companion
   profiles and states how each can be built with current technology
   (CWT/JWT, COSE, RATS attestation, TEEs and HSMs, strongly consistent
   state stores).  The document is informational and does not claim that
   no similar mechanism exists.

   Related patent application.  This document is based on international
   application PCT/IB2026/054453 (publication WO 2026/150381 A2), which
   was published at WIPO PATENTSCOPE on 16 July 2026.  Full text:
   https://patentscope.wipo.int/search/en/detail.jsf?docId=WO2026150381
   (also at https://patents.google.com/patent/WO2026150381A2/en).  The
   application is a pending application only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-kamimura-vap-framework-04** (new-draft, score 27, trust_infrastructure) [none]: [Verifiable AI Provenance Framework (VAP): An Architectural Framework for Auditable AI Decision Trails](https://datatracker.ietf.org/doc/draft-kamimura-vap-framework/) — Automated decision-making systems, including AI and algorithmic
   systems in critical infrastructure, currently lack standardized
   mechanisms for producing provenance records that third parties can
   verify independently.  Traditional logging approaches do not provide
   the cryptographic properties that regulatory examination, forensic
   investigation, and cross-organizational accountability depend on:
   detectability of alteration, detectability of omission after
   commitment, and attribution.

   This document describes the Verifiable AI Provenance Framework (VAP),
   an architectural framework that defines requirements for producing
   verifiable decision trails using existing IETF security technologies.
   VAP does not define new protocols or cryptographic primitives;
   rather, it provides an architectural coordination layer that enables
   domain-specific profiles to leverage Supply Chain Integrity,
   Transparency and Trust (SCITT), Remote Attestation Procedures (RATS),
   CBOR Object Signing and Encryption (COSE), and related IETF work in a
   consistent manner.

   VAP makes records auditable and attributable after the fact.  It does
   not prevent, block, or intercept any system behaviour, and it does
   not warrant that any recorded decision was correct, fair, or safe.
   The detailed requirement set is maintained by the VeritasChain
   Standards Organization (VSO) as a separate specification; this
   document describes the architecture and its mapping to IETF work.

   This document is intended to frame the problem space and facilitate
   discussion about whether architectural coordination work is needed in
   this area.
- **draft-chen-oauth-agent-intent-token-04** (new-draft, score 26, authorization) [none]: [The Intent Token - A Credential for Delegated User Intent](https://datatracker.ietf.org/doc/draft-chen-oauth-agent-intent-token/) — Autonomous Artificial Intelligence (AI) agents translate high-level,
   often ambiguous natural-language instructions from end users into
   multi-step chains of downstream API invocations.  Traditional OAuth
   2.0 authorization mechanisms bind access tokens to static, pre-
   configured scopes or fine-grained resource parameters known at the
   time of user consent, leaving a semantic gap when an agent
   dynamically determines exact execution parameters at runtime.

   This document specifies the Intent Token, a cryptographically signed,
   sender-constrained JSON Web Token (JWT) profile that captures either
   user-approved authorization bounds or host-attested user
   instructions, together with an upper-bound authorization envelope and
   optional step-up action triggers.  Rather than being presented
   directly to Resource Servers, an Intent Token serves as a verifiable
   input artifact at the Authorization Server or a dedicated Policy
   Decision Point (PDP) — either exchanged via OAuth 2.0 Token Exchange
   (RFC 8693) — optionally accompanied by a client-side Agent Delegation
   Proof (ADP) — for short-lived, narrowly scoped downstream access
   tokens, or submitted via Pushed Authorization Requests (RFC 9126) to
   establish or advance a stateful authorization workflow.
- **draft-nennemann-wimse-ect-01** (new-draft, score 24, authorization) [none]: [Execution Context Tokens for Distributed Agentic Workflows](https://datatracker.ietf.org/doc/draft-nennemann-wimse-ect/) — This document defines Execution Context Tokens (ECTs), a JWT-based
   mechanism for recording task execution across distributed agentic
   workflows.  Each ECT captures a single task, linked to predecessor
   tasks through a directed acyclic graph (DAG).  ECTs are transported
   in a new Execution-Context HTTP header field.  While designed for use
   with the WIMSE architecture, ECTs are identity-framework agnostic and
   can operate with any asymmetric key infrastructure including WIMSE
   WIT/WPT, X.509 certificates, OAuth-based credentials, or plain JWK
   Sets.

   An ECT is a record of a task; it does not authorize anything.  It is
   issued after the task has been performed or, for an action on an
   external system, also before the action as a record of the attempt.
   ECTs are intended to serve as verifiable evidence of execution, for
   example in auditable or regulated deployments of AI-assisted
   workflows.  ECTs support three assurance levels: Level 1 (unsigned
   JSON), Level 2 (JOSE asymmetric signing), and Level 3 (JOSE signing
   with an audit ledger), allowing deployments to choose the appropriate
   trade-off between simplicity and the strength of the evidence.
- **draft-thaha-scitt-agent-execution-evidence-03** (new-draft, score 24, core_identity) [none]: [Agent Execution Evidence: A SCITT Profile for Verifiable Records of AI Agent Runs](https://datatracker.ietf.org/doc/draft-thaha-scitt-agent-execution-evidence/) — AI agents act through calls to models, tools and other agents.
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
- **draft-wilder-scitt-physical-site-engage-receipt-07** (new-draft, score 24, trust_infrastructure) [none]: [A SCITT Profile for Physical-Site Engagement Receipts](https://datatracker.ietf.org/doc/draft-wilder-scitt-physical-site-engage-receipt/) — This document defines a SCITT profile for _Physical-Site Engagement
   Receipts_ (PSER): tamper-evident, signed, offline-verifiable records
   that describe an autonomous or human-directed physical engagement at
   a specific real-world site governed by a defined operating envelope.
   Each receipt is a SCITT Signed Statement as defined by the SCITT
   architecture, encoded as a COSE Single Signer message, carrying a
   JCS-canonicalized JSON payload with a five-artifact vocabulary
   describing (1) the _Site_, (2) the _Operator_ and _Actor_, (3) the
   _Engagement Window_ and _Envelope_, (4) the _Attestation Evidence_
   from a Trusted Execution Environment (TEE), and (5) the _Adapter
   Write-In_ recording that the receipt was posted into an out-of-band
   operations layer.  A Physical-Site Engagement Receipt is registerable
   in any conforming SCITT Transparency Service, obtaining a Receipt
   that proves the Statement's inclusion in that Service's verifiable
   data structure.  Registration does not establish that the Issuer
   registered every receipt it issued.  Profile 0.7 additionally binds
   separately retained, attributed content facts through a salted
   commitment and selected disclosures.  Integrity and permitted
   attribution do not establish the facts' truth or the asserting
   parties' identity.

   This profile deliberately makes a NARROW, checkable claim -- "this is
   a tamper-evident, signature-verifiable record that a specific
   engagement occurred at a specific site under a specific envelope, and
   its evidence was sealed by a specific TEE" -- and explicitly does NOT
   claim that the engagement was safe, correct, or wise, that the site
   conditions were as described, or that any downstream operational
   outcome followed.  Compliance verdicts derived from the receipt (SLA
   credit, insurance underwriting, regulatory audit) are the
   responsibility of the relying party and its policies, not of this
   profile.

   The profile is designed around a three-party trust model in which no
   single party can unilaterally forge or repudiate a receipt: the _Site
   Owner_ controls physical access to the TEE hardware and keeps it
   running (they can unplug the box, and cannot forge what it signs);
   the _TEE silicon vendor_ attests the key material inside the TEE
   through its hardware root of trust (silicon vouches for the key); and
   the _Issuer_ writes the vocabulary, registers Signed Statements with
   a Transparency Service, and posts the resulting receipt into the
   site's operations layer via a WRITE_ONLY adapter.  This separation is
   normative in this profile: implementations MUST NOT collapse these
   three roles into a single custodian, and relying parties MUST NOT
   trust a receipt that lacks any one of them.
- **draft-helixar-hdp-agentic-delegation-04** (new-draft, score 23, agent_identity) [none]: [Human Delegation Provenance Protocol (HDP): Cryptographic Chain-of-Custody for Agentic AI Systems](https://datatracker.ietf.org/doc/draft-helixar-hdp-agentic-delegation/) — Agentic AI systems operate on behalf of human principals, often
   delegating tasks through multi-step chains of AI agents.  There is
   currently no standard mechanism to record who authorized an agent to
   act, under what scope, and through what chain of delegation, in a way
   that can be verified offline, without a central registry, and without
   third-party trust anchors.

   This document specifies the Human Delegation Provenance Protocol
   (HDP) version 0.1, a lightweight token-based protocol that captures,
   structures, cryptographically signs, and verifies human delegation
   context in agentic AI systems.  An HDP token binds a human
   authorization event to a session, records each agent's delegation
   action as a signed hop in an append-only chain, and lets an auditor
   verify the integrity of the full record using only the issuer's
   public key and its registered algorithm.  This revision also defines
   version 0.2 composite signatures using ML-DSA with Ed25519 or ECDSA
   P-384.  Verification is fully offline.  No registry lookup, no
   network call, and no third-party trust anchor is required.

   HDP's distinguishing contribution is a signed, tamper-evident record
   of what the human asked for and of how each agent read and acted on
   that request.  On deployments that use capability-based delegation
   formats such as UCAN and ZCAP-LD, the same content can travel in the
   capability certificates' own metadata instead of a separate token.
   The underlying append-only, offline-verifiable chain-of-custody
   mechanism is payload-agnostic; human-authorized agentic delegation is
   the reference profile specified in this document.

   HDP is not an authorization protocol.  An HDP token confers no
   authority and is not an input to any access decision.  It is a record
   of who authorized a task and of what each agent declared it did with
   that authorization, carried with the task and read at audit.
- **draft-asor-wimse-agent-delegation-chain-04** (new-draft, score 22, authorization) [none]: [Verifiable Attenuated Delegation for AI Agent Chains](https://datatracker.ietf.org/doc/draft-asor-wimse-agent-delegation-chain/) — AI agents increasingly delegate tasks to other agents.  Each
   delegation should convey only a subset of the delegating party's
   authority, that subset should be bounded in scope, magnitude, and
   time, and any enforcement point should be able to verify -- offline,
   with no call to an authorization server -- that a token presented at
   hop N carries authority no greater than the token at hop N-1, back to
   a trusted root, and that every hop acts under the same accountable
   principal.  OAuth 2.0 Token Exchange (RFC 8693) models two-party
   delegation and records prior actors in a nested "act" claim, but that
   claim is informational only and cannot enforce attenuation across a
   chain of depth two or more.  This document defines the Agent
   Delegation Chain: a profile of OAuth 2.0 JWT access tokens (RFC 9068)
   that carries authority as Rich Authorization Requests (RFC 9396),
   binds the chain to one principal and names the agent acting at each
   hop, links each delegation to its parent by a cryptographic byte-
   commitment, and specifies a deterministic offline verification
   algorithm that enforces monotonic attenuation, bounded depth,
   monotonic expiry, and principal invariance.  It reuses existing JOSE,
   proof-of-possession (RFC 9449), and status-list machinery (the OAuth
   Status List draft) and introduces no new cryptography.
- **draft-das-scitt-decision-rcpt-00** (new-draft, score 22, trust_infrastructure) [none]: [Decision Receipts for Platform-Neutral Authorization: What a Transparency Log Can and Cannot Prove](https://datatracker.ietf.org/doc/draft-das-scitt-decision-rcpt/) — Network and API platforms are asked to treat all applications,
   vendors and operators on equal terms.  Audit logs and transparency
   logs can prove that a decision was recorded and was not later
   altered.  They cannot, by themselves, prove that the decision was
   made without favouring a platform.  This document describes a
   decision receipt that is issued with each authorization decision and
   states the policy digest, the inputs considered and the excluded
   attributes, and it explains the conditions under which a verifier
   could check neutrality: fixed and attested decision rules, an input
   schema that omits platform identity, and registration of receipts in
   a SCITT-style transparency service.  It reuses COSE signed
   statements, Merkle-tree transparency logs and remote attestation.  It
   states that the evidence of demand for such receipts is weak in the
   sources reviewed, so the document is exploratory.

   Related patent application.  This document is based on international
   application PCT/IB2026/054453 (publication WO 2026/150381 A2), which
   was published at WIPO PATENTSCOPE on 16 July 2026.  Full text:
   https://patentscope.wipo.int/search/en/detail.jsf?docId=WO2026150381
   (also at https://patents.google.com/patent/WO2026150381A2/en).  The
   application is a pending application only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-sogomonian-aiid-01** (new-draft, score 21, core_identity) [none]: [Autonomous Agent Identity and Runtime Control Status (AIID)](https://datatracker.ietf.org/doc/draft-sogomonian-aiid/) — Autonomous software agents increasingly take consequential actions on
   behalf of people and organizations.  Existing identity systems (OAuth
   2.0, SPIFFE, and the WIMSE workload identity architecture)
   authenticate such agents, but they do not define a common, vendor-
   neutral way for an accountable owner to place a running agent into a
   restricted state, nor a common way for a relying party to check that
   state immediately before acting.

   This document defines AIID: a durable identifier for an autonomous
   agent, a small runtime control state machine (active, safe_mode,
   suspended, revoked), an asymmetric authority model in which automated
   monitors may only tighten state and only the accountable owner may
   loosen it, a namespace-wide freeze, and a pre-action status check
   with fail-closed semantics.  AIID is designed to bind to, not
   replace, existing identity: it defines an "aiid" claim for OAuth 2.0
   access tokens and corresponding token introspection members, bindings
   for SPIFFE and WIMSE identifiers, a mapping onto the OAuth Token
   Status List, and change notification using the OpenID Shared Signals
   Framework.  It also defines compact signed action receipts, and an
   OPTIONAL enforcement gateway deployment profile.
- **draft-gruszka-audit-decision-receipts-14** (new-draft, score 20, trust_infrastructure) [none]: [Decision Receipts for Approvals, Declined Actions and Executed Actions in Agent Audit Records](https://datatracker.ietf.org/doc/draft-gruszka-audit-decision-receipts/) — The architecture for auditing agent delegation and interactions
   proposed for the AUDIT effort names Interaction Records, Action
   Records and Authorization Transition Records and leaves their
   encoding open.  This document maps a pair of signed records, the
   decision receipt and the outcome receipt, onto those record types for
   three cases, a human approval, a declined action and an executed
   action with its result.  It states what each record requires
   independently of its encoding: exact bytes, a signature over them,
   digest bindings, required members and a content root, with
   verification steps that a third party can run offline.  It gives a
   binding to the Dead Simple Signing Envelope (DSSE) and in-toto,
   updating the receipt type identifiers used by existing receipts, and
   a second binding to COSE_Sign1, in which a receipt is itself a Signed
   Statement for a Transparency Service.  Each receipt is created when
   the decision or the outcome occurs and is checked by an Auditor post
   hoc, and a declined or refused action is a record of its own.  For
   each case the document states what the receipt adds and what it does
   not show, and it gives a verification procedure that runs offline.
   It requires that an approval be honoured at most once, even after the
   record of consumed approvals is rotated.  Test vectors for all three
   cases, each with a counterexample, are included.  The document also
   describes, informatively, how a receipt can be registered with a
   Transparency Service under RFC 9943, the architecture of Supply Chain
   Integrity, Transparency, and Trust (SCITT), and what a SCITT Receipt
   then shows and does not show.  It defines no new predicate or
   registry; the COSE_Sign1 binding names its two receipt types by new
   identifiers.  How the issuer of a receipt enforces its decision is
   out of scope.
- **draft-chueayen-attestation-receipts-06** (new-draft, score 19, trust_infrastructure) [none]: [Enforcement Attestation Receipts for AI Inference and Agent Action Decisions](https://datatracker.ietf.org/doc/draft-chueayen-attestation-receipts/) — This document specifies two compact JSON records, signed with Ed25519
   and verifiable offline under a pinned public key.  The first is an
   attestation receipt for an AI inference decision, binding an outcome
   to a request hash.  The second, added in revision -04, is an action
   record: the decision an enforcement point takes before an agent's
   proposed tool call or other state-changing action runs, whether that
   decision is to allow or to refuse.  An action record is signed by the
   enforcement point, never by the agent, and binds the decision to a
   hash of the exact canonical arguments proposed.  The document also
   describes how a human approval can be bound to exact action values
   with single use and expiry, how either record could be carried as a
   COSE_Sign1 Signed Statement and registered with a SCITT Transparency
   Service, and the scope of that option.  This revision adds an
   optional detached companion that carries a post-quantum ML-DSA
   signature (FIPS 204) over the exact bytes of either record, leaving
   both record formats unchanged.  Both formats are intended for
   settings where an operator-controlled log is not, on its own,
   sufficient evidence of the decision.
- **draft-das-rats-multidim-00** (new-draft, score 19, trust_infrastructure) [none]: [Committed Multi-Dimension Admissibility Evidence for Pre-Action Authorization: A RATS Extension Sketch](https://datatracker.ietf.org/doc/draft-das-rats-multidim/) — Remote attestation (RATS, RFC 9334) lets a verifier appraise evidence
   about one environment.  Agent governance tools evaluate several
   policy conditions before an action.  Real decisions depend on many
   independent conditions at once: the identity and delegation of the
   requester, the model version, the state of a digital twin, the
   jurisdiction, a quorum, a network slice.  This document sketches how
   those dimensions can be listed in a registry, evaluated together,
   committed into a single vector with a cryptographic commitment, and
   tied to a versioned state chain, so that when any dimension changes
   the capabilities issued under the earlier state stop being valid.  It
   shows how this can be built with existing attestation verifiers,
   policy engines, Merkle commitments and key evolution, and it says
   plainly where the extension to RATS would be new.

   Related patent application.  This document is based on international
   application PCT/IB2026/054453 (publication WO 2026/150381 A2), which
   was published at WIPO PATENTSCOPE on 16 July 2026.  Full text:
   https://patentscope.wipo.int/search/en/detail.jsf?docId=WO2026150381
   (also at https://patents.google.com/patent/WO2026150381A2/en).  The
   application is a pending application only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-das-wimse-cap-lifecycle-00** (new-draft, score 19, trust_infrastructure) [none]: [Lifecycle of One-Time Capability Tokens: Attested Issuance, Cascade Revocation and Holder Migration](https://datatracker.ietf.org/doc/draft-das-wimse-cap-lifecycle/) — Identity and delegation work at the IETF (SPIFFE, WIMSE, OAuth, RATS)
   already covers short-lived tokens, attested issuance, delegation
   chains and status-list revocation, mostly as individual drafts.  This
   document looks at three lifecycle questions for a one-time capability
   token that is consumed at an enforcement point: how its validity is
   tied to the attestation of its holder, how revocation of a parent
   reaches everything derived from it, and how a token can move to a new
   holder or a new domain without losing its binding or being used
   twice.  The first two overlap strongly with existing drafts; the
   document points to them and states what it adds.  The third
   (migration) was not found in the sources reviewed.  It describes an
   implementation with SPIFFE/WIMSE credentials, token status lists,
   shared-signals events, token exchange and DPoP.

   Related patent application.  This document is based on international
   application PCT/IB2026/054453 (publication WO 2026/150381 A2), which
   was published at WIPO PATENTSCOPE on 16 July 2026.  Full text:
   https://patentscope.wipo.int/search/en/detail.jsf?docId=WO2026150381
   (also at https://patents.google.com/patent/WO2026150381A2/en).  The
   application is a pending application only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-urien-wimse-hnbai-00** (new-draft, score 19, core_identity) [none]: [Hardware and Network Bound Agentic Identities](https://datatracker.ietf.org/doc/draft-urien-wimse-hnbai/) — Autonomous AI agents require cryptographic identities for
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
- **draft-elekula-agentproto-linked-dialog-02** (new-draft, score 18, adjacent_watchlist) [none]: [Privacy-Preserving Verification of Linked-Dialog Relationships Across Trust Boundaries](https://datatracker.ietf.org/doc/draft-elekula-agentproto-linked-dialog/) — Agentic systems create related dialogs across agents, services and
   administrative trust boundaries.  Preserving relationships between
   these dialogs does not necessarily require every participant to
   receive originating dialog identifiers or the complete upstream
   interaction history.

   This document examines how linked-dialog relationships can be
   maintained and, where necessary, independently verified across trust
   boundaries.  It describes a domain-scoped model in which a
   participant initiating a linked dialog maintains the relationship to
   the preceding dialog, while the receiving domain establishes and
   manages its own dialog.

   The document distinguishes dialog correlation, relationship
   verification, delegation provenance and authorization.  It
   identifies the conditions under which downstream verification may be
   needed, the evidence such verification would require, and the
   privacy and interoperability implications of different visibility
   models.  It does not define a wire format or cryptographic
   verification mechanism.
- **draft-pandey-agent-identity-02** (new-draft, score 18, authorization) [none]: [Session-Scoped Authorization for AI Agents: A Per-Tool-Call Authorization Profile Building on WIMSE and OAuth](https://datatracker.ietf.org/doc/draft-pandey-agent-identity/) — Autonomous AI agents act with privileges: they call tools, read and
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
- **draft-brooks-ztdnaid-new-05** (new-draft, score 17, core_identity) [none]: [The 'ztdnaid' URI Scheme for Zero-Trust Digital DNA Identifiers (ZTDNAID)](https://datatracker.ietf.org/doc/draft-brooks-ztdnaid-new/) — This document defines the 'ztdnaid' Uniform Resource Identifier(URI)
   scheme, used to represent globally unique, cryptographically
   verifiable Digital DNA Identifiers (ZTDNAIDs) within Zero Trust
   architecture implementations. A ZTDNAID binds an entitys immutable,
   unique Digital DNA Record "DDR" to a resolvable identifier
   suitable for authentication, authorization, attestation, and
   trust-registry verification lookup. The scheme is designed for use
   with trust registries operating across "Public Trust Infrastructure"
  (PTI), such as SAG-CTR and supports deterministic resolution, online
   verification, and secure dereferencing.
- **draft-das-sip-prealert-00** (new-draft, score 17, core_identity) [none]: [Pre-Alert Reachability Capabilities for Telephony and Messaging: A Gateway Model Beyond Caller Authentication](https://datatracker.ietf.org/doc/draft-das-sip-prealert/) — Unwanted and AI-generated calls are now stopped mostly by signing the
   caller's number (STIR/SHAKEN), by analytics-based blocking, or by
   screening on the phone after the network has already delivered the
   attempt.  None of these lets the person being called decide, in
   advance and revocably, who may make a phone ring.  This document
   describes a pre-alert gateway model: the caller holds an opaque, non-
   routable reachability token instead of a routable number or URI; an
   ingress gateway (session border controller or IMS application server)
   asks a protected enforcement point to validate the token before
   alerting or paging; a valid token is consumed atomically and an
   invalid one produces a response that looks like the destination being
   unavailable.  The document also describes a split between the gateway
   and the identity store, optional timing decorrelation, and disclosure
   of the identity mapping only on a judicial order.  It explains how a
   first deployment can be built with a SIP gateway, a CWT/JWT token, a
   TEE or HSM and a strongly consistent store, and it states the
   regulatory and interoperability limits.

   Related patent application.  This document is based on international
   application PCT/IB2026/054453 (publication WO 2026/150381 A2), which
   was published at WIPO PATENTSCOPE on 16 July 2026.  Full text:
   https://patentscope.wipo.int/search/en/detail.jsf?docId=WO2026150381
   (also at https://patents.google.com/patent/WO2026150381A2/en).  The
   application is a pending application only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-correctover-ccs-11** (new-draft, score 16, core_identity) [none]: [Correctover Conformance Shape (CCS): Runtime Verification for AI Agent Tool Calls](https://datatracker.ietf.org/doc/draft-correctover-ccs/) — This document defines the Correctover Conformance Shape (CCS), a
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
- **draft-das-agent-network-api-action-authorization-00** (new-draft, score 16, authorization) [none]: [Per-Action Authorization for AI-Agent Calls to Operator Network APIs: A Profile for CAMARA, MCP and A2A Deployments](https://datatracker.ietf.org/doc/draft-das-agent-network-api-action-authorization/) — Operators and vendors are exposing network APIs (SIM swap, location,
   quality on demand, slicing, messaging, voice) to AI agents through
   MCP and A2A in 2026.  Today each call is authorized by API
   credentials and user consent.  An agent that decomposes a natural-
   language task into several API calls can still end up taking a
   network action that the user never meant to authorize.  This document
   describes a profile in which the decomposition produces candidate
   actions that have no effect until an enforcement point at the
   exposure layer validates each one against a bounded plan and the
   user's consent and releases a single-use capability for that exact
   action.  It shows how to build this with an API gateway external-
   authorization hook, OAuth token exchange, Rich Authorization
   Requests, an MCP server in front of CAMARA APIs and 3GPP exposure
   functions, and it recommends a risk-tiered approach so that low-risk
   calls keep their present latency.

   Related patent application.  This document is based on international
   application PCT/IB2026/054453 (publication WO 2026/150381 A2), which
   was published at WIPO PATENTSCOPE on 16 July 2026.  Full text:
   https://patentscope.wipo.int/search/en/detail.jsf?docId=WO2026150381
   (also at https://patents.google.com/patent/WO2026150381A2/en).  The
   application is a pending application only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-das-ai-safety-infra-agent-tools-00** (new-draft, score 16, agent_identity) [none]: [AI Safety for Critical Infrastructure: Receipt-Gated Tool Calls, Progressive Credential Release and Data Export for AI Agents (E19-E21)](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-agent-tools/) — Problem.  AI agents act through tools: provisioning APIs, ticketing
   and ERP systems, shells, payment and data APIs.  A tool call that is
   authorized, schema-valid and logged can still change the wrong
   object, run with a credential that is too broad, or export more data
   than intended.  A proposal to call a tool is not authority to cause
   its effect.  Solution.  This document describes three workflows.
   E19: tool use through a tool effect gateway, where a bounded real
   tool interaction is confirmed by tool-side evidence before the full
   invocation or higher privilege is released.  E20: progressive
   credential release, in which the agent holds only a surrogate and the
   real credential, with a bounded ceiling, is injected at a protected
   boundary and upgraded only on a validated receipt.  E21: data export
   in bounded, progressive disclosure steps confirmed by the
   destination.

   In industry-standard terms: least privilege and just-in-time access,
   secrets brokering and late credential injection, OAuth 2.0 token
   exchange and sender-constrained tokens, tool gateways for the Model
   Context Protocol, data loss prevention with staged egress, and
   defense against excessive agency in agentic AI.  The document gives
   an implementation guide, data model, flowchart, variations,
   comparison with conventional systems, an adoption process and a map
   of industry platforms.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-klassen-eu2122-content-profile-04** (new-draft, score 16, trust_infrastructure) [none]: [EU2122 V1.0 Standard: Content Profile for AI Output Verification Receipts](https://datatracker.ietf.org/doc/draft-klassen-eu2122-content-profile/) — This document defines a content profile for AI output verification
   receipts.  It specifies the minimum fields, the classification
   taxonomy and the evidentiary properties that a receipt MUST contain
   in order to constitute verifiable evidence that an AI-generated
   output was checked before a human or a downstream agent acted on it.
   The profile is designed to be carried over any conformant wire
   format, including ACTA signed receipts, SCITT transparency logs, and
   standalone JSON or CBOR payloads.

   Existing Internet-Drafts in this space define wire formats for
   signing, transmitting and storing AI agent receipts, or records of
   what an agent did.  None defines what a verification receipt must
   contain at the content layer: which claims in an output were checked
   and how each was classified.  This document fills that gap.  It
   introduces a mandatory fourteen-category failure taxonomy (the
   Information Bottleneck Species), a verdict schema, and evidentiary
   field requirements informed by the EU AI Act (Regulation (EU)
   2024/1689), the Product Liability Directive (Directive (EU)
   2024/2853) and the IDW PS 861 audit standard.

   We invite implementers to adopt, populate and grow the AI output
   verification market segment.  The category exists.  The specification
   is here.  Build to it.
- **draft-nandakumar-wimse-delegator-bound-chains-01** (new-draft, score 16, verifiable_claims) [none]: [Delegator-Bound Delegation Chains for AI Agents](https://datatracker.ietf.org/doc/draft-nandakumar-wimse-delegator-bound-chains/) — Attenuated delegation chains let a verifier check, without contacting
   any server, that no hop of a chain of AI agents holds more authority
   than the root granted.  However, they do not show that each hop was
   granted by the agent before it, because a child token can be signed
   by any key the verifier accepts.

   The purpose of this specification is to define an extension to
   Delegation Tokens that requires each child token to be signed with
   the key that its parent token confirms, so that every hop provably
   granted the next with no authorization server in the path.  This
   specification also defines a per-chain pseudonym for the principal, a
   rule that rejects chains in which an agent appears twice, a rule that
   keeps a child's audience within its parent's, and a claim that binds
   a chain to the dialog or transaction it was issued for, and maps
   these rules onto Delegate SD-JWT.
- **draft-chandra-portable-evidence-local-trust-00** (new-draft, score 15, adjacent_watchlist) [none]: [Portable Evidence, Local Trust: Trust Evaluation Across Federated Agent Networks](https://datatracker.ietf.org/doc/draft-chandra-portable-evidence-local-trust/) — This document describes an architecture for carrying verifiable
   behavioral evidence across independently governed agent networks
   while leaving consequential trust decisions to the receiving domain.
   It separates evidence portability from reputation portability.
   Resolution determines where discovery begins; discovery identifies a
   candidate capability; evidence-grounded trust evaluation determines
   whether that candidate is acceptable for a particular action.  The
   architecture does not define a global reputation algorithm or require
   a single registry, discovery protocol, identity system, or trust
   authority.

   An optional receiving-domain profile makes this boundary testable for
   one existing inline credential format.  A verifier checks a ledger
   commitment, recomputes three signed quantities, and evaluates them
   under its own corroborator and admission policies.
- **draft-das-ai-safety-infra-enforcement-00** (new-draft, score 15, adjacent_watchlist) [none]: [AI Safety for Critical Infrastructure: Software, Hardware and Split Protected Enforcement Domains for Receipt-Gated Effectuation (E07-E09)](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-enforcement/) — Problem.  A gate that runs inside the same compromised host as the AI
   agent is not a gate.  For grid, network, plant and data-centre
   control, where authority state and keys are held decides whether the
   safety layer survives a compromised agent, a compromised host or a
   compromised vendor component.  Solution.  This document describes
   three realizations of the protected enforcement domain that holds
   authority for receipt-gated staged effectuation: protected software
   (E07: services, proxies, kernel and security hooks, late credential
   injection, egress gates), hardware (E08: secure element, HSM, TEE,
   DPU or SmartNIC, storage controller, accelerator, actuator
   controller, baseband) and a split design (E09) in which neither side
   alone holds complete authority.

   In industry-standard terms this is a policy enforcement point backed
   by a hardware root of trust, with monotonic counters, sealed keys,
   remote attestation and confidential computing.  The document gives an
   implementation guide with current technology, data model, flowchart,
   variations, a comparison with conventional systems, an adoption
   process and a map of industry platforms.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-pidlisnyi-aps-05** (new-draft, score 15, core_identity) [none]: [Agent Passport System (APS): Verifiable Authority, Lifecycle, Enforcement, and Evidence for AI Agents](https://datatracker.ietf.org/doc/draft-pidlisnyi-aps/) — This document specifies the Agent Passport System (APS), a protocol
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
- **draft-sokolov-rats-aep-composition-08** (new-draft, score 15, trust_infrastructure) [none]: [Composing Application-Layer Action Evidence with Remote Attestation Procedures](https://datatracker.ietf.org/doc/draft-sokolov-rats-aep-composition/) — This document sketches a composition pattern in which an application-
   layer "action evidence package" (AEP) -- a signed action record that
   can be hash-linked to earlier records and that reports an action
   taken by an automated (for example, AI-agent) system, the authority
   under which it was taken, and its outcome -- is treated as Evidence
   in the sense of the RATS Architecture (RFC 9334) and bound, through a
   separate claims set, to platform Evidence produced by a hardware root
   of trust.  The intent is that a single Verifier, or a composition of
   Verifiers, can appraise both the platform state and the application-
   layer record together, and emit an Attestation Result that a Relying
   Party can use to reason about _what an automated system reports it
   did_ and _the appraised state of the platform associated with that
   record_. The composition does not turn a self-reported action or
   outcome into an independently observed fact; it prevents the Relying
   Party from having to rely on an unbound operator-side log alone.
   This is an individual sketch intended to ask the working group
   whether the pattern is already covered by existing mechanisms or
   warrants a short document.
- **draft-thaha-wimse-agent-evidence-binding-04** (new-draft, score 15, core_identity) [none]: [Evidence Binding for AI Agent Credentials](https://datatracker.ietf.org/doc/draft-thaha-wimse-agent-evidence-binding/) — The WIMSE AI Identity Management System (AIMS) requires tamper-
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
- **draft-das-rats-accel-ai-ran-00** (new-draft, score 14, trust_infrastructure) [none]: [Accelerator Execution Evidence as a Release Condition for AI-Generated RAN Control Commands](https://datatracker.ietf.org/doc/draft-das-rats-accel-ai-ran/) — AI-RAN runs radio access software and AI workloads on shared GPU
   accelerators, and learned models now generate control actions such as
   scheduling parameters and slice changes.  Today's security guidance
   for the O-RAN near-real-time RIC stresses zero trust between
   applications and runtime monitoring.  Attestation can show which
   software and hardware state ran, but not that a particular command
   came from execution that stayed inside an expected envelope.  This
   document describes a release condition in which a control command
   stays non-effective until an enforcement point checks authority and
   an evidence digest derived from hardware-observable signals of the
   accelerator that produced the command.  It separates three tiers of
   evidence, from attested identity (feasible today) to dynamic counter
   envelopes (research), and it states honestly that hardware counters
   are noisy and that microsecond scheduling cannot be gated per
   decision.

   Related patent application.  This document is based on international
   application PCT/IB2026/054453 (publication WO 2026/150381 A2), which
   was published at WIPO PATENTSCOPE on 16 July 2026.  Full text:
   https://patentscope.wipo.int/search/en/detail.jsf?docId=WO2026150381
   (also at https://patents.google.com/patent/WO2026150381A2/en).  The
   application is a pending application only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-mcleod-cooren-authority-firewall-00** (new-draft, score 14, agent_identity) [none]: [The Cooren Authority Firewall: Default-Off, Human-Authorized Execution for AI Agent Actions with Verifiable Decision Records](https://datatracker.ietf.org/doc/draft-mcleod-cooren-authority-firewall/) — This document describes Cooren, an architecture for placing an
   independently enforced authority boundary between software agents
   (including AI agents) that propose actions and the real systems those
   actions would change.  Cooren generalizes any multi-party decision
   into six coordination operations (create a session, invite
   participants, submit signals, read the tally, record the decision,
   and announce it) governed by a gated state transition in which
   agreement and model confidence inform a decision but never execute
   it.  The Authority Firewall applies this primitive to agent actions.
   The gate is default-off.  Human-authored Constraints and Parameters
   let in-bounds actions proceed, and only out-of-bounds actions are
   offered to a human approver, who opens the gate for one decision with
   a single key holding decision authority and a recorded, non-empty
   reason.  Hard constraints cannot be overridden by any approval.
   Authority lapses without periodic fresh human authorization, and
   evaluation fails closed.  Decisions are written to hash-chained audit
   logs that attribute each link to the acting key.  Decisions recorded
   through the coordination API are additionally committed to a signed
   notary chain whose heads are countersigned by an independent witness
   on separate hardware and anchored to RFC 3161 time-stamping
   authorities and OpenTimestamps.  This document is published for
   information and to invite review.
- **draft-moore-scitt-ciris-trace-context-01** (new-draft, score 14, trust_infrastructure) [none]: [Context Manifests: Prompt Context Provenance for AI Agent Decision Traces](https://datatracker.ietf.org/doc/draft-moore-scitt-ciris-trace-context/) — An AI agent that acts on a person's behalf makes each decision
   through several calls to language models: one stage drafts an action,
   others evaluate it, and others may veto it.  What each call was given
   decides what it can judge.  A record of the action alone cannot show
   whether a judging stage lacked a rule the drafting stage had, whether
   untrusted text reached a stage designed never to see it, or whether a
   stage was prompted in a language other than the one the person used.

   This document specifies a per-call context manifest.  It describes
   every contiguous piece of text placed into a model call (a segment)
   by what it is, where it came from, how far it can be trusted, which
   authority stands behind it, how long it lives, and which language it
   is in.  It specifies a closed-vocabulary context policy that says
   which stage may and must receive which kinds of segment, ablation
   stubs that stand in for text withheld from a stage, and the checks a
   verifier runs against the manifest and against the bytes actually
   sent.  It states the safety properties of the policy as invariants
   checked by a model checker.  The context manifest is self-contained
   and independent of any trace format: it can be the payload of a SCITT
   Signed Statement, or a member of any agent trace.  One binding, to
   the CIRIS agent trace, is given in this document.
- **draft-morrison-pq-durable-statements-00** (new-draft, score 14, verifiable_claims) [none]: [A Post-Quantum Profile for Durable Signed Statements in JOSE and COSE](https://datatracker.ietf.org/doc/draft-morrison-pq-durable-statements/) — Some signed statements are relied on for years: records kept as
   evidence, statements binding a key to its holder, and statements with
   no expiry at all.  A signature made with a classical algorithm can be
   forged by anyone who later holds a sufficiently capable quantum
   computer, using only the public key, and such a forgery needs no
   recorded traffic.

   This document profiles JSON Web Signature and COSE signed statements
   that must stay verifiable past the move to post-quantum signatures.
   It fixes where the algorithm identifier is read from, how classical
   and ML-DSA-87 signatures are combined, how a verifier decides when to
   stop accepting a classical-only signature, how a post-quantum key is
   bound to the issuer before that point, and how an existing statement
   is renewed under a new algorithm.  Because the adversary who forges
   classical signatures is the same adversary who would run a quantum
   attack on lattices, it adds a hash-based SLH-DSA signature as a
   second post-quantum foundation for statements whose reliance outlasts
   confidence in one.  It defines one claim, the trust horizon, by which
   a signer states how long it means a statement to be relied on.  It
   defines no new algorithm and no new header parameter.
- **draft-das-ai-safety-infra-foundations-00** (new-draft, score 13, trust_infrastructure) [none]: [AI Safety for Critical Infrastructure: Single-Phase, Bounded-Trial and Progressive Receipt-Gated Effectuation (E01-E03)](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-foundations/) — Problem.  When an AI agent or automation controls a power feeder, a
   radio network, a payment rail or a production system, one approval
   before the action does not prove that the real path will behave as
   expected.  A permitted action can still reach the wrong device,
   version or counterparty.  Solution.  This document describes three
   foundational workflows.  In the first, an act completes in one
   protected phase.  In the second, the system first causes a real but
   bounded effect, obtains protected evidence of what happened, has an
   independent validator check it, and only then releases authority for
   the full effect.  In the third, the same loop repeats over
   progressively larger phases (for example 1, 10, 50 and 100 percent)
   under a fixed maximum envelope.

   In industry-standard terms this is evidence-gated progressive
   delivery with cryptographic enforcement: a canary or pilot step whose
   result must be attested by an independent observer before the
   credential for the next step exists, as opposed to a canary watched
   by dashboards.  The document gives an implementation guide, data
   model, flowchart, variations, a comparison with conventional systems,
   an adoption process and a map of industry platforms where the layer
   could sit as a complement.  The scope is critical infrastructure, not
   chat assistants.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-gruszka-scitt-statement-identification-06** (new-draft, score 13, trust_infrastructure) [none]: [Requirements and Test Cases for Identifying SCITT Signed Statements](https://datatracker.ietf.org/doc/draft-gruszka-scitt-statement-identification/) — This document describes proposed requirements and test cases for
   identifying SCITT Signed Statements.  It distinguishes reference
   matching from statement retrieval, signature verification, issuer
   authorization, and evidence of registration.  It examines how
   alternative identification schemes treat changes to statement
   encodings and registration context.  The requirements are input to
   technical discussion and do not represent working group consensus.
   This document does not define a common reference format, allocate a
   COSE header parameter, or establish a relationship vocabulary.  Its
   examples illustrate selected properties rather than demonstrate
   interoperability between deployed transparency services.
- **draft-mohiuddin-mcp-security-considerations-01** (new-draft, score 13, authorization) [none]: [Security Considerations for Model Context Protocol (MCP) Implementations in AI Agent Systems](https://datatracker.ietf.org/doc/draft-mohiuddin-mcp-security-considerations/) — The Model Context Protocol (MCP) connects large language models
   (LLMs) to external tools, data sources, and services.  The MCP
   specification defines authorization requirements and security best
   practices, but implementations still exhibit recurring weaknesses in
   how they handle tool calls.  This document analyzes recurring
   vulnerability classes that have been publicly reported in MCP server
   implementations, describes an automated detection approach
   implemented in the open-source tool mcp-safeguard, and proposes
   security considerations and mitigations for implementors and
   operators.  The document also describes Protocol Pivoting, a cross-
   protocol lateral-movement pattern in systems that compose MCP with
   other agent protocols.
- **draft-morrison-mcp-dns-discovery-11** (new-draft, score 13, core_identity) [none]: [Discovery of Model Context Protocol Servers via DNS](https://datatracker.ietf.org/doc/draft-morrison-mcp-dns-discovery/) — This document defines a DNS-based mechanism for discovering Model
   Context Protocol (MCP) servers, the identity of the organisations
   that operate them, and a cryptographic identity envelope bound to an
   individual Sovereign-tier ~handle published under the same zone.

   Three records are defined.  _mcp.<domain> advertises an MCP server's
   endpoint, agent protocol family, transport binding, cryptographic
   identity, and capability profile, through an SVCB record that only
   points to the endpoint and a companion TXT record that carries the
   rest. _org-alter.<domain> advertises the operator's canonical
   organisational identity, including its legal entity, registry
   identifier, regions of operation, and any regulatory framework under
   which it must refuse external automated access.  _alter.<domain>
   publishes an Ed25519-signed envelope binding a ~handle to a public
   key, an IdentityLog root reference, and a revocation commitment.
   DNSSEC validation is REQUIRED for the envelope record, and a DANE
   TLSA pin on the MCP endpoint is REQUIRED where resolving an envelope
   and opening an MCP session are one recognition transaction.

   The mechanism complements HTTPS-based discovery, and follows the
   precedent set by DKIM, SPF, DMARC, and MTA-STS.  A companion alter:
   URI scheme is provisionally registered with IANA.
- **draft-zhang-opsawg-mcp-aiops-gap-01** (new-draft, score 13, authorization) [none]: [MCP for AIOps: Problem Statement and Gap Analysis](https://datatracker.ietf.org/doc/draft-zhang-opsawg-mcp-aiops-gap/) — AI agents are entering network operations both as consumers of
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
- **draft-das-ai-safety-infra-data-cloud-model-00** (new-draft, score 12, trust_infrastructure) [none]: [AI Safety for Critical Infrastructure: Receipt-Gated Database Commit, Cloud Deployment and AI Model Release (E16-E18)](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-data-cloud-model/) — Problem.  AI agents and automation now change production databases,
   roll out cloud and control-plane software, and promote AI models.  A
   passed test or a green dashboard does not show that the real
   production path behaved as expected, and the same pipeline that
   deploys usually holds the right to promote.  Solution.  This document
   describes three staged workflows.  E16: a database mutation persisted
   provisionally in a bounded way, confirmed by a database effect
   receipt, and promoted to production only on validation.  E17: a cloud
   deployment in which network exposure or traffic is the effect-capable
   boundary and each cohort needs attested health evidence before the
   next.  E18: an AI model released in bounded cohorts, tool privileges
   and data access, where the model cannot certify its own release.

   In industry-standard terms: provisional write with promotion, canary
   and blue/green deployment with progressive delivery, feature flags
   and shadow deployment, model registry promotion, supply-chain
   attestation and admission control, with the promotion decision made
   cryptographically dependent on independent evidence.  The document
   gives an implementation guide, data model, flowchart, variations,
   comparison with conventional systems, an adoption process and a map
   of industry platforms.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-lumen-jose-cose-isig-00** (new-draft, score 12, verifiable_claims) [none]: [Issuer Self Signatures for JOSE and COSE](https://datatracker.ietf.org/doc/draft-lumen-jose-cose-isig/) — This document registers JOSE and COSE header parameters that may be
   used by the issuer of a JOSE or COSE signed, MACed or encrypted
   message (typically but not exclusively a JSON Web Token (JWT) or CBOR
   Web Token (CWT)) to facilitate validation of said messages by the
   issuer, independently of any method used for validation by any
   intended recipient(s).
- **draft-nandakumar-agentproto-pace-02** (new-draft, score 12, agent_identity) [none]: [PACE: Protocol for Agent Communication Exchange](https://datatracker.ietf.org/doc/draft-nandakumar-agentproto-pace/) — This document defines the Protocol for Agent Communication Exchange
   (PACE), an agentic dialog management protocol with a binding to Media
   over QUIC Transport (MOQT).  A dialog is the correlated sequence of
   interactions between two or more participants over the course of a
   task.  PACE defines a transport-independent dialog context and
   control operations to establish, modify, and terminate dialogs and to
   revoke propagation relationships.  It specifies how that context
   stays coherent across intermediaries, trust boundaries, modality
   changes, and interruptions, and how it is carried over MOQT.  PACE
   does not interpret or define dialog content.  Over MOQT, a dialog can
   combine text, audio, video, and request/response exchanges in point-
   to-point, point-to-multipoint, and multi-party topologies.
   Application-layer agent protocols such as A2A, MCP, and AutoGen keep
   their own message formats and carry the dialog context through their
   own extension points.  Delegation between agents and approval of
   individual agent actions are specified in a companion document.
- **draft-sparysh-pala-audit-03** (new-draft, score 12, trust_infrastructure) [none]: [PALA-1: A Tamper-Evident Audit Record Format for Constrained and Disconnected Deployments](https://datatracker.ietf.org/doc/draft-sparysh-pala-audit/) — This document describes PALA-1 -- version 1 of the Portable Append-
   only Log for Audit -- a compact binary record format for tamper-
   evident audit trails produced by AI inference runtimes and robotic
   control systems.  It is designed for a class of deployment defined by
   three constraints that hold together: the hardware is computationally
   modest and its cycles are reserved for the workload and the power
   budget rather than for the audit trail; no external witness is
   reachable, whether because policy forbids outbound contact or because
   the platform operates beyond connectivity, so a witness is
   unavailable by rule or by physics rather than by circumstance; and
   the right to verify the trail is separated from the right to read
   what it records.

   Records form an append-only hash chain.  Integrity verification
   requires no key material of any kind, inspects no record bodies, and
   costs one hash per record rather than one signature.  The format
   distinguishes three separately answerable questions -- internal
   consistency, completeness against an external anchor, and existence
   at a point in time against an external witness -- and states which of
   the three a given trail actually supports rather than implying all
   three.

   The format is frozen at version 1.0 and is described here as it is.
   This document presents an existing wire format; it does not revise
   one.  Where a deployment does permit an external witness, a chain
   head may be published to a transparency service such as that of the
   Supply Chain Integrity, Transparency, and Trust architecture (SCITT,
   RFC 9943); that path is described but is not part of the hashing
   contract.
- **draft-ssmith-said-04** (new-draft, score 12, verifiable_claims) [none]: [Self-Addressing IDentifier (SAID)](https://datatracker.ietf.org/doc/draft-ssmith-said/) — A SAID (Self-Addressing IDentifier) is a self-referential, content-
   addressable identifier cryptographically bound to a deterministic
   serialization that contains the identifier as a field.  Derivation
   replaces that field with a same-length placeholder, computes a digest
   over the resulting serialization, and encodes the digest as the SAID.
   Verification repeats the process; a mutation causes verification to
   fail, assuming the digest algorithm remains collision-resistant.
   Embedding a preferred content address in the serialization reduces
   ambiguity and supports interoperable, tamper-evident reasoning.

   Given sufficient cryptographic strength and successful verification
   under the same derivation and serialization profile, a signature,
   digest, or other SAID that commits to a SAID also commits to the
   serialization it identifies.  SAIDs therefore support compact
   references to immutable data, including Verifiable Credentials,
   Ricardian Contracts, schemas, and other authenticatable data
   structures.

   Reproducible derivation requires a deterministic wire-to-memory-to-
   wire round trip.  Decoding must preserve every distinction that
   affects serialization.  Re-encoding under the same profile must
   reproduce the same bytes.  Ordered mappings, deterministic CBOR, and
   ASN.1 DER are examples of ways to achieve this.

   This document describes a native, self-referential CESR encoding and
   related profiles for COSE/CBOR and JOSE/JSON.  The latter profiles
   require additional rules to provide self-reference.
- **draft-cadena-oauth-task-basis-01** (new-draft, score 11, core_identity) [none]: [The task_basis Claim: Recording the Basis on Which a Task Was Created](https://datatracker.ietf.org/doc/draft-cadena-oauth-task-basis/) — OAuth tokens can say who a task is for and which software is acting.
   No registered claim says how the task came to be created: whether a
   person took part, a preconfigured trigger fired, or the requesting
   software started it itself.  Resource servers and auditors need that
   fact to apply different scrutiny to requests that are otherwise
   identical.

   This document defines the "task_basis" JSON Web Token (JWT) claim.
   The claim records the basis on which the issuer created a task.  It
   has three values: "human", "schedule", and "agent".  The issuer
   asserts the value from what it observed or verified when the task was
   created, and never from a client's or agent's own statement of how
   its task began.  The value is bound to a task identifier, the "txn"
   claim, so that a continuation of the same task carries the same value
   across refresh and OAuth 2.0 Token Exchange, and new work gets a
   value of its own.  This document also says how resource servers treat
   a missing value, and requires that the value only ever restrict what
   a token allows.
- **draft-chandra-discovery-evidence-mapping-00** (new-draft, score 11, core_identity) [none]: [Preserving Verification Evidence Across Agent Discovery Formats](https://datatracker.ietf.org/doc/draft-chandra-discovery-evidence-mapping/) — A discovery bridge can correctly verify a signed source record and
   still produce a misleading result by translating a registry-scoped
   identifier into a local identifier, supplying a default, or changing
   the meaning of a signed field.  This document specifies an
   experimental mapping record that travels with the source and target
   representations.  It gives a receiver a procedure to verify, for an
   individual discovery assertion, the identity being described, the
   original publisher's evidence, the target value, and the field's
   origin.  It defines a minimal interoperable pair of bindings and a
   reproducible test vector.  The result concerns an assertion about a
   discovery record.  An authorization or routing decision requires
   additional local policy.
- **draft-das-agentic-payments-receipt-gate-00** (new-draft, score 11, agent_identity) [none]: [AI Safety for Agentic Payments: Evidence Is the Key, Not the Log - Receipt-Gated Staged Effectuation, Edge Cases, and Expected Latency](https://datatracker.ietf.org/doc/draft-das-agentic-payments-receipt-gate/) — An AI agent can be correctly authorised to pay and still cause a
   wrong or larger consequence: the payee changes, the amount differs,
   one system accepts while another rejects, or the outcome stays
   pending while the agent retries.  The common gap is that nothing
   requires independent evidence of a smaller real effect before wider
   authority is released.

   This memo describes receipt-gated staged effectuation for AI-
   initiated payments and shopping transactions.  A protected service
   first permits only a bounded real effect, such as a small transfer, a
   hold, or a reservation.  An independent observer produces an
   authenticated Effect Confirmation Receipt.  An Interim Effectuation
   Validator compares it with what was authorised, the current policy,
   and the remaining allowance.  Only then is a new single-use
   continuation capability created, and a sink consumes it atomically
   with the effect.  Unknown outcomes are a first-class state that holds
   authority rather than retrying.

   The memo specifies the data model, the validation order, a state
   machine, rail profiles, a catalogue of 84 edge cases with required
   behaviour, an expected-latency model combining measured local
   simulation results with proposed production budgets, security and
   privacy considerations, a testbed plan, and a concrete placement of
   the gate beside existing agentic-payment initiatives.

   Patent-pending concept: Indian Patent Application 202631117633, filed
   1 October 2026 (applicant-reported).  First disclosed as IETF
   Internet-Draft draft-das-receipt-gated-iev-00 on 1 October 2026 and
   on Zenodo on 9 October 2026.  Pending application only; no patent has
   been granted.  See Section 3.
- **draft-das-ai-safety-infra-model-firmware-00** (new-draft, score 11, authorization) [none]: [AI Safety for Critical Infrastructure: Receipt-Gated Model State, Firmware and Software Updates, and Multi-Destination Release (E31-E33)](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-model-firmware/) — Problem.  AI systems now update their own memory, adapters and
   policies, and operators push firmware and software to large device
   fleets and to many destinations at once.  A signed update or a passed
   evaluation does not show that the real devices, the real destinations
   or the real model state behave as expected, and an update can change
   the very controls that were meant to limit it.  Solution.  This
   document describes three workflows.  E31: model-state update with
   provisional and authoritative regions, bounded delta updates,
   protected evaluation and no self-authorization through state
   mutation.  E32: software, firmware and configuration update in which
   staging is separate from activation and a measured boot or post-
   activation receipt gates each cohort.  E33: multi-destination, multi-
   recipient and multi-sink release with destination-specific authority,
   all-destination, quorum and critical-destination confirmation rules
   and per-destination reconciliation.

   In industry-standard terms: over-the-air update frameworks (Uptane,
   SUIT), A/B partitions with anti-rollback counters, measured boot and
   remote attestation, model registries and memory stores, staged
   rollout rings, and fan-out delivery with partial-success handling.
   The document gives an implementation guide, data model, flowchart,
   variations, comparison with conventional systems, an adoption process
   and a map of industry platforms.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-das-ai-safety-infra-value-transfer-00** (new-draft, score 11, authorization) [none]: [AI Safety for Critical Infrastructure: Receipt-Gated File Transfer, Payment and Escrow Release for Autonomous Agents (E13-E15)](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-value-transfer/) — Problem.  When an AI agent or automated workflow moves files, money
   or held assets, one approval before the transfer does not prove that
   the beneficiary, the file version, the amount or the settlement
   behaved as expected.  Failures are often partial, late or ambiguous
   and are then retried.  Solution.  This document describes three
   value-transfer workflows.  E13: a file or dataset released in
   segments, where a bounded real transfer is confirmed by the
   destination before further segments or keys are released.  E14: a
   payment staged by a small real transfer or authorization whose
   confirmed receipt releases the remaining amount, with idempotency and
   indeterminate-state handling.  E15: escrow or holding in which a real
   holding effect must be confirmed before any release, with tranche
   release, refund path and dispute state.

   In industry-standard terms: micro-deposit verification,
   authorization-then-capture, ISO 20022 status reports, idempotency
   keys, settlement finality, escrow with release conditions, chunked
   transfer with Merkle roots and progressive delivery.  The document
   gives an implementation guide, data model, flowchart, variations,
   comparison with conventional systems, an adoption process and a map
   of industry platforms.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-intra-handshake-fail-68** (new-draft, score 11, trust_infrastructure) [none]: [Early Attestation Ecosystem Considered Very Harmful (CVE-2026-100833, CVE-2026-100835, CVE-2026-108265, CVE-2026-112377, CVE-2026-119344, CVE-2026-92701, CVE-2026-92702, CVE-2026-108362, CVE-2026-145829, CVE-2026-33697, CVE-2026-108361 and others)](https://datatracker.ietf.org/doc/draft-intra-handshake-fail/) — This Internet-Draft is a work-in-progress based on several research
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
   CVERecord?id=CVE-2026-137019) of CVSS 9.1, CVE-2026-137021
   (https://www.cve.org/CVERecord?id=CVE-2026-137021) of CVSS 8.2, CVE-
   2026-137026 (https://www.cve.org/CVERecord?id=CVE-2026-137026) of
   CVSS 7.7, [CVE-2026-33697] of CVSS 7.5, CVE-2026-137024
   (https://www.cve.org/CVERecord?id=CVE-2026-137024) of CVSS 7.5, CVE-
   2026-137025 (https://www.cve.org/CVERecord?id=CVE-2026-137025) of
   CVSS 7.5, CVE-2026-137022 (https://www.cve.org/CVERecord?id=CVE-
   2026-137022) of CVSS 7.4, [CVE-2026-108361] of CVSS 7.2,
   [CVE-2026-119345] of CVSS 7.2, [CVE-2026-129092] of CVSS 7.0, CVE-
   2026-137020 (https://www.cve.org/CVERecord?id=CVE-2026-137020) of
   CVSS 6.5, CVE-2026-137023 (https://www.cve.org/CVERecord?id=CVE-
   2026-137023) of CVSS 6.3, CVE-2026-137027 (https://www.cve.org/
   CVERecord?id=CVE-2026-137027) of CVSS 5.3, CVE-2026-137028
   (https://www.cve.org/CVERecord?id=CVE-2026-137028) of CVSS 4.4, CVE-
   2026-137030 (https://www.cve.org/CVERecord?id=CVE-2026-137030) of
   CVSS 4.2, CVE-2026-137029 (https://www.cve.org/CVERecord?id=CVE-
   2026-137029) of CVSS 3.7 and 21 GitHub Security Advisories (GHSAs)
   against early attestation ecosystem in the process of getting CVE
   IDs, which provide substantial technical evidence of how the broader
   early attestation ecosystem, including
   [I-D.fossati-tls-attestation-10] and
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
   CVSS 8.2, one CVE of CVSS 7.7, three CVEs of CVSS 7.5, one CVE of
   CVSS 7.4, two CVEs of CVSS 7.2, one CVE of CVSS 7.0, one CVE of CVSS
   6.5, one CVE of CVSS 6.3, one CVE of CVSS 5.3, one CVE of CVSS 4.4,
   one CVE of CVSS 4.2, one CVE of CVSS 3.7, and 21 GHSAs published
   awaiting CVE IDs against the broader early attestation covering all
   layers of the ecosystem up to the application*. The research papers
   on these are currently either under submission or being prepared for
   submission.  The artifacts of these papers will be shared with the
   community under Apache-2.0 license for reproducibility,
   extensibility, and review.  Based on our work, as noted above, most
   implementations of early attestation have been archived, withdrawn,
   or moved to post-handshake attestation.  In our analysis
   [Intra-handshake.fail-repo], [ID-Crisis-repo], and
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
- **draft-moore-scitt-ciris-ceg-05** (new-draft, score 11, trust_infrastructure) [none]: [Signed Attestation Rows of the CIRIS Epistemic Grammar and Their Relationship to SCITT](https://datatracker.ietf.org/doc/draft-moore-scitt-ciris-ceg/) — The CIRIS Epistemic Grammar (CEG) records claims between parties as
   signed rows.  Each row is one or more COSE_Sign1 messages over a
   payload in deterministically encoded CBOR.  Each message carries one
   composite ML-DSA-65 and Ed25519 signature.  Every row has one of five
   types: a claim, a delegation, a replacement, a withdrawal, or a
   recantation.  A node admits a row only after a fixed set of checks,
   and it refuses a failing row with a named reason.

   This document specifies the signed statement, its encoding, the names
   by which rows refer to each other, the signature, and the admission
   checks, so that a second implementation can produce and verify the
   same bytes.  It then describes how these statements relate to the
   roles of the SCITT architecture (RFC 9943), and where they differ.
   It defines no new SCITT mechanism and requests no IANA action.
- **draft-shovan-gap-01** (new-draft, score 11, core_identity) [none]: [Governed Action Protocol (GAP)](https://datatracker.ietf.org/doc/draft-shovan-gap/) — The Governed Action Protocol (GAP) is an open, transport-agnostic
   protocol for authorizing and recording the actions that AI agents
   take through tool calls.  GAP defines a four-phase lifecycle
   (Declare, Grant, Invoke, Receipt).  Every gate decision, including a
   denial or a hold, produces a content-addressed, immutable receipt.  A
   receipt binds the tool, a digest of the arguments, the grant, the
   acting agent, and the person (the principal) on whose behalf the
   agent acted.

   GAP receipts are two-sided.  The principal can obtain and keep an
   independent copy of each receipt for the retention period,
   acknowledge or dispute it, and verify it without trusting the
   operator of the gateway that issued it.

   This document specifies the object model, canonicalization based on
   RFC 8785, signatures, identity binding, grant evaluation, receipt
   delivery to principals, revocation, an HTTP API surface, and
   conformance tiers for GAP version 1.1.
- **draft-chandra-wimse-partition-tolerant-renewal-01** (new-draft, score 10, authorization) [none]: [Extend-Only, Threshold-Attested Authority Renewal for Partitioned Agent Meshes](https://datatracker.ietf.org/doc/draft-chandra-wimse-partition-tolerant-renewal/) — During a network partition, a workload may lose contact with its
   credential issuer before it can obtain a fresh credential.  This
   experiment lets an issuer authorize a named peer set in advance to
   extend existing authority for a bounded time.  A quorum signs
   attestations bound to the request, the credential, and the issuer's
   manifest.  An adopting relying party verifies the chain and enforces
   the original scope and a lifetime ceiling.  Optional controls bound
   per-round extensions, the age of health observations, and the age of
   signed revocation-feed heads.  For witnessed feeds, a bound on
   continued acceptance starts when enough honest witnesses have
   observed a revocation.  A revocation hidden from all trusted
   observers cannot be enforced from the chain alone.
- **draft-chintha-ainetops-change-handoff-00** (new-draft, score 10, authorization) [none]: [An Agent-Proposed Network Change, Worked End to End: Gap Analysis and the AINETOPS/ICON Boundary for Reversal](https://datatracker.ietf.org/doc/draft-chintha-ainetops-change-handoff/) — This document traces one network change through its whole life: a
   latency problem on a VPN service is detected, an agent proposes two
   changes on the same VPN in one maintenance window (a traffic move and
   a queue policy change), an operator approves them, a different agent
   applies them, the outcome is verified, and, in variants of the
   example, one or both changes are reversed.  For each step it states
   what has to happen, what existing IETF work already provides
   (NETCONF, NACM, NMDA, YANG-Push, alarm and service assurance models,
   OAuth, the AGENTPROTO requirements, the AUDIT architecture and the
   NMOP models), what is actually missing, and which effort owns the
   missing piece.  Each gap is also checked against the closest work
   outside the IETF, in 3GPP SA5 and ETSI ZSM, and narrowed where that
   work already covers part of it.  Reversal of a change that has
   already been committed is used as the test case for the boundary
   between task-level supervision and intervention (AINETOPS) and agent-
   level intervention and control (ICON).  The document proposes
   boundary text for that case, and states for each gap whether it needs
   any change to MCP or A2A.  It defines no protocol and no data model.
- **draft-das-ai-safety-infra-approval-00** (new-draft, score 10, agent_identity) [none]: [AI Safety for Critical Infrastructure: Human, Automatic and Hybrid Approval After Verified Effect, Not Only Before It (E04-E06)](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-approval/) — Problem.  Maker-checker and change-approval processes ask a person or
   a policy engine to approve a plan before an AI agent acts.  They do
   not show the approver what the first real step actually did.  An
   approval given on a plan is also treated as valid for everything that
   follows.  Solution.  This document describes human approval (E04),
   automatic decision (E05) and hybrid approval (E06) that are made on a
   protected, validated receipt of a bounded real effect, and that are
   cryptographically bound to that receipt, to the exact scope and to a
   freshness window.  The approver can narrow but not silently widen the
   scope, an agent can never approve itself, and a human cannot
   fabricate an automatic decision.

   In industry-standard terms this is human-in-the-loop approval with
   transaction signing over observed results, combined with policy
   decision points (OPA or Cedar style), four-eyes principle and
   separation of duties.  The document gives an implementation guide,
   data model, flowchart, variations, a comparison with conventional
   systems, an adoption process and a map of industry platforms.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-das-ai-safety-infra-profiles-00** (new-draft, score 10, trust_infrastructure) [none]: [AI Safety for Critical Infrastructure: Enforcement Profiles for Receipt-Gated Staged Effectuation Across Software, Hardware, Network and Physical Systems](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-profiles/) — Problem.  Operators and standards bodies need a compact, testable
   description of what a system must do before it can say that an AI
   agent's proposed action is held back until a small real effect has
   been independently confirmed.  Prose descriptions of one mechanism
   are hard to compare across payment systems, databases, cloud,
   vehicles, grids, plants and networks.  Solution.  This document
   defines enforcement profiles: short, checkable arrangements of
   components (candidate act, finality sink, bounded first effect,
   protected evidence, interim validator, continuation condition)
   grouped into general, domain, architecture, deployment, control
   structure, human-escalation and fully automatic profiles.  Each
   profile lists required elements, what is checked, what is rejected,
   the conventional counterpart it is compared with and a conformance
   test.

   In industry-standard terms: conformance profiles, control objectives
   and test cases for progressive delivery, two-phase commit and saga
   patterns, maker-checker approval, attestation (RFC 9334), safety
   instrumented functions and fail-safe states.  The document gives an
   implementation guide, data model, flowchart, variations, comparison
   with conventional systems, an adoption process and a map of industry
   platforms.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-das-wimse-fanout-00** (new-draft, score 10, authorization) [none]: [How Far Can an Agent's Authority Spread? Depth and Fan-Out Limits for Machine-to-Machine Delegation Cascades](https://datatracker.ietf.org/doc/draft-das-wimse-fanout/) — When an AI agent delegates to other agents or tools, authority can
   spread in two directions: deeper (a chain of hops) and wider (many
   parallel sub-delegations).  Several 2026 drafts and vendor guides
   address depth: they carry a maximum hop count in the token or the
   issuer.  Limits on fan-out (the number of children a single
   delegation may create) were not found in the drafts and guides
   reviewed; rate limiting and quotas are the usual operational
   controls.  This document proposes carrying both a depth limit and a
   fan-out budget in the authorization object and enforcing both
   atomically at the enforcement point, so that a runaway or compromised
   cascade is bounded by construction.  It shows how to implement this
   with counters in tokens, an atomic budget store, attenuating token
   formats (macaroons, Biscuit, UCAN-style chains) and gateway rate
   limiting.

   Related patent application.  This document is based on international
   application PCT/IB2026/054453 (publication WO 2026/150381 A2), which
   was published at WIPO PATENTSCOPE on 16 July 2026.  Full text:
   https://patentscope.wipo.int/search/en/detail.jsf?docId=WO2026150381
   (also at https://patents.google.com/patent/WO2026150381A2/en).  The
   application is a pending application only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-garg-audit-authorization-in-force-00** (new-draft, score 10, authorization) [none]: [Evidence for Evaluating Changing Authorization: A Payments Case](https://datatracker.ietf.org/doc/draft-garg-audit-authorization-in-force/) — An architecture proposed for auditing agent delegation and
   interactions describes reconstructing authorization state from an
   ordered sequence of authorization transition records.  This document
   examines a bank transfer initiated by an agent under a payer's
   approval of a destination account that changes over time.  The case
   separates three things: the time of effect the issuer asserts, the
   approval revisions available to the enforcing party, and the event
   chosen for evaluating the payment.  Under an explicit record and
   evaluation model, pairs of evidence sets that cannot be told apart
   identify five information dependencies, and three further cases show
   what follows when an evaluation rule is left unstated.  The examples
   are simulated and published as executable cases.  The findings
   concern whether a booked destination corresponds to the approval
   selected under the stated policy.  They do not show that the approval
   was in fact applied.  The document offers observations for
   authorization transition records and related audit records, and
   defines no protocol.
- **draft-liu-dawn-verifiable-local-discovery-00** (new-draft, score 10, authorization) [none]: [Verifiable Discovery of Local AI Agents](https://datatracker.ietf.org/doc/draft-liu-dawn-verifiable-local-discovery/) — Discovering AI agents with names requires exchanging minimum public
   discovery information with integrity protection.  However, local
   agent advertisements sent via DNS-Based Service Discovery (DNS-SD)
   over Multicast DNS (mDNS), or relayed through Discovery Proxies and
   the Service Registration Protocol (SRP), do not provide end-to-end
   authorization binding from the operator's domain to discovering
   clients for advertised metadata and endpoints.

   This document defines the "anchor" discovery parameter and an
   application-layer client verification procedure for operator-managed
   local AI agents.  A local agent advertises an "anchor" domain name
   pointing to its authoritative, DNSSEC-signed Service Binding (SVCB)
   records.  A client verifies the advertised discovery parameters
   against those signed records and authenticates the local endpoint as
   the anchor name using DANE or certificate validation, requiring no
   wire-format changes to mDNS, DNS-SD, DNSSEC, DANE, TLS, or agent
   protocols.
- **draft-mcgraw-httpapi-agent-budget-06** (new-draft, score 10, core_identity) [none]: [The Delegation HTTP Authentication Scheme for Request-Bound Authority](https://datatracker.ietf.org/doc/draft-mcgraw-httpapi-agent-budget/) — This document defines Delegation, an HTTP authentication scheme that
   allows a client to present proof of authority to act on behalf of a
   principal.  The client can send the proof with the protected request
   or submit it to a preflight endpoint and use the resulting credential
   with the protected request.  The Budget profile defines limits on
   spending and resource use.  It encodes claims in Concise Binary
   Object Representation (CBOR) and uses CBOR Object Signing and
   Encryption (COSE) with the Module-Lattice-Based Digital Signature
   Algorithm (ML-DSA) to sign them.
- **draft-mih-scitt-checkpointed-local-log-03** (new-draft, score 10, trust_infrastructure) [none]: [The Checkpointed Local Log (CLL)](https://datatracker.ietf.org/doc/draft-mih-scitt-checkpointed-local-log/) — Many systems emit individually signed records — receipts,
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
   not establish.  It defines no new proof format, no change to SCITT
   Registration or Receipts, and no payload semantics.
- **draft-sander-open-tabs-passkey-01** (new-draft, score 10, authorization) [none]: [Open Tabs Passkey Authorization](https://datatracker.ietf.org/doc/draft-sander-open-tabs-passkey/) — A buyer can use a passkey to give a purchasing agent a bounded
   mandate.  A seller checking that mandate needs to know who approved
   it, which account will enforce it, and whether it was still valid
   when the buyer committed to the order.  This document specifies OT-
   PASSKEY-2, an optional, portable WebAuthn authorization profile for
   Open Tabs.  It binds a P-256 approval to the exact command,
   deployment, authority revision, nonce and expiry.  The agent signs
   subsequent purchases with its own Ed25519 key.  A seller can verify
   the original approval after the buyer replaces that agent.

   A settlement system can instead enforce the buyer's authority through
   its own account and wallet instructions.  This document distinguishes
   evidence from that path from a portable passkey assertion.  The
   approved commercial agreement fixes how a particular amount becomes
   payable, who backs it and who owes it.  A spending ceiling is
   permission to incur an expense under those conditions; it is not an
   approved invoice.
- **draft-yetis-scitt-figure-receipts-01** (new-draft, score 10, trust_infrastructure) [none]: [Figure Statements: A SCITT Profile for Published Figures Given to AI Agents](https://datatracker.ietf.org/doc/draft-yetis-scitt-figure-receipts/) — Profiles of SCITT for AI agents record what an agent did: which tool
   it called, under whose authority, and what bytes came back.  They
   state, correctly, that they do not show whether those bytes were
   true.  This document profiles the layer underneath: a Signed
   Statement, issued by the publisher of a figure, that binds the figure
   to its source, period and population, and that is superseded when the
   publisher corrects the figure or when the original source prints a
   different value in a later edition.  It also defines a reference to
   such a statement that an agent-side record can carry, and a short
   token that travels with the figure through prose, so that a later
   reader can find the statement and learn whether the figure is still
   the one published.  A superseding statement can carry the hash of a
   recent block of a public chain, which gives it a lower bound in time
   of its own, so that a record anchored earlier on the agent's side can
   be shown to precede the correction.

   The profile makes a narrow claim.  It shows that a figure is the one
   a named publisher published, from a named source, and whether it has
   changed since.  It does not show that the figure is correct.
- **draft-yue-opsawg-mcp-aiops-usecases-requirements-02** (new-draft, score 10, agent_identity) [none]: [MCP for AIOPS: Usecases and Requirements](https://datatracker.ietf.org/doc/draft-yue-opsawg-mcp-aiops-usecases-requirements/) — Large Language Models (LLMs) and AI agents are becoming the primary
   consumers of network management data and the primary actors that
   drive operations, yet existing management interfaces do not expose
   network capabilities in a form that an autonomous agent can discover,
   invoke, and reason about safely.

   This document presents a set of representative use cases for the
   Model Context Protocol (MCP) in AI-native network operations (AIOPS),
   and derives functional, security, and interoperability requirements
   from them.
- **draft-chandra-nanda-calibration-attestation-00** (new-draft, score 9, trust_infrastructure) [none]: [Calibration Attestation for Autonomous Agent Meshes](https://datatracker.ietf.org/doc/draft-chandra-nanda-calibration-attestation/) — An agent can report confidence in a prediction or decision.  A
   relying party that receives a confidence estimate also needs to know
   which outcomes were measured, who observed them, and how well earlier
   estimates matched the results.

   This document specifies the Calibration Attestation (CalAt): a
   signed, portable, machine-verifiable claim about how closely a
   subject agent's stated confidences matched its confirmed outcomes,
   issued by a settlement authority that observed those outcomes.  A
   CalAt binds a calibration summary (expected calibration error over a
   recency-weighted window) and the per-band record behind it to a
   subject DID, an issuer DID, a confirmation-predicate class, and a
   derivation commitment anchoring the claim to an auditable outcome
   trail.  The document defines the attestation object, its encoding,
   issuance and verification procedures, freshness and decay semantics,
   revocation, and the procedure by which a relying party converts one
   or more CalAts into a vote weight for weighted decision protocols.
   The format is transport-agnostic and is intended for carriage in
   NANDA-aligned agent registries, A2A capability announcements, and
   equivalent discovery systems.
- **draft-dogru-cedulon-core-08** (new-draft, score 9, verifiable_claims) [none]: [Spend Receipts and Payment Rail Reconciliation for AI Agents](https://datatracker.ietf.org/doc/draft-dogru-cedulon-core/) — This document addresses auditable payments for AI agents and builds
   upon state-of-the-art HTTP 402, AP2 and credit card systems.  We
   specify a cryptographically secured payment reconciliation protocol
   using a Trade Manifest (a signed offer before payment), a Policy
   Decision Point with default deny, a Spend Receipt (a COSE/CWT claim
   set issued after a gated payment), and rail-extract reconciliation.
- **draft-fabian-majiktimestamp-00** (new-draft, score 9, core_identity) [none]: [MajikTimestamp: A Signed Timestamp Attestation Format](https://datatracker.ietf.org/doc/draft-fabian-majiktimestamp/) — This document specifies MajikTimestamp, a versioned signed timestamp
   attestation format.  A MajikTimestamp record binds a digest
   descriptor, a timestamp assertion, a timestamp-authority identity,
   and a timestamp-authority-generated nonce into a domain-separated
   payload signed using the Majik Signature format.  This document
   defines the V1 and V2 logical record models, canonical signed-payload
   construction, issuance and verification behavior, and the distinction
   between cryptographic validity, external authority trust, and time
   accuracy.

   MajikTimestamp is not the Internet X.509 Public Key Infrastructure
   Time-Stamp Protocol (TSP) defined by RFC 3161 and does not define a
   CMS TimeStampToken.  A valid MajikTimestamp signature shows that the
   identified signing key signed the encoded timestamp assertion; it
   does not independently prove that the assertion accurately represents
   UTC.  This document has no IANA actions.
- **draft-ietf-sidrops-aspa-profile-32** (new-draft, score 9, authorization) [sidrops]: [A Profile for Autonomous System Provider Authorization](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-profile/) — This document defines a Cryptographic Message Syntax (CMS) protected
   content type for Autonomous System Provider Authorization (ASPA)
   objects for use with the Resource Public Key Infrastructure (RPKI).
   An ASPA is a digitally signed object through which the issuer (the
   holder of an Autonomous System identifier), can authorize one or more
   other Autonomous Systems (ASes) as its transit providers.  When
   validated, an ASPA's eContent can be used for detection and
   mitigation of route leaks.
- **draft-le-agent-passport-03** (new-draft, score 9, adjacent_watchlist) [none]: [Agent Passports and Delegation Receipts for Autonomous Software Agents](https://datatracker.ietf.org/doc/draft-le-agent-passport/) — Autonomous software agents call APIs, tools and other agents on
   behalf of people and organisations.  A party receiving such a call
   today can usually learn only that some bearer credential was
   presented.  It cannot learn which organisation is accountable for the
   agent, which model, configuration and tools the agent is running, on
   whose behalf it is acting, or whether any of that has changed since
   it was approved.

   This document defines two signed objects and how they travel on HTTP
   requests.  An Agent Passport binds an agent's public key to its
   accountable controller and to a digest of its build.  A Delegation
   Receipt records one step of authority passing from a principal,
   through a delegator, to an agent; a chain of receipts can only narrow
   that authority.  Requests carry both, and are signed with the agent's
   key using HTTP Message Signatures, so a relying party can check,
   without contacting the issuer per request, who the agent is, what it
   is running, on whose behalf it acts and what it may do.
- **draft-mcleod-cooren-signal-00** (new-draft, score 9, adjacent_watchlist) [none]: [The Cooren Signal Protocol (CSP): An Authority-Gated, Coordination-Native Application-Layer Protocol](https://datatracker.ietf.org/doc/draft-mcleod-cooren-signal/) — This document specifies the Cooren Signal Protocol (CSP), an
   application-layer protocol in which coordination context and
   authority are intrinsic to each protocol frame rather than layered
   above a separate transport of opaque payloads.  CSP frames carry the
   acting participant, the operation, a session identifier, and a chain
   of custody that traces the participant's authority to a single root
   of trust.  CSP endpoints are "deaf by default": a frame that fails
   admission receives no response of any kind.  This document describes
   the frame format, the two-gate admission model, the trust model, and
   an interoperable reference behavior.  CSP is presented as
   Experimental; a cross-host interoperating implementation has been
   demonstrated, but the protocol has not undergone independent security
   review or large-scale interoperability testing.
- **draft-ayoub-http-client-only-processing-02** (new-draft, score 8, adjacent_watchlist) [none]: [The Client-Only-Processing HTTP Response Header Field for Auditable Client-Side Web Applications](https://datatracker.ietf.org/doc/draft-ayoub-http-client-only-processing/) — Modern web applications increasingly execute document, media,
   cryptographic, and computational workloads inside the user agent
   using WebAssembly, Web Workers, and WebGPU without transmitting user-
   supplied files to remote servers.  However, HTTP currently lacks a
   machine-readable response header allowing an origin to publish an
   auditable declaration of client-only payload handling that automated
   verifiers and browser extensions can cross-check against an
   enforceable Content Security Policy (CSP) and Subresource Integrity
   (SRI) isolation profile.

   This individual Internet-Draft specifies a two-layer model: the
   declarative Client-Only-Processing HTTP response header field—encoded
   using the RFC 9651 Structured Field Dictionary syntax—together with
   an optional /.well-known/client-only-processing.json artifact
   manifest and a normative CSP + SRI + sandbox isolation profile.
   Crucially, RFC 9651 defines only the wire syntax, and the presence of
   the header alone is an unverified self-declaration that does not
   constitute proof of non-upload; it becomes meaningful only when
   independently audited against strict CSP directives (including
   navigation-exfiltration containment), hash-pinned script and
   WebAssembly digests, caching consistency, and explicit trust
   boundaries.
- **draft-das-ai-safety-infra-quorum-recovery-00** (new-draft, score 8, agent_identity) [none]: [AI Safety for Critical Infrastructure: Quorum-Confirmed Effectuation and Recovery from Negative, Indeterminate and Conflicting Evidence (E34-E35)](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-quorum-recovery/) — Problem.  Critical systems are replicated, and effects often complete
   partly, late or ambiguously.  A timeout, a lost acknowledgement,
   replicas that disagree, or a receipt that arrives after a retry can
   each lead an AI agent or an automated workflow to repeat an effect,
   skip a failure or widen authority on false information.  Solution.
   This document describes two workflows.  E34: replicated, quorum-
   confirmed and consensus-based effectuation, in which continuation
   needs a quorum of replica receipts, commit certificates, membership
   and epoch binding, split-brain handling and fencing.  E35: handling
   of negative, indeterminate and conflicting evidence, with an explicit
   outcome state set, a rule that a missing receipt is not a negative
   receipt, protected reconciliation, retry authority, partial-effect
   quantification, compensation and rollback receipts and recovery
   authority that is itself consumed.

   In industry-standard terms: Raft, Paxos and PBFT-style quorum commit,
   fencing tokens and epochs, split-brain prevention, idempotent
   receivers, the saga pattern with compensating transactions,
   reconciliation and exactly-once effects, and fail-safe states.  The
   document gives an implementation guide, data model, flowchart,
   variations, comparison with conventional systems, an adoption process
   and a map of industry platforms.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-das-ai-safety-infra-telecom-compute-00** (new-draft, score 8, agent_identity) [none]: [AI Safety for Critical Infrastructure: Receipt-Gated Telecom Network Change, Radio and Satellite Links, and GPU and Accelerator Control (E28-E30)](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-telecom-compute/) — Problem.  AI agents now propose network configuration changes, beam
   and power plans for radio and satellite links, and the scheduling of
   GPU clusters.  Management-plane acknowledgement does not show what
   the radio, the satellite or the accelerator actually did, and some of
   these effects are immediate and not recallable (a transmission, a DMA
   transfer, a result released from a cluster).  Solution.  This
   document describes three workflows.  E28: telecom effectuation in
   which a bounded live network effect is confirmed by a protected
   network receipt before wider rollout, traffic steering or session
   establishment.  E29: radio, satellite and non-terrestrial links,
   where a real bounded RF effect is confirmed by receiver-side
   observation, including long-latency local continuation.  E30: GPU,
   accelerator and compute control, where a bounded device effect is
   confirmed before wider device sets, memory regions, DMA and output
   release.

   In industry-standard terms: O-RAN near-real-time and non-real-time
   RIC control with conflict mitigation, closed-loop network automation,
   3GPP non-terrestrial networks, link budget and interference limits,
   confidential computing for GPUs, IOMMU and DMA protection.  The
   document gives an implementation guide, data model, flowchart,
   variations, comparison with conventional systems, an adoption process
   and a map of industry platforms.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-etcheverry-action-ref-05** (new-draft, score 8, core_identity) [none]: [Action Reference: A Deterministic Identifier for Agent Actions](https://datatracker.ietf.org/doc/draft-etcheverry-action-ref/) — This document defines "action_ref", a deterministic, content-
   addressed identifier for autonomous agent actions.  Any party holding
   the four preimage fields (agent_id, action_type, scope, timestamp)
   can independently compute and verify the identifier without trusting
   the emitting system.  The document specifies the derivation
   algorithm, canonical serialization using RFC 8785 JSON
   Canonicalization Scheme (JCS), timestamp format requirements,
   canonical receipt envelope, optional fields for revocation and policy
   rotation auditability, scope conventions, and a composability model
   with existing exactly-once execution guarantees.
- **draft-gruszka-evaluation-receipt-mappings-06** (new-draft, score 8, trust_infrastructure) [none]: [Citing Signed Evaluation Receipts from Existing Envelopes](https://datatracker.ietf.org/doc/draft-gruszka-evaluation-receipt-mappings/) — A Signed Evaluation Receipt records one evaluation result as signed
   payload bytes B.  This document describes how existing envelopes cite
   such a receipt by the SHA-256 digest of B, and how a DSSE envelope
   carries B with the receipt's own signature.  It fixes those bytes and
   a matching rule, maps the parts of a receipt onto DSSE, the in-toto
   Statement with the test-result predicate and the SLSA Verification
   Summary Attestation, shows that the signature of a receipt is already
   a valid DSSE signature, gives a SCITT Signed Statement that names a
   receipt only by its digest, in a key profile and a certificate
   profile, declares the receipt digest as an artifact type for typed
   digest references, states how three formats for records of agent
   actions can cite a receipt, and relates a receipt to a pre-run
   criteria set written in PRML.  It defines no new format and no new
   predicate.
- **draft-hu-tsvwg-ecn-early-warning-01** (new-draft, score 8, ai_infrastructure) [none]: [Domain-Local Early-Warning ECN with Congestion Event Notification for WAN](https://datatracker.ietf.org/doc/draft-hu-tsvwg-ecn-early-warning/) — This document defines an early-warning ECN mechanism for WAN.  With
   the growing demand for AI computing power, the computational capacity
   of a single Artificial Intelligence Data Center (AIDC) can no longer
   meet the requirements of large-scale model training.  This has led to
   the emergence of cross-AIDC distributed model training, driving the
   need for transmitting RoCEv2 packets across WANs.  AI training is
   highly sensitive to network packet loss, where even minimal packet
   loss can significantly degrade training efficiency.  Additionally,
   elephant flows and extreme concurrent traffic impose higher demands
   on network performance.

   ECN provides active feedback of network congestion by marking the ECN
   field of IP packets rather than dropping them, and is an effective
   traffic control method.  RFC 6040 specifies how ECN is propagated
   across IP-in-IP tunnels.  However, due to the much higher end-to-end
   delay in WAN than in DC, and the frequent occurrence of instantaneous
   traffic bursts in WAN, ECN marking may be triggered prematurely.
   This document addresses these limitations with a two-threshold ECN
   mechanism for a single managed WAN domain: a lower threshold re-marks
   packets to ECT(1) as a domain-local early-warning signal, a higher
   threshold marks packets to CE to indicate severe congestion, and
   congested network devices additionally send a Congestion Event
   Notification (CEN) to the tunnel ingress PE for prompt in-network
   reaction.  It updates RFC 6040 to specify domain-local early-warning
   semantics for the ECT(1) codepoint within a single managed WAN
   domain.
- **draft-ietf-acme-dns-account-label-06** (new-draft, score 8, authorization) [acme]: [Automated Certificate Management Environment (ACME) DNS Labeled With ACME Account ID Challenge](https://datatracker.ietf.org/doc/draft-ietf-acme-dns-account-label/) — This document specifies a new DNS-based challenge type for the
   Automated Certificate Management Environment (ACME) protocol that
   enables multiple independent systems to authorize a single domain
   name concurrently.  By adding a unique label to the DNS validation
   record name, the dns-account-01 challenge avoids CNAME delegation
   conflicts inherent to the dns-01 challenge type.  This is
   particularly valuable for multi-region or multi-cloud deployments
   that wish to rely upon DNS-based domain control validation and need
   to independently obtain certificates for the same domain.
- **draft-ietf-lamps-csr-attestation-35** (new-draft, score 8, trust_infrastructure) [lamps]: [Use of Remote Attestation with Certificate Signing Requests](https://datatracker.ietf.org/doc/draft-ietf-lamps-csr-attestation/) — Certification Authorities (CAs) issuing certificates to Public Key
   Infrastructure (PKI) end entities may require a certificate signing
   request (CSR) to include additional verifiable information to confirm
   policy compliance.  For example, a CA may require an end entity to
   demonstrate that the private key corresponding to a CSR's public key
   is secured by a hardware security module (HSM), is not exportable,
   etc.  The process of generating, transmitting, and verifying
   additional information required by the CA is called remote
   attestation.  While various aspects of remote attestation have been
   standardized, a variety of proprietary mechanisms are in use,
   particularly regarding protection of private keys.

   This specification defines ASN.1 structures which may carry
   attestation data for PKCS#10 and Certificate Request Message Format
   (CRMF) messages.  Both standardized and proprietary attestation
   formats are supported by this specification.
- **draft-moore-scitt-ciris-trace-01** (new-draft, score 8, agent_identity) [none]: [Signed Reasoning Traces of CIRIS Agents](https://datatracker.ietf.org/doc/draft-moore-scitt-ciris-trace/) — An AI agent that acts on a person's behalf reaches each action
   through a sequence of steps: it gathers context, runs several
   evaluations, selects an action, submits the selection to checks that
   can veto it, and then acts.  Most of those steps are calls to
   language models.

   This document specifies the CIRIS reasoning trace: one record per
   unit of agent work (a thought), sealed when the action is taken and
   signed when it is shared.  The trace lists every step and every model
   call in the order the recording component received them, with scores,
   outcomes, sizes, costs and durations, and, at higher disclosure
   levels, reasoning text and the prompts and completions themselves.
   It specifies three disclosure levels, the exact bytes the agent's
   Ed25519 signature covers, how a trace is carried as a row of the
   CIRIS Epistemic Grammar (CEG), when a trace exists at all, and the
   checks a consumer runs before relying on one.  It records where the
   published specification and the shipping implementation disagree.
- **draft-pinto-cbap-1-02** (new-draft, score 8, authorization) [none]: [Contestability Binding Application Profile 1 (CBAP-1)](https://datatracker.ietf.org/doc/draft-pinto-cbap-1/) — Signed authorization records can show that an action was authorized
   under specified rules, but they do not by themselves establish a
   stable or verifiable path for an Affected Party to contest that
   action.

   This document defines Contestability Binding Application Profile 1
   (CBAP-1), a closed application profile that binds an Authorization
   Artifact to signed contestation terms before execution.  CBAP-1
   specifies deterministic CBOR and COSE encoding, fixed artifact
   formats, executor-verification and execution records, by-value policy
   material, a half-open filing window, a closed structured result, and
   deterministic first-failure reason codes.

   CBAP-1 does not define contestation notices, active execution-state
   effects, network reachability checks, policy-freshness evaluation,
   dispute adjudication, or remedy.  It reports authenticated protocol
   facts and signed claims without asserting forum independence, legal
   validity, physical execution order, or fairness.
- **draft-wang-acegf-protocol-03** (new-draft, score 8, core_identity) [none]: [ACE-GF: A Generative Framework for Atomic Cryptographic Entities](https://datatracker.ietf.org/doc/draft-wang-acegf-protocol/) — This document specifies the Atomic Cryptographic Entity Generative
   Framework (ACE-GF), a cryptographic construction for deriving and
   reconstructing stable cryptographic identities from user-held
   credentials without persistent storage of a plaintext master secret.

   In existing deterministic key-derivation schemes, the root secret is
   stored long-term, and changing the secret that protects it changes
   the derived keys.  ACE-GF keeps the identity root only in an
   encrypted Sealed Artifact and derives all keys from it, so that the
   credential protecting an identity can be changed without changing any
   derived key, and keys for several cryptographic algorithms, including
   post-quantum algorithms, are derived with explicit context
   separation.

   The framework is application-agnostic and may be applied to
   authentication systems, distributed identities, key management, and
   cryptographic wallets.  This document defines the core construction,
   its security properties, and interoperability considerations;
   application-specific profiles are defined separately.
- **draft-zhangb-dawn-entity-mdi-01** (new-draft, score 8, core_identity) [none]: [Generalizing the DAWN MDI for All Entity Types](https://datatracker.ietf.org/doc/draft-zhangb-dawn-entity-mdi/) — The DAWN Minimum Discoverable Information (MDI) information model
   [I-D.cui-dawn-mdi-model] defines a small, encoding-neutral common
   header: mandatory Name and Endpoint elements, a SHOULD-level
   Freshness element, a short set of optional elements, and the minimal
   constraints among them.  In parallel, local-discovery work
   [I-D.jakab-dawn-agent-discovery-mdns]
   [I-D.blwm-dawn-common-discovery-parameters] has converged on a
   single-DNS-SD-service-type model in which one generic service type
   carries instances of every agent protocol, distinguished by a
   protocol key, with one instance per protocol and a reference pointing
   to richer metadata.  This document proposes separate DNS-SD base
   service types for the other initial entity types.

   This document defines a generalized MDI model for DAWN entities,
   including agents, catalogs, services, and models.  Name and Endpoint
   form the common minimum.  Entity Type is required for non-agent
   entities and may be omitted for agents.  Freshness is optional.
   Services may advertise an Authentication Hint.  Entity profiles
   specialize the common model.  This document also defines common
   mapping rules for discovery bindings and illustrates them using DNS-
   SD.
- **draft-aligned-httpsi-00** (new-draft, score 7, trust_infrastructure) [none]: [The httpsi URI Scheme and Protocol: HTTPS with Integrity for Automated Agents](https://datatracker.ietf.org/doc/draft-aligned-httpsi/) — This document defines httpsi, an HTTPS profile for automated agents,
   including AI systems.  It protects in both directions.  Origins can
   authenticate the agents that contact them, attribute them to an
   operator, check the agent's declared intent, and apply policy.
   Agents can authenticate the instructions and content an origin
   serves, and can keep site-attested instructions apart from untrusted
   page data, which reduces prompt injection. httpsi is built from HTTP
   Message Signatures, the Web Bot Auth profile, Digest Fields, and a
   signed manifest at a well-known URI.  The document also defines the
   "httpsi" URI scheme.  An httpsi URI identifies the same resource as
   the corresponding https URI and tells the client to apply httpsi
   verification.  Clients that do not support httpsi fall back to https.
- **draft-gruszka-signed-evaluation-receipts-06** (new-draft, score 7, trust_infrastructure) [none]: [Signed Evaluation Receipts](https://datatracker.ietf.org/doc/draft-gruszka-signed-evaluation-receipts/) — This document defines a Signed Evaluation Receipt: one JSON object
   that records one evaluation result, whether a stated threshold held
   for a stated metric of a stated test suite, and signs it with Ed25519
   over a domain-separated encoding of its canonical bytes.  A receipt
   shows who signed the recorded bytes.  It does not show that the
   recorded result is true.  A receipt does not prove registration with
   a Transparency Service.  In SCITT, transparency additionally requires
   registering a Signed Statement that carries the receipt, its signed
   payload, or a digest of that payload with a Transparency Service and
   verifying the resulting SCITT Receipt.  This document describes,
   informatively, how a receipt can be carried in a SCITT Transparency
   Service; it defines no SCITT profile, no envelope mapping and no
   transport.
- **draft-sander-open-tabs-00** (new-draft, score 7, authorization) [none]: [Open Tabs: Continuing Commercial Accounts and Verifiable Obligations](https://datatracker.ietf.org/doc/draft-sander-open-tabs/) — A tab is a continuing commercial account between a buyer and a
   seller.  Each order states who may commit funds, what the seller must
   deliver to earn payment, and who will pay.  The buyer can pay from
   its own protected funds, or the seller can extend credit.

   This document defines the obligations, proofs, and recovery rules
   that independent buyers and sellers exchange.  It specifies portable
   signed records, receipts, a binding for the x402 tab payment scheme,
   and conformance rules.  The passkey companion specifies one way a
   principal can authorize an action.  A settlement profile, such as the
   Solana settlement profile, binds these records to a particular
   ledger; this document does not require any settlement profile.  Other
   funding arrangements and earning rules are outside this document and
   need their own profiles.
- **draft-yyz-rtgwg-mcp-network-measurement-00** (new-draft, score 7, adjacent_watchlist) [none]: [MCP for AIOPS: MCP-based Network Measurement Framework: Using Model Context Protocol for Intelligent Network Measurement](https://datatracker.ietf.org/doc/draft-yyz-rtgwg-mcp-network-measurement/) — This document proposes a framework for intelligent network
   measurement using the Model Context Protocol (MCP).  By treating
   network devices as MCP servers, and treating network controllers,
   management systems, or network devices with LLM capability as MCP
   clients, this framework enables natural language-driven, AI-assisted
   network measurement operations.  The framework leverages MCP's
   standardized communication protocol to provide real-time network
   performance monitoring, intelligent fault diagnosis, topology
   discovery, and automated measurement workflows.  This document
   describes the architecture, use cases, and security considerations
   for implementing MCP-based network measurement systems.

## Monitor

- **draft-ar-acme-pqc-tlsjws-02** (new-draft, score 6, verifiable_claims) [acme]: [Post-Quantum Algorithm Agility for ACME](https://datatracker.ietf.org/doc/draft-ar-acme-pqc-tlsjws/) — This document updates RFC 8555 (ACME) to remove the traditional
   mandatory-to-implement JSON Web Signature (JWS) algorithm, which a
   Cryptographically Relevant Quantum Computer (CRQC) can break.  ACME
   deployments instead adopt post-quantum (PQ) and post-quantum/
   traditional (PQ/T) hybrid algorithms from the JOSE and TLS
   registries, with no further update to ACME.
- **draft-bajaj-jmap-imap-identity-00** (new-draft, score 6, core_identity) [none]: [Operational Identity and Recovery for JMAP Mail over IMAP Stores](https://datatracker.ietf.org/doc/draft-bajaj-jmap-imap-identity/) — A JSON Meta Application Protocol (JMAP) Mail gateway can expose an
   Internet Message Access Protocol (IMAP) account whose mailboxes use
   different storage formats.  The gateway must keep a JMAP Email
   identity stable across a proven mailbox move while distinguishing
   independently mutable copies that may share an IMAP content
   identifier.  This document defines an interoperability profile for
   occurrence lineage, UIDVALIDITY checks, uncertain upstream writes,
   and recovery.  It specifies fail-closed behavior when an external
   move or write effect cannot be established.  The profile adds no JMAP
   or IMAP wire field and does not relax the identity requirements of
   RFC 8621.
- **draft-ietf-dance-client-auth-18** (new-draft, score 6, core_identity) [dance]: [TLS Client Authentication via DANE TLSA records](https://datatracker.ietf.org/doc/draft-ietf-dance-client-auth/) — The DNS-Based Authentication of Named Entities (DANE) protocol
   describes how to publish Transport Layer Security (TLS) server
   certificates or public keys in the DNS, using the TLSA resource
   record.  This document describes how to use the TLSA record to
   publish client certificates or public keys, and also the rules and
   considerations for using them with TLS.  In addition, it defines a
   new TLS extension, DANE Client Identity, to convey the client's
   domain name identity to the server.
- **draft-ietf-emu-hybrid-pqc-eapaka-03** (new-draft, score 6, core_identity) [emu]: [Enhancing Security in EAP-AKA' with Hybrid Post-Quantum Cryptography](https://datatracker.ietf.org/doc/draft-ietf-emu-hybrid-pqc-eapaka/) — Forward Secrecy for the Extensible Authentication Protocol Method for
   Authentication and Key Agreement (EAP-AKA' FS) is specified in
   [RFC9678], providing updates to [RFC9048] with an optional extension
   that offers ephemeral key exchange using the traditional Ephemeral
   Elliptic Curve Diffie-Hellman (ECDHE) key agreement algorithm for
   achieving perfect forward secrecy (PFS).  However, it is susceptible
   to future threats from Cryptographically Relevant Quantum Computers,
   which could potentially compromise a traditional ephemeral public
   key.  If the adversary has also obtained knowledge of the long-term
   key and ephemeral public key, it could compromise session keys
   generated as part of the authentication run in EAP-AKA'.

   This draft aims to enhance the security of EAP-AKA' FS protocol by
   using Post-Quantum/Traditional (PQ/T) hybrid Key Encapsulation
   Mechanisms (KEMs) [RFC9794] to make it quantum-safe.
- **draft-ietf-emu-pqc-eapaka-06** (new-draft, score 6, core_identity) [emu]: [Post-Quantum Key Encapsulation Mechanisms (PQ KEMs) in EAP-AKA prime](https://datatracker.ietf.org/doc/draft-ietf-emu-pqc-eapaka/) — Forward Secrecy for the Extensible Authentication Protocol Method for
   Authentication and Key Agreement (EAP-AKA' FS) is specified in
   [RFC9678].  It updates [RFC9048] with an optional extension that
   provides ephemeral key exchange using the traditional Ephemeral
   Elliptic Curve Diffie-Hellman (ECDHE) key agreement algorithm.  This
   extension enables perfect forward secrecy (PFS).  However, it is
   susceptible to future threats from Cryptographically Relevant Quantum
   Computers, which could potentially compromise a traditional ephemeral
   public key.  If the adversary has also obtained knowledge of the
   long-term key and ephemeral public key, it could compromise session
   keys generated as part of the authentication run in EAP-AKA'.

   This draft aims to enhance the security of EAP-AKA' FS protocol by
   making it quantum-safe using Post-Quantum Key Encapsulation
   Mechanisms (PQ KEMs).
- **draft-ietf-tls-trust-anchor-ids-08** (new-draft, score 6, adjacent_watchlist) [tls]: [TLS Trust Anchor Identifiers](https://datatracker.ietf.org/doc/draft-ietf-tls-trust-anchor-ids/) — This document defines the TLS Trust Anchors extension, a mechanism
   for a TLS client or server to select a certificate to present based
   on the peer's trusted certification authorities.  It describes
   certification authorities more succinctly than the TLS Certificate
   Authorities extension.
- **draft-jones-handoff-lifecycle-00** (new-draft, score 6, authorization) [none]: [Detached Evidence Across the Startup Survival Lifecycle](https://datatracker.ietf.org/doc/draft-jones-handoff-lifecycle/) — A startup can demonstrate that its evidence was packaged, transferred
   and checked before a recipient has decided to rely on the startup's
   controls.  This document follows one detached fiscal-sponsorship
   evidence handoff from entry through potential procurement.  It
   defines the evidence a party can carry from one gate to the next, the
   scope of each finding, and the decision that remains with the
   receiving institution.  It incorporates existing profiles for
   authorization, statement and receipt binding, printed evidence,
   examination, comparison and independent reproduction.  A synthetic
   replay and a separately labeled operational case show how a handoff
   can advance while assurance and institutional trust remain open.
- **draft-jones-jose-update-alg-recommendations-00** (new-draft, score 6, verifiable_claims) [none]: [Updating JOSE and COSE Algorithm Recommendations](https://datatracker.ietf.org/doc/draft-jones-jose-update-alg-recommendations/) — Advances in cryptography are continually revealing weaknesses in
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
- **draft-khandelwal-bpm-agent-memory-integrity-01** (new-draft, score 6, agent_identity) [none]: [A Benchmarking Method for the Integrity of AI Agent Memory at Rest](https://datatracker.ietf.org/doc/draft-khandelwal-bpm-agent-memory-integrity/) — AI agents increasingly persist memory across sessions and treat that
   memory, on the next turn, as if it were their own prior experience.
   This document defines a benchmarking method that measures whether an
   agent's memory subsystem detects that its persisted memory has been
   altered, removed, reordered, replayed, or forged at the storage
   layer, and refuses to serve that memory or reports it before it is
   served.  The method defines ten storage-level edits, three verdict
   classes, a detection-point distinction between read time and audit
   time, three control cases, and a scoring rule.  It is a laboratory
   method for controlled, reproducible measurement, in the spirit of RFC
   2544 and RFC 8239, and it is intended as a test method for the
   "Protection of Memory Data Integrity" metric under discussion in the
   Benchmarking & Performance Measurements (BPM) Working Group.  In the
   tenth edit the subsystem erases a record through its own interface
   and the adversary restores a copy of the store taken before that
   erasure, which measures whether an erasure persists against a
   restored backup.  The method's results are reported as thirty-eight
   rows on released memory subsystems, twenty-five of which claim tamper
   evidence, with the tenth edit measured on twelve of them, and the
   machine-readable record in which a result set is published so that an
   unrelated party can recompute it is described.  This revision
   records, for a verdict obtained at audit time, which store the audit
   read and how long after the edit it ran, and adds the status of known
   implementations, including the results of the IETF 127 Hackathon.
- **draft-liu-trusted-llm-signatures-00** (new-draft, score 6, core_identity) [none]: [Trusted LLM Response Signatures](https://datatracker.ietf.org/doc/draft-liu-trusted-llm-signatures/) — LLM inference responses frequently traverse multiple network hops --
   API gateways, reverse proxies, and inference relays -- before
   reaching the client.  Any hop can silently alter the content:
   substituting a different model, tampering with the answer, or
   answering a substituted request.  This document specifies a wire
   protocol for multi-hop LLM response signing.  Each hop that handles
   an LLM response emits an Ed25519 signature envelope bound to the
   response content, the request it answers, and that hop's identity in
   an out-of-band registry.  Envelopes nest through parent links,
   forming a chain from the outermost relay to the innermost generator
   (origin).  Two hash modes -- byte-exact sealing (bytes) and
   canonical-JSON content anchoring (jcs) -- allow chains to traverse
   gateways that legitimately re-serialize responses, while mandatory
   per-hop receipt anchors (child_hash, child_content_hash) keep content
   divergence attributable and client-blockable.  This document
   specifies the envelope format, canonicalization profile, signing
   inputs, client verification algorithm, error codes, streaming
   aggregation, registry records, relay contract, fallback semantics,
   privacy and security considerations, client display and mandatory
   block policy, and signing-policy declarations.  A reference
   implementation, protocol test vectors, and an attack matrix accompany
   this document.
- **draft-mrajesh-spring-srv6-vxlan-interworking-01** (new-draft, score 6, core_identity) [none]: [Segment Routing over IPv6 (SRv6) and Virtual eXtensible Local Area Network (VXLAN) Service Interworking](https://datatracker.ietf.org/doc/draft-mrajesh-spring-srv6-vxlan-interworking/) — This document specifies service interworking between Segment Routing
   over IPv6 (SRv6) and Virtual eXtensible Local Area Network (VXLAN)
   domains.  It describes a gateway model, in which a border node
   performs a lookup in a local service instance using existing SRv6
   behaviors, and an Option B-style translation model.  For the
   translation model, it defines three SRv6 endpoint behaviors that
   decapsulate an SRv6 packet and encapsulate its payload in VXLAN:
   End.DXV4 for IPv4 Layer 3 VPN or Ethernet VPN (EVPN) services,
   End.DXV6 for IPv6 Layer 3 VPN or EVPN services, and End.DXV2 for
   Layer 2 virtual services.  Each behavior uses a VXLAN Network
   Identifier (VNI) associated with the local Segment Identifier (SID).
   It also describes VXLAN-to-SRv6 translation, which requires no new
   SRv6 endpoint behavior or SID.
- **draft-passos-stir-passport-rauth-00** (new-draft, score 6, core_identity) [none]: [PASSporT Extension for Registry-Issued Number Authorization](https://datatracker.ietf.org/doc/draft-passos-stir-passport-rauth/) — This document specifies a PASSporT extension, with the "ppt" value
   "rauth" (registry authorization), for use where a central registry
   operated under regulatory supervision records which service provider
   may originate calls from a given telephone number on behalf of a
   registered subscriber.  The originating provider includes in the
   PASSporT the identifier that the registry assigned to that binding.
   The terminating side checks the signature and looks the identifier up
   in a signed local copy of the registry.  No per-call query to the
   registry is made and no subscriber data travels in the signaling.
- **draft-relunsec-wifi-yubikey-01** (new-draft, score 6, core_identity) [none]: [Phishing-Resistant Multi-Factor Authentication for Wi-Fi Networks](https://datatracker.ietf.org/doc/draft-relunsec-wifi-yubikey/) — Password-based Wi-Fi networks, as deployed in homes and small
   offices, authenticate every station with one shared secret that users
   know and can be tricked into disclosing.  "Evil twin" access points
   exploit this by imitating a network and asking the user for its
   password through a captive portal.  Once the password is disclosed,
   nothing else stands between the attacker and the network.

   This document describes a mechanism that adds a second, phishing-
   resistant factor to password-based Wi-Fi authentication.  The second
   factor is a signature made by a FIDO2 hardware security key, or by a
   device-bound key whose enrollment was authorized by one.  The
   signature is cryptographically bound to the password-authenticated
   key exchange in which it is used, and the access point authenticates
   itself with a long-term key that stations pin.  As a result, a
   disclosed password alone is sufficient neither to join the network
   nor to impersonate it to an enrolled station.  The document gives the
   threat model, the requirements, the protocol and its key schedule,
   the enrollment and recovery procedures, and the deployment
   considerations.
- **draft-richer-oauth-oob-authcode-01** (new-draft, score 6, authorization) [none]: [Out of Band Authorization Code Delivery for OAuth 2.0](https://datatracker.ietf.org/doc/draft-richer-oauth-oob-authcode/) — This client-side process allows clients to use the authorization code
   grant type without the ability to host the redirect_uri themselves.
   This process creates a single copyable value that the resource owner
   can copy from a simple helper page into the waiting client
   application.
- **draft-sip-digest-auth-x25519-ristretto255-schnorr-01** (new-draft, score 6, core_identity) [none]: [SIP Digest Authentication with X25519 Shared Secrets and Ristretto255 Schnorr Proofs](https://datatracker.ietf.org/doc/draft-sip-digest-auth-x25519-ristretto255-schnorr/) — This document defines three Session Initiation Protocol (SIP) Digest
   authentication algorithms that replace password-derived Digest
   secrets with public-key-based authentication material.  Two
   algorithms derive a response secret from an X25519 shared secret, and
   one algorithm uses a Fiat-Shamir Schnorr proof over the ristretto255
   group.

   The mechanisms defined here preserve the existing SIP Digest
   challenge and authorization header flow while adding Digest
   parameters that carry public keys and, optionally, an authenticated
   server challenge proof.
- **draft-zhsp-ainetops-ai-agent-behavior-verification-00** (new-draft, score 6, agent_identity) [none]: [AI Agent Behavior Verification in Network Operations](https://datatracker.ietf.org/doc/draft-zhsp-ainetops-ai-agent-behavior-verification/) — AI agents in network operations can autonomously generate decisions,
   plans, and actions that affect network states and services.  Such
   behaviors need to be verified against intended objectives,
   operational constraints, and expected outcomes.

   This document describes the challenges of AI agent behavior
   verification in network operations and proposes an evidence-based
   functional architecture and associated verification workflow.  The
   architecture supports the use of heterogeneous verification
   capabilities before, during, and after behavior execution,
   independent of specific AI agent architectures and verification
   technologies.
- **draft-das-ai-safety-infra-cyber-physical-00** (new-draft, score 5, adjacent_watchlist) [none]: [AI Safety for Critical Infrastructure: Receipt-Gated Storage Promotion, Robotic Actuation and Hardware Actuator Authority (E22-E24)](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-cyber-physical/) — Problem.  When an AI system commands a robot, a motor or a storage
   system, command acceptance does not show that the physical or stored
   effect is what was planned.  A controller can acknowledge a command
   that then moves too far, a sensor can disagree with the plan, and a
   storage write can be accepted but not durable.  Solution.  This
   document describes three workflows.  E22: storage release with
   provisional persistence, a persistence receipt from the storage
   controller and promotion only on validation.  E23: robotic actuation
   with progressive physical effect, where measured state from a
   protected observer, not command acceptance, gates the next motion.
   E24: a hardware actuator design in which a root of actuation
   authority, a latch and a counter enable only a bounded motion until a
   sensor-hub receipt is validated, with receipt-derived motion
   authority.

   In industry-standard terms: safe torque off and safety-rated
   monitored stop, speed and separation monitoring, safety controllers
   (functional safety to IEC 61508 and ISO 13849), commit and durability
   semantics in storage, with the enabling authority depending on
   independently measured state.  The document gives an implementation
   guide, data model, flowchart, variations, comparison with
   conventional systems, an adoption process and a map of industry
   platforms.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-das-ai-safety-infra-key-threshold-00** (new-draft, score 5, adjacent_watchlist) [none]: [AI Safety for Critical Infrastructure: Receipt-Derived Key Chains, Threshold Continuation and Message Trailers for Staged Effectuation (E10-E12)](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-key-threshold/) — Problem.  Most safeguards on AI-issued commands rely on permissions
   that stay valid after the first message, so a command sent to the
   wrong recipient, or an authority that one operator or one key can
   exercise alone, exposes the whole consequence.  Solution.  This
   document describes three cryptographic mechanisms for staged
   effectuation.  E10: a key chain in which the key for phase i+1 can be
   derived or unsealed only after a validated receipt of phase i, with
   hardware counters and latches.  E11: threshold continuation, in which
   the continuation authority is split among participants (software,
   hardware, human, destination, sink) and no single party can complete
   the act.  E12: a message trailer, a small real message that carries a
   commitment to the full payload and whose confirmed receipt by the
   intended recipient releases the full message.

   In industry-standard terms: HKDF-style key derivation conditioned on
   evidence, TPM and HSM policy-bound key release, Shamir or FROST
   threshold signing, commit-then-reveal and envelope-first messaging.
   The document gives an implementation guide, data model, flowchart,
   variations, comparison with conventional systems, an adoption process
   and a map of industry platforms.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-das-ai-safety-infra-mobility-ics-00** (new-draft, score 5, adjacent_watchlist) [none]: [AI Safety for Critical Infrastructure: Receipt-Gated Vehicle, Drone and Industrial Control System Actuation (E25-E27)](https://datatracker.ietf.org/doc/draft-das-ai-safety-infra-mobility-ics/) — Problem.  Vehicles, drones, mobile robots and industrial control
   systems are controlled by software that is increasingly planned or
   tuned by AI.  A plan that passes simulation and validation can still
   behave differently in the real environment, and a controller that
   accepts a command has not shown the real effect.  Solution.  This
   document describes three workflows.  E25: vehicle effectuation in
   which a bounded demonstration phase (route segment, speed, steering
   or braking envelope) is confirmed by a protected vehicle state
   receipt before the next envelope is released.  E26: UAV and mobile
   robot missions with mission envelopes, geofence, altitude, distance
   and energy-bounded progression.  E27: industrial, PLC and process
   control, where bounded trial setpoint or machine-cycle changes are
   confirmed by independent process instruments before larger changes.

   In industry-standard terms: operational design domain, safe state and
   minimal risk condition, geofencing and detect-and-avoid, safety
   instrumented systems (IEC 61511), protective layers in the Purdue
   model, setpoint ramping and operating envelopes, with the enabling
   authority depending on independently measured state.  The document
   gives an implementation guide, data model, flowchart, variations,
   comparison with conventional systems, an adoption process and a map
   of industry platforms.

   Earliest public disclosure.  The invention described here was first
   publicly disclosed in the IETF Internet-Draft draft-das-receipt-
   gated-iev-00, dated 1 October 2026 (https://datatracker.ietf.org/doc/
   draft-das-receipt-gated-iev/), together with the companion Internet-
   Draft draft-das-interim-effectuation-validation-00 (October 2026),
   and then on Zenodo from 9 October 2026 (DOI 10.5281/zenodo.23254538,
   https://zenodo.org/records/23254538) and in the Technical Disclosure
   Commons article "Enterprise AI Safety - When AI Takes Control of
   Critical Infrastructure, Who Verifies the Real-World Consequences?"
   posted 10 November 2026 (https://www.tdcommons.org/
   dpubs_series/12960/).  This document, dated 2 December 2026, explains
   and cross-references those records; any later public document or
   product that discloses the same mechanism is later in time than the
   dates above.  This is a statement of dates for prior-art searching,
   not a legal conclusion about priority or patentability.

   Basis.  This document is based on Indian Patent Office application
   number 202631117633, "Systems and Methods for Cryptographically
   Staged Effectuation with Verified Partial Effect, Receipt-Bound Full
   Effectuation, and Software-Hardware Enforcement", filed 1 October
   2026 (pending).  Related disclosures: the Mothership application PCT/
   IB2026/055615 (WO 2026/150382 A2), filed 4 June 2026 and publicly
   disclosed on 16 July 2026, and the ALF application PCT/IB2026/053385
   (WO 2026/115520), filed 7 April 2026 and disclosed 4 June 2026.  All
   filings are pending applications only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-farrel-dawn-discovery-context-00** (new-draft, score 5, adjacent_watchlist) [none]: [AI Resource Discovery in Context](https://datatracker.ietf.org/doc/draft-farrel-dawn-discovery-context/) — The Discovery of Agents With Names (DAWN) working group focuses on
   how a client can discover public properties of AI resources to
   facilitate subsequent interactions such as selection, invocation, or
   communication.

   A lot of discussion within the DAWN working group has been around how
   other phases of information exchange and lookup sit around the
   specific discovery steps that are in scope for DAWN.

   This document provides a brief overview of the context of AI resource
   discovery.  It is intended as an anchor for further discussion.  It
   is not intended for adoption by any working group or later
   publication as an RFC.

   This document makes no assumptions about implementation solutions and
   limits itself to an abstract functional model.
- **draft-hardt-oauth-aauth-protocol-12** (new-draft, score 5, authorization) [none]: [AAuth Protocol](https://datatracker.ietf.org/doc/draft-hardt-oauth-aauth-protocol/) — This document has moved to the OpenID Foundation AAuth Working Group,
   where it continues as AAuth Protocol 1.0.  It is developed at
   https://github.com/openid/aauth-protocol, and the editor's copy is at
   https://openid.github.io/aauth-protocol/main.html.  This revision
   replaces the content of the Internet-Draft with this pointer.  The
   last revision with full content is draft-hardt-oauth-aauth-
   protocol-11 (https://datatracker.ietf.org/doc/draft-hardt-oauth-
   aauth-protocol-11/).
- **draft-lcurley-moq-solicit-01** (new-draft, score 5, adjacent_watchlist) [none]: [MoQ Solicit Extension](https://datatracker.ietf.org/doc/draft-lcurley-moq-solicit/) — This document defines an extension for MoQ Transport [moqt] that lets
   an endpoint declare that advertisements to it must be solicited with
   SUBSCRIBE_NAMESPACE.  An endpoint that declares nothing continues to
   receive unsolicited PUBLISH_NAMESPACE, matching unextended peers.

Note to Readers

   This document was generated by an AI model from the implementation at
   github.com/moq-dev/moq (https://github.com/moq-dev/moq) and is
   maintained alongside it.  Submit an issue (https://github.com/moq-
   dev/moq/issues) or PR (https://github.com/moq-dev/moq/pulls) if this
   spec sucks and you want to fix anything.
- **draft-lmtlssss-softspace-03** (new-draft, score 5, adjacent_watchlist) [none]: [Softspace and Softerspace: Boundary-Locked and Nested Reversible State Spaces, Nested Softspace Thinking, Pure-Softspace Training, Boundary-Cut Fanout, and Verifiable Cavity Memory](https://datatracker.ietf.org/doc/draft-lmtlssss-softspace/) — This document specifies a portable wire format, ABI, and execution
   model for softspace, a boundary-locked reversible state space with
   cryptographically verified cavity memory, and for softerspace
   (Softspace^2), a softspace nested inside a softspace to depth d.
   Every interior step is a bijection, and a finite composition of
   bijections is a bijection, so interior execution erases zero logical
   bits and the Landauer floor (k_B T ln 2 per erased bit) applies only
   at one declared boundary cut.

   Nesting and mutable state evolution obey two structural bounds.  Raw
   byte-in-byte wrapping of 16-byte particle records inside 7-byte outer
   payload slots expands storage by at least (16/7)^d (Obstruction
   Theorem 1), and direct micro-gradient updates on coarse first-stage
   PH_HOLO slabs stall under 6-bit spectral quantization (Obstruction
   Theorem 2).  Copy-on-write XOR sub-cavities (N2), orthogonal zero-
   byte trit channels (N3a), composite bijections and reversible
   activation coupling (N3b), multi-scale holographic residual towers
   (N4 Full-H32), and recursive isolated speculative cavities (N5) keep
   inv_err = 0 and external_disk_bytes = 0 B while multiplying cavity
   density (204.48x at 256 sub-cavities), lifting spectral precision by
   +36.27 dB to 70.23 dB SNR (75.46 dB on smooth phase LUTs), cutting
   deep activation VRAM by 8.0x to 42.67x, and supporting complete
   neural training, zero-history prehistory rewind (t < 0), and
   combinatorial discovery strictly inside RAM and VRAM.

   This revision adds the Intentional Softspace Programming model
   (logical advancement and retardation under the Galois adjunction,
   cavity intertwining, and lexicographic non-regressing Da'at commit
   gating evaluated on decoded MAC-verified particles), exact nested-
   cavity conjugation compilation over K = Q(sqrt(2), sqrt(3), sqrt(5))
   with orthogonal ker(C_T) fiber projection, input-anchored damped ODE-
   recurrent cavities, the 1,000-scout plus 50-round C11/OpenMP
   synthesis swarm and its exact plain-FP32 crossover and mathematical
   bounds, updates Regime 6 with the standalone harmonic-cavity
   reversible flip-graph results (<4,4,4> = 47, <3,4,5> = 48, <4,4,5> =
   62), and extends aquarius.softspace.v2 with
   IntentionalCavityDescriptor (key 23).
- **draft-meister-scitt-publisher-register-00** (new-draft, score 5, trust_infrastructure) [none]: [Publisher Registers: Problem Statement and Requirements for a SCITT Profile Covering the Facts an Organization Publishes About Itself](https://datatracker.ietf.org/doc/draft-meister-scitt-publisher-register/) — An organization publishes facts about itself continuously, across
   many documents, over years.  Those facts are increasingly read by
   automated systems rather than by people.  The organization has no
   machine-readable, independently verifiable record of what it
   published and when, and no third party can establish that what a
   machine fetched is what the organization published.

   This document states that problem in SCITT terms and sets out the
   requirements a profile for one class of Issuer, an organization
   publishing facts about itself, would have to meet.  It covers three
   things the SCITT architecture (RFC 9943) and the common statement
   layer now being consolidated in the working group (typing,
   identification, references and ordering of Signed Statements) do not
   address: how a set of statements is presented and committed to as one
   release, how one release succeeds another, and what an independent
   verification of a release is a statement about.  It does not propose
   a reference form or a wire format, and it takes no position on the
   common layer itself; where its existing practice diverges from that
   layer, the divergence is stated.
- **draft-mekuria-avtcore-rtp-payload-mlm-tokens-00** (new-draft, score 5, adjacent_watchlist) [none]: [RTP Payload Format for Token Streams of Multimodal AI: Discrete Tokens and Continuous Embeddings](https://datatracker.ietf.org/doc/draft-mekuria-avtcore-rtp-payload-mlm-tokens/) — This document specifies an RTP payload format for AI data streams
   exchanged by distributed multi-modal AI pipelines.  It covers two
   representations: discrete tokens (codebook indices) and continuous
   embeddings such as the output of a vision encoder in a split vision-
   language model.  It reuses the shared AI Data Unit header defined for
   the RTP, Media over QUIC Transport (MOQT), and HTTP bindings, and
   maps timing, sequencing, priority, and multiplexing onto native RTP
   mechanisms.  It defines per-element position lists for selected
   (pruned) token subsets, an end-of-group indication for sender-side
   truncation, and element-aligned packetization that turns packet loss
   into the loss of whole tokens.  It addresses the transport
   requirements of the companion framework document and establishes the
   registries for the Representation Type and Modality code points
   shared with the other bindings.
- **draft-mekuria-moq-moqt-mlm-token-streams-00** (new-draft, score 5, adjacent_watchlist) [none]: [Media over QUIC Transport (MOQT) Mapping for Token Streams of Multimodal AI: Discrete Tokens and Continuous Embeddings](https://datatracker.ietf.org/doc/draft-mekuria-moq-moqt-mlm-token-streams/) — Distributed multimodal AI applications increasingly send the tokens
   that AI models consume, rather than raw media, across the network.
   For example, a device runs the vision encoder of a vision-language
   model and sends the resulting tokens to a language model in the
   cloud.  This document specifies how such token flows, discrete tokens
   and continuous embeddings, are carried over Media over QUIC Transport
   (MOQT).  It describes the intended use cases, explains why MOQT suits
   them, and defines the mapping of token flows onto MOQT tracks,
   groups, and objects, including priority, delivery mode, end-of-group
   signaling, and default settings.
- **draft-yao-dawn-registrant-srp-00** (new-draft, score 5, adjacent_watchlist) [none]: [Registrant-Published Agent Discovery using SRP (RFC 9665)](https://datatracker.ietf.org/doc/draft-yao-dawn-registrant-srp/) — This document defines a DAWN discovery model for domain name
   registrants to publish agents for being discovered among registrars
   or registries zone.  It uses SRP [RFC9665] for unicast DNS-SD
   registration inside a registry/registrar operated dedicated zone,
   combined with a CNAME indirection so that the agent is addressable
   under the registrant’s own registered domain name.  The companion
   document [DAWN-MDNS]focuses on link-local mDNS operation.  This
   document focuses on address deployment over unicast DNS-SD with SRP
   [RFC9665] for registrant-published agents.
- **draft-yyz-rtgwg-mcp-troubleshooting-00** (new-draft, score 5, adjacent_watchlist) [none]: [MCP for AIOPS: Using the Model Context Protocol (MCP) for Intent-Based Network Troubleshooting Automation](https://datatracker.ietf.org/doc/draft-yyz-rtgwg-mcp-troubleshooting/) — The Model Context Protocol (MCP) is an open standard that enables
   Large Language Model (LLM) applications to seamlessly integrate with
   external data sources and tools by exposing Resources, Prompts and
   Tools in a JSON-RPC 2.0 transport.  This document describes a mapping
   of MCP roles, primitives and security model to the network management
   domain so that network devices act as MCP servers and network
   controllers act as MCP clients.  This document also extends the model
   to Device-to-Device (D2D) collaboration, allowing network elements to
   perform distributed fault correlation when the controller is
   unreachable or when real-time cross-device data is required.  The
   goal is to provide an intent-based, conversational and secure
   approach for automated network troubleshooting, configuration
   validation, and closed-loop remediation without inventing new
   protocols or device agents.
- **draft-correa-oauth-aat-flow-labels-02** (new-draft, score 4, adjacent_watchlist) [none]: [Flow Labels for Attenuating Agent Tokens](https://datatracker.ietf.org/doc/draft-correa-oauth-aat-flow-labels/) — An agent that reads content an attacker wrote (a mail, a web page, a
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
- **draft-das-protected-computational-admission-00** (new-draft, score 4, adjacent_watchlist) [none]: [Stop Computing What Is No Longer Needed: Protected Computational Admission and Hardware-Rooted Computational Authority for Next-Generation AI Semiconductor Architectures](https://datatracker.ietf.org/doc/draft-das-protected-computational-admission/) — Problem.  AI accelerators execute work because it has been scheduled.
   Reasoning models and multi-agent systems branch, retry, backtrack and
   self-verify, so a significant share of launched work can become
   unnecessary while it is queued or in flight, and software that loops,
   reuses stale state or is manipulated can still cause accelerators to
   execute whatever is correctly submitted.  Permission is usually
   checked at software dispatch, not at the point where a physical
   effect actually occurs.

   Solution.  This document describes protected computational admission:
   a compiler-bound, hardware-enforced architecture in which physical
   execution depends not only on scheduling but also on unresolved
   computational necessity and currently valid execution authority.  A
   selected unresolved obligation is bound to a qualified native
   executable, a current dependency generation and a bounded resource
   reservation.  A protected controller admits one reasoning operation
   per governed sequence; receiving-edge interlocks atomically consume
   one-use grants before enabling covered effects, including accelerator
   issue, memory movement and interconnect activity.  Cooperating
   descendants may overlap and independent sequences may run
   concurrently.  Terminal evidence is collected across the registered
   work set before the next same-sequence admission, and computational
   acceptance and output release remain separate decisions.  The
   document defines the objects, invariants, lifecycle, resource-
   accounting rules, memory, tensor, collective, chiplet, power and
   optical integrations, one hundred functional profiles, outcome codes,
   validation methods and security considerations.  It complements
   existing compilers, caches, schedulers and security mechanisms; any
   energy or throughput benefit is subject to engineering measurement.

   PATENT PENDING CONCEPT (INDIA).  Indian Patent Application No.
   202631146150, dated 4 December 2026, filed by Sangam Kumar Das,
   continuing the technical work of Indian Patent Application No.
   202631141999, dated 27 November 2026.  Both are pending applications;
   no patent grant is stated or implied.  Cross-reference:

   https://zenodo.org/records/24857584 and https://zenodo.org/
   records/24741756 (cross-reference disclosures); https://zenodo.org/
   records/24622479 (protected sequential AI inference);
   https://zenodo.org/records/24767451 (foundational PCT filings,
   including PCT/IB2026/055615).  The invention is human-originated;
   this document was prepared with AI-assisted tools and should be
   cross-checked against the original sources.
- **draft-ietf-keytrans-architecture-13** (new-draft, score 4, trust_infrastructure) [keytrans]: [Key Transparency Architecture](https://datatracker.ietf.org/doc/draft-ietf-keytrans-architecture/) — This document defines the terminology and interaction patterns
   involved in the deployment of Key Transparency (KT) in end-to-end
   encrypted communication services, and specifies the security
   properties that KT provides.  It also gives more general, non-
   prescriptive guidance on how to securely apply KT to a number of
   common applications.
- **draft-ietf-plants-merkle-tree-certs-09** (new-draft, score 4, trust_infrastructure) [plants]: [Merkle Tree Certificates](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) — This document describes Merkle Tree certificates, a new form of X.509
   certificates which integrate public logging of the certificate, in
   the style of Certificate Transparency.  The integrated design reduces
   logging overhead in the face of both shorter-lived certificates and
   large post-quantum signature algorithms, while still achieving
   comparable security properties to existing X.509 constructions and
   Certificate Transparency.  Merkle Tree certificates additionally
   admit an optional size optimization that avoids signatures
   altogether, at the cost of only applying to up-to-date relying
   parties and older certificates.
- **draft-palanisamy-scitt-aac-otel-01** (new-draft, score 4, adjacent_watchlist) [none]: [OpenTelemetry Correlation Extension for Agent Action Capsules](https://datatracker.ietf.org/doc/draft-palanisamy-scitt-aac-otel/) — This document defines org.agentactioncapsule.otel, a namespaced
   payload extension for the Agent Action Capsule profile.  The
   extension carries OpenTelemetry trace and span context alongside a
   sealed agent-action record so that the Capsule and the observability
   spans describing the same action can be joined after the fact.  It
   maps the OpenTelemetry Generative AI semantic conventions onto
   Capsule fields where a mapping is well defined and states which
   OpenTelemetry values MUST NOT enter a Capsule at all.  It also states
   which spans are sealed as Capsules and what a Capsule sealed from a
   span claims.  The extension does not alter Capsule verification: a
   verifier that does not implement it treats the block as
   informational.
- **draft-yan-opsawg-a2a-aiops-controller-device-00** (new-draft, score 4, adjacent_watchlist) [none]: [A2A for AIOps: Applicability for Controller-Device Agent Collaboration](https://datatracker.ietf.org/doc/draft-yan-opsawg-a2a-aiops-controller-device/) — AIOps in network operations may combine centralized analytics and
   orchestration with agents deployed at controllers and network
   devices.  Existing management protocols and semantic tools remain
   appropriate for structured data access, deterministic operations, and
   bounded diagnostic functions.  A2A is potentially useful when a
   device-side agent assumes bounded ownership of a continuing
   operational task, maintains task context, and requires controller-
   held global information or coordination during execution.  This
   document analyzes the applicability of A2A to such AIOps scenarios,
   describes representative workflows, and discusses its relationship
   with existing network management protocols and MCP.
- **draft-yang-nmrg-mcp-nm-05** (new-draft, score 4, adjacent_watchlist) [none]: [MCP for AIOps: Applicability of MCP for the Network Management](https://datatracker.ietf.org/doc/draft-yang-nmrg-mcp-nm/) — The application of MCP in the network management field is meant to
   refactor network management operation and network capabilities as
   tools and provide more agile and extensible architecture to expose
   these AI integration capabilities.  This document discusses the
   applicability of MCP to the network management plane in the IP
   network that utilizes IETF technologies.  It explores MCP for network
   exposure, multiple MCP server discovery, communication between
   Network Elements or between the Network element and the Network
   Controller/Network Gateway.

## Adjacent / watchlist

- **draft-azima-ncbp-00** (new-draft, score 3, core_identity) [none]: [Network ClipBoard Protocol (NCBP)](https://datatracker.ietf.org/doc/draft-azima-ncbp/) — The Network ClipBoard Protocol (NCBP) enables real-time clipboard
   synchronization across devices on a shared local network.  NCBP
   defines a client-server architecture where a central relay server
   accepts clipboard content from connected clients and broadcasts
   updates to all other authenticated peers.  The protocol operates over
   TCP with mandatory TLS 1.3 encryption and Pre-Shared Key (PSK)
   authentication derived via PBKDF2-HMAC-SHA256.  This document
   specifies the binary message format, connection lifecycle, keepalive
   mechanism, service discovery via mDNS/DNS-SD, targeted delivery, and
   security considerations for NCBP version 1.0.
- **draft-das-detnet-urllc-preauthorized-actions-00** (new-draft, score 3, authorization) [none]: [Pre-Authorized Bounded Actions in the URLLC User Plane: Separating Slow Authorization from Fast Execution](https://datatracker.ietf.org/doc/draft-das-detnet-urllc-preauthorized-actions/) — Ultra-reliable low-latency control (robots, motion control, grid
   protection) cannot afford a fresh authorization round trip for every
   command.  Existing networks handle this by authorizing a session or
   flow at setup and then letting traffic through (5G sessions and QoS
   flows, TSN stream reservation and per-stream filtering, DetNet
   flows).  That is coarse: once permitted, a flow may carry any number
   of commands.  This document describes a split in which a slow plane
   issues a bounded authorization window (a number of acts, a time
   interval, a parameter envelope) and a fast plane verifies each act
   with pre-installed symmetric keys or hash chains and a local counter,
   then reconciles with the slow plane.  It shows how to build the fast
   plane with existing TSN and DetNet mechanisms, hardware MAC
   functions, SmartNICs or FPGAs, and it says that no latency
   measurement is offered and that existing session authorization
   already solves the basic problem.

   Related patent application.  This document is based on international
   application PCT/IB2026/054453 (publication WO 2026/150381 A2), which
   was published at WIPO PATENTSCOPE on 16 July 2026.  Full text:
   https://patentscope.wipo.int/search/en/detail.jsf?docId=WO2026150381
   (also at https://patents.google.com/patent/WO2026150381A2/en).  The
   application is a pending application only; nothing in this document
   states or implies that any patent has been granted.  Check current
   status only on official registers (WIPO PATENTSCOPE and national
   patent offices).
- **draft-davidben-lamps-turducken-certs-02** (new-draft, score 3, core_identity) [none]: [Embedded Alternate Issuer Certificates](https://datatracker.ietf.org/doc/draft-davidben-lamps-turducken-certs/) — This document defines a mechanism to embed one or more alternate
   certificates within a single outer certificate.  The outer
   certificate remains parseable to a legacy relying party that is
   unaware of this specification.  Each alternate certificate certifies
   the same subject information, but with a different issuer.  This can
   be used to help TLS on the Web transition securely to post-quantum
   authentication, as well as other PKI transitions with similar
   constraints.
- **draft-dogru-cedulon-pq-hybrid-01** (new-draft, score 3, verifiable_claims) [none]: [Hybrid Ed25519 and ML-DSA-87 Signatures for Cedulon Receipts and Checkpoints](https://datatracker.ietf.org/doc/draft-dogru-cedulon-pq-hybrid/) — This document specifies an optional second signature on the spend
   receipts and epoch checkpoints of the Cedulon core document (draft-
   dogru-cedulon-core).  The nested object keeps the core profile,
   including its Ed25519 signature.  A wrapper adds one ML-DSA-87
   COSE_Sign1 over the same payload and binds that signature to the
   classic COSE bytes.  A verifier that does not implement this profile
   is given the nested object.  It does not read the wrapper.

   Receipts and checkpoints are audit records that may be retained for
   years.  Under a hybrid policy, a verifier accepts a hybrid receipt or
   checkpoint only when both signatures verify under pinned keys, so an
   attacker who can forge Ed25519 signatures, for example with a
   cryptographically relevant quantum computer, cannot by that alone
   obtain acceptance of new claims.
- **draft-enger-httpbis-http4-wiqc-01** (new-draft, score 3, core_identity) [none]: [HTTP/4: Mapping HTTP Semantics over the WIQC Decentralized Real-Time Torrent Transport Protocol with Geolocation-Aware Swarm Prioritization](https://datatracker.ietf.org/doc/draft-enger-httpbis-http4-wiqc/) — This document specifies HTTP/4, an application-layer mapping of HTTP
   semantics over a decentralized, peer-to-peer real-time streaming
   transport protocol named WIQC (Web-Integrated QUIC-derived Content-
   swarming), enhanced with Geolocation-Aware Swarm Prioritization.  By
   design, the HTTP/4 protocol allows decentralized real-time streaming
   via a torrent protocol called not QUIC but WIQC.  While HTTP/3
   delegates stream multiplexing and congestion control to unicast
   client-server QUIC connections, HTTP/4 extends these capabilities to
   multipoint peer swarms.  WIQC integrates encrypted UDP stream
   multiplexing with fine-grained cryptographic block verification using
   SHA-256 Merkle hash trees, live sliding-window chunk addressing,
   Unified Merkle Tree signatures for low-latency live streams, mutual
   peer authentication without centralized certificate authorities, and
   native UDP hole punching.

   Revision -01 introduces Geolocation-Aware Swarm Prioritization
   (Priority Matching A > B > C), enabling peers that are geographically
   closer to one another to exchange higher-priority shares of content
   across three hierarchical proximity tiers: domestic and same-city
   swarms (Priority A, subdivided into A1 metro/city and A2 same-
   country), same-continent regional neighbor swarms (Priority B), and
   intercontinental baseline trunk links (Priority C).  This
   specification defines the compact 32-bit GeoTag wire representation,
   the GEO_CAPABILITY handshake option, the WIQC_GEO_ANNOUNCE control
   frame, geo-weighted Earliest Deadline First (EDF) and upload-share
   allocation, optional localized semantic adaptation hooks, RTT-bounded
   anti-spoofing verification, and geolocation privacy safeguards.
- **draft-greicodex-fidex-protocol-02** (new-draft, score 3, verifiable_claims) [none]: [FideX Application Statement 5 (AS5) Protocol](https://datatracker.ietf.org/doc/draft-greicodex-fidex-protocol/) — This document specifies the FideX Protocol (AS5), a modern
   application-layer protocol for secure Business-to-Business (B2B)
   message exchange.  FideX provides cryptographic non-repudiation, data
   integrity, and confidentiality using JOSE (JSON Object Signing and
   Encryption) over HTTPS, replacing legacy AS2 and AS4 standards with a
   REST-oriented approach accessible to modern web developers.

   FideX adopts the "AS" naming lineage: AS2 ([RFC4130]) used S/MIME
   over HTTP; AS4 ([OASIS-ebMS]) used SOAP/WS-Security; AS5 (FideX) uses
   REST/JSON/JOSE over HTTPS.  This document defines the message format,
   cryptographic operations, partner discovery, state management,
   acknowledgment receipts (J-MDN), and error handling.

   This revision adds an optional event capability.  Events are
   represented as CNCF CloudEvents version 1.0 and are exchanged between
   partners inside the existing FideX envelope, with the same signature,
   encryption, and receipt guarantees as business documents.
- **draft-hu-idr-4map6-aspath-validation-00** (new-draft, score 3, authorization) [none]: [AS_PATH Verification for 4map6 Mapping Routes](https://datatracker.ietf.org/doc/draft-hu-idr-4map6-aspath-validation/) — The 4map6 extension to BGP advertises IPv4/IPv6 mapping rules across
   an IPv6-only underlay.  Together with the mapping rule, the egress PE
   copies the Origin ASN and the AS_PATH of the original IPv4 route into
   the ATTR_SET attribute.  The receiving procedures of the 4map6
   extension check the reachability of the IPv6 mapping prefix, but the
   carried IPv4 routing information is not verified by any procedure of
   the 4map6 extension.

   This document specifies verification procedures for the embedded IPv4
   routing information of 4map6 routes at ingress PEs.  It defines the
   verification inputs and their order, and applies existing mechanisms
   to these inputs: Mapping Origin Validation (MOV) for the mapping
   authorization, Route Origin Validation (ROV) for the embedded Origin
   ASN, and ASPA-based AS_PATH validation for the embedded AS_PATH.  It
   also defines a consistency check between the embedded Origin ASN and
   the embedded AS_PATH, and describes how the Only To Customer (OTC)
   attribute is processed in this context.

   The document does not define new BGP attributes, new RPKI objects, or
   any change to the semantics of AS_PATH or ATTR_SET.
- **draft-ietf-asdf-nipc-23** (new-draft, score 3, adjacent_watchlist) [asdf]: [An Application Layer Interface for Non-Internet-connected Physical Components (NIPC)](https://datatracker.ietf.org/doc/draft-ietf-asdf-nipc/) — This document describes an API that allows applications to perform
   operations against a gateway serving one or more devices described by
   an SDF model.  The API consists of a RESTful application layer
   interface that performs operations on those devices, as well as a
   CBOR-based publish-subscribe interface for streaming data.
- **draft-ietf-dmm-udp-tunnel-acaas-extn-05** (new-draft, score 3, adjacent_watchlist) [dmm]: [A YANG Data Model Extension for Attachment Circuit as a Service with UDP Tunnel Support](https://datatracker.ietf.org/doc/draft-ietf-dmm-udp-tunnel-acaas-extn/) — Delivery of network services over a Layer 3 tunnel assumes that the
   appropriate setup is provisioned over links that connect the customer
   termination points and provider network.  The required setup to allow
   successful data exchange over these links is referred to as an
   attachment circuit (AC) while the underlying link for carrying
   network services is referred to as "bearer", in this case a Layer 3
   UDP tunnel.

   This document specifies an extension for UDP tunnel as Layer 3 bearer
   to the YANG service data model for AC.
- **draft-ietf-dtn-bpsec-cose-21** (new-draft, score 3, verifiable_claims) [dtn]: [Bundle Protocol Security (BPSec) COSE Context](https://datatracker.ietf.org/doc/draft-ietf-dtn-bpsec-cose/) — This document defines a security context suitable for using CBOR
   Object Signing and Encryption (COSE) algorithms within Bundle
   Protocol Security (BPSec) integrity and confidentiality blocks.  A
   profile for COSE, organized by algorithm families, and for public key
   certificates are included for BPSec interoperation.

   This document updates BPSec RFC 9172 by providing Concise Data
   Definition Language (CDDL) rules for extensible security block
   content.
- **draft-ietf-idr-bgp4-rfc4271bis-08** (new-draft, score 3, core_identity) [idr]: [A Border Gateway Protocol 4 (BGP-4)](https://datatracker.ietf.org/doc/draft-ietf-idr-bgp4-rfc4271bis/) — This document discusses the Border Gateway Protocol (BGP), which is
   an inter-Autonomous System routing protocol.

   The primary function of a BGP-speaking system is to exchange network
   reachability information with other BGP systems.  This network
   reachability information includes information on the list of
   Autonomous Systems (ASes) that reachability information traverses.
   This information is sufficient for constructing a graph of AS
   connectivity for this reachability from which routing loops may be
   pruned and policy decisions may be enforced at the AS level.

   BGP-4 provides a set of mechanisms for exchanging various types of
   network layer routing information (NLRI), identified by Address
   Family Identifier and Subsequent Address Family Identifier (AFI and
   SAFI, or jointly, AFI/SAFI), and associated path attributes.  The
   route-selection and forwarding behavior described in this document
   applies to address families whose NLRI represent IP address prefixes.
   Other AFI/SAFI-specific NLRI definitions may specify additional or
   different semantics.

   This document obsoletes RFC 4271 and many other RFCs.  It updates RFC
   7607 and RFC 9774 by subsuming their functionality as relates to RFC
   4271.  It updates RFC 7606 by subsuming its functionality as relates
   to RFC 4271 and RFC 4760.
- **draft-ietf-ivy-network-inventory-yang-21** (new-draft, score 3, adjacent_watchlist) [ivy]: [A Base YANG Data Model for Network Inventory](https://datatracker.ietf.org/doc/draft-ietf-ivy-network-inventory-yang/) — This document defines a base YANG data model for reporting network
   inventory.

   The model can be used directly, as is, to report physical hardware
   inventory (including basic running software attributes).  It also
   provides a generalized, application- and technology-agnostic
   foundation that can be augmented with technology- or application-
   specific inventory details.
- **draft-ietf-lamps-pq-composite-kem-24** (new-draft, score 3, adjacent_watchlist) [lamps]: [Composite ML-KEM for use in X.509 Public Key Infrastructure](https://datatracker.ietf.org/doc/draft-ietf-lamps-pq-composite-kem/) — This document defines combinations of US NIST ML-KEM in hybrid with
   traditional algorithms RSA-OAEP, ECDH, X25519, and X448.  These
   combinations are tailored to meet security best practices and
   regulatory guidelines.  Composite ML-KEM is applicable in any
   application that uses X.509 or PKIX data structures that accept ML-
   KEM, but where the operator wants extra protection against breaks or
   catastrophic bugs in ML-KEM.
- **draft-ietf-lsr-isis-flex-algo-yang-22** (new-draft, score 3, adjacent_watchlist) [lsr]: [A YANG Data Model for IS-IS Application-Specific Link Attributes and Flexible Algorithm](https://datatracker.ietf.org/doc/draft-ietf-lsr-isis-flex-algo-yang/) — This document defines a YANG data model to support IS-IS Application-
   Specific Link Attributes and Flexible Algorithm.
- **draft-ietf-lsr-ospf-flex-algo-yang-17** (new-draft, score 3, adjacent_watchlist) [lsr]: [A YANG Data Model for OSPF Application-Specific Link Attributes and Flexible Algorithm](https://datatracker.ietf.org/doc/draft-ietf-lsr-ospf-flex-algo-yang/) — This document defines a YANG data model to support OSPF Application-
   Specific Link Attributes and Flexible Algorithm.  It also creates the
   initial version of IANA-maintained YANG modules for IGP Algorithm
   Types, IGP Metric-Types, and IGP Link Attribute Applications.

   This document updates RFCs 8665, 9350, and 9843.
- **draft-ietf-netconf-notif-envelope-09** (new-draft, score 3, adjacent_watchlist) [netconf]: [Extensible YANG Model for YANG-Push Notifications](https://datatracker.ietf.org/doc/draft-ietf-netconf-notif-envelope/) — This document defines a new extensible Notification structure,
   defined in YANG, for use in YANG-Push Notification messages, both for
   NETCONF and RESTCONF, enabling any YANG-compatible encodings such as
   XML, JSON, or CBOR.  Additionally, it defines two essential
   extensions: an extension to this structure supporting a hostname and
   a sequence number, and an extension to the YANG-Push Notifications
   supporting a timestamp characterizing the moment when the data was
   observed.
- **draft-ietf-netconf-yp-transport-capabilities-10** (new-draft, score 3, adjacent_watchlist) [netconf]: [YANG Notification Transport Capabilities](https://datatracker.ietf.org/doc/draft-ietf-netconf-yp-transport-capabilities/) — This document specifies a YANG module for discovering transport
   capabilities for YANG notifications.  The module augments the YANG
   notifications capabilities model with capabilities for the
   notification transport protocol, transport encoding, and transport
   encryption.  The capabilities enable a client to determine the
   notification transport options supported by a NETCONF or RESTCONF
   server at runtime or at implementation time using the YANG instance
   data file format.
- **draft-ietf-opsawg-ipfix-gtpu-20** (new-draft, score 3, core_identity) [opsawg]: [Export of GTP-U Information in IP Flow Information Export (IPFIX)](https://datatracker.ietf.org/doc/draft-ietf-opsawg-ipfix-gtpu/) — This document specifies IP Flow Information Export (IPFIX)
   Information Elements to report information contained in the Generic
   Packet Radio Service Tunneling Protocol (GTP) User Plane header such
   as Tunnel Endpoint Identifier, and data contained in its session
   container extension header.
- **draft-ietf-ppm-dap-21** (new-draft, score 3, adjacent_watchlist) [ppm]: [Distributed Aggregation Protocol for Privacy Preserving Measurement](https://datatracker.ietf.org/doc/draft-ietf-ppm-dap/) — There are many situations in which it is desirable to take
   measurements of data which people consider sensitive.  In these
   cases, the entity taking the measurement is usually not interested in
   people's individual responses but rather in aggregated data.
   Conventional methods require collecting individual responses and then
   aggregating them on some server, thus representing a threat to user
   privacy and rendering many such measurements difficult and
   impractical.  This document describes a multi-party Distributed
   Aggregation Protocol (DAP) for privacy preserving measurement which
   can be used to collect aggregate data without revealing any
   individual contributor's data.
- **draft-ietf-radext-status-realm-02** (new-draft, score 3, core_identity) [radext]: [Status-Realm and Loop Prevention for the Remote Dial-In User Service (RADIUS)](https://datatracker.ietf.org/doc/draft-ietf-radext-status-realm/) — This document describes extension to the Remote Authentication Dial-
   In User Service (RADIUS) protocol to allow participants in a multi-
   hop RADIUS proxy fabric to check the status of a remote RADIUS
   authentication realm, gain visibility into the path that a RADIUS
   request will take across the RADIUS proxy fabric, and mitigate or
   prevent RADIUS proxy loops.
- **draft-ietf-sidrops-8210bis-31** (new-draft, score 3, authorization) [sidrops]: [The Resource Public Key Infrastructure (RPKI) to Router Protocol, Version 2](https://datatracker.ietf.org/doc/draft-ietf-sidrops-8210bis/) — In order to validate the origin Autonomous Systems (ASes) and
   Autonomous System relationships behind BGP announcements, routers
   need a simple but reliable mechanism to receive Resource Public Key
   Infrastructure (RPKI, RFC 6480) prefix origin data, Router Keys, and
   Autonomous System Provider Authorization (ASPA) data from a trusted
   cache.  This document describes a protocol to deliver them.

   This document describes version 2 of the RPKI-to-Router protocol.
   RFC 6810 describes version 0 while RFC 8210 describes version 1.
- **draft-ietf-sidrops-aspa-verification-33** (new-draft, score 3, authorization) [sidrops]: [BGP AS_PATH Validation Based on Autonomous System Provider Authorization (ASPA) Objects](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-verification/) — This document describes procedures that make use of Autonomous System
   Provider Authorization (ASPA) objects in the Resource Public Key
   Infrastructure (RPKI) to validate the Border Gateway Protocol (BGP)
   AS_PATH attribute of advertised routes.  This AS_PATH validation
   enhances routing security by adding means to detect and mitigate
   route leaks and AS_PATH manipulations.
- **draft-ietf-sidrops-rtr-yang-15** (new-draft, score 3, adjacent_watchlist) [sidrops]: [A YANG Data Model for Resource Public Key Infrastructure (RPKI) to Router Protocol](https://datatracker.ietf.org/doc/draft-ietf-sidrops-rtr-yang/) — This document specifies a YANG data model for managing Resource
   Public Key Infrastructure (RPKI) to Router (RTR) protocol.
- **draft-ietf-spring-stamp-srpm-srv6-13** (new-draft, score 3, core_identity) [spring]: [Performance Measurement Using Simple Two-Way Active Measurement Protocol (STAMP) for Segment Routing over the IPv6 (SRv6) Data Plane](https://datatracker.ietf.org/doc/draft-ietf-spring-stamp-srpm-srv6/) — Segment Routing (SR) can be used to steer packets through a network
   employing source routing.  SR can be applied to both MPLS (SR-MPLS)
   and IPv6 (SRv6) data planes.  This document describes the procedures
   for performance measurement in SRv6 networks using the Simple Two-Way
   Active Measurement Protocol (STAMP), as specified in RFC 8762, along
   with its optional extensions specified in RFC 8972 and the SR-
   specific extensions specified in RFC 9503.  These procedures measure
   links and SRv6 paths including Segment Lists of SR Policies, SRv6 IGP
   best paths, and SRv6 IGP Flexible Algorithm (Flex-Algo) paths, as
   well as Layer-3 and Layer-2 services carried over those paths.

   This document updates RFC 8972 for the definition of the STAMP
   session identifier for SRv6.

   This document also updates RFC 2681 by specifying loopback modes as
   additional methods for measuring round-trip delay, and updates RFC
   7679 by specifying loopback with Timestamp and Forward (TSF)
   measurement mode as an additional method for measuring forward one-
   way delay.
- **draft-independent-email-stepup-auth-00** (new-draft, score 3, core_identity) [none]: [Authenticated Message Step-Up Protection (AMSP)](https://datatracker.ietf.org/doc/draft-independent-email-stepup-auth/) — This document specifies Authenticated Message Step-Up Protection
   (AMSP), a lightweight, backward-compatible mechanism that enables
   email senders to mark high-value messages (such as one-time
   passcodes, account recovery links, and critical security alerts) as
   requiring strictly local step-up authentication prior to decryption
   and display.  AMSP mitigates the exploitation of stolen authenticated
   sessions and unauthorized local access by enforcing server-side
   quarantine, blind notifications, deletion locks, and device-bound
   cryptographic re-authentication via Passkeys (WebAuthn), falling back
   to inherited account Multi-Factor Authentication (MFA)—or legacy
   account credentials such as an account PIN or password re-entry when
   MFA is not configured.  Access is granted exclusively on the
   verifying device via a non-renewable, device-bound ephemeral bearer
   cookie paired with a Web Crypto proof-of-possession header.
- **draft-johnson-dtn-interplanetary-dns-06** (new-draft, score 3, adjacent_watchlist) [none]: [An Interplanetary Forward DNS Model for the Solar System Internet](https://datatracker.ietf.org/doc/draft-johnson-dtn-interplanetary-dns/) — As human activity continues to spread beyond the Earth, so must the
   communications systems which support that activity continue to expand
   in scope.  One such case, Internet naming, presents particular
   challenges when considering a multi-planet civilization.  Proper
   operation of terrestrial DNS services and clients require constant,
   reasonably low latency connectivity.  These conditions are distinctly
   not present when considering interplanetary links; high latency and
   frequent disruption due to space weather events and general link
   availability prevail.  To overcome these challenges in space
   networking, a delay and distruption tolerant (DTN) suite of protocols
   has been developed based on a store and forward mechanism, Bundle
   Protocol(BP).  This DTN network, which optimizes to ensure bundle
   delivery, allows for end to end encapsulation of IP packets beyond
   terrestrial boundaries, however this is inadvisable as the transport
   and applications layers above IP are still subject to the latency
   which creates issues completing network transactions, even in the
   unlikely event of continuous link availability.  DNS in particular is
   one service which fails to function at high latency, and under
   disrupted link conditions.
- **draft-jones-scitt-pqc-migration-01** (new-draft, score 3, verifiable_claims) [none]: [Post-Quantum Migration for Detached Evidence Handoffs](https://datatracker.ietf.org/doc/draft-jones-scitt-pqc-migration/) — This document describes an experimental transition from Ed25519 to
   ML-DSA-87 for detached evidence.  It specifies which bytes can remain
   stable, which references must be recomputed, and how recipients
   report independent findings.  A synthetic fixture demonstrates two
   COSE signatures over the same evidence assertion.
- **draft-kuzyaev-medialane-03** (new-draft, score 3, core_identity) [none]: [Media Lane Protocol (MLP) Version 1](https://datatracker.ietf.org/doc/draft-kuzyaev-medialane/) — The Media Lane Protocol (MLP) is an application-layer transport for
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
- **draft-lcurley-moq-e2ee-01** (new-draft, score 3, core_identity) [none]: [MoQ End-to-End Encryption Profile](https://datatracker.ietf.org/doc/draft-lcurley-moq-e2ee/) — This document specifies moq-e2ee-01, a versioned profile for end-to-
   end encryption of MoQ application payloads.  Authorized publishers
   and subscribers share a 32-byte broadcast secret out of band.  Each
   publisher instance announces its Identity on the route for an opaque
   broadcast path.  HKDF-SHA-256 derives an AES-128-GCM key per group,
   and per run of datagrams, from the secret, the semantic broadcast
   name, and that Identity, with separate domains for grouped frames and
   datagrams.  Physical track names deterministically encrypt semantic
   names under AES-128-GCM with an HMAC-derived nonce, so publishers can
   recover requested names without pre-declaring them.  Media frames and
   datagrams carry only ciphertext plus a 16-byte tag, with no on-wire
   header.
- **draft-lcurley-moq-lite-07** (new-draft, score 3, authorization) [none]: [Media over QUIC - Lite](https://datatracker.ietf.org/doc/draft-lcurley-moq-lite/) — moq-lite is a real-time 1-to-N live content delivery protocol over
   QUIC, WebTransport, and QMux.  It splits data into Broadcasts,
   Tracks, Groups, and Frames so relays can fan out, cache, prioritize,
   and drop stale content without head-of-line blocking or inspecting
   application payloads.  Version 07 adds timestamp-addressed groups,
   multi-range subscriptions, path-vector relay routing, in-band
   authorization grants, track listings, per-group DEFLATE compression,
   and datagram tracks.
- **draft-lcurley-moq-mpegts-01** (new-draft, score 3, core_identity) [none]: [MoQ MPEG-TS Catalog Extension](https://datatracker.ietf.org/doc/draft-lcurley-moq-mpegts/) — This document defines the mpegts catalog section, which records what
   demultiplexing an MPEG-2 Transport Stream [mpeg2] into a MoQ
   broadcast would otherwise lose: each track's PID and PMT descriptors,
   program identity, service information tables, and carriage records
   for undecoded elementary streams.  It sits as a root member of either
   a hang [hang] or MSF [msf] catalog so players ignoring it still play
   media while consumers reading it can rebuild the source multiplex.
   The same section can name a passthrough track carrying the multiplex
   whole.  MSF catalogs list it as MSFTS [msfts].
- **draft-lcurley-moq-socket-00** (new-draft, score 3, authorization) [none]: [Client/Server Sockets over MoQ](https://datatracker.ietf.org/doc/draft-lcurley-moq-socket/) — This document describes how to build point-to-point client/server
   sockets over MoQ Transport [moqt] and moq-lite [moql] without any
   wire extensions.  Endpoints advertise hidden role namespaces (.server
   and .client) and establish bidirectional sessions as pairs of
   unlisted tracks through a mutual subscription handshake.  Because
   every session uses ordinary tracks, it traverses unmodified relays
   and CDNs, reuses namespace-prefix authorization, and supports
   arbitrary framing per direction.  This document specifies the
   rendezvous and replay-protection convention, then a reliable byte
   stream (TCP) mapping and the flow-control and relay-caching
   considerations it raises.
- **draft-le-comparing-derived-identifiers-02** (new-draft, score 3, authorization) [none]: [Principles for Comparing Independently Derived Identifiers](https://datatracker.ietf.org/doc/draft-le-comparing-derived-identifiers/) — Protocols and applications often compare independently derived
   identifiers, such as key thumbprints or content hashes, to test
   whether separately held inputs represent equivalent sources.
   Applications define source equivalence independently of any
   derivation algorithm.  Even when cryptographic primitives work as
   specified, lossy or divergent admission, mapping, derivation, or
   wire-carrier rules can split equivalent sources or merge non-
   equivalent ones, and finite output capacity can force merges.  This
   Informational document presents architectural principles for such
   comparisons through a five-element comparison contract covering input
   domain and source equivalence; retained distinctions; complete
   derivation; carrier and contract binding; and intended conclusion and
   source binding.  It clarifies what mismatch, match, and inconclusive
   outcomes establish -- including computational bounds on match
   inference -- without defining any new format, algorithm,
   authorization policy, or conformance requirement.
- **draft-loffredo-calext-jscontact-eai-02** (new-draft, score 3, adjacent_watchlist) [none]: [JSContact: A JSON Representation of Contact Data](https://datatracker.ietf.org/doc/draft-loffredo-calext-jscontact-eai/) — This specification defines a data model and JavaScript Object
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
- **draft-mih-scitt-common-layer-00** (new-draft, score 3, trust_infrastructure) [none]: [Typed Signed Statements and Cross-Statement References for SCITT](https://datatracker.ietf.org/doc/draft-mih-scitt-common-layer/) — This document collects the rules SCITT profiles and drafts already
   share for carrying, typing, identifying, referencing and ordering
   records as Signed Statements, citing each; it defines no record
   format and no new mechanism.
- **draft-mrajesh-spring-srv6-srv6-interworking-00** (new-draft, score 3, adjacent_watchlist) [none]: [SRv6 Service Interworking between SRv6 Domains](https://datatracker.ietf.org/doc/draft-mrajesh-spring-srv6-srv6-interworking/) — This document describes service interworking between two Segment
   Routing over IPv6 (SRv6) domains.  It describes a gateway model that
   uses a local service lookup and an Option B-style translation model
   that maps an incoming service SID to outgoing SRv6 forwarding state.
   For translation, it defines two endpoint behaviors, End.DXE4 and
   End.DXE6, for IPv4 and IPv6 Layer 3 VPN or Ethernet VPN (EVPN)
   services, respectively.  These behaviors decapsulate an incoming
   SRv6 packet and encapsulate its IP payload in a new IPv6 header for
   forwarding into another SRv6 domain.
- **draft-nottingham-problem-header-01** (new-draft, score 3, adjacent_watchlist) [none]: [The Problem-Details HTTP Header Field](https://datatracker.ietf.org/doc/draft-nottingham-problem-header/) — This specification defines the Problem-Details HTTP header field,
   which carries a problem details object (RFC 9457) as a Structured
   Field.  Because the Structured Fields data model is more constrained
   than JSON's, it also defines a profile that problem types can opt
   into so that they can be serialised as a header.
- **draft-nw-rats-attestation-token-00** (new-draft, score 3, trust_infrastructure) [none]: [Arm's Normal World Platform Attestation Token](https://datatracker.ietf.org/doc/draft-nw-rats-attestation-token/) — Arm Normal World Attestation Evidence describes the Claims that will
   be included as part of the Attestation token, requested by a client
   running in the Normal World of an underlying Arm platform.

   This document describes the claims that are included in the Platform
   attestation token requested from Normal World.

   This informational document is published as an independent submission
   to improve interoperability with Arm's architecture.  It is not a
   standard nor a product of the IETF.
- **draft-oga-audit-witness-answer-03** (new-draft, score 3, adjacent_watchlist) [none]: [Witness Answers: Signed Recomputation of a Published Record, Filed Beside It](https://datatracker.ietf.org/doc/draft-oga-audit-witness-answer/) — This document defines a witness answer: a signed statement by a party
   other than the operator that it recomputed a published record from
   public endpoints, naming the digests it obtained, the steps it
   recomputed, and the limits of what it checked.  It defines how the
   answer is filed beside the record it witnesses and anchored in time.
   An informative section describes version 0.1 of the answer, which
   adds a kind for records published by others.  Another informative
   section relates the answer to questions raised for the AUDIT effort:
   how a verifier shows what it checked, where the trust boundary lies,
   how alterations, omissions and unchecked steps show, and whether a
   second party reaches the same answer.  A verified answer does not
   show that the content of the record is right.
- **draft-pospichal-bfd-l2-00** (new-draft, score 3, core_identity) [none]: [Bidirectional Forwarding Detection (BFD) Directly over Ethernet with Unicast Addressing](https://datatracker.ietf.org/doc/draft-pospichal-bfd-l2/) — This document specifies how to carry BFD Control packets directly in
   Ethernet frames, with no IP and no UDP header, between two systems
   that share a layer 2 segment.  The frames are addressed to the
   unicast MAC address of the peer, which is configured, so that no
   group MAC address is needed and no layer 3 addressing has to exist on
   the interface.  Authentication is as optional as it is in single-hop
   BFD over IP.  The document describes the encapsulation, session
   demultiplexing, the use of authentication and the behaviour towards
   frames from unknown sources, and it records the existing vendor
   implementations of BFD over Ethernet that this specification tries to
   stay compatible with.
- **draft-wang-acegf-trust-chain-00** (new-draft, score 3, adjacent_watchlist) [none]: [ACE-GF Trust Chain: Hash-Based Key Commitment Anchors for DANE](https://datatracker.ietf.org/doc/draft-wang-acegf-trust-chain/) — DANE binds a TLS server key to a domain name through a DNSSEC-signed
   TLSA record.  DNSSEC itself still relies on classical signatures, so
   an attacker able to forge them, for example with a cryptographically
   relevant quantum computer, can publish a TLSA record for a key of its
   own.  This document specifies a key commitment anchor: a Merkle tree,
   built with a hash function only, over the public keys a domain owner
   will use, including keys of algorithms it will switch to later.  A
   client pins the tree root once.  After that, the server proves each
   new key with an inclusion proof of a few hundred bytes, and the owner
   revokes keys or hands over to a new anchor with statements signed by
   a stateless hash-based signature (SLH-DSA) whose key is itself a leaf
   of the tree.  Key rotation and algorithm migration then no longer
   depend on the security of DNSSEC at the time they happen.  Anchors
   coexist with ordinary TLSA records and can be bound to a CA-issued
   certificate for the first pin.
- **draft-winterschon-spa-ssef-framework-00** (new-draft, score 3, adjacent_watchlist) [none]: [Standardized Performance Analysis (SPA): System State Evaluative Framework (SSEF) for Uni-Node to Exa-Scale Distributed Systems](https://datatracker.ietf.org/doc/draft-winterschon-spa-ssef-framework/) — This document defines the System State Evaluative Framework (SSEF): a
   standardized method for describing, measuring, and comparing the
   state of a computing system -- from a single node to an exa-scale
   distributed deployment -- in terms that remain stable across
   operating systems, hardware platforms, and time.

   SSEF exists because performance numbers without a state model are
   anecdotes.  A benchmark result is a function of the system state that
   produced it; SSEF standardizes how that state is captured, named, and
   evaluated, so that results can be compared across runs, across
   regressions, and across machines.
- **draft-april-cmie-research-problem-01** (new-draft, score 2, ignored_after_review) [none]: [Constrained Manifold Inference Engine (CMIE): A Research Problem for Deterministic AI-Network Resilience](https://datatracker.ietf.org/doc/draft-april-cmie-research-problem/) — This document identifies a gap in current AI-native network
   architectures: the absence of a real-time, hardware-accelerated
   validation function that checks AI-generated intents against physical
   causality constraints, including Transmission Time Interval (TTI)
   bounds, thermal limits, and topological admissibility.  We propose
   the Constrained Manifold Inference Engine (CMIE) as a candidate
   architectural function and outline research challenges for its
   implementation on edge Neural Processing Units (NPUs).  This work is
   motivated by the International Telecommunication Union -
   Telecommunication Standardization Sector (ITU-T) Focus Group on AI
   Native for Telecommunication Networks (FG-AINN) Gap Analysis (FG-
   AINN-O-024) and the related liaison statements between FG-AINN and
   the IETF Operations and Management Area Working Group (OPSAWG).
- **draft-chandra-agent-sealed-admission-00** (new-draft, score 2, ignored_after_review) [none]: [Provider-Sealed Admission Receipts for Agent Executor Replacement](https://datatracker.ietf.org/doc/draft-chandra-agent-sealed-admission/) — An agent can lose its connection after sending a booking or
   provisioning request.  Its replacement must determine whether the
   provider admitted the original request before considering another
   attempt.  This document specifies an experimental signed receipt for
   that decision.  A participating provider closes a defined set of
   admission paths to a retiring executor, resolves requests already
   received on those paths and signs a bounded list of admitted
   operation occurrences.  An owner checks the receipt against its
   original job, provider profile, retired executor generation and
   operation history.  The experiment distinguishes admission, scoped
   evidence of non-entry, and unresolved or disputed cases.  It
   specifies an interoperable receipt encoding, verification procedure
   and conformance cases.
- **draft-gomez-mboned-clos-multicast-operations-00** (new-draft, score 2, ignored_after_review) [none]: [Operational Considerations for IP Multicast in Clos Data Center Fabrics](https://datatracker.ietf.org/doc/draft-gomez-mboned-clos-multicast-operations/) — Clos (spine-leaf) fabrics are the common way to build data center
   networks, including networks for AI workloads.  They offer many
   equal-cost paths between any two leaf nodes.  Native IP multicast
   routed with Protocol Independent Multicast (PIM) does not use those
   paths the way unicast does, and some of the resulting behavior is
   hard to see and hard to diagnose.  This document describes
   operational considerations for running native IP multicast in a Clos
   fabric: how the choice among equal-cost upstream neighbors determines
   how many copies of a flow cross the fabric, what happens when the set
   of equal-cost neighbors changes, and what operational state an
   operator needs to diagnose both.  It also introduces the question of
   where to place the Rendezvous Point in fabrics whose top tier is
   split into planes.  Each case is accompanied by a reference topology
   that reproduces it.  This document does not define any protocol
   changes.
- **draft-gravit-gevp-14** (new-draft, score 2, ignored_after_review) [none]: [Gravit Epistemic Verification Protocol (GEVP)](https://datatracker.ietf.org/doc/draft-gravit-gevp/) — The Gravit Epistemic Verification Protocol (GEVP) defines how signed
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
- **draft-hardt-aauth-budgets-01** (new-draft, score 2, ignored_after_review) [none]: [AAuth Budgets](https://datatracker.ietf.org/doc/draft-hardt-aauth-budgets/) — This document has moved to the OpenID Foundation AAuth Working Group,
   where it continues as AAuth Budgets 1.0.  It is developed at
   https://github.com/openid/aauth-budgets, and the editor's copy is at
   https://openid.github.io/aauth-budgets/main.html.  This revision
   replaces the content of the Internet-Draft with this pointer.  The
   last revision with full content is draft-hardt-aauth-budgets-00
   (https://datatracker.ietf.org/doc/draft-hardt-aauth-budgets-00/).
- **draft-hardt-aauth-events-01** (new-draft, score 2, ignored_after_review) [none]: [AAuth Events](https://datatracker.ietf.org/doc/draft-hardt-aauth-events/) — This document has moved to the OpenID Foundation AAuth Working Group,
   where it continues as AAuth Events 1.0.  It is developed at
   https://github.com/openid/aauth-events, and the editor's copy is at
   https://openid.github.io/aauth-events/main.html.  This revision
   replaces the content of the Internet-Draft with this pointer.  The
   last revision with full content is draft-hardt-aauth-events-00
   (https://datatracker.ietf.org/doc/draft-hardt-aauth-events-00/).
- **draft-hardt-aauth-r3-01** (new-draft, score 2, ignored_after_review) [none]: [AAuth Rich Resource Requests (R3)](https://datatracker.ietf.org/doc/draft-hardt-aauth-r3/) — This document has moved to the OpenID Foundation AAuth Working Group,
   where it continues as AAuth Rich Resource Requests (R3) 1.0.  It is
   developed at https://github.com/openid/aauth-r3, and the editor's
   copy is at https://openid.github.io/aauth-r3/main.html.  This
   revision replaces the content of the Internet-Draft with this
   pointer.  The last revision with full content is draft-hardt-aauth-
   r3-00 (https://datatracker.ietf.org/doc/draft-hardt-aauth-r3-00/).
- **draft-hardt-httpbis-signature-key-10** (new-draft, score 2, ignored_after_review) [none]: [HTTP Signature Keys](https://datatracker.ietf.org/doc/draft-hardt-httpbis-signature-key/) — This document has moved to the OpenID Foundation AAuth Working Group,
   where it continues as OpenID Signature Keys 1.0.  It is developed at
   https://github.com/openid/signature-keys, and the editor's copy is at
   https://openid.github.io/signature-keys/main.html.  This revision
   replaces the content of the Internet-Draft with this pointer.  The
   last revision with full content is draft-hardt-httpbis-signature-
   key-09 (https://datatracker.ietf.org/doc/draft-hardt-httpbis-
   signature-key-09/).
- **draft-herod-witness-evidence-02** (new-draft, score 2, ignored_after_review) [none]: [A Witness Record for Agent Handoffs: A Signed Receipt Binding a Fingerprint to a Witnessed Time](https://datatracker.ietf.org/doc/draft-herod-witness-evidence/) — When one agent hands work to another, the record of what was handed
   over is usually kept by one of the parties to the handoff.  A record
   kept by a party asks to be trusted.  This document describes a
   different shape: a witness, a service that is a party to no handoff,
   receives a fingerprint of the record and returns a signed receipt
   stating that the fingerprint was received inside a stated time
   interval.  The receipt, the fingerprint, and the terms it binds are
   packaged in a bundle that anyone can check offline against the
   witness's published keys, without asking the witness or either party.
   The witness attests to one thing only: that a fingerprint arrived in
   an interval.  It does not attest to authorship, agreement,
   competence, or completion.
- **draft-ietf-cdni-delivery-metadata-05** (new-draft, score 2, ignored_after_review) [cdni]: [CDNI Delivery Metadata](https://datatracker.ietf.org/doc/draft-ietf-cdni-delivery-metadata/) — This specification adds to the core set of configuration metadata
   defined in RFC8006, providing delivery metadata to define traffic
   types, request delegation behavior and CDN transport arrangements
   selection for a downstream CDN.
- **draft-ietf-dnsop-delext-14** (new-draft, score 2, ignored_after_review) [dnsop]: [DNS Protocol Modifications for Delegation Extensions](https://datatracker.ietf.org/doc/draft-ietf-dnsop-delext/) — The Domain Name System (DNS) protocol permits Delegation Signer (DS)
   records at delegation points.  This document specifies modifications
   to the DNS protocol to permit a range of Resource Record types at
   delegation points.  These modifications are designed to maintain
   compatibility with existing DNS resolution mechanisms and provide a
   secure method for processing these records at delegation points.

   This document updates RFCs 1034, 4035, 6672, 6840, 6895, and 9824.
- **draft-ietf-mailmaint-pacc-05** (new-draft, score 2, ignored_after_review) [mailmaint]: [Automatic Configuration of Email, Calendar, and Contact Server Settings](https://datatracker.ietf.org/doc/draft-ietf-mailmaint-pacc/) — This document specifies an automatic configuration mechanism for
   email, calendar, and contact user agent applications.  Domain owners
   publish standardized configuration information that user agent
   applications retrieve and use to simplify server setup procedures.
- **draft-jones-crypto-rap-02** (new-draft, score 2, ignored_after_review) [none]: [Crypto Rap: Detached Document Sealing with ML-DSA-87](https://datatracker.ietf.org/doc/draft-jones-crypto-rap/) — Crypto Rap is the name used here for an experimental workflow for
   recording acceptance of a document sealing service, issuing a
   relationship reference, sealing a submitted document fingerprint, and
   recording completion.  A printed QR symbol references an exact
   evidence package without carrying a document or credential.  A public
   synthetic walkthrough demonstrates the ordering and digest checks.  A
   separate offline implementation exercises ML-DSA-87 signing and
   verification.  The walkthrough uses simulated approvals and does not
   issue operational signatures.
- **draft-kunstmann-webbotauth-initiation-assertion-00** (new-draft, score 2, ignored_after_review) [none]: [Provider Initiation Assertions for Web Bot Auth](https://datatracker.ietf.org/doc/draft-kunstmann-webbotauth-initiation-assertion/) — Web Bot Auth lets an automated client prove which operator sends a
   request.  It does not say whether a person started that request.
   Origins that want to admit agents acting for people, while still
   filtering crawlers, have nothing per request to tell the two apart.
   This document defines an optional initiation assertion: a statement,
   signed by the agent's provider and bound to a single signed request,
   that an account holder the provider checked initiated the request.
   The assertion grants no authority for any origin or operation.  It
   also defines a problem type an origin uses to say why it refused a
   request over the assertion.
- **draft-mekuria-httpbis-http-mlm-tokens-00** (new-draft, score 2, ignored_after_review) [none]: [Media Type for Token Streams of Multimodal AI and Its Use with HTTP](https://datatracker.ietf.org/doc/draft-mekuria-httpbis-http-mlm-tokens/) — Distributed multimodal AI applications exchange the tokens that AI
   models consume and produce: discrete tokens and continuous
   embeddings, such as the output of a vision encoder.  Today these are
   commonly carried over HTTP as text or JSON, which adds tens to
   hundreds of bytes per token.  This document specifies how such token
   streams are carried in HTTP message bodies in a compact binary form,
   using a media type whose parameters describe the stream.  It
   describes the intended use cases, explains where HTTP fits, and
   defines the body format, its framing, and its use with HTTP/1.1,
   HTTP/2, and HTTP/3.  No HTTP extension is needed.
- **draft-mekuria-multimodal-ai-token-transport-00** (new-draft, score 2, ignored_after_review) [none]: [Transport of Tokens for Distributed Multimodal AI: Discrete Tokens and Continuous Embeddings](https://datatracker.ietf.org/doc/draft-mekuria-multimodal-ai-token-transport/) — Distributed multimodal AI pipelines increasingly send the tokens that
   models consume across networks, commonly in two forms: discrete
   tokens (codebook indices) and continuous embeddings (one vector per
   token, such as vision-encoder output).  Today these are carried as
   text or JSON over HTTP, which adds large per-token overhead, offers
   limited real-time support, and limits visibility to the network.
   This document describes the problem, argues for a standardized
   transport container that leaves models and codebooks opaque,
   summarizes measured traffic characteristics, and states the transport
   requirements addressed by companion specifications for carriage over
   HTTP, Media over QUIC Transport (MOQT), and RTP.
- **draft-morrison-consent-continuity-00** (new-draft, score 2, ignored_after_review) [none]: [Consent Continuity Across a Signature Algorithm Change](https://datatracker.ietf.org/doc/draft-morrison-consent-continuity/) — An act an agent performs under a person's signed consent grant is
   recorded with an address of the grant.  The address is a SHA-256
   digest of the grant's whole signed serialisation, signature included.
   A grant signed again under a new algorithm, as in the move to post-
   quantum signatures, has a new address, and the records of earlier
   acts no longer name it.  This document defines the consent digest, a
   digest over the grant's signed payload alone.  Every signed copy of a
   grant shares it.  This document requires every copy and renewal of a
   grant to carry that payload unchanged, and it states what a verifier
   checks for an act made before the change, an act made after it, and
   an act under a grant never renewed.  A withdrawal names fields inside
   the payload, and it therefore binds every copy.  The document builds
   on the consent grant of the consent-settlement extension and on the
   renewal, key binding and downgrade rules of the post-quantum profile
   for durable signed statements.
- **draft-shigeya-dns-opkey-01** (new-draft, score 2, ignored_after_review) [none]: [DNSSEC-Signed Key Digests and Revocation Signals for Originator Profiles](https://datatracker.ietf.org/doc/draft-shigeya-dns-opkey/) — The Originator Profile Framework (OPF) provides information about the
   origin of content, together with a verifiable binding of the content
   to that origin, in digital media, advertising, and email ecosystems.
   In the framework, an originator holds an Originator Profile (OP): a
   Core Profile (CP) issued by a CP issuer, and Profile Annotations (PA)
   issued by PA issuers.  The CP carries the public keys with which the
   originator signs the data it originates; a PA annotates the CP with
   validated attributes about the originator.  Verifiers need an
   authenticated way to confirm that the public keys used by an
   originator and by the issuers of these signed documents are currently
   valid, that the originator's CP has not been revoked by its CP
   issuer, and that a PA has not been revoked by its PA issuer.

   This document specifies how DNS records under the _op label,
   authenticated with DNSSEC, give verifiers that information.  It
   defines no new resource record type.  A TLSA record under _op
   identifies a public key by the digest of its SubjectPublicKeyInfo.
   The DNS carries neither the CP and the PAs themselves nor any key; it
   carries records that identify keys by digest, and it signals, through
   the presence or absence of those records, whether a CP has been
   revoked.

   This document specifies where these records are located, how a
   verifier uses them, and how DNSSEC is used to authenticate them.  It
   also describes three TXT records under _op: one by which an
   originator names the CP issuers it accepts, one whose presence
   signals that a PA issuer has revoked a PA, and one by which an
   originator permits a host to present content under its OP.
   Operational aspects of the framework, such as registration, key
   rollover procedures, and revocation timing, are outside the scope of
   this document.
- **draft-yang-nmrg-a2a-nm-05** (new-draft, score 2, ignored_after_review) [none]: [MCP/A2A for AIOps: Applicability of A2A to the Network Management](https://datatracker.ietf.org/doc/draft-yang-nmrg-a2a-nm/) — This document discusses the applicability of A2A protocol to the
   network management in the multi-domain heterogeneous network
   environment that utilizes IETF technologies.  It explores operational
   aspect, key components, generic workflow and deployment scenarios.
   The impact of integrating A2A into the network management system is
   also discussed.
- **draft-lcurley-moq-hang-04** (new-draft, score 1, verifiable_claims) [none]: [Media over QUIC - Hang](https://datatracker.ietf.org/doc/draft-lcurley-moq-hang/) — Hang is the media format built on top of moq-lite [moql]: a live JSON
   catalog describing a broadcast's audio, video, text, and data tracks,
   and a container framing each media payload with its presentation
   timestamp.  Every gateway shares this format so media ingested over
   one protocol can be served over another.
- **draft-zundt-compute-exchange-protocol-00** (new-draft, score 1, core_identity) [none]: [Compute Exchange Protocol (CXP)](https://datatracker.ietf.org/doc/draft-zundt-compute-exchange-protocol/) — The Compute Exchange Protocol (CXP) is an experimental, decentralized
   protocol for submitting bounded computational tasks to voluntarily
   participating providers through independently operated brokers.  It
   defines capability discovery, task and lease lifecycles, an HTTPS and
   JSON binding, a restricted WebAssembly execution profile, replay
   handling, and result retrieval.  It does not require a central
   authority, global broker, economic system, or cryptocurrency.  This
   document also records separately scoped optional experiments for one-
   hop broker federation and reciprocal resource accounting.  CXP does
   not provide exactly-once physical execution, proof of correct
   computation, or a production-grade workload-isolation boundary.

## Ignored after review

- **draft-amsuess-core-accept-any-02** (new-draft, score 0, ignored_after_review) [none]: [Accept-Any-Of option for CoAP](https://datatracker.ietf.org/doc/draft-amsuess-core-accept-any/) — This memo defines the Accept-Any-Of option, which provides a more
   flexible content negotiation than the one originally specified for
   the Constrained Application Protocol (CoAP) in [RFC7252].  As this is
   particularly useful with, but ruled out in, CoAP observation
   ([RFC7641]), that is updated to allow it.
- **draft-aravind-idr-rfc9857-iana-flags-00** (new-draft, score 0, ignored_after_review) [none]: [IANA Registries for Flags in BGP-LS Segment Routing Policy Extensions](https://datatracker.ietf.org/doc/draft-aravind-idr-rfc9857-iana-flags/) — RFC 9857 defines several flag fields for the advertisement of Segment
   Routing Policy information using BGP Link State (BGP-LS), but it does
   not create IANA registries for those fields.  This document updates
   RFC 9857 by creating the missing registries and populating them with
   the allocations defined by RFC 9857.  It makes no change to the
   protocol encodings or procedures of RFC 9857.
- **draft-arroyo-gap32-sponge1024-00** (new-draft, score 0, ignored_after_review) [none]: [GAP-32 / Sponge-1024: Constant-Time Table-Free Cryptographic Sponge, XMSS-D1024 Stateful Signatures, and Blok AEAD (V6)](https://datatracker.ietf.org/doc/draft-arroyo-gap32-sponge1024/) — This document specifies the Sponge-1024 bijective 1024-bit
   cryptographic permutation (rate r = 512 bits, capacity c = 512 bits,
   24 rounds) and its derived Layer-Zero primitives: the constant-time
   64-block leveled GAP32-V5 keyed-first MAC, the R58A Encrypt-then-MAC
   authenticated encryption container, the Blok AEAD V6 construction
   with an exact unimodular integer pre-diffusion layer (W20) over
   Z/2^64Z, and the XMSS-D1024 stateful hash-based post-quantum
   signature scheme.  All primitives are strictly table-free (zero
   S-boxes, zero lookup-table BRAM) to eliminate cache-timing and memory
   side-channel vectors in financial messaging, critical OT/SCADA
   infrastructure, and bare-metal hardware deployments.
- **draft-authors-httpbis-challenge-problem-detail-00** (new-draft, score 0, ignored_after_review) [none]: [HTTP Challenge Problem Details](https://datatracker.ietf.org/doc/draft-authors-httpbis-challenge-problem-detail/) — This document proposes the "Challenge Required" problem detail for
   cases where an origin requires a client to complete an interactive or
   automated challenge before a request can be processed.  It allows the
   origin to tell the client that a non-idempotent request was not
   applied and can be safely retried after challenge completion.
- **draft-becker-cnsa2-ssh-profile-08** (new-draft, score 0, ignored_after_review) [none]: [Commercial National Security Algorithm (CNSA) Suite 2.0 Profile for SSH](https://datatracker.ietf.org/doc/draft-becker-cnsa2-ssh-profile/) — This document defines a base profile of SSH for use with the US
   Commercial National Security Algorithm (CNSA) 2.0 Suite, a
   cybersecurity advisory published by the United States Government
   which outlines quantum-resistant cryptographic algorithm policy for
   US national security applications.

   This profile applies to the capabilities, configuration, and
   operation of all components of US National Security Systems that
   employ SSH.  It is also appropriate for all other U.S.  Government
   systems that process high-value information.

   This profile obsoletes RFC 9212.

   This memo is not an IETF standard, and has not been shown to have
   IETF community consensus.  This profile is made publicly available
   for use by developers and operators of these and any other system
   deployments.
- **draft-becker-cnsa2-tls-profile-07** (new-draft, score 0, ignored_after_review) [none]: [Commercial National Security Algorithm (CNSA) Suite 2.0 Profile for TLS 1.3](https://datatracker.ietf.org/doc/draft-becker-cnsa2-tls-profile/) — This document defines a base profile of TLS 1.3 which is compliant
   with the US Commercial National Security Algorithm (CNSA) 2.0 Suite,
   a cybersecurity advisory published by the United States Government
   which outlines quantum-resistant cryptographic algorithm policy for
   US national security applications.

   This profile applies to the capabilities, configuration, and
   operation of all components of US National Security Systems that
   employ TLS 1.3.  It is also appropriate for all other US Government
   systems that process high-value information.

   This memo is not an IETF standard, and has not been shown to have
   IETF community consensus.  This profile is made publicly available
   for use by developers and operators of these and any other system
   deployments.  This document obsoletes RFC 9151, the CNSA 1.0
   guidance.
- **draft-chauhan-http-sync-00** (new-draft, score 0, ignored_after_review) [none]: [SYNC: Consistent, Cacheable Synchronization of Many HTTP Resources](https://datatracker.ietf.org/doc/draft-chauhan-http-sync/) — This document defines SYNC, a format for the HTTP QUERY method (RFC
   10008), and a companion format for POST, with which a client keeps
   copies of many resources synchronized with a server.  In one request
   the client states the version it holds of each resource; the server
   answers each independently with a patch from that version, an
   indication that nothing changed, or the full representation, and can
   keep sending the net changes as they happen.  Resources may have any
   media type, and versions may be sets of identifiers, so causal
   histories are supported.  A client can ask for every result to come
   from one consistent state of the server, so that related resources
   are never combined in a way that never existed; can receive the
   members of collections it does not know by name, and every
   intermediate version when it needs them; and can change several
   resources atomically, with the server merging concurrent changes,
   either only where they touch different parts or always.  Results are
   designed for ordinary shared caches: the server can redirect clients
   in the same state to one resource holding their results, name in each
   response the URI of the client's next catch-up, and return large
   updates as links to immutable resources, so that a population of
   clients is served by caches rather than by the origin.  This document
   does not define a new HTTP method.
- **draft-codere-ldapsyntax-12** (new-draft, score 0, ignored_after_review) [none]: [Lightweight Directory Access Protocol (LDAP): Additional Syntaxes](https://datatracker.ietf.org/doc/draft-codere-ldapsyntax/) — This document registers additional syntax definitions for use in
   Lightweight Directory Access Protocol (LDAP) directory and Directory
   services series X.500.  This includes widely used datatypes and
   syntaxes.
- **draft-czz-rtgwg-elastic-bandwidth-routing-02** (new-draft, score 0, ignored_after_review) [none]: [Elastic Bandwidth-aware Routing Framework](https://datatracker.ietf.org/doc/draft-czz-rtgwg-elastic-bandwidth-routing/) — IGP normally computes the shortest paths in a network for packet
   forwarding, without taking the traffic demands and available
   bandwidth into consideration.  When there is a link degradation or
   partial link failure in a network which causes throughput reduction,
   or the volume of specific traffic flows increase dramatically,
   unexpected congestion may happen if only the shortest paths are used
   for IP forwarding.

   Conventional centralized Traffic Engineering (TE) focuses on long-
   term bandwidth and routes planning based on traffic demands, which
   can not react to the congestions in networks timely.

   This document describes a distributed path computation and load
   balancing mechanism named Elastic Bandwidth-aware Routing (EBR),
   which can alleviate congestions timely before TE finishes the global
   optimization.  It allows IGP-enabled nodes which face congestion to
   distribute traffic among the shortest paths and load-balancing
   alternate paths through Segment Routing (SR) strict path, with
   weights determined based on the bandwidth utilization and available
   bandwidth of these paths.  It provides an efficient, accurate and
   backward compatible approach for dynamic link congestion avoidance.
- **draft-demosra-mtsv-02** (new-draft, score 0, ignored_after_review) [none]: [Multi-Sheet Tab-Separated Values (MTSV)](https://datatracker.ietf.org/doc/draft-demosra-mtsv/) — This document defines Multi-Sheet Tab-Separated Values (MTSV), a text
   format that carries a sequence of sheets of tab-separated values in a
   single file.  MTSV is TSV with one additional dimension: sheets are
   separated by the ASCII form feed (FF) character.  A TSV file that is
   encoded in UTF-8, and that contains no NUL, no FF, and no CR other
   than in CRLF line breaks, is an MTSV file.  This document also
   records the registration of the text/prs.mtsv media type.
- **draft-dev-xipher-cbom-extension-01** (new-draft, score 0, ignored_after_review) [none]: [Post-Quantum Migration Recommendations for Building Cryptographic Asset Inventory](https://datatracker.ietf.org/doc/draft-dev-xipher-cbom-extension/) — Organizations preparing to migrate to post-quantum cryptography (PQC)
   first need to understand where cryptography is used, what function it
   performs, which assets depend on it, and who is responsible for those
   assets.  A Cryptographic Bill of Materials (CBoM) provides a
   structured representation of cryptographic components and their
   properties.  However, component-level cryptographic information alone
   may not provide the organizational and operational context needed to
   assess risk, assign responsibility, prioritize remediation, and
   manage a PQC migration across an organization.

   This document provides guidelines for using and extending CBoM
   information to support an organization-level Cryptographic Asset
   Inventory (CAI), with particular consideration for PQC migration.  It
   identifies additional information useful for application and
   ownership mapping, relationships between cryptographic elements,
   compliance assessment, PQC readiness, and migration prioritization.
   An illustrative information structure and a mapping to existing
   CycloneDX CBoM fields are also provided.  The illustrative structure
   demonstrates one possible implementation of these guidelines and does
   not prescribe a particular schema or serialization.
- **draft-duffy-csmp-12** (new-draft, score 0, ignored_after_review) [none]: [Cisco's CoAP Simple Management Protocol](https://datatracker.ietf.org/doc/draft-duffy-csmp/) — CoAP Simple Management Protocol (CSMP) is purpose-built to provide
   lifecycle management for resource constrained IoT devices deployed
   within large-scale, bandwidth constrained IoT networks.  CSMP offers
   an efficient transport and message encoding supporting classic NMS
   functions such as device on-boarding, device configuration, device
   status reporting, securing the network, etc.

   This document describes the design and operation of CSMP.  This
   document does not represent an IETF consensus.
- **draft-eastlake-lldp-mac-07** (new-draft, score 0, ignored_after_review) [none]: [MAC Address for Layer 3 Link Layer Discovery Protocol (LLDP)](https://datatracker.ietf.org/doc/draft-eastlake-lldp-mac/) — IEEE 802 has defined a number of protocols which can operate at Layer
   2 between adjacent Ethernet stations, including bridges.  Some of
   these may be useful between Layer 3 aware stations such as IP routers
   and hosts.  An example is the Link Layer Discovery Protocol (IEEE Std
   802.1AB, LLDP).  This document specifies a MAC address that can be
   used for this purpose for interoperability despite intervening
   bridges.
- **draft-gandhi-bpm-rfc6374-perf-metrics-03** (new-draft, score 0, ignored_after_review) [none]: [Performance Metrics Registry Update for Delay and Loss Metrics](https://datatracker.ietf.org/doc/draft-gandhi-bpm-rfc6374-perf-metrics/) — The SR-STAMP specifications define performance measurement procedures
   for Segment Routing (SR) in the SR-MPLS and SRv6 data planes as
   defined in I-D.ietf-spring-stamp-srpm-mpls and I-D.ietf-spring-stamp-
   srpm-srv6.  They update RFC 2681 by defining two additional methods
   for measuring round-trip delay: loopback and loopback with Timestamp
   and Forward (TSF).

   To register performance metrics that use RFC 6374 and SR-STAMP
   procedures, this document requests IANA to update the Performance
   Metric Name Elements - Metric Type registry, the Performance Metric
   Name Elements - SubTypeMethod registry, and the Performance Metrics
   Registry.

   Further, this document requests to add references in the Metric Type
   registry as RFC 7679 for one-way delay, RFC 2681 for round-trip
   delay, RFC 8911 for two-way channel delay, RFC 7680 for one-way loss,
   and RFC 6673 for round-trip loss.
- **draft-gondwana-email-trace-headers-00** (new-draft, score 0, ignored_after_review) [none]: [Naming and Registration of Mail Trace Header Fields](https://datatracker.ietf.org/doc/draft-gondwana-email-trace-headers/) — This document updates the registration procedure for the IANA message
   header field registries.  Every new mail header field registration
   must say whether the field is a trace field, and every new trace
   field must have a name starting with "Trace-".  Software can then
   recognise trace fields that were defined after it was written.
- **draft-guthrie-cnsa2-ipsec-profile-06** (new-draft, score 0, ignored_after_review) [none]: [Commercial National Security Algorithm (CNSA) Suite 2.0 Profile for IPsec](https://datatracker.ietf.org/doc/draft-guthrie-cnsa2-ipsec-profile/) — This document defines a base profile for IPsec for use with the US
   Commercial National Security Algorithm (CNSA) 2.0 Suite, a
   cybersecurity advisory that outlines quantum-resistant cryptographic
   algorithm policy for national security applications.  This profile
   applies to the capabilities, configuration, and operation of all
   components of US National Security Systems that employ IPsec.  It is
   also appropriate for all other US Government systems that process
   high-value information.  This memo is not an IETF standard, and has
   not been shown to have IETF community consensus.  This profile is
   made publicly available for use by developers and operators of these
   and any other system deployments.  This document obsoletes the CNSA
   1.0 guidance in RFC 9206.
- **draft-ietf-6man-enhanced-vpn-vtn-id-21** (new-draft, score 0, ignored_after_review) [6man]: [Carrying Network Attribute Context Information in IPv6 Extension Headers and its Applicability to Network Resource Partitions](https://datatracker.ietf.org/doc/draft-ietf-6man-enhanced-vpn-vtn-id/) — This document specifies a new IPv6 Hop-by-Hop option to carry Network
   Attribute Context information in data packets.  The new option is
   called the Network Attribute (NA) Option.  It can be used to carry
   general information about network attribute semantics and behaviors.

   A Network Resource Partition (NRP) is a subset of the network
   resources and associated policies on each of a connected set of links
   in an underlay network.  When forwarding packets within a specific
   NRP, some fields in the data packet (these fields are called the NRP
   Selector ID) are used to identify the NRP to which the packet belongs
   so that NRP-specific processing can be performed on each node along
   the forwarding path.  The NA Option can be used to carry the NRP
   Selector ID in IPv6 packets.
- **draft-ietf-bfd-rfc5882-bis-03** (new-draft, score 0, ignored_after_review) [bfd]: [Generic Application of Bidirectional Forwarding Detection (BFD)](https://datatracker.ietf.org/doc/draft-ietf-bfd-rfc5882-bis/) — This document describes the generic application of the Bidirectional
   Forwarding Detection (BFD) protocol.

   This document obsoletes RFC 5882.
- **draft-ietf-bfd-rfc5883-bis-03** (new-draft, score 0, ignored_after_review) [bfd]: [Bidirectional Forwarding Detection (BFD) for Multihop Paths](https://datatracker.ietf.org/doc/draft-ietf-bfd-rfc5883-bis/) — This document describes the use of the Bidirectional Forwarding
   Detection (BFD) protocol over multihop paths, including
   unidirectional links.

   This document obsoletes RFC 5883.
- **draft-ietf-bier-bfd-14** (new-draft, score 0, ignored_after_review) [bier]: [BIER BFD](https://datatracker.ietf.org/doc/draft-ietf-bier-bfd/) — Point-to-multipoint (P2MP) BFD is designed to verify multipoint
   connectivity.  This document specifies the application of P2MP BFD in
   BIER network.
- **draft-ietf-bpm-cats-00** (new-draft, score 0, ignored_after_review) [bpm]: [Benchmarking Methodology for Computing-aware Traffic Steering](https://datatracker.ietf.org/doc/draft-ietf-bpm-cats/) — Computing-aware traffic steering (CATS) is a traffic engineering
   approach for steering service requests towards appropriate service
   instances based on the awareness of both computing and network
   information.  This document proposes benchmarking methodologies for
   CATS.
- **draft-ietf-bpm-stamp-ber-02** (new-draft, score 0, ignored_after_review) [bpm]: [Simple Two-Way Active Measurement Protocol (STAMP) Extensions for Residual Bit Error Rate Measurement](https://datatracker.ietf.org/doc/draft-ietf-bpm-stamp-ber/) — The Simple Two-Way Active Measurement Protocol (STAMP), specified in
   RFC 8762, and its optional extensions, specified in RFC 8972, support
   active measurement.  Networks may experience transmission bit errors
   due to various factors, including poor fiber quality.  Even with
   efficient FEC and CRC mechanisms, some bit errors may escape
   detection and correction; these are referred to as residual bit
   errors.  This document further augments the STAMP extensions
   specified in RFC 8972 to enable the measurement of the residual bit
   error rate within the "Extra Padding" TLV of STAMP-Test packets.
- **draft-ietf-dnsop-localroot-00** (new-draft, score 0, ignored_after_review) [dnsop]: [Populating resolvers with the root zone](https://datatracker.ietf.org/doc/draft-ietf-dnsop-localroot/) — DNS recursive resolver operators need to provide the best service
   possible for their users, which includes providing an operationally
   robust and privacy protecting service.  Challenges to these
   deployment goals include difficulty of getting responses from the
   root servers (such as during a network attack), longer-than-desired
   round-trip times to the closest DNS root server, and privacy issues
   relating to queries sent to the DNS root servers.  Resolvers can
   solve all of these issues by simply serving an already cached a copy
   of the full root zone.

   This document shows how resolvers can fetch, cache and maintain a
   copy of the root zone, how to detect if the contents becomes stale,
   and procedures for handling error conditions.

   { Editor note: This document contains a FAQ section.  It will help
   answer questions about why this document is not a BCP but still has
   BCP in the name, how and why this document differs from RFC8806, etc
   etc etc.  The FAQ section is intended to be removed before
   publication. }
- **draft-ietf-emailcore-rfc5321bis-45** (new-draft, score 0, ignored_after_review) [emailcore]: [Simple Mail Transfer Protocol](https://datatracker.ietf.org/doc/draft-ietf-emailcore-rfc5321bis/) — This document is a specification of the basic protocol for Internet
   electronic mail transport.  It (including text carried forward from
   RFC 5321) consolidates, updates, and clarifies several previous
   documents, making all or parts of most of them obsolete.  It covers
   the SMTP extension mechanisms and best practices for the contemporary
   Internet, but does not provide details about particular extensions.
   The document also provides information about use of SMTP for other
   than strict mail transport and delivery.  This document replaces RFC
   5321, the earlier version with the same title, and supersedes RFCs
   1846, 7504, and 7505, incorporating all the relevant information in
   them.
- **draft-ietf-idr-flowspec-path-redirect-14** (new-draft, score 0, ignored_after_review) [idr]: [Flowspec Indirection-id Redirect](https://datatracker.ietf.org/doc/draft-ietf-idr-flowspec-path-redirect/) — This document defines a new extended community known as "FlowSpec
   Redirect to indirection-id Extended Community".  This extended
   community triggers advanced redirection capabilities to flowspec
   clients.  When activated, this flowspec extended community is used by
   a flowspec client to retrieve the corresponding next-hop and encoding
   information within a localised indirection-id mapping table.

   The functionality detailed in this document allows a network
   controller to decouple the BGP flowspec redirection instruction from
   the operation of the available paths.
- **draft-ietf-idr-mpbgp-extension-4map6-07** (new-draft, score 0, ignored_after_review) [idr]: [MP-BGP Extension and the Procedures for IPv4/IPv6 Mapping Advertisement](https://datatracker.ietf.org/doc/draft-ietf-idr-mpbgp-extension-4map6/) — This document defines MP-BGP extension and the procedures for IPv4
   service delivery in multi-domain IPv6-only underlay networks.  It
   defines a new TLV in the BGP Tunnel Encapsulation attribute, used in
   conjunction with a specific AFI/SAFI combination for advertising
   IPv4-over-IPv6 mapping rules.  The behaviors of each type of network
   (IPv4 and IPv6) are also illustrated.  In addition, this document
   provides the deployment and operation considerations when the
   extension is deployed.
- **draft-ietf-idr-otc-rs-verification-02** (new-draft, score 0, ignored_after_review) [idr]: [Route Leak Detection by RS-Client Using the Only to Customer (OTC) Attribute](https://datatracker.ietf.org/doc/draft-ietf-idr-otc-rs-verification/) — RFC 9234 can be used for both prevention and detection of route leaks
   by enforcing appropriate BGP Role configuration.  However, RFC 9234
   does not specify any route leak check for routes received from Route
   Servers (RS), causing leak detection and mitigation to be dependent
   on whether the RS implements BGP Roles.  This document updates RFC
   9234 and defines a new check for RS-Clients.  This new check improves
   RFC 9234 partial deployment scenarios.
- **draft-ietf-idr-sla-exchange-14** (new-draft, score 0, ignored_after_review) [idr]: [Inter-domain Traffic Conditioning Agreement (TCA) Exchange Attribute](https://datatracker.ietf.org/doc/draft-ietf-idr-sla-exchange/) — Network administrators typically enforce Quality of Service (QoS)
   policies according to Traffic Conditioning Agreement (TCA) with their
   providers.  The enforcement of such policies often relies upon
   vendor-specific configuration language.  Both learning of TCA, either
   thru TCA documents or via some other out-of-band method, and
   translating them to vendor specific configuration language is a
   complex, often manual, process and prone to errors.

   This document specifies an optional transitive attribute to signal
   TCA parameters in-band, across administrative boundaries (considered
   as Autonomous Systems (AS)), thus simplifying and facilitating some
   of the complex provisioning tasks in situations where BGP is
   available as a routing protocol.
- **draft-ietf-iotops-iot-dns-guidelines-08** (new-draft, score 0, ignored_after_review) [iotops]: [IoT DNS Security and Privacy Guidelines](https://datatracker.ietf.org/doc/draft-ietf-iotops-iot-dns-guidelines/) — This document outlines guidance for Internet of Things (IoT)
   manufacturers regarding the implementation of DNS stub resolver
   software on devices, and for the management zones used for purposes
   such as device configuration and software upgrades.  It aims to
   mitigate security threats, enhance privacy, and to address
   operational security challenges.

   DNS resolution between devices and management zone servers depends
   upon DNS services within operator networks, and these services and
   operator networks can be impacted by device behavior.  Hence, this
   document also provides guidance to network operators that deploy IoT
   devices to mitigate the specific risks identified in this document
   and take advantage of improved DNS security mechanisms provided by
   manufacturers.
- **draft-ietf-jmap-emailpush-06** (new-draft, score 0, ignored_after_review) [jmap]: [JSON Meta Application Protocol (JMAP) Email Delivery Push Notifications](https://datatracker.ietf.org/doc/draft-ietf-jmap-emailpush/) — This document specifies an extension to the JSON Meta Application
   Protocol (JMAP) that allows clients to receive an object via a JMAP
   push subscription whenever a new email is delivered that matches a
   client-defined filter.  The object can also include properties from
   the email, to allow a user notification to be displayed without
   having to make a further network request.  Clients can also receive
   an object whenever a count of the emails in a chosen mailbox changes,
   for example to set a badge on an app icon.
- **draft-ietf-lsr-isis-sr-vtn-mt-13** (new-draft, score 0, ignored_after_review) [lsr]: [Applicability of IS-IS Multi-Topology (MT) for Segment Routing based Network Resource Partition (NRP)](https://datatracker.ietf.org/doc/draft-ietf-lsr-isis-sr-vtn-mt/) — Enhanced VPNs aim to deliver VPN services with enhanced
   characteristics, such as guaranteed resources, latency, jitter, etc.,
   so as to support customers requirements for connectivity services
   with these enhanced characteristics.  Enhanced VPN requires
   integration between the overlay VPN connectivity and the
   characteristics provided by the underlay network.  A Network Resource
   Partition (NRP) is a subset of the network resources and associated
   policies on each of a connected set of links in the underlay network.
   An NRP could be used as the underlay to support one or a group of
   enhanced VPN services.

   In some network scenarios, each NRP can be associated with a unique
   logical network topology.  This document describes a mechanism to
   build the SR-based NRPs using IS-IS Multi-Topology together with
   other well-defined IS-IS extensions.
- **draft-ietf-mpls-mna-ioam-26** (new-draft, score 0, ignored_after_review) [mpls]: [MPLS Network Actions for In Situ Operations, Administration, and Maintenance (IOAM)](https://datatracker.ietf.org/doc/draft-ietf-mpls-mna-ioam/) — In situ Operations, Administration, and Maintenance (IOAM), defined
   in RFC 9197, collects operational and telemetry information in
   packets using IOAM-Data-Fields while a packet traverses a path
   between two points in the network.  Several IOAM Option-Types are
   available, including Pre-allocated Trace, Proof of Transit (POT),
   Edge-to-Edge (E2E), and Incremental Trace.  These Option-Types can be
   used to collect information for calculating various performance
   metrics.  RFC 9326 defines the IOAM Direct Export (IOAM-DEX) Option-
   Type, which is used as a trigger for IOAM data to be directly
   exported or locally aggregated without being pushed into in-flight
   data packets.

   MPLS Network Action (MNA) mechanisms indicate actions to be performed
   on any combination of Label Switched Paths, MPLS packets, and the
   node itself, and transport the data needed for these actions.  This
   document defines MNAs to collect and transport the operational state
   and telemetry information using IOAM-Data-Fields as well as IOAM-DEX.
- **draft-ietf-mpls-on-path-telemetry-flag-07** (new-draft, score 0, ignored_after_review) [mpls]: [MPLS On-Path Telemetry Network Action Flag for OAM](https://datatracker.ietf.org/doc/draft-ietf-mpls-on-path-telemetry-flag/) — This document describes postcard-based on-path telemetry with packet
   marking (PBT-M) using an MPLS Network Actions (MNA) flag to support
   Operations, Administration, and Maintenance (OAM) in MPLS networks.
   The scheme uses a single flag bit carried in a Flag-Based Network
   Action Indicator (Opcode 1) of the MNA Sub-Stack as defined in RFC
   9994.  In addition to addressing the protocol requirements for
   applying PBT-M, this document provides comprehensive operational,
   manageability, and security considerations.
- **draft-ietf-mpls-stamp-03** (new-draft, score 0, ignored_after_review) [mpls]: [Simple Two-way Active Measurement Protocol (STAMP) for MPLS Label Switched Paths (LSPs)](https://datatracker.ietf.org/doc/draft-ietf-mpls-stamp/) — Simple Two-way Active Measurement Protocol (STAMP), defined in RFC
   8762 and RFC 8972, is expected to be able to monitor the performance
   of paths between systems that use a wide variety of encapsulations.
   This document defines encapsulation and bootstrapping of a STAMP test
   session over an MPLS Label Switched Path.
- **draft-ietf-netconf-distributed-notif-26** (new-draft, score 0, ignored_after_review) [netconf]: [Subscription to Notifications in a Distributed Architecture](https://datatracker.ietf.org/doc/draft-ietf-netconf-distributed-notif/) — This document describes extensions to configured subscriptions to
   YANG notifications to allow metrics being published directly from
   processors on line cards to target receivers, while subscription is
   still maintained at the route processor in a distributed forwarding
   system of a network node.  This document updates Section 4.2.1 of RFC
   7923.
- **draft-ietf-opsawg-ipfix-gpon-gem-05** (new-draft, score 0, ignored_after_review) [opsawg]: [Export of Gigabit Passive Optical Network Encapsulation Method in IP Flow Information Export (IPFIX)](https://datatracker.ietf.org/doc/draft-ietf-opsawg-ipfix-gpon-gem/) — This document introduces new IP Flow Information Export (IPFIX)
   Information Elements to identify a set of G-PON Encapsulation Method
   entities in the Passive Optical Transport of the Optical Distribution
   Network.
- **draft-ietf-satp-usecases-11** (new-draft, score 0, ignored_after_review) [satp]: [Secure Asset Transfer (SAT) Use Cases](https://datatracker.ietf.org/doc/draft-ietf-satp-usecases/) — This document describes prominent scenarios where enterprise systems
   and networks maintaining digital assets require the ability to
   securely transfer assets or data to each other.
- **draft-ietf-schc-8824-update-11** (new-draft, score 0, ignored_after_review) [schc]: [Static Context Header Compression (SCHC) for the Constrained Application Protocol (CoAP)](https://datatracker.ietf.org/doc/draft-ietf-schc-8824-update/) — This document defines how to compress Constrained Application
   Protocol (CoAP) headers using the Static Context Header Compression
   and fragmentation (SCHC) framework.  SCHC defines a header
   compression mechanism adapted for constrained devices, and it uses a
   static description of the header to reduce the header's redundancy
   and size.  While RFC 8724 describes the SCHC compression and
   fragmentation framework and its application for IPv6 and UDP headers,
   this document applies SCHC to CoAP headers.  The CoAP header
   structure differs from that of IPv6 and UDP headers, since CoAP uses
   a flexible header with a variable number of options that are in turn
   of variable length.  The CoAP message format is asymmetric, i.e.,
   request messages have a header format different from that of response
   messages.  This specification gives guidance on applying SCHC to
   flexible headers and on leveraging the message format asymmetry for
   defining more efficient compression Rules.  This document replaces
   and obsoletes RFC 8824.
- **draft-ietf-sidrops-publication-server-bcp-13** (new-draft, score 0, ignored_after_review) [sidrops]: [Best Practices for Operating Resource Public Key Infrastructure (RPKI) Publication Services](https://datatracker.ietf.org/doc/draft-ietf-sidrops-publication-server-bcp/) — This document describes best current practices for operating an RFC
   8181 (A Publication Protocol for the Resource Public Key
   Infrastructure (RPKI)) Publication Engine and its associated publicly
   accessible rsync (RFC 5781) and RPKI Repository Delta Protocol (RRDP)
   (RFC 8182) repositories.
- **draft-ietf-spring-stamp-srpm-mpls-16** (new-draft, score 0, ignored_after_review) [spring]: [Performance Measurement Using Simple Two-Way Active Measurement Protocol (STAMP) for Segment Routing over the MPLS Data Plane](https://datatracker.ietf.org/doc/draft-ietf-spring-stamp-srpm-mpls/) — Segment Routing (SR) can be used to steer packets through a network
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

   This document updates RFC 2681 by specifying loopback modes as
   additional methods for measuring round-trip delay, and updates RFC
   7679 by specifying loopback with Timestamp and Forward (TSF)
   measurement mode as an additional method for measuring forward one-
   way delay.
- **draft-ietf-teas-5g-network-slice-application-08** (new-draft, score 0, ignored_after_review) [teas]: [IETF Network Slice Application in 3GPP 5G End-to-End Network Slice](https://datatracker.ietf.org/doc/draft-ietf-teas-5g-network-slice-application/) — Network Slicing is one of the core features of 5G defined in 3GPP,
   which provides different network service as independent logical
   networks.  To provide 5G network slices services, an end-to-end
   network slice has to span three network segments: Radio Access
   Network (RAN), Mobile Core Network (CN) and Transport Network (TN).
   This document describes the application of the IETF network slice
   framework in providing 5G end-to-end network slices, including
   network slice mapping in the management, control and data planes.
- **draft-ietf-v6ops-6mops-14** (new-draft, score 0, ignored_after_review) [v6ops]: [IPv6-mostly Networks: Deployment and Operations Considerations](https://datatracker.ietf.org/doc/draft-ietf-v6ops-6mops/) — This document discusses a deployment scenario called "an IPv6-mostly
   network", when IPv6-only and IPv4-enabled endpoints coexist on the
   same network (e.g. local area network (LAN)).  This approach enables
   incremental transition from dual-stack to IPv6-only networks by
   allowing IPv6-capable devices to remain IPv6-only while the network
   is seamlessly supplying IPv4 addresses to those devices that require
   them.  This document discusses the requirements, recommendations, and
   challenges associated with deploying IPv6-mostly networks in
   enterprise and public Wi-Fi environments.
- **draft-ietf-v6ops-deploying-ipv6-datacenter-00** (new-draft, score 0, ignored_after_review) [v6ops]: [Deploying IPv6 in Data Centers](https://datatracker.ietf.org/doc/draft-ietf-v6ops-deploying-ipv6-datacenter/) — Data center operators are moving toward IPv6-only operation to
   simplify addressing, restore end-to-end connectivity, and meet
   operator and government timelines.  Much published IPv6 guidance
   targets network engineers; this document instead addresses Site
   Reliability Engineers (SREs) and Software Engineers (SWEs) who
   deploy, operate, and debug services in operator-owned data centers.
   It is organized in four parts: migration strategies, building the
   data center, tools and best practices, and pitfalls, with IPv6
   fundamentals as an appendix.  It documents common software and
   infrastructure gaps and offers practical deployment patterns aligned
   with the IPv6 Operations (v6ops) working group charter.
- **draft-ietf-v6ops-ipv6-app-testing-12** (new-draft, score 0, ignored_after_review) [v6ops]: [Recommendations for IPv6 Testing of Applications](https://datatracker.ietf.org/doc/draft-ietf-v6ops-ipv6-app-testing/) — This document provides guidance for application developers and
   Software-as-a-Service (SaaS) providers on how to approach testing for
   IPv4-only, Dual-stack (IPv4+IPv6), and IPv6-only scenarios, including
   "IPv6-only-strict" scenarios without any connectivity towards any
   relevant IPv4 endpoint.

   The document also discusses common misconceptions about the degree to
   which Operating Systems and libraries can abstract IPv6 issues away
   and explains common regressions to avoid when deploying IPv6 support.
- **draft-ietf-v6ops-nat64-wkp-1918-12** (new-draft, score 0, ignored_after_review) [v6ops]: [Using the Well-Known IPv6 Prefix to Represent Non-Globally Reachable IPv4 Addresses](https://datatracker.ietf.org/doc/draft-ietf-v6ops-nat64-wkp-1918/) — This document modifies the deployment guidance provided in
   Section 3.1 of RFC 6052 (IPv6 Addressing of IPv4/IPv6 Translators)
   that IPv4/IPv6 Translators must not use the Well-Known Prefix
   64:ff9b::/96 to represent non-globally reachable IPv4 addresses, such
   as those defined in RFC 1918 (Address Allocation for Private
   Internets) or listed in Section 2.2.2 of RFC 6890 (Special-Purpose IP
   Address Registries).  This change enables IPv6-only nodes to reach
   IPv4-only services with specific non-globally reachable addresses by
   leveraging the Well-Known Prefix.

   This document updates RFC 6052 to allow packets in which an address
   is composed of the Well-Known Prefix and specific non-globally
   reachable IPv4 addresses to be translated.
- **draft-irtf-icnrg-ccnxchunking-06** (new-draft, score 0, ignored_after_review) [icnrg]: [CCNx Content Object Chunking](https://datatracker.ietf.org/doc/draft-irtf-icnrg-ccnxchunking/) — This document specifies a chunking protocol for dividing a user
   payload into CCNx Content Objects.  It defines a name segment type to
   identify each sequential chunk number and a Content Object field to
   identify the last available chunk number.  This includes
   specification for the naming convention to use for the chunked
   payload and a field added to a Content Object to represent the last
   chunk of an object.  This document updates RFC8569 and RFC8609.
- **draft-jenkins-cnsa2-pkix-profile-08** (new-draft, score 0, ignored_after_review) [none]: [Commercial National Security Algorithm (CNSA) Suite 2.0 Profile for Certificates and Certificate Revocation Lists](https://datatracker.ietf.org/doc/draft-jenkins-cnsa2-pkix-profile/) — This document specifies a profile of X.509 v3 Certificates and X.509
   v2 Certificate Revocation Lists for applications that use Commercial
   National Security Algorithm Suite published by the United States
   Government.

   The profile applies to the capabilities, configuration, and operation
   of all components of US National Security Systems that employ such
   X.509 certificates.  US National Security Systems are described in
   NIST Special Publication 800-59.  It is also appropriate for all
   other US Government systems that process high-value information.

   This memo is not an IETF standard, and does not represent IETF
   community consensus.  The profile is made publicly available for use
   by developers and operators of these and any other system
   deployments.  This document obsoletes RFC 8603, the CNSA 1.0
   guidance.
- **draft-jones-c509-prefix-reproduction-00** (new-draft, score 0, ignored_after_review) [none]: [Offline Reproduction of a C509 Certificate Prefix](https://datatracker.ietf.org/doc/draft-jones-c509-prefix-reproduction/) — This individual Internet-Draft reproduces the first 42 octets of a
   published synthetic C509 certificate.  It documents the semantic
   inputs, encoding procedure, comparison boundary, and limits of a
   field-level interoperability result.
- **draft-jones-fiscal-sponsorship-evidence-01** (new-draft, score 0, ignored_after_review) [none]: [Real-World Fiscal Sponsorship Evidence: An Offline Verification Implementation](https://datatracker.ietf.org/doc/draft-jones-fiscal-sponsorship-evidence/) — This document describes an offline evidence verifier implemented
   against a real grant application workflow.  It models submission
   receipt, a funding decision, and a later fiscal sponsorship review as
   three distinct evidence events.  A public synthetic fixture
   demonstrates the same byte commitment and Merkle proof operations
   without exposing the underlying correspondence.  The implementation
   is retrospective.
- **draft-jones-live-publication-crosswalk-00** (new-draft, score 0, ignored_after_review) [none]: [A Live Publication Crosswalk with Post-Quantum Signed Checkpoints](https://datatracker.ietf.org/doc/draft-jones-live-publication-crosswalk/) — A publication can advance on its source platform while archives and
   indexes still identify an earlier revision.  This document describes
   a crosswalk that records each handoff as a separate, testable
   assertion and preserves successive observations in detached signed
   checkpoints.  A worked example uses the public Crypto Rap Internet-
   Draft, its Zenodo deposit, a captured GitHub README and ORCID work,
   and a versioned publication manual.  Two signature algorithms verify
   the same frozen checkpoint bytes.  The example illustrates evidence
   continuity across platforms and signature algorithms.
- **draft-jones-outerprise-composition-00** (new-draft, score 0, ignored_after_review) [none]: [Outerprise: Composing Detached Evidence Handoffs](https://datatracker.ietf.org/doc/draft-jones-outerprise-composition/) — This document describes the Outerprise architecture for composing
   evidence handoffs across administrative boundaries.  It identifies
   the inputs, outputs, and checks that connect relationship
   establishment, evidence preparation, delivery, local verification,
   and disposition recording.  A public publication crosswalk
   illustrates detached verification of captured evidence.  Synthetic
   vectors exercise object binding, return correlation, and policy-
   target binding.
- **draft-kamienski-iot-deployment-01** (new-draft, score 0, ignored_after_review) [none]: [Application-Centric Considerations for Deployment over the IoT Computing Continuum](https://datatracker.ietf.org/doc/draft-kamienski-iot-deployment/) — Smart applications increasingly depend on the Internet of Things
   (IoT) and distributed computing environments spanning constrained
   devices, edge nodes, cloudlets, and cloud infrastructure,
   collectively known as the edge-cloud, or computing continuum.  This
   document uses the term IoT computing continuum to highlight the
   importance of IoT-specific constraints and requirements within this
   broader context.  Although prior work has addressed communication
   aspects and edge functions in these environments, as noted in RFC
   9556 and comprehensive surveys of the computing continuum, there has
   been comparatively less focus on application-centric issues such as
   deployment, placement, and lifecycle management.  This document
   identifies key challenges and conceptual considerations for deploying
   smart applications across the IoT computing continuum, aiming to
   provide a unified architectural perspective and vocabulary to guide
   ongoing research within the IRTF and inform future standardization
   initiatives.
- **draft-lcurley-moq-cluster-02** (new-draft, score 0, ignored_after_review) [none]: [MoQ Cluster Extension](https://datatracker.ietf.org/doc/draft-lcurley-moq-cluster/) — This document defines a clustering extension for MoQ Transport
   [moqt], used to build a mesh of relays.  Each namespace advertisement
   carries the list of Hop IDs it has traversed (HOP_PATH) and the
   accumulated path cost (ROUTE_COST).  Receivers use HOP_PATH to
   prevent loops and ROUTE_COST to choose between paths, while per-
   session HOP_ID declarations keep relays from advertising or serving
   paths back through a peer they already traversed.
- **draft-lcurley-moq-flate-01** (new-draft, score 0, ignored_after_review) [none]: [DEFLATE Compressed Tracks for MoQ](https://datatracker.ietf.org/doc/draft-lcurley-moq-flate/) — This document specifies how a MoQ Transport [moqt] or moq-lite [moql]
   track carries DEFLATE-compressed payloads.  Each subgroup is one raw
   DEFLATE stream, sync-flushed at each object boundary, so every object
   stays self-delimited while compressing against earlier objects in the
   subgroup and a dropped group never corrupts later groups.  The
   transport declares compression and each object's inflated size, so a
   relay forwards compressed bytes to peers that support the extension
   and inflates them for peers that do not.
- **draft-lcurley-moq-hidden-00** (new-draft, score 0, ignored_after_review) [none]: [MoQ Hidden Extension](https://datatracker.ietf.org/doc/draft-lcurley-moq-hidden/) — This document defines an extension for MoQ Transport [moqt] that
   hides namespaces from discovery.  For peers that negotiate this
   extension, a namespace with a field starting with . below the prefix
   a subscriber asked for is omitted from advertisements unless its
   SUBSCRIBE_NAMESPACE opts in.  A platform can then publish internal
   namespaces, such as statistics, without them appearing in
   applications that enumerate everything under a root.
- **draft-lcurley-moq-namespace-count-00** (new-draft, score 0, ignored_after_review) [none]: [MoQ Namespace Count Extension](https://datatracker.ietf.org/doc/draft-lcurley-moq-namespace-count/) — This document defines an extension for MoQ Transport [moqt] that
   tells a subscriber how many NAMESPACE messages answering its
   SUBSCRIBE_NAMESPACE come before the first live change.  The
   subscriber then knows when it has synced, instead of guessing from a
   quiet stream.
- **draft-lcurley-moq-timestamp-02** (new-draft, score 0, ignored_after_review) [none]: [MoQ ID Timestamps](https://datatracker.ietf.org/doc/draft-lcurley-moq-timestamp/) — This document specifies how a [moqt] track carries transport-level
   decode timestamps in its Group IDs and Object IDs using two MOQ
   Properties: ID_TIMESCALE (0x40B70, Track scope) and TIMESTAMP_TIE
   (0x40B72, Object scope).  On a track declaring ID_TIMESCALE, each
   Group ID is the group's start time and each object's timestamp is
   Group ID + Object ID - TIMESTAMP_TIE (with absent TIMESTAMP_TIE equal
   to 0).  Exposing media time in IDs avoids per-object property
   overhead in the common case, coexists cleanly with [loc], and lets
   relays make consistent age-based drop decisions without inspecting
   payloads.
- **draft-lcurley-qmux-websocket-01** (new-draft, score 0, ignored_after_review) [none]: [QMux over WebSocket](https://datatracker.ietf.org/doc/draft-lcurley-qmux-websocket/) — QMux [qmux] runs QUIC applications over an ordered, reliable byte-
   stream transport such as TCP with TLS.  This document defines a
   binding for QMux over WebSocket [RFC6455], enabling QUIC applications
   to reach environments where UDP is blocked or only an HTTP/WebSocket
   stack is available, including browsers without WebTransport.
- **draft-li-rtgwg-overload-alleviation-02** (new-draft, score 0, ignored_after_review) [none]: [Common Approaches to Link Overload Alleviation](https://datatracker.ietf.org/doc/draft-li-rtgwg-overload-alleviation/) — Network links may become degraded because of physical conditions or
   owing to partial link failure: this can result in a reduction of
   available bandwidth.  Alternatively, traffic volume may increase
   significantly and unexpectedly.  These circumstances may lead to
   links becoming overloaded which can result in dropped packets or
   degraded delivery such as increased delay.

   Traffic adjustment techniques can be applied to alleviate these link-
   overload situations by steering some of the traffic onto other paths
   that are less loaded and have available bandwidth.

   This document examines the scenarios in which links can become
   overloaded, the requirements for steering traffic to reduce link-
   overload, and the techniques that can be applied to alleviate
   overloaded links.
- **draft-li-rtgwg-tte-03** (new-draft, score 0, ignored_after_review) [none]: [Tactical Traffic Engineering (TTE)](https://datatracker.ietf.org/doc/draft-li-rtgwg-tte/) — Conventional traffic engineering (TE) methods, including RSVP-TE and
   SR-TE, place traffic using estimates of ingress demand.  Unexpected
   changes in demand or network availability can cause congestion that
   persists while paths are recomputed.

   This document describes tactical traffic engineering (TTE), a
   complementary, threshold-driven mechanism that shifts traffic from
   congested links to precomputed alternate paths and restores it when
   utilization recovers.  TTE applies to RSVP-TE and SR: RSVP-TE can use
   existing bypass or detour paths and signal the ingress to reoptimize,
   while SR-TE can use applicable protection paths, such as TI-LFA.  TTE
   complements, but does not replace, longer-term TE optimization.
- **draft-liu-lamps-cmp-pqc-algorithms-01** (new-draft, score 0, ignored_after_review) [none]: [Certificate Confirmation Hash Algorithms for ML-DSA and SLH-DSA in CMP](https://datatracker.ietf.org/doc/draft-liu-lamps-cmp-pqc-algorithms/) — This document updates RFC 9481 by specifying SHA-512 as the
   certificate-confirmation hash algorithm for certificates signed with
   ML-DSA or pure SLH-DSA when the optional hashAlg field is absent.  It
   defines the applicable signature algorithm identifiers and follows
   the existing CMP processing of an explicit hashAlg.  It does not
   select an algorithm suite for CMP or require support for a particular
   signature algorithm or parameter set.
- **draft-liu-lamps-cms-kem-psk-02** (new-draft, score 0, ignored_after_review) [none]: [Using Key Encapsulation Mechanisms with External Pre-Shared Keys in the Cryptographic Message Syntax (CMS)](https://datatracker.ietf.org/doc/draft-liu-lamps-cms-kem-psk/) — This document updates RFC 8696 by adding a KEM-with-PSK recipient
   mechanism alongside its key-transport-with-PSK and key-agreement-
   with-PSK mechanisms.  It uses a KEM shared secret as the input keying
   material to the existing key derivation procedure and includes the
   external PSK in the locally constructed CMSORIforPSKOtherInfo.  It
   adds a keyMgmtAlgType value and a CMS OtherRecipientInfo type.  It
   does not define a new KDF or select a mandatory algorithm suite.
- **draft-longa-cfrg-frodokem-04** (new-draft, score 0, ignored_after_review) [none]: [FrodoKEM: key encapsulation from learning with errors](https://datatracker.ietf.org/doc/draft-longa-cfrg-frodokem/) — This internet draft specifies FrodoKEM, an IND-CCA2 secure Key
   Encapsulation Mechanism (KEM).
- **draft-martin-ipv6-addr-selection-updates-01** (new-draft, score 0, ignored_after_review) [none]: [Updates to IPv6 Default Address Selection](https://datatracker.ietf.org/doc/draft-martin-ipv6-addr-selection-updates/) — This document updates RFC 6724 with three improvements to IPv6
   destination address selection.  The updates allow recent IPv6
   connection failures to influence IPv6/IPv4 ordering, incorporate
   likely source/destination address pairs when sorting candidates, and
   let ISP and enterprise operators preserve DNS load-balancing order
   where Rule 9 would otherwise override it.  The updates are intended
   to be implementable inside getaddrinfo() or an equivalent system
   mechanism and, for Connection-Informed destination selection, in
   transport connection-establishment mechanisms such as connect() for
   TCP and the corresponding mechanism for QUIC, without requiring
   changes to existing application-facing socket APIs.
- **draft-martin-retry-over-ipv6-06** (new-draft, score 0, ignored_after_review) [none]: [HTTP Signaling of Planned IPv4 Unavailability](https://datatracker.ietf.org/doc/draft-martin-retry-over-ipv6/) — As operators transition services to IPv6-only, planned IPv4 outages
   help identify remaining dependencies before permanent decommission.
   Such outages must be measurable, reversible, and understandable to
   end users.  This document defines HTTP signaling for an intentional,
   often time-bounded IPv4 outage: the existing 503 Service Unavailable
   status code together with the mandatory Retry-Over-IPv6 response
   header field (and optional related fields) that instruct aware
   clients to retry over IPv6 after closing the IPv4 connection, and
   allow clients to mark the IPv6 retry (with an optional correlation
   token) so operators can join that attempt with the resulting status
   and distinguish soft failures from hard failures in centralized logs.
   Machine-readable response bodies MAY use Problem Details (RFC 9457)
   with a registered problem type URI.  The mechanism supports staged
   enterprise rollouts, internal HTTP services, and permanent IPv6-only
   migration; coordinated public events (for example, 6/6 drills) remain
   possible with advance notice.  The primary intended deployment is
   operator-controlled environments where provider and users share
   operational responsibility.  Legacy clients that do not implement
   this specification treat the response as ordinary service
   unavailability and MAY use the response body for human-readable
   guidance.
- **draft-morrison-ywing-01** (new-draft, score 0, ignored_after_review) [none]: [Y-Wing: A Three-Family Hybrid Sealed Box](https://datatracker.ietf.org/doc/draft-morrison-ywing/) — Data encrypted today can be recorded today and decrypted once any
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
- **draft-msri-bpm-bmp-convergence-benchmarking-01** (new-draft, score 0, ignored_after_review) [none]: [Benchmarking Methodology for BGP Monitoring Protocol (BMP) Convergence and Scaling](https://datatracker.ietf.org/doc/draft-msri-bpm-bmp-convergence-benchmarking/) — The BGP Monitoring Protocol (BMP) is widely used by operators to
   stream BGP routing state from routers to monitoring and automation
   systems.  Although BGP convergence has well-established benchmarking
   methodologies, there is no standardized way to measure how quickly
   and how completely a router exports BGP state over BMP, or how the
   BMP export affects the router and the collector.  This document
   defines terminology, a reference test setup, metrics, and test
   procedures to benchmark the BMP convergence of a router (the Device
   Under Test) in a vendor-independent and repeatable way.  It covers
   all five BMP monitoring views (Adj-RIB-In pre-policy and post-policy,
   Loc-RIB, and Adj-RIB-Out pre-policy and post-policy), initial table
   dump speed, convergence during routing events and churn, impact on
   BGP itself, scaling with the number of monitored views, the Adj-RIB-
   Out scale, and BMP stations, and behavior under TCP backpressure.
- **draft-na-cfrg-hqc-pqc-00** (new-draft, score 0, ignored_after_review) [none]: [Hamming Quasi-Cyclic (HQC) Security Considerations](https://datatracker.ietf.org/doc/draft-na-cfrg-hqc-pqc/) — Hamming Quasi-Cyclic (HQC) is a key encapsulation mechanism selected
   by NIST in 2025 for standardization, along with ML-KEM.  Currently,
   NIST has specified HQC in the upcoming FIPS 207.  The security of HQC
   is based on the difficulty of decoding random quasi-cyclic codes,
   which is a different assumption from the module lattice assumption of
   ML-KEM.  This document discusses how to use HQC within protocols to
   highlight the problem it solves, security properties it provides,
   relevant attackers, and important points that implementers and
   protocol designers need to know to use it securely.
- **draft-padayachi-suit-audit-00** (new-draft, score 0, ignored_after_review) [none]: [suit.audit.v1: Forward-Secure Tamper-Evident Hash-Chain Format for Privileged Execution Logs](https://datatracker.ietf.org/doc/draft-padayachi-suit-audit/) — This document specifies suit.audit.v1, a deterministic, forward-
   secure, append-only cryptographic hash-chain format for recording
   privileged operating system and application administrative
   executions.  By binding each privileged invocation record to the
   cryptographic digest of its predecessor using Canonical JSON (RFC
   8785), SHA-256, and Ed25519 signatures (RFC 8032), suit.audit.v1
   enables offline mathematical verification of log integrity and
   truncation detection without requiring proprietary cloud telemetry
   services.
- **draft-plevy-lamps-rfc3647-json-00** (new-draft, score 0, ignored_after_review) [none]: [JSON Representation for the Internet X.509 Public Key Infrastructure Certificate Policy and Certification Practices Framework (JCP/JCPS)](https://datatracker.ietf.org/doc/draft-plevy-lamps-rfc3647-json/) — Certificate Policies (CP) and Certification Practice Statements (CPS)
   structured according to the Internet X.509 Public Key Infrastructure
   framework (RFC 3647) are traditionally published only as unstructured
   prose, preventing relying parties, auditors, root programs, and
   certificate linters from automatically verifying whether issued
   certificates and Certification Authority (CA) operations conform to
   declared policy commitments.

   This document defines an Informational companion JSON representation
   (application/pkix-cpcps+json), JSON Certificate Policy / JSON
   Certification Practice Statement (JCP/JCPS), together with a signed
   policy currency index (application/pkix-cpcps-index+json).  The
   human-readable CP or CPS remains the legally governing narrative
   document; JCP/JCPS complements that prose by preserving the canonical
   nine-section outline and four-state clause status while adding typed
   controls across cryptographic algorithms (including Post-Quantum
   Cryptography), hardware security modules, multi-person quorums,
   validity ceilings, revocation timelines, CA hierarchies, X.509v3
   certificate profiles, canonical state digests, and Detached JSON Web
   Signature non-repudiation.
- **draft-pospichal-idr-enhe-nexthop-01** (new-draft, score 0, ignored_after_review) [none]: [IPv4 Next Hop Handling for ENHE Routes at Route Servers](https://datatracker.ietf.org/doc/draft-pospichal-idr-enhe-nexthop/) — RFC 8950 allows IPv4 NLRI to be advertised with an IPv6 next hop
   (Extended Next Hop Encoding, ENHE).  A route server that re-
   advertises such a route to a peer that does not support ENHE has no
   IPv4 next hop it could put into the route.  This document defines how
   the originating peer hands the route server its own IPv4 next hop in
   a BGP Large Community (the primary variant) or, as a fallback, in a
   plain 32-bit BGP community, so that the route server can rewrite the
   next hop on output without becoming a data-plane element and without
   withholding the route.  Without the community, the route server can
   only guess the address from its ARP and neighbor caches, which is
   less reliable.  The document also covers the opposite direction, a
   legacy origin and an ENHE-only receiver, where a link-local IPv6 next
   hop is computed from the MAC address of the origin.  The mechanism is
   not specific to RFC 8950.  It applies equally to other encodings of
   the next hop that a legacy peer cannot use, for example the Link Next
   Hop capability.  It is a transition mechanism: it is needed only
   until all peers at the exchange support the non-IPv4 next hop, and it
   becomes unnecessary once they do.
- **draft-preussmattsson-tls-mlkem1024-x448-04** (new-draft, score 0, ignored_after_review) [none]: [Post-Quantum Hybrid ML-KEM/X448 Key Agreement for TLS 1.3](https://datatracker.ietf.org/doc/draft-preussmattsson-tls-mlkem1024-x448/) — This document defines two post-quantum/traditional hybrid key
   exchange algorithms for TLS 1.3 that combine ML-KEM with X448:
   MLKEM1024X448 and MLKEM768X448.  MLKEM1024X448 targets a higher
   security level than X25519MLKEM768, matching the security level of
   AES-256 and ChaCha20.  MLKEM768X448 provides the same post-quantum
   security level as X25519MLKEM768 but a higher classical security
   level.  A large security margin can protect against future
   cryptanalytic advances, misuse, and implementation errors.  Compared
   with P-curves offering a similar security level, X448 is
   significantly faster and provides greater implementation robustness.
   A FIPS-validated implementation of MLKEM1024X448 or MLKEM768X448
   ensures that the ML-KEM component is FIPS-validated.  The algorithms
   defined in this document are intended for use with TLS 1.3, DTLS 1.3,
   and QUIC and follow the general hybrid key exchange construction
   defined for TLS 1.3.
- **draft-rfcxml-rfc-swl-103k-07** (new-draft, score 0, ignored_after_review) [none]: [SWL103K Protocol](https://datatracker.ietf.org/doc/draft-rfcxml-rfc-swl-103k/) — This document specifies SWL103K, a link-scoped Layer 2 compression
   and decompression mechanism.  SWL103K applies stateful compression to
   complete payloads using shared context between communicating peers.
   It defines a fixed 26-octet wire header with an explicitly reserved
   extension area, an algorithm code point registry, a template cache
   with 256 slots, and a negotiated analyzer that selects a compression
   mode per frame.  It does not attempt to compress high-entropy
   ciphertext: when Layer 4 or above payloads are encrypted, SWL103K
   reduces transport overhead through shared dictionaries and context,
   header and metadata compression, delta encoding, and frame
   aggregation, leaving the ciphertext unchanged.  For traffic that
   matches its stated assumptions, SWL103K can substantially reduce
   transmitted octets and may reach compression ratios on the order of
   103:1 for batches of selected telemetry and control messages; a
   single frame cannot reach that ratio.  SWL103K is intended for
   scoped, operator-managed deployments on a single link, not for global
   Internet deployment.
- **draft-rigopoulos-totp-implementation-guidance-00** (new-draft, score 0, ignored_after_review) [none]: [Update to the Time-Based One-Time Password Algorithm (TOTP): One-Time Use of an OTP](https://datatracker.ietf.org/doc/draft-rigopoulos-totp-implementation-guidance/) — Section 5.2 of RFC 6238 requires that the verifier not accept the
   second attempt of an OTP after a successful validation, and leaves
   the method to the implementer.  This document updates and extends RFC
   6238 with a stored last accepted time step and a single atomic check-
   and-store step, so that each OTP is accepted at most once.  It adds
   one recommendation on when an OTP is produced.  Nothing else changes.
   Reference code and test results are included.
- **draft-rigopoulos-totp-offline-audit-02** (new-draft, score 0, ignored_after_review) [none]: [TOTP with an Offline Time Source and a Prover-Side Viewed Record](https://datatracker.ietf.org/doc/draft-rigopoulos-totp-offline-audit/) — This document builds on RFC 6238 and does not update or replace it.
   It specifies two optional mechanisms, compatible with RFC 6238, for
   use with the Time-Based One-Time Password (TOTP) algorithm.  It
   specifies an Offline Time Source profile in which the prover derives
   Unix time from a local clock that has no network dependency, together
   with a declared maximum drift rate and a method for measuring that
   rate against a trusted reference.  It also specifies an append-only
   viewed record written on the prover when a TOTP value is displayed or
   copied, and optional verifier behaviour that uses that record to
   reject or flag an OTP accepted at a time- step the device never
   recorded as viewed.  This document also describes an optional
   Reference Device role, guidance for new hardware including offline
   crypto wallets, an optional binding of a viewed record to the action
   or transaction for which the code was displayed, and test results
   from a local simulation of verifier behaviour.  The TOTP value itself
   is computed exactly as in RFC 6238.  A viewed record detects unviewed
   or wrong-step OTPs; it does not prevent acceptance unless the
   verifier checks the record.  This document is Experimental.
- **draft-salih-spring-srv6-inter-domain-sids-10** (new-draft, score 0, ignored_after_review) [none]: [SRv6 inter-domain mapping SIDs](https://datatracker.ietf.org/doc/draft-salih-spring-srv6-inter-domain-sids/) — This document describes two new SRv6 end-point behaviors, called
   END.REPLACE and END.REPLACEB6.  These behaviors are used in
   distributed inter-domain solutions and are normally executed on
   border routers.  They also can be used to provide multiple intent-
   based paths across these domains.
- **draft-shkret-masque-bound-udp-ext-00** (new-draft, score 0, ignored_after_review) [none]: [Extensions to Bound UDP Proxying in HTTP for Proxies and Tunnels](https://datatracker.ietf.org/doc/draft-shkret-masque-bound-udp-ext/) — Bound UDP proxying in HTTP (draft-ietf-masque-connect-udp-listen)
   lets one proxying request exchange UDP with any number of targets
   through one public address.  This document specifies extensions that
   proxies and tunnels need on top of it:

   *  host name targets resolved by the proxy, with address family
      hints;

   *  delivery of datagrams sent while a registration is pending;

   *  reasons for refused contexts, and the address a name resolved to;

   *  a stated NAT mapping and filtering behaviour;

   *  an advertised idle timeout;

   *  resumption of a tunnel, with its public address and contexts,
      after the connection to the proxy is lost.

   The extensions are negotiated, or carried in capsules that endpoints
   ignore if they do not know them, so they interoperate with endpoints
   that implement only bound UDP proxying.

About This Document

   This note is to be removed before publishing as an RFC.

   Status information for this document may be found at
   https://datatracker.ietf.org/doc/draft-shkret-masque-bound-udp-ext/.

   Discussion of this document takes place on the Multiplexed
   Application Substrate over QUIC Encryption Working Group mailing list
   (mailto:masque@ietf.org), which is archived at
   https://mailarchive.ietf.org/arch/browse/masque/.  Subscribe at
   https://www.ietf.org/mailman/listinfo/masque/.

   Source for this draft and an issue tracker can be found at
   https://github.com/Kr1tos/bound-udp-ext.
- **draft-shkret-masque-bound-udp-motivation-00** (new-draft, score 0, ignored_after_review) [none]: [Multi-Target UDP Proxying for Proxies and Tunnels: Motivation and Measurements](https://datatracker.ietf.org/doc/draft-shkret-masque-bound-udp-motivation/) — This document explains why proxies and tunnels need multi-target UDP
   proxying in HTTP, and why neither CONNECT-UDP (RFC 9298), which
   serves one target per request, nor SOCKS5 UDP ASSOCIATE serves them
   well.  It describes how the extensions to bound UDP proxying in a
   companion document came about, compares the approaches, and reports
   measurements of all of them under emulated delay and loss, for a
   single proxy and for a chain of two proxies.
- **draft-simon-moq-redundant-publishers-00** (new-draft, score 0, ignored_after_review) [none]: [Redundant Publishers for Media over QUIC](https://datatracker.ietf.org/doc/draft-simon-moq-redundant-publishers/) — Live streaming services run redundant encoders.  The copies of a
   Track from two encoders are interchangeable, but they can differ in
   bytes.  Media over QUIC Transport (MOQT) treats two different Objects
   at the same Location as a malformed Track.  Therefore, a relay that
   receives both copies ends the Track.  This document defines
   REDUNDANT_PUBLISHERS, a Mandatory Track Property by which the
   Original Publishers of a Track declare that their copies can differ.
   A relay that supports the property delivers each Group from one
   Original Publisher and continues the Track when one Original
   Publisher fails.  Every Object carries PUBLISHER_TAG, an Object
   Property that identifies its Original Publisher.  A relay uses the
   tag to keep each Group from one Original Publisher across several
   hops.  An optional Object Property, PUBLISHER_ROLE, lets a relay
   prefer a main publisher.
- **draft-smith-intarea-v4-via-v6-no-rp-mods-01** (new-draft, score 0, ignored_after_review) [none]: [Carrying IPv4 routes with IPv6 Next Hops in IPv6 Routing Protocols without Modification](https://datatracker.ietf.org/doc/draft-smith-intarea-v4-via-v6-no-rp-mods/) — IPv4 routes with IPv6 next hops can be carried in existing IPv6
   routing protocols with implementation modifications only.  This memo
   describes how this can be achieved.
- **draft-suresh-webbotauth-verification-outcome-03** (new-draft, score 0, ignored_after_review) [none]: [Reporting Web Bot Auth Verification Outcomes](https://datatracker.ietf.org/doc/draft-suresh-webbotauth-verification-outcome/) — Web Bot Auth lets automated HTTP clients sign requests with HTTP
   Message Signatures and publish their keys in a directory.  Its
   protocol specification defines three verifier outcomes (verified,
   invalid and unverified) but no way for a verifier to tell the client
   which one it reached, or why.  A client whose request is refused
   cannot tell a bad signature from an expired one, or a missing key
   from a directory the verifier could not fetch.

   This document defines a problem type for reporting Web Bot Auth
   verification outcomes, carried in problem details content or in the
   Problem-Details header field, a small registry of reason codes,
   levels of disclosure that let a verifier limit what it reveals, and
   an optional well-known resource that clients can use to check their
   signatures against a verifier without affecting any other resource.
- **draft-templin-6man-aero-omni-amen-20** (new-draft, score 0, ignored_after_review) [none]: [AERO/OMNI Base Specification Amendments (Volume 1)](https://datatracker.ietf.org/doc/draft-templin-6man-aero-omni-amen/) — The Automatic Extended Route Optimization (AERO) and Overlay
   Multilink Network (OMNI) Interface functional specifications have
   reached a level of maturity ready for advancement in the RFC
   publication process.  Updates to the base specifications are
   documented in this first amendment and any additional future
   amendments as necessary.
- **draft-thinocorp-spec-00** (new-draft, score 0, ignored_after_review) [none]: [Well-Known Service Map for Modular Domain Discovery](https://datatracker.ietf.org/doc/draft-thinocorp-spec/) — This document defines a standardized JSON manifest format exposed via
   a Well-Known URI (/.well-known/service-map.json) to enable automated
   discovery of modular subdomains, web applications, and verified
   endpoints operated under a single domain namespace.
- **draft-winterschon-spa-ssef-baseline-00** (new-draft, score 0, ignored_after_review) [none]: [Standardized Performance Analysis: Baseline Metrics Analysis](https://datatracker.ietf.org/doc/draft-winterschon-spa-ssef-baseline/) — This document defines the Baseline: the reference capture of system
   state and metrics against which all later evaluation is compared.  A
   baseline is only useful if a second operator, on a second day, can
   reproduce it and get the same numbers within stated tolerance.  This
   document specifies what is captured, in what order, and what
   tolerance means.
- **draft-xu-idr-neighbor-autodiscovery-15** (new-draft, score 0, ignored_after_review) [idr]: [BGP Neighbor Discovery](https://datatracker.ietf.org/doc/draft-xu-idr-neighbor-autodiscovery/) — BGP is being used as the underlay routing protocol in some large-
   scaled data centers (DCs).  Most popular design followed is to do
   hop-by-hop external BGP (EBGP) session configurations between
   neighboring routers on a per link basis.  The provisioning of BGP
   neighbors in routers across such a DC brings its own operational
   complexity.

   This document introduces a BGP neighbor discovery mechanism that
   greatly simplifies BGP operations in such DC and other networks by
   automatic setup of BGP sessions between neighbor routers using this
   mechanism.
- **draft-yang-idr-sr-policy-weight-timerange-02** (new-draft, score 0, ignored_after_review) [none]: [BGP SR Policy Extensions for Weight Time Range](https://datatracker.ietf.org/doc/draft-yang-idr-sr-policy-weight-timerange/) — Segment Routing is a source routing paradigm that explicitly
   indicates the forwarding path for packets at the ingress node.  An SR
   Policy is a set of candidate paths, each consisting of one or more
   segment lists.

   In the scenario where there are multiple segment list paths, traffic
   load balancing can be achieved based on the weight value assigned to
   each path.  Typically, the weight value for each path is fixed.  This
   document defines an extension of BGP SR Policy for setting the weight
   value for each path based on time range.

## Errors / fetch failures

_None._
