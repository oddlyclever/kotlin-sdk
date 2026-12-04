# The oddlyclever build branch

This repository is Oddly Clever's fork of the [ACP Kotlin SDK](https://github.com/agentclientprotocol/kotlin-sdk). The `oddlyclever` branch is the SDK as Oddly Clever's projects build it: upstream `master` with a few changes merged in, each from a branch of its own. This file lives only on `oddlyclever` and is never sent upstream.

## How the branches work

- **`master`** mirrors upstream's `master` and carries nothing of ours.
- **Each change is a topic branch cut from `upstream/master`**, holding that one change and nothing else, so it can be offered upstream as a pull request on its own.
- **`oddlyclever` is where the topic branches meet.** Each is merged in with a merge commit. Nothing is committed on `oddlyclever` directly except this file and other plumbing that will never go upstream.
- **Merge, never rebase.** A topic branch is kept current by merging `upstream/master` into it; `oddlyclever` takes upstream by merging `upstream/master` into it.
- **When upstream merges one of ours**, the next upstream merge into `oddlyclever` brings it in. Its row below is marked merged, and the topic branch can be deleted.
- **An upstream pull request we need before it lands** may be merged into `oddlyclever` from its own branch, and is listed below so it is dropped once upstream merges it.

Remotes in a working clone:

```bash
git remote add upstream https://github.com/agentclientprotocol/kotlin-sdk.git
```

Taking upstream into `oddlyclever`:

```bash
git fetch upstream
git switch oddlyclever
git merge upstream/master
```

## Our branches

Update this table whenever a branch is added, offered upstream, merged or dropped.

| Branch | From | What it changes | Upstream PR | State |
|---|---|---|---|---|
| `native-targets` | `upstream/master` at `ed806e0` | adds `macosArm64`, `macosX64`, `linuxX64`, `linuxArm64` and `mingwX64` to every module; `linuxArm64` came after the upstream PR was opened | [#190](https://github.com/agentclientprotocol/kotlin-sdk/pull/190); upstream's #177 moves the same file to `build-logic` | merged into `oddlyclever` |
| `gradle-9` | `upstream/master` at `ed806e0` | upgrades the Gradle wrapper to 9.8.0; the JVM tests pass unchanged (1,181) | [#191](https://github.com/agentclientprotocol/kotlin-sdk/pull/191) | merged into `oddlyclever` |
| `v2-prompt-slot` | `upstream/master` at `eb1cde4` | the v2 agent frees a turn's prompt slot as its idle update goes out, so a client may send its next prompt on reading it; adds a regression test (1,186 JVM tests pass) | [#188](https://github.com/agentclientprotocol/kotlin-sdk/pull/188), for issue [#187](https://github.com/agentclientprotocol/kotlin-sdk/issues/187) | merged into `oddlyclever` |

## Upstream pull requests we watch

Not merged into `oddlyclever` unless the State says so.

| PR | What | Why we care | State |
|---|---|---|---|
| [#158](https://github.com/agentclientprotocol/kotlin-sdk/pull/158) | v1 subagents for the agent and the client; breaking, very large | subagents, and the largest merge we will take | watching |
| [#162](https://github.com/agentclientprotocol/kotlin-sdk/pull/162) | client-provided system prompts, v1 | the Client-Provided System Prompt RFD | watching |
| [#168](https://github.com/agentclientprotocol/kotlin-sdk/pull/168) | keeps notification `_meta` during active prompts | extensions carried in `_meta` | watching |
| [#149](https://github.com/agentclientprotocol/kotlin-sdk/pull/149) | applies v2 metadata patches | the same, for v2 | watching |
| [#160](https://github.com/agentclientprotocol/kotlin-sdk/pull/160) | recognizes v2 `replay_complete` | opening a saved session | watching |
| [#105](https://github.com/agentclientprotocol/kotlin-sdk/pull/105) | reworks the remote WebSocket transport | serving ACP over a socket | watching |

## Building with it

The fork is not published. A project builds it from source as a Gradle included build, checked out beside its own repository at the `oddlyclever` branch.

**Locally,** clone it next to the project that uses it:

```bash
git clone -b oddlyclever git@github.com:oddlyclever/kotlin-sdk.git kotlin-sdk-acp-oddlyclever
```

**In the consuming project's `settings.gradle.kts`,** include it and substitute the published coordinates, so the project's own dependency declarations stay as they are:

```kotlin
val acpSdk = providers.gradleProperty("acp.sdk.dir").orElse("../kotlin-sdk-acp-oddlyclever").get()
includeBuild(acpSdk) {
    dependencySubstitution {
        substitute(module("com.agentclientprotocol:acp")).using(project(":acp"))
        substitute(module("com.agentclientprotocol:acp-model")).using(project(":acp-model"))
        substitute(module("com.agentclientprotocol:acp-ktor")).using(project(":acp-ktor"))
        substitute(module("com.agentclientprotocol:acp-ktor-client")).using(project(":acp-ktor-client"))
        substitute(module("com.agentclientprotocol:acp-ktor-server")).using(project(":acp-ktor-server"))
    }
}
```

**In CI,** check it out into the same path before building, at the `oddlyclever` branch, or at a commit of it when the build must be reproducible. With GitHub Actions:

```yaml
- uses: actions/checkout@v4
  with:
    repository: oddlyclever/kotlin-sdk
    ref: oddlyclever
    path: kotlin-sdk-acp-oddlyclever
```

The consuming project is then checked out beside it, or given `-Pacp.sdk.dir=<path>`.

**Requirements:** JDK 21 and Gradle 9.8.
