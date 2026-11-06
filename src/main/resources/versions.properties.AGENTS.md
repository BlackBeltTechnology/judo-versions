# `versions.properties`

Template for the published flat version manifest of the judo-ng estate.

**Shape.** 90 lines, each `<artifact>-version=${<artifact>-version}` — key and
placeholder name identical. Covers the whole estate: metamodels
(`judo-meta-asm`…`judo-meta-ui`, plus `judo-meta-expression-{asm,esm,psm}`),
tatami pipeline (`judo-tatami-*`, `judo-tatami-pipeline`, `judo-tatami-jsl`),
runtime (`judo-runtime-core`, `judo-runtime-core-jsl`,
`judo-runtime-core-esm-itest`), OSGi services (`osgi-i18n`, `osgi-liquibase`,
`osgi-filestore`, `osgi-encryption`, `osgi-validator`, …), Eclipse/p2 bundles
(`judo-epp-*`, `judo-misc-p2`, `judo-tatami-p2`, `swagger-p2`), Maven plugins
(`judo-maven-plugin`, `epsilon-maven-plugin`, `flutter-maven-plugin`,
`judo-spring-maven-plugin`, `judo-version-updater-maven-plugin`), project
templates and archetypes, generators (`judo-generator-commons`,
`judo-psm-generator-*`), CLI (`judo-cli-api`, `judo-model-cli`) and
`judo-zeta-version`.

**Build contract.** `pom.xml` declares `src/main/resources` with
`<filtering>true</filtering>`, so `process-resources` substitutes each `${...}`
from the POM `<properties>` block into `target/classes/versions.properties`.
The `generate-checksum` profile's `build-helper-maven-plugin` then attaches that
filtered file as `classifier=versions`, `type=properties`, and the
`release-versions` profile uploads `target/` to
`dav:https://nexus.judo.technology/repository/judo-versions/${project.version}`.

**Invariant a caller can violate.** Adding a key here without adding the
matching property to `pom.xml` does not fail the build — the literal `${...}`
text is copied through and ships in the published manifest, silently breaking
every consumer that resolves that key.

**Known defect in the tracked file.** The line

```
<udo-cli-api-version=${judo-cli-api-version}
```

carries a mangled key name (leading `j` replaced by `<`). The value side still
resolves, so the published manifest exposes `judo-cli-api-version` under the
wrong key. Left as-is here: this record is documentation-only and must not
change build behaviour.
