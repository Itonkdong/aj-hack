# Publish and demo a model

[← Guide home](README.md) · [How to read the tables](README.md#how-to-read-the-tables) · Provider documentation checked **4 December 2026**

| Section | Use it to… |
| --- | --- |
| [Publish downloadable weights](#publish-downloadable-weights) | Host versioned weights, adapters and a model card |
| [Hosted inference demos](#hosted-inference-demos) | Offer a hosted UI, endpoint or notebook that runs the model |
| [Browser and local runtimes](#browser-and-local-runtimes) | Run the model on the user's own device |
| [Paid alternatives](#paid-alternatives) | Managed endpoints that need a paid plan |

---

## Publish downloadable weights

Registries for versioned weights, adapters and model cards.

### Top picks

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Hugging Face Models](https://huggingface.co/models) | Weights, adapters, cards, ONNX, GGUF | Free plan | Best-effort public storage | No | Large uploads subject to [storage policy](https://huggingface.co/docs/hub/storage-limits) |
| [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) | Binary downloads attached to source tags | Free plan | Assets under 2 GiB each | No | [Git LFS](https://docs.github.com/en/billing/concepts/product-billing/git-lfs) has separate quotas |
| [Kaggle Models](https://www.kaggle.com/models) | Versioned weights and notebook integration | Free plan | Public model publishing | Check signup | API requires Kaggle credentials. [Model docs](https://github.com/Kaggle/kaggle-cli/blob/main/docs/models.md) |
| [Ollama registry](https://ollama.com/search) | Ollama-compatible models and adapters | Free plan | Model pushes from an account | Check signup | Users run it locally. [Publish](https://docs.ollama.com/import) |
| [Zenodo](https://zenodo.org/) | Archival weights, benchmarks and DOI | Free plan | 50 GB and 100 files per record | No | Publish changed files as a new version. [Limits](https://help.zenodo.org/docs/deposit/manage-files/) |

### More options

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [ModelScope Hub](https://modelscope.ai/models) | Versioned model repos and CLI downloads | Check terms | Check account quota | Check signup | Confirm signup and public access. [Hub client](https://github.com/modelscope/modelscope_hub) |
| [DagsHub](https://dagshub.com/) | MLflow registry, models, experiment runs | Free plan | Public projects and managed storage | Check signup | Confirm storage quota. Serve on separate compute. [Plans](https://dagshub.com/pricing) |
| [Roboflow Universe](https://universe.roboflow.com/) | Computer-vision models and linked datasets | Free plan | Public publication | Check signup | Supported exports and inference have separate rules. [Plans](https://roboflow.com/pricing) |
| [GitLab Releases](https://docs.gitlab.com/user/project/releases/) | Release pages and binary links | Free plan | Public project releases | No | Link files from a registry or storage. [Assets](https://docs.gitlab.com/user/project/releases/release_fields/) |
| [GitLab Generic Packages](https://docs.gitlab.com/user/packages/generic_packages/) | Versioned model binaries | Free plan | Public packages within project limits | No | Set file permissions. [Limits](https://docs.gitlab.com/user/gitlab_com/) |

<details>
<summary>Notes and sources</summary>

For large files, compare [object storage providers](02-databases-and-storage.md#object-storage-uploads-and-media). Publish a versioned download, checksum and model card. On Hugging Face, pin the revision and include the weights, config and tokenizer where required. [Model upload guide](https://huggingface.co/docs/hub/models-uploading)

</details>

---

## Hosted inference demos

Hosts that run the model behind a UI, endpoint or notebook. Free tiers are CPU-only or have limited GPU time.

### Top picks

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit | Public URL |
| --- | --- | --- | --- | --- | --- | --- |
| [Streamlit Community Cloud](https://streamlit.io/cloud) | Public Python UI, small CPU models | Free plan | Hosted CPU app | No | RAM limits and [hibernation](https://docs.streamlit.io/deploy/streamlit-community-cloud/manage-your-app) | `name.streamlit.app`. Auto-generated, can be customized |
| [Render](https://render.com/) | Custom HTTP endpoint, CPU containers | Free plan | 750 instance-hours per workspace monthly | Varies | Sleeps after 15 idle minutes. [Limits](https://render.com/docs/free) | `name.onrender.com` per service. Name-based |
| [Hugging Face Spaces ZeroGPU](https://huggingface.co/docs/hub/spaces-zerogpu) | Gradio GPU demo for compatible models | Free plan | Up to 2 Spaces per eligible account | No | Verified email, account older than 30 days, queues | `huggingface.co/spaces/user/name`. Name-based |
| [Google Colab](https://colab.research.google.com/) | Runnable evaluation notebook | Free plan | Variable CPU, GPU and TPU sessions | No | Google account to run. [Session limits](https://research.google.com/colaboratory/faq.html) | Fixed share link to the notebook |
| [Modal](https://modal.com/) | Custom models served on CPU or GPU | Monthly credit | $30/month on Starter | Yes | [Overages are billed](https://modal.com/docs/guide/billing) | `workspace--app-function.modal.run`. Name-based |

### More options

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit | Public URL |
| --- | --- | --- | --- | --- | --- | --- |
| [Hugging Face model widgets](https://huggingface.co/docs/hub/models-widgets) | Interactive preview on a model card | Check terms | Depends on model and provider | Varies | Only for weights served by a partner | On the model page, `huggingface.co/user/model` |
| [Kaggle Notebooks](https://www.kaggle.com/code) | Runnable evaluation notebook | Free plan | CPU and quota-limited accelerators | No | Kaggle account to run. [Notebook docs](https://www.kaggle.com/docs/notebooks) | `kaggle.com/code/user/name`. Name-based |

<details>
<summary>Notes and sources</summary>

For a custom endpoint, share a test payload and expected response. For a model-page widget, include static examples as a fallback.

</details>

---

## Browser and local runtimes

The model runs on the user's device, so there is no hosting cost. Download size and device memory become the limit.

### Top picks

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Transformers.js](https://huggingface.co/docs/transformers.js/en/index) | Browser models, embeddings, vision, audio | Bring your own compute | User-device compute | N/A | Compatible ONNX weights and browser memory |
| [Ollama](https://ollama.com/) | Local LLM runner and API | Bring your own compute | Your CPU or GPU | N/A | Compatible weights and enough RAM. [CLI](https://docs.ollama.com/cli) |
| [ONNX Runtime Web](https://onnxruntime.ai/docs/get-started/with-javascript/web.html) | Browser inference for ONNX graphs | Bring your own compute | User-device compute | N/A | Operator and device compatibility |
| [WebLLM](https://webllm.mlc.ai/) | Browser language models | Bring your own compute | User-device compute | N/A | WebGPU support and model download size |
| [vLLM](https://www.vllm.ai/) | Server inference API for supported models | Bring your own compute | Your compute | N/A | Host and accelerator capacity. [Server docs](https://docs.vllm.ai/en/latest/serving/openai_compatible_server/) |

<details>
<summary>Notes and sources</summary>

Use a [static host](01-web-apps-and-apis.md#1-frontend) for browser demos. Try them on a second device to measure the initial download and check WebGPU or WASM support.

</details>

---

## Paid alternatives

Managed endpoints with no free tier.

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Hugging Face Inference Endpoints](https://huggingface.co/inference-endpoints) | Managed endpoint for your weights | Paid access | None on Free | Yes | [Compute rates vary by hardware](https://huggingface.co/docs/inference-endpoints/pricing) |
