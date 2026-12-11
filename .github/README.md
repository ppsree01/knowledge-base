# GitHub Copilot customization

VS Code discovers repository-level Copilot customizations in `.github/`. These are optional; add only the files this repository needs.

- `copilot-instructions.md` — instructions that apply to Copilot across the repository.
- `instructions/<topic>.instructions.md` — instructions scoped to files or tasks; use `applyTo` frontmatter to select files.
- `agents/<name>.agent.md` — custom agents; define a `name` and `description` in YAML frontmatter.
- `prompts/<name>.prompt.md` — reusable prompt files; use `mode` and `description` frontmatter as appropriate.
- `skills/<name>/SKILL.md` — agent skills; include the skill `name` and `description` in YAML frontmatter. Supporting files can live beside `SKILL.md`.
- `hooks/<name>.json` — optional agent lifecycle hooks, when the project needs them.

Keep instructions and examples specific to the repository. Avoid adding empty agent, prompt, instruction, or skill definitions: create them when there is real content to provide.
