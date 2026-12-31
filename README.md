<h1 align="center">
  <a href="https://cinlink.ai/"><img src="https://cinlink.ai/website/rose/hero/assets/mark.svg" width="76" alt=""></a><br>
  CinLink MCP
</h1>

<p align="center">
  <strong>Edit video from the AI assistant you already use.</strong><br>
  <a href="https://github.com/cinlink/cinlink/releases/latest"><strong>↓ Download for macOS (Apple silicon)</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/cinlink/cinlink/releases/latest"><strong>↓ Download for Windows (x64)</strong></a><br>
  <a href="https://cinlink.ai/mcp/?lang=en#setup">Connect your assistant</a> ·
  <a href="https://cinlink.ai/#examples">Watch the demos</a> ·
  <a href="https://github.com/cinlink/cinlink/blob/main/README.zh-CN.md">简体中文</a>
</p>

Ask your assistant to find a moment in an interview, cut footage to a voiceover, or fix a caption. **CinLink MCP** connects your assistant to the CinLink editor through the Model Context Protocol. Your assistant plans the edit and calls CinLink tools. You can open the project in CinLink, adjust the timeline yourself, and preview the result before exporting.

> **Try a first edit**  
> “In my interview project, start with the guest’s first answer. Show their name for three seconds and add captions. Let me preview the opening before you export.”

## Connect your assistant

You need a CinLink account, a compatible [CinLink desktop editor](https://cinlink.ai/download/) on the computer with your footage, and an assistant that supports Skills, Streamable HTTP, and OAuth. The setup prompt can prepare the editor in the background.

1. Open the [official setup page](https://cinlink.ai/mcp/?lang=en#setup). Select **Codex**, **Claude Code**, **Cursor**, **DeepSeek Harness**, or **Current assistant** for another compatible client.
2. Click **Copy setup prompt**. Review it, then paste it into a conversation in the assistant you selected. The prompt asks that assistant to use CinLink by default for supported edits. You can remove that preference before sending.
3. Follow the browser prompts. Sign in to CinLink, confirm the editing device, and review the project and export permissions before approving access.
4. Start a **new conversation** in the same assistant profile and send this check.

```text
Call cinlink_status. Tell me which editing device is online and whether
you can see all 19 CinLink Skills. Do not change the project or start an export.
```

A working connection returns the device status. The current bundle includes 18 editing Skills and one shared Skill, all using a single MCP server named `cinlink`. Checking the connection starts no edit. Paid AI features use your CinLink account’s billing settings.

## Six edits to try

[Watch the original examples](https://cinlink.ai/#examples). Start with your own footage in the authorized project. Adapt the names, timing, and cues below to match your material.

| Video | Prompt to try |
| :---: | --- |
| <a href="https://cinlink.ai/website/rose/cases/media/demo-A.mp4"><img src="https://cinlink.ai/website/rose/cases/media/0-card.webp" alt="Interview" width="156"><br>▶ Play demo</a> | **Three interviews, one question**<br>“Find where each guest explains how they earned their first $100,000. Give each person a turn in a 40-second cut. Add names and captions so I can follow the changes of speaker.” |
| <a href="https://cinlink.ai/website/rose/cases/media/demo-B.mp4"><img src="https://cinlink.ai/website/rose/cases/media/1-card.webp" alt="Dubai trip" width="156"><br>▶ Play demo</a> | **Travel footage and a script**<br>“Group my Dubai clips by location, then follow the order of my narration. Hold the desert photo over the last sentence.” |
| <a href="https://cinlink.ai/website/rose/cases/media/demo-C.mp4"><img src="https://cinlink.ai/website/rose/cases/media/2-card.webp" alt="Headphone review" width="156"><br>▶ Play demo</a> | **A product demo you can hear**<br>“Label each headphone feature as I demonstrate it. Fade the station ambience when my finger touches the earcup. Keep my voice at the same level.” |
| <a href="https://cinlink.ai/website/rose/cases/media/demo-D.mp4"><img src="https://cinlink.ai/website/rose/cases/media/3-card.webp" alt="Milk pouring tutorial" width="156"><br>▶ Play demo</a> | **A tutorial timed to the voiceover**<br>“Cut to the close-up when the milk starts pouring. When I say to leave some space, add an arrow pointing to the gap between the milk and the rim.” |
| <a href="https://cinlink.ai/website/rose/cases/media/demo-E-web.mp4"><img src="https://cinlink.ai/website/rose/cases/media/4-card.webp" alt="Guest reaction" width="156"><br>▶ Play demo</a> | **Reaction clips with context**<br>“Make a separate short for every time the guest wearing blue laughs. Start each one with the line that made her laugh.” |
| <a href="https://cinlink.ai/website/rose/cases/media/demo-F.mp4"><img src="https://cinlink.ai/website/rose/cases/media/5-card.webp" alt="Presenter" width="156"><br>▶ Play demo</a> | **One delivery from several takes**<br>“Compare my takes line by line. Keep the clearest delivery, remove restarts, and play back each join so I can check the pacing.” |

## Manual installation

If you prefer to configure the assistant yourself, [download the official Skill ZIP](https://app.cinlink.ai/integrations/cinlink-skill.zip). The installer and setup guide are in the ZIP. You can get started without cloning this repository.

1. Unzip the package and install all 19 folders side by side in your assistant’s personal Skills directory. Keep the `scripts` and `references` folders inside `audio-video-editing-cinlink`.
2. Open `audio-video-editing-cinlink/references/setup.md` and follow the section for your assistant. Use the [desktop release list](https://app.cinlink.ai/platform-api/v2/desktop/downloads.json) for your operating system and processor. Complete device pairing in the browser when prompted.
3. Reuse the existing `cinlink` connection if it matches. For manual registration, use Streamable HTTP with the `mcpUrl` returned by setup. Check it against the [connection manifest](https://app.cinlink.ai/integrations/connection.json). The JSON link itself is only for looking up the address.
4. Authorize in the same assistant profile, refresh its tools, and run the connection check above.

| Assistant | Default Skills directory | Connection step |
| --- | --- | --- |
| Codex | `~/.codex/skills` | Follow `references/codex.md` in the shared Skill. Choose Desktop or CLI. The helper handles both device setup and OAuth. |
| Claude Code | `~/.claude/skills` | Check with `claude mcp get cinlink`. After setup, use `/mcp` to authenticate if prompted. |
| Cursor | `~/.cursor/skills` | Add the server under MCP settings or in the existing `mcpServers` section of `~/.cursor/mcp.json`. |
| DeepSeek Harness | `~/.dsh/skills` | Open **Plugins → Connectors** and authorize CinLink. Update Harness if your version lacks OAuth for custom MCP servers. |

## If something goes wrong

- **Tools missing?** Refresh the tool list or open a new chat in the same profile. Check that the paired computer is online, then call `cinlink_status`.
- **Connection dropped during an edit?** Ask your assistant to check the original operation before retrying. A second request could apply the edit twice.

[CinLink Help Center](https://cinlink.ai/support) · [Contact support](mailto:support@cinlink.ai)
