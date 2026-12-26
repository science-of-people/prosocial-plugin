# ProSocial plugin: technical details

The plugin adds one skill, `personalize-with-prosocial`, and connects the authenticated ProSocial MCP server at `https://app.tryprosocial.com/mcp` (server version `1.2.0`).

## Tools

### People Skills Index (MCP App)
- `open_people_skills_index` — opens or resumes the member's free five-part PSI in the ProSocial MCP App panel (`ui://prosocial/people-skills-index-v3.html`).
- `continue_people_skills_index` — advances the open PSI and returns ProSocial's coaching for the host model to narrate.
- `people_skills_index_panel` — app-only (`visibility: ["app"]`) panel state & completion bridge.

### Personal Profile, Voice & Focus
- `get_my_people_skills_profile` — read-only; returns calibrated PSI scores, strengths, growth edges, self-perception, awareness gaps, trajectory, and optional Warm/Direct delivery preference.
- `get_my_writing_fingerprint` — read-only; returns the member's approved `AI-WRITING-FINGERPRINT.md` (`text/markdown`) when its separate sharing switch is enabled.
- `get_my_active_focus` — read-only; returns active People Skills goals, current Skill Pack progress (titles and step counts only, no private transcripts), and 14-day aggregate Chrome extension drafting patterns (zero draft text). Honors **Share with AI apps**.
- `save_people_skills_goal` — creates, refines, achieves, or shelves one of the member's own People Skills goals (max 5 active, no due dates or commitment tracking). Honors **Share with AI apps**.

### Active Social Intelligence (monthly free allowance; no monthly cap with full ProSocial membership)
- `lookup_people_skills_tactic` — searches Science of People's proprietary research corpus (`SOP_CORPUS`) and returns up to 6 bounded passages. Read-only and stateless.
- `check_message_warmth_competence` — evaluates a draft on Warmth & Competence, flags allowlisted behavioral signals, adds optional PSI growth-edge hints, and renders the interactive 2×2 matrix MCP App card (`ui://prosocial/warmth-competence-card-v1.html`). Ephemeral in memory; never stored or logged. Rate-limited to 15/min.
- `rewrite_message_in_my_voice` — rewrites a draft for Warmth & Competence (`channel`, `relationshipRole`, `goal`, `toneShift`) applying the member's shared Writing Fingerprint and optional PSI hints, and renders the Warmth & Competence MCP App card. Ephemeral; never stored or logged. Rate-limited to 15/min.
- `audit_first_impression` — runs a 7-second First-Impression Twin audit on pasted public copy or a public HTTPS URL (bio, website, pitch opener, dating profile, speaker bio) and renders the Warmth & Competence MCP App card. Login-walled sites (such as LinkedIn/X) return `paste_required` cleanly with zero scraping. Ephemeral; never stored or logged.
- `brief_public_counterpart` — builds an ethical Pre-Meeting Counterpart Brief from publicly pasted text or a public HTTPS URL: observable communication cues, recommended Warmth & Competence approach, 3 conversation hooks, and pitfalls to avoid. Never infers personality diagnoses or protected traits. Ephemeral; never stored or logged.

### Starters, Behavioral Lab & Practice Discovery
- `get_conversation_starters` — returns up to 20 ranked starters from ProSocial's curated 3,765-starter library across 19 situations (supports `excludeIds`). Read-only and stateless.
- `get_behavioral_lab_experiments` — lists Living Behavioral Lab micro-experiments (prioritized by PSI growth edges when profile sharing is on) with optional k-anonymous (`N >= 25`) community findings and research baselines.
- `log_behavioral_lab_observation` — records a closed categorical outcome key for a Behavioral Lab experiment and returns updated `N >= 25` community findings plus research baseline.
- `recommend_practice_exercise` — recommends up to 3 ProSocial voice roleplays, drills, skill packs, or self-audit tools (First-Impression Twin, Vibe Check, Peer Mirror) with direct ProSocial links.
- `find_people_coach` — searches ProSocial's public directory of Certified People Coaches by specialty or keyword.

## Native MCP Resources & Prompts

- **Resources:**
  - `prosocial://people-skills-profile/current`
  - `prosocial://ai-writing-fingerprint/current`
  - `prosocial://active-focus/current`
  - `prosocial://behavioral-lab/experiments`
- **Prompts:**
  - `prep_difficult_conversation`
  - `polish_message_in_my_voice`
  - `audit_my_first_impression`
  - `prep_to_meet_someone`
  - `networking_wingman`
  - `run_behavioral_experiment`

## MCP App Hosts

Both MCP App panels (`people-skills-index-v3.html` and `warmth-competence-card-v1.html`) render in hosts that support MCP Apps (SEP-1865), such as Claude on web/desktop and ChatGPT. The PSI voice section needs microphone access, which Claude's phone apps do not give MCP Apps, so take that section on web or desktop. Hosts without MCP App rendering (Claude Code, Codex, Copilot Studio) receive the full structured text and JSON outputs cleanly.

All tools act strictly for the connected member. No tool can select another user or edit PSI scores.

## Install

- **Claude, Claude Desktop, and Claude phone apps:** add ProSocial from **Customize > Plugins**, then connect it on the plugin's **Connectors** tab.
- **Claude Code:** synced from Claude, or install from `/plugin directory`, or test locally with `claude --plugin-dir .`, then connect from `/mcp`.
- **ChatGPT and Codex:** install ProSocial from OpenAI's plugin directory.
- **Microsoft Copilot Studio:** add `https://app.tryprosocial.com/mcp` as an MCP tool with OAuth 2.0 Dynamic discovery.

## Requirements and OAuth

- Claude Code 2.1.239 or later is required for the packaged OAuth settings.
- Local Claude Code uses `http://localhost:52991/callback` (port 52991 must be free during sign-in).
- Claude web/desktop use Anthropic's cloud OAuth callback; Claude Code cloud sessions require adding ProSocial as a Claude connector first.
- Public OAuth 2.1 authorization code + PKCE (no client secret), requesting `openid` and `people_skills:read` for baseline access. Browser cookies, ProSocial API keys, user IDs, and profile IDs are never accepted.

### Practice enrollment

`enroll_in_skill_pack` adds the chosen course to the connected member’s Library. It requires the additional OAuth scope `practice:enroll`. The result links to the course or, when payment is required, the offer page. The member starts practice or completes checkout in ProSocial.

Configure `practice:enroll` as an advertised Clerk custom scope and allow the intended clients to request it. Keep the existing default scopes for dynamic clients. A client that already holds a baseline token gets a 403 scope challenge when it first requests enrollment.

## Security and Data Controls

- **People Skills profile sharing (`Share with AI apps` in Settings):** turning it off immediately blocks PSI reads, PSI sessions, active focus/goal sync, and PSI personalization overlays.
- **AI Writing Fingerprint:** keeps its own default-off external sharing switch controlled with Dale.
- **Hard privacy wall:** private Dale chats, notes about people in your life, connected Gmail/Outlook mail, calendars, and Apple Messages never leave ProSocial through `/mcp`.
- **Ephemeral analysis:** drafts, bios, and public URLs passed to analysis/rewrite/brief tools are processed strictly in memory and never stored or logged.
- Disconnecting ProSocial in the AI host stops new tokens. Neither control removes details already placed into an existing conversation or host memory.
- PSI measures trainable people skills—never personality, mental health, protected traits, intelligence, morality, employability, or compatibility.

## Validate

From the plugin root:

```bash
claude plugin validate . --strict
```
