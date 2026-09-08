# Known limitations

Engine-level gaps. Issues are tracked on the
[Hermes tracker](https://github.com/l3ad3r1/Hermes-Agent-Android/issues); these are
the ones that live in `agent-core` rather than in an app.

## Retrieval

- **The embedding model is not downloaded by either app.** `MiniLmEmbeddingService`
  is real and is what DI binds — ONNX Runtime, all-MiniLM-L6-v2 int8, 384-dim,
  mean-pooled over the attention mask then L2-normalised. But it reads `model.onnx`
  and `vocab.txt` from `AI Models/embeddings/all-MiniLM-L6-v2` on shared storage,
  and falls back to `HashingEmbeddingService` **silently** when they are missing.
  Nothing fetches them, so retrieval quality depends on whether those files happen
  to be on the device, with no indication either way in the UI.
  ([Hermes #3](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/3))
- **The vector index is in-memory.** `InMemoryVectorStore` loses every vector on
  process death and rebuilds by re-embedding from Room. A sqlite-vec or SQLite-VSS
  backend behind the `VectorStore` interface is the highest-value engine
  contribution available.
  ([Hermes #4](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/4))
- **Memory consolidation uses a regex extractor** rather than the model.
  ([Hermes #10](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/10))

## Plugins

- **No out-of-process plugin transport is bound.** `GrpcPluginSandbox` and the
  registry are real and DI-bound, but `GrpcPluginTransportModule` declares the
  transport set with `@Multibinds` and nothing implements it, so every plugin
  runs in-process with full access to app memory. The missing piece is a
  transport, not the sandbox. The script-plugin engine does enforce an
  instruction-count deadline the plugin JS cannot catch, but that is not process
  isolation.
  ([Hermes #6](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/6))

## Routing

- The on-device model is a **final fallback**; it is not chosen ahead of an
  available cloud provider even for structured tool tasks.
- Cloud-provider health is evaluated per request. There is no persistent
  cross-session health score.

## Local inference

The engine keeps several invariants that nothing fails loudly on — auxiliary
inference must run on the auxiliary lane, per-conversation capacity maths must use
the per-lane context size, and a setting invalidating both models must say so.
Breaking one leaves the app correct but slow. See the
[Local inference](https://github.com/l3ad3r1/Hermes-Agent-Android/wiki/Local-Inference)
page.
