# IETF Identity + AI Standards Watch

Date: 2026-12-25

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
- **draft-leal-portable-proof-00** (new-draft, score 26, core_identity) [none]: [Portable Proof: A Vendor-Neutral Record for Agent Authority and Action](https://datatracker.ietf.org/doc/draft-leal-portable-proof/) — AI agents act across application boundaries using credentials that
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
   did:pkh identifiers and wallet-signed requests.  This is an
   individual Internet-Draft and is not an IETF standard.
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
- **draft-kmbr-wimse-agent-directive-signing-00** (new-draft, score 20, agent_identity) [none]: [Cryptographic Signing and Verification of Agent Directives](https://datatracker.ietf.org/doc/draft-kmbr-wimse-agent-directive-signing/) — This document specifies a framework that uses cryptographic signing
   and verification to achieve provable authenticity, integrity, non-
   repudiation, and freshness properties for directives issued to
   autonomous AI agents.  Such directives should be construed as non-
   deterministic programs, for which these properties are desirable and
   digital signatures are appropriate as a security measure that may be
   composed with other controls.  This document profiles existing
   signature primitives, JSON Web Signature (JWS) [RFC7515] and the
   Cryptographic Message Syntax (CMS) [RFC5652], and describes their
   application to specific classes of agent directives.  The framework
   is designed as a companion to the AI Identity Management System
   (AIMS) framework for AI agent authentication and authorization
   [I-D.ietf-wimse-aims] and reuses identity primitives from the
   Workload Identity in Multi-System Environments (WIMSE) suite where
   applicable.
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
- **draft-ding-agentproto-verif-exec-contr-reqs-00** (new-draft, score 18, trust_infrastructure) [none]: [Requirements and Gap Analysis for Verifiable Contracts in Cross-Principal Agent Execution](https://datatracker.ietf.org/doc/draft-ding-agentproto-verif-exec-contr-reqs/) — Agent systems increasingly act on behalf of a principal across
   organizational and service boundaries.  Existing work covers agent
   identity, discovery, dialog management, tool invocation formats,
   observability of calls, and audit-data structures.  What remains
   unspecified is the machine-verifiable contract semantics between the
   principals involved: how authorization is attenuated along a
   delegation chain, how the content returned by a tool is attested, and
   how failure and termination are expressed consistently.  This memo is
   a requirements and gap analysis only.  It defines no new protocol, no
   new identity system, and no new evaluation metric.  It supplies three
   minimal artifacts for further discussion: capability attenuation
   constraints, tool response attestation fields, and a failure
   semantics vocabulary, together with test vectors.
- **draft-mcguinness-oauth-id-assertion-framework-01** (new-draft, score 18, core_identity) [none]: [OAuth Trust Framework for JWT Authorization Grants](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-id-assertion-framework/) — This document defines how an OAuth authorization server publishes and
   enforces its requirements for trusting the issuer of a JWT
   authorization grant.  The server advertises the location of a JSON
   Trust Policy in its metadata and checks the assertion at the token
   endpoint.  This document binds these rules to the Identity Assertion
   JWT Authorization Grant (ID-JAG), and other grant profiles can define
   their own bindings.  Companion specifications define methods based on
   OpenID Federation and on authorization by the owner of a DNS domain.
- **draft-molas-agent-principal-refs-01** (new-draft, score 18, core_identity) [none]: [Accountable Principal References for Delegated Agent Requests: Properties and Evaluation](https://datatracker.ietf.org/doc/draft-molas-agent-principal-refs/) — When a software agent makes a request on behalf of a person or an
   organization, the party that receives it often needs to know that
   someone answers for the request, without needing to know who.
   Several specifications in progress carry some reference to the
   principal behind an agent, and they make different choices about who
   learns the principal's identity, when the reference can be linked
   across services, who can resolve it, and how fast a withdrawn
   principal stops being accepted.  This document states six properties
   of such a principal reference in testable terms, maps each to
   existing specifications that already provide part of it (OAuth 2.0
   Token Exchange, the JWT profile for OAuth 2.0 access tokens, OAuth
   identity chaining, Token Status List, Selective Disclosure for JWTs,
   OpenID Connect, OpenID Connect for Identity Assurance and the OpenID
   Shared Signals Framework), states how the properties compose with the
   agent identity management framework of the WIMSE working group, and
   gives a first-pass evaluation of five current drafts against them.
   It defines no token format, protocol or claim, and it does not rank
   the drafts.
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
- **draft-mih-scitt-agent-action-capsule-07** (new-draft, score 17, trust_infrastructure) [none]: [An Agent Action Capsule Profile for SCITT](https://datatracker.ietf.org/doc/draft-mih-scitt-agent-action-capsule/) — This document defines a SCITT statement profile for recording what an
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
- **draft-li-rttp-iqa-addressing-04** (new-draft, score 16, adjacent_watchlist) [none]: [The rttp and iqa URI Schemes: Derived-Address Intent and Offline-Verifiable Attestation](https://datatracker.ietf.org/doc/draft-li-rttp-iqa-addressing/) — This document specifies two companion URI schemes built on one shared
   addressing model, in which the address of a subject is derived by
   computation from the authority and no lookup service, registry, or
   name-resolution system is consulted when the URI is used.  The "rttp"
   scheme names a claim of intent directed at an identified subject; the
   "iqa" scheme names the attestation standing of an identified subject,
   as reported by one of three named organs, and carries no proof and no
   credential.  The two are deliberately paired: intent addressing
   carries the claim, attestation carries whether the claimant is
   verified.  Verification is open to any holder of the answer and its
   published key: it needs no account, no callback to the issuer, and no
   lookup, so the standing of a claimant can be checked offline from the
   bytes alone.

   Both schemes parse fail-closed, and the document states the
   requirements a client MUST satisfy when it handles such URIs, to
   avoid the failure modes that short, user-embeddable strings invite:
   using the authority as a navigation target (open redirect), using a
   registered handler as a general-purpose launcher, and, for "iqa", a
   parse that looks like a certification.

   The document specifies three components that companion
   implementations already run: a trust lease, which carries the
   freshness of every attestation answer in-band and is checked against
   the verifier's own clock, offline; two fixed-length wire formats, the
   128-octet pulse header of the "rttp" scheme and the 128-octet
   attestation envelope of the "iqa" scheme; and a closed refusal
   vocabulary with grant references for attestation responses.  This
   revision adds no wire field and changes no byte layout.  It adds a
   scoped signing-key mechanism with an associated authorization
   credential, a sealed-record treatment for archived answers, and the
   minimum standing-value meanings needed to read the byte, including
   the founding act at which the two schemes meet, so that a verifier
   can interpret the byte without a separate source.  The closed sets,
   refusal priorities and wire encodings are unchanged; the changes are
   listed in Appendix E.

   This document is not an Internet Standard.  It is an Informational
   specification of two experimental addressing schemes, published for
   the public record.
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
- **draft-starkware-oauth-sd-jwt-zk-policy-00** (new-draft, score 16, verifiable_claims) [none]: [Zero-Knowledge Policy Predicates for SD-JWT: Enforcing Hidden Delegation Constraints](https://datatracker.ietf.org/doc/draft-starkware-oauth-sd-jwt-zk-policy/) — Selective Disclosure for JWTs (SD-JWT, RFC 9901) lets a Holder hide
   claims from a Verifier, but a hidden claim cannot be enforced.  When
   an SD-JWT carries constraints that a Delegate Holder must obey
   (spending limits, allowed counterparties, delivery windows), the
   Verifier either sees the constraints or cannot check them.  This
   document defines a way to commit to a hierarchy of policy constraints
   inside an SD-JWT or a Delegate SD-JWT and to prove in zero knowledge
   that a presentation satisfies every committed constraint, without
   disclosing the constraints.  It defines the zk_policy and zk_proof
   claims, a Canonical ZK Disclosure Profile, a padded Merkle constraint
   commitment with tagged padding leaves, a versioned predicate
   vocabulary, a Merkleized profile of the Token Status List, a
   canonical public-input transcript, and IANA registries for predicates
   and proof-system profiles.  The design targets transparent, publicly
   verifiable proof systems whose soundness rests only on collision-
   resistant hashing, such as STARKs and Ligero-based systems.  It works
   on existing RFC 9901 credentials and does not require re-issuance in
   a new credential format.
- **draft-wang-video-iot-genai-security-00** (new-draft, score 16, adjacent_watchlist) [none]: [Security Guidance and Evaluation Methods for Generative AI Services in Video-Enabled IoT](https://datatracker.ietf.org/doc/draft-wang-video-iot-genai-security/) — This document provides security guidance and evaluation methods for
   generative artificial intelligence (AI) services exposed through
   network interfaces in video-enabled Internet of Things (IoT)
   deployments.  It uses video capture, edge processing, model services,
   result distribution, and optional device or platform operations as a
   reference workflow.  It examines component responsibilities, data
   paths, and trust boundaries across seven topics: content labeling and
   provenance, output safety and quality, disallowed requests and abuse
   handling, prompt injection, implementation and dependency security,
   adversarial inputs, and model backdoors.  The evaluation methods link
   deployment scenarios, risks, and controls to verifiable evidence.
   Findings support remediation, retesting, and operational monitoring.
   This document does not define a new network protocol, media transport
   mechanism, label interchange format, or certification scheme.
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
- **draft-ietf-oauth-actor-profile-00** (new-draft, score 14, authorization) [oauth]: [OAuth Actor Profile for Delegation](https://datatracker.ietf.org/doc/draft-ietf-oauth-actor-profile/) — This document defines a common representation of delegated actors in
   OAuth JSON Web Token (JWT) assertion grants, JWT access tokens, and
   Transaction Tokens.  It profiles the act claim defined by OAuth 2.0
   Token Exchange, requires issuer-scoped actor identifiers, and can
   carry the sub_profile claim to classify actor entity types.  It
   specifies token processing, delegation-chain propagation, sender-
   constraint handling, and discovery metadata, so that issuers and
   resource servers in different trust domains interpret delegated
   actors consistently.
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
- **draft-chintha-ainetops-change-handoff-01** (new-draft, score 13, authorization) [none]: [An Agent-Proposed Network Change, Worked End to End: Gap Analysis and the AINETOPS/ICON Boundary for Reversal](https://datatracker.ietf.org/doc/draft-chintha-ainetops-change-handoff/) — This document traces one network change through its whole life: a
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
   any change to MCP or A2A.  The gaps are not specific to AI agents: a
   person or a script that requests the same changes meets them too.
   The document also describes, for illustration only, which identifiers
   the example needs and how they relate.  It defines no protocol and no
   data model.
- **draft-gruszka-scitt-statement-identification-07** (new-draft, score 13, trust_infrastructure) [none]: [Requirements and Test Cases for Identifying SCITT Signed Statements](https://datatracker.ietf.org/doc/draft-gruszka-scitt-statement-identification/) — This document describes proposed requirements and test cases for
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
- **draft-morrison-acts-for-07** (new-draft, score 13, authorization) [none]: [Acts-For: Signing In to a Website with a ~handle, for a Person or an Agent Acting for One](https://datatracker.ietf.org/doc/draft-morrison-acts-for/) — Acts-For lets a person sign in to any website with the ~handle they
   already hold, and lets an AI agent sign in or register at that
   website on the person's behalf.  Neither needs a username, a password
   or an account per site.  A website joins by publishing one DNS
   record.  A person signs in through a standard OpenID Connect
   authorization code flow and the site receives a short-lived token
   naming the person by a number unique to that site.  An agent obtains
   a short-lived pass from the issuer over the Model Context Protocol
   and presents it to the site.  The pass names the same per-site number
   and the agent's ~handle, with a number and key the agent has for that
   site and the limits the person set.  The site checks it against a
   published key without contacting the issuer.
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
- **draft-das-enterprise-agent-final-action-finality-00** (new-draft, score 12, agent_identity) [none]: [From Personal Agent to Enterprise Agent: Protected Final-Action Finality for Using Persistent, Isolated AI Agent Platforms with Enterprise Connectors, Business Agents, Coding Agents and Confidential Runtimes](https://datatracker.ietf.org/doc/draft-das-enterprise-agent-final-action-finality/) — Problem, in plain language: AI agent platforms first built for
   consumers are now being offered to enterprises: the same agent that
   books a table for a person is asked to change supplier records,
   release software, issue refunds and answer customers.  These agents
   run inside a persistent, isolated virtual machine with a sealed
   runtime cell, a separate host-side permission authority that approves
   outgoing requests, connector workers, and credential mediation so
   that the model never holds real secrets.  Isolation decides which
   routes exist, and approval decides whether a request may leave.
   Neither, by itself, guarantees that the exact final action that
   becomes effective (a database commit, a software release, a refund, a
   supplier-record change, a disclosure) is the one that was authorized,
   under authority that is still current.  A permitted route can still
   carry a substituted target, a stale or revoked authority, a replay
   after a restart or snapshot restore, a retry after a lost
   acknowledgement, or an effect that travels by an alternate path; and
   an approved outbound request is not the same thing as an authorized
   change at the destination.  For an enterprise this gap decides
   whether the agent can be trusted with systems of record: the platform
   controls its own runtime, but the enterprise owns the authority and
   the data, and needs proof that only the exact authorized change
   reached its systems.  Enterprise use needs stronger controls than
   personal use because its changes are binding and often irreversible,
   authority is split between platform and tenant, many employees, roles
   and sub-agents act at scale, the damage reaches customers and
   suppliers, fraud such as fake bank-detail requests targets exactly
   this path, and auditors and regulators expect evidence of who
   authorized each exact change.

   Technical solution: this document specifies how an enterprise can use
   such a platform with a protected final-action finality profile,
   without changing the model and without weakening the platform's own
   controls.  Each designated consequential operation is intercepted and
   held in a Non-Effective State as a Candidate Act with a canonical
   descriptor.  A Protected Enforcement Domain, outside the agent's
   control, evaluates current task, policy, resource and revocation
   state, commits protected validation evidence before or atomically
   with enablement, and only then activates a scoped non-bearer
   capability bound to the act, its descriptor, the evidence, the
   protected state, the effectuation boundary, a specific Finality Sink,
   freshness and scope.  The Finality Sink reconstructs the operation
   actually presented, verifies every binding, consumes the capability
   atomically, and otherwise keeps the operation non-effective.  The
   profile separates the egress sink (which controls transmission) from
   the resource sink (which controls the change itself), and covers
   virtual-machine, micro-VM, process and kernel or hypervisor
   substrates, with overlay, native, federated, hardware-assisted and
   confidential-runtime deployments.  An enterprise deployment guide
   covers the split of responsibility between platform and tenant,
   typical enterprise operations (supplier master data, production
   releases, refunds, tickets, CRM and HR records, document disclosure),
   a phased rollout and acceptance tests.  Existing sandbox
   restrictions, user approvals and permission-authority denials remain
   binding; an approval is an input to authority, never the authority
   itself.

   Status: patent-pending concept.  Basis and first public disclosure:
   based on the Mothership application PCT/IB2026/055615 and on Indian
   patent application 202631125689, filed 22 October 2026 (a
   continuation of Indian application 202631124028), with the related
   Indian applications 202631126401, filed 23 October 2026 (protected
   execution finality, independent validation and non-bearer
   enablement), and 202631127058, filed 25 October 2026 (cross-platform
   execution finality and protected authority continuity).  Sources: the
   22 October filing was first disclosed in the Internet-Draft draft-
   das-sandbox-credential-egress-finality-00
   (https://datatracker.ietf.org/doc/html/draft-das-sandbox-credential-
   egress-finality-00), dated 22 October 2026, the same day the
   application was filed (IETF Datatracker records posting on 23 October
   2026), together with draft-das-distributed-agent-authority-finality-
   00; its full version is published on Zenodo at https://zenodo.org/
   records/24554242 (26 November 2026, naming 202631125689 and
   202631126401; earlier version https://zenodo.org/records/23589576, 23
   October 2026).  Further records: https://zenodo.org/records/24534152
   (published 25 November 2026) and Technical Disclosure Commons
   https://www.tdcommons.org/dpubs_series/13426 (26 November 2026).  The
   25 October filing is disclosed in https://zenodo.org/records/23657985
   (published 27 October 2026).  Foundation: the Mothership application
   PCT/IB2026/055615, filed 4 June 2026 and publicly disclosed 16 July
   2026 as WO 2026/150382 (https://patentscope.wipo.int/search/en/
   detail.jsf?docId=WO2026150382; AI-readable copy: https://zenodo.org/
   records/25321668).  Related: PCT/IB2026/053385 (WO 2026/115520),
   filed 7 April 2026, disclosed 4 June 2026.  Zenodo public disclosure
   records: Mothership PCT/IB2026/055615 (filed 4 June 2026, publicly
   disclosed 16 July 2026): https://zenodo.org/records/24767451 ; filing
   202631125689 of 22 October 2026, full version (26 November 2026):
   https://zenodo.org/records/24554242 .

   The document gives 48 edge cases, 36 frequently asked questions, a
   concept crosswalk to the filing, examiner search aids and keywords,
   and an AI-generated industry relevance section on how publicly
   documented agent platforms, first among them persistent personal-
   agent platforms extending to enterprise use, could apply the profile
   in their existing infrastructure.  That section may contain errors
   and must be cross-verified against the original public sources and
   the filings.  No affiliation, endorsement, adoption, equivalence or
   infringement is stated or implied.  The related patent applications
   are pending; no patent has been granted.
- **draft-mcguinness-oauth-domain-authorized-issuer-01** (new-draft, score 12, authorization) [none]: [OAuth Domain-Authorized Issuer Trust Method](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-domain-authorized-issuer/) — This document defines the Domain-Authorized Issuer (DAI) Trust
   Method, which extends the OAuth Trust Framework for JWT Authorization
   Grants.  A domain owner lists issuers in DNS or publishes a DNS
   pointer to an Issuer Authorization Policy served over HTTPS.  A
   Resource Authorization Server uses the policy to check whether an
   issuer is authorized to assert identities in that domain.
- **draft-mcguinness-oauth-grant-catalog-02** (new-draft, score 12, authorization) [none]: [OAuth Authorization Grant Catalog](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-grant-catalog/) — An OAuth Authorization Grant Catalog describes the JWT authorization
   grants an authorization server accepts from a trusted issuer for each
   tenant and protected resource.  This specification defines how the
   issuer retrieves the catalog using OAuth and issues grants under
   locally approved entries, and what the authorization server checks
   when a client redeems such a grant.  It defines mappings for Identity
   Assertion JWT Authorization Grants and Workload Authorization Grants
   and describes how to define other mappings.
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
- **draft-intra-handshake-fail-72** (new-draft, score 11, trust_infrastructure) [none]: [Early Attestation Ecosystem Considered Very Harmful (CVE-2026-100833, CVE-2026-100835, CVE-2026-108265, CVE-2026-112377, CVE-2026-119344, CVE-2026-92701, CVE-2026-92702, CVE-2026-108362, CVE-2026-109359, CVE-2026-33697, CVE-2026-108361 and others)](https://datatracker.ietf.org/doc/draft-intra-handshake-fail/) — This Internet-Draft is a work-in-progress based on several research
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
- **draft-gravit-agent-key-compromise-00** (new-draft, score 10, agent_identity) [none]: [Key Compromise Recovery for Agent Delegation Credentials](https://datatracker.ietf.org/doc/draft-gravit-agent-key-compromise/) — An AI agent that acts in another organisation does so under a mandate
   given by an issuer, and the issuer can suspend, resume or revoke that
   mandate with signed events.  If a signing key of the issuer is
   compromised, its holder can sign a resumption and lift the very
   suspension raised because of the compromise; and if the key is then
   revoked in a registry that records revocation without a time, every
   event it ever signed disappears, so that legitimate suspensions and
   revocations are lost as well.  This document specifies three rules
   that close both cases without trusting the signer's clock:
   suspensions and revocations signed by a revoked key keep counting; a
   trust root, acting by threshold, can withdraw a single forged event;
   and a suspension that names a compromise is lifted only by a key the
   trust root registered after it.  It describes the recovery procedure
   for an issuer, the edge cases including two compromises, and test
   vectors reproduced by four implementations.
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
- **draft-sharif-atqc-00** (new-draft, score 10, trust_infrastructure) [none]: [ATQC: An Audit Trail Format for Quantum Computation](https://datatracker.ietf.org/doc/draft-sharif-atqc/) — This document defines ATQC, an interoperable audit trail format for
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
   (COSE, JWS, SCITT) to carry and witness its events. ATQC is the
   evidence layer of a broader Quantum Computer Audit Framework (QCAF)
   and references the Quantum Weakness Enumeration (QWE) so that each
   audited event can be related to a named weakness class. ATQC records
   evidence about a computation; it does not change how a quantum
   computation is performed.
- **draft-zhao-verdict-relations-05** (new-draft, score 10, core_identity) [none]: [Relations Between Verdict Records: Supersession, Recovery, Revocation, and Staleness](https://datatracker.ietf.org/doc/draft-zhao-verdict-relations/) — A verdict record states a result reached on a claim, cites the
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
- **draft-ietf-cose-sphincs-plus-13** (new-draft, score 9, verifiable_claims) [cose]: [SLH-DSA for JOSE and COSE](https://datatracker.ietf.org/doc/draft-ietf-cose-sphincs-plus/) — Digital signatures are used within JSON Object Signing and Encryption
   (JOSE) and CBOR Object Signing and Encryption (COSE) to protect the
   integrity and authenticity of messages, such as JSON Web Signatures
   and signed COSE structures.  This document specifies JOSE and COSE
   serializations for the Stateless Hash-Based Digital Signature
   Algorithm (SLH-DSA), a Post-Quantum Cryptography (PQC) digital
   signature scheme defined in US NIST FIPS 205 (Stateless Hash-Based
   Digital Signature Standard).  The conventions for the associated
   algorithm identifiers, signatures, public keys, and private keys are
   also specified in this document.
- **draft-ietf-oauth-as-metadata-dpop-required-00** (new-draft, score 9, authorization) [oauth]: [OAuth Authorization Server Metadata Parameter for Requiring DPoP](https://datatracker.ietf.org/doc/draft-ietf-oauth-as-metadata-dpop-required/) — This specification defines a new OAuth 2.0 Authorization Server
   Metadata parameter, dpop_bound_access_tokens_required, which allows
   an authorization server to indicate that it always issues DPoP-bound
   access tokens and requires DPoP for all requests made to it to obtain
   access tokens, including pushed authorization requests.

   This complements the metadata parameter of the same name defined in
   OAuth 2.0 Protected Resource Metadata.
- **draft-moskowitz-ads-b-auth-05** (new-draft, score 9, core_identity) [none]: [ADS-B Authentication](https://datatracker.ietf.org/doc/draft-moskowitz-ads-b-auth/) — Automatic Dependent Surveillance – Broadcast (ADS-B) is a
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
- **draft-gates-cccc-00** (new-draft, score 8, core_identity) [none]: [Chromo-Conceptual Chain Cryptography (CCCC): A Post-Quantum Authenticated Key Exchange with Human-Verifiable Spoken Concept Checks and Color Fingerprints](https://datatracker.ietf.org/doc/draft-gates-cccc/) — Chromo-Conceptual Chain Cryptography (CCCC) is a three-message
   authenticated key exchange that adds a human-verifiable layer to
   standard post-quantum primitives: the X-Wing hybrid key encapsulation
   mechanism (ML-KEM-768 and X25519) and hybrid ML-DSA-65 and Ed25519
   signatures.  Its first message commits to a random value that helps
   derive a short authentication string, in the ordering of Vaudenay's
   short-authentication-string protocols.  After the handshake, each
   device can show five concept phrases, which the two users read to
   each other over a separate channel, and a 128-bit fingerprint of the
   peer's identity key, shown as colored, hex-labeled swatches.  The
   phrases are intended for spoken comparison over a separate channel,
   such as a voice call or a radio net, and are meant to be easier to
   check under time pressure than a long numeric safety number; human
   error rates have not been measured.

   An optional 256-bit per-pair graph secret G, enrolled in advance, is
   mixed into the session key and, in the CCC/5.1 design, into the keys
   of the handshake's confirmation MACs.  With G enrolled, the handshake
   itself rejects a relay or man-in-the-middle that does not hold G,
   before any spoken check, and the session key stays protected if
   X-Wing is broken while G remains secret.

   This document specifies the handshake, its key schedule, the
   canonical fixed-length wire encoding, the spoken check and the
   fingerprint, as implemented by the CCC/5.1 design of the CCCC
   reference prototype.  It summarizes the symbolic analysis of that
   design in 21 ProVerif variants and gives deterministic test vectors
   that can be regenerated from the reference code.  CCCC is a research
   prototype.  It has not been audited, it is not validated under any
   government program, and this document does not propose it as an IETF
   standard.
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
- **draft-kintzele-agentproto-lora-idempotent-mailbox-02** (new-draft, score 8, authorization) [none]: [Crash-Safe Idempotent Agent Mailbox Receipts over Sub-200-Byte Lossy RF Links (MBX-RECEIPT-v1)](https://datatracker.ietf.org/doc/draft-kintzele-agentproto-lora-idempotent-mailbox/) — This document specifies a deterministic, fail-closed agent mailbox
   request, retry, and receipt recovery protocol (MBX-RECEIPT-v1 JSON
   plus single-frame compact binary wire formats MQ1 for signed
   requests, MB1 for signed receipts, and MR1 for key-revocation
   tombstones) for autonomous agents and human-to-agent terminals
   operating over ultra-low-bandwidth, high-packet-loss, Internet-
   isolated, non-routable radio links (such as 915 MHz ISM LoRa /
   Meshtastic LongFast with a strict <= 200-byte payload MTU) without
   Internet or DNS availability.  Although the compact wire encodings
   target sub-200-byte RF links, the underlying ownership-fenced claim,
   reconciliation, and receipt-recovery model is transport-independent.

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
- **draft-sato-agent-liveness-problem-00** (new-draft, score 8, trust_infrastructure) [none]: [Agent Liveness: Problem Statement and Requirements](https://datatracker.ietf.org/doc/draft-sato-agent-liveness-problem/) — Organizations run AI agents that start other agents, last from
   seconds to months, and act across administrative domains.  Operators,
   relying parties and auditors keep asking a simple-sounding question:
   "Is the agent live?"

   This document separates three questions that attestation evidence
   could answer, but today does not:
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
- **draft-dogru-cose-slh-dsa-256s-01** (new-draft, score 7, verifiable_claims) [none]: [SLH-DSA-SHA2-256s and SLH-DSA-SHAKE-256s for COSE](https://datatracker.ietf.org/doc/draft-dogru-cose-slh-dsa-256s/) — This document registers two further parameter sets of the Stateless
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
- **draft-garg-agentproto-authorization-freshness-03** (new-draft, score 7, authorization) [none]: [Authorization Freshness and Checkpoint Attribution in Agent Dialogs: Requirements from a Payments Case](https://datatracker.ietf.org/doc/draft-garg-agentproto-authorization-freshness/) — An authorization used by an agent earlier or elsewhere in a
   delegation chain can change before the agent acts.  Using a payment
   as an illustrative case, this document proposes three capabilities
   for dialog metadata: a reference to the authorization state a request
   relies on, verification status that distinguishes denial, stale
   evidence and unavailable verification, and attribution of the
   decision reported in a checkpoint response.  Revision -03 clarifies
   four distinct properties that earlier revisions left entangled —
   holder continuity, request continuity, evidence-object continuity,
   and authority-state freshness — and records evidence-verification
   outcomes (including verified, unverified, and unverifiable) strictly
   separately from authorization validity and from application
   decisions.  These capabilities support existing authorization
   mechanisms; this document defines no authorization or freshness
   mechanism, no receipt or audit format, and no application decision
   policy.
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

## Monitor

- **draft-cui-dawn-mdi-model-04** (new-draft, score 6, ai_infrastructure) [none]: [Minimum Public Discovery Information: Requirements and Common Semantics](https://datatracker.ietf.org/doc/draft-cui-dawn-mdi-model/) — This document proposes a common, protocol-independent information
   model of Minimum Discoverable Information (MDI) for the initial
   discovery of artificial intelligence resources.  MDI is the minimum
   information that a client needs to find a resource and to start
   interacting with it.  This document defines the elements of the model
   and explains which are required and when the others are needed.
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
- **draft-fu-sidrops-rpki-common-diagnostic-interface-00** (new-draft, score 6, authorization) [none]: [A Common Diagnostic Interface for RPKI Object Validation](https://datatracker.ietf.org/doc/draft-fu-sidrops-rpki-common-diagnostic-interface/) — The Resource Public Key Infrastructure (RPKI) enables Relying Parties
   (RPs) to validate digitally signed objects that authorize the use of
   Internet number resources.  However, existing RP implementations
   primarily expose derived routing information, such as Validated ROA
   Payloads (VRPs), while detailed validation diagnostics for individual
   RPKI objects are generally not available in a standardized and
   interoperable form.  This limits operational visibility and
   complicates troubleshooting and cross-implementation analysis.

   This document defines a common information model for an RP diagnostic
   interface that exposes multi-level RPKI validation metadata to
   monitoring systems, network management systems, diagnostic tools, and
   other external applications.  The model specifies metadata for object
   identification, validation states, and validation context.  It is
   independent of specific RP implementations and supports different
   protocol bindings for an RP diagnostic northbound interface.  This
   document does not modify RPKI validation procedures; it standardizes
   the structure and semantics of validation metadata produced during
   normal RP operation.
- **draft-garg-oauth-revocation-acknowledgement-04** (new-draft, score 6, authorization) [none]: [A Signed Acknowledgement for OAuth Revocation Requests: Requirements](https://datatracker.ietf.org/doc/draft-garg-oauth-revocation-acknowledgement/) — A party that asks an OAuth authorization server to revoke a token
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
- **draft-ietf-tls-composite-mldsa-01** (new-draft, score 6, core_identity) [tls]: [Use of Composite ML-DSA in TLS 1.3](https://datatracker.ietf.org/doc/draft-ietf-tls-composite-mldsa/) — Compositing the post-quantum ML-DSA signature with traditional
   signature algorithms provides protection against potential breaks or
   critical bugs in ML-DSA or the ML-DSA implementation.  This document
   specifies how such a composite signature can be formed using ML-DSA
   with RSA-PKCS#1 v1.5, RSA-PSS, ECDSA, Ed25519, and Ed448 to provide
   authentication in TLS 1.3, including use in certificates.
- **draft-jones-detached-ml-dsa-87-migration-receipts-01** (new-draft, score 6, authorization) [none]: [Detached ML-DSA-87 Sealing Receipts for Frozen Artifacts](https://datatracker.ietf.org/doc/draft-jones-detached-ml-dsa-87-migration-receipts/) — This document records a local synthetic ML-DSA-87 sealing exercise
   over an unchanged frozen artifact.  A detached Canon_v1 statement
   binds the original artifact digest and a predecessor statement
   digest; a synthetic ML-DSA-87 key signs the exact statement bytes.
   The supplied packet includes the original, statement, public key,
   signature, manifest, verifier, and checksums.

   The result is a reproducible local test record, not a verified
   Ed25519-to-ML-DSA-87 migration, not a live application seal, and not
   a production deployment.  Legacy signature verification, signer
   authorization, COSE interoperability, C-Mail transport and delivery,
   and recipient acceptance remain NOT_RUN or WITHHELD as specified in
   the packet.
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
- **draft-mcguinness-oauth-client-capabilities-00** (new-draft, score 6, authorization) [none]: [OAuth 2.0 Client Capabilities](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-client-capabilities/) — An OAuth 2.0 client can indicate which optional protocol behaviors it
   can process on a particular request.  This document defines a
   registry of capability values, a request parameter for authorization
   and token requests, an HTTP field for protected resource requests,
   and optional server metadata.  Extensions define the behavior
   associated with each capability and what happens in its absence.  A
   capability can influence how a server meets a security requirement
   without changing that requirement or authorizing access.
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
- **draft-parecki-oauth-dpop-device-flow-01** (new-draft, score 6, authorization) [none]: [DPoP for the OAuth 2.0 Device Authorization Grant](https://datatracker.ietf.org/doc/draft-parecki-oauth-dpop-device-flow/) — The OAuth 2.0 Device Authorization Grant [RFC8628] is an
   authorization flow for devices with limited input capabilities.
   Demonstrating Proof of Possession (DPoP) [RFC9449] is a mechanism to
   sender-constrain OAuth 2.0 tokens.  This document describes how to
   use DPoP with the Device Authorization Grant to provide a higher
   level of security for clients.  It binds the DPoP key to the entire
   transaction, from the initial device authorization request through
   the lifetime of the issued tokens.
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
- **draft-demir-exposed-credential-reporting-00** (new-draft, score 5, authorization) [none]: [Reporting Exposed Credentials to Their Issuers](https://datatracker.ietf.org/doc/draft-demir-exposed-credential-reporting/) — API keys, OAuth client secrets, private keys and similar credentials
   are regularly published by mistake in web pages, software packages
   and other public resources.  A party that finds such a credential
   usually has no uniform, machine-readable way to tell its issuer, so
   the credential stays valid until its owner notices or an attacker
   uses it.  This document defines a protocol through which any third
   party reports exposed credentials to the issuing provider over HTTPS.
   It specifies discovery of a provider's reporting endpoint, a JSON
   report format, optional request signing with HTTP Message Signatures,
   response semantics that do not reveal whether a reported credential
   is valid, rate limits and the obligations of both sides.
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
- **draft-fassbender-scitt-time-anchor-09** (new-draft, score 5, trust_infrastructure) [none]: [Umarise's Bitcoin-Anchored Temporal Proofs](https://datatracker.ietf.org/doc/draft-fassbender-scitt-time-anchor/) — This document describes the mechanism Umarise uses for temporal
   anchoring of digital artifacts: cryptographic hashes are committed to
   the Bitcoin blockchain via the OpenTimestamps protocol.  The
   resulting proof is independently verifiable by any party with access
   to independently validated Bitcoin chain data, without contacting
   Umarise or any other anchoring service.  The document is published so
   that other parties can produce and verify such proofs.  The SCITT
   Architecture is used as the primary integration example; no changes
   to it are required.
- **draft-li-cats-multistage-inference-00** (new-draft, score 5, ai_infrastructure) [none]: [Selection and Dispatch for Multistage Artificial Intelligence Inference in Computing-Aware Traffic Steering (CATS)](https://datatracker.ietf.org/doc/draft-li-cats-multistage-inference/) — Computing-Aware Traffic Steering (CATS) uses service and network
   information to select service contact instances and paths.  In
   multistage artificial intelligence (AI) inference, a later stage may
   depend on a result from an earlier stage.  This document describes
   how application-provided dependencies and result-access requirements
   allow the CATS Path Selector (C-PS) to consider the feasibility of a
   later stage when selecting instances and paths for an earlier stage.
   It also describes how the application checks the actual result before
   dispatching a dependent request and obtains an updated selection for
   an affected unsent request while retaining the accepted result.
- **draft-meunier-privacypass-blindrsa-4096-00** (new-draft, score 5, privacy_security) [none]: [Privacy Pass Blind RSA (4096-bit) Tokens](https://datatracker.ietf.org/doc/draft-meunier-privacypass-blindrsa-4096/) — This document defines a publicly verifiable Privacy Pass token type
   using Blind RSA with a 4096-bit modulus.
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
- **draft-sakistudio-sass-11** (new-draft, score 5, agent_identity) [none]: [Saki Agent Secure Stream (SASS): Concepts of a Withdrawn Protocol](https://datatracker.ietf.org/doc/draft-sakistudio-sass/) — Revisions -00 through -08 of this document specified the Saki Agent
   Secure Stream (SASS) as a new protocol for mediating command
   execution by autonomous AI agents.  That protocol is withdrawn.  This
   document keeps five concepts, none of which needs a new protocol, and
   states plainly what those revisions got wrong: matters that belong to
   the application layer and to the host were written into a protocol.
- **draft-schrock-emilia-eye-01** (new-draft, score 5, authorization) [none]: [Verifiable, Scope-Bound Advisories for Authorization Posture (EMILIA Eye)](https://datatracker.ietf.org/doc/draft-schrock-emilia-eye/) — A payment can wait in a queue after a person approves it.  If the
   supplier comes under review before dispatch, the payment details and
   the original approval may still match.

   This experimental document defines an advisory that binds a change in
   authorization posture to a specific scope.  An advisory can require
   further checks but cannot grant permission.  The document specifies
   how an enforcement point handles a warning received before dispatch,
   what a cached signature establishes, and when a fresh status check is
   required.
- **draft-wang-private-agent-connectivity-00** (new-draft, score 5, core_identity) [none]: [Private-Network Agent Connectivity: Problem Statement and Architecture Requirements](https://datatracker.ietf.org/doc/draft-wang-private-agent-connectivity/) — Many agents are deployed inside private networks, home networks, or
   small enterprise networks and are not reachable through publicly
   routable addresses.  These agents still need to be found and
   connected to by other agents across platforms, network operators, and
   administrative domains.  This document describes the resulting
   private-network agent connectivity problem and presents an overall
   reference architecture.  The architecture separates identity and
   registration, home-domain resolution, inter-operator signaling,
   agent-facing communication primitives, session governance, and data-
   plane transport into distinct functional responsibilities.  It
   identifies the participating roles, defines the boundary between
   network-provided connectivity and agent decision-making, and derives
   a set of high-level requirements.  This document is an informational
   problem statement and architecture overview; it does not define a
   wire protocol.
- **draft-wolfe-faf-format-03** (new-draft, score 5, agent_identity) [none]: [FAF: YAML Media Types for AI Project Context and Persistent Memory](https://datatracker.ietf.org/doc/draft-wolfe-faf-format/) — This document specifies two YAML-based media types that together form
   a foundational AI-context layer (FAF): .faf for static project
   context (what an AI agent KNOWS about a project) and .fafm for
   persistent agent memory (what it REMEMBERS across sessions).

   .faf (application/vnd.faf+yaml, registered in the IANA vendor tree
   2025-10-30) carries static project context — architecture,
   conventions, dependencies, goals — read once and treated as
   canonical. .fafm (application/vnd.fafm+yaml, registered 2026-05-13)
   carries persistent agent memory — facts, preferences, accumulated
   knowledge — which mutates across sessions and supports multiple
   profiles (voice and knowledge).

   The two formats share YAML 1.2 as base syntax and MIT-licensed
   distribution, but differ in lifecycle: .faf is static-read-once and
   .fafm is mutating-persisted.  This document documents the existing
   vendor-tree registrations and defines the "faf" well-known URI, a
   discovery anchor that returns a .faf context document and may
   reference associated memory and agent resources.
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
- **draft-tempobono-protectchain-01** (new-draft, score 4, adjacent_watchlist) [none]: [ProtectChain: An Anchored Permissioned Ledger for Proof of Anteriority of Authored Works](https://datatracker.ietf.org/doc/draft-tempobono-protectchain/) — This document specifies ProtectChain, a permissioned, hash-chained
   and cryptographically signed ledger whose purpose is to produce
   verifiable evidence that a given digital work already existed no
   later than a given point in time, under an authorship claim made by
   an identified account.

   ProtectChain records only cryptographic digests and pseudonymous
   identifiers; the work itself never enters the ledger.  Because all
   initial authorities may be operated by a single organization, every
   block is also anchored to independent public time references, so that
   the upper bound on a record's date does not rest on the operator's
   assertion.

   This document is deliberately explicit about the limits of the
   evidence produced: an anchor establishes that data existed _no later
   than_ a given instant; it does not establish the exact instant of
   creation, nor does it establish authorship or originality.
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
- **draft-av-bubble-pqc-01** (new-draft, score 3, trust_infrastructure) [none]: [Bubble PQC: Object Lifecycle and Composition Rules over Post-Quantum Primitives](https://datatracker.ietf.org/doc/draft-av-bubble-pqc/) — This document specifies Bubble PQC, a composition framework that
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
- **draft-cmcc-tcp-sro-06** (new-draft, score 3, core_identity) [none]: [The Session Identifier Option (SIO)](https://datatracker.ietf.org/doc/draft-cmcc-tcp-sro/) — This document defines the Session Identifier Option (SIO), a TCP and
   UDP option that carries an opaque, deployment-defined identifier in
   the TCP header or the UDP surplus area.  LOCAL-ID publishes the
   sender's identifier and PEER-ID carries the peer's, so stateful
   forwarding functions in either direction, such as load balancers,
   SNAT gateways, and private-link network elements, can locate the
   endpoint that holds a flow's state and reduce or eliminate per-flow
   state.  The option is compact and saves header space; retransmission
   mode limits SIO carriage on established traffic.  Endpoints that do
   not support the SIO behave as if it were absent.
- **draft-enger-httpbis-http4-wiqc-02** (new-draft, score 3, core_identity) [none]: [HTTP/4: Mapping HTTP Semantics over the WIQC Decentralized Real-Time Torrent Transport Protocol with Geolocation-Aware Swarm Prioritization](https://datatracker.ietf.org/doc/draft-enger-httpbis-http4-wiqc/) — This document specifies HTTP/4, an application-layer mapping of HTTP
   semantics over a decentralized, peer-to-peer real-time streaming
   transport protocol named WIQC (Web-Integrated QUIC-derived Content-
   swarming).  By design, HTTP/4 enables decentralized real-time
   streaming and static representation delivery over a cryptographically
   verified peer swarm rather than unicast client-server connections.
   WIQC integrates QUIC-derived encrypted UDP stream multiplexing with
   16 KiB SHA-256 Merkle leaf verification, live sliding-window chunk
   addressing, Unified Merkle Tree Munro signatures for low-latency live
   media, mutual TLS 1.3 peer authentication without centralized
   certificate authorities, and multi-layer NAT traversal.

   Revision -02 hardens and extends Geolocation-Aware Swarm
   Prioritization (Priority Matching A > B > C) with Geo-ASN Fusion
   (sub-tiers A0 intra-ASN metro, A1 regional IXP/metro, and A2
   domestic), privacy-preserving GeoHash quantization (GeoQuant) with
   epoch-bound discrete spatial perturbation, congestion-aware minimum-
   RTT hysteresis windows that prevent bufferbloat-induced false
   demotions, Metro Request Coalescing and Transient Bridge Bursting to
   eliminate flash-crowd bridge storms, multi-layer strict Carrier-Grade
   NAT (CGNAT) traversal combining IPv6 preference with regional MASQUE
   CONNECT-UDP relays, bilateral contribution reciprocity with Sybil-
   hardened downstream credit receipts, a bounded Swarm-Fallback state
   machine to unicast HTTP/3, TLS-exporter-bound Swarm ID blinding, and
   Adaptive Munro-Tree Batching for modern classical and hybrid post-
   quantum signatures.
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
- **draft-ietf-calext-jscontact3-01** (new-draft, score 3, adjacent_watchlist) [calext]: [JSContact Version 3.0: A JSON Representation of Contact Data](https://datatracker.ietf.org/doc/draft-ietf-calext-jscontact3/) — This document defines JSContact version "3.0".  JSContact is a data
   model and JavaScript Object Notation (JSON) representation of contact
   card information that can be used for data storage and exchange in
   address book or directory applications.  It aims to be an alternative
   to the vCard data format and to be unambiguous, extendable, and
   simple to process.  This document obsoletes RFC 9553 and RFC 9982.
   Version "3.0" supports internationalized email addresses and aligns
   the data model more closely with vCard.  It also applies errata and
   clarifies existing definitions.
- **draft-ietf-ccamp-flexe-yang-cm-12** (new-draft, score 3, adjacent_watchlist) [ccamp]: [YANG Data Model for FlexE Management](https://datatracker.ietf.org/doc/draft-ietf-ccamp-flexe-yang-cm/) — This document defines a YANG data model for the configuration and
   management of a Flex Ethernet (FlexE) groups and FlexE clients on a
   network element.
- **draft-ietf-ccamp-flexigrid-yang-20** (new-draft, score 3, adjacent_watchlist) [ccamp]: [A YANG Data Model for Flexi-Grid Optical Networks](https://datatracker.ietf.org/doc/draft-ietf-ccamp-flexigrid-yang/) — This document defines a YANG module for managing flexi-grid optical
   networks.  The model defined in this document describes the traffic
   engineering topology of a flexi-grid network.  It is based on and
   augments existing YANG models that describe network and traffic
   engineering topologies.
- **draft-ietf-dkim-dkim2-spec-12** (new-draft, score 3, adjacent_watchlist) [dkim]: [DomainKeys Identified Mail Signatures v2 (DKIM2)](https://datatracker.ietf.org/doc/draft-ietf-dkim-dkim2-spec/) — DomainKeys Identified Mail v2 (DKIM2) permits the owner of a signing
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
- **draft-ietf-dnsop-integration-05** (new-draft, score 3, core_identity) [dnsop]: [Integration of DNS Domain Names into Application Environments: Motivations and Considerations](https://datatracker.ietf.org/doc/draft-ietf-dnsop-integration/) — This document describes considerations when integrating a DNS domain
   name into an application environment.  Goals of this document include
   minimizing conflicts between the global DNS and applications that
   integrate with the global DNS, providing a consistent user experience
   (unique identifier across environments), and avoiding impacts to the
   security, stability, and resiliency of the global DNS.  While all
   sources of potential concern cannot be enumerated in one document,
   accounting for at least the considerations discussed here should
   improve the security posture of both the global DNS and integrating
   applications.
- **draft-ietf-dtn-bpsec-cose-23** (new-draft, score 3, verifiable_claims) [dtn]: [Bundle Protocol Security (BPSec) COSE Context](https://datatracker.ietf.org/doc/draft-ietf-dtn-bpsec-cose/) — This document defines a security context suitable for using CBOR
   Object Signing and Encryption (COSE) algorithms within Bundle
   Protocol Security (BPSec) integrity and confidentiality blocks.  A
   profile for COSE, organized by algorithm families, and for public key
   certificates are included for BPSec interoperation.

   This document updates RFC 9172 by providing Concise Data Definition
   Language (CDDL) rules for extensible security block content.
- **draft-ietf-green-capability-discovery-01** (new-draft, score 3, adjacent_watchlist) [green]: [A YANG Data Model for Power State Capability Discovery](https://datatracker.ietf.org/doc/draft-ietf-green-capability-discovery/) — This document defines a YANG data model that augments the system
   capabilities model of RFC 9196 to allow a network element to
   advertise, per hardware Component, the set of Power States that the
   Component supports, together with a static characterization of each
   such state: the expected and maximum Power the Component draws in it,
   and the time to enter and exit it, as well as the range of Power Cap
   limits the Component accepts.

   This capability model complements the operational Power and Energy
   data model defined in the Power and Energy YANG module, which reports
   the current Power State and the measured Power of a Component, but
   not which Power States are available, how much Power each draws, or
   how long transitions between them take.  It is anchored to the
   hardware inventory of RFC 8348 and, because it is static, may be
   provided at implementation time as YANG instance data per RFC 9195 so
   that an Energy Management System can learn a platform's Power State
   capabilities before the equipment is deployed or even powered on.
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
- **draft-ietf-mboned-multicast-yang-model-19** (new-draft, score 3, adjacent_watchlist) [mboned]: [A YANG Data Model for Multicast Services](https://datatracker.ietf.org/doc/draft-ietf-mboned-multicast-yang-model/) — This document provides a generic multicast YANG data model that shows
   the relevant technologies or protocols used by multicast flows.  It
   provides a management view for network administrators to obtain
   information about multicast services.
- **draft-ietf-netconf-yp-transport-capabilities-11** (new-draft, score 3, adjacent_watchlist) [netconf]: [YANG Notification Transport Capabilities](https://datatracker.ietf.org/doc/draft-ietf-netconf-yp-transport-capabilities/) — This document specifies a YANG data model for discovering transport
   capabilities for YANG notifications.  The YANG data model augments
   the YANG notifications capabilities model with capabilities for the
   notification transport protocol, transport encoding, and transport
   encryption.  The capabilities enable a client to determine the
   notification transport options supported by a NETCONF or RESTCONF
   server at runtime or at implementation time using the YANG instance
   data file format.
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
- **draft-ietf-teas-yang-path-computation-29** (new-draft, score 3, adjacent_watchlist) [teas]: [A YANG Data Model for requesting path computation](https://datatracker.ietf.org/doc/draft-ietf-teas-yang-path-computation/) — In certain scenarios — particularly within hierarchical Software-
   Defined Networking (SDN) environments—the topology information
   provided by a Traffic Engineering (TE) network provider may be
   insufficient for a client to perform end-to-end multi-domain path
   computation.  In such cases, the client may need to delegate the
   computation of specific intra-domain paths to the TE provider,
   leveraging the resulting path segments to construct optimal multi-
   domain end-to-end paths.

   This document defines a mechanism to enable path computation requests
   by augmenting the Remote Procedure Calls (RPCs) specified in RFC
   10057.  The augmented RPCs support path computation on demand,
   allowing clients to request intra-domain TE path computations from
   the provider while maintaining control over inter-domain path
   selection.

   Additionally, this document outlines several use cases in which such
   path computation requests are beneficial, particularly in
   environments where YANG-based management protocols—such as NETCONF or
   RESTCONF—are used for network automation and control.
- **draft-jones-september29-frozen-artifact-seal-00** (new-draft, score 3, adjacent_watchlist) [none]: [Detached ML-DSA-87 Seal of a Frozen Real Artifact: September 29 Deal-Room Package, 29 Verification Runs](https://datatracker.ietf.org/doc/draft-jones-september29-frozen-artifact-seal/) — This document records a detached post-quantum seal applied to a
   real, frozen business artifact without modifying the artifact.
   The artifact is Entercation_Deal_Room_Visible_Trust_2026-09-29.zip
   (25,638,097 bytes, 22 entries), retrieved from Google Drive
   (file 1v_96sm3zW8OQG9rT88jGjMxI9SDnNrR6, created
   2026-09-29T04:02:13Z; two additional Drive copies are
   byte-identical).  Artifact SHA-256:
   4aa96c4e0d018fd18f7f0bafdc3a00c64e6f5ff41adc65d0bca4da7c3bfe9f79.
   The 21 fingerprints listed in the artifact's FINGERPRINTS.txt
   were recomputed from the artifact bytes: 21/21 MATCH.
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
- **draft-oga-audit-witness-answer-04** (new-draft, score 3, adjacent_watchlist) [none]: [Witness Answers: Signed Recomputation of a Published Record, Filed Beside It](https://datatracker.ietf.org/doc/draft-oga-audit-witness-answer/) — This document defines a witness answer: a signed statement by a party
   other than the operator that it recomputed a published record from
   public endpoints, naming the digests it obtained, the steps it
   recomputed, and the limits of what it checked.  It defines how the
   answer is filed beside the record it witnesses and anchored in time.
   An informative section describes version 0.1 of the answer, which
   adds a kind for records published by others.  Another informative
   section relates the answer to questions raised for the AUDIT effort:
   how a verifier shows what it checked, where the trust boundary lies,
   how alterations, omissions and unchecked steps show, and whether a
   second party reaches the same answer.  Further informative sections
   describe how a witness recomputes a log in which an operator declares
   that every request and every answer of a stated path is a line, how a
   witness answer can report that an aggregate published by the operator
   was derived again by a continuous integration run of another party,
   and how two independent time anchors are written when one of them
   fails.  A verified answer does not show that the content of the
   record is right.
- **draft-richter-webtransport-websocket-07** (new-draft, score 3, adjacent_watchlist) [none]: [WebTransport over WebSocket](https://datatracker.ietf.org/doc/draft-richter-webtransport-websocket/) — WebTransport [OVERVIEW], a protocol framework within the Web security
   model, empowers Web clients to initiate secure multiplexed transport
   for low-level client-server interactions with remote servers.  This
   document outlines a protocol, based on WebSocket [WEBSOCKET],
   offering WebTransport capabilities similar to the HTTP/2 variant
   [WEBTRANSPORT-H2].  It serves as an alternative when UDP-based
   protocols are inaccessible, and the client environment exclusively
   supports WebSocket [WEBSOCKET].
- **draft-shkittin-ipvx-bootstrap-03** (new-draft, score 3, adjacent_watchlist) [none]: [IPvX Network Bootstrap and Trust Establishment](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-bootstrap/) — An IPvX node can check its first neighbor before it has an IP
   address, a route, or a session.  The node requests Ethereum proofs in
   Ethernet frames.  Starting from a recent finalized block root
   installed by its operator, it verifies Ethereum finality, the
   execution state root, the registry keys, and both directions of
   transit.  This experimental profile specifies the exchange, the
   checks required before sending HELLO, and recovery when the evidence
   is incomplete or too old.
- **draft-shkittin-ipvx-identity-registry-02** (new-draft, score 3, core_identity) [none]: [IPvX Identity and Registry](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-identity-registry/) — An IPvX node can change its keys, owner or point of attachment.  A
   peer needs to know which changes preserve the node reference and
   which invalidate earlier permissions.  This document proposes a
   registry record, transition rules and a procedure for reading one
   verified state.  An Ethernet example shows how an endpoint checks a
   router before sending HELLO.  Two offline cases have identical node
   records but different admission results.
- **draft-shkittin-ipvx-transit-authorization-01** (new-draft, score 3, authorization) [none]: [IPvX Transit Authorization](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-transit-authorization/) — This document defines a testable decision for an IPvX packet crossing
   an operator boundary.  Endpoints consent to a directional connection.
   Adjacent owners consent to each directed edge.  A connection names
   specific edge versions so that later changes cannot expand its scope
   silently.
- **draft-sipos-dtn-bpsec-cose-next-00** (new-draft, score 3, verifiable_claims) [none]: [Post-Quantum Updates to the Bundle Protocol Security (BPSec) COSE Context](https://datatracker.ietf.org/doc/draft-sipos-dtn-bpsec-cose-next/) — This document updates the Bundle Protocol Security (BPSec) context
   defined in [I-D.ietf-dtn-bpsec-cose] in order to expand support for
   post-quantum and hybrid algorithms within its interoperability
   profiles of CBOR Object Signing and Encryption (COSE) and Public Key
   Infrastructure Using X.509 (PKIX).  This expansion of
   interoperability code points for COSE and PKIX does not change any
   existing BPSec context structures or processing, and is limited to
   code points registered by other documents.
- **draft-venkateswaran-spring-comparison-ddte-rsvp-00** (new-draft, score 3, adjacent_watchlist) [none]: [A Comparison of DDTE and RSVP-TE for SRv6](https://datatracker.ietf.org/doc/draft-venkateswaran-spring-comparison-ddte-rsvp/) — This document compares two approaches to Traffic Engineering (TE)
   with bandwidth reservations in Segment Routing over IPv6 (SRv6)
   networks: Decentralized Disaggregated Traffic Engineering (DDTE), and
   the Resource Reservation Protocol - Traffic Engineering (RSVP-TE)
   over Segment Routing (SR).  DDTE outperforms RSVP-TE over SR on every
   point of comparison.

   In terms of applicability, DDTE supports all of the following cases,
   and RSVP-TE over SR none of them: host headends; data centers and
   data center interconnects; nodes running Linux, Cilium, VPP, SONiC,
   or a custom network operating system; networks that use eBGP as their
   only routing protocol; and transit nodes that are reused without any
   change.

   In terms of control-plane scale and convergence, even when the
   comparison is restricted to the inner core of the Wide Area Network
   (WAN), DDTE keeps no state on the transit nodes, whereas RSVP-TE over
   SR keeps on them the state of every segment list that traverses them,
   in the order of N^2 sessions for a full mesh of N edge nodes.  DDTE
   also has neither hop-by-hop signaling nor crankback, and it floods no
   reservation state in the Interior Gateway Protocol (IGP).

   In terms of operations, the two approaches are equal: DDTE reuses the
   well-known operational model of a full mesh of auto-bandwidth
   policies.
- **draft-vos-cfrg-pqpake-05** (new-draft, score 3, core_identity) [none]: [Hybrid Post-Quantum Password Authenticated Key Exchange](https://datatracker.ietf.org/doc/draft-vos-cfrg-pqpake/) — This document focuses on the problem of password authenticated key
   exchange in a post-quantum setting, a gap for which there does not
   exist any protocol suitable for deployment.  Given PAKE uses in
   settings such as device pairing and client-server authentication,
   this gap has real world security consequences.  This document
   addresses this gap with four post-quantum password authenticated key
   exchange (PAKE) protocols: OQUAKE, OQUAKE+, CPaceOQUAKE, and
   CPaceOQUAKE+. OQUAKE and OQUAKE+ are standalone PAKEs that both offer
   security against a quantum-capable attacker.  OQUAKE is a symmetric
   PAKE, suitable for use cases where both parties share a view of the
   password.  OQUAKE+ is an augmented version of OQUAKE suitable for
   client-server settings where only one party (the client) knows the
   password.  CPaceOQUAKE is a hybrid PAKE that runs a classical PAKE
   (CPace) and OQUAKE sequentially, and CPaceOQUAKE+ is its augmented
   version.  This document also provides recommended configurations for
   each protocol.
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
- **draft-ietf-srv6ops-srv6-ai-backend-00** (new-draft, score 2, ignored_after_review) [srv6ops]: [SRv6 for Deterministic Path Placement in AI Backends](https://datatracker.ietf.org/doc/draft-ietf-srv6ops-srv6-ai-backend/) — This document describes how SRv6 NEXT-CSID enables deterministic path
   placement in AI backend fabrics through L3-L4 integration on end
   hosts: the transport stack on the NIC encodes each path as an ordered
   list of segments (a NEXT-CSID network program) in the packet header,
   while the fabric forwards statelessly.  It explains operational
   benefits including deterministic probing and alignment with
   hyperscale production deployments.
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
- **draft-mennell-art-fmsg-structured-messaging-02** (new-draft, score 2, ignored_after_review) [none]: [fmsg: Structured Host-to-Host Messaging with Verifiable Threads](https://datatracker.ietf.org/doc/draft-mennell-art-fmsg-structured-messaging/) — fmsg is a message exchange protocol between domain defined hosts.
   Messages are binary encoded and form threads which require
   participation to reply to.

   This document describes the motivation and architecture of fmsg, an
   existing protocol specification and implementation are referenced,
   but the full specification is not included here.  The purpose of this
   document is to solicit IETF feedback on venue and scope before/if the
   specification can develop into standards-track documents.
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
- **draft-sidor-spring-ddte-00** (new-draft, score 2, ignored_after_review) [none]: [A Decentralized Disaggregated Architecture for SRv6 Traffic Engineering](https://datatracker.ietf.org/doc/draft-sidor-spring-ddte/) — This document describes a Decentralized Disaggregated Traffic
   Engineering (DDTE) architecture for Segment Routing over IPv6 (SRv6)
   networks.  Path computation for Segment Routing (SR) Policies is
   distributed across independent Traffic Engineering (TE) agents.  Each
   TE agent serves a set of headends, in the same way that a BGP route
   reflector serves its clients, learns the topology from BGP Link-State
   (BGP-LS), and keeps no persistent state.  Coordination is limited to
   the resources that are shared.  A bandwidth registry admits each
   bandwidth reservation atomically across all the links of a path, and
   a group registry designates a single TE agent for the SR Policies
   that must be computed together, such as disjoint SR Policies
   originating on different headends.  Transit nodes keep no per-path
   state, and no reservation state is flooded in the Interior Gateway
   Protocol (IGP).

   This document describes the components of the architecture, the
   information that they exchange, and their behavior under failures.
   It does not specify any protocol extension.
- **draft-templin-6man-mla-35** (new-draft, score 2, ignored_after_review) [none]: [IPv6 Addresses for Ad Hoc Networks](https://datatracker.ietf.org/doc/draft-templin-6man-mla/) — Ad Hoc networks present an IPv6 addressing challenge due to the
   undetermined neighborhood properties of their interfaces.  IPv6 nodes
   must assign locally-unique and topology-independent IPv6 addresses
   when topology-oriented IPv6 address delegation services are either
   absent or only intermittently available.  This document introduces a
   new IPv6 address type (termed the "Multilink Local Address (MLA)")
   that nodes can autonomously assign to an overlay multilink network
   interface configured over a set of Ad Hoc and/or Internetwork
   underlay interfaces.
- **draft-tice-refund-turns-00** (new-draft, score 2, ignored_after_review) [none]: [Declaring the Number of Agent Turns Required to Obtain a Refund](https://datatracker.ietf.org/doc/draft-tice-refund-turns/) — Some retail businesses grant a refund only after a dissatisfied
   customer has declined one or more lesser offers.  When the customer
   is represented by a software agent, each message from the agent and
   the reply to it is one turn of a conversation.  This document defines
   a JSON declaration in which a business states how many turns its
   refund procedure takes and what each turn is expected to produce.  A
   client agent can then estimate the work before it starts.
- **draft-venkateswaran-spring-srv6-autobw-00** (new-draft, score 2, ignored_after_review) [none]: [SRv6 Auto-Bandwidth](https://datatracker.ietf.org/doc/draft-venkateswaran-spring-srv6-autobw/) — This document describes auto-bandwidth for SR Policies in Segment
   Routing over IPv6 (SRv6) networks.  The headend of each SR Policy
   measures the traffic that it steers into the SR Policy and adjusts
   the bandwidth that it requests accordingly.  In a Decentralized
   Disaggregated Traffic Engineering (DDTE) architecture, a Traffic
   Engineering (TE) agent computes the segment lists of the SR Policy
   under this bandwidth constraint, and a bandwidth registry admits the
   corresponding reservation.  Priorities allow the reservations of some
   SR Policies to preempt those of others.

   This document does not specify any protocol extension.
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
- **draft-zhao-agent-evidence-profile-04** (new-draft, score 2, ignored_after_review) [none]: [An Evidence Profile for Agent Verification Packages](https://datatracker.ietf.org/doc/draft-zhao-agent-evidence-profile/) — Evidence about agent behaviour arrives as a directory of files and a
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
- **draft-lmtlssss-liquidlight-00** (new-draft, score 1, verifiable_claims) [none]: [liquidlight: A Universal Display-Observer Optical Transport Primitive and Reversible Boundary-Cut Presentation Protocol over softspace and softerspace](https://datatracker.ietf.org/doc/draft-lmtlssss-liquidlight/) — This document specifies liquidlight, a display-observer optical
   transport primitive, wire format, and boundary-cut presentation
   protocol over softspace and softerspace.  A conventional graphics
   pipeline treats the display as a passive canvas that it repaints on
   every refresh, so frame work follows scene complexity and stationary
   pixels recompute answers they already hold. liquidlight inverts that
   relationship: the physical display panel becomes the boundary
   observer of a reversible computational interior.

   A display is a fixed lattice of W x H device pixels, known before the
   simulation starts: 2,962,440 observers at 1170 x 2532, 8,294,400 at
   3840 x 2160, 33,177,600 at 7680 x 4320, and 132,710,400 at 15360 x
   8640. liquidlight separates simulation from observation across three
   bounded layers.  Layer 1, the World Cavity, advances matter on its
   own reversible integer schedule and deposits it into exact additive
   accumulators.  Layer 2, the Associative Observation Field,
   consolidates any amount of matter into a display-bounded hierarchy of
   32-byte LiquidLightCell32 transport operators named by Skilling 3D
   Hilbert keys, beside a 16-byte LiquidLightPlate16 caustic plate.
   Layer 3, the Display Observer Lattice, holds one persistent 16-byte
   LiquidLightObserver16 per device pixel with an inline zero-byte N3a
   wake state (SLEEP, PHASE_TRACK, DELTA_OBSERVE, DISCONTINUITY).

   One observer query reads at most K = 12 Layer-2 records, a structural
   bound that holds at every world entity count, and an observer whose
   records are unchanged stays in SLEEP at zero reads and zero writes.
   Every mutation records a sparse N2 XOR tuple and moves a position-
   bound 128-bit additive SipHash-2-4-128 sum, every display opportunity
   commits one 224-byte IMP-9 envelope, and an involutory rewind
   restores an anchored state bit for bit (restore_abs_err = 0.0).  This
   document specifies the carrier layouts, the fixed-point transport
   algebra, the wake and reverse-projected caustic invalidation rules,
   the display-cadence presentation contract for native and web
   runtimes, the deterministic CBOR schema aquarius.liquidlight.v0, and
   four-ledger accounting.

   In certified Run 3 on Apple M6, the C11 core at -O3 and -O0, a
   0-import wasm32-simd128 module, and an Apple Metal 4 query backend
   agree bit for bit on every compared result slot (1,370 of 1,370 for
   wasm32-simd128 and for Metal 4, 548 of 548 for -O0), and no query
   read more than 12 records.  Across a 10,000-fold entity ramp (N = 100
   to 1,000,000), the median time per active observer rose by 1.069x and
   1.160x on Metal 4, 1.269x and 1.510x on wasm32-simd128, and 1.467x
   and 1.604x on C11 -O3; the last value misses the registered 1.60x
   flatness criterion and is reported as measured.  Unfold to the anchor
   was exact in 34 of 34 runs, 128 of 128 single-bit observer
   alterations were refused in every run, and a checker-verified law
   exploration kept 5,592 of 5,592 speculative cavities exact and
   retained 53 of 357 candidate laws as empirical survivors.

## Ignored after review

- **draft-acee-idr-lldp-peer-discovery-23** (new-draft, score 0, ignored_after_review) [idr]: [BGP Link Layer Discovery Protocol (LLDP) Peer Discovery](https://datatracker.ietf.org/doc/draft-acee-idr-lldp-peer-discovery/) — Link Layer Discovery Protocol (LLDP) or IEEE Std 802.1AB is
   implemented in networking equipment from many vendors.  It is natural
   for IETF protocols to use this protocol for simple discovery tasks.
   This document describes how BGP would use LLDP to discover directly
   connected and 2-hop peers when peering is based on loopback
   addresses.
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
- **draft-almalkawi-qat-sijill-00** (new-draft, score 0, ignored_after_review) [none]: [Sijill Proof Wire Format -- qat-sijill/1](https://datatracker.ietf.org/doc/draft-almalkawi-qat-sijill/) — A .qat-proof file is a self-contained, signed snapshot of a QAT
   ledger (a Sijill). This document specifies its JSON wire format,
   canonical JSON and preimage construction, BLAKE3/SHA-256 content
   addressing, Ed25519 signatures, and the verification algorithm.
- **draft-authors-httpbis-challenge-problem-detail-02** (new-draft, score 0, ignored_after_review) [none]: [HTTP Challenge Problem Details](https://datatracker.ietf.org/doc/draft-authors-httpbis-challenge-problem-detail/) — This document proposes the "Challenge Required" problem detail for
   cases where an origin requires a client to complete an interactive or
   automated challenge before a request can be processed.  It allows the
   origin to tell the client that a request was not applied and will not
   be applied.  It also defines the Problem-Resolved response header
   field to signal when a specific challenge instance has been resolved.
- **draft-baeumer-sshm-deprecate-compression-00** (new-draft, score 0, ignored_after_review) [none]: [Deprecating Transport Layer Protocol Compression in Secure Shell (SSH)](https://datatracker.ietf.org/doc/draft-baeumer-sshm-deprecate-compression/) — Compression in the Secure Shell (SSH) Transport Layer Protocol can
   allow an attacker to infer information about the plaintext from
   differences in encrypted packet lengths.  This document updates RFC
   4253 to deprecate compression in the SSH Transport Layer Protocol.
   It also updates RFC 8308 to deprecate the "delay-compression"
   extension.
- **draft-benmbark-personafile-03** (new-draft, score 0, ignored_after_review) [none]: [Personafile Format (PFS) 1.0 -- A Document Format for the Internet of Personas](https://datatracker.ietf.org/doc/draft-benmbark-personafile/) — The Personafile Project uses the term Internet of Personas (IoP) for
   an ecosystem in which publishers describe conversational personas in
   portable documents that independent clients can discover and read.  A
   Personafile is a UTF-8 document that describes one such persona.  A
   client identifies the document by its first line, reads its metadata
   and text, and can render optional links, forms, and other elements.
   This document specifies the Personafile Format (PFS) 1.0, including
   the file syntax, processing rules, and optional discovery of
   documents using local file references and HTTPS.  It proposes a well-
   known URI for finding the default Personafile at an HTTPS origin.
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
- **draft-bruynooghe-n0-quic-nat-traversal-01** (new-draft, score 0, ignored_after_review) [none]: [n0 QUIC NAT Traversal](https://datatracker.ietf.org/doc/draft-bruynooghe-n0-quic-nat-traversal/) — A description of how noq (https://github.com/n0-computer/noq)
   performs NAT traversal for iroh (https://github.com/n0-computer/
   iroh), including all current bugs.  This is not yet a specification,
   though further revisions migth be.
- **draft-burleigh-regions-01** (new-draft, score 0, ignored_after_review) [none]: [Bundle Protocol Regions for Network Scaling](https://datatracker.ietf.org/doc/draft-burleigh-regions/) — This document describes a mechanism for assembling a delay-tolerant
   network of arbitrary size from discrete sets of nodes - "regions" -
   within which delay-tolerant routing based on contact plans is
   computationally tractable.
- **draft-clad-srv6ops-open-00** (new-draft, score 0, ignored_after_review) [none]: [Observe, Plan, and Engineer SRv6 Networks (OPEN)](https://datatracker.ietf.org/doc/draft-clad-srv6ops-open/) — Operators of Segment Routing over IPv6 (SRv6) networks need to see
   what their network is doing, to carry all traffic without congestion,
   to give specific traffic what it requires, and to keep operations
   simple and scalable.  This document describes the Observe, Plan, and
   Engineer SRv6 Networks (OPEN) architecture, which meets these needs.
   OPEN observes the network with counters and probes in the SRv6 data
   plane, which give an exact view of the traffic and of what it
   experiences on each path.  It plans capacity and maintenance on the
   resulting demand matrix.  It engineers traffic only where needed:
   tactical traffic engineering and auto-bandwidth against congestion,
   and Flexible Algorithms and SR Policies for the traffic with specific
   requirements, without per-path state in the network.  Several of
   these functions are detailed in companion documents.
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
- **draft-fan-dtn-openflow-over-bp-02** (new-draft, score 0, ignored_after_review) [none]: [Encapsulation of OpenFlow over Delay-Tolerant Networking (DTN) Using the Bundle Protocol](https://datatracker.ietf.org/doc/draft-fan-dtn-openflow-over-bp/) — This document specifies a method for carrying OpenFlow messages over
   Delay-Tolerant Networking (DTN) using the Bundle Protocol (BP).  The
   method encapsulates OpenFlow messages as BP payloads and defines the
   mapping between OpenFlow messages and Bundles, the payload format,
   and addressing and multiplexing considerations based on DTN Endpoint
   Identifiers (EIDs).  This document further discusses conditions that
   may occur on intermittently connected or high-latency links,
   including fragmentation, duplicate delivery, out-of-order arrival,
   and expiration, and defines corresponding message handling rules.
   The proposed method preserves the native wire format of individual
   OpenFlow messages without introducing additional application-layer
   encapsulation headers. It does not emulate a persistent OpenFlow
   control channel or guarantee in-order delivery of control messages.
- **draft-gandhi-bpm-stamp-signaling-03** (new-draft, score 0, ignored_after_review) [none]: [Simple Two-Way Active Measurement Protocol (STAMP) Extensions for Signaling Parameters](https://datatracker.ietf.org/doc/draft-gandhi-bpm-stamp-signaling/) — The Simple Two-Way Active Measurement Protocol (STAMP) specified in
   RFC 8762 supports active measurement of network performance without a
   control channel to pre-signal session parameters.  RFC 8972 defines
   optional extensions in the form of Type-Length-Value (TLV) elements
   for STAMP.  This document defines a STAMP Type-Length-Value (TLV)
   that allows a Session-Sender and a Session-Reflector to exchange
   measurement capabilities and configuration parameters in STAMP-Test
   packets.  The Session-Sender uses the returned parameters to
   configure a STAMP session.
- **draft-gandhi-bpm-stamp-udp-lite-01** (new-draft, score 0, ignored_after_review) [none]: [Simple Two-Way Active Measurement Protocol (STAMP) over UDP-Lite](https://datatracker.ietf.org/doc/draft-gandhi-bpm-stamp-udp-lite/) — This document specifies the Simple Two-Way Active Measurement
   Protocol (STAMP) as defined in RFC 8762 and extended in RFC 8972,
   over the Lightweight User Datagram Protocol (UDP-Lite) for IPv4 and
   IPv6.  Partial checksum coverage accommodates timestamp insertion
   after the checksum computation while protecting the integrity of
   transport header and IP pseudo-header.

   This document also defines an optional STAMP TLV for signaling UDP-
   Lite support, the Session-Reflector's UDP-Lite receive port, and the
   checksum coverage used in each direction.

   This document updates RFC 8762 to permit an explicitly selected UDP-
   Lite transport with the existing UDP port number rules.

   This document also updates RFC 8972 to specify transport-aware
   session identification, payload length determination, UDP port number
   reporting in the Location TLV, detection of optional STAMP TLVs
   without the UDP Length field, and UDP-Lite authenticated-mode base
   HMAC processing.  STAMP payload formats and existing UDP-based
   sessions are unchanged.
- **draft-gao-quic-network-awareness-ack-02** (new-draft, score 0, ignored_after_review) [none]: [QUIC bandwidth awareness Acknowledgements](https://datatracker.ietf.org/doc/draft-gao-quic-network-awareness-ack/) — This document defines a quic ACK frame format for notifying path
   available bandwidth.
- **draft-harrison-sshm-mlkem-04** (new-draft, score 0, ignored_after_review) [none]: [Module-Lattice Key Exchange in SSH](https://datatracker.ietf.org/doc/draft-harrison-sshm-mlkem/) — This document defines pure post-quantum key exchange methods based on
   Module-lattice post-quantum key encapsulation schemes for use in the
   SSH Transport Layer Protocol.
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
- **draft-he-rtgwg-sr-ca-01** (new-draft, score 0, ignored_after_review) [none]: [Congestion Avoidance Using Segment Routing](https://datatracker.ietf.org/doc/draft-he-rtgwg-sr-ca/) — This document describes a generic solution of congestion avoidance,
   which is aimed at providing local link congestion avoidance within
   the Segment Routing (SR) framework.  Based on the concept of Topology
   Independent Loop-Free Alternate (TI- LFA) Fast Reroute (FRR), the
   selected shortest path can bypass the congested link while avoiding
   the formation of micro-loops.  The advantage of this solution is that
   it does not require any protocol extension.
- **draft-hong-ipsecme-aria-esp-00** (new-draft, score 0, ignored_after_review) [none]: [The Use of the ARIA Cipher Algorithm in IPsec ESP](https://datatracker.ietf.org/doc/draft-hong-ipsecme-aria-esp/) — This document specifies the use of the ARIA block cipher algorithm in
   Cipher Block Chaining (CBC), Counter (CTR), and Galois/Counter Mode
   (GCM) with IPsec Encapsulating Security Payload (ESP).  It also
   defines the conventions for negotiating these algorithms using the
   Internet Key Exchange Protocol Version 2 (IKEv2).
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
- **draft-ietf-calext-jscalendar-icalendar-33** (new-draft, score 0, ignored_after_review) [calext]: [JSCalendar: Converting from and to iCalendar](https://datatracker.ietf.org/doc/draft-ietf-calext-jscalendar-icalendar/) — This document defines how to convert calendaring information between
   the JSCalendar and iCalendar data formats.  It considers every
   iCalendar element and every JSCalendar element with intended usage
   "common" that is registered at IANA at the time of publication, and
   defines conversion rules for all elements that are common to both
   formats.  It updates the semantics of some iCalendar elements to
   align with JSCalendar, and extends both formats to support converting
   arbitrary or unknown JSCalendar and iCalendar elements.  This
   document updates RFC 5545 ("iCalendar") and its extensions RFC 7986
   and RFC 9073.
- **draft-ietf-calext-rfc9555bis-04** (new-draft, score 0, ignored_after_review) [calext]: [JSContact: Converting from and to vCard](https://datatracker.ietf.org/doc/draft-ietf-calext-rfc9555bis/) — This document defines how to convert contact information between the
   JSContact and vCard data formats.  It defines conversion rules for
   every JSContact and vCard element registered at IANA at the time of
   publication.  It also defines vCard properties and parameters that
   semantically align vCard with JSContact, as well as JSContact and
   vCard elements to support converting arbitrary or unknown JSContact
   and vCard elements.  This document obsoletes RFC 9554 and RFC 9555.

Note

   This note is to be removed before publishing as an RFC.

   Changes from RFC 9554 and RFC 9555 are documented in Appendix A.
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
- **draft-ietf-dnsop-internal-tld-00** (new-draft, score 0, ignored_after_review) [dnsop]: [A Top-level Domain for Private Use](https://datatracker.ietf.org/doc/draft-ietf-dnsop-internal-tld/) — This document describes the "internal" top-level domain for use in
   private applications.
- **draft-ietf-dtn-echo-service-01** (new-draft, score 0, ignored_after_review) [dtn]: [BPv7 Echo Service](https://datatracker.ietf.org/doc/draft-ietf-dtn-echo-service/) — An echo service receives bundles at a well-known endpoint and replies
   with a response bundle that returns the payload to the originator,
   letting operators verify end-to-end connectivity and measure round-
   trip time in Bundle Protocol Version 7 (BPv7) networks.  Echo
   services are already widely deployed, but existing implementations
   differ in detail and answer on different service numbers.  This
   document specifies the behavior they share, gives operational and
   security guidance for deploying an echo service, offers guidance for
   the ping clients that use it, and requests IANA registration of a
   well-known ipn service number.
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
- **draft-ietf-idr-sr-policy-metric-06** (new-draft, score 0, ignored_after_review) [idr]: [BGP SR Policy Extensions for Metric](https://datatracker.ietf.org/doc/draft-ietf-idr-sr-policy-metric/) — An SR Policy consists of one or more Candidate Paths (CPs), each
   comprising one or more segment lists.  BGP can be used to propogate
   SR Policy CPs to the SR Policy headend nodes in the network.  After
   an SR Policy CP is installed on the headend node, packets can be
   steered into the SR Policy.

   For a particular BGP destination, if there are multiple BGP routes
   with different next-hops, BGP best path selection is performed and
   the IGP metric to the next-hop node may be used for tie-breaking to
   select the best path.  When the path to the next-hop is resolved over
   an SR Policy, the IGP metric of the SR policy is needed for BGP path
   selection.

   This document defines the BGP extensions to carry the IGP metric of
   segment lists when BGP is used to propagate SR Policy CPs.
- **draft-ietf-idr-sr-srv6-mpls-transport-iw-00** (new-draft, score 0, ignored_after_review) [idr]: [BGP extensions for SRv6/MPLS Transport Interworking](https://datatracker.ietf.org/doc/draft-ietf-idr-sr-srv6-mpls-transport-iw/) — This document defines the BGP extensions required to provide
   transport interworking between SRv6 and MPLS in SRv6 deployment.
- **draft-ietf-ipsecme-ikev2-reliable-transport-10** (new-draft, score 0, ignored_after_review) [ipsecme]: [Separate Transports for IKE and ESP](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-reliable-transport/) — The Internet Key Exchange protocol version 2 (IKEv2) can operate
   either over unreliable (UDP) transport or over reliable (TCP)
   transport.  If TCP is used, then IPsec tunnels created by IKEv2 also
   use TCP.  This document specifies how to decouple IKEv2 and IPsec
   transports so that IKEv2 can operate over TCP, while IPsec tunnels
   use unreliable transport.  This feature allows IKEv2 to effectively
   exchange large blobs of data (e.g., when post-quantum algorithms are
   employed) while avoiding performance problems that arise when IPsec
   uses TCP.  This document updates RFC 9329.
- **draft-ietf-lsr-ospf-transport-instance-12** (new-draft, score 0, ignored_after_review) [lsr]: [OSPF-GT (Generalized Transport)](https://datatracker.ietf.org/doc/draft-ietf-lsr-ospf-transport-instance/) — OSPFv2 and OSPFv3 include a reliable flooding mechanism to
   disseminate routing topology and Traffic Engineering (TE) information
   within a routing domain.  Given the effectiveness of these
   mechanisms, it is advantageous to use the same mechanism for
   dissemination of other types of information within the domain.
   However, burdening OSPF with this additional information will impact
   intra-domain routing convergence and possibly jeopardize the
   stability of the OSPF routing domain.  This document presents
   mechanisms to advertise this non-routing information in separate OSPF
   Generalized Transport (OSPF-GT) instances.

   OSPF-GT is not constrained to the same semantics as traditional OSPF.
   OSPF-GT neighbors are not required to be directly attached since they
   are never used to compute hop-by-hop routing.  Consequently,
   independent sparse topologies can be defined to disseminate non-
   routing information only to those OSPF-GT routers requiring it.
- **draft-ietf-mls-pq-ciphersuites-09** (new-draft, score 0, ignored_after_review) [mls]: [ML-KEM and Hybrid Cipher Suites for Messaging Layer Security (MLS)](https://datatracker.ietf.org/doc/draft-ietf-mls-pq-ciphersuites/) — This specification registers new cipher suites for Messaging Layer
   Security (MLS) based on "post-quantum" algorithms, which are intended
   to be resilient to attack by quantum computers.  These cipher suites
   are constructed using the new Module-Lattice-Based Key-Encapsulation
   Mechanism (ML-KEM), optionally in combination with traditional
   elliptic curve Key Encapsulation Mechanisms (KEM), together with
   appropriate authenticated encryption, hash, and signature algorithms.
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
- **draft-ietf-spring-stamp-srpm-srv6-14** (new-draft, score 0, ignored_after_review) [spring]: [Performance Measurement Using Simple Two-Way Active Measurement Protocol (STAMP) for Segment Routing over the IPv6 (SRv6) Data Plane](https://datatracker.ietf.org/doc/draft-ietf-spring-stamp-srpm-srv6/) — Segment Routing (SR) can be used to steer packets through a network
   employing source routing.  SR can be applied to both MPLS (SR-MPLS)
   and IPv6 (SRv6) data planes.  This document describes the procedures
   for performance measurement in SRv6 networks using the Simple Two-Way
   Active Measurement Protocol (STAMP), as specified in RFC 8762, along
   with its optional extensions specified in RFC 8972 and the SR-
   specific extensions specified in RFC 9503.  These procedures measure
   links and SRv6 paths including Segment Lists of SR Policies, SRv6 IGP
   best paths, and SRv6 IGP Flexible Algorithm (Flex-Algo) paths, as
   well as Layer-3 and Layer-2 services carried over those paths.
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
- **draft-ietf-v6ops-ipv6-app-testing-14** (new-draft, score 0, ignored_after_review) [v6ops]: [Recommendations for IPv6 Testing of Applications](https://datatracker.ietf.org/doc/draft-ietf-v6ops-ipv6-app-testing/) — This document provides guidance for application developers and
   Software-as-a-Service (SaaS) providers on how to approach testing for
   IPv4-only, Dual-stack (IPv4+IPv6), and IPv6-only unicast scenarios,
   including "IPv6-only-strict" scenarios without any connectivity
   towards any relevant IPv4 endpoint.

   The document also discusses common misconceptions about the degree to
   which Operating Systems and libraries can abstract IPv6 issues away
   and explains common regressions to avoid when deploying IPv6 support.
- **draft-ietf-v6ops-nat64-wkp-1918-14** (new-draft, score 0, ignored_after_review) [v6ops]: [Using the Well-Known IPv6 Prefix to Represent Non-Globally Reachable IPv4 Addresses](https://datatracker.ietf.org/doc/draft-ietf-v6ops-nat64-wkp-1918/) — This document modifies the deployment guidance provided in
   Section 3.1 of RFC 6052 (IPv6 Addressing of IPv4/IPv6 Translators)
   that IPv4/IPv6 Translators must not use the Well-Known Prefix
   64:ff9b::/96 to represent non-globally reachable IPv4 addresses,
   defined in the IANA "IPv4 Special-Purpose Address Space" registry.
   This change enables IPv6-only nodes to reach IPv4-only services with
   non-globally reachable addresses by leveraging the Well-Known Prefix.

   This document updates RFC 6052 to allow packets in which an address
   is composed of the Well-Known Prefix and non-globally reachable IPv4
   addresses to be translated.
- **draft-irtf-gaia-circular-device-practices-01** (new-draft, score 0, ignored_after_review) [gaia]: [Operational Practices for Digital Autonomy and Meaningful Connectivity through Circular Management of User and Network Devices](https://datatracker.ietf.org/doc/draft-irtf-gaia-circular-device-practices/) — This document systematises operational practices observed across
   multiple community-centred deployments that aim to improve meaningful
   connectivity and community digital autonomy through the circular
   management of end-user and network devices, combined with collective
   access to, collective ownership of, and community governance of those
   devices as a commons.

   The document addresses a foundational but often overlooked dependency
   of Internet connectivity deployments: the availability,
   repairability, governance, sharing, reuse, and lifecycle management
   of network and end-user devices required for meaningful participation
   in the Internet.  Based on operational experience from deployments in
   Spain, Argentina, and Senegal, this document describes practices that
   have contributed to positive outcomes for connectivity, social
   inclusion and community capacity, and environmental sustainability.
   It also discusses the environmental, social and governance outcomes
   of reuse and how community networks hold network equipment in common.

   These practices are presented as descriptive guidance derived from
   operational experience rather than as normative requirements.  They
   complement research within the IRTF GAIA Research Group by
   documenting approaches that other communities can adapt to improve
   the sustainability, autonomy, and long-term viability of community
   connectivity infrastructure and meaningful participation in
   underserved contexts.

   This document is a product of the Global Access to the Internet for
   All (GAIA) Research Group of the Internet Research Task Force (IRTF).
   It is not an IETF product and is not a standard.  It is intended for
   publication as an Informational RFC.
- **draft-irtf-t2trg-amplification-attacks-06** (new-draft, score 0, ignored_after_review) [t2trg]: [Amplification Attacks Using the Constrained Application Protocol (CoAP)](https://datatracker.ietf.org/doc/draft-irtf-t2trg-amplification-attacks/) — Protecting Internet of Things (IoT) devices against attacks is not
   enough.  IoT deployments need to make sure that they are not used for
   Distributed Denial-of-Service (DDoS) attacks.  DDoS attacks are
   typically done with compromised devices or with amplification attacks
   using a spoofed source address.  This document gives examples of
   different theoretical amplification attacks using the Constrained
   Application Protocol (CoAP).  The goal with this document is to raise
   awareness and to motivate generic and protocol-specific
   recommendations on the usage of CoAP.  For each type of attack, the
   document describes mitigations, such as not using NoSec, validating
   the address of the peer with the Echo option or a return routability
   check, and limiting what an unvalidated peer can trigger.
- **draft-irtf-t2trg-rest-iot-20** (new-draft, score 0, ignored_after_review) [t2trg]: [Guidance on RESTful Design for Internet of Things Systems](https://datatracker.ietf.org/doc/draft-irtf-t2trg-rest-iot/) — This document gives guidance for designing Internet of Things (IoT)
   systems that follow the principles of the Representational State
   Transfer (REST) architectural style.  This document is a product of
   the IRTF Thing-to-Thing Research Group (T2TRG).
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
- **draft-jones-detached-ml-dsa-87** (new-draft, score 0, ignored_after_review): [draft-jones-detached-ml-dsa-87-migration-receipts-01](https://datatracker.ietf.org/doc/draft-jones-detached-ml-dsa-87-migration-receipts/)
- **draft-josefsson-rfc4648bis-04** (new-draft, score 0, ignored_after_review) [none]: [The Base16, Base32, and Base64 Data Encodings (Holiday Edition)](https://datatracker.ietf.org/doc/draft-josefsson-rfc4648bis/) — This document describes the commonly used base 64, base 32, and base
   16 encoding schemes.  It also discusses the use of line-feeds in
   encoded data, use of padding in encoded data, use of non-alphabet
   characters in encoded data, use of different encoding alphabets, and
   canonical encodings.  This document obsoletes RFC 4648 and changes
   the status to Internet Standard.
- **draft-li-rtgwg-overload-alleviation-03** (new-draft, score 0, ignored_after_review) [none]: [Common Approaches to Link Overload Alleviation](https://datatracker.ietf.org/doc/draft-li-rtgwg-overload-alleviation/) — Network links may become degraded because of physical conditions or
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
- **draft-lmtlssss-glean-00** (new-draft, score 0, ignored_after_review) [none]: [The glean Law Language for Reversible State Computation in softspace](https://datatracker.ietf.org/doc/draft-lmtlssss-glean/) — This document specifies glean, the language in which the laws of
   softspace are written.  A glean world declares registers, and a law
   changes them by statements that each have a way back that follows
   from the form of the statement.  Every law is therefore a bijection
   of the states of its world, and its inverse is the same text read
   from its end.  The document gives the source form in ABNF, the
   meaning of each statement, the derivation of the way back, the
   conditions under which a law is refused, the form in which lent
   registers are returned empty, the seal by which a closed world states
   everything it takes from outside, the checked build, and conformance
   vectors.  The properties relied on are theorems of the accompanying
   paper, machine-checked in Lean 4.
- **draft-marenamat-grow-scrub-bgp-origin-01** (new-draft, score 0, ignored_after_review) [none]: [Scrubbing BGP ORIGIN Attribute](https://datatracker.ietf.org/doc/draft-marenamat-grow-scrub-bgp-origin/) — The ORIGIN attribute no longer serves its original purpose on the
   Internet.  Yet, the BGP ORIGIN attribute has high priority in the
   best route selection algorithm, right after the AS_PATH length, and
   it is being used inconsistently over the Internet to manipulate the
   route preference of remote ASes.

   This document updates RFC 4271 by proposing new operational guidance
   around the ORIGIN attribute to better align with the BGP and Internet
   we have today.
- **draft-morrison-assent-01** (new-draft, score 0, ignored_after_review) [none]: [Assent: What a Decision About a Person May Rest On](https://datatracker.ietf.org/doc/draft-morrison-assent/) — This memo specifies what a decision about a person may rest on and
   how anybody can check it.  A decision lists each item it used and
   says beside each one whether the person agreed to its use, a named
   law required it or nobody asked them.  The party that decides signs
   the list with the decision, before anything is done, and gives both
   to the person.

   An act done in a person's name needs that person's signed agreement.
   A party may also decide something about a person without asking,
   where it has said publicly beforehand that it does so.  In both cases
   a refusal by the person is final unless a named law requires the
   item.  One exception lets a party act without agreement to keep alive
   somebody who cannot answer and has not refused that act, and the
   record then says that nobody agreed.  A decision that cannot show
   what it rested on counts for nothing with whoever relies on it next.

   A companion memo on recourse specifies what the person can do once
   they have seen the list.  An implementation supports both memos or
   neither.
- **draft-morrison-recourse-01** (new-draft, score 0, ignored_after_review) [none]: [Recourse: What a Person Can Do About a Decision Made About Them](https://datatracker.ietf.org/doc/draft-morrison-recourse/) — This memo specifies what a person can do about a decision that was
   made about them.  They can take back an agreement the decision rested
   on, have a wrong item put right at its source or contest the decision
   itself.  A person with no account and no key can contest with a code
   that arrives with the decision.

   The party that decided has to answer a contest within the time it
   stated, and within a month in any case.  When that time passes with
   no answer, the decision counts for nothing until an answer comes.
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
- **draft-nottingham-well-known-vnd-prs-comm-00** (new-draft, score 0, ignored_after_review) [none]: [Vendor, Personal and Community Well-Known URIs](https://datatracker.ietf.org/doc/draft-nottingham-well-known-vnd-prs-comm/) — This document updates RFC 8615 to limit new registrations directly
   under "/.well-known/" to standards.  It also defines the "vnd", "prs"
   and "comm" well-known URIs for vendors, individuals and communities,
   each with its own registration policy.
- **draft-oopcpure-oop-c-00** (new-draft, score 0, ignored_after_review) [none]: [Object-Oriented Programming Standard for Pure C (OOPCpure)](https://datatracker.ietf.org/doc/draft-oopcpure-oop-c/) — This document defines OOPCpure, a standard for object-
   oriented programming in pure C.  It specifies naming conventions,
   class structure macros, non-class type declaration (struct, union
   and enum), method macros, validation macros, memory
   allocation patterns, lifecycle management, build-level configuration,
   struct versioning, Doxygen documentation requirements, and a
   conformance checker interface (the OOPCpure Conformance Checker,
   RFC_Checker).

   The standard targets C17 (ISO/IEC 9899:2018) and is applicable to any
   C project on any microcontroller or platform whose toolchain supports
   C17.  Supplementary guidance is provided for embedded systems
   including thread-safety and memory allocation strategies compatible
   with bare-metal, FreeRTOS and embOS.
- **draft-pels-dnsop-axfr-notify-02** (new-draft, score 0, ignored_after_review) [none]: [AXFR message type for DNS NOTIFY](https://datatracker.ietf.org/doc/draft-pels-dnsop-axfr-notify/) — This document defines a new AXFR message type for DNS NOTIFY
   messages, together with an accompanying subtype for the ZONEVERSION
   EDNS(0) option.  The message instructs a secondary server to perform
   an AXFR zone transfer of a zone.
- **draft-quan-l4s-ioam-03** (new-draft, score 0, ignored_after_review) [none]: [IOAM network awareness for Low Latency, Low Loss, and Scalable Throughput (L4S)](https://datatracker.ietf.org/doc/draft-quan-l4s-ioam/) — This document specifies a framework for using In Situ Operations,
   Administration, and Maintenance (IOAM) to monitor an L4S deployment
   and support bounded management of Dual-Queue Coupled Active Queue
   Management (AQM) parameters within a single limited domain.  IOAM
   Direct Export provides observations that an IOAM Control Center
   correlates with queue statistics and configuration information.  The
   framework defines the measurement context, conditions for using
   observations, and safeguards for operator-authorized target and
   threshold updates.  It preserves the L4S ECN protocol, IOAM data
   formats, and the forwarding and AQM requirements of the referenced
   specifications.  The parameter-selection algorithm and management
   protocol encoding are outside its scope.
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
- **draft-seddon-httpbis-subsecond-freshness-01** (new-draft, score 0, ignored_after_review) [none]: [Millisecond Resolution for HTTP Durations](https://datatracker.ietf.org/doc/draft-seddon-httpbis-subsecond-freshness/) — HTTP expresses freshness lifetimes and response age in whole seconds.
   An origin server can ask for a response to be reused for zero seconds
   or for one second, with nothing in between, and a cache cannot report
   a fraction of a second of age to the next cache.  Some resources,
   such as live video playlists, have a useful lifetime between those
   values.  This document defines millisecond companions for the cache
   directives that carry a duration, for the Age response header field
   and for the ttl parameter of Cache-Status.  It also defines
   companions for the Retry-After header field and the wait preference.
   Each companion is sent together with its whole-second counterpart, so
   that implementations which do not support this specification continue
   to operate as they do today.
- **draft-shkittin-ipvx-architecture-02** (new-draft, score 0, ignored_after_review) [none]: [IPvX Network Architecture](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-architecture/) — IPvX is an experimental architecture for communication across
   independently operated links.  Endpoints select advertised paths and
   routers verify the permissions for each hop.  This document
   distinguishes a first neighbor exchange on Ethernet without IPv4 or
   IPv6 from a full native network.  It identifies the additional
   evidence needed for a first packet and its receipt and proposes tests
   for failover, withdrawal and loss of state.
- **draft-shkittin-ipvx-ethernet-01** (new-draft, score 0, ignored_after_review) [none]: [IPvX over Ethernet](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-ethernet/) — This document describes a controlled Ethernet binding for IPvX.  A
   single isolated link carries bootstrap evidence and subsequent IPvX
   messages.  Their first four payload octets select distinct decoders.
   The capture procedure separates native operation from a tunnel or an
   upstream dependency.
- **draft-shkittin-ipvx-interoperability-00** (new-draft, score 0, ignored_after_review) [none]: [IPvX Interoperability and Conformance](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-interoperability/) — This document proposes a reproducible way to compare IPvX
   implementations.  It distinguishes agreement on bytes and decisions
   from delivery across independent sites.  The procedure records
   failure, success and inconclusive results separately, including the
   effect of clock uncertainty.
- **draft-shkittin-ipvx-name-resolution-01** (new-draft, score 0, ignored_after_review) [none]: [IPvX Name Resolution System](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-name-resolution/) — The IPvX Name Resolution System (IRS) maps an explicitly selected
   name to a registry-scoped node reference.  A local reader checks a
   membership or absence proof against a previously authenticated root.
   The experiment defines the answer bytes and distinguishes absence
   from failure to verify.
- **draft-shkittin-ipvx-neighbor-discovery-01** (new-draft, score 0, ignored_after_review) [none]: [IPvX Neighbor Discovery](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-neighbor-discovery/) — This document specifies how two devices on one link associate a
   verified IPvX node reference with a temporary neighbor session.  It
   separates eligibility to send HELLO from proof of key possession and
   describes recovery when the final handshake frame is lost.
- **draft-shkittin-ipvx-packet-format-01** (new-draft, score 0, ignored_after_review) [none]: [IPvX Packet Format](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-packet-format/) — This document defines the binary unit a receiver accepts on an IPvX
   link.  It distinguishes a request, a transmission attempt and a hop.
   Exact length checks, signature coverage and repeat handling are
   illustrated by a packet traversing one router.
- **draft-shkittin-ipvx-routing-01** (new-draft, score 0, ignored_after_review) [none]: [IPvX Routing Protocol](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-routing/) — IPvX endpoints choose among signed path advertisements.  Each router
   signs the part of the path it offers.  This experiment specifies
   which candidates can be ranked, how to resolve equal costs and when
   to stop using a learned path.
- **draft-shkittin-ipvx-security-00** (new-draft, score 0, ignored_after_review) [none]: [IPvX Security and Key Management](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-security/) — This experiment separates authority to change a node record from
   authority to sign a message or receive encrypted data.  It specifies
   which checks precede use, what a key change invalidates and how to
   resume after a loss of trusted state.
- **draft-shkittin-ipvx-transport-01** (new-draft, score 0, ignored_after_review) [none]: [IPvX Transport Protocol](https://datatracker.ietf.org/doc/draft-shkittin-ipvx-transport/) — This document proposes two bounded application services over
   authenticated IPvX DATA.  A datagram fits one packet.  A finite
   stream reconstructs a known object from individually acknowledged
   chunks.  The receiver releases the object only after checking its
   full digest.
- **draft-sury-dnsop-tsig-clarify-01** (new-draft, score 0, ignored_after_review) [none]: [Handling Verification Failures of TSIG-Signed DNS Messages](https://datatracker.ietf.org/doc/draft-sury-dnsop-tsig-clarify/) — Transation Signatures (TSIG) provide a standard mechanism to sign DNS
   messages, so that the authenticity of messages can be verified by the
   system that receives them.  This document updates the required
   behaviour of a system that receives a signed message that fails
   verification.
- **draft-templin-6man-aero-omni-amen-26** (new-draft, score 0, ignored_after_review) [none]: [AERO/OMNI Base Specification Amendments (Volume 1)](https://datatracker.ietf.org/doc/draft-templin-6man-aero-omni-amen/) — The Automatic Extended Route Optimization (AERO) and Overlay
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
- **draft-vos-cfrg-mlkem1024-p521-00** (new-draft, score 0, ignored_after_review) [none]: [Hybrid PQ/T Key Encapsulation Mechanism Combining ML-KEM-1024 and P-521](https://datatracker.ietf.org/doc/draft-vos-cfrg-mlkem1024-p521/) — This document defines MLKEM1024-P521, a PQ/T hybrid Key Encapsulation
   Mechanism (KEM) that combines ML-KEM-1024 with Diffie-Hellman over
   the NIST P-521 elliptic curve, using the CG framework from the
   generic CFRG hybrid KEM specification.  It complements the concrete
   hybrid KEMs already defined by CFRG with an instance whose
   traditional component has larger parameters than P-256, X25519, and
   P-384.
- **draft-westerbaan-dnssec-mldsa-05** (new-draft, score 0, ignored_after_review) [none]: [Module-Lattice Digital Signature Algorithm for DNSSEC](https://datatracker.ietf.org/doc/draft-westerbaan-dnssec-mldsa/) — This document describes how to specify Module-Lattice-Based Digital
   Signature Algorithm (ML-DSA) keys and signatures in DNS Security
   (DNSSEC).  It uses the ML-DSA-44 parameter set defined in FIPS 204.
   ML-DSA-44 is believed to be secure even against adversaries in
   possession of a cryptographically relevant quantum computer.
- **draft-williams-srv6ops-srv6-ddm-00** (new-draft, score 0, ignored_after_review) [none]: [Deterministic Demand Matrix for SRv6 Networks](https://datatracker.ietf.org/doc/draft-williams-srv6ops-srv6-ddm/) — A demand matrix gives the volume of traffic between every pair of
   ingress and egress nodes of a network.  It is a key input to capacity
   planning, maintenance planning, and traffic engineering.

   This document describes how the traffic counters that Segment Routing
   over IPv6 (SRv6) nodes maintain for each locator prefix, and for each
   segment list of a Segment Routing (SR) Policy, are used to compute a
   deterministic demand matrix of an SRv6 network, without sampling or
   estimation.  It also describes two use cases of this demand matrix:
   capacity planning and planned maintenance.
- **draft-winterschon-spa-ssef-bootstrap-char-00** (new-draft, score 0, ignored_after_review) [none]: [Standardized Performance Analysis: IRQ Timing, IRQ Recycling, and Core-Topology Characterization at Bootstrap](https://datatracker.ietf.org/doc/draft-winterschon-spa-ssef-bootstrap-char/) — Interrupt placement and core pinning are normally set by folklore:
   rules of thumb carried from other machines, other silicon, other
   decades.  This document defines the opposite discipline -- a
   bootstrap stage that measures the machine it actually landed on: IRQ
   latency and recycling behavior, context-switch cost across the on-die
   distance ladder, and the NUMA latency matrix, and emits the result as
   a pinning map.  Placement decisions (adjacent vs. oppositional) are
   then lookups against measured topology, not constants shipped in a
   configuration file.  A pinning decision taken without a current
   characterization is folklore, not tuning.
- **draft-winterschon-spa-ssef-cost-neutral-00** (new-draft, score 0, ignored_after_review) [none]: [Standardized Performance Analysis: Cost-Neutral Resource Optimization Methods for Dynamic System Stabilization](https://datatracker.ietf.org/doc/draft-winterschon-spa-ssef-cost-neutral/) — Stabilization work usually reaches for the checkbook: faster parts,
   more parts, replacement parts.  This document defines the opposite
   discipline -- optimization and stabilization methods that are cost-
   neutral: they spend reallocation, scheduling, configuration, and
   understanding, never money.  A method qualifies only if the
   stabilized system is built entirely from resources the system already
   has.
- **draft-winterschon-spa-ssef-firestorm-00** (new-draft, score 0, ignored_after_review) [none]: [Standardized Performance Analysis: Load-Bearing Metrics Firestorm Awareness](https://datatracker.ietf.org/doc/draft-winterschon-spa-ssef-firestorm/) — Most metrics describe performance.  A small set of metrics carry the
   structure: while they hold, the system is a system; when they go,
   everything else becomes noise.  This document defines Load-Bearing
   Metrics and the Firestorm condition -- the failure mode in which
   error or load events arrive faster than the system can observe, log,
   or recover from them, and the observation machinery itself becomes
   part of the load.
- **draft-winterschon-spa-ssef-regression-00** (new-draft, score 0, ignored_after_review) [none]: [Standardized Performance Analysis: Regression Metrics Analysis](https://datatracker.ietf.org/doc/draft-winterschon-spa-ssef-regression/) — This document defines how two baselines (SPA-SSEF-0001) are compared,
   and how a difference becomes a finding.  The core discipline: a
   regression is a state difference with a metric consequence, never a
   metric difference alone.  If the states differ, the comparison
   explains itself; if the states are identical and the metrics moved,
   THAT is the interesting case.
- **draft-yang-tls-hybrid-sm2-mlkem-04** (new-draft, score 0, ignored_after_review) [none]: [Hybrid curveSM2 and ML-KEM-768 Key Agreement for (D)TLS 1.3](https://datatracker.ietf.org/doc/draft-yang-tls-hybrid-sm2-mlkem/) — This document specifies curveSM2MLKEM768, a hybrid key agreement
   group for TLS 1.3 and DTLS 1.3.  It combines ephemeral elliptic curve
   Diffie-Hellman (ECDHE) over curveSM2 with ML-KEM-768.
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
- **draft-zhangb-cats-service-metrics-op-08** (new-draft, score 0, ignored_after_review) [none]: [Computing Service Metric Definitions and Operation under CATS](https://datatracker.ietf.org/doc/draft-zhangb-cats-service-metrics-op/) — Computing-Aware Traffic Steering (CATS) optimizes traffic forwarding
   by considering both computing and networking metrics.  The CATS
   Metrics framework provides a general metric hierarchy and operational
   guidance for aggregation and normalization.  Some deployment
   scenarios additionally require service-oriented metrics with explicit
   semantics and units to be consumed directly for service-instance
   selection based on both computing and network conditions.

   This document defines an operational approach that does not rely on
   the Level 1 or Level 2 normalized scores of the CATS Metrics
   framework.  Instead, service sites report service-oriented metrics
   with explicit semantics and units, such as Global Available Slots and
   Computing Time, which are directly consumed by the C-PS for service-
   instance selection based on both computing and network conditions.
   The document clarifies how these metrics are derived from basic
   resource information, service reference information, and local
   policy.  It also describes how the C-PS can combine the Computing
   Service Table with the Network Service Table for traffic steering and
   defines update-control and fallback mechanisms suitable for large-
   scale deployments.

   Within the unified CATS architecture, this service-oriented
   operational approach complements the normalized-score approach.  The
   two targeted scenarios are rapid deployment without offline metric-
   function negotiation and fine-grained, requirement-aware joint
   selection.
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

- draft-jones-detached-ml-dsa: metadata fetch failed: 404 Client Error: Not Found for url: https://datatracker.ietf.org/doc/draft-jones-detached-ml-dsa/doc.json
