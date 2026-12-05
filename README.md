# Framework

A shared Luau utility framework for Roblox: classes, networking, service wrappers, and pure utilities. Every module is exposed from one root table, so you require the framework once and reach everything through it.

```luau
local Framework = require(ReplicatedStorage.Shared.Framework)

local Signal = Framework.Classes.Signal
local Remote = Framework.Network.Remote
local PlayerService = Framework.Services.PlayerService
local Lerp = Framework.Utilities.Math.Lerp
```

## Contents

- [Structure](#structure)
- [Classes](#classes)
- [Network](#network)
- [Services](#services)
- [Utilities](#utilities)
- [Debug](#debug)

---

## Structure

```
Framework
├── Classes      Signal, Cache, Cooldown, Debounce, LinkedList, Maid, ObjectPool, Queue, Spring
├── Network      Bindable, Remote
├── Services     CollisionService, MarketplaceService, PlayerService, RunService, TweenService
├── Utilities
│   ├── Math         easing, angles, interpolation, special functions, geometry
│   ├── Player       player queries (radius, box, closest, friends, thumbnails)
│   ├── String       formatting helpers (time, numbers, percentages, rich text, fuzzy)
│   ├── Table        array helpers and table utilities
│   ├── ColorHex, Fuzzy, SerDes, ThreadPool, UUIDv4
└── Debug        print/warn helpers, toggleable at runtime
```

Types are exported from `Framework.Types` (`export type` only, no runtime values).

---

## Classes

### Signal

Lightweight event signal. Handlers run in protected calls, so an error in one does not stop the others.

```luau
local signal = Signal.new()
local connection = signal:Connect(function(a, b) print(a, b) end)
signal:Fire(1, 2)
connection:Disconnect()
```

| Method | Description |
|---|---|
| `Connect(handler)` | Subscribe. Returns a connection with `Disconnect()` and `IsConnected`. |
| `Once(handler)` | Subscribe for a single call. |
| `Wait()` | Yield until the next `Fire`, return its arguments. |
| `Fire(...)` | Call all handlers synchronously. |
| `FireAsync(...)` | Call all handlers on new threads. |
| `DisconnectAll()` / `Destroy()` | Remove all handlers. |
| `Count()` | Number of live handlers. |

### Cache

Key/value cache with optional LRU capacity and per-entry TTL.

```luau
local cache = Cache.new({ maxSize = 128, ttl = 30, onEvict = function(key, value, reason) end })
cache:Set("player:1", data)
local value = cache:Get("player:1")
```

| Method | Description |
|---|---|
| `Get(key)` / `Peek(key)` | Read. `Get` refreshes LRU order; `Peek` does not. |
| `Has(key)` | Presence check (non-expired). |
| `Set(key, value, ttl?)` | Insert or replace. |
| `Touch(key, ttl?)` | Refresh TTL and LRU position. |
| `GetOrSet(key, factory, ttl?)` | Read or compute and store. |
| `Delete(key)` / `Clear()` | Remove entries. |
| `Sweep()` | Remove expired entries, returns count. |
| `Size()`, `Keys()`, `Values()`, `ForEach(fn)` | Inspection. |

`Cache.Memoize(fn, options?)` returns `memoized, cache`.

### Cooldown

Per-key cooldowns. Use `nil` as the key for a single global cooldown.

```luau
local cd = Cooldown.new(1.5)
if cd:Try(player) then
    -- ability fired
end
```

Methods: `Try(key?, duration?)`, `IsReady(key?)`, `Remaining(key?)`, `Reset(key?)`, `Clear()`.

### Debounce

Runs a function once after calls stop for `delay` seconds.

```luau
local debounced = Debounce.new(0.3, function(text) search(text) end)
debounced:Call("hel")
debounced:Call("hello")  -- only this one runs, after 0.3s
```

Methods: `Call(...)`, `Run(fn, ...)`, `Flush()`, `Cancel()`, `IsPending()`, `Destroy()`.

### LinkedList

Doubly linked list with node handles, so nodes can be removed or moved in O(1).

Methods: `PushFront`, `PushBack`, `PopFront`, `PopBack`, `First`, `Last`, `InsertAfter`, `InsertBefore`, `Remove`, `MoveToFront`, `MoveToBack`, `Contains`, `Nodes()`, `ReverseNodes()`, `ToArray`, `Clear`, `Size`, `IsEmpty`. Constructors: `LinkedList.new()`, `LinkedList.FromArray(array)`.

### Maid

Collects cleanup work and runs it all at once.

```luau
local maid = Maid.new()
maid:Add(workspace.ChildAdded:Connect(onChild))
maid:Add(part)              -- calls part:Destroy()
maid:Add(task.spawn(loop))  -- cancels the thread
maid:Clean()
```

`Add(item, method?)` accepts functions, connections, threads, instances, and any object with `Disconnect`/`Destroy`. Pass `method` to call a custom cleanup method. `Clean()` (alias `Destroy()`) empties the Maid.

### ObjectPool

Reuses objects instead of creating and destroying them.

```luau
local pool = ObjectPool.FromTemplate(bulletTemplate, { maxIdle = 50, prewarm = 10 })
local bullet = pool:Get()
pool:ReleaseAfter(bullet, 2)
```

- `ObjectPool.new({ create, reset?, destroy?, maxIdle?, prewarm? })`
- `ObjectPool.FromTemplate(instance, { reset?, maxIdle?, prewarm? })`: clones a template; `reset` parks the instance (`Parent = nil`).
- Methods: `Get`, `Release`, `ReleaseAfter(obj, seconds)`, `ReleaseAll`, `Discard`, `Use(fn)`, `IsActive`, `Prewarm(n)`, `Trim(keep?)`, `Clear`, `Destroy`, `IdleCount`, `ActiveCount`.

### Queue

FIFO queue with amortized O(1) `Push` and `Pop`.

Methods: `Push`, `Pop`, `Peek`, `Size`, `IsEmpty`, `Clear`, `ToArray`.

### Spring

Damped spring that animates any number, `Vector2`, or `Vector3`, driven by a clock.

```luau
local spring = Spring.new(0, 12, 0.8)  -- speed, damping
spring:SetTarget(100)
RunService.Heartbeat:Connect(function()
    label.Position = UDim2.fromOffset(spring:Position(), 0)
end)
```

Methods: `Position()`, `Velocity()`, `Target()`, `SetTarget(v)`, `SetSpeed(s)`, `SetDamping(d)`, `Impulse(v)`, `Snap(v)`, `IsSettled(epsilon?)`.

---

## Network

### Remote

A typed, batched networking layer over `RemoteEvent` and `UnreliableRemoteEvent`. Packets are serialized with a compact binary format, batched per frame, and can be grouped into namespaces.

```luau
local Remote = Framework.Network.Remote
local schema = Remote.schema

local Combat = Remote.define_namespace "Combat" {
    Hit = Remote.declare_packet "Hit" {
        schema = schema.struct {
            target = schema.instance,
            damage = schema.uint16,
            crit = schema.boolean,
        },
        channel = "reliable",
    },
}
```

**Server:**

```luau
Combat.Hit.server:Connect(function(player, data)
    -- data.target, data.damage, data.crit
end)

Combat.Hit.server:Fire(player, { target = enemy, damage = 25, crit = false })
Combat.Hit.server:FireAll(data)
Combat.Hit.server:FireExcept(data, player)
Combat.Hit.server:FireList(data, { p1, p2 })
```

**Client:**

```luau
Combat.Hit.client:Await()          -- wait until the network is ready
Combat.Hit.client:Fire(data)
Combat.Hit.client:Connect(function(data) end)
```

**Request/response:**

```luau
local ok, result = Combat.Query.server:Invoke(player, request, 5)   -- timeout in seconds
Combat.Query.server:InvokeAsync(player, request, function(ok, result) end, 5)
```

A handler may return a value. For server-side handlers, a returned value is sent back to that player as a response.

**Common methods (server and client):** `Connect`, `Once`, `Wait`, `DisconnectAll`, `Invoke`, `InvokeAsync`. Server also has `Fire`, `FireAll`, `FireExcept`, `FireList`. Client has `Await` and `Fire`.

**Channels:** `"reliable"` (ordered, guaranteed) or `"unreliable"`.

**Standalone packets:** `Remote.define_packet "Name" { schema = ..., channel = ... }` creates a packet without a namespace. Names must be unique.

**Limits:** up to 65,535 packets and namespaces (identifier registry).

#### Schema

`Remote.schema` (also `Framework.Utilities.SerDes.schema`) provides the serialization types:

| Category | Types |
|---|---|
| Numbers | `uint8`, `uint16`, `uint32`, `uint64`, `int8`, `int16`, `int32`, `int64`, `float16`, `float32`, `float64`, `varuint`, `varint` |
| Primitives | `boolean`, `string`, `bytes`, `literal(value)`, `unknown` |
| Roblox types | `vector2f16`, `vector2f32`, `vector2int16`, `vector3f16`, `vector3f32`, `vector3int16`, `color3f16`, `color3f32`, `color3u8`, `cframe`, `udim`, `udim2`, `rect`, `ray`, `number_range`, `number_sequence`, `color_sequence`, `brick_color`, `date_time`, `enum`, `instance`, `physical_properties`, `tween_info` |
| Containers | `array(T)`, `fixed_array(T, n)`, `map(K, V)`, `tuple(...)`, `struct({...})`, `optional(T)` |
| Flags | `flags({ "a", "b", ... })` (up to 64), `bitset(n)`, `one_of(...)` |

```luau
local schema = Remote.schema
local Inventory = schema.struct {
    items = schema.array(schema.struct {
        id = schema.string,
        count = schema.varuint,
        flags = schema.flags { "equipped", "locked" },
    }),
    gold = schema.optional(schema.uint32),
}
```

Use `struct`/`optional` for compact payloads: optional fields cost a bit each, not a full value. Use `Remote.buffer.register_type(name, typeof_name?, { ser, des })` to add custom types.

### Bindable

A same-side event and invoke mechanism, similar to `BindableEvent` but without Instances.

```luau
local bindable = Bindable.new()
bindable.OnInvoke = function(x) return x * 2 end
bindable:Connect(function(msg) print(msg) end)
bindable:Fire("hello")
local doubled = bindable:Invoke(21)  -- 42
```

Methods: `Connect`, `Once`, `Wait`, `Fire`, `Invoke`, `Destroy`.

---

## Services

Wrappers around Roblox services that add safety, caching, and convenience. Each service is a plain table of functions.

### CollisionService

Manages collision groups.

```luau
CollisionService.Register("Projectiles", { Players = false, Default = true })
CollisionService.Isolate("Ghosts")
CollisionService.Set(model, "Projectiles")
CollisionService.Reset(model)
```

`Register(name, rules?)`, `SetCollidable(a, b, collidable)`, `IsCollidable(a, b)`, `Isolate(group)`, `Set(instance, group)` (tracks descendants added later), `Reset(instance)`.

### MarketplaceService

Product info caching, ownership checks, purchase prompts, and receipt handling.

```luau
MarketplaceService.OnProductPurchase(productId, function(player, receipt)
    grantCoins(player, 100)
    return true  -- PurchaseGranted
end)

if MarketplaceService.OwnsGamePass(player, passId) then ... end

local info, err = MarketplaceService.GetProductInfo(productId)
```

- `GetProductInfo(id, infoType?, fresh?)` is cached for 60 seconds. Pass `fresh = true` to bypass the cache.
- `OwnsGamePass`, `OwnsAsset`, `OwnsBundle` return `(boolean?, errorMessage?)`.
- `PromptGamePass`, `PromptProduct`, `PromptAsset`, `PromptBundle` yield until the prompt closes and return whether the purchase happened.
- `OnProductPurchase` is server-only and returns a `Registration` with `Disconnect()`. One handler per product ID.
- Signals: `promptFinished`, `gamePassPurchased`.

### PlayerService

Safe accessors for players, characters, and lifecycle.

```luau
PlayerService.OnPlayer(function(player)
    -- runs for each existing and future player; return a cleanup function
    return function() end
end)

PlayerService.OnCharacter(player, function(character)
    return function() end
end)

PlayerService.OnDied(player, function(character) end)

local root = PlayerService.WaitForRoot(player, 10)
```

Also: `LocalPlayer`, `IsLocal`, `GetCharacter`, `GetHumanoid`, `GetRoot`, `GetPosition`, `IsAlive`, `WaitForCharacter(player, timeout?)`, `FromInstance(instance)`. Callbacks that return a cleanup function have it called on removal or respawn.

### RunService

Event wrapper with prioritized bindings and frame helpers.

```luau
RunService.Heartbeat:Bind("Movement", RunService.PRIORITY, function(dt) end)
RunService.Heartbeat:Connect(function(dt) end)

RunService.On("PostSimulation", handler)
RunService.Every(0.5, function(elapsed) end)
RunService.WaitFrames(3)
RunService.WaitUntil(function() return ready end, 5)
```

- Events: `PreRender`, `RenderStepped`, `PreAnimation`, `PreSimulation`, `Stepped`, `PostSimulation`, `Heartbeat`. Each supports `Connect`, `Once`, `Wait`, `Count`, `Bind`, `Unbind`, `IsBound`, `BindingCount`.
- Flags: `IsServer`, `IsClient`, `IsStudio`, `IsRunning()`, `IsEdit()`, `IsRunMode()`.
- `CreateEvent(name, source, clientOnly?)` builds a custom event.
- `BindToRenderStep` is client-only.
- `NextFrame(fn, event?)`, `WaitFrames(n?, event?)`, `WaitUntil(predicate, timeout?, event?)`, `Every(interval, fn, event?)`.

### TweenService

Chainable tween builder and one-line helpers.

```luau
local tween = TweenService.Create({ style = "Quad", direction = "Out" })
    :TweenProperty(part, "Position", target, 0.4)
    :Parallel()
    :TweenProperty(part, "Transparency", 1, 0.4)
    :OnCompleted(function() part:Destroy() end)
    :Play()

tween:Wait()

TweenService.Tween(frame, TweenInfo.new(0.25), { BackgroundTransparency = 0 })
TweenService.TweenModelCFrame(model, TweenInfo.new(1), targetCFrame)
```

- Builder: `TweenProperty`, `TweenMethod(callback, from, to, duration, options?)`, `TweenInterval`, `TweenCallback`, `Parallel`, `Chain`, `SetStyle`, `SetDirection`, `SetLoops`, `SetReverses`, `SetSpeed`, `SetTarget`, `OnCompleted`.
- Control: `Play`, `Pause`, `Stop`, `Kill`, `Wait`, `IsRunning`, `IsCompleted`, `IsKilled`.
- Helpers: `Tween(instance, tweenInfo, props, setProps?, callback?)`, `TweenModelSize`, `TweenModelCFrame`, `GetEasing(style, direction)`.
- Supported value types: numbers, booleans, `UDim`, `UDim2`, `Vector2`, `Vector3`, `Color3`, `CFrame`, `Rect`, `NumberRange`.
- Easing: all `Enum.EasingStyle` names, plus `Circular`, `Back`, `Elastic`, `Bounce`, and `Exponential`.

---

## Utilities

### Math

All functions are pure. Angles are in degrees unless the name says otherwise.

| Module | Functions |
|---|---|
| `Clamp01` | `clamp01(v)` |
| `Lerp` | `lerp(a, b, t)`, endpoint-exact, not clamped |
| `InverseLerp` | `inverse_lerp(a, b, v)` |
| `Remap` / `RemapClamped` | `remap(v, inMin, inMax, outMin, outMax)` and clamped variant |
| `PingPong` | `ping_pong(t, length)` |
| `Sigmoid` | `sigmoid(x)` |
| `Bezier` | `eval(points, t)`, `derivative(points, t, order?)`, `derivative_points`, `split(points, t)`, `length(points, tolerance?)`. Any degree. |
| `Degrees` | `normalize`, `normalize_signed`, `delta(a, b)`, `distance`, `lerp`, `move_towards`, `is_between`, `snap`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan2`, `mean` (circular), `from_dms`, `to_dms` |
| `NormalizeAngle` / `NormalizeAngleSigned` | Wrap to `[0, 360)` / `(-180, 180]` |
| `EulerAngles` | `from_euler(rx, ry, rz, order?)`, `to_euler(cf, order?)`, `convert(...)`, `is_gimbal_lock(cf, order?)`. Orders: XYZ, XZY, YXZ, YZX, ZXY, ZYX. |
| `ToQuaternion` | `to_quaternion(cf)` returns `{x, y, z, w}`, canonical sign |
| `IsPointInBox` / `IsPointInBoxFast` / `IsPointInPart` | Point containment in OBBs and parts (Block, Ball, Cylinder) |
| `GetRandomPointInBox` / `GetRandomPointInPart` | Uniform random points, accepts an optional `Random` |
| `SolveTwoBoneIK` | `solve_two_bone_ik(root, target, pole, l1, l2)` returns `{joint, tip, reachable}` |
| `SolveGaussianElimination` | `solve(A, b)`, returns `nil` for singular systems |
| `Integrate` | `integrate(f, a, b, n?, "left" \| "right" \| "midpoint")` |
| `Erf` / `Erfc` / `InverseErf` | Error function family |
| `Factorial` / `Combinations` / `Fibonacci` / `GCD` / `LCM` | Integer functions |
| `QPochhammer` | `q_pochhammer(a, q, n?)` |
| `FitExponentialCurve` | `fit_exponential_curve(xs, ys, weights?, refine?)` returns `{a, b, rss}` |
| `Random` | Weighted `index`, `choice`, `choices`, `sample`, `shuffle`, `create_alias`, `pick_alias`, `probabilities` |
| `ProbAnd` / `ProbabilityAfterTries` | Independent-event probabilities |
| `IsFinite` / `IsFiniteVec` / `IsFiniteCFrame` | NaN/inf checks |
| `Time` | Calendar and weekday helpers: `weekday`, `is_weekend`, `until_weekday`, `until_next_day`, `start_of_week`, `to_date`, `from_date`, `days_between`, `format_duration`, and more |
| `RectsIntersect`, `IsPointInRect`, `ClampRectCenter` | 2D `Rect` helpers |
| `LevenshteinDistance` | `levenshtein_distance(a, b)` |

### Player

| Function | Returns |
|---|---|
| `GetPlayersInRadius(originOrPos, radius, ignoreList?)` | `{Player}` |
| `GetPlayersInBox(cframe, size, ignoreList?)` | `{Player}` |
| `GetClosestPlayer(originOrPos, ignoreList?)` | `Player?, distance?` |
| `ComputeDistanceBetweenPlayers(a, b)` | `number?` |
| `VerifyPlayerMagnitude(target, origin, maxDistance)` | `boolean` |
| `GetByUserId(userId)` | `Player?` |
| `GetPlayerFriends(userIdOrPlayer)` | `{number}` |
| `GetPlayerFriendsInGame(player)` | `{Player}` |
| `GetThumbnailAsync(playerOrUserId, size?, type?)` | `string?` |

### String

| Function | Example |
|---|---|
| `FormatTime(seconds, short?)` | `"4:05"`, or `"1h 2m 3s"` when `short` |
| `FormatPercentage(value, decimals?, isPercent?)` | `"12.5%"` |
| `CommaNumber(value, decimals?, separator?)` | `"1,234,567"` |
| `ShortNumber(value, decimals?)` | `"1.2M"` |
| `Ordinal(n)` | `"21st"` |
| `Plural(n, one, few, many)` | Russian/Slavic plural rules |
| `RelativeTime(timestamp, now?, short?)` | `"3 minutes ago"` |
| `StopwatchTime(seconds, decimals?)` | `"01:02.35"` |
| `RomanNumerals.To(n)` / `.From(text)` | `"XIV"` / `14` |
| `Truncate(text, maxLength, suffix?)` | UTF-8 aware |
| `RichText` | `Bold`, `Italic`, `Underline`, `Strike`, `Color`, `Size`, `Font`, `Weight`, `Transparency`, `Stroke`, `Mark`, `Gradient`, `GradientStops`, `Uppercase`, `SmallCaps`, `Escape`, `Strip` |

### Table

| Function | Description |
|---|---|
| `Array.*` | `Map`, `Filter`, `Reduce`, `Find`, `FindIndex`, `Some`, `Every`, `Includes`, `First`, `Last`, `Reverse`, `Slice`, `Concat`, `Flatten`, `Unique`, `Chunk`, `Range` |
| `CompareTable(a, b)` | Deep structural equality |
| `Count(t)` | Number of keys |
| `DeepCopy(t)` | Recursive copy |
| `DeepMerge(base, override)` | Recursive merge, arrays replaced |
| `IsEmpty(t)` | `boolean` |
| `KeyOf(t, value)` | First key with that value |
| `Keys(t)` / `Values(t)` | Arrays of keys or values |

### ColorHex

`ColorHex.To(color3, hash?)` returns `"#FF8800"`. `ColorHex.From("#f80")` returns `Color3?`, accepts 3- or 6-digit hex.

### Fuzzy

Fuzzy matching with scoring, similar to editor command palettes.

```luau
local results = Fuzzy.search("gtp", items, { key = function(i) return i.name end, limit = 10 })
for _, r in results do print(r.item, r.score) end

local m = Fuzzy.match("gtp", "GoToPlayer")  -- { score, positions }
Fuzzy.highlight("GoToPlayer", m.positions)  -- "<b>G</b>o<b>T</b>o<b>P</b>layer"
```

`matches`, `score`, `match`, `search(query, items, options?)`, `highlight(text, positions, open?, close?)`. Options: `key`, `caseSensitive`, `limit`, `minScore`, `positions`.

### SerDes

The serializer behind `Remote`. Use it directly for compact data storage or custom transport.

```luau
local SerDes = Framework.Utilities.SerDes
local schema = SerDes.schema.struct { id = SerDes.schema.uint32, name = SerDes.schema.string }

local buf = SerDes.serialize(schema, { id = 1, name = "Ada" })
local value = SerDes.deserialize(schema, buf)

local any = SerDes.pack({ anything = true })   -- schemaless
local back = SerDes.unpack(any)
```

Also exposes `writer` and `register_type`.

### ThreadPool

`ThreadPool.spawn(fn, ...)` runs `fn` on a reused coroutine instead of creating a new one each time. `ThreadPool.size()` reports the cached threads.

### UUIDv4

- `UUIDv4.Generate()` returns a version-4 UUID string.
- `UUIDv4.Short(length?, taken?)` returns a random alphanumeric ID that is not in `taken`.
- `UUIDv4.IsValid(value)` validates format.
- `UUIDv4.Nil` is the all-zero UUID.

---

## Debug

Drop-in wrappers that can be silenced at runtime. Falls back to the native `debug` library for everything else.

```luau
local Debug = Framework.Debug

Debug.show_debug_info = false  -- silences print, warn, warn_once, error
Debug.print("hello")
Debug.warn_once("deprecated: use Foo instead")
Debug.clear()                  -- resets the warn_once cache
```

Methods: `print`, `warn`, `warn_once(msg, ...)`, `error(message, level?)`, `clear()`.
