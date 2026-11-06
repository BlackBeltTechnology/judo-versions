# `src/main/resources` — per-file record

Filtered resource root (`<filtering>true</filtering>` in `pom.xml`). Every
`${...}` token below is substituted from the POM `<properties>` block during
`process-resources`; outputs land in `target/classes` and are what the
`release-versions` / `release-rulesets` profiles upload.

| File | Purpose |
|---|---|
| `version-ruleset-any.xml` | versions-maven-plugin rule document (`comparisonMethod="maven"`, rule-2.0.0 namespace). One `<rule groupId="hu.blackbelt">` with a negative-lookahead `<ignoreVersion type="regex">` `^(?!([0-9]+.[0-9]+.[0-9]+(.*)?$)).*$` — discards candidates not starting with three numeric segments, so release AND qualifier versions both pass. Scoped to `hu.blackbelt`; other groupIds stay unfiltered. |
| `version-ruleset-develop.xml` | Same ruleset shape as `version-ruleset-any.xml` but the regex tail is `(.(.*_develop))?$`, so a qualifier is accepted only when it ends in `_develop`. Selects the develop-line snapshots (e.g. `1.0.0.20260311_102700_de7f8e2a_develop`) and rejects release or other-branch qualifiers. Pair with `-Dmaven.version.rules` when updating a project onto the develop train. |
| `versions.properties` | Template for the published flat version manifest; 90 `key=${key}` lines filtered into the deployed `versions` artifact. → see `versions.properties.AGENTS.md` |
