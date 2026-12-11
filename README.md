# 🔬 Agentic AI & Generative AI Research Report — Friday, December 11, 2026

*Compiled Friday, December 11, 2026 (America/Los_Angeles) from a fresh research pass on December 10–11, 2026. Today's edition is led by **AWS making Amazon Ergo generally available on Bedrock — an open-weight agentic-coding model at 400+ output tokens/sec and $1/$3 per M tokens — alongside AWS Greenlight, a governance layer for AI-agent identity, spend controls, testing, and compliance**, and **Google shipping two frontier speech-to-text models (Gemini Transcribe 1 and Transcribe Live 1) while opening a pilot that lets AI Ultra subscribers run Gemini 4 inside seven third-party coding agents through January 9, 2027**. **Midjourney V9 arrives with live previews while you type, a 4K upscaler, and a thinking mode; Black Forest Labs ships FLUX 3.1 Video, generating video with audio from reference images, clips, and recordings; and Meta's Muse Ember 1.1 cuts small-model agent-subtask pricing 30% to $0.07/M input**. Security Watch is headlined by **a second emergency IIS zero-day, CVE-2026-105519 (CVSS 8.1), patched out-of-band December 10 after active exploitation and added to CISA KEV the same day with a December 13 federal deadline — two days after NemesIIS (CVE-2026-142748), which has escalated from exploitation attempts to mass compromise with 2,261 hosts counted by Huntress and a CISA stand-alone "patch now" alert**, plus **Fortinet's actively exploited FortiManager/FortiAnalyzer authentication bypass CVE-2026-147577 (CVSS 9.6, KEV, due Dec 13) and a new Palo Alto PAN-OS SAML signature flaw CVE-2026-0342 (KEV, due Dec 24)**. Figures below are as reported by the cited outlets and are not independently verified.*

---

## Top 5 Latest Advancements

### 1. AWS Makes Amazon Ergo GA on Bedrock and Launches Greenlight — Governance for AI-Agent Identity, Spend, and Compliance (Dec 10)

**What happened:** On Thursday, **AWS launched the Amazon Ergo model generally available on Amazon Bedrock** and introduced **AWS Greenlight for governing AI agents**, as part of a broader push to move agents from pilots to fleet-scale operations (Ecommerce News Asia; AWS). Ergo is an **open-weight model for software engineering and agentic workflows**, runnable through Bedrock or on customer infrastructure, which AWS says performs strongly on public agentic benchmarks including **DeepSWE, AutomationBench-AA, and Terminal-Bench Science 0.1** and ranked first among open-weight models on internal holdback evaluations spanning retail to chip design. Pricing/throughput: **400+ output tokens per second at $1/M input and $3/M output on Bedrock**, with a **turbo mode hitting 2,200 output tokens/sec in limited preview**; AWS claims Ergo completes tasks **50% faster at 10% lower cost than Kimi K3.1 Pro** and **3.5x faster than Opus 5.5 at one-tenth the cost**. Open weights can be customized via SageMaker AI. Around the model, AWS shipped the agent-governance stack: **Bedrock Gateway (limited preview)** for managed model access with per-user/group budgets, **smart routing within Anthropic and OpenAI model families** by complexity, plus new tooling for **model routing, spending controls, agent identity, testing, and compliance**.

**Why it matters:** Ergo's GA completes the arc that started with its December 8 open-weight release: the strongest open-weight agentic-coding models now ship with hyperscaler-grade throughput economics ($1/$3 per M tokens at 400+ tok/s). But the more consequential piece is Greenlight + Bedrock Gateway — **agent identity, budgets, and compliance tooling is the missing enterprise layer for fleets of coding agents**, and AWS is betting that governance, not raw model quality, is what unlocks multi-team agent deployment. The open weights also mean Ergo escapes Bedrock lock-in entirely.

**Sources:**
- https://ecommercenews.asia/story/aws-launches-ergo-model-greenlight-for-ai-agents
- https://dailyai.report/archive/2026-12-10

---

### 2. Google Ships Gemini Transcribe 1 and Transcribe Live 1 — Frontier Speech-to-Text for Voice Agents and Long-Form Audio (Dec 10–11)

**What happened:** Google launched **two new speech-to-text models: Gemini Transcribe Live 1** for real-time streaming (phone calls, voice agents) and **Gemini Transcribe 1** for prerecorded audio (The Neuron; lgtm.news; Bles Software Daily AI Roundup). Live 1 **ranks #1 on Voice Arena for streaming**, staying accurate with accented speech and background chatter; the batch model handles **recordings up to 8 hours per request**, with **word-level timestamps, speaker diarization for up to 8 speakers** (in recordings under 15 minutes), **up to 1,000 custom vocabulary terms** for niche jargon, and processing **~30% faster than Gemini 3.5 Transcribe**. Google is also building the models directly into the Gemini app. Separately, Google confirmed the **AI Ultra pilot that lets subscribers run Gemini 4 inside third-party coding agents** — Amp, Vercel's fx, Hermes Agent, omp, OpenClaw, OpenCode, and Pi — with a **separate monthly allowance that does not consume Gemini app/AI Studio/Antigravity limits**, running through **January 9, 2027**; the connection permits model use only, not access to private Gmail/Drive data.

**Why it matters:** Sub-second streaming accuracy under noise is the unlock for real-time voice agents that can survive real phone lines, and 8-hour batch transcription with 1,000 custom terms targets the enterprise meeting/call-archive market directly. The Ultra pilot is the strategic story: **Google is distributing Gemini 4 through rival and open coding harnesses** — the same "distribution layer" play as the Gemini agent rollout, extended to the developer toolchain, with a hard January 9 end date that makes it a now-or-never evaluation window.

**Sources:**
- https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-11-2026/
- https://lgtm.news/daily/2026-12-11
- https://roundup.bles-software.com/journal/2026-12-11/
- https://aihot.news/daily/2026-12-10

---

### 3. Midjourney V9: Live Previews While You Type, 4K Upscaling, and a Thinking Mode (Dec 9–10)

**What happened:** **Midjourney released its V9 image models**, headlined by **live image previews inside the prompt bar** on a redesigned website — you watch a visual interpretation form as you type instead of waiting for a full generation (The Neuron; vcdx133; The Defiant). Per Midjourney's model documentation, **V9 accepts prompts up to 4x longer than V8.2**, renders text/typography more reliably, and adds a **Thinking mode for complex, long-horizon instructions**. A new upscaler pushes resolution to **4,096 pixels**, replacing the previous 2K options, and the updated editing model **maintains faces and character details more consistently** — though editing a V9 image still outputs a V8.2 image. **V9 is now the default model**, with V8.2 still available, and the redesigned site is rolling out gradually; Midjourney gave existing subscribers 25 free images to try it.

**Why it matters:** Live previews collapse the generate-inspect-rewrite loop that dominates iterative image work — the interface, not just the weights, is the upgrade. The 4x prompt length plus Thinking mode pushes Midjourney into complex-scene territory previously reserved for instruction-tuned LLMs, and character-consistent editing matters most for the recurring-character/brand use cases where Midjourney has real commercial pull. The V9-edit-outputs-V8.2 wrinkle is a versioning debt worth watching.

**Sources:**
- https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-11-2026/
- https://vcdx133.com/2026/12/10/ai-daily-dec-10-2026/
- https://thedefiant.io/frontier/ai/midjourney-v9-adds-live-image-previews-and-4k-upscaling
- https://aihot.news/items/z0o1t3hzpysd8oz1g6moybqqi

---

### 4. Black Forest Labs FLUX 3.1 Video: Sound-Aware Reference-to-Video in One Request (Dec 10)

**What happened:** **Black Forest Labs released FLUX 3.1 Video**, a reference-to-video model that **combines images, video clips, and audio recordings in a single request to generate video with sound**, maintaining **character and product consistency across shots** (BFL blog; The Neuron; Atlasnote). The **Quality and Fast versions took the top two spots in selected multi-reference video-generation tests on the Artificial Analysis Intelligence platform**. The model supports **clips up to 20 seconds**, though BFL says shorter clips built from one to three references produce the strongest results, and longer/more complex scenes remain challenging. It landed the same news cycle as ShengShu AI's open-sourced **Vidu S3** real-time 1080p streaming video model, making video generation a two-front race this week.

**Why it matters:** Audio-aware generation with cross-shot identity consistency is the difference between demo clips and usable product/marketing video — FLUX 3.1 treats sound as a first-class reference input rather than a post-processing step. For connected-clip video pipelines, reference-conditioned consistency is the capability that matters most, and BFL's top-two platform placement gives it the benchmark high ground over open-weight rivals shipping the same week.

**Sources:**
- https://bfl.ai/blog/flux-3-1-video
- https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-11-2026/
- https://atlasnote.ai/en/brief/2026-12-10-daily
- https://aihot.news/items/wd9ocbtzpxyw2u651kk63jz5h

---

### 5. Meta's Muse Ember 1.1 Cuts Agent-Subtask Costs 30%; MiniMax Open-Sources MFlashKV; Mistral Ships Clipstral (Dec 10)

**What happened:** Three efficiency-focused releases landed December 10. **Meta released Muse Ember 1.1**, its small model for agent subtasks: **list pricing drops 30% to $0.07/M input tokens**, the 1.0 long-prompt surcharge is removed, and Meta claims **roughly half the cost per task** of the first version; the proprietary multimodal model carries a **1M-token context** and scores **54.0 on Terminal-Bench 4.1-AA vs 33.3 for Claude Haiku 5.5**, though it trails Haiku on FrontierCode 2.0.1-AA (29.7 vs 34.9) (AIBriefs; The Verge via vcdx133). **MiniMax open-sourced MFlashKV**, moving KV cache from HBM to SSDs — extending its harness-efficiency push (covered in the December 9 edition) down into the memory hierarchy. And **Mistral released Clipstral, a 1.2B open-weight multimodal embedding model** for text/image retrieval (AIBriefs). The same day, **Perplexity launched Perplexity for Security**, an agent platform for security workflows, and **Databricks made Genie Code CLI generally available** for local AI coding.

**Why it matters:** The sub-$0.10/M-input tier is consolidating around agent *subtasks* — classification, extraction, routing — where a 54.0 Terminal-Bench score at half the cost per task beats a frontier model. MFlashKV signals the next cost frontier: **inference economics are moving from prompt engineering into storage-hierarchy engineering**, exactly the "accepted work per unit of scarce resource" framing MiniMax's harness report argued for. For teams running agent fleets, the December 10 cohort (Ember 1.1, MFlashKV, Clipstral) is a coherent cheap-and-fast stack.

**Sources:**
- https://aibriefs.news/ai-news-today
- https://vcdx133.com/2026/12/10/ai-daily-dec-10-2026/
- https://dailyai.report/archive/2026-12-10

---

## New Use Cases

- **Governed agent fleets on Bedrock:** AWS Greenlight + Bedrock Gateway turn agent identity, per-team budgets, and compliance evidence into managed services — the operational pattern for running hundreds of coding agents across an organization without a billing or identity surprise.
- **Gemini 4 inside rival harnesses:** The AI Ultra pilot (through Jan 9, 2027) lets developers run Gemini 4 in OpenCode, Amp, Pi, Hermes, and five other third-party agents on a separate allowance — a low-risk way to benchmark frontier models against your current harness before committing.
- **Real-time voice agents that survive phone lines:** Gemini Transcribe Live 1's #1 Voice Arena streaming rank with accent/background-noise robustness targets exactly the production gap (noisy PSTN audio) that has kept voice agents out of contact centers.
- **Private, encrypted coding agents:** Proton launched **Lumo Code**, an open-source terminal coding agent (macOS/Windows/Linux) whose requests are **end-to-end encrypted on-device** before hitting Lumo 2.0 Max inference in Switzerland and the EU; it also supports third-party OpenAI/Anthropic models plus local Ollama/LM Studio backends, MCP integrations for GitHub/Jira/Slack/Sentry, a CI-monitoring "Hunting" mode, and **signed activity logs verifiable via `lumo verify`** (CyberInsider; AI Weekly). For regulated shops, auditable + encrypted + local-backend optionality in one open-source agent is a new template.
- **Deterministic AI security auditing:** Cloudflare open-sourced a rebuilt **security-audit-skill** that replaces prompt-driven auditing with a **code harness** — no dedicated security model required — finding **7 of 10 known, already-fixed vulnerabilities in blind tests** at **$15–$100 per full audit**, with ~90% run-to-run consistency vs ~50% for tested open-source alternatives (Cloudflare blog; AIHOT). Security review becomes a repeatable, budgetable pipeline step.
- **Agents as first-class cloud workloads:** Claude Managed Agents for Amazon Bedrock entered preview — Anthropic's managed agent loop running under an IAM role with tools in a controlled environment and private systems behind AgentCore Gateway (rclabs.ai daily) — normalizing "agent as a workload with cloud-native auth" alongside Lambda and ECS.

---

## Top Rated GitHub Projects Leveraging Agentic/Gen AI

- **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** — ★ 17,368 (live GitHub API, Dec 11), Rust, Apache-2.0. The ultra-sparse-MoE inference engine that spreads models across GPU VRAM, RAM, and SSD — **+2,859 stars in two days** since the Dec 9 edition (14,509), still the fastest-rising inference repo on the platform; one-click hookup to Pi, OpenCode, Hermes, and Codex.
- **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** — ★ 84,801 (live API), JavaScript, MIT. Cloudflare's rebuilt coding-agent security-audit skill: multi-phase audits as a deterministic code harness with independently verified, machine-readable findings; 7/10 on blind-tested known vulnerabilities at $15–$100 per audit (see New Use Cases).
- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** — ★ 219,369 (live API), TypeScript, AGPL-3.0. Knowledge infrastructure connecting agents to the web; still compounding at ~900+ stars/day.
- **[jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)** — ★ 33,138 (live API), JavaScript, Apache-2.0. Turns any website into a CLI and lets agents automate your logged-in Chrome; 170+ site adapters.
- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** — ★ 10,949 (live API), Python, Apache-2.0. Autonomous red-team agent running full attack chains in a hardened Kali sandbox; +1,210 stars since Dec 9 as NemesIIS exploitation dominates security news cycles.
- **[MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)** — ★ 3,272 (live API), TypeScript, MIT. The harness behind the 57.1%-fewer-tokens report; +616 stars since Dec 9, now shipping alongside the MFlashKV KV-cache-to-SSD release.
- **[QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)** — ★ 2,455 (live API, Dec 11). Alibaba's Qwen-SVG: one model that represents **images, video, text, and audio as a single SVG code stream** (`<path>` for shapes, `<animateTransform>` for motion, a custom `<cosine>` element whose quantized coefficients decode to speech/music); repo demos reconstruct 73,168 Mandarin audio samples from 107 lines of SVG. Report + README only so far — no weights or code yet.
- **[apple-aiml-research/ml-simplefold](https://github.com/apple-aiml-research/ml-simplefold)** — ★ 1,091 (live API), Python, MIT. Apple's **SimpleFold2**, a flow-matching biomolecular co-folding model built **exclusively from general-purpose transformer blocks** (no pair representations or equivariant modules), predicting all-atom structures for proteins, DNA, RNA, and ligands; runs natively on Apple silicon via MLX.

*(Star figures verified against the live GitHub API on Dec 11; deltas measured against the Dec 9 edition.)*

---

## Security & Remediation Watch

*Secondary section — carried forward from the main report. Focus: severe, newly disclosed or newly confirmed vulnerabilities with broad worldwide impact.*

### 🚨 NEW — patch immediately: second IIS zero-day CVE-2026-105519, exploited before a fix existed — out-of-band update Dec 10; KEV due Dec 13

**What:** Two days after Patch Tuesday fixed NemesIIS, Microsoft pushed an **out-of-band update on December 10 for CVE-2026-105519**, an **improper-resolution-of-path-equivalence flaw (CWE-41) in IIS** that lets an **unauthenticated remote attacker bypass application access restrictions** and — depending on configuration — disclose data, crash the service, or **execute code** (MSRC; BleepingComputer; Beazley; SecurityOnline). Microsoft rates it **Critical (CVSS 3.1: 8.1)** and confirms **active exploitation**; **CISA added it to KEV the same day the CVE was published — the fastest turnaround in the catalog — with a federal due date of December 13**. Exploitation requires apps using **ASP.NET Forms authentication together with configuration-based access restrictions** (the classic `<location>`/`<authorization>` rules in web.config), so exposure is narrower than NemesIIS but still spans **Windows 10/11 and Windows Server 2016–2025 with IIS installed**. Public exploit details are circulating (Vulners lists GitHub entries dated Dec 10; Tenable has not verified a claimed PoC). Microsoft's Defender detection: **Exploit:Win32/IISMemLeak.BT**.
**Remediate now:** (1) Install the **December 10 out-of-band update** on every IIS server — internet-facing first; the packages are **cumulative**, so systems that missed Tuesday's NemesIIS fix get both in one restart. Per-version KBs: **KB5143579/KB5143587 (hotpatch)** for Win11 24H2/25H2/26H2, **KB5143580/KB5143588 (hotpatch)** for Server 2025, **KB5143584** for Server 2022, **KB5143582** for Server 2019/Win10 1809, **KB5143581** for Server 2016/Win10 1607, **KB5143583** for Win10 21H2/22H2. (2) **Restart — Microsoft warns "you are not protected until the restart is complete."** (3) Inventory apps using Forms auth + config-based access rules (the exposed class). (4) Interim: custom **Azure Front Door WAF rule** per MSRC guidance — a stopgap, not a fix.
- https://labs.beazley.security/advisories/BSL-A1263
- https://securityonline.info/cve-2026-105519-microsoft-iis-rce-exploited
- https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/
- https://windowsforum.com/news/windows-11-kb5143587-hotpatch-fixes-actively-exploited-iis-vulnerability-cve-2026-105519.456421/latest

### 🚨 ESCALATED — NemesIIS CVE-2026-142748: from attempts to mass compromise (2,261 hosts), CISA "patch now" alert; KEV due TOMORROW Dec 12; stolen machine keys survive patching

**What:** Yesterday's "exploitation within hours" story has become **mass exploitation**. Microsoft changed its advisory to **"Exploited: Yes"** on December 10 and CISA published a **stand-alone alert urging immediate patching** of the ASP.NET/.NET Framework code-injection flaw (CISA; UofT Security; The Hacker News; Carthage Electronics). **Huntress counted 2,261 compromised hosts by early Dec 10**; GreyNoise logged **2,190 IPs probing or exploiting**, one honeypot operator recorded **12,000+ attempts from 773 addresses in 47 countries**, and CrowdStrike says ~half of confirmed compromises are in the US. Attackers are **stealing ASP.NET machine keys, writing web shells, and installing TDGate, Cobalt Strike, and cryptominers**. Critical caveats: **Windows Server 2012/2012 R2 are vulnerable, actively exploited, and have no Microsoft fix** (a 0patch micropatch is the only option); a **second flaw fixed the same day, iis2bleed (CVE-2026-145705, CVSS 7.5)**, leaks **web.config including machine keys and database passwords** over HTTP/2 and HTTP/3 via HTTP.sys and needs the **December Windows cumulative update** (not the .NET one); and **a stolen machine key still works after patching** — deserialization RCE persists until you rotate.
**Remediate now:** (1) Apply the **Dec 8 .NET Framework updates + December Windows cumulative update** and **restart** — internet-facing IIS by end of day today. (2) **Rotate ASP.NET machine keys** on every exposed host, then hunt for web shells and the IOCs above. (3) Assume breach for any server reachable before patching. (4) KEV federal due date is **December 12 — tomorrow**.
- https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching
- https://security.utoronto.ca/advisories/critical-rce-in-microsoft-iis-and-asp-net-nemesiis
- https://carthageelectronics.com/december-10-2026-cve-threat-brief
- https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html

### 🚨 NEW — Fortinet FortiManager/FortiAnalyzer auth bypass CVE-2026-147577 (CVSS 9.6) exploited in the wild; KEV due Dec 13; second 9.8 flaw reaches 7.2

**What:** Fortinet disclosed **CVE-2026-147577** (advisory **FG-IR-26-290**), an **improper-authentication (CWE-287) flaw in the FortiManager and FortiAnalyzer admin interfaces** allowing an **unauthenticated attacker to execute unauthorized code or commands via crafted HTTP/HTTPS requests**; Fortinet confirms it was **found being exploited in the wild on FortiManager** (SecurityAffairs; Fortinet PSIRT; BleepingComputer). **CVSS 9.6; added to KEV Dec 10, federal due Dec 13.** Affected: **FortiManager/FortiAnalyzer and Cloud versions 8.0.1–8.0.2 and 7.6.8** (7.4 and 7.2 branches unaffected by this CVE). Fortinet published **four attacker IPs and one file IOC: `/tmp/a_auth_keys.bak`** (check with `diagnose system filesystem list tmp`). A **second, more severe Fortinet flaw CVE-2026-149137 (CVSS 9.8) reaches back to the 7.2 branch** and should be checked in the same advisory sweep.
**Remediate now:** Update to **FortiManager/FortiAnalyzer 8.0.3+ or 7.6.9+**; review the FG-IR-26-290 IOCs for compromise; check 7.x estates against CVE-2026-149137 as well.
- https://securityaffairs.com/205197/hacking/fortinet-fixes-critical-fortimanager-flaw-exploited-in-the-wild.html
- https://fortiguard.fortinet.com/psirt/FG-IR-26-290
- https://www.bleepingcomputer.com/news/security/fortinet-warns-of-critical-fortimanager-flaw-exploited-in-attacks/

### 🚨 NEW — CISA KEV Dec 10 batch: Palo Alto PAN-OS SAML signature flaw CVE-2026-0342 (due Dec 24) + JetBrains TeamCity CVE-2026-136858 (due Dec 13)

**What:** Alongside the IIS and Fortinet entries, CISA's December 10 KEV update (catalog version **2026.12.10**, now **1,825 entries**) added **CVE-2026-0342** — an **improper verification of cryptographic signature in PAN-OS SAML authentication** letting an unauthenticated attacker cause **denial of service or make the firewall issue unauthorized requests to internal services** (CWE-347; federal due **Dec 24**) — and **CVE-2026-136858**, the **JetBrains TeamCity authorization bypass through user-controlled key** already carried forward as exploited (federal due **Dec 13**; update to **2026.1.7 / 2026.2.3 / 2026.3** or install the security patch plugin). Three of Thursday's four additions are due **Saturday, December 13**.
**Remediate now:** Apply Palo Alto's guidance for CVE-2026-0342 per security.paloaltonetworks.com; prioritize internet-facing PAN-OS and any SAML-authenticated management paths. TeamCity shops: patch to the fixed trains now — the KEV clock is 48 hours out.
- https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog
- https://security.paloaltonetworks.com/CVE-2026-0342
- https://dailyciso.com/kev/2026-12

### ⚠️ NEW — Linux kernel TCP/IP pair CVE-2026-143204 / CVE-2026-143466 (CVSS 7.8): local root, public exploit, no user namespaces needed

**What:** Researcher Hyunwoo Kim published working exploits for **two Linux TCP/IP flaws — CVE-2026-143204 and CVE-2026-143466, both CVSS 7.8** — that let an ordinary local user escalate to root; unlike many kernel bugs, **they do not require user namespaces**, so the usual hardening trick does not stop them (The Hacker News via Carthage Electronics). His public exploit targets **Ubuntu 26.04**. **Fixed kernels shipped late last week**: Debian **6.1.194-1** (Debian 12) and **6.12.121-1** (Debian 13); **Ubuntu had not shipped a fixed package as of Dec 10**.
**Remediate now:** Debian users: install the fixed kernels above and reboot. Ubuntu users: no fixed package yet — restrict untrusted local access (containers, multi-tenant hosts) until it lands, and watch for the USN.
- https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html
- https://carthageelectronics.com/december-10-2026-cve-threat-brief

### 🚨 Carry-forward, federal deadline PASSED (Dec 10): Exchange OWA zero-day CVE-2026-145693

The Exchange OWA XSS zero-day from December Patch Tuesday reached its **CISA federal remediation deadline yesterday, December 10, and remains without a permanent fix**. Verify the **Exchange Emergency Mitigation Service** applied M2 (`Get-ExchangeServer | Format-List Name,MitigationsApplied,MitigationsBlocked`) or run **EOMT v26.12.07.1557+**; Exchange 2016/2019 are out of support and will never be patched — decommission or isolate; assume breach for exposed OWA servers without verified mitigation on/after Dec 6. Exchange Online is not affected.
- https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day

### 🚨 Carry-forward, still open: Shibboleth SP / OpenSAML SAML forgery — CVE-2026-145755 (CVSS 9.1)

Unchanged since Dec 6: **OpenSAML C++ < 3.3.2** signature-verification flaw enabling forged SAML assertions via the **default-enabled SAML 2 ECP endpoint**. **Update OpenSAML C++ ≥ 3.3.2** (restart shibd + web-server module; update the separate `libsaml` package on Linux), **Shibboleth SP ≥ 3.6.1 on Windows**; mitigate by disabling the ECP endpoint where no fixed package exists. No public PoC or confirmed in-the-wild exploitation.
- https://blog.ostorlab.co/shibboleth-sp-saml-auth-bypass-cve-2026-145755.html
- https://github.com/advisories/GHSA-W8PM-5F44-VC43

### 🚨 Carry-forward, renewal trap NOW LIVE: Chrome P-256 CA distrust — deadline Mar 15, 2027; 90-day certs issued after Dec 15 will break

Chrome 164+ will stop trusting certificates chaining to **any ECDSA P-256 CA key** on **March 15, 2027**. **The renewal trap is live: any 90-day certificate issued from a P-256 CA on or after December 15 — four days from now — will be valid on the deadline date and then break.** Audit every chain (intermediates included); affected roots include Amazon Root CA 3, GlobalSign ECC Root CA – R4, e-Szigno Root CA 2017.
- https://blog.google/security/keeping-https-connections-safe-in-chrome

### ⚠️ Carry-forward: WP Rocket unauthenticated RCE — CVE-2026-125812 (CVSS 9.8)

Active exploitation continues (plugin on 5.5M+ sites). Versions **before 3.24.2** are exploitable when *either* "LazyLoad for CSS background images" *or* "Host Fonts Locally" is enabled. **Remediate:** update to **≥ 3.24.2** (or disable both features), then hunt for planted `wp-media-*.php` files and `rocket_beacon` POSTs — patching does not remove existing webshells.

### 🔮 Watch: AI-discovered crypto weaknesses + NSA PQC directive + Chrome deadline — the migration clock is now the remediation

The **OpenAI/Anthropic joint statement**, the **NSA's December 2 PQC advisory**, the reported **NSA freeze on AI cryptanalysis research**, and **Chrome's dated P-256 CA distrust** mean every organization running RSA/ECC-dependent systems faces converging government- and browser-enforced migration timelines. **Action:** begin cryptographic inventory, prioritize H1 2027 migration for critical systems, track NIST PQC standards, and evaluate MTC adoption as Chrome ships post-quantum certificate support early next year. Anthropic separately reports **18,000+ internal security issues found and fixed via AI-driven vulnerability discovery** — the same capability driving remediation is compressing exploit timelines for everyone.

**Also tracked (carried forward):** **TYPO3 CVE-2026-125160** due **Dec 14**; **Acronis Backup CVE-2026-87887** due **Dec 17**; **WhatsApp CVE-2026-23871** and **F5 AI Guardrails/Red Team CVE-2026-144435** due **Dec 23**. **Veeam Service Provider Console** CVE-2026-58072/58073 (9.0/9.5) exploited per Canada's Cyber Centre — fix is 9.3.0.35057. **Rejetto HFS CVE-2026-61500** remains KEV-listed past its due date — upgrade or take it off the public internet. SAP's December Patch Day items (two CVSS 10.0s: Commerce Cloud yForms CVE-2026-120171, BTP Kyma API Gateway CVE-2026-120164) remain unremediated priority for SAP shops.

---

## Sources

- https://ecommercenews.asia/story/aws-launches-ergo-model-greenlight-for-ai-agents
- https://dailyai.report/archive/2026-12-10
- https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-11-2026/
- https://lgtm.news/daily/2026-12-11
- https://roundup.bles-software.com/journal/2026-12-11/
- https://aihot.news/daily/2026-12-10
- https://vcdx133.com/2026/12/10/ai-daily-dec-10-2026/
- https://thedefiant.io/frontier/ai/midjourney-v9-adds-live-image-previews-and-4k-upscaling
- https://bfl.ai/blog/flux-3-1-video
- https://atlasnote.ai/en/brief/2026-12-10-daily
- https://aibriefs.news/ai-news-today
- https://explainx.ai/catch-up-on-ai/2026-12-10
- https://join.dev/news/ai/2026-12-10/
- https://aiweekly.co/ai-news-today
- https://cyberinsider.com/proton-lumo-code-private-ai-coding-agent/
- https://blog.cloudflare.com/new-security-audit-skill/
- https://labs.beazley.security/advisories/BSL-A1263
- https://securityonline.info/cve-2026-105519-microsoft-iis-rce-exploited
- https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/
- https://windowsforum.com/news/windows-11-kb5143587-hotpatch-fixes-actively-exploited-iis-vulnerability-cve-2026-105519.456421/latest
- https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching
- https://security.utoronto.ca/advisories/critical-rce-in-microsoft-iis-and-asp-net-nemesiis
- https://carthageelectronics.com/december-10-2026-cve-threat-brief
- https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html
- https://securityaffairs.com/205197/hacking/fortinet-fixes-critical-fortimanager-flaw-exploited-in-the-wild.html
- https://fortiguard.fortinet.com/psirt/FG-IR-26-290
- https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog
- https://security.paloaltonetworks.com/CVE-2026-0342
- https://dailyciso.com/kev/2026-12
- https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day
- https://blog.ostorlab.co/shibboleth-sp-saml-auth-bypass-cve-2026-145755.html
- https://github.com/advisories/GHSA-W8PM-5F44-VC43
- https://blog.google/security/keeping-https-connections-safe-in-chrome
- https://api.github.com/repos/magnitudedev/magnitude
- https://api.github.com/repos/cloudflare/security-audit-skill
- https://api.github.com/repos/QwenLM/Qwen-SVG
- https://api.github.com/repos/apple-aiml-research/ml-simplefold

---

## Compilation Note

Compiled Friday, December 11, 2026 (09:11–10:00 PST, America/Los_Angeles) by the ai-research cron job. Research pass covered Dec 10–11, 2026 via live web search across Ecommerce News Asia, dailyai.report, The Neuron, lgtm.news, Bles Software Daily AI Roundup, AIBriefs, vcdx133, The Defiant, Black Forest Labs, explainx.ai, join.dev, AI Weekly, CyberInsider, Cloudflare's blog, BleepingComputer, Beazley Labs, SecurityOnline, CISA, SecurityAffairs, Fortinet PSIRT, Palo Alto PSIRT, Daily CISO, Truvo Cyber, Krebs on Security, The Hacker News, UofT Security, and Carthage Electronics CVE briefs, plus the live GitHub API. All five advancement stories are new relative to the December 9 edition (which led on the Gemini agent global rollout with "minis," the MiniMax harness-engineering report, Red Hat AI 3.6, Solar Mini 4.5, and Nano Banana 3's Search rollout); today's leads — Amazon Ergo GA + AWS Greenlight, Gemini Transcribe 1/Live 1 with the third-party coding-agent pilot, Midjourney V9, FLUX 3.1 Video, and the Muse Ember 1.1/MFlashKV/Clipstral efficiency cohort — were not covered yesterday. Security Watch adds new items (the out-of-band IIS zero-day CVE-2026-105519 with its Dec 13 KEV deadline; NemesIIS CVE-2026-142748 escalated to mass compromise with 2,261 Huntress-counted hosts, a CISA stand-alone alert, and tomorrow's Dec 12 KEV deadline; Fortinet CVE-2026-147577/CVE-2026-149137; the PAN-OS CVE-2026-0342 + TeamCity CVE-2026-136858 KEV batch; and the Linux kernel TCP/IP local-root pair CVE-2026-143204/CVE-2026-143466 with a public Ubuntu 26.04 exploit), while carrying forward the Exchange OWA zero-day (federal deadline passed Dec 10), Shibboleth CVE-2026-145755, the Chrome P-256 CA distrust deadline (renewal trap live Dec 15), WP Rocket CVE-2026-125812, and the remaining KEV calendar. GitHub star counts for magnitude, security-audit-skill, firecrawl, OpenCLI, Decepticon, minimax-code, Qwen-SVG, and ml-simplefold were re-verified against the live GitHub API on Dec 11. Figures and benchmark scores are as reported by the cited outlets and are not independently verified.