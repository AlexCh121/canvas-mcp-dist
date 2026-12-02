# Infinite Canvas MCP 0.1.14 — release candidate

This candidate synchronizes the local 0.1.13 implementation with public distribution. It includes the receipt/recovery fixes, empty speech-audio nodes, video sound configuration and complete pre-generation speech settings added after public 0.1.10. Version 0.1.14 is a new immutable distribution build, not a replacement for any private 0.1.13 archive. The stable default remains selected by the repository's `latest.json`.

## Requirements and installation

Use Node.js 22+, a local Codex CLI, and your authorized signed-in Canvas browser on the same computer. Download `qorigin-canvas-mcp-0.1.14.tgz` and `SHA256SUMS-0.1.14` from this candidate's Release or repository. This package is not published to npm.

Before upgrading, stop the old Bridge. Preserve its private state directory, authorized upload folders and the exact Origin derived from your actual Canvas URL. Restart both the MCP client and Bridge after installing; reconnecting an old process does not reload tools.

```bash
CANVAS_URL='PASTE_YOUR_CANVAS_URL_HERE'
CANVAS_ORIGIN="$(node -p 'new URL(process.argv[1]).origin' "$CANVAS_URL")"
shasum -a 256 -c SHA256SUMS-0.1.14
npm install -g ./qorigin-canvas-mcp-0.1.14.tgz
codex mcp add huihui-canvas -- qorigin-canvas-mcp mcp
QORIGIN_CANVAS_ORIGINS="$CANVAS_ORIGIN" qorigin-canvas-mcp serve
```

Update an existing `huihui-canvas` registration rather than duplicating it. Keep the Bridge running. Preserve valid pairing; when fresh pairing is required, enter the one-use code in Canvas Assistant → Codex. Call `canvas_list_connections`, then explicitly select the intended connection using `canvas_select_connection`. Reuse the original `QORIGIN_CANVAS_MCP_HOME` when one was configured. Never use a wildcard Origin. Authorize local material directories separately with `serve --upload-root /absolute/path/to/materials` before uploads.

## Newer capabilities

- The package exposes 52 tools. Verify discovery of `canvas_create_audio_node`, `canvas_get_audio_configuration`, `canvas_list_audio_voices` and `canvas_configure_audio_node` after reloading the client.
- Read the current team's generation options before choosing models. Audio creation makes an empty speech node, without generating or spending credits. It requires an available authorized default speech model.
- Complete audio configuration requires `audio_configuration_v2` from both Web and Canvas Service. Read text in revision-bound Unicode code-point pages; follow voice-directory pagination. Save model, text, existing voice, format, speed, volume, pitch and emotion. Omitted settings are preserved subject to model-dependent validation/reset rules. This does not add audio generation, voice design or cloning.
- Video `generateAudio` configuration follows the selected model's sound/input constraints. Omitting it preserves the existing setting. It is not a promise that every video model supports a sound switch.
- Receipt reconciliation preserves the original operation ID; uncertain results never authorize another paid submission. Query generation completion and persisted media separately from submission acceptance.
- Query `canvas_get_mcp_capabilities` before graph/group work. Group support still requires the Bridge/Web/Service capability intersection and service flags. Collaboration-B availability depends on matching deployed Web/Service support; installing this package alone cannot enable it.

## Validation and limits

The underlying 0.1.13 development record documents real DEV audio-setting save/readback and refresh recovery. Those historical checks are not a new acceptance of this archive, all accounts/models, production deployment, paid generation, long-duration disconnects or every permission/concurrency scenario. See [release notes](RELEASE-NOTES.md) for the exact publication checks.

No server deployment, migration, paid model request or unattended execution is part of this distribution update. Keep the browser open. Diagnose offline connections using the original connection ID; only confirmed authorization expiry calls for re-pairing. Existing installation guidance for bounded uploads, operation IDs, quotes and Canvas-side paid confirmation remains applicable.
