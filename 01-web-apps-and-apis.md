# Web apps, backends and APIs

[Deployment guide](README.md) · [Tier and billing key](README.md#what-the-access-types-mean) · [Databases and storage](02-databases-and-storage.md) · [Judge access and submission](07-judge-access-and-submission.md)

[Static frontends](#static-frontends) · [SSR and APIs](#ssr-serverless-apis-and-managed-backends) · [Backends and containers](#conventional-backends-and-containers) · [Jobs and WebSockets](#jobs-scheduled-workloads-and-websockets) · [Cloud and student credits](#cloud-accounts-and-student-credits) · [Live-demo links](#live-demo-links-from-a-machine-you-control) · [Choose a deployment](#choose-by-what-your-code-needs)

Provider documentation checked **4 December 2026**.

## Static frontends

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Cloudflare Pages](https://pages.cloudflare.com/) | Static sites, Git or upload | Free plan | 500 builds/month | No | 20,000 files/site, 25 MiB/asset |
| [GitHub Pages](https://pages.github.com/) | Static sites from GitHub | Free plan | 1 GB site, soft 100 GB/month transfer | No | Public GitHub Free repository |
| [Netlify](https://www.netlify.com/platform/) | Static sites, Git or drag-and-drop | Free plan | 300 credits/month | No | Publish explicitly. All projects pause at cap |
| [Vercel Hobby](https://vercel.com/docs/plans/hobby) | Static sites, personal Git or CLI | Free plan | Hobby usage caps | No | Personal, non-commercial use |
| [Firebase Hosting](https://firebase.google.com/products/hosting) | Static sites on Spark | Free plan | 10 GB storage and 10 GB/month transfer | No | Transfer cap can disable site |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Cloudflare Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) | Static assets and Worker routes | Free plan | Unmetered static requests | No | Worker invocations have separate quotas |
| [GitLab Pages](https://docs.gitlab.com/user/project/pages/) | Static sites from GitLab CI | Free plan | 400 hosted runner minutes/month | Varies | Set visibility to Everyone |
| [Render Static Sites](https://render.com/docs/static-sites) | Static sites from Git | Free plan | Included build minutes and outbound transfer | No | Overage can suspend or bill |
| [Azure Static Web Apps](https://azure.microsoft.com/en-us/products/app-service/static/) | Static sites with optional managed HTTP API | Free plan | 100 GB/month per subscription | Varies | Azure subscription required |
| [AWS Amplify Hosting](https://aws.amazon.com/amplify/hosting/) | Static sites and supported SSR | Free plan | 100 GB transfer and 1M CDN requests/month | Varies | Delivery pauses at cap |
| [DigitalOcean App Platform](https://www.digitalocean.com/products/app-platform) | Static-only Git deployments | Metered free quota | 3 apps, 1 GiB outbound/app | Yes | Extra transfer or server components billed |
| [Amazon CloudFront](https://aws.amazon.com/cloudfront/) | HTTPS with an S3 origin | Free plan | Free flat-rate plan with S3 credits | Varies | Check origin charges and limits |
| [Surge](https://surge.sh/) | Static upload from CLI | Free plan | Hosting and basic SSL | No | Basic SSL on Surge subdomain |
| [Neocities](https://neocities.org/) | Static uploads, browser editor | Free plan | Small personal static sites | No | Static files only |
| [Bolt](https://bolt.new/) | Publish an app-builder project | Free plan | `bolt.host` subdomain | No | Site pauses at hosting cap |
| [Lovable](https://lovable.dev/) | Publish an app-builder project | Free plan | Public `lovable.app` site | No | Backend and AI usage have separate allowances |
| [Replit](https://replit.com/) | Publish an editor project | Free plan | One published Starter project | Check signup | Share the published snapshot URL |

- **Cloudflare Pages and Workers** allow prebuilt uploads and provide `pages.dev` or `workers.dev` addresses. Pages Functions count toward Workers quotas. [Pages limits](https://developers.cloudflare.com/pages/platform/limits/) · [Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/) · [Pages Functions billing](https://developers.cloudflare.com/pages/functions/pricing/) · [Workers Static Assets billing](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/)
- **GitHub and GitLab Pages** serve static content. Set the base path for GitHub project sites under `/repository/`. GitLab’s hosted runners can require account verification. [GitHub limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) · [GitLab Pages visibility](https://docs.gitlab.com/user/project/pages/pages_access_control/) · [GitLab compute minutes](https://docs.gitlab.com/ci/pipelines/compute_minutes/)
- **Netlify, Vercel and Firebase** each provide a production subdomain. Netlify shares credits across deploys, requests and compute. Vercel Hobby excludes organization-owned Git repositories from its Git integration. Firebase Spark can disable service until the next month when it exhausts transfer. [Netlify deploy methods](https://docs.netlify.com/deploy/create-deploys/) · [Netlify pricing and visibility](https://www.netlify.com/pricing/) · [Vercel limits](https://vercel.com/docs/limits) · [Firebase Hosting quotas](https://firebase.google.com/docs/hosting/usage-quotas-pricing)
- **Render, Azure, AWS and DigitalOcean** meter usage beyond the site’s build. Check workspace bandwidth on Render, subscription eligibility on Azure, any attached AWS products separately, and outbound charges on DigitalOcean. [Render free limits](https://render.com/docs/free) · [Azure quotas](https://learn.microsoft.com/en-us/azure/static-web-apps/quotas) · [Amplify pricing](https://aws.amazon.com/amplify/pricing/) · [CloudFront flat-rate plans](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html) · [DigitalOcean pricing](https://docs.digitalocean.com/products/app-platform/details/pricing/)
- **Surge, Neocities and the app builders** provide a hosted URL. Verify the published version opens signed out, particularly if Replit or Lovable also has an editor preview. [Surge pricing](https://surge.sh/pricing) · [Neocities hosting](https://neocities.org/about) · [Bolt hosting](https://support.bolt.new/bolt-cloud/hosting) · [Lovable publishing](https://docs.lovable.dev/features/publish) · [Lovable pricing](https://lovable.dev/pricing) · [Replit publishing](https://docs.replit.com/learn/projects-and-artifacts/replit-deployments)

## SSR, serverless APIs and managed backends

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Vercel Functions](https://vercel.com/docs/functions) | Next.js SSR, JS or Python APIs | Free plan | Hobby function quotas | No | Personal use. Per-invocation time caps |
| [Cloudflare Workers](https://workers.cloudflare.com/) | JS/TS APIs, SSR via adapters | Free plan | 100,000 requests/day | No | 10 ms CPU/invocation, 128 MB RAM |
| [Netlify Functions](https://docs.netlify.com/build/functions/overview/) | SSR, JS/TS APIs, webhooks | Free plan | 300 shared credits/month | No | Compute shares credits with site traffic |
| [Supabase Edge Functions](https://supabase.com/edge-functions) | Deno/TS APIs, Supabase Auth and data | Free plan | 500,000 invocations/billing cycle | No | 150 s wall clock. Host frontend separately |
| [Firebase Spark](https://firebase.google.com/pricing) | Hosting, Firestore and Auth SDKs | Free plan | Product-specific Spark quotas | No | App Hosting and Cloud Functions require Blaze |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Netlify Edge Functions](https://docs.netlify.com/build/edge-functions/overview/) | Edge request handlers and routing | Free plan | 300 shared credits/month | No | Edge runtime and compute limits |
| [Cloudflare Pages Functions](https://developers.cloudflare.com/pages/functions/) | Server-side routes alongside Pages | Free plan | Shared Workers allowance | No | Workers runtime and quotas apply |
| [Appwrite Sites](https://appwrite.io/products/sites) | Static or supported SSR frontend | Free plan | Project quotas | No | Free builds capped at 15 minutes |
| [Appwrite Functions](https://appwrite.io/products/functions) | APIs and events with Appwrite services | Free plan | Two functions on Free | No | Project and execution quotas apply |
| [Firebase App Hosting](https://firebase.google.com/products/app-hosting) | Managed SSR with supported frameworks | Metered free quota | Blaze no-cost allowances | Yes | Linked billing. Overages can bill |
| [Cloud Functions for Firebase](https://firebase.google.com/products/functions) | HTTP APIs and Firebase event handlers | Metered free quota | Blaze no-cost usage quotas | Yes | Linked billing. Other services billed separately |
| [AWS Lambda](https://aws.amazon.com/lambda/) | Request-driven APIs and event handlers | Metered free quota | 1M requests/month plus compute grant | Varies | Connected services have separate pricing |
| [Amazon API Gateway](https://aws.amazon.com/api-gateway/) | HTTP API in front of Lambda | Metered free quota | API-specific grant or AWS credits | Varies | Lambda, logging and transfer have separate pricing |
| [AWS Amplify Hosting](https://aws.amazon.com/amplify/hosting/) | Static or SSR frontend plus Amplify backend | Free plan | 5 vCPU-hours and 400 GB-hours/month | Varies | Build or backend compute pauses at cap |
| [Azure Static Web Apps APIs](https://learn.microsoft.com/en-us/azure/static-web-apps/apis-overview) | HTTP functions attached to the site | Free plan | Managed API on Free plan | Varies | HTTP only. Azure subscription required |
| [Azure Functions](https://azure.microsoft.com/en-us/products/functions/) | HTTP and event-driven functions | Metered free quota | Grant depends on hosting plan | Varies | Storage and other resources can bill |
| [Deno Deploy](https://deno.com/deploy) | JS/TS APIs and supported SSR | Free plan | 1M requests and 20 GiB egress/month | Check signup | Scheduled shutdown in April 2027 |

- **Vercel, Netlify and Cloudflare** publish framework and function limits. Cloudflare supports Next.js through OpenNext. Standard Docker images use the separate paid Cloudflare Containers product. [Vercel function limits](https://vercel.com/docs/functions/limitations) · [Netlify function usage](https://docs.netlify.com/build/functions/usage-and-billing/) · [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) · [OpenNext](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/) · [Cloudflare Containers pricing](https://developers.cloudflare.com/containers/platform/pricing/)
- **Supabase and Appwrite** pair functions with hosted data and authentication. Supabase Free can pause after one week of inactivity and also has a function CPU cap. Appwrite publishes a separate education offer for verified students. [Supabase invocations](https://supabase.com/docs/guides/platform/manage-your-usage/edge-function-invocations) · [Runtime limits](https://supabase.com/docs/guides/functions/limits) · [Free plan](https://supabase.com/pricing) · [Appwrite pricing](https://appwrite.io/pricing) · [Function cap](https://appwrite.io/changelog/entry/2026-01-08) · [Site builds](https://appwrite.io/docs/products/sites/develop) · [Student offers](https://education.github.com/pack)
- **Firebase App Hosting and Functions** use a Blaze project, even inside no-cost allowances. Static Firebase Hosting can route dynamic requests to Functions or Cloud Run. [Firebase plan comparison](https://firebase.google.com/pricing) · [App Hosting costs](https://firebase.google.com/docs/app-hosting/costs) · [Functions and Cloud Run integration](https://firebase.google.com/docs/hosting/serverless-overview)
- **AWS and Azure** price gateways, functions and storage separately. A Lambda Function URL can provide a direct HTTPS endpoint. Amplify’s backend compute and storage have separate allowances. [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/) · [Function URLs](https://docs.aws.amazon.com/lambda/latest/dg/lambda-urls.html) · [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/) · [Amplify allowances](https://aws.amazon.com/amplify/pricing/) · [Amplify SSR](https://docs.aws.amazon.com/amplify/latest/userguide/server-side-rendering-amplify.html) · [Azure Functions pricing](https://azure.microsoft.com/en-us/pricing/details/functions/)
- **Deno Deploy** publishes the current quotas and scheduled shutdown in its documentation. [Pricing](https://deno.com/deploy/pricing) · [Shutdown notice](https://docs.deno.com/deploy/index)

## Conventional backends and containers

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Render Web Services](https://render.com/docs/web-services) | Git/Docker servers, WebSockets | Free plan | 750 instance hours/workspace/month | No | Sleeps after 15 minutes idle |
| [Northflank Sandbox](https://northflank.com/pricing) | Always-on Git/Docker, jobs, database | Free plan | $20/month, two services, two jobs, one database | No | Keep resources on Northflank Cloud for allowance |
| [Railway Free](https://docs.railway.com/pricing/free-plan) | Git/Docker services and databases | Monthly credit | $5/month | No | Idle sleep. Three services, 512 MB each |
| [Google Cloud Run](https://cloud.google.com/run) | Stateless HTTP containers, WebSockets | Metered free quota | 2M requests/month on request-based billing | Varies | Build, egress and persistent instances can bill |
| [PythonAnywhere](https://www.pythonanywhere.com/) | Small Flask or Django web app | Free plan | One worker, 512 MiB disk | No | One-month inactivity expiry, restricted outbound internet |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Railway trial](https://docs.railway.com/pricing/free-plan#trial) | Git/Docker services and databases | One-time credit | $5 for 30 days | No | Services stop at expiry or exhaustion. Switch plans and redeploy |
| [Koyeb](https://www.koyeb.com/) | Git/Docker service | Free plan | One instance, 512 MB RAM, 0.1 vCPU | Yes | Sleeps after one hour. $29 card hold |
| [Fly.io Free with card](https://docs.fly.io/about/free-plan) | Small VMs, containers, managed Postgres | Monthly credit | $5/month | Yes | $5 exhaustion triggers full-month billing |
| [Fly.io Free without card](https://docs.fly.io/about/free-plan) | Small VMs and containers | One-time credit | $1 for 7 days | No | Service stops at expiry or credit exhaustion |
| [InfinityFree](https://www.infinityfree.com/) | Shared PHP and MySQL hosting | Free plan | PHP, MySQL, subdomain and SSL | No | Check API and background workload restrictions |
| [Google App Engine Standard](https://cloud.google.com/appengine) | Managed web runtime via `app.yaml` | Metered free quota | 28 F1 instance-hours/day/project | Varies | Other shapes and scaling can change cost |
| [Azure Container Apps](https://azure.microsoft.com/en-us/products/container-apps/) | HTTP containers, event scaling, jobs | Metered free quota | 2M requests/month plus compute grant | Varies | Consumption quotas. Azure subscription required |
| [Azure App Service](https://azure.microsoft.com/en-us/products/app-service/) | Managed Linux web app on F1 | Free plan | 60 CPU minutes/day on F1 | Varies | Shared CPU. Azure subscription required |
| [IBM Cloud Code Engine](https://www.ibm.com/products/code-engine) | Containers, functions, batch jobs | Metered free quota | Monthly CPU, memory and request allowances | Yes | Pay-As-You-Go bills beyond allowances |
| [Scaleway Serverless Containers](https://www.scaleway.com/en/serverless-containers/) | EU-hosted containers | Metered free quota | Monthly serverless resource allowances | Yes | Minimum scale and egress can bill |
| [Scaleway Serverless Functions](https://www.scaleway.com/en/serverless-functions/) | EU-hosted functions | Metered free quota | 1M requests/month plus compute grants | Yes | Pay-as-you-go overages |
| [Heroku](https://www.heroku.com/) | Buildpacks, dynos, workers, Postgres | Student offer | $13/month for 24 months | Check signup | Verification and add-on cost apply |
| [Amazon Lightsail](https://aws.amazon.com/lightsail/) | VM or managed container | One-time credit | Eligible AWS Free Tier credits | Varies | Verify plan and account eligibility |
| [AWS Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/) | Managed deployment onto AWS infrastructure | One-time credit | Eligible AWS Free Tier credits | Varies | Underlying compute, storage and traffic bill |
| [Amazon ECS Express Mode](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/express-service-overview.html) | Managed Fargate web container | One-time credit | Eligible AWS Free Tier credits | Varies | Compute, load balancing and registry can bill |

- **Render, Railway and Northflank.** Render cold starts can take about a minute, its service filesystem is ephemeral, and free Postgres expires after 30 days. Railway’s initial $5 trial lasts up to 30 days. On expiry, switch to Free and redeploy. The ongoing $5 allowance covers compute, storage and egress. Northflank can bill via an external cloud account if you use that infrastructure. [Render free limits](https://render.com/docs/free) · [Railway Free plan](https://docs.railway.com/pricing/free-plan) · [Railway pricing](https://railway.com/pricing) · [Northflank signup](https://northflank.com/blog/how-to-deploy-vibe-coded-v0-apps-to-production)
- **Koyeb, Fly.io and PythonAnywhere.** Koyeb Free runs in Frankfurt or Washington, D.C., and signup may preselect a paid plan. Fly.io Free is for a single-member personal organization. Using the full $5 automatically upgrades the account and bills from the first cent. New PythonAnywhere Free accounts exclude bundled MySQL and the scheduled task. [Koyeb instances](https://www.koyeb.com/docs/reference/instances) · [Koyeb billing](https://www.koyeb.com/docs/faqs/pricing) · [Fly.io Free](https://docs.fly.io/about/free-plan) · [Fly.io prices](https://docs.fly.io/about/pricing) · [PythonAnywhere Free](https://help.pythonanywhere.com/pages/FreeAccountsFeatures)
- **Google Cloud, Azure, IBM and Scaleway.** Allow unauthenticated access explicitly on Cloud Run when appropriate. Azure Container Apps Consumption also includes 180,000 vCPU-seconds and 360,000 GiB-seconds each month. IBM meters HTTP calls, memory and CPU separately. Scaleway containers and functions have distinct grants. [Cloud Run pricing](https://cloud.google.com/run/pricing) · [Public Cloud Run](https://docs.cloud.google.com/run/docs/authenticating/public) · [App Engine pricing](https://cloud.google.com/appengine/pricing) · [Azure Container Apps pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/) · [App Service F1](https://azure.microsoft.com/en-us/pricing/details/app-service/linux/) · [IBM pricing](https://cloud.ibm.com/docs/codeengine?topic=codeengine-pricing) · [IBM signup](https://cloud.ibm.com/docs/overview?topic=overview-tutorial-try-for-free) · [Scaleway grants](https://www.scaleway.com/en/pricing/serverless/) · [Container billing](https://www.scaleway.com/en/docs/serverless-containers/faq/)
- **Heroku and AWS.** Verify the total cost of Heroku dynos and add-ons against the student grant. Lightsail directs new customers to AWS Free Tier credits. [Heroku for Students](https://www.heroku.com/students/) · [Verification](https://devcenter.heroku.com/articles/account-verification) · [Heroku pricing](https://www.heroku.com/pricing/) · [Lightsail billing](https://docs.aws.amazon.com/en-us/lightsail/latest/userguide/amazon-lightsail-frequently-asked-questions-faq-billing-and-account-management.html) · [AWS container options](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-container-service.html)

## Jobs, scheduled workloads and WebSockets

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Northflank Jobs](https://northflank.com/create-trigger-and-schedule-jobs-and-cron-jobs) | Scheduled, manual and container jobs | Free plan | Two jobs in Sandbox | No | Shared $20/month resource allowance |
| [Netlify Background Functions](https://docs.netlify.com/build/functions/background-functions/) | Asynchronous work after HTTP request | Free plan | 300 shared credits/month | No | Up to 15 minutes/job |
| [Cloudflare Workflows](https://developers.cloudflare.com/workflows/) | Multi-step asynchronous jobs | Free plan | 3,000 steps/day | No | Shared Workers request and CPU quotas |
| [Cloudflare Queues](https://developers.cloudflare.com/queues/) | Message queues for background jobs | Free plan | 10,000 operations/day | No | Free message retention is 24 hours |
| [Google Cloud Run Jobs](https://cloud.google.com/run/docs/create-jobs) | Run-to-completion container tasks | Metered free quota | Job CPU and memory allowances | Varies | Job billing differs from HTTP requests |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Azure Container Apps Jobs](https://learn.microsoft.com/en-us/azure/container-apps/jobs) | Scheduled, manual and event-driven jobs | Metered free quota | Consumption compute grant | Varies | Compute usage counts against subscription |
| [Amazon EventBridge Scheduler](https://aws.amazon.com/eventbridge/scheduler/) | Scheduled targets such as Lambda | Metered free quota | Scheduler free tier | Varies | Target runs are billed separately |
| [Scaleway Serverless Jobs](https://www.scaleway.com/en/serverless-jobs/) | Run-to-completion container tasks | Metered free quota | 200k vCPU-s and 400k GB-s/month | Yes | Job duration and resource size drive cost |

For continuous polling, a long-lived connection or custom networking, use an always-on service or VM from the preceding section. Test streaming and retries on the public URL. An open Cloud Run WebSocket can keep resources billable, and Render counts incoming WebSocket messages as activity. For batch work, let judges see a persisted job result in the app or a linked artifact. [Netlify Background Functions](https://docs.netlify.com/build/functions/background-functions/) · [Cloudflare Queues limits](https://developers.cloudflare.com/queues/platform/limits/) · [Cloudflare Workflows pricing](https://developers.cloudflare.com/workflows/reference/pricing/) · [Cloud Run job pricing](https://cloud.google.com/run/pricing) · [Cloud Run WebSockets](https://docs.cloud.google.com/run/docs/triggering/websockets) · [Render WebSockets](https://render.com/docs/websocket) · [EventBridge pricing](https://aws.amazon.com/eventbridge/pricing/) · [Scaleway pricing](https://www.scaleway.com/en/pricing/serverless/)

## Cloud accounts and student credits

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Azure for Students](https://azure.microsoft.com/en-us/free/students/) | Eligible Azure apps, containers and VMs | Student offer | $100 for 12 months | No | Verified full-time student, age 18+ |
| [AWS Free Tier](https://aws.amazon.com/free/) | EC2, serverless and eligible managed services | One-time credit | $100 at signup, up to $100 extra | Varies | Free plan closes at exhaustion or 6 months |
| [Google Cloud trial](https://cloud.google.com/free) | Eligible Google Cloud services | One-time credit | $300 for 90 days | Yes | Paid billing needed after trial for continued use |
| [GitHub Student Developer Pack](https://education.github.com/pack) | Partner hosting and platform offers | Student offer | Partner-specific plans and credits | Varies | Academic verification and partner terms |
| [Oracle Cloud Always Free](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) | Self-managed VM, storage and databases | Free plan | Arm VMs share 2 OCPUs and 12 GB RAM | Yes | Home-region capacity. Idle VMs can be reclaimed |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Azure for Students Starter](https://azure.microsoft.com/en-ca/pricing/offers/ms-azr-0144p/) | Selected Azure web and developer services | Student offer | Limited free services | No | Narrower catalog and student eligibility |
| [Azure free account](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account) | Azure cloud services and VMs | One-time credit | $200 for 30 days | Yes | Explicit upgrade required for continued use |
| [Google Cloud Free Tier](https://docs.cloud.google.com/free/docs/free-cloud-features) | Cloud Run, Compute Engine and other services | Metered free quota | Service-specific recurring quotas | Yes | Billing account needed. Check services, regions and overages |
| [Google Cloud education credits](https://cloud.google.com/edu/faculty) | Eligible cloud products through a course | Student offer | Up to $50/student through faculty | Varies | Faculty applies and shares redemption link |
| [Oracle Cloud trial](https://www.oracle.com/cloud/free/) | Eligible Oracle Cloud services | One-time credit | $300 for up to 30 days | Yes | Convert or move trial resources before expiry |
| [DigitalOcean](https://www.digitalocean.com/) | Droplets and paid App Platform | One-time credit | $5 for 90 days | Yes | Usage can bill after credits |
| [Akamai Cloud](https://www.akamai.com/lp/free-credit-100) | Linode VMs for containers and APIs | One-time credit | $100 for 60 days | Yes | Running resources can bill after expiry |
| [Vultr Cloud Compute](https://docs.vultr.com/product-overviews/cloud-compute) | Cloud VM for a self-managed app | One-time credit | Promo varies, up to 30 days | Yes | Verify offer, size and region |

- **AWS** usually asks for no payment method on its newer signup path, with exceptions for identity verification. This path preselects a region and supports a limited catalog. AWS Educate separately offers no-card learning and temporary labs. [Free Tier FAQ](https://aws.amazon.com/free/free-tier-faqs/) · [Signup options](https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html) · [Supported services](https://docs.aws.amazon.com/accounts/latest/reference/supported-services-sign-up-new.html) · [AWS Educate](https://aws.amazon.com/education/awseducate/)
- **Azure** lists North Macedonia in its Students Starter availability table under “Macedonia (FYRO).” The separate $100 offer applies to full-time students at eligible degree-granting institutions. [Students eligibility](https://azure.microsoft.com/en-us/pricing/offers/ms-azr-0170p/) · [Starter availability](https://azure.microsoft.com/en-ca/pricing/offers/ms-azr-0144p/)
- **Google Cloud and Oracle Cloud.** Google’s free Compute Engine `e2-micro` runs in eligible US regions. External IP, network and disk costs can differ. Cloud Run offers a separate spend cap, while alerts-only budgets notify the team. Oracle also offers up to two small AMD VMs and 200 GB of block storage subject to limits. [Google Free Tier](https://docs.cloud.google.com/free/docs/free-cloud-features) · [Trial verification](https://cloud.google.com/signup-faqs) · [Cloud Run caps](https://docs.cloud.google.com/run/docs/configuring/billing-settings) · [Redeem education credits](https://docs.cloud.google.com/billing/docs/how-to/edu-grants) · [OCI Free Tier](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier.htm) · [OCI Always Free limits](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)
- **DigitalOcean, Vultr and GitHub Education.** DigitalOcean’s former $200 GitHub student offer ended in 2026. Check the current partner list for Heroku and Appwrite. Vultr promo terms depend on the offer displayed at signup. [DigitalOcean signup credit](https://docs.digitalocean.com/platform/billing/signup-credit/) · [GitHub student eligibility](https://docs.github.com/en/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student) · [Current pack and offer changes](https://github.com/github-education-resources/Student-Developer-Pack-Current-Partners-FAQ/blob/main/SDP-changelog.md) · [Vultr signup](https://docs.vultr.com/platform/create-an-account) · [Vultr promo eligibility](https://docs.vultr.com/support/platform/billing/how-can-i-add-a-promotional-code)
- **University VM.** A university VM can host a Docker Compose app if the team has authorized access. Confirm HTTPS and judge connectivity, and check storage, public IP, logging, registry access and egress limits.

## Live-demo links from a machine you control

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Cloudflare Quick Tunnel](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) | Temporary public HTTPS from localhost | Free plan | 200 requests in flight | No | Random URL changes. SSE unavailable |
| [ngrok](https://ngrok.com/) | Public HTTPS tunnel | Free plan | 1 GB outbound and 20,000 HTTP requests/month | No | Browser warning page and live origin dependency |
| [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) | Stable public hostname for local origin | Free plan | Public tunnel using your existing domain | No | Cloudflare DNS and always-online origin |
| [Tailscale Funnel](https://tailscale.com/docs/features/tailscale-funnel) | Public `ts.net` HTTPS for local service | Free plan | Available on all plans | No | Host stays online. Ports and rates limited |
| [GitHub Codespaces](https://github.com/features/codespaces) | Public forwarded port for short demo | Metered free quota | Personal compute and storage quota | No | Typically 30-minute idle timeout |

Keep the origin online while judges use the link. A named Cloudflare Tunnel needs a domain you already control. A Quick Tunnel ends with its process. Codespaces organizations can restrict public port forwarding. [Cloudflare tunnel setup](https://developers.cloudflare.com/tunnel/get-started/) · [ngrok Free HTTPS](https://ngrok.com/docs/pricing-limits/free-plan-limits) · [Codespaces port forwarding](https://docs.github.com/en/codespaces/developing-in-a-codespace/forwarding-ports-in-your-codespace) · [Lifecycle](https://docs.github.com/en/codespaces/about-codespaces/understanding-the-codespace-lifecycle) · [Billing](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces)

Val Town has scheduled its shutdown for 10 January 2027. [Val Town notice](https://www.val.town/pricing)

## Choose by what your code needs

- [Static frontend](#static-frontends) if your project builds to HTML, CSS and JavaScript. Publish the output directory, such as `dist/`, `build/` or `out/`. Judges open the production site.
- [SSR, APIs and managed backends](#ssr-serverless-apis-and-managed-backends) if pages render on the server, the browser calls a short API, or managed authentication and a database are enough. Give judges a deep link and an API example if relevant.
- [Backends and containers](#conventional-backends-and-containers) if you ship a Dockerfile or a Flask, FastAPI, Django, Express or Java server. Bind to the host’s expected port, store persistent data separately and share the UI or API docs.
- [Jobs and WebSockets](#jobs-scheduled-workloads-and-websockets) if indexing, evaluation or imports run independently of an HTTP request, or the app needs a long-lived connection. Provide a result the judges can inspect and a way to repeat the action.
- [Cloud credits](#cloud-accounts-and-student-credits) or a [live-demo link](#live-demo-links-from-a-machine-you-control) if you need a custom runtime, a small multi-container VM or a short supervised demo.

## Before sharing the URL

1. Open the production URL signed out. Follow a deep link, run a real request and check what happens after the app has been idle.
2. Test login redirects and cross-origin API calls from the live frontend. Use sample data and keep credentials in server-side environment variables.
3. Check when caps stop service or trigger charges and when credits expire. Confirm account verification and capacity before depending on a deployment.
4. Submit the source link, demo URL and API example when relevant, plus a short backup walkthrough if the origin can go offline. Share any seeded login through the organizer’s designated channel. [Judge access and submission](07-judge-access-and-submission.md)
