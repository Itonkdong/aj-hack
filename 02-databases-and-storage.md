# Databases, file storage, and vector search

[Guide home](README.md) · [Tier and billing key](README.md#what-the-access-types-mean) · [SQL](#sql-and-relational-databases) · [Document and key-value](#document-key-value-and-analytics-stores) · [Files and media](#object-storage-uploads-and-media) · [Vector search](#vector-search-and-rag-indexes) · [Funding](#credits-and-review-access)

Provider documentation checked **4 December 2026**.

## SQL and relational databases

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Supabase Postgres](https://supabase.com/pricing) | Postgres, Auth, API, pgvector | Free plan | 500 MB/project, 2 active projects | No | [Pauses after low activity](https://supabase.com/docs/guides/platform/free-project-pausing) |
| [Neon Postgres](https://neon.com/pricing) | Postgres, pooling, branching | Free plan | 1 GB/project, 100 compute-unit hours/month | No | Scales to zero, 5 GB transfer/month/project |
| [Cloudflare D1](https://developers.cloudflare.com/d1/platform/pricing/) | SQLite SQL for Workers or Pages Functions | Free plan | 10 databases, 500 MB each, 5 GB total | No | 5M rows read, 100K written/day |
| [Turso Cloud](https://turso.tech/pricing) | SQLite-compatible SQL and vectors | Free plan | 100 databases, 5 GB total | No | Monthly read and write caps |
| [Aiven for PostgreSQL](https://aiven.io/docs/products/postgresql/concepts/pg-free-tier) | Managed Postgres and pgvector | Free plan | 1 GB disk, 1 GB RAM | No | One per service type, may power off idle |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Nhost Starter](https://nhost.io/pricing) | Postgres, GraphQL, Auth, files | Free plan | 1 GB DB, 1 GB files, 5 GB egress | Check signup | One active project |
| [Render Postgres](https://render.com/docs/free#free-postgres) | Managed Postgres | Limited trial | 1 GB for 30 days | No | 14 days to upgrade after expiry |
| [Koyeb Postgres](https://www.koyeb.com/docs/databases) | Managed Postgres | Free plan | 1 GB, five active hours | Yes | [Verification hold](https://www.koyeb.com/docs/faqs/pricing) |
| [Railway database templates](https://docs.railway.com/databases/postgresql) | Postgres, MySQL, MongoDB, Redis | Monthly credit | $5 usage/month, 0.5 GB volume/service | No | Compute and volume share credit |
| [Fly.io Managed Postgres Developer](https://docs.fly.io/about/pricing) | Managed Postgres | Monthly credit | $5/month shared, DB costs $4/month | Yes | Exhaustion triggers full-month billing |
| [CockroachDB Cloud Standard](https://www.cockroachlabs.com/pricing/) | Distributed SQL, PostgreSQL wire protocol | One-time credit | $400 for 30 days | No | Pauses at expiry, 30-day recovery |
| [Amazon RDS](https://aws.amazon.com/rds/) | Managed Postgres, MySQL and other engines | One-time credit | Shared AWS credit | Varies | Eligible engine and instance |
| [Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-offer?view=azuresql) | SQL Server, T-SQL | Metered free quota | 100K vCore-seconds/month, 32 GB storage | Varies | 10 per subscription, optional auto-pause |
| [Azure Database for PostgreSQL](https://azure.microsoft.com/en-us/products/postgresql/) | Managed PostgreSQL, pgvector | Limited trial | 750 B1MS hours and 32 GB/month, 12 months | Varies | Eligible Flexible Server SKU |
| [Azure Database for MySQL](https://azure.microsoft.com/en-us/products/mysql/) | Managed MySQL | Limited trial | 750 B1MS hours and 32 GB/month, 12 months | Varies | Eligible Flexible Server SKU |
| [Google Cloud SQL](https://docs.cloud.google.com/sql/docs/postgres/free-trial-instance) | Managed Postgres or MySQL | Limited trial | Eligible instance for 30 days | Yes | Some network transfer and final backup billed |
| [Firebase SQL Connect](https://firebase.google.com/products/sql-connect) | Postgres and client SDKs | Limited trial | First default Cloud SQL instance, three months | Yes | Eligible Cloud SQL instance on Blaze |
| [Google Spanner](https://docs.cloud.google.com/spanner/docs/free-trial-instance) | Distributed GoogleSQL or PostgreSQL dialect | Limited trial | Up to 10 GB for 90 days | Yes | Google Cloud billing account |
| [Oracle Autonomous AI Database](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) | Oracle SQL | Free plan | Two instances, roughly 20 GB each | Yes | Home region availability and idle reclamation |
| [DigitalOcean Managed Databases](https://www.digitalocean.com/pricing/managed-databases) | Managed databases | One-time credit | $5 signup credit for 90 days | Yes | Credit may run out before trial ends |
| [SQLite](https://sqlite.org/whentouse.html) | Single-file relational database | Bring your own compute | Software | N/A | Durable disk for shared writes |
| [DuckDB](https://duckdb.org/docs/stable/) | In-process analytical SQL | Bring your own compute | Software | N/A | Best with a bundled read-only dataset |
| [PocketBase](https://pocketbase.io/docs/going-to-production/) | SQLite, Auth, files, REST API | Bring your own compute | Software | N/A | Persist the app’s data directory |
| [PostgreSQL](https://www.postgresql.org/) | Relational database server | Bring your own compute | Software | N/A | Persist database data and backups |
| [MariaDB](https://mariadb.org/) | Relational database server | Bring your own compute | Software | N/A | Maintain the server and durable disk |
| [MySQL Community](https://dev.mysql.com/downloads/mysql/) | Relational database server | Bring your own compute | Software | N/A | Maintain the server and durable disk |

- **Neon** also caps storage at 20 GB across projects. Compute or transfer exhaustion suspends compute until the next reset. **D1** counts scanned rows, so indexed queries can reduce usage. [Neon limits](https://neon.com/pricing) · [D1 limits](https://developers.cloudflare.com/d1/platform/limits/)
- **Railway** publishes the credit on its pricing page. Check the balance in your dashboard. **Fly.io** bills the entire month from the first cent when the $5 allowance runs out. The Developer database includes up to 5 GB. The one-time no-card credit is $1 for seven days. [Railway pricing](https://railway.com/pricing) · [Fly.io billing triggers](https://docs.fly.io/about/free-plan)
- **Azure SQL Database** includes 32 GB of backup storage as well. Azure for Students Starter is excluded. The PostgreSQL and MySQL Flexible Server offers also include 32 GB of backup storage. [Azure SQL eligibility](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-tier-faq?view=azuresql) · [Azure for Students](https://azure.microsoft.com/en-us/free/students/)
- **Firebase SQL Connect** has a separate Cloud SQL trial for its first default instance. [Firebase pricing](https://firebase.google.com/pricing)

## Document, key-value, and analytics stores

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Firebase Cloud Firestore](https://firebase.google.com/docs/firestore/pricing) | Document DB, client SDKs | Free plan | 1 GiB, 50K reads/day | No | Spark, 20K writes and 20K deletes/day |
| [MongoDB Atlas Free](https://www.mongodb.com/pricing) | Documents and vector search | Free plan | 512 MB shared cluster | No | [Pauses after 30 days idle](https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/) |
| [Upstash Redis](https://upstash.com/pricing/redis) | Cache, sessions, rate limits | Free plan | 256 MB, 500K commands/month | No | Stops commands at the monthly cap |
| [Firebase Realtime Database](https://firebase.google.com/docs/database/usage/billing) | Live JSON synchronization | Free plan | 1 GB stored, 10 GB downloads/month | No | 100 concurrent connections on Spark |
| [Google BigQuery Sandbox](https://docs.cloud.google.com/bigquery/docs/sandbox) | Analytical SQL | Free plan | 10 GiB stored, 1 TiB processed/month | No | Tables, views and partitions expire after 60 days |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Couchbase Capella Operational](https://docs.couchbase.com/cloud/get-started/create-account.html) | JSON, SQL++, mobile sync | Free plan | One small cluster | No | Off after 72h idle, deleted after 30 days |
| [IBM Cloudant Lite](https://cloud.ibm.com/docs/Cloudant?topic=Cloudant-ibm-cloud-public) | CouchDB-compatible documents | Free plan | One instance, 1 GB | Check signup | Writes stop at storage cap |
| [Appwrite Cloud](https://appwrite.io/pricing) | Database, Auth and file storage | Free plan | 2 GB storage | Check signup | [Pauses after 7 days inactive](https://appwrite.io/changelog/entry/2026-02-20-1) |
| [Redis Cloud Essentials](https://redis.io/docs/latest/operate/rc/databases/create-database/create-free-database/) | Managed Redis | Free plan | 30 MB | No | Small RAM budget |
| [Aiven for Valkey](https://aiven.io/docs/products/valkey/concepts/valkey-free-tier) | Redis-compatible cache | Free plan | 1 GB RAM | No | Available regions and client features vary |
| [Render Key Value](https://render.com/docs/free#free-key-value) | Redis-compatible cache | Free plan | One instance per workspace | No | Restarts erase its data |
| [Cloudflare Workers KV](https://developers.cloudflare.com/kv/platform/limits/) | Mostly-read key-value data | Free plan | Workers Free quota | No | Eventual consistency |
| [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/platform/pricing/) | Per-room state, SQLite-backed objects | Free plan | Workers Free quota | No | Check SQLite-backed request and storage caps |
| [Amazon DynamoDB](https://aws.amazon.com/dynamodb/pricing/) | Document and key-value DB | Metered free quota | 25 GB, 25 provisioned read/write units each | Varies | Standard table class, extras metered |
| [Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/free-tier) | NoSQL, optional vectors | Metered free quota | 1,000 RU/s, 25 GB | Varies | Opt in on creation, one per subscription |
| [IBM/DataStax Astra DB Serverless](https://docs.datastax.com/en/astra-db-serverless/administration/subscription-plans.html) | Cassandra NoSQL, vector Data API | Monthly credit | Monthly credit | Check signup | Suspends when monthly grant runs out |
| [MongoDB Community](https://www.mongodb.com/try/download/community) | Document database server | Bring your own compute | Software | N/A | Run on a VM with persistent storage |
| [Valkey](https://valkey.io/) | Redis-compatible cache and key-value data | Bring your own compute | Software | N/A | Configure persistence for durable data |

- The first payment method on an **Upstash** account moves existing free Redis, Vector, and Blob resources to paid plans. [Upstash billing behavior](https://upstash.com/docs/redis/howto/upgrade-database)
- **Firestore** Spark includes one free database per project. Backups and point-in-time recovery require billing. Apply Security Rules if a browser or mobile client reads data directly. [Firestore limits](https://firebase.google.com/docs/firestore/pricing) · [Firebase Security Rules](https://firebase.google.com/docs/rules)

## Object storage, uploads and media

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Supabase Storage](https://supabase.com/docs/guides/storage) | Uploads, public and private buckets | Free plan | 1 GB files | No | Separate egress cap |
| [Cloudflare R2 Standard](https://developers.cloudflare.com/r2/pricing/) | S3-compatible storage | Metered free quota | 10 GB-month, 1M Class A, 10M Class B operations | Yes | Paid overages, direct internet egress free |
| [Backblaze B2](https://www.backblaze.com/cloud-storage) | S3-compatible storage | Metered free quota | 10 GB, egress 3× average storage | No | Repeated downloads can exhaust egress |
| [Cloudinary](https://cloudinary.com/pricing) | Image/video storage and transformation | Free plan | 25 monthly credits | No | Storage, delivery and transforms share credits |
| [Upstash Blob](https://upstash.com/pricing/blob) | Object storage and downloads | Free plan | 1 GB, 10 GB egress/month | No | Hard egress and operation caps |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Neon Object Storage](https://neon.com/blog/building-neon-object-storage) | S3-style project storage | Free plan | 5 GB/project | No | Shares project’s 5 GB/month transfer |
| [Vercel Blob](https://vercel.com/docs/vercel-blob/usage-and-pricing) | App files, private or public | Free plan | 1 GB on Hobby | No | Hobby eligibility and transfer caps |
| [Appwrite Storage](https://appwrite.io/docs/products/storage) | App files and access policies | Free plan | Shared Appwrite Storage allowance | Check signup | Files unavailable when project pauses |
| [Google Cloud Storage](https://cloud.google.com/storage/pricing) | Cloud object storage | Metered free quota | 5 GB-month Standard in eligible US regions | Yes | Operations and transfers metered |
| [Cloud Storage for Firebase](https://firebase.google.com/docs/storage) | App uploads, Firebase rules | Metered free quota | Eligible GCS bucket allowance | Yes | [Blaze required, including default buckets](https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024) |
| [Amazon S3](https://aws.amazon.com/s3/pricing/) | Object storage and downloads | One-time credit | Shared AWS credit for eligible use | Varies | Storage, requests and transfers metered |
| [Azure Blob Storage](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/) | Object storage | Limited trial | 5 GB/month, 20K reads, 10K writes | Varies | Hot LRS block blobs, 12 months |
| [Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction) | Managed file shares | Limited trial | 5 GB/month for 12 months | Varies | Eligible new-account offer |
| [Oracle Cloud Object Storage](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) | Object storage | Free plan | 20 GB | Yes | Request limits and home region |
| [Uploadcare](https://uploadcare.com/pricing/) | Upload widgets, file and media CDN | Free plan | Free plan after trial | No | Operation, storage, bandwidth and use restrictions |
| [Mux Video](https://www.mux.com/pricing) | On-demand video processing and streaming | Free plan | 10 videos, 100K delivery minutes/month | No | Plan media limits apply |
| [SeaweedFS](https://github.com/seaweedfs/seaweedfs) | S3-compatible file and object storage | Bring your own compute | Software | N/A | Supply a server, disk, and network |

Use public buckets for intentionally public files and private buckets for signed downloads. Check expiry on signed links and whether judges can open them. An immutable file can live on a [static host](01-web-apps-and-apis.md) or a [versioned repository](05-datasets.md). For downloadable artifacts, see [Models](04-models.md) and [Datasets](05-datasets.md). [Bucket access model](https://supabase.com/docs/guides/storage/buckets/fundamentals) · [R2 public buckets](https://developers.cloudflare.com/r2/buckets/public-buckets/)

## Vector search and RAG indexes

### Managed vector and hybrid search

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Qdrant Cloud](https://qdrant.tech/documentation/cloud/create-cluster/) | Dense, sparse, filtered search | Free plan | 1 GB RAM, 4 GB disk | No | Suspends at 7 days idle, deletes at 4 weeks |
| [Pinecone Starter](https://www.pinecone.io/pricing/) | Managed vector search | Free plan | 2 GB, 2M write and 1M read units/month | No | AWS us-east-1 |
| [Weaviate Cloud Free](https://docs.weaviate.io/cloud/manage-clusters/create) | Dense and hybrid search | Free plan | 100K objects, 10 GB disk, one collection | No | Suspends after 7 idle days, deletes after 30 days |
| [Cloudflare Vectorize](https://developers.cloudflare.com/vectorize/platform/pricing/) | Managed vector search for Workers | Free plan | 5M stored, 30M queried dimensions/month | No | Dimensions determine index capacity |
| [Upstash Vector](https://upstash.com/pricing/vector) | HTTP vector search | Free plan | 10K queries/day, 1 GB data | No | 1,536 dimensions/vector, 200M dimensions total |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Zilliz Cloud Free](https://docs.zilliz.com/docs/free-trials) | Managed Milvus | Free plan | 5 GB, 2.5M vector CUs/month, 5 collections | No | [Suspends at 7 days idle](https://docs.zilliz.com/docs/faq-cluster) |
| [Supabase Storage Vector Buckets](https://supabase.com/docs/guides/storage/vector/introduction) | Managed vector buckets | Free plan | Public alpha with [fair use](https://supabase.com/blog/vector-buckets) | No | Alpha API and terms can change |
| [Aiven for OpenSearch](https://aiven.io/free-opensearch) | Keyword and k-NN vector search | Free plan | 20 GB storage, 4 GB RAM | No | Free service availability |
| [Chroma Cloud](https://docs.trychroma.com/cloud/pricing) | Managed retrieval | One-time credit | $5 for new users | Check signup | Processing and embedding can consume credit |
| [Typesense Cloud](https://cloud-help.typesense.org/article/how-does-the-free-tier-work) | Typo-tolerant keyword and hybrid search | Limited trial | 720 hours, 10 GB bandwidth once | Check signup | Paid usage can start after allowance |
| [Azure AI Search Free](https://learn.microsoft.com/en-us/azure/search/search-try-for-free) | Managed hybrid search | Free plan | 50 MB on Dedicated Free tier | Varies | Index caps, embedding can cost extra |
| [Amazon S3 Vectors](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-getting-started.html) | Managed vector buckets | One-time credit | Eligible AWS credit | Varies | Writes, queries and storage metered |
| [Pinecone Standard](https://www.pinecone.io/pricing/) | Managed vector search | One-time credit | Separate provider trial credit | Check signup | Paid plan after trial |
| [Zilliz Cloud paid cluster trial](https://docs.zilliz.com/docs/free-trials) | Managed Milvus Serverless or Dedicated | One-time credit | Provider trial credits | Varies | Different terms from regular Free clusters |

### Reuse a database you already run

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Supabase pgvector](https://supabase.com/docs/guides/database/extensions/pgvector) | SQL filters and vector indexes | Included with base plan | Free Postgres plan quota | No | Indexes count toward DB storage |
| [Neon pgvector](https://neon.com/docs/extensions/pgvector) | SQL filters and vector indexes | Included with base plan | Free Postgres plan quota | No | Shares Postgres compute and storage |
| [MongoDB Atlas Vector Search](https://www.mongodb.com/docs/vector-search/) | JSON documents and vector indexing | Included with base plan | Atlas Free cluster | No | Free cluster and index quotas |
| [Firestore vector search](https://firebase.google.com/docs/firestore/vector-search) | Nearest-neighbor document search | Included with base plan | Firestore Spark quota | No | Index-entry reads consume quota |
| [Turso vector search](https://turso.tech/blog/one-postgres-a-database-per-user-or-both) | SQLite-compatible vector queries | Included with base plan | Free Turso quota or local runtime | No | Shares app data quota |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Aiven pgvector](https://aiven.io/docs/products/postgresql/howto/use-pgvector) | SQL filters and vector indexes | Included with base plan | Free Postgres plan quota | No | One free instance per service type |
| [Amazon RDS PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Concepts.General.FeatureSupport.Extensions.html) | PostgreSQL vector extension | Included with base plan | Eligible RDS credit | Varies | Check extension version |
| [Google Cloud SQL for PostgreSQL](https://docs.cloud.google.com/sql/docs/release-notes) | PostgreSQL vector extension | Included with base plan | Eligible DB trial | Yes | Check extension version |
| [Azure Cosmos DB for NoSQL](https://learn.microsoft.com/en-us/azure/cosmos-db/vector-search) | JSON with vector indexes | Included with base plan | Eligible Cosmos DB quota | Varies | Confirm index type and SKU |
| [Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/multi-model-features?view=azuresql-db) | Vector types and functions in SQL | Metered free quota | Eligible Azure SQL quota | Varies | Confirm index type and SKU |
| [Azure Database for PostgreSQL](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/vector-search) | PostgreSQL with pgvector | Limited trial | Eligible Flexible Server quota | Varies | Confirm extension and SKU |
| [Redis Cloud vector search](https://redis.io/faq/doc/28x16buszr/can-i-use-redis-as-a-vector-database) | In-memory vector search | Included with base plan | 30 MB on Free Redis Cloud | No | Dataset and index must fit RAM |

### Embedded or self-hosted

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Chroma](https://github.com/chroma-core/chroma) | Local or server vector retrieval | Bring your own compute | Software | N/A | Persistent disk for live updates |
| [FAISS](https://github.com/facebookresearch/faiss) | In-process dense vector search | Bring your own compute | Software | N/A | Save index and document metadata together |
| [pgvector](https://github.com/pgvector/pgvector) | SQL filters, exact and approximate search | Bring your own compute | PostgreSQL extension | N/A | Supply a persistent PostgreSQL database |
| [LanceDB Embedded](https://www.lancedb.com/lp/lancedb-oss-vs-pylance) | In-process vector retrieval | Bring your own compute | Software | N/A | Bundle the index or attach a disk |
| [Qdrant](https://qdrant.tech/documentation/install/) | Vector database server | Bring your own compute | Software | N/A | Provide memory and persistent storage |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [DuckDB VSS](https://duckdb.org/docs/2.0/core_extensions/vss) | Local SQL vector queries | Bring your own compute | Software | N/A | HNSW persistence is experimental |
| [Weaviate](https://docs.weaviate.io/deploy/installation-guides/docker-installation) | Vector and hybrid search server | Bring your own compute | Software | N/A | Provide memory and persistent storage |
| [Milvus](https://milvus.io/docs/install_standalone-docker.md) | Vector database server | Bring your own compute | Software | N/A | Provide memory and persistent storage |
| [OpenSearch](https://docs.opensearch.org/latest/install-and-configure/install-opensearch/docker/) | Keyword and vector search server | Bring your own compute | Software | N/A | Provide memory and persistent storage |
| [Typesense](https://typesense.org/docs/guide/install-typesense.html) | Keyword and hybrid search server | Bring your own compute | Software | N/A | Provide memory and persistent storage |

A static index can ship with the app. An index that accepts updates needs persistence and a rebuild route. Quotas vary with embedding dimensions, metadata and index type. Inference and embedding quotas are separate. [AI agents and RAG](03-ai-agents-and-rag.md) · [App hosting](01-web-apps-and-apis.md)

## Credits and review access

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Azure for Students](https://azure.microsoft.com/en-us/free/students/) | Eligible Azure services | Student offer | $100 for 12 months | No | Education eligibility and verification |
| [AWS Free Tier](https://aws.amazon.com/free/free-tier-faqs/) | Eligible AWS services | One-time credit | $100 at signup, up to another $100 | Varies | Six months or credit exhaustion |
| [Google Cloud Free Program](https://docs.cloud.google.com/free/docs/free-cloud-features) | Eligible Google Cloud services | One-time credit | $300 for 90 days | Yes | New customer and service eligibility |
| [Appwrite Education](https://appwrite.io/education) | Appwrite Cloud | Student offer | Six months via the GitHub Pack | Check signup | Verified GitHub Student Developer Pack |
| [MongoDB Atlas student offer](https://www.mongodb.com/students) | MongoDB Atlas | Student offer | $50 in Atlas credits | Check signup | Verified GitHub Student Developer Pack |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Azure Free Account](https://azure.microsoft.com/en-us/free/free-account-faq) | Eligible Azure services | One-time credit | $200 for 30 days | Yes | New customer eligibility |
| [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/faq/) | Eligible OCI services | One-time credit | $300 for up to 30 days | Yes | Eligible signup and resources |
| [DigitalOcean signup credit](https://docs.digitalocean.com/platform/billing/signup-credit/) | Eligible DigitalOcean products | One-time credit | $5 for 90 days | Yes | Remaining balance may cover part of a service |

- AWS’s newer signup usually needs no payment method, though verification can request one. Advanced signup requires one. Azure lists North Macedonia as a USD billing market. Student approval is a separate eligibility check. [Advanced AWS signup](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html) · [AWS service eligibility](https://docs.aws.amazon.com/accounts/latest/reference/supported-services-sign-up-new.html) · [Azure billing markets](https://learn.microsoft.com/en-us/azure/cost-management-billing/microsoft-customer-agreement/microsoft-customer-agreement-faq)
- Share the **app or demo URL**. Keep database and storage credentials server-side. For direct browser access, apply the platform’s client permissions. [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security) · [Firebase Security Rules](https://firebase.google.com/docs/rules)
- Keep a seed script, dump or index rebuild path. Test a cold start and confirm that credit, project activity, and access links cover the review window. [Judge access and submission](07-judge-access-and-submission.md)
