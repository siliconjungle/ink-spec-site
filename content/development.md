# Current development and remaining work

Reviewed 3 December 2026 against the local Rigamaroll graphics workspace.
This is a development summary, not a published package or release receipt.
The distribution and independent packages still need coherent main pins, locked
integration checks, the matching core-package receipt and green CI. Installing
GitHub main does not automatically include unpublished local changes.

## Intended application

Deliver one Ink-authored Rigamaroll application and complete Ink Studio using
the same libraries, with generated generic platform hosts. No game-specific
handwritten Rust, JavaScript or WGSL should remain. Generic platform adapters
still implement OS/browser APIs. General graphics, source constraints and allowed
behavior sets, checked optimisation, CPU/GPU/format/layout/boundary planning,
learning/rendering loops and complete web/macOS/Windows acceptance remain in scope.

## Current evidence and its boundaries

| Area | Bounded evidence | Remaining boundary |
| --- | --- | --- |
| Typed graphics | Ink vertex/fragment source and libraries, WGSL/GLSL ES emission, shared ABI and render hosts | Full graphics coverage, numerical/refinement proofs and device coverage |
| Compute | Bounded entries and writable storage on real Metal/WebGPU fixtures; WebGL2 rejects compute | Workgroup memory, barriers, atomics, derivatives/uniformity and general scheduling |
| Game renderer | Typed Ink source; 165 frozen native images match | Complete browser scenes/lifecycle and strict performance |
| Browser candidate | One complete 448×252 entrance matches native WebGL2 output exactly | Split graph exact matches: native 133/166, WebGPU 28/166, WebGL2 11/166; full matrix open |
| Application protocol | Generated native/browser fixture hosts; exact fixture state/pixels; explicit JS or Wasm CPU | Complete effects, timing, recovery and actual game/Studio migration |
| Game CPU policy | Flow, menus, controls and Book/progression; source-owned level selection across all 917 valid selectors; bounded combined simulation/camera transactions | Complete application flow, input/effects, save codecs and integrated game loop |
| Camera and lens | All 440 retained release-native pose samples and 213 complete frame histories / 378 updates match across reference/native/JS/Wasm, with 165 cross-host restores | Full application/target pixel and performance acceptance; no universal native-libm equivalence |
| Game presentation data | All ten modes, 1,707 complete cases and 8,554,237 raw words per backend match original native packing on reference/native/JS/Wasm | Supplied camera output; complete application-loop and rendered pixels remain open |
| Numerical libraries | Eleven Ink functions; 38,788 cases agree across reference/native/JS/Wasm | Native platform differences; no game adoption or universal accuracy proof |
| Studio rendering | Main splat/contour/palette shaders authored in Ink; selected native/browser comparisons | Full application, resources/lifecycle, game consumption and performance |

The shipped game still uses its original host integration. Pure policy histories
and generic fixtures do not prove full game state, saves or performance. CPU
fallback is not GPU execution evidence.

## Remaining tasks

The local generated ledger `coverage/TASKS.md` has 32 completed tasks out of 47,
with no stale receipts at this review. Different task sizes make that unsuitable
as a completion percentage. Its 15 open tasks are:

1. Finish the one-source game/application loop around the verified camera and frame components.
2. Finish common effects, input, audio, storage and recovery.
3. Finish Ink Studio in these libraries and integrate its output with the game.
4. Close the complete browser scene/lifecycle matrix.
5. Pass strict whole-game performance acceptance.
6. Complete required compute/effect/uniformity graphics coverage.
7. Connect graphics behavior sets/refinements to source-bound proofs.
8. Author reusable graphics optimisation laws in knowledge.
9. Select admitted CPU/GPU, representation and boundary plans using comparable costs.
10. Connect learning state/objectives/feedback to rendering.
11. Implement the admitted rendering differentiation domain.
12. Validate learned shader and execution-plan proposals.
13. Complete WebGPU/WebGL2 application exports and recovery.
14. Complete required macOS/Windows install, lifecycle and performance matrices.
15. Finish independent packages, pins/locks, core receipt, CI and publication.

The newly checked task is bounded camera/lens/scene source conformance; the
overall game/application task stays open. Specific shared-host gaps include
gamepad/device events, recorded clock/entropy inputs, source-selected render
graphs and complete mode/Book/control/defeat presentation packing.

macOS arm64 Metal and selected Chrome GPU paths have component evidence.
macOS x64, Windows Direct3D/Vulkan and required Safari/Firefox paths do not have
complete end-to-end acceptance. Native iOS, Android and Linux delivery are not
established by these results. WebGL2 has a separate capability contract; WGSL
compute does not become WebGL2 compute through translation.

## Performance and authority

The strict performance gate remains open. Three alternating paired shader-only
rounds for the integer-grid candidate include entrance p50 +0.66% and p95 +4.05%.
This is one-host shader isolation, not complete game FPS. The candidate remains
unadopted. Preserve losing measurements and the original baseline.

The canonical lens curve has a separate scalar measurement: 8.40 ns → 5.79 ns
over the application's FOV range 70–105, but 5.93 ns → 10.02 ns over the complete
256-value byte domain. The wider sweep regresses. One warmup pair and five
alternating pairs use the same release/ThinLTO process; this excludes setup and
does not establish whole-frame/game speed or automatic profitable selection.

Correctness, applicability and profitability are separate. Graphics constraints,
exact/disjunctive/explicitly approximate contracts and transformation proofs must
bind actual source. Names, hashes, profiles and passing fixtures grant no rewrite
permission. Automatic selection needs comparable offline lifecycle evidence or
an admitted validated cost model; otherwise keep the conservative CPU baseline.
Runtime performs no profitability probes.

The local coverage inventory has 7,339 entries and 286 modules with 6,199
named declarations. Full-language feature gates remain open. Inventory presence
is not implementation, proof or device coverage. Historical receipts retain their
recorded identities.

## Further documentation and evidence

[The implementation reference](./reference.html), [guide](./guide.html) and
[performance evidence](./performance.html) describe the published compiler.
The development numerical API below requires unpublished compiler/library work.

Local task/coverage ledgers live under `coverage/`. The sibling graphics workspace
retains `ink-dungeon/ink/APPLICATION-PORT.md`, `implementation-status.json` and
source-bound receipts under `proofs/`, including `camera-numerics-verified.json`.
Those paths may be absent from a standalone language checkout. Local Git source
overlays preserve reproduction inputs; they are not published-main/CI receipts.
Older reports absent from a trimmed checkout remain in Git with historical scope.

## Numerical libraries

These are ordinary Ink algorithms with explicit input/output types.

| Import | Function | Meaning |
| --- | --- | --- |
| `std:libm` | `scalbnf(x:f32,n:i32)->f32` | Binary32 scaling by an integer power of two |
| `std:libm` | `scalbn(x:f64,n:i32)->f64` | Binary64 exponent scaling |
| `std:libm` | `expf(x:f32)->f32` | Explicit binary32 exponential algorithm |
| `std:libm` | `exp(x:f64)->f64` | Explicit binary64 exponential algorithm |
| `std:libm` | `expf_wide(x:f32)->f32` | Binary64 exponential followed by F32 narrowing |
| `std:libm` | `hypotf(x:f32,y:f32)->f32` | Scaled hypotenuse with binary64 squared-sum intermediates |
| `std:trig` | `sinf(x:f32)->f32` | Sine, radians |
| `std:trig` | `cosf(x:f32)->f32` | Cosine, radians |
| `std:trig` | `tanf(x:f32)->f32` | Tangent, radians |
| `std:trig` | `sincosf(x:f32)->Vec2<f32>` | Sine in `.x`, cosine in `.y` |
| `std:power` | `powf(x:f32,y:f32)->f32` | Binary32 power, including signed/special-value branches |

```ink-development
module example.numerical_libraries;
import "std:libm" as libm;
import "std:trig" as trig;
import "std:power" as power;

fn response(angle:f32, age:f32)->Vec3<f32> {
    let pair=trig.sincosf(angle);
    return vec3(pair.x, pair.y, libm.expf(-7.0*age));
}

fn weight(value:f32)->f32 {
    return power.powf(value, 1.6);
}
```

`std:math` remains separate. Its `sin_approx`, `cos_approx`, `exp_approx` and
`log_approx` return `Option` and reject inputs outside their stated domains.
Importing another module does not replace them or authorize changing existing
arithmetic or host math calls.

## Numerical contracts and device limits

Calling a function selects its authored floating-point operation sequence.
CPU primitives provide separate round-to-nearest, ties-to-even operations,
gradual underflow and existing NaN rules: arithmetic/conversion canonicalizes
NaNs, while direct returns can preserve input payloads. Exception flags and errno
are not observable state. Reassociation, fused multiply/add, reduced precision
and native-intrinsic substitution need separate admission.

The scaling, exponential, hypotenuse, power and trigonometric kernels derive from
pure Rust libm 0.2.16 with default features disabled, commit
`dfd2203a4d6110820ad7bb65cafe1bf331a03a3d` in
[rust-lang/compiler-builtins](https://github.com/rust-lang/compiler-builtins/tree/dfd2203a4d6110820ad7bb65cafe1bf331a03a3d/libm).
The trigonometric large-input reducer is separate authored integer arithmetic
with 384 reciprocal bits and bounded binary reduction. It covers the F32 input
representation without claiming the upstream reduction sequence or a universal
accuracy proof. Upstream error analysis is not an Ink proof. Notices remain in
`knowledge/libraries/LIBM-NOTICE.md` and each module.

Reference, Rust, JavaScript and Wasm CPU implementations execute these routines.
Binary64 and exact integer intermediates are not silently narrowed for a device.
A generic GPU bundle may build with a CPU fallback reason; `gpu-required` rejects
unavailable GPU execution. Successful bundle generation and CPU outputs are not
GPU coverage. This domain differs from native numerical contracts inside a
graphics region.

## Numerical validation and game compatibility

| Corpus | Cases | Independent comparison |
| --- | ---: | --- |
| Scaling/exponentials/hypotenuse | 8,818 | Pinned libm and all four CPU implementations |
| Trigonometry | 10,260 | Same, including large inputs and reduction boundaries |
| Power | 19,710 | Same, including camera `x^1.6` inputs and special branches |

All 38,788 cases agree exactly across the four CPU implementations, including
complete query outcomes and final fixture checkpoints. These finite corpora
include exceptional values; they are not universal accuracy proofs or complete
game histories. A separate generic host check verifies ten exact CPU/JavaScript
outputs and required-GPU rejection.

Native platform results are retained separately and differ in some cases.
Even `expf_wide` differs from native F32 exponential in four selected cases.
The shipped game still uses its original host. The current source camera
candidate uses explicit portable motion algorithms and a complete canonical
byte-domain lens curve: 256 exact ratio words selected from the retained native
release baseline. Ordinary builds read this fixed application data and do not
call platform maths to regenerate it.

The curve clears the historical 272 focal-length differences in the 440-case
release pose corpus. All 440 original portable controls also remain checked
through the separate portable policy. Complete-frame acceptance retains every
original 114-history / 279-update input and adds 99 histories, completing all
36 application FOV values at shakes 0/50/100: 213 histories, 378 updates and 591
complete calls agree on all four CPU implementations, including exact state and
165 cross-host restores. These are bounded native-release comparisons, not
universal platform-libm equivalence or full game adoption.

The combined source-owned simulation/camera/level scene also passes its complete
unchanged six-history / 42-frame / 240-call corpus with the canonical camera,
including 18 failed transactions, twelve speculative level-key changes and
60 cross-host restores. Its native/reference/JavaScript/Wasm checkpoints agree.

The post-camera presentation packet is now also authored in Ink. It matches the
original Rust packing block across all ten modes, 40 Book/menu presence
combinations, all 1,475 retained Book screen states, 39 notices, defeat-source
casts, reward boundaries and selection-rounding controls. All 1,707 complete
calls agree across reference/native/JavaScript/Wasm, including 8,554,237 raw
words per backend, exact packet lengths, errors, events and versions. Nine
malformed-source inputs check new fallible boundaries separately from the
original fixed-array ABI. Empty fixture checkpoints agree, with 26 restored
queries; this does not establish durable application state. The camera image
is supplied explicitly, so this closes the post-camera data comparison rather
than integrated game rendering or performance. Receipt:
`proofs/game-presentation/verified.json` in the local graphics workspace.

The generated compute host rejects required GPU execution for the current
optional-F32/bit-conversion lens expression and preserves exact CPU fallback.
This remains a GPU capability gap. Full state/save, application, target rendering,
Studio, exports and strict whole-game performance acceptance remain open.
No approximation or optimisation authority follows from these tests.

Selected local receipts in the sibling graphics workspace are
`proofs/libm-verified.json`, `proofs/trig-verified.json`,
`proofs/power-verified.json`, `proofs/trig-cpu-fallback-verified.json` and
`proofs/camera-numerics-verified.json`. Bindings retain source, locked independent
oracles, complete inputs/outcomes, native differences and reproduction inputs.
New camera receipts are `proofs/game-camera-lens/verified.json` and
`proofs/game-camera-frame-canonical/verified.json`; the separate scalar results
are in `proofs/game-camera-lens/benchmark/result.json`. These local receipts are
not a published release.

## Ink graphics and application source

The local compiler accepts named functions and resources inside a `graphics`
region and compiles checked source to WGSL or GLSL ES 3.00. Ordinary Ink also
authors render-pass declarations and the application state/event/command loop.
Generic runtime adapters implement window/canvas, GPU and platform APIs.
This removes the need for handwritten per-platform game code only once the
complete application migration and all acceptance gates are finished.

```ink-development
module example.development_graphics;
graphics {
    @fragment @location(0)
    fn color(@builtin(position) p:Vec4<f32>)->Vec4<f32> {
        return Vec4<f32>(p.x / 256.0, p.y / 256.0, 0.0, 1.0);
    }
}
```

This syntax example is checked with the local development compiler; it is not
a promise that the published CLI or independently pinned browser editor accepts
it. The ordinary application protocol returns ordered commands after a committed
model step; emitting core-event step entries currently reject because no app
outbox consumer exists. Full input/audio/save/recovery behavior is unfinished.

Graphics precision follows the explicit target contract. CPU exact arithmetic is
a different domain. Format/precision reduction, pass changes, CPU/GPU moves and
learned proposals still require source-bound admission and comparable lifecycle
costs. Current compute rejects WebGL2; no implicit equivalent rewrite is claimed.
