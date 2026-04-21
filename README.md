# Claude Code Skills Library

> 102 curated skills for Claude Code — developer workflow, marketing, code review, security, memory, and more.

Curated from the best open-source skill repos on GitHub and custom-built skills. Install any skill in seconds via [Perplexity Computer](https://www.perplexity.ai/computer/skills) or the agentskills CLI.

---

## Quick Install

**Perplexity Computer** — go to [perplexity.ai/computer/skills](https://www.perplexity.ai/computer/skills) and upload any `.md` or `.zip` file.

**agentskills CLI:**
```bash
# Install a single skill
agentskills install skills/developer-workflow/brainstorming.zip

# Install all skills in a category
for f in skills/developer-workflow/*.{md,zip}; do agentskills install "$f"; done

# Install everything
find skills/ -name "*.md" -o -name "*.zip" | xargs -I{} agentskills install {}
```

---

## Skills (102 total)

### 🛠 Developer Workflow (14)
*Source: [obra/superpowers](https://github.com/obra/superpowers)*

| Skill | Description |
|---|---|
| `brainstorming` | Explore intent and requirements before any implementation |
| `dispatching-parallel-agents` | Split 2+ independent tasks across parallel agents |
| `executing-plans` | Execute written implementation plans with checkpoints |
| `finishing-a-development-branch` | Guides merge/PR/cleanup when implementation is complete |
| `receiving-code-review` | Handle incoming review feedback with technical rigor |
| `requesting-code-review` | Pre-merge checklist before opening a PR |
| `subagent-driven-development` | Execute plans using subagents in the current session |
| `systematic-debugging` | Structured debugging before proposing fixes |
| `test-driven-development` | TDD workflow — tests before implementation |
| `using-git-worktrees` | Isolated git worktrees for feature work |
| `using-superpowers` | Establishes skill discovery at session start |
| `verification-before-completion` | Require evidence before claiming work is done |
| `writing-plans` | Create implementation specs before touching code |
| `writing-skills` | Create, edit, and verify skills before deployment |

---

### 📈 Marketing & Growth (36)
*Source: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)*

| Skill | Description |
|---|---|
| `ab-test-setup` | A/B test and experiment design |
| `ad-creative` | Generate and scale ad copy variations |
| `ai-seo` | Optimize content for AI search engines (ChatGPT, Perplexity, Gemini) |
| `analytics-tracking` | Set up GA4, GTM, and event tracking |
| `aso-audit` | App Store / Google Play listing optimization |
| `churn-prevention` | Reduce churn, cancellation flows, dunning |
| `cold-email` | B2B cold outreach and follow-up sequences |
| `community-marketing` | Build Discord/Slack communities for growth |
| `competitive-ads-extractor` | Extract competitor ads from Facebook/LinkedIn libraries |
| `competitor-alternatives` | Competitor comparison and alternative pages |
| `content-strategy` | Plan what content to create |
| `copy-editing` | Edit and improve existing marketing copy |
| `copywriting` | Homepage, landing page, and pricing page copy |
| `customer-research` | ICP research, review mining, interview analysis |
| `email-sequence` | Drip campaigns and lifecycle email flows |
| `form-cro` | Optimize lead capture and contact forms |
| `free-tool-strategy` | Plan free tools for lead gen and SEO |
| `launch-strategy` | Product launch and go-to-market planning |
| `lead-magnets` | Plan and create lead magnets |
| `lead-research-assistant` | Find high-quality leads for sales |
| `marketing-ideas` | Marketing ideas and strategies for SaaS |
| `marketing-psychology` | Apply behavioral science to marketing |
| `onboarding-cro` | Optimize post-signup activation |
| `page-cro` | Conversion rate optimization for any page |
| `paid-ads` | Google, Meta, LinkedIn ad campaigns |
| `paywall-upgrade-cro` | In-app upgrade screens and paywalls |
| `popup-cro` | Exit intent and email capture popups |
| `pricing-strategy` | Pricing decisions and packaging |
| `product-marketing-context` | Create and maintain product marketing context doc |
| `programmatic-seo` | SEO pages at scale using templates |
| `referral-program` | Referral and affiliate program strategy |
| `revops` | Revenue operations and lead lifecycle |
| `sales-enablement` | Sales decks, one-pagers, objection handling |
| `schema-markup` | JSON-LD structured data and rich snippets |
| `seo-audit` | Technical SEO audits and diagnosis |
| `signup-flow-cro` | Optimize signup and registration flows |
| `site-architecture` | Site structure, navigation, URL hierarchy |
| `social-content` | LinkedIn, Twitter, Instagram content |

---

### 🤖 Anthropic Official (17)
*Source: [anthropics/skills](https://github.com/anthropics/skills)*

| Skill | Description |
|---|---|
| `algorithmic-art` | Generative art with p5.js and seeded randomness |
| `brand-guidelines` | Apply Anthropic brand colors and typography |
| `canvas-design` | Create posters and visual art as PNG/PDF |
| `claude-api` | Build and debug Claude API / Anthropic SDK apps |
| `doc-coauthoring` | Structured workflow for co-authoring documentation |
| `docx` | Create, edit, and manipulate Word documents |
| `frontend-design` | Production-grade frontend UI components |
| `internal-comms` | Write internal comms in company formats |
| `mcp-builder` | Build MCP servers for external API integrations |
| `pdf` | All PDF operations — merge, split, OCR, fill forms |
| `pptx` | Create and edit PowerPoint presentations |
| `skill-creator` | Create and improve Agent Skills |
| `slack-gif-creator` | Create animated GIFs optimized for Slack |
| `theme-factory` | Apply themes to slides, docs, HTML artifacts |
| `web-artifacts-builder` | Multi-component React/Tailwind/shadcn artifacts |
| `webapp-testing` | Test local web apps with Playwright |
| `xlsx` | Create and edit Excel spreadsheets |

---

### ⚡ Productivity & Automation (17)
*Source: [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)*

| Skill | Description |
|---|---|
| `changelog-generator` | Auto-generate changelogs from git commits |
| `connect` | Connect Claude to Gmail, Slack, GitHub, 1000+ apps |
| `connect-apps` | Connect Claude to external apps |
| `content-research-writer` | Research-backed content writing with citations |
| `developer-growth-analysis` | Analyze Claude Code chat history for growth insights |
| `domain-name-brainstormer` | Generate domain names and check availability |
| `file-organizer` | Intelligently organize files and folders |
| `image-enhancer` | Enhance screenshot and image quality |
| `invoice-organizer` | Organize invoices for tax prep |
| `langsmith-fetch` | Debug LangChain/LangGraph agents via LangSmith |
| `meeting-insights-analyzer` | Analyze meeting transcripts for behavioral patterns |
| `notebooklm` | Full Google NotebookLM API access |
| `raffle-winner-picker` | Pick random winners from lists or spreadsheets |
| `skill-share` | Create and share skills via Slack |
| `tailored-resume-generator` | Generate tailored resumes from job descriptions |
| `twitter-algorithm-optimizer` | Optimize tweets for maximum reach |
| `youtube-downloader` | Download YouTube videos in various formats |

---

### 🔐 Code Review & Security (3)
*Sources: [anthroos/claude-code-review-skill](https://github.com/anthroos/claude-code-review-skill), [sanyuan0704/sanyuan-skills](https://github.com/sanyuan0704/sanyuan-skills), custom*

| Skill | Description |
|---|---|
| `code-review` | 280+ checks — security, architecture, performance. Posts GitHub PR comments |
| `code-review-expert` | Senior engineer lens: SOLID, security risks, P0–P3 severity |
| `github-security-review` | OWASP Top 10: secrets, injection, auth, dependencies, GitHub Actions |

---

### 🧠 Memory & Planning (7)
*Source: [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) (64K ⭐)*

| Skill | Description |
|---|---|
| `mem-search` | Search cross-session memory database* |
| `knowledge-agent` | Build AI knowledge bases from past observations* |
| `smart-explore` | AST-based codebase exploration via tree-sitter* |
| `timeline-report` | Generate narrative project history report* |
| `make-plan` | Create phased implementation plans with doc discovery |
| `do` | Execute make-plan output using subagents |
| `claude-code-plugin-release` | Semantic versioning and GitHub release workflow |

*\* Requires `npx claude-mem install` first*

---

## Notes

- Skills marked with `*` require `npx claude-mem install` for the memory daemon
- `code-review` and `github-security-review` use `gh` CLI for GitHub PR mode
- For Garry Tan's full gstack suite (23 slash commands — `/qa`, `/ship`, `/review`, etc.):
  ```bash
  git clone https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
  cd ~/.claude/skills/gstack && ./setup
  ```

---

## License

Individual skills retain their original licenses. See each skill's source repo for details.
Skills from this collection authored by [@chuonghngo](https://github.com/chuonghngo) are MIT licensed.
