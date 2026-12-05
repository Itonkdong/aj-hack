# Publish a dataset

Provider documentation checked 4 December 2026. [Back to the guide](README.md) · [Tier and billing key](README.md#what-the-access-types-mean)

[ML hubs](#ml-dataset-hubs) · [Research archives](#research-data-archives) · [File downloads](#file-downloads-and-simple-previews) · [SQL and APIs](#query-and-api-access) · [Dataset checklist](#what-to-put-on-the-dataset-page)

Give judges a landing page, a preview, and a versioned download. For restricted data, publish a permitted sample or synthetic version and explain how authorized reviewers can get access.

## ML dataset hubs

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Hugging Face Datasets](https://huggingface.co/datasets) | ML files, previews, streaming, versions | Free plan | Best-effort public storage | No | Viewer requires supported formats. [Viewer](https://huggingface.co/docs/hub/data-studio) · [Storage](https://huggingface.co/docs/hub/storage-limits) |
| [Kaggle Datasets](https://www.kaggle.com/datasets) | Public versions, previews, Kaggle integration | Free plan | Public dataset publishing | Check signup | Test judge download and sign-in. [Docs](https://github.com/Kaggle/kaggle-cli/blob/main/docs/datasets.md) |
| [Roboflow Universe](https://universe.roboflow.com/) | Labeled images, COCO and YOLO exports | Free plan | Optional public publishing | Check signup | Computer vision focus. Check export access. [Plans](https://roboflow.com/pricing) |
| [OpenML](https://openml.org/) | Structured datasets, task IDs, benchmarks | Free plan | Public dataset publishing | No | Upload requires account and API key. [Formats](https://docs.openml.org/data/) |
| [DagsHub](https://dagshub.com/) | Data versions with Git and DVC | Free plan | Public projects, account storage quota | Check signup | Confirm quota and anonymous downloads. [Plans](https://dagshub.com/pricing) · [DVC](https://dagshub.com/docs/integration_guide/dvc/) |

Use [Hugging Face’s upload guide](https://huggingface.co/docs/hub/datasets-adding) for supported formats such as CSV, JSONL, Parquet, image or audio files. Keep a small split that loads quickly.

## Research data archives

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Zenodo](https://zenodo.org/) | Research archive, versions, DOI | Free plan | 50 GB and 100 files per record | No | Larger deposits require approval. [Limits](https://help.zenodo.org/docs/deposit/manage-files/) · [Quota requests](https://help.zenodo.org/docs/deposit/manage-quota/) |
| [Figshare](https://figshare.com/) | Scholarly files, dataset landing pages, DOI | Free plan | 20 GB account and individual file limits | No | Larger deposits use institutional or paid options. [Limits](https://info.figshare.com/user-guide/account-limits/) |
| [Harvard Dataverse](https://dataverse.harvard.edu/) | Research data, metadata, file access, DOI | Free plan | General-purpose research deposit | No | Large deposits may need coordination. [Policies](https://support.dataverse.harvard.edu/policies) · [Large files](https://support.dataverse.harvard.edu/large-data-support) |
| [Open Science Framework](https://www.cos.io/product-osf) | Public research project, files, methods | Free plan | 50 GB public or 5 GB private | No | 5 GB per file on standard projects. [Limits](https://help.osf.io/article/353-welcome-to-projects) |
| [Mendeley Data](https://data.mendeley.com/about) | Research datasets, versions, DOI | Free plan | Up to 10 GB per dataset | No | Deposit review precedes public DOI. [FAQ](https://data.mendeley.com/faq) |

## File downloads and simple previews

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Google Drive](https://workspace.google.com/products/drive/) | File previews and download links | Free plan | 15 GB shared across Google services | No | School sharing policies can block guests. [Sharing](https://support.google.com/drive/answer/7166529?hl=en) · [Storage](https://support.google.com/googleone/answer/9004014?hl=en) |
| [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) | Versioned CSV, Parquet or ZIP downloads | Free plan | Assets under 2 GiB each | No | [Git LFS](https://docs.github.com/en/billing/concepts/product-billing/git-lfs) has separate quotas |
| [Google Sheets](https://workspace.google.com/products/sheets/) | Read-only browser table or export | Free plan | Personal Google account | No | Small tables. Publish a fixed snapshot separately. [Publishing](https://support.google.com/docs/answer/183965?hl=en) |
| [Backblaze B2](https://www.backblaze.com/docs/cloud-storage-about-backblaze-b2-cloud-storage) | S3-compatible dataset downloads | Metered free quota | First 10 GB of storage | No | Free egress tied to stored volume. [Pricing](https://www.backblaze.com/cloud-storage/pricing) |
| [Cloudflare R2](https://developers.cloudflare.com/r2/) | Large files and versioned download URLs | Metered free quota | 10 GB-month, request quotas | Yes | Public development URL rate-limited. [Pricing](https://developers.cloudflare.com/r2/pricing/) · [Public access](https://developers.cloudflare.com/r2/buckets/public-buckets/) |

**More options**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [GitLab Releases](https://docs.gitlab.com/user/project/releases/) | Tagged data files linked beside source | Free plan | Public project releases | No | Files need [public asset links](https://docs.gitlab.com/user/project/releases/release_fields/) |
| [Dropbox Basic](https://www.dropbox.com/en/basic) | Link-based previews and downloads | Free plan | 2 GB of storage | No | File sharing focus. Keep version metadata separately |
| [Microsoft OneDrive](https://www.microsoft.com/en-us/microsoft-365/onedrive/online-cloud-storage) | Link-based previews and downloads | Free plan | 5 GB shared with Microsoft services | No | Organization policies can block anonymous sharing. [Storage](https://support.microsoft.com/en-us/onedrive/microsoft-storage-faqs) |
| [Cloudflare Pages](https://pages.cloudflare.com/) | Custom dataset page and small files | Free plan | Static hosting | No | 25 MiB per file. [Limits](https://developers.cloudflare.com/pages/platform/limits/) |

For large shards compare [more object storage providers](02-databases-and-storage.md#object-storage-uploads-and-media) and estimate download traffic. For a custom preview site compare [static hosts](01-web-apps-and-apis.md#static-frontends).

## Query and API access

**Top picks**

| Provider | Supports | Access type | Included usage or credit | Card needed | Main limit |
| --- | --- | --- | --- | --- | --- |
| [Hugging Face Dataset Viewer](https://huggingface.co/docs/dataset-viewer/index) | Read API, rows, splits, Parquet exports | Free plan | Compatible public Hub datasets | No | Dataset format and API limits |
| [DuckDB-Wasm](https://duckdb.org/docs/stable/clients/wasm/overview) | Browser SQL over supported data files | Bring your own compute | Judge-device compute | N/A | Browser memory and cross-origin file access |
| [Datasette](https://datasette.io/) | SQLite browser, SQL and JSON API | Bring your own compute | Software, host separately | N/A | Supply a host and bounded read access |
| [Google BigQuery Sandbox](https://docs.cloud.google.com/bigquery/docs/sandbox) | SQL exploration and sample tables | Free plan | 10 GB storage, 1 TB query processing/month | No | Tables expire after 60 days. Judge needs Google Cloud access |

## What to put on the dataset page

1. State what a row or file represents, the data source, collection dates, languages, row or file counts, and how the splits were made. List field types, labels, units, missing values, and known gaps. Use UTF-8 for Macedonian Cyrillic text.
2. Include provenance, redistribution permissions, the dataset license, the exact version, and a citation. Document transformations and link code for cleaning or anonymizing data when it can be released. Use a dataset card to make this information visible beside the files. [Dataset card guide](https://huggingface.co/docs/hub/datasets-cards)
3. Include an immediately usable sample, one loading command or notebook, and the expected first output. For large files, specify total size, format, shard layout, and checksums when useful.
4. Check the exported files and metadata for identifying details. Follow the dataset’s redistribution terms. A gated Hub dataset requires a judge account and an access request, so verify that path and provide a permitted preview. [Gated datasets](https://huggingface.co/docs/hub/datasets-gated)

Use [the judge handoff template](07-judge-access-and-submission.md) to share a download, a preview, and any access instructions together.
