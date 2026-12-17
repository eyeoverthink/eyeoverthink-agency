# Phase index

Each phase records what was built, what changed, the patterns used, and running counts, so any agent (human or AI) can pick up where the last one left off.

| Phase | Title | Date |
|---|---|---|
| [1](PHASE-1.md) | Foundation: consolidated agency platform v1.0 | 2026-11-16 |
| [2](PHASE-2.md) | Proof: real-model benchmark, live mesh and MCP, token streaming, contest materials | 2026-11-16 |
| [3](PHASE-3.md) | Honest evolution: paired seeds, winner's-curse confirmation, real-model promotion | 2026-11-16 |
| [4](PHASE-4.md) | Bigger evolution runs: held-out items, early stopping, fleets, lineage; measuring the noise floor | 2026-11-17 |
| [5](PHASE-5.md) | Firebase edge live: first real AI Logic calls, GPU overflow, ledgered proof, setup doctor, sign-test guard | 2026-11-17 |
| [6](PHASE-6.md) | Hardened evolution: fresh-only sequential confirmation, A/A noise floor (~10%), harder items, persistent jobs | 2026-11-17 |
| [7](PHASE-7.md) | Contest prep: preflight GO/NO-GO, evidence-only demo script, Devpost, submission checklist | 2026-11-17 |
| [8](PHASE-8.md) | Private yet hybrid: Privacy Membrane, proof-carrying receipts, Red Queen exams, Sovereignty Map (all run end to end) | 2026-11-17 |
| [9](PHASE-9.md) | Crystallization: solved tasks become verified, owned skills that need no model, and compound | 2026-11-17 |
| [10](PHASE-10.md) | Skill-first routing: agents use owned skills before renting a model (real A/B: half the calls, every routed answer correct) | 2026-11-17 |
| [11](PHASE-11.md) | Learned binders: induced with no model, zero-call routing (8/8 new tasks, 0 model calls), structural gates against misroutes | 2026-11-17 |
| [12](PHASE-12.md) | Verified wording: misroutes stop protecting themselves (shadow verdicts, two-agent judge, body block words; tax and tip misroutes 3/5 to 0/8) | 2026-11-17 |
| [13](PHASE-13.md) | Refusals become skills: corroborated refusals crystallized into a new skill with an answer key (real run: tax tasks 7/7 at zero model calls after learning) | 2026-11-17 |
| [14](PHASE-14.md) | Skill composition: chains of owned skills, verified then composed into skills the agency writes itself (real run: 4/4 composite tasks correct, 3 at zero model calls, 0 misroutes in 14) | 2026-11-17 |
| [15](PHASE-15.md) | Skill plasmids: verified skills travel between agencies, re-verified on arrival, on probation until the receiver's own agents agree (real run: a brand-new agency adopted a composed skill after 2 answered tasks, then 3 of 4 fresh tasks at 0 model calls in 0.1 s) | 2026-11-17 |
| [16](PHASE-16.md) | Skills over the mesh: a task no skill could take makes the agency pull a matching skill from trusted peers (matched locally, the task never leaves) and judge it on that task; the 2-of-3 verdict now decides the reply (real run: 7/8 correct with 3 corrections, vs 4/8 before) | 2026-11-17 |
| [17](PHASE-17.md) | Gemini via Firebase AI Logic as a judge voice, measured: a 20-task voice study (Gemini 100%, local voices 50–95%; the correlated-failure hypothesis was not confirmed), voice order by measured accuracy, a cloud guard, a determinism check, and the skill family tree drawn from signed ledger entries | 2026-11-17 |
| [18](PHASE-18.md) | The measured first agent: the most accurate local agent answers in-domain tasks first, only after a held-out study confirms it (forge_keeper 95% held-out vs tycho 70%, in half the time); a judge voice never seconds itself | 2026-11-17 |
| [19](PHASE-19.md) | Second-voice check: a number answer nothing else checked gets one more independent voice (Gemini first), settled 2 of 3 or marked unverified (real: with the weaker agent first, 8/12 first answers became 12/12 replies, 4 corrected, 0 wrong unflagged) | 2026-11-17 |
| [20](PHASE-20.md) | Program-verified judge voice: two programs from different local models must agree in the sandbox; a three-way split asks a fourth voice (real: hard set 23% -> 69% with 0 wrong; standard 40 tasks 75%, 3 wrong from a shared mistake by two models). Branch `phase-20-program-judge` | 2026-11-17 |
| [21](PHASE-21.md) | Metamorphic & representation-diverse program judge: VM-isolated metamorphic invariants veto broken programs before voting, distinct-model enforcement, and 4 judge fixes (real: **0/65 wrong** across standard 40, hard 13 [69.2% -> 76.9%], and adversarial 12; 27 buggy programs vetoed; honest note: standard accuracy stayed 75% as correlated bugs became silences). Branch `phase-21-metamorphic-judge` | 2026-11-25 |
| [22](PHASE-22.md) | Deterministic claim-and-evidence auditor: double-isolated JS code-block execution, numeric synthesis provenance, `LogicChain` open-warning enforcement, and 100% local private/sealed reply auditing (real: 8/8 defect recall vs 6/8 prose critic, 0/4 auditor FP, 60 ms mean, 3/3 self-healing repairs, 0 remote calls & 0 PII in ledger). Branch `phase-22-claim-auditor` | 2026-11-25 |
| [23](PHASE-23.md) | Cross-agency immune system: signed `skill.advisory` verified locally (0 GPU for crashes, local Ollama `programVoice` for semantic bugs), skill quarantine + re-import blocking, Byzantine false-flag auto-demotion (`trusted -> known`), and `openPlasmid` signature-bypass fix (real 4-agency mesh: 4/4 scenarios PASS, 0 false quarantines, 0 remote calls). Branch `phase-23-mesh-immune` | 2026-11-25 |
| [24](PHASE-24.md) | Adversarial audit hardening & RFC 6962 / RFC 8785 crypto: closed Audit C1–C5, H4, H5, H6, H9, M1 (13/13 sandbox network/prototype escapes blocked, 23/23 SSRF/IPv6 blocked, RFC 6962 0x00/0x01 Merkle + receipt completeness). Branch `phase-24-audit-hardening` | 2026-11-26 |
| [25](PHASE-25.md) | Zero-backend interactive browser playgrounds (`playgrounds/`): offline WebCrypto Receipt Tamper Lab (6 attacks), Privacy Membrane & Sentinel Leak Simulator, and Zero-Call Skill Binder Induction Lab (0 external requests, 0 deps). Branch `phase-25-browser-playgrounds` | 2026-11-26 |
