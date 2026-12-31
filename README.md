<p align="center">
  <img src="web/assets/nimoteshot-logo.svg" alt="NimoteShot" width="320">
</p>

<h1 align="center">NimoteShot</h1>

<p align="center"><strong>App Store &amp; Google Play Screenshot Generator</strong></p>

<p align="center">Turn app captures into localized marketing screenshots for iPhone, iPad and Android. Generate batches on Apify or refine your copy and layouts in the open-source local editor.</p>

<p align="center"><code>Python 3.11+</code> · Linux / macOS / Windows · 17 output languages · AGPLv3+</p>

<p align="center">English · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.es.md">Español</a></p>

<p align="center"><strong><a href="https://apify.com/nimoteshot/apify-nimoteshot">Run on Apify</a></strong> · <a href="#run-locally">Run locally</a> · <a href="#from-capture-to-store-artwork">See the workflow</a> · <a href="#languages">Languages</a> · <a href="#build-with-us">Contribute</a></p>

<p align="center">
  <img src="web/assets/redefine_promotion.png" alt="NimoteShot live screenshot editor showing mixed English and Chinese title edits beside the rendered App Store preview" width="560" style="border: 1px solid var(--color-border-default); border-radius: 12px; box-shadow: 0 8px 24px rgba(140, 149, 159, 0.2);">
</p>

<p align="center"><em>Edit the title, subtitle or layout beside the result. Changes update the affected previews locally, without another AI call.</em></p>

## Quick start

### Run on Apify

Use the hosted Actor to generate store screenshots in your browser or automate batches via REST or MCP. An Apify account is all you need to start in the browser.

1. Sign in and open [NimoteShot in Apify Console](https://console.apify.com/actors/5Y7xFmgoMM61gOeSP/input). Keep the bundled **Daymark** demo enabled and leave the screenshot fields empty. Select **iOS**, **English (en-US)**, **Manual** copy, **PNG**, and **Include ZIP**.
2. Set **Maximum images** to **1** and **Maximum charge** to **USD 0.19** in the run options, then click **Start**.
3. When the run succeeds, open **Output** for the image link, or download `SCREENSHOTS.zip` from **Storage → Key-value store**.

**Use your own screenshots.** Select **Upload files from your computer**, start the run, then use the one-time link in the run status to upload up to five PNG or JPEG captures. You can also paste public HTTPS image URLs or signed Apify record URLs. For unsigned private Apify record URLs, grant **Read** access to the source store under `sourceStores`. Set your app name, device preset, languages, and copy before starting.

The Actor exports iPhone (1320 × 2868), iPad (2064 × 2752), and Android (1080 × 1920) portrait images in PNG or JPEG. Choose up to four locales and generate up to 30 images per run. Each delivered image costs **USD 0.19** under Apify pay-per-event pricing. Manual copy works within available Apify credits and limits. AI copy uses DeepSeek Flash by default and requires a paid Apify plan. [Pricing](https://apify.com/nimoteshot/apify-nimoteshot/pricing)

<details>
<summary>REST API and MCP</summary>

Set `APIFY_TOKEN` in your environment using your Apify API token. Start a one-image demo run with a USD 0.19 cap.

```bash
curl --fail-with-body --silent --show-error \
  -X POST \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"useDemo":true,"platforms":["ios"],"languages":["en-US"],"copyMode":"manual","outputFormat":"png","includeZip":true,"maxImages":1}' \
  "https://api.apify.com/v2/actors/nimoteshot~apify-nimoteshot/runs?maxTotalChargeUsd=0.19"
```

Poll `GET /v2/actor-runs/<RUN_ID>` with the same token until the status is `SUCCEEDED`. Read `GET /v2/datasets/<defaultDatasetId>/items` for image links or download `GET /v2/key-value-stores/<defaultKeyValueStoreId>/records/SCREENSHOTS.zip`. In [Apify MCP](https://mcp.apify.com), call `nimoteshot/apify-nimoteshot` with the same JSON input and set `callOptions.maxTotalChargeUsd` to `0.19`.

[Actor documentation](https://apify.com/nimoteshot/apify-nimoteshot) · [Ready-to-run tasks](https://apify.com/nimoteshot/apify-nimoteshot/examples) · [NimoteShot agent skill](https://github.com/mobiledevloperlab/nimoteshot-skills)

</details>

### Run locally

Install **Python 3.11 or newer**, then clone the repository:

```bash
git clone https://github.com/mobiledevloperlab/nimoteshot.git
cd nimoteshot
```

**Linux / macOS**

```bash
./install.sh
```

**Windows PowerShell**

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The installer creates `.venv`, installs dependencies and starts the studio. Open the **URL printed in your terminal**; the default is `http://127.0.0.1:8765`.

Choose **Manual design** to try the editor without a model key. For AI-assisted copy, select a provider, enter its credentials and run **Check model configuration**.

<details>
<summary>Manual installation, updates and startup options</summary>

```bash
python -m venv .venv
# Linux / macOS:
. .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1
python -m pip install -r store_screenshots/requirements.txt
python scripts/nimoteshot.py web
```

After updating the repository, reinstall the requirements and restart the studio. `--no-browser` starts without opening a browser; `--port 8766` sets a preferred port.

If the port is occupied, a verified idle studio from this checkout is shut down normally and replaced. Active tasks, other programs and older instances without verification stay running; the new studio selects a free local port. No process is force-killed.

</details>

## Why use NimoteShot?

- **Start with your actual product.** Upload real PNG, JPEG or WebP captures. The model drafts copy from visible features; your source screens become the artwork.
- **Keep control after generation.** Edit text, templates, color and order. Preview changes automatically, retry a failed preview, and export when the result is ready.
- **Prepare more than one listing.** Choose from 17 language versions and six device/orientation groups. Mixed Chinese/English input and common writing systems use bundled fonts.
- **Use it your way.** Work in the browser or CLI. Manual design needs no API key; AI analysis supports cloud and local vision providers. Rendering and ZIP packaging run locally.

NimoteShot is free, open-source software. Cloud model providers may charge separately for API usage.

## From capture to store artwork

<p align="center">
  <img src="web/assets/snapshot.png" alt="NimoteShot Screenshot Builder product-context step" width="760" style="border: 1px solid var(--color-border-default); border-radius: 12px; box-shadow: 0 8px 24px rgba(140, 149, 159, 0.2);">
</p>

<p align="center"><em>Start with product context, then move from real captures to polished store artwork.</em></p>

1. **Add your product.** Enter an app name and a short description or public HTTPS website. Upload 1–40 real captures.
2. **Choose the output.** Select languages, device sizes and a design direction. Use AI analysis or start with manual design.
3. **Preview and refine.** Edit each language version, adjust templates and compare the live result. Copy and per-screen layout edits render only the affected screens; global changes refresh the current preview set.
4. **Export PNG / ZIP.** Download validated RGB/sRGB images at the selected resolutions, together with an editable task configuration.

| Original app capture | Generated store screenshot |
| --- | --- |
| <img src="demo/nimotecode/originals/code-editor.png" alt="Original NimoteCode mobile code editor screenshot" width="220"> | <img src="demo/nimotecode/previews/01_feature.png" alt="NimoteCode App Store screenshot generated from the real code editor capture" width="220"> |

[Explore the NimoteCode demo](demo/nimotecode/) for more source captures and example artwork.

### Refine without starting over

**Copy version to edit** selects an independent language version. Each version keeps its edits; fonts follow the text you type, so an English field can also render Chinese. Select additional output languages in **Product context**. Languages added after planning start with clearly identified placeholder copy to edit or regenerate.

Optional adjustments explain their scope: **Regenerate copy** rewrites selected-language copy using saved visual evidence; **Recommend layouts** resets templates locally while keeping copy; **Analyze screenshots again** replaces the design through a new vision-model request.

## Languages

The output picker, copy-version selector, AI prompt, preview and export share the same **17-language catalog**:

| | Output languages |
| --- | --- |
| English + East Asia | English, Simplified Chinese, Traditional Chinese, Japanese, Korean |
| Europe and the Americas | Spanish, French, German, Brazilian Portuguese, Russian, Greek |
| South / Southeast Asia | Hindi, Bengali, Vietnamese, Thai |
| Middle East | Arabic, Hebrew |

English is included by default; choose the additional versions you need. The **interface** is available in English, Simplified Chinese, Japanese, Korean and Spanish.

Bundled fonts are selected by actual character coverage for app names, titles and subtitles. Preview and export use the same text rendering. IME composition completes before a preview request is scheduled. Complex scripts use [Pillow's libraqm shaping](https://pillow.readthedocs.io/en/stable/reference/ImageFont.html); unavailable shaping or unsupported character combinations produce a clear error instead of silent missing-glyph boxes.

Some macOS/Windows Pillow installations need a separate FriBiDi setup for complex scripts. Languages requiring unavailable shaping are disabled in the output picker with a setup link; English, Chinese, Japanese, Korean and other supported scripts remain usable. Check with `python -c "from PIL import features; print(features.check('raqm'))"` and follow [Pillow's installation guide](https://pillow.readthedocs.io/en/stable/installation/building-from-source.html) to enable it, then restart the studio.

## Formats and design

| Capability | Included |
| --- | --- |
| Input | 1–40 PNG, JPEG or WebP captures, grouped into up to 10 feature screens |
| Devices | iPhone, iPad and Android; portrait and landscape |
| Design | 4 base styles, 24 category palettes, design prompts and editable templates |
| Preview | Local rendering, updates for affected screens, stale-response protection and retry |
| Export | Multi-resolution PNGs, sRGB profiles, ZIP completeness checks and editable configuration |
| Traceability | Archived originals and a SHA-256 source manifest for every generated task |

Tasks are saved in `store_screenshots/runs/<task-id>/`. See [target definitions](store_screenshots/targets.json) for exact sizes. Review your copy and current [Apple screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/) / [Google Play image requirements](https://support.google.com/googleplay/android-developer/answer/9866151) before submission.

## Providers

Choose DeepSeek (default), Qwen, Zhipu GLM, Volcengine Ark, Tencent Hunyuan, OpenAI-compatible APIs, Gemini, Claude, Ollama or the signed-in Codex CLI integration. Availability depends on your selected model and account. The studio exposes provider setup and connection checks; [model presets](nimoteshot/models.json) are the configuration source.

Use a **vision-capable model** for screenshot analysis. Manual editing and export do not call a model. Configure cloud credentials in the studio or through environment variables / a local profile. See [provider setup details](docs/PROVIDERS.md).

## CLI

Put your captures in `screens/`, configure a provider, then generate:

```bash
.venv/bin/python scripts/nimoteshot.py configure \
  --provider qwen --prompt-api-key --verify

.venv/bin/python scripts/nimoteshot.py generate \
  --brand "My App" \
  --description "A mobile editor with SSH, Git and terminal tools" \
  --provider qwen --style editorial --locales zh-CN,fr-FR,ja-JP
```

On Windows, use `.venv\Scripts\python.exe` in place of `.venv/bin/python`. Run `python scripts/nimoteshot.py generate --help` for all output locale IDs and options. Re-render an edited task without AI:

```bash
python scripts/generate_store_screenshots.py \
  --config store_screenshots/runs/<task-id>/config.json --all
```

## Privacy and troubleshooting

The web service listens on localhost. Rendering stays on your computer; **AI analysis sends captures and product context to your selected provider**. Website input fetches that public page. Keys entered in the UI are kept in page memory unless you explicitly save configuration; saved profiles are plaintext files in your user configuration directory. Treat task folders and ZIPs as private.

| Problem | Try this |
| --- | --- |
| Missing Python / `venv` | Install Python 3.11+ with pip and venv support; rerun the installer. |
| Provider rejected a key or model | Check account access, model ID and endpoint, then run the model configuration check. |
| Preview fails or text is too long | Shorten the copy or adjust the layout; inspect the preview message and retry. Manual design remains available. |
| Old page or missing new languages | Update requirements, restart the service and open the printed URL in a new tab. |
| Port already occupied | Startup verifies an idle old studio or selects another port. Use the URL it prints. |

Use only captures you have permission to send. Review model-generated claims and translations before publishing. Keep keys and private captures out of Git. See the [security policy](.github/SECURITY.md) for the threat model and vulnerability-reporting instructions.

## Build with us

Useful contributions come in many forms:

- **Try it on your app.** [Report a reproducible bug](https://github.com/mobiledevloperlab/nimoteshot/issues/new/choose) with the command or UI steps, expected result and redacted error.
- **Improve a language or layout.** Help review translations, font behavior, device formats and templates. Discuss larger changes in an issue first.
- **Contribute code or docs.** Fork the repository and open a focused PR. [CONTRIBUTING.md](.github/CONTRIBUTING.md) covers setup, checks and review; draft PRs are welcome.

```bash
python -m pip install -r requirements-dev.txt
python -m ruff check .
python scripts/run_tests.py
python scripts/check_repository.py
```

The default suite uses synthetic data or bundled demo captures with mocked providers; real provider calls are opt-in. Browser and visual regression tests cover editing, language switching, previews and exports. See the [architecture and verification notes](docs/VISION_UPGRADE.md), [changelog](docs/CHANGELOG.md), [governance](docs/GOVERNANCE.md) and [code of conduct](.github/CODE_OF_CONDUCT.md).

## License

NimoteShot is licensed under the [GNU Affero General Public License v3.0 or later](LICENSE) (`AGPL-3.0-or-later`). Use, study, modify and share it under those terms. Modified versions offered over a network must provide their corresponding source as required by the license. Fonts and other third-party assets retain their own licenses; see [third-party notices](docs/THIRD_PARTY_NOTICES.md).
