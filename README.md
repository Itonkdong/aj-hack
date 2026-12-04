# АЈ ХАК · VEZILKA deployment and publishing guide

Choose what judges should open first, then choose where each part of your project will run or be published. A team can submit a live app alongside a versioned model, dataset, or notebook. Start with the simplest route that lets a judge try a representative scenario.

**Event** · 12–13 December 2026, Skopje. The organizer lists indicative access to VEZILKA models, data and GPU infrastructure and says final resource terms will be announced on Discord. Check the event Discord for submission and review instructions and for permission to redistribute any event-provided assets. [Official VEZILKA event page](https://vezilka.ai/hackathon/)

**Research** · Provider documentation checked 4 December 2026. The guides cover common and specialist options with a recurring free allowance, a trial or credit route, or software that runs on equipment you already have. Availability can depend on country, verification, account age, and product. Confirm the exact plan and service in your team's account before relying on it.

## Find the guide for your output

| We built | Start here | Give judges |
| --- | --- | --- |
| Static website, full-stack app, backend API, or background worker | [Web apps and APIs](01-web-apps-and-apis.md) | Public HTTPS URL, one test scenario, and source release |
| Project that needs SQL, NoSQL, cache, file storage, or vector search | [Databases and storage](02-databases-and-storage.md) | App or read-only preview, with seed data where useful |
| Chatbot, agent, document Q&A, RAG, or inference UI | [AI agents and RAG](03-ai-agents-and-rag.md) | Demo URL, sample prompt or file, and expected result |
| Trained, fine-tuned, quantized, or packaged model | [Models](04-models.md) | Model card, exact release, and a way to run inference |
| Dataset, annotations, benchmark, or corpus | [Datasets](05-datasets.md) | Dataset card, preview, and versioned download |
| Notebook, research dashboard, desktop or mobile build, or local demo | [Reproducible demos](06-notebooks-and-reproducible-demos.md) | Saved outputs, runnable link, or installable release |

Finish with the [judge access checklist and submission template](07-judge-access-and-submission.md).

## Example stacks teams can start with

| If you need | Combine | Check before committing |
| --- | --- | --- |
| **Static frontend** | Cloudflare Pages for an HTML or React build. GitHub Pages is another route for suitable static projects. | Deploy the built files and open the published URL signed out. [Cloudflare Pages limits](https://developers.cloudflare.com/pages/platform/limits/) · [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages) |
| **Web app with login and document data** | Firebase Hosting, Firebase Authentication with a supported no-cost method, and Cloud Firestore under Spark. | Scope data access with Firestore Security Rules. If you need App Hosting, Cloud Functions or Cloud Storage for Firebase, check the Blaze billing requirements before adding them. [Firebase pricing](https://firebase.google.com/pricing) · [Firestore rules](https://firebase.google.com/docs/firestore/security/get-started) |
| **Frontend, Python API and PostgreSQL** | Cloudflare Pages, a Render free web service, and Neon Free PostgreSQL. | Test Render’s cold start and keep persistent data in Neon. Render's free PostgreSQL expires after 30 days if you choose it instead. [Render free services](https://render.com/docs/free) · [Neon plans](https://neon.com/pricing) |
| **Next.js with server-rendered pages and SQL** | Vercel Hobby for an eligible personal, non-commercial project, with Supabase for Postgres and optional Auth. | Check Hobby eligibility and test the SSR route. Use scoped data access if the browser connects to Supabase directly. [Vercel Hobby](https://vercel.com/docs/plans/hobby) · [Supabase pricing](https://supabase.com/pricing) · [Row-level security](https://supabase.com/docs/guides/database/postgres/row-level-security) |
| **UI, API, database and jobs on one platform** | Northflank Sandbox for a small container stack, database and jobs. | The free Sandbox lists two services, one database and two jobs running on Northflank Cloud. Check the resource sizes before deploying. [Northflank Sandbox](https://northflank.com/pricing) |
| **Python RAG on a small corpus** | Streamlit Community Cloud, an approved sample corpus with a prebuilt local vector index, and a permitted inference provider. Add managed vector search if the corpus needs updates. | Test hibernation, API quotas, and the model’s terms. Include Macedonian sample questions and test the document citations. [AI and RAG options](03-ai-agents-and-rag.md) · [Vector stores](02-databases-and-storage.md#vector-search-and-rag-indexes) |
| **JavaScript RAG with a managed vector store** | Cloudflare Workers with static assets, Workers AI for supported embedding and generation models, and Vectorize for retrieval. | Check all three services’ quotas and model eligibility. Keep a small, approved set of documents and precompute embeddings when practical. [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) · [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/) · [Vectorize pricing](https://developers.cloudflare.com/vectorize/platform/pricing/) |
| **Custom model or dataset** | Hugging Face model or dataset repo, plus a public demo, notebook, or saved evaluation. Use Zenodo if a DOI and archival record matter. | Publish a pinned version and provide a small sample reviewers can run or browse. [Hugging Face Hub](https://huggingface.co/docs/hub/index) · [Zenodo publishing](https://help.zenodo.org/docs/get-started/quickstart/) |

## Pick a funding route

| Route | What to check |
| --- | --- |
| **Recurring free allowance without a card** | Start here when the project fits. Verify signup requirements, quota resets, inactivity handling and what a judge sees after the quota is exhausted. |
| **Free allowance with billing enabled** | Check for automatic overage or separate charges for storage, downloads, builds, and API calls. Use hard usage caps when the provider has them. |
| **New-account trial or credit** | Verify expiry, included services and regions, whether a payment method is required, and account behavior when credits run out. AWS, Google Cloud, and Azure options are listed in [web and API hosting](01-web-apps-and-apis.md), with service-specific restrictions in the relevant guides. |
| **Student-only or event access** | Azure for Students offers eligible verified students $100 over 12 months without a card. The GitHub Student Developer Pack has its own education verification and partner conditions. Use an offer only after approval and check that it covers your service. [Azure for Students](https://azure.microsoft.com/en-us/free/students) · [GitHub Education eligibility](https://docs.github.com/en/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student) · [Current Pack offers](https://education.github.com/pack) |
| **Team hardware or a judge’s device** | Run locally, publish a browser-based demo, or use a temporary tunnel for a staffed session. Include a reproducible release or saved result so review can continue after the session. [Reproducible demos](06-notebooks-and-reproducible-demos.md) |

If a provider leaves card requirements or local signup eligibility unclear, confirm them before building on it. A free CPU web host, a public Hugging Face model repository, and a hosted inference API each have their own limits. Budget for the whole path a judge uses.
