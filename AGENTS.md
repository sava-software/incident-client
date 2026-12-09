# AGENTS.md

Guidance for AI coding agents (and humans) working in this repository.

Machine-specific information (local clone paths of reference repositories) lives in
`AGENTS.local.md`, which is git-ignored. Check it first; if it is missing, create it from
the template at the bottom of this file.

## What this repository is

Java clients for service-incident / alerting APIs, with no dependencies beyond the JDK,
[json-iterator](https://github.com/sava-software/json-iterator), and sava-rpc's
`JsonHttpClient` base. Modules are JPMS modules built with the shared
[sava-build](https://github.com/sava-software/sava-build) convention plugins.

### Module layout

- `incident-core/` — shared scaffolding: `HttpApiClient` builder base, JSON/Properties
  config parsing (`HttpApiClientConfig`), `JsonUtil` (JSON string escaping), `Rfc3339`
  (timestamp formatting), and the provider-neutral `api` package (below).
- `incident-io/` — [incident.io](https://incident.io) API client: create-incident request
  serialization, response parsing, typed error-envelope exceptions; and, in
  `software.sava.incident.io.alert`, an HTTP alert-source client (`AlertEvent` firing and
  resolved events keyed by `deduplication_key`, provider id `incident.io-alerts`).
- `incident-pagerduty/` — PagerDuty **Events API v2** client (`/v2/enqueue`,
  `/v2/change/enqueue`): trigger/acknowledge/resolve alert events and change events.
- `incident-webhook/` — generic webhook POSTer: one shared transport/config/exception
  stack; per-product variance is isolated in `WebhookFormat` (built-ins:
  `GENERIC_JSON` under provider id `webhook`, `SLACK_TEXT` under `slack`, and the
  stateful `TelegramTextFormat` under `telegram` — chat id, optional forum topic
  (`messageThreadId`) and optional severities sent silently (`silentSeverities`, sent as
  `disable_notification`) from config, Bot API `sendMessage` endpoint). A format may also
  read the wait from a failed response's body (`WebhookFormat.retryAfter(String)`);
  `TelegramTextFormat` reads the Bot API's `parameters.retry_after`. A format may also name,
  from a refusal that cannot be retried, the format to send with instead
  (`WebhookFormat.movedTo(String)`, null by default): the incident adapter
  (`WebhookIncidentClient`) then re-renders the alert, logs a WARNING and sends it once more,
  remembering nothing; `TelegramTextFormat` follows a basic group's upgrade to a supergroup
  (`parameters.migrate_to_chat_id`), only from a basic-group `chatId`, dropping the topic.
  Notification only — no incident lifecycle,
  `supportsResolve()` is false.
- `incident-examples/` — runnable usage examples; not published.

### Provider-neutral API (`software.sava.incident.core.api`)

Service-level code should depend on this package, not on a provider client, so the
provider can be swapped via configuration:

- `IncidentClient` — `reportIncident(IncidentAlert)` / `resolveIncident(key)`;
  `supportsResolve()` gates providers without a programmatic resolve.
- `IncidentAlert` — key (dedup/idempotency), summary, details, `IncidentSeverity`,
  source, timestamp, custom details. Provider-specific features (PagerDuty links/images,
  incident.io custom fields/roles) stay on the provider clients.
- `IncidentClientException` — implemented by every provider exception; carries
  `canBeRetried()` so retry logic is provider-agnostic, and `retryAfter()`, the wait the
  provider asked for (by default the `Retry-After` header, in either RFC 9110 form:
  delay-seconds, or an HTTP-date measured from the response's own `Date` header, never the
  local clock; incident.io's request exception falls back to its body's
  `rate_limit.retry_after`, and the webhook request exception to the wait its
  `WebhookFormat` read from the body, which for `TelegramTextFormat` is the Bot API's
  `parameters.retry_after`).
- `IncidentService` — retrying wrapper over any `IncidentClient` (retry-delay function,
  max-retries / give-up-after variants). It waits out a provider's `retryAfter()` before
  the next attempt up to the service's limit (`DEFAULT_MAX_RETRY_AFTER`, one minute, or
  `createService(client, maxRetryAfter)`); a longer wait is not served, and the call fails
  with the provider's exception once the failed attempt's own delay has passed. When the
  retry-delay function gives up, the call fails the same way,
  with the last attempt's failure.

Adapters: `PagerDutyIncidentClient` (dedup-key based, `details` carried in
`custom_details`), `IncidentIoIncidentClient` (workspace-specific severity/type/status
ids are supplied at build time; resolve unsupported), `IncidentIoAlertIncidentClient`
(alert-source events keyed by `deduplication_key`, severity/source/timestamp and custom
details carried in `metadata`; resolve supported, for the alert's lifecycle), and
`WebhookIncidentClient` (renders the alert with a `WebhookFormat`; resolve unsupported).
When extending the common model, update every adapter (and the webhook formats) and their
mapping tests.

## Canonical API references

The JSON shapes in this repo are hand-written; the upstream API schemas are the ground
truth. Verify against them, not against this repo's existing output:

- **PagerDuty** — `https://github.com/PagerDuty/api-schema`;
  `reference/events-v2/openapiv3.json` is the contract for `incident-pagerduty`
  (payload fields, severity enum, required fields, response shapes).
- **incident.io** — the Go SDK (`https://github.com/incident-io/sdk-go`)
  bundles the full current contract as `openapi3.json`; `IncidentsCreatePayloadV2` /
  `IncidentV2` are the schemas for `incident-io` request/response fields, and
  `AlertEventsCreateHTTPPayloadV2` / `AlertEventsCreateHTTPResultV2` (operation
  `Alert Events V2#CreateHTTP`, `POST /v2/alert_events/http/{alert_source_config_id}`)
  for the alert-source client.
  `https://docs.incident.io/api-reference` (Create Incident V2) is the prose companion.
- **Telegram** — the Bot API page `https://core.telegram.org/bots/api` (`sendMessage`,
  `ResponseParameters`, "Making requests") is the contract for the `telegram` provider; the
  server source `https://github.com/tdlib/telegram-bot-api` (`telegram-bot-api/Query.cpp`,
  `HttpConnection.cpp`, `Client.cpp`) shows what the page leaves out: an error's HTTP status
  is its `error_code`, a 429 carries a `Retry-After` header beside `parameters.retry_after`,
  and a basic group that was upgraded answers 400 with `parameters.migrate_to_chat_id`
  before anything is sent (`check_chat_access`).

Clone reference repos outside this repository (or in a git-ignored location), record the
paths in `AGENTS.local.md`, and `git pull` an existing clone before comparing.

## JSON serialization conventions

Serialization is hand-rolled (no reflection, no databind). The rules that keep it correct:

- **Every caller-supplied string must be escaped** on its way into a JSON document —
  values, and map keys too. Use `JsonUtil.escapeJson` (full RFC 8259) in `incident-io`.
  In `incident-pagerduty` two rules apply. The payload's own string fields (`summary`,
  `source` and the optional ones) and its links and images use
  `JsonUtil.escapeJsonRemoveNewLines`: they are single-line fields, so LF/CR are removed
  rather than escaped. `custom_details` keys and values and the envelope (`routing_key`,
  `dedup_key`, `client`, `client_url`) use `escapeJson` and are sent as given: details may
  run over several lines, and a key must be the same string on trigger, acknowledge and
  resolve.
- **Timestamps** serialize through `OffsetDateTime` (RFC 3339). Never format a
  `ZonedDateTime` directly — region zones render an invalid `[Area/City]` suffix.
- PagerDuty field limits enforced client-side: `summary` truncates at 1024 chars;
  `dedup_key` over 255 chars is refused by the trigger payload builder (the native
  `PagerDutyEventClient`'s and `PagerDutyService`'s acknowledge and resolve send the key as
  given); through `IncidentClient` it never reaches the builder:
  the client and `IncidentService` both shorten a key to the client's declared `maxKeyLength`
  (255 for PagerDuty, none for incident.io and the webhook formats) through
  `IncidentClient.boundKey`, the same way on every report and resolve: the key's first
  characters, a colon and the SHA-256 of the whole key, within the limit in characters as
  Java counts them (never fewer than the Unicode characters PagerDuty's 255 counts); a
  request body over 512 KiB (524,288 UTF-8 bytes) is refused before sending.
- Optional fields are omitted when null/blank — never serialized as `"null"` or `""`.
- Response parsing contract: unknown fields are skipped; malformed input fails with a
  `RuntimeException`, never anything else (the response parsers' fuzz targets enforce
  this). The two Bot API error body readers are the exception: they never throw, and read
  leniently, so any body gives `TelegramTextFormat.botApiRetryAfter` null or a positive
  wait, and `TelegramTextFormat.botApiMigrateToChatId` 0 or a supergroup's chat id.

## Build, test, and hardening

```
./gradlew check                                  # build + unit tests (all modules)
./gradlew :<module>:pitest<Suite>                # PIT mutation testing:
                                                 #   :incident-core:pitestJson|pitestConfig|pitestApi|pitestClient
                                                 #   :incident-io:pitestRequest|pitestResponse|pitestConfig|pitestAdapter
                                                 #   :incident-pagerduty:pitestPayload|pitestResponse|pitestConfig|pitestAdapter
                                                 #   :incident-webhook:pitestFormat|pitestConfig|pitestAdapter
./gradlew :<module>:fuzz<Target>                 # Jazzer fuzzing:
                                                 #   :incident-io:fuzzRequest|fuzzResponse|fuzzAlertEvent|fuzzAlertEventResponse
                                                 #   :incident-pagerduty:fuzzPayload
                                                 #   :incident-webhook:fuzzFormat|fuzzRetryAfter|fuzzMigrateToChatId
./gradlew :<module>:hardeningHelp                # installed-version authority; run it
```

Those fifteen suites and eight fuzz targets are this repo's inventory, declared in each
module's `build.gradle.kts` under the `hardening` extension (from sava-build's
`software.sava.build.feature.hardening` plugin). Everything else about the tooling — what
each writer task does, which properties exist, which have been refused — comes from
`:<module>:hardeningHelp` and `:<module>:hardeningAgentTemplate`, the installed-version
authorities; the
process doctrine behind them lives in sava-build's `HARDENING.md` (local clone path in
`AGENTS.local.md`).

Local hardening records, per module under `config/pitest/`: accepted baselines
`<suite>-accepted.csv`, their acceptance arguments in `README.md`, and their bound
toolchain provenance `<suite>-pitest-version` plus `<suite>-pitest-toolchain.tsv`. Ten
accepted files are tracked here: `incident-core` api; `incident-io` adapter, config and
request; `incident-pagerduty` adapter, config and payload; `incident-webhook` adapter,
config and format. No timeout records are tracked in this repository today.

`:<module>:hardeningCertify` plus an explicit local
`:<module>:fuzzAll -PmaxFuzzTime=<seconds> -PmaxParallelFuzzTargets=<count>` campaign are
release-checklist items, run locally with both budgets recorded; `verificationKeyStatus`
from the root is another release-checklist item (Build notes, below), and so is
`./gradlew -PdependencyAudit checkModuleDirectivesScope`, run before a release pull request
is merged, since no CI job passes the property (Build notes, below). Only its owner consumes
this repository's releases, so a release does not wait for `hardeningCertify`: release, then
certify, and a failure it finds gets a patch release (Jim, 2026-12-09).

Conventions to preserve:

- Every mutation suite here that targets a package glob sets
  `excludedClasses = listOf("*Test*")`; keep that exclusion when adding one.
- Fuzz targets live in test sources, are deliberately free of Jazzer imports (a public
  static `fuzzerTestOneInput(byte[])`), and are **round-trip oracles**: build with
  arbitrary strings, serialize, assert no raw control characters survive, re-parse with
  `JsonIterator`, and compare against the documented transform. When you add or change a
  serialized field, extend the fuzz oracle *and* add an exact-string unit test — the
  mutation suites only measure what the unit tests pin down.
- The response parsers' fuzz targets follow the "garbage in → RuntimeException out"
  contract; `retryAfter` and `migrateToChatId` are the exceptions, their readers never
  throw: `TelegramTextFormat.botApiRetryAfter` gives null or a positive wait, and
  `TelegramTextFormat.botApiMigrateToChatId` 0 or a supergroup's chat id. Parser seed corpora live under
  `src/test/resources/fuzz/<target>/`.
- Every fuzz target here declares a `seedCorpus`. A corpus does two independent jobs:
  *bootstrap* (coverage a mutator would take too long to reach — the `response` corpus)
  and *regression* (a committed landing place for findings — the `request`, `alertEvent`,
  `alertEventResponse`, `payload`, `format`, `retryAfter` and `migrateToChatId` corpora; the `request` and
  `payload` corpora and the `format` corpus's `full-fields.bin` were measured to change no
  mutation score, and `format`'s `topic.bin` and `silent.bin` and the `alertEvent`, `alertEventResponse` and
  `retryAfter` and `migrateToChatId` corpora have not been measured). "The
  mutator reaches this format from scratch" answers only the bootstrap question. All eight
  targets here declare one; if a future target genuinely does neither job, take the decline
  property from `:<module>:hardeningHelp`, and record the measurement that justified it the way an
  acceptance is argued. Seed provenance goes in a README next to — never inside — the
  corpus dir.
- Wire tests bind their `jdk.httpserver` to the loopback address
  (`InetAddress.getLoopbackAddress()`, port 0), never the wildcard address, and take the
  client's endpoint from the server's bound address. macOS can give a wildcard bind of
  port 0 a port that another process's loopback listener already holds, and a connection
  to `127.0.0.1` then reaches that listener: the test fails at once, or waits out the
  client's request timeout, which PIT reports as `TIMED_OUT`. A loopback bind cannot be
  captured that way. Every wire test builds its endpoint with its module's test helper
  `TestEndpoint.http`, which writes the bound address as a literal and brackets an IPv6
  one; a concatenation of `getHostString()` is right for the default IPv4 loopback and
  fails, loudly, when the JVM is told to prefer IPv6. The helper's name carries `Test` so
  that a suite's `*Test*` exclusion keeps PIT off it.
- Our copy-on-write builder acceptances (`# copy-on-write` / `# defensive-copy` in
  `api-accepted.csv` and `payload-accepted.csv`) argue only the content-equal sibling of
  each `size() > 1 ? copy : as-is` ternary; the mutable-escape direction is killed by the
  record-collection immutability tests (`assertThrows(UnsupportedOperationException, ...)`)
  — keep those assertions when touching the builders.

### Hardening rules (synced from sava-build's HARDENING.md)

The block below is the one `:incident-core:hardeningAgentTemplate` prints for the sava-build
version pinned in `settings.gradle.kts`. After a sava-build upgrade, re-take it whole from that
task, between and including its two boundary comments, **act on** each changed bullet, and land
it with the pin, never ahead of it. Nothing checks the copy: a stale block costs a wrong
instruction, not a red build.

<!-- hardening-template block:start -->
- Work with the module's `test` task; a push needs `check`. Unless it bumps sava-build
  (next bullet) it owes no `pitest<Suite>`, no `qualityGate` and no record upkeep, and an
  already-red suite does not hold it. No suite is owed per commit, amend or review round.
- No CI workflow runs a mutation suite, even to report. The suites are a gate twice, both
  local. At a release: `hardeningCertify` (or `:hardeningCertifyAll`), which must pass
  first unless this repo's notes say only its owner consumes its releases; the owner may
  then release first, and a failure gets a patch release. And every `pitest<Suite>` once
  with `-PnoMutationHistory` before the push of a sava-build bump, unless the reachability
  rule in sava-build's HARDENING.md (Lifecycle) says the bump owes none; a suite that run
  finds red is fixed before the push, whichever change left it red. A change a gate forced
  goes back through review as a delta and owes the gate again for the suites it can reach.
- `pitest<Suite>Verify` answers one way: it keeps its report while only recompiled Java
  sources changed and every recompiled class is byte-identical, which proves that suite is
  owed nothing; a refusal names its cause and proves nothing by itself.
- A scoped mutation run, `pitest<Suite> -PmutateOnly=<class-globs> -PnoMutationHistory`
  over the classes being worked on, is a tool for writing tests: read it for what that
  suite's tests miss in the code just written or fixed. It is expected after writing or
  rewriting logic whose wrong answer is silent, and after a bug fix to see what they miss
  in the fix; elsewhere it is optional. It never holds a push. Before any record decision,
  re-run unscoped with `-PnoMutationHistory`: scoped and `[history]` reports support none.
- An unkilled mutant has three outcomes: kill it with a test that asserts the
  property it breaks, refactor it out of existence, or accept it with a written
  reason in `config/pitest/README.md` and a family label on the row. Refreshes seed
  rows `# untriaged`; triage replaces that label. Never accept a `NO_COVERAGE`
  mutant as equivalent; it is an untested line. A scoped run lists accepted mutants too.
- A mutant is a question, not a specification. State the intended property and an
  oracle independent of the implementation before writing the killing test. If they
  contradict current behaviour, prove the bug with a failing regression test first,
  then fix production; never lock a bug in with a passing assertion.
- Write records only through the installed writer tasks: `BaselineUnion` adds reviewed
  rows, `BaselineRetag` refreshes `# line` metadata, `BaselinePrune` deletes only after
  two matching fresh history-free previews, `BaselineUpdate` is for a first seed or a
  reviewed complete rewrite, and `pitest<Suite>BaselineRebase` follows a PIT,
  PIT-plugin/tool-artifact, ArcMutate-base, or certificate change. Never hand-edit
  baseline rows or provenance stamps.
- Baseline keys are line-less (`class,method,mutator,STATUS`); `# line` tags are review
  metadata that belong to their row: a hand edit is a hand-edited row. Identical rows are
  sibling mutants and the comparison is a multiset: never hand-dedupe.
- `config/pitest/README.md` holds the arguments in force, each updated in place and
  never appended to as a pass report: a family's members, reason, oracle and the
  condition that invalidates it; an audited timeout's cause. The totals the build prints
  are not restated there; the measurements it cannot reconstruct are kept.
- A new `TIMED_OUT` mutant is a reviewer stop, never detection. Record it in
  `config/pitest/<suite>-timeouts.csv` with a cause and argue it in the README; only
  `cause:liveness` certifies. A member whose coordinate has left the population is
  removed by hand after one fresh history-free run with valid committed provenance
  omits it; while provenance is invalid, repair or rebase it first.
- Tests are deterministic: fixed seeds, no sleeps, a clock with a non-zero origin,
  stubs that return distinguishable non-default values, and the subject built inside
  the test body. Exclusions must cover the test source set, not a naming convention.
- Git-ignored scratch sources (`Integ.java` drivers) never sit in a hardened project's
  `main` or `test` source set; keep them in a git-ignored `scratch` source set instead.
- Verify by the absence of failures: trust the exit code and the `.running` sentinel,
  not a summary. `MINION_DIED` and `RUN_ERROR` are not results: re-run once, unless the
  plugin says it did. A suite that got faster without getting narrower is a bug report.
- Fuzz findings become a committed seed input and a named regression test. Run
  `fuzzAll` locally with an explicit `-PmaxFuzzTime` and `-PmaxParallelFuzzTargets`
  before a release. Where one thing has two representations, fuzz the differential.
- `./gradlew :module:hardeningHelp` lists the installed tasks and options and locates
  sava-build's HARDENING.md, which argues every rule above and lists what a release owes.
<!-- hardening-template block:end -->

### Build notes

- Gradle resolves the sava-build plugins from GitHub Packages only, which needs the
  `savaGithubPackagesUsername` / `savaGithubPackagesPassword` Gradle properties.
- sava-build does not apply the dependency-analysis plugin (since 21.8.8), so `check` has
  no module-directive scope check: nothing says that a `requires` should be
  `requires transitive`, or that a module requires what it never uses. `settings.gradle.kts`
  puts the plugin on the settings classpath only under `-PdependencyAudit` (any value turns
  it on, `=false` included). That brings `checkModuleDirectivesScope` back in every module,
  makes `check` depend on it, and adds `buildHealth`. Never set the property in
  `gradle.properties` or in a workflow that publishes: it would load the plugin's whole
  chain into every build, release builds included. The verification policy keeps that
  chain's rules and checksum entries for the audit run, so a from-scratch write of the
  policy runs with the property set. `incident-examples` configures the plugin's extension through
  `pluginManager.withPlugin`, since a typed `dependencyAnalysis { }` block does not compile
  without the plugin. sava-build's README, "Dependency analysis", is the reference.
- This repo pins its toolchain with `javaVersion` in `gradle/sava.properties`, and
  `settings.gradle.kts` applies sava-build's `software.sava.build.feature.jdk-provisioning`
  settings plugin; how that plugin resolves or provisions a JDK is the plugin's to
  document.
- Every dependency is verified against `gradle/verification-metadata.xml`, the signatures
  and checksums policy sava-build's `verificationPolicy` task guards as part of `check`
  (its keyring is `gradle/verification-keyring.keys`, its version-scoped key list
  `gradle/verification/version-scoped-keys.txt`, and `gradle.properties` carries the
  declaration `org.gradle.dependency.verification=strict`); the rules and the update
  procedure are sava-build's README, "Verifying sava artifacts". Check a dependency or
  policy change with
  `./gradlew --no-daemon --no-configuration-cache check resolveVerificationTools` (a reused
  configuration-cache entry resolves nothing and so verifies nothing), and once more with
  `-PdependencyAudit checkModuleDirectivesScope`, since only that run puts the
  dependency-analysis chain on the settings classpath and so meets the rules and checksum
  entries the policy keeps for it; validate a new BOM
  or parent POM once more from an empty `GRADLE_USER_HOME` that holds only the
  `org.gradle.java.*` lines of `~/.gradle/gradle.properties`, with the GitHub Packages
  credentials passed as `ORG_GRADLE_PROJECT_savaGithubPackages*` environment variables,
  since a warm cache hides metadata a cold one fetches. No IDE sync is owed after a policy
  change, and a session does not ask for one. Only an IntelliJ sync exercises the
  `gradle:gradle` rule, for the Gradle sources zip that any sync asks for, so a trim keeps
  it, and keeps the `org.jetbrains.kotlin` rule group-wide: on the command line only the
  audit run (`-PdependencyAudit`) meets it, a plain build no longer does, and a sync also
  reads it for the sources of the Kotlin libraries Gradle embeds. The
  `org.apache.groovy` rule names `groovy-bom` alone, which the command line meets, since no
  build here compiles against the Gradle API; a change that adds such a build widens the
  rule back to the group, since a sync then asks for Groovy's sources and module. A session
  that edits one of those three rules, adds a build that compiles against the Gradle API,
  adds or moves an unsigned module's pins without its sources jar's, edits the sources-jar
  entry of a module whose key must not vouch, or bumps the wrapper says so in its report,
  and a report of any other change says nothing about the IDE; a refusal shows in the next
  sync's output (sava-build's README, "Adopting and updating", its closing paragraph). On
  the command line a refusal names the artifact; the README's step 2 and, for a listed
  key, its section's heading in the list file say what to do, and the files are only ever
  edited in their own shape. A key is listed exactly when its rule carries a version, so
  those two edits go together.
  `verificationKeyStatus` runs outside `check`, after a policy edit and on the release
  checklist (README, "Key status"). A `-PsavaBuildLocalRepo` build needs
  `--dependency-verification lenient` (below).

#### Building against an unpublished sava-build change

To drive a sava-build feature or bug fix from this repo, publish sava-build to its local
test repo and point this build at it with `savaBuildLocalRepo` (the clone path belongs in
`AGENTS.local.md` or `~/.gradle/gradle.properties`, never in `settings.gradle.kts`; a
blank `-PsavaBuildLocalRepo=` clears an override inherited from there). The test repo's
artifacts are unsigned, so every such run passes `--dependency-verification lenient`:
read each lenient run's "Dependency verification failed" report and settle anything
refused other than `0.0.0-test` before pushing, and never relax the mode in
`~/.gradle/gradle.properties`, where no guard sees it; the flag's scope and that flow are
sava-build's README, "Unpublished sava-build" and "Developing sava-build":

```
(cd <sava-build> && ./gradlew publishSavaBuildTestPublicationToSavaTestRepoRepository) \
  && ./gradlew check -PsavaBuildLocalRepo=<sava-build>/build/sava-test-repo \
       --dependency-verification lenient
```

Run `:<module>:hardeningHelp` for the installed-version account of the
`savaBuildLocalRepo` property. The repository-specific rule is only
where the value lives: `AGENTS.local.md` or `~/.gradle/gradle.properties` to keep it on
across invocations, never `settings.gradle.kts`.

**Re-publish before every run.** This repo's policy is to chain the publish task and the
build after each sava-build edit, as the snippet above does. Consult
`:<module>:hardeningHelp` rather than a copy kept here. When done, drop the property and the flag, and
bump the versions in `settings.gradle.kts` to the released sava-build.

## AGENTS.local.md template

```markdown
# AGENTS.local.md

Machine-specific paths referenced by `AGENTS.md`. This file is git-ignored — keep local
paths here, never in `AGENTS.md`.

## Reference clones

- PagerDuty api-schema: /path/to/api-schema
- incident.io docs/schema: /path/to/incident-io-docs

## Related sava projects

- sava-build: /path/to/sava-build
- json-iterator: /path/to/json-iterator
```
