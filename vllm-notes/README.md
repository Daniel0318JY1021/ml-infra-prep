# vLLM / SGLang 源码阅读笔记

每个主题一个 md，带 mermaid 图：

- `00-architecture.md`：整体架构（Engine / Scheduler / Worker / ModelRunner）
- `01-request-lifecycle.md`：一个请求的完整生命周期
- `02-kv-cache-block-manager.md`：PagedAttention 与块管理
- `03-scheduler.md`：调度、抢占、chunked prefill
- `10-sglang-radix-attention.md`：RadixAttention 与 cache-aware 调度
