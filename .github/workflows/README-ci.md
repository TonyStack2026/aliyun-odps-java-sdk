# What `pr.yml` gates, and how that scope was measured

`pr.yml` builds every module and runs the unit tests that pass **without a MaxCompute
project**, on JDK 8 and JDK 21. Keeping the gate credential-free is what lets a pull
request from a fork be checked at all.

All counts below were measured locally at commit `34e7054c` (0.62.1-public), Maven 3.8.7,
JDK 8.0.502 and JDK 21.0.12, with no service credentials in the environment.

| Step | JDK 8 | JDK 21 |
| --- | --- | --- |
| `clean install -DskipTests` (21 reactor modules) | pass, 101 s | pass, 65 s |
| Full suites of the credential-free modules | pass, 169 s — 101 classes, 561 tests, 0 failures, 0 errors, 9 skipped | pass, 152 s — 100 classes, 560 tests, 0 F, 0 E, 4 skipped |
| Curated `odps-sdk-core` list | pass, 63 s — 52 classes, 302 tests, 0 F, 0 E, 1 skipped | pass, 55 s — 52 classes, 302 tests, 0 F, 0 E, 0 skipped |
| Same curated list, rerun | pass, 51 s — identical class set | — |
| A deliberately failing assertion added to the curated list | **fails the step**, 4 s | — |

The one class reported on JDK 8 but not on JDK 21 is
`com.aliyun.odps.examples.graph.ClassLoaderTest`: it is `@Ignore`d at class level, and
surefire only writes a report for it under JDK 8. Not a gap in the gate.

## Coverage

`src/test/java` holds 345 `.java` files, 242 of which follow the surefire naming
convention (`*Test` / `*Tests` / `*IT`) and declare 1,320 `@Test` methods. This gate runs
153 of those 242 classes (63%), covering 858 of the 1,320 declarations (65%). The other 89
classes fall into three groups.

1. **62 `odps-sdk-core` classes need a live project.** With no credentials they stop at
   `IllegalArgumentException: AccessId should not be empty.` — 43 stop only there, 17 also
   hit a second error while tearing down, and `com.aliyun.odps.utils.CSVRecordParserTest`
   fails in a static initializer (`CSVRecordParserTest.java:44`) that builds a client. One
   more, `com.aliyun.odps.tunnel.impl.UpsertStreamImplReproTest`, fails an assertion
   (`write attempts: 1`) that is unrelated to credentials and is worth a look on its own.
2. **5 `odps-sdk-core` classes plus 4 others execute nothing offline.** `ProxyEgressE2ETest`
   is opt-in behind `-Dodps.e2e=true`; `MaxQATest`, `MergeTaskTest`, `TenantTest`,
   `AklessAccountTest` skip every method without a project; and `TenantSecurityManagerTest`
   (the one under `com.aliyun.odps`, not `com.aliyun.odps.security`),
   `com.aliyun.odps.udf.local.sandbox.JniTest` and
   `com.aliyun.odps.table.read.split.BucketSplitOrderTest` declare no `@Test` at all.
3. **The two local-mode impl modules stay out.** `odps-sdk-impl/odps-common-local` and
   `odps-sdk-impl/odps-mapred-local` run 41 tests offline and 5 of them error, because they
   expect a prepared local warehouse directory on disk. A follow-up can add them back once
   that fixture is created inside the job.

Separately: 103 of the 345 files under `src/test/java` do not match the surefire naming
convention, so no `mvn test` — here or in CI — ever runs them. Most look like helpers
(`MRUnitTest` subclasses, example mappers and reducers), but if any of them was meant to be
a test, its file name needs to change.

## Adding a class to the curated core list

A class belongs there only if it passes with no credentials configured:

```bash
mvn -B -ntp -pl odps-sdk/odps-sdk-core -Dsurefire.failIfNoSpecifiedTests=false \
    -Dtest=YourTest test
```

If it passes, add it to `CORE_TESTS` below; if it needs a project, leave it out and record
it here. Please do not pair a new class with `continue-on-error`, `-DskipTests`, or
`|| true` — a step that cannot fail is not a gate.

## Gaps this change does not close

- `main.yml`, the tag-triggered release build, passes `-DskipTests`, so artifacts reach
  Maven Central without any test having run in that job. Changing that is a release
  decision, and a PR-time workflow cannot settle it.
- `codeql.yml` here is widened to the active release lines. That alone will not turn its
  scheduled runs green: the recent ones fail at "Perform CodeQL Analysis" with
  *"CodeQL analyses from advanced configurations cannot be processed when the default setup
  is enabled"*. Someone with admin rights needs to pick one of the two CodeQL setups.
- The 62 credential-dependent `odps-sdk-core` classes still have no automated runner in this
  repository. They need a live project, so a scheduled job with credentials is the natural
  home for them; that is outside this change.
