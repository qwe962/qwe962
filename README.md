# qwe962

**Inference Systems Engineer**

I deploy LLM and diffusion services with SGLang and vLLM. I work across NVIDIA H20 and Ascend 910C environments and contribute upstream to model serving, Kubernetes inference orchestration, and container runtimes.

## Selected Open Source Contributions

- **RoleBasedGroup (merged)**. Fixed scaling and admission failures for workloads with metadata-only Pod templates. Also fixed the service discovery example for both ConfigMap formats. [#668](https://github.com/sgl-project/rbg/pull/668) · [#678](https://github.com/sgl-project/rbg/pull/678)
- **nerdctl (merged)**. Restored default `rprivate` propagation for shorthand bind mounts and verified the behavior on openEuler and Ubuntu. [#5366](https://github.com/containerd/nerdctl/pull/5366)
- **SGLang (open)**. Proposed API key authentication for Diffusion HTTP and WebSocket endpoints, with regression tests for both transports. [#37821](https://github.com/sgl-project/sglang/pull/37821)
- **containerd (open)**. Proposed replaying ext4 journals on private copies so blockfile snapshots can be mounted read-only when their backing images need recovery. [#14658](https://github.com/containerd/containerd/pull/14658)

## Projects

- **Model Serving Smoke Tests** checks health, model discovery, authentication, and inference on running model services. [Repository](https://github.com/qwe962/model-serving-smoke-tests)
- **AI Inference Playbook** collects deployment recipes, performance notes, and troubleshooting guides. [Repository](https://github.com/qwe962/ai-inference-playbook)
- **Portfolio** covers accelerator deployment, model adaptation, and serving case studies. [Website](https://qwe962.github.io/)

[Email](mailto:liumingkang@kingsoft.com)
