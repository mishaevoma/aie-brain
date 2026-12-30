---
type: source
title: "Unreal MCP in Unreal Editor"
author: "Epic Games"
publisher: "Epic Developer Community, Unreal Engine 5.9 documentation"
url: https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor
published: 2026-12-11
ingested: 2026-12-29
kind: docs
read: full
concepts: [live-world-scripting]
---

# Unreal MCP in Unreal Editor

**In one line:** Unreal now ships a tool server that lets an agent operate the editor, and the same server can run inside a released game, where one tag on each function decides what the agent may call.

## What it says

- Unreal MCP is an experimental plugin that runs a Model Context Protocol server inside the editor process, for clients such as Claude Code, Codex, Cursor and Gemini CLI. It is enabled by default and starts with the editor at `http://127.0.0.1:8000/mcp`.
- Tools come from toolsets, classes written in C++ or Python and registered in a Toolset Registry that the engine's other AI features share.
- Tool search is on by default. The client sees four meta-tools (list toolsets, describe toolsets, describe tools, call tool), not every definition.
- Each tool declares an access mode: Read, Write or Execute. The default is Execute. Clients can use it to decide when to ask for confirmation.
- Calls are handled singly, on the game thread. Some clients abandon a long call (Claude Code at about 120 seconds) unless they ask for progress messages.
- There is no authentication. By default the server listens on the local machine only and accepts allow-listed origins. Any local process can call the tools.
- Cooked builds, Shipping included, can host the server. Only functions tagged `AIRuntimeCallable` enter the manifest made at build time. Such a game is not read-only, and the tag is the only limit on which tools it exposes.
- Engine toolsets with run-time tools include NavMesh, Scene Capture, Console, Widget Finder, Perf and Input.
- Workflow knowledge belongs in agent skills, including folders with a `SKILL.md`, not in tool descriptions.

## What to do with it

- Use it at authoring time, and review the agent's assets as you would review code.
- For an agent that plays, write a small toolset of your game's own verbs with structured results. Leave console tools out.
- Add your own authentication, rate limits and rule checks before exposing anything at run time.
- Keep per-frame control out of it, since calls queue on the game thread.
- Set the access mode on every tool.

## Terms

- **toolset** — a class whose tagged functions become tools.
- **tool search** — a mode in which the client finds tools through a few meta-tools.
- **AIRuntimeCallable** — the tag that lets a function be called in a cooked build.
- **cooked build** — a game packaged to run outside the editor.

## Caveats

- Epic advises caution before shipping with it. The page gives no latency figures and names no released game that hosts the server.
- It does not mention StateTree or Behavior Tree tools. Epic's 5.9 API index lists an experimental [StateTree toolset](https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/StateTreeToolset?lang=en-US), described as for inspection. A [third-party registry listing](https://ue-mcp.com/docs/native-tools) (undated) shows 5.9 tools that edit both kinds of tree, and none that adds a StateTree transition.
- Nothing here was tried. The advice on run-time agents is this brain's reading. The date is the page's, which is updated in place.
