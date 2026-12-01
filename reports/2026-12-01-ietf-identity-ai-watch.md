# IETF Identity + AI Standards Watch

Date: 2026-12-01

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
- **draft-chen-oauth-agent-intent-token-03** (new-draft, score 26, authorization) [none]: [The Intent Token - A Credential for Delegated User Intent](https://datatracker.ietf.org/doc/draft-chen-oauth-agent-intent-token/) — Autonomous Artificial Intelligence (AI) agents translate high-level,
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
- **draft-durga-pquip-pqc-agentic-delegation-02** (new-draft, score 22, agent_identity) [none]: [Post-Quantum Hybrid Cryptographic Delegation Chains and Merkle-Aggregated Execution Receipts for Autonomous AI Agents](https://datatracker.ietf.org/doc/draft-durga-pquip-pqc-agentic-delegation/) — Autonomous AI agent ecosystems rely on multi-hop cryptographic
   delegation chains and signed execution traces (currently built on
   Ed25519, ECDSA P-256, and RSA-PSS) to enforce least-privilege tool
   invocations across Model Context Protocol (MCP) and Agent-to-Agent
   (A2A) boundaries, and to preserve long-term non-repudiation for
   regulatory audit logs.  This architecture faces two vulnerabilities
   in the Post-Quantum transition: (1) "Harvest-Now, Forge-and-
   Repudiate-Later" (HNFRL) attacks, wherein Cryptographically Relevant
   Quantum Computers (CRQCs) running Shor's algorithm retroactively
   forge or repudiate historical classical signatures on compliance
   traces once historical public keys are compromised; and (2) "Lattice
   Signature-Bloat Amplification," wherein naively carrying inline
   3,309-byte ML-DSA-65 ([FIPS204]) signatures and 1,952-byte public
   keys across a 10-hop sub-agent chain inflates raw cryptographic
   material from 960 bytes to 52,610 bytes (over 70 KB when Base64url-
   encoded inside JSON-RPC headers), exceeding typical 8 KB to 16 KB
   HTTP/2 header limits.

   This document specifies a deterministic Post-Quantum Agentic
   Delegation and Trace Receipt profile ("PQ-Agentic").  It defines a
   two-tier cryptographic architecture built strictly from published
   IETF and NIST standards: (a) a Hot-Path Hybrid Delegation Envelope
   combining classical Ed25519 ([RFC8032]) with pure ML-DSA-65
   ([FIPS204]) over a single domain-separated RFC 8785 JSON
   Canonicalization Scheme (JCS) transcript, replacing per-call inline
   re-transmission of prior delegators' 5,261-byte ML-DSA-65 public keys
   and signatures with 32-byte SHAKE256 digests of cached, hybrid-signed
   SessionGrants; and (b) a Cold-Path Archival Profile that registers
   Tier-1 execution receipts and SessionGrants as [RFC9943] SCITT Signed
   Statements with [RFC9942] COSE Receipts and dual post-quantum epoch
   checkpoints sealed with stateless hash-based SLH-DSA-SHAKE-192s /
   SLH-DSA-SHAKE-256s ([FIPS205]) and ML-DSA-87 ([FIPS204]).  Complete
   multi-implementation conformance test vectors are provided.
- **draft-elekula-rats-model-loading-binding-01** (new-draft, score 22, trust_infrastructure) [none]: [Attestation of AI Inference Model Admission and Runtime Binding Using RATS](https://datatracker.ietf.org/doc/draft-elekula-rats-model-loading-binding/) — AI inference execution depends on the relationship between model
   artifacts, transformations applied to those artifacts, model-loading
   mechanisms, inference runtimes, and execution hardware. Evidence that
   independently identifies a model artifact and an inference runtime
   does not establish that the identified artifact was admitted into the
   identified runtime. This distinction becomes material when model
   artifacts are decompressed, quantized, compiled, sharded, combined
   with adapters, transferred to accelerators, or dynamically replaced
   before or during execution.

   This document defines Model Admission Binding (MAB) as an
   attestation-oriented relationship between an identified model
   artifact set, its transformation history, a model-loading event, an
   identified inference-runtime instance, and the execution domain into
   which the resulting representation is admitted.

   The document applies the Remote ATtestation procedureS (RATS)
   architecture defined in RFC 9334 and examines the use of Entity
   Attestation Tokens (EAT) and the measured-component information model
   defined in RFC 9711 and RFC 10013. It identifies the measurement and
   provenance requirements necessary to establish model admission,
   distinguishes source-artifact identity from the identity of the
   representation actually consumed by a runtime, and defines the
   conditions under which a Verifier can appraise the resulting
   relationship.

   Model Admission Binding is an information and assurance concept. This
   document does not define a new RATS role, attestation protocol, EAT
   serialization, registered Claim, Evidence conveyance protocol, or
   appraisal-policy language. It identifies how existing RATS mechanisms
   can represent and appraise a model-to-runtime relationship and
   identifies the implementation requirements that make that
   relationship verifiable.
- **draft-mckenna-webbotauth-collection-attestation-03** (new-draft, score 22, trust_infrastructure) [none]: [Attested Conduct for Anonymous Web Data Collection: Use Cases, Requirements, and a Tiered Model](https://datatracker.ietf.org/doc/draft-mckenna-webbotauth-collection-attestation/) — Anonymous Bot Authentication lets a web site learn that an automated
   client holds a credential from an Anchor whose policies it accepts,
   without learning which client it is.  This document describes web
   data collection use cases that need that property, and what they
   require of the evidence behind an Anchor's endorsement, of what a
   site can verify about conduct it cannot attribute, and of what a
   buyer of collected data needs to see.  It proposes a tiered model.
   Collectors register signed statements of their own conduct in a SCITT
   Transparency Service; the site, its security intermediary, or a
   network intermediary may corroborate them; and a Certifier may
   appraise them, giving an Anchor evidence for issuing endorsements.
   Coarse attributes about the data's eventual recipient could let a
   site restrict use by category of recipient without learning who the
   recipient is.
- **draft-gruszka-audit-decision-receipts-12** (new-draft, score 20, trust_infrastructure) [none]: [Decision Receipts for Approvals, Declined Actions and Executed Actions in Agent Audit Records](https://datatracker.ietf.org/doc/draft-gruszka-audit-decision-receipts/) — The architecture for auditing agent delegation and interactions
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
- **draft-malhotra-scitt-oar-01** (new-draft, score 20, authorization) [none]: [Open Action Record (OAR): Authority, Approval and Outcome Evidence for AI Agent Actions](https://datatracker.ietf.org/doc/draft-malhotra-scitt-oar/) — Several profiles record what an AI agent was asked to do, and the
   decision taken, as signed statements registered with a transparency
   service.  Protocols for agent identity and delegated authorization
   say whether an agent may ask.  After an incident or in a dispute,
   three further questions decide the case: were the authorizations the
   action relied on still valid when it committed, did a named person
   approve this exact action, and did the action change the system of
   record as recorded?

   This document defines evidence that any agent action profile can add
   to answer them: an authority set that binds the digests of the
   outside authorizations an action relied on to that one action, with a
   re-check recorded at the moment it commits; an approval binding that
   ties a person's confirmation, by a passkey or an outside approval
   service, to the exact action and to what the person was shown; salted
   commitments to the affected state before and after execution; an
   outcome confirmation made by reading the system of record; and three
   outcome classes a relying party can act on.  Values are hidden behind
   salted commitments and can be disclosed field by field.  It also
   states how a verifier obtains the keys and times used to check
   signatures, so that neither comes from the signer.  The constructions
   are implemented in the Open Action Record (OAR) format, with three
   verifiers that agree on published test vectors.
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
- **draft-stafordtituss-agentic-mandate-evidence-02** (new-draft, score 18, adjacent_watchlist) [none]: [Continuity Evaluation of Agent Delegation Records](https://datatracker.ietf.org/doc/draft-stafordtituss-agentic-mandate-evidence/) — The AUDIT architecture defines records that capture the user's
   intent, delegation, authorization state, and the actions that agents
   take across trust boundaries.  Records alone don't answer the
   question an auditor, an operator, or a relying party asks next: did
   what was executed stay within the authority the user delegated?

   This document defines a deterministic, three-valued evaluation over
   such records.  The outcomes are preserved, violated, and unresolved.
   A violated outcome names the invariant that was broken and the party
   whose own signed record departed from authority first.  An unresolved
   outcome names the evidence that is missing; missing evidence is never
   treated as success.  The document also defines the claim model the
   evaluation needs, the roles permitted to sign each record, a signed
   statement of what a call did or did not execute, a portable verdict
   record, a mapping onto the AUDIT record types, and interoperable test
   vectors.  It is derived from the Agentic Mandate Evidence Protocol
   (AMEP).
- **draft-uppalapati-wimse-pq-agent-identity-02** (new-draft, score 18, core_identity) [none]: [Post-Quantum Requirements for Software and AI Agent Identity](https://datatracker.ietf.org/doc/draft-uppalapati-wimse-pq-agent-identity/) — A delegation record retained as evidence must remain verifiable long
   after the key that signed it is retired.  A signature of any
   algorithm establishes who signed, not when, so such a record needs
   anchoring in trusted time, renewed before the algorithms protecting
   it weaken.  That is long-settled practice for archived signatures.
   It is rarely required for agent delegation, and where it is, the
   anchor is not itself required to be post-quantum.  An anchor is only
   as good as the protection behind it, and an RFC 3161 timestamp is
   itself a signature: an adversary holding a cryptanalytically relevant
   quantum computer can mint one bearing any date it chooses.  Because
   such a machine may be built without announcement, anchoring must
   become post-quantum anchoring by a stated transition date, and be
   applied early, so that the only assumption left about when such a
   machine appeared is that none existed before a record was first
   anchored that way.  The earlier that date, the weaker the assumption,
   which makes choosing it a security decision and not only a scheduling
   one.

   This document states requirements that software and AI agent identity
   mechanisms should satisfy in order to remain sound across the
   transition, and identifies four that no such mechanism yet imposes on
   delegation credentials in general.  The algorithms binding each hop
   of a delegation chain to its trust anchor must be visible to a
   verifier and retained with any record kept as evidence; where a
   signing key is fetched from a key set over TLS, as OAuth deployments
   commonly do, that binding is rarely recorded and no mechanism for
   agent delegation requires it to be, so in practice it is absent.
   Trust anchors must migrate before the credentials issued under them.
   Every retained record must be anchored, that anchoring must become
   post-quantum anchoring from a stated transition date and be
   maintained by renewal, and credentials of any type kept as evidence
   must be signed post-quantum from that same date.  Delegation chains
   also propagate the weakest algorithm in the chain, and routinely
   cross organizational boundaries where no common trust anchor policy
   can be assumed.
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
- **draft-mih-scitt-agent-action-capsule-06** (new-draft, score 17, trust_infrastructure) [none]: [An Agent Action Capsule Profile for SCITT](https://datatracker.ietf.org/doc/draft-mih-scitt-agent-action-capsule/) — This document defines a SCITT statement profile for recording what an
   AI agent did: the Agent Action Capsule.  A Capsule is a digest-
   committed record of one agent action carrying its verdict-level
   disposition (executed, blocked, denied, errored, timed out), the
   deterministic constraints that were evaluated, the effect that was
   committed together with a confirmed-effect binding that distinguishes
   a dispatched attempt from an observed result, and an honest human-in-
   the-loop flag.  Capsules are identified independently of signing and
   MAY be authenticated by one or more COSE_Sign1 Producer Envelopes.
   Its Capsule ID can separately be made transparent by registration in
   a SCITT Transparency Service.  A Capsule is recorded on every
   verdict, including refusals: a blocked or denied Capsule is the
   auditor-grade evidence that a gate worked.
- **draft-cea-list-vaultys-oauth-agent-deleg-reqs-gaps-00** (new-draft, score 16, authorization) [none]: [Delegation for Agentic AI in OAuth-Based Architectures: Requirements and Gap Analysis](https://datatracker.ietf.org/doc/draft-cea-list-vaultys-oauth-agent-deleg-reqs-gaps/) — The OAuth 2.0 authorization framework and its associated
   specifications define mechanisms for delegating authority from a
   resource owner to a client acting on its behalf.  These mechanisms
   are designed mainly for a single-principal, single-hop model in which
   a human authorizes a client at authorization time (the client
   credentials grant, in which a client acts on its own behalf, is the
   exception).  Agentic AI systems introduce a fundamentally different
   operational context: autonomous software agents that execute multi-
   hop delegation chains, propagate constrained authority across
   organizational boundaries, and perform consequential actions without
   continuous human involvement.  This document analyzes the normative
   gaps between the requirements for secure delegation in Agentic AI
   systems and the coverage provided by the existing published OAuth 2.0
   RFC corpus.  Fifteen requirements decomposed into 111 sub-
   requirements are evaluated against 41 mechanisms, including 18
   published RFCs, 11 Internet-Drafts, and 12 informative prior-art and
   non-IETF specifications.  The analysis identifies 48 sub-requirements
   (43%) for which no published RFC provides normative coverage, and no
   sub-requirement that remains unaddressed by every evaluated
   mechanism; for 15 of these 48 gaps, no evaluated Internet-Draft is
   credited with complete coverage.  This document does not define new
   protocol mechanisms.  Its output defines the normative gaps that a
   companion solution specification must address to extend the OAuth 2.0
   framework to support secure, accountable, and interoperable
   delegation in Agentic AI deployments.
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
- **draft-elekula-rats-pqc-attestation-01** (new-draft, score 15, trust_infrastructure) [none]: [Post-Quantum Cryptographic Considerations for RATS Evidence and Attestation Results](https://datatracker.ietf.org/doc/draft-elekula-rats-pqc-attestation/) — The Remote ATtestation procedureS (RATS) architecture defines
   Evidence, Endorsements, Reference Values, and Attestation Results
   as distinct conceptual artifacts used by Attesters, Verifiers,
   Endorsers, and Relying Parties.  The transition to post-quantum
   cryptography (PQC) raises questions about the protection,
   validation, transport, transformation, and retention of these
   artifacts.

   This document examines post-quantum cryptographic considerations
   across the lifecycle of RATS artifacts.  It distinguishes
   post-quantum key establishment from artifact authentication and
   considers the security properties that must be evaluated
   independently: integrity, origin, signer authority, freshness,
   session context, provenance, appraisal, and authorization.

   The document introduces three analytical constructs: the
   Artifact Protection Matrix, the Provenance Continuity Chain,
   and the Cryptographic Transition Assessment.  These constructs
   provide a structured way to identify artifact-specific
   protection requirements, evaluate transformations, and preserve
   the information needed for later cryptographic verification.

   The analysis also addresses algorithm selection, cryptographic
   agility, artifact size, bounded processing, transport
   considerations, replay resistance, long-term verifiability,
   interoperability, testing, and privacy.

   This document does not define a new cryptographic algorithm,
   RATS message, token format, transport protocol, TLS extension,
   key-establishment mechanism, or appraisal-policy language.
   It provides security analysis and implementation guidance
   within the existing RATS architecture and established
   cryptographic standards.
- **draft-jones-scitt-pain-point-resolutions-00** (new-draft, score 15, verifiable_claims) [none]: [Resolution of SCITT and W3C Verification Ambiguities via Detached Evidence Profiles](https://datatracker.ietf.org/doc/draft-jones-scitt-pain-point-resolutions/) — RFC 9942 (COSE Receipts), RFC 9943 (the SCITT architecture), and the
   W3C Verifiable Credentials Data Model v2.0 provide the foundational
   architecture for transparent, verifiable statements.  Operational
   ambiguities remain in receipt verification, statement identity,
   status freshness, and the boundary between what a receipt proves and
   what a relying party must establish separately.  This document maps
   fifteen documented pain points to constructions in four individual
   Internet-Drafts (a dual-receipt profile, a detached evidence handoffs
   model, a reproducible-review method, and a handshake profile).  Where
   none of those drafts applies, it either proposes a construction or
   names the existing external mechanism, and for every pain point it
   states which case applies and what gap remains.  Delivery is
   detached: no API integration, standing connection, or middleware is
   required.  This document does not amend RFC 9942, RFC 9943, or any
   W3C Recommendation.  All test vectors are synthetic.
- **draft-kanojia-creduent-agent-uri-02** (new-draft, score 15, core_identity) [none]: [The 'creduent' Uniform Resource Identifier (URI) Scheme and Cryptographic Attestation Protocol](https://datatracker.ietf.org/doc/draft-kanojia-creduent-agent-uri/) — This document specifies the 'creduent' Uniform Resource Identifier
   (URI) scheme and its associated cryptographic attestation protocol.
   The 'creduent' scheme defines a transport-agnostic, cryptographically
   verifiable addressing layer for identifying autonomous software
   agents, binding domain ownership via DNSSEC TXT records, resolving
   agent identity documents via deterministic HTTPS well-known paths,
   and validating attenuated capability delegation tokens with Proof-of-
   Possession.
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
- **draft-yu-agent-identifier-rdap-01** (new-draft, score 14, core_identity) [none]: [An RDAP Profile for Agent Identifier Registration Data](https://datatracker.ietf.org/doc/draft-yu-agent-identifier-rdap/) — AI agents may need stable identifiers that are independent from their
   current network locations.  In agent deployments, an Agent identifier
   may be associated with IPv6 locators, IPv6 prefixes, Agent Gateways,
   public key references, policy references, lifecycle state, and
   revocation status.  Applications, gateways, controllers, and
   operators need a trusted way to query this registration data.

   This document defines an RDAP profile for querying Agent identifier
   registration data.  The profile reuses the Registration Data Access
   Protocol (RDAP) query model and JSON response format, and defines an
   RDAP object class and extension members for Agent identifiers, IPv6
   locator bindings, Agent Gateway bindings, and related operational
   metadata.

   This document does not define a new agent discovery protocol, a new
   agent interaction protocol, or a new authentication mechanism.  It
   defines a registration data access profile that can be used by agent
   deployments and by other agent-related systems that need trusted
   Agent identifier metadata.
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
- **draft-gruszka-scitt-statement-identification-05** (new-draft, score 13, trust_infrastructure) [none]: [Requirements and Test Cases for Identifying SCITT Signed Statements](https://datatracker.ietf.org/doc/draft-gruszka-scitt-statement-identification/) — This document describes proposed requirements and test cases for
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
- **draft-mih-agent-evidence-layer-01** (new-draft, score 13, trust_infrastructure) [none]: [Evidence Layer](https://datatracker.ietf.org/doc/draft-mih-agent-evidence-layer/) — This document defines the evidence layer: the conformance
   requirements for a local evidence store that records evidence and the
   relationships between records, keeps digests committed while payloads
   are separately referenced, and preserves how each record came to be
   known well enough that a later reader can tell an observation from a
   claim.  This document defines the record model, typed links between
   records, disclosure and retention semantics, the three classes of
   index a store may maintain, and the minimum interface any commitment
   substrate must supply for a store to conform to this layer.  It
   exists so that a request for evidence can be answered honestly from
   what a store actually holds, and so that an evidence bundle assembled
   in response is assembled from committed material rather than
   assembled and then made to look committed.  Conformance to this layer
   MUST NOT require any particular implementation or commitment
   substrate: a Checkpointed Local Log is one conforming profile;
   registration with a SCITT Transparency Service is another; any other
   append-only transparency log, or an implementer's own authenticated
   log, also qualifies.  This document defines neither evidence
   sufficiency policy, request routing, settlement, nor any specific
   host-identity, signing, payload-storage, or replication mechanism.
- **draft-rosario-http6-authority-continuity-00** (new-draft, score 12, authorization) [none]: [HTTP6 Authority Continuity from Human Approval to Resource Commitment](https://datatracker.ietf.org/doc/draft-rosario-http6-authority-continuity/) — A person can authorize an autonomous artificial intelligence (AI)
   agent to delegate a task that another organization completes.  At the
   point of execution, the resource owner needs to know which authority
   survives delegation, which running instance is exercising it, and
   whether the requested effect has already occurred.  This document
   proposes an architecture for carrying that evidence across
   administrative boundaries.  An admission receipt records the human
   decision.  Each child receives a grant, bounded by its parent's
   authority, that is tied to its own running instance.  A state ledger
   coordinates revocation, shared allowances, and recovery.  The
   resource enforces its own policy and returns evidence of the effect
   it committed.  An initial profile uses existing HTTPS mechanisms.  A
   two-domain demonstration defines how independent implementations can
   test these properties when a reply is lost or an older backup is
   restored.
- **draft-rosario-http6-problem-statement-00** (new-draft, score 12, adjacent_watchlist) [none]: [Hereditary Authorization and Runtime-Bound Application Channels: Problem Statement and Requirements](https://datatracker.ietf.org/doc/draft-rosario-http6-problem-statement/) — Existing Internet security mechanisms authenticate communication
   endpoints, human principals, and software workloads.  However,
   independent implementations do not necessarily share a common
   representation of the relationship between an originating
   authorization, subsequent workload generations, delegated
   permissions, and resulting application effects across administrative
   boundaries.  This document investigates whether additional
   interoperability conventions are needed to preserve and enforce that
   relationship.

   The proposed model establishes a bounded root of authority through an
   originating authorization.  Descendant workloads operate under
   independently identifiable, revocable, non-expanding grants.
   Application exchanges associate requests and responses with their
   execution principals, authorization lineage, policy context,
   operation identifiers, and replay-protection state.  Protected
   resources retain final authority over their data and effects.

   This document identifies the interoperability problem, trust
   boundaries, security objectives, and unresolved architectural
   decisions.  It distinguishes requirements for future profiles from
   behavior described for the experimental review profile http6-rw-
   review-1.0.  It does not establish the necessity of a new transport,
   select a production cryptographic construction, or claim
   independently reproduced security or interoperability results.

   HTTP6 is a project designation, not an assigned HTTP version, ALPN
   identifier, URI scheme, or service port.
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
- **draft-intra-handshake-fail-67** (new-draft, score 11, trust_infrastructure) [none]: [Early Attestation Considered Very Harmful (CVE-2026-100833, CVE-2026-100835,CVE-2026-108265, CVE-2026-108266, CVE-2026-108267, CVE-2026-108268, CVE-2026-108269, CVE-2026-92701, CVE-2026-92702, CVE-2026-108362, CVE-2026-33697, CVE-2026-108361 and others)](https://datatracker.ietf.org/doc/draft-intra-handshake-fail/) — As presented in [EarlyAttestationTschuess] (EAT), all major early
   attestation implementations have declared end of life of early
   attestation, because of our responsibly disclosed vulnerabilities.
   Privasys declared end of life (https://github.com/Privasys/go/
   commit/91195564d435a374e45d485d39edbc6cf8235901) of early attestation
   in *Go*, archived the early attestation repo on 04.09, and moved to
   standard (post-handshake) attestation.  Privasys declared end of life
   (https://github.com/Privasys/rustls/commit/
   c39f7107dffd710c5087b1885a71b4bb8ff2de31) of early attestation in
   *rustls*, archived the early attestation repo on 04.09, and moved to
   standard attestation.  Cocos AI declared end of life
   (https://github.com/ultravioletrs/cocos/releases/tag/v0.9.0) of early
   attestation, and moved to standard attestation.  CCC Attestation SIG
   declared end of life (https://github.com/CCC-Attestation/attested-
   tls-poc/pull/60) of early attestation, and archived the repo on
   22.07.  Moreover, authors of [I-D.fossati-tls-attestation-10] have
   withdrawn their vulnerable draft
   (https://mailarchive.ietf.org/arch/msg/
   i-d-announce/4QeQmyBwZpZ69MRry4wGzkGyU0o/) because of our discovered
   vulnerabilities.  Finally, [I-D.ritz-seat-facts] has been archived.
   This draft aims to provide technical details of these
   vulnerabilities.  Vulnerabilities include [CVE-2026-100833] of CVSS
   9.6, [CVE-2026-108265] of CVSS 9.1, [CVE-2026-108266] of CVSS 9.1,
   [CVE-2026-108267] of CVSS 9.1, [CVE-2026-108268] of CVSS 9.1,
   [CVE-2026-108269] of CVSS 9.1, [CVE-2026-100835] of CVSS 9.1,
   [CVE-2026-92701] of CVSS 9.1, [CVE-2026-92702] of CVSS 9.1,
   [CVE-2026-108362] of CVSS 9.1, [CVE-2026-119344] of CVSS 9.1,
   [CVE-2026-33697] of CVSS 7.5, [CVE-2026-108361] of CVSS 7.2,
   [CVE-2026-119345] of CVSS 7.2, and 26+ GitHub Security Advisories
   (GHSAs) against early attestation in the process of getting CVE IDs,
   which provide substantial technical evidence of how early
   attestation, such as [I-D.fossati-seat-early-attestation], fails in
   practice, even *without physical access* to the desired machine.
   Moreover, since continuous attestation is generally required
   [CSA-eBPF] [MITRE-Continuous-Attestation], early attestation adds
   *unnecessary complexity*. The results are backed by the research
   [Intra-handshake.fail], [TLS-RA], [EarlyAttestationBleed],
   [EarlyAttestationTschuess] and the artifacts
   [Intra-handshake.fail-repo] in state-of-the-art formal analysis tool,
   ProVerif, under Apache-2.0 license for reproducibility,
   extensibility, and review, and have been acknowledged by the relevant
   stakeholders.  Currently, there is *one CVE of CVSS 9.6, 13 CVEs of
   CVSS 9.1, one CVE of CVSS 8.2, one CVE of CVSS 7.5, two CVEs of CVSS
   7.2, two CVEs of 7.0, and 26+ GHSAs published awaiting CVE IDs
   against the broader early attestation covering all layers of the
   ecosystem up to the application*. The research papers on these are
   currently either under submission or being prepared for submission.
   The artifacts of these papers will be shared with the community under
   Apache-2.0 license for reproducibility, extensibility, and review.
   Based on our work, as noted above, all except two implementations of
   early attestation have been archived, withdrawn, or moved to post-
   handshake attestation.  In our analysis [Intra-handshake.fail-repo],
   [ID-Crisis-repo], and [EarlyAttestationTschuess] (EAT) and based on
   discussions in the CCC Attestation SIG, IETF SEAT WG, IRTF UFMRG,
   IRTF CFRG, and several other forums, the remaining two
   implementations of early attestation -- Edgeless Systems Contrast and
   Meta's AI following withdrawn [I-D.fossati-tls-attestation-10] --
   remain vulnerable due to lack of binding to the underlying
   connection.  We recommend users of these two implementations to
   carefully evaluate their systems and understand the risks.  If you
   are aware of any open-source implementation of early attestation that
   is not yet covered in this draft, please let us know to responsibly
   disclose the vulnerabilities to them.
- **draft-liu-iotops-pqc-dnp-sav5-02** (new-draft, score 11, core_identity) [none]: [Post-Quantum Authentication and Lifecycle Operations for IoT Deployments Using DNP3 SAv5](https://datatracker.ietf.org/doc/draft-liu-iotops-pqc-dnp-sav5/) — This document addresses post-quantum authentication migration for
   Internet of Things (IoT) deployments that already use DNP3 Secure
   Authentication version 5 (SAv5), including fleets of networked
   outstations and industrial gateways with limited local user
   interfaces.  It describes identity provisioning, admission to
   authenticated operation, credential and session replacement, failure
   recovery, quarantine, and retirement under an operator's existing
   authorization policy.

   A cryptographic profile supports these lifecycle operations using an
   ML-KEM-768 and ML-DSA exchange, HKDF-SHA-256 session keys, canonical
   DNP3 application protocol data unit (APDU) encoding, transport
   segmentation, and HMAC-SHA-256 application authentication.  The
   profile does not encrypt DNP3 payloads or replace application control
   authorization.

   This individual submission proposes Standards Track publication and
   requests IOTOPS review of its IoT operational requirements.  The
   appropriate venue for new protocol work requires separate
   determination.  DNP3 object variations and externally allocated
   algorithm identifiers require coordination with the responsible DNP3
   standards authority.  The local experimental selector is limited to
   explicitly configured laboratory use and is not an IEEE or IEC
   assignment.
- **draft-mcguinness-oauth-actor-profile-02** (new-draft, score 11, authorization) [none]: [OAuth Actor Profile for Delegation](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-actor-profile/) — This document defines a common representation of delegated actors in
   OAuth JSON Web Token (JWT) assertion grants, JWT access tokens, and
   Transaction Tokens.  It profiles the act claim defined by OAuth 2.0
   Token Exchange, requires issuer-scoped actor identifiers, and can
   carry the sub_profile claim to classify actor entity types.  It
   specifies token processing, delegation-chain propagation, sender-
   constraint handling, and discovery metadata, so that issuers and
   resource servers in different trust domains interpret delegated
   actors consistently.
- **draft-moore-scitt-ciris-ceg-04** (new-draft, score 11, trust_infrastructure) [none]: [Signed Attestation Rows of the CIRIS Epistemic Grammar and Their Relationship to SCITT](https://datatracker.ietf.org/doc/draft-moore-scitt-ciris-ceg/) — The CIRIS Epistemic Grammar (CEG) records claims between parties as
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
- **draft-morrison-cross-handle-compute-lease-00** (new-draft, score 11, adjacent_watchlist) [none]: [Cross-Handle Compute Lease: Identity-Addressed Bounded Execution Over an Agent-Frame Substrate](https://datatracker.ietf.org/doc/draft-morrison-cross-handle-compute-lease/) — This memo specifies a Cross-Handle Compute Lease: a bounded,
   revocable, turn-metered primitive by which one identity-bound
   principal, addressed by a ~handle, asks for a defined task to run on
   the machine of a different principal, also addressed by a ~handle,
   over an existing agent-frame substrate.  The lease moves general
   computation between identities without opening an inbound network
   path on the host's machine and without exposing a network endpoint to
   the borrower; the address is the identity and the transport is the
   identity-event stream.  The memo specifies four frame kinds for the
   lease lifecycle, a four-rung trust ladder under which one envelope
   serves intra-organisational, cross-organisational, datacentre and
   open-market deployments, an isolation requirement that holds at every
   rung, an identity-inference exclusion invariant that prevents the
   leased computation from performing inference about the host, and a
   turn-metered settlement model in which the lease value passes between
   the two parties unsplit and the protocol operator holds no other
   party's funds.  Sessions between machines held by the same ~handle
   are outside the memo's scope.
- **draft-morrison-outcome-attestation-00** (new-draft, score 11, verifiable_claims) [none]: [Outcome Attestation Without Disclosure: Zero-Knowledge Proof That an Interaction Outcome Occurred Under Non-Disclosure of Method](https://datatracker.ietf.org/doc/draft-morrison-outcome-attestation/) — This memo specifies outcome attestation without disclosure.  One
   party, the prover, produces a verifiable attestation that a defined
   interaction outcome occurred against a consented target, and
   discloses neither the method that produced the outcome nor the input
   data the method consumed.  The attestation is a signed object
   carrying a zero-knowledge proof that an outcome predicate, defined by
   a referee, evaluated true over a private witness, together with the
   public statement the predicate was evaluated against.  A verifier
   learns that the outcome occurred.  It does not learn the technique,
   the payload, or any data category the prover was obliged to keep
   local.  The Compute-Location Gate draft states in its scope boundary
   that it gives no cryptographic proof that a data category was
   excluded from a derivation.  Where the prover committed to the
   derivation's input set before the derivation, this memo lets it show
   that a stated category is absent from that committed set.  The
   signature envelope is COSE or JOSE, and no new signature algorithm is
   introduced.  The subject of an attestation here is the outcome of an
   interaction, where remote attestation covers the state of a platform.
   No new transport is introduced.
- **draft-morrison-signed-policy-conferral-00** (new-draft, score 11, verifiable_claims) [none]: [Signed Policy Conferral and Population Distribution with an Exclusion Proof](https://datatracker.ietf.org/doc/draft-morrison-signed-policy-conferral/) — This memo specifies signed policy conferral, a way to distribute an
   enforceable defensive policy to a population of recipients.  A
   conferral envelope carries a policy artefact that a recipient
   applies, a signature block that needs a quorum of independent
   signers, an exclusion proof that the policy does not carry the
   sensitive method or data it was derived from, and a staged-rollout
   directive that confines the first distribution to a bounded cohort.
   The envelope travels as the payload of a conferral frame kind that
   this memo defines for the identity-keyed fan-out frame of the agent-
   channel fan-out memo, and its signers sign with COSE or JOSE.  It
   introduces no new transport and no new signature format.  The memo
   covers the many-recipient case that the briefing-and-binding envelope
   memo excludes from its scope.  It differs from the Common Security
   Advisory Framework, which standardises advisory documents for a
   recipient to read, by distributing a signed policy for a recipient to
   apply.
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
- **draft-han-a-sfc-architecture-problem-00** (new-draft, score 10, adjacent_watchlist) [none]: [Agent Service Function Chain (A-SFC): Architecture and Problem Statement](https://datatracker.ietf.org/doc/draft-han-a-sfc-architecture-problem/) — Large Language Model (LLM) agents granted write access to tools are
   emerging as a new class of network participants.  Their integrated
   nature of autonomous decision-making and execution introduces
   challenges such as compliance bypass and uncontrolled risks.
   Existing safeguards are mostly application-layer configurable
   policies residing in the same trust plane as the agent, and are
   vulnerable to software defects, unintended invocation paths, and
   bypass via direct connections.  Meanwhile, dynamic branching and
   cross-domain task interactions are pervasive in multi-agent
   collaboration scenarios.  Traditional networks only support flow-
   level quality awareness and cannot provide task-level end-to-end
   traceability, fault localization, and quality assurance.

   This document defines the A-SFC (Agent Service Function Chain)
   architecture, which elevates compliance from a "configurable policy"
   to a "topological fact".  Through SRv6 segment routing, mandatory
   ordered compliance steps are compiled into network forwarding paths;
   packets that skip compliance gates are dropped directly at the
   forwarding plane, without relying on cooperation from the agent side.
   On this basis, this document further introduces a task-level in-situ
   flow telemetry mechanism.  Through three-tier task encoding, it
   achieves layered quality awareness and fault localization at the link
   level, agent level, and task level, supporting end-to-end
   auditability and traceability of multi-agent delegation chains.  This
   document describes the core problems addressed by A-SFC, its overall
   architecture, key technical components, operating mechanisms, and
   typical application scenarios.
- **draft-morrison-cross-surface-canonical-knowledge-00** (new-draft, score 10, core_identity) [none]: [Cross-Surface Canonical Knowledge Integrity: Agent-Verifiable Anti-Cloaking Across Scale-Invariant Serving Surfaces](https://datatracker.ietf.org/doc/draft-morrison-cross-surface-canonical-knowledge/) — Knowledge artefacts such as documentation, policy specifications,
   configuration records and identity assertions are now served across
   two classes of surface at once.  One is rendered for people, such as
   an HTML document or a formatted record view.  The other is read by
   automated agents, such as a plain-text or JSON resource, a Model
   Context Protocol resource, a DNS record, a filesystem object, or a
   kernel-resident data structure.  Independent code paths usually
   produce the two, and no protocol mechanism lets an agent check that
   what it received on its surface matches what a person approved on the
   rendered surface.  Serving infrastructure can deliver different
   content to agents and to people, and neither consumer can detect that
   alone.  This is called cloaking.

   This memo specifies a content-integrity mechanism that applies
   unchanged at every scale.  A publisher emits a Canonical Integrity
   Record: a machine-readable digest of a canonical artefact, computed
   under a declared, versioned normalisation procedure and published at
   a well-known location specific to each surface class.  A consuming
   agent retrieves the artefact from each serving surface, recomputes
   the digest under the same normalisation, checks each result against
   the published record, and emits a structured anti-cloaking verdict.
   The mechanism reuses the HTTP digest fields of RFC 9530 and the well-
   known URI registry of RFC 8615 and extends them across surfaces and
   representations, including a kernel data-structure surface where
   there is no HTTP and no DNS and the check runs in kernel context.
- **draft-morrison-tiptop-disconnected-trust-01** (new-draft, score 10, adjacent_watchlist) [none]: [A Disconnected Trust Model for Networks Without Continuous Connectivity](https://datatracker.ietf.org/doc/draft-morrison-tiptop-disconnected-trust/) — The architecture document for IP in deep space says that security
   designs must tolerate long validation delays and potentially operate
   in a disconnected trust model, and it does not say what that model
   is.  This document defines it.  A disconnected trust model is one in
   which a node makes each trust decision from data it already holds or
   is handed with the request, each item verifiable without asking a
   third party, with a declared limit on how old each kind of held data
   may be.  The document then asks what a node may do alone when it
   cannot reach an authority, and lists the requirements any answer must
   meet.  It leaves short credential lifetime, as the answer to
   revocation without contact, with the documents that already give it.
   On the direction of failure, it adds that an authority check that
   cannot be evaluated fails closed on authority and never on safety.
   It also asks that a node's record of its decisions can outlive the
   node, and that any reason kept with the record be read only on a
   stated claim.  It specifies no protocol and no mechanism.
- **draft-rosario-http6-w1-profile-00** (new-draft, score 10, agent_identity) [none]: [HTTP6 W1 Binding for Autonomous AI Agents](https://datatracker.ietf.org/doc/draft-rosario-http6-w1-profile/) — An autonomous artificial intelligence agent can delegate work, call
   an external tool, and retry an operation after the person who
   authorized it has gone offline.  This document specifies W1, an HTTPS
   binding that lets the tool provider verify which agent is acting, the
   authority it inherited, and the resource effect requested.  Signed
   approval and delegation records carry the human's limits.  A time-
   bounded execution permit reserves a shared allowance.  The provider
   links its response to the request and supplies a receipt for the
   charge it committed.  A companion corpus supplies public test keys,
   exact signed messages, initial states, and expected observations for
   eleven cases.  Independent implementers can exchange these artifacts
   and compare what occurred at the resource.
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
- **draft-svensson-credential-oidc-bridge-03** (new-draft, score 10, verifiable_claims) [none]: [Credential Presentation to OIDC Claims Bridge](https://datatracker.ietf.org/doc/draft-svensson-credential-oidc-bridge/) — This document defines a mechanism for conveying digital credential
   claims via OpenID Connect (OIDC).  It specifies how an OpenID
   Provider (OP) that collects credentials from a wallet can expose
   those claims to Relying Parties as standard OIDC claims, enabling
   existing OIDC deployments to consume digital credentials without
   implementing any wallet-facing presentation protocol.

Discussion Venues

   This note is to be removed before publishing as an RFC.

   Source for this draft and an issue tracker can be found at
   https://github.com/masv3971/rfc_credential_oidc_bridge.
- **draft-yetis-scitt-figure-receipts-00** (new-draft, score 10, trust_infrastructure) [none]: [Figure Statements: A SCITT Profile for Published Figures Given to AI Agents](https://datatracker.ietf.org/doc/draft-yetis-scitt-figure-receipts/) — Profiles of SCITT for AI agents record what an agent did: which tool
   it called, under whose authority, and what bytes came back.  They
   state, correctly, that they do not show whether those bytes were
   true.  This document profiles the layer underneath: a Signed
   Statement, issued by the publisher of a figure, that binds the figure
   to its source, period and population, and that is superseded when the
   publisher corrects the figure or when the original source prints a
   different value in a later edition.  It also defines a short token
   that travels with the figure through tool results and prose, so that
   a later reader can find the statement and learn whether the figure is
   still the one published.

   The profile makes a narrow claim.  It shows that a figure is the one
   a named publisher published, from a named source, and whether it has
   changed since.  It does not show that the figure is correct.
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
- **draft-dogru-cedulon-core-06** (new-draft, score 9, verifiable_claims) [none]: [Spend Receipts and Payment Rail Reconciliation for AI Agents](https://datatracker.ietf.org/doc/draft-dogru-cedulon-core/) — This document addresses auditable payments for AI agents and builds
   upon state-of-the-art HTTP 402, AP2 and credit card systems.  We
   specify a cryptographically secured payment reconciliation protocol
   using a Trade Manifest (a signed offer before payment), a Policy
   Decision Point with default deny, a Spend Receipt (a COSE/CWT claim
   set issued after a gated payment), and rail-extract reconciliation.
- **draft-le-agent-passport-01** (new-draft, score 9, adjacent_watchlist) [none]: [Agent Passports and Delegation Receipts for Autonomous Software Agents](https://datatracker.ietf.org/doc/draft-le-agent-passport/) — Autonomous software agents call APIs, tools and other agents on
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
- **draft-liu-iotops-pqc-wireguard-03** (new-draft, score 9, adjacent_watchlist) [none]: [Post-Quantum Key Provisioning and Lifecycle Operations for IoT Deployments Using WireGuard](https://datatracker.ietf.org/doc/draft-liu-iotops-pqc-wireguard/) — This document discusses post-quantum key provisioning and lifecycle
   operations for Internet of Things (IoT) deployments that already use
   WireGuard, such as fleets of industrial gateways and capable managed
   devices with little or no local user interface.  It addresses
   authorized tunnel onboarding, identity-to-key binding, preshared-key
   rotation, installation-state reconciliation, failure remediation,
   quarantine, and decommissioning at a scale that makes manual
   maintenance impractical.

   The operational model assumes independently provisioned trust and
   authorized management that remains reachable when the target tunnel
   fails.  It relates provisioning to inventory, separate access policy,
   observable readiness, and device lifecycle decisions.  It uses the
   existing WireGuard PresharedKey configuration interface and leaves
   the native handshake and transport format unchanged.  WireGuard
   remains an externally maintained dependency.

   An appendix retains a candidate ML-KEM-768 and ML-DSA bootstrap
   exchange for technical discussion and further security and
   interoperability review.  This individual contribution seeks
   Informational publication of the operational discussion and feedback
   on the appropriate venue for any new protocol work.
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
- **draft-sato-agent-accountability-refarch-02** (new-draft, score 9, adjacent_watchlist) [none]: [AI Audit Reference Architecture for Post-Hoc Agent Accountability](https://datatracker.ietf.org/doc/draft-sato-agent-accountability-refarch/) — This document defines a reference architecture for producing,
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
- **draft-gilda-audit-restoration-evidence-01** (new-draft, score 8, authorization) [none]: [Restoration Evidence Records for AI Agent Incident Response](https://datatracker.ietf.org/doc/draft-gilda-audit-restoration-evidence/) — When an AI agent system is stopped, restricted or has its credentials
   revoked during an incident, someone later decides whether it may run
   again.  Incident response guidance asks for that decision to be
   documented with the risk that remains, but no format says what the
   record must contain for a party outside the deploying organization to
   check it.  This document defines five record types for that purpose:
   an incident action authorization, a revocation sweep, a re-enable
   decision, a joint authority assignment for incidents that span
   organizations, and a revocation boundary report.  Each is an in-toto
   Statement carried in a DSSE envelope, uses the canonical form of the
   agent audit record, and is checked by ordered rules with a named
   reason for each failure.  A bundle rule set binds a re-enable
   decision to the records it cites, by digest.  A published conformance
   corpus carries a reject member for every rule that a member can
   force.
- **draft-gruszka-evaluation-receipt-mappings-05** (new-draft, score 8, trust_infrastructure) [none]: [Citing Signed Evaluation Receipts from Existing Envelopes](https://datatracker.ietf.org/doc/draft-gruszka-evaluation-receipt-mappings/) — A Signed Evaluation Receipt records one evaluation result as signed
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
- **draft-hu-tsvwg-ecn-early-warning-00** (new-draft, score 8, ai_infrastructure) [none]: [Domain-Local Early-Warning ECN with Congestion Event Notification for WAN](https://datatracker.ietf.org/doc/draft-hu-tsvwg-ecn-early-warning/) — This document defines an early-warning ECN mechanism for WAN.  With
   the growing demand for AI computing power, the computational capacity
   of a single Artificial Intelligence Data Center (AIDC) can no longer
   meet the requirements of large-scale model training.  This has led to
   the emergence of cross-AIDC distributed model training, driving the
   need for transmitting RoCEv2 packets across WANs.  AI training is
   highly sensitive to network packet loss, where even minimal packet
   loss can significantly degrade training efficiency.  Additionally,
   elephant flows and extreme concurrent traffic impose higher demands
   on network performance.

   ECN achieves active feedback of network congestion by setting ECN
   flag bits in the header of IP packets, which is an effective traffic
   control method.  RFC 6040 specifies how ECN is propagated across IP-
   in-IP tunnels.  However, due to the much higher end-to-end delay in
   WAN than in DC, and the frequent occurrence of instantaneous traffic
   bursts in WAN, it is easy to trigger ECN at the wrong time.  This
   document addresses these limitations with a two-threshold ECN
   mechanism for a single managed WAN domain: a lower threshold marks
   packets ECT(1) as a domain-local early-warning signal, a higher
   threshold marks packets CE to indicate severe congestion, and
   congested network devices additionally send a Congestion Event
   Notification (CEN) to the tunnel ingress PE for prompt in-network
   reaction.  It updates RFC 6040 to specify a domain-local early-
   warning semantics for the ECT(1) codepoint within managed WAN
   infrastructure.
- **draft-ietf-lamps-csr-attestation-34** (new-draft, score 8, trust_infrastructure) [lamps]: [Use of Remote Attestation with Certificate Signing Requests](https://datatracker.ietf.org/doc/draft-ietf-lamps-csr-attestation/) — Certification Authorities (CAs) issuing certificates to Public Key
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
- **draft-liu-iotops-pqc-uasc-02** (new-draft, score 8, core_identity) [none]: [Post-Quantum SecureChannel Profiles and Lifecycle Operations for IoT Deployments Using OPC UA](https://datatracker.ietf.org/doc/draft-liu-iotops-pqc-uasc/) — This document addresses post-quantum SecureChannel migration for
   Internet of Things (IoT) deployments that already use OPC Unified
   Architecture (OPC UA), including fleets of capable controllers and
   industrial gateways with limited local user interfaces.  It describes
   authorized application onboarding, credential and policy
   provisioning, bounded key use, renewal, failure recovery, quarantine,
   and retirement under existing device and application authorization.

   A cryptographic protection profile for OPC UA Secure Conversation
   (UASC) over opc.tcp uses ML-KEM-768, ML-DSA, HKDF-SHA-256, and AES-
   256-GCM.  It specifies profile identifiers, nonce encoding, key
   derivation, authenticated encryption, identity binding, sequence and
   SecurityToken processing, per-key usage limits, and conformance
   requirements supporting those operations.

   This individual submission proposes Standards Track publication and
   requests IOTOPS review of its IoT operational requirements.  The
   appropriate venue for new protocol work requires separate
   determination.  Permanent OPC UA SecurityPolicy and algorithm
   identifiers require coordination with the OPC Foundation; the private
   identifiers remain provisional and do not establish OPC Foundation
   conformance.
- **draft-mih-agent-settlement-records-01** (new-draft, score 8, core_identity) [none]: [Two-Party Settlement Records for Agent Payments](https://datatracker.ietf.org/doc/draft-mih-agent-settlement-records/) — A payment between two agents is observed by two systems: the payer's
   wallet or bank and the payee's.  Existing payment protocols record
   one of those observations, signed by one party, and most record
   nothing about what was delivered in exchange.  This document defines
   two-party settlement records, carried as Agent Action Capsules, in
   which payer and payee each seal, under their own key, only what their
   own system observed.  A settlement is a set of up to four leg records
   (terms, payer-observed, payee-observed, and delivered) that cite each
   other by digest and join on a typed payment reference.  The state of
   a settlement (one-sided, agreed, or mismatched) is derived by the
   verifier from which legs are present and whether they agree; no
   record asserts it.  Signed objects from existing payment protocols
   are carried by digest and never re-signed.  Amounts are exact
   integers with a decimal scale.  The document defines a registry of
   payment reference types covering x402, Lightning, AP2, ACP, UCP, the
   Payment HTTP authentication scheme, ISO 20022, and Open Payments, and
   maps its states to ISO 20022 status codes.
- **draft-morrison-agent-channel-fan-out-05** (new-draft, score 8, core_identity) [none]: [An Agent-Channel Frame for Identity-Keyed Fan-Out Delivery to Concurrent Sessions](https://datatracker.ietf.org/doc/draft-morrison-agent-channel-fan-out/) — This memo specifies a message envelope, a recipient-scope grammar and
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
- **draft-morrison-compute-location-gate-07** (new-draft, score 8, core_identity) [none]: [The Compute-Location Gate: A Pre-Inference Exchange for Choosing Where an Identity Inference Computes](https://datatracker.ietf.org/doc/draft-morrison-compute-location-gate/) — A service that derives statements about a person from signals the
   person emits can compute them on its own servers or on the person's
   device.  Today that choice is internal to each service, and a client
   has no common way to ask where an inference will run before it runs.
   This memo specifies a pre-inference exchange.  The client asserts a
   provenance class for the input signal, one of active, passive
   aggregate, or passive individual.  A fixed routing function maps the
   class to a compute location, server-side or device-local.  The
   service replies that the request is accepted, refused, or redirected,
   and a refusal carries a typed reason, including that the person has
   not consented to that class.  The memo specifies no proof that the
   service computed where it says it did.  The only implementation is
   the author's own, and it does not yet run the exchange with a client.
   The memo is Informational.
- **draft-morrison-did-alter-method-02** (new-draft, score 8, core_identity) [none]: [The did:alter Decentralized Identifier Method](https://datatracker.ietf.org/doc/draft-morrison-did-alter-method/) — This document specifies two things two independent implementations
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
- **draft-morrison-live-reference-resolution-04** (new-draft, score 8, core_identity) [none]: [Live Reference Resolution: A Result Shape for Reads of an Authority by an Autonomous Agent](https://datatracker.ietf.org/doc/draft-morrison-live-reference-resolution/) — An agent that answers from a cached or derived copy of a value, when
   the system that owns the value has since changed, gives a wrong
   answer with no sign that it is wrong.  This document describes the
   result an agent returns when it reads a value from its authority.
   Another component can rely on it.  The result carries the value, the
   identifier of the authority that answered, a freshness indicator and
   a provenance type, bound together so that the value cannot be
   obtained without them.  It also describes the behaviour around that
   result: resolving at the point of use, treating an unobservable or
   stale authority as an explicit uncertainty state, and refusing or
   escalating a costly act that depends on an uncertain value.  The
   document is Informational.  It defines no wire protocol, it has one
   in-house implementation of part of the result and no other, and it is
   offered for review as an Independent Submission.
- **draft-morrison-org-alter-policy-provision-07** (new-draft, score 8, core_identity) [none]: [Policy Provision and Governance Inheritance from an Organisational Identity Substrate](https://datatracker.ietf.org/doc/draft-morrison-org-alter-policy-provision/) — An agent runtime that acts under an organisation's rules receives
   those rules in a form specific to each deployment, and the audit
   records it sends back are specific to each deployment too.  This memo
   specifies two elements that two implementations would have to agree
   on.  The first is an enforcement-gate specification, a list of rules,
   each with a trigger predicate over a tool invocation's name and
   arguments, an action (block, prompt for confirmation, or allow with
   audit), an applicability scope and an explanation, with the most
   restrictive action prevailing when several rules match.  The second
   is an audit-signal record that the runtime submits to an append-only
   ingestion endpoint.  Both are exposed as typed Model Context Protocol
   surfaces of an organisational identity substrate.  The runtime
   resolves the substrate at session start from a manifest source.  A
   principal bound to more than one substrate operates under the
   strictest applicable gate, and no substrate learns of another.  The
   memo is Informational.  The only implementation is the author's own
   substrate, and no agent runtime yet fetches policy this way.
- **draft-morrison-substrate-wake-00** (new-draft, score 8, core_identity) [none]: [Substrate Wake: Armed-Wait Liveness Without Addressability](https://datatracker.ietf.org/doc/draft-morrison-substrate-wake/) — This memo specifies the armed wait, a way for a turn-based agent
   session to be re-entered by an incoming message without becoming a
   network-addressable endpoint and without polling any remote party.
   At the end of a turn a session suspends onto a substrate its own host
   already maintains: a local projection of the frames delivered to its
   principal's identity handle.  An observer on the same host watches
   that projection and re-enters the session the moment a frame of a
   wake class arrives, or when a bounded window closes.  The session
   holds no socket, publishes no address and carries no session
   identifier on any wire.  The memo defines the wake class, the arm and
   wake procedure, the three outcomes of an arm, the delivery and
   ordering properties a woken session can rely on, and the failure
   behaviour.  It builds on the agent-channel frame of draft-morrison-
   agent-channel-fan-out and the coordination posture of draft-morrison-
   substrate-observation.  Under the agent-channel memo's rule for new
   kinds, it defines the four frame kinds it relies on that the agent-
   channel memo does not define.  Liveness obtained this way is an
   optimisation over asynchronous delivery and never replaces it.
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
- **draft-ahuja-agent-routing-policy-04** (new-draft, score 7, authorization) [none]: [A Policy Grammar for Inter-Domain Agent Routing](https://datatracker.ietf.org/doc/draft-ahuja-agent-routing-policy/) — Agent tasks are delegated across organizational boundaries.  Existing
   work specifies how agents are identified, discovered, and described,
   states requirements for cross-domain isolation and authorization, and
   identifies the absence of a mechanism for expressing capability
   policy as a gap.  This document defines four policy attributes for
   inter-domain agent delegation, the declarations each attribute
   carries, and a validity condition on delegation chains that no party
   establishes by observing the whole chain.  Whether independently
   chosen policies converge is analysed in separate work.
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
- **draft-barrett-dnsop-domain-set-01** (new-draft, score 7, trust_infrastructure) [none]: [The Domain Set Discovery Protocol (domain-set)](https://datatracker.ietf.org/doc/draft-barrett-dnsop-domain-set/) — Organizations commonly operate under multiple domain names: a primary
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
- **draft-gruszka-signed-evaluation-receipts-05** (new-draft, score 7, trust_infrastructure) [none]: [Signed Evaluation Receipts](https://datatracker.ietf.org/doc/draft-gruszka-signed-evaluation-receipts/) — This document defines a Signed Evaluation Receipt: one JSON object
   that records one evaluation result, whether a stated threshold held
   for a stated metric of a stated test suite, and signs it with Ed25519
   over a domain-separated encoding of its canonical bytes.  A receipt
   shows who signed the recorded bytes.  It does not show that the
   recorded result is true.  A receipt does not prove registration with
   a Transparency Service.  In SCITT, transparency additionally requires
   registering a Signed Statement carrying the receipt or its digest
   with a Transparency Service and verifying the resulting SCITT
   Receipt.  Registration and verification of the resulting SCITT
   Receipt are outside this document.
- **draft-morrison-reviewed-by-trailer-06** (new-draft, score 7, core_identity) [none]: [Reviewed-By Trailer: Sovereign-Portable Peer-Review Attribution for Content-Hash-Bound Artefacts](https://datatracker.ietf.org/doc/draft-morrison-reviewed-by-trailer/) — This document defines a trailer grammar for sovereign-portable peer
   review as an extension of the identity-attributed commit grammar of
   draft-morrison-identity-attributed-commits.  The grammar introduces
   one required trailer (Reviewed-By:) and three optional companion
   trailers (Review-Stance:, Review-Of:, Witnessed-By:) that bind a
   Sovereign-tier ~handle to a specific act of review over a specific
   content artefact, cryptographically signed using the Ed25519
   mechanism of that grammar.  Because the signature covers the
   reviewer's role, the stance and the review target together, changing
   any of them after signing fails verification.  The mechanism applies
   to git commits, document manifests, pre-prints, patent disclosures,
   and any other content-addressable artefact.  A reviewer's signed
   reviews are bound to the reviewer's sovereign handle and can be
   verified without the publisher.  For anonymous peer review, the
   reviewer signs under a Sovereign handle whose underlying party is
   concealed through out-of-band key custody; the review act stays
   verifiable and the reviewer's identity is not disclosed.  The grammar
   can be used together with CRediT, ORCID and DOI attribution.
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

## Monitor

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
- **draft-huang-aeq-driven-token-transport-00** (new-draft, score 6, agent_identity) [none]: [AEQ-Driven Semantic Transport Control for Real-Time Video Agents](https://datatracker.ietf.org/doc/draft-huang-aeq-driven-token-transport/) — This document describes an Agentic Experience Quality (AEQ)-driven
   semantic transport control framework for real-time video agents using
   visual tokens.  The framework assesses the semantic utility of each
   visual token by jointly considering its spatial salience and temporal
   novelty.  The AEQ model combines cumulative semantic utility with a
   normalized transmission-delay cost.  Frame-level selection plans the
   initial token set, while packet-level control continuously adjusts
   the number of tokens to transmit to maximize predicted AEQ under
   current network conditions.  This document specifies requirements for
   semantic assessment, transmission modeling, two-level control, and
   transport feedback.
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
- **draft-morrison-alter-uri-scheme-07** (new-draft, score 6, core_identity) [none]: [The 'alter' URI Scheme for Dispatchable ~handle References](https://datatracker.ietf.org/doc/draft-morrison-alter-uri-scheme/) — This document defines the alter URI scheme as a dispatchable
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
- **draft-morrison-identity-pronouns-06** (new-draft, score 6, core_identity) [none]: [Identity Pronouns: A Client-Side Shorthand for ~handle References and the Rule That Keeps It Off the Wire](https://datatracker.ietf.org/doc/draft-morrison-identity-pronouns/) — A client that lets a person type a short reference such as ~org in
   place of a concrete ~handle has to replace the reference before
   anything is sent.  This document states the one rule a receiver can
   check, that a typed handle field in a payload crossing a trust
   boundary never carries such a reference, and describes the client-
   side resolution that makes the rule hold.  A reference of this kind
   is called a pronoun.  The document defines one pronoun, ~org.  It
   resolves to the organisation bound to the caller's current session.
   Resolution is local to the client and uses no network exchange.  The
   document is Informational.  It describes a convention that no second
   party implements, and it makes no claim that the convention needs
   standardising.
- **draft-morrison-identity-streams-01** (new-draft, score 6, core_identity) [none]: [Identity Streams: Per-Trait Source Attribution for Inferred and Stated Identity Claims](https://datatracker.ietf.org/doc/draft-morrison-identity-streams/) — When one system tells another about a trait it has inferred about a
   person, the receiver today learns the trait and a confidence, and
   nothing about what the inference was drawn from.  Because the
   receiver cannot tell a trait the person stated in answer to a
   question from one read off the person's activity on a linked
   platform, it cannot apply the lawful basis, consent and context
   limits that belong to each.  This document defines a source tag
   carried with every inferred trait on the wire.  The tag names, for
   each stream that contributed to the trait, a registered stream class,
   the provenance class of the observation, where the inference was
   computed, the lawful basis and purposes the stream was consented for,
   and the contexts the trait may be used in.  It reuses the provenance-
   class vocabulary of the Morning Brief specification, establishes a
   registry of stream classes, and states the rules a receiver follows,
   including refusing a trait whose sources it cannot check.  The same
   tag carries facts the person states about themselves, such as when
   they are available or the terms on which they offer something, and
   those facts keep the limits of the stream they were given on.  It
   defines a wire field only.  How traits are inferred, stored or scored
   is out of scope.
- **draft-morrison-org-alter-threshold-signing-00** (new-draft, score 6, core_identity) [none]: [Threshold Signing for Organisational Identities](https://datatracker.ietf.org/doc/draft-morrison-org-alter-threshold-signing/) — This memo profiles the two-round threshold Schnorr signature scheme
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
- **draft-morrison-substrate-observation-05** (new-draft, score 6, core_identity) [none]: [Substrate-Observation as an Alternative to Envelope Coordination for Concurrent Sessions](https://datatracker.ietf.org/doc/draft-morrison-substrate-observation/) — This memo describes a coordination-protocol anti-pattern observed in
   cross-tool agentic systems and a substrate-observation alternative
   that does not require negotiating a wire format between heterogeneous
   concurrent sessions of an identity-bound principal.  The memo is
   Informational and proposes no protocol element for standardisation.
   It sets out what should not be standardised for this problem, and
   why, and identifies the existing substrate mechanisms that serve in
   its place.  Companion memos describe the identity primitives this
   memo presumes.  This memo is not offered for working-group adoption.
   It is addressed to those designing coordination for agentic sessions.
- **draft-morrison-venue-log-00** (new-draft, score 6, trust_infrastructure) [none]: [Signed Posts in a Public Venue Log for Lists Written by People and Their Agents](https://datatracker.ietf.org/doc/draft-morrison-venue-log/) — A mailing list joins five things through email: moving messages, the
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
- **draft-morrison-mcp-tool-surface-names-registry-04** (new-draft, score 5, adjacent_watchlist) [none]: [An IANA Registry for Model Context Protocol Tool Surface Names](https://datatracker.ietf.org/doc/draft-morrison-mcp-tool-surface-names-registry/) — Two Model Context Protocol (MCP) servers can offer a tool under the
   same name with different argument schemas, and a client has no
   machine-readable signal that the two are not the same capability.
   This document describes a possible registry of tool surface names,
   the wire-level identifiers by which a client invokes a typed
   capability on an MCP server.  It sets out the per-entry fields, a
   name grammar and a Specification Required registration procedure with
   a Designated Expert.  The document is Informational.  It has one
   prospective registrant, the author, and the MCP specification is
   maintained by another body.  It therefore makes no request of IANA at
   this revision, and the registry would be requested only if the
   specification's maintainers or an operator other than the author
   wanted it.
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
- **draft-tayyebi-fcl-dcop-gtl-01** (new-draft, score 5, ai_infrastructure) [none]: [A Fabric Coordination Layer (FCL) for High-Scale AI Training: Distributed Credit-Orbit Pacing (DCOP) and Global Token Ledger (GTL)](https://datatracker.ietf.org/doc/draft-tayyebi-fcl-dcop-gtl/) — This document describes a Fabric Coordination Layer (FCL) for high-
   scale distributed artificial intelligence (AI) training fabrics.  FCL
   coordinates transmission authority using a Global Token Ledger (GTL)
   and applies that authority through Distributed Credit-Orbit Pacing
   (DCOP).  The architecture relates workload communication intent to
   available fabric capacity before traffic is injected.

   The design objectives are to mitigate synchronized incast, reduce
   queue pressure and tail-latency variability, and improve collective
   communication efficiency.  These objectives require experimental
   validation.  This revision clarifies the architectural scope and
   physical constraints of FCL; it does not define an interoperable
   protocol or a production hardware implementation.
- **draft-wang-rtgwg-stateless-compute-power-00** (new-draft, score 5, core_identity) [none]: [Research on Computing Power Network Technology for Stateless Computing Services](https://datatracker.ietf.org/doc/draft-wang-rtgwg-stateless-compute-power/) — Stateless computing services represent a principal design paradigm in
   distributed computing, characterized by statelessness, dynamism,
   service orientation, and atomicity.  These services have been widely
   adopted in cloud computing and microservice architectures.  With the
   rise of AI technologies and the emergence of Model-as-a-Service
   (MaaS), they are being introduced into intelligent computing,
   reshaping industrial divisions of labor and gradually evolving into a
   typical computing power provisioning paradigm following IaaS/PaaS.
   However, current computing power networks were found to primarily
   focus on resource-layer scheduling optimization, leading to critical
   challenges when addressing computing-network collaboration and
   routing/scheduling requirements for stateless services.  These
   included the disconnection between computing resource scheduling and
   user application-layer functional demands, as well as protocol stack
   mismatches between network-layer connectivity solutions and
   service-oriented API interconnection requirements.  The need for
   elastic network pipelines in computing service interconnection was
   analyzed, followed by the proposal of a novel computing power network
   architecture natively supporting stateless service routing and
   scheduling.  Key components including the identifier scheme, system
   architecture, and operational mechanisms were detailed through
   simulation validation.  URL-PATH is employed as computing power
   identifiers, enabling service-oriented API-level resource
   orchestration and differentiated QoS guarantees through service
   semantic routing.  This approach provides new insights for evolving
   computing power networks from "resource provisioning" to "service
   interconnection."
- **draft-wright-verdict-record-04** (new-draft, score 5, trust_infrastructure) [none]: [Verdict Records: Results on Claims that Cite Receipts as Evidence](https://datatracker.ietf.org/doc/draft-wright-verdict-record/) — This document defines a verdict record: a statement, bound to its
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

## Adjacent / watchlist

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
- **draft-davidben-lamps-turducken-certs-01** (new-draft, score 3, core_identity) [none]: [Embedded Alternate Issuer Certificates](https://datatracker.ietf.org/doc/draft-davidben-lamps-turducken-certs/) — This document defines a mechanism to embed one or more alternate
   certificates within a single outer certificate.  The outer
   certificate remains parseable to a legacy relying party that is
   unaware of this specification.  Each alternate certificate certifies
   the same subject information, but with a different issuer.  This can
   be used to help TLS on the Web transition securely to post-quantum
   authentication, as well as other PKI transitions with similar
   constraints.
- **draft-deen-ietf-ipmc-update-05** (new-draft, score 3, adjacent_watchlist) [none]: [Update to Recognize the IETF IPMC as the IETF Trust Successor](https://datatracker.ietf.org/doc/draft-deen-ietf-ipmc-update/) — This document updates IETF documents that reference the IETF Trust to
   include the Trust's successor, the IETF Intellectual Property
   Management Corporation.

   Discussion of this draft is on the ipr-wg@ietf.org mailing list.
- **draft-degennaro-jmap-mail-rules-00** (new-draft, score 3, adjacent_watchlist) [none]: [JMAP Mail Rules](https://datatracker.ietf.org/doc/draft-degennaro-jmap-mail-rules/) — This document specifies a data model for managing server-side mail
   filtering rules with the JSON Meta Application Protocol (JMAP).  A
   rule combines a set of conditions, such as the sender address or the
   message subject, with a set of actions, such as filing the message
   into a mailbox or forwarding it.  The model is designed to be
   presented and edited through simple user interface components, and
   every condition and action is defined in terms of an equivalent
   construct of the Sieve mail filtering language, so that rules have
   precise and interoperable semantics and servers that implement Sieve
   can support this extension by translating rules into Sieve scripts.

   This document also defines lists of safe and blocked senders and
   describes how rules interact with the JMAP VacationResponse object.
- **draft-dulaunoy-mispql-00** (new-draft, score 3, adjacent_watchlist) [none]: [MispQL: A Query Language for Cyber Threat Intelligence](https://datatracker.ietf.org/doc/draft-dulaunoy-mispql/) — MispQL is a read-only, SQL-like query language for cyber threat
   intelligence (CTI).  This document specifies its text syntax using
   Augmented Backus-Naur Form (ABNF), its query semantics, and a JSON
   representation for its Boolean filters.  A CTI platform can implement
   MispQL over its own data model by describing the tables, fields,
   types, and operators it supports.  A transport binding describes how
   the Python MispQL client uses the complex-search interface in MISP
   3.0.
- **draft-gage-quic-pathmgmt-07** (new-draft, score 3, core_identity) [none]: [QUIC Path Management for Multi-Path Configurations](https://datatracker.ietf.org/doc/draft-gage-quic-pathmgmt/) — This document defines path management procedures for QUIC that
   operate independently of the connection management procedures defined
   in RFC9000.  The path management procedures enable a multipath
   configuration between endpoints by allowing QUIC packets associated
   with any connection identifier to be transported over any of the
   paths established between the endpoints.  As a consequence, the
   principles and operations of RFC9000 are retained regardless of the
   path used to a convey QUIC packet.
- **draft-hillier-chorale-protocol-01** (new-draft, score 3, core_identity) [none]: [The Chorale Protocol: Interception-Resistant Packet Transmission with Topology-as-Secret Ordering, Cascade-Integrity Witnessing, Polyglot Cover Packets, Per-Packet Time-Lock Sealing, and Multi-Jurisdiction Substrate Diversity](https://datatracker.ietf.org/doc/draft-hillier-chorale-protocol/) — This document specifies the Chorale Protocol, a secure packet
   transmission system with active integrity assurance for settings that
   require resistance to interception, traffic analysis, replay,
   tampering and retrospective decryption by adversaries with quantum
   capability.  Sessions are keyed by a hybrid handoff that combines
   ECDH with ML-KEM-1024 under an HKDF-SHA-512 combiner, binds the
   selected suite into a short authentication string, and is verified in
   the Tamarin prover.  Chorale defines three confidentiality regimes,
   computational, everlasting and information-theoretic, and states the
   keying conditions under which each applies.  Every session reports
   the regime its keying supports, and a conforming implementation
   refuses to transmit a message whose required regime exceeds the
   achievable one.  The protocol composes a per-session secret graph
   topology that orders packets without transmitting ordering
   information, cascade-integrity witnessing over the hidden topology,
   cover packets carrying valid-looking witnesses for fictional
   sessions, per-packet time-lock sealing over an RSA-group VDF or a
   post-quantum sequential hash chain, multi-source physical-entropy pad
   composition with sovereign jurisdictional separation, multi-substrate
   flight with threshold reconstruction, hash-family negotiation across
   SHA-256, SHA-512 and SHA3-512, and a tombstone ledger that makes pad
   reuse structurally impossible at the receiver.  The protocol serves
   intelligence agencies, central banks, treaty-bound corridors,
   regulator-to-regulator communications and other settings that require
   the strongest confidentiality and integrity properties currently
   attainable.
- **draft-horse-sidrops-rfc3779bis-01** (new-draft, score 3, authorization) [none]: [X.509 Extensions for IP Addresses and AS Identifiers](https://datatracker.ietf.org/doc/draft-horse-sidrops-rfc3779bis/) — This document defines two X.509 v3 certificate extensions.  The first
   binds a list of IP address blocks, or prefixes, to the subject of a
   certificate.  The second binds a list of autonomous system
   identifiers to the subject of a certificate.  These extensions may be
   used to convey the authorization of the subject to use the IP
   addresses and autonomous system identifiers contained in the
   extensions.  This document obsoletes RFC 3779.
- **draft-ietf-calext-jscalendarbis-24** (new-draft, score 3, adjacent_watchlist) [calext]: [JSCalendar 2.0: A JSON Representation of Calendar Data](https://datatracker.ietf.org/doc/draft-ietf-calext-jscalendarbis/) — This specification defines version "2.0" of JSCalendar, a data model
   and JSON representation of calendar data that can be used for storage
   and data exchange in a calendaring and scheduling environment.  This
   document obsoletes RFC 8984, also referred to as version "1.0" in
   this document.  The newly defined version "2.0" aims to improve
   interoperability with existing iCalendar-based systems.  It also
   aligns its definitions with JSContact, such as the IANA registry
   policy, validation requirements, and versioning scheme.  It reserves
   the Task object type for future work.
- **draft-ietf-jmap-calendars-35** (new-draft, score 3, adjacent_watchlist) [jmap]: [JSON Meta Application Protocol (JMAP) for Calendars](https://datatracker.ietf.org/doc/draft-ietf-jmap-calendars/) — This document specifies a data model for synchronizing calendar data
   with a server using JMAP.  Clients can use this to efficiently read,
   write, and share calendars and events, receive push notifications for
   changes or event reminders, and keep track of changes made by others
   in a multi-user environment.
- **draft-ietf-mailmaint-imap-objectid-bis-09** (new-draft, score 3, core_identity) [mailmaint]: [IMAP Extension for Object Identifiers](https://datatracker.ietf.org/doc/draft-ietf-mailmaint-imap-objectid-bis/) — This document defines the OBJECTID+ extension for IMAP, which
   obsoletes [RFC8474].  OBJECTID+ introduces a compound OBJECTID
   response format that bundles object identifiers into key-value pairs,
   an ACCOUNTID identifier for account-level context, OBJECTID response
   codes for the RENAME command, and identifier-based mailbox selection
   via SELECT and EXAMINE.  The OBJECTID+ extension is activated
   implicitly when a client uses any OBJECTID+-specific feature,
   ensuring backward compatibility with clients that only support
   [RFC8474].  This document also updates [RFC9698]: when JMAPACCESS is
   advertised alongside OBJECTID+, ACCOUNTID values MUST correspond to
   JMAP accountIds.
- **draft-ietf-pim-evpn-multicast-yang-09** (new-draft, score 3, adjacent_watchlist) [pim]: [Yang Data Model for EVPN multicast](https://datatracker.ietf.org/doc/draft-ietf-pim-evpn-multicast-yang/) — This document describes a YANG data model for EVPN multicast services.
The model is agnostic of the underlay as well as RFC 9251. This
document mainly focuses on EVPN instance framework.
- **draft-ietf-ppm-dap-attribution-00** (new-draft, score 3, adjacent_watchlist) [ppm]: [Distributed Aggregation Protocol (DAP) Extensions for the Attribution API](https://datatracker.ietf.org/doc/draft-ietf-ppm-dap-attribution/) — This defines extensions to the DAP protocol that support the
   Attribution API.  These extensions provide support for
   differentially-private aggregation and the operating modes that the
   Attribution API depends on.
- **draft-ietf-sidrops-moa-profile-06** (new-draft, score 3, authorization) [sidrops]: [A Profile for Mapping Origin Authorizations (MOAs)](https://datatracker.ietf.org/doc/draft-ietf-sidrops-moa-profile/) — This document proposes a new approach by leveraging Resource Public
   Key Infrastructure (RPKI) architecture to verify the authenticity of
   the mapping origin of an IPv4 address block.  MOA is a newly defined
   cryptographically signed object that provides a means for the address
   holder to authorize an IPv6 mapping prefix to originate mapping for
   one or more IPv4 prefixes.  When receiving the MOA objects from the
   relying parties, PE devices can verify and discard invalid address
   mapping announcements from unauthorized IPv6 mapping prefixes to
   prevent IPv4 prefix hijacking.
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
- **draft-kosuru-nmop-incident-diagnosis-yang-00** (new-draft, score 3, adjacent_watchlist) [none]: [A YANG Data Model for Network Incident Diagnostic Assessments](https://datatracker.ietf.org/doc/draft-kosuru-nmop-incident-diagnosis-yang/) — This document defines a YANG data model for diagnosis-specific
   assessment records associated with network incidents.  The model
   augments the network incident model with a history of diagnostic
   assessments that relate evidence to probable-cause hypotheses, record
   inconclusive or blocked diagnostic outcomes, and capture post-
   remediation verification observations.

   The model complements rather than replaces generic task interfaces.
   Generic task lifecycle, planning, confirmation, execution, and task-
   notification mechanisms are not redefined.
- **draft-makarov-gostjwa-03** (new-draft, score 3, verifiable_claims) [none]: [Using GOST Cryptographic Algorithms for JWT security](https://datatracker.ietf.org/doc/draft-makarov-gostjwa/) — This specification registers cryptographic algorithms and identifiers
   for GOST R 34.10 digital signatures and public keys, GOST R 34.11
   hash functions, GOST 34.12 encryption algorithms to be used with JSON
   Web Signatures (JWS), JSON Web Encryption (JWE), and JSON Web Keys
   (JWK) specifications.
- **draft-mih-zhang-agent-disclosure-bundle-03** (new-draft, score 3, verifiable_claims) [none]: [AAC Evidence Bundle](https://datatracker.ietf.org/doc/draft-mih-zhang-agent-disclosure-bundle/) — This document defines the AAC Evidence Bundle, a portable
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
- **draft-westphal-lsr-isis-database-checksumming-03** (new-draft, score 3, adjacent_watchlist) [none]: [IS-IS Database Fingerprinting](https://datatracker.ietf.org/doc/draft-westphal-lsr-isis-database-checksumming/) — In large IS-IS networks it is useful to quickly verify whether the
   link-state databases on all routers have synchronized properly and to
   derive a rough metric of flooding diffusion behavior.  This document
   proposes a lightweight database fingerprinting mechanism for IS-IS
   along with YANG model extensions providing easy access to such
   information.  For fast verification against a peer, an optional TLV
   carrying the database fingerprint is defined for inclusion in IIH and
   CSNP PDUs.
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
- **draft-adams-milter-protocol-01** (new-draft, score 2, ignored_after_review) [none]: [The Mail Filter (milter) Protocol](https://datatracker.ietf.org/doc/draft-adams-milter-protocol/) — This document specifies the "milter" protocol, a binary request/
   response protocol by which a Mail Transfer Agent (MTA) can delegate
   inspection and modification of an SMTP transaction to one or more
   external filtering processes.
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
- **draft-hillier-cnsa2-gate-ruling-00** (new-draft, score 2, ignored_after_review) [none]: [A Closed-Profile Ruling on Cryptographic Algorithm Inventories for the CNSA 2.0 Acquisition Gate](https://datatracker.ietf.org/doc/draft-hillier-cnsa2-gate-ruling/) — National security systems of the United States are moving to the
   algorithms of the Commercial National Security Algorithm Suite 2.0,
   on a published NSA timeline.  An acquiring party receives from each
   supplier an inventory of the cryptographic algorithms its product
   carries, in a supplier-chosen spelling, and has no shared procedure
   for ruling on that inventory.  This document specifies a closed
   profile of the CNSA 2.0 algorithm set, a name-folding step, a ruling
   procedure that returns one verdict and one reason for every entry, a
   pair of digests over the canonical input and the canonical ruling,
   and conformance vectors.  The ruling is a pure function of published
   tables, so any two parties who hold the same tables and the same
   inventory reach the same digests.  A keyed mode lets two parties
   compare digests while keeping the inventory from everyone else.  A
   ruling is a verdict against a published profile and carries the
   endorsement of no agency.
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
- **draft-huang-visual-token-semantic-transport-00** (new-draft, score 2, ignored_after_review) [none]: [Token-Native Semantic Transport for Real-Time Video Agent Systems](https://datatracker.ietf.org/doc/draft-huang-visual-token-semantic-transport/) — This document describes a token-native semantic transport framework
   for real-time video agent systems.  A client device extracts visual
   tokens from captured video and transmits their compressed
   representations to a server for inference.  The framework adopts an
   autoencoder to reduce the dimensionality of visual tokens and
   organizes the compressed tokens into independently entropy-coded
   groups to support packet-level adaptation.  The client device adjusts
   the number of visual tokens to transmit, both before and during each
   frame's transmission, to adapt to changes in available network
   bandwidth.  This document specifies the functional architecture and
   requirements for token compression, packet-aware grouping, rate
   adaptation, and server-side token reconstruction.
- **draft-morrison-command-authority-long-delay-01** (new-draft, score 2, ignored_after_review) [none]: [Command Authority Across Long Delay and Intermittent Contact](https://datatracker.ietf.org/doc/draft-morrison-command-authority-long-delay/) — An enforcement point that checks agent-originated commands offline
   can be out of contact with the party that issues authority for
   anything from about 2.6 seconds to about two weeks, and learns of no
   revocation in that time.  This document profiles the Command
   Authority Envelope of the operational-technology command authority
   profile for that case.  Two implementations have to agree on how an
   enforcement point decides, from a signed revocation status and a
   monotonic counter, that revocation status has gone silent past a
   declared budget, and on what a grant written in advance, a
   contingency grant, permits during that silence.  The profile adds one
   grant field and one declared bound, a second revocation latency
   budget for the grants that field marks.  It also states how expiry
   and maximum age are checked against a declared clock uncertainty,
   which way an unknown revocation check fails for each action class,
   and how a human approval signed before a command departs stays bound
   to one action.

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
- **draft-alcapacit-asots-ots-01** (new-draft, score 0, ignored_after_review) [none]: [Oblivious Transport Security (OTS) Version 1](https://datatracker.ietf.org/doc/draft-alcapacit-asots-ots/) — This document specifies Version 1 of the Oblivious Transport Security
   (OTS) protocol.  OTS provides a connection-oriented, encrypted, and
   authenticated transport channel that operates independently of the
   underlying carrier network.  Unlike TLS, OTS eliminates plaintext
   handshake metadata, client implementation fingerprints, traffic-
   analysis side channels, and cross-epoch network-layer address
   correlation by enforcing fixed-size datagrams, constant-rate
   transmission scheduling, cryptographic path binding, and synchronized
   ephemeral endpoint rotation without third-party proxies or relays.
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
- **draft-davies-internal-tld-09** (new-draft, score 0, ignored_after_review) [none]: [A Top-level Domain for Private Use](https://datatracker.ietf.org/doc/draft-davies-internal-tld/) — This document describes the "internal" top-level domain for use in
   private applications.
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
- **draft-flentge-dtn-bpv7-custody-transfer-01** (new-draft, score 0, ignored_after_review) [none]: [Custody Transfer for Bundle Protocol Version 7](https://datatracker.ietf.org/doc/draft-flentge-dtn-bpv7-custody-transfer/) — This document defines custody transfer for Bundle Protocol Version 7.
   A Custody Transfer Extension Block is defined to request custody
   transfer of a bundle, and a Compressed Custody Signal in the form of
   an administrative record is used to report acceptance or rejection
   for multiple bundles.
- **draft-flentge-dtn-bundle-sequence-identification-01** (new-draft, score 0, ignored_after_review) [none]: [Bundle Sequence Identification for Bundle Protocol Version 7](https://datatracker.ietf.org/doc/draft-flentge-dtn-bundle-sequence-identification/) — This document defines compact sequence identifiers, ranges, and
   collections for referring to one or more Bundle Protocol Version 7
   bundles.  The mechanism supports efficient signaling and enables
   ordered reception, duplicate suppression, and gap detection.
- **draft-flentge-dtn-compressed-status-reporting-01** (new-draft, score 0, ignored_after_review) [none]: [Compressed Bundle Status Reporting for Bundle Protocol Version 7](https://datatracker.ietf.org/doc/draft-flentge-dtn-compressed-status-reporting/) — This document defines compact, aggregated status reporting for Bundle
   Protocol Version 7.  A Compressed Reporting Extension Block assigns
   sequence information and optionally requests reports, while a
   Compressed Reporting Signal reports events for multiple bundles.
- **draft-fluhrer-cfrg-ntru-04** (new-draft, score 0, ignored_after_review) [none]: [NTRU Key Encapsulation](https://datatracker.ietf.org/doc/draft-fluhrer-cfrg-ntru/) — This draft document provides recommendations for the implementation
   of a post-quantum Key Encapsulation Mechanism (KEM) scheme based on
   the NTRU encryption scheme.  The KEM is an existing cryptographic
   system; no new cryptography is defined herein.  The well-defined and
   reviewed parameter sets for the scheme are defined and recommended.
   The test vectors are also provided.
- **draft-gandhi-bpm-rfc6374-perf-metrics-00** (new-draft, score 0, ignored_after_review) [none]: [Performance Metrics Registry Update for RFC 6374 Delay Metrics](https://datatracker.ietf.org/doc/draft-gandhi-bpm-rfc6374-perf-metrics/) — RFC 6374 defines one-way, two-way, and round-trip delay measurements
   for MPLS networks, including a loopback procedure for round-trip
   delay measurement.  The IANA Performance Metrics registry includes
   Metric Type name elements for one-way and round-trip delay, but does
   not include one for two-way delay.  This document requests that IANA
   add the Two-Way Delay name element and add RFC 6374 as a reference
   for the existing One-Way Delay and Round-Trip Delay name elements.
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
- **draft-he-idr-bgp-ls-sr-policy-diffserv-00** (new-draft, score 0, ignored_after_review) [none]: [Advertisement of SR Policy DiffServ using BGP Link-State](https://datatracker.ietf.org/doc/draft-he-idr-bgp-ls-sr-policy-diffserv/) — This document defines an extension to BGP Link-State (BGP-LS) for the
   advertisement of the Differentiated Services (DiffServ) Per-Hop
   Behavior (PHB) that is bound to a Segment Routing (SR) Policy
   candidate path.  It introduces a new descriptor TLV carried in the SR
   Policy Candidate Path NLRI defined in [RFC9857].  This TLV reports
   the SR Policy candidate path to PHB binding that is actually
   installed in the data plane by a headend node.  This document
   complements the control-plane signaling which conveys the desired PHB
   binding, by enabling the management or control plane to observe the
   actual PHB binding.
- **draft-he-idr-bgp-sr-policy-diffserv-00** (new-draft, score 0, ignored_after_review) [none]: [BGP Extensions of SR Policy for DiffServ](https://datatracker.ietf.org/doc/draft-he-idr-bgp-sr-policy-diffserv/) — This document defines BGP extensions to associate a Differentiated
   Services (DiffServ) Per-Hop Behavior (PHB) with a Segment Routing
   (SR) Policy candidate path.  It introduces a new sub-TLV carried in
   the BGP Tunnel Encapsulation Attribute that accompanies an SR Policy
   NLRI, thereby publishing the binding between an SR Policy candidate
   path and a PHB.
- **draft-he-spring-sr-policy-bandwidth-guarantee-00** (new-draft, score 0, ignored_after_review) [none]: [A Framework for SR Policy Bandwidth Guarantee](https://datatracker.ietf.org/doc/draft-he-spring-sr-policy-bandwidth-guarantee/) — This document describe a scalable framework targeting deterministic
   bandwidth guarantee for SR Policy candidate paths based on the
   Differentiated Services (DiffServ) architecture.  The proposed
   framework separates the statically configured per-hop Quality of
   Service (QoS) scheduling policy from dynamic service admission and
   path selection managed centrally.  Based on the centralized admission
   policy, per-path signaling state and IGP flooding on forwarding nodes
   can be avoided.  It can be well-suited to enterprise, customer,
   carrier, and 5G/6G transport use cases where service classes need
   assured bandwidth guarantee.
- **draft-heilos-eulno-elp8-00** (new-draft, score 0, ignored_after_review) [none]: [The ELP8 Container Format for Geometric Wheel-8 Compression, Hash-Anchored Self-Alignment, and Multi-Gear Streaming](https://datatracker.ietf.org/doc/draft-heilos-eulno-elp8/) — This document specifies the binary container format .elp8 (EULNO
   Layered Protocol 8) for streaming data compression based on counter-
   rotating modulo-8 wheel geometry, inward-mirror stream bisection, and
   hash-anchored phase alignment.  Unlike conventional archive formats
   that treat checksums solely as passive post-decompression checks,
   .elp8 embeds an active Anchor Hash (SHA-256 or SHA-512) inside a
   variable-tier header (56, 88, or 152 bytes) to deterministically seed
   wheel sector alignment and enforce constant-time cryptographic self-
   validation across arbitrary stream sizes up to 2^64 - 1 bytes.
- **draft-hss-srv6ops-srv6-routing-planes-03** (new-draft, score 0, ignored_after_review) [none]: [BGP based SRv6 Routing Planes for DC network](https://datatracker.ietf.org/doc/draft-hss-srv6ops-srv6-routing-planes/) — This document introduces a BGP-based multi-planar routing
   architecture for modern data center networks, with a particular focus
   on environments running AI/ML workloads that demand traffic
   segregation.  The proposed solution enables deterministic routing for
   workloads with characteristics such as collective communication and
   multi-tenancy.  It allows the creation of multiple logical routing
   planes over a shared physical infrastructure by defining planes
   through three key elements: Constraints (e.g., fabric color
   inclusion/exclusion) Calculation types (e.g., shortest path) and
   Metric types (e.g., cost, delay, bandwidth).
- **draft-ietf-calext-jscalendar-icalendar-31** (new-draft, score 0, ignored_after_review) [calext]: [JSCalendar: Converting from and to iCalendar](https://datatracker.ietf.org/doc/draft-ietf-calext-jscalendar-icalendar/) — This document defines how to convert calendaring information between
   the JSCalendar and iCalendar data formats.  It considers every
   JSCalendar and iCalendar element registered at IANA at the time of
   publication, and defines conversion rules for all elements that are
   common to both formats.  It updates the semantics of some iCalendar
   elements to align with JSCalendar, and extends both formats to
   support converting arbitrary or unknown JSCalendar and iCalendar
   elements.  This document updates RFC 5545 ("iCalendar") and its
   extensions RFC 7986 and RFC 9073.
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
- **draft-ietf-idr-addpath-paths-limit-01** (new-draft, score 0, ignored_after_review) [idr]: [Paths Limit for Multiple Paths in BGP](https://datatracker.ietf.org/doc/draft-ietf-idr-addpath-paths-limit/) — This document specifies a BGP capability that complements the ADD-
   PATH Capability by indicating the maximum number of paths a BGP
   speaker can receive from a peer, optimizing the transmission of BGP
   routes by selectively relaying pertinent routes instead of the entire
   set.

   This document also defines a new BGP Cease NOTIFICATION message
   subcode, "Maximum Number of Paths Reached", used when a BGP speaker
   terminates a peering because the number of paths received from a
   neighbor for a prefix exceeds the Paths Limit advertised in the
   PATHS-LIMIT Capability.
- **draft-ietf-idr-bgp-ls-flex-algo-ext-04** (new-draft, score 0, ignored_after_review) [idr]: [Advertising Flexible Algorithm Extensions in BGP Link-State](https://datatracker.ietf.org/doc/draft-ietf-idr-bgp-ls-flex-algo-ext/) — Flexible Algorithm is a solution that allows some routing protocols
   (IS-IS and OSPF) to compute paths over a network based on user-
   defined (and hence, flexible) constraints and metrics.  The
   computation is performed by routers participating in the specific
   network in a distributed manner using a Flexible Algorithm
   Definition.  This Definition is provisioned on one or more routers
   and propagated through the network by IS-IS and OSPF flooding.

   BGP Link-State (BGP-LS) enables the collection of various topology
   information from the network.  BGP-LS supports the advertisement of
   Flexible Algorithm Definition and other Flexible Algorithm related
   advertisements as a part of the topology information from the
   network.  This document specifies the advertisement of further
   Flexible Algorithm related extensions in BGP-LS.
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
- **draft-ietf-ipsecme-ikev2-beet-mode-05** (new-draft, score 0, ignored_after_review) [ipsecme]: [IKEv2 negotiation for Bound End-to-End Tunnel (BEET) mode ESP](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-beet-mode/) — This document specifies a new Notify Message Status Type for the
   Internet Key Exchange Protocol Version 2 (IKEv2), to negotiate IPsec
   ESP Bound End-to-End Tunnel (BEET) mode.  BEET mode combines the
   benefits of tunnel mode with reduced overhead, making it suitable for
   applications requiring minimalistic end-to-end tunnels and multi-
   address multi-homing capabilities.  The introduction of the
   USE_BEET_MODE Notify Message Status Type enables the negotiation and
   establishment of BEET mode security associations.
- **draft-ietf-jmap-mail-sharing-03** (new-draft, score 0, ignored_after_review) [jmap]: [JMAP Mail Sharing](https://datatracker.ietf.org/doc/draft-ietf-jmap-mail-sharing/) — This document specifies an extension to the JSON Meta Application
   Protocol (JMAP) for Mail to enable sharing of mailboxes between
   users.  Building upon the JMAP Sharing framework defined in
   [RFC9670], this specification extends the Mailbox data type defined
   in [RFC8621] with properties necessary to configure and manage access
   permissions for shared mailboxes.  The extension introduces a new
   capability that indicates server support for mailbox sharing and
   defines the additional properties required to share mailboxes with
   other principals, including the ability to control which users may
   access a mailbox and what permissions they possess.
- **draft-ietf-mpls-mna-ioam-23** (new-draft, score 0, ignored_after_review) [mpls]: [MPLS Network Actions for In Situ Operations, Administration, and Maintenance (IOAM)](https://datatracker.ietf.org/doc/draft-ietf-mpls-mna-ioam/) — In situ Operations, Administration, and Maintenance (IOAM), defined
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
- **draft-ietf-pce-entropy-label-position-11** (new-draft, score 0, ignored_after_review) [pce]: [Path Computation Element Communication Protocol (PCEP) Extension for SR-MPLS Entropy Label Positions](https://datatracker.ietf.org/doc/draft-ietf-pce-entropy-label-position/) — The Entropy label (EL) can be used in the SR-MPLS data plane to
   improve load-balancing and multiple Entropy Label Indicator (ELI)/EL
   pairs may be inserted in the SR-MPLS label stack as specified in
   RFC8662.

   This document defines a set of extensions for Path Computation
   Element Communication Protocol (PCEP) to indicate where in the label
   stack the ELI/EL pairs should be inserted in SR-MPLS network - the
   Entropy Label Positions (ELP).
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
- **draft-ietf-rtgwg-vrrp-p2mp-bfd-16** (new-draft, score 0, ignored_after_review) [rtgwg]: [Applicability of Bidirectional Forwarding Detection (BFD) for Multi-point Networks in Virtual Router Redundancy Protocol (VRRP)](https://datatracker.ietf.org/doc/draft-ietf-rtgwg-vrrp-p2mp-bfd/) — This document specifies the applicability of Bidirectional Forwarding
   Detection in multipoint networks to support sub-second failure
   detection for Virtual Router Redundancy Protocol Router Role
   election.  The mechanism enables faster determination of the Active
   Router without requiring any modification to the protocol behavior or
   message formats defined in RFC 9568.
- **draft-ietf-spring-sr-redundancy-protection-10** (new-draft, score 0, ignored_after_review) [spring]: [SRv6 for Redundancy Protection](https://datatracker.ietf.org/doc/draft-ietf-spring-sr-redundancy-protection/) — Redundancy Protection is a generalized protection mechanism to
   achieve high reliability for services provided in Segment Routing
   networks.  The mechanism uses the "Live-Live" methodology, i.e.,
   multiple copies of the data packets are sent on different paths to
   provide protection.  This document introduces one new SRv6 Segment
   Endpoint Behavior, the associated Headend Encapsulation Behaviors and
   the associated Redundancy Policy to provide replication and
   elimination functions on specific network nodes by leveraging SRv6
   Network Programming capabilities.
- **draft-ietf-tiptop-usecase-05** (new-draft, score 0, ignored_after_review) [tiptop]: [IP in Deep Space: Key Characteristics, Use Cases and Requirements](https://datatracker.ietf.org/doc/draft-ietf-tiptop-usecase/) — Deep space communications involve long delays (e.g., Earth to Mars
   has one-way delays 4-24 minutes) and intermittent communications,
   mainly because of orbital dynamics.  Most of the IP protocol stack
   used on the Internet, in particular reliable transport protocols and
   applications, is based on the assumptions of shorter delays and
   mostly uninterrupted communications.  This document describes the key
   characteristics, use cases, and requirements for deep space
   networking, intended to help when profiling IP protocols in such
   environment.
- **draft-ietf-v6ops-6mops-13** (new-draft, score 0, ignored_after_review) [v6ops]: [IPv6-mostly Networks: Deployment and Operations Considerations](https://datatracker.ietf.org/doc/draft-ietf-v6ops-6mops/) — This document discusses a deployment scenario called "an IPv6-mostly
   network", when IPv6-only and IPv4-enabled endpoints coexist on the
   same network (e.g. local area network (LAN)).  This approach enables
   incremental transition from dual-stack to IPv6-only networks by
   allowing IPv6-capable devices to remain IPv6-only while the network
   is seamlessly supplying IPv4 addresses to those devices that require
   them.  This document discusses the requirements, recommendations, and
   challenges associated with deploying IPv6-mostly networks in
   enterprise and public Wi-Fi environments.
- **draft-ietf-v6ops-ipv6-app-testing-11** (new-draft, score 0, ignored_after_review) [v6ops]: [Recommendations for IPv6 Testing of Applications](https://datatracker.ietf.org/doc/draft-ietf-v6ops-ipv6-app-testing/) — This document provides guidance for application developers and
   Software-as-a-Service (SaaS) providers on how to approach testing for
   IPv4-only, Dual-stack (IPv4+IPv6), and IPv6-only scenarios, including
   "IPv6-only-strict" scenarios without any connectivity towards any
   relevant IPv4 endpoint.

   The document also discusses common misconceptions about the degree to
   which Operating Systems and libraries can abstract IPv6 issues away
   and explains common regressions to avoid when deploying IPv6 support.
- **draft-ietf-v6ops-nat64-wkp-1918-11** (new-draft, score 0, ignored_after_review) [v6ops]: [Using the Well-Known IPv6 Prefix to Represent Non-Globally Reachable IPv4 Addresses](https://datatracker.ietf.org/doc/draft-ietf-v6ops-nat64-wkp-1918/) — This document modifies the deployment guidance provided in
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
- **draft-jiang-sidrops-psvro-05** (new-draft, score 0, ignored_after_review) [none]: [Route Origin Registry Problem Statement](https://datatracker.ietf.org/doc/draft-jiang-sidrops-psvro/) — Prefix hijacking, i.e., unauthorized announcement of a prefix, has
   emerged as a major security threat in the Border Gateway Protocol
   (BGP), garnering widespread attention.  To mitigate such attacks
   while supporting legitimate Multiple Origin AS (MOAS), higher
   requirements are placed on the route origin registry.  This document
   describes the limitations of existing route origin registries.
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
- **draft-jones-detached-evidence-comparison-00** (new-draft, score 0, ignored_after_review) [none]: [Reproducible Comparison Findings for Detached Evidence Handoffs](https://datatracker.ietf.org/doc/draft-jones-detached-evidence-comparison/) — This document describes a method for comparing typed claims extracted
   from separately identified artifacts after detached delivery.  It
   defines a bounded example profile with test vectors.  Findings
   distinguish integrity, comparability, agreement, and institutional
   disposition.
- **draft-jones-outerprise-handshake-01** (new-draft, score 0, ignored_after_review) [none]: [Cryptographic Handshake Profile for Fiscal-Sponsorship Onboarding and Outer Pilot Execution](https://datatracker.ietf.org/doc/draft-jones-outerprise-handshake/) — This individual Internet-Draft proposes a detached evidence exchange
   for sponsor onboarding, a bounded pilot, and an institutional review.
   A synthetic trace specifies byte-level commitments and evidence
   links.  The profile concerns evidence handling and leaves funding,
   institutional decisions, and legal eligibility to the responsible
   parties.
- **draft-jones-outerprise-paper-api-01** (new-draft, score 0, ignored_after_review) [none]: [Paper API: Detached Binding of Printed Evidence to a Digital Source](https://datatracker.ietf.org/doc/draft-jones-outerprise-paper-api/) — This document specifies two machine-readable markings for a printed
   evidence package, a relationship reference and an assertion about the
   exact digital source.  A relying party can verify an authorized
   signature and source digest offline.  The profile describes the
   limits of verification when the relying party has only paper.
- **draft-morrison-claim-currency-02** (new-draft, score 0, ignored_after_review) [none]: [Claim Currency: A Read-Time Currency Band for Claims Held in a Shared Append-Only Store](https://datatracker.ietf.org/doc/draft-morrison-claim-currency/) — Software agents that read a shared, append-only store of claims can
   cite an aged claim as though it were current, and can write new
   claims grounded on it.  This memo defines the one element two parties
   would have to agree on, the envelope a read returns for a claim.  It
   carries the assertion, the time of its grounding observation, its
   basis set, a three-state currency band (FRESH, AGING, STALE) derived
   at read time and never stored, and the evidence from which the band
   was derived.  A relying party can re-derive the band from that
   evidence.  It also states the rules under which a reader may emit an
   aged claim and under which a store must refuse a new claim that cites
   an out-of-date basis.  The memo is an Informational problem statement
   and description of one design.  It has no second implementer yet, and
   it is offered for review as an Independent Submission.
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
- **draft-rigopoulos-totp-offline-audit-00** (new-draft, score 0, ignored_after_review) [none]: [TOTP with an Offline Time Source and a Prover-Side Viewed Record](https://datatracker.ietf.org/doc/draft-rigopoulos-totp-offline-audit/) — This document updates RFC 6238.  It specifies two optional,
   backwards-compatible mechanisms for the Time-Based One-Time Password
   (TOTP) algorithm.  It specifies an Offline Time Source profile in
   which the prover derives Unix time from a local clock that has no
   network dependency, together with a declared maximum drift rate and a
   method for measuring that rate against a trusted reference.  It also
   specifies an append-only viewed record written on the prover when a
   TOTP value is displayed or copied, and optional verifier behaviour
   that uses that record to reject or flag an OTP accepted at a time-
   step the device never recorded as viewed.  The TOTP value itself is
   computed exactly as in RFC 6238.  A viewed record detects unviewed or
   wrong-step OTPs; it does not prevent acceptance unless the verifier
   checks the record.  This document is Experimental.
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
- **draft-sharma-moq-trace-context-00** (new-draft, score 0, ignored_after_review) [none]: [Trace Context Propagation for Media over QUIC Transport](https://datatracker.ietf.org/doc/draft-sharma-moq-trace-context/) — This document defines a Media over QUIC Transport (MOQT) extension
   that carries W3C Trace Context on SUBSCRIBE and FETCH requests.
   Subscribers, relays, and publishers can use it to correlate spans
   across MOQT sessions.
- **draft-stone-rtgwg-telemetry-optimization-00** (new-draft, score 0, ignored_after_review) [none]: [Telemetry-Driven Congestion Optimization](https://datatracker.ietf.org/doc/draft-stone-rtgwg-telemetry-optimization/) — This document describes Telemetry-Driven Congestion Optimization
   (TDCO), a solution in which a centralized controller uses near-real-
   time per-tunnel demand and per-interface traffic measurements to
   prevent and alleviate link overload autonomously.  The controller
   changes the paths of the tunnels under its control through existing
   mechanisms such as the Path Computation Element Communication
   Protocol (PCEP), BGP Segment Routing (SR) Policy, or NETCONF/YANG.
   TDCO avoids placing Traffic Engineering (TE) tunnels where they would
   cause overload and, when overload occurs, re-routes only as many TE
   tunnels as are needed to relieve the overload onto paths with spare
   capacity that meet their full TE constraints.

   This document describes the solution and the safety properties needed
   to operate it without operator approval of individual actions.  It
   defines no protocol extensions.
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
- **draft-xiao-fann-fast-cnp-with-proxy-06** (new-draft, score 0, ignored_after_review) [none]: [Fast Congestion Notification Packet (CNP) with Proxy](https://datatracker.ietf.org/doc/draft-xiao-fann-fast-cnp-with-proxy/) — This document describes the necessity and feasibility to introduce a
   proxy network node for the congested network node to notify the
   traffic sender of the congestion.  The proxy network node is used to
   translate the congestion notification.  The congested network node
   sends the congestion notification to the proxy network node in a
   format defined in this document, and then the proxy network node
   translates the received congestion notification to a format known by
   the traffic sender and resends the translated congestion notification
   to the traffic sender.
- **draft-zhao-scitt-state-comparison-binding-00** (new-draft, score 0, ignored_after_review) [none]: [State-Comparison Binding for Action Records](https://datatracker.ietf.org/doc/draft-zhao-scitt-state-comparison-binding/) — An action record can say which controlled state was in force when an
   artefact was produced.  It usually cannot say _which state the record
   was compared against_, so the question "is the state that was in
   force still the state now?" has to be answered by asking the producer
   at verification time.

   This document defines one field, compared_state, and four processing
   rules, so that a verifier can decide the state question from the
   record alone, and so that a later comparison is expressible as a new
   sealed revision rather than an edit.

   This is a field definition, not a framework.  It adds nothing to the
   envelope, the lifecycle, or the absence taxonomy of the profiles it
   references.
- **draft-zhu-idr-bgp-ha-00** (new-draft, score 0, ignored_after_review) [none]: [Cross-Device High Availability for BGP Sessions Using BFD](https://datatracker.ietf.org/doc/draft-zhu-idr-bgp-ha/) — Some BGP deployments cannot rely on peers to negotiate Graceful
   Restart.  An operator may instead want a standby routing instance on
   a separate device to continue an existing BGP connection and its
   associated Bidirectional Forwarding Detection (BFD) session after the
   active device fails, without changes at the peer.  This document
   describes the deployment problem, the conditions under which takeover
   can be attempted, and how to verify continuity as observed by the
   peer.  It does not specify a replication protocol, change BGP or BFD
   on the wire, or claim lossless forwarding.  It provides operational
   criteria that can be applied independently of how the underlying TCP
   connection is preserved.
- **draft-zhu-tcpm-tcp-ha-00** (new-draft, score 0, ignored_after_review) [none]: [Peer-Transparent High Availability for Established TCP Connections](https://datatracker.ietf.org/doc/draft-zhu-tcpm-tcp-ha/) — This document describes the conditions under which a standby device
   can continue an established TCP connection after failure of the
   active device, without requiring changes at the remote TCP endpoint.
   It distinguishes connection continuity from application recovery and
   specifies observations for evaluating a failover attempt.  It defines
   no new TCP option, state transfer protocol, or interoperability
   requirement.

## Errors / fetch failures

_None._
