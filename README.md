<div align="center">

### Scott Baker · aimozart

**AI Engineer – Security: agentic systems with guardrails, evaluation and PQC-signed (ML-DSA-65) audit trails · IT, security and regulated data** · 12+ years in enterprise IT, security and compliance

`Databricks Certified Associate Developer for Apache Spark (Scala)` · `AWS Solutions Architect – Associate` · `SCCM Administration certificate`

</div>

---

## Verify, don't trust
AI systems are being trusted with decisions about people's money, health, work and safety, and almost no one outside the vendor can check what they did or why. I think that is dangerous. **[Entropa](https://entropa.space)** is my answer: tools that limit what an AI can read and send, and a post-quantum-signed, tamper-evident record of every decision that anyone can verify offline. It is free and open source, and I publish the results, including every failure, because public safety needs proof, not promises.

- **Published on crates.io:** [`entropa-winsec`](https://crates.io/crates/entropa-winsec), [`entropa-core`](https://crates.io/crates/entropa-core), [`entropa-egress`](https://crates.io/crates/entropa-egress), [`entropa-witness`](https://crates.io/crates/entropa-witness) and [`entropa-approvals`](https://crates.io/crates/entropa-approvals) 0.2.0 (Apache-2.0, built from entropa-gate, first upload by hand) and [`entropa-node`](https://crates.io/crates/entropa-node) 0.1.5 (early, MIT). Versions 0.1.2 to 0.1.5 of core and node went through Trusted Publishing (GitHub OIDC, no stored tokens); it is now required for each new version.

---

### What I am building: Entropa Gate and Audit Trail
Two parts, written in Rust. The **Gate** decides and enforces. The **Audit Trail** records and proves. Status as of December 2026, stated plainly: a research prototype, no customer yet, no independent review yet.

**Built, and tested on our own sealed sets**
- **Gate:** a Cedar policy gate with signed human approvals for hard actions; signed access tokens and tiers with two-person change control; an Egress Guard rebuilt from pattern matching (which leaked in every early round) into a word-list allow gate that each access tier can turn on; an output guard that checks a model's answer against the passages the Gate retrieved; an advisory detector slot, run by a supervised program whose program and model are pinned by hash in the signed policy. The last two are off by default, and no model ships with the Gate. Standards retrieval over a sealed corpus, with a Rust MCP server, and a "try the gate" HTTP service. The detector runner kills a detector that misses its deadline and caps its memory (Linux only).
- **Audit Trail:** post-quantum (PQC) signed, ML-DSA-65 (NIST FIPS 204), hash-only records in an append-only Merkle log with signed checkpoints, a witness in its own Google Cloud project, signing with a managed cloud key, and an in-browser and offline verifier.

**In progress:** a signed, reproducible release and install proof; full Windows and macOS support (a six-crate slice now builds and passes its tests on public Windows and macOS runners, after two faults those runs found were fixed; key files are still refused off Unix, and neither platform is listed as supported); a signed, installable detector pack.

**What the numbers say, failures included** ([results of record](https://results.entropa.space): every sealed set is run once and then spent)
- Egress Guard, thirteen sealed rounds. With the optional word-list gate on (off by default): round 10 missed (6 of 245 secret-shaped texts leaked, one family of malformed shapes, then fixed); round 11 let through none of 330. On the default engine, round 12 did not block 132 of 278 secrets (the bar was 0). What the word-list gate costs on broad harmless prose: round 13 refused 28 of 160 harmless texts (17.5 percent; the bar was 25), 10 of 20 among the operations texts, and let through none of 40 credentials.
- Ledger tamper, one sealed round (L1): the bar was zero changed ledgers or anchors accepted; 4 of 268 were accepted, all of them spacing edits, with no record, signature or value changed. Bar not met.
- Detector study (forecast first, one run per set): a tiny detector caught 5 of 32 held-out attacks. Two larger open detectors caught 25 to 29 of 32 on one set, then flagged about 60 percent of harmless but unusual text (code, encoded text, long documents) on the next. So detectors stay advisory and the Gate decides in code.
- Limits and gaps are written down: [KNOWN-LIMITS](https://github.com/aimozart/entropa-gate/blob/main/docs/public/KNOWN-LIMITS.md).

**[→ entropa-gate](https://github.com/aimozart/entropa-gate)** (Apache-2.0) · **[results](https://results.entropa.space)** · **[docs](https://docs.entropa.space)** · **[self-assessment of our own estate](https://docs.entropa.space/self-assessment)** · **[entropa.space](https://entropa.space)**

**How it is built.** All of this was done with Claude Code, starting on a $20/month plan and moving up to the Max plan when the work outgrew it (start small, move higher only as needed), under rules I wrote: forecast first, test first, prove against the forecast, publish the failures. I direct AI sessions as a managed team and verify independently; the crew is credited in the commits (Mr. Spock, Mr. Scotty, Mr. Sulu and Uhura are AI sessions, disclosed). Awarded a **Google for Startups Cloud Program grant** (credits for cloud infrastructure). The earlier Scala/Spark pipeline work is parked as a closed case study.

---

### How we work
Forecast first where possible, failing tests first, sealed sets run once, failures published: [the method](https://entropa.space/method).

### Why Rust, and where other languages are used
Everything that makes a security decision or signs a record (the ledger, signing and verification, the policy gate, the Egress Guard, access tokens, retrieval, the servers) is Rust: memory safety by construction, one static binary, predictable behaviour under load, and a small trusted core that is feasible to review. Python and FastAPI where they are the right tool (evaluation harnesses, small services): the right language per job.

### Start here
1. **[Results of record](https://results.entropa.space)**: 29 runs, 146 bars, 29 failed bars, listed next to the passes.
2. **[KNOWN-LIMITS](https://github.com/aimozart/entropa-gate/blob/main/docs/public/KNOWN-LIMITS.md)** and the **[threat model](https://github.com/aimozart/entropa-gate/blob/main/docs/public/THREAT-MODEL.md)**: what is not done, not tested or not decided.
3. **[The signature crates](https://github.com/aimozart/entropa-public)**, the early versions of **entropa-core** and **entropa-node**; the current crates are built from entropa-gate. ML-DSA in core is checked byte for byte against NIST's official test vectors.
4. **[Self-assessment of our own estate](https://docs.entropa.space/self-assessment)**: a control-by-control assessment with the gaps listed first. Aligned with and mapped to standards, never "compliant" or "certified".
5. **[MegaMart](https://github.com/aimozart/MegaMart)**: an open data lakehouse end to end (Spark, Iceberg, MLflow), earlier work.

---

### Security background: find and contain threats
My strongest earlier work was defensive security: running a **SIEM** (LogRhythm), triaging and containing threats with **CrowdStrike EDR** across a global fleet, building a vulnerability-scanning program from scratch (**OpenVAS**, Qualys), and analyzing network traffic with **Wireshark**. I come from healthcare, so I also know how a security finding becomes a reportable **HIPAA** breach. Studying and practicing, not yet claimed as professional experience: network threat hunting and forensics (Wireshark, Zeek, RITA, MITRE ATT&CK) and AWS security.

---

### How I work
**Evidence over assertion.** I check my own claims and correct them in public. The results page lists every failed bar next to the passes.

**Test first, deterministic by default.** Forecast the outcome, pin every input, confirm a test fails for the stated reason before writing the code, then prove the result against the forecast. Enforcement lives in code, never in a prompt alone.

---

### Background: 12+ years of enterprise systems, security and compliance

| Where | What |
|---|---|
| **CIOX Health (now Datavant)**, 2014 – 2017 | Helped take a HIPAA environment to official **HITRUST certification**: evidence for every control, **Qualys and OpenVAS** vulnerability scanning turned into remediation plans, endpoint data-loss-prevention monitoring; Windows administration (Active Directory, Group Policy, SCCM) |
| **Cognizant (TJ Maxx)**, 2018 – 2019 | Active Directory and Hyper-V for roughly 3,400 stores; Intune for the enterprise's mobile devices; the SOPs and remediation documentation that enforced procedure across Tier 1 and 2 |
| **Ultra Clean**, 2019 – 2022 | Baseline-configuration audits across a global fleet; Intune and SCCM, all functions; EDR and privileged access management; Windows 7 to 11 migration (team effort) |
| **Endurance International**, 2012 – 2014 | Level 3 Linux engineer for 120+ enterprise accounts; migration team across Bluehost, HostGator and others |

Full history: [Résumé](https://entropa.space/hire).

---

### Open to

**100% remote only** roles as an **AI Engineer – Security**: building agentic systems with guardrails, evaluation and signed audit trails, especially where security and compliance matter. Full-time or contract. Based in Phoenix, AZ; 100% remote only, and open to relocating only if the employer covers and pays for the whole move.

**[→ Résumé + contact](https://entropa.space/hire)**

---

<div align="center">
<sub>Judge the work. It's all here.</sub>
</div>
