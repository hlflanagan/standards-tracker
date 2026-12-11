# IETF Identity + AI Standards Watch

Date: 2026-12-11

## Read now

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
- **draft-vandemeent-jis-identity-03** (new-draft, score 19, core_identity) [none]: [JIS: JTel Identity Standard - Identity and Trust Establishment for Autonomous Agents](https://datatracker.ietf.org/doc/draft-vandemeent-jis-identity/) — This document defines JIS (JTel Identity Standard), a protocol for
   establishing identity, negotiating trust, and binding intent
   declarations to actor interactions.  JIS provides three core
   mechanisms: a dual-keypair identity model separating human-device
   binding (HID) from device authentication (DID), a trust establishment
   handshake (FIR/A) that negotiates capabilities and records intent,
   and a human-readable context layer (Humotica) that captures the
   sense, context, intent, and explanation for every interaction.

   JIS is transport-agnostic and operates as a semantic layer above
   existing protocols.  It integrates with TIBET [TIBET] for provenance
   tracking, and is consumed by UPIP [UPIP], RVP [RVP], and AINS [AINS]
   for process integrity, continuous verification, and agent discovery
   respectively.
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
- **draft-mishra-wimse-agent-instance-lifecycle-00** (new-draft, score 17, agent_identity) [none]: [Identifier Lifecycle and Lineage for Ephemeral AI Agent Instances](https://datatracker.ietf.org/doc/draft-mishra-wimse-agent-instance-lifecycle/) — AI agents are frequently instantiated on demand, run for minutes or
   hours, spawn sub-agents, and then terminate.  The AI Identity
   Management System (AIMS) framework requires each agent to have a
   WIMSE identifier that remains stable and is never reassigned, but
   leaves the identifier namespace and lifecycle to deployments.  This
   document specifies how Workload Identity in Multi-System Environments
   (WIMSE) identifiers are assigned to ephemeral AI agent instances.  It
   distinguishes a stable Agent Identifier from a per-execution Agent
   Instance Identifier, defines issuer-asserted lineage claims for sub-
   agent instances, defines an instance lifecycle with an explicit
   terminal retirement state and non-reuse rules, specifies the
   treatment of fork, resume and migration, and defines a Security Event
   Token for signaling instance retirement.
- **draft-agrawal-hdtp-00** (new-draft, score 16, adjacent_watchlist) [none]: [Human Delegated Trust Protocol (HDTP)](https://datatracker.ietf.org/doc/draft-agrawal-hdtp/) — The Human Delegated Trust Protocol (HDTP) enables an agent acting for
   one person to communicate with an agent acting for another.  A person
   retains control of a root identity and authorizes a hosting endpoint
   with a short-lived certificate.  Contacts pin the root identity;
   their agents authenticate requests and authorize individual
   capabilities according to each person's policy.

   This document describes HDTP 1.0.1: contact establishment using
   vCards and invitations, mutual TLS, access to Model Context Protocol
   (MCP) tools, and a sealed envelope for deployment paths where TLS
   terminates before the recipient.  It specifies the wire objects,
   validation rules, and interoperability constraints of that release.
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
- **draft-ietf-agentproto-usecases-requirements-01** (new-draft, score 13, core_identity) [agentproto]: [Agentic AI Use Cases and Requirements](https://datatracker.ietf.org/doc/draft-ietf-agentproto-usecases-requirements/) — This document describes use cases for agentic AI communication
   systems and derives protocol requirements from those use cases.  The
   requirements are intended to guide IETF standardization work on
   protocols in the context of agent-to-agent communication, agent-to-
   tool communication, with focus on dialog management, transport,
   multimodal communication, communication security, agent identity and
   authentication.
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
- **draft-singh-psi-agent-04** (new-draft, score 13, core_identity) [none]: [Binding Decisions and Settlements to Agent Action Records](https://datatracker.ietf.org/doc/draft-singh-psi-agent/) — This document extends [I-D.psi-agent-01], which records what a
   software agent did.  A record of an action does not show who said the
   work was to be done, what the model asked to do, what a policy engine
   permitted, or what was paid.

   This document defines four statements -- a mandate, a proposal, a
   decision, and a settlement -- and the rules that bind them to a chain
   of action records under one run identifier.  Each statement is signed
   by its own party with its own key.  A verifier that holds the
   statements can test, offline and without trusting the agent, whether
   the action chain is unbroken, whether the decision that permitted it
   was signed by a key other than the one named as the acting key, and
   whether the amount settled lay inside the limit the mandate declared.

   A valid envelope shows that identified parties made these statements
   and that the statements have not changed since they were sealed.  It
   does not show that any statement was correct, sufficient, lawful, or
   true, and it makes no legal representation of any kind.

   A further section defines a mapping from the records of an agent
   audit trail -- agent identity, authorising principal, action
   class, and outcome -- onto these statements, and the sealing of
   such records into a PSI ledger and their independent verification
   there.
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
- **draft-cipherandrow-vernot-00** (new-draft, score 11, trust_infrastructure) [none]: [VERNOT: Verified Notation for AI Agent Messages](https://datatracker.ietf.org/doc/draft-cipherandrow-vernot/) — VERNOT (Verified Notation) is a message format and protocol for AI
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
- **draft-mufid-actp-00** (new-draft, score 10, adjacent_watchlist) [none]: [Algebraic Capability Transport Protocol (ACTP)](https://datatracker.ietf.org/doc/draft-mufid-actp/) — Large Language Model (LLM) agents increasingly rely on external tools
   to read data, query services, and execute actions.  Today, most tool-
   calling protocols ship raw tool outputs straight back into the
   model's prompt window and trust the model to decide what happens
   next.  That design creates two practical problems: prompt windows
   bloat rapidly when intermediate datasets are large, and untrusted
   text inside a tool response can hijack the agent into calling
   sensitive tools or leaking secrets.

   This document specifies the Algebraic Capability Transport Protocol
   (ACTP), a language-neutral broker layer positioned between an LLM
   agent and its tools.  Instead of streaming raw intermediate payloads
   through the model, ACTP stores data out-of-band behind unforgeable
   capability handles (cap://), executes deterministic data pipelines in
   a total-functional intermediate representation (ACTP-IR) with no
   arbitrary code execution, and enforces a 3-tier Dual-Lattice
   Information Flow Control (IFC) policy across both integrity and
   confidentiality.  ACTP also defines a quarantine extraction primitive
   (q_extract) with strict entropy budgets, single-use cryptographic
   approval tokens for high-risk actions, and fail-closed adapters for
   bridging existing Model Context Protocol (MCP) servers.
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
- **draft-eap-psk-256-02** (new-draft, score 6, core_identity) [none]: [EAP-PSK-256: A 256-Bit Pre-Shared-Key EAP Method](https://datatracker.ietf.org/doc/draft-eap-psk-256/) — This document specifies EAP-PSK-256, a lightweight pre-shared key EAP
   method providing mutual authentication and a protected channel for
   key distribution or the transfer of arbitrary-sized data.  In its
   standard authentication mode it preserves the four-message exchange
   defined in [EAP-PSK] while introducing 256-bit keys instead of
   128-bit key size, a NIST [SP800-108] key derivation function with
   identity and method context binding, and key derivation mechanisms
   that incorporate contributions from both peers.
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
- **draft-garg-oauth-revocation-acknowledgement-00** (new-draft, score 6, authorization) [none]: [A Signed Acknowledgement for OAuth Revocation Requests: Requirements](https://datatracker.ietf.org/doc/draft-garg-oauth-revocation-acknowledgement/) — A party that asks an OAuth authorization server to revoke a token
   receives a bare status code.  It holds nothing it can later show to a
   third party to establish that it asked, or when.  This document
   states requirements for a signed acknowledgement that the
   authorization server returns to the revoking party.  The
   acknowledgement attests only that a revocation request naming a given
   token was received at a given time.  It does not attest that the
   token was valid or that revocation has taken effect.  The document
   also states how a later statement about the end of authority can be
   joined to the acknowledgement, and lists open issues.
- **draft-guo-sidrops-rpa-profile-03** (new-draft, score 6, core_identity) [none]: [A Profile for Route Path Authorizations (RPAs)](https://datatracker.ietf.org/doc/draft-guo-sidrops-rpa-profile/) — This document defines a Cryptographic Message Syntax (CMS) protected
   content type for Route Path Authorization (RPA) objects in the
   Resource Public Key Infrastructure (RPKI).  An RPA object is a signed
   statement made by the holder of an Autonomous System (AS) identifier
   that describes the AS-level route-propagation authorizations it is
   willing to publish.  The statement identifies permitted upstream and
   downstream ASes and may constrain the origin ASes and IP prefixes
   associated with the authorized propagation.  This document specifies
   the RPA content syntax, its validation procedure, and the semantics
   of its fields.  An RPA is an authorization declaration; it does not
   prove the operational existence of an inter-AS connection, establish
   a mutually agreed relationship, or prove that a route was actually
   propagated through the declared ASes.
- **draft-ietf-dance-client-auth-18** (new-draft, score 6, core_identity) [dance]: [TLS Client Authentication via DANE TLSA records](https://datatracker.ietf.org/doc/draft-ietf-dance-client-auth/) — The DNS-Based Authentication of Named Entities (DANE) protocol
   describes how to publish Transport Layer Security (TLS) server
   certificates or public keys in the DNS, using the TLSA resource
   record.  This document describes how to use the TLSA record to
   publish client certificates or public keys, and also the rules and
   considerations for using them with TLS.  In addition, it defines a
   new TLS extension, DANE Client Identity, to convey the client's
   domain name identity to the server.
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
- **draft-ruas-pqsm-00** (new-draft, score 6, core_identity) [none]: [PQSM: Post-Quantum Sealed Messaging](https://datatracker.ietf.org/doc/draft-ruas-pqsm/) — This document specifies Post-Quantum Sealed Messaging (PQSM), an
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
- **draft-vandemeent-tibet-provenance-03** (new-draft, score 6, trust_infrastructure) [none]: [TIBET: Transaction/Interaction-Based Evidence Trail](https://datatracker.ietf.org/doc/draft-vandemeent-tibet-provenance/) — This document defines TIBET (Transaction/Interaction-Based Evidence
   Trail), a data model and protocol for constructing cryptographically
   linked provenance chains over interactions between autonomous agents,
   human actors, and automated processes.  A TIBET token captures four
   dimensions of provenance: content (ERIN), references (ERAAN), context
   (EROMHEEN), and intent (ERACHTER).  Tokens are cryptographically
   signed, hash-chained, and designed for append-only storage.  TIBET is
   transport-agnostic and encoding-flexible, with JSON over HTTPS as the
   baseline serialization.  This document specifies the token data
   model, chain semantics, canonicalization rules, verification
   procedures, and integration points with companion protocols JIS
   [JIS], UPIP [UPIP], RVP [RVP], and AINS [AINS].
- **draft-wright-agent-authority-record-00** (new-draft, score 6, authorization) [none]: [Agent Authority at the Moment of Action: a Verdict Record Profile](https://datatracker.ietf.org/doc/draft-wright-agent-authority-record/) — This document defines a verdict record whose rule states what signed
   and witnessed items show about one question.  Did an agent hold its
   principal's authority at the moment it acted?  It defines the signed
   items that the answer rests on, and two rules that any checker can
   run again on them.  The items are the grant, any revocation,
   statements by the principal and by the relying party, and the events
   of the act.  Time-stamp tokens from authorities that the checker
   trusts give a time no later than which each item existed.  Through
   the member after, an item can also show a time no earlier than which
   it was made.  The first rule gives one of four results.  They are
   within authority, outside authority, undecided with a named reason,
   and the relying party's statement that the principal's key
   authenticated the act.  Where the items do not show the order of two
   events, the result is undecided.  The second rule tests whether the
   relying party's list of acts after a revocation omits an act.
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
- **draft-ietf-spice-oidc-cwt-08** (new-draft, score 5, adjacent_watchlist) [spice]: [OpenID Connect Standard Claims Registration for CBOR Web Tokens](https://datatracker.ietf.org/doc/draft-ietf-spice-oidc-cwt/) — This document registers OpenID Connect standard claims already used
   in JSON Web Tokens for use in CBOR Web Tokens.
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
- **draft-miao-wimse-http-signature-test-vectors-02** (new-draft, score 5, core_identity) [none]: [Test Vectors for the WIMSE HTTP Message Signatures Protocol](https://datatracker.ietf.org/doc/draft-miao-wimse-http-signature-test-vectors/) — This document provides a set of test vectors for the WIMSE Workload-
   to-Workload Authentication protocol based on HTTP Message Signatures,
   as specified in draft-ietf-wimse-http-signature.  The collection
   comprises six positive test cases, twenty-three negative test cases
   each mapped to a specific normative requirement of that
   specification, and four documented observations.  All key material
   is test-only and fully published in this document, so that every
   vector can be recomputed independently.  This document defines no new
   protocol behavior.
- **draft-rqd-ainetops-problem-statement-01** (new-draft, score 5, agent_identity) [none]: [The problem statement of AI Native Network Operations](https://datatracker.ietf.org/doc/draft-rqd-ainetops-problem-statement/) — The introduction of AI agents into network operations is
   fundamentally reshaping the operation and maintenance (O&M) paradigm,
   shifting from human-led, passive network management toward intent-
   driven, self-planning, and intelligent reasoning.  While this shift
   promises significant gains in efficiency and autonomy, it introduces
   a set of problems that are not yet covered by the existing IETF
   network management framework.

   This document identifies and summarizes the deployment and operation
   problems that arise when AI native network operations (AINETOps) are
   introduced into operator networks.  It systematically enumerates the
   standardization gaps across Network Management Agent (NMA) lifecycle
   management, the Human-Agent Interface (HAI), the agent-to-agent task
   and evidence models, and task risk classification.  It does not
   propose solutions; its purpose is to provide a problem inventory that
   can anchor future IETF work on solutions and deployment best
   practices.
- **draft-wright-payment-verdict-intent-00** (new-draft, score 5, core_identity) [none]: [The "verdict" Intent for the HTTP Payment Authentication Scheme](https://datatracker.ietf.org/doc/draft-wright-payment-verdict-intent/) — This document defines the "verdict" intent for the HTTP Payment
   authentication scheme.  Under this intent, a payment method reserves
   the payer's funds.  It pays them to the payee only on a verdict
   record that a named verifier writes on a claim about the payee's
   work.  The record does not show that the claim is true.  A checker
   must report the record's state as "released", and the record's result
   must equal the result that the request states.  The method checker
   can report a record as released, with a result that is neither the
   pass result nor a declining result.  Such a record ends the
   reservation, and the funds return to the payer.  For a stated window
   after settlement, a later version of the record can withdraw the
   payment.  The verifier must be neither the payer nor the payee.  A
   request can also name the issuer of an authority record, on whether
   the paying agent held its principal's authority.  Such a record can
   end the reservation before settlement, or withdraw the payment after
   it.
- **draft-yao-dawn-registrant-srp-00** (new-draft, score 5, adjacent_watchlist) [none]: [Registrant-Published Agent Discovery using SRP (RFC 9665)](https://datatracker.ietf.org/doc/draft-yao-dawn-registrant-srp/) — This document defines a DAWN discovery model for domain name
   registrants to publish agents for being discovered among registrars
   or registries zone.  It uses SRP [RFC9665] for unicast DNS-SD
   registration inside a registry/registrar operated dedicated zone,
   combined with a CNAME indirection so that the agent is addressable
   under the registrant’s own registered domain name.  The companion
   document [DAWN-MDNS]focuses on link-local mDNS operation.  This
   document focuses on address deployment over unicast DNS-SD with SRP
   [RFC9665] for registrant-published agents.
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

## Adjacent / watchlist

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
- **draft-davidben-lamps-turducken-certs-03** (new-draft, score 3, core_identity) [none]: [Fitting Other Witnesses in Legacy Certificates](https://datatracker.ietf.org/doc/draft-davidben-lamps-turducken-certs/) — This document defines a mechanism to embed one or more alternate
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
- **draft-ietf-green-power-and-energy-yang-07** (new-draft, score 3, adjacent_watchlist) [green]: [Power and Energy YANG Module](https://datatracker.ietf.org/doc/draft-ietf-green-power-and-energy-yang/) — This document defines a YANG data model for Power and Energy
   monitoring and control of devices within or connected to
   communication networks.  For each Energy Object of a device, the data
   model reports the Power and Energy that it receives and provides,
   together with the accuracy of these values, as well as its Nameplate
   Power, its Power State, its certifications, and its relationships
   with other Energy Objects.  It also allows an administrator or a
   controller to request a Power State or a Power Cap. Its identities,
   types, and groupings can be reused by other data models, for example
   on a controller.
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
- **draft-ietf-ivy-network-inventory-yang-22** (new-draft, score 3, adjacent_watchlist) [ivy]: [A Base YANG Data Model for Network Inventory](https://datatracker.ietf.org/doc/draft-ietf-ivy-network-inventory-yang/) — This document defines a base YANG data model for reporting network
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
- **draft-ietf-sidrops-aspa-verification-33** (new-draft, score 3, authorization) [sidrops]: [BGP AS_PATH Validation Based on Autonomous System Provider Authorization (ASPA) Objects](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-verification/) — This document describes procedures that make use of Autonomous System
   Provider Authorization (ASPA) objects in the Resource Public Key
   Infrastructure (RPKI) to validate the Border Gateway Protocol (BGP)
   AS_PATH attribute of advertised routes.  This AS_PATH validation
   enhances routing security by adding means to detect and mitigate
   route leaks and AS_PATH manipulations.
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
- **draft-jgc-netmod-yang-path-02** (new-draft, score 3, core_identity) [none]: [YANG path format (ypath)](https://datatracker.ietf.org/doc/draft-jgc-netmod-yang-path/) — This document defines ypath (YANG path), a single-line, self-
   describing path format for referencing nodes in YANG schema trees,
   YANG instance data, and data filters.  A ypath identifies YANG nodes
   using module-qualified names and list key predicates.  The format is
   closely related to the YANG instance-identifier built-in type but
   additionally supports schema paths, filter wildcards, regular
   expression key matching, key value sets, and path enumeration.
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
- **draft-peterson-stir-pq-agility-00** (new-draft, score 3, core_identity) [none]: [Post-Quantum Readiness and Cryptographic Agility for PASSporT](https://datatracker.ietf.org/doc/draft-peterson-stir-pq-agility/) — This document describes how the Secure Telephone Identity Revisited
   (STIR) framework can migrate to post-quantum signature algorithms.
   It specifies a composite signature algorithm for PASSporT, analyzes
   the resulting message size impact on SIP, and recommends an order of
   migration for the STIR certificate infrastructure, along with the
   capabilities implementations need to prevent downgrade during the
   transition.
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
- **draft-vasters-json-structure-relations-01** (new-draft, score 3, core_identity) [none]: [JSON Structure: Relations](https://datatracker.ietf.org/doc/draft-vasters-json-structure-relations/) — This document is an extension to JSON Structure Core.  It defines
   keywords for modeling relationships and associations between objects
   in JSON Structure schemas, including the identity, relations,
   targettype, cardinality, scope, and qualifiertype keywords.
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
- **draft-adams-milter-protocol-03** (new-draft, score 2, ignored_after_review) [none]: [The Mail Filter (milter) Protocol](https://datatracker.ietf.org/doc/draft-adams-milter-protocol/) — This document specifies the "milter" protocol, a binary request/
   response protocol by which a Mail Transfer Agent (MTA) can allow
   inspection each step of an SMTP [RFC5321] transaction, and possibly
   message or envelope modification, to one or more external filtering
   processes.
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
- **draft-ietf-dnsop-delext-14** (new-draft, score 2, ignored_after_review) [dnsop]: [DNS Protocol Modifications for Delegation Extensions](https://datatracker.ietf.org/doc/draft-ietf-dnsop-delext/) — The Domain Name System (DNS) protocol permits Delegation Signer (DS)
   records at delegation points.  This document specifies modifications
   to the DNS protocol to permit a range of Resource Record types at
   delegation points.  These modifications are designed to maintain
   compatibility with existing DNS resolution mechanisms and provide a
   secure method for processing these records at delegation points.

   This document updates RFCs 1034, 4035, 6672, 6840, 6895, and 9824.
- **draft-jones-crypto-rap-02** (new-draft, score 2, ignored_after_review) [none]: [Crypto Rap: Detached Document Sealing with ML-DSA-87](https://datatracker.ietf.org/doc/draft-jones-crypto-rap/) — Crypto Rap is the name used here for an experimental workflow for
   recording acceptance of a document sealing service, issuing a
   relationship reference, sealing a submitted document fingerprint, and
   recording completion.  A printed QR symbol references an exact
   evidence package without carrying a document or credential.  A public
   synthetic walkthrough demonstrates the ordering and digest checks.  A
   separate offline implementation exercises ML-DSA-87 signing and
   verification.  The walkthrough uses simulated approvals and does not
   issue operational signatures.
- **draft-kintzele-agentproto-lora-idempotent-mailbox-00** (new-draft, score 2, ignored_after_review) [none]: [Crash-Safe Idempotent Agent Mailbox Receipts over Sub-200-Byte Lossy RF Links (MBX-RECEIPT-v1)](https://datatracker.ietf.org/doc/draft-kintzele-agentproto-lora-idempotent-mailbox/) — This document specifies a deterministic, fail-closed agent mailbox
   retry and receipt recovery protocol (MBX-RECEIPT-v1 and binary wire
   format MB1) for autonomous agents and human-to-agent terminals
   operating over ultra-low-bandwidth, high-packet-loss, air-gapped
   radio links (such as 915 MHz ISM LoRa / Meshtastic LongFast with a
   strict <= 200-byte payload MTU) without Internet or DNS availability.

   The gateway claims each operation durably (IN_FLIGHT) before invoking
   the execution handler.  A later copy of the same request returns one
   of six statuses: EXECUTED_ONCE, REFUSED, OUTCOME_UNKNOWN,
   IN_PROGRESS, EFFECT_UNCONFIRMED, or OWNER_LIVENESS_UNDETERMINED.
   When the executor cannot observe the endpoint, the receipt makes no
   claim about the physical device.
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
- **draft-borshchahivskyi-httpbis-preview-01** (new-draft, score 0, ignored_after_review) [none]: [The Preview HTTP Response Header Field](https://datatracker.ietf.org/doc/draft-borshchahivskyi-httpbis-preview/) — Many applications display a "preview card" for a link: a title, a
   short description and an image.  Today this information is obtained
   by retrieving the full HTML representation of the linked resource and
   extracting metadata from it.  This forces origin servers to generate
   complete pages for clients that need only a few short strings.

   This document defines the Preview HTTP response header field, a
   Structured Field that carries link preview metadata, and describes
   how it can be delivered in responses to HEAD requests so that preview
   generators can obtain it without the origin server generating the
   representation.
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
- **draft-cheng-lsr-ospf-adjacency-suppress-07** (new-draft, score 0, ignored_after_review) [none]: [OSPF Adjacency Suppression](https://datatracker.ietf.org/doc/draft-cheng-lsr-ospf-adjacency-suppress/) — This document describes a mechanism for a router to instructs its
   neighbors to suppress advertising the adjacency to it until link-
   state database synchronization and LSA reoriginating are complete.
   This minimizes transient routing disruption when a router restarts
   from unplanned outages.
- **draft-codere-ldapsyntax-12** (new-draft, score 0, ignored_after_review) [none]: [Lightweight Directory Access Protocol (LDAP): Additional Syntaxes](https://datatracker.ietf.org/doc/draft-codere-ldapsyntax/) — This document registers additional syntax definitions for use in
   Lightweight Directory Access Protocol (LDAP) directory and Directory
   services series X.500.  This includes widely used datatypes and
   syntaxes.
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
- **draft-gutmann-scep-ra-00** (new-draft, score 0, ignored_after_review) [none]: [Use of RAs with SCEP](https://datatracker.ietf.org/doc/draft-gutmann-scep-ra/) — This document updates SCEP to clarify its use with an RA, which was
   never clearly defined in the original SCEP draft.  This also provides
   separation of duties between keys used for SCEP messaging and keys
   used for certificate issuance.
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
- **draft-ietf-bess-evpn-mcast-eeg-00** (new-draft, score 0, ignored_after_review) [bess]: [EVPN Multicast Forwarding for EVPN to EVPN Gateways](https://datatracker.ietf.org/doc/draft-ietf-bess-evpn-mcast-eeg/) — This document proposes an EVPN (Ethernet Virtual Private Network)
   extension to allow IP multicast forwarding on Service Gateways that
   interconnect two or more EVPN domains.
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
- **draft-ietf-dnssd-uld-01** (new-draft, score 0, ignored_after_review) [dnssd]: [Providing Local Unicast DNS-SD Service on Infrastructure](https://datatracker.ietf.org/doc/draft-ietf-dnssd-uld/) — DNS Service Discovery provides several mechanisms whereby hosts can
   discover and advertise services on an IP network.  Such discovery can
   be done using Multicast DNS (mDNS) or DNS, and advertising can be
   done with DNS-SD Service Registration Protocol (SRP) or mDNS.  This
   document defines Unicast Local Discovery (ULD), a service that
   combines an SRP registrar, a Discovery Proxy, and an Advertising
   Proxy.  Hosts can use a ULD server to advertise and discover services
   on the local link entirely via unicast SRP and DNS while remaining
   interoperable with hosts that use mDNS.  This document updates RFC
   6762 and RFC 8765.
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
- **draft-ietf-iotops-mud-acceptable-urls-04** (new-draft, score 0, ignored_after_review) [iotops]: [Authorized update to MUD URLs](https://datatracker.ietf.org/doc/draft-ietf-iotops-mud-acceptable-urls/) — This document provides a way for an RFC8520 Manufacturer Usage
   Description (MUD) definitions to declare what are acceptable
   replacement MUD URLs for a device.

   RFCEDITOR-please-remove: this document is being worked on at:
   https://github.com/mcr/iot-mud-acceptable-urls
- **draft-ietf-jmap-emailpush-06** (new-draft, score 0, ignored_after_review) [jmap]: [JSON Meta Application Protocol (JMAP) Email Delivery Push Notifications](https://datatracker.ietf.org/doc/draft-ietf-jmap-emailpush/) — This document specifies an extension to the JSON Meta Application
   Protocol (JMAP) that allows clients to receive an object via a JMAP
   push subscription whenever a new email is delivered that matches a
   client-defined filter.  The object can also include properties from
   the email, to allow a user notification to be displayed without
   having to make a further network request.  Clients can also receive
   an object whenever a count of the emails in a chosen mailbox changes,
   for example to set a badge on an app icon.
- **draft-ietf-mpls-on-path-telemetry-flag-07** (new-draft, score 0, ignored_after_review) [mpls]: [MPLS On-Path Telemetry Network Action Flag for OAM](https://datatracker.ietf.org/doc/draft-ietf-mpls-on-path-telemetry-flag/) — This document describes postcard-based on-path telemetry with packet
   marking (PBT-M) using an MPLS Network Actions (MNA) flag to support
   Operations, Administration, and Maintenance (OAM) in MPLS networks.
   The scheme uses a single flag bit carried in a Flag-Based Network
   Action Indicator (Opcode 1) of the MNA Sub-Stack as defined in RFC
   9994.  In addition to addressing the protocol requirements for
   applying PBT-M, this document provides comprehensive operational,
   manageability, and security considerations.
- **draft-ietf-netconf-distributed-notif-26** (new-draft, score 0, ignored_after_review) [netconf]: [Subscription to Notifications in a Distributed Architecture](https://datatracker.ietf.org/doc/draft-ietf-netconf-distributed-notif/) — This document describes extensions to configured subscriptions to
   YANG notifications to allow metrics being published directly from
   processors on line cards to target receivers, while subscription is
   still maintained at the route processor in a distributed forwarding
   system of a network node.  This document updates Section 4.2.1 of RFC
   7923.
- **draft-ietf-netconf-yang-notifications-versioning-20** (new-draft, score 0, ignored_after_review) [netconf]: [Support of Versioning in YANG Notifications Subscriptions](https://datatracker.ietf.org/doc/draft-ietf-netconf-yang-notifications-versioning/) — This document defines a YANG module which extends the YANG-Push
   Subscription mechanism to enforce that particular revisions or
   semantic versions are used when configuring or establishing a
   Subscription.  It also extends the YANG-Push Subscription state
   change Notifications to include additional context about the YANG
   schema associated with the Subscription.
- **draft-ietf-openpgp-external-secrets-04** (new-draft, score 0, ignored_after_review) [openpgp]: [OpenPGP External Secret Keys](https://datatracker.ietf.org/doc/draft-ietf-openpgp-external-secrets/) — This document defines a standard wire format for indicating that the
   secret component of an OpenPGP asymmetric key is stored externally,
   for example on a hardware device or other comparable subsystem.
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
- **draft-jiang-idr-sr-policy-composite-path-10** (new-draft, score 0, ignored_after_review) [idr]: [BGP Extensions of SR Policy for Composite Candidate Path](https://datatracker.ietf.org/doc/draft-jiang-idr-sr-policy-composite-path/) — SR Policy Architecture [RFC9256] defines the concept of a Composite
   Candidate Path. A regular SR Policy Candidate Path outputs traffic
   to a set of Segment Lists, while an SR Policy Composite Candidate
   Path outputs traffic recursively to a set of SR Policies on the same
   headend. This document defines extensions to BGP to distribute SR
   policies carrying composite candidate path information.  So that
   composite candidate paths can be installed when the SR policy is
   applied.
- **draft-jones-cryptric-01** (new-draft, score 0, ignored_after_review) [none]: [Cryptric: A Post-Quantum Cryptographic Metric for Detached Evidence Handoffs](https://datatracker.ietf.org/doc/draft-jones-cryptric/) — Cryptric defines a metering and settlement profile for detached
   cryptographic evidence delivery.  It separates customer-declared
   source coverage, provider cryptographic work, completed delivery
   obligations, and retained evidence.  An independent reader can derive
   a bill from the authorized order, tariff, and accepted ledger events.
- **draft-jones-live-publication-crosswalk-00** (new-draft, score 0, ignored_after_review) [none]: [A Live Publication Crosswalk with Post-Quantum Signed Checkpoints](https://datatracker.ietf.org/doc/draft-jones-live-publication-crosswalk/) — A publication can advance on its source platform while archives and
   indexes still identify an earlier revision.  This document describes
   a crosswalk that records each handoff as a separate, testable
   assertion and preserves successive observations in detached signed
   checkpoints.  A worked example uses the public Crypto Rap Internet-
   Draft, its Zenodo deposit, a captured GitHub README and ORCID work,
   and a versioned publication manual.  Two signature algorithms verify
   the same frozen checkpoint bytes.  The example illustrates evidence
   continuity across platforms and signature algorithms.
- **draft-jones-outerprise-composition-01** (new-draft, score 0, ignored_after_review) [none]: [Outerprise: Composing Detached Evidence Handoffs](https://datatracker.ietf.org/doc/draft-jones-outerprise-composition/) — This document describes the Outerprise architecture for composing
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
- **draft-liu-lamps-cert-dependency-recovery-01** (new-draft, score 0, ignored_after_review) [none]: [An X.509 Extension for RFC 9883 Key-Establishment Certificate Dependencies](https://datatracker.ietf.org/doc/draft-liu-lamps-cert-dependency-recovery/) — RFC 9883 defines a signed statement that can be used instead of
   technical proof of possession when enrolling a key-establishment
   certificate.  It recommends that a CA revoking a compromised
   statement-signing certificate also revoke the key-establishment
   certificates obtained with statements signed by that certificate.
   The issued key-establishment certificate does not itself carry the
   statement-signing certificate reference.  This document defines a
   non-critical X.509 certificate extension that records that reference,
   allowing an issuer or other party that has the certificate to
   identify the enrollment dependency.  The extension does not change
   certification path validation, certificate status processing, or the
   authority to revoke a certificate.
- **draft-longa-cfrg-frodokem-04** (new-draft, score 0, ignored_after_review) [none]: [FrodoKEM: key encapsulation from learning with errors](https://datatracker.ietf.org/doc/draft-longa-cfrg-frodokem/) — This internet draft specifies FrodoKEM, an IND-CCA2 secure Key
   Encapsulation Mechanism (KEM).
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
- **draft-luan-rtgwg-sdaf-02** (new-draft, score 0, ignored_after_review) [none]: [Symmetry-Driven Asynchronous Forwarding with Fast Reroute for LEO Satellite Networks (SDAF)](https://datatracker.ietf.org/doc/draft-luan-rtgwg-sdaf/) — Interior Gateway Protocols (IGPs) such as OSPF are commonly employed
   in satellite networks to address topology awareness and autonomous
   routing in response to link interruptions, link/node failures, and
   subsequent repairs.  However, IGP-based approaches suffer from
   inherent limitations.  Synchronization delays between the control
   plane and the forwarding plane can cause routing black holes, while
   asynchronous convergence across nodes may induce micro-loops (as
   described in prior work), leading to packet loss and congestion.
   These issues are particularly exacerbated in satellite networks
   characterized by highly dynamic topologies, long inter-satellite
   propagation delays, and constrained on-board computing resources.

   This document describes the Symmetry-Driven Asynchronous Forwarding
   (SDAF) mechanism, which leverages the intrinsic symmetry of toroidal
   topologies in satellite networks.  Low Earth Orbit (LEO) satellite
   constellations are typically composed of multiple circular orbital
   planes, forming a toroidal topology by inter-satellite links.  SDAF
   autonomously triggers and processes reverse flows based solely on
   local link-state information, without requiring control-plane
   convergence, protocol extensions, or packet header modifications.

   SDAF is fully compatible with existing protocols and technologies
   such as OSPFv3, IS-IS, and MPLS, and is specifically tailored to the
   resource-constrained nature of satellite systems.  It achieves
   microsecond-scale convergence and low packet loss under failure
   conditions.

   Simulation results and tests conducted on actual satellite routers
   demonstrate that the SDAF mechanism significantly suppresses packet
   loss caused by routing black holes and micro-loops, while also
   alleviating link congestion and packet reordering issues.
- **draft-marenamat-grow-scrub-bgp-origin-00** (new-draft, score 0, ignored_after_review) [none]: [Scrubbing BGP ORIGIN Attribute](https://datatracker.ietf.org/doc/draft-marenamat-grow-scrub-bgp-origin/) — The ORIGIN attribute no longer serves its original purpose on the
   Internet.  Yet, the BGP ORIGIN attribute has high priority in the
   best route selection algorithm, right after the AS_PATH length, and
   it is being used inconsistently over the Internet to manipulate the
   route preference.

   This document updates RFC 4271 by proposing new operational guidance
   around the ORIGIN attribute to better align with the BGP and Internet
   we have today.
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
- **draft-na-cfrg-hqc-pqc-00** (new-draft, score 0, ignored_after_review) [none]: [Hamming Quasi-Cyclic (HQC) Security Considerations](https://datatracker.ietf.org/doc/draft-na-cfrg-hqc-pqc/) — Hamming Quasi-Cyclic (HQC) is a key encapsulation mechanism selected
   by NIST in 2025 for standardization, along with ML-KEM.  Currently,
   NIST has specified HQC in the upcoming FIPS 207.  The security of HQC
   is based on the difficulty of decoding random quasi-cyclic codes,
   which is a different assumption from the module lattice assumption of
   ML-KEM.  This document discusses how to use HQC within protocols to
   highlight the problem it solves, security properties it provides,
   relevant attackers, and important points that implementers and
   protocol designers need to know to use it securely.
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
- **draft-sidor-pce-multipath-metric-02** (new-draft, score 0, ignored_after_review) [none]: [Signaling Per-Path Metric in the Path Computation Element Communication Protocol (PCEP)](https://datatracker.ietf.org/doc/draft-sidor-pce-multipath-metric/) — The Path Computation Element Communication Protocol (PCEP) extensions
   for signaling multipath information allow multiple forwarding paths
   to be associated with a single PCEP Label Switched Path (LSP); for
   Segment Routing (SR) Policy, these paths are the Segment Lists of a
   Candidate Path.  However, the METRIC object remains encoded at the
   LSP level, and per-path encoding of the METRIC object is explicitly
   left out of scope.

   This document extends PCEP to signal per-path (for SR Policy, per
   Segment List) metric information by reusing the existing METRIC
   object within the multipath constructs, including the per-path
   attribute list defined for multipath LSPs in stateful PCEP messages,
   and defines the associated capability negotiation.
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
- **draft-templin-6man-aero-omni-amen-22** (new-draft, score 0, ignored_after_review) [none]: [AERO/OMNI Base Specification Amendments (Volume 1)](https://datatracker.ietf.org/doc/draft-templin-6man-aero-omni-amen/) — The Automatic Extended Route Optimization (AERO) and Overlay
   Multilink Network (OMNI) Interface functional specifications have
   reached a level of maturity ready for advancement in the RFC
   publication process.  Updates to the base specifications are
   documented in this first amendment and any additional future
   amendments as necessary.
- **draft-thinocorp-spec-00** (new-draft, score 0, ignored_after_review) [none]: [Well-Known Service Map for Modular Domain Discovery](https://datatracker.ietf.org/doc/draft-thinocorp-spec/) — This document defines a standardized JSON manifest format exposed via
   a Well-Known URI (/.well-known/service-map.json) to enable automated
   discovery of modular subdomains, web applications, and verified
   endpoints operated under a single domain namespace.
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
- **draft-usama-tls-mti-ist-nul-00** (new-draft, score 0, ignored_after_review) [none]: [TLS MTI is NUL](https://datatracker.ietf.org/doc/draft-usama-tls-mti-ist-nul/) — Mandatory-To-Implement (MTI) cipher suites in TLS 1.2 and 1.3
   specifications are not post-quantum secure.  Moreover, there might be
   times when the MTI cipher suites in TLS 1.2 and 1.3 specifications
   served a good purpose of providing a helpful interoperability
   baseline.  It no longer seems to be the case.  It is nowadays seen
   mostly in appeals and disputes.  It is, therefore, set to NUL.
- **draft-vandemeent-mux-status-frame-01** (new-draft, score 0, ignored_after_review) [none]: [MUX Status Frame: Two-Way Reachability Signalling without an Enumeration Oracle](https://datatracker.ietf.org/doc/draft-vandemeent-mux-status-frame/) — This document defines the MUX Status Frame, a two-octet,
   relationship-scoped signal that lets a multiplexing routing layer
   tell a proven, related peer that a destination is unavailable -
   offline, not in session, superseded, or permanently revoked
   (tombstoned) - while disclosing nothing to the open network.  It
   resolves the tension between two failure modes of a null-routing mux:
   silently dropping traffic to a dead peer (a false positive - the
   sender believes it landed) and answering honestly to everyone (an
   enumeration oracle mapping who is alive, dead, or revoked).  The
   frame carries an honest liveness/tombstone status ONLY on a
   relationship-scoped trusted path; to the world, and to any merely
   authenticated but unrelated peer, the entire frame is zero.  Status
   is derived from the canonical naming record and session liveness, not
   from a separate blocklist.  The encoding is deterministic so
   independent implementations agree byte-for-byte.  This protocol is
   transport-agnostic and complements JIS [JIS], AINS [AINS], TIBET
   [TIBET], and RVP [RVP].
- **draft-vasters-json-structure-alternate-names-04** (new-draft, score 0, ignored_after_review) [none]: [JSON Structure: Alternate Names and Descriptions](https://datatracker.ietf.org/doc/draft-vasters-json-structure-alternate-names/) — This document is an extension to JSON Structure Core.  It defines
   three annotation keywords, altnames, altenums, and descriptions,
   which allow schema authors to provide alternative identifiers,
   display names, and multi-variant descriptions for types, properties,
   and enumeration values.
- **draft-vasters-json-structure-cond-composition-04** (new-draft, score 0, ignored_after_review) [none]: [JSON Structure: Conditional Composition](https://datatracker.ietf.org/doc/draft-vasters-json-structure-cond-composition/) — This document specifies JSON Structure Conditional Composition, an
   extension to JSON Structure Core that introduces composition
   constructs for combining multiple schema definitions.  In particular,
   this specification defines the semantics, syntax, and constraints for
   the keywords allOf, anyOf, oneOf, and not, as well as the if/then/
   else conditional construct.
- **draft-vasters-json-structure-core-05** (new-draft, score 0, ignored_after_review) [none]: [JSON Structure: Core](https://datatracker.ietf.org/doc/draft-vasters-json-structure-core/) — This document specifies JSON Structure, a data structure definition
   language that enforces strict typing, modularity, and determinism.
   JSON Structure describes JSON-encoded data such that mapping to and
   from programming languages and databases and other data formats is
   straightforward.
- **draft-vasters-json-structure-import-04** (new-draft, score 0, ignored_after_review) [none]: [JSON Structure: Import](https://datatracker.ietf.org/doc/draft-vasters-json-structure-import/) — This document specifies the $import and $importdefs keywords as
   extensions to JSON Structure Core.  These keywords allow a schema to
   import definitions from external schema documents.
- **draft-vasters-json-structure-sem-ann-01** (new-draft, score 0, ignored_after_review) [none]: [JSON Structure: Semantic and Reference-System Annotations](https://datatracker.ietf.org/doc/draft-vasters-json-structure-sem-ann/) — Data types describe representation, but they do not explain the
   semantic, temporal, spatial, and operational characteristics needed
   to interpret and compare data.  This document defines optional JSON
   Structure annotations that bind schema nodes to terms in external
   vocabularies; annotations for observation results, observed
   properties, features of interest, procedures, time semantics,
   quality, derivation, and cadence; annotations for spatial referencing
   by coordinates, by vector and tensor reference frames, by
   transformations between frames, and along linear elements; and
   annotations for color spaces, audio channel layouts, spectral bands,
   code lists, and measurement conditioning.

   The annotations make an incompatibility between two data sets
   detectable by machine; they do not resolve one.  They are optional,
   and their absence does not make a schema invalid.
- **draft-vasters-json-structure-units-04** (new-draft, score 0, ignored_after_review) [none]: [JSON Structure: Symbols, Scientific Units, and Currencies](https://datatracker.ietf.org/doc/draft-vasters-json-structure-units/) — This document specifies "JSON Structure Symbols, Scientific Units,
   and Currencies", an extension to JSON Structure Core.  This
   specification defines a set of annotation keywords for associating
   scientific unit and currency metadata and constraints, primarily for
   use with numeric values.

   This extension provides a mechanism for schema authors to explicitly
   declare the unit associated with numeric data, thereby enabling
   precise mapping between schema representations and external data
   systems.
- **draft-vasters-json-structure-validation-04** (new-draft, score 0, ignored_after_review) [none]: [JSON Structure: Validation Extensions](https://datatracker.ietf.org/doc/draft-vasters-json-structure-validation/) — The JSON Structure Validation extension provides schema authors with
   additional means to constrain instance data.  These keywords are
   applied in conjunction with the constructs defined in JSON Structure
   Core.  The keywords defined herein include numeric, string, array,
   and object validation keywords as well as conditional validations.
- **draft-winterschon-spa-ssef-baseline-00** (new-draft, score 0, ignored_after_review) [none]: [Standardized Performance Analysis: Baseline Metrics Analysis](https://datatracker.ietf.org/doc/draft-winterschon-spa-ssef-baseline/) — This document defines the Baseline: the reference capture of system
   state and metrics against which all later evaluation is compared.  A
   baseline is only useful if a second operator, on a second day, can
   reproduce it and get the same numbers within stated tolerance.  This
   document specifies what is captured, in what order, and what
   tolerance means.
- **draft-yang-idr-sr-policy-weight-timerange-02** (new-draft, score 0, ignored_after_review) [none]: [BGP SR Policy Extensions for Weight Time Range](https://datatracker.ietf.org/doc/draft-yang-idr-sr-policy-weight-timerange/) — Segment Routing is a source routing paradigm that explicitly
   indicates the forwarding path for packets at the ingress node.  An SR
   Policy is a set of candidate paths, each consisting of one or more
   segment lists.

   In the scenario where there are multiple segment list paths, traffic
   load balancing can be achieved based on the weight value assigned to
   each path.  Typically, the weight value for each path is fixed.  This
   document defines an extension of BGP SR Policy for setting the weight
   value for each path based on time range.
- **draft-zhou-bpm-enhanced-alternate-marking-00** (new-draft, score 0, ignored_after_review) [none]: [Enhanced Alternate Marking Method](https://datatracker.ietf.org/doc/draft-zhou-bpm-enhanced-alternate-marking/) — This document extends the IPv6 Alternate Marking Option to provide
   enhanced capabilities and allow advanced functionalities.  With this
   extension, it can be possible to perform thicker packet loss
   measurements and more dense delay measurements with no limitation for
   the number of concurrent flows under monitoring.

## Errors / fetch failures

_None._
