# Pinning and CI

Each app pins the engine commit it builds against in a top-level `agent-core.ref`
file containing a single commit SHA.

## Why it matters

**CI and the release workflow check this repository out at exactly that pin. Local
builds do not** — they map `:core:*` straight onto whatever is in your working tree.

So a mismatch between an app and the engine is invisible locally and fails only in
CI, on a signature nothing on your machine disagrees with.

## The rule

> A change to a shared API or JNI signature here, and the app-side change that
> depends on it, must be repinned in the same change.

Bump `agent-core.ref` in every consuming app in the commit that needs the new
engine. If your change is engine-only and source-compatible, no repin is needed.

## The cautionary tale

Both apps shipped **v1.0.2 with red CI** for precisely this reason. They had moved
to a `ConversationCompressor.brief()` without its `anchorId` parameter, while
`agent-core.ref` still pointed at a commit where that parameter was required. CI
compiled the new app code against the old engine and failed with:

```
ChatRepositoryImpl.kt:206 No value passed for parameter 'anchorId'
```

Nobody noticed for a full release cycle, because every local build was green.
Repinning fixed it, and both apps went green again at v1.0.3.

## Practical checklist

- Changed a `core:*` public signature? Repin both apps.
- Changed `ai_chat.cpp`? Port to both app repos, `md5sum` to confirm they still
  match, and repin if the JNI signature moved.
- Engine-only refactor with no API change? No repin.
- Say which of these applies in your PR description.
