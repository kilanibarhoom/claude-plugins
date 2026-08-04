# Contributing

## Adding a skill

1. Fork this repo
2. Create a branch: `git checkout -b skill/my-skill-name`
3. Add your skill at `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`
4. Validate locally: `claude plugin validate .`
5. Test it: `/plugin marketplace add ./` then `/plugin install <plugin>@kilani-tools`
6. Open a PR against `main`

## Skill requirements

- `SKILL.md` must start with YAML frontmatter containing a `description`
- The description should say *when* to use the skill, not just what it does
- Names in kebab-case only
- No files referenced outside the plugin's own directory
