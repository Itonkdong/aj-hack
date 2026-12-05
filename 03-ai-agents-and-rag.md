# AI agents, RAG, and interactive demos

Provider documentation checked **4 December 2026**. [Back to the guide](README.md) · [Tier and billing key](README.md#what-the-access-types-mean)

[Demo hosting and agents](#public-demo-hosting-and-agent-runtimes) · [Inference APIs](#hosted-inference-apis) · [Retrieval and tools](#retrieval-and-agent-tools) · [Run your own model](#run-your-own-model) · [Choose a route](#choose-a-route) · [Paid alternatives](#paid-alternatives)

## Public demo hosting and agent runtimes

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Streamlit Community Cloud](https://docs.streamlit.io/deploy/streamlit-community-cloud) | Python apps, chat, dashboards | Free plan | Hosted apps from GitHub | No | Sleeps after 12 hours idle |
| [Cloudflare Workers](https://developers.cloudflare.com/workers/) | JS/TS APIs, assets, agent runtimes | Free plan | 100,000 Worker requests/day | No | 10 ms CPU/request |
| [Dify Cloud](https://dify.ai/dify-cloud) | Chatbots, RAG web apps, APIs | Free plan | 200 message credits, 50 documents | Check signup | Provider quotas after included credits |
| [Hugging Face ZeroGPU Spaces](https://huggingface.co/docs/hub/spaces-zerogpu) | Gradio, shared GPU inference | Free plan | Two Spaces per eligible account | No | Two GPU minutes/day for anonymous visitors |
| [Cloudflare Workflows](https://developers.cloudflare.com/workflows/) | Durable jobs, retries, resumable steps | Free plan | 3,000 steps/day | No | 10 ms CPU/invocation |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Hugging Face Static Spaces](https://huggingface.co/docs/hub/spaces-sdks-static) | Static sites, browser inference | Free plan | Static hosting | No | Browser-side compute only |
| [Gradio share links](https://gradio.app/guides/sharing-your-app) | Public link to a local app | Free plan | Temporary tunnel | No | Host machine must stay running |
| [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/) | Stateful agents, sessions | Free plan | SQL-backed storage allowance | No | Storage and operation limits |
| [Dify self-hosted](https://github.com/langgenius/dify) | Workflow editor, RAG, API | Bring your own compute | Free software | N/A | Bring hosting and model access |
| [n8n Cloud](https://n8n.io/pricing/) | Hosted automations, AI workflows | Limited trial | Limited cloud trial | No | Trial expires |
| [n8n Community Edition](https://docs.n8n.io/deploy/host-n8n/) | Self-hosted automations, AI workflows | Bring your own compute | Free software | N/A | License conditions and hosting |
| [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/) | Managed agent runtime and tools | One-time credit | AWS Free Plan credits | Varies | Model, tool and runtime charges |

- **Streamlit.** A public app URL opens in a browser. Test wake-up time and memory with a signed-out session. [Sharing](https://docs.streamlit.io/deploy/streamlit-community-cloud/share-your-app) · [App lifecycle](https://docs.streamlit.io/deploy/streamlit-community-cloud/manage-your-app)
- **Hugging Face and Gradio.** Free ZeroGPU hosting requires a verified account older than 30 days in good standing. Free signed-in visitors have five GPU minutes/day. For a local Gradio share link, use the expiry printed by your running app. [ZeroGPU](https://huggingface.co/docs/hub/spaces-zerogpu) · [Share links](https://gradio.app/guides/understanding-gradio-share-links)
- **Cloudflare.** Workflows can wait for network calls or resume steps. Inference has a separate quota. Check the Durable Objects storage limits if the app keeps session state. [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) · [Durable Objects pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/) · [Workflows pricing](https://developers.cloudflare.com/workflows/reference/pricing/)
- **Dify and n8n.** Dify's message credits let you try supported models before switching to your own key. Keep the n8n editor private and check the license conditions if users supply credentials or consume its features as part of a product. The n8n Cloud trial excludes its public management API. [Dify pricing](https://dify.ai/pricing/dify-cloud) · [n8n trial](https://support.n8n.io/article/how-do-i-cancel-my-trial) · [n8n trial API](https://support.n8n.io/article/can-i-have-api-access-while-i-m-on-a-trial) · [n8n license](https://docs.n8n.io/n8n-community-license)
- **AgentCore.** Pair the deployment with a separate judge-facing UI. Check model costs, feature limits, and the metering for your compute type. [AWS Free Plan coverage](https://docs.aws.amazon.com/accounts/latest/reference/supported-services-sign-up-new.html) · [AgentCore pricing](https://aws.amazon.com/bedrock/agentcore/pricing/) · [Runtime quotas](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/bedrock-agentcore-limits.html)

For FastAPI, Chainlit, Django, or your own Docker app, compare the [web and API hosts](01-web-apps-and-apis.md). Check memory, connection timeouts, idle sleep, and background processing for your stack.

## Hosted inference APIs

### Recurring free or evaluation access

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) | Text, vision, speech, embeddings, reranking | Free plan | 10,000 Neurons/day | No | Usage varies by model |
| [GroqCloud](https://console.groq.com/) | Text, selected vision, transcription | Free plan | Model-specific quotas | No | Shared organization limits |
| [OpenRouter](https://openrouter.ai/collections/free-models/) | Text, selected multimodal models | Free plan | 20 requests/min, 50/day | No | Free model availability varies |
| [Gemini Developer API](https://aistudio.google.com/) | Text, vision, audio, embeddings, tools | Free plan | Select models within project quotas | No | Age, audience and region rules |
| [ElevenLabs](https://elevenlabs.io/pricing/api) | Speech, voice agents, transcription | Free plan | Monthly audio allowance | No | Non-commercial with attribution |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Firebase AI Logic](https://firebase.google.com/products/firebase-ai-logic) | Gemini proxy for web and mobile | Free plan | Developer API quota on Spark | No | Embeddings need a separate route |
| [Cohere](https://cohere.com/) | Text, embeddings, reranking | Limited trial | Limited evaluation key | Check signup | Evaluation use |

- **Cloudflare Workers AI.** Neurons measure model usage. The quota resets at midnight UTC. Some models require paid billing. [Pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/) · [Model catalog](https://developers.cloudflare.com/workers-ai/models/)
- **Gemini and Firebase.** Google lists North Macedonia. Gemini Developer API users must be 18 or older. Clients likely to be used by minors are excluded, and clients offered in the EEA, Switzerland, or the UK require Paid Services. Google may use unpaid prompts and responses in North Macedonia for product improvement and human review. Use public or synthetic inputs. Firebase AI Logic applies the same API terms. Use App Check and remember that linking Cloud Billing makes Developer API calls pay-as-you-go. [Markets](https://aistudio.google.com/docs/available-regions) · [API terms](https://aistudio.google.com/docs/terms) · [Models](https://ai.google.dev/gemini-api/docs/pricing) · [Quotas](https://ai.google.dev/gemini-api/docs/rate-limits) · [Firebase billing](https://firebase.google.com/docs/ai-logic/pricing?api=dev) · [Firebase capabilities](https://firebase.google.com/docs/ai-logic/faq-and-troubleshooting?api=dev) · [App Check](https://firebase.google.com/docs/ai-logic/get-started?platform=web)
- **Groq and OpenRouter.** Check GroqCloud's exact model quota in the account. A $10 OpenRouter credit purchase raises the free-route daily limit to 1,000 requests. Free routes have provider-specific data terms and vary in tool support. [Groq billing](https://console.groq.com/docs/billing-faqs) · [Groq limits](https://console.groq.com/docs/rate-limits) · [Groq models](https://console.groq.com/docs/models) · [OpenRouter pricing](https://openrouter.ai/pricing) · [OpenRouter privacy](https://openrouter.ai/privacy/)
- **Cohere and ElevenLabs.** Check Cohere's evaluation conditions for the judges' intended access. Test Macedonian with the exact ElevenLabs model you plan to use. [Cohere limits](https://docs.cohere.com/v2/docs/rate-limits) · [Cohere FAQs](https://docs.cohere.com/v2/docs/cohere-faqs) · [ElevenLabs free use terms](https://elevenlabs.io/docs/overview/administration/billing)

### Trial credits and conditional offers

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Azure for Students](https://azure.microsoft.com/en-us/free/students) | Eligible Azure AI services | Student offer | $100 for up to 12 months | No | Verify model and subscription eligibility |
| [Amazon Bedrock](https://aws.amazon.com/bedrock/) | Text, embeddings, reranking, multimedia | One-time credit | $100 signup, up to $100 earned | Varies | Six months or credits exhausted |
| [Gemini Enterprise Agent Platform Express](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/express-mode/overview) | Selected hosted Gemini models | Limited trial | Up to 90 days | No | No dedicated Gemini Live models |
| [Deepgram](https://deepgram.com/) | Speech recognition, synthesis, voice agents | One-time credit | $200 promotional credit | No | Telephony may cost extra |
| [Replicate](https://replicate.com/collections/try-for-free) | Image, audio, video and other models | Limited trial | Selected model runs | No | Other models may require prepaid funds |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Cerebras Inference](https://www.cerebras.ai/inference) | Text, selected multimodal models | One-time credit | $5 for 30 days | Yes | Verified payment method |
| [NVIDIA NIM API Catalog](https://build.nvidia.com/) | Hosted model APIs, downloadable runtimes | One-time credit | Developer trial credits | Check signup | Grant and model limits vary |
| [AssemblyAI](https://www.assemblyai.com/) | Prerecorded and streaming speech-to-text | One-time credit | Up to $50 audio processing | No | Speech features only |
| [Azure free account](https://azure.microsoft.com/en-us/free) | Foundry IQ, eligible Azure AI services | One-time credit | $200 for 30 days | Yes | Verify model, region and credit coverage |

- **Cerebras, NVIDIA and Replicate.** The Cerebras trial ends when credits expire or run out. Check NVIDIA's grant and model license in your account. Exercise the exact Replicate API route before sharing it. Custom Cog deployments have separate pricing. [Cerebras trial](https://inference-docs.cerebras.ai/support/rate-limits) · [NVIDIA developer offer](https://developer.nvidia.com/blog/?p=86238) · [Replicate billing](https://replicate.com/docs/topics/billing/)
- **Deepgram and AssemblyAI.** Verify language support with a short sample. Deepgram's telephony transport and app hosting are separate. [Deepgram pricing](https://deepgram.com/pricing) · [Deepgram voice example](https://developers.deepgram.com/docs/outbound-telephony-agent) · [AssemblyAI trial](https://support.assemblyai.com/articles/5370767329-can-i-sign-up-for-free)
- **AWS and Azure.** Most new AWS signups can proceed without a card, with possible identity verification. Bedrock model access varies by region, and Marketplace permissions and charges can apply. For Azure, verify the specific model on the chosen subscription, particularly student and Marketplace offers. [AWS Free Tier](https://aws.amazon.com/free/free-tier-faqs/) · [Bedrock model access](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html) · [Azure trial walkthrough](https://learn.microsoft.com/en-us/azure/search/search-try-for-free)
- **Google Cloud.** Express mode has its own signup. The standard $300 Welcome credit excludes the Gemini Developer API and managed partner-model APIs. It also excludes the Gemini platform, formerly Vertex AI, for signups or upgrades from 16 November 2026. [Express mode](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/express-mode/overview) · [Cloud trial exclusions](https://docs.cloud.google.com/free/docs/free-cloud-features) · [Developer API billing](https://firebase.google.com/docs/ai-logic/pricing?api=dev)

## Retrieval and agent tools

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Cloudflare AI Search](https://developers.cloudflare.com/ai-search/) | Managed retrieval, embeddings, reranking | Free plan | 1,000 semantic and 1,000 full-text queries/month | No | Generation uses separate model quota |
| [Sentence Transformers](https://www.sbert.net/) | Local embeddings and reranking | Bring your own compute | Free software | N/A | Bring compatible weights and hardware |
| [Tavily](https://www.tavily.com/) | Web search, extraction, crawling | Free plan | 1,000 API credits/month | No | Advanced search uses more credits |
| [FAISS](https://github.com/facebookresearch/faiss) | Local vector indexing and search | Bring your own compute | Free software | N/A | Fits host memory and storage |
| [Gemini File Search](https://aistudio.google.com/docs/file-search) | Managed indexing, RAG, grounding metadata | Included with base plan | Free with eligible Developer API models | Varies | Embedding and retrieved-token rates vary |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [AgentCore Web Search](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-agentcore-free-web-search-queries/) | Managed agent web search | Metered free quota | 5,000 queries/month | Varies | Supported AWS regions |

- **Managed document search.** Cloudflare AI Search billing started 1 December 2026. The free tier has ingestion and storage limits, and generation or optional query rewriting can consume the selected model service quota. With Gemini File Search, confirm indexing and retrieved-token pricing for the selected model and account. [Cloudflare limits](https://developers.cloudflare.com/ai-search/platform/limits-pricing/) · [Cloudflare billing date](https://developers.cloudflare.com/changelog/post/2026-11-02-billing-postponed-default-sync-interval/) · [Gemini tool pricing](https://ai.google.dev/gemini-api/docs/pricing#pricing-for-tools)
- **Web tools.** Tavily basic search uses one credit and advanced search uses two. AgentCore runtime costs remain separate from the web search allowance. [Tavily credit usage](https://docs.tavily.com/documentation/api-credits) · [AgentCore pricing](https://aws.amazon.com/bedrock/agentcore/pricing/)

Precompute embeddings for a small fixed corpus. Keep the index in memory or use one of the [vector stores](02-databases-and-storage.md). Reuse the embedding model for queries and show retrieved sources with each answer. [Sentence Transformers quickstart](https://www.sbert.net/docs/quickstart.html)

## Run your own model

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Transformers.js](https://huggingface.co/docs/transformers.js/en/index) | Browser text, embeddings, audio, vision | Bring your own compute | Free library, visitor compute | N/A | Compatible weights and browser memory |
| [Ollama](https://docs.ollama.com/quickstart) | Local model serving | Bring your own compute | Free local runtime | N/A | Bring hardware and model weights |
| [Kaggle Notebooks](https://www.kaggle.com/docs/notebooks) | Reproducible accelerator notebooks | Free plan | Limited accelerator time | No | Session and account limits |
| [WebLLM](https://webllm.mlc.ai/) | Browser LLM inference | Bring your own compute | Free library, visitor compute | N/A | WebGPU required |
| [Modal](https://modal.com/) | GPU endpoints, batch jobs | Monthly credit | $30/month Starter compute | Yes | Overage billed |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Local quantized model inference | Bring your own compute | Free local runtime | N/A | Compatible weights and hardware |
| [Google Colab](https://developers.google.com/colab) | GPU/TPU notebooks | Free plan | Limited, variable runtime | No | Session limits and web-service restrictions |
| [Paperspace Gradient](https://docs.digitalocean.com/products/paperspace/notebooks/) | Accelerator notebooks | Free plan | Limited free machines | Check signup | Free machines in private workspaces |

- **Browser and local runtimes.** Test first-load model download and memory on a judge-like machine. Pin weights and include sample inputs and expected outputs. If your team computer serves the demo, keep the model server behind an authenticated app or scoped proxy. [Transformers.js pipelines](https://huggingface.co/docs/transformers.js/en/pipelines) · [WebLLM setup](https://webllm.mlc.ai/docs/user/get_started.html)
- **Modal.** Test scale-to-zero cold starts and check which storage and compute costs count against the monthly credit. [Modal pricing](https://modal.com/pricing) · [Modal billing](https://modal.com/docs/guide/billing) · [Modal web endpoints](https://modal.com/docs/guide/webhooks)
- **Notebooks.** Save outputs and model artifacts separately. Session expiry and GPU availability vary. For a public standalone web app, use one of the [demo hosts](#public-demo-hosting-and-agent-runtimes). [Colab limits](https://research.google.com/colaboratory/faq.html) · [Kaggle GPU](https://www.kaggle.com/page/GPU-tips-and-tricks) · [Paperspace machine types](https://docs.digitalocean.com/products/paperspace/machines/details/machine-types/)

## Choose a route

- **Python chatbot, classifier, or document Q&A.** Use Streamlit with approved sample data and a prebuilt index or managed store. Share the public app and a sample task.
- **JavaScript agent or RAG.** Use Workers for app logic, Workers AI for inference, and AI Search, Vectorize, or a prebuilt index for retrieval. If runs take minutes, use a durable workflow that returns a job ID and lets the UI poll or stream progress.
- **No-code chatbot.** Use Dify Cloud for a small preview, or host Dify or n8n with a public UI or scoped workflow endpoint.
- **Small custom model.** Use Transformers.js or WebLLM for a static browser demo. Use Ollama or llama.cpp for a reproducible local runner.
- **Custom model that needs server GPUs.** Use eligible ZeroGPU for short Gradio calls, or use a GPU host with billing and a credit budget. Share the app or endpoint and the model artifact.

## Keep the judging flow usable

- Freeze a small public or synthetic corpus. Store the index durably or rebuild it from a pinned artifact. Show citations and document dates.
- Bound each agent run by steps, time, and output tokens. Apply a guest allowance and offer a saved example when capacity runs out.
- Keep vendor keys and administrative endpoints behind the backend. Give external integrations a sandbox or read-only workspace and require confirmation for actions with side effects.
- Try the exact judge URL from a signed-out browser after the app has gone idle. Test Macedonian text and verify expected results, citations, uploads, and audio as applicable. Share a short saved run alongside the live link.

[Web and API hosting](01-web-apps-and-apis.md) · [Database and vector-store options](02-databases-and-storage.md) · [Publishing models](04-models.md) · [Reproducible demos](06-notebooks-and-reproducible-demos.md) · [Judge access and submission](07-judge-access-and-submission.md)

## Paid alternatives

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Hugging Face Gradio Spaces](https://huggingface.co/docs/hub/spaces-sdks-gradio) | Gradio on dedicated compute | Paid access | CPU Basic included on paid plan | Yes | New dedicated Space requires qualifying plan |
| [Hugging Face Docker Spaces](https://huggingface.co/docs/hub/spaces-sdks-docker) | Containers, custom runtimes | Paid access | CPU Basic included on paid plan | Yes | New dedicated Space requires qualifying plan |
| [LangSmith Deployment](https://docs.langchain.com/langsmith/deploy-overview) | Managed LangGraph agent API | Paid access | One Small Agent Server on Plus | Yes | Paid Plus required for included server |
| [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers/index) | Model inference API router | Paid access | Included on eligible paid plans | Yes | Free accounts need purchased credits |
| [Mistral API](https://docs.mistral.ai/admin/billing-usage) | Text, embeddings, agents | Paid access | Qualifying paid plans include usage | Yes | Free mode covers Vibe usage |
| [OpenAI API](https://platform.openai.com/docs/overview) | Text, vision, audio, agents | Paid access | Account grants where available | Yes | Prepaid purchase starts at $5 |
| [Anthropic Claude API](https://platform.claude.com/docs/en/home) | Text, vision, agents | Paid access | Credits on eligible paid Claude plans | Yes | Plan-specific credit coverage |

Dedicated Hugging Face Spaces require personal PRO or an organization Team or Enterprise plan to create. The default disk is ephemeral. LangSmith deployment has separate model costs. [Spaces and hardware](https://huggingface.co/docs/hub/spaces-overview) · [LangSmith pricing](https://www.langchain.com/pricing)

[Hugging Face billing](https://huggingface.co/docs/inference-providers/pricing) · [Mistral subscriptions](https://docs.mistral.ai/admin/billing-usage/subscriptions) · [Mistral Education discount](https://help.mistral.ai/en/articles/698530-i-m-a-student-or-a-teacher-am-i-eligible-for-a-discount) · [OpenAI prepaid billing](https://help.openai.com/en/articles/8264644-setting-up-and-managing-prepaid-api-billing) · [Claude plan credit terms](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-and-team-plans)
