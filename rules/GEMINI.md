# Explainer Video (SpeedPainter) — Gemini CLI Context

Use the connected `explainer-video` remote MCP server (`https://api.speedpainter.org/mcp`) when the user wants to turn text, notes, URLs, Markdown files, PDFs, or documents into a narrated hand-drawn explainer or whiteboard video.

## Recommended Workflow

1. **Read source material locally first**: Extract the relevant text or outline locally; never upload raw private documents when only the script or summary is needed.
2. **Check account balance when asked or before large renders**: Call `get_explainer_credits` (read-only).
3. **Default one-step generation**: Call `create_explainer_video` with the extracted source text and optional parameters (`durationSeconds` 5–300, default 60; `aspectRatio` `16:9` | `9:16` | `1:1` | `4:5`; `language`; `voiceId`; `subtitles` default `burn`).
4. **Poll until complete**: Call `get_explainer_task` with `taskId` and `waitSeconds: 20` until the task reaches a terminal status, then share the resulting `videoUrl` and subtitle URL directly with the user.
5. **Cancellation**: Only call `cancel_explainer_task` when the user explicitly asks to stop a queued or running render (reserved credits are refunded automatically).
6. **Advanced scene-by-scene workflow**: Use `prepare_explainer_asset_upload` -> `import_explainer_assets` -> `get_explainer_asset_import` -> `validate_explainer_manifest` -> `render_explainer` when the user wants custom illustrations or deterministic manifest control.
