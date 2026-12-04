# Make the submission easy to test

[Back to the guide](README.md)

Use this handoff alongside the organizer’s submission instructions. The 12–13 December event page lists indicative access to models, data and GPU infrastructure and directs teams to Discord for final resource terms. Confirm the submission channel, required links, review window, and whether an approved private link is acceptable there. Use VEZILKA assets only in ways the organizer permits. [Official VEZILKA event page](https://vezilka.ai/hackathon/)

## Give judges a clear starting point

| Primary output | First link | Include with it |
| --- | --- | --- |
| **Web app** | Public HTTPS app URL | A test scenario, sample data or a limited demo account if required, and the source release. The backend and database can stay behind the app. |
| **API or backend** | OpenAPI docs, example request, or tiny test UI | Base URL, representative payload, expected status and response, and access instructions. |
| **Agent or RAG** | Public or approved judge-only demo | A working prompt in the language you support, expected behavior, and a test corpus that lets judges check retrieval and citations. Explain how any write or send action is simulated or confirmed. |
| **Model** | Model card and pinned artifact URL | Runnable demo, notebook or documented endpoint, sample inputs and expected outputs, evaluation results, and hardware requirements. |
| **Dataset** | Dataset card and a versioned download | Browser preview or sample, schema, license, provenance, split details, and one loading example. |
| **Notebook, research output or local tool** | Saved output or release page | A runnable notebook, reproducible commands or an installable build. For heavyweight demos, include a smaller sample that runs on common hardware. |

When a project has several outputs, put the one judges should open first at the top of the submission. Add the model, dataset, code, or report links beneath it so judges can inspect the other artifacts independently.

## Test access and availability before submitting

1. **Use a signed-out browser and a second device or teammate’s account.** Open the exact link you will submit. Try the workflow all the way through, including downloads, API calls and logins. For restricted access, test with the same permissions a judge will have.
2. **Run the most representative example.** Put its input, expected behavior and typical wait time beside the demo link. If the service sleeps, try the link after inactivity. If you rely on a queue, verify what an anonymous judge can do.
3. **Check the full stack.** Confirm environment variables, CORS, seeded data, and persistent storage after a fresh deploy or restart. Keep model, database and storage credentials on the server. Where the frontend connects directly to a managed database, use its intended public client credentials and enforce scoped access with security rules or row-level security.
4. **Use review data you can share.** Inspect uploaded datasets, logs, model examples, browser screenshots and repository history. Use a separate demo account or read-only role where practical. Exchange judge-only credentials through the organizer’s approved private channel.
5. **Keep the demo funded for the review window.** Check expiry dates, usage caps, storage, external API costs, and behavior at the limit. Apply request or token caps where available. A billing-budget alert can arrive after usage has occurred, so use an explicit usage limit or a plan that stops at quota if you need a hard spending limit. [Google Cloud budget behavior](https://docs.cloud.google.com/billing/docs/how-to/budgets) · [AWS Budgets behavior](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
6. **Prepare a usable fallback.** Provide a saved notebook, downloadable release, an offline replay clearly marked as such, or a short recording that shows the same test scenario. On YouTube, anyone with the unlisted link can view and reshare it. Share via the approved process when the material is restricted. [YouTube visibility options](https://support.google.com/youtube/answer/157177?hl=en)

## Copyable handoff

```text
Project and team —
Challenge or problem —

Start here — <primary demo or artifact URL>
Try this — <one sample task, input, prompt or API request>
Expected result — <what judges should see and how long it normally takes>
Access — <public, judge invitation, demo login instructions or local requirements>

Source and release — <repository and tag or commit>
Model — <model card and exact revision, if relevant>
Dataset — <dataset card and versioned download, if relevant>
Fallback — <saved notebook, local demo, release or recording link>
Known limitations — <cold start, supported language, quota or hardware if relevant>
Team contact — <organizer-approved contact method>
```

## If the hosted demo fails during review

Send judges to the fallback linked in the handoff. If they need interactivity, use the versioned local runner or start the warmed deployment you have already tested. For a live-only tunnel, confirm the address with judges while the host process is running. [Local and notebook alternatives](06-notebooks-and-reproducible-demos.md) · [Web hosting options](01-web-apps-and-apis.md)
