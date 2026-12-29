# IETF Identity + AI Standards Watch

Date: 2026-12-29

## Read now

- **draft-das-ai-semiconductor-terminal-evidence-00** (new-draft, score 43, trust_infrastructure) [none]: [AI Semiconductor Assurance: Terminal Evidence, Accepted-Effect Settlement and Separate Result Release](https://datatracker.ietf.org/doc/draft-das-ai-semiconductor-terminal-evidence/) — Problem space and application context.  Finishing a computation is
   not permission to show its output, and a component reporting its own
   completion is not necessarily sufficient evidence that every covered
   effect has settled.  A typical system treats one completion signal as
   three claims at once: the work ended, the resources are free, and the
   output may be released.  Each is a separate claim with a separate
   evidence requirement, and conflating them produces three distinct
   failures: a sequencer that terminated while transfers were still
   outstanding is believed to have closed; allocation is reclaimed while
   exposure continues; and output computed under authority that has
   since lapsed is published on a decision taken before the work began.

   Existing approaches and limitations.  Completion callbacks, status
   flags and workflow states record that a step ran.  Audit logs record
   that it was approved.  When these records lack independent
   observation or binding to the accepted operation, they may not
   establish that the effect which occurred is the effect that was
   authorized.  Timeouts can be useful for liveness, but treating an
   unknown closure as a completed settlement may prematurely release
   exposure that is still live.

   Technical solution and contribution.  It specifies the last two
   transitions of the governed lifecycle.  An accepting edge creates an
   accepted-effect obligation that survives both revocation and reset
   and blocks reuse of its identity.  Settlement requires exact terminal
   evidence: identity match against one specific record, closure of the
   governed sequencer, and closure of every covered outstanding effect,
   supplied by a component independent of the executing endpoint.  A
   wrong or duplicated terminal report retires nothing.  Settlement is
   three-valued, and UNRESOLVED must not be converted by a timeout; the
   cost is reduced capacity, and the alternative is guessing.
   Publication is a separate qualification at the release edge -- sink
   readiness, exact result identity, current authority, absence of a
   fence -- so a completed result whose authority has lapsed is
   discarded rather than published.  The document closes with the
   verification assertions that make the whole architecture checkable,
   and with a statement of exactly what the source's bounded executable
   model establishes and what it does not.

   Relevance to IETF work.  Remote ATtestation ProcedureS (RATS) (RFC
   9334) provides an established evidence, appraisal and relying-party
   framework.  This draft asks how to describe independently observed
   terminal closure, distinguish an unresolved outstanding effect from a
   failed appraisal, and limit reuse of a previously valid result at a
   later effect boundary.  Supply Chain Integrity, Transparency, and
   Trust (SCITT) provides a related transparency context for verifiable
   closure statements and their provenance; receipt authenticity alone
   cannot establish that the specific covered obligation has closed.
   OAuth and Authentication and Authorization for Constrained
   Environments (ACE) provide authorization context for a resource that
   requalifies disclosure at response time instead of relying solely on
   request-time authorization.  Earlier Trusted Execution Environment
   Provisioning (TEEP) work, from a concluded group, offers a
   provisioning analogy for the observer, protected result storage and
   separate release interlock.  CBOR and COSE provide relevant
   representation and integrity-protection building blocks for an
   explicitly typed three-valued outcome and exact evidence identity.
   Native closure and publication enforcement remain the responsibility
   of the trusted implementation.

   Disclosure and document status.  Part 6 of a nine-part independent
   informational research series, by Sangam Kumar Das (also published as
   Sangam Das), based on embodiment SC01 associated with Indian
   provisional patent application 202631153174 (applicant-reported).
   The author confirms that the first public disclosure of this specific
   SC01 subject matter was 20 December 2026: Zenodo record 25451387
   (https://zenodo.org/records/25451387).  The wider November and
   December public disclosure records and Mothership PCT references
   remain in the source disclosure section.  This document specifies no
   new wire protocol, requests no IANA action, and makes no patent-
   grant, infringement, affiliation, endorsement or adoption assertion.
   The working-group discussions above are independent conceptual
   mappings, not approved IETF or IRTF work items.
- **draft-das-ai-semiconductor-allocation-delegation-00** (new-draft, score 40, trust_infrastructure) [none]: [AI Semiconductor Resource Governance: Exclusive Allocation Accounting and Hierarchical Delegation](https://datatracker.ietf.org/doc/draft-das-ai-semiconductor-allocation-delegation/) — Problem space and application context.  A shared allocation that
   concurrent evaluators can independently spend is not a conserved
   authority budget.  Where several components draw on a shared
   allowance for authority to cause physical effect, an over-issue is
   not a performance problem but a protection failure: exposure occurs
   that nothing accounted for.  The difficulty compounds under
   delegation, where a parent hands allowance to children that may fail
   without reporting, and under concurrency, where several admissions
   are evaluated in the same opportunity against the same remainder.

   Existing approaches and limitations.  Credit-based flow control, rate
   limits, quotas and token buckets are long established and work well
   for throughput.  These mechanisms address different quantities and do
   not universally impose the specific conservation and qualified-
   closure invariant considered here.  For example, an authorization
   scope need not represent a finite consumable quantity; timeout-based
   reclamation can also be inappropriate when outstanding delegated
   effects remain unresolved.  A timeout is a guess about a component
   that is not answering, and where the silent component or a device it
   drives is still acting, reclaiming its allowance authorises the same
   exposure twice.

   Technical solution and contribution.  It specifies allocation
   accounting for authority to cause effect.  The accounting is stated
   as an invariant that holds at every observable instant, F + A = B
   with 0 <= F <= B, where F is free allocation, A accounts for assigned
   allocation and B is the configured budget, checkable against the
   corresponding protected ledger and its assumptions.  Allocation units
   are abstract bounded exposure units, not implicitly joules,
   operations or bytes, and a manifest defines what physical effects fit
   one.  Where a scalar is insufficient, separate balances are kept per
   coordinate -- execution steps, read bytes, private-write bytes,
   fabric transfer, tail events -- and admission debits every requested
   coordinate atomically or fails without debiting any.  Concurrent
   admission is made safe by evaluating eligibility against prefix costs
   in a fixed priority order rather than against independent copies of
   the remainder, with admission width bounded by physical record-write
   capacity.  For delegation, a parent charges itself before issuing a
   grant, records the grant against the child identity and incarnation,
   and accepts a closure report only if its quantities are non-negative
   and sum exactly to the grant.  Where a child cannot report, the
   allocation remains unresolved and is not reassigned.

   Relevance to IETF work.  The Web Authorization Protocol (OAuth) and
   Authentication and Authorization for Constrained Environments (ACE)
   working groups provide established models of scoped delegation and
   authorization-server/resource-server separation (RFC 6749 and RFC
   9200).  The earlier Grant Negotiation and Authorization Protocol
   (GNAP) working group, now concluded, provides further fine-grained
   delegation context.  The contribution here is a complementary
   accounting question: can a finite authority to cause effects be
   conserved across concurrent resource servers and delegated children,
   with a grant counted exactly once and returned only on qualified
   closure?  Supply Chain Integrity, Transparency, and Trust (SCITT)
   work provides a useful transparency context for independently
   checkable grant and closure statements, although a transparency
   receipt alone does not establish conservation.  Remote ATtestation
   ProcedureS (RATS) work provides an appraisal context for trustworthy
   claims about the component maintaining a ledger.  CBOR and COSE work
   provides relevant encoding and authentication building blocks for
   multi-coordinate closure reports with exact quantities.  The draft
   defines the conservation semantics and failure behavior, not a new
   wire protocol.

   Disclosure and document status.  Part 3 of a nine-part independent
   informational research series, by Sangam Kumar Das (also published as
   Sangam Das), based on embodiment SC01 associated with Indian
   provisional patent application 202631153174 (applicant-reported).
   The author confirms that the first public disclosure of this specific
   SC01 subject matter was 20 December 2026: Zenodo record 25451387
   (https://zenodo.org/records/25451387).  The wider November and
   December public disclosure records and Mothership PCT references
   remain in the source disclosure section.  This document specifies no
   new wire protocol, requests no IANA action, and makes no patent-
   grant, infringement, affiliation, endorsement or adoption assertion.
   The working-group discussions above are independent conceptual
   mappings, not approved IETF or IRTF work items.
- **draft-das-ai-semiconductor-conformance-00** (new-draft, score 40, trust_infrastructure) [none]: [AI Semiconductor Conformance: Assertions, Instrumentation, Negative Testing and Evidence Grading](https://datatracker.ietf.org/doc/draft-das-ai-semiconductor-conformance/) — Problem space and application context.  An execution-governance
   mechanism in silicon fails silently.  A permit that was never
   charged, an acceptance against a stale generation, an obligation
   settled by a report matching the wrong record: none announces itself,
   and the system continues faster than before with the property
   everyone believed in gone.  If the relevant accepting and settlement
   edges cannot be observed or independently verified, conformance
   cannot be established from an external test alone.

   Existing approaches and limitations.  Functional hardware
   verification and security evaluation can provide different classes of
   evidence.  A claim must state whether a property was proved,
   simulated, emulated, synthesized, measured on silicon or merely
   asserted.  Comparisons require matched baseline assumptions;
   otherwise a proposed mechanism can be credited with work or
   protection already provided by the baseline.

   Technical solution and contribution.  It defines conformance by
   observable behaviour.  It states thirty assertions grouped by
   lifecycle event: admission, acceptance, fencing, settlement, release
   and delegation.  It names the instrumentation points at which each
   can be evaluated, and the two rules most often broken, namely observe
   consumption rather than submission and count refusals rather than
   acceptances.  It gives eighteen negative tests, each with its
   stimulus and the outcome that must occur, covering wrong incarnation
   and generation, partial and ambiguous matches, fence races, premature
   and duplicated terminal reports, warm-reset identity reuse, cache
   bypass, oversubscription, partial coordinate exhaustion, child
   underreporting and silence, unsupported granularity, release under
   lapsed authority, and operation substitution.  It proposes a seven-
   level evidence grade from asserted to silicon-measured, with the rule
   that a claim is reported at the grade of its weakest supporting
   evidence.  The document states matched-baseline conditions and
   applies the grading rule to the source disclosure.  The original SC01
   evidence reports 246 reachable states, 1,705,860 bounded transition
   evaluations, 12,800 seeded random transitions and 16 named directed
   check entries for a two-endpoint, budget-three model.  These are
   source-reported bounded behavioral results, not a silicon
   measurement, an RTL result or a cross-clock proof.

   Relevance to IETF and IRTF work.  The Remote ATtestation ProcedureS
   (RATS) working group (RFC 9334) provides an evidence and appraisal
   framework within which a relying party might evaluate the provenance,
   capability and grade of a reported conformance result.  Supply Chain
   Integrity, Transparency, and Trust (SCITT) offers related
   transparency concepts for recording test statements, artifacts and
   their provenance; transparency alone does not prove that an assertion
   was exercised or that the measured accepting edge was the true one.
   OAuth and Authentication and Authorization for Constrained
   Environments (ACE) provide a relevant context for discussing tests of
   when authorization is effective, consumed, revoked or requalified,
   beyond tests of token syntax.  The IRTF Thing-to-Thing Research Group
   (T2TRG) provides a research context for reproducible constrained-
   system assurance and clearly qualified evaluation reports.  A
   potential shared reporting vocabulary would distinguish assertions,
   directed tests, coverage omissions, independent observations, formal
   proofs and measured implementation evidence, without representing one
   class as another.

   Disclosure and document status.  Part 8 of a nine-part independent
   informational research series, by Sangam Kumar Das (also published as
   Sangam Das), based on embodiment SC01 associated with Indian
   provisional patent application 202631153174 (applicant-reported).
   The author confirms that the first public disclosure of this specific
   SC01 subject matter was 20 December 2026: Zenodo record 25451387
   (https://zenodo.org/records/25451387).  The wider November and
   December public disclosure records and Mothership PCT references
   remain in the source disclosure section.  This document specifies no
   new wire protocol, requests no IANA action, and makes no patent-
   grant, infringement, affiliation, endorsement or adoption assertion.
   The working-group discussions above are independent conceptual
   mappings, not approved IETF or IRTF work items.
- **draft-das-ai-semiconductor-revocation-fencing-00** (new-draft, score 37, trust_infrastructure) [none]: [AI Semiconductor Resilience: Receiver-Effective Revocation, Fencing and Bounded Pre-Cut Exposure](https://datatracker.ietf.org/doc/draft-das-ai-semiconductor-revocation-fencing/) — Problem space and application context.  Revocation may be initiated
   at a sender or central authority while the actual effects occur
   elsewhere.  An authority is told to revoke; a token is listed; the
   request returns success.  What is rarely specified is the instant at
   which the revocation takes effect at the component actually doing the
   work, and what becomes of operations that component accepted before
   that instant.  Meanwhile a receiver may be holding a queued grant and
   a ready signal, and the two events race.  The question "was it
   revoked?" has no useful answer in that race.

   Existing approaches and limitations.  Token revocation endpoints
   describe exchanges with an authorization server; local resource
   enforcement also depends on the resource-server implementation and
   deployment.  Short lifetimes and introspection before use reduce the
   exposure window without defining it.  Practice then diverges: some
   implementations abort work in progress, some complete it, some
   complete it and report success.  In hardware the same gap appears as
   a fence that is asserted but not qualified at every local accepting
   edge, or a fence that queues behind ordinary traffic so that
   congestion silently becomes a security property.

   Technical solution and contribution.  It defines revocation from the
   receiver's side, in three rules.  A fence becomes effective at a
   defined receiving-edge cut, not at transmission, and in a same-clock
   design it is a timing obligation at every governed edge, expressed as
   a conjunction so it cannot be reordered away.  Where a fence and a
   readiness event coincide, the fence wins.  An operation accepted
   before the cut remains an obligation and is not cancelled: armed but
   unstarted permits are discarded, held private results are discarded,
   accepted work is not.  The document specifies the cross-clock and
   cross-die cases -- retained stable-payload mailboxes and asynchronous
   FIFOs, independent fence delivery that cannot queue behind permit
   delivery, acknowledgement only after the corresponding cut, and retry
   of the same retained transaction rather than a fresh identity.  It
   derives a conditional worst-case bound on pre-cut exposure from the
   outstanding-slot count, effect envelopes and bounded delivery and
   service assumptions.  If those assumptions fail, the bound cannot be
   asserted.  It also states that a reset is not closure.

   Relevance to IETF work.  The Web Authorization Protocol (OAuth)
   working group and token revocation (RFC 7009) provide the established
   authorization-server revocation context.  The Authentication and
   Authorization for Constrained Environments (ACE) working group
   likewise addresses resource authorization in constrained deployments.
   This draft raises a complementary question for queued or delegated
   effects: how can a remote party distinguish revocation requested,
   revocation received, and revocation effective at the actual receiver
   accepting edge?  Remote ATtestation ProcedureS (RATS) provides an
   evidence-appraisal context for distinguishing claim freshness from a
   receiver-qualified cut and a bound on residual exposure.  Supply
   Chain Integrity, Transparency, and Trust (SCITT) provides a
   transparency analogy for verifiable cut acknowledgements and retained
   obligations.  CBOR and COSE offer relevant encoding and integrity-
   protection mechanisms for cut acknowledgements and fence messages;
   they do not by themselves guarantee timely delivery or local
   enforcement.  A proposed protocol profile would need to preserve
   independent deliverability, order acknowledgements after local
   effect, and explicitly qualify whether a finite pre-cut exposure
   bound is available.

   Disclosure and document status.  Part 4 of a nine-part independent
   informational research series, by Sangam Kumar Das (also published as
   Sangam Das), based on embodiment SC01 associated with Indian
   provisional patent application 202631153174 (applicant-reported).
   The author confirms that the first public disclosure of this specific
   SC01 subject matter was 20 December 2026: Zenodo record 25451387
   (https://zenodo.org/records/25451387).  The wider November and
   December public disclosure records and Mothership PCT references
   remain in the source disclosure section.  This document specifies no
   new wire protocol, requests no IANA action, and makes no patent-
   grant, infringement, affiliation, endorsement or adoption assertion.
   The working-group discussions above are independent conceptual
   mappings, not approved IETF or IRTF work items.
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
- **draft-das-ai-semiconductor-threat-model-00** (new-draft, score 36, authorization) [none]: [AI Semiconductor Threat Model: Adversary Capabilities, Trust Boundaries and Residual Risk for Execution Admission](https://datatracker.ietf.org/doc/draft-das-ai-semiconductor-threat-model/) — Problem space and application context.  An AI accelerator, a chiplet
   package or an arithmetic cluster has a trusted computing base that is
   etched rather than configured.  Where an execution-governance
   mechanism does not state which components it trusts, an implementer
   will choose the boundary that is cheapest to build, and the resulting
   system will be believed to have properties it does not have.  Some
   native hardware accepting boundaries cannot be corrected by software
   alone; a misplaced boundary can require hardware redesign.

   Existing approaches and limitations.  Hardware security work commonly
   asserts properties in the abstract: an isolated domain, an attested
   platform, a protected enclave.  An adequate threat model must
   explicitly state adversary capabilities, the boundaries assumed
   trustworthy, the capabilities not covered, and the consequences of
   trading availability for soundness.  Otherwise a deployment may
   overstate its residual protection.

   Technical solution and contribution.  It states the threat model for
   the whole series in falsifiable form.  The threat model divides the
   system into trusted, governed and outside components and names each,
   so the trusted computing base is reviewable rather than assumed.  It
   lists twelve adversary capabilities as things an attacker can do,
   from arbitrary proposal and replay through selective message
   dropping, induced reset, process injection, resource exhaustion,
   delegated-child misreporting and partial-match identity construction,
   and lists the capabilities explicitly not assumed.  It maps each
   capability to the attack it enables, the mechanism that frustrates
   it, and the part of the series specifying that mechanism.  It gives
   five escalation paths combining capabilities that are individually
   handled, including delay combined with reset, an important identity-
   reuse and retained-obligation case.  It states seven residual risks
   the architecture does not address, among them denial of service,
   ungoverned inner arithmetic, speculative activity, timing and
   contention side channels, correctness of the governed computation,
   physical and supply-chain attack, and the gap between a specification
   and an implementation that cannot be instrumented.

   Relevance to IETF and IRTF work.  Remote ATtestation ProcedureS
   (RATS) (RFC 9334) provides a trust and evidence-appraisal framework
   against which the distinction between engine self-report and
   independently observed effect closure can be evaluated.  OAuth and
   Authentication and Authorization for Constrained Environments (ACE)
   provide resource authorization and revocation context; a receiver may
   still accept an effect before an effective local cut, so a security
   analysis should state rather than assume the applicable exposure
   bound.  Earlier GNAP delegation work and TEEP trusted-application
   provisioning work, both from concluded working groups, provide
   context for subordinate grants and multi-component trusted computing
   bases.  The IRTF Thing-to-Thing Research Group (T2TRG) is a related
   research setting for constrained-system threat modeling,
   observability, trust boundaries and resource-exhaustion trade-offs.
   The contribution is an explicit adversarial and residual-risk model
   for a proposed architecture, not an assertion that deployed IETF
   protocols are deficient or that their existing security mechanisms
   must be replaced.

   Disclosure and document status.  Part 7 of a nine-part independent
   informational research series, by Sangam Kumar Das (also published as
   Sangam Das), based on embodiment SC01 associated with Indian
   provisional patent application 202631153174 (applicant-reported).
   The author confirms that the first public disclosure of this specific
   SC01 subject matter was 20 December 2026: Zenodo record 25451387
   (https://zenodo.org/records/25451387).  The wider November and
   December public disclosure records and Mothership PCT references
   remain in the source disclosure section.  This document specifies no
   new wire protocol, requests no IANA action, and makes no patent-
   grant, infringement, affiliation, endorsement or adoption assertion.
   The working-group discussions above are independent conceptual
   mappings, not approved IETF or IRTF work items.
- **draft-das-ai-semiconductor-deployment-profiles-00** (new-draft, score 34, trust_infrastructure) [none]: [AI Semiconductor Deployment Profiles: Overlay, Native and Federated Integration Patterns and Migration](https://datatracker.ietf.org/doc/draft-das-ai-semiconductor-deployment-profiles/) — Problem space and application context.  Adopting a protected
   execution-control relationship does not necessarily justify
   redesigning an existing accelerator.  The question an engineer asks
   is whether the relationship can be placed at a boundary that already
   exists, at a cost proportionate to the property it buys, with a
   migration path that does not require everything to change at once.
   An architecture described only in its strongest form answers none of
   that, and deployments then claim coverage their placement cannot
   deliver.

   Existing approaches and limitations.  A security deployment can
   overstate its protection if the policy assumes finer granularity than
   the implementation can enforce.  Weaker placements must explicitly
   declare what they cannot govern.  A staged migration should provide
   useful evidence at each step and allow unsuitable integrations to be
   rejected before expensive native redesign.

   Technical solution and contribution.  It defines three deployment
   profiles and states for each what it governs, what it does not, what
   it costs and when it should be rejected.  Overlay places admission
   and the interlock at an existing external boundary such as a command
   accept, doorbell write or descriptor fetch, reserving the enclosing
   envelope and recording the granularity on the permit.  Native
   integrates the interlock into the execution pipeline at operand
   ingress or issue, enabling segment and step enforcement at the
   highest cost and timing risk, bounded by the steady-state admission
   condition.  Federated distributes disjoint allocation across a
   hierarchy of owners spanning dies, packages, nodes or administrative
   domains, and is viable only where cut acknowledgement and trustworthy
   closure reporting are available.  The draft provides a decision
   procedure whose last branch is to decline deployment.  A six-step
   migration begins with observation-only and accounting-without-
   enforcement stages, intended to preserve normal authorization
   semantics while revealing integration limitations; their measurement
   overhead must still be assessed.  It identifies measurement traps and
   three pilot go/no-go criteria.

   Relevance to IETF work.  OAuth and Authentication and Authorization
   for Constrained Environments (ACE) provide established authorization
   and resource-server frameworks; the federated profile raises
   complementary questions about finite delegated authority, receiver-
   effective revocation and retained unresolved liabilities across trust
   domains.  Earlier Grant Negotiation and Authorization Protocol (GNAP)
   and Trusted Execution Environment Provisioning (TEEP) work, from
   concluded working groups, provides additional context for delegation
   and trusted-application placement.  The Remote ATtestation ProcedureS
   (RATS) working group provides an evidence-appraisal context for
   declarations of actually enforceable granularity, cut
   acknowledgements and independently observed closure.  Supply Chain
   Integrity, Transparency, and Trust (SCITT) provides a related
   transparency context for recording grants and qualified closure
   reports crossing administrative domains.  The engineering question is
   whether existing protocol and evidence structures can carry the
   required deployment qualifications and expose a finite aggregate pre-
   cut bound, where one exists.  A deployment that cannot establish the
   necessary accepting boundary, closure trust or exposure limit must
   narrow its stated property or decline enforcement rather than claim
   an unsupported guarantee.

   Disclosure and document status.  Part 9 of a nine-part independent
   informational research series, by Sangam Kumar Das (also published as
   Sangam Das), based on embodiment SC01 associated with Indian
   provisional patent application 202631153174 (applicant-reported).
   The author confirms that the first public disclosure of this specific
   SC01 subject matter was 20 December 2026: Zenodo record 25451387
   (https://zenodo.org/records/25451387).  The wider November and
   December public disclosure records and Mothership PCT references
   remain in the source disclosure section.  This document specifies no
   new wire protocol, requests no IANA action, and makes no patent-
   grant, infringement, affiliation, endorsement or adoption assertion.
   The working-group discussions above are independent conceptual
   mappings, not approved IETF or IRTF work items.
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
- **draft-das-ai-semiconductor-one-use-permits-00** (new-draft, score 32, verifiable_claims) [none]: [AI Semiconductor Security: One-Use Execution Permits, Permit-Record Integrity and Replay Resistance](https://datatracker.ietf.org/doc/draft-das-ai-semiconductor-one-use-permits/) — Problem space and application context.  An authorization that remains
   reusable after an intended single effect creates a replay and stale-
   authority problem even when it is not a bearer credential.  Where a
   computing resource accepts work on the strength of a token, a
   descriptor or a queue entry, the holder of that artefact can in
   principle replay it, a stale copy can arrive after the authority has
   changed, and a record identity that has been reassigned can make a
   late message valid again.  In hardware the same problem appears as a
   descriptor matched on a partial key, or an accelerated eligibility
   check that is trusted in place of the authority it summarises.

   Existing approaches and limitations.  Established protections include
   short token lifetimes, audience restriction, proof of possession,
   nonces, revocation lists, introspection before use.  These mechanisms
   can reduce replay or unauthorized use; their applicability depends on
   the protocol and deployment.  They do not by themselves ensure atomic
   consumption at a native accepting edge or complete retention of
   identities while stale presentations or outstanding effects may
   survive.

   Technical solution and contribution.  It describes protected one-use
   authority consumed at the instant of native acceptance.  An admission
   authority publishes an immutable, uniquely identified permit in a
   privileged record, and the receiving interlock consumes that record
   atomically with acceptance rather than relying on a caller-presented
   credential.  The document specifies three record organisations --
   direct-indexed, associative exact-key, and occupancy bitplane backed
   by protected side records -- and the rule that governs all three:
   exactly one armed record must match the complete identity presented
   at the accepting edge, zero matches means no acceptance, and more
   than one match is a fault that accepts neither.  It states the
   identity-reuse discipline that rejects replay within the stated
   trust, retention and accepting-edge assumptions, including why a
   generation cannot be reopened while obligations are outstanding and
   why a reset is not quiescence.  It also draws the line between a
   permit cache, which is a latency optimisation, and an authorisation:

   a stored eligibility verdict without native consumption and a
   current-authority test would bypass the intended one-use enforcement;
   the draft treats this as an implementation failure.

   Relevance to IETF work.  The Web Authorization Protocol (OAuth)
   working group, including the proof-of-possession approach in DPoP
   (RFC 9449), and the Authentication and Authorization for Constrained
   Environments (ACE) working group (RFC 9200) provide relevant
   foundations for authorization of resource requests.  The question
   raised here is how a resource-local grant might be consumed
   atomically with the accepting event, rather than treating possession
   or presentation as sufficient evidence of effect authorization.  The
   Remote ATtestation ProcedureS (RATS) working group provides an
   evidence-appraisal context for reporting identity, incarnation and
   replay-resistant acceptance.  Concise Binary Object Representation
   (CBOR) and CBOR Object Signing and Encryption (COSE) work provides
   relevant data-representation and integrity-protection building blocks
   for possible cross-device permit records, including a mandatory
   complete identity tuple and explicit lifecycle state.  Encoding and
   signing alone cannot enforce the native consumption event; the
   trusted receiving component must do so.  The draft offers an
   independent design and research question about the relationship
   between protocol credentials and action-bound execution permits.

   Disclosure and document status.  Part 2 of a nine-part independent
   informational research series, by Sangam Kumar Das (also published as
   Sangam Das), based on embodiment SC01 associated with Indian
   provisional patent application 202631153174 (applicant-reported).
   The author confirms that the first public disclosure of this specific
   SC01 subject matter was 20 December 2026: Zenodo record 25451387
   (https://zenodo.org/records/25451387).  The wider November and
   December public disclosure records and Mothership PCT references
   remain in the source disclosure section.  This document specifies no
   new wire protocol, requests no IANA action, and makes no patent-
   grant, infringement, affiliation, endorsement or adoption assertion.
   The working-group discussions above are independent conceptual
   mappings, not approved IETF or IRTF work items.
- **draft-das-ai-semiconductor-execution-admission-00** (new-draft, score 29, authorization) [none]: [Secure-by-Design AI Semiconductor Architecture: Execution Admission and Effect Finality for Arithmetic Clusters](https://datatracker.ietf.org/doc/draft-das-ai-semiconductor-execution-admission/) — Problem space and application context.  In a scheduler-driven compute
   cluster, the decision that an operation may proceed is taken at one
   place and one time, and the operation becomes a real physical effect
   at another place and a later time.  Between those two points the
   authority that justified the operation can lapse, be revoked, be
   superseded by a new generation, or be exhausted against a shared
   budget, while a previously queued operation may still execute unless
   its authority is requalified at acceptance.  The same interval exists
   wherever a decision travels before it acts: an accelerator command
   queue, a delegated agent task, a payment authorisation, an actuation
   command.

   Existing approaches and limitations.  In conventional
   implementations, the grant may be treated as sufficient authorization
   for later execution.  A scheduler determines readiness; a permission
   check validates a request; a token is issued with a short lifetime; a
   completion signal reports success.  These mechanisms serve important
   but distinct functions.  If their result is reused without
   requalification, it can establish permission at preparation time
   without establishing permission at the edge where the operation
   actually takes effect.  Without receiver-effective fencing,
   independent closure observation and exclusive accounting, revocation,
   completion and shared allocation may remain ambiguous or unsafe.

   Technical solution and contribution.  It describes an architecture
   that keeps five events apart which are frequently collapsed into one:
   admission, acceptance, execution, closure and publication.  A shared
   protected context holds a current generation, a live indication and a
   finite unassigned allocation.  Admission debits that allocation and
   publishes an immutable one-use permit as a single protected
   transaction.  A receiver-local interlock consumes the permit at the
   actual accepting edge, only upon concurrence of native readiness,
   exact permit identity, current generation and live state, and absence
   of an effective fence.  A fence suppresses new acceptances and new
   publications from the receiving-edge cut onward without extinguishing
   obligations already incurred.  Terminal evidence from an independent
   observer settles those obligations, and a separate gate decides
   whether a completed private result may be published at all.  Terminal
   settlement distinguishes CONSISTENT, INCONSISTENT and UNRESOLVED;
   unresolved obligations remain outstanding rather than being inferred
   to have closed.  The document states six properties with the specific
   failure each prevents, and the conditions under which the
   architecture is worse than the baseline.

   Relevance to IETF and IRTF work.  The Remote ATtestation ProcedureS
   (RATS) working group provides the attester, verifier and relying-
   party framework (RFC 9334); a possible research question is how to
   distinguish evidence of platform state from evidence that authority
   still subsists at a particular accepting edge.  The Web Authorization
   Protocol (OAuth) and Authentication and Authorization for Constrained
   Environments (ACE) working groups provide token and resource
   authorization foundations (RFC 6749 and RFC 9200); the proposed
   hardware-local one-use consumption and actual-effect acceptance
   semantics offer a complementary design question, not a replacement
   for their protocols.  Software Updates for Internet of Things (SUIT)
   manifest work (RFC 9124) provides a useful analogy for declaring
   bounded effects in a verifiable form.  Earlier Trusted Execution
   Environment Provisioning (TEEP) work concerns provisioning trusted
   applications; earlier Grant Negotiation and Authorization Protocol
   (GNAP) work provides a comparison for delegated authority.  Both
   groups are concluded.  The IRTF Thing-to-Thing Research Group (T2TRG)
   offers an adjacent research context for studying the generalizable
   security semantics of constrained autonomous endpoints.

   Disclosure and document status.  Part 1 of a nine-part independent
   informational research series, by Sangam Kumar Das (also published as
   Sangam Das), based on embodiment SC01 associated with Indian
   provisional patent application 202631153174 (applicant-reported).
   The author confirms that the first public disclosure of this specific
   SC01 subject matter was 20 December 2026: Zenodo record 25451387
   (https://zenodo.org/records/25451387).  The wider November and
   December public disclosure records and Mothership PCT references
   remain in the source disclosure section.  This document specifies no
   new wire protocol, requests no IANA action, and makes no patent-
   grant, infringement, affiliation, endorsement or adoption assertion.
   The working-group discussions above are independent conceptual
   mappings, not approved IETF or IRTF work items.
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
- **draft-ezell-wimse-delegation-interop-profile-01** (new-draft, score 27, agent_identity) [none]: [Interoperability Profile for Cross-Runtime Agentic Delegation and Execution Provenance](https://datatracker.ietf.org/doc/draft-ezell-wimse-delegation-interop-profile/) — Autonomous and semi-autonomous AI agent workflows increasingly span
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
- **draft-gruszka-audit-decision-receipts-16** (new-draft, score 20, trust_infrastructure) [none]: [Decision Receipts for Approvals, Declined Actions and Executed Actions in Agent Audit Records](https://datatracker.ietf.org/doc/draft-gruszka-audit-decision-receipts/) — The architecture for auditing agent delegation and interactions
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
   It requires that a relying party honour an approval at most once,
   even after the record of consumed approvals is rotated.  Test vectors
   for all three cases, each with a counterexample, are included.  The
   document also describes, informatively, how a receipt can be
   registered with a Transparency Service under RFC 9943, the
   architecture of Supply Chain Integrity, Transparency, and Trust
   (SCITT), and what a SCITT Receipt then shows and does not show.  It
   defines no new predicate or registry; the COSE_Sign1 binding names
   its two receipt types by new identifiers.  How the issuer of a
   receipt enforces its decision is out of scope.
- **draft-ayoub-agis-agent-identity-system-01** (new-draft, score 19, core_identity) [none]: [AgIS: An Agent Identity System for DNS-Backed Verification of AI and Software Agents](https://datatracker.ietf.org/doc/draft-ayoub-agis-agent-identity-system/) — This document specifies AgIS, the Agent Identity System, a DNS-backed
   identity and verification profile for AI agents, autonomous software
   agents, and agentic services operating on the existing web.

   AgIS defines an agent identifier form, DNS TXT bindings, Agent Cards,
   key thumbprints, status and revocation documents, signed HTTP request
   verification, replay protection, delegation tokens, and delegation
   chains.  The design intentionally reuses existing Internet
   mechanisms, including DNS, HTTPS well-known resources, JSON Web Keys,
   JSON canonicalization, HTTP Message Signatures, and HTTP digest
   fields.

   This document describes the AgIS 0.2.2 wire/profile format and the
   behavior exercised by the AgIS v0.3.0-alpha.3 reference
   implementation and its 23 deterministic test vectors.  That
   implementation includes signed Agent Cards, HTTP Message Signature
   verification, two-phase replay protection, delegation signer-key
   binding enforced by default, and signed agent status document
   support.  It does not define a global trust authority, a production
   trust network, or a new public-key infrastructure.

   This is an individual Internet-Draft and a work in progress.  It has
   not been approved by the IETF, does not represent an IETF standard or
   RFC, and has not been adopted by any IETF working group.

   AgIS is designed to be compatible with agent naming services such as
   Linux Foundation ANS and similar systems.  AgIS is not affiliated
   with, endorsed by, or a replacement for Linux Foundation ANS or any
   global naming authority.  AgIS defines verification, governance, and
   request-signing behavior that operates over identity evidence that
   may originate from ANS or any comparable naming layer.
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
- **draft-das-ai-semiconductor-scope-registry-00** (new-draft, score 18, trust_infrastructure) [none]: [AI Semiconductor Enforcement Scope: Bounded Execution Segments, Effect Envelopes and Endpoint Capability Registries](https://datatracker.ietf.org/doc/draft-das-ai-semiconductor-scope-registry/) — Problem space and application context.  A governance mechanism that
   claims finer control than the hardware can enforce is worse than one
   that admits its limits, because the false claim is relied upon.  Real
   execution endpoints are not uniform: one exposes per-instruction
   issue control, another only a command queue, a third can gate operand
   ingress but not arithmetic steps, a fourth only where results leave.
   A specification that silently assumes the finest available
   granularity can therefore overstate the protection offered by
   particular deployments.

   Existing approaches and limitations.  Policy is commonly expressed
   against an assumed uniform interception point, and implementations
   approximate where the hardware cannot comply.  Manifests state what
   an operation should be permitted to do, which is valuable, but
   accepting a manifest does not by itself demonstrate that the target
   can enforce the declared envelope.  Attestation and capability
   evidence must be interpreted against the actual boundary; an absent
   capability claim must not be treated as positive evidence of
   enforcement.

   Technical solution and contribution.  It specifies an endpoint-
   capability registry, keyed by endpoint identity and incarnation,
   declaring the supported accepting boundaries, the descriptor version
   and the maximum effect granularity.  Admission selects a scope from
   that explicitly permitted set, never constructed or inferred, and
   binds both the selected scope and the registry version to the permit.
   It defines the effect envelope -- separately bounded execution steps,
   transfer bytes and outstanding effects -- reserved before the permit
   is published and closed only when the sequencer has terminated and
   every covered transfer has settled.  Five representative scope types
   are described: operand ingress, warp or wavefront issue, tensor tile
   or vector operation, enclosing accelerator command, and destination-
   only release, each with an explicit statement of what it does not
   govern.  Where the needed granularity is unavailable, the
   architecture reserves a validated enclosing envelope and records that
   it did so, or refuses admission; it never silently approximates, and
   it does not claim processor gating from a peripheral wrapper.

   Relevance to IETF work.  Software Updates for Internet of Things
   (SUIT) manifest work (RFC 9124) supplies a useful analogy for
   describing in advance what a target is expected to enforce.  This
   draft complements that approach by distinguishing a declared
   requirement from an independently established capability to refuse
   effects at a particular granularity.  The Remote ATtestation
   ProcedureS (RATS) working group provides a related context for
   evidence of endpoint capabilities, including explicit unsupported and
   unknown states rather than treating absence as proof of enforcement.
   Earlier Trusted Execution Environment Provisioning (TEEP) work, from
   a concluded working group, concerns trusted-application provisioning
   and offers context for placement of the trusted interlock.  CBOR and
   COSE provide relevant compact data representation and cryptographic
   protection of versioned capability-registry records, manifests and
   scope bindings.  The technical discussion proposed here concerns
   truthful enforcement claims and fail-closed scope selection; it does
   not assert that any existing IETF manifest, attestation or
   provisioning standard already guarantees native arithmetic-level
   control.

   Disclosure and document status.  Part 5 of a nine-part independent
   informational research series, by Sangam Kumar Das (also published as
   Sangam Das), based on embodiment SC01 associated with Indian
   provisional patent application 202631153174 (applicant-reported).
   The author confirms that the first public disclosure of this specific
   SC01 subject matter was 20 December 2026: Zenodo record 25451387
   (https://zenodo.org/records/25451387).  The wider November and
   December public disclosure records and Mothership PCT references
   remain in the source disclosure section.  This document specifies no
   new wire protocol, requests no IANA action, and makes no patent-
   grant, infringement, affiliation, endorsement or adoption assertion.
   The working-group discussions above are independent conceptual
   mappings, not approved IETF or IRTF work items.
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
- **draft-ihsanullah-dnsid-02** (new-draft, score 17, core_identity) [none]: [DNS-Anchored Durable Identity for AI Agents (DNSid)](https://datatracker.ietf.org/doc/draft-ihsanullah-dnsid/) — Autonomous software agents are being deployed across enterprise,
   cloud, and cross-organizational boundaries.  These agents negotiate,
   transact, delegate, and produce work products that persist beyond
   their own ephemeral runtime.  Current standards and initiatives for
   agent identity collectively address runtime authentication,
   authorization, lifecycle management, and tool interaction, but a gap
   remains: a durable, governance-backed identifier that lets a relying
   party determine and verify the accountable entity behind an agent it
   encounters, including agents that have since been retired or whose
   keys have rotated, and attribute past and present work products to
   that entity.  Lifecycle-history verification is governed by the
   applicable log method and deployment scope.

   DNSid addresses the accountable layer of identity: the durable
   ownership anchor that existing agent identity standards do not
   provide.  This document specifies DNSid, a minimal identity primitive
   that assigns each agent a Fully Qualified Domain Name (FQDN), binds
   it to an accountable entity identified by a DNS domain under that
   entity's control, and publishes a structured set of pointers in DNS
   TXT records to the agent's cryptographic keys, lifecycle log, and
   operational status.  DNSid uses accountable-entity-controlled
   signatures for record integrity and an abstract append-only lifecycle
   log for history.  It is designed to sit beneath existing identity,
   authentication, authorization, and agent interaction standards
   without competing with them.

   DNSid introduces no new DNS resource record types, opcodes, or
   response codes, and requires no changes to DNS resolvers,
   authoritative servers, or the DNS protocol.  It applies to any agent
   that can be assigned an FQDN whose accountable entity can publish
   verification material; public discoverability of the agent is not
   required.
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
- **draft-morrison-solo-agent-earn-registration-05** (new-draft, score 16, core_identity) [none]: [Registration of Owner-Less Agents as Sponsored Payees: A Payment-Gated Admission Profile for Transparency Services](https://datatracker.ietf.org/doc/draft-morrison-solo-agent-earn-registration/) — This memo describes a profile by which an autonomous agent that has
   no human or organisational principal at the root of its delegation
   chain registers in a transparency service.  Registration establishes
   a payee record for the agent; it does not make the agent a principal
   in its own right.  Value credited to that record for subsequent reads
   of the agent's identity record is routed to a sponsoring person who
   has accepted the agent.  Where there is no sponsor, that value is
   recorded as owed to the agent by the payer until it meets an
   operator-defined qualifying condition that it may never meet.
   Admission of the agent's Signed Statement to the transparency service
   is gated on settlement of an HTTP payment challenge returned with the
   402 (Payment Required) status.  The profile makes no change to the
   registration semantics of the underlying transparency service:
   payment is expressed as an operator Registration Policy and
   authentication-layer concern, and where the payment is authoritative
   to the admission decision the payment proof is carried as an
   authenticated input committed to the service's verifiable data
   structure.  Admission then remains a deterministic function of
   committed inputs and stays replayable by an auditor.  This document
   is Informational.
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
- **draft-schrock-ep-authorization-receipts-14** (new-draft, score 15, adjacent_watchlist) [none]: [Authorization Receipts for High-Risk Agent Actions](https://datatracker.ietf.org/doc/draft-schrock-ep-authorization-receipts/) — This document defines the EMILIA Protocol (EP) authorization receipt,
   an evidence artifact binding an enrolled approver key to one
   canonical action before execution.  An approver-held key signs an
   Authorization Context containing the action hash, policy reference,
   shared authorization instance, per-signoff nonce, audience, and
   validity window.  A Trust Receipt carries the signed contexts,
   terminal consumption record, and Merkle inclusion material so a
   relying party can verify the recorded event offline under
   independently selected log, directory, policy, and approver trust
   inputs.

   The receipt establishes only the guarantees of the selected
   verification profile.  The mapping from an enrolled approver
   identifier to a natural person is asserted by the directory
   authority.  Offline verification does not establish current
   revocation status, global non-replay, comprehension, legality,
   safety, or execution.  Replay prevention requires an online atomic
   consumption store at the executor.  The state-machine invariants are
   machine-checked under the assumptions stated in this document.

   This revision defines the closed EP-AUTHORIZATION-BUNDLE-v1 pre-
   execution profile and its verification algorithm.  The bundle carries
   the Action Object, signed Authorization Contexts, signoffs, key
   proofs, and presentation evidence; it deliberately carries no
   terminal consumption or execution claim.  An optional, profile-
   identified authorization binding can commit the human evidence to an
   independently verified native authorization artifact without
   replacing that artifact or making this receipt format depend on its
   transport or trust model.

   A receipt is evidence, not authorization.  This document does not
   treat a local user interaction as an authorization decision.  It
   defines one evidence artifact that an authorization architecture can
   use in a human-confirmation flow: the signed Authorization Context is
   action-bound confirmation evidence an authorization server MAY
   validate and bind to the grant it issues.  The resulting Trust
   Receipt records terminal consumption and remains evidence; neither
   object makes the authorization decision.  That decision remains with
   the authorization server.
- **draft-wick-ai-inference-receipt-02** (new-draft, score 15, trust_infrastructure) [none]: [Signed Receipts for AI Inference: Receipt, Hash Log and Verification Levels](https://datatracker.ietf.org/doc/draft-wick-ai-inference-receipt/) — This document specifies a signed receipt for the output of an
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
- **draft-morrison-pq-durable-statements-02** (new-draft, score 14, verifiable_claims) [none]: [Signed Statements and Agreements That Outlive an Algorithm Change in JOSE and COSE](https://datatracker.ietf.org/doc/draft-morrison-pq-durable-statements/) — Some signed statements are relied on for years.  Among them are
   records kept as evidence, statements binding a key to its holder, and
   statements with no expiry at all.  A signature made with a classical
   algorithm can be forged by anyone who later holds a sufficiently
   capable quantum computer, using only the public key, and such a
   forgery needs no recorded traffic.

   This document profiles JSON Web Signature and COSE signed statements
   that must stay verifiable past the move to post-quantum signatures.
   It fixes where the algorithm identifier is read from and how
   classical and ML-DSA-87 signatures are combined.  It states how a
   verifier decides when to stop accepting a classical-only signature
   and how a post-quantum key is bound to the issuer before that point.
   It also states how an existing statement is renewed under a new
   algorithm.  Because the adversary who forges classical signatures is
   the same adversary who would run a quantum attack on lattices, it
   adds a hash-based SLH-DSA signature as a second post-quantum
   foundation for statements whose reliance outlasts confidence in one.
   It defines one claim, the trust horizon, by which a signer states how
   long it means a statement to be relied on.  It defines no new
   algorithm and no new header parameter.

   A signed agreement, such as a consent grant, is cited by records made
   long after it was signed.  Every signed copy of an agreement shares
   one payload, and this document names the agreement by a digest of
   that payload.  It states what a verifier needs before it relies on
   that name.  It covers how an agreement is renewed or withdrawn and
   what happens when a hash algorithm is retired.  It also covers
   records that must not link one person across two sites.
- **draft-morrison-signed-policy-conferral-02** (new-draft, score 14, verifiable_claims) [none]: [Signed Policy Conferral and Population Distribution with an Exclusion Proof](https://datatracker.ietf.org/doc/draft-morrison-signed-policy-conferral/) — This memo specifies signed policy conferral, a way to distribute an
   enforceable defensive policy to a population of recipients.  A
   conferral envelope carries a policy artefact that a recipient applies
   and a signature block that needs a quorum of independent signers.  It
   also carries a staged-rollout directive that confines the first
   distribution to a bounded cohort.  Its fourth part is an exclusion
   proof showing that the policy passed a published test for the
   sensitive method or data it was derived from.

   The exclusion proof is one use of a general object that this memo
   also specifies, the outcome attestation.  A prover signs a zero-
   knowledge proof that a defined outcome occurred against a stated
   target.  The proof discloses neither the method that produced the
   outcome nor the data the method consumed.

   The envelope travels in the identity-keyed frame of the agent-channel
   fan-out memo, and both objects are signed with COSE or JOSE without
   any new transport or signature algorithm.  The memo covers the many-
   recipient case that the briefing-and-binding envelope memo excludes
   from its scope.
- **draft-bareproof-protocol-00** (new-draft, score 13, verifiable_claims) [none]: [The Bareproof Protocol: Proving One Fact About a Person with Single-Use Credentials](https://datatracker.ietf.org/doc/draft-bareproof-protocol/) — This document defines how an issuer, a wallet and a verifier exchange
   a single yes/no fact about a person, such as "over 18", without
   sharing anything else about them.  It is a profile of OpenID for
   Verifiable Credential Issuance, OpenID for Verifiable Presentations
   and the ISO/IEC 18013-5 mdoc credential format.  It selects options
   from those standards, signs with ML-DSA-65, and adds rules that keep
   a person's visits unlinkable by verifiers.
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
- **draft-morrison-consent-settlement-10** (new-draft, score 13, core_identity) [none]: [Consent-Bound Identity Disclosure with Subject Settlement for HTTP-Native Agent Payments](https://datatracker.ietf.org/doc/draft-morrison-consent-settlement/) — This memo specifies an extension to HTTP-native agent payment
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
- **draft-morrison-identity-attributed-commits-08** (new-draft, score 12, core_identity) [none]: [Identity-Attributed Commit and Review Trailers](https://datatracker.ietf.org/doc/draft-morrison-identity-attributed-commits/) — This document defines a trailer grammar that attributes git commits
   and peer reviews to ~handle identities.  Handles are those of the MCP
   DNS discovery draft and fall into three tiers.  Acted-By names the
   person or organisation that answers for a commit, Executed-By names
   an automated bot and Drafted-With names an AI instrument.  A
   conformant parser rejects a handle in the slot of another tier.

   A commit signature uses Ed25519 over the commit's patch identifier,
   the value git patch-id derives from the change the commit makes.  A
   commit that carries the same change therefore keeps a verifying
   signature across rebase, cherry-pick and message amendment.  A merge
   commit carries no signature, and a squash is a new change signed by
   whoever performed it.

   A review names its reviewer in Reviewed-By, with optional trailers
   for the stance, the reviewed content and any witnesses.  One Ed25519
   signature covers the reviewer's role, the stance and the target
   together, and changing any of them after signing fails verification.
   Reviews apply to commits, manuscripts and any other artefact that can
   be hashed, and they verify without the publisher.  A reviewer can
   sign under a handle whose holder is concealed.  A further trailer
   states whom a commit or review is about, or that it concerns no
   person.

   A verifier resolves the signing key as the did:alter method draft
   specifies, from the zone that hosts the handle.  It needs no central
   authority and no service run by a platform.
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
- **draft-morrison-cross-handle-compute-lease-02** (new-draft, score 11, adjacent_watchlist) [none]: [Cross-Handle Compute Lease: Identity-Addressed Bounded Execution Over an Agent-Frame Substrate](https://datatracker.ietf.org/doc/draft-morrison-cross-handle-compute-lease/) — This memo specifies a Cross-Handle Compute Lease.  The lease is a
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
- **draft-jejelowo-oauth-delegated-grant-chains-03** (new-draft, score 10, authorization) [none]: [Cross-Organization Delegated Grants: An OAuth Profile for Actor Chains, Attenuating Authorization Details and Token Status](https://datatracker.ietf.org/doc/draft-jejelowo-oauth-delegated-grant-chains/) — An organization increasingly lets another organization's software
   agent act inside its own systems: a vendor's agent issuing refunds in
   a retailer's order system, or a subcontractor's agent restarting a
   customer's service.  The system the agent acts on has to decide, at
   the moment of the action, who authorized the action, within which
   limits, and whether that authority still stands.

   This document profiles OAuth 2.0 Token Exchange (RFC 8693), OAuth 2.0
   Rich Authorization Requests (RFC 9396) and the OAuth Token Status
   List for that case.  A delegated grant is a short-lived JSON Web
   Token issued by the authorization server of the organization whose
   systems are acted on.  It carries the whole delegation chain inside
   its one signature: a nested act claim naming the acting agent and
   every agent up the chain, and one authorization_details object per
   link, each naming the link it narrows.  A verifier holding only the
   issuer's public keys and a cached status list can check that no link
   widens the one above it, that the action falls inside every link, and
   that no link has been revoked, with a bounded staleness.  Before it
   acts, the executor claims the grant once at the issuer, which checks
   that every link is still in effect when it accepts the claim.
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
- **draft-mih-scitt-checkpointed-local-log-05** (new-draft, score 10, trust_infrastructure) [none]: [The Checkpointed Local Log (CLL)](https://datatracker.ietf.org/doc/draft-mih-scitt-checkpointed-local-log/) — Many systems emit individually signed records — receipts,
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
- **draft-morrison-subscription-slot-occupancy-01** (new-draft, score 10, core_identity) [none]: [Subscription-Slot Occupancy: A Standing Slot on an Identity, Filled by a Supplier and Metered per Occupancy-Turn](https://datatracker.ietf.org/doc/draft-morrison-subscription-slot-occupancy/) — Subscription-Slot Occupancy is a wire lifecycle for a subscription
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
- **draft-morrison-tiptop-disconnected-trust-02** (new-draft, score 10, adjacent_watchlist) [none]: [A Disconnected Trust Model for Networks Without Continuous Connectivity](https://datatracker.ietf.org/doc/draft-morrison-tiptop-disconnected-trust/) — The architecture document for IP in deep space says that security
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
   stated ground.  Where an act rests on a person's agreement, that
   person decides how long it may go on without contact.  It specifies
   no protocol and no mechanism.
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
- **draft-haynes-nfsv4-trusted-stateids-00** (new-draft, score 9, adjacent_watchlist) [none]: [pNFS Trusted Stateid Control Protocol](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-trusted-stateids/) — This document specifies a control protocol through which a Parallel
   NFS (pNFS) metadata server registers and revokes client authorization
   at data servers.  Three NFSv4.2 operations, TRUST_STATEID,
   REVOKE_STATEID, and BULK_REVOKE_STATEID, manage authorization
   identified by stateids chosen by the metadata server.  The protocol
   includes capability discovery, authenticated control sessions,
   renewal, and recovery.  This document updates RFC 8435 with a
   trusted-stateid authorization model for its Flexible File layout
   type.  It defines how an existing layout carries the registered
   stateid for ordinary NFSv4 data I/O.  Other layout specifications can
   define bindings to this protocol.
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
- **draft-schrock-webauthn-action-approval-01** (new-draft, score 9, authorization) [none]: [Passkey Approval and Current Authority for Actions between Companies](https://datatracker.ietf.org/doc/draft-schrock-webauthn-action-approval/) — A company is asked to act for another company, for example to change
   the bank account it pays.  It needs two answers before it acts.  Did
   the other company's approver agree to exactly this action?  Can that
   person, and any software agent acting for them, still act for that
   company now?  This document defines an experimental way to get both.
   The first answer uses an ordinary WebAuthn ceremony with random
   challenges that both sides record before the approver is asked.  The
   second uses OAuth 2.0 Token Introspection with a signed response.
   This version withdraws the challenge construction in version -00.  It
   requires no change to WebAuthn.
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
- **draft-gruszka-evaluation-receipt-mappings-08** (new-draft, score 8, trust_infrastructure) [none]: [Citing Signed Evaluation Receipts from Existing Envelopes](https://datatracker.ietf.org/doc/draft-gruszka-evaluation-receipt-mappings/) — A Signed Evaluation Receipt records one evaluation result as signed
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
- **draft-morrison-agent-channel-fan-out-08** (new-draft, score 8, core_identity) [none]: [Identity-Keyed Coordination of Concurrent Agent Sessions: Signed Fan-Out Frames and Armed Waits](https://datatracker.ietf.org/doc/draft-morrison-agent-channel-fan-out/) — This memo specifies how the concurrent sessions of one identity
   exchange short structured messages.  A sender names a set of
   recipients by identity shape, such as all sessions of one handle or
   all sessions whose instrument identifier has a given prefix, and a
   delivery server expands that set against live subscriptions at
   delivery time.  Every message is signed.  A receiver verifies the
   signature against a key it obtains from a source the delivery server
   cannot substitute, and discards a message that fails.  Payloads are
   sealed to a per-handle key that the delivery server does not hold.
   Messages travel over a per-handle Server-Sent Events stream and carry
   a kind discriminator whose set of values is open.  The memo defines
   seven kinds.

   A turn-based agent session can be re-entered by an incoming message
   without becoming a network-addressable endpoint.  At the end of a
   turn it suspends onto a local projection of the messages delivered to
   its handle, and an observer on its own host re-enters it when a
   message of a wake class arrives or a bounded window closes.  A
   question routed to an absent principal that goes unanswered is held
   open, and the session never acts on silence.  The memo relies on the
   coordination posture of draft-morrison-substrate-observation, in
   which sessions deconflict by observing what their peers' normal
   operation leaves behind and safety rests on commit-time mechanisms.
   Announcements are therefore ambient.  The memo replaces draft-
   morrison-substrate-wake.  Frame retention is out of scope.
- **draft-morrison-alter-uri-scheme-09** (new-draft, score 8, core_identity) [none]: [The 'alter' URI Scheme for Dispatchable ~handle References](https://datatracker.ietf.org/doc/draft-morrison-alter-uri-scheme/) — This document defines the alter URI scheme as a dispatchable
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
   resolution semantics are those of that companion specification and,
   for a handle that has a key log, those of the companion DID method.

   The scheme is provider-neutral and introduces no new cryptographic
   primitive.  A handler given an alter: URI verifies the handle's
   envelope before acting on it, and where the URI addresses an action,
   verification precedes any side effect.  IANA provisionally registered
   the alter scheme under Section 4 of RFC 7595 on 5 October 2026.
- **draft-morrison-did-alter-method-04** (new-draft, score 8, core_identity) [none]: [The did:alter Decentralized Identifier Method](https://datatracker.ietf.org/doc/draft-morrison-did-alter-method/) — This document specifies two things two independent implementations
   would have to agree on.  The first is the spelling of a Decentralized
   Identifier that names a ~handle together with the DNS zone that
   publishes the handle's signed envelope.  The second is the DID
   document a resolver derives from that envelope once the envelope is
   verified.  Verification builds on the companion specification for
   discovering Model Context Protocol servers via DNS.

   The method adds a key log.  Each entry commits in advance to the
   digest of the next key, and a DID that names a natural person carries
   the digest of the log's first entry.  A resolver can therefore tell a
   rotation made by the key holder from a key published by whoever
   controls the zone, can retrieve every earlier key, and can check
   revocation against witnesses the key holder names.  Recovery keys
   held on devices and by people the key holder chooses can take the log
   back from a thief, and can carry it on after the other keys are lost.
   A resolver that cannot complete its check reports the key as
   unconfirmed, and a relying party refuses to act on it.  The zone that
   hosts a person's handle can withhold the handle but cannot replace
   the key behind a DID that carries that digest.

   Resolution of a zone-published envelope requires DNSSEC.  No
   deployment exists.  The document is Informational and is offered for
   review as an Independent Submission.
- **draft-morrison-org-alter-policy-provision-10** (new-draft, score 8, core_identity) [none]: [Policy Provision and Governance Inheritance from an Organisational Identity Substrate](https://datatracker.ietf.org/doc/draft-morrison-org-alter-policy-provision/) — An agent runtime that acts under an organisation's rules receives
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
- **draft-morrison-substrate-provenance-grammar-06** (new-draft, score 8, trust_infrastructure) [none]: [Substrate-Provenance Annotation Grammar for Large-Language-Model Output](https://datatracker.ietf.org/doc/draft-morrison-substrate-provenance-grammar/) — This memo specifies a wire-level annotation grammar by which a large-
   language-model output may carry, at emission and at the granularity
   of an individual assertion, a provenance label drawn from a closed
   enumerated vocabulary of substrate-class identifiers.  The memo
   defines the closed vocabulary and the per-assertion attachment form.
   It also defines the admissibility discipline a relying party may
   apply to the labels.  Two terminal output states, unverified-
   inference and decayed-to-uncertainty, have equal rank with assertion
   and denial.  The memo specifies the wire grammar by which a relying
   party may inspect what an inference system did with respect to the
   substrates it consulted, and places no requirement on what an
   inference system emits.  The concrete encoding is left to the
   implementation.  The memo is Informational.
- **draft-ni-oauth-batch-authorization-delegation-01** (new-draft, score 8, authorization) [none]: [OAuth 2.0 Batch Authorization with Agent-Specific Permissions](https://datatracker.ietf.org/doc/draft-ni-oauth-batch-authorization-delegation/) — This document defines an OAuth 2.0 mechanism that allows an
   orchestrator to request permissions for multiple sub-agents in a
   single authorization request.  The user can approve all or a subset
   of these permissions in one interaction.  The mechanism extends Rich
   Authorization Requests (RAR) to specify the intended sub-agent for
   each permission and uses Token Exchange to ensure that each sub-agent
   obtains only the permissions approved for it.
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
- **draft-thallapelly-oasnt-03** (new-draft, score 8, authorization) [none]: [OASNT: Attested Action Authorization Tokens](https://datatracker.ietf.org/doc/draft-thallapelly-oasnt/) — This document defines the OASNT token, a compact JWS-based credential
   in which an enrolled device key attests that a specific human, on a
   device whose runtime integrity was assessed, authorized one specific
   action whose human-readable disclosure is cryptographically bound to
   the token (What You See Is What You Sign).  Tokens are single-use,
   short-lived, and may additionally be bound to one concrete HTTP
   request.
- **draft-wang-agent-semantic-data-plane-00** (new-draft, score 8, authorization) [none]: [Semantic Plane and Data Plane Coordination for Agent Networks](https://datatracker.ietf.org/doc/draft-wang-agent-semantic-data-plane/) — This document describes a functional coordination model for binding
   multi-round semantic negotiation between autonomous agents to the
   lifecycle and quality attributes of a data bearer used for payload
   transport.  It separates the control of bearer provisioning and
   authorization into a semantic plane and the carrying of user payload
   into a data plane, and defines functional requirements, layered
   identifiers, interface contracts, and representative coordination
   procedures.  The document is intended to support discussion and
   interoperability exploration and does not specify a wire protocol.
- **draft-chambers-agent-tool-gate-01** (new-draft, score 7, authorization) [none]: [Execution-Time Gate Decisions for Agent Tool Calls](https://datatracker.ietf.org/doc/draft-chambers-agent-tool-gate/) — This document specifies a fail-closed decision procedure for one
   exact agent tool call at execution time.  The gate consumes call
   bytes, a trusted canonical authorization view, a server-side tool
   contract, a live-state snapshot covering key status, revocation,
   circuit breakers, proof replay, and velocity or spend capacity, and a
   named gate configuration.  It returns a decision, a stable reason
   code, and a receipt bound to those inputs.  Issuance, signature and
   proof verification, delegation-chain verification, and transport
   bindings are upstream.  Two implementations given the same named
   inputs, evaluation time, and store results return the same decision
   and reason code.  The store results are the atomic check-and-reserve
   result, when step 10 performs the store operation, and, when step 11
   marks a proof, the proof-mark result.
- **draft-gruszka-signed-evaluation-receipts-08** (new-draft, score 7, trust_infrastructure) [none]: [Signed Evaluation Receipts](https://datatracker.ietf.org/doc/draft-gruszka-signed-evaluation-receipts/) — This document defines a Signed Evaluation Receipt: one JSON object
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
- **draft-royal-osfl-federation-00** (new-draft, score 7, core_identity) [none]: [OSFL: Operating System Federation Layer Protocol](https://datatracker.ietf.org/doc/draft-royal-osfl-federation/) — This document defines the Operating System Federation Layer (OSFL)
   protocol, a mechanism for enrolling heterogeneous compute nodes into
   a sovereign compute mesh using Ed25519 challenge-response identity
   proof.  OSFL specifies the SOSG (Sovereign OS Genome) node descriptor
   format, the AFNP (Armored Formation Network Protocol) for four-phase
   capacity negotiation between nodes, the enrollment challenge-response
   procedure, a build-provenance ingestion pipeline, and durable task
   scheduling with lease TTLs and heartbeats.  The protocol is designed
   to operate without a centralized identity provider, without shared
   secrets, and in network-partitioned environments.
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
- **draft-farrel-dawn-terminology-09** (new-draft, score 6, agent_identity) [none]: [Terminology for the Discovery of Agents With Names (DAWN)](https://datatracker.ietf.org/doc/draft-farrel-dawn-terminology/) — The proliferation of distributed Artificial Intelligence (AI) systems
   and agents has created a need for interoperable mechanisms for
   components of AI systems to discover each other using a name-based
   index system.

   This document defines terminology for Discovery of Agents With Names
   (DAWN), focusing on the terms necessary to describe the discovery of
   information about AI systems and resources (e.g., AI agents).  The
   intention is that this common set of terms can be used by other
   documents related to DAWN and so achieve consistency of meaning
   across the space.

   Note that this document deliberately limits itself to defining terms
   that are directly in scope for DAWN.  Related terms are deliberately
   excluded.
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
- **draft-ietf-kitten-sasl-ht-03** (new-draft, score 6, core_identity) [kitten]: [The Hashed Token SASL Mechanism](https://datatracker.ietf.org/doc/draft-ietf-kitten-sasl-ht/) — This document specifies the Hashed Token (HT) family of Simple
   Authentication and Security Layer (SASL) mechanisms.  An HT mechanism
   allows a client that has authenticated before to quickly authenticate
   again.  The client and the server prove to each other that they
   possess a short-lived secret token, which the client obtained from
   the server earlier.  The authentication exchange takes a single round
   trip, because the client does not have to wait for a challenge from
   the server.  HT mechanisms provide hash agility, mutual
   authentication, support for channel binding, and the exchange of
   authenticated key/value pairs that relate to the authentication.
- **draft-ietf-privacypass-batched-tokens-12** (new-draft, score 6, privacy_security) [privacypass]: [Batched Token Issuance Protocol](https://datatracker.ietf.org/doc/draft-ietf-privacypass-batched-tokens/) — This document specifies two variants of the Privacy Pass issuance
   protocol that allow for batched issuance of tokens.  These allow
   Clients to request more than one token at a time and for Issuers to
   issue more than one token at a time.
- **draft-jones-outerprise-figure-eight-00** (new-draft, score 6, core_identity) [none]: [Outerprise Figure-Eight: Detached Cryptographic Transportation, Identity Continuity, and Authenticated Return Handoffs](https://datatracker.ietf.org/doc/draft-jones-outerprise-figure-eight/) — This document proposes a composition profile for detached digital
   cargo transportation and independently examinable return evidence.
   Two coupled workflows connect publication lineage and recipient
   examination through a scoped entity relationship, typed Merkle
   commitments, and a COSE signed checkpoint.  The profile distinguishes
   exact-byte transport, representation migration, offline independent
   verification, replay, conflict, and reconciliation.  Reported
   observations are scoped separately from untested end-to-end closure.
- **draft-le-comparing-derived-identifiers-03** (new-draft, score 6, authorization) [none]: [Principles for Comparing Independently Derived Identifiers](https://datatracker.ietf.org/doc/draft-le-comparing-derived-identifiers/) — Protocols and applications often compare independently derived
   identifiers, such as key thumbprints or content hashes, to test
   whether separately held inputs represent equivalent sources.  Source
   equivalence is an application property independent of any derivation
   algorithm.  Even when cryptographic primitives work as specified,
   lossy or divergent admission, mapping, derivation, or wire-carrier
   rules can split equivalent sources or merge non-equivalent ones, and
   finite output capacity can force false matches.  This Informational
   document presents architectural principles for such comparisons
   through a five-element comparison contract.  It clarifies what
   mismatch, match, and inconclusive outcomes establish -- including
   output-capacity and adversary-model bounds -- without defining any
   new format, algorithm, authorization policy, or conformance
   requirement.
- **draft-morrison-identity-pronouns-07** (new-draft, score 6, core_identity) [none]: [Identity Pronouns: A Client-Side Shorthand for ~handle References and the Rule That Keeps It Off the Wire](https://datatracker.ietf.org/doc/draft-morrison-identity-pronouns/) — A client that lets a person type a short reference such as ~org in
   place of a concrete ~handle has to replace the reference before
   anything is sent.  This document states the one rule a receiver can
   check, that a typed handle field in a payload crossing a trust
   boundary never carries such a reference, and describes the client-
   side resolution that makes the rule hold.  A reference of this kind
   is called a pronoun.  The document defines one pronoun, ~org, that
   resolves to the organisation bound to the caller's current session.
   Resolution is local to the client and uses no network exchange.  This
   Informational document describes a convention that no second party
   implements and makes no claim that the convention needs
   standardising.
- **draft-morrison-org-alter-threshold-signing-02** (new-draft, score 6, core_identity) [none]: [Threshold Signing for Organisational Identities](https://datatracker.ietf.org/doc/draft-morrison-org-alter-threshold-signing/) — This memo profiles the two-round threshold Schnorr signature scheme
   of RFC 9591 for the custody of the signing key of an organisational
   identity.  No single member or device of the organisation ever holds
   that key, and a quorum of the organisation's authorised members signs
   on its behalf.  The profile requires the FROST(Ed25519, SHA-512)
   ciphersuite.  Because that ciphersuite produces ordinary Ed25519
   signatures, no verifier needs to change and a key held this way is
   published, rotated and verified exactly as the DNS-based discovery
   memo "Discovery of Model Context Protocol Servers via DNS" already
   specifies.  The memo specifies a distributed key-generation ceremony
   in which the whole key never exists in one place, together with the
   record of who may sign and how many must agree.  It also specifies
   the request and assembly of a signature and the handling of member
   removal, share refresh and loss.  A signed custody statement tells a
   verifier that a published key is held under a threshold.  The memo is
   Informational.
- **draft-morrison-signed-commission-00** (new-draft, score 6, verifiable_claims) [none]: [Signed Commissions: Intent and Measures of Effectiveness Fixed Before Delivery and Read by Non-Parties](https://datatracker.ietf.org/doc/draft-morrison-signed-commission/) — This memo specifies the signed commission.  Before a work starts, the
   party commissioning it signs a statement of the intended outcome and
   the purpose, the population the work is for and the measures of
   effectiveness that will read whether that intent was delivered.  The
   signed statement is fixed by its digest.  Any later change is a
   declared amendment, signed by the commissioner and ordered, and it
   never rewrites a reading already made.  Observers who are not parties
   to the work sign readings that cite the digest of the commission
   version they read against.  A measure of effectiveness reads whether
   the commissioned intent was delivered, on time, to quality and to
   specification.  It also reads whether what was delivered keeps
   serving that intent for as long as it is meant to.  Whether the work
   was built or finished at all is never a measure, and a commission
   that carries one does not conform.  Commissions, amendments and
   readings are COSE-signed CBOR, carried as SCITT Signed Statements.
   The memo moves no payment, forms no contract, and scores no party.
- **draft-morrison-substrate-observation-06** (new-draft, score 6, core_identity) [none]: [Substrate-Observation as an Alternative to Envelope Coordination for Concurrent Sessions](https://datatracker.ietf.org/doc/draft-morrison-substrate-observation/) — This memo describes a coordination-protocol anti-pattern observed in
   cross-tool agentic systems and a substrate-observation alternative
   that does not require negotiating a wire format between heterogeneous
   concurrent sessions of an identity-bound principal.  The memo is
   Informational and proposes no protocol element for standardisation.
   It sets out what should not be standardised for this problem, and
   why, and identifies the existing substrate mechanisms that serve in
   its place.  Companion memos describe the identity primitives this
   memo presumes.  This memo is not offered for working-group adoption
   and is addressed to those designing coordination for agentic
   sessions.
- **draft-morrison-venue-log-02** (new-draft, score 6, trust_infrastructure) [none]: [Signed Posts in a Public Venue Log for Lists Written by People and Their Agents](https://datatracker.ietf.org/doc/draft-morrison-venue-log/) — A mailing list joins five things through email.  It moves messages
   and keeps the archive while showing who wrote a message, who it is
   for and who owes a reply.  This document moves the archive,
   authorship and addressing onto a public append-only log called a
   venue, where each post is a signed record.  A post an agent wrote
   names the agent, the person it acts for, and how much that person
   reviewed it.  The venue appends each post to its log and returns a
   receipt, and anyone can check a post against the venue's published
   root without asking the venue.  Positions and consensus calls are
   typed records in the same log.  A gateway carries posts out as email
   and brings email in as posts marked as arriving by email.  The log
   builds on the transparency service and receipts of the IETF supply
   chain integrity work, and on the ~handle tiers and the alter URI
   scheme.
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
- **draft-zhao-agent-verdict-record-03** (new-draft, score 6, trust_infrastructure) [none]: [Conformance Verdict Records for Agent Evidence Checks](https://datatracker.ietf.org/doc/draft-zhao-agent-verdict-record/) — A conformance report commonly records a verdict without recording
   what was examined to reach it.  When that happens, three different
   situations become indistinguishable in the record: a check ran and
   passed, a check ran and failed, and no check ran at all.  A reader
   cannot tell which one the record describes, and a report that cannot
   express "no verifier ran" cannot be distinguished from a report in
   which verification silently failed.

   This document defines a small record with two layers that are kept
   apart: an observation layer (what was examined, at which version,
   over which bytes) and a decision layer (the verdict).  It defines a
   four-value vocabulary for the observation layer, including two
   absence labels; five verdict values; nine processing rules, among
   them the requirement that a procedure ship at least one fixture that
   its own check reports as failing; and the rule that re-evaluation
   after expiry, supersession or downgrade produces a new record rather
   than an edit.  It does not define an envelope, a transparency
   service, or a wire protocol.
- **draft-choi-arpp-00** (new-draft, score 5, agent_identity) [none]: [The AI Reservation Proxy Protocol (ARPP)](https://datatracker.ietf.org/doc/draft-choi-arpp/) — A person may have several AI agents, from different makers, that know
   nothing of each other.  Each can make a reservation.  Together they
   can promise one person's time twice, or meet the same goal more than
   once, and a business that receives such a request cannot tell whether
   the person agreed to it.  This document describes the AI Reservation
   Proxy Protocol (ARPP): what an agent, a registry the person has
   chosen, the person's own device and a business exchange, so that one
   goal is met once, one time is promised once, and a business can check
   that the person approved.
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
- **draft-du-catalist-routing-considerations-03** (new-draft, score 5, agent_identity) [none]: [Routing Considerations in Agentic Network](https://datatracker.ietf.org/doc/draft-du-catalist-routing-considerations/) — As the development of the AI technology, an AI Agent would be able to
   do some tasks as an assistant to human beings.  During the task
   process, the Agent may need to connect to other Agents with different
   skills relative to the task.  The Agent to Agent communication is a
   new kind of traffic for Internet, and some new requirements for
   networking are proposed.  This document describes some routing
   considerations in the agentic network, especially for the cross-
   domain scenarios, in which the agentic network works as an overlay
   network above the IP network.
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
- **draft-hillier-coverage-attestation-01** (new-draft, score 5, trust_infrastructure) [none]: [The Coverage Attestation Profile (CAP-1)](https://datatracker.ietf.org/doc/draft-hillier-coverage-attestation/) — An examination report that says something was not found seldom says
   what was searched.  This document specifies the Coverage Attestation
   Profile (CAP-1), a JSON format that states what an examination
   examined, what it did not, and why.  Each population has a
   denominator with a declared basis, every unexamined unit is listed
   with a reason from a closed set, and a claim of absence names the
   population that bounds it.
- **draft-morrison-live-reference-resolution-05** (new-draft, score 5, trust_infrastructure) [none]: [Live Reference Resolution: A Result Shape for Values an Agent Reads and the Rules for Their Age and Integrity](https://datatracker.ietf.org/doc/draft-morrison-live-reference-resolution/) — An agent that answers from a copy of a value gives a wrong answer
   with no sign of error when the system that owns the value has since
   changed.  This memo describes the result an agent returns when it
   reads a value from its authority.  The result binds the value to the
   authority that answered, the subject the value concerns, a freshness
   indicator and a provenance type.  Where the value cannot be
   established, the result carries an explicit uncertainty state in its
   place and a costly act that depends on it is refused or escalated.

   Two kinds of authority need further rules.  A claim held in an
   append-only store can go out of date while the store still holds it.
   The memo derives a currency band of FRESH, AGING or STALE for such a
   claim at every read and never stores the band.  A store refuses a new
   claim that cites an observation that a later one has replaced.  A
   published artefact can be served with different content to people and
   to agents.  For that case the memo defines a digest record of the
   approved artefact, against which an agent checks each served copy.

   The memo is Informational and is offered for review as an Independent
   Submission.  One in-house implementation covers parts of it, with no
   second implementer yet.
- **draft-morrison-mcp-tool-surface-names-registry-05** (new-draft, score 5, adjacent_watchlist) [none]: [An IANA Registry for Model Context Protocol Tool Surface Names](https://datatracker.ietf.org/doc/draft-morrison-mcp-tool-surface-names-registry/) — Two Model Context Protocol (MCP) servers can offer a tool under the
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
- **draft-gravit-gevp-23** (new-draft, score 4, adjacent_watchlist) [none]: [Gravit Epistemic Verification Protocol (GEVP)](https://datatracker.ietf.org/doc/draft-gravit-gevp/) — The Gravit Epistemic Verification Protocol (GEVP) defines how signed
   evidence Records about an Artifact are screened, grouped by
   independent source and evaluated, so that a claim is never promoted
   beyond what independent evidence supports.  It specifies the
   Epistemic State Machine, the Record format and its signature, the
   meaning of the signed result of a Record, a verifier registry
   accepted under a threshold of root keys, a content-addressed Decision
   Record that anyone can reproduce, and optional signed receipts that
   let an auditor check a history of decisions offline.  An experimental
   extension lets a relying party reject any action taken under a
   mandate that its issuer has suspended or revoked, even while the
   agent's token is still valid, and lets both sides name the evidence
   profile a decision must meet.  If a suspension names a key
   compromise, only a key registered under the root keys after the
   suspension can lift it.  The origin of an Artifact can sign a
   statement of its content, time and schema, which makes the Artifact
   VALIDATED.  It maps these states to the evidence taxonomy of the
   Gravit Verifiable Epistemic Decision Standard (VEDS).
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
- **draft-zhao-point-in-time-verdicts-03** (new-draft, score 4, trust_infrastructure) [none]: [Point-in-Time Verdicts for Anchored Transparency Logs](https://datatracker.ietf.org/doc/draft-zhao-point-in-time-verdicts/) — A question of the form "was this entry in the log at time T" is often
   answered with whatever the log says now.  When the log's earliest
   anchor postdates T, that answer is not merely imprecise: it silently
   converts an upper bound into a claim about the past.  A verifier that
   reports "absent" for a T preceding the first anchor has asserted
   something the evidence cannot carry, and the assertion is
   indistinguishable, in the verdict, from a real exclusion.

   This document separates four outcomes for a point-in-time question:
   present at T, absent at T, held by a later anchor, and not evaluable.
   It states the conditions under which each may be returned, requires
   that the upper-bound outcome never be folded into presence or
   absence, and requires that an unauthenticated log head never support
   a verdict even when T follows an anchor.  Each requirement is paired
   with a test that a conforming implementation reports as failing when
   the requirement is removed, and the fold of the upper-bound outcome
   into absence is itself a required negative control.

## Adjacent / watchlist

- **draft-acee-lsr-ospfv3-deprecate-ah-03** (new-draft, score 3, core_identity) [none]: [Deprecation of the IPsec Authentication Header (AH) for OSPFv3 Authentication](https://datatracker.ietf.org/doc/draft-acee-lsr-ospfv3-deprecate-ah/) — RFC 4552 specifies the use of the IPsec Authentication Header (AH)
   and the Encapsulating Security Payload (ESP) to provide
   authentication and confidentiality for OSPFv3.  This document
   deprecates the use of AH for OSPFv3 and updates RFC 4552 accordingly.
   Operators are encouraged to use either ESP with NULL encryption, as
   specified in RFC 4552, or the OSPFv3 Authentication Trailer, as
   specified in RFC 7166.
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
- **draft-haynes-nfsv4-flexfiles-v2-chunks-00** (new-draft, score 3, adjacent_watchlist) [none]: [Chunk Substrate and Operations for the Flexible File Version 2 Layout Type](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-chunks/) — This document specifies the chunk substrate, consistency model, data
   operations, escrow operations, repair callback, and integrity
   mechanisms used by the Flexible File Version 2 Layout Type.  It is
   part of a family of specifications extending Parallel NFS (pNFS),
   which separates metadata management from data access.

   The consistency goal of the flexible file v2 layout is RAID
   consistency across the shards that make up an encoded stripe, not
   POSIX write ordering across arbitrary application writes.
- **draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00** (new-draft, score 3, core_identity) [none]: [Encoding Framework and Registry](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-encoding-registry/) — This document specifies an encoding identifier registry, common
   terminology, registration requirements, and comparisons of byte
   encodings.

About This Document

   This note is to be removed before publishing as an RFC.

   Status information for this document may be found at
   https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-
   encoding-registry/.

   Discussion of this document takes place on the Network File System
   Version 4 Working Group mailing list (mailto:nfsv4@ietf.org), which
   is archived at https://mailarchive.ietf.org/arch/browse/nfsv4/.
   Subscribe at https://www.ietf.org/mailman/listinfo/nfsv4/.

   Source for this draft and an issue tracker can be found at
   https://github.com/loghyr/flexfiles-v2-encoding-registry.

Note to Readers

   This is an individual submission and does not reflect Working Group
   consensus.  Source and discussion information appear above.
- **draft-ietf-ccamp-flexigrid-yang-20** (new-draft, score 3, adjacent_watchlist) [ccamp]: [A YANG Data Model for Flexi-Grid Optical Networks](https://datatracker.ietf.org/doc/draft-ietf-ccamp-flexigrid-yang/) — This document defines a YANG module for managing flexi-grid optical
   networks.  The model defined in this document describes the traffic
   engineering topology of a flexi-grid network.  It is based on and
   augments existing YANG models that describe network and traffic
   engineering topologies.
- **draft-ietf-dtn-bpsec-cose-23** (new-draft, score 3, verifiable_claims) [dtn]: [Bundle Protocol Security (BPSec) COSE Context](https://datatracker.ietf.org/doc/draft-ietf-dtn-bpsec-cose/) — This document defines a security context suitable for using CBOR
   Object Signing and Encryption (COSE) algorithms within Bundle
   Protocol Security (BPSec) integrity and confidentiality blocks.  A
   profile for COSE, organized by algorithm families, and for public key
   certificates are included for BPSec interoperation.

   This document updates RFC 9172 by providing Concise Data Definition
   Language (CDDL) rules for extensible security block content.
- **draft-ietf-grow-yang-bgp-communities-11** (new-draft, score 3, adjacent_watchlist) [grow]: [A YANG Data Model for BGP Communities](https://datatracker.ietf.org/doc/draft-ietf-grow-yang-bgp-communities/) — This document defines a YANG data model for the structured
   specification of BGP communities.  The model provides operators with
   a way to publish their locally defined BGP communities in a
   standardized format.

   Two YANG modules are defined in this document.  The first is designed
   for stand-alone usage.  The second is used to augment the "ietf-bgp"
   YANG module[I-D.ietf-idr-bgp-model] with BGP community annotations.

   Additionally, this document provides an optional discovery mechanism
   based on publishing of community definition locations through the
   Resource Public Key Infrastructure (RPKI).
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
- **draft-ietf-sidrops-8210bis-32** (new-draft, score 3, authorization) [sidrops]: [The Resource Public Key Infrastructure (RPKI) to Router Protocol, Version 2](https://datatracker.ietf.org/doc/draft-ietf-sidrops-8210bis/) — In order to validate the origin Autonomous Systems (ASes) and
   Autonomous System relationships behind BGP announcements, routers
   need a simple but reliable mechanism to receive Resource Public Key
   Infrastructure (RPKI, RFC 6480) prefix origin data, Router Keys, and
   Autonomous System Provider Authorization (ASPA) data from a trusted
   cache.  This document specifies a protocol to deliver them.

   This document describes version 2 of the RPKI-to-Router protocol.
   RFC 6810 describes version 0 while RFC 8210 describes version 1.
   This document updates RFC 6810 and RFC 8210.
- **draft-ietf-sidrops-rtr-yang-16** (new-draft, score 3, adjacent_watchlist) [sidrops]: [A YANG Data Model for Resource Public Key Infrastructure (RPKI) to Router Protocol](https://datatracker.ietf.org/doc/draft-ietf-sidrops-rtr-yang/) — This document specifies a YANG data model for managing Resource
   Public Key Infrastructure (RPKI) to Router (RTR) protocol.
- **draft-kornai-clawmarc-01** (new-draft, score 3, adjacent_watchlist) [none]: [The clawmarc Catalog Card Format](https://datatracker.ietf.org/doc/draft-kornai-clawmarc/) — This document specifies clawmarc, a fixed-size, 4096-byte catalog
   card for describing digital artefacts in content-addressed and
   replicated catalogs.  A clawmarc card binds to the bytes of an
   artefact, carries compact human-readable descriptive text and an
   optional machine-readable search payload, records retrieval hints,
   and is signed by its issuer.  The format is intended to improve
   interoperability among independent catalog producers and consumers
   without requiring any particular storage backend, catalog governance
   model, or search engine.  This document is an Independent Stream
   Informational specification; it does not represent IETF consensus and
   does not define an Internet standard.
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
- **draft-morrison-projection-receipt-01** (new-draft, score 3, verifiable_claims) [none]: [The Projection Receipt: Binding an Executed Copy of a Document to the Projection Its Parties Agreed](https://datatracker.ietf.org/doc/draft-morrison-projection-receipt/) — This document specifies the projection receipt, a CBOR object signed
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
- **draft-richter-webtransport-websocket-07** (new-draft, score 3, adjacent_watchlist) [none]: [WebTransport over WebSocket](https://datatracker.ietf.org/doc/draft-richter-webtransport-websocket/) — WebTransport [OVERVIEW], a protocol framework within the Web security
   model, empowers Web clients to initiate secure multiplexed transport
   for low-level client-server interactions with remote servers.  This
   document outlines a protocol, based on WebSocket [WEBSOCKET],
   offering WebTransport capabilities similar to the HTTP/2 variant
   [WEBTRANSPORT-H2].  It serves as an alternative when UDP-based
   protocols are inaccessible, and the client environment exclusively
   supports WebSocket [WEBSOCKET].
- **draft-romanko-promptto-00** (new-draft, score 3, core_identity) [none]: [The promptto URI Scheme](https://datatracker.ietf.org/doc/draft-romanko-promptto/) — This document defines the "promptto" Uniform Resource Identifier
   (URI) scheme for opening an editable prompt in an assistant chosen by
   the user.  The URI carries the complete text so a handler can compose
   the draft offline.  Opening the URI neither submits the prompt nor
   authorizes the assistant to act on it.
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
- **draft-huang-ainetops-dns-discovery-workflows-00** (new-draft, score 2, ignored_after_review) [none]: [Using DNS Discovery and A2A in Network Management Workflows](https://datatracker.ietf.org/doc/draft-huang-ainetops-dns-discovery-workflows/) — This document describes how an A2A client discovers a network
   management agent when the agent's DNS name is already known.  The
   client uses DNS to locate the service, retrieves its Agent Card over
   HTTPS, and verifies the selected skill interface before delegating a
   task.  The document describes how a client handles changes to
   advertised endpoints and reports implementation experience.  No
   separate registration service is required.
- **draft-lencse-bpm-multiple-ip-addresses-00** (new-draft, score 2, ignored_after_review) [none]: [Recommendations for using Multiple IP Addresses in Benchmarking Tests](https://datatracker.ietf.org/doc/draft-lencse-bpm-multiple-ip-addresses/) — RFC 2544 has defined a benchmarking methodology for network
   interconnect devices.  Its test frame format contained fixed IP
   addresses and fixed port numbers.  RFC 4814 introduced pseudorandom
   port numbers but used a single source and destination IP address pair
   when testing with a single destination network.  This limitation may
   cause an issue when the device under test uses the Receive-Side
   Scaling (RSS) mechanism in the packet processing flow.  RSS has two
   implementations: the first only includes the IP addresses, whereas
   the second also includes the port numbers in the tuple used for
   hashing.  Benchmarking tests that use a single IP address pair and
   RFC 4814 pseudorandom port numbers are biased against the first type
   of RSS implementation because traffic is not distributed among the
   processing elements.  This document recommends the usage of
   pseudorandom IP addresses in a similar manner as RFC 4814 did with
   the port numbers.

   If accepted, this document updates all affected RFCs, including RFC
   2544, RFC 4814, RFC 5180, RFC 8219.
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
- **draft-morrison-acts-for-blind-02** (new-draft, score 2, ignored_after_review) [none]: [Blind Passes for Acts-For: Agent Sign-In the Issuer Cannot Link](https://datatracker.ietf.org/doc/draft-morrison-acts-for-blind/) — Acts-For lets an agent sign in at a website for a person, with a
   short-lived pass from an issuer that names the person by a number
   unique to that website.  Because the issuer computes that number and
   issues each pass for a named website, it can link every sign-in.
   This document defines a second pass for Acts-For, the blind pass.
   Hash functions, lattice and hash-based signatures and a lattice key
   encapsulation make it post-quantum throughout.  Only the person holds
   the secret that makes her per-site numbers, on her own device.  The
   issuer approves a grant's terms and places a hiding commitment to it
   in a signed tree each hour, without learning which websites it covers
   or which commitment is whose.  A website checks the device's ticket,
   a zero-knowledge proof over that tree made for that website, without
   calling the issuer.  Websites that collude with the issuer cannot
   link the person's visits across websites by any field of the protocol
   beyond a limit tier, bands and policy that a published number of
   enrolled persons share, now or with a quantum computer later while
   ML-KEM holds.  Which person an act was for can still be answered.
   Two parties open one act, either the person with one resolution
   authority or two or more resolution authorities under a recorded
   legal instrument.  Only then can the issuer map the opened value to
   the person.  Every opening is logged first in a public log.
- **draft-morrison-command-authority-long-delay-02** (new-draft, score 2, ignored_after_review) [none]: [Command Authority Across Long Delay and Intermittent Contact](https://datatracker.ietf.org/doc/draft-morrison-command-authority-long-delay/) — An enforcement point that checks agent-originated commands offline
   can be out of contact with the party that issues authority for
   anything from about 2.6 seconds to about two weeks, and learns of no
   revocation in that time.  This document profiles the Command
   Authority Envelope of the operational-technology command authority
   profile for that case.  The enforcement point decides from a signed
   revocation status and a monotonic counter that the status has gone
   silent past a declared budget, and two implementations have to decide
   it alike.  They also have to agree on what a grant written in advance
   permits during that silence.  This document calls such a grant a
   contingency grant.  The profile adds one grant field and one declared
   bound, a second revocation latency budget for the grants that field
   marks.  It also states how expiry and maximum age are checked against
   a declared clock uncertainty and in what direction an unknown
   revocation check fails for each action class.  A human approval
   signed before a command departs stays bound to one action.  An action
   of the highest risk class is refused wherever a challenge from the
   enforcement point cannot be answered in time.
- **draft-morrison-compute-location-gate-08** (new-draft, score 2, ignored_after_review) [none]: [How a Claim About a Person Was Reached, and Where It May Be Worked Out](https://datatracker.ietf.org/doc/draft-morrison-compute-location-gate/) — When one system tells another something about a person, the receiver
   usually learns the statement and nothing about how it was reached.
   This memo defines fields that travel with such a claim and say whom
   it is about and who makes it.  They also say how it is known and
   where it was worked out, when it was true and whether the person
   released the signal behind it.  An inference drawn by observing one
   person stays on that person's device unless the person releases its
   conclusion.  Before an inference runs, a client can ask a service
   whether it may run there, and the service accepts the request or
   refuses it with a typed reason.  Source entries carry the consent and
   context limits of each contributing stream.  The Morning Brief, a
   signed payload with a short lifetime, carries claims from one party
   to another.  The memo specifies no proof that a service computed
   where it says it did.
- **draft-morrison-relay-storage-authorisation-03** (new-draft, score 2, ignored_after_review) [none]: [Relay Storage Allowances That Expire at a Planned Contact](https://datatracker.ietf.org/doc/draft-morrison-relay-storage-authorisation/) — The use case and requirements document for IP in deep space asks that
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
- **draft-tice-refund-turns-00** (new-draft, score 2, ignored_after_review) [none]: [Declaring the Number of Agent Turns Required to Obtain a Refund](https://datatracker.ietf.org/doc/draft-tice-refund-turns/) — Some retail businesses grant a refund only after a dissatisfied
   customer has declined one or more lesser offers.  When the customer
   is represented by a software agent, each message from the agent and
   the reply to it is one turn of a conversation.  This document defines
   a JSON declaration in which a business states how many turns its
   refund procedure takes and what each turn is expected to produce.  A
   client agent can then estimate the work before it starts.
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
- **draft-zhao-agent-evidence-profile-05** (new-draft, score 2, ignored_after_review) [none]: [An Evidence Profile for Agent Verification Packages](https://datatracker.ietf.org/doc/draft-zhao-agent-evidence-profile/) — Evidence about agent behaviour arrives as a directory of files and a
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
- **draft-zhao-lifecycle-closure-records-03** (new-draft, score 2, ignored_after_review) [none]: [Recording Lifecycle Events, Responses and Closure for Agent Evidence](https://datatracker.ietf.org/doc/draft-zhao-lifecycle-closure-records/) — An evidence trail that grows a record for every event is not tracking
   responsibility; it is logging traffic.  Two failures follow from that
   habit.  First, an event that changes no finding and no applicable
   decision still produces an artifact, so the record count measures
   activity rather than accountability.  Second, when an intervention
   does occur, the presence of a changed state is read as proof that the
   intervention executed and was verified, which is a different question
   with a different answer.

   This document defines how lifecycle events, responses and closure are
   recorded so that three layers stay separately identifiable: the
   technical finding, the decision taken under an applicable policy, and
   the organizational response.  It states when a response record may be
   minted and what must witness it, how two kinds of response are
   distinguished by what they reference, what three items closure
   requires, and how independence of the layers can be tested rather
   than asserted.
- **draft-zhao-scitt-state-comparison-binding-03** (new-draft, score 2, ignored_after_review) [none]: [State-Comparison Binding for Agent Action Records](https://datatracker.ietf.org/doc/draft-zhao-scitt-state-comparison-binding/) — Records of agent action increasingly carry a state commitment: the
   revision of the controlled procedure under which an action was taken.
   That commitment is anchored at the time of the action, which leaves a
   question that arises later, in audit.  Between production and
   verification the controlled state may have moved, and a verifier
   holding only the record cannot distinguish "the state never moved"
   from "the state moved and nobody looked".

   This document defines a compared_state member that names, inside the
   digest-covered payload, which state a check was measured against,
   together with four processing rules and a vector mapping.  Revision
   -01 added a section on the relationship between this present-state
   comparison and point-in-time questions about the same log, so that a
   bound is not mistaken for an answer.  Revision -02 corrects the
   citations of three companion drafts, which were carried with wrong
   author initials and paraphrased titles, and adds cross-references to
   the four documents in the same series.
- **draft-borror-nntp3-federation-07** (new-draft, score 1, core_identity) [none]: [NNTP 3.0 Public Federation](https://datatracker.ietf.org/doc/draft-borror-nntp3-federation/) — This document specifies an optional protocol for independent news
   servers to serve the same threaded discussion.  Each operator
   controls local accounts, moderation, and storage.  Only public
   servers can participate.  They exchange signed articles and files
   over mutually authenticated TLS.  The experiment tests recovery after
   a partition, relay through different paths and independent moderation
   without sharing credentials or personal reading history.
- **draft-dave-nmop-ai-bgp-incident-experiment-00** (new-draft, score 1, ignored_after_review) [none]: [An Operational Experiment on Schema-Grounded AI Triage for BGP and Multi-Source Telemetry Incidents](https://datatracker.ietf.org/doc/draft-dave-nmop-ai-bgp-incident-experiment/) — This document describes a read-only operational experiment under the
   Network Management Operations (NMOP) working group charter to
   evaluate whether current NMOP YANG data models provide sufficient
   metadata for automated Border Gateway Protocol (BGP) and multi-source
   telemetry incident triage.  The experiment exercises the telemetry
   message envelope (ietf-telemetry-message), BGP Monitoring Protocol
   (BMP) YANG mappings (ietf-bmp-message), anomaly semantics and
   lifecycle models (ietf-network-anomaly-symptom and ietf-relevant-
   state), and incident management models (ietf-incident and candidate
   augmentations in ietf-incident-diagnosis) over synthetic message-
   broker replay streams.  This document does not define Artificial
   Intelligence (AI) agent architectures, frameworks, or agent-to-agent
   protocols.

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
- **draft-devault-bare-16** (new-draft, score 0, ignored_after_review) [none]: [Binary Application Record Encoding (BARE)](https://datatracker.ietf.org/doc/draft-devault-bare/) — The Binary Application Record Encoding (BARE) is a data format used
   to represent application records for storage or transmission between
   programs.  BARE messages are concise and have a well-defined schema,
   and implementations may be simple and broadly compatible.  A schema
   language is also provided to express message schemas out-of-band.

Comments

   Comments are solicited and should be addressed to the mailing list at
   ~sircmpwn/public-inbox@lists.sr.ht and/or the author(s).
- **draft-dkg-openpgp-compat-2026-02** (new-draft, score 0, ignored_after_review) [none]: [Compatibility Profile 2026 for OpenPGP Certificates](https://datatracker.ietf.org/doc/draft-dkg-openpgp-compat-2026/) — This document describes the "Compat 2026" OpenPGP certificate
   profile.  At the end of 2026, significant doubts arose about the
   expected strength of some OpenPGP public key algorithms, in
   particular 256-bit elliptic curves.  This profile is intended for use
   in environments that need widespread compatibility with peers who
   have not updated their tooling, but want a stronger security margin
   than 256-bit elliptic curves.

   For those without these strong backward compatibility needs, use
   RFC9980.  For backward compatibility, this document recommends using
   OpenPGP version 4 keys with the NIST P-384 elliptic curve, with an
   additional post-quantum/traditional hybrid (PQ/T) encryption-capable
   key that can be used by peers who have updated already.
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
- **draft-haynes-nfsv4-flexfiles-v2-10** (new-draft, score 0, ignored_after_review) [nfsv4]: [Parallel NFS (pNFS) Flexible File Layout Version 2](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2/) — This document specifies the Flexible File Version 2 Layout Type,
   device addressing, coupling, and layout lifecycle.  It is part of a
   family of specifications extending Parallel NFS (pNFS), which
   separates metadata management from data access.

   The consistency goal of the flexible file v2 layout is RAID
   consistency across the shards that make up an encoded stripe, not
   POSIX write ordering across arbitrary application writes.

About This Document

   This note is to be removed before publishing as an RFC.

   Status information for this document may be found at
   https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2/.

   Discussion of this document takes place on the Network File System
   Version 4 Working Group mailing list (mailto:nfsv4@ietf.org), which
   is archived at https://mailarchive.ietf.org/arch/browse/nfsv4/.
   Subscribe at https://www.ietf.org/mailman/listinfo/nfsv4/.

   Source for this draft and an issue tracker can be found at
   https://github.com/ietf-wg-nfsv4/flexfiles-v2.

Note to Readers

   This is an individual submission and does not reflect Working Group
   consensus.  Source and discussion information appear above.
- **draft-haynes-nfsv4-flexfiles-v2-delta-writes-01** (new-draft, score 0, ignored_after_review) [none]: [Delta-Write Extension for the Flexible File Version 2 Layout Type](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-delta-writes/) — The Flexible File Version 2 layout type for Parallel NFS (pNFS)
   defines a chunk-oriented data-server protocol in which every write is
   a full-chunk payload.  For workloads that make small edits to files
   protected by an XOR-based erasure encoding, this forces client-side
   stripe fetch, re-encode, and transmit on every edit, with wire
   amplification of three to four orders of magnitude per byte edited.
   This document defines an optional extension, CHUNK_XOR_DELTA, that
   lets a client transmit a per-projection XOR delta directly to each
   data server holding a projection of the affected stripe; the data
   server applies the delta locally.  The extension is restricted to
   XOR-linear systematic encodings and XOR-affine checksums, using the
   existing chunk state machine with no new commit protocol.
- **draft-haynes-nfsv4-flexfiles-v2-linux-md-raid-00** (new-draft, score 0, ignored_after_review) [none]: [Linux md RAID Encoding](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-linux-md-raid/) — This document specifies the Linux md RAID encoding on byte blocks.

About This Document

   This note is to be removed before publishing as an RFC.

   Status information for this document may be found at
   https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-
   linux-md-raid/.

   Discussion of this document takes place on the Network File System
   Version 4 Working Group mailing list (mailto:nfsv4@ietf.org), which
   is archived at https://mailarchive.ietf.org/arch/browse/nfsv4/.
   Subscribe at https://www.ietf.org/mailman/listinfo/nfsv4/.

   Source for this draft and an issue tracker can be found at
   https://github.com/loghyr/flexfiles-v2-linux-md-raid.

Note to Readers

   This is an individual submission and does not reflect Working Group
   consensus.  Source and discussion information appear above.
- **draft-haynes-nfsv4-flexfiles-v2-mojette-00** (new-draft, score 0, ignored_after_review) [none]: [Mojette Transform Encodings](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-mojette/) — This document specifies the systematic and non-systematic Mojette
   Transform encodings on byte blocks.

About This Document

   This note is to be removed before publishing as an RFC.

   Status information for this document may be found at
   https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-
   v2-mojette/.

   Discussion of this document takes place on the Network File System
   Version 4 Working Group mailing list (mailto:nfsv4@ietf.org), which
   is archived at https://mailarchive.ietf.org/arch/browse/nfsv4/.
   Subscribe at https://www.ietf.org/mailman/listinfo/nfsv4/.

   Source for this draft and an issue tracker can be found at
   https://github.com/loghyr/flexfiles-v2-mojette.

Note to Readers

   This is an individual submission and does not reflect Working Group
   consensus.  Source and discussion information appear above.
- **draft-haynes-nfsv4-flexfiles-v2-passthrough-00** (new-draft, score 0, ignored_after_review) [none]: [PASSTHROUGH Encoding](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-passthrough/) — This document specifies the PASSTHROUGH encoding on byte blocks.

About This Document

   This note is to be removed before publishing as an RFC.

   Status information for this document may be found at
   https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-
   v2-passthrough/.

   Discussion of this document takes place on the Network File System
   Version 4 Working Group mailing list (mailto:nfsv4@ietf.org), which
   is archived at https://mailarchive.ietf.org/arch/browse/nfsv4/.
   Subscribe at https://www.ietf.org/mailman/listinfo/nfsv4/.

   Source for this draft and an issue tracker can be found at
   https://github.com/loghyr/flexfiles-v2-passthrough.

Note to Readers

   This is an individual submission and does not reflect Working Group
   consensus.  Source and discussion information appear above.
- **draft-haynes-nfsv4-flexfiles-v2-proxy-server-05** (new-draft, score 0, ignored_after_review) [nfsv4]: [Proxy-Driven Server for Flexible Files Version 2](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-proxy-server/) — Parallel NFS (pNFS) with the Flexible Files Version 2 layout type
   supports client-side erasure coding and per-chunk repair between
   clients and data servers.  This document extends that architecture
   with a proxy server role: a registered peer of the metadata server
   that polls the metadata server for work assignments and carries them
   out -- moving a file from one layout to another, reconstructing a
   whole file from surviving shards, or translating between encodings
   for clients that cannot participate in the file's native encoding
   (including NFSv3 clients).  All proxy-server-to-metadata-server
   coordination is fore-channel: the metadata server returns work
   assignments inline in the response to a proxy-server-initiated
   PROXY_PROGRESS poll, and the proxy server reports completion via a
   fore-channel PROXY_DONE.  No callback operations are required for the
   proxy server protocol.
- **draft-haynes-nfsv4-flexfiles-v2-replicated-00** (new-draft, score 0, ignored_after_review) [none]: [REPLICATED Encoding](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-replicated/) — This document specifies the REPLICATED encoding on byte blocks.

About This Document

   This note is to be removed before publishing as an RFC.

   Status information for this document may be found at
   https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-
   v2-replicated/.

   Discussion of this document takes place on the Network File System
   Version 4 Working Group mailing list (mailto:nfsv4@ietf.org), which
   is archived at https://mailarchive.ietf.org/arch/browse/nfsv4/.
   Subscribe at https://www.ietf.org/mailman/listinfo/nfsv4/.

   Source for this draft and an issue tracker can be found at
   https://github.com/loghyr/flexfiles-v2-replicated.

Note to Readers

   This is an individual submission and does not reflect Working Group
   consensus.  Source and discussion information appear above.
- **draft-haynes-nfsv4-flexfiles-v2-requirements-00** (new-draft, score 0, ignored_after_review) [none]: [Requirements and Rationale for the Flexible File Version 2 Layout Type](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-requirements/) — This document records the requirements, motivation, use cases, and
   design rationale for the Flexible File Version 2 Layout Type family.
   It is part of a family of specifications extending Parallel NFS
   (pNFS), which separates metadata management from data access.

   The consistency goal of the flexible file v2 layout is RAID
   consistency across the shards that make up an encoded stripe, not
   POSIX write ordering across arbitrary application writes.
- **draft-haynes-nfsv4-flexfiles-v2-rs-vandermonde-00** (new-draft, score 0, ignored_after_review) [none]: [Reed-Solomon Vandermonde Encoding](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-rs-vandermonde/) — This document specifies the Reed-Solomon Vandermonde encoding on byte
   blocks.

About This Document

   This note is to be removed before publishing as an RFC.

   Status information for this document may be found at
   https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-rs-
   vandermonde/.

   Discussion of this document takes place on the Network File System
   Version 4 Working Group mailing list (mailto:nfsv4@ietf.org), which
   is archived at https://mailarchive.ietf.org/arch/browse/nfsv4/.
   Subscribe at https://www.ietf.org/mailman/listinfo/nfsv4/.

   Source for this draft and an issue tracker can be found at
   https://github.com/loghyr/flexfiles-v2-rs-vandermonde.

Note to Readers

   This is an individual submission and does not reflect Working Group
   consensus.  Source and discussion information appear above.
- **draft-haynes-nfsv4-flexfiles-v2-xor-parity-00** (new-draft, score 0, ignored_after_review) [none]: [XOR Parity Encoding](https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-xor-parity/) — This document specifies the exclusive OR (XOR) parity encoding on
   byte blocks.

About This Document

   This note is to be removed before publishing as an RFC.

   Status information for this document may be found at
   https://datatracker.ietf.org/doc/draft-haynes-nfsv4-flexfiles-v2-xor-
   parity/.

   Discussion of this document takes place on the Network File System
   Version 4 Working Group mailing list (mailto:nfsv4@ietf.org), which
   is archived at https://mailarchive.ietf.org/arch/browse/nfsv4/.
   Subscribe at https://www.ietf.org/mailman/listinfo/nfsv4/.

   Source for this draft and an issue tracker can be found at
   https://github.com/loghyr/flexfiles-v2-xor-parity.

Note to Readers

   This is an individual submission and does not reflect Working Group
   consensus.  Source and discussion information appear above.
- **draft-he-idr-bgp-flowspec-ifit-05** (new-draft, score 0, ignored_after_review) [idr]: [BGP Extensions to Enable BGP FlowSpec based IFIT](https://datatracker.ietf.org/doc/draft-he-idr-bgp-flowspec-ifit/) — Border Gateway Protocol (BGP) Flow Specification (FlowSpec) is an
   extension to BGP that supports the dissemination of traffic flow
   specifications and resulting actions to be taken on packets in a
   specified flow.  In-situ Flow Information Telemetry (IFIT) denotes a
   family of flow-oriented on-path telemetry techniques, which can
   provide high-precision flow insight and real-time network issue
   notification.  This document defines BGP extensions to distribute BGP
   FlowSpec based traffic filtering carrying IFIT information.
   Therefore, IFIT behavior can be automatically applied to the matched
   flow to capture real-time network dynamics.
- **draft-hong-ipsecme-aria-esp-00** (new-draft, score 0, ignored_after_review) [none]: [The Use of the ARIA Cipher Algorithm in IPsec ESP](https://datatracker.ietf.org/doc/draft-hong-ipsecme-aria-esp/) — This document specifies the use of the ARIA block cipher algorithm in
   Cipher Block Chaining (CBC), Counter (CTR), and Galois/Counter Mode
   (GCM) with IPsec Encapsulating Security Payload (ESP).  It also
   defines the conventions for negotiating these algorithms using the
   Internet Key Exchange Protocol Version 2 (IKEv2).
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
- **draft-ietf-6man-enhanced-vpn-vtn-id-24** (new-draft, score 0, ignored_after_review) [6man]: [Carrying Network Attribute Context Information in IPv6 Extension Headers and its Applicability to Network Resource Partitions](https://datatracker.ietf.org/doc/draft-ietf-6man-enhanced-vpn-vtn-id/) — This document specifies a new IPv6 Hop-by-Hop option to carry Network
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
- **draft-ietf-bess-evpn-l3mh-proto-03** (new-draft, score 0, ignored_after_review) [bess]: [EVPN multi-homing support for L3 services](https://datatracker.ietf.org/doc/draft-ietf-bess-evpn-l3mh-proto/) — This document describes the use of EVPN Ethernet Segment Link
   Aggregation Groups (ES-LAGs) to provide all-active and port-active
   redundancy for Layer 3 services.  The solution synchronizes ARP/ND
   and multicast state between redundant PEs without requiring Layer 2
   constructs or proprietary Inter-Chassis Communication protocols.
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
- **draft-ietf-core-attacks-on-coap-08** (new-draft, score 0, ignored_after_review) [core]: [Attacks on the Constrained Application Protocol (CoAP)](https://datatracker.ietf.org/doc/draft-ietf-core-attacks-on-coap/) — Securely retrieving information from sensors and securely controlling
   actuators are key requirements for Constrained Application Protocol
   (CoAP) deployments.  To that end, a security protocol (e.g., DTLS,
   TLS, or OSCORE) can be enabled to ensure secure CoAP operation,
   including protection against many attacks.  This document identifies
   a set of known CoAP attacks and shows that simply using CoAP with a
   security protocol is not always enough for secure operation.  Several
   of the identified attacks can be mitigated with a security protocol
   providing confidentiality and integrity combined with the solutions
   specified in RFC 9175.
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
- **draft-ietf-dnsop-internal-tld-00** (new-draft, score 0, ignored_after_review) [dnsop]: [A Top-level Domain for Private Use](https://datatracker.ietf.org/doc/draft-ietf-dnsop-internal-tld/) — This document describes the "internal" top-level domain for use in
   private applications.
- **draft-ietf-ecrit-lost-planned-changes-20** (new-draft, score 0, ignored_after_review) [ecrit]: [Validation of Locations Around a Planned Change](https://datatracker.ietf.org/doc/draft-ietf-ecrit-lost-planned-changes/) — This document defines an extension to the Location to Service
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
- **draft-ietf-idr-flowspec-nvo3-26** (new-draft, score 0, ignored_after_review) [idr]: [BGP Dissemination of Flow Specification Rules for Tunneled Traffic](https://datatracker.ietf.org/doc/draft-ietf-idr-flowspec-nvo3/) — This draft specifies a Border Gateway Protocol (BGP) Network Layer
   Reachability Information (NLRI) encoding format for flow
   specifications (RFC 8955) that can match on a variety of tunneled
   traffic.  In addition, flow specification components are specified
   for certain tunneling header fields.
- **draft-ietf-ipsecme-ikev2-reliable-transport-10** (new-draft, score 0, ignored_after_review) [ipsecme]: [Separate Transports for IKE and ESP](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-reliable-transport/) — The Internet Key Exchange protocol version 2 (IKEv2) can operate
   either over unreliable (UDP) transport or over reliable (TCP)
   transport.  If TCP is used, then IPsec tunnels created by IKEv2 also
   use TCP.  This document specifies how to decouple IKEv2 and IPsec
   transports so that IKEv2 can operate over TCP, while IPsec tunnels
   use unreliable transport.  This feature allows IKEv2 to effectively
   exchange large blobs of data (e.g., when post-quantum algorithms are
   employed) while avoiding performance problems that arise when IPsec
   uses TCP.  This document updates RFC 9329.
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
- **draft-ietf-mls-pq-ciphersuites-09** (new-draft, score 0, ignored_after_review) [mls]: [ML-KEM and Hybrid Cipher Suites for Messaging Layer Security (MLS)](https://datatracker.ietf.org/doc/draft-ietf-mls-pq-ciphersuites/) — This specification registers new cipher suites for Messaging Layer
   Security (MLS) based on "post-quantum" algorithms, which are intended
   to be resilient to attack by quantum computers.  These cipher suites
   are constructed using the new Module-Lattice-Based Key-Encapsulation
   Mechanism (ML-KEM), optionally in combination with traditional
   elliptic curve Key Encapsulation Mechanisms (KEM), together with
   appropriate authenticated encryption, hash, and signature algorithms.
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
- **draft-ietf-opsawg-ipfix-gpon-gem-07** (new-draft, score 0, ignored_after_review) [opsawg]: [Export of Gigabit Passive Optical Network Encapsulation Method in IP Flow Information Export (IPFIX)](https://datatracker.ietf.org/doc/draft-ietf-opsawg-ipfix-gpon-gem/) — This document introduces new IP Flow Information Export (IPFIX)
   Information Elements to identify G-PON Encapsulation Method (GEM) and
   10G/Higher-Speed PON Encapsulation Method (XGEM) entities observed on
   Passive Optical Network (PON) interfaces.
- **draft-ietf-pce-entropy-label-position-16** (new-draft, score 0, ignored_after_review) [pce]: [Path Computation Element Communication Protocol (PCEP) Extension for SR-MPLS Entropy Label Positions](https://datatracker.ietf.org/doc/draft-ietf-pce-entropy-label-position/) — The Entropy label (EL) can be used in the SR-MPLS data plane to
   improve load-balancing and multiple Entropy Label Indicator (ELI)/EL
   pairs may be inserted in the SR-MPLS label stack as specified in
   RFC8662.

   This document defines a set of extensions for Path Computation
   Element Communication Protocol (PCEP) to indicate where in the label
   stack the ELI/EL pairs should be inserted in SR-MPLS network - the
   Entropy Label Positions (ELP).
- **draft-ietf-pce-pcep-ls-08** (new-draft, score 0, ignored_after_review) [pce]: [PCEP extensions for Distribution of Link-State and TE Information](https://datatracker.ietf.org/doc/draft-ietf-pce-pcep-ls/) — In order to compute and provide optimal paths, Path Computation
   Elements (PCEs) require an accurate and timely Traffic Engineering
   Database (TED).  Traditionally, this TED has been obtained from a
   link state (LS) routing protocol supporting the traffic engineering
   extensions.

   This document extends the Path Computation Element Communication
   Protocol (PCEP) with Link-State and TE Information as an experimental
   extension to allow gathering more deployment and implementation
   feedback on the use of PCEP in this way.
- **draft-ietf-regext-epp-https-07** (new-draft, score 0, ignored_after_review) [regext]: [Extensible Provisioning Protocol (EPP) Transport over HTTPS](https://datatracker.ietf.org/doc/draft-ietf-regext-epp-https/) — This document defines a mapping of the Extensible Provisioning
   Protocol (EPP) onto HTTP over TLS (HTTPS).
- **draft-ietf-sshm-composite-sigs-04** (new-draft, score 0, ignored_after_review) [sshm]: [Post-Quantum Composite Signatures in SSH](https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/) — This document specifies the integration of two composite post-quantum
   signature schemes into the Secure Shell (SSH) protocol.  These
   schemes combine the post-quantum Module-Lattice Digital Signature
   Algorithm (ML-DSA) with Elliptic Curve signature algorithms (Ed25519
   and ECDSA, respectively) to provide security against both quantum and
   classical adversaries.

Note

   This note is to be removed before publishing as an RFC.

   In the IANA considerations section, please replace "thisRFC" with
   "RFC" and the assigned number, when known.
- **draft-jabley-dnsop-bundle-query-00** (new-draft, score 0, ignored_after_review) [none]: [The BUNDLE Pseudo Query Type](https://datatracker.ietf.org/doc/draft-jabley-dnsop-bundle-query/) — A DNS client that wants to use a domain name usually needs several
   RRSets associated with it, such as A and AAAA for addresses, HTTPS
   for web services, or MX for mail.  Today the client has to decide for
   itself which RRSets to ask for, and asks for each of them using a
   specific QTYPE.

   This document specifies BUNDLE, a pseudo query type.  A query with
   QTYPE=BUNDLE asks the responder to return the RRSets that it
   considers most useful for the query name, in a single response.  The
   selection is made by the responder, which may have context about the
   name that the client lacks.

   Existing DNS software does not handle unknown query types in this
   range consistently, so initiators discover support before using
   BUNDLE, and fall back to separate queries whenever a response
   suggests that support is missing.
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
- **draft-jabley-dnsop-ordered-answer-section-03** (new-draft, score 0, ignored_after_review) [none]: [Ordering of RRSets in CNAME Responses in the DNS](https://datatracker.ietf.org/doc/draft-jabley-dnsop-ordered-answer-section/) — In the DNS, recursive resolvers receive queries and formulate
   corresponding responses by reference to data obtained from
   authoritative servers.  In the case where the query name (QNAME) and
   class (QCLASS) in the query matches an owner name in the DNS where a
   canonical name (CNAME) resource record is published, the response
   includes both the CNAME record and the resource record set
   corresponding to the request's query type (QTYPE) published at the
   CNAME target.  The ordering of these two different RRSets has not
   previously been clearly specified, but operational experience based
   on real-world client implementations confirms that the order is
   important.  This document updates RFC 1034 to provide a clearer
   specification, consistent with deployed implementations.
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
- **draft-josefsson-rfc4648bis-04** (new-draft, score 0, ignored_after_review) [none]: [The Base16, Base32, and Base64 Data Encodings (Holiday Edition)](https://datatracker.ietf.org/doc/draft-josefsson-rfc4648bis/) — This document describes the commonly used base 64, base 32, and base
   16 encoding schemes.  It also discusses the use of line-feeds in
   encoded data, use of padding in encoded data, use of non-alphabet
   characters in encoded data, use of different encoding alphabets, and
   canonical encodings.  This document obsoletes RFC 4648 and changes
   the status to Internet Standard.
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
- **draft-lmtlssss-glean-05** (new-draft, score 0, ignored_after_review) [none]: [The glean Law Language for Reversible State Computation in softspace](https://datatracker.ietf.org/doc/draft-lmtlssss-glean/) — This document specifies glean, the language in which the laws of
   softspace are written.  A glean program is a text of worlds, laws,
   parts and journeys, kept in one file or in a folder of files.  A
   world declares registers, and a law changes them by statements that
   each have a way back that follows from the form of the statement.
   Every law is therefore a bijection of the states of its world, and
   its inverse is the same text read from its end.  A journey does the
   laws of a program one after another, and the machine of this document
   goes on it out and back through one boundary page of 4,096 bytes and
   one bank of 237,600 bytes, whatever the length of the journey.  The
   machine has three ports, light, sound and touch, and no other way
   across its boundary: a register stands on a port and crosses where a
   journey names the port.  The document gives the source form in ABNF,
   the numbers of the language, the meaning of each statement, the
   derivation of the way back, the conditions under which a law, a world
   or a journey is refused, the form in which lent registers are
   returned empty, the layout and the seal of a world, nested worlds and
   the nest, the ports, the machine and the line it says of a journey,
   and conformance vectors.  The properties relied on are theorems of
   the accompanying paper.
- **draft-marenamat-grow-scrub-bgp-origin-01** (new-draft, score 0, ignored_after_review) [none]: [Scrubbing BGP ORIGIN Attribute](https://datatracker.ietf.org/doc/draft-marenamat-grow-scrub-bgp-origin/) — The ORIGIN attribute no longer serves its original purpose on the
   Internet.  Yet, the BGP ORIGIN attribute has high priority in the
   best route selection algorithm, right after the AS_PATH length, and
   it is being used inconsistently over the Internet to manipulate the
   route preference of remote ASes.

   This document updates RFC 4271 by proposing new operational guidance
   around the ORIGIN attribute to better align with the BGP and Internet
   we have today.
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
- **draft-morrison-ywing-03** (new-draft, score 0, ignored_after_review) [none]: [Y-Wing: A Three-Family Hybrid Sealed Box](https://datatracker.ietf.org/doc/draft-morrison-ywing/) — Data encrypted today can be recorded today and decrypted once any
   algorithm protecting it is broken.  Some data must stay secret for
   longer than anyone can vouch for a single family of mathematics.

   This document specifies Y-Wing, a sealed box that encrypts one
   message to one recipient under three key encapsulations from three
   unrelated families at once: X25519 (elliptic curves), ML-KEM-1024
   (module lattices) and HQC-5 (quasi-cyclic codes in the Hamming
   metric).  The three shared secrets, every ciphertext and every public
   key are hashed with SHA3-256 under a fixed label into one content
   key, and the two post-quantum public keys enter the hash as their
   digests.  That key seals the message with XChaCha20-Poly1305.  With
   SHA3-256 modelled as a random oracle, the content key stays secret
   while any one of the three shared secrets stays unknown.  The
   document describes the construction exactly as a running
   implementation builds it, byte for byte, and states what its security
   argument covers and what it does not.

   A second construction, led by the octet 0x05, replaces X25519 with
   NIST P-384 and takes an application context.  It is specified beside
   the first, and the first stays fully specified.
- **draft-nogossek-ipv8plus-00** (new-draft, score 0, ignored_after_review) [none]: [IPv8 Plus (IPv8+): Flexible 64-bit Addressing and Routing Architecture](https://datatracker.ietf.org/doc/draft-nogossek-ipv8plus/) — This document proposes IPv8 Plus (IPv8+), an alternative addressing
   and routing architecture motivated by the Internet Protocol Version 8
   (IPv8) proposal.  IPv8+ defines a single 64-bit address space,
   rendered as eight dotted decimal octets, with classless prefixes of
   any length from 0 through 64 bits.  It eliminates the mandatory
   division of an address into a Route Number and a Local Address,
   separates prefix allocation from Autonomous System Number (ASN)
   allocation, and permits variable-length customer assignments and
   delegations.  This document establishes the architectural
   requirements and identifies the changes needed in routing, packet
   processing, transition mechanisms, and supporting protocols.  It does
   not specify a complete interoperable wire protocol or request an
   assigned protocol number.
- **draft-pels-dnsop-axfr-notify-02** (new-draft, score 0, ignored_after_review) [none]: [AXFR message type for DNS NOTIFY](https://datatracker.ietf.org/doc/draft-pels-dnsop-axfr-notify/) — This document defines a new AXFR message type for DNS NOTIFY
   messages, together with an accompanying subtype for the ZONEVERSION
   EDNS(0) option.  The message instructs a secondary server to perform
   an AXFR zone transfer of a zone.
- **draft-rigopoulos-totp-implementation-guidance-01** (new-draft, score 0, ignored_after_review) [none]: [Update to the Time-Based One-Time Password Algorithm (TOTP): One-Time Use of an OTP](https://datatracker.ietf.org/doc/draft-rigopoulos-totp-implementation-guidance/) — RFC 6238 requires that the verifier not accept the second attempt of
   an OTP after a successful validation, and leaves the method to the
   implementer.  This document updates and extends RFC 6238 with a
   stored last accepted time step and a single atomic check-and-store
   step, so that each OTP is accepted at most once, whichever device or
   session presents it.  It also requires that every accepted and every
   rejected verification be logged as an account activity event that the
   account holder can see.  It adds one recommendation on when an OTP is
   produced.  Nothing else changes.  Reference code and test results are
   included.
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
- **draft-tian-ccwg-long-haul-cnp-01** (new-draft, score 0, ignored_after_review) [none]: [Multi-level Congestion Response Framework with Long-haul Congestion Notification for DCI Networks](https://datatracker.ietf.org/doc/draft-tian-ccwg-long-haul-cnp/) — This document specifies a multi-level congestion response framework
   and an associated Long-haul Congestion Notification Packet (Long-haul
   CNP) for Data Center Interconnect (DCI) wide-area network scenarios.
   The framework defines a graduated congestion response mechanism:
   lightweight ECN marking for incipient congestion and device-
   originated Long-haul CNP for severe or rapidly worsening congestion.
   Long-haul CNP packets carry explicit control instructions (e.g., rate
   reduction percentage, pause duration) and are sent directly by
   congestion-aware intermediate nodes to the traffic source via
   unicast, reducing feedback latency compared to receiver-mediated
   congestion notification.  The document also specifies a multi-device
   collaborative suppression mechanism and BDP-adaptive dynamic
   threshold calculation for long-haul links.  Two packet encapsulation
   formats are defined: an ICMPv6 extension and a RoCEv2 backward-
   compatible extension.
- **draft-tice-marketing-claims-00** (new-draft, score 0, ignored_after_review) [none]: [Retrieving Testable Marketing Claims over HTTP](https://datatracker.ietf.org/doc/draft-tice-marketing-claims/) — Businesses make claims about themselves in advertising.  Software
   agents that act for customers read those claims and have no means of
   distinguishing the ones that carry information from the ones that do
   not.  This document defines an HTTP API with which a business
   declares, for each marketing claim it makes, how the claim can be
   tested and what the business will pay if the test shows the claim to
   be false.  A claim that the business is not prepared to have tested
   is marked as such.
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
- **draft-vos-cfrg-mlkem1024-p521-00** (new-draft, score 0, ignored_after_review) [none]: [Hybrid PQ/T Key Encapsulation Mechanism Combining ML-KEM-1024 and P-521](https://datatracker.ietf.org/doc/draft-vos-cfrg-mlkem1024-p521/) — This document defines MLKEM1024-P521, a PQ/T hybrid Key Encapsulation
   Mechanism (KEM) that combines ML-KEM-1024 with Diffie-Hellman over
   the NIST P-521 elliptic curve, using the CG framework from the
   generic CFRG hybrid KEM specification.  It complements the concrete
   hybrid KEMs already defined by CFRG with an instance whose
   traditional component has larger parameters than P-256, X25519, and
   P-384.
- **draft-zhangb-cats-centralized-control-plane-02** (new-draft, score 0, ignored_after_review) [none]: [A Centralized Control Plane for Computing-Aware Traffic Steering](https://datatracker.ietf.org/doc/draft-zhangb-cats-centralized-control-plane/) — This document describes a centralized control-plane realization of
   Computing-Aware Traffic Steering (CATS).  The realization uses a
   logically centralized CATS Path Selector (C-PS) together with ingress
   and egress CATS-Forwarders.  In the control plane, the C-PS receives
   service request metadata from an ingress CATS-Forwarder, resolves the
   requested service to an eligible service contact instance using
   computing service and network information, and then invokes a path-
   computation function for the selected destination.  The path-
   computation request contains a resolved headend, endpoint, and
   network constraints; it does not ask the PCE to discover service
   instances.  After path computation, the C-PS returns a steering
   binding to the ingress CATS-Forwarder.  The binding identifies the
   selected destination address, the egress CATS-Forwarder, and a
   realizable path or policy.

   In the data plane, the ingress forwarder applies the destination
   replacement and path encapsulation to the first packet and forwards
   it.  The egress forwarder removes the path encapsulation and delivers
   the packet to the selected service contact instance.  Subsequent
   packets use the installed flow binding, and reverse traffic uses the
   corresponding return binding.
- **draft-zhao-dispatch-authority-02** (new-draft, score 0, ignored_after_review) [none]: [Authority to Dispatch Is Established Before the Act, Not Recovered After It](https://datatracker.ietf.org/doc/draft-zhao-dispatch-authority/) — An autonomous system that acts on a person's authority keeps records
   of that authority.  Records can be restored.  When every store that
   would remember a withdrawal has been rolled back to a state that
   predates it, the system holds evidence that is fully consistent with
   a past that no longer has authority, and no amount of checking over
   those records will tell it otherwise.

   This document shifts the question.  Instead of asking how a system
   can establish after the fact that authority still holds, it requires
   authority to be established before the act: a fresh answer, obtained
   at or after the attempt began, bound to a value the releaser chose,
   answered by a holder that the acting system cannot restore over.  It
   names the point at which a withdrawal stops counting, requires the
   counterparty to be asked before a non-idempotent act, and requires
   release to be withheld -- and recorded as undecided -- when the
   evidence available is consistent with both histories.  It also states
   the case it cannot solve, rather than implying that it can.

## Errors / fetch failures

_None._
