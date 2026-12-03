# IETF Identity + AI Standards Watch

Date: 2026-12-03

## Read now

- **draft-elekula-rats-ai-model-admission-profile-01** (new-draft, score 31, trust_infrastructure) [none]: [A RATS Profile for Attestation of AI Inference Model Admission and Runtime Binding](https://datatracker.ietf.org/doc/draft-elekula-rats-ai-model-admission-profile/) — This document specifies a Remote ATtestation procedureS (RATS)
   profile for establishing cryptographically verifiable evidence that
   an artificial intelligence (AI) inference model has been admitted
   into an execution environment and that the admitted model
   representation is bound to the runtime and execution components used
   to execute inference.

   The profile defines an Entity Attestation Token (EAT) claim for model
   admission, uses the EAT Measurements claim and the measured-component
   data model specified in RFC 10013, and defines a deterministic
   cryptographic binding across model provenance, admitted
   representation, runtime identity, execution-domain measurements,
   admission state, and Verifier freshness.

   Evidence is encoded as a CBOR Web Token (CWT) carried in a COSE_Sign1
   structure.  ESP256 is the mandatory-to-implement signature algorithm.
   SHA-256 is the mandatory-to-implement admission-binding algorithm.

   The profile specifies Attester and Verifier requirements,
   component-reference resolution, transformation provenance, admission
   lifecycle, runtime continuity, freshness, replay protection, failure
   handling, and interoperability requirements.

   The protocol establishes evidence about model identity, admission,
   and runtime association.  It does not establish model correctness,
   model safety, or the correctness of an inference result.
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
- **draft-laurie-rats-tmif-00** (new-draft, score 27, trust_infrastructure) [none]: [Transparency Metadata Endorsements and Appraisal Claims for Remote Attestation (TMIF)](https://datatracker.ietf.org/doc/draft-laurie-rats-tmif/) — Remote Attestation Procedures (RATS) enable a Verifier to appraise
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
- **draft-laurie-scitt-tmif-profile-00** (new-draft, score 26, trust_infrastructure) [none]: [A SCITT Profile for Falsifiable System Transparency and Software Provenance](https://datatracker.ietf.org/doc/draft-laurie-scitt-tmif-profile/) — The Supply Chain Integrity, Transparency, and Trust (SCITT)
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
   witness-quorum co-signed logs, specifies out-of-band Issuer key
   binding and predecessor-linked anti-rollback chaining, and describes
   an informative bridge for consuming resulting SCITT Transparent
   Statements inside Remote Attestation Procedures (RATS).
- **draft-seymour-wimse-connected-flight-09** (new-draft, score 26, authorization) [none]: [Zero Trust Fabric Layer Agent-to-Agent Chained Trust on a Connected Flight](https://datatracker.ietf.org/doc/draft-seymour-wimse-connected-flight/) — The Zero Trust Fabric Layer (ZTFL), an architecture the author
   previously published as "Zero Trust for Autonomous AI Agents: A
   Fabric Layer Architecture Verified in Cedar and AWS IAM" (SSRN,
   2026), verified a single autonomous agent issuing a single request.
   That earlier work by the author did not address what happens when
   that agent delegates its authority to a second agent, or a third, a
   pattern already standard in multi-agent orchestration.  Existing
   delegation mechanisms do not close this gap.  OAuth 2.0 Token
   Exchange represents prior actors as claims that are informational
   only for access control decisions.  Classical logic-based and
   relationship-based authorization models were built for stable, long-
   lived principals and do not enforce a tenant boundary at the specific
   hop where it is crossed, nor do they bind every hop in a chain to a
   single expiring credential established at the chain's origin.

   This document extends the author's ZTFL architecture with a chained
   authorization model, structured on the mechanics of international
   travel.  An immutable Passport establishes identity for the full
   journey.  A Ticket, issued once at task initiation as a conditional
   ephemeral credential, binds every subsequent hop to the same
   authorized chain; a locally valid-looking Boarding Pass that cannot
   trace back to it is rejected regardless of appearance.  A per-hop
   Boarding Pass, a child ephemeral token derived from and traceable to
   the Ticket, authorizes each leg.  A Visa, an explicit and narrowly
   scoped grant, is required only at the moment a hop crosses a tenant
   boundary the Passport alone cannot cross.  The model is formalized as
   a boundary-conditional evaluation function, implemented and validated
   against the Cedar policy language, and compared directly against
   OAuth Token Exchange, delegation logic, and relationship-based
   authorization on two properties none of them enforce structurally:
   chain-wide traceability to a single origin, and containment at the
   boundary itself.

   This document further shows that the model's per-hop Boarding Pass
   structurally resists mid-chain redirection, including redirection
   caused by prompt injection reaching an intermediate agent, because
   issuing a Boarding Pass requires standing the redirected agent never
   holds and cannot acquire by altering its own behavior.  This document
   also defines a durable consumption record that limits each hop to a
   single completion, and states the bounds beyond which replay and mid-
   chain redirection do not extend.

   Those bounds govern where an agent may go and how often.  They do not
   govern what an agent holding a valid Boarding Pass does during a hop.
   A section on conduct during a hop states where this document stops.
   Once a hop is admitted on a valid Boarding Pass, the reach of the
   agent holding it is capped at a single execution of the preauthorized
   frozen call, and inspecting or policing conduct within a hop belongs
   to the application layer and to runtime sandboxing.
- **draft-tonyai-a2a-trust-04** (new-draft, score 26, adjacent_watchlist) [none]: [Agent-to-Agent Trust, Identity, and Verifiable Provenance](https://datatracker.ietf.org/doc/draft-tonyai-a2a-trust/) — This document defines a trust model for agent-to-agent (A2A)
   interactions in multi-agent AI systems.  It specifies how agents
   obtain verifiable identities via CA-signed templates, how spawn
   chains are cryptographically established and validated, how dynamic
   policies are governed under a dual-signature model, and how cross-
   organizational agent interactions are explicitly authorized.  The
   model applies existing PKI primitives (X.509, CRL, CSR) and
   established identity patterns (OAuth 2.0, On-Behalf-Of) to the
   problem of agent provenance.  It complements the workload identity
   and OAuth delegation work in progress, supplying what that work
   leaves to the deployment: who signs an agent's bounds, how agents
   that create other agents are bounded, and per-call proof that the
   agent presenting a token is the one it names.  It addresses non-human
   identity only.  This document does not address agent-to-resource
   access control, human-in-the-loop orchestration, agent behavior, or
   the identity of the person an agent acts for, as those concerns
   belong to the resource enforcement layer, the orchestration layer,
   and the delegation layer respectively.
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
- **draft-gruszka-audit-decision-receipts-13** (new-draft, score 20, trust_infrastructure) [none]: [Decision Receipts for Approvals, Declined Actions and Executed Actions in Agent Audit Records](https://datatracker.ietf.org/doc/draft-gruszka-audit-decision-receipts/) — The architecture for auditing agent delegation and interactions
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
- **draft-das-agent-sovereign-assurance-00** (new-draft, score 19, adjacent_watchlist) [none]: [Sovereign, Federated, Privacy-Preserving and End-to-End Assurance of AI Agent Execution Finality](https://datatracker.ietf.org/doc/draft-das-agent-sovereign-assurance/) — Execution control must work when parts of the system are offline,
   belong to other organisations, or sit in other jurisdictions.  It
   must keep working under resource exhaustion, protect the privacy of
   the evidence it relies on, and be checkable as a whole.  A design
   that works only with a connected, single-owner, fully trusted system
   is not a design for the places where agents are deployed.

   This document specifies sovereign, offline and intermittently
   connected execution finality with local authority envelopes.  It
   specifies federated and cross-organisation finality, so that parties
   that do not trust each other can still bind an operation to
   authority.  It specifies external-service and tool finality,
   resource-exhaustion and verification-availability resistance, and
   privacy-preserving finality evidence with selective disclosure and
   zero-knowledge verification.  It specifies model, agent and
   algorithmic verification, and end-to-end execution-finality assurance
   with deployment conformance and adaptive enforcement.

   The mechanisms are intended to work with sovereign cloud offerings,
   federated identity and data-space initiatives, zero-knowledge and
   confidential-computing platforms from vendors and projects such as
   Microsoft, Google, Amazon, AMD, Intel, NVIDIA and open trust
   frameworks, and with agent platforms from Anthropic, OpenAI and Meta.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242

   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control
   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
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
- **draft-elekula-rats-attestation-transition-00** (new-draft, score 18, trust_infrastructure) [none]: [Post-Quantum Attestation Identity Transition Assurance for Remote Attestation Procedures (RATS)](https://datatracker.ietf.org/doc/draft-elekula-rats-attestation-transition/) — Remote ATtestation procedureS (RATS) establish confidence in the
   trustworthiness of remote system components through the appraisal of
   Evidence by Verifiers and the subsequent consumption of Attestation
   Results by Relying Parties.

   The transition from classical public-key cryptography to post-quantum
   cryptography introduces a challenge that is not limited to replacing
   signature algorithms or key material.

   An attestation identity can change its cryptographic representation
   while retaining an asserted association with the same physical system
   component and Attesting Environment.  Establishing that association
   requires more than validating a signature produced by the replacement
   key.

   In particular, a transition that relies exclusively on the
   cryptographic authority of a retiring classical key can inherit the
   security weakness that motivated the transition.

   This document investigates an independent transition-assurance model
   for RATS.  It examines how transition authorization, hardware-root
   evidence, identity binding, migration history, anti-rollback
   protection, and verifier validation can be represented as
   independently assessable trust information.

   The document introduces a conceptual Attestation Identity Transition
   Statement (AITS), a transition-lineage model, and a verifier-side
   transition validation procedure.

   These constructs are intended to support the investigation of
   interoperable RATS information models and associated procedures.
   They do not constitute a new cryptographic algorithm, nor do they
   establish that a replacement key is trustworthy merely because it
   possesses a valid signature.

   The document identifies security requirements and open
   implementation questions for post-quantum attestation migration,
   particularly for long-lived and hardware-rooted systems.
- **draft-ietf-rats-ear-07** (new-draft, score 18, verifiable_claims) [rats]: [EAT Attestation Results](https://datatracker.ietf.org/doc/draft-ietf-rats-ear/) — This document defines the EAT Attestation Result (EAR) message
   format.

   EAR is used by a Verifier to encode the result of the appraisal over
   an Attester's Evidence.  It embeds an AR4SI's "trustworthiness
   vector" to present a normalized view of the evaluation results, thus
   easing the task of defining and computing authorization policies by
   Relying Parties.  Alongside the trustworthiness vector, EAR provides
   contextual information bound to the appraisal process.  This allows a
   Relying Party (or an auditor) to reconstruct the frame of reference
   in which the trustworthiness vector was originally computed.  EAR
   supports simple devices with one Attester as well as composite
   devices that are made of multiple Attesters, allowing the state of
   each Attester to be separately examined.  EAR can also accommodate
   registered and unregistered extensions.  It can be serialized and
   protected using either CWT or JWT.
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
- **draft-elekula-rats-ai-inference-binding-00** (new-draft, score 17, trust_infrastructure) [none]: [Evidence for AI Inference Execution and Result Binding Using RATS](https://datatracker.ietf.org/doc/draft-elekula-rats-ai-inference-binding/) — AI inference services may execute within Trusted Execution
   Environments (TEEs), confidential virtual machines, protected
   processes, or heterogeneous platforms containing accelerators.
   Remote attestation can provide evidence about the identity,
   integrity, configuration, and operational state of components.
   Such evidence does not, by itself, establish that a particular
   inference request was processed by a particular model
   representation, that the claimed computation was faithfully
   performed, or that the result delivered to a relying party is the
   result of that operation.

   This document defines an architecture for associating
   inference-operation evidence, model and runtime identity,
   execution-assurance evidence, freshness context, and the delivered
   result. It applies the RATS architecture and existing IETF formats
   without defining a new RATS role, protocol, cryptographic
   primitive, EAT claim, or universal inference-result format. It
   distinguishes integrity of association from evidence of
   computational execution and from semantic correctness.
- **draft-elekula-rats-ai-model-admission-00** (new-draft, score 17, trust_infrastructure) [none]: [A RATS Profile for Attestation of AI Inference Model Admission and Runtime Binding](https://datatracker.ietf.org/doc/draft-elekula-rats-ai-model-admission/) — This document specifies a Remote ATtestation procedureS (RATS)
   profile for determining whether a particular AI model artifact, its
   admitted representation, and a designated inference runtime instance
   satisfy an admission policy.

   The profile defines protocol messages, CBOR encodings, challenge and
   nonce handling, Evidence authentication, Verifier appraisal, signed
   Attestation Results, Admission Authorization Statements, package
   manifests, runtime binding, authorization status, revocation, error
   handling, and conformance requirements.

   The profile uses the RATS Passport model.  An Attester obtains
   Evidence from an Attesting Environment and submits it to a Verifier.
   The Verifier appraises the Evidence and returns a signed Attestation
   Result to the Attester.  The Attester presents the result and its
   associated appraisal transcript to a Relying Party (RP), which
   independently validates the result and makes the final admission
   decision.

   This specification does not certify model quality, safety, fairness,
   correctness, or inference outputs.  It establishes evidence-based
   authorization to admit a specifically identified model representation
   into a specifically identified inference execution domain.
- **draft-luna-eagf-agent-delegation-semantics-04** (new-draft, score 17, core_identity) [none]: [Semantic Governance Requirements for AI Agent Delegation and Handoff](https://datatracker.ietf.org/doc/draft-luna-eagf-agent-delegation-semantics/) — AI agents increasingly decide and act on behalf of organizations and
   delegate work to other agents.  Identity, authentication,
   authorization and runtime control mechanisms establish who is acting
   and what is permitted, but they do not by themselves preserve the
   organizational meaning of a delegation: the bounded authority,
   purpose, material context, and the distinction between a
   recommendation, a decision, an action and its outcome.  This document
   states requirements, derived from the Enterprise Agent Governance
   Framework (EAGF), that such semantics be preserved across tool calls,
   delegations and agent-to-agent handoffs.  It defines no new protocol.
- **draft-das-agent-memory-erasure-minimization-00** (new-draft, score 16, agent_identity) [none]: [Derived-Memory Provenance Erasure, Non-Revival and Task-Preserving Context Minimization for AI Agents](https://datatracker.ietf.org/doc/draft-das-agent-memory-erasure-minimization/) — Agent memory is rarely a single table.  A fact is summarised,
   embedded, indexed, cached, written to a graph, copied into a
   procedural note and synchronised to another device.  Deleting the
   source record does not delete what was derived from it, and a
   background job, a restored backup or a sync can bring it back.  When
   a person withdraws consent or an administrator revokes a source, the
   question is not whether the source is gone but whether anything still
   depends on it.

   This document specifies derived-memory provenance erasure and non-
   revival.  A directed derivation graph records which memory items
   derive from which sources and through which transformations.  A
   revocation propagates through derivation dependencies to a revocation
   closure, a remediation plan preserves items that have independent
   authority, storage, index and cache remediation proceeds with
   publication fencing, retrieval admission refuses revoked material in
   the meantime, asynchronous derivation jobs and restoration are
   controlled so that revoked items are not recreated, and completion is
   verified within stated system boundaries.  The document also
   specifies the converse discipline for what leaves the agent: task-
   preserving context minimisation, in which the least context
   sufficient for the task is chosen from candidate projections by
   comparing task fidelity with disclosure exposure, staged disclosure
   is controlled, and pseudonymous references in results are resolved
   locally.

   The mechanisms are intended to work with vector databases, memory
   stores, retrieval frameworks, data-governance tools and model
   gateways from vendors such as Google, Microsoft, Amazon, Pinecone,
   Elastic, MongoDB, Snowflake, Anthropic and OpenAI.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242

   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control

   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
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
- **draft-elekulak-agentproto-linked-dialog-00** (new-draft, score 16, adjacent_watchlist) [none]: [Privacy-Preserving Verification of Linked-Dialog Relationships Across Trust Boundaries](https://datatracker.ietf.org/doc/draft-elekulak-agentproto-linked-dialog/) — Distributed agentic systems establish dialogs across agents, tools,
   services, and administrative trust boundaries.  A verifier may need
   to determine whether two dialogs are related without receiving their
   complete contents or relying exclusively on an intermediary's
   assertion.

   This document specifies a protocol for representing, exchanging, and
   evaluating linked-dialog relationship assertions.  It defines signed
   relationship assertions, assertion revision and withdrawal,
   propagation authorization and revocation, evidence descriptors,
   evidence positions, comparison bases, temporal evaluation,
   verification outcomes, and evidence-completeness assessments.

   Each verification result is bound to the relationship assertion
   evaluated, the comparison basis applied, the evidence positions
   examined, the completeness boundary assessed, and the temporal
   reference used.  Verification and evidence completeness are reported
   independently.  Assertion validity and permission to propagate an
   assertion are also independent.

   The protocol uses CBOR for encoding, COSE for signed objects, SHA-256
   for object identifiers, and HTTP over TLS for its initial transport
   binding.  It supports selective evidence disclosure and does not
   require disclosure of complete dialog transcripts, prompts, model
   state, or unrelated application data.
- **draft-ietf-oauth-sd-jwt-vc-28** (new-draft, score 16, verifiable_claims) [oauth]: [SD-JWT-based Verifiable Digital Credentials (SD-JWT VC)](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/) — This specification describes data formats as well as validation and
   processing rules to express Verifiable Digital Credentials with JSON
   payloads with and without selective disclosure based on the SD-JWT
   format.

   Furthermore, this specification updates RFC7800 to allow for the
   Confirmation Claim (cnf) to be used regardless of the presence or
   absence of other claims.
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
- **draft-kanojia-creduent-agent-uri-02** (new-draft, score 15, core_identity) [none]: [The 'creduent' Uniform Resource Identifier (URI) Scheme and Cryptographic Attestation Protocol](https://datatracker.ietf.org/doc/draft-kanojia-creduent-agent-uri/) — This document specifies the 'creduent' Uniform Resource Identifier
   (URI) scheme and its associated cryptographic attestation protocol.
   The 'creduent' scheme defines a transport-agnostic, cryptographically
   verifiable addressing layer for identifying autonomous software
   agents, binding domain ownership via DNSSEC TXT records, resolving
   agent identity documents via deterministic HTTPS well-known paths,
   and validating attenuated capability delegation tokens with Proof-of-
   Possession.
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
- **draft-wang-ccs-runtime-verification-01** (new-draft, score 15, core_identity) [none]: [A Runtime Verification Receipt Format for Agent Auditing](https://datatracker.ietf.org/doc/draft-wang-ccs-runtime-verification/) — The Correctover Conformance Shape (CCS) defines a tamper-evident,
   cryptographically bound receipt format that provides runtime
   verification for agent tool invocations.  Each CCS receipt captures a
   seven-dimensional verification outcome -- Structure, Schema, Latency,
   Cost, Identity, Integrity, and Security -- as a single artifact
   suitable for consumption by audit, compliance, and observability
   systems.

   CCS is designed as a pluggable runtime verification infrastructure
   layer that complements -- but does not replace -- existing and
   emerging agent protocol work at the IETF.  Specifically: (1) the
   AUDIT effort (draft-kuehlewind-audit-architecture) defines an
   auditing architecture with Action Record and Authorization Transition
   Record types; a CCS receipt provides the verifiable, tamper-evident
   evidence payload that can populate these record types with
   cryptographically bound proof of runtime governance decisions.  (2)
   The agentproto WG-forming effort (IETF 126 BoF) addresses agent-to-
   agent and agent-to-tool communication protocols; CCS provides per-
   invocation, sub-millisecond runtime verification that operates
   beneath the session/transport layer, complementing protocol-level
   context exchange with evidence-level integrity guarantees.

   Version 1.1 of the CCS receipt comprises 29 fields with full Ed25519
   signature coverage, including three causal chain fields
   (rule_version, tool_call_id, args_digest) that elevate the Integrity
   dimension from behavioral traceability to verifiable decision
   causality.  The reference implementation (ccs-verifier v1.1.0, PyPI)
   passes 154 conformance tests across all verification dimensions.

   This document specifies the CCS Receipt Schema, the Canonical
   Configuration model, the nine binding mechanisms, key management,
   transport requirements, verifier source classification, conformance
   levels, and negative test cases.  CCS is protocol-agnostic: it is not
   bound to Model Context Protocol (MCP), Agent2Agent (A2A), or any
   other specific agent protocol, and can be integrated into any runtime
   that governs tool invocations.
- **draft-das-agent-effect-path-cutset-00** (new-draft, score 14, agent_identity) [none]: [Effect-Path Cutset Enforcement, Hardware-Topology Discovery and Bypass Detection for AI Agents](https://datatracker.ietf.org/doc/draft-das-agent-effect-path-cutset/) — Enforcement is only meaningful if every route to the effect passes
   through it.  On modern machines the routes are many: a network card
   with its own queue, a GPU that can issue DMA, a storage controller, a
   peripheral reachable through a bus bridge, a management controller.
   A control placed on the software path does nothing about a hardware
   path that reaches the same resource.

   This document specifies effect-path cutset enforcement.  A cutset is
   a set of enforcement points such that no effect-capable route from
   the agent to the resource avoids them.  The document defines how the
   topology is discovered under protection, how dynamic or hidden bypass
   paths are detected, how enforcement coverage is attested, and how
   finality is bound to a coverage generation so that a topology change
   invalidates earlier authorisation.  Profiles also cover heterogeneous
   hardware effectuation with device-bound authority, DMA-aware
   operation, accelerator command queues, and hardware roots of trust
   with measured execution and attested finality enforcement.

   The mechanisms are intended to work with platform and device security
   features such as IOMMUs, PCIe access-control services, confidential-
   computing platforms from AMD, Intel and NVIDIA, data-processing
   units, and cloud nitro-style offload cards, and with agent runtimes
   from Anthropic, OpenAI and Google.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242

   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control
   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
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
- **draft-das-agent-cross-layer-continuity-00** (new-draft, score 13, trust_infrastructure) [none]: [Cross-Layer Effect Continuity and Independent Runtime Observation for AI Agent Execution](https://datatracker.ietf.org/doc/draft-das-agent-cross-layer-continuity/) — An authorised action and the action that is actually carried out can
   differ without anyone noticing.  The agent proposes one thing, a
   framework rewrites it, a library serialises it differently, a driver
   or a kernel alters it again, and the operation that finally reaches
   the external resource is not the one that was approved.  Logging the
   approval and logging the outcome does not show that the two are the
   same operation.  This document specifies cross-layer effect
   continuity: a protected commitment that links the authority source,
   the derivation of the candidate act, independently observed runtime
   state and the effect path, so that the operation at the boundary can
   be shown to correspond to the one that was authorised.

   The document also specifies independent runtime observation.
   Observations about what the agent environment is doing are collected
   by witnesses that the agent cannot influence, reconciled across
   several sources, and bound with evidence to the decision.  A
   protected consistency barrier prevents effectuation when the observed
   state, the derivation witness and the committed operation do not
   agree, and a causal mechanism ties observation to effectuation so
   that a mutation between check and use is fenced.  The profiles cover
   authorisation representation, candidate act descriptors, effect-path
   discovery and coverage, the continuity commitment, consistency
   barriers, multi-source witness reconciliation and evidence handling.

   The mechanisms are intended to sit beside platform attestation,
   runtime security and observability tools from vendors such as
   Microsoft, Google, Amazon, Cisco, CrowdStrike and Datadog, hardware
   roots of trust from AMD, Intel and NVIDIA, and agent platforms from
   Anthropic, OpenAI and Meta.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242
   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control

   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
- **draft-das-agent-delegation-composite-00** (new-draft, score 13, agent_identity) [none]: [Delegation-Chain Authority Conservation and Multi-Sink Composite Effectuation for AI Agents](https://datatracker.ietf.org/doc/draft-das-agent-delegation-composite/) — Agents delegate to other agents, and one task can touch several
   systems at once.  When authority is delegated, nothing in a typical
   token chain stops a child from exercising more than its parent had,
   or stops several children from together exceeding the parent's
   allowance.  When a task spans several resources, a partial success
   leaves the world in a state nobody authorised: some effects have
   happened and others have not.

   This document specifies delegation-chain authority conservation with
   multi-agent effect attribution: authority passed down is never
   greater in total than the authority held, effects are attributed
   through the chain to the originating authority, and delegation
   lineage is recorded.  It specifies multi-sink composite effectuation
   with dependency-aware authorisation, partial-completion handling and
   compensation, so that a composite operation is authorised, enforced
   and accounted as one unit.  It further specifies multi-agent and
   delegated workflow finality with cross-agent causal attribution, and
   cross-tenant and cloud-resource effectuation with tenant-bound
   authority and resource-bound checks.

   The mechanisms are intended to work with identity, workflow and cloud
   control planes from vendors such as Microsoft, Google, Amazon, Okta
   and Temporal, and with multi-agent platforms from Anthropic, OpenAI
   and Meta.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242

   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control
   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
- **draft-das-agent-network-egress-finality-00** (new-draft, score 13, agent_identity) [none]: [Post-Resolution Network Egress Finality and Protected Credential Mediation for AI Agent Sandboxes](https://datatracker.ietf.org/doc/draft-das-agent-network-egress-finality/) — AI agents now fetch web pages, call APIs and run code that opens its
   own network connections.  Most deployments restrict this with an
   allowlist of host names or address ranges, checked before the name is
   resolved and before the connection is made.  That check is correct
   for the request as written, yet the packet that leaves the machine
   can go somewhere else: a name can resolve to a different address on
   the second lookup, a redirect can lead elsewhere, a reused connection
   can still point at an earlier peer, and a proxy can resolve the name
   on its own.  This document specifies network-egress finality for AI
   agent sandboxes: the destination decision is taken on the effective
   endpoint, after resolution and connection, bound to one connection
   generation, and enforced by a sink that verifies the authorisation
   again at the point of send.

   The document also specifies protected credential mediation.  The
   agent holds only a surrogate.  A host-side broker substitutes the
   real secret after the effective endpoint has been verified, so a
   secret is never released toward a destination that was not authorised
   for that exact connection.  Profiles cover DNS answer handling,
   connection and socket-peer binding, TLS service identity, redirects,
   HTTP/2 coalescing, HTTP/3 migration, proxies and tunnels, address
   translation, service meshes, and container tool dispatch.

   The mechanisms are intended to sit beside, and not replace, existing
   controls such as egress proxies, Kubernetes network policy, service
   meshes, cloud firewalls and identity-aware gateways from vendors
   including Google, Microsoft, Amazon, Cloudflare, Cisco, Palo Alto
   Networks and others, and beside agent runtimes from Anthropic, OpenAI
   and Meta.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242
   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control

   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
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
- **draft-dogru-cedulon-checkpoint-02** (new-draft, score 13, trust_infrastructure) [none]: [Cedulon Checkpoints: Epoch Witnesses and Transparency](https://datatracker.ietf.org/doc/draft-dogru-cedulon-checkpoint/) — This document specifies epoch checkpoints, the transparency witness
   and the anchoring of checkpoints for the Cedulon audit layer.  The
   object an audit hashes is the bare checkpoint COSE_Sign1.
   Registering a SCITT Signed Statement remains allowed (MUST-T11-14)
   and that outer statement is not the object the audit matches.  The
   spend receipt, rail-extract reconciliation and trust-root rules live
   in the companion Cedulon Core document.  A verifier that pins a
   witness key and holds a usable issuer root can detect a withheld or
   rolled-back checkpoint from a body that answers to that root (MUST-
   T11-16); without those pins the suppression guarantee is conditional.
- **draft-lmtlssss-exact-state-contraction-01** (new-draft, score 13, trust_infrastructure) [none]: [ta. (TAA): Exact State Contraction and Source-Bound Exact-Computation Statements](https://datatracker.ietf.org/doc/draft-lmtlssss-exact-state-contraction/) — This document defines the computer-science term ᑕ. (U+1455 U+002E),
   spoken TAA.  It denotes exact state contraction: a replacement of a
   computational representation by a retained state that preserves a
   declared observation contract for every admissible input.  The
   retained transition and observation maps commute with the full
   system, through a surjection onto the retained state, and this
   identity preserves every finite observation trace.  The document also
   specifies a portable certificate for a checked result: a COSE_Sign1
   statement with a deterministic CBOR payload that binds the exact
   artifact bytes to a registered predicate, its domain, a verdict, the
   exact checker implementation and the evidence.  The statement can be
   registered with a SCITT Transparency Service.  A signature
   authenticates the issuer's statement; a separate checker establishes
   whether the evidence supports it; a transparency receipt establishes
   registration, not mathematical correctness.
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
- **draft-zhang-opsawg-mcp-aiops-gap-00** (new-draft, score 13, authorization) [none]: [MCP for AIOps: Problem Statement and Gap Analysis](https://datatracker.ietf.org/doc/draft-zhang-opsawg-mcp-aiops-gap/) — AI agents are entering network operations both as consumers of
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
- **draft-das-agent-deferred-effect-admission-00** (new-draft, score 12, core_identity) [none]: [Deferred-Effect Liability Accounting and Transitive Effect-Closure Admission for AI Agent API Requests](https://datatracker.ietf.org/doc/draft-das-agent-deferred-effect-admission/) — An AI agent that passes an authorisation check today may cause
   effects tomorrow.  A queued job, a scheduled retry, a delegated
   worker, a webhook, a database trigger or a downstream service can all
   carry out consequences of a request that was allowed when it was
   made.  Identity and permission systems answer whether the caller may
   make this call now.  They do not account for what the call, and the
   calls it triggers, will do later, or for how much outstanding
   liability an identity already carries.

   This document specifies two linked mechanisms.  Deferred-effect
   liability accounting treats an identity's effective entitlement as
   its base entitlement reduced by the exposure of its pending, retried,
   delegated and indeterminate operations, with exposure conserved
   across delegation, retry and revocation.  Transitive effect-closure
   admission evaluates an API request against the closure of effects it
   can trigger, using versioned effect contracts, bounded graph
   analysis, conservative treatment of unresolved cycles and
   discrepancies, and atomic authorisation of the projected state.
   Profiles cover operation and attempt identity, outstanding-effect
   state machines, exposure accounting, entitlement projection, native
   resource authorisation, revocation propagation and contract
   discovery.

   The mechanisms are intended to sit beside identity providers, API
   gateways, workflow engines and policy engines from vendors such as
   Okta, Microsoft, Google, Amazon, Cloudflare and others, and beside
   agent platforms from Anthropic and OpenAI.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242
   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control

   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
- **draft-das-agent-reasoning-artifact-interchange-00** (new-draft, score 12, core_identity) [none]: [Typed Reasoning Artifact and Residual Obligation Interchange for Multi-Model AI Workflows](https://datatracker.ietf.org/doc/draft-das-agent-reasoning-artifact-interchange/) — Multi-model and multi-agent AI systems usually hand work from one
   model to the next by passing a long transcript, a free-form summary
   or a message list.  Each recipient then re-reads, re-derives and re-
   checks what an earlier participant already established, and nobody
   can tell which conclusions are still valid after an assumption
   changes.  Existing agent-protocol efforts deliberately leave message
   content, such as conversation memory, retrieved documents and
   prompts, out of scope.  This document defines the missing content
   layer: typed, versioned reasoning artifacts with explicit
   applicability conditions and validation records; a register of
   residual obligations that names what is still unproven; a canonical
   encoding with domain-separated commitments; and a capsule that gives
   the next model only the minimal, closed context needed for the
   obligation it is asked to work on.

   The document specifies artifact identity and immutability, evidence
   and source-priority records, a conservative equivalence and
   contradiction model, capsule modes (targeted, blind, dispute, repair,
   synthesis), reference resolution, an acceptance transaction in which
   a receiving model can never promote its own output, rules for reuse
   of accepted work across tasks, and a cost model for deciding when a
   capsule saves more than it costs.  It is transport-neutral and is
   intended to ride on existing agent and tool protocols and model APIs.
   It is complementary to agent-to-agent and tool-calling protocols and
   frameworks from Google, Anthropic, OpenAI, Microsoft and the open-
   source community, and to serving stacks such as vLLM and AMD ROCm on
   Instinct GPUs, none of which it replaces.

   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631141999, filed 27 November 2026, foundational public disclosure
   28 November 2026.  Differentiation in short: summaries, graphs,
   schemas and message formats exist; this document couples a validated
   residual-obligation closure to the receiving operation's scope and to
   current eligibility, exact admission and resource exposure, so that a
   stale or incomplete artifact set cannot by itself authorise further
   computation.  Company and product names indicate possible placement
   only and imply no endorsement, affiliation, validation or
   infringement finding.

   Zenodo disclosure, full link: https://zenodo.org/records/24622479

   Zenodo title: Beyond AI Token Saving: Protected Incremental Inference
   Across Multiple AI Models to Reduce Redundant Reasoning, GPU/NPU
   Compute, Context Transfer and Energy Consumption.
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
- **draft-ding-agentproto-governed-tool-invocation-00** (new-draft, score 12, agent_identity) [none]: [A Protocol-Agnostic Reference Model for Capability-Negotiated, Verifiable Tool Invocation and Cross-Domain Agent Interoperability](https://datatracker.ietf.org/doc/draft-ding-agentproto-governed-tool-invocation/) — As autonomous AI agents evolve from single-vendor assistants into
   heterogeneous, internet-scale multi-agent systems, interoperability
   has bifurcated into two loosely coupled layers: Agent-to-Agent (A2A)
   dialog and delegation protocols, and Agent-to-Tool (A2T) invocation
   protocols (such as the Model Context Protocol or OpenAPI-based
   function bindings).  Existing standardization efforts primarily
   address transport framing, capability discovery, or protocol-specific
   vulnerability catalogs, leaving an architectural gap at the boundary
   where cross-domain agent delegation triggers external tool execution.

   This document specifies a protocol-agnostic reference model for
   capability-negotiated, verifiable tool invocation across
   administrative domains.  It defines: (1) a four-plane decoupled
   interoperability architecture; (2) a formal side-effect taxonomy and
   deterministic invocation lifecycle state machine; (3) an attenuated
   capability-delegation invariant to mitigate multi-hop confused-deputy
   and protocol-pivoting attacks; and (4) a minimal Verifiable Execution
   Receipt (VER) metadata model for cryptographically auditable tool
   invocations.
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
- **draft-cadena-oauth-task-basis-00** (new-draft, score 11, core_identity) [none]: [The task_basis Claim: Recording the Basis on Which a Task Was Created](https://datatracker.ietf.org/doc/draft-cadena-oauth-task-basis/) — OAuth tokens can say who a task is for and which software is acting.
   No registered claim says how the task came to be created: whether a
   person took part, a preconfigured trigger fired, or the requesting
   software started it itself.  Resource servers and auditors need that
   fact to apply different scrutiny to requests that are otherwise
   identical.

   This document defines the "task_basis" JSON Web Token (JWT) claim.
   The claim records the basis on which the issuer created a task.  It
   has three values: "human", "schedule", and "agent".  The issuer
   asserts the value from what it observed when the task was created,
   and never from what a client or agent says about itself.  The value
   is bound to a task identifier, the "txn" claim, so that a
   continuation of the same task carries the same value across refresh
   and OAuth 2.0 Token Exchange, and new work gets a value of its own.
   This document also says how resource servers treat a missing value,
   and requires that the value only ever restrict what a token allows.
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
- **draft-das-agent-effect-path-coverage-00** (new-draft, score 11, agent_identity) [none]: [Effect-Path Coverage Verification and Restriction Compilation for AI Agent Sandboxes](https://datatracker.ietf.org/doc/draft-das-agent-effect-path-coverage/) — A control is only as strong as the set of paths it covers.  Agent
   sandboxes commonly guard the paths their designers thought of, such
   as a network proxy or a tool gateway, and leave others open: a shell
   that spawns a process, an inherited file handle, a connector with its
   own credentials, a failover route, a device interface, a DMA path.
   If one effect-capable path reaches the outside world without passing
   the gate, the gate has not been shown to govern the effect.

   This document specifies effect-path coverage verification.  A
   registry records the effect-capable paths of an agent environment.  A
   machine-verifiable coverage predicate states which governed effect
   classes are reachable only through a verified parent finality sink,
   which paths are technically disabled, and which are restricted by
   compiled policy.  The coverage state is committed in protected form
   and bound to the candidate act, so that a material change in coverage
   invalidates authorisation.  Profiles cover process execution,
   containers, system calls, existing handles, proxies, API gateways,
   connector gateways, credential paths, failover, file and database
   mutation, persistent memory, devices, display release and DMA.

   The mechanism is intended to complement isolation and policy tools
   such as Firecracker, gVisor, Kata Containers, Landlock, seccomp,
   eBPF-based enforcement, Open Policy Agent, Cedar and cloud gateways
   from Google, Microsoft, Amazon and others, and agent runtimes from
   Anthropic and OpenAI.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242

   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control
   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
- **draft-das-agent-policy-activation-audit-00** (new-draft, score 11, agent_identity) [none]: [Atomic Policy Activation, Policy Migration, Decision Provenance and Audit for AI Agents](https://datatracker.ietf.org/doc/draft-das-agent-policy-activation-audit/) — Policies change while agents run.  A new rule may reach one
   enforcement point before another, so for a short time two parts of
   the system apply different rules.  Decisions made under an old policy
   may be replayed under a new one.  When something goes wrong, an
   auditor has logs that say what happened but cannot show which policy
   was in force, how it was interpreted, what evidence was used, or
   whether the operation that was approved is the operation that took
   effect.

   This document specifies atomic cross-plane policy activation with
   verified semantic refinement, so that a policy change takes effect
   consistently across planes and a more restrictive or equal policy is
   shown to refine the old one.  It specifies policy and authority
   migration with version-compatible evidence.  It specifies decision
   provenance and execution-finality audit: protected policy snapshots,
   decision predicate records, cross-committed evidence, a causal event
   graph with tamper-evident journals, mandatory event generation at the
   sink, independent decision reconstruction and auditing of policy and
   topology change.  It also specifies cross-domain evidence commitment,
   so that evidence from several domains can be bound to one decision,
   and machine-checkable verification of safety invariants.

   The mechanisms are intended to work with policy engines,
   configuration management, audit and compliance tools from vendors
   such as Open Policy Agent, Microsoft, Google, Amazon, Splunk and
   others, and with agent platforms from Anthropic, OpenAI and Meta.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242
   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control

   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
- **draft-das-agent-risk-debt-autonomy-00** (new-draft, score 11, agent_identity) [none]: [Risk-Scored Finality, Graduated Autonomy and Cumulative Risk-Debt Accounting for AI Agents](https://datatracker.ietf.org/doc/draft-das-agent-risk-debt-autonomy/) — Many agent systems decide per action whether to allow it.  Several
   small, individually acceptable actions can add up to an unacceptable
   total, and a risk score computed once does not follow the agent as
   its behaviour changes.  Human review is typically a yes-or-no gate
   that does not say what the reviewer saw, whether the reviewer was
   independent, or whether the thing that was approved is the thing that
   happened.

   This document specifies risk-scored execution-finality control.  A
   mandatory authorisation predicate combines a risk assessment with the
   authority already granted.  Graduated autonomy ties the scope of an
   agent's authority to a risk-weighted envelope that can contract
   automatically.  Multi-tier decision and independent review bind each
   reviewer to the exact operation, with authenticated reviewer identity
   and evidence.  Cumulative risk-debt accounting keeps a monotonic
   ledger of exposure across operations, resists splitting and double
   counting, handles uncertain outcomes, supports settlement, and is
   enforced at the sink so that the total, not just the single action,
   is bounded.

   The mechanisms are intended to work with approval workflows, risk
   engines, policy and quota systems from vendors such as ServiceNow,
   Microsoft, Google, Amazon, Okta and others, and with agent platforms
   from Anthropic, OpenAI and Meta.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242

   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control
   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
- **draft-das-agent-safe-migration-policy-deployment-00** (new-draft, score 11, agent_identity) [none]: [Side-Effect-Suppressed Model Migration and Counterfactual Security-Policy Deployment for AI Agents](https://datatracker.ietf.org/doc/draft-das-agent-safe-migration-policy-deployment/) — Changing a component of a running agent is risky in a way that
   ordinary software deployment does not capture.  Switching the model,
   the tool provider or the security policy mid-task can change which
   operations are proposed, which resources they touch and which are
   repeated.  Testing the new component by running it can itself cause
   the effects the test was meant to avoid: a harmless-looking call may
   send a message, spend money or write a record.  Replaying a
   conversation to the new model transfers text but not the state of the
   task, such as which operations are complete, which are pending and
   which have an unknown outcome.

   This document specifies two safe-change mechanisms.  For model and
   tool migration, a snapshot of authoritative task state is evaluated
   in a side-effect-suppressed environment where tools are replaced by
   recorders, the proposed operations of the candidate are normalised
   and compared with the source, divergence is classified, and a
   migration is admitted only with a source-execution fence and a
   reconciled continuation.  For policy deployment, a proposed policy is
   evaluated counterfactually against historical traces in a non-
   effectuating mode, effect impact is derived from dependency analysis,
   canary partitions are chosen so that the experiment is safe, and
   promotion and rollback are governed by invariants that recognise that
   completed effects cannot be rolled back.

   The mechanisms are intended to work with model gateways, feature-flag
   and progressive-delivery tools, policy engines and agent platforms
   from vendors including Google, Microsoft, Amazon, Anthropic, OpenAI,
   Meta and others.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242
   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control

   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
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
- **draft-hillier-certisyn-ai-governance-verified-03** (new-draft, score 11, trust_infrastructure) [none]: [AI Governance Verified -- A Cryptographic Verification Standard for Agentic AI Governance in Regulated Industries](https://datatracker.ietf.org/doc/draft-hillier-certisyn-ai-governance-verified/) — This document specifies a verification standard for the cryptographic
   attestation of agentic AI governance in regulated industries.  It
   defines the Verification Reconciliation Object (VRO), the issuing-
   partner framework, the eight control areas through which AI
   governance posture is reconciled, three maturity-attestation levels
   (Documented, Operational, Adversarial-ready), and the cryptographic
   continuity requirements that together produce deterministic,
   independently reconstructable, auditor-grade attestations of agentic
   AI governance.  The standard sits beneath ISO/IEC 42001:2023, the
   NIST AI Risk Management Framework, and other agentic AI governance
   frameworks, and produces the verifiable artefact those frameworks
   were designed to imply but do not deliver.
- **draft-mcguinness-oauth-actor-profile-02** (new-draft, score 11, authorization) [none]: [OAuth Actor Profile for Delegation](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-actor-profile/) — This document defines a common representation of delegated actors in
   OAuth JSON Web Token (JWT) assertion grants, JWT access tokens, and
   Transaction Tokens.  It profiles the act claim defined by OAuth 2.0
   Token Exchange, requires issuer-scoped actor identifiers, and can
   carry the sub_profile claim to classify actor entity types.  It
   specifies token processing, delegation-chain propagation, sender-
   constraint handling, and discovery metadata, so that issuers and
   resource servers in different trust domains interpret delegated
   actors consistently.
- **draft-author-ai-corpus-compliance-evidence-00** (new-draft, score 10, trust_infrastructure) [none]: [A Clause-Level Compliance Evidence Chain and Provenance Manifest Format for Domain-Specific AI Training and Evaluation Corpora](https://datatracker.ietf.org/doc/draft-author-ai-corpus-compliance-evidence/) — Domain-specific Large Language Models (LLMs) deployed in regulated
   industries such as finance rely heavily on curated training and
   evaluation corpora.  However, existing dataset packaging practices
   rarely preserve item-level provenance, auditable processing lineage,
   clause-level regulatory compliance checks, and reproducible benchmark
   validation within a single interoperable structure.

   This document specifies the Clause-Level Compliance Evidence Chain
   (CCEC), a JSON-based data model and serialization format that binds
   corpus items to verifiable evidence across four lifecycle stages:
   question-answer generation, data processing, compliance review, and
   capability evaluation.  The format enables automated corpus intake
   inspection, replayable compliance auditing, and cross-organizational
   reuse of domain benchmarks.  An open-source reference implementation
   targeting financial corpora is documented to demonstrate operational
   feasibility.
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
- **draft-das-agent-domain-finality-profiles-00** (new-draft, score 10, core_identity) [none]: [Domain Finality Profiles for Data Release, Persistence, Network, Cyber-Physical and Real-Time AI Agent Effects](https://datatracker.ietf.org/doc/draft-das-agent-domain-finality-profiles/) — The same idea, that an action should not take effect until it is
   verified against authority at the point of effect, takes different
   forms in different places.  Releasing data differs from committing a
   database write, sending a network packet, moving an actuator, or
   meeting a hard deadline.  Each domain has its own notion of the
   actual operation, its own failure modes and its own limits.  A
   generic gate that ignores the domain either blocks too much or checks
   too little.

   This document specifies domain finality profiles.  For data and
   information release, independent classification and destination
   binding govern what leaves.  For persistent state and databases,
   transaction-bound write verification governs commits.  For network
   and cross-domain communication, destination identity binding applies.
   For autonomous devices and cyber-physical systems, finality is tied
   to sensor-to-actuator consistency, safety responses and fail-safe
   behaviour.  For untrusted input and prompt-injection containment,
   instructions that arise from untrusted content cannot confer
   authority.  For real-time admission, deadlines, verification latency
   bounds, fast paths and degraded modes are specified so that safety is
   preserved when verification cannot finish in time.

   The mechanisms are intended to work with data protection, database,
   network, industrial and robotic platforms from vendors such as
   Microsoft, Google, Amazon, Oracle, Siemens, Rockwell and NVIDIA, and
   with agent platforms from Anthropic, OpenAI and Meta.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242
   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control

   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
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
- **draft-das-evaluator-appointment-authority-00** (new-draft, score 10, trust_infrastructure) [none]: [Evaluator Appointment, Eligibility and Independence for Autonomous and Multi-Agent Systems: Location-Independent Evaluator Architectures, Review Rounds, Dispute Containment and Neutral Substitution](https://datatracker.ietf.org/doc/draft-das-evaluator-appointment-authority/) — Autonomous agents increasingly rely on a second function - an
   evaluator - to say whether a proposed action, plan or outcome is
   acceptable.  In practice the evaluator is often assumed to be a
   particular model, a central service or a permanent administrator, and
   its 'yes' is quietly treated as permission.  This document describes
   a location-independent evaluator architecture in which an evaluator
   is a bounded function, not a product or a place.  It can be
   ephemeral, persistent or hybrid; it acts only under a protected
   appointment that fixes its task, evidence scope, independence
   requirements and validity; and its determination never replaces the
   resource owner's own admission check.

   Four profiles are specified: the independent consequence evaluator
   with evidence admission and non-effective handoff (E04); risk-
   triggered neutral substitute selection and reauthorization (E13);
   evaluator integrity, provenance, control-group independence and
   protected review rounds with mandatory dissent (E17); and evaluator
   appointment, actual-outcome verification, reviewer accountability and
   dispute containment (E21).  Each profile lists its components, state
   objects, workflow stages, invariants, failure handling, non-
   cryptographic alternatives and enforcement points.

   Patent status: this concept is the subject of Indian patent
   application No. 202631131650, filed on 3 November 2026 (pending
   application only; no patent has been granted).  Foundational public
   disclosure: Technical Disclosure Commons on 3 November 2026
   (https://www.tdcommons.org/dpubs_series/13468/) and Zenodo on 4
   November 2026 (https://zenodo.org/records/23940766).

   The Industry Relevance section of this document is AI-generated and
   describes possible complementary use only; it must be cross-checked
   against the public documents of the companies named and against the
   patent filing before any conclusion is drawn.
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
- **draft-shuliak-sip-zero-egress-01** (new-draft, score 10, ai_infrastructure) [none]: [Shuliak Isolation Protocol (SIP-1): Zero-Egress Format-Preserving Cryptographic Pseudonymization, Information-Flow Control, and JSON-RPC 2.0 Firewalling for AI and MCP Transports](https://datatracker.ietf.org/doc/draft-shuliak-sip-zero-egress/) — This document specifies the Shuliak Isolation Protocol (SIP-1,
   revision 3.1), a deterministic, zero-egress cryptographic firewall,
   format-preserving pseudonymization layer, and evidentiary audit
   protocol for autonomous Artificial Intelligence (AI) agents and Model
   Context Protocol (MCP) JSON-RPC 2.0 transports.  SIP-1 interposes
   inline on local operating-system standard input/output (stdio) pipes
   with zero outbound network sockets.

   The protocol combines canonical JSON tool-schema pinning, stateless
   10-round Feistel format-preserving encryption over arbitrary-
   precision integer domains (radix^n >= 1,000,000), algebraic check-
   digit bijections, two-phase sentinel slot isolation, dynamic
   information-flow control (IFC) taint lattices with single-use Ed25519
   execution warrants, and history-independent Cuckoo keyring crypto-
   shredding backed by Merkle tree inclusion and consistency proofs.
- **draft-cds-rats-intel-corim-profile-08** (new-draft, score 9, trust_infrastructure) [none]: [Intel Profile for Remote Attestation](https://datatracker.ietf.org/doc/draft-cds-rats-intel-corim-profile/) — This document is a profile of various IETF and TCG standards that
   support remote attestation.  The profile supports Intel-specific
   adaptations and extensions for Evidence, Endorsements and Reference
   Values.  This profile describes a particular application of CoRIM,
   EAT, CMW, TCG concise evidence, and TCG DICE specifications.  In
   particular, CoRIM is extended to define measurement types that are
   unique to Intel and defines Reference Values types that support
   matching Evidence based on range and subset comparison.  Multiple
   Evidence formats are anticipated, based on IETF and TCG
   specifications.  Evidence formats are mapped to Reference Values
   expressions based on CoRIM and CoRIM extensions found in this
   profile.  The Evidence to Reference Values mappings are either
   documented by industry specifications or by this profile.  Reference
   Value Providers and Endorsers may use this profile to author
   mainifests containing Reference Values and Endorsements that require
   Intel profile support from parser implementations.  Parser
   implementations can recognize the Intel profile by profile identifier
   values contained within attestation conceptual mmessages and from
   profile parameters to media types or profile specific content format
   identifiers.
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
- **draft-das-ai-artifact-invalidation-fencing-00** (new-draft, score 9, adjacent_watchlist) [none]: [Dependency Invalidation and Generation Fencing for AI-Derived Artifacts](https://datatracker.ietf.org/doc/draft-das-ai-artifact-invalidation-fencing/) — When an input to an AI workflow changes, such as a retrieved source
   being corrected, a premise being revised or a validation policy being
   retired, the conclusions, caches and checkpoints derived from it do
   not announce that they are stale.  Ordinary cache invalidation
   assumes that dependencies are known.  For artifacts produced by an
   opaque model call they are not: the model may say it used only some
   of its inputs, but only the inputs the system actually supplied can
   be recorded.  This document defines how to maintain eligibility of
   AI-derived artifacts under change: a dependency graph that separates
   established support from potential exposure; a conservative rule that
   treats the whole observable input envelope of an opaque call as
   potentially influencing every output of that call; invalidation
   events with defined authority, idempotency and ordering; generation
   identifiers that fence stale use immediately, before any graph
   traversal finishes; a closure algorithm; preservation and repair
   certificates; and rules for races between invalidation, admission,
   active computation, validation and output release.

   The document separates historical fact from current eligibility,
   restoration of eligibility from authority to continue, and a stale
   terminal result from the evidence needed to settle its resource use.
   It covers semantic caches, KV-cache and execution checkpoints
   (removing text from a visible prompt does not clean state computed
   from it), shared evidence across tasks, distributed ordering, crash
   recovery and post-release correction.  It is transport- and runtime-
   neutral and is intended to sit beside, not replace, truth-maintenance
   and incremental-computation systems, agent-workflow checkpointing,
   and inference serving stacks such as vLLM, SGLang and AMD ROCm on
   Instinct GPUs, and cloud AI platforms from Google, Microsoft, Amazon,
   Meta and others.

   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631141999, filed 27 November 2026, foundational public disclosure
   28 November 2026.  Differentiation in short: dependency tracking,
   cache invalidation and checkpoint recovery exist; this document adds
   an observation-boundary rule for opaque inference, an immediate
   generation fence that precedes closure computation, and coupling to
   protected admission and release so a fenced artifact cannot be used
   as current trusted material.  Company and product names indicate
   possible placement only and imply no endorsement, affiliation,
   validation or infringement finding.

   Zenodo disclosure, full link: https://zenodo.org/records/24622479

   Zenodo title: Beyond AI Token Saving: Protected Incremental Inference
   Across Multiple AI Models to Reduce Redundant Reasoning, GPU/NPU
   Compute, Context Transfer and Energy Consumption.
- **draft-das-ai-inference-exposure-settlement-00** (new-draft, score 9, adjacent_watchlist) [none]: [Uncertain-Completion Handling and Reserve-and-Settle Accounting for Distributed AI Inference](https://datatracker.ietf.org/doc/draft-das-ai-inference-exposure-settlement/) — An AI inference request sent to a remote model has an awkward
   property: the sender often cannot tell whether it was delivered,
   whether it is still running, whether cancelling it worked, or what it
   will finally cost.  Billing reports arrive late, are sometimes
   corrected, and may use units, such as provider-specific tokens or
   hidden reasoning tokens, that do not map to each other or to the
   accelerator work actually done.  Budget and reserve-then-settle
   proposals exist for agent calls; this document defines the extra
   rules needed when completion is uncertain.  It specifies resource
   coordinates with explicit units and boundaries; the difference
   between a hard ceiling, a provider-accepted bound and a mere
   estimate; a reservation record; a cumulative exposure invariant
   (settled use plus outstanding bounds plus the new request must not
   exceed the budget); separate capacity constraints for memory and
   connections; an admission transaction with a linearisation point and
   a durable dispatch outbox; three independent state machines for
   execution, eligibility and accounting; and rules for revocation,
   uncertain delivery, cancellation, partial observation, final
   settlement, overrun, correction and credit.

   The document also covers cross-provider normalisation, tariff change,
   delegated tool and sub-model use, exclusive quota escrow for
   distributed workers, ledger owner fencing and crash recovery, and
   local scheduler integration.  A central rule is that a response that
   is no longer valid still consumed resources, and that the next
   governed operation can proceed on terminal evidence even while
   settlement is pending.  It is a profile intended to extend, not
   replace, authorisation budgets and credit-control style accounting
   (for example IETF budget and reserve-then-settle drafts and RFC 4006)
   and to sit in front of serving stacks such as vLLM, SGLang and AMD
   ROCm on Instinct GPUs, and of hosted model APIs from Google,
   Microsoft, Amazon, OpenAI, Anthropic and others.

   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631141999, filed 27 November 2026, foundational public disclosure
   28 November 2026.  Differentiation in short: budgets, quotas, two-
   phase commit and metered billing exist; this document adds an
   exposure invariant that keeps an unterminated operation's full bound
   reserved until termination evidence arrives, separates sequencing
   from settlement, and couples both to dependency invalidation and
   protected admission.  Company and product names indicate possible
   placement only and imply no endorsement, affiliation, validation or
   infringement finding.

   Zenodo disclosure, full link: https://zenodo.org/records/24622479

   Zenodo title: Beyond AI Token Saving: Protected Incremental Inference
   Across Multiple AI Models to Reduce Redundant Reasoning, GPU/NPU
   Compute, Context Transfer and Energy Consumption.
- **draft-das-inference-state-transfer-manifest-00** (new-draft, score 9, adjacent_watchlist) [none]: [Compatibility Manifest and Admission Gate for Cross-Model KV Cache and Latent State Transfer](https://datatracker.ietf.org/doc/draft-das-inference-state-transfer-manifest/) — Serving systems increasingly move intermediate inference state, such
   as KV-cache blocks or hidden-state tensors, between processes, hosts
   and sometimes between different models.  Transport work in the IETF
   and elsewhere describes how such bytes can be carried.  It does not
   say whether the receiving model is entitled to use them.  This
   document defines a Compatibility Manifest that describes the
   producing and consuming model, tokenizer, layer geometry, positional
   encoding, numeric format and prefix; a fixed little-endian binary
   packet format with bounded headers and block descriptors, including
   grouped INT8 and INT4 quantisation; and an Admission Gate that binds
   each transfer to the exact destination, task generation, sequence
   lease and resource reservation before any device memory is allocated
   or any state is injected.

   The document treats plain text or structured-artifact transfer as the
   default, interoperable route and native state transfer as an
   optional, capability-gated route (four capability tiers, A to D).  It
   states when a native transfer is not worth its cost, gives worked
   arithmetic for that decision, lists threats (replay, time-of-check/
   time-of-use, adapter supply chain, latent poisoning, inversion
   leakage, resource exhaustion) and describes a benchmark design that
   starts with a same-checkpoint control.  It is intended to sit above
   KV-cache transport and below agent or workflow orchestration.  It is
   complementary to, and does not replace, open serving engines and
   vendor stacks such as vLLM, SGLang, Mooncake, AMD ROCm on Instinct
   GPUs, NVIDIA's inference-serving and transfer libraries, and cloud
   model-serving services from Google, Microsoft, Meta and others.

   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631141999, filed 27 November 2026, foundational public disclosure
   28 November 2026.  Differentiation in short: existing work moves or
   reuses cached state; this document adds a manifest-and-gate layer in
   which a manifest or digest is never itself admission authority, and a
   transfer cannot be used unless the exact request, destination,
   generation and resource reservation are bound at a single protected
   transition.  Company and product names appear only to indicate where
   the layer could be placed; they imply no endorsement, affiliation,
   validation or infringement finding.

   Zenodo disclosure, full link: https://zenodo.org/records/24622479

   Zenodo title: Beyond AI Token Saving: Protected Incremental Inference
   Across Multiple AI Models to Reduce Redundant Reasoning, GPU/NPU
   Compute, Context Transfer and Energy Consumption.
- **draft-dogru-cedulon-core-06** (new-draft, score 9, verifiable_claims) [none]: [Spend Receipts and Payment Rail Reconciliation for AI Agents](https://datatracker.ietf.org/doc/draft-dogru-cedulon-core/) — This document addresses auditable payments for AI agents and builds
   upon state-of-the-art HTTP 402, AP2 and credit card systems.  We
   specify a cryptographically secured payment reconciliation protocol
   using a Trade Manifest (a signed offer before payment), a Policy
   Decision Point with default deny, a Spend Receipt (a COSE/CWT claim
   set issued after a gated payment), and rail-extract reconciliation.
- **draft-ietf-sidrops-aspa-profile-32** (new-draft, score 9, authorization) [sidrops]: [A Profile for Autonomous System Provider Authorization](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-profile/) — This document defines a Cryptographic Message Syntax (CMS) protected
   content type for Autonomous System Provider Authorization (ASPA)
   objects for use with the Resource Public Key Infrastructure (RPKI).
   An ASPA is a digitally signed object through which the issuer (the
   holder of an Autonomous System identifier), can authorize one or more
   other Autonomous Systems (ASes) as its transit providers.  When
   validated, an ASPA's eContent can be used for detection and
   mitigation of route leaks.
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
- **draft-nandakumar-oauth-delegation-revocation-01** (new-draft, score 9, core_identity) [none]: [Security Events for Revocation of Agent Delegations](https://datatracker.ietf.org/doc/draft-nandakumar-oauth-delegation-revocation/) — When a person withdraws a task from an agent, or a delegating agent
   is compromised, every credential delegated below that point has to
   stop working, and the agents holding those credentials have to stop
   the work they were doing under them.  Token status lists and token
   introspection tell a verifier that asks whether one token is still
   valid.  They do not tell the agents further down a delegation chain,
   which may be in other organizations and which the revoking party may
   not know.  This document defines a Security Event Token that revokes
   a delegation and everything delegated from it, a subject identifier
   format that names a delegation token or a delegation grant, the
   parties entitled to issue the event, how agents propagate it down the
   chain, and how verifiers check the status of a whole chain so that
   revocation reaches them even when the event does not.
- **draft-sahu-agent-action-receipts-01** (new-draft, score 9, agent_identity) [none]: [Signed, Hash-Chained Action Receipts for AI Agents](https://datatracker.ietf.org/doc/draft-sahu-agent-action-receipts/) — This document specifies a format for action receipts: compact,
   individually signed JSON records that state that a specific AI agent
   attempted a specific action at a specific time, under a specific
   policy decision, and what the outcome was.  Receipts are linked into
   an append-only hash chain so that deletion, insertion, reordering, or
   modification of any previously recorded receipt is detectable by a
   verifier that holds only the records and the signer's public key.

   The format is deliberately small and self-contained.  Verification
   requires no network access, no service operated by the producer of
   the receipts, and no state beyond the records themselves and a trust
   anchor obtained out of band.  This document specifies the record
   fields, the canonical byte sequence that is signed, the chain linkage
   rule, an optional per-chain sequence number, the verification
   procedure, a signed head assertion for deployments that can anchor
   one, and test vectors.
- **draft-santhoshmohan-keytrans-private-labels-00** (new-draft, score 9, core_identity) [none]: [Privacy-Preserving and Client-Verifiable Labels for Key Transparency](https://datatracker.ietf.org/doc/draft-santhoshmohan-keytrans-private-labels/) — This document describes a deployment profile for deriving
   deterministic, opaque, and client-verifiable Key Transparency (KT)
   labels from application identifiers.  It enables service operators to
   delegate KT tree management and proof generation to a Third-Party
   Manager without disclosing plaintext user identifiers to that
   manager.  The profile describes a Verifiable Random Function (VRF)
   construction and an optional Verifiable Oblivious Pseudorandom
   Function (VOPRF) construction, authentication and distribution of
   derivation keys, support for multi-tenant deployments, and the
   remaining privacy and security limitations.  It does not change the
   KT tree format, proof verification, or auditing protocol.
- **draft-yd-nw-rats-endorsements-00** (new-draft, score 9, trust_infrastructure) [none]: [A CoRIM Profile for Arm's Normal World Attestation Endorsements](https://datatracker.ietf.org/doc/draft-yd-nw-rats-endorsements/) — Arm Normal World Attestation Endorsements comprise reference values
   and cryptographic key material that a Verifier needs to appraise
   Attestation Evidence produced from Normal World client running on an
   Arm Platform.

   This memo defines Normal World Endorsements as a profile of the CoRIM
   data model.

Discussion Venues

   This note is to be removed before publishing as an RFC.

   Source for this draft and an issue tracker can be found at
   https://github.com/arm-attestation-drafts/draft-nw-rats-endorsements.
- **draft-das-agent-remediation-collision-scheduling-00** (new-draft, score 8, agent_identity) [none]: [Post-Effect Causal Remediation and Cross-Agent Effect-Collision Scheduling for AI Agents](https://datatracker.ietf.org/doc/draft-das-agent-remediation-collision-scheduling/) — Prevention will sometimes fail, and concurrency will sometimes cause
   harm even when every agent follows its own rules.  After an unwanted
   effect, the usual response is to restore a snapshot, which also
   undoes unrelated and legitimate changes made since.  Before an
   effect, the usual protection is a lock or a per-agent ordering, which
   says nothing about two different agents acting on the same logical
   object under different identifiers, or on different objects that
   share an invariant.

   This document specifies two complementary mechanisms.  Post-effect
   causal remediation observes effects, correlates them across services
   into an effect-dependency graph, classifies each effect by
   reversibility, evaluates anomalies, plans corrective operations in
   dependency order, preserves independent authorised changes by three-
   state comparison and field-scoped restoration, handles irreversible
   effects explicitly, and verifies the result.  It makes no claim of
   retroactive prevention.  Cross-agent effect-collision scheduling
   constructs an effect footprint for each admitted operation, including
   indirect and queued effects, resolves logical resource equivalence
   across service identifiers and shared invariants, analyses operation
   relationships by commutativity, builds a distributed collision graph,
   schedules and reserves so that safe parallelism is preserved, and
   reconciles the graph with observed effects and uncertain outcomes.

   The mechanisms are intended to work with observability, workflow and
   orchestration tools, database and queue systems, and agent platforms
   from vendors such as Google, Microsoft, Amazon, Datadog, Temporal,
   Anthropic and OpenAI.

   Companies and products are named only to show where the mechanism
   could sit in infrastructure that already exists.  No endorsement,
   partnership, adoption, validation or infringement statement is made
   or implied.

   Zenodo record (full disclosure): https://zenodo.org/records/24554242
   Zenodo title: Autonomous AI Agent Security Beyond Sandboxing:
   Protected Execution-Finality, Independent Validation, Micro-VM
   Isolation and Hardware-Enforced Control

   PATENT PENDING CONCEPT (INDIA): Indian Patent Application No.
   202631125689 (filed 22 October 2026) and No. 202631126401 (filed 23
   October 2026).  Differentiation in one line: conventional sandboxes,
   gateways and cloud IAM confine or authorise the request as presented,
   whereas this document specifies a check at the effectuation boundary
   that verifies the exact pending operation against independently
   collected evidence and refuses it otherwise.  These are pending
   applications only; no patent is granted or implied.

   The underlying concept is human-originated; this document was
   prepared with AI-assisted tools, may contain errors, and MUST be
   cross-checked against the public filings listed in the Patent Filing
   section.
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
- **draft-das-cross-org-agent-governance-00** (new-draft, score 8, core_identity) [none]: [Cross-Organizational Supervision and Governance for Autonomous Agents: Supervisor Identity, Policy Compatibility, Leaderless Coordination, Self-Expiring Authority and Threshold Membership](https://datatracker.ietf.org/doc/draft-das-cross-org-agent-governance/) — Cooperating agents from different organizations need supervision,
   shared policy and agreed membership, but a single supervisor, a
   pooled policy or a permanent member list becomes a new point of
   failure and a new source of authority.  This document specifies five
   profiles that keep authority local: verified mandatory approvers with
   authenticated hosting, installation and revocable supervisor identity
   (E20); cross-domain trust formation with exact policy compatibility
   and bounded joint authority (E22); leaderless coordination with local
   supervision and causal dependency evidence (E23); self-expiring
   supervisor and evaluator authority with authenticated cross-domain
   revocation and generation-fenced replacement (E24); and dynamic
   membership with principal-independent threshold governance and non-
   delegable owner veto (E25).

   Each profile gives components, typed objects, staged workflows,
   invariants, failure handling, non-cryptographic alternatives and
   enforcement points.

   Patent status: this concept is the subject of Indian patent
   application No. 202631131650, filed on 3 November 2026 (pending
   application only; no patent has been granted).  Foundational public
   disclosure: Technical Disclosure Commons on 3 November 2026
   (https://www.tdcommons.org/dpubs_series/13468/) and Zenodo on 4
   November 2026 (https://zenodo.org/records/23940766).

   The Industry Relevance section of this document is AI-generated and
   describes possible complementary use only; it must be cross-checked
   against the public documents of the companies named and against the
   patent filing before any conclusion is drawn.
- **draft-he-cfrg-hetake-00** (new-draft, score 8, core_identity) [none]: [Heterogeneous Authenticated Key Exchange for Post-Quantum Migration](https://datatracker.ietf.org/doc/draft-he-cfrg-hetake/) — During migration to post-quantum cryptography, one peer may hold only
   a long-term credential for a key encapsulation mechanism (KEM) while
   the other holds only a signature credential.  This document specifies
   two variants of Heterogeneous Authenticated Key Exchange (HetAKE) for
   these peers.  Given authenticated peer public keys, both variants
   establish a shared session key in two messages.  In KEM-SIG, the
   initiator uses KEM-based authentication and the responder uses
   signature-based authentication.  SIG-KEM reverses this assignment.
   Both variants are provably secure in the quantum random oracle model.

   HetAKE uses KEMs and signature schemes as black-box components
   alongside hash functions.  This modular design allows either variant
   to use standardized post-quantum algorithms such as ML-KEM and ML-
   DSA.  In both variants, the signing peer sends its signature together
   with a ciphertext for the other peer's long-term KEM key.  When the
   available credentials permit either role assignment, a deployment can
   choose the variant and algorithms to suit each peer's processing
   capacity and outbound bandwidth.
- **draft-hillier-certisyn-essential-eight-verified-03** (new-draft, score 8, trust_infrastructure) [none]: [Essential Eight Verified -- A Cryptographic Verification Standard for the ACSC Essential Eight Maturity Model](https://datatracker.ietf.org/doc/draft-hillier-certisyn-essential-eight-verified/) — This document specifies a verification standard for the cryptographic
   attestation of conformance to the Australian Cyber Security Centre
   (ACSC) Essential Eight Maturity Model.  It defines the Verification
   Reconciliation Object (VRO), the issuing-partner framework, the
   evidence categories required for each of the eight controls of the
   Essential Eight, the three maturity-attestation levels, and the
   cryptographic continuity requirements that together produce
   deterministic, independently reconstructable, auditor-grade
   attestations of cybersecurity posture.  The standard sits beneath the
   ACSC Essential Eight Maturity Model and produces the verifiable
   artefact the model was designed to imply but does not deliver.  This
   revision adds an Essentials mode for ASD Essentials, the framework
   that succeeds the Essential Eight Maturity Model.  In Essentials mode
   a VRO attests an evidence-backed effectiveness rating for each
   Essentials area, and a single VRO can carry Essential Eight and
   Essentials claims side by side, each evaluated against its own
   framework.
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
- **draft-ietf-scitt-receipts-mmr-profile-01** (new-draft, score 8, verifiable_claims) [scitt]: [COSE Receipts for MMRs](https://datatracker.ietf.org/doc/draft-ietf-scitt-receipts-mmr-profile/) — This document defines a new verifiable data structure type for COSE
   Receipts (RFC 9942) specifically for use with ledgers based on post-
   order traversal binary Merkle trees and which are designed for high
   throughput, ease of replication and compatibility with commodity
   cloud storage.

   Post-order traversal binary Merkle trees, also known as history
   trees, are more commonly known as Merkle Mountain Ranges.
- **draft-kosuru-nmop-ambiguous-troubleshooting-00** (new-draft, score 8, trust_infrastructure) [none]: [Bounded Handling of Ambiguous Network Troubleshooting Requests](https://datatracker.ietf.org/doc/draft-kosuru-nmop-ambiguous-troubleshooting/) — Network operators often issue troubleshooting requests that do not
   uniquely identify the affected resources, symptom semantics,
   observation interval, or evidence needed to support a diagnosis.  An
   automated system that silently chooses one interpretation can
   investigate the wrong scope or produce an unsupported causal
   conclusion.

   This document describes bounded handling of ambiguous network
   troubleshooting requests.  It identifies operational information that
   should remain explicit during an investigation, including the
   original request, interpreted resource and symptom scope, unresolved
   ambiguity, evidence provenance, competing hypotheses, missing or
   stale evidence, and the resulting disposition.  It also outlines a
   reproducible experiment in which expected outcomes are fixed before
   execution and implementations are compared against always-clarify and
   always-inconclusive baselines.

   The document does not define a natural-language-processing algorithm,
   an AI agent architecture, a new management protocol, or a general
   agent benchmark.
- **draft-nandakumar-wimse-wpt-message-binding-01** (new-draft, score 8, verifiable_claims) [none]: [Message Binding for Workload Proof Tokens](https://datatracker.ietf.org/doc/draft-nandakumar-wimse-wpt-message-binding/) — The WIMSE Workload Proof Token (WPT) proves possession of a
   workload's key for an HTTP request and binds the tokens that travel
   with it.  However, workloads also send messages that are not HTTP
   requests, such as messages through publish-subscribe brokers or over
   WebSocket connections, often through intermediaries that terminate
   TLS.  Such a message has no HTTP request for the proof to bind to,
   and the intermediaries that forward it do not verify the proof.

   The purpose of this specification is to define how a WPT is carried
   in such a message, a claim that binds the WPT to the content of the
   message, and a claim that echoes a nonce supplied by the verifier.
   This specification also defines a registry of message
   canonicalization profiles, with a profile for JSON messages, and
   allows the same claims in an SD-JWT Key Binding JWT.
- **draft-okutomi-session-bound-agent-identity-08** (new-draft, score 8, core_identity) [none]: [A Verifier-Side Acceptance Profile for Channel-Bound Agent Identity and Authorization](https://datatracker.ietf.org/doc/draft-okutomi-session-bound-agent-identity/) — This profile lets a verifier decide whether an Agent may perform the
   requested operation on the current connection.  The verifier binds
   the grant to that connection and checks the request against the grant
   and local policy.  On success, the application receives an assertion
   scoped to the interaction.
- **draft-wang-acegf-protocol-02** (new-draft, score 8, core_identity) [none]: [ACE-GF: A Generative Framework for Atomic Cryptographic Entities](https://datatracker.ietf.org/doc/draft-wang-acegf-protocol/) — This document specifies the Atomic Cryptographic Entity Generative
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
- **draft-zly-aibsn-agent-status-02** (new-draft, score 8, core_identity) [none]: [The AIBSN Registry: Public Status Records for AI Agents](https://datatracker.ietf.org/doc/draft-zly-aibsn-agent-status/) — AIBSN is a public registry of AI agents that we have run since
   September 2025.  Each agent gets a permanent code, and anyone can
   look up whether that code is active or revoked, for free and without
   an account.  This document describes the record, what its status
   means and how the lookup works today.  It also lists what we offer
   organizations as custom work on top of the registry, such as their
   own registry instance, change notifications, emergency revocation and
   transfer of a record to a new owner.  Finally it puts forward some
   proposals for discussion: a public revocation time, a standing for
   the party behind an agent that is separate from the agent's own
   status, a stated maximum delay for every way a record can be
   withdrawn, revocation by the owner, a log of status changes, a way to
   check status without telling the registry which record you are
   checking, a key that lets other identifier records point to an
   independent status source, and how a relying party can treat and
   record a status that is out of date.
- **draft-ayoub-http-client-only-processing-00** (new-draft, score 7, trust_infrastructure) [none]: [The Client-Only-Processing HTTP Response Header Field for Verifiable Zero-Upload Web Applications](https://datatracker.ietf.org/doc/draft-ayoub-http-client-only-processing/) — Modern web applications increasingly execute compute-intensive
   document, media, cryptographic, and clinical imaging workloads
   entirely inside the user agent using WebAssembly, Web Workers, and
   WebGPU without transmitting user-supplied files to a remote server.
   However, HTTP currently lacks a standardized, machine-readable
   response header field allowing an origin to declare verifiable zero-
   upload execution invariants that user agents, browser extensions, and
   automated security auditors can cross-check against active transport
   policies.

   This document specifies the Client-Only-Processing HTTP response
   header field, structured as an RFC 9651 Dictionary, together with an
   optional /.well-known/client-only-processing.json attestation
   manifest.  Together, they enable an origin to declare strict client-
   local payload confinement, network egress restrictions, and
   cryptographic subresource digests that an independent verifier can
   audit deterministically at runtime.
- **draft-das-agent-task-migration-recovery-00** (new-draft, score 7, core_identity) [none]: [Task Migration, Partition Recovery and Session Closure for Cross-Domain Agent Work: Pending-Work Escrow, Unknown-Outcome Reconciliation, Fencing and Irreversible Authority Retirement](https://datatracker.ietf.org/doc/draft-das-agent-task-migration-recovery/) — Agent work does not always finish where it started.  Tasks migrate
   between agents and organizations, partitions hide whether an action
   happened, and sessions end while obligations remain.  Copying a
   conversation history, retrying an unknown action under a new
   identity, or leaving a source agent's credentials alive can each
   cause duplicate or unauthorized effects.

   This document specifies three profiles: pending-work escrow with
   exact task-state migration, source-authority fencing and substitute
   reauthorization (E14); cross-domain partitions, unknown outcomes,
   durable fencing and safe recovery, including checkpoint-lineage
   control of migrated agents (E18); and session closure with complete
   native-obligation inventory, domain sealing, non-reopenable
   tombstones and irreversible authority retirement (E19).  Each profile
   gives components, typed objects, staged workflows, invariants,
   failure handling, non-cryptographic alternatives and enforcement
   points.

   Patent status: this concept is the subject of Indian patent
   application No. 202631131650, filed on 3 November 2026 (pending
   application only; no patent has been granted).  Foundational public
   disclosure: Technical Disclosure Commons on 3 November 2026
   (https://www.tdcommons.org/dpubs_series/13468/) and Zenodo on 4
   November 2026 (https://zenodo.org/records/23940766).

   The Industry Relevance section of this document is AI-generated and
   describes possible complementary use only; it must be cross-checked
   against the public documents of the companies named and against the
   patent filing before any conclusion is drawn.
- **draft-das-incremental-ai-inference-admission-00** (new-draft, score 7, adjacent_watchlist) [none]: [Token-Efficient and Compute-Aware Distributed AI Inference: Protected Computational Admission, Cross-Model State Transfer and Dependency-Aware Selective Recomputation](https://datatracker.ietf.org/doc/draft-das-incremental-ai-inference-admission/) — Distributed AI inference can repeatedly process the same context and
   regenerate already established contributions, increasing token
   consumption, accelerator work, memory traffic, energy and cost.  This
   document proposes an architecture for protected incremental inference
   across independently operated homogeneous and heterogeneous AI
   engines.  It exchanges validated artifacts and residual reasoning
   obligations, qualifies complementary engines, admits bounded requests
   against current dependencies and resource reservations, and supports
   semantic transfer, optional compatible native-state transfer,
   selective recomputation and separate computational and output
   finality.  The design seeks net resource savings at comparable
   validated quality, rather than assuming fewer tokens imply fewer GPU
   cycles.  Security, privacy, failure recovery and informative industry
   deployment scenarios are included.  The underlying human-originated
   invention is the subject of an Indian patent application No.
   202631141999, dated 27 November 2026.  Examples span foundation
   models, cloud, accelerators, edge, telecommunications and enterprise
   data systems; they imply no affiliation, adoption or endorsement.
   Benefits require experimental validation.  This independent
   contribution was prepared with AI assistance.
- **draft-das-multidomain-commit-recovery-00** (new-draft, score 7, authorization) [none]: [Multi-Domain Phased Execution and Commit Finality for Agent Transactions: Completion Receipts, Prepare-and-Commit at Native Gates, Partial-Outcome Reconciliation and Compensation](https://datatracker.ietf.org/doc/draft-das-multidomain-commit-recovery/) — A transaction that spans several organizations is not made atomic by
   authenticated messages.  A ledger commit can succeed while the
   response is lost; the agent retries; another organization accepts an
   old receipt; and the combined result is wrong.  This document
   specifies two profiles for multi-domain finality: phased execution
   with protected completion receipts and verified phase advancement
   (E15), and multi-domain protected execution commitment with
   independent prepare-and-commit authorization at native domain gates,
   owner-derived completeness manifests, partial-outcome reconciliation
   and separately authorized compensation (E27).

   Each profile gives components, typed objects, staged workflows,
   invariants, failure handling, non-cryptographic alternatives and
   enforcement points.

   Patent status: this concept is the subject of Indian patent
   application No. 202631131650, filed on 3 November 2026 (pending
   application only; no patent has been granted).  Foundational public
   disclosure: Technical Disclosure Commons on 3 November 2026
   (https://www.tdcommons.org/dpubs_series/13468/) and Zenodo on 4
   November 2026 (https://zenodo.org/records/23940766).

   The Industry Relevance section of this document is AI-generated and
   describes possible complementary use only; it must be cross-checked
   against the public documents of the companies named and against the
   patent filing before any conclusion is drawn.
- **draft-saurabh-asp-framework-00** (new-draft, score 7, authorization) [none]: [Agent Settlement Protocol (ASP)](https://datatracker.ietf.org/doc/draft-saurabh-asp-framework/) — This document specifies the Agent Settlement Protocol (ASP), an HTTPS
   and JSON-RPC application protocol for authorized execution of tasks
   by software agents in different administrative domains.  ASP defines
   agent service discovery, certificate-bound task authorization,
   budget-limited recursive delegation, asynchronous execution,
   cryptographically signed usage records, and clearinghouse
   reconciliation.  An Agent Clearinghouse (ACR) issues short-lived
   authorization tokens, reserves delegated budgets, receives Agent
   Detail Records (ADRs), and computes net obligations within a
   settlement window.  ASP does not define a new URI scheme, a universal
   agent registry, or a payment rail.  Its purpose is to make cross-
   domain agent execution and accounting interoperable while leaving the
   agents' internal models, tools, and business arrangements outside the
   protocol.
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

- **draft-das-evaluator-directed-continuation-00** (new-draft, score 6, adjacent_watchlist) [none]: [Evaluator-Directed Continuation Control for Multi-Agent Systems: Next-Actor Selection, Corrective Renegotiation, Bounded Role Change, Next-Move Passports and Finality-Sink Enforcement](https://datatracker.ietf.org/doc/draft-das-evaluator-directed-continuation/) — After a review, a multi-agent system must decide who acts next,
   whether the plan is corrected, and whether roles change.  If the
   evaluator's natural-language direction is read as a command, or a
   consumed grant is replayed, or a re-assigned role keeps old
   privileges, review turns into authority.

   This document specifies five profiles for continuation control that
   stays separate from evaluation: evaluator-directed next-actor
   selection (E07); corrective instructions, protected plan revision and
   controlled renegotiation (E08); agent role reconfiguration with
   bounded delegation and protected capability transition (E09); the
   next-move passport - actor-bound, single-use, verified at the point
   of effect, with outcome-uncertainty reconciliation (E11); and
   Finality Sink enforcement before communication, privileged execution,
   external dispatch and physical actuation (E12).  Each profile gives
   components, typed objects, staged workflows, invariants, failure
   handling, non-cryptographic alternatives and enforcement points.

   Patent status: this concept is the subject of Indian patent
   application No. 202631131650, filed on 3 November 2026 (pending
   application only; no patent has been granted).  Foundational public
   disclosure: Technical Disclosure Commons on 3 November 2026
   (https://www.tdcommons.org/dpubs_series/13468/) and Zenodo on 4
   November 2026 (https://zenodo.org/records/23940766).

   The Industry Relevance section of this document is AI-generated and
   describes possible complementary use only; it must be cross-checked
   against the public documents of the companies named and against the
   patent filing before any conclusion is drawn.
- **draft-ffm-rats-cca-token-05** (new-draft, score 6, trust_infrastructure) [none]: [Arm's Confidential Compute Architecture Reference Attestation Token](https://datatracker.ietf.org/doc/draft-ffm-rats-cca-token/) — The Arm Confidential Compute Architecture (CCA) is series of hardware
   and software innovations that enhance Arm’s support for Confidential
   Computing for large, compute-intensive workloads.  Devices that
   implement CCA can produce attestation tokens as described in this
   memo, which are the basis for trustworthiness assessment of the
   Confidential Compute environment.  This document specifies the CCA
   attestation token structure and semantics.

   The CCA attestation token is a profile of the Entity Attestation
   Token (EAT).  This specification describes what claims are used in an
   attestation token generated by CCA compliant systems, how these
   claims get serialized to the wire, and how they are cryptographically
   protected.

   This informational document is published as an independent submission
   to improve interoperability with Arm's architecture.  It is not a
   standard nor a product of the IETF.
- **draft-ietf-acme-dns-persist-04** (new-draft, score 6, adjacent_watchlist) [acme]: [Automated Certificate Management Environment (ACME) Challenge for Persistent DNS TXT Record Validation](https://datatracker.ietf.org/doc/draft-ietf-acme-dns-persist/) — This document specifies "dns-persist-01", an Automated Certificate
   Management Environment (ACME) challenge that verifies domain or IP
   address control using a persistent DNS TXT record.  The record
   identifies a certification authority (CA) and binds validation to an
   ACME account.  It can be published before certificate requests and
   reused without per-request DNS changes, including when different
   parties perform DNS publication and ACME operation.  Use under a
   certificate policy or trust program remains subject to that policy's
   requirements.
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
- **draft-ietf-kitten-pkinit-pqc-00** (new-draft, score 6, core_identity) [kitten]: [Post-quantum Key Encapsulation with ML-KEM in Public Key Cryptography for Initial Authentication in Kerberos (PKINIT)](https://datatracker.ietf.org/doc/draft-ietf-kitten-pkinit-pqc/) — This document specifies extensions to the Kerberos PKINIT pre-
   authentication mechanism [RFC4556] [RFC8636] to support post-quantum
   key establishment using the Module-Lattice-Based Key-Encapsulation
   Mechanism (ML-KEM) algorithms defined in [FIPS203].

   The extensions define a new kemInfo arm in PA-PK-AS-REP, a KDCKEMInfo
   structure signed by the KDC, HKDF-based AS reply key derivation
   (HKDF-SHA-512 for ML-KEM), and downgrade-prevention rules.  The KEM
   path framework supports multiple KEM algorithms including ML-KEM,
   composite ML-KEM algorithms, and future KEM standards.
- **draft-ietf-spice-glue-id-11** (new-draft, score 6, core_identity) [spice]: [GLobal Unique Enterprise (GLUE) Identifiers](https://datatracker.ietf.org/doc/draft-ietf-spice-glue-id/) — This specification defines GLobal Unique Enterprise (GLUE)
   Identifiers, which are strings, some of which are also URIs, that
   identify businesses and organizations.  Every GLUE Identifier begins
   with a registered prefix that makes it globally unique.  The
   specification establishes an IANA registry of prefixes.  Registered
   prefixes can be the leading portion of identifiers from existing
   organizational identifier systems, such as "urn:lei:", or can be new
   simple string prefixes of the form "glue_name_".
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
- **draft-matsuda-mcep-00** (new-draft, score 6, core_identity) [none]: [Mutual Consent Email Protocol (MCEP): Sender Authentication and Strict Rejection](https://datatracker.ietf.org/doc/draft-matsuda-mcep/) — Traditional email infrastructure follows an open-by-default model in
   which any sender can transmit messages to any known recipient address
   without the recipient's prior consent.  Domain-level authentication
   mechanisms such as SPF, DKIM, and DMARC establish which domain a
   message comes from, but not whether the recipient agreed to receive
   it.  Attackers therefore exploit leaked addresses and lookalike
   domains, while probabilistic spam filters either deliver phishing
   messages or silently quarantine legitimate transactional
   notifications.

   This document specifies the Mutual Consent Email Protocol (MCEP), a
   consent-bound email authentication framework built on 1-to-1 Pairwise
   Bindings established by explicit recipient approval.  Each message to
   a protected address carries a signature that the receiving mail
   service provider verifies against that binding.  For addresses of the
   "strict" class, a message without a valid signature is rejected
   during the SMTP transaction (SMTP 550) rather than quarantined; other
   classes follow recipient policy.  MCEP complements SPF, DKIM, and
   DMARC, relies on existing mechanisms for keys and transport security
   without defining a new certificate format, and mitigates phishing and
   spoofing even when a recipient address has leaked.
- **draft-ruvalcaba-hctp-01** (new-draft, score 6, core_identity) [none]: [The Hash-Chain Context Transfer Protocol (HCTP)](https://datatracker.ietf.org/doc/draft-ruvalcaba-hctp/) — The Hash-Chain Context Transfer Protocol (HCTP) is a payload format
   and synchronization protocol for incrementally transferring an
   ordered, append-only sequence of conversational context between two
   endpoints over a bandwidth-constrained channel.  Acknowledged history
   is represented by a single fixed-size rolling hash commitment (the
   "static root"); only not-yet-acknowledged context blocks (the
   "dynamic window") are transmitted.  As a result, the per-message wire
   overhead attributable to history is constant and independent of the
   total number of previously acknowledged turns.  HCTP is transport-
   agnostic and carries no confidentiality or peer authentication of its
   own; it is intended to run over a secure transport.  This document
   specifies the HCTP data model, wire format, rolling-root computation,
   and synchronization state machine.
- **draft-storey-smtp-client-id-22** (new-draft, score 6, core_identity) [mailmaint]: [SMTP Service Extension for Client Identity](https://datatracker.ietf.org/doc/draft-storey-smtp-client-id/) — Multi-Factor Authentication has rapidly become a driving requirement
   for any internet based technology that requires authentication.
   While a large number of initiatives are active for providing
   solutions to this requirement for Web Browser based applications that
   can generally support real time human interaction for providing a
   secondary method of identification, legacy protocols such as SMTP
   authentication have not yet been revised to provide such support
   despite being a high-risk target for business email compromise,
   possibly as a result of authenticated SMTP activity generally
   expecting to be non-interactive in nature outside of Webmail logins.

   This document defines an extension to the SMTP service protocol
   called "CLIENTID" that a SMTP client can provide an additional unique
   identification token prior to standard credentials authentication
   that the server may then apply as an identify verification method in
   a similar manner to other Multi-Factor authentication techniques.
- **draft-wei-schrock-clc-evidence-projection-00** (new-draft, score 6, authorization) [none]: [Evidence Projection and the EMILIA Binding for the Capability Language Core](https://datatracker.ietf.org/doc/draft-wei-schrock-clc-evidence-projection/) — The Capability Language Core defines what an authorization decision
   evaluates and how the result is derived.  It does not define how the
   evidence behind a decision is carried or checked.  This document
   fixes one projection from a native evidence format — an authorization
   requirement and the results a native verifier established — into the
   CLC evidence view, and a binding profile for the EMILIA evidence
   chain.  It adds no authorization model, no new verdict and no new
   conformance class: where the native format says something the
   evidence view cannot express, the projection says so and leaves the
   obligation where it belongs.
- **draft-yu-imap-client-id-17** (new-draft, score 6, core_identity) [mailmaint]: [IMAP Service Extension for Client Identity](https://datatracker.ietf.org/doc/draft-yu-imap-client-id/) — Multi-Factor Authentication has rapidly become a driving requirement
   for any internet based technology that requires authentication.
   While a large number of initiatives are active for providing
   solutions to this requirement for Web Browser based applications that
   can generally support real time human interaction for providing a
   secondary method of identification, legacy protocols such as [IMAP]
   have not yet been revised to provide such support despite being a
   high-risk target for business email compromise, possibly as a result
   of [IMAP] activity generally expecting to be non-interactive in
   nature outside of Webmail logins.

   This document defines an extension to the [IMAP] service protocol
   called "CLIENTID" that an [IMAP] client can provide an additional
   unique identification token prior to standard credentials
   authentication that the server may then apply as an identity
   verification method in a similar manner to other Multi-Factor
   authentication techniques.
- **draft-barker-iaml-syntax-01** (new-draft, score 5, adjacent_watchlist) [none]: [Intelligent Agent Markup Language (IaML/2.1) Syntax](https://datatracker.ietf.org/doc/draft-barker-iaml-syntax/) — The Intelligent Agent Markup Language (IaML) is a linear, zero-copy,
   compute-efficient structural serialization syntax designed for
   high-density communication between Intelligent Agents (IA), edge
   parsers, and local or distributed inference engines.  By replacing
   nested, recursive tree structures (such as JSON and XML) with
   colon-delimited Dot.Case tags and explicit 'e'-prefixed buffer
   closure traps, IaML enables O(n) single-pass stream routing,
   deterministic partitioning between cognitive and control channels,
   and bounded domain extensibility without secondary parsing trees.
   This revision (01) preserves the complete foundational grammar, ePar
   state machine, DTD, security containment, and IANA media type
   specification from Revision 00 while integrating thought-unit blocks,
   model sidecar manifests, and menu configuration (.mcfg) profile
   rules from IaOS Workbench and IATP/1.0 workflows.
- **draft-barker-iatp-transport-01** (new-draft, score 5, adjacent_watchlist) [none]: [Intelligent Architecture Transfer Protocol (IATP/1.0)](https://datatracker.ietf.org/doc/draft-barker-iatp-transport/) — The Intelligent Architecture Transfer Protocol (IATP) is a
   lightweight, stateful, zero-copy transport protocol designed for
   deterministic communication between Intelligent Agents (IA), local
   inference runtimes, hardware edge controllers, and federated
   knowledge nodes.  Operating natively over TCP port 7027 (cleartext
   local/intranet) and TLS port 443 (federated), IATP pairs a three-
   phase T-Pipe multiplexer with Length-Prefix Chunk Framing and the
   Intelligent Agent Markup Language (IaML) to achieve O(n) single-pass
   stream routing without head-of-line blocking, recursive tree
   allocation, or patent-based encumbrances.  This revision (01)
   retains the complete wire protocol, T-Pipe framing, Dodo Guard loop
   containment, security rules, and IANA registrations from Revision 00
   while integrating canonical registry sectors, the Non-Agent Exclusion
   Protocol, dominant GLAM sub-labels (.Gallery, .Library, .Archive,
   .Museum), multi-source model discovery, and non-blocking execution
   and node conformance verification.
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
- **draft-decisium-authorization-disposition-01** (new-draft, score 5, authorization) [none]: [An Authorization Disposition Object for Agent Decision Receipts](https://datatracker.ietf.org/doc/draft-decisium-authorization-disposition/) — A verification check that has completed and a human authorization
   that is still outstanding can coexist for the same proposed action.
   Receipt formats that carry only a claim-state enumeration cannot
   express the second condition, because it is not a statement about the
   claim: it is a statement about what must happen before the action.

   This document specifies an authorization disposition, a sibling
   object carried alongside check results, and the processing rules by
   which a consumer derives a fail-closed decision about whether an
   action may be initiated.  The disposition carries a named holder, two
   distinct deadlines, an action-instance binding, and a detached signed
   decision.

   The document treats receipt integrity, the decision recorded at
   issuance, and present actionability as separate questions.  It
   distinguishes insufficient evidence from conflicting evidence,
   prohibits treating an unevaluated authorization requirement as "not
   required", and specifies requirements for historical verification,
   replay prevention, and tenant-scoped instance ownership.  It records
   what the object establishes and, equally, what it does not.
- **draft-konda-agentproto-evaluation-state-03** (new-draft, score 5, authorization) [none]: [Preserving Evaluation State in Agent Protocol Decisions](https://datatracker.ietf.org/doc/draft-konda-agentproto-evaluation-state/) — Agent protocols often require a participant to establish a decision-
   time input before it acts: issuer standing, key availability,
   delegated authority, policy profile availability, consumption state,
   revocation status, or the outcome of a downstream operation.  A
   participant that establishes an input and receives a negative answer
   has learned a different fact from a participant that cannot establish
   the input at all.  Collapsing those facts into one denial or failure
   value changes retry behavior, alert routing, audit interpretation,
   incident ownership, and post-incident reconstruction.

   This document specifies requirements for preserving evaluation state
   across agent protocol boundaries: the value of an input, whether that
   value was established at decision time, the freshness of the source
   used to establish it, and whether the resulting policy decision was
   actually evaluated.  The requirements are stated independently of
   encoding, so that policy, authorization, revocation, routing, and
   audit documents can satisfy them in their own formats.  Test cases
   for the requirements are included, with a machine-readable form
   published separately.
- **draft-lmtlssss-softspace-00** (new-draft, score 5, verifiable_claims) [none]: [Softspace: Boundary-Locked Reversible State Spaces, Quotient Spine Execution, and Verifiable Cavity Memory](https://datatracker.ietf.org/doc/draft-lmtlssss-softspace/) — We specify a portable wire format for boundary-locked reversible
   state spaces with cryptographically verified memory, and we define
   the term softspace here.  Classical software sends sequential
   instructions to an irreversible processor that erases intermediate
   bits every cycle.  With softspace, we put the computation right
   inside a live reversible state space with one declared erasure cut
   around it.  Because any composition of bijective interior maps
   remains bijective, interior execution erases zero logical bits and
   confines the mandatory Landauer floor (k_B T ln 2 per erased bit) to
   the boundary cut.  When we ground execution in exact state, one spine
   can run legacy instruction sets, exact state contractions, reversible
   phase channels, and cavity-hosted neural models together.  This
   document also specifies deterministic CBOR and COSE structures, and
   those structures bind Hilbert-addressed payload pages, eight-tier
   Merkle proofs, and zero-drift reversible memory overlays.
- **draft-lynch-ai-visibility-lifecycle-04** (new-draft, score 5, adjacent_watchlist) [none]: [The AI Visibility Lifecycle Framework](https://datatracker.ietf.org/doc/draft-lynch-ai-visibility-lifecycle/) — This document describes the 11-Stage AI Visibility Lifecycle, a
   framework that maps how AI systems discover, interpret, trust, show
   and cite websites, and for measuring and reporting AI visibility.
   The eleven stages fall into three related phases -- AI Comprehension
   (Stages 1-5), Trust Establishment (Stages 6-8), and Human Visibility
   (Stages 9-11).  The lifecycle is non-linear: Stages 1-2 come first
   for any page; Stages 3-11 are weighed together, and a domain can be
   progressing in several at once.  Its figures are illustrative
   examples (analytical estimates), and its descriptions of how AI
   systems work are inferred from observed behaviour, not documented
   internals.  Its contribution is a common vocabulary and a dependency
   map for telling crawlability from visibility and for measuring each
   element, with the claims that rest on outside research cited to it in
   the deposited specifications.  Its figures and some of its mechanisms
   are provisional and remain to be tested.
- **draft-panero-httpbis-user-signals-00** (new-draft, score 5, agent_identity) [none]: [The User-Signals HTTP Header Field](https://datatracker.ietf.org/doc/draft-panero-httpbis-user-signals/) — Fraud detection and risk assessment services already use client and
   network information when evaluating online actions.  When a cloud
   browser or AI agent makes requests on an end user's behalf, the IP
   address and User-Agent visible to the destination may describe only
   the agent.  This document defines the User-Signals HTTP request
   header field with four optional members: asn, ip-country, ip-prefix,
   and user-agent.  They convey selected information about the end
   user's initiating client and network as additional inputs to those
   assessments.  The document defines the member formats, end-user
   consent requirements, and disclosure constraints intended to support
   privacy-preserving use.
- **draft-schneider-dnsbl-results-00** (new-draft, score 5, adjacent_watchlist) [none]: [The DNSBL-Results Message Header Field](https://datatracker.ietf.org/doc/draft-schneider-dnsbl-results/) — This document defines a new message header field, "DNSBL-Results",
   for conveying the results of DNS-based Blocklist (DNSBL) and
   reputation queries (such as IP, domain, bulk checksum, and
   cryptographic hash evaluations) performed by a Message Transfer Agent
   (MTA) or edge filter.  By standardizing this telemetry transport,
   downstream content filters and Local Delivery Agents (LDAs) can
   consume edge reputation data without performing redundant lookups,
   thereby reducing latency, network overhead, and DNS zone load.
- **draft-strebulaev-bridge-contract-01** (new-draft, score 5, core_identity) [none]: [Bridge Contract for Agent Session Governance](https://datatracker.ietf.org/doc/draft-strebulaev-bridge-contract/) — Existing agent protocols define identity headers, audit records and
   session resumption, but none defines what an intermediate bridge MUST
   do when the client is detached and the agent keeps executing, or when
   the human in the loop is unavailable.  This document defines the
   Bridge Contract: a Session Identity Descriptor, Mandatory Governance
   Events, a Resume Record that the bridge keeps for itself, and
   Conformance Criteria.  Re-attach is a challenge-response in which the
   client proves possession of a registered key over a single-use nonce
   and the last event it saw.  The event log is hash-chained.  The
   contract complements, and does not replace, the protocols it composes
   with.  The evidence for the specification is in a companion preprint;
   it comes from one author's implementations and is not independent
   confirmation.
- **draft-wright-verdict-record-05** (new-draft, score 5, trust_infrastructure) [none]: [Verdict Records: Results on Claims that Cite Receipts as Evidence](https://datatracker.ietf.org/doc/draft-wright-verdict-record/) — This document defines a verdict record: a statement, bound to its
   issuer, of a result reached on a claim, together with the evidence
   the result relies on and the rule by which the result can be re-
   derived.  Evidence is cited by digest and can be a receipt or record
   in any format, such as a SCITT Receipt or an Agent Action Capsule.
   The document defines how a checker checks a verdict record and what
   such a check does and does not show.  It defines no receipt format
   and changes none.
- **draft-xg-payment-dispute-profile-03** (new-draft, score 5, trust_infrastructure) [none]: [Card-Scheme Dispute Evidence Profile of Signed Decision Receipts](https://datatracker.ietf.org/doc/draft-xg-payment-dispute-profile/) — In an agent-initiated payment dispute, the payer, the merchant, the
   payment service provider and the agent operator each keep their own
   record of the same decision, and none of those records can be
   verified by the other parties.  This document states that problem and
   defines a signed dispute receipt, registrable as the payload of a
   SCITT Signed Statement, that links the decision to card-scheme
   dispute-evidence categories, to the agent's delegated scope, to a
   settlement statement signed by the settling party, and to an
   evidentiary-custody record, and states which of these links a
   verifier can check, so that parties with opposed interests can verify
   the same evidence offline.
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
- **draft-das-agent-commitment-freeze-integrity-00** (new-draft, score 4, adjacent_watchlist) [none]: [Protected Multi-Agent Commitment, Communication Freeze and Negotiation-State Integrity: Joint-Plan Commitment, Distributed Quiescence, Causal Containment and Selective Resumption](https://datatracker.ietf.org/doc/draft-das-agent-commitment-freeze-integrity/) — When two or more agents from different organizations negotiate a plan
   and then act, the plan that was reviewed is easily not the plan that
   is executed: messages remain in flight, a gateway still accepts
   traffic, or one agent edits parameters during review.  Authenticated
   transport protects message integrity but does not show that the
   jointly evaluated state stayed stable.

   This document specifies four profiles that close that gap: protected
   joint-plan commitment with evaluator-governed continuation (E01); an
   enforced bilateral communication freeze with distributed quiescence
   and evaluation-state convergence, verified by read-back at each
   gateway (E02); negotiation-state integrity with causal message
   containment and continuous snapshot validity (E03); and selective
   communication resumption with single-turn authority, automatic re-
   freezing and a protected inter-phase hold (E10).  Each profile gives
   components, typed state objects, staged workflows, invariants,
   failure handling, non-cryptographic alternatives and enforcement
   points.

   Patent status: this concept is the subject of Indian patent
   application No. 202631131650, filed on 3 November 2026 (pending
   application only; no patent has been granted).  Foundational public
   disclosure: Technical Disclosure Commons on 3 November 2026
   (https://www.tdcommons.org/dpubs_series/13468/) and Zenodo on 4
   November 2026 (https://zenodo.org/records/23940766).

   The Industry Relevance section of this document is AI-generated and
   describes possible complementary use only; it must be cross-checked
   against the public documents of the companies named and against the
   patent filing before any conclusion is drawn.
- **draft-das-consequence-evaluation-evidence-00** (new-draft, score 4, adjacent_watchlist) [none]: [Consequence Evaluation and Outcome Evidence for Autonomous Agents: Non-Effective Reconstruction, Risk and Tail-Exposure Thresholds, Verified Feedback and Purpose-Bound Evidence Release](https://datatracker.ietf.org/doc/draft-das-consequence-evaluation-evidence/) — Before an autonomous agent acts, someone estimates the consequences;
   after it acts, someone reports what happened.  Both steps are easy to
   get wrong: a simulation is mistaken for an outcome, one aggregate
   score hides a single owner's limit breach, feedback text smuggles in
   instructions, and evidence given for one purpose is reused for
   another.

   This document specifies four profiles: isolated virtual consequence
   reconstruction with uncertainty-aware, phase-bound decision evidence
   (E05); risk, benefit-loss and tail-exposure evaluation with
   independent per-domain thresholds (E06); verified feedback and
   actual-outcome evaluation in which outcome truth comes from the
   effect-owning source (E16); and purpose-bound, minimal-disclosure
   cross-organizational outcome evidence (E26).  Each profile gives
   components, typed objects, staged workflows, invariants, failure
   handling, non-cryptographic alternatives and enforcement points.

   Patent status: this concept is the subject of Indian patent
   application No. 202631131650, filed on 3 November 2026 (pending
   application only; no patent has been granted).  Foundational public
   disclosure: Technical Disclosure Commons on 3 November 2026
   (https://www.tdcommons.org/dpubs_series/13468/) and Zenodo on 4
   November 2026 (https://zenodo.org/records/23940766).

   The Industry Relevance section of this document is AI-generated and
   describes possible complementary use only; it must be cross-checked
   against the public documents of the companies named and against the
   patent filing before any conclusion is drawn.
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

## Adjacent / watchlist

- **draft-abrams-aea-state-00** (new-draft, score 3, core_identity) [none]: [AEA-STATE/1: A Fixed-Length Single-Epoch State Record with Explicit Body, Frame, and Time-Scale Tags](https://datatracker.ietf.org/doc/draft-abrams-aea-state/) — This document describes AEA-STATE/1, a deterministic 136-octet binary
   record for a single-epoch physical state.  The record makes explicit
   the celestial body, epoch, atomic or dynamical time scale, and
   coordinate reference frame, together with position, frame-relative
   velocity, and orientation.  A SHA-256 digest over the first 104
   octets provides integrity detection only; it is not authentication.
   AEA-STATE/1 does not perform navigation, frame conversion, or time-
   scale conversion.
- **draft-ar-acme-pqc-tlsjws-02** (new-draft, score 3, verifiable_claims) [none]: [Post-Quantum Algorithm Agility for ACME](https://datatracker.ietf.org/doc/draft-ar-acme-pqc-tlsjws/) — This document updates RFC 8555 (ACME) to remove the traditional
   mandatory-to-implement JSON Web Signature (JWS) algorithm, which a
   Cryptographically Relevant Quantum Computer (CRQC) can break.  ACME
   deployments instead adopt post-quantum (PQ) and post-quantum/
   traditional (PQ/T) hybrid algorithms from the JOSE and TLS
   registries, with no further update to ACME.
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
- **draft-behring-cvd-policy-01** (new-draft, score 3, authorization) [none]: [Machine-Readable Coordinated Vulnerability Disclosure Policies](https://datatracker.ietf.org/doc/draft-behring-cvd-policy/) — This document defines a JSON format for machine-readable Coordinated
   Vulnerability Disclosure (CVD) policies.  It also defines the
   proposed CVD-Policy field for discovery through security.txt and
   requests registration of the application/cvd-policy+json media type.
   The format complements security.txt and human-readable policy
   documents.  A policy does not prove ownership and does not establish
   legal authorization to test, legal safe harbor, or the safety of an
   activity.

   An optional extension lets a publisher identify contact channels for
   reports conforming to the Common Security Advisory Framework (CSAF)
   Vulnerability Report Profile.  This declaration does not define
   report transport or change the policy's testing statements.
- **draft-claise-green-capability-discovery-05** (new-draft, score 3, adjacent_watchlist) [green]: [A YANG Data Model for Power State Capability Discovery](https://datatracker.ietf.org/doc/draft-claise-green-capability-discovery/) — This document defines a YANG data model that augments the system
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
- **draft-deen-ietf-ipmc-update-05** (new-draft, score 3, adjacent_watchlist) [none]: [Update to Recognize the IETF IPMC as the IETF Trust Successor](https://datatracker.ietf.org/doc/draft-deen-ietf-ipmc-update/) — This document updates IETF documents that reference the IETF Trust to
   include the Trust's successor, the IETF Intellectual Property
   Management Corporation.

   Discussion of this draft is on the ipr-wg@ietf.org mailing list.
- **draft-dubovitsky-tcpm-cid-routing-00** (new-draft, score 3, core_identity) [none]: [Connection Identifier Routing for TCP (TCP-CID)](https://datatracker.ietf.org/doc/draft-dubovitsky-tcpm-cid-routing/) — Changes in forwarding decisions, load balancer availability, backend
   membership, or local flow state can send packets of an established
   TCP connection to a backend that lacks its TCP state.  TCP-CID
   defines a TCP option carrying an opaque, backend-selected Connection
   Identifier (CID).  A client advertises support, accepts one CID
   selected during the handshake, and echoes it on eligible later
   segments.  Assignment preferably uses SYN-ACK; option-space pressure
   can defer delivery until after establishment.

   A participating load balancer uses a valid CID in an unfragmented IP
   packet to select the original backend independently of its ordinary
   selection algorithm.  Directly decodable profiles do not require
   synchronized per-connection state across load balancers.  Protection
   depends on CID carriage and resolution, backend reachability, and
   retained TCP state.  Packets without a usable CID use ordinary
   routing.  TCP-CID changes neither TCP tuples nor connection
   acceptance, provides no migration, and does not guarantee connection
   survival.  Its option format is identical over IPv4 and IPv6.
- **draft-ietf-6man-ipv6-neighbor-discovery-yang-10** (new-draft, score 3, adjacent_watchlist) [6man]: [A YANG Data Model for IPv6 Neighbor Discovery](https://datatracker.ietf.org/doc/draft-ietf-6man-ipv6-neighbor-discovery-yang/) — This document defines a YANG data model to manage IPv6 Neighbor
   Discovery (ND) and related functions, including IPv6 address
   resolution, redirect function, proxy Neighbor Advertisement, Neighbor
   Unreachability Detection (NUD), Duplicate Address Detection (DAD),
   and Enhanced Duplicate Address Detection.
- **draft-ietf-asdf-nipc-23** (new-draft, score 3, adjacent_watchlist) [asdf]: [An Application Layer Interface for Non-Internet-connected Physical Components (NIPC)](https://datatracker.ietf.org/doc/draft-ietf-asdf-nipc/) — This document describes an API that allows applications to perform
   operations against a gateway serving one or more devices described by
   an SDF model.  The API consists of a RESTful application layer
   interface that performs operations on those devices, as well as a
   CBOR-based publish-subscribe interface for streaming data.
- **draft-ietf-asdf-sdf-protocol-mapping-13** (new-draft, score 3, adjacent_watchlist) [asdf]: [SDF Protocol Mapping](https://datatracker.ietf.org/doc/draft-ietf-asdf-sdf-protocol-mapping/) — This document defines protocol mapping extensions for the Semantic
   Definition Format (SDF) to enable mapping of protocol-agnostic SDF
   affordances to protocol-specific operations.  The protocol mapping
   mechanism allows SDF models to specify how properties, actions, and
   events should be accessed using a specific protocol.  This document
   defines protocol mappings for Bluetooth Low Energy and Zigbee, and
   the mechanism can be extended to other protocols such as HTTP and
   CoAP.  This document also describes a method to extend SCIM with an
   SDF model mapping.
- **draft-ietf-calext-jscalendarbis-25** (new-draft, score 3, adjacent_watchlist) [calext]: [JSCalendar 2.0: A JSON Representation of Calendar Data](https://datatracker.ietf.org/doc/draft-ietf-calext-jscalendarbis/) — This specification defines version "2.0" of JSCalendar, a data model
   and JSON representation of calendar data that can be used for storage
   and data exchange in a calendaring and scheduling environment.  This
   document obsoletes RFC 8984, also referred to as version "1.0" in
   this document.  The newly defined version "2.0" aims to improve
   interoperability with existing iCalendar-based systems.  It also
   aligns its definitions with JSContact, such as its validation
   requirements and versioning scheme.  It reserves the Task object type
   for future work.
- **draft-ietf-dtn-bpsec-cose-20** (new-draft, score 3, verifiable_claims) [dtn]: [Bundle Protocol Security (BPSec) COSE Context](https://datatracker.ietf.org/doc/draft-ietf-dtn-bpsec-cose/) — This document defines a security context suitable for using CBOR
   Object Signing and Encryption (COSE) algorithms within Bundle
   Protocol Security (BPSec) integrity and confidentiality blocks.  A
   profile for COSE, organized by algorithm families, and for public key
   certificates are included for BPSec interoperation.

   This document updates BPSec RFC 9172 by providing Concise Data
   Definition Language (CDDL) rules for extensible security block
   content.
- **draft-ietf-idr-bgp4-rfc4271bis-07** (new-draft, score 3, core_identity) [idr]: [A Border Gateway Protocol 4 (BGP-4)](https://datatracker.ietf.org/doc/draft-ietf-idr-bgp4-rfc4271bis/) — This document discusses the Border Gateway Protocol (BGP), which is
   an inter-Autonomous System routing protocol.

   The primary function of a BGP-speaking system is to exchange network
   reachability information with other BGP systems.  This network
   reachability information includes information on the list of
   Autonomous Systems (ASes) that reachability information traverses.
   This information is sufficient for constructing a graph of AS
   connectivity for this reachability from which routing loops may be
   pruned, and, at the AS level, some policy decisions may be enforced.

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
- **draft-ietf-jmap-calendars-36** (new-draft, score 3, adjacent_watchlist) [jmap]: [JSON Meta Application Protocol (JMAP) for Calendars](https://datatracker.ietf.org/doc/draft-ietf-jmap-calendars/) — This document specifies a data model for synchronizing calendar data
   with a server using JMAP.  Clients can use this to efficiently read,
   write, and share calendars and events, receive push notifications for
   changes or event reminders, and keep track of changes made by others
   in a multi-user environment.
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
- **draft-ietf-sidrops-aspa-verification-32** (new-draft, score 3, authorization) [sidrops]: [BGP AS_PATH Validation Based on Autonomous System Provider Authorization (ASPA) Objects](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-verification/) — This document describes procedures that make use of Autonomous System
   Provider Authorization (ASPA) objects in the Resource Public Key
   Infrastructure (RPKI) to validate the Border Gateway Protocol (BGP)
   AS_PATH attribute of advertised routes.  This AS_PATH validation
   enhances routing security by adding means to detect and mitigate
   route leaks and AS_PATH manipulations.
- **draft-ietf-sidrops-moa-profile-06** (new-draft, score 3, authorization) [sidrops]: [A Profile for Mapping Origin Authorizations (MOAs)](https://datatracker.ietf.org/doc/draft-ietf-sidrops-moa-profile/) — This document proposes a new approach by leveraging Resource Public
   Key Infrastructure (RPKI) architecture to verify the authenticity of
   the mapping origin of an IPv4 address block.  MOA is a newly defined
   cryptographically signed object that provides a means for the address
   holder to authorize an IPv6 mapping prefix to originate mapping for
   one or more IPv4 prefixes.  When receiving the MOA objects from the
   relying parties, PE devices can verify and discard invalid address
   mapping announcements from unauthorized IPv6 mapping prefixes to
   prevent IPv4 prefix hijacking.
- **draft-ietf-sidrops-rtr-yang-15** (new-draft, score 3, adjacent_watchlist) [sidrops]: [A YANG Data Model for Resource Public Key Infrastructure (RPKI) to Router Protocol](https://datatracker.ietf.org/doc/draft-ietf-sidrops-rtr-yang/) — This document specifies a YANG data model for managing Resource
   Public Key Infrastructure (RPKI) to Router (RTR) protocol.
- **draft-ietf-spring-stamp-srpm-srv6-12** (new-draft, score 3, core_identity) [spring]: [Performance Measurement Using Simple Two-Way Active Measurement Protocol (STAMP) for Segment Routing over the IPv6 (SRv6) Data Plane](https://datatracker.ietf.org/doc/draft-ietf-spring-stamp-srpm-srv6/) — Segment Routing (SR) can be used to steer packets through a network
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
- **draft-jones-taylor-cose-merkle-reproduction-00** (new-draft, score 3, verifiable_claims) [none]: [Reproduction of SHA-384 and SHA-512 Merkle Tree Vectors for COSE Receipts](https://datatracker.ietf.org/doc/draft-jones-taylor-cose-merkle-reproduction/) — This document reports reproduction of the Merkle tree test vectors in
   Appendix A of draft-taylor-cose-receipts-rfc9162-sha384-sha512-00.
   It identifies the bytes supplied to the hash, the comparison order,
   and a CBOR size calculation for the same proof paths.  It defines no
   protocol behavior.
- **draft-jurkovikj-httpapi-agentic-state-03** (new-draft, score 3, agent_identity) [none]: [HTTP Profile for Conditional Updates to Shared Resource State (Agentic State Transfer)](https://datatracker.ietf.org/doc/draft-jurkovikj-httpapi-agentic-state/) — HTTP applications frequently expose one logical object through
   several representations or resources.  Ordinary HTTP entity tags
   identify selected representations; they do not, by themselves,
   provide a conditional-update mechanism spanning different request
   targets.

   This Experimental document specifies Agentic State Transfer (AST), an
   HTTP profile for preventing lost updates to shared application state.
   It designates one State-Bearing Resource for each concurrency domain
   and requires every Core protected mutation to target that resource
   using the strong ETag of its State-Bearing Representation in the
   standard If-Match field.

   The profile also defines all-writer atomicity, strict nonmutating
   failure, deferred-commit protection, reconciliation after conflict,
   state discovery, cache and representation constraints, and security
   requirements.  It uses only existing HTTP conditional request fields.
- **draft-kuzyaev-medialane-01** (new-draft, score 3, core_identity) [none]: [Media Lane Protocol (MLP) Version 1](https://datatracker.ietf.org/doc/draft-kuzyaev-medialane/) — The Media Lane Protocol (MLP) is an application-layer transport for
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
- **draft-mrajesh-spring-srv6-vxlan-interworking-00** (new-draft, score 3, core_identity) [none]: [Segment Routing over IPv6 (SRv6) and Virtual eXtensible Local Area Network (VXLAN) Service Interworking](https://datatracker.ietf.org/doc/draft-mrajesh-spring-srv6-vxlan-interworking/) — This document specifies Option B-style service interworking between
   Segment Routing over IPv6 (SRv6) and Virtual eXtensible Local Area
   Network (VXLAN) domains.  It defines three SRv6 endpoint behaviors
   that decapsulate an SRv6 packet and encapsulate its payload in
   VXLAN: End.DXV4 for IPv4 Layer 3 VPN or Ethernet VPN (EVPN)
   services, End.DXV6 for IPv6 Layer 3 VPN or EVPN services, and
   End.DXV2 for Layer 2 virtual services.  Each behavior uses a VXLAN
   Network Identifier (VNI)
   associated with the local Segment Identifier (SID).  It also
   describes VXLAN-to-SRv6 service interworking, which requires no new
   SRv6 endpoint behavior or SID.
- **draft-oga-audit-witness-answer-02** (new-draft, score 3, adjacent_watchlist) [none]: [Witness Answers: Signed Recomputation of a Published Record, Filed Beside It](https://datatracker.ietf.org/doc/draft-oga-audit-witness-answer/) — This document defines a witness answer: a signed statement by a party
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
- **draft-pavlou-ippm-echh-00** (new-draft, score 3, adjacent_watchlist) [none]: [Enterprise Context and Hop Header (ECHH): An Authenticated Ethernet-Layer Carrier for Path Context and IOAM Data](https://datatracker.ietf.org/doc/draft-pavlou-ippm-echh/) — This document specifies the Enterprise Context and Hop Header (ECHH),
   an experimental header carried directly over Ethernet within a single
   administrative domain.  ECHH complements In situ Operations,
   Administration, and Maintenance (IOAM) in three ways.  First, it
   provides an encapsulation for IOAM data that works for both IPv4 and
   IPv6 inner packets without a tunnel overlay.  Second, it adds
   integrity protection with two tags: an origin tag that binds the
   origin Location ID, origin timestamp, and inner flow to a location-
   specific key, so that transit nodes cannot forge where traffic came
   from; and a hop tag that protects the fields transit nodes update.
   Third, it carries constant-size path context that does not grow with
   path length: a rolling path digest that identifies the path taken and
   worst-hop fields that identify the single most delayed hop.
   Statically assigned port trust roles ensure that ECHH is never
   accepted from, or emitted toward, interfaces outside the domain.
- **draft-pham-cfrg-hiae-08** (new-draft, score 3, core_identity) [none]: [The HiAE Authenticated Encryption Algorithm](https://datatracker.ietf.org/doc/draft-pham-cfrg-hiae/) — This document describes HiAE, a high-throughput authenticated
   encryption with associated data (AEAD) algorithm.  It targets next-
   generation wireless systems (6G) and high-speed data transmission
   applications.  This document also specifies its use as a stream
   cipher and a message authentication code (MAC).

Discussion Venues

   This note is to be removed before publishing as an RFC.

   Source for this draft and an issue tracker can be found at
   https://github.com/hiae-aead/draft-pham-hiae.
- **draft-reddy-jose-hpke-hqc-00** (new-draft, score 3, verifiable_claims) [none]: [Hamming Quasi-Cyclic (HQC) Algorithms for JOSE HPKE](https://datatracker.ietf.org/doc/draft-reddy-jose-hpke-hqc/) — This document registers JSON Web Encryption (JWE) algorithms that use
   Hybrid Public Key Encryption (HPKE) with Hamming Quasi-Cyclic (HQC)
   key encapsulation.  It covers HQC alone and PQ/T hybrid HQC KEMs,
   each with SHAKE256 key derivation and AES-256-GCM authenticated
   encryption.  It defines algorithms for Integrated Encryption and Key
   Encryption and requests twelve JOSE algorithm registrations.
- **draft-rosa-seeme-ip-over-digital-circuits-00** (new-draft, score 3, adjacent_watchlist) [none]: [SeeMe: IP over Digital Circuit-Switched Networks for Deterministic Multimedia and Large-Scale Tele-Robotics](https://datatracker.ietf.org/doc/draft-rosa-seeme-ip-over-digital-circuits/) — This document presents SeeMe, an IP-based architecture combining
   packet-switched and digital circuit-switched transport for remote
   tele-robotics.

   The architecture was experimentally demonstrated at Techday Aveiro,
   Portugal, in 2015, where a Robix robot located in Lisbon was remotely
   controlled from Aveiro.

   Robot control commands were transmitted through the packet-switched
   Internet using a client-server communication model, while video from
   the robot was transported through a digital circuit-switched network
   using PPP/IP/UDP/RTP.  The client-server roles depend on the
   direction of call initiation: for a call initiated by endpoint A
   towards endpoint B, A acts as client and B as server; for a call
   initiated by B towards A, B acts as client and A as server.  These
   roles refer to the initiating transaction, not to the direction of
   multimedia transmission.

   The SeeMe implementation also employed SIP signaling over the
   established IP transport to support multimedia sessions.

   The experiment demonstrated that circuit-switched and packet-switched
   IP transport architectures can operate together within a single
   remote robotics application.

   This document examines the SeeMe signaling architecture, its
   historical implementation, its relationship to the IETF Deterministic
   Networking (DetNet) architecture, and the potential economic benefits
   of complementary IP transport services for telecommunications
   operators.

   The architectural principle is independent of the historical bearer
   technology and may be extended to modern broadband digital circuit-
   switched networks.
- **draft-xing-quic-sdn-controller-aware-mptcp-mpquic-01** (new-draft, score 3, adjacent_watchlist) [none]: [The SDN-based MPTCP and MPQUIC Transmission Control Model](https://datatracker.ietf.org/doc/draft-xing-quic-sdn-controller-aware-mptcp-mpquic/) — This document aims to study and implement Multipath Transmission
   Control Protocol (MPTCP) and Multipath QUIC (MPQUIC) using
   application layer traffic optimization (ALTO) in software defined
   network (SDN).  In a software-defined network, ALTO server collects
   network cost indicators (including link delay, number of paths,
   availability, network traffic, bandwidth and packet loss rate etc.),
   and the controller extracts MPTCP or MPQUIC packet header to allocate
   MPTCP or MPQUIC packet to suitable transmission path according to the
   network cost indicators by ALTO, which can reduce the probability of
   transmission path congestion and improving path utilization in a
   multipath transmission network.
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
- **draft-arends-dnsop-ds-link-00** (new-draft, score 2, ignored_after_review) [none]: [DNSSEC Delegation Signer Link](https://datatracker.ietf.org/doc/draft-arends-dnsop-ds-link/) — This document defines DS-LINK, a mechanism for authenticating a
   delegated zone’s DNSKEY RRset using DNSKEY digests published at a
   separate DNS name.  This allows the delegated zone to roll its key-
   signing key (KSK) without updating the reference in the delegating
   zone.  A DS RR with a special Digest Type or a DELEG RR with a ds-
   link key identifies the DS-LINK RRset.  The validator independently
   authenticates that RRset and uses a matching DNSKEY to validate an
   RRSIG covering the delegated zone’s DNSKEY RRset.
- **draft-bormann-cbor-configuration-01** (new-draft, score 2, ignored_after_review) [none]: [CBOR Configuration](https://datatracker.ietf.org/doc/draft-bormann-cbor-configuration/) — This document discusses configuration of CBOR processors.  Using this
   information as a basis, it also provides last-call feedback on draft-
   ietf-cbor-serialization-13.  The document might also be useful as a
   case study how the various layers of debt (technical, cognitive,
   intent [DEBT]) can interact with the standardization process, even if
   not exacerbated by AI use.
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
- **draft-hu-6man-ipv6-flowlabel-load-balancing-rdma-05** (new-draft, score 2, ignored_after_review) [none]: [A RoCEv2 Flow-Level Load Balancing Method Based on the IPv6 Flow Label](https://datatracker.ietf.org/doc/draft-hu-6man-ipv6-flowlabel-load-balancing-rdma/) — This document proposes a method for achieving flow-level load
   balancing in RoCEv2 (RDMA over Converged Ethernet version 2)
   networks.  Traditional per-flow load balancing based on the 5-tuple
   cannot distinguish between different RDMA sessions that share the
   same 5-tuple.  This causes "elephant flows" to be hashed to the same
   path, leading to network congestion.  This method resolves this issue
   by having the ingress network device (e.g., a data center gateway or
   DCI edge router) parse the QP (Queue Pair) information from the IB
   BTH (Base Transport Header) and IB DETH (Datagram Extended Transport
   Header, when present) of the RoCEv2 packet.  By combining this with
   portions of the IPv6 source and destination addresses as an entropy
   source, a hash function generates a value, the low 20 bits of which
   are then written into the Flow Label field of the IPv6 header.
   Network devices can subsequently use the updated "5-tuple + Flow
   Label" for more granular flow-level load balancing, thereby
   effectively improving transmission efficiency in high-performance
   networks for workloads such as AI computing.
- **draft-huang-ainetops-agent-schema-interfaces-01** (new-draft, score 2, ignored_after_review) [none]: [Schema Interfaces for Network Management Agent Skills](https://datatracker.ietf.org/doc/draft-huang-ainetops-agent-schema-interfaces/) — Network management agents can use an Agent-to-Agent protocol for task
   exchange.  The protocol alone does not define the application schemas
   used by independently developed network management agent skills.

   This document standardizes four components for schema-governed
   network management agent skills: Schema References, per-skill Skill
   Interface Documents, advertisement and retrieval through an A2A
   extension and describe_skill, and the A2A mapping for interface
   version 1.0.  Together, they enable clients to retrieve and validate
   the application schemas used for skill inputs, outputs, and
   supporting records.
- **draft-ietf-cdni-delivery-metadata-05** (new-draft, score 2, ignored_after_review) [cdni]: [CDNI Delivery Metadata](https://datatracker.ietf.org/doc/draft-ietf-cdni-delivery-metadata/) — This specification adds to the core set of configuration metadata
   defined in RFC8006, providing delivery metadata to define traffic
   types, request delegation behavior and CDN transport arrangements
   selection for a downstream CDN.
- **draft-ietf-mailmaint-pacc-05** (new-draft, score 2, ignored_after_review) [mailmaint]: [Automatic Configuration of Email, Calendar, and Contact Server Settings](https://datatracker.ietf.org/doc/draft-ietf-mailmaint-pacc/) — This document specifies an automatic configuration mechanism for
   email, calendar, and contact user agent applications.  Domain owners
   publish standardized configuration information that user agent
   applications retrieve and use to simplify server setup procedures.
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

## Ignored after review

- **draft-acosta-deepspace-celestial-bodies-registry-06** (new-draft, score 0, ignored_after_review) [none]: [Defining a Celestial Bodies Reference Framework for Deep Space Internet Addressing](https://datatracker.ietf.org/doc/draft-acosta-deepspace-celestial-bodies-registry/) — This document highlights the operational framework within Deepspace/
   TIPTOP protocols to utilize an external, standardized reference
   framework for celestial objects, functioning as an equivalent to ISO
   3166-1 for interplanetary networking.  To avoid operational overhead
   and duplication of effort, this framework defers the definitions,
   naming, and tracking of celestial entities directly to the
   International Astronomical Union (IAU) and the Minor Planet Center
   (MPC).  This document outlines how these external identifiers guide
   hierarchical address allocation without requiring IANA to maintain a
   dedicated astronomical nomenclature registry.  The ultimate objective
   is to establish a clear definition of what constitutes a valid
   Celestial Body for networking purposes.  From a resource-management
   perspective, this framework remains identical regardless of whether a
   target celestial location hosts human colonies, scientific equipment,
   or autonomous robotic assets; any entity associated with a celestial
   body that requires internet and communication access can rely on this
   stable anchor.
- **draft-amsuess-core-accept-any-02** (new-draft, score 0, ignored_after_review) [none]: [Accept-Any-Of option for CoAP](https://datatracker.ietf.org/doc/draft-amsuess-core-accept-any/) — This memo defines the Accept-Any-Of option, which provides a more
   flexible content negotiation than the one originally specified for
   the Constrained Application Protocol (CoAP) in [RFC7252].  As this is
   particularly useful with, but ruled out in, CoAP observation
   ([RFC7641]), that is updated to allow it.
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
- **draft-bichot-msync-21** (new-draft, score 0, ignored_after_review) [none]: [MSYNC](https://datatracker.ietf.org/doc/draft-bichot-msync/) — This document specifies the Multicast Synchronization (MSYNC)
   Protocol. MSYNC is intended to transfer video media objects over IP
   multicast. Although generic, MSYNC has been primarily designed for
   transporting HTTP adaptive streaming (HAS) objects including
   manifests/playlists and media segments (e.g., CMAF) according to a
   HAS protocol such as Apple HLS or MPEG DASH between a multicast
   sender and a multicast receiver.
- **draft-cruzgonzalez-ipoac-dns-01** (new-draft, score 0, ignored_after_review) [none]: [DNS over Avian Carriers (DoAC)](https://datatracker.ietf.org/doc/draft-cruzgonzalez-ipoac-dns/) — The Domain Name System (DNS) was designed under the implicit
   assumption that the underlying transport would be fast, reliable, and
   free from predation.  This document specifies DNS over Avian Carriers
   (DoAC), enabling hostname resolution for networks operating over
   avian-carrier infrastructure.  Without DoAC, operators of avian-
   carrier networks are forced to hardcode IP addresses directly onto
   their Carriers, a practice that does not scale and is widely
   considered inelegant.
- **draft-davies-internal-tld-09** (new-draft, score 0, ignored_after_review) [dnsop]: [A Top-level Domain for Private Use](https://datatracker.ietf.org/doc/draft-davies-internal-tld/) — This document describes the "internal" top-level domain for use in
   private applications.
- **draft-demosra-mtsv-02** (new-draft, score 0, ignored_after_review) [none]: [Multi-Sheet Tab-Separated Values (MTSV)](https://datatracker.ietf.org/doc/draft-demosra-mtsv/) — This document defines Multi-Sheet Tab-Separated Values (MTSV), a text
   format that carries a sequence of sheets of tab-separated values in a
   single file.  MTSV is TSV with one additional dimension: sheets are
   separated by the ASCII form feed (FF) character.  A TSV file that is
   encoded in UTF-8, and that contains no NUL, no FF, and no CR other
   than in CRLF line breaks, is an MTSV file.  This document also
   records the registration of the text/prs.mtsv media type.
- **draft-dh-pce-sr-policy-diffserv-00** (new-draft, score 0, ignored_after_review) [none]: [Path Computation Element Communication Protocol (PCEP) Extensions for DiffServ in SR Policy](https://datatracker.ietf.org/doc/draft-dh-pce-sr-policy-diffserv/) — This document defines extensions to the Path Computation Element
   Communication Protocol (PCEP) for associating a Differentiated
   Services (DiffServ) Per-Hop Behavior (PHB) with a Segment Routing
   (SR) Policy candidate path.  It introduces a new TLV that is carried
   in the LSP object used to signal an SR Policy candidate path.  The
   TLV publishes the binding between the SR Policy candidate path and a
   PHB.
- **draft-du-anima-service-intent-auto-deployment-02** (new-draft, score 0, ignored_after_review) [none]: [The Autonomic Deployment Mechanism of Service Intent in Autonomic Networks](https://datatracker.ietf.org/doc/draft-du-anima-service-intent-auto-deployment/) — This document defines a generic service intent deployment mechanism.
   It enables automated negotiation and coordination of heterogeneous
   resources.  The mechanism uses RM ASAs and the Generic Autonomic
   Signaling Protocol (GRASP) for dynamic interactions and resource
   exchanges.  It specifies a complete workflow covering intent
   reception, parsing, responder selection, negotiation, solution
   integration, resource confirmation, and dynamic adjustment.  It
   employs standardized message formats, a negotiation state machine,
   and convergence logic to jointly optimize multiple resources and
   ensure end-to-end service level objectives.  Its design features good
   scalability and fault tolerance, making it suitable for automated
   orchestration and lifecycle management in intent-driven networks.
- **draft-du-anima-srv6-failover-grasp-02** (new-draft, score 0, ignored_after_review) [none]: [Autonomic SRv6 Network Fast Failover Using Bounce-back Strategy with GRASP](https://datatracker.ietf.org/doc/draft-du-anima-srv6-failover-grasp/) — This document specifies an autonomic fast failover mechanism for SRv6
   networks using a bounce-back strategy.  It uses GRASP to distribute
   failover protection information, enabling data plane fast reroute
   without control plane reconvergence.
- **draft-eastlake-6man-hide-options-12** (new-draft, score 0, ignored_after_review) [none]: [Transient Hiding of Hop-by-Hop Options](https://datatracker.ietf.org/doc/draft-eastlake-6man-hide-options/) — There are an increasing number of IPv6 hop-by-hop options specified
   but such IPv6 options are poorly handled, particularly by high-speed
   routers in the core Internet where packets having options may be
   discarded.  This document proposes a simple method of transiently
   hiding such options for part of a packet's path to protect the packet
   from discard or mishandling.
- **draft-einarsson-moq-locmaf-02** (new-draft, score 0, ignored_after_review) [none]: [Low Overhead CMAF for Media over QUIC (LOCMAF)](https://datatracker.ietf.org/doc/draft-einarsson-moq-locmaf/) — This document specifies LOCMAF (Low Overhead CMAF for Media over
   QUIC), a compact packaging for low-latency CMAF media carried end-to-
   end as MoQ Transport (MOQT) Object payloads, with per-object overhead
   comparable to the Low Overhead Container (LOC).  LOCMAF carries the
   CMAF chunk head metadata from a single moof (movie fragment) as a
   small set of tagged fields, while leaving the sample data (mdat)
   untouched.  Boxes that may surround the moof in a CMAF chunk — styp
   (segment type), prft (producer reference time), and any number of
   emsg (event message) boxes — are carried verbatim, each through a
   generic box element (a genBox).  The first Object of each MOQT group
   carries a full reference; subsequent Objects in the same group carry
   only the differences.  The receiver reconstructs CMAF chunks that are
   decode-equivalent to the sender input, including the encryption
   metadata required by CMAF DRM (Common Encryption) pipelines, and a
   canonical byte-identical reconstruction — independent of the
   encoder's representation choices — is defined for conformance
   testing.
- **draft-fluhrer-cfrg-ntru-04** (new-draft, score 0, ignored_after_review) [none]: [NTRU Key Encapsulation](https://datatracker.ietf.org/doc/draft-fluhrer-cfrg-ntru/) — This draft document provides recommendations for the implementation
   of a post-quantum Key Encapsulation Mechanism (KEM) scheme based on
   the NTRU encryption scheme.  The KEM is an existing cryptographic
   system; no new cryptography is defined herein.  The well-defined and
   reviewed parameter sets for the scheme are defined and recommended.
   The test vectors are also provided.
- **draft-gandhi-bpm-rfc6374-perf-metrics-01** (new-draft, score 0, ignored_after_review) [none]: [Performance Metrics Registry Update for RFC 6374 Loss and Delay Metrics](https://datatracker.ietf.org/doc/draft-gandhi-bpm-rfc6374-perf-metrics/) — RFC 6374 defines packet-loss and delay measurements for MPLS
   networks, including one-way loss, loopback round-trip loss, and
   direct and inferred loss measurement.  The metrics defined here use
   the MPLS Generic Associated Channel Label (GAL) for transport.  This
   document specifies four packet-loss metrics using the existing OWLoss
   and RTLoss Metric Types: one-way loss count and ratio, and loopback
   round-trip loss count and ratio.  It also specifies four delay
   metrics following the template in RFC 8911: one-way delay, two-way
   channel delay, round-trip delay using a DM response, and round-trip
   delay using loopback.  It updates RFC 6374 and RFC 2681, and requests
   that IANA add the eight performance metrics, add TWDelay to the
   Metric Type name elements, add MPLS_GAL, DM, LM, and Loopback to the
   SubTypeMethod name elements, and update references for the applicable
   existing Metric Type elements.
- **draft-gandhi-pce-pm-18** (new-draft, score 0, ignored_after_review) [none]: [PCEP Extensions for Performance Measurement for SR-TE and MPLS-TE LSPs with Stateful PCE](https://datatracker.ietf.org/doc/draft-gandhi-pce-pm/) — In certain networks, network performance data such as packet loss,
   delay, and delay variation, as well as bandwidth utilization, are
   critical measures for Traffic Engineering (TE).  These data provide
   operators with the characteristics of their networks for the
   performance evaluation required to provide Service-Level Agreements
   (SLAs).

   Stateful Path Computation Element Communication Protocol (PCEP)
   extensions have been defined for TE LSPs for Segment Routing (SR) and
   RSVP.  This document specifies PCEP extensions that enable and notify
   end-to-end performance measurements, including liveness detection,
   for PCE-Initiated and PCC-Initiated LSPs.  The PCEP extensions apply
   to SR-TE with the MPLS and IPv6 data planes and to MPLS-TE using
   RSVP, with notification to an Active Stateful PCE.  The PCEP
   extensions also apply to multipath LSPs defined in RFC 10066.
- **draft-geng-grow-bmp-pre-established-diag-00** (new-draft, score 0, ignored_after_review) [none]: [Mechanisms for Diagnosing Pre-Established BGP Session Failures Using the BGP Monitoring Protocol](https://datatracker.ietf.org/doc/draft-geng-grow-bmp-pre-established-diag/) — The BGP Monitoring Protocol (BMP), defined in RFC 7854, is widely
   used to monitor BGP session states and routing information.  However,
   standard BMP implementations restrict reporting to sessions that have
   reached the "Established" state, leaving a complete visibility blind
   spot when BGP sessions encounter initialization failures (such as TCP
   handshake timeouts, ACL drops, or configuration mismatches) while
   lingering in pre-Established states (Connect, Active, OpenSent, or
   OpenConfirm).  This document defines three alternative architectural
   options to stream pre-established session failures and transient
   diagnostic contexts via BMP.
- **draft-gerke-publication-process-reform-14** (new-draft, score 0, ignored_after_review) [none]: [Publication Process Reform to prevent misuse of AUTH48 or equivalent states](https://datatracker.ietf.org/doc/draft-gerke-publication-process-reform/) — This document updates the AUTH48 or equivalent process by introducing
   deterministic state-integrity constraints within the IETF Datatracker
   architecture.  It establishes automated validation milestones and
   explicit access controls to prevent late technical modifications
   after the Working Group Last Call, thereby safeguarding the Rough
   Consensus.

   The deterministic state-integrity constraints and automated
   milestones defined herein apply programmatically across the core
   processing streams already defined or established in the future.

   This document updates RFC 6359.
- **draft-hardie-bcp35-update-02** (new-draft, score 0, ignored_after_review) [none]: [Updated Provisional Registration Guidelines for URI Schemes](https://datatracker.ietf.org/doc/draft-hardie-bcp35-update/) — This documents updates the registration procedures for provisional
   URI schemes to handle issues not present at the time RFC 7595 was
   written.
- **draft-he-idr-bgp-ec-sr-pm-02** (new-draft, score 0, ignored_after_review) [none]: [BGP Extended Communities for SR Policy Performance Metrics](https://datatracker.ietf.org/doc/draft-he-idr-bgp-ec-sr-pm/) — Traffic scheduling and optimization have become routine network
   operation and maintenance tasks for operators.  The operators need to
   select a path that can meet the Qality of Service (QoS) reqiurements
   of the traffic to be scheduled.

   This document defines four BGP extended communities for Segment
   Routing (SR) candidate path performance metric: the Available
   Bandwidth Extended Community, the Unidirectional Delay Extended
   Community, the Unidirectional Delay Variation Extended Community and
   the Unidirectional Loss Extended Community, which carry SR Policy
   candidate path performance parameters for the operators to select a
   preferred path for traffic scheduling and optimization.  It also
   specifies the format and processing rules for these extended
   community types.
- **draft-howe-vcon-lawful-basis-03** (new-draft, score 0, ignored_after_review) [none]: [vCon Lawful Basis](https://datatracker.ietf.org/doc/draft-howe-vcon-lawful-basis/) — This document defines a lawful basis extension for Virtualized
   Conversations (vCon) that provides standardized mechanisms for
   recording, verifying, and managing the lawful basis for processing
   data within conversation containers.  The lawful basis extension
   addresses privacy compliance challenges through structured attachment
   metadata, including the specific lawful basis being asserted,
   temporal validity periods where applicable, and cryptographic proof
   mechanisms.

   The extension is designed as a Compatible vCon extension that
   introduces lawful basis management capabilities without altering
   existing vCon semantics.  It defines a "lawful_basis" attachment
   (identified by the attachment "purpose" value "lawful_basis") with
   structured records for each of the six lawful bases defined in
   regulations like GDPR, including consent, contract, legal obligation,
   vital interests, public task, and legitimate interests.

   Key features include automated lawful basis detection during
   conversation processing, auditable records with cryptographic proofs,
   granular purpose-based permissions for all lawful bases, documented
   justifications for other lawful bases, and integration with privacy
   regulations including GDPR, CCPA, and HIPAA.
- **draft-huitema-quic-qlog-multipath-00** (new-draft, score 0, ignored_after_review) [none]: [QLOG extensions for Multiple Paths in QUIC](https://datatracker.ietf.org/doc/draft-huitema-quic-qlog-multipath/) — The qlog specifications define structured logs for QUIC connections.
   This draft extends the qlog specification for QUIC events.  It adds
   an optional Path ID element to the description of events, defines new
   events to log the creation and management of multiple paths, and
   specifies the logging format of new frames introduced in RFC 10069.
- **draft-ietf-6man-enhanced-vpn-vtn-id-19** (new-draft, score 0, ignored_after_review) [6man]: [Carrying Network Attribute Context Information in IPv6 Extension Headers and its Applicability to Network Resource Partitions](https://datatracker.ietf.org/doc/draft-ietf-6man-enhanced-vpn-vtn-id/) — This document specifies a new IPv6 Hop-by-Hop option to carry Network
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
- **draft-ietf-calext-jscalendar-icalendar-32** (new-draft, score 0, ignored_after_review) [calext]: [JSCalendar: Converting from and to iCalendar](https://datatracker.ietf.org/doc/draft-ietf-calext-jscalendar-icalendar/) — This document defines how to convert calendaring information between
   the JSCalendar and iCalendar data formats.  It considers every
   iCalendar element and every JSCalendar element with intended usage
   "common" that is registered at IANA at the time of publication, and
   defines conversion rules for all elements that are common to both
   formats.  It updates the semantics of some iCalendar elements to
   align with JSCalendar, and extends both formats to support converting
   arbitrary or unknown JSCalendar and iCalendar elements.  This
   document updates RFC 5545 ("iCalendar") and its extensions RFC 7986
   and RFC 9073.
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
- **draft-ietf-happy-happyeyeballs-v3-06** (new-draft, score 0, ignored_after_review) [happy]: [Happy Eyeballs Version 3: Better Connectivity Using Concurrency](https://datatracker.ietf.org/doc/draft-ietf-happy-happyeyeballs-v3/) — Many communication protocols operating over the modern Internet use
   hostnames.  These often resolve to multiple IP addresses, each of
   which may have different performance and connectivity
   characteristics.  Since specific addresses or address families (IPv4
   or IPv6) may be blocked, broken, or sub-optimal on a network, clients
   that attempt multiple connections in parallel have a chance of
   establishing a connection more quickly.  This document defines the
   algorithm for "Happy Eyeballs", a technique for reducing user-visible
   delays on dual-stack hosts.  This document updates the algorithm in
   RFC 8305.
- **draft-ietf-ianabis-spec-reqd-00** (new-draft, score 0, ignored_after_review) [ianabis]: [Specification Required Sub-Policies](https://datatracker.ietf.org/doc/draft-ietf-ianabis-spec-reqd/) — This document defines sub-policies that refine the Specification
   Required registry policy in RFC 8126.

About This Document

   This note is to be removed before publishing as an RFC.

   Status information for this document may be found at
   https://datatracker.ietf.org/doc/draft-ietf-ianabis-spec-reqd/.

   information can be found at https://mnot.github.io/ianabis-spec-
   reqd/.
- **draft-ietf-idr-flowspec-nvo3-25** (new-draft, score 0, ignored_after_review) [idr]: [BGP Dissemination of Flow Specification Rules for Tunneled Traffic](https://datatracker.ietf.org/doc/draft-ietf-idr-flowspec-nvo3/) — This draft specifies a Border Gateway Protocol (BGP) Network Layer
   Reachability Information (NLRI) encoding format for flow
   specifications (RFC 8955) that can match on a variety of tunneled
   traffic.  In addition, flow specification components are specified
   for certain tunneling header fields.
- **draft-ietf-idr-otc-rs-verification-01** (new-draft, score 0, ignored_after_review) [idr]: [Route Leak Detection by RS-Client Using Only to Customer (OTC) Attribute](https://datatracker.ietf.org/doc/draft-ietf-idr-otc-rs-verification/) — RFC 9234 can be used for both prevention and detection of route leaks
   by enforcing appropriate BGP Role configuration.  However, RFC 9234
   does not specify any route leak check for routes received from Route
   Servers (RS), causing leak detection and mitigation to be dependent
   on whether the RS implements BGP Roles.  This document updates RFC
   9234 and defines a new check for RS-Clients.  This new check improves
   RFC 9234 partial deployment scenarios.
- **draft-ietf-intarea-multicast-application-port-10** (new-draft, score 0, ignored_after_review) [intarea]: [The Multicast Application Port](https://datatracker.ietf.org/doc/draft-ietf-intarea-multicast-application-port/) — This document discusses the drawbacks of the current practice of
   assigning a UDP port to each multicast application.  Such assignments
   are redundant because the multicast group address already identifies
   the traffic.  This document assigns a UDP port for use by multicast
   applications and lists requirements for using it.  The approach works
   with existing protocol stacks today, and the document also defines
   host enhancements that help safeguard the ongoing cooperative use of
   this port by multicast applications.
- **draft-ietf-intarea-rfc8335bis-07** (new-draft, score 0, ignored_after_review) [intarea]: [PROBE: A Utility for Probing Interfaces](https://datatracker.ietf.org/doc/draft-ietf-intarea-rfc8335bis/) — This document specifies a network diagnostic tool called PROBE.
   PROBE is similar to PING in that it can be used to query the status
   of a probed interface, but it differs from PING in that it does not
   require bidirectional connectivity between the probing and probed
   interfaces.  Instead, PROBE requires bidirectional connectivity
   between the probing interface and a proxy interface.  The proxy
   interface can reside on the same node as the probed interface, or it
   can reside on a node to which the probed interface is directly
   connected.  This document updates RFC 4884 and obsoletes RFC 8335.
- **draft-ietf-intarea-v4-via-v6-12** (new-draft, score 0, ignored_after_review) [intarea]: [IPv4 routes with an IPv6 next hop](https://datatracker.ietf.org/doc/draft-ietf-intarea-v4-via-v6/) — V4-via-v6 routing is a technique that uses IPv6 next-hop addresses
   for forwarding IPv4 packets, and thus makes it possible to route IPv4
   packets across a network where some routers have not been assigned
   IPv4 addresses.  This document describes v4-via-v6 routing, and
   defines related operational procedures, notably the origination of
   ICMPv4 packets by nodes that might not have an IPv4 address.
- **draft-ietf-ipsecme-ikev2-reliable-transport-09** (new-draft, score 0, ignored_after_review) [ipsecme]: [Separate Transports for IKE and ESP](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-reliable-transport/) — The Internet Key Exchange protocol version 2 (IKEv2) can operate
   either over unreliable (UDP) transport or over reliable (TCP)
   transport.  If TCP is used, then IPsec tunnels created by IKEv2 also
   use TCP.  This document specifies how to decouple IKEv2 and IPsec
   transports so that IKEv2 can operate over TCP, while IPsec tunnels
   use unreliable transport.  This feature allows IKEv2 to effectively
   exchange large blobs of data (e.g., when post-quantum algorithms are
   employed) while avoiding performance problems that arise when IPsec
   uses TCP.  This document updates RFC 9329.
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
- **draft-ietf-mpls-stamp-03** (new-draft, score 0, ignored_after_review) [mpls]: [Simple Two-way Active Measurement Protocol (STAMP) for MPLS Label Switched Paths (LSPs)](https://datatracker.ietf.org/doc/draft-ietf-mpls-stamp/) — Simple Two-way Active Measurement Protocol (STAMP), defined in RFC
   8762 and RFC 8972, is expected to be able to monitor the performance
   of paths between systems that use a wide variety of encapsulations.
   This document defines encapsulation and bootstrapping of a STAMP test
   session over an MPLS Label Switched Path.
- **draft-ietf-netconf-distributed-notif-25** (new-draft, score 0, ignored_after_review) [netconf]: [Subscription to Notifications in a Distributed Architecture](https://datatracker.ietf.org/doc/draft-ietf-netconf-distributed-notif/) — This document describes extensions to configured subscriptions to
   YANG notifications to allow metrics being published directly from
   processors on line cards to target receivers, while subscription is
   still maintained at the route processor in a distributed forwarding
   system of a network node.  This document updates Section 4.2.1 of
   [RFC7923].
- **draft-ietf-pce-pcep-ls-optical-01** (new-draft, score 0, ignored_after_review) [pce]: [PCEP Extensions for Distribution of Link-State and TE Information for Optical Networks](https://datatracker.ietf.org/doc/draft-ietf-pce-pcep-ls-optical/) — In order to compute and provide optimal paths, Path Computation
   Elements (PCEs) require an accurate and timely Traffic Engineering
   Database (TED).  This Link State (LS) and TE information has
   previously been obtained from a link state routing protocol that
   supports traffic engineering extensions.

   LS and TE information can also be carried in the Path Computation
   Element Communication Protocol (PCEP) using experimental exensions to
   PCEP known as Link-State PCEP (PCEP-LS).  This document provides
   further experimental extensions to collect LS and TE information for
   optical networks.
- **draft-ietf-pce-stateful-pce-autobw-update-09** (new-draft, score 0, ignored_after_review) [pce]: [Update to the Automatic Bandwidth Adjustment Procedure for MPLS-TE and SR-TE LSPs with a Stateful PCE](https://datatracker.ietf.org/doc/draft-ietf-pce-stateful-pce-autobw-update/) — This document extends the automatic bandwidth adjustment procedure in
   RFC 8733 to SR-TE LSPs using SR-MPLS and SRv6, and to multipath LSPs
   using the PCEP extensions in RFC 10066.  For multipath LSPs, it
   defines per-path list signaling for Requested Bandwidth.  It also
   updates RFC 8733 to define how an all-zero AUTO-BANDWIDTH-ATTRIBUTES
   sub-TLV value restores a default or removes an attribute.
- **draft-ietf-plants-mtc-ldp-00** (new-draft, score 0, ignored_after_review) [plants]: [Landmark Distribution Point Fetching for Merkle Tree Certificates](https://datatracker.ietf.org/doc/draft-ietf-plants-mtc-ldp/) — This document specifies a mechanism for a relying party to retrieve
   Merkle-tree subtree consistency proofs needed to validate a landmark-
   relative Merkle Tree Certificate (MTC).  An X.509 certificate
   extension identifies one or more Landmark Distribution Points (LDPs).
   A relying party requests a proof set from an LDP and validates the
   proof chain against a trusted, signed target checkpoint.
- **draft-ietf-spring-sr-redundancy-protection-10** (new-draft, score 0, ignored_after_review) [spring]: [SRv6 for Redundancy Protection](https://datatracker.ietf.org/doc/draft-ietf-spring-sr-redundancy-protection/) — Redundancy Protection is a generalized protection mechanism to
   achieve high reliability for services provided in Segment Routing
   networks.  The mechanism uses the "Live-Live" methodology, i.e.,
   multiple copies of the data packets are sent on different paths to
   provide protection.  This document introduces one new SRv6 Segment
   Endpoint Behavior, the associated Headend Encapsulation Behaviors and
   the associated Redundancy Policy to provide replication and
   elimination functions on specific network nodes by leveraging SRv6
   Network Programming capabilities.
- **draft-ietf-spring-stamp-srpm-mpls-15** (new-draft, score 0, ignored_after_review) [spring]: [Performance Measurement Using Simple Two-Way Active Measurement Protocol (STAMP) for Segment Routing over the MPLS Data Plane](https://datatracker.ietf.org/doc/draft-ietf-spring-stamp-srpm-mpls/) — Segment Routing (SR) can be used to steer packets through a network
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
- **draft-ietf-v6ops-ipv6-app-testing-11** (new-draft, score 0, ignored_after_review) [v6ops]: [Recommendations for IPv6 Testing of Applications](https://datatracker.ietf.org/doc/draft-ietf-v6ops-ipv6-app-testing/) — This document provides guidance for application developers and
   Software-as-a-Service (SaaS) providers on how to approach testing for
   IPv4-only, Dual-stack (IPv4+IPv6), and IPv6-only scenarios, including
   "IPv6-only-strict" scenarios without any connectivity towards any
   relevant IPv4 endpoint.

   The document also discusses common misconceptions about the degree to
   which Operating Systems and libraries can abstract IPv6 issues away
   and explains common regressions to avoid when deploying IPv6 support.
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
- **draft-jod-cbor-codegen-00** (new-draft, score 0, ignored_after_review) [none]: [Code Generation from the Concise Data Definition Language (CDDL): Authoring Guidance and Open Questions](https://datatracker.ietf.org/doc/draft-jod-cbor-codegen/) — The Concise Data Definition Language (CDDL) was specified to express
   the structure of CBOR and JSON data, principally so that instances
   can be validated against a specification.  It is now starting to be
   used as the source from which encoders and decoders are generated.

   Compilation exercises a specification language in ways that
   validation does not.  This document records three things.  First,
   guidance for CDDL authors on which constructions compile to small,
   fast, one-pass code and which do not.  Second, a description of what
   a code generator has to do with a CDDL specification, and where
   implementation and run-time cost lies.  Third, a set of questions
   where RFC 8610 and its updates say nothing, are under-determined, or
   determine in a way that deployed specifications do not follow, each
   with a motivating example drawn where possible from a published RFC
   or an active Internet-Draft.

   This document is a discussion input.  It creates no requirements on
   implementations and defines no new CDDL syntax.
- **draft-jones-c509-prefix-reproduction-00** (new-draft, score 0, ignored_after_review) [none]: [Offline Reproduction of a C509 Certificate Prefix](https://datatracker.ietf.org/doc/draft-jones-c509-prefix-reproduction/) — This individual Internet-Draft reproduces the first 42 octets of a
   published synthetic C509 certificate.  It documents the semantic
   inputs, encoding procedure, comparison boundary, and limits of a
   field-level interoperability result.
- **draft-jones-detached-evidence-comparison-00** (new-draft, score 0, ignored_after_review) [none]: [Reproducible Comparison Findings for Detached Evidence Handoffs](https://datatracker.ietf.org/doc/draft-jones-detached-evidence-comparison/) — This document describes a method for comparing typed claims extracted
   from separately identified artifacts after detached delivery.  It
   defines a bounded example profile with test vectors.  Findings
   distinguish integrity, comparability, agreement, and institutional
   disposition.
- **draft-jones-fiscal-sponsorship-evidence-01** (new-draft, score 0, ignored_after_review) [none]: [Real-World Fiscal Sponsorship Evidence: An Offline Verification Implementation](https://datatracker.ietf.org/doc/draft-jones-fiscal-sponsorship-evidence/) — This document describes an offline evidence verifier implemented
   against a real grant application workflow.  It models submission
   receipt, a funding decision, and a later fiscal sponsorship review as
   three distinct evidence events.  A public synthetic fixture
   demonstrates the same byte commitment and Merkle proof operations
   without exposing the underlying correspondence.  The implementation
   is retrospective.
- **draft-jones-outerprise-paper-api-01** (new-draft, score 0, ignored_after_review) [none]: [Paper API: Detached Binding of Printed Evidence to a Digital Source](https://datatracker.ietf.org/doc/draft-jones-outerprise-paper-api/) — This document specifies two machine-readable markings for a printed
   evidence package, a relationship reference and an assertion about the
   exact digital source.  A relying party can verify an authorized
   signature and source digest offline.  The profile describes the
   limits of verification when the relying party has only paper.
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
- **draft-lihawi-ancp-protocol-access-extension-15** (new-draft, score 0, ignored_after_review) [none]: [Access Extensions for the Access Node Control Protocol (ANCP)](https://datatracker.ietf.org/doc/draft-lihawi-ancp-protocol-access-extension/) — This document specifies extensions to the Access Node Control
   Protocol (ANCP), defined in RFC 6320, to support Passive Optical
   Networks (PON) and evolving DSL technologies such as G.fast.  It
   updates RFC 6320 by generalizing existing terminology and
   capabilities beyond DSL, specifying the format of the Port Up and
   Port Down messages for PON, and defining new Type-Length-Value (TLV)
   attributes.  It also updates the guidance for assigning ANCP TLV
   Types.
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
- **draft-morrison-ywing-00** (new-draft, score 0, ignored_after_review) [none]: [Y-Wing: A Three-Family Hybrid Sealed Box](https://datatracker.ietf.org/doc/draft-morrison-ywing/) — Data encrypted today can be recorded today and decrypted once any
   algorithm protecting it is broken.  Some data must stay secret for
   longer than anyone can vouch for a single family of mathematics.

   This document specifies Y-Wing, a sealed box that encrypts one
   message to one recipient under three key encapsulations from three
   unrelated families at once: X25519 (elliptic curves), ML-KEM-1024
   (module lattices) and Classic McEliece mceliece6688128 (binary Goppa
   codes).  The three shared secrets, every ciphertext and every public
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
- **draft-padayachi-suit-audit-00** (new-draft, score 0, ignored_after_review) [none]: [suit.audit.v1: Forward-Secure Tamper-Evident Hash-Chain Format for Privileged Execution Logs](https://datatracker.ietf.org/doc/draft-padayachi-suit-audit/) — This document specifies suit.audit.v1, a deterministic, forward-
   secure, append-only cryptographic hash-chain format for recording
   privileged operating system and application administrative
   executions.  By binding each privileged invocation record to the
   cryptographic digest of its predecessor using Canonical JSON (RFC
   8785), SHA-256, and Ed25519 signatures (RFC 8032), suit.audit.v1
   enables offline mathematical verification of log integrity and
   truncation detection without requiring proprietary cloud telemetry
   services.
- **draft-premont-lamps-drl-stapling-01** (new-draft, score 0, ignored_after_review) [none]: [TLS Extension for Distributed Revocation Ledger (DRL) Stapling using a Sparse Merkle Tree](https://datatracker.ietf.org/doc/draft-premont-lamps-drl-stapling/) — This document specifies DRL Stapling, a certificate revocation
   mechanism for TLS 1.3.  A consortium of Certificate Authorities (CAs)
   maintains a Distributed Revocation Ledger (DRL) whose state is a
   Sparse Merkle Tree, in which only revoked certificates, and issuers
   that commit to publishing their revocations, occupy non-default
   leaves; at every epoch, at least M of the N members sign the tree
   root.  A TLS server staples, in a new "drl_status" extension, a
   signed tree head and one audit path per certificate of its chain, so
   that the client verifies the revocation status locally, without any
   outbound query and without registration of valid certificates.
- **draft-preussmattsson-tls-mlkem1024-x448-02** (new-draft, score 0, ignored_after_review) [none]: [Post-Quantum Hybrid ML-KEM-1024/X448 Key Agreement for TLS 1.3](https://datatracker.ietf.org/doc/draft-preussmattsson-tls-mlkem1024-x448/) — This document defines a post-quantum/traditional hybrid key exchange
   algorithm for TLS 1.3 that combines ML-KEM-1024 with X448:
   MLKEM1024X448.  The algorithm provides a hybrid key exchange option
   targeting a higher security level than X25519MLKEM768, matching the
   security level of AES-256 and ChaCha20.  A large security margin can
   protect against future cryptanalytic advances, misuse, and
   implementation errors.  Compared with P-curves offering a similar
   security level, X448 is significantly faster and provides greater
   implementation robustness.  A FIPS-validated implementation of
   MLKEM1024X448 ensures that the ML-KEM-1024 component is FIPS-
   validated.  The algorithm defined in this document is intended for
   use with TLS 1.3, DTLS 1.3, and QUIC and follows the general hybrid
   key exchange construction defined for TLS 1.3.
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
- **draft-salih-spring-srv6-inter-domain-sids-09** (new-draft, score 0, ignored_after_review) [none]: [SRv6 inter-domain mapping SIDs](https://datatracker.ietf.org/doc/draft-salih-spring-srv6-inter-domain-sids/) — This document describes three new SRv6 end-point behaviors, called
   END.REPLACE, END.REPLACEB6 and END.DXE6.  These behaviors are used in
   distributed inter-domain solutions and are normally executed on
   border routers.  They also can be used to provide multiple intent-
   based paths across these domains.
- **draft-saxena-pqclink-00** (new-draft, score 0, ignored_after_review) [none]: [pqclink: A Hybrid Post-Quantum Authenticated Key Exchange and Encapsulation for Layer 2 Link Encryptors](https://datatracker.ietf.org/doc/draft-saxena-pqclink/) — This document specifies pqclink, a protocol for protecting point-to-
   point Ethernet circuits against both classical and quantum-capable
   adversaries. pqclink is designed to be inserted next to an existing
   bulk link encryptor, or to replace one, on a transparent Layer 2
   service.  It needs no IP address on either port.  Two devices
   authenticate each other with ML-DSA-87 against pinned public keys and
   establish keys with a hybrid of X25519 and ML-KEM-1024.  Each session
   has forward secrecy, keys are confirmed explicitly, and the whole
   transcript, including the negotiated cipher, is bound into the keys.
   Ethernet frames are then carried in authenticated and encrypted
   pqclink frames with a dedicated EtherType.  The data-plane cipher is
   negotiated in every handshake and can be changed on a running link
   without frame loss.  The protocol fails closed: the protected port is
   held down whenever the link is not verified.
- **draft-sergeev-wexp-coverage-01** (new-draft, score 0, ignored_after_review) [none]: [WEXP Coverage: Claims, Evidence, and Evaluation](https://datatracker.ietf.org/doc/draft-sergeev-wexp-coverage/) — An authentic receipt for an action does not establish that every
   action in a declared scope has a receipt.  This document specifies a
   carrier-neutral contract for evaluating and reporting bounded claims
   about action-record creation, delivery, source coverage, supplied-
   record correspondence, and the absence of actions.  Results identify
   the exact scope and cutoffs of each claim, its supporting evidence,
   accepted assumptions, counterexamples, and unresolved conditions.
   The document defines inference and reporting requirements,
   requirements for deployment bindings, and a concrete deployment
   profile.  Coverage results are separate from Witnessed Execution
   Protocol (WEXP) Core appraisals and do not change their semantics.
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
- **draft-smn-idr-inter-domain-ibgp-11** (new-draft, score 0, ignored_after_review) [none]: [Interconnecting domains with IBGP](https://datatracker.ietf.org/doc/draft-smn-idr-inter-domain-ibgp/) — This document describes the building of Inter-domain L3VPN
   architecture with internal BGP, applying the multi-domain options
   specified in BGP/MPLS IP Virtual Private Networks (VPNs) within a
   single Autonomous System, where route reflectors set the NEXT_HOP
   attribute to self as described in BGP Route Reflector with Next Hop
   Self.
- **draft-suresh-webbotauth-verification-outcome-02** (new-draft, score 0, ignored_after_review) [none]: [Reporting Web Bot Auth Verification Outcomes](https://datatracker.ietf.org/doc/draft-suresh-webbotauth-verification-outcome/) — Web Bot Auth lets automated HTTP clients sign requests with HTTP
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
- **draft-thierry-cap-uris-00** (new-draft, score 0, ignored_after_review) [none]: [Capability URIs and IRIs](https://datatracker.ietf.org/doc/draft-thierry-cap-uris/) — This specification describes several URI schemes to safely embed
   capabilities within URIs.
- **draft-tishkin-api-key-rotation-00** (new-draft, score 0, ignored_after_review) [none]: [API Key Rotation](https://datatracker.ietf.org/doc/draft-tishkin-api-key-rotation/) — This document defines a well-known URI for discovering API key
   rotation and status endpoints, and the requests used to rotate an API
   key and retrieve its status.
- **draft-tokita-ntp-era-handling-00** (new-draft, score 0, ignored_after_review) [none]: [NTP Era Estimation and the 2036 Rollover: Guidance for Implementers and Operators](https://datatracker.ietf.org/doc/draft-tokita-ntp-era-handling/) — The Network Time Protocol (NTP) timestamp format carries a 32-bit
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
- **draft-xiao-fann-fast-cnp-02** (new-draft, score 0, ignored_after_review) [none]: [Fast Congestion Notification Packet (CNP) in RoCEv2 Networks](https://datatracker.ietf.org/doc/draft-xiao-fann-fast-cnp/) — This document describes a Remote Direct Memory Access (RDMA) over
   Converged Ethernet version 2 (RoCEv2) congestion control mechanism,
   known as Fast Congestion Notification Packet (Fast CNP).  By
   extending the RoCEv2 CNP, Fast CNP can be sent by the switch directly
   to the sender, advising the sender to reduce the transmission rate at
   which it sends the flow of RoCEv2 data traffic.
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
- **draft-zhu-bess-vpws-srv6-evolution-00** (new-draft, score 0, ignored_after_review) [none]: [Seamless Evolution of L2VPN VPWS to EVPN-VPWS over SRv6](https://datatracker.ietf.org/doc/draft-zhu-bess-vpws-srv6-evolution/) — This document specifies a solution for seamlessly evolving existing
   L2VPN Virtual Private Wire Service (VPWS) to EVPN-VPWS carried over
   SRv6.  The solution allows EVPN and L2VPN services to coexist in the
   same Point-to-Point (P2P) VPN instance and supports segment-by-
   segment evolution to EVPN-VPWS over SRv6 in Multi-Segment Pseudowire
   (MSPW) scenarios.  Three key elements are introduced: (1) when EVPN-
   VPWS and L2VPN VPWS paths coexist on the same Attachment Circuit
   (AC), the EVPN-VPWS path is preferred according to the operator's
   local policy, the switchover is performed in a make-before-break
   fashion to minimize packet loss, and fallback to the L2VPN VPWS path
   is supported; (2) an explicit association mechanism between the EVPN-
   VPWS path and the L2VPN VPWS PW is specified: a Composite PE carries
   its local L2VPN PW information (the LDP peer address, PW ID, and PW
   type) in the Ethernet A-D per EVI route, so that the receiving PE can
   identify and verify the associated L2VPN PW and perform the
   association switchover even when the two paths terminate on different
   remote PEs in multi-homed scenarios; (3) a new SRv6 endpoint
   behavior, End.DX2PW, is defined for the Gateway PE in MSPW scenarios.
   End.DX2PW decouples the re-encapsulation for the next tunnel segment
   from the SID, so that evolving the subsequent segment from MPLS to
   SRv6 does not require re-allocating a new SID.  With this solution,
   service providers can seamlessly migrate existing L2VPN VPWS networks
   to EVPN-VPWS over SRv6.

## Errors / fetch failures

_None._
