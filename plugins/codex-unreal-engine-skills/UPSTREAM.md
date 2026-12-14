# Upstream and adaptation

Original: https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin
Reviewed upstream commit: `a6aa73ada02a9fb1f5415bec491f9942c519b297` (plugin manifest version 3.1.1).
Desktop adaptation version: 0.1.1, prepared on 2026-10-14.

This is a local adaptation, not an official Epic Games or OpenAI distribution.
The upstream MIT license is preserved verbatim in LICENSE. The original C++ and
Python fenced examples in create-toolset and unreal-skill are retained.

Changes: portable Agent Plugins manifests; local marketplace descriptor;
ChatGPT/Codex desktop skill metadata; configurable official first-setup defaults;
existing-configuration precedence; explicit compilation
authorization; serialized live calls; actual read-only MCP verification;
desktop-specific setup instructions replacing Claude client setup.

The Bash SessionStart hook is replaced by task-scoped skill guidance. There is
no auto-executing lifecycle hook or bundled build/test/cook runner.

On 2026-11-17 the adaptation incorporated the multi-editor guidance from
[upstream 3.1.2](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin/commit/0e27bde2b55c5d3f6948532f4296aaa3654d8f4b).
The client retains its Codex settings workflow. The version-aware discovery
instructions were checked separately against Epic's
[UE 5.8](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor?application_version=5.8)
and [UE 5.9 Preview](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor?application_version=5.9) documentation.

## Built-in workflows in 0.1.8

The three client entries `unreal-mcp`, `create-toolset` and `unreal-skill` adapt the MIT-licensed Epic GitHub repository above. The new [desktop lookup](skills/unreal-engine-workflows/SKILL.md), its reader and its workflow summaries are authored by this project.

The [shared catalog](skills/unreal-engine-workflows/references/shared.csv) was checked against UE 5.8.4 (CL 58902052) and 5.9.0 (CL 60738873). The [5.9 additions](skills/unreal-engine-workflows/references/ue5.9.csv) were found in the second installation. Each entry identifies its provider and an exact path under that installation's `Engine/`. Python and native classes, PCG skill assets and Markdown are represented. PCG graph generation includes its native parent, and the 11 C++ readers for PCG Markdown represent the same 11 documents. The catalog counts each workflow once.

The [Canvas integration notes](skills/unreal-engine-workflows/references/canvas-assistant.md) identify the bundled Canvas 0.24.0 authoring skill and its separate library. The inspected Assistant host exposes editor context and the shared skill registry. The public plugin distributes original desktop guidance and source locators. Epic's engine files, Blueprint assets and Canvas service package stay in the user's installation under the applicable [Unreal Engine terms](https://www.unrealengine.com/en-US/eula/unreal).

## UE 5.9 catalog update (2026-12-14)

The [5.9 catalog](skills/unreal-engine-workflows/references/ue5.9.csv) combines builds. CL 61469031 adds AnimGenOffline, Kimodo and Mutable to the coverage recorded for CL 60738873. Widget animation moved to EditorToolset. The reader also recognizes the older WidgetAnimationToolset path. The three Wasm guides were present in the earlier installation and absent in the later one. The two catalogs now cover 81 distinct topics across UE 5.9 installations, including the 21 shared with UE 5.8. Only original summaries and relative paths are bundled.

References:
- https://developers.openai.com/plugins/build/plugins
- https://developers.openai.com/plugins/build/skills
- https://developers.openai.com/plugins/deploy/connect-chatgpt
- https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor
