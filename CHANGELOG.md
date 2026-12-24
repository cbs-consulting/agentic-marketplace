# Changelog

What changed in each release of the catalog, newest first. Add your change under "Unreleased" in
the same pull request. To release, raise the version and rename "Unreleased" to that version and
the date.

## Unreleased

- New typed-cql plugin. Its skill sets up `@cbs-consulting/typed-cql` in a TypeScript CAP project
  and writes the agent's CAP queries with it, so the TypeScript compiler checks them.
- New eslint-plugin-cds plugin. Its skill sets up `@cbs-consulting/eslint-plugin-cds` in a CAP
  project and lints the `.cds` files the agent changes.
- The catalog's check only accepts repositories of cbs-consulting on GitHub, so every plugin comes
  from cbs.
- Pull requests no longer wait for a macOS machine. CI tests macOS after the merge, on main, and a
  release needs that macOS pass.
- The stack-sentinel plugin installs the skill of its latest release (v0.6.0) instead of the
  tool's main branch, so the skill names only settings the version on npm has.
- The listed plugins are checked every week, not only when the catalog changes, so a broken
  plugin in a tool's repository shows up within a week.
- First version of the catalog. Its plugins install in Codex, GitHub
  Copilot CLI and Claude Code, and their skills install in other agents with `npx skills add`.
- New cds-guard plugin. Its skill sets up `@cbs-consulting/cds-guard` and keeps the agent from
  changing protected CDS entities, annotations, code blocks and files by accident.
- New container-features plugin. Its skill sets up the cbs Dev Container Features in a
  project: it picks the Features the project needs, writes `devcontainer.json` and connects
  private npm feeds without committing tokens.
- New container-templates plugin. Its skill starts a new SAP BTP project from the cbs Dev
  Container Templates and helps when the container or the project generator does not start.
- New virtual-key-mapper plugin. Its skill `vkm-setup` sets up `vkm` for the user: the gateway
  profile, the sign-in, the connected tools and a repository's labels.
- New generator-btp plugin. Its skill sets up SAP CAP projects with
  `@cbs-consulting/generator-btp`: it asks what the project needs, runs the generator and goes
  through the next steps.
- New stack-sentinel plugin. Its skill sets up `@cbs-consulting/stack-sentinel`: a first scan,
  the weekly pipeline for GitHub Actions or Azure DevOps, and the settings the user makes.
