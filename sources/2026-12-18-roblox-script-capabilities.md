---
type: source
title: "Script capabilities"
author: "Roblox"
publisher: "Roblox Creator Hub documentation"
url: https://create.roblox.com/docs/scripting/capabilities
published: 2026-12-18
ingested: 2026-12-29
kind: docs
read: full
concepts: [live-world-scripting]
---

# Script capabilities

**In one line:** put untrusted scripts in a container that carries a list of allowed powers, and make every nested container the intersection of its own list and its parent's.

## What it says

- [shipped, experimental] The feature is a client beta. It is switched on per place with `SandboxedInstanceMode = Experimental`. Stated uses are toolbox models, user-generated content, games where players run their own code, and libraries that want to limit themselves.
- A model, folder or script can be marked `Sandboxed` and given a `Capabilities` set. Capabilities fall into four groups: where code may run, which instances it may reach, which script functions it may use, and which engine APIs it may call.
- Engine powers are split by consequence. `AvatarBehavior` covers control of a character, `Consequences` covers kicks and bans, and `Teleport`, `Monetization`, `Network`, `DataStore`, `Chat` and `SensitiveInput` stand alone. `CapabilityControl` guards the sandbox settings themselves.
- Without `AccessOutsideWrite` a script cannot see past its container. A lookup returns `nil`, and a touch event from an outside object still fires, but with a `nil` argument. The docs advise against granting it.
- A container with `Basic`, `Audio` and `CSG` that holds one with `Basic` and `Network` leaves the inner one with `Basic` only.
- A callback runs with the powers of whoever registered it. Outside code can therefore offer a narrow service through a bindable event. A sandboxed script cannot invoke functions or events that belong to a container with more powers than its own.
- A script can be moved only into a container with the same capabilities or fewer.
- Errors name the action, the target and the first missing capability.
- One gap is documented. If outside code calls a function in a sandboxed module directly, that function can reach every instance the caller can reach, and can run functions passed to it.

## What to do with it

- Give each generated script its own container and start from the smallest list.
- Separate "touch the world" from "touch a person", "punish a person", "spend money" and "call the network".
- Let scripts create other scripts only inside their own container, so that powers can shrink but never grow.
- Expose services as events or callbacks owned by trusted code. Never call into generated code with your own rights.
- Return missing-capability errors to the model that wrote the code.

## Terms

- **sandboxed container** — an instance whose scripts are limited by its capability list.
- **capability** — one named power, such as `Audio` or `DataStore`.
- **AccessOutsideWrite** — the power to reach instances outside the container.

## Caveats

- Experimental, so names may change. Classes not yet assigned to a capability are unavailable in a sandbox.
- Capabilities limit what a script may do, not how much. The page gives no CPU, memory or spawn limits.
- Nothing here asks the affected player. All powers come from the developer.
- The date is the `last_updated` field of the page's Markdown version.
