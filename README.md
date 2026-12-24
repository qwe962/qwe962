# qwe962

**Inference Systems Engineer** · [Portfolio](https://qwe962.github.io/) · [Email](mailto:liumingkang@kingsoft.com)

I deploy language and diffusion models with SGLang and vLLM on NVIDIA H20 and Ascend 910C systems. I also work on the software around them, from CPU kernels to Kubernetes workloads and container mounts.

## Projects

- [**Model Serving Smoke Tests**](https://github.com/qwe962/model-serving-smoke-tests) · Check a running endpoint from a CPU client. Verify the expected model ID, test API-key behavior and save a JSON report before sending inference traffic.
- [**AI Inference Playbook**](https://github.com/qwe962/ai-inference-playbook) · Deployment notes and practical guides in Chinese. Start with [checking a model rollout](https://github.com/qwe962/ai-inference-playbook/blob/main/docs/api-and-operations/model-rollout-checks.md).

## Merged contributions

| Project | Change |
| --- | --- |
| [SGLang #60409](https://github.com/sgl-project/sglang/pull/60409) | Added validation for stride, padding, input channels and kernel width in CPU Conv1d. The checks prevent division by zero during shape calculations. |
| [RoleBasedGroup #668](https://github.com/sgl-project/rbg/pull/668) · [#678](https://github.com/sgl-project/rbg/pull/678) | Fixed updates to workloads with metadata-only Pod templates and corrected service discovery examples for both ConfigMap formats. |
| [nerdctl #5366](https://github.com/containerd/nerdctl/pull/5366) | Restored default `rprivate` propagation for shorthand bind mounts. |

## Selected proposals

- **vLLM** · [Trace grammar queue and compilation times](https://github.com/vllm-project/vllm/pull/77122) and [bind cache event publishers to a specific interface](https://github.com/vllm-project/vllm/pull/76640).
- **SGLang** · [Preserve CORS headers on Diffusion authentication errors and support API keys in benchmarks](https://github.com/sgl-project/sglang/pull/37821).
- **containerd** · [Recover ext4 journals on private copies for read-only blockfile views](https://github.com/containerd/containerd/pull/14658).
