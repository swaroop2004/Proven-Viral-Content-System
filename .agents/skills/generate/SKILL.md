---
name: generate
description: >-
  Generate viral video content via Magic Hour text-to-video API. Builds detailed
  prompts from project ideas, checks the credit estimate, requires spend
  confirmation, polls job status, and saves outputs. Use when the user runs
  /generate or wants to create videos from saved ideas.
disable-model-invocation: true
---

# Generate Content

Turn saved content ideas into Magic Hour videos.

## Before you start

### 1. Verify API key

```bash
python scripts/magichour_video.py check-key
```

If missing, stop and instruct:

> Magic Hour API key not configured. Add to `.env`:
> ```
> MAGIC_HOUR_API_KEY=your_key_here
> ```
> Get your [Magic Hour](https://manicule.link/srp) API key. Use coupon code **`FIRSTAPI`** for free credits.

Optional: Magic Hour **docs MCP** (`https://docs.magichour.ai/mcp`) helps look up current models/pricing — it does **not** generate videos.

### 2. Select project

`python scripts/profile_store.py list` — ask if multiple.

### 3. Select idea

List ideas in `projects/<slug>/ideas/`. If none, offer to run `/research-ideas` or `/brainstorm` first.

## Generation workflow

```
Generate Progress:
- [ ] API key verified
- [ ] Project + idea selected
- [ ] Resolve input dependencies
- [ ] Build detailed prompt
- [ ] Preview + credit estimate
- [ ] User confirms spend
- [ ] Submit API job
- [ ] Poll + download
- [ ] Save manifest
- [ ] Offer generate more
```

## Build detailed prompt

Expand the idea into a production-ready Magic Hour prompt (1–2000 chars). See [prompt-templates.md](references/prompt-templates.md).

Include:
- Scene description (subject, action, environment)
- Camera movement
- Lighting / mood
- Style (cinematic, animated, etc.)

Map params from idea or content type defaults. Validate against current model constraints — see [magichour-api.md](references/magichour-api.md).

## Input dependencies

If `requires_input` is non-empty:

> This idea needs: **[logo.png, product-screenshot.png]**. Please add files to `projects/<slug>/input/` and confirm when ready.

For text-to-video, inputs are usually not required. If using image-to-video in future, handle uploads per Magic Hour docs.

## Preview and credit estimate

```bash
python scripts/magichour_video.py preview \
  --project <slug> \
  --idea ideas/<idea-file>.json \
  --estimate
```

Use `credit_estimate.value` from the preview. If the lookup fails, stop and explain the error. Run the estimate again after any settings change. Omit `--estimate` for an offline preview without a price.

Present to user:

> **Generation preview**
> - Prompt: [truncated prompt]
> - Model: [model], [duration]s, [aspect_ratio], [resolution], audio: [on/off]
> - **Estimated cost at submission** is [X] credits. This estimate does not check your plan or balance.
>
> Proceed? This will spend credits. **(yes / no / adjust params)**

**Never submit without explicit yes.** If this job could trigger [Auto Reload](https://docs.magichour.ai/billing/overview#auto-reload), get separate approval for the credit pack purchase before submitting. If unsure, ask the user to check their settings first.

## Submit generation

```bash
python scripts/magichour_video.py generate \
  --project <slug> \
  --idea ideas/<idea-file>.json \
  --confirm-spend
```

Script will:
1. POST `/v1/text-to-video` and save `create_response.id` in the run's `manifest.json`
2. Poll `GET /v1/video-projects/{id}` (~5s intervals, bounded timeout)
3. Download MP4 to `projects/<slug>/output/<timestamp>/`
4. Update the manifest with status, credits charged, and local download paths

## After generation

Confirm the file was saved before reporting success.

> Video saved to `projects/<slug>/output/<timestamp>/output.mp4`
> Credits charged: **[final]** (initial estimate was **[initial]**)
>
> What next?
> 1. **Generate another** — pick a different idea or tweak this one
> 2. **Brainstorm more** — `/brainstorm`
> 3. **Research more** — `/research-ideas`

## Error handling

| Status | Action |
|--------|--------|
| 401 | Invalid API key — check `.env` |
| 402 | Check the API message for insufficient credits or a plan restriction. |
| 422 | Invalid params — adjust model/duration/resolution |
| Job error | Show error from API; failed jobs are refunded |
| Timeout or interrupted download | Use `create_response.id` from the run's manifest to [check the same project](https://docs.magichour.ai/api-reference/video-projects/get-video-details). When complete, download from `downloads[].url`. If the ID is missing, check the account's project history. Do not rerun `generate`. |

## Rules

- Always preview before generate.
- Always require an explicit user yes and `--confirm-spend`.
- Download promptly — URLs expire (~24h).
- Do not expose API key in logs or manifests.
- Re-check model capabilities from docs when params fail validation.

## References

- [Prompt templates](references/prompt-templates.md)
- [Magic Hour API notes](references/magichour-api.md)
