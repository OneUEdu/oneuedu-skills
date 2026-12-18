# One U Education Skills

Agent skills for people using the [One U Education](https://www.oneuedu.com/) website: Australian study and migration help built on public course, school, occupation and visa data, personal migration planning and feedback, all through the official MCP server. Staff-facing skills are maintained separately in `OneUEdu/oneulink-skills`.

**Not professional advice.** Answers and planning results from these skills are general information based on public data. They are not professional immigration advice and do not decide your own visa eligibility or outcome. Check your own case with a registered migration agent before you act on it.

| Skill | What it does |
| --- | --- |
| [website-feedback](skills/website-feedback/SKILL.md) | Submit feedback, check the progress of your own reports and continue the public discussion |
| [australian-course-application](skills/australian-course-application/SKILL.md) | Check entry routes, intakes and costs where course planning is available. Separately, save an application intent and pass it to a One U Education application specialist through a secure form and confirmation widget |
| [australian-immigration-planning](skills/australian-immigration-planning/SKILL.md) | Personal planning profile, calculations and explanation of the results |

## One-line install

The repository root contains a plugin manifest for each client, so you can install straight from GitHub. The plugin installs the skills together with the official MCP connection `https://mcp.oneuedu.com/mcp`. Public lookups need no sign-in; when you create a planning profile or view your own feedback, your client asks you to sign in to One U Education.

| Client | Install command | What you get |
| --- | --- | --- |
| Claude Code | `claude plugin install one-u-education --marketplace OneUEdu/oneuedu-skills` | Application, planning and feedback skills + MCP |
| Codex | `codex plugin marketplace add OneUEdu/oneuedu-skills`, then `codex plugin add one-u-education@oneuedu` | Planning and feedback skills + MCP |
| GitHub Copilot CLI | `copilot plugin marketplace add OneUEdu/oneuedu-skills`, then `copilot plugin install one-u-education@oneuedu` | Planning and feedback skills + MCP |
| Grok Build | `grok plugin install OneUEdu/oneuedu-skills --trust` | Planning and feedback skills + MCP |
| Other clients that support Agent Skills (Cursor, Gemini CLI, OpenCode and others) | `npx skills add OneUEdu/oneuedu-skills -s australian-immigration-planning website-feedback` | Skills only; add the MCP server by following your client's instructions |

Inside a Claude Code session you can also type `/plugin install one-u-education --marketplace OneUEdu/oneuedu-skills`.

- The application skill `australian-course-application` opens Forms and hands an application to a specialist through a secure card. The service only sends that card to clients it has enrolled for secure UI, which today means the ChatGPT plugin packaged in oneuedu-plugin and reviewed by OpenAI. Claude Code also installs the application skill so signed-in users can save and review an application in chat; opening Forms and the handoff return `secure_ui_unavailable` there until a Claude client is enrolled, and the skill reports that limitation instead of working around it. Codex, Copilot CLI and Grok Build leave the application skill out.
- The manifests have no version number; clients update by Git commit. Once new commits are pushed, users get them with `claude plugin update one-u-education@oneuedu`, `codex plugin marketplace upgrade`, `copilot plugin update one-u-education@oneuedu` or `grok plugin update one-u-education`.
- `.grok-plugin/` follows the format of the xAI plugin marketplace (xai-org/plugin-marketplace). Grok Build reads `.grok-plugin/plugin.json` first, then `.claude-plugin/`, and `marketplace.json` lets the repository be installed directly with `grok plugin install OneUEdu/oneuedu-skills`. `--trust` skips the trust prompt during install, and the plugin is added to `[plugins].enabled` straight away, so there is no need to run `grok plugin enable`. Tested on 12 Nov 2026 with Grok 1.0.77 in an isolated HOME: `grok inspect` shows only the planning and feedback skills plus the MCP server `one-u-education` (http, `https://mcp.oneuedu.com/mcp`). Without `.grok-plugin/`, Grok falls back to `.claude-plugin/` and installs the application skill as well.
- Copilot CLI reads `.github/plugin/` before `.claude-plugin/`. It loads the skills listed in `.github/plugin/plugin.json`, and `.github/plugin/marketplace.json` stops it from reading the Claude entry, which lists the application skill. Copilot copies the whole repository, so the application skill's folder sits unused in its plugin cache; `copilot skill list` shows what actually loads. For a marketplace added from GitHub, the "Installed 2 skills" message after `copilot plugin install` comes from the marketplace entry. A marketplace added from a local path counts every folder in `skills/` and reports "Installed 3 skills", but still loads only the two.
- `.cursor-plugin/` is written to Cursor's documentation, but Cursor only installs from its own marketplace, so the plugin has to be submitted at cursor.com/marketplace/publish first. It has not been tested. VS Code's "Chat: Install Plugin From Source" uses the Copilot format and has not been tested either.
- Tested on 20 Nov 2026 in isolated config directories with a local checkout: Claude Code 2.1.316 (`claude plugin details`) has the application, planning and feedback skills plus the MCP server; Codex CLI 0.166.0 (`codex debug prompt-input`), Copilot CLI 1.0.105 (`copilot skill list`) and Grok 1.0.77 (`grok inspect`) have only the planning and feedback skills plus the MCP server; skills CLI 1.7.6 installs only those two skills when given `-s`. Installed from GitHub, Copilot CLI 1.0.105 reported "Installed 2 skills" and loaded the same two.

All manifests are generated in one place by `scripts/platforms.py`; don't edit them by hand. To change the name, description, skill list or MCP URL, edit that script and run `python3 scripts/platforms.py`. `scripts/check.py` checks that the manifests are up to date. Whether a new skill is included in the direct-install plugins is decided in the script's `SKILLS` list; `CLAUDE_SKILLS` adds the application skill for Claude Code only.

### Claude plugin directory

The Claude plugin directory reads the `claude-directory` branch, not `main`. From an organisation it has not verified, the directory accepts only Markdown, text, JSON, YAML and PNG, JPEG, GIF, WebP or ICO files, while `main` also holds the Python generator and checks in `scripts/`. `scripts/directory.py` copies what Claude Code loads (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json`, the skills in `CLAUDE_SKILLS` and the plugin icon, which `scripts/platforms.py` keeps identical to the logo) plus this README, `LICENSE` and `.gitignore` from a `main` commit into a new commit on `claude-directory`. It stops instead if a copied file has any other type, is executable or a symlink, starts with `#!`, or is text that isn't UTF-8 or holds a NUL byte. It also stops if a copied text file other than `plugin.json` names an image file: the directory reads that as a command or script that could run the image and refuses the version.

The `Checks` workflow in `.github/workflows/checks.yml` runs the local checks below on every pull request and push, and after each push to `main` it rebuilds and pushes `claude-directory`; a commit that changes none of the copied files leaves the branch as it is. The directory picks up the new commit on its next scheduled check. Don't commit to `claude-directory` by hand. To rebuild it yourself, run `python3 scripts/directory.py --push` on an up-to-date `main`.

Tested on 20 Nov 2026: the branch built from `main` holds 18 files, `claude plugin validate --profile directory` reports nothing on it beyond the missing version, and Claude Code 2.1.316 installs the application, planning and feedback skills plus the connected MCP server from it in an isolated config directory.

## Data and privacy

The plugin adds no local code. The skills are instructions, and every lookup or action goes to One U Education's MCP server at `https://mcp.oneuedu.com/mcp`.

- Public lookups send only the query the assistant builds, such as course, occupation or visa search terms and codes. No sign-in is needed. When available, course planning can also use the exam results, dates and non-identifying fee or coverage details you provide for that check.
- When you sign in to One U Education (OAuth on www.oneuedu.com, requested only when a tool needs it), the server also receives what you ask it to save or read: facts for your migration-planning dossier, your own course application draft, and feedback or school/visa news you submit, including any files you choose to attach.
- Feedback sent without signing in goes to One U Education staff for review with the details you provide; an email address is sent only if you give one.
- The plugin takes no payments and never edits official records. Returned information is general, does not establish personal eligibility and is not professional immigration advice.

Privacy policy: https://mcp.oneuedu.com/privacy · Terms: https://www.oneuedu.com/en-US/data-terms · Documentation and support: https://mcp.oneuedu.com/docs

## Maintenance and distribution

This repository is the single source of truth for the skill instructions. The plugin packaging lives in [oneuedu-plugin](https://github.com/OneUEdu/oneuedu-plugin), whose `plugins/one-u-education/skills` points to an exact commit of this whole repository as a Git submodule, so there is no second copy of the skill text to sync or maintain. In this repository each skill's entry point is still `skills/<name>/`; the build places them into the existing package layout.

After making a change, run the local checks below, then commit and push to this repository. Next, in the plugin repository, check out that pushed submodule commit, run `git add plugins/one-u-education/skills`, verify the build and commit the updated pointer in the parent repository. Committing a new skill here does not update the plugin automatically. To get the plugin source, clone it recursively or run `git submodule update --init --recursive`. The full commands are in the plugin repository's maintenance guide.

If you don't use the commands above, you can copy a complete `skills/<name>/` folder into your client's skills directory, or build standalone skill packages from the plugin repository. Keep `references/` and `agents/` with it; don't copy SKILL.md on its own. Installing the skills alone does not connect the MCP server, sign you in or give you access to the tools.

All skills connect to `https://mcp.oneuedu.com/mcp`. Viewing your own feedback requires a valid account connection; anonymous feedback stays one-way. The feedback discussion feature needs the matching backend (v2), CRM, website and MCP changes deployed first, so having the skill source here does not mean every tool is live in production.

The application flow depends on a secure form and confirmation widget, so an installable SKILL.md does not mean every client can complete it. Test any new client properly before adding it. The manifest and packaging for the ChatGPT review package are maintained in the plugin repository.

## Local checks

Python 3.12 with the standard library only, and Git:

```sh
python3 scripts/check.py
python3 -m unittest discover -s scripts -p 'test_*.py' -v
python3 scripts/directory.py
```

These check skill entry points, MCP dependencies, referenced files and distribution boundaries, and build the `claude-directory` commit from `HEAD` without pushing it. They make no remote requests, install no skills and send no email. Changes to skill content still need real-world acceptance testing.

## Migration

The initial 11 files were copied unchanged from the candidate package committed in the CRM; the commits and hashes are recorded in [migration-source.json](docs/migration-source.json). No existing business rules were rewritten. The original application skill came from a snapshot generated by the website. From this migration onwards, **the plugin-side instructions are maintained here**: any output from the old generator must be compared and reviewed by hand and must never overwrite this repository. The WhatsApp runtime and the server-side rules still belong to their original projects.

### Planning skill 1.9.2 catch-up sync (3 Nov 2026)

Brought in the pre-migration planning text and service reference updates from CRM commit `b07802e4`. Responses now centre on the user's current decision and next steps; comparing occupations, saving a goal and running a calculation are kept distinct; and clarifying high-impact facts and explaining future costs are now covered. The other skills and references are unchanged, and future planning changes are made only in this repository. The plugin syncs from an exact commit of this repository; passing the source checks here does not mean the service has been deployed or that acceptance testing with real models is complete.

## License

[MIT](LICENSE)
