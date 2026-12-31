### Hi, I'm Antonín Dospiva

**Systems Architect | AI Evidence, Provenance & Auditability | ProcessCore**

I build verification tools and regression tests for AI-assisted workflows. I work mainly with Python, SQLite and Linux, including on Raspberry Pi. My background in compliance auditing and agriculture taught me to ask what evidence would show that a change works.

I **[co-maintain Agentest’s multi-agent checks](https://github.com/srpadmanabhuni/agentest/blob/8315ad4f7977d3e18ab9b6f60a2b6efee7664cf8/README.md#L564)**. As a **[Community Deputy](https://github.com/srpadmanabhuni/agentest/blob/main/GOVERNANCE.md#community-deputies)**, I focus on practical multi-agent examples and help framework developers make their first contributions to Agentest. [My acceptance in discussion #102](https://github.com/srpadmanabhuni/agentest/discussions/102#discussioncomment-20774328)

### Independent code review

**Reviewing multi-agent checks.** I requested changes when [a refund could serve as evidence for its own amount](https://github.com/srpadmanabhuni/agentest/pull/1619#pullrequestreview-6560705024) and when [the order of two simultaneous calls changed a retry verdict](https://github.com/srpadmanabhuni/agentest/pull/1777#pullrequestreview-6563846945). The maintainer confirmed both findings and requested [a refund regression test](https://github.com/srpadmanabhuni/agentest/pull/1619#issuecomment-8250164270) and [both call orders](https://github.com/srpadmanabhuni/agentest/pull/1777#issuecomment-8250164555).

**[Agentest #1810](https://github.com/srpadmanabhuni/agentest/pull/1810#issuecomment-8250214465)** — Agentest counted one ticket twice. I traced the false alarm to the order in which the tool call and its MCP transport were exported. At the [maintainer’s request](https://github.com/srpadmanabhuni/agentest/pull/1810#issuecomment-8259917563), I submitted [#1869](https://github.com/srpadmanabhuni/agentest/pull/1869) with eight regression cases. A genuine duplicate still fails. [Awaiting a merge decision as of 31 December 2026](https://github.com/srpadmanabhuni/agentest/pull/1869#issuecomment-8260766763).

**[Agentest #531](https://github.com/srpadmanabhuni/agentest/pull/531#issuecomment-7912179802)** — I reproduced two bugs in the A2A importer. It could drop a tool call with empty arguments or report a result for an unfinished task. The [maintainer fixed both](https://github.com/srpadmanabhuni/agentest/pull/531#issuecomment-7912556264). I [verified both regression cases](https://github.com/srpadmanabhuni/agentest/pull/531#issuecomment-7912692041) against the original and corrected versions.

### Merged open-source contributions

As of 31 December 2026, maintainers have merged [64 of my pull requests across 14 external repositories](https://github.com/search?type=pullrequests&q=is%3Apr+is%3Amerged+is%3Apublic+author%3Atondad80-dev+-user%3Atondad80-dev+merged%3A%3C%3D2026-12-31T19%3A22%3A00Z), including 19 in Agentest and 19 in Rhinotape.

* **[Rhinotape #280](https://github.com/Hoaiduc195/rhinotape/pull/280)** — I changed cassette downloads to reuse verified files on disk. In an offline benchmark with 32 distinct blocks and one repeat, the median peak memory tracked by `tracemalloc` fell **95.6%** across three runs, from 4,134.8 to 183.1 KiB.
* **[Rhinotape #99](https://github.com/Hoaiduc195/rhinotape/pull/99)** — Enforced required JSON and grounding checks to prevent false passes in AI evaluations, with five offline regression cases.
* **[depdrift #3](https://github.com/mgkvibez/depdrift/pull/3)** — Added SARIF 2.1.0 export for dependency findings, for use with GitHub Code Scanning.
* **[Wheelgap Tracker #344](https://github.com/wheelgap/tracker/pull/344)** — Ranked missing Python 3.15 wheels using a snapshot of 115 projects, 30 of them blocked. Other Wheelgap work includes ARM64/Alpine verification benchmarks.
* **[Dataprof #1595](https://github.com/AndreaBozzo/dataprof/pull/1595)** — Added `--encoding` to the Dataprof CLI for CSV files in Latin-1 and Windows-1252.
* **[Agentest #884](https://github.com/srpadmanabhuni/agentest/pull/884)** — Added passing and failing OpenTelemetry traces to verify that a summary waits for both parallel reads.

---

### Selected projects
* **[ProcessCore](https://github.com/tondad80-dev/tondad80-dev.github.io)** — Case studies and regression tests showing how I reproduce failures in AI-assisted workflows and verify fixes.
* **SZIF Subsidy Consulting** *(private repo)* — Decision-support tooling and operational calculators for Czech agricultural investment planning and subsidy consulting.
* **Web Consulting & Administration** *(private repo)* — Custom website prototypes, lightweight web tooling, and technical site administration.
* **[Sirona](https://sirona-living-systems.tondad80.chatgpt.site)** — Aquarium and terrarium design, simulations and manual care records. The [telemetry sample](https://sirona-living-systems.tondad80.chatgpt.site/simulation/public-manifest.json) uses synthetic data. Physical sensor integration remains unverified.

---

### Links
* [LinkedIn](https://www.linkedin.com/in/antonin-dospiva/?locale=en-US)
* [ProcessCore portfolio and case studies](https://tondad80-dev.github.io/)
