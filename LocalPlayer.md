## Overview

Ryvora is a lightweight, dependency-free utility library that gives exploit scripts safe and consistent access to the local Player, their Character, and common movement/teleport/chat actions. It is designed to be resilient against renamed instances, missing characters, respawns, and physics fighting your writes.

### Features

- **Safe getters** — `getPlayer`, `getCharacter`, `getHumanoid`, `getCharacterRoot` all return `nil` instead of erroring when something is missing.
- **Humanoid lookup by type** — uses `FindFirstChildWhichIsA("Humanoid")` so renamed Humanoids still resolve.
- **MoveTo wrapper** — built on Roblox's native `Humanoid:MoveTo` with a global `moveToFinished` callback system and an optional `forced` mode.
- **Teleport utilities** — instant CFrame teleport and a cancellable CFrame tween that survives respawns and doesn't get overwritten by physics.
- **Global chat** — a one-liner to send a message to `RBXGeneral` via `TextChatService`.
- **SimpleBody** — access limbs by R6 names (`LeftLeg`, `RightArm`, …) regardless of whether the character is R6 or R15.

### Loadstring

```lua
local Local = loadstring(game:HttpGet("https://raw.githubusercontent.com/Ryvora/FOSS/refs/heads/main/LocalPlayer.luau"))()
```

Alternative Loadstring (not recommended)
```lua
local Local = loadstring(game:HttpGet("https://ryvora.github.io/FOSS/LocalPlayer.luau"))()

```

---

## Quick Start

```lua
local Local = loadstring(game:HttpGet("https://raw.githubusercontent.com/Ryvora/FOSS/refs/heads/main/LocalPlayer.luau"))()

-- Get info
local plr = Local.getPlayer()
local chr = Local.getCharacter()
local hum = Local.getHumanoid()
local root = Local.getCharacterRoot()

-- Actions
Local.jump()
Local.sendGlobalChat("hello world")

-- Teleport
Local.teleport.instant(Vector3.new(0, 50, 0))
Local.teleport.tween(Vector3.new(100, 50, 0), 0.5)

-- Access limbs by R6 name
local leg = Local.SimpleBody.LeftLeg
```

---

## Core Getters

### `Local.getPlayer()`

Returns the local `Player` instance, or `nil` if it isn't available yet.

**Returns:** `Player?`

---

### `Local.getCharacter()`

Returns the local player's current `Model` character, or `nil` if the player has no character (dead, loading, etc.).

**Returns:** `Model?`

---

### `Local.getHumanoid()`

Returns the `Humanoid` inside the current character, resolved by **type** rather than by name. This means it still works if the game renames the Humanoid instance.

**Returns:** `Humanoid?`

---

### `Local.getCharacterRoot()`

Returns the character's `HumanoidRootPart`, falling back to the model's `PrimaryPart` if the root isn't found. Used internally by teleport functions.

**Returns:** `BasePart?`

---

## Basic Actions

### `Local.jump()`

Makes the local character jump by setting `Humanoid.Jump = true`. No-op if the character or Humanoid is missing.

**Returns:** `nil`

**Example:**

```lua
Local.jump()
```

---

## Movement

### `Local.moveTo(position, forced)`

Moves the character toward `position` using Roblox's native `Humanoid:MoveTo`. This is **not** pathfinding — it walks in a straight line and can be interrupted by player input.

When the movement finishes, all callbacks registered via `Local.moveToFinished.Connect` are fired with a boolean indicating success.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `position` | `Vector3` | — | Target position. Errors if `nil`. |
| `forced` | `boolean` | `false` | If `true`, re-issues `MoveTo` when the Humanoid reports failure instead of firing the "false" callbacks. |

**Returns:** `nil`

**Example:**

```lua
Local.moveTo(Vector3.new(10, 0, 10))
Local.moveTo(Vector3.new(10, 0, 10), true) -- keep retrying until arrival
```

---

### `Local.moveToFinished.Connect(callback)`

Registers a callback that fires whenever a `moveTo` completes (success or failure).

**Callback signature:** `function(success: boolean)`

**Returns:** `number` — an ID used to disconnect the callback.

**Example:**

```lua
local id = Local.moveToFinished.Connect(function(success)
    if success then
        print("Arrived!")
    else
        print("Failed to arrive.")
    end
end)
```

---

### `Local.moveToFinished.Disconnect(id)`

Removes a previously registered callback by its ID.

| Parameter | Type | Description |
|---|---|---|
| `id` | `number` | The ID returned by `Connect`. |

**Returns:** `nil`

---

## Teleport

The `teleport` sub-table provides three flavours of teleportation, all operating directly on the character root's `CFrame`.

### `Local.teleport.instant(position)`

Instantly moves the character to `position`, preserving the character's current facing direction.

| Parameter | Type | Description |
|---|---|---|
| `position` | `Vector3` | Target world position. |

**Returns:** `nil`

**Example:**

```lua
Local.teleport.instant(Vector3.new(0, 50, 0))
```

---

### `Local.teleport.tween(position, duration)`

Smoothly moves the character from its current position to `position` over `duration` seconds.

Internally this:

- Cancels any in-progress tween before starting.
- Anchors the `HumanoidRootPart` so physics doesn't fight the CFrame writes, then restores the original anchor state.
- Re-fetches the character root every frame, so a respawn or despawn mid-tween aborts cleanly.
- Yields until the tween completes or is cancelled.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `position` | `Vector3` | — | Target world position. Errors if `nil`. |
| `duration` | `number` | `0.2` | Duration in seconds. |

**Returns:** `boolean` — `true` if the tween ran, `false` if there was no character root.

**Example:**

```lua
Local.teleport.tween(Vector3.new(100, 50, 0), 0.5)
```

---

### `Local.teleport.stopTween()`

Cancels the currently running tween, if any. The tween loop exits on the next frame and restores the anchor state as normal.

**Returns:** `nil`

---

### `Local.teleport.isTweening()`

Returns whether a tween is currently in progress.

**Returns:** `boolean`

**Example:**

```lua
if Local.teleport.isTweening() then
    Local.teleport.stopTween()
end
```

---

## Chat

### `Local.sendGlobalChat(message)`

Sends a message to the `RBXGeneral` text channel via `TextChatService`. No-op if the message is empty, not a string, or the channel isn't present.

| Parameter | Type | Description |
|---|---|---|
| `message` | `string` | The message to send. |

**Returns:** `nil`

**Example:**

```lua
Local.sendGlobalChat("gg")
```

---

## SimpleBody

`Local.SimpleBody` provides limb access using **R6 names** regardless of the actual rig type. If the character is R15, limbs are mapped to their closest R6 equivalents:

| SimpleBody key | R6 part | R15 fallback chain |
|---|---|---|
| `Head` | `Head` | `Head` |
| `Torso` | `Torso` | `UpperTorso` → `LowerTorso` → `Torso` |
| `LeftArm` | `Left Arm` | `LeftUpperArm` → `LeftLowerArm` → `LeftHand` |
| `RightArm` | `Right Arm` | `RightUpperArm` → `RightLowerArm` → `RightHand` |
| `LeftLeg` | `Left Leg` | `LeftUpperLeg` → `LeftLowerLeg` → `LeftFoot` |
| `RightLeg` | `Right Leg` | `RightUpperLeg` → `RightLowerLeg` → `RightFoot` |

Results are cached per character and invalidated automatically on respawn. Accessing a limb returns `nil` if the character doesn't exist or if the rig has no matching part (custom rigs).

**Example:**

```lua
local leg = Local.SimpleBody.LeftLeg
if leg then
    print(leg.Name, leg.Position)
end
```

---

## Behavior Notes

- **All functions are no-ops when their prerequisites are missing.** If there is no character, `jump`, `moveTo`, and `teleport.instant` simply return without erroring. `moveTo` and `teleport.tween` additionally raise an error if you pass a `nil` position, since that's a programmer mistake rather than a runtime condition.
- **Respawn safety.** `SimpleBody`'s cache is cleared on `CharacterAdded`, and `teleport.tween` aborts mid-flight if the character root changes.
- **Physics vs. tweening.** `teleport.tween` anchors the root during the tween. If you need the character to remain physics-simulated while moving, use `moveTo` instead.
- **`moveTo` is not pathfinding.** It uses Roblox's built-in click-to-move system; the character walks straight toward the target and stops on obstruction.

---

## Returned Module

The library returns a single table, `LocalPlayer`, with the following shape:

```lua
{
    getPlayer = function() -> Player? end,
    getCharacter = function() -> Model? end,
    getHumanoid = function() -> Humanoid? end,
    getCharacterRoot = function() -> BasePart? end,
    jump = function() end,
    moveTo = function(position: Vector3, forced: boolean?) end,
    moveToFinished = {
        Connect = function(callback: (boolean) -> ()) -> number end,
        Disconnect = function(id: number) end,
    },
    teleport = {
        instant = function(position: Vector3) end,
        tween = function(position: Vector3, duration: number?) -> boolean end,
        stopTween = function() end,
        isTweening = function() -> boolean end,
    },
    sendGlobalChat = function(message: string) end,
    SimpleBody = { --[[ metatable-backed table ]] },
}
```