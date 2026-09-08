# Modules

| Module | Contents | Key seams |
|---|---|---|
| `core:domain` | Platform-neutral contracts and domain models. **No Android imports** — the constraint that keeps a desktop port viable. | `LlmProvider`, `PluginSandbox`, repository interfaces |
| `core:llm` | Provider contracts, cloud/local routing, the `llama.cpp` bridge declarations, conversation compression. | `HybridLlmRouter`, `LocalLlmManager`, `ConversationCompressor` |
| `core:tools` | Deterministic phone tools and the approval boundary. | `AgentToolAccess`, per-tool execution policy |
| `core:memory` | Embeddings, vector store, RAG pipeline, memory consolidation. | `EmbeddingService`, `VectorStore` |
| `core:persistence` | Room entities, DAOs, migrations. | — |
| `core:plugin` | Script-plugin engine, plus the signed native-module catalog, verification and install review. | `PluginSandbox`, catalog codec |
| `core:settings` | Settings repository and encrypted credential storage. | `SettingsRepository` |
| `core:theme`, `core:util` | Shared presentation and platform support. | — |

Every module has a test source set.

## The rules that hold this together

- **`core:domain` stays free of Android imports.** Need a platform capability?
  Define the contract in `domain`, implement it in a `data` module.
- **Infrastructure sits behind an interface.** Swapping an implementation — a
  different embedder, a persistent vector store, another LLM provider — should not
  touch anything above the seam.
- **Verification is fail-closed.** Signature, trust and sandbox checks reject on
  error; they never fall through to "allow".

## Native code is *not* here

The `llama.cpp` JNI bridge (`ai_chat.cpp`) lives in each **app** repo under
`app/src/main/cpp/`, and is byte-identical between them. If you change a JNI
signature there, the Kotlin declarations in `core:llm` move with it — and both app
repos need the change in the same commit.
