# Shader機能要求とPass単位のコンパイル設定 {#shader-requirements}

カスタムモジュールのHLSLに必要なShader targetやGPU機能を、Operation／Providerの`shaderRequirements`で宣言できます。FluxFXは、その処理を組み込む**Pass全体**のコンパイル設定へ要求をまとめます。Moduleごとに個別のShader Modelでコンパイルする指定ではありません。

このページはローカル実装に追加されたAPIを説明します。機能追加に対応する公開版は未確認です。利用するパッケージに以下のAPIがあることを確認してください。

## 同じPassに入る要求 {#pass-resolution}

FluxFXの基準targetは3.5です。`minimumTarget`は最低条件であり、固定値や上限ではありません。同じPassで使う宣言のうち最も高いtargetを選び、明示した`features`を和集合にします。

| 構成例 | 解決結果 |
| --- | --- |
| 要求を追加しない | target 3.5を維持 |
| 同じPassにA（3.5）とB（5.0） | Pass全体を5.0でコンパイル。Aも5.0の対象になる |
| AとBが別Passで、他に要求がない | AのPassは3.5、BのPassは5.0 |
| 同じPassで`integers`と`mrt8`を要求 | 重複を除き、`#pragma require integers mrt8`を出力 |

Passの分割は状態ページと実行計画から決まります。1つのModuleやOperationが1つのPassに対応するわけではありません。`minimumTarget`を変えても、Module専用のPassを作る指定にはなりません。

要求を追加すると同じPass内の他の処理にも影響します。数値・見た目・性能を確認するときは、そのPass全体を対象にしてください。すべてのShaderを一律に5.0へ変更する機能ではありません。

## Operation／Providerへ宣言する {#declaration}

`TpLab.Flux.FX.Editor.Compilation.Definitions`名前空間の`FluxParticleShaderRequirements`を使います。

| 引数 | 意味 |
| --- | --- |
| `minimumTarget` | `FluxParticleShaderTarget`。省略時は`Inherit` |
| `features` | `#pragma require`へ渡すトークンの列挙。省略時はなし |

targetの選択肢は`Inherit`・`Target35`・`Target40`・`Target45`・`Target46`・`Target50`です。`Inherit`は他の要求による引き上げを妨げません。`MinimumTarget`・`Features`は読み取り専用で、Featuresは順序と重複が正規化されます。

| 宣言するAPI | 指定方法 |
| --- | --- |
| `FluxParticleModuleContribution.Operation(...)` | 末尾の省略可能引数`shaderRequirements` |
| `new FluxParticleOperationDefinition(...)` | 同じ引数。`ShaderRequirements`で取得できる |
| `new FluxParticleValueProvider(...)` | 同じ引数。`ShaderRequirements`で取得できる |

`FluxParticleModuleContribution`は`TpLab.Flux.FX.Editor.Modules.Shared`名前空間です。Operation／Providerの直接構築は`Definitions`名前空間です。これはEditorでの生成設定であり、UdonSharpのRuntimeパラメーターではありません。

### Custom Liftの宣言を拡張する例 {#operation-example}

次は、[CustomLiftDefinition](./custom-modules.md#definition)の既存の`contribution.Operation(...)`へ追加する**名前付き引数の部分**です。呼び出しの最後の引数の後にカンマを付け、閉じ括弧の前へ追加します。

```csharp
shaderRequirements: new FluxParticleShaderRequirements(
    minimumTarget: FluxParticleShaderTarget.Target50,
    features: new[] { "integers" })
```

これは、HLSLを拡張してtarget 5.0が必要になった場合の宣言例です。**既存のCustom Liftや最小テンプレートに必要な設定ではありません。** 整数機能はtarget 3.5にも含まれるため、`integers`を使うだけで5.0が必須になるわけではありません。[Unityのtargetと機能一覧](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-ShaderCompileTargets.html)も参照してください。

targetの引き上げを宣言せず、機能だけ要求する場合は`minimumTarget`を省略します。例えば整数機能を明示する引数は次のとおりです。

```csharp
shaderRequirements: new FluxParticleShaderRequirements(
    features: new[] { "integers" })
```

`features`からtargetの数値を自動で選び直すことはありません。他にtarget要求がなければ、上の例は`#pragma target 3.5`と`#pragma require integers`を出力します。必要な機能はtargetとrequireの両方で指定されるため、解決結果は`Target`だけでなく`Features`も確認してください。

ProviderのHLSLで必要な機能はProviderへ宣言します。各HLSLがincludeするファイルの要求も含めてください。HLSLの内容を解析して要求を自動推論する処理はありません。

## どの処理の要求を集約するか {#scope}

| 生成物 | 集約する要求 |
| --- | --- |
| Simulationの各Pass | そのPassへ割り当てられたSpawn／Update Operationと、それらが評価するProvider。Lifetimeによる生存判定のProviderも含む |
| Render | Render Operationと、その評価や生存判定で使うProvider。Billboard・Mesh・Trail Captureへ適用 |
| Availability | 空きスロット判定のための生存判定で評価するProvider |
| Clear | 基準target 3.5。Operation／Providerの要求は引き継がない |

Providerの入力に別のProviderがあれば、再帰的に追跡します。未使用のProviderや、別Passの処理は対象外です。更新済みの状態を別Passから読むだけでは、その状態を作ったOperationの要求は引き継ぎません。

Spawnの書き込みが複数の状態ページへ割り当てられる場合、各Passで使う元OperationのContextとHLSLに合わせて要求を集約します。出力ページに保存する値だけを見て要求を省くわけではありません。

初期状態がEnabled OFFでも、コードを組み込むModuleの要求は有効です。実行時の条件分岐で計算を止めることと、Shaderのコンパイル条件は別です。

## 対応する機能と制約 {#features}

`features`に指定できるトークンは次のとおりです。1つの文字列に複数のトークンを連結せず、それぞれを配列要素として渡します。

```text
interpolators10 interpolators15 interpolators32
integers derivatives samplelod fragcoord mrt4 mrt8
2darray cubearray instancing compute randomwrite msaatex
sparsetex framebufferfetch setrtarrayindexfromanyshader tesshw
```

不明なtarget／トークン、`geometry`・`tessellation`の直接要求、キーワード条件、pragmaを挿入する文字列は、要求を使うPassの解決時に拒否されます。`FluxParticleShaderRequirements`の構築時点で検証するわけではありません。`tesshw`は受け付けますが、geometry／hull／domain stageや新しいResource Bindingを生成する機能ではありません。`compute`を要求しても、計算処理をComputeShaderへ変換するわけではありません。

### target同士で含まれる機能が異なる場合 {#target-combinations}

Unityのtargetは、数値が大きければ小さいtargetの全機能を含む、という関係ではありません。FluxFXは次の組み合わせで不足する機能を明示requireに残します。

| 同じPass内の最低target要求 | 出力するtarget | 補うrequire |
| --- | --- | --- |
| 4.5と4.6 | 4.6 | `compute randomwrite` |
| 4.6と5.0 | 5.0 | `cubearray` |

表のrequireに、明示したfeaturesも加わります。出力は辞書順・重複なしです。生成しないgeometry／hull／domain stageに関する扱いは[Unityのtarget規則](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-ShaderCompileTargets.html)に従います。

この宣言だけでプラットフォーム全体の互換性を判定することはできません。実際のShaderコンパイルと、対象Graphics API・GPUでの動作を確認してください。

## 解決結果と独自Renderer {#custom-renderer}

`TpLab.Flux.FX.Editor.Compilation.ShaderGeneration`名前空間のAPIから解決結果を取得できます。

| API | 対象 |
| --- | --- |
| `FluxParticleGeneratedPass.CompileSettings` | 各Simulation Pass |
| `FluxParticleShaderProgram.RenderCompileSettings` | Render／Trail Capture |
| `FluxParticleShaderProgram.AvailabilityCompileSettings` | Availability |

いずれも`FluxParticleShaderCompileSettings`を返します。読み取り専用の`PassName`・`Target`・`Features`・`PragmaSource`を持ちます。Featuresはtargetに加えて出力するrequireであり、targetに含まれる全機能の一覧ではありません。PragmaSourceにはtarget、必要なrequire、明示した宣言元のコメントが含まれます。

`FluxParticleBuildPipeline.Build(authoring)`の戻り値では、`result.Shaders`がShaderProgramです。`RenderSource`にはコンパイル用のpragmaが含まれないため、HLSL本体だけを組み込んでも要求は反映されません。独自Rendererが`program.RenderSource`を自身の`HLSLPROGRAM`へ組み込む場合は、次の手順で接続します。

1. 同じコンパイル単位にある固定の`#pragma target`行を、`program.RenderCompileSettings.PragmaSource`の内容へ置き換えます。
2. RenderSourceと同じ`HLSLPROGRAM`内に出力します。標準のBillboard・Mesh・Trail Capture生成処理はこの設定を適用済みです。
3. 完成したShader本文を、`TpLab.Flux.FX.Editor.Build.FluxParticleShaderStore.Save(source, session, owner)`で固定・保存します。実行中の生成セッションと空でないownerを渡し、セッションの開始・終了は呼び出し側で管理します。

PragmaSourceは文字列です。任意のShader本文や既存Shader Assetを自動で書き換えません。独自Renderer自身のコードに追加の要求がある場合も、その生成側で必要条件を満たしてください。既存のtarget行に独自Renderer側の理由がある場合は、置き換えによってその必要条件を失わないようにします。

## キャッシュと診断 {#cache-and-diagnostics}

解決済みpragmaと明示した宣言元コメントは、Shader本文の一部として識別されます。そのPassで使うOperation／Providerへ宣言を追加すると、最大targetが変わらなくても本文が変わります。未使用のProviderへの要求追加は、そのPassの識別に影響しません。機能の列挙順や重複だけの違いは正規化され、同じ内容になります。

ShaderStoreによるスナップショット、依存HLSLの固定、内容hash、所有台帳の管理は引き続き使います。生成物を直接編集せず、Operation／Providerの宣言を変更して再生成してください。保存と整理の関係は[生成物の管理](./generated-assets.md#shader-identity)を参照してください。

要求の解決エラーにはPass名、Module ID、Operation／Provider ID、HLSLパスが含まれます。ShaderStoreのコンパイル失敗通知にも宣言元コメントが含まれます。エラーのPassと宣言元を確認し、トークンや必要機能を見直します。

targetを上げても浮動小数点の演算順序や出力一致は保証されません。確認手順は[検証と性能](./validation-and-performance.md#shader-requirements)、実装時の限定的な検証結果は[変更記録](./release-notes.md#shader-requirements)を参照してください。
