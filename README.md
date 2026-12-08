# 🔬 Agentic AI & Generative AI Research Report — Tuesday, December 8, 2026

*Compiled Tuesday, December 8, 2026 (America/Los_Angeles) from a fresh research pass on December 7–8, 2026. Today's edition leads with the re:Invent-week model dump: **Amazon released Ergo, a 1.1T-parameter open-weight agentic MoE model co-designed with Trainium3**, **Google shipped Nano Banana 3 with layer-based non-destructive image editing**, and **Meta launched Muse Ember 1.1 at about half the cost per task**; **Anthropic introduced the more economical Claude Opus 5.5 and launched QuickBooks-in-Claude plugins with Intuit**. The post-quantum crypto story moves from discovery to governance: **Google, OpenAI and Anthropic reportedly froze AI-driven cryptography research at the NSA's request** while the NSA weighs mandatory clearances and first-look rights on code-breaking discoveries. Security Watch is headlined by the **actively exploited Exchange OWA zero-day CVE-2026-145693 (CVSS 9.3, no patch — EEMS/EOMT mitigation only, federal deadline Dec 10)**, the **CVSS 10.0 TeamViewer flaw patched Monday**, and **SAP's December Patch Day (two CVSS 10.0s)**. Figures below are as reported by the cited outlets and are not independently verified.*

---

## Top 5 Latest Advancements

### 1. Amazon Releases Ergo — a 1.1T-Parameter Open-Weight Agentic Model Co-Designed with Trainium3 (Dec 8)

**What happened:** At its re:Invent conference, **Amazon unveiled Ergo, a 1.1T-parameter mixture-of-experts agentic reasoning model**, available as open weights under a bespoke license permitting users to "run, fine-tune, modify, and redistribute" (InfoQ; Amazon model card). Amazon reports Ergo **outperforms other U.S. open-weight models on seven coding benchmarks and beats all open-weight models on four**, takes the top open-weight spot on the public FrontierSWE v2, and beats all open-weight models on internal "real-world task" evals drawn from across Amazon's businesses that were not in training data. Only **55B of the 1.1T parameters are active per token**; context window is 1M tokens with 128k max output. Amazon co-designed the model with its Trainium3 inference hardware, claiming **"50% faster than Kimi K3.1 Pro at about 10% lower cost"** on that platform, and says the infrastructure was built "from scratch in 11 months" with scaling-law research predicting Ergo's performance "almost exactly" from smaller models. Weights are on Hugging Face; Bedrock supports Ergo inference on Trainium3 (US Geo and Global Cross-Region only, for now), with a limited-preview "Turbo mode" on Trainium3SR claiming nearly 5x speed. It works with Claude Code, Codex CLI, Kiro, OpenCode, and OpenRouter. Hacker News pushback focused on the license: it is not OSI-style open because it "disallows modifying its weights to disable refusals" (InfoQ).

**Why it matters:** An open-weight agentic model at 1.1T total / 55B active parameters, priced against Kimi K3.1 Pro, extends the open-weight challenge (Kimi, DeepSeek, Qwen) into US hyperscaler territory — and does it vertically integrated with custom silicon, which is the real moat: the benchmark win is partly a Trainium3 sales pitch. The refusal-modification license clause will be the contested point for the open-weight community.

**Sources:**
- https://www.infoq.com/news/2026/12/amazon-ergo/

---

### 2. Google Launches Nano Banana 3 — Layer-Aware, Non-Destructive Image Editing for the Professional Market (Dec 8)

**What happened:** On Tuesday, **Google released Nano Banana 3, its latest image generation model, aimed squarely at professional image editing** (TechCrunch). The headline capability is **decomposing images into layers**: the model differentiates objects well enough that users can pick and edit any object by tapping, sketching, or prompting; change object colors and font styles without touching the rest of the image; separate subjects into icons/stickers; export editable **SVG**; and dynamically reshape shadows when an object moves. It supports transparent backgrounds, multi-turn edits, and version comparison. All generations carry a **Synth ID watermark**. Availability: Gemini app, Google Search, Google Antigravity, Gemini Notebook, a redesigned Gemini in-app editor, Google Pics/Docs/Slides for Ultra and Pro subscribers, Flow, and the Gemini API in Google AI Studio — plus third-party tools including **Adobe, Figma, Comfy, and Unreal Engine**. Google says users have generated **more than 50 billion images** with the Nano Banana line since August 2025.

**Why it matters:** Layer decomposition is the feature that separates generative images from production assets — it moves AI image models from "generate a picture" to "join an existing design workflow," which is why Adobe/Figma/Unreal integration shipped alongside. Expect this to reset expectations for every rival image model and to pressure stock-asset and template markets.

**Sources:**
- https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/

---

### 3. Anthropic Ships Claude Opus 5.5 and QuickBooks-in-Claude; Meta Launches Muse Ember 1.1 at Half the Cost (Dec 8)

**What happened:** Three same-day model/product moves. **Anthropic introduced Claude Opus 5.5**, which "solves most tasks in the same way as the more advanced Fable 5.1 model, but is significantly cheaper than the previous version of Opus 5," and carries cybersecurity/biology safeguards similar to the more powerful Fable model (AKM via Anthropic press release). Separately, **Anthropic launched the QuickBooks in Claude and Intuit Accountant Suite (beta) plugins**, giving Claude **read and write access to the QuickBooks general ledger** — categorizing transactions, reconciling accounts, managing bills, and drafting overdue-invoice reminders, with changes reviewed before they are saved (Anthropic; Arrow AI digest). Meanwhile **Meta launched Muse Ember 1.1**, a new version of its efficient Muse Ember model, which Meta says is "smarter across agents, coding, and multimodal work, at about half the cost per task," available today in Muse Code and the Meta Model API (The Verge).

**Why it matters:** The pattern across all three is cost-per-task compression aimed at business adoption: a cheaper frontier-adjacent Anthropic tier, an accounting agent with real ledger write access (the kind of integration that turns agents from assistants into bookkeeping staff), and Meta halving agent task costs. The QuickBooks plugin's "changes reviewed before saved" design is the emerging template for agentic financial workflows under audit pressure.

**Sources:**
- https://www.akm.ru/eng/news/anthropic-has-introduced-a-more-economical-opus-5-5-model-/
- https://claude.com/resources/articles/intuit-quickbooks-in-claude
- https://www.theverge.com/tech/1051965/meta-is-launching-a-new-version-of-its-efficient-ai-model

---

### 4. NSA Freeze on AI Cryptanalysis: Google, OpenAI, and Anthropic All Paused; Governance Fight Begins (Dec 6–7)

**What happened:** Reuters reported — citing two unnamed people — that **the NSA asked Google, OpenAI, and Anthropic to stop using AI to hunt for weaknesses in encryption, and all three complied** (CoinDesk; Reuters). The freeze isn't uniform: Anthropic has kept the work on ice since October, Google's research stopped in November (newly reported), and OpenAI's pause was first reported by The Information on Nov 30. The pauses come as the NSA weighs **broader curbs: mandatory government security clearances for AI staff doing sensitive encryption work, limits on how far commercial AI users may probe encryption, and a first-look requirement for major code-breaking discoveries** — rules already shared with the AI companies, with no clarity yet on enforcement. This follows the Dec 2 NSA warning that frontier AI companies reported findings affecting some cryptographic systems in use, the joint NSA/ONCD/CISA statement that the advances are not "an immediate and widespread threat," and the Dec 5–6 **OpenAI–Anthropic joint statement** that their independently discovered weaknesses are in the underlying mathematics, reported to the federal government, not published, and **do not affect NIST's post-quantum standards** — while both labs accelerated their own post-quantum migration to the first half of 2027 (CyberScoop; Bloomberg; Al Jazeera; CNBC). Cloudflare CEO Matthew Prince separately urged users to assume "anything that uses RSA or Elliptic Curve cryptography" is affected.

**Why it matters:** The story has shifted from "can AI break crypto?" to "who governs AI-driven cryptanalysis?" — with the US government simultaneously restricting private-lab research (clearances, first-look rights) and pushing accelerated PQC migration. The OpenAI/Anthropic statement's pushback — "American labs are not the only research labs" — is the tell: unilateral US restrictions may just cede cryptanalysis advantage. Meanwhile the Chrome P-256 CA distrust deadline (March 15, 2027) remains the concrete, dated remediation event flowing from this episode.

**Sources:**
- https://www.coindesk.com/tech/2026/12/07/google-openai-and-anthropic-reportedly-froze-ai-encryption-research-at-the-nsa-s-request
- https://cyberscoop.com/anthropic-openai-cryptography-weaknesses-post-quantum-migration/
- https://www.bloomberg.com/news/articles/2026/12/05/anthropic-openai-to-finish-post-quantum-migration-by-june-2027
- https://www.cnbc.com/2026/12/06/openai-anthropic-accelerating-efforts-to-prevent-cryptography-attacks.html

---

### 5. Open-Weight Speech and Robotics Models Keep Multiplying: Cohere Transcribe 2 and Amazon FAR-1 (Dec 7–8)

**What happened:** **Cohere released Transcribe 2 (2B) and Transcribe 2 Nano (450M), open-weight speech recognition models under Apache 2.0** (Cohere blog via e/acc daily; The Decoder). Transcribe 2 posts a **4.39% word error rate on the Hugging Face Open ASR Leaderboard for English**, supports 14 languages with automatic language detection, word-level timestamps, and clean/verbatim modes, and runs locally on-device, via vLLM/Model Vault in cloud, or on Hugging Face. Separately, Amazon's Frontier AI and Robotics group introduced **FAR-1, a 62B-parameter robotics model** processing images, text, depth, and spatial data; Amazon says it responds to new camera images in **under 200 milliseconds**, already runs on **about 500 production robots**, and will deploy ten times more widely in 2027 (Daily AI Brief #602). Cisco also unveiled **Decision Model 1**, a model for bounded network decisions supporting AI agents in AgenticOps (e.g., BGP troubleshooting) (anishoai daily digest).

**Why it matters:** Two distinct open-weight lanes hardened in one week: speech (Apache 2.0, on-device, benchmark-topping) and robotics (closed-loop control at 200ms on a real production fleet). Between them, the "open weights" story is no longer just language — it's the full agent stack, and the robotics lane shows frontier-model companies competing on physical-world latency rather than benchmarks.

**Sources:**
- https://e-acc.ai/daily/2026-12-08
- https://dailyaibrief.com/newsletters/daily-ai-brief/2026-12-07-anthropic-and-openai-find-cryptography-weaknesses-amazon-runs-far-1-on-about-500-robots-and-more-daily-ai-brief-602

---

## New Use Cases

- **Autonomous bookkeeping with human-gated writes:** The QuickBooks-in-Claude plugin (read/write general ledger access, changes reviewed before saved) is a template for agentic finance ops — categorization, reconciliation, and dunning handled by an agent, with the approval gate as the compliance boundary.
- **Layer-native AI image editing in production pipelines:** Nano Banana 3's layer decomposition + SVG export + Adobe/Figma/Unreal availability pushes AI images into professional design workflows rather than one-shot generation; dynamic shadow reshaping targets ad creative and e-commerce asset pipelines.
- **AgenticOps network troubleshooting:** Cisco's Decision Model 1 targets bounded decisions between network context and action — agent-driven BGP troubleshooting and similar operations where the decision space must stay constrained.
- **On-device multilingual speech:** Cohere Transcribe 2 Nano (450M, Apache 2.0) makes 14-language ASR with word-level timestamps a local/on-device capability — relevant for call centers, field apps, and privacy-sensitive transcription.
- **Warehouse robotics at fleet scale:** Amazon's FAR-1 running on ~500 production robots with sub-200ms camera response is a deployed use case, not a demo; the 10x 2027 expansion target makes it a bellwether for embodied-AI adoption.
- **Open-weight agent stacks on custom silicon:** Amazon Ergo's availability in Claude Code, Codex CLI, Kiro, OpenCode, and OpenRouter — with Bedrock Turbo mode — gives teams a path to run 1.1T-class agentic models on owned/leased infrastructure with fine-tuning rights.

---

## Top Rated GitHub Projects Leveraging Agentic/Gen AI

- **[stablyai/orca](https://github.com/stablyai/orca)** — ★ ~158.7k, TypeScript, MIT. Run a fleet of bots with your own subscription (Claude Code, Grok, Codex) across desktop, mobile, and remote runtimes. Shipped v1.4.291 on Dec 5; the most-starred agentic repo and a top monthly gainer (+9.1k in early December) (starpace.dev; agentic GitHub radar Dec 6).
- **[wrong-nebula/forma](https://github.com/wrong-nebula/forma)** — ★ ~10.2k, Rust, GPL-3.0, created Dec 2. A 1.2 MB pure-Rust rewrite of headless Blender built for AI agents: 3D B-rep modeling engine, CLI, and MCP server. Fastest-rising newcomer; most-starred agentic repo created in the last 30 days.
- **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** — +5.1k stars in early December. Self-hosted, model-agnostic AI autonomous penetration testing with evidence-backed findings; community continuation of Autumn-27/ARTEX, AGPL-3.0. Note the irony: offensive-agent tooling trending while the NSA freezes labs' cryptanalysis research (starpace.dev).
- **[obra/superpowers](https://github.com/obra/superpowers)** — ★ ~332k. Agentic skills framework and software-development methodology; consistently top-3 on GitHub trending with ~900 stars/day in early December.
- **[nightly-labs/openbot](https://github.com/nightly-labs/openbot)** — ★ ~2.6k, TypeScript, ~777 stars today. Local-first desktop workspace for persistent AI teammates: run Codex, Claude, and Grok with dedicated workspaces, task queues, file sharing, browser control, and agent-to-agent collaboration (GitHub trending, Dec 8).
- **[makecindy/cindy](https://github.com/makecindy/cindy)** — ★ ~7.6k, TypeScript, ~1,465 stars today. Open-source, out-of-the-box AI agent ("consider it done") (GitHub trending, Dec 8).
- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** — ★ ~216k, TypeScript. Knowledge infrastructure connecting agents to the web; ~969 stars/day in early-December archives (jastfan/github-trending).

*(Star figures are point-in-time snapshots from GitHub trending and December trackers; approximate.)*

---

## Security & Remediation Watch

*Secondary section — carried forward from the main report. Focus: severe, newly disclosed or newly confirmed vulnerabilities with broad worldwide impact.*

### 🚨 NEW zero-day, federal deadline Dec 10: Microsoft Exchange OWA — CVE-2026-145693 (CVSS 9.3, actively exploited, NO PATCH)

**What:** A critical cross-site scripting flaw (CWE-79) in **Outlook Web Access on self-hosted, on-premises Exchange Server** — Microsoft titles it "Microsoft Exchange Server Spoofing Vulnerability," but Kudelski's Dec 8 advisory and NVD's CNA/ADP score (9.3 CRITICAL, CVSS v3.1) confirm XSS. An **unauthenticated attacker only needs to deliver a crafted email**; if the recipient opens it in OWA and "certain interaction conditions" are met, attacker JavaScript runs in the victim's webmail session and can **read or send mail as that user**. Microsoft published it Dec 6 marked **"Exploitation Detected"**; NCSC lists it as actively exploited, and **CISA added it to the KEV catalog Dec 7, ordering FCEB agencies to remediate by Dec 10** under BOD 26-04 (BleepingComputer; Kudelski; tech-insider.org). **Exchange Online is NOT affected. Exchange 2016/2019 are vulnerable, out of support, and will never be patched.** As of Dec 8 there is **no permanent security update** — only the emergency CSP mitigation, which is the *same* mechanism Microsoft shipped for CVE-2026-42897 in May/June 2026 and told admins could be removed (marcpope.com). The mitigation does **not** protect OWA sessions via Internet Explorer or Edge IE-mode (no CSP support).
**Remediate now:** (1) On Exchange SE (June 2026 SU or later; latest Nov26SU 15.2.2562.57), let the **Exchange Emergency Mitigation Service** apply automatically; verify `MitigationsApplied` contains M2 via `Get-ExchangeServer | Format-List Name,MitigationsApplied,MitigationsBlocked` — the EM service will not reapply a mitigation listed in `MitigationsBlocked`, so remove any M2 block and `Restart-Service MSExchangeMitigation`. (2) Air-gapped/EEMS-disabled servers: download current **EOMT (v26.12.07.1557+)** from aka.ms/UnifiedEOMT and run `.\EOMT.ps1 -CVE "CVE-2026-145693"` from elevated EMS — do NOT use the `-CVE "CVE-2026-42897"` definition on SE builds ≥ 15.2.2562.45 (it treats the server as fixed and skips it). (3) **Plan to decommission or isolate Exchange 2016/2019** — vulnerable with no fix path. (4) Assume breach for any exposed OWA server serving users without verified CSP mitigation on/after Dec 6.
- https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/
- https://kudelskisecurity.com/research/advisory---microsoft-exchange-server-critical-xss-zero-day-via-owa-md
- https://www.cisa.gov/news-events/alerts/2026/12/07/cisa-adds-one-known-exploited-vulnerability-catalog

### 🚨 NEW: SAP December Patch Day — two CVSS 10.0s and eight critical notes (Dec 8)

**What:** SAP released **38 new/updated security notes resolving 61 vulnerabilities**, eight of them critical (SecurityWeek; Onapsis). The two CVSS 10.0s: **CVE-2026-120171** (missing authorization check in **SAP Commerce Cloud yForms** — exploitable without authentication if specific modules are enabled and the component is externally accessible) and **CVE-2026-120164** (authorization bypass in **SAP BTP Kyma Runtime API Gateway** — overlapping permissive/restrictive API rules allow **unauthenticated access to a protected root path**, letting attackers read/modify backend data). Also critical: **CVE-2026-109795** (9.9, S4CRM missing authorization check — note updated in December with manual pre-implementation steps), **CVE-2026-40477** (9.8, SSTI → unauthenticated RCE in SEEBURGER Business Integration Suite integrated with SAP Global Trade Services; also CVE-2026-40478/41901), **CVE-2026-120166** (9.6, code injection via crafted OpenAPI specs in SAP Cloud SDK for JavaScript OpenAPI Generator → OS commands, credential access), **CVE-2026-120172** (9.1, HANA network protocol handler memory corruption → indexserver crash + network receive-buffer bytes possibly containing SQL statements), **CVE-2026-91403** (9.1, Commerce Cloud improper certificate validation → MITM of external-system communications; applies to instances predating Oct 29, 2026), and **CVE-2026-120161** (9.0, Web Dispatcher EPP memory corruption — same bug as September's CVE-2026-44756, CVSS 10, but requires a specific undocumented parameter set to TRUE). No exploitation in the wild reported.
**Remediate now:** Apply SAP's December notes by component priority (BTP Kyma Runtime and externally-reachable Commerce Cloud first); for CVE-2026-91403, build/deploy a new application version to consume patched subcomponents and audit ad-hoc configurations that don't auto-consume updates; follow the updated S4CRM note's manual pre-implementation steps.
- https://www.securityweek.com/sap-patches-critical-flaws-on-december-2026-patch-day/

### 🚨 NEW: TeamViewer critical flaw — CVE-2026-125690 (CVSS 10.0), patched Dec 7–8

**What:** The Hacker News reports **TeamViewer released security updates for all supported platforms on Monday fixing a critical vulnerability carrying a CVSS score of 10.0**, tracked as **CVE-2026-125690** (defend.network/NVD verification, Dec 8). No exploitation reported as of Dec 8; affected-version details were not yet consolidated at compilation time.
**Remediate now:** Update TeamViewer clients/hosts to Monday's releases on all supported platforms immediately given the perfect score; treat any unpatched remote-access software as priority-one exposure.
- https://defend.network/briefings/exchange-owa-zero-day-teamviewer-lg-energy-attack-2026-12-08.html

### 🚨 Carry-forward, still open: Shibboleth SP / OpenSAML SAML forgery — CVE-2026-145755 (CVSS 9.1)

No patch-status change since Dec 6 disclosure: **OpenSAML C++ < 3.3.2** signature-verification flaw enabling forged SAML assertions via the **default-enabled SAML 2 ECP endpoint**; the project lead calls it the worst flaw in Shibboleth's history. **Update OpenSAML C++ ≥ 3.3.2** (restart shibd + web-server module; on Linux the separate `libsaml` package must be updated too), **Shibboleth SP ≥ 3.6.1 on Windows**; Debian 12 had no fixed package as of Dec 6 — mitigate by disabling the ECP endpoint. No public PoC or confirmed in-the-wild exploitation.
- https://blog.ostorlab.co/shibboleth-sp-saml-auth-bypass-cve-2026-145755.html
- https://github.com/advisories/GHSA-W8PM-5F44-VC43

### 🚨 Carry-forward, hard deadline Mar 15, 2027: Chrome P-256 CA distrust (~25% of trusted TLS certs)

Unchanged from yesterday and now compounded by the NSA crypto episode: Chrome 164+ will stop trusting certificates chaining to **any ECDSA P-256 CA key** on March 15, 2027. **The renewal trap is live: any 90-day certificate issued from a P-256 CA on or after December 15, 2026 will be valid on the deadline date and then break.** Audit every chain (intermediates included); affected roots include Amazon Root CA 3, GlobalSign ECC Root CA – R4, e-Szigno Root CA 2017.
- https://blog.google/security/keeping-https-connections-safe-in-chrome

### ⚠️ Carry-forward: WP Rocket unauthenticated RCE — CVE-2026-125812 (CVSS 9.8), exploitation escalating

Active exploitation continues (Wordfence reported 135 blocked attacks in 24 hours on Dec 5; plugin on 5.5M+ sites). Versions **before 3.24.2** are exploitable when *either* "LazyLoad for CSS background images" *or* "Host Fonts Locally" is enabled. **Remediate:** update to **≥ 3.24.2** (or disable both features), then hunt for planted `wp-media-*.php` files and `rocket_beacon` POSTs — patching does not remove existing webshells.

### 🔮 Watch: AI-discovered crypto weaknesses + NSA PQC directive + Chrome deadline — the migration clock is now the remediation

Beyond classic CVEs, the **OpenAI/Anthropic joint statement**, the **NSA's December 2 PQC advisory**, the reported **NSA freeze on AI cryptanalysis research**, and **Chrome's dated P-256 CA distrust** mean every organization running RSA/ECC-dependent systems faces converging government- and browser-enforced migration timelines. **Action:** begin cryptographic inventory, prioritize H1 2027 migration for critical systems, track NIST PQC standards (unaffected by the disclosed weaknesses), and evaluate MTC adoption as Chrome ships post-quantum certificate support early next year.

**Also tracked (carried forward):** **Mitel MiCollab CVE-2026-133311** and **Danfoss AK-SM 800A CVE-2025-41450** are KEV due **Dec 9 (tomorrow)**. **TYPO3 CVE-2026-125160** due Dec 14; **Acronis Backup CVE-2026-87887** due Dec 17. **Veeam Service Provider Console** CVE-2026-58072/58073 (9.0/9.5) exploited per Canada's Cyber Centre — fix is 9.3.0.35057. **JetBrains TeamCity CVE-2026-136858** (9.1) now exploited — update to 2026.1.7 / 2026.2.3 / 2026.3 or install the security patch plugin. **Rejetto HFS CVE-2026-61500** remains KEV-listed past its Dec 3 due date — upgrade or take it off the public internet.

---

## Sources

- https://www.infoq.com/news/2026/12/amazon-ergo/
- https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/
- https://www.theverge.com/tech/1051965/meta-is-launching-a-new-version-of-its-efficient-ai-model
- https://www.akm.ru/eng/news/anthropic-has-introduced-a-more-economical-opus-5-5-model-/
- https://claude.com/resources/articles/intuit-quickbooks-in-claude
- https://www.coindesk.com/tech/2026/12/07/google-openai-and-anthropic-reportedly-froze-ai-encryption-research-at-the-nsa-s-request
- https://cyberscoop.com/anthropic-openai-cryptography-weaknesses-post-quantum-migration/
- https://www.cnbc.com/2026/12/06/openai-anthropic-accelerating-efforts-to-prevent-cryptography-attacks.html
- https://www.bloomberg.com/news/articles/2026/12/05/anthropic-openai-to-finish-post-quantum-migration-by-june-2027
- https://e-acc.ai/daily/2026-12-08
- https://dailyaibrief.com/newsletters/daily-ai-brief/2026-12-07-anthropic-and-openai-find-cryptography-weaknesses-amazon-runs-far-1-on-about-500-robots-and-more-daily-ai-brief-602
- https://arrow-ai.us/blog/ai-news-december-2026
- https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/
- https://kudelskisecurity.com/research/advisory---microsoft-exchange-server-critical-xss-zero-day-via-owa-md
- https://tech-insider.org/exchange-owa-zero-day-cve-2026-145693-cvss-9-3-no-patch/
- https://www.securityweek.com/sap-patches-critical-flaws-on-december-2026-patch-day/
- https://defend.network/briefings/exchange-owa-zero-day-teamviewer-lg-energy-attack-2026-12-08.html
- https://www.cisa.gov/news-events/alerts/2026/12/07/cisa-adds-one-known-exploited-vulnerability-catalog
- https://www.marcpope.com/blog/microsoft-told-exchange-admins-to-remove-the-owa-mitigation-in-july-and-now-it-s-the-only-fix-for-a-live-zero-day
- https://blog.google/security/keeping-https-connections-safe-in-chrome
- https://blog.ostorlab.co/shibboleth-sp-saml-auth-bypass-cve-2026-145755.html
- https://github.com/advisories/GHSA-W8PM-5F44-VC43
- https://github.com/trending
- https://starpace.dev/monthly/2026-12
- https://ramishaheen.cloud/knowledge-village/agentic-github/2026-12-06

---

## Compilation Note

Compiled Tuesday, December 8, 2026 (09:10–09:45 PST, America/Los_Angeles) by the ai-research cron job. Research pass covered Dec 7–8, 2026 via live web search across InfoQ, TechCrunch, The Verge, AKM/Anthropic press materials, CoinDesk, CyberScoop, Bloomberg, CNBC, BleepingComputer, SecurityWeek, Kudelski Security, defend.network/NVD verification, CISA, Arrow AI, e/acc daily, Daily AI Brief, anishoai, GitHub trending, Starpace, and the agentic GitHub radar. All five advancement stories are new relative to the December 7 edition (which led on Meta Muse's EU launch, Gemini 4 Neon's 100T tokens, the Chrome P-256 CA distrust, DeepMind/Molecule.one's 31-day chemistry result, and the Poincaré verification lag); the NSA crypto-freeze story reappears today only as the governance escalation reported by Reuters/CoinDesk. The Amazon Ergo release and Nano Banana 3 launch broke today and are the lead stories. Security Watch adds three new items — the actively exploited Exchange OWA zero-day CVE-2026-145693 (KEV Dec 7, federal deadline Dec 10, no patch), SAP's December Patch Day (two CVSS 10.0s), and the CVSS 10.0 TeamViewer fix CVE-2026-125690 — while carrying forward Shibboleth CVE-2026-145755, the Chrome P-256 deadline, WP Rocket CVE-2026-125812, and the remaining KEV calendar. GitHub star figures re-checked against live trending trackers Dec 3–8. Figures and benchmark scores are as reported by the cited outlets and are not independently verified.
