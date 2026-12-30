# Agent Guidelines for al-folio (v1.x)

`al-folio` is the **starter repo** for the pluginized v1 architecture.

## Read This First

- Start with `.github/copilot-instructions.md` for architecture, ownership boundaries, and CI expectations.
- Use `docs/BOUNDARIES.md` as the source of truth for starter-vs-plugin ownership.
- Use `.agents/skills/al-folio-bootstrap/SKILL.md` for new-site setup tasks.
- Use `.agents/skills/al-folio-v1-migration/SKILL.md` for customized fork migrations.
- `.codex/skills` and `.claude/skills` are symlinks to `.agents/skills` for agent-specific discovery.

## What This Repo Owns

- Starter wiring (`Gemfile`, `_config.yml`)
- Starter content and documentation
- Cross-plugin integration tests
- Visual regression tests

Runtime/component logic belongs in owning plugin repos (`al_folio_core`, `al_folio_distill`, `al_search`, `al_icons`, `al_cookie`, and other `al-*` gems).
Long-form documentation lives in `docs/`; keep this root file as the short discovery entry point for coding agents.

## Publication Updates

- Treat journal articles published online as Early View, online first, or advance access as published papers. Place them with the other published papers above working papers within their topic on both the website and CV, even before volume and issue assignment. Retain the publisher's current citation details and update them when the final issue appears.
- Keep publication inventories, topic assignments, and published-versus-working placement synchronized with `../Curriculum Vitae/Cameron_Ellis_CV.tex`. Use its compiled topic-organized PDF as `assets/pdf/cv.pdf`.
- Use the category names `Miscellaneous: Risk & Insurance` and `Miscellaneous: Not Risk & Insurance` on both the website and CV.

- Display the title, author list and order, and abstract from the latest authoritative manuscript. Use the version of record for published articles. The displayed metadata can differ from an earlier public posting.
- Link each publicly released work to a verified landing page such as the publisher, SSRN, a working-paper repository, or a coauthor page that describes the work. Keep raw PDF URLs, private manuscripts, data, and internal project URLs out of research entries. Show unreleased work by its author abstract.
- Keep research entries to metadata, publication or revision status, citations, and public version links. Omit presentation history and commentary about conferences, programs, previous versions, and alternate titles. Retain formal journal and proceedings citations.

### Website Research Exclusions

Keep these works and their alternate versions out of the website research listings during future updates and audits.

- Advantageous Selection by Cameron M. Ellis, Meghan I. Esson, and Eli Liebman (wip_advantageous_selection).
- Medical School Tuition and the Impact on Physician Specialization (wip_medical_school_tuition).
- Essays in Insurance Economics (dissertation_insurance_economics).
- The Creation of Asset Insulation: Private Equity and Life Insurance (wp_asset_insulation).
- Secondary Markets and the Option Value of Life Insurance (wp_secondary_markets).

## Validated Local Command Set

Run from repo root:

```bash
npm ci
npm run lint:prettier
npm run lint:style-contract
bundle exec jekyll build --baseurl /al-folio
bash test/integration_comments.sh
bash test/integration_plugin_toggles.sh
bash test/integration_distill.sh
bash test/integration_bootstrap_compat.sh
bash test/integration_upgrade_cli.sh
npx playwright install chromium webkit
npm run test:visual
bundle exec al-folio upgrade audit
bundle exec al-folio upgrade overrides audit
bundle exec al-folio upgrade report
docker compose up -d
curl -fsS http://127.0.0.1:8080/al-folio/ >/dev/null
docker compose logs --tail=80
docker compose down
```

Docker note: v1 uses `/srv/jekyll/bin/entry_point.sh` and serves from container-local `/tmp/_site` to avoid host bind-mount write deadlocks.

## Agent Routing Rules

- If change is starter wiring/docs/integration/visual testing: edit here.
- If change is runtime feature behavior: route to owning plugin repo.
- Do not add starter-local npm build scripts for theme/runtime assets.
- Keep docs aligned with pluginized v1 ownership.
- If you create or keep local overrides of plugin-owned files, run `bundle exec al-folio upgrade overrides audit` and commit `.al-folio-overrides.yml` after review.
