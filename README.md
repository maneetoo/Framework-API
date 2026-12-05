# Framework-API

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

Pure functions, no state. Angles are in degrees, except in `EulerAngles`, which uses radians. Modules are grouped by purpose below.

#### Interpolation and normalization

**`Clamp01(v)`**: clamps to `[0, 1]`. NaN is returned unchanged.

**`Lerp(a, b, t)`**: linear interpolation. Both endpoints are exact (`t = 1` returns exactly `b`). `t` is not clamped, so values outside `[0, 1]` extrapolate.

```luau
Lerp(0, 10, 0.25)  --> 2.5
```

**`InverseLerp(a, b, v)`**: returns `t` such that `Lerp(a, b, t) = v`. Not clamped. If `a == b`, returns `0`.

**`Remap(v, inMin, inMax, outMin, outMax)`**: maps `v` from one range to another. Reversed ranges are allowed. If `inMin == inMax`, the result is `outMin`.

**`RemapClamped(...)`**: same as `Remap`, but `t` is clamped before interpolation, so the result stays between `outMin` and `outMax`.

```luau
Remap(50, 0, 100, 0, 1)    --> 0.5
Remap(150, 0, 100, 0, 1)   --> 1.5   (extrapolated)
RemapClamped(150, 0, 100, 0, 1)  --> 1
```

**`PingPong(t, length)`**: triangle wave going `0 -> length -> 0`, period `2 * length`. Defined for negative `t`. Returns NaN if `length` is negative or not finite, `0` if `length == 0`.

```luau
PingPong(3, 2)  --> 1
```

**`Sigmoid(x)`**: logistic function `1 / (1 + e^-x)`, range `(0, 1)`, `Sigmoid(0) = 0.5`. Numerically stable for large negative `x`. Rounds to exactly `1` for `x > ~36.7`.

#### Angles (degrees)

**`Degrees`** groups angle helpers. Results are in the ranges noted per function.

| Function | Behaviour |
|---|---|
| `normalize(a)` | Wraps to `[0, 360)`. |
| `normalize_signed(a)` | Wraps to `(-180, 180]`. `180` stays `180`. |
| `delta(a, b)` | Shortest signed rotation from `a` to `b`, in `(-180, 180]`. |
| `distance(a, b)` | Absolute value of `delta(a, b)`. |
| `lerp(a, b, t)` | `a + delta(a, b) * t`. Not wrapped: `Degrees.lerp(350, 10, 0.5) = 360`. |
| `move_towards(current, target, maxDelta)` | Moves along the shortest arc by at most `maxDelta`. Returns `target` when reached. Negative `maxDelta` moves away. |
| `is_between(angle, from, to)` | Closed arc going counter-clockwise from `from` to `to`. `from == to` is a single point. |
| `snap(angle, step)` | Nearest multiple of `step` (ties away from zero). Not wrapped. Returns NaN if `step <= 0`. |
| `sin`, `cos`, `tan` | Exact at multiples of 90: `sin(180) = 0`, `cos(90) = 0`. `tan` returns `math.huge` where `cos` is 0. |
| `asin`, `acos`, `atan2` | Return degrees. `asin` in `[-90, 90]`, `acos` in `[0, 180]`, `atan2` in `(-180, 180]`. |
| `mean(angles)` | Circular mean via `atan2(sum sin, sum cos)`, result in `[0, 360)`. NaN for an empty list or a zero resultant (e.g. `{0, 180}`). |
| `from_dms(deg, min?, sec?)` | Degrees, arcminutes, arcseconds to degrees. The sign comes from `deg`, including `-0`. `min` and `sec` must be `>= 0`. |
| `to_dms(angle)` | Returns `{ negative, degrees, minutes, seconds }`. `seconds` is fractional, in `[0, 60)`. |

```luau
Degrees.delta(350, 10)   --> 20
Degrees.mean({350, 10})  --> 0
Degrees.from_dms(-10, 30)  --> -10.5
```

**`NormalizeAngle`** and **`NormalizeAngleSigned`** are the standalone versions of `Degrees.normalize` and `Degrees.normalize_signed`. NaN and infinities return NaN.

#### Bezier curves

**`Bezier`** works with curves of any degree. Control points can be numbers, `Vector2`, or `Vector3`, all of the same type. `n + 1` points give degree `n`. Arguments are not clamped, so `t` outside `[0, 1]` extrapolates.

| Function | Behaviour |
|---|---|
| `eval(points, t)` | Point on the curve, using de Casteljau's algorithm (stable, exact at the ends). |
| `derivative(points, t, order?)` | `order`-th derivative at `t`. Default order is 1. |
| `derivative_points(points)` | Control points of the first derivative curve (one degree lower). |
| `split(points, t)` | Two control point sets: the curve on `[0, t]` and on `[t, 1]`. |
| `length(points, tolerance?)` | Arc length on `[0, 1]`, adaptive subdivision (Gravesen). Default relative tolerance `1e-9`, max depth 16. |

```luau
local pts = { 0, 10, 0 }
Bezier.eval(pts, 0.5)        --> 5
Bezier.derivative(pts, 0.5)  --> 0   (the apex)
```

#### Orientation and 3D geometry

**`EulerAngles`** converts between Euler angles (radians) and rotations. Supported orders: `XYZ` (default), `XZY`, `YXZ`, `YZX`, `ZXY`, `ZYX`.

- `from_euler(rx, ry, rz, order?)` returns a rotation-only `CFrame`.
- `to_euler(cf, order?)` returns `rx, ry, rz`. The middle angle is in `[-pi/2, pi/2]`, the others in `(-pi, pi]`.
- `convert(rx, ry, rz, fromOrder, toOrder)` expresses the same rotation in another order.
- `is_gimbal_lock(cf, order?)` is true when the middle angle is within about `1e-6` of `±pi/2`. In that case only the sum or difference of the outer angles is defined, and `to_euler` sets the third angle to `0`.

**`ToQuaternion(cf)`**: returns `{ x, y, z, w }` for the rotation part of `cf` (position is ignored). Uses Shepperd's method, numerically stable for any rotation. Canonical sign: `w >= 0`.

**`IsPointInBox(cf, size, point, inclusive?)`**: point inside an oriented box. `inclusive` defaults to `true`. Assumes `cf` has no scale.

**`IsPointInBoxFast(cf, size, point)`**: same test, closed boundary only. Computes in double precision from the `CFrame` components, so it avoids float32 rounding and is faster.

**`IsPointInPart(part, point, inclusive?)`**: point inside the actual shape of a part.
- `Block`: oriented box.
- `Ball`: ellipsoid with half-extents from `Size`.
- `Cylinder`: axis along local X.
- Other shapes (`Wedge`, `MeshPart`, unions, etc.): OBB, which over-approximates the shape.
- `Ball` and `Cylinder` return `false` if any `Size` component is `0`.
- Ignores `CanCollide`, `Transparency`, `PivotOffset`, and the real mesh.

**`GetRandomPointInBox(cf, size, rng?)`** and **`GetRandomPointInPart(part, rng?)`**: uniformly distributed random point inside the volume. Pass a `Random` for reproducible results; `nil` uses `math.random`. Ball sampling uses the "hat-box" method (Archimedes), cylinders use a uniform disk. Results are float32, so points can lie about `1e-7 * |coordinates|` outside the shape.

**`SolveTwoBoneIK(root, target, pole, length1, length2)`**: analytic two-bone IK. Returns `{ joint, tip, reachable }`, or `nil` if a length is not positive and finite or any input vector is not finite.

- The joint is placed by the law of cosines. `pole` selects the bend plane.
- If the target is out of reach, `reachable` is `false` and the chain is fully extended or folded toward the target. `tip` is then not at `target`.
- If `pole` lies on the root-target axis, a perpendicular direction is chosen automatically.

```luau
local r = SolveTwoBoneIK(shoulder, handTarget, elbowHint, 1.2, 1.0)
if r and r.reachable then
    -- r.joint, r.tip
end
```

#### Numerical methods

**`SolveGaussianElimination(A, b)`**: solves `A * x = b` with partial pivoting. Returns `x`, or `nil` if the system is singular or inputs are invalid (not square, NaN, infinite). Inputs are not modified.

- Singularity is a heuristic: a pivot below `n * eps * max|A|` counts as zero. The condition number is not estimated, so an ill-conditioned system can return an inaccurate `x` without an error.

```luau
-- 2x + y = 5,  x + 3y = 10
SolveGaussianElimination({ {2, 1}, {1, 3} }, { 5, 10 })  --> { 1, 3 }
```

**`Integrate(f, a, b, n?, method?)`**: Riemann sum. `method` is `"left"`, `"right"`, or `"midpoint"` (default). `n` defaults to `1000` and must be an integer `>= 1`.

- Error is `O(1/n)` for left and right, `O(1/n^2)` for midpoint.
- Summation is compensated (Neumaier).
- `a > b` gives the negative orientation. `a == b` gives `0`.
- An unknown method raises an error.

```luau
Integrate(function(x) return x * x end, 0, 1)  --> ~0.3333
```

**`FitExponentialCurve(xs, ys, weights?, refine?)`**: fits `y = a * exp(b * x)` by weighted least squares. Returns `{ a, b, rss }` or `nil`.

- All `ys` must be nonzero with the same sign. `a` takes that sign.
- Stage 1 is a weighted linear fit of `ln y`. Stage 2 (unless `refine == false`) is Gauss-Newton with step halving.
- Points with weight `0` are ignored. At least two distinct `xs` are required.
- Can converge to a local minimum in stage 2.

```luau
FitExponentialCurve({ 0, 1, 2 }, { 1, 2, 4 })  --> { a = 1, b ≈ 0.6931, rss ≈ 0 }
```

#### Special functions and combinatorics

| Function | Notes |
|---|---|
| `Erf(x)` | Error function. Returns `±1` for `|x| >= 6`. |
| `Erfc(x)` | `1 - erf(x)`. Uses a continued fraction for `x >= 2`, so the tail stays accurate. |
| `InverseErf(y)` | Defined on `[-1, 1]`. Returns `±inf` at `±1`, NaN outside. |
| `Factorial(n)` | Integer `n >= 0`. Exact up to 22, rounded above. `inf` for `n > 170`. |
| `Combinations(n, k)` | Binomial coefficient. `0` when `k < 0` or `k > n`. NaN for non-integers. |
| `Fibonacci(n)` | Fast doubling, `O(log n)`. Exact up to `n = 78`. `inf` for `n > 1476`. |
| `GCD(a, b)` | Euclidean algorithm. Result is non-negative. |
| `LCM(a, b)` | Computed as `|a| / gcd * |b|` to avoid overflow in intermediate values. |
| `QPochhammer(a, q, n?)` | q-Pochhammer symbol `(a; q)_n`. Omit `n` (or pass `math.huge`) for the infinite product, which requires `|q| < 1`. |

#### Probability and randomness

**`Random`** is weighted selection. Weights must be finite, non-negative, and sum to a positive number. Zero-weight items are never picked.

| Function | Behaviour |
|---|---|
| `index(weights, rng?)` | Returns an index. |
| `choice(items, weights, rng?)` | Returns `item, index`. |
| `choices(items, weights, count, rng?)` | `count` picks with replacement. Uses the alias method (O(1) per pick after O(n) setup). |
| `sample(items, weights, count, rng?)` | `count` distinct items, in selection order. `count` may not exceed the number of positive weights. |
| `shuffle(items, weights, rng?)` | Weighted permutation. Heavier items tend to come first. Zero weights go last. |
| `create_alias(weights)` / `pick_alias(alias, rng?)` | Build once, draw many times. |
| `probabilities(weights)` | Normalized weights. |

```luau
local item, i = Random.choice({ "common", "rare" }, { 90, 10 })
```

**`ProbAnd(ps)`**: probability that all of the given independent events happen (product). For dependent events the result is wrong.

**`ProbabilityAfterTries(p, tries)`**: probability of at least one success in `tries` independent attempts, `1 - (1 - p)^tries`. Computed with `expm1` and `log1p`, so it stays accurate for small `p`. `tries` can be `math.huge`.

```luau
ProbabilityAfterTries(0.1, 10)  --> ~0.6513
```

#### Finite checks

**`IsFinite(x)`**, **`IsFiniteVec(v)`**, **`IsFiniteCFrame(cf)`**: return `false` for NaN or infinity. Implemented as `x - x == 0`.

#### Rectangles

**`RectsIntersect(a, b, inclusive?)`**: `true` if two axis-aligned rectangles overlap. By default, touching edges do not count, and a rectangle with zero width or height overlaps nothing.

**`IsPointInRect(rect, point, inclusive?)`**: point inside a rectangle. Inclusive by default.

**`ClampRectCenter(bounds, target)`**: moves `target` by the smallest offset that places it inside `bounds`. If `target` is larger than `bounds` on an axis, it is centered on that axis.

#### Time

**`Time`** works with Unix timestamps in seconds. `utc_offset` is in seconds (for example `25200` for UTC+7). Weekdays are numbered Monday = 1 to Sunday = 7.

| Group | Functions |
|---|---|
| Date parts | `weekday`, `is_weekend`, `is_weekday`, `is_leap_year`, `days_in_month` |
| Time until | `until_weekday(target)`, `until_weekend`, `until_workweek`, `until_next_day`, `until_next_week`, `until_next_month` |
| Period start | `start_of_day`, `start_of_week`, `start_of_month` |
| Conversion | `to_date`, `from_date(year, month, day, hour?, minute?, second?, utc_offset?)` |
| Comparison | `days_between`, `is_same_day` |
| Durations | `split_duration(seconds)`, `format_duration(seconds)` |

```luau
Time.format_duration(93784)  --> "1d 02h 03m 04s"
Time.until_weekend(os.time(), 25200)  -- seconds until Saturday 00:00 in UTC+7
```

`until_weekend` returns `0` on a weekend. `until_workweek` returns `0` on a weekday.

#### Levenshtein distance

**`LevenshteinDistance(a, b)`**: minimum number of single-byte insertions, deletions, and substitutions to turn `a` into `b`. Compares bytes, not Unicode code points, so each Cyrillic letter in UTF-8 counts as two bytes.

```luau
LevenshteinDistance("kitten", "sitting")  --> 3
```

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
