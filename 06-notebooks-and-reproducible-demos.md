# Publish a reproducible demo

Provider documentation checked 4 December 2026. [Back to the guide](README.md) · [Tier and billing key](README.md#what-the-access-types-mean)

[Notebook and dashboard providers](#notebooks-reports-and-dashboards) · [Releases and containers](#source-containers-and-downloadable-apps)

Use a runnable notebook, repository, or app build to let judges repeat your demo. Add a saved preview for reviewers who lack the runtime, account, or device.

## Notebooks, reports and dashboards

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Google Colab](https://colab.research.google.com/) | Interactive Python, optional GPU and TPU | Free plan | Variable runtime quota | No | Google account for runs, sessions time out. [FAQ](https://research.google.com/colaboratory/faq.html) |
| [Kaggle Notebooks](https://www.kaggle.com/code) | Interactive Python, datasets, models | Free plan | CPU and quota-limited accelerators | No | Kaggle account for runs. [Notebook docs](https://www.kaggle.com/docs/notebooks) |
| [GitHub](https://github.com/) | Public `.ipynb` preview and source | Free plan | Public repositories | No | Static rendering only. [Notebook docs](https://docs.github.com/en/repositories/working-with-files/using-files/working-with-non-code-files) |
| [Binder](https://mybinder.org/) | Runs notebooks from public repositories | Free plan | Temporary, account-free CPU sessions | N/A | Build wait and session expiry. [Limits](https://mybinder.readthedocs.io/en/latest/about/user-guidelines.html) |
| [Posit Connect Cloud](https://connect.posit.cloud/) | Shiny, Streamlit, Dash, Jupyter, Quarto | Free plan | Limited hosted publishing | Check signup | Check app quotas. [Plans](https://connect.posit.cloud/plans) · [Shiny migration](https://docs.posit.co/shinyapps.io/guide/migration/) |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Jupyter nbviewer](https://nbviewer.org/) | Public notebook rendering | Free plan | Viewer for published notebooks | N/A | Preview only, requires a reachable notebook URL |
| [JupyterLite](https://jupyterlite.readthedocs.io/en/stable/) | Jupyter notebooks in the browser | Bring your own compute | Judge-device compute | N/A | Package compatibility, memory, static host needed |
| [marimo](https://marimo.io/) | Interactive Python notebooks in the browser | Bring your own compute | Judge-device compute with WASM export | N/A | Compatible packages only. [WASM docs](https://docs.marimo.io/guides/wasm/) |
| [Deepnote](https://deepnote.com/) | Notebooks and interactive data apps | Free plan | Limited publishing | Check signup | Configure link access. [Plans](https://deepnote.com/pricing) · [Publishing](https://deepnote.com/docs/data-apps) |
| [Observable](https://observablehq.com/) | JavaScript notebooks and charts | Free plan | Public notebooks | No | Attachment limits and signed-out data access. [Plans](https://observablehq.com/pricing) |
| [Quarto](https://quarto.org/) | Static HTML reports and dashboards | Bring your own compute | Local export | N/A | Serve on a static host or share HTML. [Publishing](https://quarto.org/docs/publishing/) |

Pin the notebook’s inputs and save outputs. Test a fresh run with the selected runtime, especially if you need Internet access or an accelerator. For JupyterLite, marimo or Quarto, see [static hosting providers](01-web-apps-and-apis.md#static-frontends).

## Source, containers and downloadable apps

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) | Tagged source, APKs, desktop and CLI binaries | Free plan | Assets under 2 GiB each | No | Judge installs the published build |
| [Docker Compose](https://docs.docker.com/compose/) | Local multi-container app | Bring your own compute | Your compute | N/A | Judge needs Docker and suitable hardware |
| [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) | Versioned container image downloads | Free plan | Public images and anonymous pulls | No | Registry only. Judge runs the image |
| [GitHub Codespaces](https://github.com/features/codespaces) | Browser dev environment and preview port | Metered free quota | 120 core-hours and 15 GB-month per month | No | [Stops on idle](https://docs.github.com/en/codespaces/setting-your-user-preferences/setting-your-timeout-period-for-github-codespaces). Payment needed beyond [quota](https://docs.github.com/en/billing/reference/product-usage-included) |
| [Expo EAS](https://expo.dev/services) | Android APK builds and preview links | Free plan | Limited build quota | No | Compatible device and install access. [Plans](https://expo.dev/pricing) · [Distribution](https://docs.expo.dev/build/internal-distribution/) |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [GitLab Releases](https://docs.gitlab.com/user/project/releases/) | Tagged source and linked binaries | Free plan | Public project releases | No | Verify [release asset](https://docs.gitlab.com/user/project/releases/release_fields/) access |
| [Docker Hub](https://hub.docker.com/) | Public container image downloads | Free plan | Public images under pull limits | No | 100 anonymous pulls per six hours per IP or subnet. [Limits](https://docs.docker.com/docker-hub/usage/pulls/) |

For Compose, give a version or digest, the startup command, the URL and the seed-data steps. Use a public Codespaces port for a live walkthrough while the workspace runs and organization policy allows it. [Port visibility](https://docs.github.com/en/codespaces/developing-in-a-codespace/forwarding-ports-in-your-codespace)

Include sample inputs, stable expected results, hardware requirements and a short explanation of the parts that require external services. Use a permitted local fixture when a normal run depends on a token or restricted data. Run the published instructions on a clean machine or environment before handing them to judges. [Judge handoff](07-judge-access-and-submission.md)
