# agent-core

The shared Kotlin engine behind two shipping Android apps:
[Hermes Agent](https://github.com/l3ad3r1/Hermes-Agent-Android) (`com.hermes.agent`)
and [Jeeves](https://github.com/l3ad3r1/Jeeves) (`com.jeeves.app`). Both map their
`:core:*` Gradle projects onto this source tree, so model routing, tools, memory,
persistence and settings are written once.

Nothing here is app-specific: no UI, no app identity, no signing. That separation
is what keeps a desktop target a port rather than a rewrite.

## Wiki pages

| Page | What it covers |
|------|----------------|
| [Modules](Modules) | What lives in each `core:*` module and the seams between them |
| [Pinning and CI](Pinning-and-CI) | `agent-core.ref`, why a stale pin only fails in CI, and the rule that follows |
| [Known limitations](Known-Limitations) | Engine-level gaps worth contributing to |

## Where the issues are

Engine issues are tracked on the
[Hermes issue tracker](https://github.com/l3ad3r1/Hermes-Agent-Android/issues)
under the `llm-backend` and `plugin` labels, so contributors have one queue to
watch rather than three.

## Getting set up

This repository is not vendored into the apps; they resolve it as a sibling
checkout. Clone them side by side:

```bash
git clone https://github.com/l3ad3r1/agent-core.git
git clone https://github.com/l3ad3r1/Hermes-Agent-Android.git
cd Hermes-Agent-Android && ./gradlew :app:assembleDebug
```

Full detail in [CONTRIBUTING.md](https://github.com/l3ad3r1/agent-core/blob/main/CONTRIBUTING.md).
