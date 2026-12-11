---
name: review
description: Review a failed Sonatype Lifecycle (Nexus IQ) scan on a GitHub PR. Takes a PR number or PR URL, lists every flagged package with the best version to bump to, its criticality, and a recommended action (bump, request a waiver, or do nothing), then offers to create a branch with the selected upgrades. Use when the user asks to review, triage or fix Sonatype / Nexus IQ / Lifecycle scan results, or invokes /sonatype:review.
argument-hint: <PR number or PR URL>
---

# Sonatype scan review

Input: a PR number (`1224`, `#1224`) or PR URL (`https://github.com/<org>/<repo>/pull/1224`). If none was given, ask for one.

## Platform

This skill runs on macOS, Linux and Windows. Check the environment's platform and shell before running anything, and write commands in that shell's syntax (bash/zsh, or PowerShell/Git Bash on Windows). Keep shell commands to `gh`, `git`, the package-manager CLIs and `curl` (on Windows, use `curl.exe` from PowerShell). Read and search files with your own file tools (Read, Grep, Glob), not `cat`/`grep`/`jq`/`Select-String`, so you aren't relying on a particular shell or OS. Put downloads in your scratchpad or temp directory, never in the repo. Platform differences to watch for:

- Gradle wrapper: `./gradlew` on macOS/Linux, `gradlew.bat` (or `.\gradlew`) on Windows. Maven wrapper: `./mvnw` / `mvnw.cmd`.
- In PowerShell, wrap arguments that contain `=`, `@` or `,` in quotes (for example `"-Dincludes=g:a"`, `"lodash@4.17.21"`).
- If `gh` isn't installed or authenticated (`gh auth status`), stop and tell the user to install it or run `gh auth login`.

## Step 1: Fetch the findings

If the input is a URL, take `<org>/<repo>` from it and pass `--repo <org>/<repo>` to every `gh` command. Otherwise use the current repo.

1. `gh pr view <n> --json headRefName,headRefOid,baseRefName,url`
2. `gh run list --workflow sonatype-lifecycle-scan.yaml --branch <headRefName> --json databaseId,headSha,status,conclusion,createdAt --limit 20`. Pick the newest run whose `headSha` equals `headRefOid`. If there isn't one, or it's still in progress, say so and stop.
3. `gh run view <runId> --json jobs`. The scan jobs are named `sonatype-lifecycle-scan / scan (<target>, <app id>, <manager>, <path>)`, and GitHub often cuts the name off with `...`. Take `<target>` and `<manager>` (`pnpm`, `npm`, `yarn`, `nuget`, `maven`, `gradle`, ...) from the name. If the path was cut off, find the project folder named after `<target>` yourself.
4. For each scan job, save its log to a file with `gh run view <runId> --job <jobId> --log` and search it with Grep:
   - `Policy Action: (\w+)`: `Failure` or `Warning`.
   - `exitCode=\d+ category=(\S+) message="..."`: why the job exited.
   - `reports policy failing due to` followed on the next line by `Policy(<name>)`: the target's **failing policies**. `reports policy warning due to` marks warnings only.
   - `Number of open policy violations: ...`: IQ's counts.
5. `gh run download <runId> -D <scratch dir>` downloads one `scan-<target>-<timestamp>.sarif` per target. Read each one. Under `runs[0]`:
   - `results[]`: one per violation. `ruleId` is `<Policy>/<package>/<hash>`. `locations[0].logicalLocations[0].fullyQualifiedName` is `<package>:<version>`; split on the **last** `:`, because Java coordinates are `group:artifact:version`. `physicalLocation.artifactLocation.uri` is the manifest.
   - `tool.driver.rules[]`: find the matching `id`. In `help.markdown`, every `Found security vulnerability <id> ... (severity = <cvss>)` line is a vulnerability. The text under `### Vulnerability Description` is the description, and the `vulnerabilities/<id>` link is the IQ Server details page.
   - If a SARIF file is too large to read whole, Grep it for `fullyQualifiedName`, `"ruleId"` and `Found security vulnerability`.

A violation is **failing** when its policy (`Security-Critical`, `Security-High`, ...) is one of its target's failing policies from the log. Everything else is a warning.

Combine the violations into one entry per package, version and target. That entry's criticality is its highest security policy, and the CVSS shown is the highest across all its vulnerabilities. Use Sonatype's ratings, which can differ from NVD's. Entries with only non-security policies (`Architecture-Quality`, `Component-End of Life`, ...) that aren't failing go into a one-line count at the end of the report, not the table.

**Scan errors are separate from policy failures.** If a scan job failed but its exit category isn't `POLICY_VIOLATION` (for example `REACHABILITY_ERROR` or `SCAN_ERROR`), the job failed because of the scan tooling, not because of a package. List those targets above the table with their exit message. Recommend re-running the job, and if it keeps failing, raising it with whoever owns the shared Sonatype workflow. Don't count it against any package.

**Container image findings.** Sonatype can also report vulnerabilities in the Docker image the app runs in: the base image's OS packages (`openssl`, `libc6`, `zlib`, `glibc`, `busybox`, ...) or runtimes installed in the image. Treat a finding as a container finding if any of these hold: the scan target or `<manager>` names a container or image (`docker`, `container`, `image`, ...); the manifest `uri` is a `Dockerfile`, an image layer, or an OS package database (`var/lib/dpkg/status`, `lib/apk/db/installed`, `var/lib/rpm`); or the package is an OS package rather than one from the project's package manager (purl types `pkg:deb`, `pkg:apk`, `pkg:rpm`, or a name that isn't in any project manifest or lockfile). Container findings always count as **runtime**, because the image is what gets deployed. Find the `Dockerfile` that builds the image (search for `Dockerfile*` in and above the target folder) and note the `FROM` base image and tag.

**NuGet findings are binary-level.** They show the DLL and assembly version (for example `ICSharpCode.SharpZipLib.dll@1.3.2.10`), not the NuGet package id and version. To map them, find the package that ships that DLL with `dotnet list <csproj> package --include-transitive` or `obj/project.assets.json`, and use the package's version. For example, `ICSharpCode.SharpZipLib.dll` comes from the `SharpZipLib` package. A package that reaches a test project only through a `ProjectReference` to the app project counts as runtime; fix it where it's referenced.

## Ecosystem reference

The `<manager>` from the scan job name (and the files in the target folder) tells you which row applies. For a JavaScript target, check the lockfile to choose the tool: `pnpm-lock.yaml` → pnpm, `yarn.lock` → Yarn (Berry if `.yarnrc.yml` exists, otherwise Classic v1), `package-lock.json` → npm. A Java target is Maven if it has `pom.xml`, Gradle if it has `build.gradle(.kts)`. Prefer the Gradle and Maven wrappers when they exist (see Platform). Java findings use `group:artifact` coordinates, and the GitHub advisory ecosystem is `maven` for both Maven and Gradle.

| | Direct? | Why is it here (transitive) | Dev/test only when | Available versions | Upgrade a direct dependency | Pin a transitive dependency |
|---|---|---|---|---|---|---|
| **pnpm** | `package.json` | `pnpm why <pkg>` | `devDependencies`, or reached only through them | `npm view <pkg> versions --json` | `pnpm add [-D] <pkg>@<v> --ignore-scripts` | `pnpm.overrides` in `package.json`, then `pnpm install --ignore-scripts` |
| **npm** | `package.json` | `npm ls <pkg>` | as above | as above | `npm install [-D] <pkg>@<v> --ignore-scripts` | `overrides` in `package.json`, then `npm install --ignore-scripts` |
| **Yarn** | `package.json` | `yarn why <pkg>` | as above | as above | `yarn add [-D] <pkg>@<v>` (Classic: add `--ignore-scripts`; Berry: set `YARN_ENABLE_SCRIPTS=0`) | `resolutions` in `package.json`, then `yarn install` |
| **NuGet** | `PackageReference` in `.csproj` (or `Directory.Packages.props` with central package management) | `dotnet nuget why <csproj> <pkg>` | test project (`*.Tests*`, `*.IntegrationTests*`, `*.Test`) or tooling (coverlet, test SDKs) | `curl -s https://api.nuget.org/v3-flatcontainer/<lowercase-id>/index.json` | `dotnet add <csproj> package <id> --version <v>`, or edit `Directory.Packages.props` | direct `PackageReference` pin (or central `PackageVersion` + `CentralPackageTransitivePinningEnabled`) |
| **Maven** | `<dependency>` in `pom.xml` (version may be a `<properties>` value or come from a parent/BOM) | `mvn dependency:tree "-Dincludes=<group>:<artifact>"` | `<scope>test</scope>` or `provided`, or a build plugin dependency | `curl -s https://repo1.maven.org/maven2/<group with / for .>/<artifact>/maven-metadata.xml` | edit the version, or the property it uses | a `<dependencyManagement>` entry, or bump the BOM/parent that manages it |
| **Gradle** | `dependencies {}` in `build.gradle(.kts)`, or `gradle/libs.versions.toml` | `<gradle wrapper> dependencyInsight --dependency <artifact> --configuration runtimeClasspath` | only in `test*`/`compileOnly`/`annotationProcessor` configurations, or a buildscript/plugin | as Maven | edit the version in the build file or version catalog | a `constraints {}` block (or a version catalog entry used by it), or bump the platform/BOM |

Always ignore prereleases (`-alpha`, `-beta`, `-rc`, `-M1`, `-SNAPSHOT`, `-preview`).

### Transitive dependencies

| | Parent's declared range for the package | Refresh the lockfile within existing ranges | Check the result |
|---|---|---|---|
| **pnpm** | `npm view <parent>@<version> dependencies` | `pnpm update <pkg>` (add `-r` in a workspace) | `pnpm why <pkg>` |
| **npm** | as pnpm | `npm update <pkg>` | `npm ls <pkg>` |
| **Yarn** | as pnpm | Berry: `yarn up -R <pkg>`; Classic: `yarn upgrade <pkg>` | `yarn why <pkg>` |
| **NuGet** | the parent's `.nuspec` dependency group (`curl -s https://api.nuget.org/v3-flatcontainer/<id>/<version>/<id>.nuspec`) | not available: NuGet resolves the lowest allowed version | `dotnet nuget why <csproj> <pkg>` |
| **Maven** | the parent's POM (`curl -s https://repo1.maven.org/maven2/<group path>/<artifact>/<version>/<artifact>-<version>.pom`) | not available: Maven uses the nearest declared version | `mvn dependency:tree "-Dincludes=<group>:<artifact>"` |
| **Gradle** | as Maven | not available without a version change; `--refresh-dependencies` only re-fetches | `<gradle wrapper> dependencyInsight --dependency <artifact>` |

## Step 2: Assess each package

Work out these facts for each entry, using the ecosystem reference. Read the files and the registries yourself; don't guess.

1. **Direct or transitive.** If it's transitive, find **every** path that pulls it in: the immediate parent (the package that declares it) and the top-level dependency at the root of that path. A package often has more than one parent.
2. **Runtime or dev/test only.** Anything that doesn't meet the dev/test condition counts as runtime: it ships in the deployed app, the artifact or the browser bundle. Build/lint/test tooling (eslint, vitest, karma, playwright, coverlet, surefire, ...) is dev/test only.
3. **Fixed versions.** For each `CVE-*`/`GHSA-*` id run `gh api "/advisories?cve_id=<id>"` (use `?ghsa_id=` for GHSA ids) and read `vulnerable_version_range` and `first_patched_version` for this package. Sonatype-only ids (`sonatype-YYYY-NNNN`) have no public advisory, so treat their fix as unknown and point to `DetailsUrl`.
4. **Available versions.** Use the registry from the ecosystem reference.
5. **Best version.** The lowest stable version that is at or above every `first_patched_version`. Prefer the current major. Go to a newer major only when the current major has no fix, and mark that as a breaking upgrade. If any vulnerability's fix is unknown (Sonatype-only ids), recommend the latest stable release in the same major and add "verify in IQ".
6. **Fix method (transitive dependencies only).** Use the transitive dependencies table to check each parent, and choose the first of these methods that works for **all** of the package's parents:
   1. **Refresh the lockfile.** Every parent's declared range already allows the best version (for example the parent declares `^3.4.2` and the fix is `3.6.1`), so re-resolving moves it with no manifest change. npm/pnpm/Yarn only.
   2. **Upgrade the parent.** A newer parent version declares a range that only resolves to fixed versions. Look up the parent's versions and check what each declares; pick the lowest parent version that works. If it's a newer major of the parent, say it's a breaking upgrade. If the parent is itself transitive, apply the same check one level up, to the top-level dependency.
   3. **Pin.** Use the "pin a transitive dependency" method from the ecosystem reference. This is technical debt: it should be removed once the parents catch up.

   If parents need different methods (for example one can refresh but another needs a parent upgrade), list one method per parent. Don't stop at the first parent.
7. **Container findings only: fix method.** Check the distribution's security tracker for the CVE (Debian: `https://security-tracker.debian.org/tracker/<CVE>`, Ubuntu: `https://ubuntu.com/security/<CVE>`, Alpine: `https://security.alpinelinux.org/vuln/<CVE>`) to see whether the base image's release has a fixed package. Then choose the first of these that works:
   1. **Rebuild.** The `FROM` tag floats (for example `aspnet:10.0`, `node:24-alpine`) and its current build already has the fixed package. Rebuilding picks it up, so no code change is needed; a pinned digest (`@sha256:...`) has to be updated to the new one.
   2. **Bump the base image.** A newer patch tag or digest of the same image has the fix (for example `aspnet:10.0.15` → `10.0.16`). Check the registry's tags (for example `curl -s https://mcr.microsoft.com/v2/dotnet/aspnet/tags/list`, or Docker Hub's tag list).
   3. **Upgrade the OS package in the Dockerfile** (`apt-get install --only-upgrade <pkg>`, `apk upgrade <pkg>`). Do this only when the distribution has a fix but no updated base image has shipped yet. It's technical debt, like a pin.
   4. **Request a waiver** when the distribution marks it "no fix", "will not fix" or "minor issue". Say whether the affected binary or library is ever used by the app (for example a CLI tool in the image that the app never calls). Also suggest a smaller base image (`-alpine`, `-chiseled`, distroless) as a longer-term fix that removes whole classes of OS findings.

### Action rules

| Action | When |
|---|---|
| **Bump** | A fixed version exists and the upgrade is reasonable: same major, or a newer major on a direct runtime dependency. For a transitive dependency, include the fix method from step 6. |
| **Request waiver** | Failing (Critical/High), and either no fixed version exists, or the package is only used in dev/test and the fix needs a newer major (of the package or of its parent) or a pin that the team would rather not carry. Always give the reason. |
| **Do nothing** | Not failing: policy warnings that don't fail the check (Medium/Low), unless a bump in the same major also fixes them, in which case add them to that package's Bump. |

For every **Request waiver** row, write a short assessment covering: no patched version is available, or the fix only exists in a newer major; whether it's used only in dev/build/test and never deployed or shipped to the browser; whether the vulnerable code path is reachable here (search the code for imports or uses of the affected function where the description names one); and what the exposure is (internet-facing API, browser bundle, CI-only).

## Step 3: Report

Start with one line: the PR, the run id, and which targets failed on policy. Then list any targets that failed because of scan errors. Then one table:

| Target | Package | Current | Best version | Criticality (CVSS) | Vulnerabilities | Runtime / Dev | Action |
|---|---|---|---|---|---|---|---|

Sort by criticality, then by target. Mark every container finding with 🐳 before the package name and `Runtime (container image <image:tag>)` in the Runtime / Dev column. If there are any, also add one line above the table saying how many findings come from the container image, and which `Dockerfile` and base image they come from. Image findings are easy to miss because they aren't in any project manifest. For a container finding, write the method in the Action column, for example `Bump (rebuild image)` or `Bump (base image aspnet:10.0.15 → 10.0.16)`. For a transitive dependency, write the fix method in the Action column, for example `Bump (refresh lockfile)`, `Bump (upgrade @vitest/ui 5.1.2 → 5.2.0)` or `Bump (pin via pnpm.overrides)`.

Under the table, add a **What these packages are** list with one bullet for each package in the table, in the same order. In one or two lines, say what the package does in general and why it's in this project. For a direct dependency, say what the project uses it for; search the code for its imports or usages. If nothing uses it, say so, and suggest removing it as an alternative to bumping. For a transitive dependency, name the top-level package that brings it in. For a container finding, name the base image it comes from. Base the general description on the registry (`npm view <pkg> description`, the NuGet package page, or the `<description>` in the Maven POM), not on the package name alone.

After that, put the waiver assessments, one short paragraph per package. Mention breaking (newer-major) upgrades there too. For each transitive package, say which parents declare which ranges and why that method was chosen; when it's a pin, explain why a refresh or a parent upgrade isn't possible.

## Step 4: Offer an upgrade branch

Only if at least one row is **Bump**, use `AskUserQuestion` (multiSelect) to ask which upgrades to apply. Make one option per Bump row, labelled `<pkg> <current> → <best>`, with the target, the criticality and, for a transitive dependency, the fix method in the description (for example `refresh lockfile`, `upgrade <parent> <from> → <to>`, `pin`). When a parent upgrade fixes several packages, make it one option and name every package it fixes. Do the same for container findings: a single base image bump or rebuild that fixes several OS packages is one option. A rebuild-only fix needs no code change, so don't offer it as an option; say it needs a pipeline re-run instead. Ask in a separate question whether to branch from the PR's head branch or from its base branch. Suggest the branch name `sonatype/<pr number>-upgrades`. If the user declines, stop.

When applying:

1. Check `git status` first. If the working tree isn't clean, stop and ask. Then `git fetch` and `git switch -c <name> origin/<chosen base>`.
2. Apply each selected upgrade in its target folder. For a direct dependency, use the "upgrade" command from the ecosystem reference. For a transitive one, use the chosen method: the refresh command from the transitive dependencies table, the "upgrade" command on the parent, or the "pin" method. Then run the "check the result" command and confirm the resolved version really is the fixed one everywhere. If it isn't (another parent still holds it back), tell the user and offer the next method. Keep the existing version style: exact or `^`/`~` for JavaScript; a property, a version catalog entry or an inline version for Java. Don't rewrite build files with scripts that drop a UTF-8 BOM or change line endings. Prefer the tool's own commands, or the Edit tool for exact replacements.
3. Record the release the way the repo expects:
   - **Changesets.** The repo uses changesets if it has `.changeset/config.json`, or `@changesets/cli` in the root `package.json`. If so, add **one patch changeset** covering every changed package that changesets manages. Don't bump `version` fields by hand, because `changeset version` does that at release. `changeset add` is interactive, so write the file directly as `.changeset/sonatype-<pr number>-upgrades.md`:
     ```md
     ---
     "<package name from its package.json>": patch
     ---

     Bump vulnerable dependencies flagged by Sonatype: <pkg> <from> → <to>, ...
     ```
     Only list packages that changesets manages. Skip any matched by `ignore` in `.changeset/config.json`. Also skip private packages (`"private": true`) when the config has `"privatePackages": { "version": false }`. A changed package that isn't JavaScript, such as a NuGet or Maven project, gets no entry. If none of the changed packages are managed by changesets, don't add a changeset.
   - **Other conventions.** If the repo has some other version-bump convention (for example `AGENTS.md`, `component-versions.yaml` or a release process in its README), bump each changed component's version the way it describes. If changesets cover some components and another convention covers the rest, follow both.
4. Run a quick check where it's cheap, and report the results, including failures:
   - pnpm: `pnpm install --frozen-lockfile`
   - npm: `npm ci --ignore-scripts`
   - Yarn: `yarn install --frozen-lockfile` (Classic) or `yarn install --immutable` (Berry)
   - NuGet: `dotnet restore` / `dotnet build`
   - Maven: `mvn -q dependency:tree`, plus `mvn -q -DskipTests package` if it's quick
   - Gradle: `<gradle wrapper> dependencies --configuration runtimeClasspath`
5. Stage the changes (`git add`) but **don't commit or push**. Commits may need signing that only the user can do. Show `git diff --staged --stat` and suggest a commit message such as `fix: Bump vulnerable packages flagged by Sonatype (#<pr>)`. If you added any pins, give the user a line for the PR description that lists each pin, which parent it works around, and that it should be removed once that parent ships the fix. Manifests like `package.json` can't hold comments, so the PR is where that's recorded.
