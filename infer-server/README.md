# infer-server

自写的 LLM 推理服务。

## 里程碑
- [ ] v0：加载 HF 模型 + 单请求生成 + 计时 baseline
- [ ] v1：自管 KV cache + 静态 batching
- [ ] v1.5：continuous batching
- [ ] v2：paged KV cache + OpenAI 兼容流式 API
- [ ] v2.5：前缀缓存（radix tree）
- [ ] v3：投机解码或量化（二选一）

## 指标
吞吐（tokens/s）、TTFT、TPOT，对比 HF generate 与 vLLM。
