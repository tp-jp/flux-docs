# Shader requirements and per-pass compilation settings {#shader-requirements}

Declare the Shader target and GPU features needed by custom module HLSL through an Operation or Provider's `shaderRequirements`. FluxFX combines those declarations into compilation settings for the **entire Pass** containing the code. It does not compile each Module within a Pass using a separate Shader Model.

This page describes APIs added to the local implementation. A published version containing this feature has not been confirmed. Check that your package contains the APIs below.

## Requirements within a Pass {#pass-resolution}

FluxFX's baseline target is 3.5. `minimumTarget` is a minimum requirement, not a fixed value or an upper limit. Within a Pass, FluxFX chooses the highest declared target and takes the union of explicit `features`.

| Example configuration | Resolved settings |
| --- | --- |
| No added requirements | Keep target 3.5 |
| A (3.5) and B (5.0) in the same Pass | Compile the entire Pass at 5.0, including A |
| A and B in separate Passes, with no other requirements | A's Pass uses 3.5; B's uses 5.0 |
| `integers` and `mrt8` required in one Pass | Emit `#pragma require integers mrt8`, without duplicates |

Pass boundaries follow state pages and the execution plan. One Module or Operation does not necessarily correspond to one Pass. Changing `minimumTarget` does not request a dedicated Pass for that Module.

Adding a requirement can affect other processing in the same Pass. Check numerical results, appearance, and performance for the entire affected Pass. This feature does not change every Shader to target 5.0.

## Declare requirements on Operations and Providers {#declaration}

Use `FluxParticleShaderRequirements` from `TpLab.Flux.FX.Editor.Compilation.Definitions`.

| Argument | Meaning |
| --- | --- |
| `minimumTarget` | A `FluxParticleShaderTarget`; defaults to `Inherit` |
| `features` | An enumeration of `#pragma require` tokens; none by default |

Target choices are `Inherit`, `Target35`, `Target40`, `Target45`, `Target46`, and `Target50`. `Inherit` does not prevent other requirements from raising the target. `MinimumTarget` and `Features` are read-only; feature order and duplicates are normalized.

| Declaration API | How to specify requirements |
| --- | --- |
| `FluxParticleModuleContribution.Operation(...)` | Optional final argument `shaderRequirements` |
| `new FluxParticleOperationDefinition(...)` | Same argument; accessible through `ShaderRequirements` |
| `new FluxParticleValueProvider(...)` | Same argument; accessible through `ShaderRequirements` |

`FluxParticleModuleContribution` is in `TpLab.Flux.FX.Editor.Modules.Shared`. Direct Operation/Provider construction uses the `Definitions` namespace. These are Editor generation settings, not UdonSharp runtime parameters.

### Extending the Custom Lift declaration {#operation-example}

The following is a **named argument fragment** to add to the existing `contribution.Operation(...)` call in [CustomLiftDefinition](./custom-modules.md#definition). Add a comma after the existing final argument, then insert this before the closing parenthesis.

```csharp
shaderRequirements: new FluxParticleShaderRequirements(
    minimumTarget: FluxParticleShaderTarget.Target50,
    features: new[] { "integers" })
```

This illustrates a declaration for an HLSL extension that needs target 5.0. **It is not required by the existing Custom Lift or the minimal template.** Target 3.5 already includes integer features, so using `integers` alone does not require 5.0. See [Unity's target and feature list](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-ShaderCompileTargets.html).

To require a feature without declaring a higher target, omit `minimumTarget`. For example, this argument explicitly requests integer features:

```csharp
shaderRequirements: new FluxParticleShaderRequirements(
    features: new[] { "integers" })
```

FluxFX does not select a different numeric target from `features`. With no other target requirements, the example emits `#pragma target 3.5` and `#pragma require integers`. Both directives contribute to the required features, so inspect `Features` as well as `Target` in the resolved settings.

Declare features needed by a Provider's HLSL on that Provider. Include requirements from files included by each HLSL implementation. FluxFX does not infer requirements by analyzing HLSL source.

## Which declarations are included {#scope}

| Generated output | Requirements collected |
| --- | --- |
| Each Simulation Pass | Spawn/Update Operations assigned to that Pass and the Providers they evaluate, including Lifetime Providers used for lifecycle checks |
| Render | Render Operations and Providers evaluated by them or lifecycle checks; applied to Billboard, Mesh, and Trail Capture |
| Availability | Providers evaluated by the lifecycle check used to identify free slots |
| Clear | Baseline target 3.5; does not inherit Operation/Provider requirements |

Provider inputs are followed recursively when supplied by other Providers. Unused Providers and processing in other Passes are excluded. Merely reading updated state from another Pass does not inherit the producer Operation's requirements.

When Spawn writes are projected onto multiple state pages, requirements follow the original Operation Context and HLSL used in each Pass. They are not reduced solely to the values stored in that output page.

Requirements remain active for Modules whose code is included even when Enabled is initially OFF. Runtime branching and Shader compilation settings are separate.

## Supported features and limitations {#features}

The following tokens are accepted in `features`. Pass each as a separate array element, not as multiple tokens joined into one string.

```text
interpolators10 interpolators15 interpolators32
integers derivatives samplelod fragcoord mrt4 mrt8
2darray cubearray instancing compute randomwrite msaatex
sparsetex framebufferfetch setrtarrayindexfromanyshader tesshw
```

Unknown targets/tokens, direct `geometry` or `tessellation` requirements, keyword conditions, and strings that inject pragmas are rejected when resolving a Pass that uses the declaration, not when constructing `FluxParticleShaderRequirements`. `tesshw` is accepted, but this feature does not generate geometry/hull/domain stages or new Resource Bindings. Requesting `compute` does not convert processing into a ComputeShader.

### Combining targets with different feature sets {#target-combinations}

A numerically higher Unity target does not necessarily contain every feature of a lower target. FluxFX preserves missing features through explicit require tokens in these combinations:

| Minimum targets requested in one Pass | Emitted target | Additional require tokens |
| --- | --- | --- |
| 4.5 and 4.6 | 4.6 | `compute randomwrite` |
| 4.6 and 5.0 | 5.0 | `cubearray` |

Explicit features are added to these tokens. Output is sorted and deduplicated. Requirements for geometry/hull/domain stages that are not generated follow [Unity's target rules](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-ShaderCompileTargets.html).

Declarations alone do not establish compatibility across platforms. Verify actual Shader compilation and behavior on the target Graphics API and GPU.

## Resolved settings and custom renderers {#custom-renderer}

The following APIs in `TpLab.Flux.FX.Editor.Compilation.ShaderGeneration` expose resolved settings:

| API | Applies to |
| --- | --- |
| `FluxParticleGeneratedPass.CompileSettings` | Each Simulation Pass |
| `FluxParticleShaderProgram.RenderCompileSettings` | Render/Trail Capture |
| `FluxParticleShaderProgram.AvailabilityCompileSettings` | Availability |

Each returns `FluxParticleShaderCompileSettings`, with read-only `PassName`, `Target`, `Features`, and `PragmaSource`. Features lists require tokens emitted in addition to the target, not all features implied by that target. PragmaSource includes target, any require tokens, and comments identifying explicit declaration sources.

For a result from `FluxParticleBuildPipeline.Build(authoring)`, `result.Shaders` is the ShaderProgram. `RenderSource` does not include compilation pragmas, so embedding its HLSL alone does not apply the requirements. If a custom renderer embeds `program.RenderSource` into its own `HLSLPROGRAM`:

1. Replace the fixed `#pragma target` line in that compilation unit with the contents of `program.RenderCompileSettings.PragmaSource`.
2. Emit it in the same `HLSLPROGRAM` as RenderSource. Standard Billboard, Mesh, and Trail Capture generators already apply these settings.
3. Freeze and save the completed Shader source with `TpLab.Flux.FX.Editor.Build.FluxParticleShaderStore.Save(source, session, owner)`. Supply a running generation session and a nonempty owner; the caller manages session start/end.

PragmaSource is a string. It does not automatically rewrite arbitrary Shader text or existing Shader assets. If the custom renderer's own code needs additional features, its generator must also satisfy those requirements. If the existing target line serves the renderer's own requirements, preserve those requirements when replacing it.

## Cache identity and diagnostics {#cache-and-diagnostics}

Resolved pragmas and explicit declaration comments are part of Shader source identity. Adding a declaration to an Operation or Provider used by that Pass changes its source even if the maximum target stays the same. Adding requirements to an unused Provider does not affect that Pass's identity. Differences only in feature ordering or duplication are normalized to identical content.

ShaderStore still uses snapshots, frozen HLSL dependencies, content hashes, and ownership ledgers. Change Operation/Provider declarations and regenerate instead of editing generated assets directly. See [Generated asset management](./generated-assets.md#shader-identity) for storage and cleanup.

Requirement resolution errors include the Pass name, Module ID, Operation/Provider ID, and HLSL path. ShaderStore compilation failure messages also include declaration comments. Use the reported Pass and source to review tokens and required features.

Raising the target does not guarantee floating-point evaluation order or identical output. See [Validation and performance](./validation-and-performance.md#shader-requirements) for checks and the [change record](./release-notes.md#shader-requirements) for the limited implementation-time verification scope.
