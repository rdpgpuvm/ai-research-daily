# 🔬 Agentic AI & Generative AI Research Report — Wednesday, December 9, 2026

*Compiled Wednesday, December 9, 2026 (America/Los_Angeles) from a fresh research pass on December 8–9, 2026. Today's edition is led by Google's enterprise-agent land grab: **the Gemini agent rolls out globally to organizations of every size, with "minis" — AI co-workers that get their own corporate email addresses, Drive, and Calendar — and Google opens the agent to Anthropic's Claude today with OpenAI models following in preview December 14**. **MiniMax published a 53-page "Harness Engineering for Agent Efficiency" report showing one M4 model matches Claude Code's score within the margin of error while using 57.1% fewer tokens**, and **Red Hat AI 3.6 puts autonomous agents in OpenShell sandboxes with a generally-available MCP Gateway**. Security Watch is headlined by **NemesIIS (CVE-2026-142748), a pre-auth zero-click RCE in Microsoft IIS/ASP.NET patched December 8 with full exploits circulating within hours — SANS raised Infocon to YELLOW** — the **actively exploited Azure API Management flaw CVE-2026-139934 (CVSS 9.8, KEV; secrets must be rotated even though Microsoft's fix is platform-side)**, and **Microsoft's record December Patch Tuesday (1,541 flaws, four zero-days) leaving the Exchange OWA zero-day CVE-2026-145693 unpatched with its federal deadline tomorrow, December 10**. Figures below are as reported by the cited outlets and are not independently verified.*

---

## Top 5 Latest Advancements

### 1. Google Rolls Out the Gemini Agent Globally and Debuts "Minis" — AI Co-Workers With Their Own Corporate Identities (Dec 9)

**What happened:** On Wednesday, **Google began a global rollout of its Gemini agent** — first announced in October as a private enterprise preview — to organizations of every size, and introduced **task-specific AI agents called "minis"** (CNBC; Axios; The Decoder; Google Workspace blog). The agent is embedded directly into **Gmail's AI Inbox, Docs, Sheets, Slides, Chat, and Calendar**, and connects outward to **Microsoft 365, Salesforce, Slack, ServiceNow, and Jira**, with 20+ more partner integrations coming. Like OpenAI's Dots, it runs in the cloud and keeps working after users close their laptops. The headline novelty is identity: **team minis get their own verified corporate identity — their own email address, Drive, and Calendar — with zero default access to private email, chats, or files**, and can join group chats, track projects, and suggest edits; personal minis run under the user's own credentials in a private preview rolling out over 10 days. Administrators can opt in to **Anthropic's Claude Opus 5.5 and Sonnet 5.5** alongside Gemini (the agent is optimized for Gemini 4 Neon and auto-selects models per task), and **OpenAI models enter preview December 14** — a rival-lab model menu inside Google's own agent. Admins get a dedicated console at gemini.admin.google.com, with team-mini creation off by default for enterprise orgs. Google is leaning on its workplace-software business to catch **Microsoft's Copilot Cowork and Anthropic's Claude Cowork**, and a Google Cloud executive told CNBC the product will contribute to Cloud revenue this quarter.

**Why it matters:** This is the moment the enterprise-agent race stopped being about chat and started being about **employment**: agents with email addresses, calendars, and scoped credentials are how AI work gets audited, offboarded, and billed. Google's decision to route tasks to Claude and (next week) OpenAI models inside its own agent concedes nothing about model supremacy — it's a bet that the distribution layer (Workspace + identity + admin console) is where enterprise value accrues.

**Sources:**
- https://www.cnbc.com/2026/12/09/google-gemini-minis-ai-agents.html
- https://axios.com/2026/12/09/google-gemini-agent-openai-anthropic
- https://the-decoder.com/google-brings-rival-ai-models-into-its-gemini-business-agent-while-launching-minis-as-ai-teammates
- https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace

---

### 2. MiniMax's 53-Page "Harness Engineering" Report: Same Model, 57.1% Fewer Tokens, Score Within Margin of Claude Code (Dec 8–9)

**What happened:** MiniMax published the technical report **"MiniMax Code: Harness Engineering for Agent Efficiency"** (added to the MIT-licensed repo December 8; announced December 9), arguing that the agent harness — not the model — sets the efficiency frontier (aicoder.com; tpsreport.news; Sulat; ayar.news). The experiment runs **one M4 checkpoint through eight mainstream coding harnesses on 230 tasks**: scores converge in a narrow band (Claude Code 58.18%, oh-my-pi 57.64%, MiniMax Code 57.59%, OpenCode 56.96%, Codex 56.90%, DeepSeek Harness 56.87%, pi 54.19%, Hermes 53.89%) **while per-task token spend varies nearly threefold**. MiniMax Code posts **20.68M raw tokens per task vs Claude Code's 48.23M (−57.1%)**, and a cache-weighted cost of 5.01M vs 11.16M (−55.1%). The report splits whole-system efficiency into three layers: **token efficiency** (eliminating quadratic context re-reading via frozen prompt/tool catalogs, BM25-ranked on-demand tool loading, cache-friendly compaction at 95% context, and programmatic tool calls in a QuickJS sandbox), **attention efficiency** (the "Bunny" multi-workline coordinator keeps working state in a SQLite ledger and delegates to cheaper workers — a ~90/10 coordinator/worker token split), and **leverage efficiency** (packaging proven workflows as skills, plugins, and Mini Apps). Every optimization must pass a **non-inferiority quality gate**. A browser-use experiment shows programmatic tool calling cutting one repo-forking task from **132 model requests to 26 and 15.9M tokens to 1.43M**.

**Why it matters:** The report's real contribution is a measurement argument: with the model held constant, **harness choice is a 2–3x cost decision hidden inside score parity** — and it reframes agent efficiency as "accepted work per unit of scarce resource," including the human attention tax. Caveats matter, though: all figures are vendor-reported with no independent replication yet, the 0.59-point gap to Claude Code spans zero, and against Codex the token saving shrinks to 3.0% (0.4% weighted). Expect rivals to publish their own harness-vs-harness tables now that the metric exists.

**Sources:**
- https://aicoder.com/news/news-20261209-minimax-code-open-source-harness-technical-report-57-percent-fewer-tokens-than-claude-code
- https://tpsreport.news/news/minimax-code-harness-engineering-report-eight-harnesses-230-tasks
- https://news.sulat.com/2026/12/09/minimax-code
- https://github.com/MiniMax-AI/minimax-code/blob/main/docs/MiniMax_Code_Technical_Report.pdf

---

### 3. Red Hat AI 3.6: OpenShell Sandboxes for Autonomous Agents, MCP Gateway Hits GA (Dec 8)

**What happened:** Red Hat announced **Red Hat AI 3.6**, extending its enterprise AI platform to bring autonomous agents under operational control (Red Hat press release; SiliconANGLE; Unite.AI). The centerpiece is **OpenShell (technology preview)**: it runs *existing* agent frameworks inside isolated execution sandboxes where administrators define file access, service connections, and executable programs; it adds **delegated identities**, browser-based admin controls, credential handling that never exposes secrets to the agent, and support for **air-gapped/disconnected deployments** — no code or SDK rewrites required. **MCP Gateway reaches general availability**, screening tool-call traffic, validating caller identity, applying tool-level validation and content guardrails, and adding full MCP server lifecycle management (ownership, versioning, retirement) plus a tool registry/catalog. A new **AI Gateway (preview)** translates APIs across providers — OpenAI Responses API and Anthropic Messages API — with streaming-aware translation and model aliases, while **multi-cluster Models-as-a-Service** routing enforces data residency by failing closed when no eligible cluster remains. General availability is expected later this month. OpenShell comes from the NVIDIA-donated CNCF project of the same name, and Red Hat's "bring your own agent" (BYOA) strategy already has case studies running third-party harnesses (Omnigent over Claude Code, Codex, Pi, Goose) in OpenShell on OpenShift.

**Why it matters:** This is the enterprise-governance answer to agent sprawl: **isolate where agents execute (OpenShell), govern which tools they can reach (MCP Gateway GA), and normalize model access across providers (AI Gateway)** — all on open infrastructure. The fail-closed multi-cluster routing and delegated identities are the pieces IT auditors will ask for first; the GA MCP Gateway is a signal that MCP tool governance has moved from experiment to product requirement.

**Sources:**
- https://www.redhat.com/en/about/press-releases/red-hat-brings-autonomous-ai-agents-under-enterprise-control-red-hat-ai-36
- https://siliconangle.com/2026/12/08/red-hat-expands-ai-platform-to-govern-autonomous-agents-and-distributed-inference
- https://www.unite.ai/red-hat-ai-3-6-previews-agent-sandboxes-and-multicluster-routing
- https://www.redhat.com/en/blog/ai-agents-are-reshaping-enterprise-applications-red-hat-ai-evolving-them

---

### 4. Upstage Publishes Solar Mini 4.5 Tech Breakdown: 3B-Active Hybrid-Attention Model at 24.45 Intelligence Index, Free in Hermes Until Jan 6 (Dec 9)

**What happened:** Upstage shipped the technical breakdown it promised December 8 for **Solar Mini 4.5**, settling at **24.45 on the Artificial Analysis Intelligence Index v5.0.2** (iadecider.com; upstage.ai blog). The model **activates 3B of its 34B parameters per token**, stays text-only, and lands just under Qwen4-35B-A3B's 25 at extra-high reasoning effort with the same 3B active. Its long-context story is **hybrid attention: Solar Delta Attention layers plus Solar Sparse Attention**, with the kernel open-sourced as **FlashSDA (MIT)** and the paper on arXiv (2612.08728). Upstage benchmarked inputs up to **1M tokens** while the hosted API caps input at 524,288. Pricing: **$0.10/M input and $0.40/M output tokens, 90% off through December 15** on Upstage Console and OpenRouter, and **free in Hermes Agent via Nous Portal until January 6** — a four-week zero-inference-cost window for compact agents.

**Why it matters:** The 3B-active/34B-total sparse-MoE recipe is now a crowded, well-documented lane (Qwen4, Solar Mini, Ling-3.2-Flash), and Upstage's contribution is the open attention-kernel work plus aggressive free-tier economics aimed at agent developers. For anyone running always-on agent fleets, a free month of a competent compact model is a real budget lever — the January 6 deadline makes it a now-or-not decision.

**Sources:**
- https://upstage.ai/blog/en/solar-mini-4-5-tech-blog
- https://iadecider.com/ai-news/2026/12
- https://artificialanalysis.ai/models/solar-mini-4-5

---

### 5. Nano Banana 3 Goes Global in Google Search; December 8 Open-Weight Wave Adds Nex N3-266B, Sage-Evolve-35B, LingDT-Decision-Fast (Dec 8–9)

**What happened:** Two days of follow-through on yesterday's launches. **Google's Nano Banana 3 — its "best and most precise image model yet" — is now rolling out globally in Google Search**, with cited improvements in instruction following, character consistency, and real-world knowledge, plus transparent-background support; users can create images from Search, via the plus menu or AI Mode, or through Google Lens (aigazz.com/Google Keyword). In the Gemini app, standard users get up to 4 images per run and AI Pro/Ultra subscribers up to 10, for all users 18+ (SmartScope). Separately, the December 8 open-weight release wave continued: **Nex AGI released Nex N3-266B-Base (1.0M context)**, **Shanghai AI Lab released Sage-Evolve-35B**, and **Ant Digital released LingDT-Decision-Fast-1.0** — three more entries in a month that has now produced 13 open-weight releases per AIFOD's tracker, following Qwen4-35B-A3B (Apache 2.0), Amazon Ergo, MiniMax M4, GLM 5.4, and Ant's 560B Ling-3.2-Flash (MIT).

**Why it matters:** Putting Nano Banana 3 into Search itself turns image generation into a default consumer behavior at Google scale — the distribution play matters more than the benchmark. Meanwhile the open-weight pipeline (266B-base, 35B-evolve, decision-specialized models) shows the release cadence has industrialized: labs are now shipping base models, instruction-tuned variants, and decision/agent-specialized checkpoints within the same week.

**Sources:**
- https://aigazz.com/items/wf7gqpvn22yrmbb3tbtxtngk9
- https://smartscope.blog/en/blog/nano-banana-3-rolling-out-gemini-december-8-2026/
- https://llm-releases.com/
- https://af.net/realtime/ai-model-releases-december-2026/

---

## New Use Cases

- **AI co-workers with corporate identity:** Google's team minis — own email address, Drive, Calendar, zero default access to private data — are the first mainstream product to treat an agent as an *employee record*: provisioned, scoped, and revocable like a human account. Expect HR/IT processes (onboarding, offboarding, audit) to be rebuilt around this pattern.
- **Cross-lab model routing inside one agent:** The Gemini agent auto-selecting between Gemini 4, Claude Opus 5.5/Sonnet 5.5, and (from Dec 14) OpenAI models per task makes "best model for the job" a runtime decision — enterprises can standardize on one agent surface while hedging model risk.
- **Sandboxed BYOA (bring your own agent):** Red Hat's OpenShell + MCP Gateway combination lets enterprises run third-party agent harnesses (Claude Code, Codex, Pi, Goose via Omnigent) inside infrastructure-controlled sandboxes with governed tool access — the template for allowing agent adoption without shadow IT.
- **Harness-efficiency budgeting:** MiniMax's report gives platform teams a new metric — *accepted work per token and per unit of human attention* — turning harness choice into a line-item cost decision (2–3x token variance at score parity) rather than a developer preference.
- **Free-window agent prototyping:** Upstage's Solar Mini 4.5 free tier in Hermes Agent through January 6 (then $0.10/$0.40 per M tokens, 90% off through Dec 15) lowers the cost of building and testing always-on compact-agent fleets to zero for four weeks.
- **Zero-click web-server compromise as a threat model:** NemesIIS (see Security Watch) demonstrates single-request, unauthenticated RCE on default-configuration IIS with trivial SYSTEM escalation — a concrete case for treating web-server patch latency as wormable risk, not routine maintenance.

---

## Top Rated GitHub Projects Leveraging Agentic/Gen AI

- **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** — ★ 14,509 (live GitHub API, Dec 9), Rust, Apache-2.0. Open-source inference engine that spreads ultra-sparse MoE models across GPU VRAM, RAM, and SSD with expert prefetching, per-chip auto-tuned kernels, and one-click hookup to Pi, OpenCode, Hermes, and Codex. GitHub Trending Rust #1 for three straight days; +5,902 stars in 30 days; released @magnitudedev/cli@0.3.21 on Dec 9 (rising.dev; gitnova.dev).
- **[MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)** — ★ 2,656 (live API), TypeScript, MIT. The agent harness behind the 57.1%-fewer-tokens report: Bunny multi-workline coordinator with SQLite working-state ledger, programmatic tool calling, cache-friendly compaction — shipped beside the TUI, headless CLI, TS/Python SDKs, and an ACP server (v0.8.5, Dec 7).
- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** — ★ 9,739 (live API), Python, Apache-2.0. Autonomous red-team agent executing realistic attack chains (recon → exploitation → privilege escalation → lateral movement → C2) in a hardened Kali sandbox with persistent tmux sessions and operator-approved RoE; ~+713 stars today (pmer.cn daily board).
- **[jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)** — ★ 33,013 (live API), JavaScript, Apache-2.0. Turns any website into a CLI and lets agents (Claude Code, Cursor, MCP) automate your logged-in Chrome; 170+ built-in site adapters; ~+576 stars today, +1,541 in 30 days.
- **[pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai)** — v2.80.0 released Dec 8–9: built-in plugins for CDPBrowser, OpenRouter decision models, and Gemini-4-live support, plus workflow, tooling, and compaction improvements (aiunderstanding.org tracker).
- **[nightly-labs/openbot](https://github.com/nightly-labs/openbot)** — ★ ~2.6k, TypeScript, local-first desktop workspace for persistent AI teammates (Codex, Claude, Grok) with task queues, browser control, and agent-to-agent collaboration; still trending after yesterday's ~777 stars/day.
- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** — ★ ~216k, TypeScript. Knowledge infrastructure connecting agents to the web; sustained ~969 stars/day through early December.

*(Star figures verified against the live GitHub API Dec 9 except where noted; trending counts are point-in-time snapshots.)*

---

## Security & Remediation Watch

*Secondary section — carried forward from the main report. Focus: severe, newly disclosed or newly confirmed vulnerabilities with broad worldwide impact.*

### 🚨 NEW — patch immediately: NemesIIS pre-auth zero-click RCE in IIS/ASP.NET — CVE-2026-142748 (patched Dec 8; full exploits circulating; SANS Infocon YELLOW)

**What:** Microsoft disclosed **CVE-2026-142748** on December 8 — a **pre-authentication remote code execution flaw in the ASP.NET runtime compilation pipeline on Microsoft IIS**, dubbed **NemesIIS**. BleepingComputer reports it can be exploited with **a single unauthenticated HTTP request** to breach corporate applications built on IIS/ASP.NET — "from Exchange email to RD Web Access." GreyNoise observed exploitation **within hours of disclosure**; a working code-execution exploit (not just PoC) is circulating, and SANS ISC raised the Infocon threat level to **YELLOW** because the flaw "can be easily made wormable" (dshield.org diary, Dec 9). **Every Microsoft IIS server running ASP.NET on .NET Framework without the December patch is vulnerable** — the only safe configurations are patched installs or ASP.NET Core on .NET 5+. The default app-pool account holds `SeImpersonatePrivilege`, so escalation from the web app to **SYSTEM is trivial** on a reachable, unpatched server.
**Remediate now:** (1) Apply Microsoft's **December 8 patch bundle** to every IIS/ASP.NET (.NET Framework) server — today. (2) If the server was publicly exposed before patching, **rotate the MachineKey**: attackers may have dumped it and can achieve RCE via deserialization *even after* patching. (3) Hunt for compromise on internet-facing IIS hosts (GreyNoise/Previdian logged 126 attempts from 16 IPs within hours; no successful attacks confirmed by Previdian as of Dec 9, but assume exposure).
- https://dshield.org/diary.html?storyid=30076
- https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/
- https://cybersixt.com/briefing/2026-12-09

### 🚨 NEW/CONFIRMED — actively exploited Azure API Management secrets exposure — CVE-2026-139934 (CVSS 9.8, KEV Dec 4; platform-side fix Nov 19; ROTATE SECRETS)

**What:** CISA added **CVE-2026-139934** to the KEV catalog December 4 (federal due date already passed Dec 7), confirming active exploitation of an **incorrect-authorization (EoP) flaw in Azure API Management Classic** (Developer, Basic, Standard, Premium tiers; APIM v2 and Consumption are NOT affected). An **unauthenticated remote attacker** can send crafted requests to perform unauthorized administrative operations — **including accessing and managing stored secrets**: API subscription keys, backend credentials, client secrets for identity/OIDC providers, and Azure Key Vault references (Dark Reading; SC Media; MS-ISAC 2026-144). Microsoft identified the issue Nov 18, deployed a **platform-side mitigation Nov 19** (no customer patch exists or is needed), and notified customers privately (Service Health MZK9-GH0). Norway's security authority reports attackers have already used it **against energy companies**. The critical caveat: **the fix does not invalidate credentials stolen before Nov 19 — they remain valid until rotated.** Security commentary also flags the AI angle: APIM is frequently used as an AI gateway or to expose internal APIs as MCP servers, so a silently redirected tool can compromise agents downstream.
**Remediate now:** Treat this as a **credential-compromise incident, not a patching exercise**: check Service Health MZK9-GH0 for instance exposure; **rotate every secret stored in APIM and every Key Vault secret it references**; review logs and investigate every system those credentials can reach; consider migrating to APIM v2/Consumption tiers.
- https://www.darkreading.com/vulnerabilities-threats/cisa-adds-critical-azure-api-flaw-kev-catalog
- https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog
- https://www.cisecurity.org/advisory/a-vulnerability-in-microsoft-azure-api-management-could-allow-for-privilege-escalation_2026-144

### 🚨 Context: Microsoft December 2026 Patch Tuesday — record 1,541 flaws, four zero-days (Dec 8); Exchange OWA CVE-2026-145693 STILL UNPATCHED, federal deadline TOMORROW Dec 10

**What:** Microsoft's final 2026 Patch Tuesday addressed a **record-breaking 1,541 vulnerabilities including two zero-days exploited in attacks** (BleepingComputer; The Register counts 1,329 CVEs in its tally — outlets differ on aggregation). The two exploited zero-days: the Azure APIM flaw above, and **CVE-2026-145693, the Exchange OWA XSS** — which remains **without a permanent fix**. Microsoft has re-enabled the emergency CSP mitigation despite known side effects (calendar printing and image display breakage). **CISA's federal remediation deadline is December 10 — tomorrow.** Exchange 2016/2019 are vulnerable, out of support, and will never be patched; Exchange Online is not affected.
**Remediate now:** For the OWA zero-day: verify the **Exchange Emergency Mitigation Service** applied M2 (`Get-ExchangeServer | Format-List Name,MitigationsApplied,MitigationsBlocked`), or run **EOMT v26.12.07.1557+** (`.\EOMT.ps1 -CVE "CVE-2026-145693"`) on air-gapped/EEMS-disabled servers; plan to decommission or isolate Exchange 2016/2019; assume breach for exposed OWA servers without verified mitigation on/after Dec 6. For Patch Tuesday generally: deploy the December updates to all Windows/IIS/ASP.NET estates today — NemesIIS makes patch latency the top wormable risk.
- https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/
- https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day
- https://theregister.com/patches/2026/12/08/final-patch-tuesday-of-2026-puts-microsoft-on-the-naughty-list-with-1329-cves-2-zero-days/5315419

### 🚨 Carry-forward, deadline TODAY Dec 9: Mitel MiCollab CVE-2026-133311 and Danfoss AK-SM 800A CVE-2025-41450

Both KEV-listed vulnerabilities reach their **federal remediation deadline today (Dec 9)** under BOD 26-04. Apply vendor updates/mitigations now if in scope.

### 🚨 Carry-forward, still open: Shibboleth SP / OpenSAML SAML forgery — CVE-2026-145755 (CVSS 9.1)

No patch-status change since Dec 6 disclosure: **OpenSAML C++ < 3.3.2** signature-verification flaw enabling forged SAML assertions via the **default-enabled SAML 2 ECP endpoint**. **Update OpenSAML C++ ≥ 3.3.2** (restart shibd + web-server module; update the separate `libsaml` package on Linux), **Shibboleth SP ≥ 3.6.1 on Windows**; Debian 12 had no fixed package as of Dec 6 — mitigate by disabling the ECP endpoint. No public PoC or confirmed in-the-wild exploitation.
- https://blog.ostorlab.co/shibboleth-sp-saml-auth-bypass-cve-2026-145755.html
- https://github.com/advisories/GHSA-W8PM-5F44-VC43

### 🚨 Carry-forward, hard deadline Mar 15, 2027: Chrome P-256 CA distrust (~25% of trusted TLS certs)

Unchanged: Chrome 164+ will stop trusting certificates chaining to **any ECDSA P-256 CA key** on March 15, 2027. **The renewal trap is live: any 90-day certificate issued from a P-256 CA on or after December 15, 2026 will be valid on the deadline date and then break.** Audit every chain (intermediates included); affected roots include Amazon Root CA 3, GlobalSign ECC Root CA – R4, e-Szigno Root CA 2017.
- https://blog.google/security/keeping-https-connections-safe-in-chrome

### ⚠️ Carry-forward: WP Rocket unauthenticated RCE — CVE-2026-125812 (CVSS 9.8)

Active exploitation continues (plugin on 5.5M+ sites). Versions **before 3.24.2** are exploitable when *either* "LazyLoad for CSS background images" *or* "Host Fonts Locally" is enabled. **Remediate:** update to **≥ 3.24.2** (or disable both features), then hunt for planted `wp-media-*.php` files and `rocket_beacon` POSTs — patching does not remove existing webshells.

### 🔮 Watch: AI-discovered crypto weaknesses + NSA PQC directive + Chrome deadline — the migration clock is now the remediation

The **OpenAI/Anthropic joint statement**, the **NSA's December 2 PQC advisory**, the reported **NSA freeze on AI cryptanalysis research**, and **Chrome's dated P-256 CA distrust** mean every organization running RSA/ECC-dependent systems faces converging government- and browser-enforced migration timelines. **Action:** begin cryptographic inventory, prioritize H1 2027 migration for critical systems, track NIST PQC standards (unaffected by the disclosed weaknesses), and evaluate MTC adoption as Chrome ships post-quantum certificate support early next year.

**Also tracked (carried forward):** **TYPO3 CVE-2026-125160** due Dec 14; **Acronis Backup CVE-2026-87887** due Dec 17. **Veeam Service Provider Console** CVE-2026-58072/58073 (9.0/9.5) exploited per Canada's Cyber Centre — fix is 9.3.0.35057. **JetBrains TeamCity CVE-2026-136858** (9.1) exploited — update to 2026.1.7 / 2026.2.3 / 2026.3 or install the security patch plugin. **Rejetto HFS CVE-2026-61500** remains KEV-listed past its Dec 3 due date — upgrade or take it off the public internet. SAP's December Patch Day items (two CVSS 10.0s: Commerce Cloud yForms CVE-2026-120171, BTP Kyma API Gateway CVE-2026-120164) remain unremediated priority for SAP shops.

---

## Sources

- https://www.cnbc.com/2026/12/09/google-gemini-minis-ai-agents.html
- https://axios.com/2026/12/09/google-gemini-agent-openai-anthropic
- https://the-decoder.com/google-brings-rival-ai-models-into-its-gemini-business-agent-while-launching-minis-as-ai-teammates
- https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace
- https://aicoder.com/news/news-20261209-minimax-code-open-source-harness-technical-report-57-percent-fewer-tokens-than-claude-code
- https://tpsreport.news/news/minimax-code-harness-engineering-report-eight-harnesses-230-tasks
- https://news.sulat.com/2026/12/09/minimax-code
- https://github.com/MiniMax-AI/minimax-code/blob/main/docs/MiniMax_Code_Technical_Report.pdf
- https://www.redhat.com/en/about/press-releases/red-hat-brings-autonomous-ai-agents-under-enterprise-control-red-hat-ai-36
- https://siliconangle.com/2026/12/08/red-hat-expands-ai-platform-to-govern-autonomous-agents-and-distributed-inference
- https://www.unite.ai/red-hat-ai-3-6-previews-agent-sandboxes-and-multicluster-routing
- https://upstage.ai/blog/en/solar-mini-4-5-tech-blog
- https://iadecider.com/ai-news/2026/12
- https://aigazz.com/items/wf7gqpvn22yrmbb3tbtxtngk9
- https://smartscope.blog/en/blog/nano-banana-3-rolling-out-gemini-december-8-2026/
- https://llm-releases.com/
- https://af.net/realtime/ai-model-releases-december-2026/
- https://dshield.org/diary.html?storyid=30076
- https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/
- https://cybersixt.com/briefing/2026-12-09
- https://www.darkreading.com/vulnerabilities-threats/cisa-adds-critical-azure-api-flaw-kev-catalog
- https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog
- https://www.cisecurity.org/advisory/a-vulnerability-in-microsoft-azure-api-management-could-allow-for-privilege-escalation_2026-144
- https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/
- https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day
- https://theregister.com/patches/2026/12/08/final-patch-tuesday-of-2026-puts-microsoft-on-the-naughty-list-with-1329-cves-2-zero-days/5315419
- https://blog.ostorlab.co/shibboleth-sp-saml-auth-bypass-cve-2026-145755.html
- https://github.com/advisories/GHSA-W8PM-5F44-VC43
- https://blog.google/security/keeping-https-connections-safe-in-chrome
- https://api.github.com/repos/magnitudedev/magnitude
- https://api.github.com/repos/BitterSecurity/Decepticon
- https://api.github.com/repos/jackwener/OpenCLI
- https://rising.dev/gh/magnitudedev/magnitude/
- https://gitnova.dev/en/r/magnitudedev/magnitude
- https://pmer.cn/en/ai/projects/
- https://gitgenius.co/repos/jackwener/OpenCLI

---

## Compilation Note

Compiled Wednesday, December 9, 2026 (09:11–10:30 PST, America/Los_Angeles) by the ai-research cron job. Research pass covered Dec 8–9, 2026 via live web search across CNBC, Axios, The Decoder, Google Workspace/Cloud blogs, aicoder.com, tpsreport.news, Sulat, ayar.news, Red Hat press/blog, SiliconANGLE, Unite.AI, Upstage, iadecider, aigazz, SmartScope, llm-releases.com, AIFOD, SANS ISC/dshield, BleepingComputer, Krebs on Security, The Register, CyberSIXT, Dark Reading, CISA, MS-ISAC/CISecurity, and GitHub trending trackers (rising.dev, gitnova.dev, pmer.cn, gitgenius.co), plus the live GitHub API. All five advancement stories are new relative to the December 8 edition (which led on Amazon Ergo, Nano Banana 3's layer-editing launch, Claude Opus 5.5/QuickBooks, the NSA crypto-freeze governance fight, and Cohere Transcribe 2/Amazon FAR-1); today's Gemini-agent global rollout with "minis," the MiniMax harness-engineering report, and Red Hat AI 3.6 are the new leads. Security Watch adds two new items — NemesIIS CVE-2026-142748 (pre-auth IIS/ASP.NET zero-click RCE, exploits circulating within hours of the Dec 8 patch, SANS Infocon YELLOW) and the KEV-confirmed Azure API Management CVE-2026-139934 (CVSS 9.8, platform-side fix Nov 19, credential rotation mandatory) — framed against the record 1,541-flaw December Patch Tuesday, while carrying forward the unpatched Exchange OWA zero-day CVE-2026-145693 (federal deadline Dec 10), Shibboleth CVE-2026-145755, the Chrome P-256 CA distrust deadline, WP Rocket CVE-2026-125812, and the remaining KEV calendar. GitHub star counts for magnitude, minimax-code, Decepticon, and OpenCLI were re-verified against the live GitHub API on Dec 9. Figures and benchmark scores are as reported by the cited outlets and are not independently verified.