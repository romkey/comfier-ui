# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/), and the project uses semantic versioning based on git tags.

## [Unreleased]

### Upgrade notes
- **PostgreSQL 19**: the bundled Postgres can't read version 18 data, so existing production deployments need a dump
  and restore. See `docs/POSTGRES_UPGRADE.md` before pulling the new compose file.

### Security
- Ruby 4.0.10, fixing CVE-2026-132825, plus addressable 2.10.0 and brakeman 8.1.1.
- Rails 8.1.4.1 (security release), plus updates to every other gem, including crass 1.0.8, and Ruby 4.0.9.

### Added
- **Monitoring**: Prometheus metrics at `/metrics`, turned on by setting `METRICS_TOKEN` and read with that token
  as a bearer token. Covers users and how many are active, generations by kind, workflow, status and server,
  failures and cancellations, run, queue and total time histograms, each server's state, memory and disk, model
  downloads, content reports, chat, storage, the activity log as counters, and Sidekiq. See `docs/METRICS.md`.
- **Audio**: YuE2 on the Mac agent, with vocal/instrumental presets, optional ABC score conditioning,
  pinned MLX weights, and 48 kHz stereo WAV output. A separate Python 3.12 environment keeps YuE2
  compatible with the existing MiniMax runtime; see the agent README for setup. Workflow JSON also exposes
  independent score/audio sampling and repetition controls with validated token budgets and documented defaults.
- **Audio**: result pages play audio through a waveform player with seeking, keyboard control, timestamps, playback
  speed and mute, on your own, shared and public result pages. A track's waveform is prepared once on the server the
  first time it's opened, a playing song carries on through page refreshes, and the browser's own controls stay
  when a waveform can't be made. Result grids keep their compact controls.
- **Music style presets**: save private, named music style descriptions under Settings and apply editable copies on
  Audio without changing lyrics or saved presets. The studio style picker sits in its own box above the form, and
  Audio offers a create button when no music styles are saved (#158).
- **Audio**: native MiniMax Music 3 on Apple Silicon through the `mlx_audio` agent engine, with
  fixed 60-second vocal/instrumental presets, pinned BF16 weights, cancellable jobs, lossless WAV
  output and optional MP3 export. Semantic/acoustic guidance and top-k are set directly in recipe JSON; unrelated
  guidance, resolution and frame-rate fields are hidden for MLX audio. Existing ComfyUI workflows remain unchanged.
- **Servers**: **Model overrides** let a server use its own version of a model file a workflow names, such as fp16
  weights on a Jetson Thor where fp8 gives static noise, or a smaller file on a card with less memory. Choose
  **Model overrides** on the server's page, pick the file, and give the replacement's name and download link, for every
  workflow or just one. The server downloads the replacement and its jobs load it instead, while other servers keep
  the original. Comfier looks up the file's size and checksum, jobs already waiting for downloads there switch to the
  new file, and a GGUF replacement in a node that can't load GGUF shows as a blocked reason. A workflow's requirements
  page lists what each server uses instead. Agent servers only.
- **Servers**: Delete models from an agent server, or reload them (delete, then download again): files ticked under
  **Installed**, one workflow's models from its **⋯** menu, or every workflow's at once. A workflow's requirements
  page does the same on one server or all of them. Models other workflows also use are deleted all the same.
  **Cancel all** under **Downloads** stops every download on the server. Deletes go to the agent as a new
  `model.delete` message (agent 0.4.15): it removes files only from ComfyUI's model folders, and model files only,
  and removes mflux and MLX video models from the Hugging Face cache. Servers have to allow model downloads.
- **MLX video**: LTX-2.5 distilled presets (from text, and from an image), the model ComfyUI's LTX-2.5 template
  runs. LTX-2.5 follows prompts far better than LTX-2.3, mostly thanks to its Gemma 4 text encoder, and the
  presets make sound too. The agent now installs mlx-video from Blaizzy/mlx-video#52, which adds LTX-2.5 and
  isn't merged upstream yet; reinstall the agent with `[mac]` or `[video]` to get it. `Lightricks/LTX-2.5` is
  gated: accept its terms on Hugging Face and run `hf auth login` on each Mac. Downloads fetch only the files the
  distilled pipeline reads (about 73 GB of the repo's 200 GB). LTX-2.5 recipes can't name a `text_encoder_repo`.
- **MLX video**: LTX-2.5 8-bit presets for Macs with 48 GB or more. `"quantize": 8` in an LTX-2.5 recipe has the
  agent quantize the weights as they load; a 5-second 1280×704 video then peaks at about 29 GB and looks the same.
  The first job saves the quantized weights in `~/.comfier/quantized` (about 34 GB) and later jobs load those.
  The agent also caps MLX's buffer cache for video jobs, which brings full-precision LTX-2.5 from 69 GB to 46 GB.
- **Code of Conduct**: The privacy notice now also asks everyone to agree to the PDX Hackerspace Code of Conduct. It
  sums the code up in a few lines, links to the full PDF, and offers **I Understand and Agree** or **I Do Not Agree**,
  which signs the user out and sends them to a page admins choose (Disney's home page by default). Admins set both
  links under Settings → Code of Conduct & privacy. Upgrading replaces the notice's wording and asks everyone to agree
  again.
- **Audio**: **Create album art** on a finished audio result queues a square cover image from the track's
  description and lyrics, and the cover then shows in the track's player on its page, in Results, and on shared and
  public pages. Admins choose the image style and edit the prompt under Settings → Album art.
- **Video**: **Write a script** under the description asks Chat to turn the idea into a script sized to the chosen
  length and shape, and writes it into the description without leaving the page. It shows progress with a Cancel
  button, retries once if Chat fails, and offers Undo. Admins edit the message it sends under Settings → Chat.
- **3D results**: Agent servers render a 1024×1024 preview image of a job's first 3D model and upload it with the
  results, so 3D work shows a picture in Results, on its page, and on shared and public pages instead of a file icon.
  The agent draws it on the CPU with `trimesh` (which ComfyUI's 3D nodes usually install) and skips it when that
  isn't available or the model can't be read; FBX isn't supported. Older agents and older Comfier servers carry on
  without previews. `AGENT_MAX_PREVIEW_MB` (default 25) caps the upload.
- **Message of the day**: Admins set a banner under Settings → Message of the day. It shows at the top of every
  page for signed-in users, who can dismiss it; changing the text shows it to everyone again.
- **Servers**: Owners and admins turn individual styles on or off per server from the server page's Styles table.
  Turned-off styles can't be picked for that server in the studio, jobs don't route there, and jobs for that style
  still waiting on the server move elsewhere (pinned ones fail with the reason).

- **Servers**: Each agent server's Status card shows the agent version it runs, with **Update available** when this
  Comfier ships a newer agent and **Newer than Comfier** when the server's agent is ahead and Comfier needs
  updating. Admins see the same flag in Settings → Backends, the agent logs its version when ComfyUI starts, and the
  Comfier panel in ComfyUI shows it. The agent is now version 0.2.0, so every agent installed before this reports as
  out of date.

### Changed
- **Results**: A result's page shows **Delete** as a button instead of a **⋯** menu holding only that, and the
  Public links page does the same for **Revoke all public links** and each link's **Revoke**.
- **Servers**: The server page's Styles table is now **Workflows**, grouped under Image, Video, Audio and 3D Model
  and sorted alphabetically within each. Its **Turn off**/**Turn on** buttons are now **Disable**/**Enable**,
  a disabled workflow shows a red dot instead of an **Off** badge, and the activity log records new changes as
  "Disabled …"/"Enabled …".
- **Settings**: `GENERATION_TIMEOUT_MINUTES` is removed; time limits are set under Settings instead.
- **Servers**: The "Styles it runs" allowlist in server settings is replaced by the per-style toggles. Existing
  allowlists are converted to the equivalent turned-off styles, and styles added later now run everywhere by default.

### Fixed
- **Servers**: **Download** and **Download all** on a server page now queue the same files a job would: a Mac's fp16
  stand-in is converted as it downloads instead of arriving as the fp8 file, and every file keeps its checksum and
  size, so the agent verifies it and the progress bar has a total. **Download all** also fetches files for workflows
  still waiting on something else, such as a missing node type.
- **Agent servers**: A job given up on after its server dropped out no longer just says the server went offline. It
  names the server and says what happened: it lost its connection, stayed connected but stopped sending statuses,
  or reconnected without the job (its agent or ComfyUI restarted). Servers on an older agent also get a hint to
  update it.
- **Servers**: When a server can't delete models (its agent is older than 0.4.15, or it doesn't allow model
  downloads), the **Workflows** and **Installed** sections now say why instead of silently leaving out the delete
  and reload actions. **Delete selected** under **Installed** is a button rather than a **⋯** menu holding only it.
- **mflux**: Installing or reinstalling the agent no longer breaks mflux. Pillow 13.0.0 fails to import on
  Python 3.12 (`cannot import name '_IntegralLike' from 'numbers'`), which stopped every mflux job and download, so
  the agent now asks for Pillow below 13. Reinstall the agent to get Pillow 12. Agent 0.4.12.
- **Model downloads**: An agent running outside ComfyUI knows all of ComfyUI's current model folders, so files for
  `latent_upscale_models` (LTX's upscalers), `model_patches`, `audio_encoders` and the rest are no longer refused as
  an unknown folder. A configured models folder that lacks one of them takes the download and creates it. Comfier
  also recognizes `LatentUpscaleModelLoader` when listing a workflow's models.
- **Video**: Videos no longer go blank when you press play. Result files now come from Comfier at URLs that
  don't expire and are only served to people who may see the result. Active Storage's links stopped working five
  minutes after a video was first viewed, so playing, seeking, or looping after that showed the page background.
  The Docker image now runs Thruster in front of Puma so streaming video doesn't tie up the web server; see
  "Serving results" in the README for nginx and `SENDFILE_HEADER`.
- **Video**: Finished videos are checked when they arrive and made playable in every browser: H.264 with AAC in an
  MP4 that can start playing before it has fully downloaded. Files that only need their index moved are remuxed
  without re-encoding; others are re-encoded. `VIDEO_NORMALIZE` (`transcode`, `remux`, `off`) controls it. Video
  players now have their final shape before they load, and video cards in Results show the clip's length. Agent
  0.4.9 moves mlx-video's index to the front before uploading.
- **Video**: Every result video is now looked after by the page itself. It loads however it arrived (a Turbo visit,
  Back and Forward, a live refresh of the page), retries once with a fresh request if the network drops it, and
  otherwise says it didn't load and offers **Reload**, instead of leaving an empty space. A video that hasn't
  drawn a frame is a black box. Admins see each failure under **Log** as "Video didn't play", with the browser's
  error code. Result pages also redraw less often while you watch, and the main video on a page starts
  downloading straight away so it's ready when you press play.
- Agreeing to the Code of Conduct and privacy notice from a stale copy of the page, such as going Back after
  **I Do Not Agree** signed you out, showed a 422 error. It now shows the notice again, and the page is no longer
  kept for the Back button.
- **Agent servers**: Long jobs were marked lost partway through, then cancelled on the server, which older agents
  reported as completed with nothing to show. A status after a short gap now clears the server's offline marker
  (before, the next late status expired its jobs at once instead of after the two-minute grace), job progress counts
  as a sign of life, and the agent no longer holds its heartbeat for up to five minutes waiting on a busy ComfyUI.
- **Agent servers**: A finished job could come back with no outputs because the agent read ComfyUI's history before
  ComfyUI had written it (ComfyUI reports success first, and can unload models before saving history). The agent now
  waits up to two minutes for the history entry.
- **Agent servers**: A completion with no outputs now fails the generation with the server's explanation instead of
  showing it as succeeded with nothing to see. One that arrives while the job is being cancelled counts as the
  cancel, since agents before the interrupt fix reported cancelled jobs that way.
- **Agent servers**: Viewing a running agent job no longer queues HTTP polls that fail with "not an HTTP URI".
- **Workflows**: Long runs on agent servers were always stopped after one hour. Admins now set time limits per
  page under Settings → **Time limits** (defaults: image 20 minutes, video 4 hours, audio 30 minutes, 3D 1 hour),
  and can give a style its own **Time limit** on its workflow page, which also overrides the estimate-based limit.
- **Servers**: The Styles table no longer goes blank when the agent reports back after **Re-scan**. Turbo had left
  the frame's `src` pointing at the POST-only `rescan` URL, so the live reload hit a 404; `frame-refresh` now reloads
  from its declared URL.
- **Servers**: Styles **Re-scan** preserves the “Re-scanning…” state until fresh inventory arrives, live frame
  reloads no longer show “Content missing”, and style availability recomputes on every agent inventory message even
  when the model list hash is unchanged.
- **Servers**: Targeted Turbo Frame refresh restores `src` and forces a frame reload so styles and downloads stay
  current after lazy load strips the frame URL; all `frame-refresh` controllers now block Turbo's default targeted
  refresh so sibling frames cannot leave a `src`-less frame showing "Content missing" after Re-scan.
- **Workflows / servers**: Model download refresh streams target `workflow_models` and the downloads frame so
  layout `:queue` refreshes still update the server page while the workflow editor reloads models via stored frame `src`.
- **Servers**: Style availability treats cached ComfyUI `object_info` as authoritative for installed custom nodes,
  syncs node types when it arrives, and reads required nodes from the live workflow graph.

## [v0.12.8] - 2026-10-05

### Added
- **Servers**: **Re-scan** on an agent server’s Styles table asks Comfier Agent to refresh inventory and updates
  availability in place (no full page reload).

## [v0.12.7] - 2026-10-03

### Added
- **Servers**: Styles that need downloads show how many models are already on the server (for example, 2 of 5
  downloaded). Owners can clear finished entries from the server download log.

## [v0.12.6] - 2026-10-03

### Fixed
- **Comfier Agent**: Ruff lint fixes in the model download manager (CI on `main`).

## [v0.12.5] - 2026-10-03

### Added
- **Comfier Agent**: Hugging Face Hub downloads default to the `hf` CLI (with HTTP fallback), honoring
  `HF_ENDPOINT` and the Hub token. The Comfier panel configures CLI use and download concurrency (0 = unlimited).
- **Servers**: **Download all** queues every missing installable model across styles on an agent server.

## [v0.12.3] - 2026-10-02

### Added
- **Model downloads**: Comfier Agent and the Comfier downloader node honor `HF_ENDPOINT` on the ComfyUI machine,
  rewriting Hugging Face Hub URLs through a caching proxy while forwarding `HF_TOKEN` (and optional `HF_PROXY_TOKEN`).

## [v0.9.2] - 2026-09-28

### Fixed
- **Chat**: Auto-scroll when new messages stream in (listen for Turbo streams on `document`).
- **Chat**: Model picker keeps the full LiteLLM catalog after each reply instead of collapsing to the default model.

## [v0.9.1] - 2026-09-28

### Fixed
- **Chat**: Send works again after the first reply (Turbo composer updates kept the wrong DOM target).

## [v0.9.0] - 2026-09-28

### Changed
- GitHub Actions workflows run on `ubuntu-26.04` instead of the migrating `ubuntu-latest` image.

### Fixed
- Chat notice link URLs are validated as full `http`/`https` URLs (Brakeman `ValidationRegex`).

## [v0.8.0] - 2026-09-28

### Added
- **Comfier Agent**: ComfyUI servers connect outbound to Comfier for job routing, sharing, model downloads, and queue
  estimates. Members can register agent servers under **Servers** when admins allow it.
- **Chat** tab (after 3D Model) when LiteLLM is configured: saved conversations, model picker fed from the proxy,
  image upload for vision models, and async replies via Sidekiq.
- **Settings → Chat** (admins): default model for new conversations and an optional notice at the top of Chat with a
  link to a more capable chat system elsewhere.

## [v0.4.4] - 2026-09-26

### Fixed
- **Suggest placeholders** accepts more LiteLLM reply shapes (top-level workflow JSON, array wrappers, and
  JSON-encoded workflow strings) instead of failing while parsing the response.

## [v0.4.3] - 2026-09-26

### Fixed
- **Suggest placeholders** no longer returns HTTP 500 when the model reply has unexpected node shapes; errors show
  in the debug panel instead.

## [v0.4.2] - 2026-09-26

### Changed
- **Suggest placeholders** now updates the workflow form in place via Turbo Stream instead of reloading the page.
  Each run shows the LiteLLM request (model, endpoint, system prompt, user message) and the raw reply for debugging.

## [v0.4.1] - 2026-09-26

### Added
- Backends can opt in to deleting uploaded inputs, generated files, previews, and ComfyUI history after each run
  finishes. File deletion uses the Comfier downloader node; without it, only the history entry is cleared.

### Fixed
- **Suggest placeholders** on the workflow form hit the wrong route and returned 404 on existing workflows.

## [v0.4.0] - 2026-09-26

### Added
- Workflow assistant for admins: upload ComfyUI's API and regular exports together, optionally ask LiteLLM to suggest
  `{{placeholders}}` in the API JSON, and edit the assistant prompt under Settings → Workflow assistant.
  Configure `LITELLM_URL`, `LITELLM_API_KEY` and `LITELLM_MODEL` in `.env`.

## [v0.3.1] - 2026-09-25

### Fixed
- No notification was sent for generations queued with "Share result with everyone". Comfier now also logs when a
  user has notifications on but the server or their account can't deliver them.

## [v0.3.0] - 2026-09-25

### Fixed
- Generated images 404 in production when web and Sidekiq did not share the same Active Storage volume. Documented
  the requirement and added Sidekiq startup logging for Redis connectivity.
- Generations that finished on ComfyUI but stayed "Generating" in Comfier: polling now checks ComfyUI's queue, falls back through recent history, fails clearly when history never arrives, and stops retrying forever when output downloads fail. Opening a result or studio page re-schedules polling for stuck jobs.

### Added
- Notifications by email and/or Slack direct message when a generation finishes, fails or is cancelled, chosen
  under Settings → Notifications, optionally with the finished file attached. Email addresses and Slack accounts come
  from Authentik (a new `slack` scope); admins configure SMTP and the Slack bot in `.env`.
- Processing timestamps on generations: when ComfyUI started and finished executing a workflow, plus derived queue wait and processing durations. Queue estimates now prefer actual processing time over end-to-end elapsed time.
- Site footer with a GitHub link and the running app version.
- Cancel for queued and running generations: users can stop their own jobs, admins can stop any job. Comfier asks ComfyUI to dequeue or interrupt the prompt when it was already submitted.
- Sign-in with Authentik (OpenID Connect). Members of the admin group in Authentik become admins automatically.
- Image, Video, Audio and 3D Model pages: a prompt box, shape picker, optional "avoid" text, seed, length and input
  image, showing only the fields the chosen style needs.
- Results page with filters by kind and status, live-updating cards, a detail page with download, run again, tweak,
  retry and delete.
- Settings for everyone: default shape, things to always avoid, and a preferred server when there is more than one.
- Admin settings for ComfyUI backends: add several servers, check they're reachable, keep API tokens encrypted, and
  have jobs sent to the least busy one.
- Admin settings for workflows: upload or paste a ComfyUI API-format workflow, mark inputs with placeholders, set
  base resolution and frame rate, and order the styles users can pick from.
- A "Needs attention" section in admin settings that flags pages with no workflow and unreachable backends.
- Developer sign-in for local development: one email/password account set in `.env`, with a configurable name and
  admin flag, so a dev instance can run without Authentik.
- Model checks for workflows. Comfier works out which model files a workflow loads, lets admins add download links
  (typed in, or picked up from ComfyUI's regular export), and shows which backends have each file. Jobs only go to
  backends that have every model the chosen style needs, and missing models appear under "Needs attention".
- One-click model installs from the workflow page, with live progress. Downloads go through a small ComfyUI custom
  node that ships with Comfier (`comfyui/comfier_downloader`), or through ComfyUI-Manager for files in its catalog.
- Saving a workflow now returns to its page, so the model check is right there.
- Privacy notice every user must agree to before using Comfier. Admins can edit it under Settings → Privacy notice,
  and choose whether a wording change should ask everyone to agree again.
- Richer studio inputs when a workflow uses the matching placeholders: Quality (steps), Prompt strength (CFG),
  reference strength (denoise), lyrics, batch count, and clearer reference-image labels per page.
- **Use as reference** on image results, to start a new generation from an old output.
- **Shared** gallery: members can share finished results with everyone, optionally including the prompt and/or
  reference image. Admins can remove shares.
- **Queue** page with live updates and time estimates per job and for the whole queue, based on recent run times.
- Results show which workflow style was used (even after the workflow is removed).
- Workflow file upload fixed: exported JSON files upload correctly instead of producing a parse error.
- Workflows can be deleted from their own page as well as the list; the confirmation says how many past results stay.
- The workflow page lists models that won't install, with the reason and what to do, instead of hiding it in a
  tooltip. Install only counts files the backend can actually fetch.
- Backends with only ComfyUI-Manager: Comfier reads Manager's catalog (including subfolder and default-folder
  entries) and only offers files that are in it, using the catalog's link when the workflow has none.
- Hugging Face `/blob/` page links are turned into `/resolve/` file links, and the downloader node refuses web pages
  instead of saving them as model files.
- The test suite refuses to run against any database whose name doesn't end in `_test`.
- README badges for Tests, Lint, Security, Ruby, Rails, ComfyUI and MIT license. CI split into three workflows for
  separate status badges. MIT [LICENSE](LICENSE) added.
- Agreeing to the privacy notice works even if the user's other settings no longer validate.

## [v0.1.4] - 2026-09-25

### Added
- GitHub Actions workflows that build and publish Docker images to GHCR: [Staging](.github/workflows/staging.yml) on
  pushes to `staging`, and [Release](.github/workflows/release.yml) (manual on `main`) for production tags.
- `image_processing` gem (libvips) for Active Storage image variants.

### Changed
- PostgreSQL connection settings use `POSTGRES_*` variables in `.env` instead of hardcoded compose values.
