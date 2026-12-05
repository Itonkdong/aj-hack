# Publish and demonstrate a model

Provider documentation checked 4 December 2026. [Back to the guide](README.md) · [Tier and billing key](README.md#what-the-access-types-mean)

[Weight registries](#publish-downloadable-weights) · [Inference hosts](#let-judges-run-inference) · [Browser and local runtimes](#browser-and-local-runtimes) · [Release checklist](#what-to-put-in-the-model-release) · [Paid alternatives](#paid-alternatives)

Pick a registry for downloads and a runtime for inference. Judges may need an account for some download or execution paths.

## Publish downloadable weights

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Hugging Face Models](https://huggingface.co/models) | Weights, adapters, cards, ONNX, GGUF | Free plan | Best-effort public storage | No | Large uploads subject to [storage policy](https://huggingface.co/docs/hub/storage-limits) |
| [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) | Binary downloads attached to source tags | Free plan | Assets under 2 GiB each | No | [Git LFS](https://docs.github.com/en/billing/concepts/product-billing/git-lfs) has separate quotas |
| [Kaggle Models](https://www.kaggle.com/models) | Versioned weights and notebook integration | Free plan | Public model publishing | Check signup | API requires Kaggle credentials. [Model docs](https://github.com/Kaggle/kaggle-cli/blob/main/docs/models.md) |
| [Ollama registry](https://ollama.com/search) | Ollama-compatible models and adapters | Free plan | Model pushes from an account | Check signup | Judge runs it locally. [Publish](https://docs.ollama.com/import) |
| [Zenodo](https://zenodo.org/) | Archival weights, benchmarks and DOI | Free plan | 50 GB and 100 files per record | No | Publish changed files as a new version. [Limits](https://help.zenodo.org/docs/deposit/manage-files/) |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [ModelScope Hub](https://modelscope.ai/models) | Versioned model repos and CLI downloads | Check terms | Check account quota | Check signup | Confirm local signup and judge access. [Hub client](https://github.com/modelscope/modelscope_hub) |
| [DagsHub](https://dagshub.com/) | MLflow registry, models, experiment runs | Free plan | Public projects and managed storage | Check signup | Confirm storage quota. Serve on separate compute. [Plans](https://dagshub.com/pricing) |
| [Roboflow Universe](https://universe.roboflow.com/) | Computer-vision models and linked datasets | Free plan | Public publication | Check signup | Supported exports and inference have separate rules. [Plans](https://roboflow.com/pricing) |
| [GitLab Releases](https://docs.gitlab.com/user/project/releases/) | Release pages and binary links | Free plan | Public project releases | No | Link files from a registry or storage. [Assets](https://docs.gitlab.com/user/project/releases/release_fields/) |
| [GitLab Generic Packages](https://docs.gitlab.com/user/packages/generic_packages/) | Versioned model binaries | Free plan | Public packages within project limits | No | Set file permissions. [Limits](https://docs.gitlab.com/user/gitlab_com/) |

For large files, compare [object storage providers](02-databases-and-storage.md#object-storage-uploads-and-media). Give judges a versioned download, checksum and model card. On Hugging Face, pin the revision and include the weights, config and tokenizer where required. [Model upload guide](https://huggingface.co/docs/hub/models-uploading)

## Let judges run inference

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Streamlit Community Cloud](https://streamlit.io/cloud) | Public Python UI, small CPU models | Free plan | Hosted CPU app | No | RAM limits and [hibernation](https://docs.streamlit.io/deploy/streamlit-community-cloud/manage-your-app) |
| [Render](https://render.com/) | Custom HTTP endpoint, CPU containers | Free plan | 750 instance-hours per workspace monthly | Varies | Sleeps after 15 idle minutes. [Limits](https://render.com/docs/free) |
| [Hugging Face Spaces ZeroGPU](https://huggingface.co/docs/hub/spaces-zerogpu) | Gradio GPU demo for compatible models | Free plan | Up to 2 Spaces per eligible account | No | Verified email, account older than 30 days, queues |
| [Google Colab](https://colab.research.google.com/) | Runnable evaluation notebook | Free plan | Variable CPU, GPU and TPU sessions | No | Judge account and [session limits](https://research.google.com/colaboratory/faq.html) |
| [Modal](https://modal.com/) | Custom models served on CPU or GPU | Monthly credit | $30/month on Starter | Yes | [Overages are billed](https://modal.com/docs/guide/billing) |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Hugging Face model widgets](https://huggingface.co/docs/hub/models-widgets) | Interactive preview on a model card | Check terms | Depends on model and provider | Varies | Only for weights served by a partner |
| [Kaggle Notebooks](https://www.kaggle.com/code) | Runnable evaluation notebook | Free plan | CPU and quota-limited accelerators | No | Judge account for execution. [Notebook docs](https://www.kaggle.com/docs/notebooks) |

See [AI hosting and inference providers](03-ai-agents-and-rag.md) for more GPU and API options. For a custom endpoint, share a test payload and expected response. For a model-page widget, include static examples as a fallback.

## Browser and local runtimes

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Transformers.js](https://huggingface.co/docs/transformers.js/en/index) | Browser models, embeddings, vision, audio | Bring your own compute | Judge-device compute | N/A | Compatible ONNX weights and browser memory |
| [Ollama](https://ollama.com/) | Local LLM runner and API | Bring your own compute | Your CPU or GPU | N/A | Compatible weights and enough RAM. [CLI](https://docs.ollama.com/cli) |
| [ONNX Runtime Web](https://onnxruntime.ai/docs/get-started/with-javascript/web.html) | Browser inference for ONNX graphs | Bring your own compute | Judge-device compute | N/A | Operator and device compatibility |
| [WebLLM](https://webllm.mlc.ai/) | Browser language models | Bring your own compute | Judge-device compute | N/A | WebGPU support and model download size |
| [vLLM](https://www.vllm.ai/) | Server inference API for supported models | Bring your own compute | Your compute | N/A | Host and accelerator capacity. [Server docs](https://docs.vllm.ai/en/latest/serving/openai_compatible_server/) |

Use a [static host](01-web-apps-and-apis.md#static-frontends) for browser demos. Try them on a second device to measure the initial download and check WebGPU or WASM support.

## What to put in the model release

1. Publish only weights, adapters, tokenizers and data you are allowed to redistribute. Check the base model’s license and the training-data terms. If redistribution is restricted, share a permitted demo, a model card and representative outputs.
2. Include the base model and exact revision, release and license, intended use, training or fine-tuning method, evaluated tasks, evaluation dataset and scores, known failure modes, and hardware needs. For Macedonian-language projects, give at least one Macedonian sample and say which languages the evaluation covers. [Hugging Face model-card fields](https://huggingface.co/docs/hub/model-cards)
3. Package the required configuration, tokenizer or preprocessing, dependency versions, and an explicit loader. For an adapter, identify the compatible base checkpoint and whether the artifact is adapter-only or merged. State the download size, RAM or VRAM, and a verified run command. Prefer a standard format supported by your runtime, such as `safetensors` for compatible PyTorch models or ONNX for compatible portable inference. [Model upload formats](https://huggingface.co/docs/hub/models-uploading) · [Safetensors](https://huggingface.co/docs/safetensors/index)
4. Add inputs and expected outputs plus a fallback, such as a notebook with saved outputs, a smaller model, or a short walkthrough. Test the release in a clean environment and the demo in a signed-out browser. [Judge handoff](07-judge-access-and-submission.md)

## Paid alternatives

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Hugging Face Inference Endpoints](https://huggingface.co/inference-endpoints) | Managed endpoint for your weights | Paid access | None on Free | Yes | [Compute rates vary by hardware](https://huggingface.co/docs/inference-endpoints/pricing) |

See [paid AI alternatives](03-ai-agents-and-rag.md#paid-alternatives) for dedicated demo hosting and model APIs.
