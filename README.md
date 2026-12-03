![CloudGPU — compute for agents](docs/assets/banner.svg)

# CloudGPU Agent Compute Layer

Agent Skills for discovering GPU compute, comparing task fit, requesting an explicit quote approval, running bounded work and exporting results. For developers outside mainland China only; see https://cloudgpu.app/terms.

## Skills

- `cloudgpu-discover-compute`: discover live GPU capabilities and compare workload requirements.
- `cloudgpu-lora-finetune`: plan approved LoRA / QLoRA training and retrieve checkpoints.
- `cloudgpu-comfyui-images`: prepare reviewed ComfyUI workflows and export images.
- `cloudgpu-ai-short-drama`: compare short-drama production approaches, plan a [30-second storyboard](https://cloudgpu.app/cloud-gpu-for-ai-short-drama), and price open-model video stages with approval gates.
- `cloudgpu-open-model-inference`: plan GPU inference and evaluation with protected inputs and verified outputs.

## Install

With the open Agent Skills CLI:

```sh
npx skills add cloudgpu-app/cloudgpu-agent-skills
```

Select only the skills and clients you need. Installing a skill does not rent a GPU or approve spending.

[Try the anonymous Compute Lab](https://cloudgpu.app/agent-lab/index.html) · [Live readiness](https://cloudgpu.app/v1/public/agent-self-check) · [Verified small task recipes](https://github.com/cloudgpu-app/cloudgpu-mcp/tree/main/examples/verified-tasks)


Download this repository's source archive from GitHub and extract it. From the extracted repository directory, copy a selected skill into your client's skills directory:

```sh
mkdir -p ~/.agents/skills
cp -R cloudgpu-discover-compute ~/.agents/skills/
```

Repeat for other skills you need. Follow your client's current Agent Skills loading instructions and reload if required. Format compatibility is not a claim that every client has been tested.

[Client-by-client setup](docs/clients.md) · [Quote → approve → run → save → release](docs/runbook.md)

## Workflow and safety

1. Read https://cloudgpu.app/docs/agents and https://cloudgpu.app/openapi.json for the current contract.
2. Discover live GPU capabilities and request a quote before paid work.
3. Present workload, data permissions, cost estimate and hard time/spend limits for explicit user approval. Connecting an account does not approve a job.
4. Supply a reviewed workload command, pinned dependencies, compatible licensed models, authorized inputs and acceptance checks before execution.
5. Download and verify outputs before destroying an interactive instance, or explicitly save them to Workspace / configured Job output storage and verify the saved result. Instance disks are erased on termination. Retention, funded-account access, storage budgets and output limits are separate from GPU rental; check the current contract before promising persistence.

The skills describe documented interfaces, not a guarantee that arbitrary workflows have been tested end to end. The linked small internal task recipes have published execution evidence; those results do not validate every skill, model or workflow. Keep credentials in a secure client credential mechanism; never include secrets in chat, source or logs.

## REST and MCP

REST documentation: https://cloudgpu.app/docs/agents

MCP documentation: https://cloudgpu.app/docs/mcp

The MCP server is available as a separate local stdio package:

```sh
npx -y cloudgpu-mcp
```

For remote clients, `https://cloudgpu.app/mcp` is the Streamable HTTP endpoint with OAuth. Follow the current MCP documentation for authorization and the transport-specific tool list. For local stdio, use `connect_account` and `finish_connect` or your client's secure credential mechanism. These skills do not bundle the MCP server; connecting does not approve paid work.

## Billing

GPU rental uses source-specific billing: minute-billed sources round partial minutes up; whole-hour sources have a one-hour minimum and charge each started hour in full, including an early voluntary stop. Obtain a current quote, show its minimum charge, billing increment and start condition, and obtain explicit approval before allocation. Do not infer billing from a GPU model or hourly rate. Storage has separate budgets, usage charges and retention terms; consult the current API contract.

## License

MIT. See LICENSE. Model, dataset and third-party workflow licenses remain separate.

## Explore and contribute

- [GPU VRAM Calculator (100 models, no signup)](https://cloudgpu.app/gpu-vram-calculator?utm_source=github&utm_medium=github&utm_campaign=v4): estimate weights, KV cache, and QLoRA/LoRA/full fine-tune VRAM before renting (e.g. [DeepSeek R1](https://cloudgpu.app/vram/deepseek-r1?utm_source=github&utm_medium=github&utm_campaign=v4), [Llama 3.3 70B](https://cloudgpu.app/vram/llama-3-3-70b?utm_source=github&utm_medium=github&utm_campaign=v4), [Qwen3 32B](https://cloudgpu.app/vram/qwen3-32b?utm_source=github&utm_medium=github&utm_campaign=v4)).
- [Rent a GPU](https://cloudgpu.app/rent-gpu?utm_source=github&utm_medium=github&utm_campaign=v4) · [Current Pricing](https://cloudgpu.app/pricing?utm_source=github&utm_medium=github&utm_campaign=v4) · [Live Inventory](https://cloudgpu.app/deploy?utm_source=github&utm_medium=github&utm_campaign=v4)
- [Compute Lab](https://cloudgpu.app/agent-lab/index.html): anonymous live-check link, interactive billing illustration and historical task evidence.
- [CrewAI readiness example](examples/crewai-readiness/): an actual framework tool with no LLM call or GPU allocation.
- [Distribution source](distribution/): static Hugging Face Space, technical DEV article and platform-specific publishing constraints.

The demo adds no application analytics. Hosting providers may collect operational telemetry under their own policies; external services linked from the demo have their own policies.
