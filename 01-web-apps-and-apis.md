# Deploy a web app: frontend, backend and database

[← Guide home](README.md) · [How to read the tables](README.md#how-to-read-the-tables) · Provider documentation checked **4 December 2026**

| Section | What it covers |
| --- | --- |
| [Public URLs](#public-urls) | What address each host gives you and whether it changes |
| [Quick start](#quick-start) | Ready-made combinations for common stacks |
| [1. Frontend](#1-frontend) | React, Vue, Angular or plain sites, and Next.js-style apps |
| [2. Backend](#2-backend) | Your API or server: Python, Node, Java, any Dockerfile, or serverless functions |
| [3. All-in-one platforms](#3-all-in-one-platforms) | Frontend, backend and database on one platform |
| [4. Database](#4-database) | Links to the database tables |
| [5. Alternative: tunnel from your machine](#5-alternative-tunnel-from-your-machine) | Public URL for an app running on your laptop, without deploying |
| [Appendix: cloud and student credits](#appendix-cloud-and-student-credits) | AWS, Azure, Google Cloud and student credit offers |

---

## Public URLs

Every deployed app gets a free HTTPS subdomain, shown in the **Public URL** column. It stays the same across redeploys and lasts as long as the project exists, unless the **Main limit** says the service expires or is deleted. **Name-based** URLs come from your project or service name. **Random** URLs contain a generated ID, so you can't choose them, but they don't change either. A custom domain works on most hosts if you own one.

---

## Quick start

Common free combinations. Swap any part for an option from the sections below.

| Your stack | Frontend | Backend | Database |
| --- | --- | --- | --- |
| **React or Vue + Python or Node API + Postgres** | [Cloudflare Pages](https://pages.cloudflare.com/) or [Vercel](https://vercel.com/docs/plans/hobby) | [Render](https://render.com/docs/web-services) or [Railway](https://docs.railway.com/pricing/free-plan) | [Neon](https://neon.com/pricing) or [Supabase](https://supabase.com/pricing) |
| **Next.js full-stack + Postgres** | [Vercel](https://vercel.com/docs/plans/hobby) (pages and API routes together) | Same as frontend | [Supabase](https://supabase.com/pricing) or [Neon](https://neon.com/pricing) |
| **Frontend with login and data, no own server** | [Firebase Hosting](https://firebase.google.com/products/hosting) | None, the app talks to Firebase directly | [Firestore](https://firebase.google.com/docs/firestore/pricing) with [Security Rules](https://firebase.google.com/docs/rules) |
| **Everything in one place** | [Railway](https://docs.railway.com/pricing/free-plan), [Render](https://render.com/docs/free) or [Northflank](https://northflank.com/pricing) | Same platform | Same platform |

---

## 1. Frontend

Static hosts serve a build folder (`dist/`, `build/`, `out/`) from a CDN and don't sleep. Hosts marked SSR also run Next.js, Nuxt or SvelteKit server rendering.

### Top picks

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit | Public URL |
| --- | --- | --- | --- | --- | --- | --- |
| [Vercel Hobby](https://vercel.com/docs/plans/hobby) | Static sites and Next.js SSR, personal Git or CLI | Free plan | Hobby usage caps | No | Personal, non-commercial use | `project.vercel.app`. Name-based, plus a random preview URL per deploy |
| [Cloudflare Pages](https://pages.cloudflare.com/) | Static sites, Git or upload. SSR via Functions | Free plan | 500 builds/month | No | 20,000 files/site, 25 MiB/asset | `project.pages.dev`. Name-based, plus a preview URL per deploy |
| [Netlify](https://www.netlify.com/platform/) | Static sites and SSR, Git or drag-and-drop | Free plan | 300 credits/month | No | Publish explicitly. All projects pause at cap | `name.netlify.app`. Random name at first, can be renamed |
| [GitHub Pages](https://pages.github.com/) | Static sites only, from GitHub | Free plan | 1 GB site, soft 100 GB/month transfer | No | Public GitHub Free repository | `user.github.io/repo`. Name-based |
| [Firebase Hosting](https://firebase.google.com/products/hosting) | Static sites only on Spark | Free plan | 10 GB storage and 10 GB/month transfer | No | Transfer cap can disable site | `project-id.web.app`. Name-based |

### More options

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit | Public URL |
| --- | --- | --- | --- | --- | --- | --- |
| [Render Static Sites](https://render.com/docs/static-sites) | Static sites from Git | Free plan | Included build minutes and outbound transfer | No | Overage can suspend or bill | `name.onrender.com`. Name-based, suffix added if taken |
| [GitLab Pages](https://docs.gitlab.com/user/project/pages/) | Static sites from GitLab CI | Free plan | 400 hosted runner minutes/month | Varies | Set visibility to Everyone | `project-hash.gitlab.io` by default, or `user.gitlab.io/project` |
| [Cloudflare Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) | Static assets and Worker routes | Free plan | Unmetered static requests | No | Worker invocations have separate quotas | `name.subdomain.workers.dev`. Name-based |
| [Appwrite Sites](https://appwrite.io/products/sites) | Static or supported SSR frontend | Free plan | Project quotas | No | Free builds capped at 15 minutes | Random `id.appwrite.network` |
| [AWS Amplify Hosting](https://aws.amazon.com/amplify/hosting/) | Static sites and supported SSR, plus Amplify backend | Free plan | 100 GB transfer, 1M CDN requests, 5 vCPU-hours and 400 GB-hours/month | Varies | Delivery, build or backend compute pauses at cap | Random `branch.app-id.amplifyapp.com` |
| [Azure Static Web Apps](https://azure.microsoft.com/en-us/products/app-service/static/) | Static sites with optional managed HTTP API | Free plan | 100 GB/month per subscription | Varies | Azure subscription required | Random `words-hash.azurestaticapps.net` |
| [Firebase App Hosting](https://firebase.google.com/products/app-hosting) | Managed SSR with supported frameworks | Metered free quota | Blaze no-cost allowances | Yes | Linked billing. Overages can bill | `backend--project-id.region.hosted.app`. Name-based |
| [DigitalOcean App Platform](https://www.digitalocean.com/products/app-platform) | Static-only Git deployments | Metered free quota | 3 apps, 1 GiB outbound/app | Yes | Extra transfer or server components billed | `name-hash.ondigitalocean.app`. Name plus random suffix |
| [Amazon CloudFront](https://aws.amazon.com/cloudfront/) | HTTPS with an S3 origin | Free plan | Free flat-rate plan with S3 credits | Varies | Check origin charges and limits | Random `id.cloudfront.net` |
| [Surge](https://surge.sh/) | Static upload from CLI | Free plan | Hosting and basic SSL | No | Basic SSL on Surge subdomain | `name.surge.sh`. You pick, or a random name is suggested |
| [Neocities](https://neocities.org/) | Static uploads, browser editor | Free plan | Small personal static sites | No | Static files only | `username.neocities.org`. Name-based |
| [Bolt](https://bolt.new/) | Publish an app-builder project | Free plan | `bolt.host` subdomain | No | Site pauses at hosting cap | `name.bolt.host` |
| [Lovable](https://lovable.dev/) | Publish an app-builder project | Free plan | Public `lovable.app` site | No | Backend and AI usage have separate allowances | `name.lovable.app`. Can be renamed |
| [Replit](https://replit.com/) | Publish an editor project | Free plan | One published Starter project | Check signup | Share the published snapshot URL | `name.replit.app` |

<details>
<summary>Notes and sources</summary>

- **Vercel, Netlify and Firebase** each provide a production subdomain. Netlify shares credits across deploys, requests and compute. Vercel Hobby excludes organization-owned Git repositories from its Git integration. Firebase Spark can disable service until the next month when it exhausts transfer. [Netlify deploy methods](https://docs.netlify.com/deploy/create-deploys/) · [Netlify pricing and visibility](https://www.netlify.com/pricing/) · [Vercel limits](https://vercel.com/docs/limits) · [Firebase Hosting quotas](https://firebase.google.com/docs/hosting/usage-quotas-pricing)
- **Cloudflare Pages and Workers** allow prebuilt uploads and provide `pages.dev` or `workers.dev` addresses. Pages Functions count toward Workers quotas. Next.js runs on Cloudflare through OpenNext. [Pages limits](https://developers.cloudflare.com/pages/platform/limits/) · [Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/) · [Pages Functions billing](https://developers.cloudflare.com/pages/functions/pricing/) · [Workers Static Assets billing](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/) · [OpenNext](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)
- **GitHub and GitLab Pages** serve static content. Set the base path for GitHub project sites under `/repository/`. GitLab's hosted runners can require account verification. [GitHub limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) · [GitLab Pages visibility](https://docs.gitlab.com/user/project/pages/pages_access_control/) · [GitLab compute minutes](https://docs.gitlab.com/ci/pipelines/compute_minutes/)
- **Render, Azure, AWS and DigitalOcean** meter usage beyond the site's build. Check workspace bandwidth on Render, subscription eligibility on Azure, any attached AWS products separately, and outbound charges on DigitalOcean. [Render free limits](https://render.com/docs/free) · [Azure quotas](https://learn.microsoft.com/en-us/azure/static-web-apps/quotas) · [Amplify pricing](https://aws.amazon.com/amplify/pricing/) · [Amplify SSR](https://docs.aws.amazon.com/amplify/latest/userguide/server-side-rendering-amplify.html) · [CloudFront flat-rate plans](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html) · [DigitalOcean pricing](https://docs.digitalocean.com/products/app-platform/details/pricing/)
- **Firebase App Hosting** uses a Blaze project, even inside no-cost allowances. Appwrite Sites builds have a time cap on Free. [App Hosting costs](https://firebase.google.com/docs/app-hosting/costs) · [Appwrite site builds](https://appwrite.io/docs/products/sites/develop)
- **Surge, Neocities and the app builders** provide a hosted URL. Verify the published version opens signed out, particularly if Replit or Lovable also has an editor preview. [Surge pricing](https://surge.sh/pricing) · [Neocities hosting](https://neocities.org/about) · [Bolt hosting](https://support.bolt.new/bolt-cloud/hosting) · [Lovable publishing](https://docs.lovable.dev/features/publish) · [Lovable pricing](https://lovable.dev/pricing) · [Replit publishing](https://docs.replit.com/learn/projects-and-artifacts/replit-deployments)
- **A frontend can also run on a backend host.** Any host in [Backend](#2-backend) marked **Server** can serve a built frontend or an SSR app, for example from an nginx or Caddy container. A static host above is usually simpler and doesn't sleep.

</details>

---

## 2. Backend

**Server** hosts run any long-running process or Dockerfile (Flask, FastAPI, Django, Express, Spring). **Functions** hosts run short request handlers with per-call time and CPU limits. Server hosts on free plans usually sleep when idle.

### Top picks

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit | Public URL |
| --- | --- | --- | --- | --- | --- | --- |
| [Render Web Services](https://render.com/docs/web-services) | **Server.** Git or Docker, WebSockets | Free plan | 750 instance hours/workspace/month | No | Sleeps after 15 minutes idle | `name.onrender.com`. Name-based, suffix added if taken |
| [Railway Free](https://docs.railway.com/pricing/free-plan) | **Server.** Git or Docker services and databases | Monthly credit | $5/month | No | Idle sleep. Three services, 512 MB each | `name-production.up.railway.app` after you click Generate Domain |
| [Northflank Sandbox](https://northflank.com/pricing) | **Server.** Always-on Git or Docker services, jobs, database | Free plan | $20/month, two services, two jobs, one database | No | Keep resources on Northflank Cloud for allowance | `p01--service--id.code.run`. Name plus random ID |
| [Google Cloud Run](https://cloud.google.com/run) | **Server.** Any stateless HTTP container, WebSockets | Metered free quota | 2M requests/month on request-based billing | Varies | Build, egress and persistent instances can bill | `service-projectnumber.region.run.app`. Name-based |
| [Cloudflare Workers](https://workers.cloudflare.com/) | **Functions.** JS/TS APIs, SSR via adapters | Free plan | 100,000 requests/day | No | 10 ms CPU/invocation, 128 MB RAM | `name.subdomain.workers.dev`. Name-based |

### More options

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit | Public URL |
| --- | --- | --- | --- | --- | --- | --- |
| [PythonAnywhere](https://www.pythonanywhere.com/) | **Server.** Small Flask or Django app | Free plan | One worker, 512 MiB disk | No | One-month inactivity expiry, restricted outbound internet | `username.pythonanywhere.com`. Name-based |
| [Koyeb](https://www.koyeb.com/) | **Server.** Git or Docker service | Free plan | One instance, 512 MB RAM, 0.1 vCPU | Yes | Sleeps after one hour. $29 card hold | `app-org.koyeb.app`. Name-based |
| [Fly.io Free with card](https://docs.fly.io/about/free-plan) | **Server.** Small VMs, containers, managed Postgres | Monthly credit | $5/month | Yes | $5 exhaustion triggers full-month billing | `app-name.fly.dev`. Name-based |
| [Fly.io Free without card](https://docs.fly.io/about/free-plan) | **Server.** Small VMs and containers | One-time credit | $1 for 7 days | No | Service stops at expiry or credit exhaustion | `app-name.fly.dev`. Name-based |
| [Railway trial](https://docs.railway.com/pricing/free-plan#trial) | **Server.** Git or Docker services and databases | One-time credit | $5 for 30 days | No | Services stop at expiry or exhaustion. Switch plans and redeploy | `name-production.up.railway.app` after you click Generate Domain |
| [Heroku](https://www.heroku.com/) | **Server.** Buildpacks, dynos, workers, Postgres | Student offer | $13/month for 24 months | Check signup | Verification and add-on cost apply | `app-name-12charid.herokuapp.com`. Name plus random ID |
| [InfinityFree](https://www.infinityfree.com/) | **Server.** Shared PHP and MySQL hosting | Free plan | PHP, MySQL, subdomain and SSL | No | Check API and background workload restrictions | `name.infinityfreeapp.com` or another free subdomain you pick |
| [Vercel Functions](https://vercel.com/docs/functions) | **Functions.** Next.js API routes, JS or Python APIs | Free plan | Hobby function quotas | No | Personal use. Per-invocation time caps | Routes under your Vercel URL, e.g. `/api/...` |
| [Netlify Functions](https://docs.netlify.com/build/functions/overview/) | **Functions.** JS/TS APIs, webhooks | Free plan | 300 shared credits/month | No | Compute shares credits with site traffic | `/.netlify/functions/name` under your Netlify URL |
| [Netlify Edge Functions](https://docs.netlify.com/build/edge-functions/overview/) | **Functions.** Edge request handlers and routing | Free plan | 300 shared credits/month | No | Edge runtime and compute limits | Routes under your Netlify URL |
| [Cloudflare Pages Functions](https://developers.cloudflare.com/pages/functions/) | **Functions.** Server-side routes alongside Pages | Free plan | Shared Workers allowance | No | Workers runtime and quotas apply | Routes under your `pages.dev` URL |
| [Supabase Edge Functions](https://supabase.com/edge-functions) | **Functions.** Deno/TS APIs, Supabase Auth and data | Free plan | 500,000 invocations/billing cycle | No | 150 s wall clock. Host frontend separately | Random `project-ref.supabase.co/functions/v1/name` |
| [Appwrite Functions](https://appwrite.io/products/functions) | **Functions.** APIs and events with Appwrite services | Free plan | Two functions on Free | No | Project and execution quotas apply | Random `id.appwrite.run` or a domain you add |
| [Deno Deploy](https://deno.com/deploy) | **Functions.** JS/TS APIs and supported SSR | Free plan | 1M requests and 20 GiB egress/month | Check signup | Scheduled shutdown in April 2027 | Deno-generated subdomain. Name-based |
| [Cloud Functions for Firebase](https://firebase.google.com/products/functions) | **Functions.** HTTP APIs and Firebase event handlers | Metered free quota | Blaze no-cost usage quotas | Yes | Linked billing. Other services billed separately | `region-project-id.cloudfunctions.net/name` or a `run.app` URL |
| [Google App Engine Standard](https://cloud.google.com/appengine) | **Server.** Managed web runtime via `app.yaml` | Metered free quota | 28 F1 instance-hours/day/project | Varies | Other shapes and scaling can change cost | `project-id.region-code.r.appspot.com`. Name-based |
| [Azure App Service](https://azure.microsoft.com/en-us/products/app-service/) | **Server.** Managed Linux web app on F1 | Free plan | 60 CPU minutes/day on F1 | Varies | Shared CPU. Azure subscription required | `name-hash.region.azurewebsites.net`. Name plus random hash |
| [Azure Container Apps](https://azure.microsoft.com/en-us/products/container-apps/) | **Server.** HTTP containers, event scaling, jobs | Metered free quota | 2M requests/month plus compute grant | Varies | Consumption quotas. Azure subscription required | Random `name.env-id.region.azurecontainerapps.io` |
| [Azure Functions](https://azure.microsoft.com/en-us/products/functions/) | **Functions.** HTTP and event-driven functions | Metered free quota | Grant depends on hosting plan | Varies | Storage and other resources can bill | `name-hash.region.azurewebsites.net`. Name plus random hash |
| [Azure Static Web Apps APIs](https://learn.microsoft.com/en-us/azure/static-web-apps/apis-overview) | **Functions.** HTTP functions attached to the site | Free plan | Managed API on Free plan | Varies | HTTP only. Azure subscription required | `/api/...` under your Static Web Apps URL |
| [AWS Lambda](https://aws.amazon.com/lambda/) | **Functions.** Request-driven APIs and event handlers | Metered free quota | 1M requests/month plus compute grant | Varies | Connected services have separate pricing | Random `id.lambda-url.region.on.aws` (Function URL) |
| [Amazon API Gateway](https://aws.amazon.com/api-gateway/) | **Functions.** HTTP API in front of Lambda | Metered free quota | API-specific grant or AWS credits | Varies | Lambda, logging and transfer have separate pricing | Random `id.execute-api.region.amazonaws.com` |
| [Amazon Lightsail](https://aws.amazon.com/lightsail/) | **Server.** VM or managed container | One-time credit | Eligible AWS Free Tier credits | Varies | Verify plan and account eligibility | Random `service.id.region.cs.amazonlightsail.com` for containers |
| [AWS Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/) | **Server.** Managed deployment onto AWS infrastructure | One-time credit | Eligible AWS Free Tier credits | Varies | Underlying compute, storage and traffic bill | `env-name.region.elasticbeanstalk.com`. Name-based |
| [Amazon ECS Express Mode](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/express-service-overview.html) | **Server.** Managed Fargate web container | One-time credit | Eligible AWS Free Tier credits | Varies | Compute, load balancing and registry can bill | AWS-generated URL. Check the console |
| [IBM Cloud Code Engine](https://www.ibm.com/products/code-engine) | **Server.** Containers, functions, batch jobs | Metered free quota | Monthly CPU, memory and request allowances | Yes | Pay-As-You-Go bills beyond allowances | Random `app.id.region.codeengine.appdomain.cloud` |
| [Scaleway Serverless Containers](https://www.scaleway.com/en/serverless-containers/) | **Server.** EU-hosted containers | Metered free quota | Monthly serverless resource allowances | Yes | Minimum scale and egress can bill | Random `*.scw.cloud` subdomain |
| [Scaleway Serverless Functions](https://www.scaleway.com/en/serverless-functions/) | **Functions.** EU-hosted functions | Metered free quota | 1M requests/month plus compute grants | Yes | Pay-as-you-go overages | Random `*.scw.cloud` subdomain |

<details>
<summary>Notes and sources</summary>

- **Northflank `*.code.run` URLs.** Google Safe Browsing has flagged `*.code.run` as dangerous in the past, which showed a warning to visitors and broke Google OAuth redirects. A custom domain avoids this. [Northflank status](https://status.northflank.com/en/clhj2hrjr1525823symzpj0ntbei)
- **Heroku and Azure** add a random ID to the app name to prevent subdomain takeover. [Heroku subdomains](https://help.heroku.com/7KRHKEPA/why-are-there-random-characters-in-my-subdomain) · [Azure unique hostnames](https://learn.microsoft.com/en-us/azure/app-service/reference-dangling-subdomain-prevention) · [Railway domains](https://docs.railway.com/networking/domains/working-with-domains) · [Cloud Run URLs](https://docs.cloud.google.com/run/docs/triggering/https-request) · [Appwrite Sites domains](https://appwrite.io/docs/products/sites/domains)
- **Render, Railway and Northflank.** Render cold starts can take about a minute, its service filesystem is ephemeral, and free Postgres expires after 30 days. Railway's initial $5 trial lasts up to 30 days. On expiry, switch to Free and redeploy. The ongoing $5 allowance covers compute, storage and egress. Northflank can bill via an external cloud account if you use that infrastructure. [Render free limits](https://render.com/docs/free) · [Railway Free plan](https://docs.railway.com/pricing/free-plan) · [Railway pricing](https://railway.com/pricing) · [Northflank signup](https://northflank.com/blog/how-to-deploy-vibe-coded-v0-apps-to-production)
- **Cloud Run.** Allow unauthenticated access explicitly to make the service public. Cloud Run also offers a spend cap. [Cloud Run pricing](https://cloud.google.com/run/pricing) · [Public Cloud Run](https://docs.cloud.google.com/run/docs/authenticating/public) · [Cloud Run caps](https://docs.cloud.google.com/run/docs/configuring/billing-settings)
- **Koyeb, Fly.io and PythonAnywhere.** Koyeb Free runs in Frankfurt or Washington, D.C., and signup may preselect a paid plan. Fly.io Free is for a single-member personal organization. Using the full $5 automatically upgrades the account and bills from the first cent. New PythonAnywhere Free accounts exclude bundled MySQL and the scheduled task. [Koyeb instances](https://www.koyeb.com/docs/reference/instances) · [Koyeb billing](https://www.koyeb.com/docs/faqs/pricing) · [Fly.io Free](https://docs.fly.io/about/free-plan) · [Fly.io prices](https://docs.fly.io/about/pricing) · [PythonAnywhere Free](https://help.pythonanywhere.com/pages/FreeAccountsFeatures)
- **Heroku.** Verify the total cost of dynos and add-ons against the student grant. [Heroku for Students](https://www.heroku.com/students/) · [Verification](https://devcenter.heroku.com/articles/account-verification) · [Heroku pricing](https://www.heroku.com/pricing/)
- **Vercel, Netlify and Cloudflare functions** have published framework and function limits. Standard Docker images on Cloudflare need the separate paid Cloudflare Containers product. [Vercel function limits](https://vercel.com/docs/functions/limitations) · [Netlify function usage](https://docs.netlify.com/build/functions/usage-and-billing/) · [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) · [Cloudflare Containers pricing](https://developers.cloudflare.com/containers/platform/pricing/)
- **Supabase and Appwrite** pair functions with hosted data and authentication. Supabase Free can pause after one week of inactivity and also has a function CPU cap. [Supabase invocations](https://supabase.com/docs/guides/platform/manage-your-usage/edge-function-invocations) · [Runtime limits](https://supabase.com/docs/guides/functions/limits) · [Free plan](https://supabase.com/pricing) · [Appwrite pricing](https://appwrite.io/pricing) · [Function cap](https://appwrite.io/changelog/entry/2026-01-08)
- **Deno Deploy** publishes the current quotas and scheduled shutdown in its documentation. [Pricing](https://deno.com/deploy/pricing) · [Shutdown notice](https://docs.deno.com/deploy/index)
- **Google Cloud, Azure, AWS, IBM and Scaleway** price compute, gateways and storage separately. Azure Container Apps Consumption also includes 180,000 vCPU-seconds and 360,000 GiB-seconds each month. A Lambda Function URL can provide a direct HTTPS endpoint without API Gateway. Lightsail directs new customers to AWS Free Tier credits. IBM meters HTTP calls, memory and CPU separately. Scaleway containers and functions have distinct grants. [App Engine pricing](https://cloud.google.com/appengine/pricing) · [App Service F1](https://azure.microsoft.com/en-us/pricing/details/app-service/linux/) · [Azure Container Apps pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/) · [Azure Functions pricing](https://azure.microsoft.com/en-us/pricing/details/functions/) · [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/) · [Function URLs](https://docs.aws.amazon.com/lambda/latest/dg/lambda-urls.html) · [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/) · [Lightsail billing](https://docs.aws.amazon.com/en-us/lightsail/latest/userguide/amazon-lightsail-frequently-asked-questions-faq-billing-and-account-management.html) · [AWS container options](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-container-service.html) · [IBM pricing](https://cloud.ibm.com/docs/codeengine?topic=codeengine-pricing) · [IBM signup](https://cloud.ibm.com/docs/overview?topic=overview-tutorial-try-for-free) · [Scaleway grants](https://www.scaleway.com/en/pricing/serverless/) · [Container billing](https://www.scaleway.com/en/docs/serverless-containers/faq/)

</details>

---

## 3. All-in-one platforms

Frontend, backend and database under one account. Simplest setup, but every part draws from the same free allowance.

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit | Public URL |
| --- | --- | --- | --- | --- | --- | --- |
| [Railway](https://docs.railway.com/pricing/free-plan) | Frontend and backend services from Git or Docker, plus Postgres, MySQL, MongoDB or Redis | Monthly credit | $5/month | No | All services share the $5. Three services, 512 MB each, idle sleep | `name-production.up.railway.app` per service, after Generate Domain |
| [Render](https://render.com/docs/free) | Static site, web service and Postgres | Free plan | 750 instance hours/month, Postgres 1 GB | No | Web service sleeps after 15 minutes. Free Postgres expires after 30 days | `name.onrender.com` per service. Name-based |
| [Northflank Sandbox](https://northflank.com/pricing) | Frontend and backend services, jobs and one database | Free plan | $20/month, two services, two jobs, one database | No | Frontend and backend use both services | `p01--service--id.code.run`. Name plus random ID |
| [Firebase Spark](https://firebase.google.com/pricing) | Hosting, Firestore and Auth, with app logic in the browser | Free plan | Product-specific Spark quotas | No | Server code (Cloud Functions, App Hosting) requires Blaze with a card | `project-id.web.app`. Name-based |
| [Appwrite Cloud](https://appwrite.io/pricing) | Sites, Functions, database, Auth and file storage | Free plan | 2 GB storage, two functions | Check signup | Project pauses after 7 days inactive | Random `id.appwrite.network` |

<details>
<summary>Notes and sources</summary>

- **One service or two.** On Railway, Render and Northflank you can run the frontend and backend as separate services, each with its own URL, or let the backend serve the built frontend as one service. One service avoids CORS setup, but idle sleep then affects the whole app. With two services, set the frontend's API URL and the backend's allowed origins to the deployed addresses.
- **Firebase without a server.** On Spark the browser talks to Firestore and Auth directly, so protect data with Security Rules. Static Firebase Hosting can route dynamic requests to Functions or Cloud Run on Blaze. [Firebase plan comparison](https://firebase.google.com/pricing) · [Firebase Security Rules](https://firebase.google.com/docs/rules) · [Functions and Cloud Run integration](https://firebase.google.com/docs/hosting/serverless-overview)
- **Supabase** provides the database, Auth, storage and functions, but not frontend hosting. Pair it with a [frontend host](#1-frontend). [Supabase pricing](https://supabase.com/pricing)
- **Appwrite** publishes a separate education offer for verified students. [Appwrite Education](https://appwrite.io/education) · [Inactivity pausing](https://appwrite.io/changelog/entry/2026-02-20-1)

</details>

---

## 4. Database

Covered in [Databases and storage](02-databases-and-storage.md):

- **Postgres or MySQL:** [SQL and relational databases](02-databases-and-storage.md#sql-and-relational-databases). Top picks: Supabase, Neon, Cloudflare D1, Turso, Aiven.
- **MongoDB, Firestore, Redis:** [Document, key-value and analytics stores](02-databases-and-storage.md#document-key-value-and-analytics-stores).
- **File uploads and images:** [Object storage, uploads and media](02-databases-and-storage.md#object-storage-uploads-and-media).
- **Vectors for RAG:** [Vector search](02-databases-and-storage.md#vector-search-managed-services).

---

## 5. Alternative: tunnel from your machine

The app keeps running on your laptop and a tunnel gives it a public HTTPS URL. Nothing to deploy, but the link works only while your machine and the app are running.

| Provider | Account needed | URL you get | Changes on restart? | How long it lasts | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Cloudflare Quick Tunnel](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) | No | Random `*.trycloudflare.com` | Yes, new URL every run | Until you stop `cloudflared` | Testing only, no uptime guarantee. 200 concurrent requests, no SSE |
| [ngrok](https://ngrok.com/) | Yes, free | One fixed dev domain per account (`*.ngrok-free.app`) | No, stays the same | Until you stop the agent | Warning page before HTML pages. 1 GB and 20,000 requests/month |
| [Tailscale Funnel](https://tailscale.com/docs/features/tailscale-funnel) | Yes, free | Fixed `machine-name.tailnet-name.ts.net` | No, stays the same | Until you stop Funnel or the machine | Public ports 443, 8443 or 10000 only. Enable Funnel in the tailnet policy first |
| [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) | Yes, free | Your own domain, e.g. `app.yourdomain.com` | No, stays the same | Until you stop `cloudflared` | Needs a domain whose DNS is on Cloudflare |
| [Pinggy](https://pinggy.io/) | No | Random `*.pinggy-free.link` | Yes, new URL every reconnect | 60 minutes on the free plan, then reconnect | Fixed URL needs Pinggy Pro |
| [localtunnel](https://github.com/localtunnel/localtunnel) | No | Random `*.loca.lt`, or request a name with `--subdomain` | Yes, unless the requested name is still free | Until you stop `lt` | Requested name not guaranteed. Visitors may see a reminder page first |
| [GitHub Codespaces](https://github.com/features/codespaces) | Yes, GitHub | `codespace-name-port.app.github.dev` | No, fixed for that codespace | Until the codespace stops (30 minutes idle by default) | Set the port to Public. Uses the monthly Codespaces quota |

<details>
<summary>Notes and sources</summary>

- **For a link that must stay the same,** use ngrok, Tailscale Funnel, a named Cloudflare Tunnel or Codespaces. Quick Tunnel, Pinggy and localtunnel give a new URL each time, so you would have to resend it.
- **ngrok** shows its warning page only to browser HTML requests. API clients can skip it by sending the `ngrok-skip-browser-warning` header. The dev domain can't be renamed on the free plan. [Free plan limits](https://ngrok.com/docs/pricing-limits/free-plan-limits) · [Domains](https://ngrok.com/docs/gateway/domains)
- **Cloudflare Quick Tunnels** don't start if a `config.yaml` exists in the `.cloudflared` directory. [Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) · [TryCloudflare](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/trycloudflare/)
- **Tailscale Funnel** is off by default and needs the `funnel` node attribute in the tailnet policy. The local app can use any port. [Funnel](https://tailscale.com/docs/features/tailscale-funnel) · [CLI reference](https://tailscale.com/docs/reference/tailscale-cli/funnel)
- **Pinggy** free tunnels time out after 60 minutes. [Pinggy](https://pinggy.io/) · [Persistent subdomains](https://pinggy.io/docs/persistent_subdomain/)
- **Codespaces** can be blocked from public port forwarding by organization policy. [Port forwarding](https://docs.github.com/en/codespaces/developing-in-a-codespace/forwarding-ports-in-your-codespace) · [Lifecycle](https://docs.github.com/en/codespaces/about-codespaces/understanding-the-codespace-lifecycle) · [Billing](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces)

</details>

---

## Appendix: cloud and student credits

Credit and free-tier offers for the large clouds. Use them to pay for services such as Cloud Run, App Service or Lightsail listed above.

### Top picks

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Azure for Students](https://azure.microsoft.com/en-us/free/students/) | Eligible Azure apps, containers and VMs | Student offer | $100 for 12 months | No | Verified full-time student, age 18+ |
| [AWS Free Tier](https://aws.amazon.com/free/) | EC2, serverless and eligible managed services | One-time credit | $100 at signup, up to $100 extra | Varies | Free plan closes at exhaustion or 6 months |
| [Google Cloud trial](https://cloud.google.com/free) | Eligible Google Cloud services | One-time credit | $300 for 90 days | Yes | Paid billing needed after trial for continued use |
| [GitHub Student Developer Pack](https://education.github.com/pack) | Partner hosting and platform offers | Student offer | Partner-specific plans and credits | Varies | Academic verification and partner terms |
| [Oracle Cloud Always Free](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) | Self-managed VM, storage and databases | Free plan | Arm VMs share 2 OCPUs and 12 GB RAM | Yes | Home-region capacity. Idle VMs can be reclaimed |

### More options

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Azure for Students Starter](https://azure.microsoft.com/en-ca/pricing/offers/ms-azr-0144p/) | Selected Azure web and developer services | Student offer | Limited free services | No | Narrower catalog and student eligibility |
| [Azure free account](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account) | Azure cloud services and VMs | One-time credit | $200 for 30 days | Yes | Explicit upgrade required for continued use |
| [Google Cloud Free Tier](https://docs.cloud.google.com/free/docs/free-cloud-features) | Cloud Run, Compute Engine and other services | Metered free quota | Service-specific recurring quotas | Yes | Billing account needed. Check services, regions and overages |
| [Google Cloud education credits](https://cloud.google.com/edu/faculty) | Eligible cloud products through a course | Student offer | Up to $50/student through faculty | Varies | Faculty applies and shares redemption link |
| [Oracle Cloud trial](https://www.oracle.com/cloud/free/) | Eligible Oracle Cloud services | One-time credit | $300 for up to 30 days | Yes | Convert or move trial resources before expiry |
| [Appwrite Education](https://appwrite.io/education) | Appwrite Cloud | Student offer | Six months via the GitHub Pack | Check signup | Verified GitHub Student Developer Pack |
| [MongoDB Atlas student offer](https://www.mongodb.com/students) | MongoDB Atlas | Student offer | $50 in Atlas credits | Check signup | Verified GitHub Student Developer Pack |
| [DigitalOcean](https://www.digitalocean.com/) | Droplets and paid App Platform | One-time credit | $5 for 90 days | Yes | Usage can bill after credits |
| [Akamai Cloud](https://www.akamai.com/lp/free-credit-100) | Linode VMs for containers and APIs | One-time credit | $100 for 60 days | Yes | Running resources can bill after expiry |
| [Vultr Cloud Compute](https://docs.vultr.com/product-overviews/cloud-compute) | Cloud VM for a self-managed app | One-time credit | Promo varies, up to 30 days | Yes | Verify offer, size and region |

<details>
<summary>Notes and sources</summary>

- **AWS** usually asks for no payment method on its newer signup path, though identity verification can request one. Advanced signup requires one. The newer path preselects a region and supports a limited catalog. AWS Educate separately offers no-card learning and temporary labs. [Free Tier FAQ](https://aws.amazon.com/free/free-tier-faqs/) · [Signup options](https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html) · [Advanced signup](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html) · [Supported services](https://docs.aws.amazon.com/accounts/latest/reference/supported-services-sign-up-new.html) · [AWS Educate](https://aws.amazon.com/education/awseducate/)
- **Azure** lists North Macedonia as a USD billing market, and in its Students Starter availability table under "Macedonia (FYRO)." The $100 offer applies to full-time students at eligible degree-granting institutions. Student approval is a separate eligibility check. [Students eligibility](https://azure.microsoft.com/en-us/pricing/offers/ms-azr-0170p/) · [Starter availability](https://azure.microsoft.com/en-ca/pricing/offers/ms-azr-0144p/) · [Azure billing markets](https://learn.microsoft.com/en-us/azure/cost-management-billing/microsoft-customer-agreement/microsoft-customer-agreement-faq)
- **Google Cloud and Oracle Cloud.** Google's free Compute Engine `e2-micro` runs in eligible US regions. External IP, network and disk costs can differ. Alerts-only budgets notify the team but don't stop spending. Oracle also offers up to two small AMD VMs and 200 GB of block storage subject to limits. [Google Free Tier](https://docs.cloud.google.com/free/docs/free-cloud-features) · [Trial verification](https://cloud.google.com/signup-faqs) · [Redeem education credits](https://docs.cloud.google.com/billing/docs/how-to/edu-grants) · [OCI Free Tier](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier.htm) · [OCI Always Free limits](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)
- **DigitalOcean, Vultr and GitHub Education.** DigitalOcean's former $200 GitHub student offer ended in 2026. Check the current partner list for Heroku, Appwrite and MongoDB. Vultr promo terms depend on the offer displayed at signup. [DigitalOcean signup credit](https://docs.digitalocean.com/platform/billing/signup-credit/) · [GitHub student eligibility](https://docs.github.com/en/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student) · [Current pack and offer changes](https://github.com/github-education-resources/Student-Developer-Pack-Current-Partners-FAQ/blob/main/SDP-changelog.md) · [Vultr signup](https://docs.vultr.com/platform/create-an-account) · [Vultr promo eligibility](https://docs.vultr.com/support/platform/billing/how-can-i-add-a-promotional-code)
- **University VM.** A university VM can host a Docker Compose app if the team has authorized access. Confirm HTTPS and public connectivity, and check storage, public IP, logging, registry access and egress limits.

</details>
