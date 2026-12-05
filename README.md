# АЈ ХАК · VEZILKA deployment and publishing guide

Free and low-cost external providers that hackathon teams can use to put their project online and make it public.

Provider documentation checked **4 December 2026**. Confirm signup, eligibility, quotas and billing in your own account before you depend on a provider.

**Contents:** [Start here](#start-here-what-did-you-build) · [Web app quick start](01-web-apps-and-apis.md#quick-start) · [How to read the tables](#how-to-read-the-tables) · [Paid alternatives](#paid-alternatives)

---

## Start here: what did you build?

Each section has **Top picks** (up to five) and **More options**.

| You built… | Provider tables |
| --- | --- |
| **A web app (frontend, backend, database)** | [Quick start](01-web-apps-and-apis.md#quick-start) · [Frontend](01-web-apps-and-apis.md#1-frontend) · [Backend](01-web-apps-and-apis.md#2-backend) · [All-in-one platforms](01-web-apps-and-apis.md#3-all-in-one-platforms) |
| **An app running on your laptop, no deployment** | [Tunnel from your machine](01-web-apps-and-apis.md#5-alternative-tunnel-from-your-machine) |
| **Something paid with cloud or student credits** | [Cloud and student credits](01-web-apps-and-apis.md#appendix-cloud-and-student-credits) |
| **A database or cache** | [SQL](02-databases-and-storage.md#sql-and-relational-databases) · [NoSQL, key-value and analytics](02-databases-and-storage.md#document-key-value-and-analytics-stores) |
| **File uploads or media** | [Object storage, uploads and media](02-databases-and-storage.md#object-storage-uploads-and-media) |
| **A vector store** | [Managed](02-databases-and-storage.md#vector-search-managed-services) · [In your existing database](02-databases-and-storage.md#vector-search-in-a-database-you-already-use) · [Embedded or self-hosted](02-databases-and-storage.md#vector-search-embedded-or-self-hosted) |
| **A model** | [Weights](03-models.md#publish-downloadable-weights) · [Hosted inference](03-models.md#hosted-inference-demos) · [Browser and local](03-models.md#browser-and-local-runtimes) |
| **A dataset** | [ML hubs](04-datasets.md#ml-dataset-hubs) · [Research archives](04-datasets.md#research-data-archives) · [File downloads](04-datasets.md#file-downloads-and-simple-previews) · [SQL and APIs](04-datasets.md#query-and-api-access) |

---

## How to read the tables

Each provider name links to its official page.

| Column | What it tells you |
| --- | --- |
| **Provider** | The product, linked to its official page |
| **Supports** | What you can run or publish on it |
| **Access type** | How you pay: see [access types](#access-types) |
| **Included usage or credit** | How much you get for free, and for how long |
| **Card needed** | Whether signup needs a payment card: see [card labels](#card-labels) |
| **Main limit** | What stops or starts costing money first, such as idle sleep, expiring credit or a request cap |
| **Public URL** | Hosting tables only: the default address and whether it is name-based or random. It stays the same across redeploys |

### Access types

| Access type | What you get | Can it cost money? | Watch out for |
| --- | --- | --- | --- |
| **Free plan** | Access at $0 within the plan's limits | No | Usage stops at a cap. Idle apps may sleep or be removed |
| **Metered free quota** | A pay-per-use service with a free amount included | Yes, past the quota | Overages and related services bill once billing is enabled |
| **Limited trial** | Temporary access for a set time or usage amount | No, it ends | What happens to your app and data at expiry |
| **One-time credit** | A single balance, usually for new accounts | Depends on provider | Ends when spent or expired. Check whether service pauses or billing continues |
| **Monthly credit** | A balance that renews every month | Depends on provider | Whether service pauses or billing starts when it runs out |
| **Student offer** | A free plan or credit through an education program | Depends on offer | Academic verification, eligible services and duration |
| **Included with base plan** | A feature that uses another plan's limits (for example pgvector inside Postgres) | Same as the base plan | The base plan's storage and compute |
| **Bring your own compute** | Software you run on a laptop, in a browser or on a host you choose | Only the host | Hosting is a separate choice |
| **Check terms** | An allowance that depends on account, model or provider | Unclear | Confirm for your use case |
| **Paid access** | Requires paid usage or a subscription | Yes | Listed only under [paid alternatives](#paid-alternatives) |

### Card labels

| Label | Meaning |
| --- | --- |
| **No** | The listed offer works without a payment card |
| **Yes** | A card is required for billing setup or verification |
| **Varies** | Depends on your plan or signup path |
| **Check signup** | The provider's documentation doesn't say |
| **N/A** | No billing account involved |

---

## Paid alternatives

Options that need a paid plan are kept out of the main tables and listed at the end of their guide: [managed model endpoints](03-models.md#paid-alternatives).
