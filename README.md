# АЈ ХАК · VEZILKA deployment and publishing guide

Compare external providers by what they run or publish. The **Access type** column tells you how you pay. **Included usage or credit** tells you how much you get and for how long. Each provider name opens its official product page.

Start with **Top picks** in each category. These shortlists favor easy setup, useful free allowances, and coverage of common hackathon projects. Check **More options** for a specific runtime or requirement.

[Tier and billing key](#what-the-access-types-mean) · [Provider tables by category](#find-providers-by-category)

## Find providers by category

| Category | Provider tables |
| --- | --- |
| **Frontend and full-stack** | [Static sites](01-web-apps-and-apis.md#static-frontends) · [SSR and serverless](01-web-apps-and-apis.md#ssr-serverless-apis-and-managed-backends) |
| **Backend and jobs** | [Servers and containers](01-web-apps-and-apis.md#conventional-backends-and-containers) · [Background jobs and WebSockets](01-web-apps-and-apis.md#jobs-scheduled-workloads-and-websockets) |
| **VMs, student credits and live links** | [Cloud and credit offers](01-web-apps-and-apis.md#cloud-accounts-and-student-credits) · [Live-demo tunnels](01-web-apps-and-apis.md#live-demo-links-from-a-machine-you-control) |
| **Database and cache** | [SQL](02-databases-and-storage.md#sql-and-relational-databases) · [NoSQL, key-value and analytics](02-databases-and-storage.md#document-key-value-and-analytics-stores) |
| **File storage** | [Objects, uploads and media](02-databases-and-storage.md#object-storage-uploads-and-media) |
| **Vector search** | [Managed, embedded and self-hosted vector stores](02-databases-and-storage.md#vector-search-and-rag-indexes) |
| **AI agents and RAG** | [Demo hosts and agent runtimes](03-ai-agents-and-rag.md#public-demo-hosting-and-agent-runtimes) · [Retrieval and tools](03-ai-agents-and-rag.md#retrieval-and-agent-tools) |
| **AI inference** | [Model APIs](03-ai-agents-and-rag.md#hosted-inference-apis) · [Own-model hosting and GPU](03-ai-agents-and-rag.md#run-your-own-model) |
| **Model releases and demos** | [Weight registries](04-models.md#publish-downloadable-weights) · [Inference demos](04-models.md#let-judges-run-inference) · [Browser and local runners](04-models.md#browser-and-local-runtimes) |
| **Datasets** | [ML hubs](05-datasets.md#ml-dataset-hubs) · [Research archives](05-datasets.md#research-data-archives) · [Downloads](05-datasets.md#file-downloads-and-simple-previews) · [SQL and APIs](05-datasets.md#query-and-api-access) |
| **Notebooks and downloadable apps** | [Notebooks and dashboards](06-notebooks-and-reproducible-demos.md#notebooks-reports-and-dashboards) · [Releases, containers and app builds](06-notebooks-and-reproducible-demos.md#source-containers-and-downloadable-apps) |

Once the links are ready, use the [judge access checklist and submission template](07-judge-access-and-submission.md).

## What the access types mean

### Free plans, trials and credits

| Access type | What you get | What to check |
| --- | --- | --- |
| **Free plan** | Access at $0 within the plan’s limits. | Usage can stop at a cap. Idle apps may sleep or be removed. |
| **Metered free quota** | A service bills by usage and includes a free amount. | Overages or related services can cost money when billing is enabled. |
| **Limited trial** | Temporary access for a set time or a fixed amount of testing. | The offer ends at its expiry or usage limit. Check what happens to your app or data. |
| **One-time credit** | A single balance that offsets eligible charges, usually for new accounts. | It ends when spent or expired, whichever comes first. Check whether service pauses or billing continues. |
| **Monthly credit** | A balance that renews each month and offsets eligible charges. | Check whether service pauses or billing starts when the balance runs out. |
| **Student offer** | A free plan or credit available through an education program. | Check academic verification, eligible services, and how long the benefit lasts. |

For example, **Cloudflare R2** has a metered free quota, **Render Postgres** has a 30-day trial, and **Modal** has a monthly compute credit with billable overages. [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing/) · [Render free services](https://render.com/docs/free) · [Modal billing](https://modal.com/docs/guide/billing)

### Other access types

| Access type | What it means |
| --- | --- |
| **Included with base plan** | A feature uses the underlying plan’s limits and pricing. For example, pgvector uses the database’s storage and compute. |
| **Bring your own compute** | You run the software on a laptop, in a browser, or on a host you choose. Hosting can cost extra. |
| **Paid access** | The usual route requires paid usage or a paid subscription. See the [paid alternatives](#paid-alternatives). |
| **Check terms** | The allowance depends on the account, model, or provider. Confirm it for your use case. |

### Card needed

| Label | What it means |
| --- | --- |
| **No** | You can access the listed offer without a payment card. |
| **Yes** | A card is required for billing setup or verification. |
| **Varies** | The requirement depends on your plan or signup path. |
| **Check signup** | The provider’s documentation leaves the requirement unclear. |
| **N/A** | The tool uses no billing account. |

Use **Main limit** to check what happens when capacity runs out. Values such as **300 Netlify credits/month** are service-specific usage units. A **$200 signup credit** is a balance that pays eligible charges. [Netlify credit-based plans](https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/credit-based-pricing-plans/) · [Azure free account](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account)

## Example stacks teams can start with

| Project | Providers | Main check |
| --- | --- | --- |
| **Static frontend** | [Cloudflare Pages](https://pages.cloudflare.com/) or [GitHub Pages](https://pages.github.com/) | Check assets and deep links |
| **App with login and document data** | [Firebase Hosting](https://firebase.google.com/products/hosting), [Authentication](https://firebase.google.com/products/auth), [Firestore](https://firebase.google.com/products/firestore) | Use scoped [Firestore rules](https://firebase.google.com/docs/firestore/security/get-started) |
| **Frontend, Python API and Postgres** | [Cloudflare Pages](https://pages.cloudflare.com/), [Render](https://render.com/), [Neon](https://neon.com/) | Test Render after [idle sleep](https://render.com/docs/free) |
| **Next.js SSR and SQL** | [Vercel Hobby](https://vercel.com/docs/plans/hobby), [Supabase](https://supabase.com/) | Personal, non-commercial use. Scope [database access](https://supabase.com/docs/guides/database/postgres/row-level-security) |
| **Containers, database and jobs** | [Northflank Sandbox](https://northflank.com/pricing) | Free tier covers two services, two jobs, one database |
| **Python RAG** | [Streamlit Community Cloud](https://streamlit.io/cloud), local index, [inference API](03-ai-agents-and-rag.md#hosted-inference-apis) | Test cold start, quotas and citations |
| **JavaScript RAG** | [Workers](https://workers.cloudflare.com/), [Workers AI](https://developers.cloudflare.com/workers-ai/), [Vectorize](https://developers.cloudflare.com/vectorize/) | Check separate allowances for API, model and vectors |
| **Model or dataset release** | [Hugging Face Hub](https://huggingface.co/docs/hub/index) or [Zenodo](https://zenodo.org/) | Pin the version and include a runnable sample |

Provider documentation checked 4 December 2026. Confirm signup, eligibility, quotas, and any billing in your team’s account before committing to a stack.

## Paid alternatives

- [AI hosting, agent runtimes, and inference APIs](03-ai-agents-and-rag.md#paid-alternatives)
- [Managed model endpoints](04-models.md#paid-alternatives)
