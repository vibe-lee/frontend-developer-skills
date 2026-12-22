# frontend-developer-skills

7 skills for frontend engineering, accessibility, technical SEO, and web metadata. Each folder has a self-contained `SKILL.md`, README, examples, and license. The instructions use the open [Agent Skills format](https://agentskills.io/specification); discovery and tool access depend on the app running the model.

## Repository family

| Repository | Focus | Skills |
|---|---|---:|
| [software-developer-skills](https://github.com/vibe-lee/software-developer-skills) | General engineering, security, AI | 15 |
| [frontend-developer-skills](https://github.com/vibe-lee/frontend-developer-skills) | UI, accessibility, SEO | 7 |
| [backend-developer-skills](https://github.com/vibe-lee/backend-developer-skills) | Services, APIs, data | 10 |
| [devops-skills](https://github.com/vibe-lee/devops-skills) | CI, delivery, and cloud infrastructure | 18 |

## Skills

| Skill | What it does |
|---|---|
| [frontend-component-design](frontend-component-design/README.md) | Design reusable UI components. |
| [frontend-accessibility](frontend-accessibility/README.md) | Review and improve accessible UI behavior. |
| [technical-seo-audit](technical-seo-audit/README.md) | Audit crawl, indexability, and canonical signals. |
| [structured-data-implementation](structured-data-implementation/README.md) | Add structured data that matches visible content. |
| [web-performance-seo](web-performance-seo/README.md) | Diagnose performance on important web pages. |
| [seo-release-check](seo-release-check/README.md) | Catch search-facing regressions around releases. |
| [web-metadata-management](web-metadata-management/README.md) | Keep page search and social metadata accurate. |

## Prompt and safety examples

Every skill has an `examples.md` with requests that should and should not activate it. Skills involving live systems, sensitive data, external writes, or irreversible changes also include a concrete safety example and a matching rule in `SKILL.md`. These examples describe expected behavior; live client activation and output quality require separate testing.

## Naming convention

Skill folders use lowercase words separated by hyphens, and the `name` in `SKILL.md` matches the folder. Use `domain-job` when a platform or domain changes how the job is done, such as `terraform-plan-review`; use a short job name when the context is already clear, such as `code-review`. Treat published names as stable installation paths.

## Optional connections

Browser and performance tools can verify rendered pages. Search Console and analytics access are optional for live search evidence. Without them, use repository files, page responses, traces, and supplied reports.

Each skill README lists its inputs and fallback without a live connection. Use each project's own linters, test runners, and service clients when applicable.

## Install a skill

### GitHub CLI

With [GitHub CLI 2.90.0 or later](https://cli.github.com/manual/gh_skill_install), install a specific skill by its path. For example:

```bash
gh skill install vibe-lee/frontend-developer-skills frontend-component-design/SKILL.md --agent codex --scope user
```

Replace `frontend-component-design` with another folder name from the table. Change `codex` to another [supported agent](https://cli.github.com/manual/gh_skill_install) and use `--scope project` to install only in the current project. This installs from GitHub without a marketplace listing. `gh skill` is in preview, so the manual instructions below remain available.

### Manual installation

1. Download or clone this repository.
2. Choose a skill from the table above. Keep its complete folder together, including `SKILL.md` and any supporting files it contains.
3. Copy that folder into a skills directory for your platform. For example, a Codex project install of `frontend-component-design` ends at `.agents/skills/frontend-component-design/SKILL.md`.
4. Read the skill's README for its own prerequisites and example requests. Never put API keys inside a skill folder.

| Platform | One project | All local projects | Platform guidance |
|---|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | [Claude Code](https://code.claude.com/docs/en/skills) |
| Codex app and CLI | `.agents/skills/` | `~/.agents/skills/` | [OpenAI](https://developers.openai.com/api/reference/cli) |
| Cursor | `.cursor/skills/` or `.agents/skills/` | `~/.cursor/skills/` or `~/.agents/skills/` | [Cursor](https://forum.cursor.com/t/cursor-agent-skills-in-agents-skills/161142) |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` | `~/.gemini/skills/` or `~/.agents/skills/` | [Gemini CLI](https://geminicli.com/docs/cli/skills/) |
| GitHub Copilot | `.github/skills/`, `.claude/skills/`, or `.agents/skills/` | `~/.copilot/skills/` or `~/.agents/skills/` | [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) |
| OpenCode | `.opencode/skills/` or `.agents/skills/` | `~/.config/opencode/skills/` or `~/.agents/skills/` | [OpenCode](https://opencode.ai/docs/skills/) |

The `.agents/skills/` project directory is shared by Codex, Cursor, Gemini CLI, GitHub Copilot, and OpenCode in the cited guidance. Claude Code documents `.claude/skills/`; use a copy or supported link there if you also use it. Install the **skill folder** under the directory shown above, not just its files.

Start a new session after installation and ask for a task matching the skill's description. Gemini CLI can list skills with `/skills list` and refresh with `/skills reload`; Copilot CLI also has `/skills reload`. Claude Code can invoke a skill with `/<skill-name>`. Other clients may use a picker or automatic matching.

## Chat apps

- **ChatGPT:** Where Skills is available, use **Plugins > Skills > Add > Upload from your computer** and select the skill package. Plan and workspace settings can affect availability. See [OpenAI's Skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).
- **Claude chat:** ZIP the skill folder with `SKILL.md` inside it, then use Claude's current Skills or Plugins upload flow. See [Claude's upload guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [packaging guide](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).
- **Other LLM chats:** Use the app's Agent Skills import flow if available. Otherwise paste `SKILL.md` and any referenced material needed for the task into the conversation. That provides instructions for the current chat without persistent skill discovery. Scripts and connections require the app to provide the relevant tools and access.

## Check an installation or update

Ask one request that should activate the skill and one nearby request that should not. If routing is wrong, improve the `description` in its `SKILL.md`. To update, replace the installed skill folder and refresh or restart the client; re-upload in chat apps when required.

These paths were checked on 2026-12-21. Platform behavior may change; follow the linked vendor guidance if discovery or upload differs.
