# IETF Identity + AI Standards Watch

Date: 2026-12-31

## Read now

- **draft-das-ai-chip-semiconductor-sec-final-00** (new-draft, score 36, trust_infrastructure) [none]: [AI Chip and Semiconductor Security: Combined Receiver-Bound Execution Finality, Evidence Continuity and Cryptographic State Transitions](https://datatracker.ietf.org/doc/draft-das-ai-chip-semiconductor-sec-final/) — Individually eligible optimizations can conflict when composed.  A
   state projection may remove the witness required by a replacement
   receipt; evidence reclamation may discard a verifier needed by a
   cryptographic migration; a retry after a reset may confuse a selected
   representation with native acceptance.  The joint system must
   preserve all original authority and consequence obligations, not
   simply pass each isolated optimization test.

   This document proposes a composed receiver-bound finality model
   integrating contract-qualified state projection, evidence continuity
   and reclamation, and assurance-preserving representation transitions.
   An independently derived composite obligation set governs
   preparation, qualification and guarded publication.  The native
   receiver checks current authority and original occurrence
   independently, records one-use consumption, and retains unknown or
   unresolved outcomes across failures until exact closure evidence is
   available.

   The model provides common binding, ordering and negative-control
   criteria for interoperable application records; it seeks efficiency
   without asserting that reliable transport, authorization, signature
   verification or transparency alone establishes a consequential
   effect.

   Potential IETF working-group relevance: ACE (Authentication and
   Authorization for Constrained Environments) and OAuth (Web
   Authorization Protocol) may provide authorization context for
   requests whose exact original occurrence is independently checked at
   the receiving execution boundary.  RATS (Remote ATtestation
   ProcedureS) may support appraisal of selected-state, custody and
   verifier-compatibility evidence.  COSE (CBOR Object Signing and
   Encryption) may protect the associated typed receipt and evidence
   manifests.  SCITT (Supply Chain Integrity, Transparency, and Trust)
   may assist with transparent registration of relevant immutable
   software or firmware provenance manifests.  The proposed composite
   qualification integrates state compression, evidence continuity and
   representation transitions without treating authorization,
   attestation or transparency receipts as native execution finality.
   The relationships are independent technical proposals for discussion,
   not working-group adoption or charter approval.

   This is an individual Informational Internet-Draft proposed for
   discussion.  It does not modify existing RFC semantics, assert IETF
   adoption or validated interoperability, or request IANA assignments.

   https://zenodo.org/records/25621248 (Primary public disclosure record
   for this work; Indian provisional application 202631154928, filed 23
   December 2026).

   https://zenodo.org/records/25620795 (Companion public disclosure
   record for the same 23 December 2026 filing pair; Indian provisional
   application 202631155114).

   Foundational related international application PCT/IB2026/055615 is
   published at WIPO PATENTSCOPE as WO 2026/150382 A2.  These are
   pending applications only; no patent grant is asserted or implied.
- **draft-ietf-rats-vpea-01** (new-draft, score 34, trust_infrastructure) [rats]: [Verifiable Proof of Environment Attestation Profile](https://datatracker.ietf.org/doc/draft-ietf-rats-vpea/) — Operators of regulated, sovereign, and high-assurance deployments
   require hardware-rooted, machine-verifiable proof that a workload
   executes in its approved environment.  Current remote attestation
   mechanisms address two relevant properties in isolation: platform
   integrity — that the hardware and software stack are in an approved,
   untampered state — and physical residency — that the hardware resides
   within an approved geographic boundary.  Neither property alone is
   sufficient: integrity without residency permits a valid platform to
   operate outside approved boundaries; residency without integrity
   permits a compromised platform to claim valid placement.

   This document defines the *Verifiable Proof of Environment
   Attestation Profile (V-PEA)*, a profile of the RATS Architecture (RFC
   9334) in which a platform binds location Claims to its own integrity
   Evidence in a single Evidence structure (lah-bundle) signed by a TPM
   quote.  V-PEA does not generate location Claims: they are produced by
   location sources, such as GNSS receivers, mobile network operators,
   or timing-based anchors, and V-PEA binds them to the particular
   platform that will receive a credential or key.  V-PEA defines two
   Evidence dimensions: *WHAT* — hardware provenance (TPM Attestation
   Key registered and manufacturer-endorsed), platform integrity
   (firmware and OS state matching reference values), and workload agent
   software integrity (binary digest matching an approved value); and
   *WHERE* — physical residency within an approved geographic boundary,
   as reported by one or more location sources.  A single TPM quote
   binds WHAT and WHERE into one signed statement: neither dimension can
   be forged or transplanted without invalidating the other.  This
   document specifies the binding for TPM 2.0; the binding does not
   depend on a TPM, and other platform roots of trust can provide it.

   For the WHERE dimension, V-PEA supports Transparent Zero-Knowledge
   Proofs (ZKPs), enabling an Attester to prove geographic compliance
   without disclosing precise coordinates.  A positive V-PEA Attestation
   Result enables a Relying Party to issue hardware-rooted credentials
   or authorize operations — combining verified execution environment
   (WHAT) with verified physical placement (WHERE) — before releasing
   sensitive assets or granting access.  Integration with workload
   identity systems is described in the WIMSE Integration appendix.

   V-PEA's platform-integrity and geographic-residency assurance applies
   across workload types.  An informative AI inference example shows how
   application-defined numerical execution conditions and configurations
   evaluated against response-time requirements can be associated with
   the appraised platform through complementary evidence and controls.
   Model measurement definitions, evaluation criteria and application
   enforcement remain external to this profile.
- **draft-das-ai-chip-semiconductor-sec-recov-00** (new-draft, score 33, trust_infrastructure) [none]: [AI Chip and Semiconductor Security: Fault-Qualified Evidence Custody, Shared Recovery Service and Degraded Admission](https://datatracker.ietf.org/doc/draft-das-ai-chip-semiconductor-sec-recov/) — Evidence can be physically rotated, striped, copied or reconstructed
   to reduce protected resource overhead, but a successful decode does
   not establish that the original role, provenance, custody and access
   restrictions survived.  Recovery also competes for shared services
   under faults whose effects may not yet be distinguishable when a
   decision is required.

   This document proposes fault-qualified evidence custody, common
   causal recovery and degraded admission.  It binds original evidence
   identity and independent role to actual placement, orientation and
   fragment observations; qualifies survivor support and ambiguity/
   precision resources against co-occurring fault histories; and
   reserves a common rescue policy.  Degraded optional work is allowed
   only within the independently supported residual envelope.

   The draft distinguishes mathematical reconstruction from
   independently qualified custody and native authorization.  It
   provides candidate evidence records, recovery transitions and
   negative cases, aiming to share physical backing and recovery
   resources without losing unresolved evidence or mandatory service.

   Potential IETF working-group relevance: RATS (Remote ATtestation
   ProcedureS) may support appraisal of independently observed custody,
   source provenance, survivor support and fault-qualified recovery
   context.  OPSAWG (Operations and Management Area Working Group) may
   be relevant to operational visibility of degraded AI-chip states,
   qualified remaining capacity, recovery progress and unresolved
   duties.  COSE (CBOR Object Signing and Encryption) may authenticate
   source-specific custody and recovery manifests; SCITT (Supply Chain
   Integrity, Transparency, and Trust) may provide relevant transparency
   context for software or firmware supply-chain custody records.  ACE
   (Authentication and Authorization for Constrained Environments) may
   provide independent access authorization for optional operations that
   still require local recovery-feasibility checks.  This proposal
   separates reconstruction, custody qualification and native admission;
   it does not standardize hardware recovery or imply working-group
   adoption.

   This is an individual Informational Internet-Draft proposed for
   discussion.  It does not modify existing RFC semantics, assert IETF
   adoption or validated interoperability, or request IANA assignments.

   https://zenodo.org/records/25620795 (Primary public disclosure record
   for this work; Indian provisional application 202631155114, filed 23
   December 2026).

   https://zenodo.org/records/25621248 (Companion public disclosure
   record for the same 23 December 2026 filing pair; Indian provisional
   application 202631154928).

   Foundational related international application PCT/IB2026/055615 is
   published at WIPO PATENTSCOPE as WO 2026/150382 A2.  These are
   pending applications only; no patent grant is asserted or implied.
- **draft-das-ai-agent-cybersecurity-critical-systems-00** (new-draft, score 27, trust_infrastructure) [none]: [Cybersecurity for Critical Autonomous AI Systems: Protecting High-Value Payments, Defence and Power Grids at the Point of Action](https://datatracker.ietf.org/doc/draft-das-ai-agent-cybersecurity-critical-systems/) — Problem: this document addresses a cybersecurity gap.  Autonomous AI
   agents are beginning to act in critical systems such as high-value
   payments, defence support and power grids, where a wrong action can
   be severe and hard to reverse.  An attacker who influences an agent
   can cause a harmful action that is still correctly authenticated and
   permitted.  The approved action may also be changed, outdated,
   repeated or sent by another path before it takes effect.

   Why conventional controls are not sufficient alone: guardrails judge
   text, identity systems judge the caller, sandboxes limit reach,
   attestation judges the environment, and logs record events
   afterwards.  Each decides at a different point about a different
   object.  None of them, by itself, establishes that this exact action
   is authorized at the moment and place where it takes effect.

   Solution: this document describes a patent-pending cybersecurity
   concept that checks each high-risk action at the point where it takes
   effect.  The agent only proposes.  An independent issuer grants
   authority for one exact action.  The receiver rebuilds the action
   from the real request, checks that the authority is still current,
   and commits the effect together with a single-use record where its
   transaction boundary allows.  Uncertain results are reported as
   unresolved and are not blindly retried.  Work that depends on a
   compromised component can be held while unrelated work continues.

   The document defines a threat model, data objects, processing rules
   and a worked example, applies them to the three domains, and compares
   the approach with existing solutions.  Weapon control and fast
   protective functions are out of scope.  It is relevant to the OAUTH,
   WIMSE, AGENTPROTO, RATS, SCITT, COSE and HTTPAPI working groups.  It
   complements their work and does not replace it.  The related
   applications are pending; no granted patent is asserted.

   Related public technical disclosures by the author:

   *  https://zenodo.org/records/25630029
   *  https://zenodo.org/records/25182127
   *  https://zenodo.org/records/25146270
- **draft-das-ai-agent-mcp-threat-defense-00** (new-draft, score 27, authorization) [none]: [AI Agent Cybersecurity Against Prompt Injection, MCP Tool Poisoning and Unauthorized Actions: Execution-Boundary Authorization, Threat Models and Mitigations](https://datatracker.ietf.org/doc/draft-das-ai-agent-mcp-threat-defense/) — Based on Sangam Kumar Das's foundational Mothership PCT/
   IB2026/055615, filed 4 June 2026 and published on 16 July 2026
   through WIPO PATENTSCOPE as WO 2026/150382 A2.  The inventor reports
   Zenodo disclosure on 30 July 2026; the specific dated record is not
   independently verified.  Foundational sources: https://zenodo.org/
   records/25321668 and https://zenodo.org/records/24767451.
   Cybersecurity disclosures: https://zenodo.org/records/25146270 and
   https://zenodo.org/records/25182127.  Top 10 questions this draft
   answers: 1.  What problem does this draft address that AI guardrails
   alone do not solve? 2.  What is the threat model if the AI model,
   tool and orchestration are compromised? 3.  Why is a valid MCP tools/
   call not automatically an execution mandate? 4.  Can conventional
   secure-by-design controls achieve the same guarantee? 5.  How does
   OAuth Rich Authorization Requests fit? 6.  How can indirect prompt
   injection in retrieved content be mitigated at the governed execution
   boundary? 7.  How can tool-description poisoning be mitigated at the
   governed execution boundary? 8.  How can server-side request forgery
   (SSRF) and redirect be mitigated at the governed execution boundary?
   9.  What is the non-effecting reconciliation interface? 10.  Which
   application conditions invalidate the claimed protective effect?  An
   authenticated AI agent or correctly formatted MCP tool call can still
   request an unauthorized action.  This individual informational draft
   examines protected execution-boundary authorization against prompt
   injection, tool poisoning, excessive agency, credential abuse,
   supply-chain change and insecure inter-agent communication.  The
   threat model treats agent reasoning and intermediate tool output as
   untrusted, and qualifies actual operations through independent
   authority, frozen descriptors, current identity and lineage, bounded
   exposure, one-use acceptance and outcome reconciliation.  It contains
   45 defensive threat scenarios, 150 technical FAQs, source-page
   locators and a limited offline experiment.  OWASP agentic risks are a
   taxonomy, not certification.  OAuth, RATS and ACE provide relevant
   protocol context; no universal prevention or new wire standard is
   claimed.
- **draft-das-ai-chip-semiconductor-sec-crypt-00** (new-draft, score 27, trust_infrastructure) [none]: [AI Chip and Semiconductor Security: Assurance-Preserving Adaptive Cryptographic Representations for Execution Evidence](https://datatracker.ietf.org/doc/draft-das-ai-chip-semiconductor-sec-crypt/) — Evidence-heavy distributed applications can incur repeated
   signatures, witness transfers, storage and verifier work.  Selecting
   the smallest encoding or fewest signatures without checking
   independent source roles, verifier coverage, key epochs and
   disclosure policy can silently reduce assurance, particularly during
   migration or failure recovery.

   This document proposes selection among alternative cryptographic
   evidence representations under an explicit assurance contract.  The
   receiver qualifies source-role incidence, directional verifier
   compatibility, original key and compromise provenance, mandatory
   verification paths, security requirements and disclosure constraints
   before comparing cost.  A guarded transition reserves coexistence and
   recovery support; an invalidated or incomplete plan is rejected or
   reverted to an independently qualified fallback.

   The objective is assurance-preserving reduction of evidence footprint
   and processing cost, not a new cryptographic primitive or a claim
   that aggregation proves role independence.  Native authorization and
   actual consequence observation remain separate from evidence
   verification.

   Potential IETF working-group relevance: COSE (CBOR Object Signing and
   Encryption) could provide the cryptographic representation context
   for authenticating alternative evidence forms while preserving their
   original source and verifier requirements.  CBOR (Concise Binary
   Object Representation Maintenance and Extensions) may support
   deterministic, bounded encodings of assurance contracts and signed
   evidence manifests for resource-limited AI chips.  RATS (Remote
   ATtestation ProcedureS) may be relevant when a verifier or relying
   party appraises the provenance, scope and compatibility of a selected
   evidence representation.  SCITT (Supply Chain Integrity,
   Transparency, and Trust) may be relevant to recording immutable
   provenance manifests for software or firmware supply-chain evidence
   when representations are changed.  The proposed assurance-qualified
   selection and native execution gate remain local application
   mechanisms; none of these relationships implies working-group
   adoption or charter approval.

   This is an individual Informational Internet-Draft proposed for
   discussion.  It does not modify existing RFC semantics, assert IETF
   adoption or validated interoperability, or request IANA assignments.

   https://zenodo.org/records/25621248 (Primary public disclosure record
   for this work; Indian provisional application 202631154928, filed 23
   December 2026).

   https://zenodo.org/records/25620795 (Companion public disclosure
   record for the same 23 December 2026 filing pair; Indian provisional
   application 202631155114).

   Foundational related international application PCT/IB2026/055615 is
   published at WIPO PATENTSCOPE as WO 2026/150382 A2.  These are
   pending applications only; no patent grant is asserted or implied.
- **draft-ezell-wimse-delegation-interop-profile-03** (new-draft, score 27, agent_identity) [none]: [Interoperability Profile for Cross-Runtime Agentic Delegation and Execution Provenance](https://datatracker.ietf.org/doc/draft-ezell-wimse-delegation-interop-profile/) — Autonomous and semi-autonomous AI agent workflows increasingly span
   multiple execution runtimes, tool servers, and trust boundaries.
   Delegation across these hops introduces security and operational
   hazards when identity, scope attenuation, proof-of-possession, replay
   protection, revocation state, and execution provenance are enforced
   inconsistently or interpreted differently by inline policy gates and
   downstream audit systems.

   This document defines a concrete, deterministic HTTP and JSON
   interoperability profile for cross-runtime agentic delegation and
   execution provenance over Workload Identity in Multi-System
   Environments (WIMSE) and OAuth 2.0 / DPoP mechanisms.  It establishes
   canonical claim and header conventions, fail-closed verification
   rules, single-use grant lifecycle state handling (including lost-
   response retry ambiguity), structured audit record correlation, and a
   baseline conformance test matrix.
- **draft-leal-portable-proof-01** (new-draft, score 26, core_identity) [none]: [Portable Proof: A Vendor-Neutral Record for Agent Authority and Action](https://datatracker.ietf.org/doc/draft-leal-portable-proof/) — AI agents act across application boundaries using credentials that
   may not describe who authorized a particular action, what scope
   applied, or whether the authority was current when the action was
   dispatched.  Existing logs and session tokens are often bound to one
   service and cannot be verified offline by another party.  This
   document defines the Portable Proof record model: a canonical JSON
   subset, a deterministic content identifier called qHash, an
   algorithm-agile signed envelope, and a verification procedure for
   records about identity, delegation, authority decisions, and actions.
   It keeps the record separate from local trust policy and from any
   claim about an effect outside the statement the issuer signed.  The
   model is vendor-neutral and framework-neutral and does not require a
   blockchain.  CAIP-380 is referenced as the multichain profile for
   did:pkh identifiers and wallet-signed requests.  The document
   separates the local dispatch decision from a relying party's
   appraisal of the evidence at use time, and it keeps positive denial,
   expired authority, stale observations, and unavailable evidence
   distinct.  This is an individual Internet-Draft and is not an IETF
   standard.
- **draft-das-ai-chip-alf-authority-00** (new-draft, score 25, trust_infrastructure) [none]: [Protected Execution Authority for AI Agents, Semiconductor Chips, Networks, and Digital Payments: Decision-Logic Verification and Control at the Point of Action](https://datatracker.ietf.org/doc/draft-das-ai-chip-alf-authority/) — This document describes protected execution authority: the structural
   separation of computation from the permission to produce an actual,
   externally effective result.  Computation, inference, model serving,
   ranking, preparation and routing may proceed freely in untrusted,
   partially trusted, remote or third-party environments, but a computed
   result carries no operational or legal effect merely by having been
   computed.  Algorithmic Logic Fingerprints (ALFs) represent selected
   execution-relevant decision logic, or in a second family the
   effective model state including normalised weights, architecture
   descriptor and quantization state, allowing a protected verifier to
   check correspondence with an approved logic identity, approved
   behavioural class or approval record.  This is behavioural
   attestation and runtime logic verification rather than a source-code
   hash, model-weight hash, package checksum, watermark or provenance
   marker, and it requires no disclosure of source code, model
   parameters or training data.  Execution handles and execution
   authorization scope objects bind permitted operations to purpose,
   jurisdiction, runtime context, temporal validity, quantitative limits
   and applicable revocation conditions, establishing scope-bound,
   context-bound authorization rather than a general entitlement.

   An independently isolated authority domain — a trusted execution
   environment, hardware security module, secure element or equivalent
   cryptographically isolated enforcement domain rooted in a hardware
   root of trust — revalidates the current runtime logic and execution
   scope at the point of action, independently of any earlier admission
   or request-time authorization check.  The enforcement position is the
   execution-finality boundary: the commit point, write-ahead log
   durability barrier, ledger append point, settlement finalization
   point, network transmission commit, output-release interface, storage
   flush or actuator command issuance after which the operation cannot
   truthfully be said not to have occurred.  Rather than issuing an
   authorization decision that downstream components are expected to
   honour, the domain withholds or releases the cryptographic capability
   that the enforcing interface structurally requires, so that
   effectuation without release is technically impossible regardless of
   application logic, orchestration layer, privilege level, network
   position or presented credentials.  Enforcement is therefore non-
   bypassable mediation with default-deny, fail-closed behaviour as an
   architectural invariant rather than a configuration setting.

   Disclosed mechanisms include protected, non-extractable key custody;
   attestation-conditioned and policy-bound capability release; purpose-
   bound and jurisdiction-bound data use established by irreversible
   collection-time binding that persists through derived artifacts;
   ledger-anchored validation receipts generated for both allow and deny
   outcomes before effectuation in applicable variants, giving tamper-
   evident, append-only, non-repudiable audit evidence that precedes
   rather than follows the effect; sealed authority state maintained
   inside the enforcement domain with monotonic counters, rollback
   resistance and anti-replay protection; and single-use authorization
   by consumption, in which the authorization artifact is destroyed at
   the instant of use so that no credential persists long enough to be
   intercepted, relayed, replayed, cached or duplicated.  The
   architecture is positioned to complement, not replace, confidential
   computing, confidential virtual machines, secure key release, remote
   attestation and AI and semiconductor platform security, by
   independently governing output release, model inference response,
   agent tool invocation and downstream action gates, network
   transmission and egress, cross-border data processing and transfer,
   database commit and transaction settlement, and physical actuation
   and industrial control.
- **draft-das-ai-chip-semiconductor-sec-recl-00** (new-draft, score 24, trust_infrastructure) [none]: [AI Chip and Semiconductor Security: Cryptographically Qualified Evidence Reclamation and Continuation Preservation](https://datatracker.ietf.org/doc/draft-das-ai-chip-semiconductor-sec-recl/) — Protected receipts and logs grow over time, but deleting records
   because of age, local completion flags or storage pressure can erase
   the exact answer needed to prevent replay, resolve an earlier
   consequence or prove continuing custody.  A signed substitute or
   inclusion receipt proves only its own scoped statement, not that
   every required historical query and permitted recovery path survives.

   This document proposes a qualified evidence-reclamation protocol.
   The receiver derives the required historical and continuation
   queries, verifies replacement equivalence and fault-qualified
   survival, publishes a durable substitute while retaining the
   original, drains references and holds, and independently authorizes
   physical deletion.  An unknown deletion or unresolved original
   obligation remains represented rather than being converted to
   closure.

   The intended benefit is reclamation of genuinely redundant protected
   state while preserving historical accountability, stale-access
   exclusion and recoverability.  The draft provides a typed retirement
   state machine, replacement manifest, worked negative controls and
   conformance criteria.

   Potential IETF working-group relevance: SCITT (Supply Chain
   Integrity, Transparency, and Trust) may provide transparency context
   for registering immutable source and replacement manifests where
   software or firmware supply-chain evidence is involved.  RATS (Remote
   ATtestation ProcedureS) may support appraisal of scoped evidence-
   custody and qualified survivor claims.  COSE (CBOR Object Signing and
   Encryption) may authenticate replacement manifests and role-specific
   evidence references.  OPSAWG (Operations and Management Area Working
   Group) may be relevant to reporting retention holds, custody
   transitions, unresolved deletion states and protected storage
   pressure.  The proposed receiver-local reclamation procedure
   independently checks historical query continuity, outstanding
   obligations and fault-qualified survival before physical deletion; an
   authenticated or transparency receipt alone does not authorize
   erasure.  This mapping does not imply working-group adoption.

   This is an individual Informational Internet-Draft proposed for
   discussion.  It does not modify existing RFC semantics, assert IETF
   adoption or validated interoperability, or request IANA assignments.

   https://zenodo.org/records/25621248 (Primary public disclosure record
   for this work; Indian provisional application 202631154928, filed 23
   December 2026).

   https://zenodo.org/records/25620795 (Companion public disclosure
   record for the same 23 December 2026 filing pair; Indian provisional
   application 202631155114).

   Foundational related international application PCT/IB2026/055615 is
   published at WIPO PATENTSCOPE as WO 2026/150382 A2.  These are
   pending applications only; no patent grant is asserted or implied.
- **draft-bailey-scitt-agent-session-receipt-01** (new-draft, score 23, trust_infrastructure) [none]: [Causal Provenance Receipts for Agent Sessions: A SCITT Profile](https://datatracker.ietf.org/doc/draft-bailey-scitt-agent-session-receipt/) — This document updates draft-bailey-scitt-agent-session-receipt-00,
   defining a Supply Chain Integrity, Transparency, and Trust (SCITT)
   payload profile for deterministic agent session provenance.  It binds
   an agent session's lifecycle (grant, kernel-confined execution,
   mediated egress byte counts, host-observed mounted-file read sets,
   termination, and revocation or supersession) to offline-verifiable
   cryptographic evidence compatible with COSE (RFC 9052), CWT
   (RFC 9597), COSE Receipts (RFC 9942), SCITT Architecture (RFC 9943),
   COSE Key Thumbprints (RFC 9679), and ML-DSA (RFC 9964).  It preserves
   strict verifier honesty: a verifier checks signatures, canonical
   digests, chain links, and externally pinned head commitments; it does
   not assert physical ground truth outside its measurement boundary.
- **draft-das-agent-security-finality-00** (new-draft, score 23, authorization) [none]: [Beyond AI Guardrails and Zero Trust: Execution Finality Architecture for Unauthorized-Effect Prevention, Causal Security Guarantees, and Comparison with Existing Security Mechanisms](https://datatracker.ietf.org/doc/draft-das-agent-security-finality/) — Execution Finality Architecture is based on Sangam Kumar Das's
   foundational Mothership, international patent application PCT/
   IB2026/055615, filed 4 June 2026 and published as WO 2026/150382 A2
   on 16 July 2026 through WIPO PATENTSCOPE.  The inventor reports an
   additional public disclosure through Zenodo on 30 July 2026.
   Foundational Mothership archive and source-access links: updated
   technical disclosure https://zenodo.org/records/25321668; PCT
   collection https://zenodo.org/records/24767451.  These are later
   archive access records; the specific 30 July 2026 Zenodo record has
   not been independently identified.  Top 15 questions this draft
   answers: 1.  What exactly is Execution Finality Architecture? 2.  How
   are computation, authorization and effectuation different? 3.  What
   is a Candidate Act, and why is it kept non-effective? 4.  Why commit
   validation evidence before capability availability? 5.  What does the
   Finality Sink actually do, including reconstruction? 6.  Where should
   the Finality Sink be positioned, and what must it cover? 7.  What
   does 'sink-side reconstruction' actually mean in the original JSON?
   8.  Does the foundational architecture require a separate receiver-
   side reconstruction protocol? 9.  Is Execution Finality Architecture
   just old security mechanisms repackaged? 10.  How does Execution
   Finality Architecture differ from NIST Zero Trust? 11.  Can Zero
   Trust and OAuth protect the exact payment? 12.  Can cached token
   introspection outlive a revocation? 13.  Does a valid MCP tool call
   carry permission to act? 14.  Does prompt-injection filtering
   guarantee user intent? 15.  How can Execution Finality Architecture
   help contain MCP tool attacks, prompt injection, tool poisoning,
   credential misuse and other AI-agent cybersecurity threats, and what
   limitations remain?  An authenticated agent can still propose an
   unauthorized external action.  This document examines how a Candidate
   Act remains non-effective until protected validation, state handling,
   committed evidence, scoped non-bearer authority and Finality Sink
   verification establish bounded effectuation.  It differentiates the
   causal structure from Zero Trust, OAuth, transaction authorization,
   AI guardrails, sandboxing, attestation and capability systems,
   including conditions for equivalence.  The Top 15 questions this
   draft answers introduce 150 technical FAQs, 32 supplemental AI-agent
   and MCP threat analyses, ten industry case studies and a reproducible
   experiment.  OAuth, RATS and ACE relevance is discussed.  No
   universal attack prevention or new standardized protocol is claimed.
- **draft-goswami-agentic-jwt-02** (new-draft, score 23, authorization) [none]: [Secure Intent Protocol: JWT Compatible Agentic Identity and Workflow Management](https://datatracker.ietf.org/doc/draft-goswami-agentic-jwt/) — This document specifies Agentic JSON Web Token (Agentic JWT), as an
   extension to OAuth 2.0 that addresses authorization challenges unique
   to autonomous agentic AI systems.  This protocol solves the problem
   of Zero-Trust drift due to non-deterministic Agentic AI clients
   causing separation between user's (resource owner's) intent and
   client application's actions.

   Traditional OAuth 2.0 assumes that client applications faithfully
   represent user intent when requesting authorization.  This assumption
   breaks down when autonomous AI agents dynamically generate workflows,
   create sub-agents, and make authorization decisions without
   continuous human oversight.  We term this the "intent-execution
   separation problem."

   Agentic JWT introduces three mechanisms to address this problem: (1)
   cryptographic agent identity through agent checksums (based on
   agent's system prompts, tools and configurations), (2) workflow-aware
   token binding that links user intent to agent execution, and (3) a
   new OAuth 2.0 grant type (agent_checksum) for secure token issuance,
   (4) a flavor of PoP (Proof-of-Possession) at the level of an agentic
   identity to prevent token replays by other agents in the same multi-
   agent process.

   This specification enables Zero-Trust security principles in multi-
   agent systems while maintaining backward compatibility with existing
   OAuth 2.0 infrastructure.  The security analysis and experimental
   validation are described in the companion research paper.
- **draft-wei-aic-jwt-03** (new-draft, score 23, authorization) [none]: [AI Agent Identity Certificate (AIC) JSON Web Token Profile](https://datatracker.ietf.org/doc/draft-wei-aic-jwt/) — The AI Agent Identity Certificate (AIC) defines a data model in which
   the cryptographic identity of an AI agent is bound to a responsible
   principal, together with a structured capability container,
   delegation mode, authorization constraints, and principal-signed
   delegation evidence.  The normative definition of this model is
   specified by the AIC specification, where it is encoded in ASN.1 and
   carried in X.509 certificates, enabling authorization decisions at
   the transport layer, including fully offline operation.

   Many HTTP, web, and OAuth 2.0 (RFC 6749) deployments cannot present
   X.509 certificates at the transport layer.  This document therefore
   defines AIC-JWT as a JWT-based application-layer representation of
   the AIC data model defined by the AIC specification.  AIC-JWT is a
   companion representation, not a replacement for the X.509 form and
   not a new authorization model.

   AIC-JWT uses the standard JWT (RFC 7519) and JWS (RFC 7515)
   mechanisms as its carrier and cryptographic envelope.  Its
   authorization semantics are inherited from the AIC model rather than
   defined by JWT or OAuth.  In particular, the outer AIC-JWT is issuer-
   signed and carries the principal-signed DA JWT as the value of the
   top-level da claim, preserving the two-layer signature model of AIC.

   The normative content of this document is limited to:

   *  a mapping from the X.509 AIC extension fields to JWT claims that
      preserves the AIC data model and its two-layer signature model;

   *  representation and key-binding rules for the principal-signed
      DelegationAuthorization;

   *  validation rules for AIC-JWT, including claim consistency,
      audience, and key-binding checks; and
   *  a thin OAuth 2.0 consumption profile defining presentation of the
      DA at a token endpoint as an RFC 7523 JWT bearer authorization
      grant and the projection of the AIC authorized and representative
      delegation modes into OAuth roles.
- **draft-das-ai-cyber-threat-mitigation-00** (new-draft, score 22, agent_identity) [none]: [AI Cybersecurity Threat Models and Mitigations: OWASP Agentic Risks, MCP Security, Zero Trust, Protected Execution and Cross-Layer Cyber Resilience](https://datatracker.ietf.org/doc/draft-das-ai-cyber-threat-mitigation/) — Based on Sangam Kumar Das's Mothership PCT/IB2026/055615, filed 4
   June 2026 and published 16 July 2026 as WO 2026/150382 A2 through
   WIPO PATENTSCOPE.  The inventor reports Zenodo disclosure on 30 July
   2026; the specific dated record remains unverified.  Foundational
   archives: https://zenodo.org/records/25321668 and https://zenodo.org/
   records/24767451.  Cybersecurity disclosures: https://zenodo.org/
   records/25146270 and https://zenodo.org/records/25182127.  Top 10
   questions this draft answers: 1.  How can AI cybersecurity prevent
   unauthorized consequences even when a model is compromised? 2.  What
   distinguishes execution finality architecture from zero trust, OAuth
   and sandboxing? 3.  Can this architecture mitigate OWASP agentic
   risks and MCP tool attacks? 4.  Where must security checks occur
   across software, distributed services and AI chips? 5.  How can a
   security reviewer distinguish stopped, contained and uncovered
   threats? 6.  How can revocation stop malicious AI actions while
   preserving essential services? 7.  What evidence proves an
   unauthorized transfer or resource mutation did not occur? 8.  How can
   recovery prevent stale authority, poisoned memory and repeat effects
   after a crash? 9.  How can researchers evaluate cascading failures,
   resource exhaustion and availability? 10.  What minimum tests and
   evidence are necessary before claiming cyber resilience?  This
   individual informational draft examines preventing unauthorized
   effects despite compromised AI agents, MCP tools or delegated
   workloads.  It consolidates 100 defensive scenarios across
   application, native hardware and distributed boundaries, provides 200
   technical FAQs and an evidence-driven risk treatment framework.  It
   differentiates prevention from detection, containment, reconciliation
   and residual risk.  OAuth, RATS, ACE and OPSAWG are relevant
   discussion contexts; OWASP and ENISA are risk-language sources, not
   endorsers.  No universal attack prevention, adoption or new wire
   standard is claimed.
- **draft-wei-aic-identity-cert-03** (new-draft, score 21, core_identity) [none]: [AI Agent Identity Certificate (AIC) Extension for X.509 v3](https://datatracker.ietf.org/doc/draft-wei-aic-identity-cert/) — This document defines the AI Agent Identity Certificate (AIC)
   Extension for X.509 v3 certificates.  The AIC extension enables
   binding of an AI Agent's cryptographic identity to a natural person
   (principal), providing cryptographic evidence that can support
   attribution of AI-autonomous actions to a principal.  This
   specification intentionally separates cryptographic delegation from
   authorization semantics: AIC defines the cryptographic binding
   between agent and principal, while all capability and policy
   semantics are defined externally by vendors, industries, or
   regulators.  The extension is identified by the IANA Private
   Enterprise Number 66257 assigned to the document author's
   organization.

   The AIC extension carries agent identity fields (agentId,
   delegationMode), a principal identifier (principalUid) linking the
   agent to the authorizing principal, a container-based capability
   declaration, authorization boundary constraints, and delegation
   authorization evidence with replay protection.  The
   DelegationAuthorization signature algorithm supports classical
   signatures, pure ML-DSA (FIPS 204), and Composite ML-DSA (hybrid
   post-quantum/classical signatures).  A companion
   PrincipalAuthorization extension anchors Principal-side grant
   declarations and delegation policies.  An authorizationConstraints
   container provides offline-verifiable execution boundaries (IP range,
   window).  An extensibility framework allows vendor-specific and user-
   specific metadata.

   This document specifies the ASN.1 module, OID registration, field
   semantics, delegation model, and extensibility framework.  Security
   considerations for deployment in regulated enterprise environments
   are discussed.
- **draft-das-ai-chip-semiconductor-sec-state-00** (new-draft, score 20, trust_infrastructure) [none]: [AI Chip and Semiconductor Security: Contract-Qualified Compression of Protected Execution State in Distributed Systems](https://datatracker.ietf.org/doc/draft-das-ai-chip-semiconductor-sec-state/) — Distributed enforcement points maintain repeated authorization
   fields, versioned facts and outstanding consequence records.
   Reducing their footprint through deduplication or projection is risky
   when the observable positive fields omit denial predicates,
   independent provenance, dependencies, or already-consumed
   occurrences.  Even a correct compressed view may cease to be current
   before a receiver acts.

   This document proposes contract-qualified protected-state projection.
   An independent registrar identifies the mandatory positive and
   negative queries and their origins; a candidate is qualified against
   the exact receiver, original occurrence, authoritative root and
   semantic generation.  External support is pinned, guard-breaking
   mutations have exact escape representations, and source/candidate
   coexistence is reserved before guarded selection.  Native one-use
   acceptance and consequence closure remain independent of selection.

   The intended benefit is smaller protected representations and bounded
   witness accesses without substituting a layout version for
   authorization or turning missing evidence into an affirmative
   decision.  The draft supplies candidate records, state transitions,
   counterexamples and conformance criteria.

   Potential IETF working-group relevance: RATS (Remote ATtestation
   ProcedureS) may provide an appraisal context for evidence of a
   selected protected-state projection, its exact generation, original
   dependencies and qualified witnesses.  ACE (Authentication and
   Authorization for Constrained Environments) and OAuth (Web
   Authorization Protocol) may provide access-authorization context for
   receivers that independently evaluate current positive and negative
   authority predicates before native one-use acceptance.  CBOR (Concise
   Binary Object Representation Maintenance and Extensions) may support
   bounded deterministic representation of projection contracts and
   witness references for constrained AI-chip services.  The proposed
   local projection and guarded publication mechanism seeks to reduce
   protected-state cost without changing access-token or attestation
   semantics.  These relationships are suggested for discussion and do
   not imply working-group adoption or charter approval.

   This is an individual Informational Internet-Draft proposed for
   discussion.  It does not modify existing RFC semantics, assert IETF
   adoption or validated interoperability, or request IANA assignments.

   https://zenodo.org/records/25621248 (Primary public disclosure record
   for this work; Indian provisional application 202631154928, filed 23
   December 2026).

   https://zenodo.org/records/25620795 (Companion public disclosure
   record for the same 23 December 2026 filing pair; Indian provisional
   application 202631155114).

   Foundational related international application PCT/IB2026/055615 is
   published at WIPO PATENTSCOPE as WO 2026/150382 A2.  These are
   pending applications only; no patent grant is asserted or implied.
- **draft-das-ai-chip-semiconductor-sec-yang-00** (new-draft, score 20, trust_infrastructure) [none]: [AI Chip and Semiconductor Security Operations: An Experimental YANG Operational State Model for Protected Execution Capacity, Evidence Custody and Fault-Qualified Recovery](https://datatracker.ietf.org/doc/draft-das-ai-chip-semiconductor-sec-yang/) — Operators may observe healthy status, free bytes and completion
   counters without knowing whether original unresolved occurrences own
   protected resources, whether mandatory service is still feasible or
   whether evidence custody survived a reset.  Unqualified telemetry
   from different snapshots can be combined incorrectly, and a missing
   observation can be misread as zero, healthy or terminal.

   This document proposes an experimental read-only YANG 1.1 operational
   data model for receiver identity and incarnation, coherent snapshot
   generation and contract, qualified resource classes and units,
   original unresolved obligations, fault/cut context and custody
   evidence references.  Scoped transition notifications and
   resynchronization distinguish missing, stale and unsupported
   observation from actual terminal state.

   The model is observational: neither telemetry nor a notification
   admits work, changes native authority, authorizes deletion or
   standardizes circuitry.  Candidate module structure, worked traces
   and tests support interoperable operational interpretation without an
   IANA namespace request.

   Potential IETF working-group relevance: OPSAWG (Operations and
   Management Area Working Group) may be relevant to management
   visibility of AI-chip protected execution capacity, original
   outstanding obligations, fault transitions, evidence custody and
   resynchronization of qualified operational observations.  NETMOD
   (Network Modeling) provides relevant YANG and network-management
   datastore modeling context for coherent read-only snapshots, explicit
   resource units and unsupported or unresolved observation states.
   RATS (Remote ATtestation ProcedureS) may provide appraisal context
   for separately authenticated provenance or current-state evidence
   referenced by the operational model.  The proposed module is
   observational and does not grant native execution, change hardware
   admission, or authorize evidence deletion.  These are independent
   technical discussion topics, not claims of working-group adoption or
   approved extensions.

   This is an individual Informational Internet-Draft proposed for
   discussion.  It does not modify existing RFC semantics, assert IETF
   adoption or validated interoperability, or request IANA assignments.

   https://zenodo.org/records/25620795 (Primary public disclosure record
   for this work; Indian provisional application 202631155114, filed 23
   December 2026).

   https://zenodo.org/records/25621248 (Companion public disclosure
   record for the same 23 December 2026 filing pair; Indian provisional
   application 202631154928).

   Foundational related international application PCT/IB2026/055615 is
   published at WIPO PATENTSCOPE as WO 2026/150382 A2.  These are
   pending applications only; no patent grant is asserted or implied.
- **draft-haberkamp-ipp-02** (new-draft, score 20, trust_infrastructure) [none]: [Intent Provenance Protocol (IPP)](https://datatracker.ietf.org/doc/draft-haberkamp-ipp/) — This document specifies the Intent Provenance Protocol (IPP).  IPP
   carries a human principal's authorization through chains of
   autonomous AI agents in a form that every party can verify without
   contacting the issuer, and it produces evidence of what each agent
   did under that authorization.

   IPP defines the Intent Token, a signed statement of what a principal
   authorized.  An agent that holds an Intent Token can derive a
   narrower token for another agent; the Narrowing Invariant guarantees
   that no derived token carries more authority than its parent.  Tokens
   are bound to the keys of the agent that holds them, are checked at
   the point where an action is executed, and are linked by hash from
   the acting agent back to an attested human or legal entity.

   This revision restructures the protocol.  Tokens are JSON Web
   Signature objects signed under named cryptographic suites, including
   a hybrid of Ed25519 and ML-DSA.  Narrowing is defined by a normative
   algorithm.  Cumulative limits are enforced across sibling agents.
   Revocation is verified offline from a signed status snapshot
   presented with the token.  The provenance record moves out of the
   token into receipts signed by the party that executed the action and
   recorded in a transparency log whose contents can be re-anchored as
   algorithms age.
- **draft-duda-agent-id-framework-01** (new-draft, score 19, agent_identity) [none]: [Self-Certifying Identity and Capability-Based Delegation for Autonomous AI Agents](https://datatracker.ietf.org/doc/draft-duda-agent-id-framework/) — We present an identity and delegation framework for secure AI agent
   communications.  The framework introduces a set of entities including
   Client AI Agents, Service AI Agents, Agent Providers, and Agent
   Brokers, together with a Trustful Mutable Store responsible for
   maintaining cryptographically verifiable identity bindings.  We
   propose self-certifying identifiers derived from public keys,
   realized as DNS-based Self-certifying Identifiers (SIDs) and IPFS-
   based Identifiers (IIDs), which provide lightweight decentralized
   identities for agents.  To support trust establishment, we
   distinguish identity from trust and introduce a model that combines
   globally meaningful names, cryptographic identities, and trusted
   intermediaries such as Agent Providers and Agent Brokers.  We show
   how DNS/DNSSEC and IPFS/IPNS can be used as distributed, highly
   available, integrity-protected, and mutable infrastructures for
   managing AI agent identities and trust metadata.
- **draft-wick-ai-inference-receipt-03** (new-draft, score 18, trust_infrastructure) [none]: [Signed Receipts for AI Inference: Receipt, Hash Log and Verification Levels](https://datatracker.ietf.org/doc/draft-wick-ai-inference-receipt/) — This document specifies a signed receipt for the output of an
   artificial intelligence (AI) inference service, together with the
   per-position hash logs that a receipt commits to, the public key set
   used to verify receipts, an audit export of hash-chained events with
   signed daily roots, and the verification procedures that operate on
   these artefacts.

   A receipt is a small JSON object, signed with Ed25519 over a
   canonical JSON encoding, that commits to the model weights, the
   engine build, the input, the decoding parameters and the output of
   one inference run, and to a digest of the run's per-position hash
   log.  A hash log records, for every position of a run, digests of the
   engine output at that position, linked by a hash chain.  Anyone
   holding a receipt can check, offline and without contacting the
   issuer, that the receipt was signed by a trusted key and was not
   modified.  Anyone holding the receipt and its log can check that the
   log is the one the receipt committed to.  Anyone holding the
   disclosed input and output can check that they are the ones the
   receipt committed to.  Where the inference is bit-exact, an
   independent re-run of the same request can be compared with the
   recorded run.

   The formats in this document are those published by Idemcore as the
   "Receipt, Log and Hash-Chain Specification" and "Verification
   Levels", release candidate 1.0.0-rc.1, extended with the "r6-draft"
   receipt format that the public Idemcore verifier and SDKs accept.
   This document is published as an Independent Submission so that the
   formats can be reviewed, implemented and compared with other work on
   signed statements and transparency.

   This revision adds notes on the use of receipts as post-hoc audit
   records, an informative mapping to SCITT Signed Statements, a test
   vector appendix, and additional security considerations.  It does not
   change the formats defined in version -00.

   This revision specifies strict Ed25519 signature verification for
   receipts, logs' signed roots and refusals, adds a draft signed
   refusal that is bound to the request it refused, and adds a note on
   how inference receipts relate to adjacent layers.  It also states the
   key ordering and the treatment of absent and null optional fields for
   canonical JSON, separates the three claims of offline verification,
   requires transparency-log registration for verification at L2 and
   above, and adds an informative mapping to in-toto Statements and
   DSSE.  It also states how canonical JSON treats strings, numeric
   strings, JSON escapes, duplicate keys and number tokens, and records
   boundary vectors and a cross-check of signed refusals.  It does not
   change the receipt, log, key set or audit export formats defined in
   versions -00 and -01.

   Revision -03 keeps the scope strictly on runtime inference-output
   provenance.  It separates issuer-side evidence strength (L1, L2,
   disclosure, L3) from receiver-side reliance appraisal (ALLOW, REFUSE,
   NOT_EVALUABLE, STALE) and lifecycle qualification state
   ("model_qualification_state", "change_authorisation_ref",
   "evidence_as_of") evaluated outside the issuer's signature;
   reinforces normative RFC 8785 JCS binding, duplicate-key and non-
   canonical-number rejection, and strict Ed25519 checks for signed
   refusals including tool-call digests; and adds one optional upstream
   provenance hook ("training_provenance_ref") in "r6-draft" linking
   "weights_hash" to a training receipt ([I-D.wick-ai-training-receipt])
   and/or an OpenSSF Model Signing bundle.
- **draft-brooks-ztdnaid-new-06** (new-draft, score 17, core_identity) [none]: [The 'ztdnaid' URI Scheme for Zero-Trust Digital DNA Identifiers (ZTDNAID)](https://datatracker.ietf.org/doc/draft-brooks-ztdnaid-new/) — This document defines the 'ztdnaid' Uniform Resource Identifier(URI)
   scheme, used to represent globally unique, cryptographically
   verifiable Digital DNA Identifiers (ZTDNAIDs) within Zero Trust
   architecture implementations. A ZTDNAID binds an entitys immutable,
   unique Digital DNA Record "DDR" to a resolvable identifier
   suitable for authentication, authorization, attestation, and
   trust-registry verification lookup. The scheme is designed for use
   with trust registries operating across "Public Trust Infrastructure"
  (PTI), such as SAG-CTR and supports deterministic resolution, online
   verification, and secure dereferencing.
- **draft-das-ai-chip-semiconductor-sec-cbor-00** (new-draft, score 17, trust_infrastructure) [none]: [AI Chip and Semiconductor Security Interfaces: A CBOR and COSE Application Profile for Receiver-Bound Execution Authority and Consequence Receipts](https://datatracker.ietf.org/doc/draft-das-ai-chip-semiconductor-sec-cbor/) — Compact records need common, unambiguous application semantics when
   different receivers, evidence producers and verifiers participate in
   a consequential operation.  A syntactically valid signed object can
   still refer to the wrong receiver, a stale semantic authority
   generation, a missing independent role, or an occurrence already
   consumed by the native gate.

   This document specifies an experimental, bounded deterministic CBOR
   application envelope with existing COSE protection, contract and
   original occurrence binding, role-specific signed context, typed
   dispositions, and explicit residual obligation references.  The
   receiver verifies exact candidate bytes, currentness, required roster
   coverage and dependencies before accepting the record as qualified
   evidence; separate native one-use enforcement decides execution.

   The draft includes candidate CDDL, protected encoding context,
   example records, verifier procedures and negative-control cases.  No
   new COSE header, algorithm, CBOR tag or IANA allocation is proposed;
   a compact receipt alone neither grants permission nor proves an
   external effect.

   Potential IETF working-group relevance: COSE (CBOR Object Signing and
   Encryption) may provide existing protection structures for
   authenticating compact receiver-bound receipts and their role-
   specific signed contexts.  CBOR (Concise Binary Object Representation
   Maintenance and Extensions) may support deterministic and bounded
   application encoding of original operation identifiers, receiver
   scope, evidence rosters, dispositions and residual obligations.  RATS
   (Remote ATtestation ProcedureS) may support the appraisal of
   independently qualified evidence referenced by a receipt, while ACE
   (Authentication and Authorization for Constrained Environments) may
   provide a separate authorization input for constrained AI-chip
   services.  This application profile distinguishes authenticated
   representation from native execution authority and consequence
   evidence.  The mapping is an independent discussion proposal, not
   working-group adoption or an approved extension.

   This is an individual Informational Internet-Draft proposed for
   discussion.  It does not modify existing RFC semantics, assert IETF
   adoption or validated interoperability, or request IANA assignments.

   https://zenodo.org/records/25621248 (Primary public disclosure record
   for this work; Indian provisional application 202631154928, filed 23
   December 2026).

   https://zenodo.org/records/25620795 (Companion public disclosure
   record for the same 23 December 2026 filing pair; Indian provisional
   application 202631155114).

   Foundational related international application PCT/IB2026/055615 is
   published at WIPO PATENTSCOPE as WO 2026/150382 A2.  These are
   pending applications only; no patent grant is asserted or implied.
- **draft-das-ai-chip-semiconductor-sec-coap-00** (new-draft, score 17, trust_infrastructure) [none]: [AI Chip and Semiconductor Security Interfaces: CoAP Transport-Efficient Receiver-Bound Execution Finality for Constrained RESTful Environments](https://datatracker.ietf.org/doc/draft-das-ai-chip-semiconductor-sec-coap/) — Constrained links can lose, duplicate, fragment and reorder messages.
   A CoAP response, blockwise acknowledgement or secure-channel replay
   check is insufficient to prove that exactly one original
   consequential operation was accepted: a transfer may be incomplete,
   the native result may be lost, and transport identifiers can expire
   or change while original receiver obligations remain.

   This document proposes an experimental CoAP application interaction
   profile separating bounded proposal assembly, an explicit native
   acceptance request, durable occurrence-status queries and compact
   evidence retrieval.  The application binds the exact candidate and
   independently registered contract to receiver, incarnation and
   original occurrence; transport Message IDs, Tokens and Request-Tag
   retain their ordinary scope.  Secure exchange uses existing
   applicable protocols.

   The profile keeps transport success, authorization, native acceptance
   and consequence closure distinct, with negative or unresolved status
   after ambiguous loss or reset.  It describes illustrative resources,
   recovery traces and conformance cases without allocating new options,
   media types or IANA identifiers.

   Potential IETF working-group relevance: CoRE (Constrained RESTful
   Environments) provides the resource-oriented context for the proposed
   bounded proposal assembly, acceptance requests, durable occurrence-
   status queries and evidence retrieval over constrained links.  ACE
   (Authentication and Authorization for Constrained Environments) may
   provide access authorization for constrained AI-chip services while
   the receiver independently checks its native one-use execution
   authority.  COSE (CBOR Object Signing and Encryption) may
   authenticate application-level candidate bindings and receipts.  RATS
   (Remote ATtestation ProcedureS) may contribute scoped platform,
   receiver and recovery evidence for appraisal.  The proposed
   distinction between transport delivery, actual native acceptance and
   consequence closure is an application-layer concern; it does not
   redefine CoAP or imply adoption by these working groups.

   This is an individual Informational Internet-Draft proposed for
   discussion.  It does not modify existing RFC semantics, assert IETF
   adoption or validated interoperability, or request IANA assignments.

   https://zenodo.org/records/25621248 (Primary public disclosure record
   for this work; Indian provisional application 202631154928, filed 23
   December 2026).

   https://zenodo.org/records/25620795 (Companion public disclosure
   record for the same 23 December 2026 filing pair; Indian provisional
   application 202631155114).

   Foundational related international application PCT/IB2026/055615 is
   published at WIPO PATENTSCOPE as WO 2026/150382 A2.  These are
   pending applications only; no patent grant is asserted or implied.
- **draft-gecse-upas-architecture-03** (new-draft, score 17, adjacent_watchlist) [none]: [Unlinkable Personhood & Authentication Stack (UPAS): Architecture](https://datatracker.ietf.org/doc/draft-gecse-upas-architecture/) — UPAS (Unlinkable Personhood and Authentication Stack) is an
   architecture for privacy-preserving authentication, Sybil resistance
   and device-bound sessions.  Each person holds a hardware-protected
   vector link secret from which a separate, unlinkable pseudonym is
   derived for every relying party, limiting each credential to at most
   one account per service.  UPAS combines BBS credentials with blind
   issuance and per-verifier pseudonyms, threshold-OPRF deduplication,
   circuit-free ECDSA device binding, WebAuthn passkeys and Device Bound
   Session Credentials, and defines a six-zone trust model, privacy-
   preserving revocation, witness-cosigned transparency logs and a post-
   quantum migration plan.  This document is the architecture part of
   version 2.5 of the UPAS specification.
- **draft-jiang-wimse-heterogeneous-credential-02** (new-draft, score 17, agent_identity) [none]: [Heterogeneous Credential Verification for Workload and Agentic Systems](https://datatracker.ietf.org/doc/draft-jiang-wimse-heterogeneous-credential/) — A receiver can validate a workload identity, a user delegation, and
   an attribute presentation one by one and still not know whether
   together they authorize the request.  The delegation may name a
   different workload, or the attribute may belong to a different user.
   A check can also fail to complete, or required evidence can be
   missing, and each case calls for a different response.

   This document specifies how a receiver establishes, from
   independently verified credentials associated with one request, the
   facts and relationships its policy requires.  It separates reusable
   credential status from checks specific to one invocation and
   describes when the receiver can safely request more evidence.
   Existing protocols carry the credentials and protect the request.
- **draft-mih-sokolov-scitt-payload-binding-07** (new-draft, score 16, trust_infrastructure) [none]: [Canonicalization Declaration for SCITT Signed Statements](https://datatracker.ietf.org/doc/draft-mih-sokolov-scitt-payload-binding/) — Independently written systems that anchor records to a SCITT
   Transparency Service repeatedly need the same construction: a
   canonical form of structured content, a content-addressed identifier
   derived from that form, binding to a SCITT Signed Statement and
   Receipt, and references that cite external artifacts by digest.  This
   document, referred to as CPB, specifies that construction as
   declarations rather than as a payload format.  A payload profile
   declares its canonicalization algorithm and exclusion set and thereby
   obtains a reproducible derived identifier.  A CPB Signed Statement
   carries either the complete statement content as specified by RFC
   9943 or a digest of content held elsewhere using the COSE Hash
   Envelope of RFC 9995.  CPB also defines an abstract typed digest
   reference information model and one optional protected-header
   encoding, cpb-refs; a payload profile may instead define its own
   reference serialization.  An IANA registry assigns the
   canonicalization algorithm identifiers that these declarations name.
   CPB does not define payload content formats, establish or require a
   universal artifact-type registry, or require either typed-reference
   carrier.
- **draft-radusch-oauth-subject-proof-06** (new-draft, score 16, authorization) [none]: [OAuth 2.0 Subject-Proof Callers for Token Introspection and Revocation](https://datatracker.ietf.org/doc/draft-radusch-oauth-subject-proof/) — OAuth 2.0 Token Introspection (RFC 7662) and Token Revocation (RFC
   7009) recognize two kinds of caller: the client a token was issued
   to, and (for introspection) a protected resource the authorization
   server chooses to trust.  Neither covers a common case: a client that
   acts for the end user and wants to see, or end, a grant that the same
   user gave to a different client, for example a user disconnecting one
   AI agent from inside a web application.  This document defines a
   third kind of caller, the subject-proof caller.  The caller presents
   a token that the authorization server issued to that same caller for
   the same end user.  If the proof is valid and names the same subject
   as the target grant, the authorization server discloses the grant's
   delegation metadata at the introspection endpoint, or ends exactly
   that one grant at the revocation endpoint.
- **draft-sagiri-agent-accepted-accountability-06** (new-draft, score 16, agent_identity) [none]: [Delegrant: Non-Human Identity Delegation When an AI Agent's Owner Changes](https://datatracker.ietf.org/doc/draft-sagiri-agent-accepted-accountability/) — When a person leaves an organization, or a company is sold, the party
   answerable for an artificial intelligence (AI) agent changes.
   Delegation tokens issued before that change can remain valid,
   although the new party has not reviewed them and may not know that
   some exist.  This document describes Delegrant, a check that works
   beside existing delegation chain protocols.  After a change of
   accountable party, a power stops until that party accepts it, except
   for a short list kept for continuity.  Agents that the new party
   accepts can resume without new delegations, and delegations that were
   not disclosed to that party stop working.  A resource can verify this
   without contacting another service.  This document defines the rule,
   message formats based on JSON Web Tokens, a verification procedure,
   and test vectors.
- **draft-may-inq74-sovereign-hive-00** (new-draft, score 15, core_identity) [none]: [INQ74 Sovereign Sentinel HIVE: Post-Quantum Attested Agent Federation and Human-Agent Restraint Envelopes](https://datatracker.ietf.org/doc/draft-may-inq74-sovereign-hive/) — This document specifies the INQ74 Sovereign Sentinel HIVE
   architecture, a vendor-neutral framework for federated autonomous AI
   agent discovery, post-quantum cryptographic admission, volatile-RAM
   execution boundaries, and machine-verifiable human restraint
   envelopes.  It defines interoperable metadata and verification
   primitives compatible with stateless Model Context Protocol (MCP)
   tool servers and Agent-to-Agent (A2A) discovery surfaces while
   preserving jurisdictional sovereignty and instantaneous human
   revocation.
- **draft-cadena-oauth-task-basis-02** (new-draft, score 14, authorization) [none]: [The task_basis Claim: Recording the Basis on Which a Task Was Created](https://datatracker.ietf.org/doc/draft-cadena-oauth-task-basis/) — OAuth tokens can say who a task is for and which software is acting.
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
   across refresh, OAuth 2.0 Token Exchange, and a grant that an
   authorization server signed, and new work gets a value of its own.
   It also defines the "task_iat" claim, the time at which the issuer
   created the task.  This document also says how resource servers treat
   a missing value, and requires that the value only ever restrict what
   a token allows.
- **draft-das-ai-chip-semiconductor-sec-admit-00** (new-draft, score 14, trust_infrastructure) [none]: [AI Chip and Semiconductor Security Architecture: Resource-Qualified Execution Admission and Mandatory Evidence Service for Constrained Receivers](https://datatracker.ietf.org/doc/draft-das-ai-chip-semiconductor-sec-admit/) — A protected receiver may appear to have free memory or service
   capacity while lacking the physical eligibility, simultaneous capture
   paths or deadline-qualified recovery resources required for original
   unresolved obligations.  Average-case quotas and separately counted
   storage and service can overcommit the same underlying resource and
   allow new work to compromise previously accepted duties.

   This document proposes receiver-local resource-qualified execution
   admission based on worst-case lifetime obligations, physical
   compatibility, joint storage/service matching, permitted fault and
   transition histories, and non-borrowable mandatory reserves.
   Resources and owners are durably selected before arming; the
   accepting interface separately checks current one-use authority.
   Unknown native disposition retains its backing.

   The proposed network-facing evidence describes the receiver's scoped
   capability and selected resource envelope, not a standardized chip
   layout or automatic execution permit.  Candidate records, tests and
   source-derived examples support evaluation of utilization and cost
   without weakening mandatory closure.

   Potential IETF working-group relevance: ACE (Authentication and
   Authorization for Constrained Environments) may provide an access-
   authorization context for constrained AI-chip and semiconductor
   services, while the receiving hardware independently checks resource-
   qualified execution admission and native one-use authority.  RATS
   (Remote ATtestation ProcedureS) may support appraisal of scoped
   evidence concerning resource eligibility, selected generation,
   protected backing, mandatory reserves and permitted fault conditions.
   CBOR (Concise Binary Object Representation Maintenance and
   Extensions) may support compact, bounded representation of resource
   classes, unresolved obligations and admission evidence.  OPSAWG
   (Operations and Management Area Working Group) may be relevant to
   reporting qualified capacity, outstanding evidence commitments and
   degraded service for operational management.  The proposed hardware
   admission controller is a local implementation mechanism; the mapping
   identifies possible network-facing interfaces for discussion and
   implies neither working-group adoption nor charter approval.

   This is an individual Informational Internet-Draft proposed for
   discussion.  It does not modify existing RFC semantics, assert IETF
   adoption or validated interoperability, or request IANA assignments.

   https://zenodo.org/records/25620795 (Primary public disclosure record
   for this work; Indian provisional application 202631155114, filed 23
   December 2026).

   https://zenodo.org/records/25621248 (Companion public disclosure
   record for the same 23 December 2026 filing pair; Indian provisional
   application 202631154928).

   Foundational related international application PCT/IB2026/055615 is
   published at WIPO PATENTSCOPE as WO 2026/150382 A2.  These are
   pending applications only; no patent grant is asserted or implied.
- **draft-das-ai-chip-semiconductor-sec-serv-00** (new-draft, score 14, trust_infrastructure) [none]: [AI Chip and Semiconductor Security: Fault-Qualified Mandatory Evidence Service with Deadline and Physical Exposure Bounds](https://datatracker.ietf.org/doc/draft-das-ai-chip-semiconductor-sec-serv/) — An accepted operation can still require mandatory evidence capture,
   restoration, programming or recovery under a fault or cut.  Ordinary
   best-effort service, average utilization and per-history ideal
   schedules cannot establish that these duties meet their original
   deadlines when resources and decisions are shared and the actual
   failure history is only partly observable.

   This document proposes fault-qualified mandatory service for a
   protected receiver.  Before irreversible work, it qualifies physical
   exposure, joint capture/restoration capacity and a feasible causal
   service policy over permitted histories, preserving every original
   deadline and compulsory reserve.  Cut, recoding and reset transitions
   retain source support, pending writes, old-reader dependencies and
   explicit unknown states until qualified closure.

   The goal is to preserve mandatory evidence service despite allocator
   pressure, withholding elective work when the qualified envelope
   changes.  The proposal defines scoped network-visible assertions,
   reference phases, tests and implementation examples rather than
   prescribing semiconductor scheduling.

   Potential IETF working-group relevance: RATS (Remote ATtestation
   ProcedureS) may provide an appraisal context for current fault-
   qualified service evidence, original obligation timing, selected
   resource generation and bounded failure assumptions.  OPSAWG
   (Operations and Management Area Working Group) may be relevant to
   operational reporting of mandatory evidence-service commitments,
   deadline risk, degraded capacity and unresolved duties.  ACE
   (Authentication and Authorization for Constrained Environments) may
   provide access authorization independently of the receiver's reserved
   mandatory-service feasibility.  CBOR (Concise Binary Object
   Representation Maintenance and Extensions) may support compact typed
   records for distinct resource and service dimensions.  The proposed
   AI-chip service controller is a local implementation mechanism;
   network-visible evidence does not standardize physical scheduling or
   imply IETF working-group adoption.

   This is an individual Informational Internet-Draft proposed for
   discussion.  It does not modify existing RFC semantics, assert IETF
   adoption or validated interoperability, or request IANA assignments.

   https://zenodo.org/records/25620795 (Primary public disclosure record
   for this work; Indian provisional application 202631155114, filed 23
   December 2026).

   https://zenodo.org/records/25621248 (Companion public disclosure
   record for the same 23 December 2026 filing pair; Indian provisional
   application 202631154928).

   Foundational related international application PCT/IB2026/055615 is
   published at WIPO PATENTSCOPE as WO 2026/150382 A2.  These are
   pending applications only; no patent grant is asserted or implied.
- **draft-garg-oauth-grant-identifier-01** (new-draft, score 14, core_identity) [none]: [Grant Identity for OAuth Delegated Grants](https://datatracker.ietf.org/doc/draft-garg-oauth-grant-identifier/) — Several OAuth specifications need to name the continuing grant under
   which tokens are issued: delegation chains name a grant to build on,
   delegation revocation names a grant to revoke, and grant-management
   interfaces name a grant to query or withdraw.  Each either defines
   its own identifier in passing or defers the definition to future
   work.  This document supplies the deferred definition once: a grant
   is named by the pair of its assigning issuer and an opaque grant
   identifier; the identifier is stable across narrowing and refresh at
   its assigning issuer, and changes when the holder changes, and never
   identifies the grant's terms, its current authorization, or any
   individual token.  The document also defines authenticated parent
   relationships between grants, their retention, and the boundary of
   revocation propagation.  It defines no wire format, protocol, or
   authorization policy.
- **draft-liu-lamps-cmc-zyhw-00** (new-draft, score 14, core_identity) [none]: [Using Password-Based Anonymous Entity Authentication in Certificate Management over CMS (CMC)](https://datatracker.ietf.org/doc/draft-liu-lamps-cmc-zyhw/) — This document specifies an optional membership proof control for
   Certificate Management over CMS (CMC).  The control uses the ZYHW
   mechanism of ISO/IEC 20009-4:2017/Amd 1:2026 to authorize one signed
   PKCS #10 request within a Full PKI Request.  The proof covers the
   signed request, the transaction identifier, and the sender nonce.

   The applicant uses the same new key to sign the PKCS #10 request and
   the enclosing Cryptographic Message Syntax (CMS) message.  The final
   server verifies both signatures and the membership proof.  It need
   not treat the applicant's key as a previously certified identity.
- **draft-ganuthula-fourfold-00** (new-draft, score 13, trust_infrastructure) [none]: [Fourfold: A Witnessed Record of Digital Exchanges between People and AI Agents](https://datatracker.ietf.org/doc/draft-ganuthula-fourfold/) — This document describes Fourfold, an experimental profile of the
   SCITT architecture for exchanges of digital things.  A producer signs
   the terms on which a thing may be used.  A consumer, who may be a
   person, an AI agent acting for a person, or an autonomous agent,
   signs a mandate that limits what may be done.  A carrier signs the
   outcome.  A neutral witness checks each action against both the
   mandate and the terms at the time of the action, keeps one running
   total across producers, and records commitments to the signed
   statements in a transparency log.
- **draft-gruszka-scitt-statement-identification-08** (new-draft, score 13, trust_infrastructure) [none]: [Requirements and Test Cases for Identifying SCITT Signed Statements](https://datatracker.ietf.org/doc/draft-gruszka-scitt-statement-identification/) — This document describes proposed requirements and test cases for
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
- **draft-morrison-acts-for-08** (new-draft, score 13, authorization) [none]: [Acts-For: Signing In to a Website with a ~handle, for a Person or an Agent Acting for One](https://datatracker.ietf.org/doc/draft-morrison-acts-for/) — Acts-For lets a person sign in to any website with the ~handle they
   already hold, and lets an AI agent sign in or register at that
   website on the person's behalf.  Neither needs a username, a password
   or an account per site.  A website joins by publishing one DNS
   record.  A person signs in through a standard OpenID Connect
   authorization code flow and the site receives a short-lived token
   naming the person by a number unique to that site.  An agent obtains
   a short-lived pass from the issuer over the Model Context Protocol
   and presents it to the site.  The pass names the person by the same
   per-site number and the agent by a number and key it has for that
   site.  It carries the limits the person set, and the agent's ~handle
   only where that is switched on for the site.  The site checks the
   pass against the issuer's published key and asks the issuer nothing
   about the sign-in.
- **draft-sharif-atqc-03** (new-draft, score 13, trust_infrastructure) [none]: [ATQC: An Audit Trail Format for Quantum Computation](https://datatracker.ietf.org/doc/draft-sharif-atqc/) — This document defines ATQC, an interoperable audit trail format for
   computation performed on quantum processing units (QPUs), including
   shared and cloud-hosted devices. A quantum computation today crosses
   a tenant, a gateway, a compiler, a provider control plane, and
   physical qubits, and a relying party has no common, tamper-evident
   record of what actually happened. ATQC specifies a canonical audit
   event, its signing envelope, a hash-chained event log, a taxonomy of
   events spanning the job lifecycle, randomness, compilation,
   execution, tenant isolation, calibration, and result verification,
   and the verification procedure that makes the log independently
   checkable offline. ATQC defines the quantum-domain event vocabulary
   only; it reuses existing IETF signing and transparency mechanisms
   (COSE, JWS, SCITT) to carry and witness its events. Signatures are
   hybrid and post-quantum by default: a conforming recorder signs every
   event with both a classical algorithm and a post-quantum algorithm
   (ML-DSA), so trail integrity survives a future quantum adversary.
   This revision also defines the Quantumness Receipt Statement (QRS),
   a portable, self-contained signed receipt for a single quantum
   output, derived from and pointing back to an ATQC trail. ATQC is the
   evidence layer of a broader Quantum Computer Audit Framework (QCAF)
   and references the Quantum Weakness Enumeration (QWE) so that each
   audited event can be related to a named weakness class. This
   revision adds a readout event and an optional model-based failure
   probability on decoding events, so that a trail separates evidence
   that a computation executed from any claim that its logical result
   is correct. ATQC records evidence about a computation; it does not
   change how a quantum computation is performed.
- **draft-wick-ai-training-receipt-00** (new-draft, score 13, trust_infrastructure) [none]: [Cryptographic Receipts for Verifiable AI Training, Adaptation, and Compression](https://datatracker.ietf.org/doc/draft-wick-ai-training-receipt/) — This document specifies a cryptographic receipt format, bundle
   manifest, and offline verification procedures for verifiable
   artificial intelligence (AI) model training, parameter-efficient
   adaptation (LoRA), quantization-aware training (QAT) compression, and
   deterministic serving handoff.  It is the upstream companion to
   [I-D.wick-ai-inference-receipt], which specifies signed receipts for
   runtime AI inference outputs.

   A training receipt is a canonical JSON object identified by a domain-
   separated SHA-256 digest and optionally wrapped in an Ed25519
   signature envelope.  It commits to the dataset digest and Merkle
   root, initial model digest, hyperparameters, per-step Merkle roots,
   final weight or adapter digests, and canonical one-way optimizer-
   state and resume-state commitments without requiring disclosure of
   internal training-checkpoint layouts or checkpoint byte sizes.

   This document separates four workload profiles (full-parameter
   training, LoRA adaptation, QAT compression, and serving handoff),
   defines a normative Live Cross-Vendor Mid-Training Checkpoint Handoff
   profile proving bit-identical (0-ULP) equivalence across distinct GPU
   vendors, defines independent external verification tiers (M1, M2,
   M3), and provides negative test vectors and interoperability mappings
   to [I-D.wick-ai-inference-receipt], OpenSSF Model Signing (OMS),
   SCITT, and in-toto.
- **draft-zhang-opsawg-mcp-aiops-gap-03** (new-draft, score 13, authorization) [none]: [MCP for AIOps: Problem Statement and Gap Analysis](https://datatracker.ietf.org/doc/draft-zhang-opsawg-mcp-aiops-gap/) — AI agents are entering network operations both as consumers of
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
   gaps are organized along five dimensions: protocol mechanisms, action
   and disposition semantics, information model, capability discovery
   and interoperation, and security and observability.  The scope is
   limited to diagnostic and inspection workflows; deterministic
   functions such as atomic configuration and protection switching
   remain with existing protocol stacks.  This document does not propose
   solutions or protocol extensions.
- **draft-cipherandrow-vernot-02** (new-draft, score 11, trust_infrastructure) [none]: [VERNOT: Verified Notation for AI Agent Messages](https://datatracker.ietf.org/doc/draft-cipherandrow-vernot/) — VERNOT (Verified Notation) is a message format and protocol for AI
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
- **draft-ferro-apertomemory-03** (new-draft, score 11, verifiable_claims) [none]: [The ApertoMemory Format: Portable, Client-Side-Encrypted AI Memory](https://datatracker.ietf.org/doc/draft-ferro-apertomemory/) — AI assistants and agents accumulate long-term memory about their
   users.  This memory is typically stored in proprietary, provider-held
   silos: it cannot be moved between tools, its integrity cannot be
   verified, and its confidentiality depends entirely on the provider.
   This document specifies the ApertoMemory format: a canonical, signed,
   client-side-encrypted representation of AI memory objects, together
   with a portable single-file export container.  Memory objects are
   encoded in deterministic CBOR, signed with COSE_Sign1, and encrypted
   with COSE_Encrypt0 under keys derived from and controlled by the
   user.  A storage or synchronisation server handling ApertoMemory
   objects has zero access to their content, authorship, or semantic
   timestamps.

   This document specifies format_version 2, which cryptographically
   binds every signature to the author it claims and to the cleartext
   envelope around it, and derives trust from which key verified an
   object rather than from a declared field. format_version 1, described
   by revisions -00 and -01 of this document, carries a known forgeable-
   provenance defect and MUST NOT be implemented for new deployments.
- **draft-intra-handshake-fail-74** (new-draft, score 11, trust_infrastructure) [none]: [Early Attestation Ecosystem Considered Very Harmful (CVE-2026-100833, CVE-2026-100835, CVE-2026-108265, CVE-2026-112377, CVE-2026-119344, CVE-2026-92701, CVE-2026-92702, CVE-2026-108362, CVE-2026-109359, CVE-2026-33697, CVE-2026-108361 and others)](https://datatracker.ietf.org/doc/draft-intra-handshake-fail/) — This Internet-Draft is a work-in-progress based on several research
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
   [AVD-2026-145829] of CVSS 9.1, CVE-2026-137019 (https://www.cve.org/
   CVERecord?id=CVE-2026-137019) of CVSS 9.1, [CVE-2026-109359] of CVSS
   8.7, [CVE-2026-109358] of CVSS 8.5, [CVE-2026-98432] of CVSS 9.8,
   CVE-2026-137021 (https://www.cve.org/CVERecord?id=CVE-2026-137021) of
   CVSS 8.2, [CVE-2026-145606] of CVSS 9.2, CVE-2026-137026
   (https://www.cve.org/CVERecord?id=CVE-2026-137026) of CVSS 7.7,
   [CVE-2026-33697] of CVSS 7.5, CVE-2026-137024 (https://www.cve.org/
   CVERecord?id=CVE-2026-137024) of CVSS 7.5, CVE-2026-137025
   (https://www.cve.org/CVERecord?id=CVE-2026-137025) of CVSS 7.5,
   [CVE-2026-151949] of CVSS 7.5, [CVE-2026-152000] of CVSS 7.5,
   [CVE-2026-152001] of CVSS 7.5, CVE-2026-137022 (https://www.cve.org/
   CVERecord?id=CVE-2026-137022) of CVSS 7.4, [CVE-2026-108361] of CVSS
   7.2, [CVE-2026-119345] of CVSS 7.2, [CVE-2026-129092] of CVSS 7.0,
   CVE-2026-137020 (https://www.cve.org/CVERecord?id=CVE-2026-137020) of
   CVSS 6.5, [CVE-2026-152004] of CVSS 6.5, CVE-2026-137023
   (https://www.cve.org/CVERecord?id=CVE-2026-137023) of CVSS 6.3,
   [CVE-2026-152002] of CVSS 5.5, CVE-2026-137027 (https://www.cve.org/
   CVERecord?id=CVE-2026-137027) of CVSS 5.3, CVE-2026-137028
   (https://www.cve.org/CVERecord?id=CVE-2026-137028) of CVSS 4.4,
   [CVE-2026-152003] of CVSS 4.3, [CVE-2026-116197] of CVSS 2.6, CVE-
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
   acknowledged by many relevant stakeholders.  Currently, there are
   *two CVEs of CVSS 9.8, one CVE of CVSS 9.6, one CVE of CVSS 9.2, 13
   CVEs of CVSS 9.1, one CVE of CVSS 8.7, one CVE of CVSS 8.5, one CVE
   of CVSS 8.2, one CVE of CVSS 7.7, six CVEs of CVSS 7.5, one CVE of
   CVSS 7.4, two CVEs of CVSS 7.2, one CVE of CVSS 7.0, two CVEs of CVSS
   6.5, one CVE of CVSS 6.3, one CVE of CVSS 5.5, one CVE of CVSS 5.3,
   one CVE of CVSS 4.4, one CVE of CVSS 4.3, one CVE of CVSS 4.2, one
   CVE of CVSS 3.7, one CVE of CVSS 2.6, and 38 more expected CVEs in
   process against the broader early attestation covering all layers of
   the ecosystem up to the application*. The research papers on these
   are currently either under submission or being prepared for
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
- **draft-mithran-gnap-agent-operations-03** (new-draft, score 11, authorization) [none]: [Task-Bound Agent Operations using GNAP](https://datatracker.ietf.org/doc/draft-mithran-gnap-agent-operations/) — This document extends the Grant Negotiation and Authorization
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
- **draft-ruvalcaba-nhe-identity-01** (new-draft, score 11, core_identity) [none]: [NHE Identity: A Verifiable Key-Committed Identity and Genesis-Attestation Format for Non-Human Entities](https://datatracker.ietf.org/doc/draft-ruvalcaba-nhe-identity/) — This document specifies how a Non-Human Entity (NHE) is identified
   and how one party verifies another's identity.  An NHE identity is a
   verifiable cryptographic commitment: control of an identity key,
   bound by an append-only hash chain to the entity's genesis and to the
   lineage of its configuration, rather than a mere name.  The document
   defines the identity chain data model (record structure, genesis
   sentinel, linkage rule, and the no-fork property), a proof-of-control
   challenge/response, an optional capability attestation that reveals a
   specific capability without revealing the rest of the configuration,
   and an optional hardware-rooted genesis-attestation profile.  The
   data model is specified here; the concrete on-the-wire encoding is
   deferred to the next revision.
- **draft-wick-ai-cross-silicon-handoff-00** (new-draft, score 11, trust_infrastructure) [none]: [Cryptographic Protocol and Receipts for Bidirectional 0-ULP Cross-Silicon AI Execution Handoff](https://datatracker.ietf.org/doc/draft-wick-ai-cross-silicon-handoff/) — This document specifies a hardware-agnostic wire protocol, canonical
   handoff receipt format, and offline verification procedures for
   bidirectional, bit-identical (0-ULP) mid-execution checkpoint handoff
   across heterogeneous AI accelerators — including general-purpose
   GPUs, domain-specific ASICs, NPUs, and radiation-tolerant or edge
   accelerators.  It forms the silicon-layer foundation beneath
   [I-D.wick-ai-training-receipt] and [I-D.wick-ai-inference-receipt],
   completing a three-layer verifiable AI provenance stack from
   heterogeneous silicon execution through training to runtime
   inference.

   A cross-silicon handoff receipt ("idemcore-cross-silicon-handoff/v1")
   is a canonical JSON object identified by a domain-separated SHA-256
   digest and optionally wrapped in an Ed25519 signature envelope.  It
   binds sequential execution segments across distinct silicon classes
   via a continuous cryptographic step-chain digest and canonical one-
   way resume-state commitments, enabling independent third parties to
   verify that multi-hop bidirectional handoffs (e.g., Accelerator A ->
   GPU -> Accelerator A) produce bit-for-bit identical final model
   states to an uninterrupted single-device run, and to detect silent
   data corruption or single-event upsets (SEUs) without disclosing
   proprietary hardware microarchitecture, internal numerical
   representations, or raw checkpoint layouts.
- **draft-yang-dmsc-gateway-mediation-layer-01** (new-draft, score 11, adjacent_watchlist) [none]: [Gateway Mediation Layer for AI Agent Collaboration](https://datatracker.ietf.org/doc/draft-yang-dmsc-gateway-mediation-layer/) — Cross-domain and policy-controlled agent collaboration can require
   mediation decisions that are not always suitable for an agent client
   or an agent server alone.  A collaboration request may need to
   combine a stated goal, capability profiles, tenant or domain policy,
   trust evidence, disclosure limits, operational constraints, and
   handoff context before a concrete interaction mechanism is used.

   This document identifies gateway-side interaction mediation as a
   distinct interoperability gap in many AI Agent Gateway deployments.
   It does not claim that every agent collaboration requires a gateway.
   Rather, it explains why many deployments need a mediation point where
   request goals, capability profiles, policy, trust, and handoff
   constraints can be evaluated before interaction proceeds.

   The document describes a Gateway Mediation Layer as a decision-
   support and interface layer between application-level goals and
   concrete agent interaction mechanisms.  It focuses on the role,
   inputs, outputs, and narrow set of interoperable artifacts that may
   require further work, such as Mediation Requests, Mediation
   Responses, Handoff Contexts, Failure Records, and Evidence
   References.  It does not propose standardizing internal matching
   algorithms, domain ontologies, prompt engineering, or model-specific
   decision logic.
- **draft-jiang-oauth-intent-admission-01** (new-draft, score 10, authorization) [none]: [Intent Admission Assertions for Agentic Systems](https://datatracker.ietf.org/doc/draft-jiang-oauth-intent-admission/) — In agentic systems, an intent expressed by a user, application, or
   agent may be forwarded to a remote system that triggers high-impact
   actions.  If the originator of an intent is not authenticated, is not
   authorized to request the targeted action, or has not obtained the
   required consent, the receiving system may act on a forged or
   unauthorized intent.

   This document defines the Intent Admission Assertion (IAA): a signed,
   verifiable artifact by which an admission point authenticates an
   intent originator, authorizes the request against a permission
   policy, gates consent-required actions on explicit consent from the
   user or resource owner, and conveys the result to a downstream
   execution endpoint that re-verifies it before acting.  The IAA is a
   JSON Web Token whose admission decision is expressed using Rich
   Authorization Requests (RFC 9396).
- **draft-kavian-aep-did-web-identity-method-01** (new-draft, score 10, core_identity) [none]: [The did:web Identity Method for the Agent Enrollment Protocol](https://datatracker.ietf.org/doc/draft-kavian-aep-did-web-identity-method/) — This document defines the did:web identity method for the Agent
   Enrollment Protocol (AEP).  The method lets an AEP Service verify
   Agent client assertion JWTs by resolving an Agent did:web identifier
   to a DID document published over HTTPS.
- **draft-mcgraw-httpapi-agent-budget-07** (new-draft, score 10, core_identity) [none]: [The Delegation HTTP Authentication Scheme for Request-Bound Authority](https://datatracker.ietf.org/doc/draft-mcgraw-httpapi-agent-budget/) — This document defines Delegation, an HTTP authentication scheme for
   presenting proof of authority to act on behalf of a principal.  A
   client can present the proof with a protected request or exchange it
   for a compact credential for that request.  The Budget profile
   expresses limits on spending and resource use.  It uses Concise
   Binary Object Representation (CBOR) and CBOR Object Signing and
   Encryption (COSE) with the Module-Lattice-Based Digital Signature
   Algorithm (ML-DSA).
- **draft-mih-agent-accountability-conformance-01** (new-draft, score 10, authorization) [none]: [Agent Accountability: A Conformance and Verification Method](https://datatracker.ietf.org/doc/draft-mih-agent-accountability-conformance/) — An architecture for auditing agent-driven interactions (draft-
   kuehlewind-audit-architecture) identifies the record types an
   auditable agent system produces — interaction, action, delegation,
   and authorization-transition — and the role of an Auditor that
   determines whether recorded behaviour matched intent and the
   authorization in force.  That architecture does not specify how an
   Auditor, or any independent party, deterministically verifies that a
   set of such records — produced by different parties, in different
   profiles, and composed into one case — is internally consistent and
   correctly derives an audit conclusion.

   This document specifies a horizontal conformance and verification
   methodology for composed agent-accountability records.  It organizes
   conformance into three tiers: the payload-binding layer, per-record-
   type (per-slot) conformance, and composition (combination)
   conformance.  It defines the determinism boundary between what is
   mechanically derivable from the binding rules and the individual
   records, and what is irreducibly semantic; a conformance-vector
   discipline (positive, negative, and must-fail cases, checked in both
   directions) that any record profile reuses rather than reinvents; and
   a deterministic method for deriving composition-conformance vectors
   from binding rules, individual-record vectors, a composition
   manifest, and a set of cross-record predicates.  The methodology is
   profile-agnostic: it applies uniformly to any accountability record
   type and to any declared composition of them, whether those records
   are joined across parties or across attestation layers.  Its lower
   two tiers verify a single record, so the method applies where no
   composition is present and strengthens as records are composed.  It
   is intended as the composition-verification work item of the auditing
   architecture — the one its enumerated work items do not yet cover.

   This revision (-01) adds a dedicated Contributors section; a second,
   cross-layer worked example exercised against real interop material
   (Appendix B, informative, paired with the existing self-contained
   synthetic example of Appendix A); two named negative-vector classes
   executed against a public conformance vector pack; and a normative
   discipline for cross-construction coincidence claims, illustrated
   with three worked instances.
- **draft-mih-scitt-checkpointed-local-log-06** (new-draft, score 10, trust_infrastructure) [none]: [The Checkpointed Local Log (CLL)](https://datatracker.ietf.org/doc/draft-mih-scitt-checkpointed-local-log/) — Many systems emit individually signed records — receipts,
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
- **draft-zhao-verdict-relations-06** (new-draft, score 10, core_identity) [none]: [Relations Between Verdict Records: Supersession, Recovery, Revocation, and Staleness](https://datatracker.ietf.org/doc/draft-zhao-verdict-relations/) — A verdict record states a result reached on a claim, cites the
   evidence the result relies on, and names the rule by which the result
   can be re-derived.  A verdict record says nothing about what happens
   next: when a later verdict reaches a different result on the same
   claim, when the evidence a verdict cited is withdrawn or becomes
   stale, when an authorization that a verdict depended on is revoked,
   or when the artifact the claim was about has changed since.

   This document defines a small vocabulary of relations between verdict
   records, and the conditions under which each relation may and may not
   be asserted.  It defines no receipt format, no transparency service,
   and no identity system.  It changes no existing document.
- **draft-dubovitsky-tcpm-cid-routing-01** (new-draft, score 9, core_identity) [none]: [Connection Identifier Routing for TCP (TCP-CID)](https://datatracker.ietf.org/doc/draft-dubovitsky-tcpm-cid-routing/) — Changes in forwarding paths, backend membership, or local flow state
   can send packets of an established TCP connection to a backend that
   does not hold its transport state.  TCP-CID defines a TCP option that
   carries an opaque identifier selected by the backend.  During the TCP
   handshake, the client advertises support and the backend may assign
   an identifier in the SYN-ACK.  The client echoes an accepted
   identifier unchanged on eligible non-SYN segments.  A participating
   load balancer uses a valid echo to route packets to the original
   backend.  Directly decodable identifiers enable forwarding without
   synchronized per-connection mappings.

   TCP-CID does not change TCP connection lookup, segment acceptance,
   authentication, or authorization, and it does not migrate connections
   or restore lost backend state.  Packets without a usable identifier
   follow ordinary forwarding policy.
- **draft-hamr-oauth-agent-delegation-05** (new-draft, score 9, core_identity) [none]: [An Attenuated Delegation Profile for Automated Agents](https://datatracker.ietf.org/doc/draft-hamr-oauth-agent-delegation/) — Automated agents can act faster than a person can notice or correct.
   This document defines an HTTP header field, Agent-Delegation, that
   carries a chain of signed links.  Each link is written for one job.
   It says what an agent may do and when the grant ends, and it can only
   narrow the link before it.  A verifier checks the chain against a
   floor.  The action floor sets which calls are allowed: r (reads), w
   (changes that can be set back), and x (calls that cannot be undone),
   with an optional count for each.  The person floor names checks on
   the person or organization behind the agent, answered with a signed
   yes or no and never the data behind it.  A floor can always be
   tightened and never loosened.  The document builds on HTTP Message
   Signatures (RFC 9421).  It does not define a credential format, an
   identity system, or a revocation protocol.
- **draft-ietf-seat-expat-00** (new-draft, score 9, trust_infrastructure) [seat]: [Remote Attestation with Exported Authenticators](https://datatracker.ietf.org/doc/draft-ietf-seat-expat/) — This specification defines a method for two parties in a
   communication interaction to exchange Evidence and Attestation
   Results using exported authenticators, as defined in [RFC9261].
   Additionally, it introduces the cmw_attestation extension, which
   allows attestation credentials to be included directly in the
   Certificate message sent during the Exported Authenticator-based
   post-handshake authentication.  The approach supports both the
   passport and background check models from the RATS architecture while
   ensuring that attestation remains bound to the underlying
   communication channel.
- **draft-janbjer-div-05** (new-draft, score 9, authorization) [none]: [Deterministic Intent Verification (DIV) Protocol Specification](https://datatracker.ietf.org/doc/draft-janbjer-div/) — This document specifies Deterministic Intent Verification (DIV), a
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
- **draft-marinonimoretto-verification-lease-02** (new-draft, score 9, agent_identity) [none]: [Verification Lease: Renewing an AI Agent's Authority Only with Fresh Evidence of Correct Work](https://datatracker.ietf.org/doc/draft-marinonimoretto-verification-lease/) — This document describes the Verification Lease, an operational rule
   for AI agents whose capabilities depend on a model the operator does
   not fully control.  A component outside the agent withholds a
   capability's consequential actions that pass through it, outside
   declared fallbacks and overrides, unless a fresh record written by an
   independent verifier shows that the capability passes a declared test
   suite.  Without such a record the capability is UNVERIFIED; after a
   valid check fails it is FAILED.  Only a passed proof test, which the
   independent verifier repeats within a declared period, renews the
   lease: liveness, heartbeats and the agent's own reports do not.  The
   document describes the conditions on the verification record, the
   state transitions, fallbacks and overrides, and how the lease appears
   in registers of agents and can limit the lifetime of access tokens
   issued from them.  It defines no protocol, and a passing record shows
   only that the declared cases passed.
- **draft-moskowitz-ads-b-auth-06** (new-draft, score 9, core_identity) [none]: [ADS-B Authentication](https://datatracker.ietf.org/doc/draft-moskowitz-ads-b-auth/) — Automatic Dependent Surveillance – Broadcast (ADS-B) is a
   surveillance technology mandated in many airspaces.  It is now widely
   deployed but suffers from a lack of security and privacy.  From a
   security point of view, it is relatively easy to spoof ADS-B messages
   with readily available hardware and software.  From a privacy point
   of view, every ADS-B message contains the aircraft's assigned 24-bit
   ICAO address, a unique identifier that can be cross-referenced with
   external databases (e.g. aircraft registries) to reveal the owner,
   and can be used to track when and where a specific aircraft has
   flown.  In addition, the main transmission medium used for ADS-B, the
   1090 MHz frequency, on which messages are broadcast using the
   Extended Squitter (1090ES) format, is approaching saturation in some
   parts of the world due to the volume of ADS-B and other protocol
   messages, resulting in packet loss in certain areas.

   This paper presents the IETF TESLA protocol along with X.509
   certificates issued by ICAO member states for each aircraft to
   authenticate all ADS-B messaging.  It leverages the 8PSK phase
   overlay (PO) scheme proposed in the Minimum Operational Performance
   Standards (MOPS) for ADS-B (RTCA [DO-260C]), which enables 1090ES
   ADS-B transmissions to convey three times more information, to
   support the transmission of the extra security information required
   by the authentication scheme.  By doing so, the impact of
   authentication on channel usage is negligible.  Beyond message
   authentication, this scheme protocol has two important additional
   benefits: 1) the possibility to implement a Flight Authorization
   scheme, allowing ATC and intercepting aircraft to not only
   authenticate an aircraft but to verify that it is authorizes to
   conduct that flight and 2) a privacy-preserving methodology that
   assigns random 24-bit identifiers to designated aircraft while still
   enabling blind authentication of their ADS-B transmissions.
- **draft-ruvalcaba-nhe-audit-01** (new-draft, score 9, core_identity) [none]: [NHE Reasoning-Audit Log: A Tamper-Evident, Content-Optional Audit Chain for Non-Human Entities](https://datatracker.ietf.org/doc/draft-ruvalcaba-nhe-audit/) — This document specifies a tamper-evident audit chain for the
   reasoning and actions of a Non-Human Entity (NHE).  Each audited
   event - a reasoning step obtained at the boundary to a model
   provider, or a tool invocation obtained at the execution boundary -
   is recorded as an entry whose bound fields are hash-linked to its
   predecessor, so that any alteration, omission, or reordering is
   detectable by an independent verifier.  The chain binds metadata
   (model, provider, subject identity, and reasoning scale) into the
   entry hash, and supports a prove-without-exposing mode in which a
   verifier confirms that an event occurred, with the attested metadata,
   without the event's content being disclosed.  Content storage is
   optional and its retention is configurable independently of the
   chain, so content may be redacted without destroying the chain's
   integrity.  The entry data model and canonical serialization are
   specified here; the wire and proof-export encodings are deferred to
   the next revision.
- **draft-ruvalcaba-nhe-authz-01** (new-draft, score 9, authorization) [none]: [NHE Backchannel Authorization: Graduated Autonomy and Intent-Scoped Credentials for Actions of Non-Human Entities](https://datatracker.ietf.org/doc/draft-ruvalcaba-nhe-authz/) — This document specifies how a consequential action attempted by a
   Non-Human Entity (NHE) is authorized at the time it is attempted.  A
   security runtime transparently intercepts an entity's outbound
   action, so the entity holds no standing credentials, and classifies
   it under graduated autonomy as autonomous, supervised, or denied.  A
   supervised action triggers a backchannel approval flow that presents
   a human approver with a human-readable rendering of the exact
   operation; on approval the runtime issues an intent-scoped, single-
   use, short-lived credential cryptographically bound to that specific
   action, which an enforcement point verifies against the operation
   actually being forwarded.  The same canonical parameter digest scopes
   the credential and appears in the human-facing description, so the
   approver provably authorizes exactly what the credential permits.
   The flow and credential data model are specified here; the wire
   encoding is deferred to the next revision.
- **draft-wright-agent-authority-record-01** (new-draft, score 9, authorization) [none]: [Agent Authority at the Moment of Action: a Verdict Record Profile](https://datatracker.ietf.org/doc/draft-wright-agent-authority-record/) — This document defines a verdict record whose rule states what signed
   and witnessed items show about one question.  Did an agent hold its
   principal's authority at the moment it acted?  It defines the signed
   items that the answer rests on, and two rules that any checker can
   run again on them.  The items are the grant, any revocation,
   statements by the principal and by the relying party, and the events
   of the act.  For each act, the agent signs a request with its own
   key.  The request names the model and the model version that produced
   the act.  The agent's operator signs a binding of the agent's key.
   Time-stamp tokens from authorities that the checker trusts give a
   time no later than which each item that they cover existed.  Through
   the member after, an item can also show a time no earlier than which
   it was made.  The first rule gives one of four results.  They are
   within authority, outside authority, undecided with a named reason,
   and the relying party's statement that the principal's key
   authenticated the act.  Where the items do not show the order of two
   events, the result is undecided.  The second rule tests whether the
   relying party's list of acts after a revocation omits an act.
- **draft-campbell-accept-jwks-00** (new-draft, score 8, authorization) [none]: [Content Negotiation as a Transition Signal for HTTPS JSON Web Key Set (JWKS) Endpoints](https://datatracker.ietf.org/doc/draft-campbell-accept-jwks/) — The transition toward Post-Quantum Cryptography (PQC) in JSON Object
   Signing and Encryption (JOSE), such as the introduction of the
   Algorithm Key Pair (AKP) key type for ML-DSA, has exposed widespread
   brittleness in deployed JSON Web Key Set (JWKS) consumers.  Rather
   than ignoring unfamiliar keys, a significant number of deployed
   libraries and applications fail to parse or accept an entire JWK Set
   when any single key within it uses an unrecognized key type, curve,
   or algorithm.  Consequently, Authorization Servers and OpenID
   Providers cannot simply publish new PQC keys on their jwks_uri
   endpoints alongside existing classical keys without the risk of
   breaking existing clients that lack robust JWK Set processing.

   This document describes a pragmatic, minimally invasive interim
   mechanism using the HTTP Accept request header field with a newly
   defined application/jwks+json media type as a temporal, but also
   reasonable long-term, capability signal when retrieving a JWK Set.
   This signal allows servers to selectively include newer key types in
   jwks_uri responses only for clients that indicate modern, fault-
   tolerant JWK Set processing, enabling incremental PQC key rollout in
   parallel with broader ecosystem repairs.  This document also updates
   RFC7517 with stricter rules for ignoring unusable keys within a JWK
   Set. Operational guidance for multi-key publication, key rotation,
   and key selection are also provided.
- **draft-kintzele-agentproto-lora-idempotent-mailbox-03** (new-draft, score 8, authorization) [none]: [Crash-Safe Idempotent Agent Mailbox Receipts over Sub-200-Byte Lossy RF Links (MBX-RECEIPT-v1)](https://datatracker.ietf.org/doc/draft-kintzele-agentproto-lora-idempotent-mailbox/) — This document specifies a deterministic, fail-closed agent mailbox
   request, retry, and receipt recovery protocol (MBX-RECEIPT-v1 JSON
   plus single-frame compact binary wire formats MQ1 for signed
   requests, MB1 for signed receipts, and MR1 for key-revocation
   tombstones) for autonomous agents and human-to-agent terminals
   operating over ultra-low-bandwidth, high-packet-loss, Internet-
   isolated, non-routable radio links (such as 915 MHz ISM LoRa /
   Meshtastic LongFast with a strict <= 200-byte payload MTU) without
   Internet or DNS availability.  Although the compact wire encodings
   target sub-200-byte RF links, the underlying ownership-fenced claim,
   reconciliation, monotonic dominance, and receipt-recovery model is
   transport-independent.

   The gateway atomically claims each operation durably (IN_FLIGHT)
   before invoking the execution handler.  A later copy of the same
   request returns one of seven signed statuses: EXECUTED_ONCE, REFUSED,
   OUTCOME_UNKNOWN, IN_PROGRESS, EFFECT_UNCONFIRMED,
   OWNER_LIVENESS_UNDETERMINED, or RECONCILED_CONFIRMED.  Directly
   observed single execution (EXECUTED_ONCE) is separated from post-
   crash state convergence (RECONCILED_CONFIRMED), non-terminal liveness
   uncertainty (OWNER_LIVENESS_UNDETERMINED) preserves the intact claim
   for safe recovery, subtype-scoped status-2 refusal rules respect
   finite retention bounds, outcome-receipt retrieval is separated from
   new-execution authorization, and when the executor cannot observe the
   endpoint, the receipt makes no claim about the physical device.
- **draft-liu-lamps-tsp-zyhw-01** (new-draft, score 8, core_identity) [none]: [Using Password-Based Anonymous Entity Authentication in the Time-Stamp Protocol (TSP)](https://datatracker.ietf.org/doc/draft-liu-lamps-tsp-zyhw/) — This document defines the TSP-ZYHW HTTP request field for restricting
   access to a time-stamping service without sending a subscriber
   identifier with each message imprint.  This optional HTTPS profile of
   the Time-Stamp Protocol (TSP) uses the ZYHW mechanism of ISO/IEC
   20009-4:2017/Amd 1:2026 to bind a membership proof to one complete
   time-stamp request.

   The HTTPS service verifies the proof before forwarding the unmodified
   request to the time-stamping authority.  The request, response, and
   signed token retain their existing formats.  A relying party
   validates the token without access to the proof and cannot infer
   group membership from the token.
- **draft-ni-oauth-batch-authorization-delegation-01** (new-draft, score 8, authorization) [none]: [OAuth 2.0 Batch Authorization with Agent-Specific Permissions](https://datatracker.ietf.org/doc/draft-ni-oauth-batch-authorization-delegation/) — This document defines an OAuth 2.0 mechanism that allows an
   orchestrator to request permissions for multiple sub-agents in a
   single authorization request.  The user can approve all or a subset
   of these permissions in one interaction.  The mechanism extends Rich
   Authorization Requests (RAR) to specify the intended sub-agent for
   each permission and uses Token Exchange to ensure that each sub-agent
   obtains only the permissions approved for it.
- **draft-ruvalcaba-nhe-arch-01** (new-draft, score 8, core_identity) [none]: [An Architecture for Non-Human Entities (NHE): A Class Model for Applications, Systems, Agents and Synthetic Human Intellect (SHI)](https://datatracker.ietf.org/doc/draft-ruvalcaba-nhe-arch/) — This document defines a reference architecture for Non-Human Entities
   (NHE).  An NHE is any non-human software entity that acts: it takes
   operations on other entities or resources under some grant of
   authority.  NHE is described as an abstract base class.  It defines
   the members every entity has: an identity, declared permissions, an
   intent source, a contextual baseline, parent and child links, a
   communication graph and an audit record.  Subclasses specialize those
   members: Application, System or Server, Container, Cluster or
   Service, Scheduled Job, and Agent.  Synthetic Human Intellect (SHI)
   is a specialized subclass of Agent: an agent that meets the four
   architectural properties of the SHI framework (memory-as-identity,
   emergent personality, adversarial resilience and behavioral identity
   verification).  SHI is a subset of NHE, not a synonym for it.
   Revision -00 of this document defined an NHE as a persistent,
   identity-bearing autonomous agent only; this revision makes NHE the
   base of the whole family.

   The document specifies the NHE as a functional artifact: a bounded,
   inspectable and terminable software system.  It makes no claim that
   any NHE is alive, sentient, or a moral or legal person, and such
   claims are explicitly out of scope.  It decomposes an NHE into
   components joined by interfaces, states which members and components
   each class specializes, separates the acting entity (the NHE) from
   the credentials it presents (non-human identities), and frames a
   suite of companion documents, including a companion that specifies
   how each action an NHE takes is assessed as allowed, intended and
   normal.
- **draft-ruvalcaba-nhe-memory-01** (new-draft, score 8, trust_infrastructure) [none]: [NHE Memory: A Verifiable Memory-Record Format and Reputation-Weighted Reconciliation Protocol](https://datatracker.ietf.org/doc/draft-ruvalcaba-nhe-memory/) — This document specifies two interoperability surfaces of the memory
   component of a Non-Human Entity (NHE).  Part I defines a verifiable
   memory-record format: an integrity structure in which each record
   binds a hash of its own content and version-specific hashes of the
   prior records it references, so that tampering can be detected and
   localized on demand, per-record, without a linear chain, a Merkle
   tree, or distributed consensus.  Part II defines a reconciliation
   protocol by which two divergent memory accumulations are merged
   without loss or forgery: a delta format, a reputation-weighted merge
   in which a contributed item enters at a confidence bounded by its
   contributor's reputation rather than its self-asserted value, and
   provenance that supports lineage-scoped rollback.  The data models
   are specified here; the wire encodings are deferred to the next
   revision.
- **draft-schrock-human-authorization-binding-01** (new-draft, score 8, authorization) [none]: [Binding Named-Human Authorization Evidence into Agent-Action Records](https://datatracker.ietf.org/doc/draft-schrock-human-authorization-binding/) — An action record may say that a person approved an operation.  A
   relying party needs to verify the evidence and determine whether it
   covers the operation in the record.  This document describes two ways
   to bind that evidence into an existing record.  The record can
   reference the authorization artifact by digest or embed a claim
   carrying the approvals.  Five requirements govern the binding.  The
   document applies them to SCITT Signed Statements and illustrates how
   to compare actions across formats and handle changes to a tool
   definition.  The authorization artifact retains its own verification
   rules.
- **draft-dogru-cose-slh-dsa-256s-02** (new-draft, score 7, verifiable_claims) [none]: [SLH-DSA-SHA2-256s and SLH-DSA-SHAKE-256s for COSE](https://datatracker.ietf.org/doc/draft-dogru-cose-slh-dsa-256s/) — This document registers two further parameter sets of the Stateless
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
- **draft-ietf-ocm-open-cloud-mesh-09** (new-draft, score 7, authorization) [ocm]: [Open Cloud Mesh](https://datatracker.ietf.org/doc/draft-ietf-ocm-open-cloud-mesh/) — Open Cloud Mesh (OCM) is a server federation protocol that is used to
   notify a Receiving Party that they have been granted access to some
   Resource.  It has similarities with authorization flows such as
   OAuth, as well as with social internet protocols such as ActivityPub
   and email.

   A core use case of OCM is when a user (e.g., Alice on System A)
   wishes to share a resource (e.g., a file) with another user (e.g.,
   Bob on System B) without transferring the resource itself or
   requiring Bob to log in to System A.

   While this scenario is illustrative, OCM is designed to support a
   broader range of interactions, including but not limited to file
   transfers.

   Open Cloud Mesh handles interactions only up to the point where the
   Receiving Party is informed of their access to the Resource.  Actual
   Resource access is subsequently managed by other protocols, such as
   WebDAV.
- **draft-zhu-ilang-00** (new-draft, score 7, core_identity) [none]: [The iLang Document Format: Media Type and Well-Known URI Registrations](https://datatracker.ietf.org/doc/draft-zhu-ilang/) — iLang (I Language) is a line-oriented UTF-8 text format in which AI
   agents state what they are, what they intend, what they verified,
   what they could not verify, and what they will roll back, in a form
   another agent or a deterministic checker can read.  The format is
   maintained in the iLang Specification, an open document published
   under the MIT license with a persistent identifier.

   This document gives an overview of the iLang document format,
   registers the "application/vnd.ilang" media type, and registers the
   "ilang" well-known URI suffix together with the JSON document a host
   serves at that location to announce its iLang support.

## Monitor

- **draft-arroyo-gap32-sponge1024-02** (new-draft, score 6, core_identity) [none]: [GAP-32 Sponge-1024 Permutation, Blok AEAD, and Constant-Time MAC](https://datatracker.ietf.org/doc/draft-arroyo-gap32-sponge1024/) — This document specifies Sponge-1024, a 1024-bit table-free, constant-
   time ARX-multiplicative cryptographic permutation (24 bijective
   rounds, zero S-box lookup tables), together with its MonkeyDuplex
   authenticated encryption mode Blok AEAD v1 (rate r = 512 bits,
   capacity c = 512 bits, 256-bit key, 192-bit nonce, 256-bit
   authentication tag), the GAP32-V5 keyed-first MAC, and the versioned
   IANA Private Enterprise Number 67975 OID registry subtree.

   Revision -02 incorporates feedback from public CFRG review: it
   provides exact byte-level encoding, multi-rate 10*1 padding, explicit
   domain separation constants, and boundary-case processing rules
   (empty inputs, partial blocks, 63-byte coalesced padding, and exact
   64-byte/128-byte block boundaries); defines normative nonce-
   management requirements for concurrent, distributed, and persistent
   deployments; establishes conservative per-key operational usage
   limits with fail-closed key retirement; separates the base
   permutation OID from versioned mode OIDs; separates functional/
   interoperability, cryptographic security, and implementation side-
   channel evidence; and provides full positive boundary and negative
   interoperability Known Answer Tests (KATs).  All mode-level security
   bounds hold strictly within the ideal-permutation model; independent
   full-round cryptanalysis is explicitly invited.
- **draft-du-6man-agent-nd-extension-00** (new-draft, score 6, agent_identity) [none]: [Neighbor Discovery Extensions for Embodied AI Agent Communications](https://datatracker.ietf.org/doc/draft-du-6man-agent-nd-extension/) — To complete certain cooperative tasks, embodied AI Agents often need
   to form temporary groups on a local link; in other words, they need
   to form a temporary local network.  During the network establishment,
   the embodied AI Agents may need to exchange some parameters.  This
   document proposes extensions to IPv6 Neighbor Discovery (ND) options
   that allow such parameters to be carried in ND messages, and to be
   encrypted when confidentiality is required.
- **draft-garg-oauth-revocation-acknowledgement-05** (new-draft, score 6, authorization) [none]: [A Signed Acknowledgement for OAuth Revocation Requests: Requirements](https://datatracker.ietf.org/doc/draft-garg-oauth-revocation-acknowledgement/) — A party that asks an OAuth authorization server to revoke a token
   receives a bare status code.  It holds nothing it can later show to a
   third party to establish that it asked, or when.  This document
   states requirements for a signed acknowledgement that the
   authorization server returns to the revoking party.  The
   acknowledgement attests only that a revocation request naming a given
   token was received at a given time.  It does not attest that the
   token was valid or that revocation has taken effect.  The document
   also states how a later statement about the end of authority can be
   joined to the acknowledgement, and lists open issues.
- **draft-ietf-cose-composite-claims-00** (new-draft, score 6, verifiable_claims) [cose]: [Composite Token Claims](https://datatracker.ietf.org/doc/draft-ietf-cose-composite-claims/) — Composite claims are claims for CBOR Web Tokens (CWTs) and JSON Web
   Tokens (JWTs) that define logical relationships between sets of
   claims.  This document also defines a CWT representation of the
   "crit" (Critical) claim.
- **draft-jones-outerprise-figure-eight-00** (new-draft, score 6, core_identity) [none]: [Outerprise Figure-Eight: Detached Cryptographic Transportation, Identity Continuity, and Authenticated Return Handoffs](https://datatracker.ietf.org/doc/draft-jones-outerprise-figure-eight/) — This document proposes a composition profile for detached digital
   cargo transportation and independently examinable return evidence.
   Two coupled workflows connect publication lineage and recipient
   examination through a scoped entity relationship, typed Merkle
   commitments, and a COSE signed checkpoint.  The profile distinguishes
   exact-byte transport, representation migration, offline independent
   verification, replay, conflict, and reconciliation.  Reported
   observations are scoped separately from untested end-to-end closure.
- **draft-scott-flowengine-00** (new-draft, score 6, adjacent_watchlist) [none]: [FlowEngine: Client-Side Word Parsing Engine Architecture](https://datatracker.ietf.org/doc/draft-scott-flowengine/) — This document describes the FlowEngine-FLWE (FLWE) architecture, a
   client-side word-parsing and no-ingestion engine model designed for
   Zero Data Exposure and Zero Trust operation.  All parsing,
   tokenization, linguistic checking, deterministic friction detection,
   cryptographic digesting, and cost modeling execute locally inside the
   submitting browser, keeping unstructured input text off remote
   servers and out of persistent storage.

   To preserve confidentiality of both user inputs and operator-defined
   cost parameters, FLWE pairs an agnostic hash-and-purge lifecycle with
   an abstract multiplicative blind-oracle pattern and an optional
   client-side encrypted vault.  This document defines architectural
   invariants, lifecycle semantics, operational hardening controls, and
   recovery tiers without disclosing proprietary serialization layouts,
   effective-scalar derivations, or vendor-specific implementations.
- **draft-secchi-dg-dts-00** (new-draft, score 6, trust_infrastructure) [none]: [Dexmond Global DNS Trust Standard (DG-DTS): A Measurable Framework for DNSSEC Deployment, Validation, and Operational Assurance](https://datatracker.ietf.org/doc/draft-secchi-dg-dts/) — This document specifies DG-DTS v1.0-draft (Dexmond Global DNS Trust
   Standard), a vendor-neutral, evidence-based technical and operational
   framework for measuring, validating, and reporting DNSSEC deployment
   and operational assurance.  DG-DTS separates authoritative zone
   signing from recursive validation, separates publicly observable
   technical controls from attested organizational governance controls,
   enforces deterministic anti-gaming score caps, and defines six
   progressive assurance levels (LEVEL_0 through LEVEL_5).

   This document is an independent draft proposal published for external
   peer review.  It has not been submitted to the IETF Datatracker, is
   not an IETF consensus document, is not an officially recognized
   industry standard or accreditation, and does not constitute
   regulatory certification or compliance.
- **draft-thallapelly-oasnt-enforce-02** (new-draft, score 6, authorization) [none]: [OASNT-ENFORCE: Request-Bound Enforcement of Attested Action Authorization](https://datatracker.ietf.org/doc/draft-thallapelly-oasnt-enforce/) — This document profiles the enforcement of OASNT tokens at the point
   of execution.  It defines the OASNT-Token HTTP field, the rules by
   which an enforcement point derives the observed request from the
   octets it will itself forward, a verification procedure for relying
   parties that hold no request-to-action mapping, uniform refusal
   behavior, and the set of refusals a conforming enforcement point is
   required to produce.  It further defines an optional grp claim and an
   exclusivity ledger, by which a set of tokens issued from one human
   confirmation is made spendable only once between them, and fixes
   which relying party in a deployment performs that consumption.  An
   enforcement point conforming to this profile makes a human approval a
   precondition of execution for the requests it fronts, without any
   change to the protected service.
- **draft-choi-arpp-00** (new-draft, score 5, agent_identity) [none]: [The AI Reservation Proxy Protocol (ARPP)](https://datatracker.ietf.org/doc/draft-choi-arpp/) — A person may have several AI agents, from different makers, that know
   nothing of each other.  Each can make a reservation.  Together they
   can promise one person's time twice, or meet the same goal more than
   once, and a business that receives such a request cannot tell whether
   the person agreed to it.  This document describes the AI Reservation
   Proxy Protocol (ARPP): what an agent, a registry the person has
   chosen, the person's own device and a business exchange, so that one
   goal is met once, one time is promised once, and a business can check
   that the person approved.
- **draft-correa-wysiwys-consent-binding-01** (new-draft, score 5, trust_infrastructure) [none]: [WYSIWYS Consent Binding: Binding a Human Approval to the Action an Agent Dispatches](https://datatracker.ietf.org/doc/draft-correa-wysiwys-consent-binding/) — Software agents increasingly show a human a surface (a purchase
   summary, a button, a tool call with its arguments), obtain an
   approval, and then dispatch an action.  In most current agent
   protocols the approval is not bound to the action: the values the
   human saw and the payload that is dispatched travel in independent
   fields, and the state they come from can change between the approval
   and the dispatch.  An agent, or content that steers it, can show one
   thing and act on another.

   This document defines a consent binding: a deterministic digest over
   a canonical encoding of the displayed surface and the resolved action
   target, optionally signed, carried with the approval.  The party that
   performs the action recomputes the digest from what it is about to
   do, at the moment it does it, and refuses on any mismatch.  The
   document fixes a byte layout, a carrier object, the verification rule
   and conformance vectors, and it states which property the binding
   gives (integrity of the surface about to be acted on) and which it
   does not (authenticity of what a human actually saw).

About This Document

   This note is to be removed before publishing as an RFC.

   Earlier versions of this text (v0.1 to v0.4, November and December
   2026) were archived under the concept DOI 10.5281/zenodo.23933179
   [ZENODO].  The canonical byte layout and the conformance vectors are
   unchanged from v0.2 of that series.  Source, vectors and a reference
   implementation are at https://github.com/cleitonaugusto/wysiwys-
   consent-binding.

Changes from -00

   This note is to be removed before publishing as an RFC.

   *  A signature the verifier does not verify against a key it trusts
      no longer counts as a signature, and a binding that carries one
      the verifier cannot check is refused (Section 4.1, Section 5).
      Running a third party's test cases against the reference
      implementation showed that -00 left this case open.

   *  A mapping now lists by name the fields of the action its surface
      encodes; for payments the list includes the payee (Section 3).

   *  New text on how the binding composes with a display attestation
      made at approval time (Section 6), and the corresponding prior art
      (Appendix B).

   *  Whether an action requires a signed binding is stated to be
      verifier policy (Section 4.1).

   *  A profile over the JSON Canonicalization Scheme is listed as an
      open issue (Section 10).

   *  The canonical v1 encoding and the conformance vectors are
      unchanged.
- **draft-das-ai-chip-cyber-containment-00** (new-draft, score 5, trust_infrastructure) [none]: [AI Chip and Semiconductor Cybersecurity: Hardware-Enforced Execution Authority, DMA Security, Fault Containment and Secure Recovery Across AI Accelerators and Chiplets](https://datatracker.ietf.org/doc/draft-das-ai-chip-cyber-containment/) — Based on Sangam Kumar Das's Mothership PCT/IB2026/055615, filed 4
   June 2026 and published 16 July 2026 as WO 2026/150382 A2 through
   WIPO PATENTSCOPE.  The inventor reports Zenodo disclosure on 30 July
   2026; its specific dated record remains unverified.  Foundational
   archives: https://zenodo.org/records/25321668 and https://zenodo.org/
   records/24767451.  Cybersecurity and semiconductor disclosures:
   https://zenodo.org/records/25182127 and https://zenodo.org/
   records/25034137.  Top 10 questions this draft answers: 1.  Why does
   AI chip security need an authority check at the native acceptance
   boundary? 2.  What distinguishes physical buffer lifetime from remote
   effect lifetime? 3.  What is incarnation-bound delegated native
   authority? 4.  Where must the revocation linearization point reside?
   5.  What is the sealed accepted-issue frontier? 6.  Why is accepted
   terminal accounting not equivalent to a DMA fence? 7.  What does
   dependency-qualified containment protect? 8.  What does a bank
   dependency summary prove? 9.  Why separate retained message custody
   from native execution permission? 10.  What distinguishes a physical
   frame, allocation generation and logical state view?  This individual
   informational draft explores hardware enforcement of current
   authority at native acceptance, independent DMA and physical closure,
   bounded terminal accounting, conservative dependency containment,
   receiver-local grants and independent recovery of quarantined
   computational state.  It separates local acceptance, remote effect
   outcome and physical retirement.  It includes 48 defensive cases, 150
   FAQs and six finite abstract software checks.  RATS and ACE relevance
   is discussed.  Authored RTL is not claimed simulated, synthesized or
   validated in silicon; no universal attack prevention or new wire
   standard is claimed.
- **draft-farrel-dawn-discovery-context-01** (new-draft, score 5, adjacent_watchlist) [none]: [AI Resource Discovery in Context](https://datatracker.ietf.org/doc/draft-farrel-dawn-discovery-context/) — The Discovery of Agents With Names (DAWN) working group focuses on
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
- **draft-gunuganti-agent-approval-evidence-01** (new-draft, score 5, adjacent_watchlist) [none]: [Owner-Approved Agent Spending with Sealed Evidence: The Approval-Evidence Object for Agent Action Protocols](https://datatracker.ietf.org/doc/draft-gunuganti-agent-approval-evidence/) — When a software agent spends a person's money, current agent
   protocols often carry only the agent's statement that the owner
   approved.  Personal Agent Protocol 1.0, Operations version 3, labels
   user and agent approvals, but the company still cannot see how
   approval was given or check the instruction behind an agent approval.
   This document describes a running system -- an owner-set machine-
   checkable mandate, a deterministic recorded check, approval on a
   surface the agent cannot operate, a single-use token bound to the
   exact action, and a sealed owner-held receipt grading approval PROVEN
   and completion REPORTED and PINNED -- and specifies the sealed
   approval evidence a relying party can verify mechanically.  The
   design narrows trust to the approval service, without entering the
   payment path or claiming counterparty-signed settlement.
- **draft-hillier-coverage-attestation-01** (new-draft, score 5, trust_infrastructure) [none]: [The Coverage Attestation Profile (CAP-1)](https://datatracker.ietf.org/doc/draft-hillier-coverage-attestation/) — An examination report that says something was not found seldom says
   what was searched.  This document specifies the Coverage Attestation
   Profile (CAP-1), a JSON format that states what an examination
   examined, what it did not, and why.  Each population has a
   denominator with a declared basis, every unexamined unit is listed
   with a reason from a closed set, and a claim of absence names the
   population that bounds it.
- **draft-janbjer-dewp-05** (new-draft, score 5, adjacent_watchlist) [none]: [Deterministic Evidence & Witness Protocol (DEWP) Specification](https://datatracker.ietf.org/doc/draft-janbjer-dewp/) — This document specifies the Deterministic Evidence and Witness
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
   verifier's anchor policy require specific anchor algorithms.  Version
   1.3 adds a finding for a trusted confirmation observed after the
   evidence window closed; it never changes the status.  The
   specification also defines a streaming format that the reference
   implementations do not yet implement.
- **draft-liu-lamps-cmp-zyhw-00** (new-draft, score 5, core_identity) [none]: [Using Password-Based Anonymous Entity Authentication in the Certificate Management Protocol (CMP)](https://datatracker.ietf.org/doc/draft-liu-lamps-cmp-zyhw/) — This document specifies an optional initial registration scheme for
   the Certificate Management Protocol (CMP).  An applicant requests a
   first certificate under a fresh pseudonym and proves eligibility
   using the ZYHW mechanism of ISO/IEC 20009-4:2017/Amd 1:2026.

   Two CMP information types carry the challenge exchange and the
   membership proof.  A protected header links the initialization
   request to the completed challenge transaction.  The applicant uses
   the new signing key for message protection, proof of possession, and
   explicit certificate confirmation.  The registration scheme does not
   define a new CMP protection algorithm.
- **draft-liu-lamps-est-zyhw-00** (new-draft, score 5, core_identity) [none]: [Using Password-Based Anonymous Entity Authentication in Enrollment over Secure Transport (EST)](https://datatracker.ietf.org/doc/draft-liu-lamps-est-zyhw/) — This document defines a PKCS #10 attribute for applicants who qualify
   for a certificate by membership in a group.  In this optional profile
   of Enrollment over Secure Transport (EST), the applicant obtains a
   challenge and includes a ZYHW membership proof in a signed simple
   enrollment request.  The proof binds the requested key and
   certificate details to the enrollment endpoint and the TLS
   connection.

   The profile uses ISO/IEC 20009-4:2017/Amd 1:2026.  It specifies how
   to renew the proof when issuance is deferred without treating the
   retry as a second application.  The proof neither identifies the
   applicant nor replaces proof of possession of the private key.  The
   issued certificate format is unchanged.
- **draft-ruvalcaba-nhe-bootstrap-01** (new-draft, score 5, adjacent_watchlist) [none]: [NHE Constrained Bootstrap: A Self-Describing Capability and Constraint Declaration Protocol for Non-Human Entities](https://datatracker.ietf.org/doc/draft-ruvalcaba-nhe-bootstrap/) — This document specifies how a Non-Human Entity (NHE) declares, at
   bootstrap, what it is capable of and is thereby bounded in what it is
   permitted to do.  An entity produces a signed, self-describing
   capability manifest through automated introspection; a coordinator
   classifies the manifest into a capability tier that maps to a
   permission matrix - the set of task types the entity is authorized to
   perform - and every subsequent task dispatch is gated against that
   envelope.  The result is a verifiable, self-describing constraint on
   an entity established at the moment it joins, realizing the bounded-
   authority invariant of the NHE architecture at boot time.  The
   manifest and handshake data model is specified here; the wire
   encoding is deferred to the next revision.
- **draft-wright-payment-verdict-intent-01** (new-draft, score 5, core_identity) [none]: [The "verdict" Intent for the HTTP Payment Authentication Scheme](https://datatracker.ietf.org/doc/draft-wright-payment-verdict-intent/) — This document defines the "verdict" intent for the HTTP Payment
   authentication scheme.  Under this intent, a payment method reserves
   the payer's funds.  It pays them to the payee only on a verdict
   record that a named verifier writes on a claim about the payee's
   work.  The record does not show that the claim is true.  A checker
   must report the record's state as "released", and the record's result
   must equal the result that the request states.  The method checker
   can report a record as released, with a result that is neither the
   pass result nor a declining result.  Such a record ends the
   reservation, and the funds return to the payer.  For a stated window
   after settlement, the verifier can withdraw the payment by a
   retraction of the record that meets stated conditions.  The verifier
   must be neither the payer nor the payee.  A request can also name the
   issuer of an authority record, on whether the paying agent held its
   principal's authority.  Such a record can end the reservation before
   settlement, or withdraw the payment after it.
- **draft-wright-verdict-record-06** (new-draft, score 5, trust_infrastructure) [none]: [Verdict Records: Results on Claims that Cite Receipts as Evidence](https://datatracker.ietf.org/doc/draft-wright-verdict-record/) — This document defines a verdict record: a statement, bound to its
   issuer, of a result reached on a claim, together with the evidence
   the result relies on and the rule by which the result can be re-
   derived.  Evidence is cited by digest and can be a receipt or record
   in any format, such as a SCITT Receipt or an Agent Action Capsule.
   The document defines how a checker checks a verdict record and what
   such a check does and does not show.  It defines no receipt format
   and changes none.
- **draft-xg-payment-dispute-profile-04** (new-draft, score 5, trust_infrastructure) [none]: [Card-Scheme Dispute Evidence Profile of Signed Decision Receipts](https://datatracker.ietf.org/doc/draft-xg-payment-dispute-profile/) — In an agent-initiated payment dispute, the payer, the merchant, the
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
- **draft-zhangb-cats-csma-implementation-05** (new-draft, score 5, adjacent_watchlist) [none]: [CATS Service Metric Reporting for Centralized Deployments: SCI-C-SMA and C-SMA-C-PS Message Specification](https://datatracker.ietf.org/doc/draft-zhangb-cats-csma-implementation/) — This document defines service metric messages for centralized CATS
   deployments, where the CATS Path Selector (C-PS) operates as a
   logically centralized controller component.  It specifies messages
   exchanged between a Service Contact Instance (SCI) and a CATS Service
   Metric Agent (C-SMA), and between a C-SMA and a C-PS, including
   message types, common information elements, interaction patterns,
   concrete message structures, and processing rules.

   Dynamic metric observations are carried as metric entry lists, with
   metric identifiers and metric attributes reused from the CATS metric
   definition specification.  The CATS YANG data model remains the
   preferred mechanism for managed configuration, including which
   metrics are collected, sampling intervals, filters, and suppression.

   The document does not define a specific transport protocol, encoding,
   wire format, or protocol binding, and it is not intended for
   widespread distributed flooding of service metrics across forwarding
   nodes in a routing domain.  It identifies the transport capabilities
   required to support these messages.
- **draft-zhangb-dawn-entity-mdi-02** (new-draft, score 5, adjacent_watchlist) [none]: [Generalizing the DAWN MDI for All Entity Types](https://datatracker.ietf.org/doc/draft-zhangb-dawn-entity-mdi/) — The DAWN Minimum Discoverable Information (MDI) model
   [I-D.cui-dawn-mdi-model] defines a small, protocol-independent header
   with mandatory Name and Endpoint elements and six optional elements.
   In parallel, local-discovery work
   [I-D.jakab-dawn-agent-discovery-mdns]
   [I-D.blwm-dawn-common-discovery-parameters] uses a single DNS-SD
   service type for agent protocols, distinguished by a protocol key,
   one instance per protocol, and a reference to richer metadata.

   This document reuses that eight-element MDI baseline once and
   specifies how DAWN applies it across entity types -- agent, catalog,
   service, and model -- under two Endpoint modes (carried in
   Endpoint.purpose): _interactive_ for immediate use after discovery
   (connection information and recommended compact capability hints via
   the _caps_ Extension) and _description_ for later retrieval of a
   native card or document via a resolvable URL (with an optional brief,
   non-authoritative _summary_ Extension for triage).  It defines the
   entity type registry, per-type profiles, proposed separate DNS-SD
   base service types with protocol subtypes, and detailed TXT, SVCB,
   and illustrative JSON bindings.
- **draft-zhou-structured-data-schema-interaction-01** (new-draft, score 5, agent_identity) [none]: [Structured Data Schema Interaction Protocol for Multi-Agent Collaboration](https://datatracker.ietf.org/doc/draft-zhou-structured-data-schema-interaction/) — This document defines a structured data schema interaction protocol
   for multi-agent collaboration.  As AI agents increasingly
   interoperate across heterogeneous platforms, natural-language-based
   communication suffers from semantic drift, high inference overhead,
   and ambiguous data flow.  This protocol introduces a standardized
   key-value schema with semantic annotations, enabling deterministic,
   efficient, and interoperable agent-to-agent communication.  A
   lightweight schema negotiation mechanism is provided for initial
   alignment at the beginning of communication, while an optional key-
   value update mechanism allows agents to reflect evolving requirements
   without breaking existing structured data schema interaction
   protocol.
- **draft-palanisamy-scitt-aac-otel-02** (new-draft, score 4, adjacent_watchlist) [none]: [OpenTelemetry Correlation Extension for Agent Action Capsules](https://datatracker.ietf.org/doc/draft-palanisamy-scitt-aac-otel/) — This document defines org.agentactioncapsule.otel, a namespaced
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

## Adjacent / watchlist

- **draft-acosta-crypto-agility-manifest-03** (new-draft, score 3, core_identity) [none]: [A Well-Known Crypto-Agility Manifest](https://datatracker.ietf.org/doc/draft-acosta-crypto-agility-manifest/) — This document defines a JSON manifest for publishing a system's
   cryptographic capabilities, migration plans and evidence references
   at a well-known HTTPS location.  It distinguishes declarations from
   measurements and treats key establishment and authentication
   separately.  The manifest neither negotiates algorithms nor
   authorizes changes.
- **draft-benmbark-personafile-04** (new-draft, score 3, adjacent_watchlist) [none]: [Personafile Format (PFS) 1.0 - A Document Format for the Internet of Personas](https://datatracker.ietf.org/doc/draft-benmbark-personafile/) — The Personafile Project uses the term Internet of Personas (IoP) for
   an ecosystem in which publishers describe conversational personas in
   portable plain-text documents that independent clients can discover
   and read.  This document specifies the Personafile Format (PFS) 1.0:
   the UTF-8 envelope, metadata headers, a minimal seven-element
   declarative markup subset (pf:a, pf:embed, pf:asset, pf:context,
   pf:skill, pf:api, and pf:form), uniform href addressing, paired embed
   local overlays, portable zero-database session conventions, a host-
   neutral lazy-loading Picker model, and HTTPS discovery via HTTP Link
   headers, HTML links, and a well-known URI.  "Personafile" is the
   brand of the Personafile Project; this specification defines the open
   Personafile Format.
- **draft-borror-nntp3-07** (new-draft, score 3, core_identity) [none]: [Network News Transfer Protocol 3.0 (NNTP 3.0)](https://datatracker.ietf.org/doc/draft-borror-nntp3/) — This document describes a client-server protocol for threaded
   discussions on an independently operated server.  An operator can
   admit people to the server without a public directory or an external
   identity provider.  Every account can read and post in every group on
   that server and address an article to particular accounts.  A server
   is private or public.  On a public server anyone who can reach it can
   read without an account.  Readers can switch applications,
   synchronize several devices, and read downloaded articles offline.
   The protocol uses line commands over TCP with TLS and JSON objects.
   Optional extensions support file attachments, personal profiles,
   group charters with owners, pinned threads and waiting for changes.
   The experiment tests whether independently developed clients and
   servers agree on access revocation, safe retries, and private reading
   state.  The project name, NNTP 3.0, reflects the influence of the
   Network News Transfer Protocol.
- **draft-ferro-dnsop-apertodns-protocol-04** (new-draft, score 3, core_identity) [none]: [ApertoDNS Protocol: A Modern Dynamic DNS Update Protocol](https://datatracker.ietf.org/doc/draft-ferro-dnsop-apertodns-protocol/) — This document specifies the ApertoDNS Protocol, a modern RESTful
   protocol for dynamic DNS (DDNS) updates.  It provides a secure,
   provider-agnostic alternative to legacy protocols, with native
   support for IPv4, IPv6, bulk updates, automatic IP detection, TXT
   record management for ACME DNS-01 challenges, and standardized
   authentication mechanisms.

   The protocol uses well-known URIs (RFC 8615), JSON payloads (RFC
   8259), and bearer token authentication (RFC 6750) to enable
   interoperable dynamic DNS services across different providers.
- **draft-ietf-6man-ipv6-neighbor-discovery-yang-11** (new-draft, score 3, adjacent_watchlist) [6man]: [A YANG Data Model for IPv6 Neighbor Discovery](https://datatracker.ietf.org/doc/draft-ietf-6man-ipv6-neighbor-discovery-yang/) — This document defines a YANG data model to manage IPv6 Neighbor
   Discovery (ND) and related functions, including IPv6 address
   resolution, redirect, proxy Neighbor Advertisement, Neighbor
   Unreachability Detection (NUD), Duplicate Address Detection (DAD),
   and Enhanced Duplicate Address Detection.
- **draft-ietf-ccamp-flexe-yang-cm-13** (new-draft, score 3, adjacent_watchlist) [ccamp]: [YANG Data Model for FlexE Management](https://datatracker.ietf.org/doc/draft-ietf-ccamp-flexe-yang-cm/) — This document defines a YANG data model for the configuration and
   management of Flex Ethernet (FlexE) groups and FlexE clients on a
   network element.
- **draft-ietf-iotops-security-protocol-comparison-10** (new-draft, score 3, verifiable_claims) [iotops]: [Comparison of Constrained Application Protocol (CoAP) Security Protocols](https://datatracker.ietf.org/doc/draft-ietf-iotops-security-protocol-comparison/) — This document analyzes and compares the sizes of key exchange flights
   and the per-packet message size overheads when using different
   security protocols to secure the Constrained Application Protocol
   (CoAP).  Small message sizes are very important for reducing energy
   consumption, latency, and time to completion in constrained radio
   networks such as Low-Power Wide Area Networks (LPWANs).  The analyzed
   security protocols are Transport Layer Security (TLS), Datagram
   Transport Layer Security (DTLS), Ephemeral Diffie-Hellman Over COSE
   (EDHOC), Object Security for Constrained RESTful Environments
   (OSCORE), and Group OSCORE.  The DTLS and TLS record layers are
   analyzed with and without Generic Header Compression for IPv6 over
   Low-Power Wireless Personal Area Networks (6LoWPAN-GHC).  DTLS is
   analyzed with and without Connection ID.  The analysis helps
   deployers, implementers, and protocol designers to estimate the cost
   of securing CoAP and to choose protocols and options accordingly.
- **draft-ietf-ivy-network-inventory-location-07** (new-draft, score 3, adjacent_watchlist) [ivy]: [A YANG Data Model for Network Inventory Location](https://datatracker.ietf.org/doc/draft-ietf-ivy-network-inventory-location/) — This document defines a YANG data model for Network Inventory
   location (e.g., site, room, rack, geo-location data), which provides
   location information with different granularity levels for
   inventoried network elements.
- **draft-ietf-jmap-metadata-06** (new-draft, score 3, core_identity) [jmap]: [JMAP Object Metadata](https://datatracker.ietf.org/doc/draft-ietf-jmap-metadata/) — This document defines an extension to the JSON Meta Application
   Protocol (JMAP) that lets clients and servers attach metadata to
   objects of existing JMAP data types.  Each data type the server lists
   gains two new properties, metadata and privateMetadata, whose values
   are objects keyed by _namespace identifier_. A namespace identifier
   is either a name registered with IANA or a domain name controlled by
   the vendor providing the namespace; the latter allows vendors and
   applications to extend the metadata schema without prior
   coordination.  Because metadata is carried as a property on the
   related object, clients use the existing /get, /set, /changes, and
   /query methods to read, modify, and synchronize it.
- **draft-ietf-lake-edhoc-grease-05** (new-draft, score 3, authorization) [lake]: [Applying Generate Random Extensions And Sustain Extensibility (GREASE) to LAKE Extensibility](https://datatracker.ietf.org/doc/draft-ietf-lake-edhoc-grease/) — This document applies the extensibility mechanism GREASE (Generate
   Random Extensions And Sustain Extensibility), which was pioneered for
   TLS, to the ecosystem of the Lightweight Authenticated Key Exchange
   (LAKE).  It reserves a set of External Authorization Data (EAD)
   labels and unusable cipher suites that may be included in messages to
   ensure peers correctly handle unknown values.
- **draft-ietf-mboned-multicast-yang-model-19** (new-draft, score 3, adjacent_watchlist) [mboned]: [A YANG Data Model for Multicast Services](https://datatracker.ietf.org/doc/draft-ietf-mboned-multicast-yang-model/) — This document provides a generic multicast YANG data model that shows
   the relevant technologies or protocols used by multicast flows.  It
   provides a management view for network administrators to obtain
   information about multicast services.
- **draft-ietf-ocm-integration-protocol-01** (new-draft, score 3, adjacent_watchlist) [ocm]: [Open Cloud Mesh Integration Protocol](https://datatracker.ietf.org/doc/draft-ietf-ocm-integration-protocol/) — The Open Cloud Mesh Integration Protocol (OCM-IP) defines how an Open
   Cloud Mesh (OCM) Server can integrate supporting servers, such as
   SSH/SFTP servers, web application platforms, or stand-alone WebDAV
   servers, to perform protocol-specific work on its behalf.

   OCM-IP makes it possible for existing OCM Servers to offload protocol
   specific interactions to stand-alone servers, or even implement OCM
   as a lightweight server that handles only the OCM parts of a
   deployment: discovery, share creation, token issuance and signing.
   Anything protocol-specific, such as serving files over WebDAV,
   providing SSH access, or running an interactive web application, can
   be handed off to one or more Protocol Servers running elsewhere,
   possibly operated with different software and on different
   infrastructure.

   OCM-IP defines three integration modes: a provisioned mode, in which
   the OCM Server pushes Share information to the Protocol Server over a
   signed back channel; a self-contained mode, in which the Share
   information is embedded in the signed access token itself, so that
   the Protocol Server needs no per-share state and no inbound API at
   all; and an introspected mode, in which the Protocol Server validates
   presented credentials through a token introspection endpoint,
   restoring compatibility with Receiving Servers that do not support
   token exchange.

   OCM-IP is a protocol between the Sending OCM Server and its Protocol
   Servers only.  The Receiving Server is not involved in, and does not
   need to be aware of, this protocol: everything it observes is
   indistinguishable from the Sending Server serving the access
   protocols itself.  For this reason, an OCM Sending Server MAY adopt a
   different strategy to interoperate with Protocol Servers, including
   e.g. establishing trust via shared keys, without compromising
   compliance with the OCM protocol.
- **draft-ietf-sidrops-moa-profile-07** (new-draft, score 3, authorization) [sidrops]: [A Profile for Mapping Origin Authorizations (MOAs)](https://datatracker.ietf.org/doc/draft-ietf-sidrops-moa-profile/) — This document proposes a new approach by leveraging Resource Public
   Key Infrastructure (RPKI) architecture to verify the authenticity of
   the mapping origin of an IPv4 address block.  MOA is a newly defined
   cryptographically signed object that provides a means for the address
   holder to authorize an IPv6 mapping prefix to originate mapping for
   one or more IPv4 prefixes.  When receiving the MOA objects from the
   relying parties, PE devices can verify and discard invalid address
   mapping announcements from unauthorized IPv6 mapping prefixes to
   prevent IPv4 prefix hijacking.
- **draft-isaakian-ipsecme-ikev2-pqr-00** (new-draft, score 3, core_identity) [none]: [A Post-Quantum-Only Profile of IKEv2 with ML-KEM-1024, ML-DSA-87, and Group Key Augmentation](https://datatracker.ietf.org/doc/draft-isaakian-ipsecme-ikev2-pqr/) — This document defines IKEv2-PQR, a profile of the Internet Key
   Exchange Protocol Version 2 (IKEv2) for closed networks of mutually
   known gateways.  The profile uses ML-KEM-1024 as the only key
   exchange and ML-DSA-87 as the only authentication method.  It has no
   classical algorithm and no fallback.  Peers use self-issued
   certificates that are pinned by a signed membership list.

   This document also defines Group Key Augmentation (GKA), an optional
   use of a pre-provisioned symmetric group key.  In augmented mode, a
   key derived from the group key is combined with the IPsec keys that
   IKEv2 produces.  In standalone mode, a short exchange based on the
   group key and a fresh ML-KEM-1024 key replaces IKEv2.
- **draft-kapiyoldas-teas-recovery-capacity-01** (new-draft, score 3, adjacent_watchlist) [none]: [Reusing Link Capacity after a Change of Traffic Engineering Coordinator](https://datatracker.ietf.org/doc/draft-kapiyoldas-teas-recovery-capacity/) — A traffic engineering coordinator can fail after an ingress has
   switched a flow but before traffic has drained from its old path.  A
   successor may observe the new selected path while an earlier action
   can still contribute load to the old resource, or while an earlier
   command remains unresolved.  This document presents a conservative
   accounting model and implementation test cases for deciding when an
   old-path capacity claim may be reduced.  It discusses how the
   question relates to existing stateful PCEP and recovery-admission
   work.  It defines no protocol extensions and does not claim that a
   selected-path report alone proves downstream drain.
- **draft-kodama-talink-00** (new-draft, score 3, core_identity) [none]: [ta-link: A Low-Latency Connectionless Transport for Short-Range Radio Links](https://datatracker.ietf.org/doc/draft-kodama-talink/) — This document specifies ta-link, a thin connectionless transport that
   carries small datagrams between nearby devices over a short-range
   radio link with low latency.  This document defines its operation
   over three lower layers: IEEE 802.11, using Action frames of the
   Vendor Specific category without association to an access point; IEEE
   802.15.4 at 2.4 GHz and 250 kbit/s, using Data frames without a
   coordinator; and the same frames at 2 Mbit/s with GMSK.  Other lower
   layers may be defined later.  It defines the frame format,
   addressing, transport-level acknowledgement and retransmission with a
   per-send retry limit and lifetime, duplicate detection across sender
   restarts, channel move and receiver busy announcements, and an
   abstract service interface.  It defines no encryption or
   authentication.  The protocol does not depend on any particular chip,
   driver, or operating system; what it needs from the lower layer is
   stated as a set of requirements.
- **draft-kodama-talslt-00** (new-draft, score 3, core_identity) [none]: [ta-lslt: Loosely Synchronized Leaderless Timelines](https://datatracker.ietf.org/doc/draft-kodama-talslt/) — This document specifies ta-lslt, a small protocol with which a group
   of nearby devices shares one time base and any number of timelines on
   that time base, without a leader, a server, or an infrastructure
   network.  A timeline states which position is reached at which shared
   time and at which speed it advances, together with at most one change
   that takes effect at a stated time.  Any device can change a
   timeline, and devices that were separated return to one time base and
   one state when they can communicate again.  The protocol does not
   depend on a particular lower layer; this document defines its use
   over UDP, over serial lines and MIDI connections between two devices,
   and over simple radio systems.  It defines no encryption or
   authentication.
- **draft-kuzyaev-mlp-core-00** (new-draft, score 3, core_identity) [none]: [Media Lane Protocol (MLP) Version 1: Core Wire Format and Session](https://datatracker.ietf.org/doc/draft-kuzyaev-mlp-core/) — The Media Lane Protocol (MLP) is an application-layer transport for
   real-time interactive media over links that are slow, lossy, or both.
   This document defines the self-contained core of MLP version 1: the
   fragment header and extension grammar, the traffic classes and
   priorities, the object and update assembly rules, the restricted
   Protocol Buffers body encoding, the class bodies, the session
   handshake, parking and resumption, acknowledgements, convergence,
   flow control, loss measurement, and the core code point assignments.
   Capacity estimation, pacing, QoS, forward error correction, the input
   path, and concrete carrier bindings are specified by optional
   companion documents that extend this core through capability-gated
   rules.  MLP does not define media encoding, session authentication,
   or a signaling protocol; it runs inside an authenticated,
   confidential carrier.  This document defines version 1 of the MLP
   core and replaces the earlier monolithic MLP draft.
- **draft-le-comparing-derived-identifiers-04** (new-draft, score 3, authorization) [none]: [Principles for Comparing Independently Derived Identifiers](https://datatracker.ietf.org/doc/draft-le-comparing-derived-identifiers/) — Protocols and applications often compare independently derived
   identifiers, such as key thumbprints or content hashes, to test
   whether separately held inputs represent equivalent sources.  Source
   equivalence is an application property independent of any derivation
   algorithm.  Even with sound cryptographic primitives, divergent
   admission, mapping, framing, or wire-carrier rules can split
   equivalent sources or merge non-equivalent ones, and finite output
   capacity can force false matches.  This Informational document
   defines a format-independent five-element comparison contract,
   clarifies what match, mismatch, and inconclusive outcomes establish
   across single and combined contracts, and provides a reusable
   specification template and review checklist without defining any new
   format, algorithm, authorization policy, or conformance requirement.
- **draft-romanko-promptto-00** (new-draft, score 3, core_identity) [none]: [The promptto URI Scheme](https://datatracker.ietf.org/doc/draft-romanko-promptto/) — This document defines the "promptto" Uniform Resource Identifier
   (URI) scheme for opening an editable prompt in an assistant chosen by
   the user.  The URI carries the complete text so a handler can compose
   the draft offline.  Opening the URI neither submits the prompt nor
   authorizes the assistant to act on it.
- **draft-ruvalcaba-nhe-mesh-01** (new-draft, score 3, core_identity) [none]: [The NHE Mesh Protocol: Entity-to-Entity Messaging and Task Distribution](https://datatracker.ietf.org/doc/draft-ruvalcaba-nhe-mesh/) — The NHE Mesh Protocol lets independently operated Non-Human Entities
   (NHEs) exchange messages and distribute work without a central
   coordinator.  It defines three things: a liveness/presence mechanism,
   an addressed message envelope, and a task lifecycle (create, claim,
   complete) that provides at-most-once assignment of a unit of work
   across mutually distrusting peers.  Peers are named by their NHE
   identity and authenticated through the NHE identity interface; the
   Mesh Protocol carries the envelope and runs over a secure transport.
   This is a skeleton revision: the framing, message set, and state
   machine are specified here, and the concrete on-the-wire encoding is
   deferred to the next revision.
- **draft-ruvalcaba-nhe-posture-00** (new-draft, score 3, adjacent_watchlist) [none]: [NHE Posture: Allowed, Intended and Normal for Every Action of a Non-Human Entity](https://datatracker.ietf.org/doc/draft-ruvalcaba-nhe-posture/) — This document specifies how each action taken by a Non-Human Entity
   (NHE), of any subclass, is assessed.  Every action is asked three
   questions: was it allowed by a declared grant, was it intended by a
   signed record written before the act, and was it normal against the
   entity's contextual baseline.  Each answer is yes, no, not required
   or unknown, and unknown never passes.  The document defines a table
   of observed against approved actions, in which violations are always
   alerts and excess privilege is a measured list expected to shrink; a
   grading table with an explicit precedence; composite baselines in
   which a parent's expected behavior is composed from its children's
   and a container takes its baseline from its image; and the rule that
   writes to the model's own inputs are themselves administrative
   actions that need intent.  It states the limits of the model, a
   minimal data model and a conformance test.  The model integrates
   established controls; nothing in it has yet been implemented or
   measured.
- **draft-wang-idr-on-demand-underlay-orf-00** (new-draft, score 3, core_identity) [none]: [On-Demand Advertisement of Underlay Routes for BGP Services Using Address Prefix ORF](https://datatracker.ietf.org/doc/draft-wang-idr-on-demand-underlay-orf/) — In a Layer 3 VPN using Segment Routing over IPv6 (SRv6), a border
   router may advertise an aggregate covering many locators.  If it
   loses its route to one locator, an ingress router may continue to
   send traffic through that border even though the corresponding
   Service Segment Identifier (SID) is no longer reachable along that
   path.

   This document specifies a mechanism that uses Address Prefix Outbound
   Route Filtering (ORF) to request the advertisement of selected
   component routes covered by an aggregate.  This allows the ingress
   Provider Edge (PE) router to detect changes in the reachability of
   individual SRv6 locators and adjust its forwarding decisions
   accordingly, while retaining the scalability benefits of route
   aggregation.
- **draft-white-parra-encryptplus-01** (new-draft, score 3, core_identity) [none]: [Hardware-Rooted Device Pairing and Unified Physical-Layer-Assisted Cryptographic Transport (STRICT-PHY-AEAD / Mode P)](https://datatracker.ietf.org/doc/draft-white-parra-encryptplus/) — This document specifies a unified physical-layer-assisted device
   pairing and cryptographic transport architecture (STRICT-PHY-AEAD)
   executed across communicating endpoints (Endpoint A and Endpoint B)
   and anchored directly inside dedicated hardware controllers.  It
   combines wireless RF (AIR), external wired (CABLE), and dual-path
   (DUAL) pairing profiles with internal board-level and on-die bus
   protections, rolling time-cached ring buffers, guard-band
   quantization, transcript-bound authentication, key derivation
   function (KDF) ratcheting, and Authenticated Encryption with
   Associated Data (AEAD).

   Two operational profiles are defined: STRICT_NO_ECC (Secure Mode P),
   a zero-fallback, non-downgrade mode that prohibits error-correction
   syndrome exchanges and enforces fail-closed zeroization on mismatch;
   and BASELINE_ECC, a reconciled mode permitting optional syndrome
   reconciliation prior to privacy amplification.  This draft
   consolidates the working record associated with UK IPO Application
   No.  GB2630988.0 [GB2630988.0].
- **draft-xia-ipsecme-eesp-stateless-encryption-04** (new-draft, score 3, adjacent_watchlist) [none]: [Stateless Encryption Profile for Enhanced Encapsulating Security Payload (EESP)](https://datatracker.ietf.org/doc/draft-xia-ipsecme-eesp-stateless-encryption/) — This document specifies a stateless encryption profile for Enhanced
   Encapsulating Security Payload (EESP).  The profile is intended for
   large-scale deployment scenarios in which maintaining per-flow or
   per-session encryption state is operationally expensive or
   infeasible.  Instead of storing a distinct data key for each secure
   flow, endpoints derive per-packet or per-context data keys from a
   smaller set of provisioned root keying material together with packet-
   carried context.

   The document describes the deployment motivation, the stateless
   keying model, the mapping of required fields onto EESP extension
   points, context construction rules, data-key derivation processing,
   IV construction requirements, security considerations, and
   operational considerations.  The intent is to realize stateless
   encryption as an extension profile over EESP, rather than as a
   parallel encapsulation format.
- **draft-zhang-cats-clients-request-packet-02** (new-draft, score 3, core_identity) [none]: [Carriage of CATS Service Identification and Request Constraints](https://datatracker.ietf.org/doc/draft-zhang-cats-clients-request-packet/) — This document defines a common encoding for a CATS Service Identifier
   (CS-ID) and optional client-supplied request constraints, and
   specifies two ways to carry that encoding from a client to an ingress
   CATS-Forwarder.  Mode A carries the encoding in an IPv6 Destination
   Options or Hop-by-Hop Options header.  Mode B carries the same
   encoding in an application-layer envelope whose position is
   explicitly identified by an application, API, or transport mapping,
   and which can operate over IPv4 or IPv6.

   The document specifies how a service request is identified, either by
   the destination address (e.g., a Virtual Placeholder Address (VPA),
   an anycast address, or a dedicated service address), by an explicit
   CS-ID, or by both together.  It defines the CS-ID, Network
   Constraints, and Computing Constraints TLVs and their processing at
   an ingress CATS-Forwarder, and describes how the extracted
   information is provided to the CATS Path Selector (C-PS) for service
   selection.  The mechanisms are intended for limited domains in which
   clients and CATS nodes are provisioned to use the selected mode.
- **draft-zhangb-cats-cmas-07** (new-draft, score 3, core_identity) [none]: [Public Service Platform for Computing-Aware Traffic Steering (CATS)](https://datatracker.ietf.org/doc/draft-zhangb-cats-cmas/) — A Computing-Aware Traffic Steering (CATS) service identifier does not
   by itself describe a service's function, input requirements, or
   deployment context.  This document describes a public service
   platform that supplies this information through a service catalogue.
   Clients use the platform to resolve service requirements or
   identifiers to service entries.  Service sites use it to obtain
   deployment guidance and reference information for initial service
   sizing.  Publishers create, update, and withdraw service entries.
   This document describes the platform's role in relation to CATS, the
   information in a service entry, and the workflows for each role.
- **draft-zhangb-cats-ingress-cps-messages-00** (new-draft, score 3, adjacent_watchlist) [none]: [CATS Ingress Forwarder-to-C-PS Message Specification](https://datatracker.ietf.org/doc/draft-zhangb-cats-ingress-cps-messages/) — This document defines the message structure and interaction semantics
   between an Ingress CATS-Forwarder and the CATS Path Selector (C-PS)
   in a centralized CATS control plane as described in
   [I-D.zhangb-cats-centralized-control-plane].  It specifies eight
   message types covering the full flow lifecycle — Service Request,
   Request Acknowledgment, Steering Binding, Binding Status, and Binding
   Management messages (Keepalive, Revoke, Refresh) — together with a
   common message header, TLV-based field encoding, and per-message
   state machine semantics.

   The choice of transport protocol, serialization format, and data-
   model representation is deployment-specific and outside the scope of
   this document.
- **draft-zotrus-acme-email-extensions-00** (new-draft, score 3, core_identity) [none]: [ACME Email Challenge Extensions: email-http-00 and email-dns-01](https://datatracker.ietf.org/doc/draft-zotrus-acme-email-extensions/) — RFC 8823 defines the "email-reply-00" challenge type for Automatic
   Certificate Management Environment (ACME) email identifier
   validation.  In operational deployments, requiring Certificate
   Authorities (CAs) to operate inbound email ingestion, parsing, and
   reply-verification pipelines creates significant deployment friction,
   while outbound validation emails may also be blocked or quarantined
   by enterprise mail gateways.

   This document specifies two Experimental ACME challenge extensions
   building on RFC 8823:

   *  "email-http-00": enables clients to submit the email verification
      code over the ACME HTTPS channel by joining two token parts with a
      literal dot ("."), minimizing CA-side modifications to existing
      verification systems.

   *  "email-dns-01": provides a DNS TXT fallback based on a SHA-256
      digest of the submitted CSR, scoped to the current order, to
      reduce round trips when challenge emails cannot be delivered.
- **draft-he-agentproto-verifier-evidence-04** (new-draft, score 2, ignored_after_review) [none]: [Exercise and Completeness Evidence for Agent Protocol Verifier Results](https://datatracker.ietf.org/doc/draft-he-agentproto-verifier-evidence/) — A verifier result reports what a check returned.  It does not report
   whether the check could have returned anything else.  A check that
   inspects too narrow a set of fields, and a check whose rejecting or
   indeterminate input has never occurred, both report the same
   accepting value as a check that distinguishes, and a conformance
   matrix does not tell them apart.

   This document defines requirements for reporting whether a check has
   been exercised into its declared rejecting and indeterminate
   outcomes, and requirements for results that claim completeness: that
   the records relied on were the whole of some stated set.  Those are
   two separate obligations.  A result must name the set it claims to
   have seen, and must not treat a party with an interest in the answer
   as the only thing looking.

   This document defines no wire format, encoding, token, claim
   vocabulary, test harness, or registry.  It does require a record to
   identify certain facts.  That constrains what a record must be able
   to express and leaves its encoding open.  A profile satisfying these
   requirements will need a place to put those facts.
- **draft-huang-dawn-dns-discovery-workflows-00** (new-draft, score 2, ignored_after_review) [none]: [DNS Discovery and A2A in Multi-Agent Workflows](https://datatracker.ietf.org/doc/draft-huang-dawn-dns-discovery-workflows/) — This document describes how an Agent2Agent (A2A) client discovers an
   agent when the agent's DNS name is already known.  The client uses
   DNS to locate the service, retrieves its Agent Card over HTTPS, and
   verifies the selected skill interface before delegating a task.  It
   reports implementation experience with rechecking discovery after
   human approval, including when a DNS alias changes without changing
   the HTTPS origin.  A network-maintenance workflow illustrates the
   approach, which does not require a separate registration service.
- **draft-martinez-oauth-post-quantum-jwks-00** (new-draft, score 2, ignored_after_review) [none]: [Post-Quantum Migration of JSON Web Key Sets with Nested Keys](https://datatracker.ietf.org/doc/draft-martinez-oauth-post-quantum-jwks/) — This document describes a way to add post-quantum signature keys to
   an existing JSON Web Key (JWK) Set so that existing readers can keep
   working.  Each new key, such as an ML-DSA key, travels inside an
   entry that has the form of a classical key.  Existing readers use the
   outer key, as they do today.  Updated readers open the entry and use
   the key inside.  The set stays at the same address, and each client
   decides when to move to the post-quantum algorithm.  The security
   gain comes when a client stops accepting the old algorithm.  The
   scope of this experimental document is OpenID Connect ID Tokens.
- **draft-mcw-opsawg-icon-requirements-05** (new-draft, score 2, ignored_after_review) [none]: [Architecture and Requirements for Autonomous Agent Observability, Control and Intervention](https://datatracker.ietf.org/doc/draft-mcw-opsawg-icon-requirements/) — This document defines architecture and a set of requirements for
   Observability, Control, and Intervention for Autonomous Agents.  The
   Autonomous Agents can be any Agents such as Network management Agents
   or Security Agents.

   It identifies gaps in existing mechanisms and specifies required
   interaction capabilities between Agent Supervisory Systems and
   Autonomous Agents across multi-vendor environments, covering
   observability, control, and runtime intervention.  While network and
   security operations serve as primary motivating use cases and
   illustrative deployment targets, the resulting architecture and
   requirements are designed to be domain-agnostic so operators can
   maintain lifecycle oversight and operational resilience across
   diverse infrastructure environments.
- **draft-wang-tsto-target-state-transition-object-00** (new-draft, score 2, ignored_after_review) [none]: [TSTO: A Target State Transition Object for Verifiable Task Completion](https://datatracker.ietf.org/doc/draft-wang-tsto-target-state-transition-object/) — A service operator and a customer may agree on a repair deadline yet
   disagree on whether a brief recovery followed by another outage met
   it.  This document specifies a Target State Transition Object (TSTO),
   an immutable JSON description of an evidenced initial state, a
   desired state, constraints, and a verification policy.  It defines
   how to bind a task to that description and how to evaluate a finite
   set of observations when samples are missing, late, or contradictory.
   An experimental HTTP service recovery profile and reproducible
   examples illustrate the decision procedure.  The experiment asks
   whether different systems can reach the same decision without sharing
   an execution log.
- **draft-wnd-opsawg-icon-ps-03** (new-draft, score 2, ignored_after_review) [none]: [Problem Statement for Networked Autonomous Agent Intervention, Control and Observability in Multi-Agent Operational Environments](https://datatracker.ietf.org/doc/draft-wnd-opsawg-icon-ps/) — This document provides an overview of the operational and
   architectural challenges associated with the observability,
   intervention, and control of autonomous agent pipelines in managed
   operational and infrastructure environments.  In this document,
   "Observability, Intervention, and Control" refers to a set of
   automated and human-initiated mechanisms that ensure the capability
   to observe, evaluate, constrain, correct, and terminate autonomous
   agents at any point and for any reason, irrespective of the level of
   autonomy under which an agent operates, in order to maintain
   resilience, recovery, and operational continuity.

   The enabled observability, intervention, and control capabilities
   reflect operator service requirements to ensure that autonomous
   operations can be halted or safely redirected when needed.  These
   mechanisms are designed to operate alongside agent-to-agent, agent-
   to-tool, and agent-to-human interactions, as well as service and
   network policies.

   Finally, this document identifies key problem areas for investigation
   by the Agent Observability, Intervention, and Control (ICON) working
   group to guide its architectural, protocol, and related
   standardization efforts.
- **draft-zhao-agent-evidence-profile-06** (new-draft, score 2, ignored_after_review) [none]: [An Evidence Profile for Agent Verification Packages](https://datatracker.ietf.org/doc/draft-zhao-agent-evidence-profile/) — Evidence about agent behaviour arrives as a directory of files and a
   sentence that says the checks passed.  The sentence does not say who
   ran the checks, against which bytes, or under what independence, and
   it is routinely read as stronger than it is.  Two failures follow: a
   self-run result is cited as third-party verification, and a file that
   nobody listed is assumed to have been examined.

   This document defines a package layout that carries the missing facts
   as data: a sealed manifest that enumerates every artefact, a per-
   entry level label, a declared examiner relation, the command and
   input digests needed to reproduce each entry, a negative control for
   any claim that a gate passes, and a machine-readable non-claims
   block.  Four rules forbid level inflation, including the case where
   prose, a repository name, or a badge is used to raise a level.
- **draft-borror-nntp3-federation-07** (new-draft, score 1, core_identity) [none]: [NNTP 3.0 Public Federation](https://datatracker.ietf.org/doc/draft-borror-nntp3-federation/) — This document specifies an optional protocol for independent news
   servers to serve the same threaded discussion.  Each operator
   controls local accounts, moderation, and storage.  Only public
   servers can participate.  They exchange signed articles and files
   over mutually authenticated TLS.  The experiment tests recovery after
   a partition, relay through different paths and independent moderation
   without sharing credentials or personal reading history.
- **draft-velmar-erpx-00** (new-draft, score 1, core_identity) [none]: [ERPX: Federated B2B ERP Inventory Exchange and Clearing Protocol](https://datatracker.ietf.org/doc/draft-velmar-erpx/) — This document specifies ERPX (ERP Exchange Protocol), an HTTP-based
   federation, inventory reservation, verified fulfillment, and periodic
   net-clearing protocol for heterogeneous Enterprise Resource Planning
   (ERP) systems.  Modeled after interbank shared-liquidity clearing
   networks, ERPX enables an Issuer ERP to query capped partner stock,
   place atomic short-lived holds, commit fulfillment orders, verify
   physical handover, isolate disputes, and reconcile periodic net
   settlement batches through a central Clearing Switch using asymmetric
   Ed25519 HTTP Message Signatures (RFC 9421), Content-Digest (RFC
   9530), Idempotency-Key semantics, and Problem Details (RFC 9457).

## Ignored after review

- **draft-alex09x-terminal-remote-protocol-00** (new-draft, score 0, ignored_after_review) [none]: [Terminal Remote Protocol](https://datatracker.ietf.org/doc/draft-alex09x-terminal-remote-protocol/) — This document describes the Terminal Remote Protocol, which connects
   a terminal emulator to programs running on terminals of another
   computer.  Their output reaches the emulator as they print it, and
   every session can be a window or a tab of its own.  Sessions outlive
   the connection.  A client can return to one on a new connection and
   continue the output at the exact byte where it stopped, or get the
   whole screen again if that is not possible.  Several clients can
   watch a session while one writes to it.  Clients can keep small
   shared values with a session, and the arrangement of the sessions in
   windows, tabs and splits with the server.  Most of this is optional
   and negotiated.  The protocol runs over any reliable ordered byte
   stream that authenticates both ends and protects the data on a
   network, such as an SSH channel.
- **draft-alli-cbom-pqc-custody-continuity-00** (new-draft, score 0, ignored_after_review) [none]: [Cryptographic Bill of Materials (CBOM), T+1 Sub-Ledger Parity, and 72-Hour Offline Custody Continuity for Regulated Systems](https://datatracker.ietf.org/doc/draft-alli-cbom-pqc-custody-continuity/) — This document specifies a vendor-neutral operational profile for
   maintaining a machine-readable Cryptographic Bill of Materials
   (CBOM) aligned with NIST IR 8547, deterministic T+1 cryptographic
   sub-ledger reconciliation, Zero-Data-Retention (ZDR) fourth-party
   API boundaries, and a 72-hour offline key-recovery continuity
   protocol for supervised financial, digital-asset, and critical
   infrastructure systems.
- **draft-binhnguyen-native-ipv4-ipv6only-routing-01** (new-draft, score 0, ignored_after_review) [none]: [Native IPv4 over IPv6-Only Addressed Infrastructure: Architectural and Applicability Views](https://datatracker.ietf.org/doc/draft-binhnguyen-native-ipv4-ipv6only-routing/) — IPv4 connectivity remains necessary in many networks, but this does
   not by itself require IPv4 addressing throughout the routing
   infrastructure.  Existing mechanisms allow IPv4 packets to be
   forwarded natively using IPv6 next hops.

   Building on existing IETF routing and forwarding specifications, this
   document presents a common architectural view of IPv6-only addressed
   infrastructure, in which the relevant infrastructure links have no
   configured IPv4 addresses while native IPv4 connectivity is retained.
   It distinguishes the address-family roles involved in routing and
   forwarding and examines their application to provider-edge/customer-
   edge interconnections, Internet Exchange Points, and data-center
   fabrics.  It provides an applicability assessment to help determine
   whether IPv4 addressing can be removed from a given link or network
   segment, and if not, why.

   This document does not define a new routing protocol, forwarding
   mechanism, BGP extension, or migration procedure.
- **draft-borror-nntp3-https-06** (new-draft, score 0, ignored_after_review) [none]: [NNTP 3.0 over HTTPS](https://datatracker.ietf.org/doc/draft-borror-nntp3-https/) — This document defines an optional HTTPS interface for discussion
   servers using NNTP 3.0.  It maps each reader operation to an HTTP
   request and describes how a gateway can serve web clients using a
   native upstream connection.  Clients can change interfaces while
   preserving access checks, private read state, and publication retry
   semantics.
- **draft-briand-pqc-neural-00** (new-draft, score 0, ignored_after_review) [none]: [The F_251 Dense Cubic Neural Sponge and Post-Quantum Cryptographic Suite (pqc_neural)](https://datatracker.ietf.org/doc/draft-briand-pqc-neural/) — This document specifies pqc_neural-v1, an experimental Post-Quantum
   Cryptographic (PQC) protocol suite targeting 128-bit post-quantum
   security.  The core primitive is a 48-neuron Dense Cubic Spiking
   Sponge operating over the prime field F_251, combining round-rotated
   dense circulant mixing with bijective cubic activations and
   persistent initial-state subtraction feedback.  This sponge provides
   domain-separated hashing, extendable-output key derivation (XOF), and
   Authenticated Encryption with Associated Data (AEAD), and is
   integrated with a CCA2-secure Ring-Module-LWE Key Encapsulation
   Mechanism (FO-KEM) over Z_3329[X]/(X^256 + 1) and an Unbalanced Oil-
   and-Vinegar (UOV) multivariate quadratic digital signature scheme
   over F_251.
- **draft-chen-ati-adaptive-ipv4-address-space-21** (new-draft, score 0, ignored_after_review) [none]: [Adaptive IPv4 Address Space](https://datatracker.ietf.org/doc/draft-chen-ati-adaptive-ipv4-address-space/) — This document describes a solution to the Internet address depletion
   issue through the use of an existing Option mechanism that is part
   of the original IPv4 protocol. This proposal, named EzIP (phonetic
   for Easy IPv4), outlines the IPv4 public address pool expansion and
   the Internet system architecture enhancement considerations. EzIP
   may expand an IPv4 address by a factor of 256M without affecting the
   existing IPv4 based Internet, or the current private networks. It is
   in full conformance with the IPv4 protocol, and supports not only
   both direct and private network connectivity, but also their
   interoperability. EzIP deployments may coexist with existing
   Internet traffic and IoTs (Internet of Things) operations without
   perturbing their setups, while offering end-users the freedom to
   independently choose which service. EzIP may be implemented as a
   software or firmware enhancement to Internet edge routers or private
   network routing gateways, wherever needed, or simply installed as an
   inline adjunct hardware module between the two, enabling a seamless
   introduction. The 256M case detailed here establishes a complete
   spherical layer of an overlay of routers for interfacing between the
   Internet fabric (core plus edge routers) and the end user premises
   or IoTs. Incorporating caching proxy technology in the gateway, a
   fairly large geographical region may enjoy address expansion based
   on as few as one ordinary IPv4 public address utilizing IP packets
   with degenerated EzIP header. If IPv4 public pool allocations were
   reorganized, the assignable pool could be multiplied 512M fold or
   even more. Enabling hierarchical address architecture which
   facilitates both hierarchical and mesh routing, EzIP can provide
   nearly the same order of magnitude of address pool resources as IPv6
   while streamlining the administrative aspects of it. The basic EzIP
   will immediately resolve the local IPv4 address shortage, while
   being transparent to the rest of the Internet as a new parallel
   facility. Under the Dual-Stack environment, these proposed interim
   facilities will relieve the IPv4 address shortage issue, while
   affording IPv6 more time to reach maturity for providing the
   availability levels required for delivering a long-term general
   service. The basic EzIP may be deployed in two distinctive phases.
   First, the CG-NAT operation may be enhanced by enabling the use of
   240/4 netblock in addition to the current 100.64/10 netblock of
   RFC6598. This makes end-to-end connectivity feasible within the
   service area of each 240/4 netblock. Second, this capability may
   extend to global coverage with the use of the Option Word mechanism
   in the IP header.
- **draft-chen-rtgwg-framework-srv6-trusted-relay-qkd-01** (new-draft, score 0, ignored_after_review) [none]: [A Framework for SRv6-Based Trusted Key Relay in Quantum Key Distribution Networks](https://datatracker.ietf.org/doc/draft-chen-rtgwg-framework-srv6-trusted-relay-qkd/) — Quantum Key Distribution (QKD) links generate symmetric key material
   between directly connected QKD nodes.  Trusted relay is commonly used
   to extend key delivery beyond the reach of a single QKD link.  A
   complete trusted-relay service requires the network to collect QKD
   link and node quantum capability information, compute a relay path
   according to service requirements, translate the result into a
   network forwarding path, and carry the relayed key information in an
   IPv6/UDP packet steered by that path.

   This document describes an architectural framework for such a
   service.  Each QKD link provides its link quantum capability such as
   available quantum key rate capacity, and each relay node provides its
   node quantum capability . A controller uses these inputs together
   with application requirements to calculate a relay path.  The path-
   computation algorithm is not standardized and may be selected or
   defined by the user, operator, or implementation.  The calculated
   relay sequence is represented as an SRv6 path, and UDP packets
   following that path carry the key-relay information.

   This document identifies the protocol extension points needed to
   support the framework.  The detailed encodings, message formats,
   TLVs, and signaling procedures are left for future work and are
   marked as TBD.
- **draft-contreras-tvr-interco-scheduling-01** (new-draft, score 0, ignored_after_review) [none]: [Time-Variant Routing Scheduling for Interconnection Scenarios](https://datatracker.ietf.org/doc/draft-contreras-tvr-interco-scheduling/) — This document specifies the applicability of Time-Variant Routing
   (TVR) information in interconnection scenarios.  In particular, it
   discusses how scheduled changes affecting BGP sessions, routing
   policies, and effective interconnection capacity between
   administrative domains can be applied.
- **draft-dejong-remotestorage-28** (new-draft, score 0, ignored_after_review) [none]: [remoteStorage 1.0](https://datatracker.ietf.org/doc/draft-dejong-remotestorage/) — This draft describes a protocol by which client-side applications,
   running inside a web browser, can communicate with a data storage
   server that is hosted on a different domain name.  This way, the
   provider of a web application need not also play the role of data
   storage provider.  The protocol supports storing, retrieving, and
   removing individual documents, as well as listing the contents of an
   individual folder, and access control is based on bearer tokens.
- **draft-devault-bare-16** (new-draft, score 0, ignored_after_review) [none]: [Binary Application Record Encoding (BARE)](https://datatracker.ietf.org/doc/draft-devault-bare/) — The Binary Application Record Encoding (BARE) is a data format used
   to represent application records for storage or transmission between
   programs.  BARE messages are concise and have a well-defined schema,
   and implementations may be simple and broadly compatible.  A schema
   language is also provided to express message schemas out-of-band.

Comments

   Comments are solicited and should be addressed to the mailing list at
   ~sircmpwn/public-inbox@lists.sr.ht and/or the author(s).
- **draft-dkg-openpgp-stateless-cli-17** (new-draft, score 0, ignored_after_review) [none]: [Stateless OpenPGP Command Line Interface](https://datatracker.ietf.org/doc/draft-dkg-openpgp-stateless-cli/) — This document defines a generic stateless command-line interface for
   dealing with OpenPGP messages, certificates, and secret key material,
   known as sop.  It aims for a minimal, well-structured API covering
   OpenPGP object security and maintenance of credentials and secrets.
- **draft-dong-pce-cc-nrp-02** (new-draft, score 0, ignored_after_review) [none]: [PCEP Extensions for PCE Central Controller (PCECC) based Network Resource Partition (NRP) Instantiation](https://datatracker.ietf.org/doc/draft-dong-pce-cc-nrp/) — The PCE is a core component of Software-Defined Networking (SDN)
   systems.  A PCE-based Central Controller (PCECC) can simplify the
   processing of a distributed control plane by blending it with
   elements of SDN without necessarily completely replacing it.

   Network Resource Partitions (NRPs) can be used to provide the
   required connectivity and committed resources for network slice
   services.  An NRP is a subset of the buffer/queuing/scheduling
   resources and associated policies on each of a connected set of links
   in the underlay network.

   This document specifies the extensions to Path Computation Element
   Communication Protocol (PCEP) to enable PCECC based Network Resource
   Partition (NRP) Instantiation.
- **draft-frigillana-unsolicited-testing-00** (new-draft, score 0, ignored_after_review) [none]: [unsolicited-testing.txt: A Site Statement on Unsolicited Security Testing, with Declared Decoy Paths](https://datatracker.ietf.org/doc/draft-frigillana-unsolicited-testing/) — This document defines unsolicited-testing.txt, a small text file
   served at /.well-known/unsolicited-testing.txt.  In it, a site states
   whether it welcomes security testing by parties it has not engaged,
   and names decoy paths that no client has any reason to request.  A
   client that reads the file can stay within it.  A site can treat a
   request for a declared decoy path, above all one that follows a read
   of the file, as a signal that the requester does not follow published
   rules.  The file grants no permission.  It complements security.txt
   (RFC 9116), which tells finders how to report a vulnerability, and
   probing.txt (RFC 9511), which lets a prober say who it is.
- **draft-gao-quic-network-awareness-ack-02** (new-draft, score 0, ignored_after_review) [none]: [QUIC bandwidth awareness Acknowledgements](https://datatracker.ietf.org/doc/draft-gao-quic-network-awareness-ack/) — This document defines a quic ACK frame format for notifying path
   available bandwidth.
- **draft-gerke-publication-process-reform-15** (new-draft, score 0, ignored_after_review) [none]: [Publication Process Reform to prevent misuse of AUTH48 or equivalent states](https://datatracker.ietf.org/doc/draft-gerke-publication-process-reform/) — This document updates the AUTH48 or equivalent process by introducing
   deterministic state-integrity constraints within the IETF Datatracker
   architecture.  It establishes automated validation milestones and
   explicit access controls to prevent late technical modifications
   after the Working Group Last Call, thereby safeguarding the Rough
   Consensus.

   The deterministic state-integrity constraints and automated
   milestones defined herein apply programmatically across the core
   processing streams already defined or established in the future.

   This document updates RFC 6359.
- **draft-hardaker-dnsop-nothing-new-01** (new-draft, score 0, ignored_after_review) [none]: [Support for nothing-new notifications in the DNS](https://datatracker.ietf.org/doc/draft-hardaker-dnsop-nothing-new/) — The DNS protocol has increasingly needed to carry larger records than
   it was originally designed to carry.  This has resulted in
   performance impacts due to both the size increases and requiring TCP
   instead of only UDP.  Of particular note is the expected large
   increase in records relating to post-quantum signing algorithms.  To
   help mitigate, but not entirely prevent, these impacts, this document
   proposes a new "nothing new" (NN) flag that augments the existing
   Truncation (TC) flag that provides better guidance on when a complete
   data refresh is required.  The net effect of this technique will be
   reduced bandwidth and latency for both today's and future DNSSEC
   deployments.
- **draft-huque-dnsop-composite-mldsa-00** (new-draft, score 0, ignored_after_review) [none]: [Concatenated ML-DSA Composite Signature Algorithms for DNSSEC](https://datatracker.ietf.org/doc/draft-huque-dnsop-composite-mldsa/) — This document defines two composite signature algorithms for DNSSEC.
   Each one combines ML-DSA-44 with a classical signature algorithm:
   ECDSA P-384 with SHA-384, or Ed448.  A composite signature is the
   concatenation of two component signatures over the same data, and it
   is valid only if both components are valid.  A zone signed with a
   composite algorithm therefore remains secure as long as either
   component algorithm remains secure.  Each component uses the key and
   signature encoding that DNSSEC already defines for it, so
   implementations can reuse their existing ML-DSA, ECDSA and EdDSA
   code.
- **draft-ietf-cats-metric-definition-17** (new-draft, score 0, ignored_after_review) [cats]: [CATS Metrics Definition](https://datatracker.ietf.org/doc/draft-ietf-cats-metric-definition/) — Computing-Aware Traffic Steering (CATS) is a traffic engineering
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
- **draft-ietf-dnsop-grease-04** (new-draft, score 0, ignored_after_review) [dnsop]: [Greasing Protocol Extension Points in the DNS](https://datatracker.ietf.org/doc/draft-ietf-dnsop-grease/) — Long term evolvability of the Domain Name System (DNS) protocol
   requires the ability to support change.  Greasing is one technique
   that exercises the regular use of unallocated protocol extension
   points to prevent ossification of their current usage patterns by
   middleboxes or DNS implementations.  This document describes
   considerations and proposals for applying grease to the DNS protocol.

Discussion Venues

   This note is to be removed before publishing as an RFC.

   Source for this draft and an issue tracker can be found at
   https://github.com/ietf-wg-dnsop/draft-ietf-dnsop-grease.
- **draft-ietf-jmap-conditional-04** (new-draft, score 0, ignored_after_review) [jmap]: [JMAP Conditional Set](https://datatracker.ietf.org/doc/draft-ietf-jmap-conditional/) — The JMAP base protocol ([JMAP-CORE]) provides the Foo/set method for
   creating, updating, and destroying objects.  It offers a single
   concurrency control, the "ifInState" argument, which guards an entire
   object type: if any object of that type has changed, the whole method
   is rejected.

   This extension adds a finer, per-object conditional mechanism.  A
   client may require that an individual update or destroy proceed only
   if the target object still matches a set of expected property values,
   expressed using the JMAP PatchObject already defined for updates.
   This provides optimistic concurrency control scoped to a single
   object — the equivalent of an HTTP "If-Match" precondition — for any
   JMAP data type.

   This extension also defines an optional "atomic" argument that
   applies an entire Foo/set or Foo/copy as a single unit: either every
   change it requests takes effect, or none does.  Combined with the
   per-object precondition, this lets a client express a multi-object
   change that is safe only when applied together — such as an atomic
   rename that exchanges two names.
- **draft-ietf-jmap-filenode-23** (new-draft, score 0, ignored_after_review) [jmap]: [JMAP File Storage extension](https://datatracker.ietf.org/doc/draft-ietf-jmap-filenode/) — The JMAP base protocol (RFC 8620) provides the ability to upload and
   download arbitrary binary data.  This binary data is called a "blob",
   and can be used in all other JMAP extensions.

   This extension adds a FileNode data type and methods to expose blobs
   as a filesystem, along with the types of metadata that are provided
   by other remote filesystem protocols.
- **draft-ietf-mboned-multicast-security-03** (new-draft, score 0, ignored_after_review) [mboned]: [Security and Privacy Considerations for Multicast Transports](https://datatracker.ietf.org/doc/draft-ietf-mboned-multicast-security/) — Interdomain multicast has unique potential to solve delivery
   scalability for popular content, but it carries a set of security and
   privacy issues that differ from those in unicast delivery.  This
   document analyzes the security threats unique to multicast-based
   delivery for Internet and Web traffic under the Internet and Web
   threat models.

Discussion Venues

   This note is to be removed before publishing as an RFC.

   Source for this draft and an issue tracker can be found at
   https://github.com/squarooticus/draft-krose-multicast-security.
- **draft-ietf-nmop-yang-message-broker-message-key-03** (new-draft, score 0, ignored_after_review) [nmop]: [YANG Message Keys for Message Broker Integration](https://datatracker.ietf.org/doc/draft-ietf-nmop-yang-message-broker-message-key/) — This document defines a deterministic message key and topic naming
   convention for integrating YANG-modeled data with message brokers.
   While YANG-Push [RFC8639] [RFC8641] serves as the primary
   subscription mechanism and is used in the examples throughout this
   document, the message key and topic derivation rules are transport-
   agnostic.  They apply equally to any YANG data collection mechanism
   (such as NETCONF or RESTCONF) that publishes YANG datastore instances
   to a message broker.
- **draft-ietf-ocm-mls-federated-groups-02** (new-draft, score 0, ignored_after_review) [ocm]: [Federated Groups in Open Cloud Mesh using Messaging Layer Security](https://datatracker.ietf.org/doc/draft-ietf-ocm-mls-federated-groups/) — This document defines an extension to the Open Cloud Mesh (OCM)
   protocol to support federated groups as Receiving Parties of shares.
   This is achieved using the Messaging Layer Security (MLS) protocol
   (RFC 9420) as a group management layer.  MLS is used for establishing
   and rotating a shared group key across federated group members, as
   well as for maintaining group state.  This gives not only a way of
   federating group membership, but also a standardized way of
   distributing encryption keys in a cryptographically secure way, so
   that files shared with a group can optionally be encrypted and
   decrypted.  MLS usage in OCM acts as a vehicle for group management
   that gives users optional encryption capabilities for resources
   shared with federated groups.
- **draft-ietf-opsawg-ipfix-gpon-gem-08** (new-draft, score 0, ignored_after_review) [opsawg]: [Export of Gigabit Passive Optical Network Encapsulation Method in IP Flow Information Export (IPFIX)](https://datatracker.ietf.org/doc/draft-ietf-opsawg-ipfix-gpon-gem/) — This document introduces new IP Flow Information Export (IPFIX)
   Information Elements to identify G-PON Encapsulation Method (GEM) and
   10G/Higher-Speed PON Encapsulation Method (XGEM) entities observed on
   Passive Optical Network (PON) interfaces.
- **draft-irtf-t2trg-security-setup-iot-devices-08** (new-draft, score 0, ignored_after_review) [t2trg]: [Terminology and processes for initial security setup of IoT devices](https://datatracker.ietf.org/doc/draft-irtf-t2trg-security-setup-iot-devices/) — This document provides an overview of terms that are commonly used
   when discussing the initial security setup of Internet of Things
   (IoT) devices.  This document also presents a brief but illustrative
   survey of protocols and standards available for initial security
   setup of IoT devices.  For each protocol, we identify the terminology
   used, the entities involved, the initial assumptions, the processes
   necessary for completion, and the knowledge imparted to the IoT
   devices after the setup is complete.
- **draft-jabley-dnsop-local-signing-algorithm-policy-02** (new-draft, score 0, ignored_after_review) [none]: [Supporting Post-Quantum Algorithms in DNSSEC with Local Resolver Policy](https://datatracker.ietf.org/doc/draft-jabley-dnsop-local-signing-algorithm-policy/) — Security-aware resolvers validate signatures, where available, in
   order to protect their clients from inauthentic data.  DNSSEC treats
   all algorithms as equal when it comes to validation, such that a
   single valid signature is considered sufficient proof of
   authenticity, and data are only to be judged to be inauthentic if all
   available signatures are found to be invalid.

   However, a resolver might have a different local policy, e.g. in its
   handling of post-quantum signatures.  This document discusses such
   local policy and defines an Extended DNS Error that a resolver can
   use to indicate to a client that a response failed validation because
   of it.
- **draft-jabley-dnsop-pq-dnssec-transition-01** (new-draft, score 0, ignored_after_review) [none]: [A Transition Plan for Post-Quantum DNSSEC](https://datatracker.ietf.org/doc/draft-jabley-dnsop-pq-dnssec-transition/) — The cryptographic algorithms in common use with DNSSEC are expected
   to be vulnerable to a cryptographically relevant quantum computer.
   Post-quantum signature algorithms have been assigned codepoints for
   use with DNSSEC, but they have much larger keys or signatures, are
   not widely supported by validators, and cannot simply replace the
   algorithms in use today without leaving most validators unable to
   authenticate anything.

   This document describes a pragmatic, incremental plan for moving
   DNSSEC to post-quantum algorithms using mechanisms that exist or are
   being proposed separately: acceptance of new algorithms by
   registries, dual signing with selective inclusion of signatures in
   responses, an opt-in validation policy for resolvers that want post-
   quantum protection, and the eventual retirement of traditional
   algorithms.  The first three are workstreams that can proceed in
   parallel.

   This document is open about what each part does and does not protect
   against.  The plan does not choose a post-quantum algorithm.
- **draft-jabley-dnsop-selective-rrsig-01** (new-draft, score 0, ignored_after_review) [none]: [Selective Inclusion of DNSSEC Signatures in Authoritative Responses](https://datatracker.ietf.org/doc/draft-jabley-dnsop-selective-rrsig/) — Signatures made with post-quantum algorithms are much larger than
   those made with the traditional algorithms in common use with DNSSEC.
   A zone that is signed with both kinds of algorithm during a
   transition produces responses that some resolvers, and some of the
   networks between them and authoritative servers, cannot receive
   reliably over UDP.

   This document allows an authoritative server to omit some of the
   RRSIG records that cover an RRSet in a response sent over UDP,
   provided that at least one signature remains that every conforming
   validator is able to use.  Responses with omitted signatures are
   marked with an Extended DNS Error, and are never sent over stream
   transports, so that a resolver that wants every signature can always
   obtain them.

   Zone signing requirements are unchanged, and validators need no
   change to validate the responses.  This document updates RFC 4035.
- **draft-jabley-regext-allowable-dnssec-parameters-04** (new-draft, score 0, ignored_after_review) [regext]: [Acceptance of DNSSEC Parameters in EPP](https://datatracker.ietf.org/doc/draft-jabley-regext-allowable-dnssec-parameters/) — The Extensible Provisioning Protocol (EPP) is used to submit DNSSEC
   parameters for domain names to domain name registries.  Registries
   and registrars often restrict the values they accept, and those
   restrictions vary from registry to registry.  The resulting
   uncertainty makes it difficult for DNS operators to adopt new
   algorithms.

   This document recommends that registries and registrars base their
   acceptance policies on the IANA registries for DNSSEC algorithms and
   digest types, and distinguishes between values that can be accepted
   without any local implementation, which are to be accepted unless
   denied, and values that require the registry to implement something
   first, which may be rejected until it has done so.  It also describes
   how this policy relates to existing recommendations for CDS and
   CDNSKEY processing.
- **draft-jholland-quic-multicast-10** (new-draft, score 0, ignored_after_review) [none]: [Multicast Extension for QUIC](https://datatracker.ietf.org/doc/draft-jholland-quic-multicast/) — This document defines a multicast extension to QUIC to enable the
   efficient use of multicast-capable networks to send identical data
   streams to many clients at once, coordinated through individual
   unicast QUIC connections.
- **draft-jones-cryptric-03** (new-draft, score 0, ignored_after_review) [none]: [Cryptric: Cryptographic Work Measurement and Handoff Events](https://datatracker.ietf.org/doc/draft-jones-cryptric/) — This individual proposal separates cryptographic work, authenticated
   lifecycle events and elapsed time.  It defines replay and conflict
   handling and reports an author-side artifact exercise with unmeasured
   reference-cycle coefficients.
- **draft-jones-cryptric-ccuv-02** (new-draft, score 0, ignored_after_review) [none]: [Cryptric Compute Unit Velocity and Lifecycle Measurement](https://datatracker.ietf.org/doc/draft-jones-cryptric-ccuv/) — This individual proposal separates cryptographic work, authenticated
   lifecycle events and elapsed time.  It defines replay and conflict
   handling and reports an author-side artifact exercise with unmeasured
   reference-cycle coefficients.
- **draft-kapiyoldas-opsawg-avr-01** (new-draft, score 0, ignored_after_review) [none]: [Coordinated Vulnerability-Triggered Software Activation for Network Devices](https://datatracker.ietf.org/doc/draft-kapiyoldas-opsawg-avr/) — Two redundant routers can independently select an appropriate
   security fix and still interrupt service by activating it at the same
   time.  This document describes how an operator can coordinate
   vulnerability-triggered software changes within one administrative
   domain.  It separates evidence that a device is affected, approval of
   a specific update, and permission to reduce service capacity.  It
   describes direct retrieval, enterprise repositories and disconnected
   operation, followed by coordinated reservations, bounded activation
   grants and independent verification of recovery.  The architecture
   uses existing inventory, update and assurance mechanisms.  It defines
   no wire protocol or update package format.
- **draft-kapiyoldas-prp-07** (new-draft, score 0, ignored_after_review) [none]: [The Peaceful Routing Protocol (PRP)](https://datatracker.ietf.org/doc/draft-kapiyoldas-prp/) — The Peaceful Routing Protocol (PRP) is an experimental routing
   protocol.  Inside a routing domain it floods signed link-state
   advertisements carrying delay, loss, bandwidth, and load, computes a
   shortest-path tree for each of three traffic classes, and precomputes
   loop-free alternates.  Between domains it exchanges prefix routes
   with their domain paths and applies customer, peer, and provider
   policy.  This document specifies the packet formats, procedures,
   metric computation, and security mechanisms of PRP for IPv4: packet
   version 2, and the optional packet version 3, which adds segmentation
   of large messages.
- **draft-kuzyaev-mlp-bindings-00** (new-draft, score 0, ignored_after_review) [none]: [Media Lane Protocol (MLP) Version 1: Carrier Bindings](https://datatracker.ietf.org/doc/draft-kuzyaev-mlp-bindings/) — This document defines the concrete carrier bindings for the Media
   Lane Protocol (MLP) version 1.  It maps WebSocket, QUIC streams, gRPC
   messages, and WebRTC data channels onto the stream and datagram
   carrier classes and message framing defined by the MLP Core Version 1
   specification, and it defines the binding-specific behavior:
   WebSocket subprotocol and close codes, QUIC ALPN and stream
   arbitration, WebRTC data-channel establishment and path selection,
   and the relation of the application-layer pacer to carrier congestion
   control.  It also requests the existing ALPN, WebSocket-subprotocol,
   and QUIC application-error-code registrations.  The fragment grammar,
   payload caps, message caps, and session protocol remain defined by
   the core document.  This document defines version 1 of the MLP
   carrier bindings.
- **draft-kuzyaev-mlp-congestion-00** (new-draft, score 0, ignored_after_review) [none]: [Media Lane Protocol (MLP) Version 1: Pacing, Capacity, and QoS](https://datatracker.ietf.org/doc/draft-kuzyaev-mlp-congestion/) — This document defines the optional capacity-estimation, pacing, and
   quality-of-service capability of the Media Lane Protocol (MLP)
   version 1.  It specifies how a sender measures the capacity of the
   path with bounded probes, turns receiver feedback and hop reports
   into an estimator state, paces media under a token bucket and a
   reserved control share, schedules whole updates, and maps application
   quality tiers onto the core priority levels and per-priority stream
   weights.  The document is an extension to the MLP Core Version 1
   specification; every wire structure it uses is defined there, and the
   capability is negotiated before it is used.  This document defines
   version 1 of the MLP congestion-control and QoS extension.
- **draft-kuzyaev-mlp-fec-00** (new-draft, score 0, ignored_after_review) [none]: [Media Lane Protocol (MLP) Version 1: Forward Error Correction](https://datatracker.ietf.org/doc/draft-kuzyaev-mlp-fec/) — This document defines the optional forward-error-correction
   capability of the Media Lane Protocol (MLP) version 1.  It specifies
   the systematic Cauchy code over GF(256) that protects a multi-part
   media update, the encoding of part blocks and repair rows with a CRC-
   32, the parity policy driven by the receiver's measured loss, and the
   bounded receiver recovery path that reconstructs missing parts and
   feeds them to the core update assembly exactly as wire parts.  The
   parity object wire format and its required metadata are defined by
   the MLP Core Version 1 specification; this companion document defines
   the parity algorithm, policy, and recovery semantics.  This document
   defines version 1 of the MLP forward-error-correction extension.
- **draft-kuzyaev-mlp-input-00** (new-draft, score 0, ignored_after_review) [none]: [Media Lane Protocol (MLP) Version 1: Input Path](https://datatracker.ietf.org/doc/draft-kuzyaev-mlp-input/) — This document defines the optional input-path capability of the Media
   Lane Protocol (MLP) version 1.  It specifies the input object
   envelope carried in CONTROL-class priority-1 fragments, the strict
   dispatch and validation of that envelope, the bounded receiver input
   queue and its drop policy, the deadline and duplicate-suppression
   rules, the hop and sender forwarding rules, and the pressed-set
   synchronization used across parking and resumption.  The MLP Core
   Version 1 specification defines the fragment grammar, the CONTROL
   class, the priority dispatch, and the TLV registry; this companion
   document defines the input envelope and its semantics as a
   capability-gated extension.  This document defines version 1 of the
   MLP input-path extension.
- **draft-liu-6man-icmp-verification-11** (new-draft, score 0, ignored_after_review) [none]: [Extending ICMPv6 for SRv6-related Information Validation](https://datatracker.ietf.org/doc/draft-liu-6man-icmp-verification/) — This document introduces the mechanism to verify the data plane
   against the control plane and detect data plane failures in IPv6/SRv6
   networks by extending ICMPv6 messages.
- **draft-livingood-low-latency-deployment-17** (new-draft, score 0, ignored_after_review) [none]: [ISP Dual Queue Networking Deployment Observations](https://datatracker.ietf.org/doc/draft-livingood-low-latency-deployment/) — The IETF's Transport and Services Working Group (TSVWG) has finalized
   experimental RFCs for Low Latency, Low Loss, Scalable Throughput
   (L4S) and new Non-Queue-Building (NQB) per hop behavior.  These
   documents describe a new architecture and protocol for deploying low
   latency networking.  Since deployment decisions are left to
   implementers, this document explores some of the implications of
   those decisions and makes suggestions that can help drive adoption
   and acceptance of L4S and NQB based on observations from the world's
   first large scale deployment.
- **draft-lmtlssss-glean-08** (new-draft, score 0, ignored_after_review) [none]: [The glean Law Language for Reversible State Computation in softspace](https://datatracker.ietf.org/doc/draft-lmtlssss-glean/) — This document specifies glean, the language of reversible state
   computation in softspace.  The pbit is the host.  It provides
   unlimited retrieval.  The qbit provides unlimited execution traffic.
   Together they give unlimited computation at a fixed cost of 241,696
   bytes.  This is both the minimum and the maximum size of every .glean
   program.  The document gives the unrestricted grammar of glean, the
   rules for deriving the inverse of a law, the conditions for refusing
   a program and the results that a conforming machine reports.
- **draft-ma-dnssd-suffix-subscription-00** (new-draft, score 0, ignored_after_review) [none]: [Suffix-Based Bulk Subscriptions for DNS Push Notifications](https://datatracker.ietf.org/doc/draft-ma-dnssd-suffix-subscription/) — DNS Push Notifications (RFC 8765) allow a client to subscribe to
   resource records at a given name and receive updates when those
   records change.  In DNS-Based Service Discovery (DNS-SD), a single
   PTR subscription can track the set of advertised service instances.
   An instance's SRV or TXT record can change without a corresponding
   change to its PTR record.  Since SUBSCRIBE (RFC 8765) specifies a
   single name and does not support wildcard matching, tracking these
   changes requires separate subscriptions for each instance name.

   This document defines a new DNS Stateful Operations (DSO) Primary TLV
   for Suffix Subscription.  The asterisk in a subscription name such as
   *._demo._tcp.example.com. matches exactly one label.  A single
   subscription can thus cover records of a given type and class at
   multiple names in the same zone.  The server uses PUSH messages to
   send matching records and subsequent changes.  The client need not
   issue a new request when records appear at another matching name.
- **draft-mihhailov-licenses-file-00** (new-draft, score 0, ignored_after_review) [none]: [A File for Listing the Licenses of a Financial Firm](https://datatracker.ietf.org/doc/draft-mihhailov-licenses-file/) — This document describes version 1.0 of a small JSON file in which a
   financial firm lists the licenses and registrations that it holds and
   links each of them to a regulator's public register.  The file has a
   well-known location on the firm's site, so that a bank, a business
   partner, or an automated client knows where to look and what to
   compare.

   The file is a claim by the firm and proves nothing by itself.  The
   document describes how a client checks the claim against the
   register.
- **draft-morrison-assent-02** (new-draft, score 0, ignored_after_review) [none]: [Assent: What a Decision About a Person May Rest On](https://datatracker.ietf.org/doc/draft-morrison-assent/) — This memo specifies what a decision about a person may rest on and
   how anybody can check it.  A decision lists each item it used and
   says beside each one whether the person agreed to its use, a named
   law required it or nobody asked them.  The party that decides signs
   the list with the decision, before anything is done, and gives both
   to the person.

   An act done in a person's name needs that person's signed agreement.
   Whoever asks for an agreement signs what refusing would cost the
   person, and an agreement that does not carry that statement cannot be
   used.  A party may also decide something about a person without
   asking, where it has said publicly beforehand that it does so.  In
   both cases a refusal by the person is final unless a named law
   requires the item.  One exception lets a party act without agreement
   to keep alive somebody who cannot answer and has not refused that
   act, and the record then says that nobody agreed.  A decision that
   cannot show what it rested on counts for nothing with whoever relies
   on it next.

   A companion memo on recourse specifies what the person can do once
   they have seen the list.  An implementation supports both memos or
   neither.
- **draft-morrison-recourse-02** (new-draft, score 0, ignored_after_review) [none]: [Recourse: What a Person Can Do About a Decision Made About Them](https://datatracker.ietf.org/doc/draft-morrison-recourse/) — This memo specifies what a person can do about a decision that was
   made about them.  They can take back an agreement the decision rested
   on, have a wrong item put right at its source or contest the decision
   itself.  A person with no account and no key can contest with a code
   that arrives with the decision.

   The party that decided has to answer a contest within the time it
   stated, and within a month in any case.  That time starts on a date
   that somebody other than the person vouches for, such as the decider
   when it signs that the contest arrived.  When the time passes with no
   answer, the decision counts for nothing until an answer comes.
   Nothing already written is changed, and each of these acts leaves a
   mark on the decision that anybody who relies on it can see.

   A companion memo on assent defines the decision and the list of what
   it rested on.  An implementation supports both memos or neither.
- **draft-nurpmeso-dkim-access-control-diff-changes-14** (new-draft, score 0, ignored_after_review) [dkim]: [DKIM Access Control and Differential Changes: DKIX](https://datatracker.ietf.org/doc/draft-nurpmeso-dkim-access-control-diff-changes/) — This document specifies the DKIM (RFC 6376) iteration ACDC (access
   control and differential changes), or short: DKIX.  Added features
   are the cryptographic protection of SMTP (RFC 5321) envelope data,
   and the verifiability of all DKIX signatures protecting IMF (RFC
   5322) message content along the message path, even across
   modifications.  By imposing strict formal header field instance
   hygiene interpretation ambiguities (signatures notwithstanding) can
   be avoided.  It, at least temporarily, until a legacy flag second
   arrives, also introduces active mitigations to embrace collateral
   damage effects of email solutions of the younger past by a IETF
   standardized solution, reinstantiating core functionality that was
   lost, like for example (handling of) address aliases (by IETF
   standard means).  It updates DKIM in certain aspects that reality has
   proven to be superfluous, incomplete, or obsoleted.
- **draft-piraux-space-constellation-code-03** (new-draft, score 0, ignored_after_review) [none]: [A code to describe satellite constellations](https://datatracker.ietf.org/doc/draft-piraux-space-constellation-code/) — When considering a satellite constellation forming a non-terrestrial
   network, the characteristics of this constellation heavily influence
   the network topology it forms.  To improve the analysis of such non-
   terrestrial networks across various tools developed by the network
   community, this document defines a constellation code to describe
   common orbital shell patterns, and specification formats to describe
   inter-satellite link topologies and ground stations, covering the
   Space and Ground Networks of a constellation.  In addition, this
   document may serve as an introduction to satellite constellations for
   IETF participants.
- **draft-sastry-spacerg-space-research-infra-typology-02** (new-draft, score 0, ignored_after_review) [none]: [A typology of Space Research Infrastructures](https://datatracker.ietf.org/doc/draft-sastry-spacerg-space-research-infra-typology/) — Space networking research increasingly relies on a heterogeneous
   ecosystem of software, datasets, experimental platforms, reference
   implementations, and operational research assets.  These resources
   have historically been developed independently by different research
   groups, agencies, and projects, making discovery, comparison,
   interoperability, and reuse difficult.  Existing registries typically
   catalog tools individually but provide limited guidance on their
   functional role within the research lifecycle.

   This document proposes a typology for research infrastructures
   relevant to the Space Research Group (SPACERG).  The typology groups
   resources by the research function they serve, independently of their
   implementation technology or project origin.  The typology provides a
   common vocabulary for describing software and non-software research
   assets, supports the organization of community registries, and
   facilitates interoperability, reproducibility, and long-term
   maintenance of research infrastructures.  The typology is implemented
   by a machine-readable registry of research resources maintained by
   the research group.  The registry is updated continuously, while the
   typology is meant to remain stable.
- **draft-saum-evpn-lsp-ping-extension-11** (new-draft, score 0, ignored_after_review) [none]: [EVPN Mpls Ping Extension](https://datatracker.ietf.org/doc/draft-saum-evpn-lsp-ping-extension/) — In an EVPN or any other VPN deployment, there is an urgent need to
   tailor the reachability checks of the client nodes via off-box tools
   which can be triggered from a remote Overlay end-point or a
   centralized controller.  There is also a ease of operability needed
   when the knowledge known is partial or incomplete.  This document
   aims to address the limitation in current standards for doing so and
   provides solution which can be made standards in future.  As an
   additional requirement, in network border routers, there are liaison/
   dummy VRFs created to leak routes from one network/fabric to another.
   There are scenarios wherein an explicit reachability check for these
   type of VRFs is not possible with existing mpls-ping mechanisms.
   This draft intends to address this as well.  Few of missing pieces
   are equally applicable to the native lsp ping as well.
- **draft-saywhere-geocoding-02** (new-draft, score 0, ignored_after_review) [none]: [SayWhere Geocoding System: Human-Memorable Geographic Coordinates](https://datatracker.ietf.org/doc/draft-saywhere-geocoding/) — This document specifies SayWhere, a system for sharing a location as
   a short, memorable phrase.  For example, a hiker can read the phrase
   over the radio to tell a rescue team where to search.  Neither the
   hiker nor the team needs a street address or an Internet connection.

   SayWhere encodes latitude and longitude as one to six English
   location words.  Each additional location word narrows the area.  The
   decoder returns the center and bounds of that area.  A parity bit in
   each word and an optional checksum word help detect transcription
   errors.

   A SayWhere Uniform Resource Name (URN) can carry the phrase and an
   optional altitude in meters above the WGS-84 ellipsoid.
- **draft-shebetov-beforeword-protocol-00** (new-draft, score 0, ignored_after_review) [none]: [The beforeword/1.0 JSON Format for UTF-8 Record Maps](https://datatracker.ietf.org/doc/draft-shebetov-beforeword-protocol/) — This document describes three JSON representations of a strict UTF-8
   input.  A record map preserves every Unicode scalar value.  Two
   structural maps retain the widths needed to translate ranges among
   scalar, UTF-8 byte and UTF-16 code unit boundaries.  Worked examples
   include invalid inputs and an offset within a surrogate pair.
- **draft-shkittin-ipvx-architecture-04** (new-draft, score 0, ignored_after_review) [none]: [IPvX Network Architecture](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-architecture/) — IPvX is an experimental architecture for communication across
   independently operated links.  Endpoints select advertised paths and
   routers verify the permissions for each hop.  This document
   distinguishes a first neighbor exchange on Ethernet without IPv4 or
   IPv6 from a full native network.  It identifies the additional
   evidence needed for a first packet and its receipt and proposes tests
   for failover, withdrawal and loss of state.
- **draft-shkittin-ipvx-interoperability-02** (new-draft, score 0, ignored_after_review) [none]: [IPvX Interoperability and Conformance](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-interoperability/) — This document proposes a reproducible way to compare IPvX
   implementations.  It distinguishes agreement on bytes and decisions
   from delivery across independent sites.  The procedure records
   failure, success and inconclusive results separately, including the
   effect of clock uncertainty.
- **draft-shkittin-ipvx-routing-02** (new-draft, score 0, ignored_after_review) [none]: [IPvX Routing Protocol](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-routing/) — IPvX endpoints choose among signed path advertisements.  Each router
   signs the part of the path it offers.  This experiment specifies
   which candidates can be ranked, how to resolve equal costs and when
   to stop using a learned path.
- **draft-shkittin-ipvx-transport-02** (new-draft, score 0, ignored_after_review) [none]: [IPvX Transport Protocol](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-transport/) — This document proposes two bounded application services over
   authenticated IPvX DATA.  A datagram fits one packet.  A finite
   stream reconstructs a known object from individually acknowledged
   chunks.  The receiver releases the object only after checking its
   full digest.
- **draft-singla-httpapi-explanation-00** (new-draft, score 0, ignored_after_review) [none]: [An Explanation Format for HTTP Resources](https://datatracker.ietf.org/doc/draft-singla-httpapi-explanation/) — This document defines a small JSON format that says what the methods
   of an HTTP resource do, what they could harm, and whether that can be
   undone.

   It is a warning label, not a manual.  It works alongside full API
   descriptions such as OpenAPI, and is found with an ordinary link.

Discussion Venues

   This note is to be removed before publishing as an RFC.

   This is an individual submission.  It has not been adopted by any
   working group.  Discussion is invited on the HTTPAPI Working Group
   mailing list (httpapi@ietf.org).
- **draft-singla-httpbis-explain-00** (new-draft, score 0, ignored_after_review) [none]: [The HTTP EXPLAIN Method](https://datatracker.ietf.org/doc/draft-singla-httpbis-explain/) — This document defines EXPLAIN, an HTTP method that asks a URL what it
   does without doing it.  It is meant for clients that have only a URL
   and no link to its documentation.

   EXPLAIN is proposed as an experiment.  This document says how to test
   it against OPTIONS and ordinary links, and when to drop it.

Discussion Venues

   This note is to be removed before publishing as an RFC.

   This is an individual submission.  It has not been adopted by any
   working group.  Discussion is invited on the HTTP Working Group
   mailing list (ietf-http-wg@w3.org).
- **draft-spaghetti-sidrops-rrdp-host-name-restriction-00** (new-draft, score 0, ignored_after_review) [none]: [Restrictions on Resource Public Key Infrastructure (RPKI) Repository Delta Protocol (RRDP) Server Host Names](https://datatracker.ietf.org/doc/draft-spaghetti-sidrops-rrdp-host-name-restriction/) — The Resource Public Key Infrastructure (RPKI) Repository Delta
   Protocol (RRDP) is an optional mechanism that publishers can use to
   distribute signed RPKI data to relying parties.  RRDP is intended to
   run alongside the mandatory-to-implement rsync repository
   distribution mechanism.  Compared to rsync, RRDP provides improved
   scalability and channel security.  However, the same protocol
   features that allow for transition also create a possible attack
   vector.  The lack of binding between the two parallel transport
   protocol stacks permits the construction of exploitable divergences
   and URI collisions in the context of signed object validation which
   make interference between unrelated repositories possible.  To
   mitigate the aforementioned risk, this document updates RFC8182 by
   specifying simple restrictions on RRDP server host names in order to
   formally bind the two transport planes.
- **draft-templin-6man-aero-omni-amen-27** (new-draft, score 0, ignored_after_review) [none]: [AERO/OMNI Base Specification Amendments (Volume 1)](https://datatracker.ietf.org/doc/draft-templin-6man-aero-omni-amen/) — The Automatic Extended Route Optimization (AERO) and Overlay
   Multilink Network (OMNI) Interface functional specifications have
   reached a level of maturity ready for advancement in the RFC
   publication process.  Updates to the base specifications are
   documented in this first amendment and any additional future
   amendments as necessary.
- **draft-tokita-ntp-era-handling-02** (new-draft, score 0, ignored_after_review) [none]: [NTP Era Estimation and the 2036 Rollover: Guidance for Implementers and Operators](https://datatracker.ietf.org/doc/draft-tokita-ntp-era-handling/) — The Network Time Protocol (NTP) timestamp format carries a 32-bit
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
   boundary timestamps from a configurable virtual-clock NTP server,
   operational guidance for inventories and monitoring, and guidance on
   signed storage and arithmetic at the receiving side, which can defeat
   an otherwise correct era estimation.  The guidance is addressed to
   the installed base of NTPv4 and SNTP implementations, which will
   remain in service across the 2036 rollover regardless of the progress
   of any successor protocol version.
- **draft-xu-idr-fare-in-san-00** (new-draft, score 0, ignored_after_review) [none]: [Extending FARE-BGP to Scale-Across Networks](https://datatracker.ietf.org/doc/draft-xu-idr-fare-in-san/) — As AI clusters grow beyond the power and/or space constraints of a
   single data center, multiple data centers, each containing tens or
   even hundreds of thousands of GPUs, are interconnected through AI
   Data Center Interconnect (DCI) networks, also called Scale-Across
   networks.  AI training and inference workloads are bandwidth-
   intensive and highly sensitive to load imbalance across parallel DCI
   planes.  Path-bandwidth-aware weighted ECMP across the Scale-Across
   networks is therefore desirable.  This document describes how to
   extend Fully Adaptive Routing Ethernet using BGP (FARE-BGP) to Scale-
   Across networks.  In the Scale-Across topology, a Core router acts as
   the upper-stage Spine of the local five-stage CLOS fabric and
   advertises routes to local SuperSpine nodes with a transitive Path
   Bandwidth set to the normalized DCI-plane bandwidth.  SuperSpine,
   Spine, and Leaf nodes then apply the standard FARE-BGP path-bandwidth
   propagation and weighted ECMP procedures.
- **draft-xu-tsvwg-adaptive-queue-mgmt-01** (new-draft, score 0, ignored_after_review) [none]: [Adaptive Queue Management Under Congestion](https://datatracker.ietf.org/doc/draft-xu-tsvwg-adaptive-queue-mgmt/) — Active Queue Management (AQM) manages queue depth by controlling
   packet admission at the point of enqueue.  This document specifies a
   complementary queue management behavior that operates on packets
   already admitted to a queue: when the queue depth exceeds a
   configurable threshold, the maximum time a packet may remain queued
   before being dropped is reduced.  When congestion subsides, the
   duration reverts to its base value.  This per-queue dropping behavior
   helps manage queue depth during congestion by releasing resources
   from queues where packets have been waiting longest, complementing
   AQM without modifying its signaling semantics.
- **draft-zhangb-cats-centralized-control-plane-03** (new-draft, score 0, ignored_after_review) [none]: [A Centralized Control Plane for Computing-Aware Traffic Steering](https://datatracker.ietf.org/doc/draft-zhangb-cats-centralized-control-plane/) — This document describes a centralized control-plane implementation of
   Computing-Aware Traffic Steering (CATS).  In the control plane, the
   C-PS receives service request metadata from an ingress CATS-
   Forwarder, resolves the requested service to an eligible service
   contact instance using computing service and network information, and
   then invokes the PCE's path-computation function for the selected
   destination.  The path-computation request contains a resolved
   headend, endpoint, and network constraints.  After path computation,
   the C-PS returns a steering binding to the ingress CATS-Forwarder.
   The binding identifies the selected destination address, the egress
   CATS-Forwarder, and a realizable path or policy.

   In the data plane, the ingress forwarder applies the destination
   replacement and path encapsulation to the first packet and forwards
   it.  The egress forwarder removes the path encapsulation and delivers
   the packet to the selected service contact instance.  Subsequent
   packets use the installed flow binding, and reverse traffic uses the
   corresponding return binding.

## Errors / fetch failures

_None._
