# qwe962

**AI Inference Optimization Engineer**

I focus on deploying and optimizing large language and diffusion models, from GPU runtime configuration and multi-GPU execution to reliable, production-oriented inference APIs.

## About

My work spans model runtimes, GPU infrastructure, containerized serving, and API engineering. I have extensive hands-on experience repeatedly deploying and troubleshooting MiniMax, DeepSeek, and Qwen models on 8-GPU NVIDIA H20 systems.

I care about the full inference path: model and framework compatibility, parallel execution, memory constraints, service startup, authentication, health checks, and end-to-end request validation.

## Technical Focus

- **Inference engines:** SGLang and vLLM
- **GPU computing:** PyTorch, CUDA, 8-GPU NVIDIA H20 systems, and multi-GPU execution
- **Deployment:** Docker, model artifacts, runtime configuration, and service validation
- **Model systems:** MiniMax-H3, DeepSeek, Qwen, and diffusion-based generation
- **API engineering:** FastAPI, API compatibility, authentication, and administrative controls
- **Reliability:** Health checks, failure diagnosis, resource constraints, and end-to-end testing

## Featured Open Source Work

- [SGLang PR #37821](https://github.com/sgl-project/sglang/pull/37821) — **Open contribution, submitted for review.** Adds standard and admin API key authentication to the Diffusion HTTP Server, with CPU unit tests and deployment validation using MiniMax-H3 FL2VA on four NVIDIA H20 GPUs.

## Selected Projects

### Multi-GPU Inference Deployment

Repeated deployment and validation work for large generative models on 8-GPU NVIDIA H20 systems, covering GPU topology, runtime compatibility, containerized environments, model loading, and service exposure.

### Inference Configuration and Optimization

Evaluation of parallel execution strategies, memory constraints, framework support, and model-specific runtime settings for SGLang and vLLM deployments.

### Diffusion Image and Video Serving

Deployment of diffusion generation services, including MiniMax-H3 FL2VA video generation, authenticated HTTP APIs, operational endpoints, and end-to-end output validation.

### Reliable Inference APIs

API integration work focused on predictable behavior, access control, health and readiness checks, administrative operations, and service stability.

## Contact

- GitHub: [@qwe962](https://github.com/qwe962)
