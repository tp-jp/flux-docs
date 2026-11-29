# カスタムモジュール {#custom-modules}

カスタムモジュールを作ると、独自の粒子処理をInspectorの **Add Module** から追加できます。ここでは、FluxFXの実装例`CustomLift`を基に、時間で強さが変わる加速度を追加します。モジュール作者向けの章です。[モジュールの基本](./modules.md)と[実行時のパラメーター変更](./runtime-parameters.md)を先に確認してください。

初めて作る場合は、開発版の生成機能を使う[カスタムモジュール入門](./custom-module-quickstart.md)から始められます。この章では、Custom Liftを手動で作成しながら各ファイルを説明します。

## この章の進め方 {#reading-guide}

最初に[FluxFXの全体構成](./architecture.md)で、Editorでの処理生成と実行時の役割分担を確認してください。この章では、その仕組みに独自の処理を追加します。

Phaseや保存する値の選び方、Provider、Parameterの変更方針は[データと実行モデル](./data-and-execution.md)で説明しています。サンプルを独自の処理へ変更する際に参照してください。

[クイックスタート](./quickstart.md)でFluxParticleSystemを配置し、プレビューできるプロジェクトを用意してください。この章では、Inspectorから追加でき、UdonSharpから強さ・方向・有効状態を変えられるCustomLiftを作ります。

1. [全体像](#overview)で、設定・契約・処理・ハンドルのつながりを確認します。
2. [必要なファイル](#structure)から順にコードを作り、[Inspectorで追加して確認する](#try-it)まで進めます。
3. 独自の処理へ変更するときに、[リファレンスのValue ID一覧](./custom-module-reference.md#standard-value-ids)と[Operation ID・実行順](./custom-module-reference.md#standard-operation-ids)を参照します。

コード例はファイルごとに分かれています。途中では未作成のクラスへの参照があるため、必要なファイルを揃えてからコンパイル結果を確認してください。

## カスタムモジュールの全体像 {#overview}

カスタムモジュールは、Inspectorに保存した設定を使って、FluxFXの粒子処理に独自の計算を組み込む仕組みです。この章のCustomLiftでは、利用者がStrength（加速度の強さ）とDirection（方向）を設定し、GPUが更新ごとに粒子の速度へ加速度を加えます。UdonSharpからは、実行中にその強さや方向を変更できます。

設定を保存するクラス、処理を組み立てるEditorコード、GPUで動くHLSL、UdonSharpから操作するハンドルを分けて用意します。各部分の役割は次のとおりです。

<div class="development-figure">
  <a class="diagram-light" href="../diagrams/fluxfx-module-parts-ja-light.svg" target="_blank" rel="noopener" title="図を別タブで拡大表示"><img src="/diagrams/fluxfx-module-parts-ja-light.svg" alt="Moduleの設定とContractのルールをDefinitionが結び付け、HLSLを登録します。生成後はHandleから実行用Parameterを変更します。" width="480" height="738" /></a>
  <a class="diagram-dark" href="../diagrams/fluxfx-module-parts-ja-dark.svg" target="_blank" rel="noopener" title="図を別タブで拡大表示"><img src="/diagrams/fluxfx-module-parts-ja-dark.svg" alt="Moduleの設定とContractのルールをDefinitionが結び付け、HLSLを登録します。生成後はHandleから実行用Parameterを変更します。" width="480" height="738" /></a>
</div>

図はCustomLiftの構成です。Editorでの登録・生成と、実行時のParameter変更を分けています。Handleは生成済みのParameterを変更し、ModuleやDefinitionを書き換えるものではありません。

| 構成 | 役割 |
| --- | --- |
| Module | Inspectorに保存する設定。`FluxParticleModule`を継承する通常のC#クラス |
| Contract | パラメーターのID・型・変更方針と、ハンドルで使う番号を定義する |
| Definition | Moduleの設定からパラメーター、読み書きする値、実行処理を登録するEditorコード |
| HLSL | GPUで行う粒子処理 |
| Handleと拡張メソッド | UdonSharpから設定を変更するための入口 |

Module自体はUdonSharpBehaviourでもGameObjectへ追加するComponentでもありません。Inspectorのモジュール一覧に保存し、ビルド時にGPU処理へ変換します。HLSLだけを置いてもモジュールとして登録されません。

### 設定から実行までの流れ {#lifecycle}

この例では、Definitionが保存済みのStrengthとDirectionをBindし、生成されたHLSLが速度へ加速度を加えます。Handleはその実行用Parameterを変更します。共通の生成・実行の流れは[全体構成](./architecture.md#compilation)を参照してください。

### ContractとDefinitionの違い {#contract-and-definition}

**Contract（契約）は、パラメーターのルールです。** 例えばStrengthについて、「IDは`custom-lift.strength`、型はfloat、実行中の変更を許可する」と宣言します。また、そのパラメーターをハンドルの何番で扱うかも決めます。粒子の加速方法やInspectorで設定した値そのものは、Contractには記述しません。

**Definition（定義）は、そのルールを使って処理を登録するコードです。** Moduleから読み取ったStrengthを`Bind`でContractへ結び付け、計算の入力・出力とHLSLを指定します。実際の「方向 × 強さ × 更新間隔を速度へ加える」という式はHLSLに書きます。

Strengthを例にすると、次のようにつながります。

| 部分 | Strengthの扱い |
| --- | --- |
| Module | Inspectorで指定した値を保存する。初期値は2 |
| Contract | `custom-lift.strength`をfloat・`Live`として宣言し、`CustomLiftParameter.Strength`の番号に対応させる |
| Definition | `Bind`でModuleの値を初期値として登録し、Operationが使うパラメーターに含める |
| HLSL | `ctx.parameterCustomLiftStrength`として受け取り、加速度を計算する |
| Handle | `SetStrength(5f)`などの呼び出しを、対応する実行用パラメーターの変更へつなぐ |

### GPU処理の登録に使う用語 {#processing-terms}

| 用語 | 意味とこの例での使い方 |
| --- | --- |
| Parameter | 設定として渡す値。StrengthやDirectionなど。粒子ごとに別の値を持つものではない |
| Value | 計算で読み書きする値。`particle.velocity`は粒子ごとの速度、`step.time`はシステム共通の時間 |
| Provider | Valueを供給する仕組み。ここでは`step.time`をUniformとしてGPUへ渡す |
| Operation | 一つの処理の登録。実行するPhase、読むValue、書くValue、使用するParameter、HLSL関数、依存関係をまとめる |
| Context | HLSL関数に渡される構造体。Operationの宣言を基にFluxFXが生成し、必要なValueとParameterをフィールドとして持つ |

Module IDはモジュール種別、Parameter IDは設定値、Value IDは計算で扱うデータ、Operation IDは処理を識別します。CustomLiftではそれぞれ`custom.fluxfx.lift`、`custom-lift.strength`、`particle.velocity`、`custom-lift`です。似た名前でも用途が異なります。

CustomLiftのOperationはUpdateで動き、速度と時間を読み、速度を書き換えます。読み書きするValueと処理間の依存関係を宣言することで、FluxFXが他のモジュールと組み合わせた処理順を決められます。Inspectorの表示グループを決めるStageとは役割が異なります。

## 必要なファイル {#structure}

以下は利用先プロジェクトのAssets内へ作成する例です。VCCで導入したパッケージにサンプルフォルダーが存在することは前提にしていません。同名のCustomLiftを既に導入している場合は重複作成せず、既存の定義を使ってください。

```text
Assets/FluxFX/Samples/CustomLift/
├─ Runtime/
│  ├─ CustomLiftModule.cs
│  ├─ CustomLiftIds.cs
│  ├─ CustomLiftParameter.cs
│  ├─ CustomLiftHandle.cs
│  ├─ TpLab.Flux.FX.Samples.CustomLift.asmdef
│  └─ TpLab.Flux.FX.Samples.CustomLift.asset  ← U# Assembly Definition
└─ Editor/
   ├─ CustomLiftContract.cs
   ├─ CustomLiftDefinition.cs
   └─ CustomLift.hlsl
```

## アセンブリを準備する {#assemblies}

Runtimeフォルダーに次のasmdefを作成します。UdonSharp用ハンドルを含むため、通常のUnityのアセンブリ定義に加え、U# Assembly Definitionも必要です。

```json
{
  "name": "TpLab.Flux.FX.Samples.CustomLift",
  "rootNamespace": "TpLab.Flux.FX.CustomModules",
  "references": [
    "VRC.Udon",
    "UdonSharp.Runtime",
    "TpLab.Flux.FX.Udon",
    "TpLab.Flux.FX.Scripts"
  ],
  "autoReferenced": true
}
```

Unityでこのasmdefを選び、**Assets → Create → U# Assembly Definition** を実行します。生成されたアセットの **Source Assembly** が上のasmdefを参照していることを確認してください。

この配置ではEditorフォルダーはRuntimeのasmdefの外側です。独自の親asmdefがない場所へ置き、Editorコードは通常のEditorアセンブリでコンパイルします。既存のasmdef配下へ組み込む場合は、Editor専用アセンブリを分け、Runtime側のアセンブリ、`TpLab.Flux.FX.Editor`、`TpLab.Flux.FX.Editor.Contracts`、`TpLab.Flux.FX.Scripts`への参照を揃えます。Runtime側からEditorコードを参照しないでください。

## Inspectorの設定クラスを作る {#module-settings}

`Runtime/CustomLiftModule.cs`に保存します。初期値はStrengthが2、Directionが上方向です。

```csharp
using System;
using TpLab.Flux.FX.Scripts.Modules;
using UnityEngine;

namespace TpLab.Flux.FX.CustomModules
{
    [Serializable]
    public sealed class CustomLiftModule : FluxParticleModule
    {
        [SerializeField]
        float strength = 2.0f;

        [SerializeField]
        Vector3 direction = Vector3.up;

        public float Strength => strength;

        public Vector3 Direction => direction;

        public override FluxParticleExecutionStage Stage => FluxParticleExecutionStage.VelocityUpdate;

        public override FluxParticleAttribute ReadAttributes => FluxParticleAttribute.Velocity;

        public override FluxParticleAttribute WriteAttributes => FluxParticleAttribute.Velocity;
    }
}
```

`[Serializable]`と公開された引数なしコンストラクターが必要です。このクラスではコンストラクターを省略しているため、自動的に条件を満たします。`[SerializeField]`のフィールドが設定として保存されます。基底クラスのEnabledを引き継ぐため、同じ有効フラグを追加する必要はありません。

StageはInspectorの表示グループを決めます。読み書きする属性も処理に合わせて宣言しますが、これだけではHLSLの実行順や入出力は登録されません。後述するDefinitionで具体的な処理を登録します。

## IDとパラメーターの契約を作る {#parameter-contract}

`Runtime/CustomLiftIds.cs`に、ModuleのIDを置きます。

```csharp
namespace TpLab.Flux.FX.CustomModules
{
    public static class CustomLiftIds
    {
        public const string Module = "custom.fluxfx.lift";
    }
}
```

`Runtime/CustomLiftParameter.cs`に、ハンドルとContractで共有する番号を定義します。

```csharp
namespace TpLab.Flux.FX.CustomModules
{
    public enum CustomLiftParameter
    {
        Strength,
        Direction
    }
}
```

`Editor/CustomLiftContract.cs`に保存します。

```csharp
using TpLab.Flux.FX.Editor.Contracts;
using UnityEngine;

namespace TpLab.Flux.FX.CustomModules.Editor
{
    public static class CustomLiftContract
    {
        public static FluxParticleParameterContract<float> Strength { get; } =
            FluxParticleParameter.Float("custom-lift.strength")
                .ApiName("Strength")
                .Policy(FluxParticleParameterPolicy.Live)
                .Build();
        public static FluxParticleParameterContract<Vector3> Direction { get; } =
            FluxParticleParameter.Vector3("custom-lift.direction")
                .ApiName("Direction")
                .Policy(FluxParticleParameterPolicy.Live)
                .Build();
        public static FluxParticleModuleContract Module { get; } =
            new FluxParticleModuleContractBuilder(CustomLiftIds.Module)
                .Handle("CustomLiftHandle")
                .Accessor("CustomLift")
                .Enabled("custom-lift.enabled")
                .Parameter(CustomLiftParameter.Strength, Strength)
                .Parameter(CustomLiftParameter.Direction, Direction)
                .Build();
    }
}
```

Strengthはfloat、DirectionはVector3で、どちらも`Live`なので実行中に変更できます。この契約では負のStrengthも許可します。NaNやInfinityは拒否されます。`Static`を選ぶと初回シミュレーション更新後の変更が制限されます。

enumの番号は0から連続させ、ContractとHandleで同じ対応を使います。Module ID、Parameter ID、後述するOperation IDは他のモジュールと衝突しない値にしてください。独自モジュールへ発展させるときは、自分の名前空間や固有の接頭辞へ変更し、参照先も揃えます。

`.Handle()`と`.Accessor()`は契約に名前を宣言します。この記述だけでC#のハンドルクラスや取得メソッドが作成されるわけではなく、後述のコードも用意します。

## GPU処理を登録する {#definition}

`Editor/CustomLiftDefinition.cs`に保存します。`FluxParticleModuleDefinition<CustomLiftModule>`を継承し、`ModuleId`と型付きの`Contribute`をoverrideします。基底クラスが`ModuleType`を型引数から決め、設定を`CustomLiftModule`として渡すため、手動のキャストは不要です。

```csharp
using TpLab.Flux.FX.Editor.Compilation.Definitions;
using TpLab.Flux.FX.Editor.Localization;
using TpLab.Flux.FX.Editor.Modules;
using TpLab.Flux.FX.Editor.Modules.Shared;

namespace TpLab.Flux.FX.CustomModules.Editor
{
    public sealed class CustomLiftDefinition : FluxParticleModuleDefinition<CustomLiftModule>, IFluxParticleModuleLocalization
    {
        public override string ModuleId => CustomLiftContract.Module.Id;

        /// <summary>
        /// Custom Liftの表示文言をInspectorの言語に合わせます。
        /// </summary>
        /// <param name="text">翻訳前の表示文言</param>
        /// <param name="language">Inspectorで選択中の言語</param>
        /// <returns>日本語の表示文言、または標準表示へ委ねるnull</returns>
        public string Translate(string text, Language language)
        {
            if (language != Language.Japanese) return null;
            return text switch
            {
                "Custom Lift Module" => "カスタムリフト",
                "Strength" => "強さ",
                "Direction" => "方向",
                _ => null
            };
        }

        public override void Contribute(CustomLiftModule lift, FluxParticleProgramContribution context)
        {
            var contribution = new FluxParticleModuleContribution(context, CustomLiftContract.Module, lift.Enabled);
            var strength = contribution.Bind(CustomLiftContract.Strength, lift.Strength);
            var direction = contribution.Bind(CustomLiftContract.Direction, lift.Direction);
            if (!context.Providers.ContainsKey("step.time"))
            {
                context.AddProvider(new FluxParticleValueProvider("step.time", FluxParticleProviderKind.Uniform));
            }
            contribution.Operation("custom-lift", FluxParticlePhase.Update,
                reads: new[]
                {
                    new FluxParticleValueRead("particle.velocity", FluxParticleReadVersion.StepPrevious),
                    new FluxParticleValueRead("step.delta-time", FluxParticleReadVersion.Provided),
                    new FluxParticleValueRead("step.time", FluxParticleReadVersion.Provided)
                },
                writes: new[] { new FluxParticleValueWrite("particle.velocity", FluxParticleWriteKind.Modify) },
                hlslPath: "Assets/FluxFX/Samples/CustomLift/Editor/CustomLift.hlsl", entryPoint: "FluxFX_CustomLift",
                switchable: true, parameters: new[] { strength, direction },
                optionalDependencies: new[] { "gravity", "force", "noise", "vortex", "drag", "limit-velocity" });
            contribution.Complete();
        }
    }
}
```

| 登録 | この例の意味 |
| --- | --- |
| `FluxParticleModuleDefinition<CustomLiftModule>` | 対象の設定クラスを指定する。`ModuleType`は基底クラスが提供する |
| `ModuleId` | ContractのModule IDを返す |
| `Contribute(CustomLiftModule lift, ...)` | 型付きの設定を受け取り、処理を登録する |
| `Bind` | ContractにInspectorの初期値を割り当てる |
| `reads` | 速度、更新の経過秒数、シミュレーション時間を読む |
| `writes` | `particle.velocity`を変更する |
| `hlslPath`・`entryPoint` | HLSLファイルと関数名を指定する |
| `switchable: true` | Enabledで処理の有効・無効を切り替える |
| `Complete()` | パラメーターの対応を検証し、実行時ハンドルへのBindingを確定する |

`step.time`のUniform Providerは、まだ登録されていない場合だけ追加します。パラメーターを契約に追加したら、対応するBindも追加してください。現在の構成では使わない項目は`UnavailableParameter`で明示します。

基底クラスは`IFluxParticleModuleDefinition`を実装しているため、継承したDefinitionもEditorが自動発見します。登録されるクラスは非abstractで、未指定の型パラメーターを持たず、公開された引数なしコンストラクターが必要です。この例の`CustomLiftDefinition`は条件を満たします。手動の登録メニューやパッケージ本体への追記は不要です。

HLSLの実装に追加のShader機能が必要なら、`contribution.Operation`へ省略可能な`shaderRequirements`を渡します。要求は同じPass全体へ適用されます。[宣言例と解決規則](./shader-requirements.md)を参照してください。上のCustom Liftの実装には追加の要求は不要です。

### 処理順に注意する {#execution-order}

この例の`optionalDependencies`は、[速度を更新する処理](./custom-module-reference.md#operation-pipelines)に存在する標準Writerの後へ配置する指定です。Gravity、Force、Noise、Vortex、Drag、Limit Velocityの後で加速し、これらの標準モジュールがなくても使えます。

したがって、**この例で加えた速度には、その更新のDragやLimit Velocityは適用されません**。最大速度で制限したい場合は、速度を書き換えるOperation間の依存関係を見直します。Inspectorで追加する順番やStageを変えるだけでは順序を指定できません。

速度を更新する処理では、コンパイラーが先行するWriterの結果へ読み取りを接続します。`StepPrevious`が書かれていても、標準モジュールの計算結果を常に無視するという意味ではありません。複数のカスタムモジュールが同じ値を書き換える場合も、順序を明確にし、循環依存を避けます。

## Inspectorの言語切り替えに対応する {#localization}

上のDefinitionは、任意の `IFluxParticleModuleLocalization` を実装しています。`TpLab.Flux.FX.Editor.Localization`の`Translate(string text, Language language)`に、翻訳前の表示文言とInspectorで選択中の言語（`Language.English`／`Language.Japanese`）が渡されます。ModuleのRuntimeクラスやContractではなく、Editor側のDefinitionへ実装してください。別の登録操作やFluxFX本体の翻訳ファイルの編集は不要です。

同梱のCustom Liftと上のコード例で翻訳しているのは、`Custom Lift Module`・`Strength`・`Direction`の3つです。Custom Liftのフィールドには`[Tooltip]`の指定はありません。

以下は、FluxFX本体が通常の自動描画で翻訳へ渡す文字列です。キーはParameter IDではなく、表示する箇所ごとの文字列です。

| 対象 | 翻訳キー |
| --- | --- |
| モジュールの見出し・Add Module内の名前 | Moduleクラス名をNicifyした文字列。この例は`Custom Lift Module` |
| 自動描画される項目名 | SerializedPropertyのdisplayName。この例は`Strength`・`Direction` |
| 項目のTooltip | `SerializedProperty.tooltip`。`[Tooltip("...")]`がある場合はその文言 |
| 自動描画されるenum選択肢 | `SerializedProperty.enumDisplayNames`。コード上のメンバー名と空白の入り方が異なる場合がある |

**説明用の拡張例：Tooltipを追加する場合**

以下は同梱サンプルに含まれていない、Tooltip翻訳の使い方の例です。Moduleのstrengthフィールドへ`[Tooltip("Acceleration strength.")]`を別行で追加すると、Tooltipの翻訳時には`"Acceleration strength."`が渡されます。Translateのswitchへ`"Acceleration strength." => "加速度の強さ。",`を追加して翻訳できます。項目名の翻訳時には、これとは別に`displayName`の`"Strength"`が渡されます。

翻訳は **モジュール固有の翻訳 → FluxFX標準の翻訳 → 元の文言** の順で解決されます。`null`または空文字を返すと標準翻訳へ委ねます。上の例は日本語の3項目だけを翻訳し、英語や未定義の項目は標準表示に任せます。元の文言を返すと、その文言で確定して標準翻訳へ進みません。

翻訳結果を保持する場合も、言語ごとに解決してください。初回の翻訳だけをキャッシュすると、Inspectorの言語を切り替えても表示が追従しなくなります。表示名を翻訳しても、Module ID・Parameter ID・Operation IDや保存する設定値は変更しません。

独自PropertyDrawerが内部で描く文字列は、このインターフェースでは自動翻訳されません。Drawer側で扱います。また、Play中の対応するLive項目でもラベルとenum選択肢は翻訳されますが、Tooltipには、実行中の値を表示していることと、Play終了時に変更が破棄されることを説明する共通の文言が表示されます。翻訳対応だけでLive編集への対応が追加されるわけではありません。

### 言語切り替えを確認する {#localization-checks}

1. Authoring Inspectorの **Language / 言語** をEnglishと日本語で切り替えます。
2. Add Moduleの名前、追加後の見出し、項目名、設定したTooltipとenum選択肢を確認します。この例ではCustom Lift Module／Strength／Directionがカスタムリフト／強さ／方向になります。
3. 未定義のキーが標準翻訳または元の文言で表示されることと、言語を戻すと表示も戻ることを確認します。
4. Live編集に対応させた項目がある場合は、Play中の表示も確認します。言語を切り替えても設定値やRuntime操作が変わらないことを確認してください。

## HLSLを書く {#hlsl}

`Editor/CustomLift.hlsl`に保存します。フォルダーを変えた場合はDefinitionの`hlslPath`も変更してください。

```hlsl
#ifndef FLUXFX_CUSTOM_LIFT_INCLUDED
#define FLUXFX_CUSTOM_LIFT_INCLUDED

void FluxFX_CustomLift(inout FluxCustomLiftContext ctx)
{
    float strength = ctx.parameterCustomLiftStrength * (0.5 + 0.5 * sin(ctx.valueStepTime * 2.0));
    ctx.valueParticleVelocity += ctx.parameterCustomLiftDirection * strength * ctx.valueStepDeltaTime;
}

#endif
```

`FluxCustomLiftContext`はOperation IDの`custom-lift`から生成されます。Contextを自分で再定義する必要はありません。宣言した値とパラメーターが次のフィールドへ対応します。

| ID | Contextのフィールド |
| --- | --- |
| `particle.velocity` | `valueParticleVelocity` |
| `step.delta-time` | `valueStepDeltaTime` |
| `step.time` | `valueStepTime` |
| `custom-lift.strength` | `parameterCustomLiftStrength` |
| `custom-lift.direction` | `parameterCustomLiftDirection` |

強さは`0.5 + 0.5 * sin(time * 2)`で0〜1倍に変化し、Direction × 強さ × 更新間隔（秒）を速度へ加算します。`step.time`はシステム共通のシミュレーション時間で、粒子ごとの年齢ではありません。そのため、発生時刻が異なる粒子も同じタイミングで加速度が変化します。

Directionは粒子のシミュレーション空間で指定し、正規化されません。長さを2にすると加速度も2倍、ゼロなら加速せず、負のStrengthなら方向が逆になります。Enabledをオフにすると加速度の追加が止まりますが、すでに得た速度は残ります。

## UdonSharp用ハンドルを作る {#runtime-handle}

`Runtime/CustomLiftHandle.cs`に保存します。

```csharp
using TpLab.Flux.FX.Udon.Parameters;
using TpLab.Flux.FX.Udon;
using TpLab.Flux.FX.Udon.Modules;
using UnityEngine;

namespace TpLab.Flux.FX.CustomModules
{
    public class CustomLiftHandle : FluxParticleModuleHandle
    {
    }

    public static class CustomLiftHandleExtensions
    {
        public static CustomLiftHandle CustomLift(this FluxParticleModules modules)
        {
#if COMPILER_UDONSHARP
            return (CustomLiftHandle)FluxParticleModuleHandleFactory.Get(modules, CustomLiftIds.Module);
#else
            return FluxParticleModuleHandleFactory.Get<CustomLiftHandle>(modules, CustomLiftIds.Module);
#endif
        }
        public static float GetStrength(this CustomLiftHandle handle) => handle.GetValue((int)CustomLiftParameter.Strength).x;
        public static bool SetStrength(this CustomLiftHandle handle, float strength) => handle.SetValue((int)CustomLiftParameter.Strength, FluxParticleValueType.Float, new Vector4(strength, 0, 0, 0));
        public static Vector3 GetDirection(this CustomLiftHandle handle) => handle.GetValue((int)CustomLiftParameter.Direction);
        public static bool SetDirection(this CustomLiftHandle handle, Vector3 direction) => handle.SetValue((int)CustomLiftParameter.Direction, FluxParticleValueType.Float3, direction);
    }
}
```

通常のC#とUdonSharpではFactoryの取得方法が異なるため、`COMPILER_UDONSHARP`の分岐を残してください。UdonではDataListを使うため、ハンドルのコンストラクターやインスタンスフィールドへ状態を持たせません。

`target.Modules.CustomLift()`で取得します。未追加ならnull、無効状態で追加済みならハンドルが返ります。`SetEnabled`は共通拡張メソッドです。同じModule IDには常に同じハンドル型を対応させてください。同じシステムのハンドルは再利用されますが、システムの差し替えや構成の再生成後は取得し直します。

実行開始後に呼ぶ操作例です。`CustomLiftControl`をU# Scriptとして作成し、TargetにPrefabルートを割り当てます。独自のasmdef配下に置く場合はCustomLiftのRuntimeアセンブリを参照してください。

```csharp
using TpLab.Flux.FX.CustomModules;
using TpLab.Flux.FX.Udon;
using TpLab.Flux.FX.Udon.Modules;
using UdonSharp;
using UnityEngine;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class CustomLiftControl : UdonSharpBehaviour
{
    [SerializeField]
    FluxParticleSystem target;

    public void ApplyLift()
    {
        if (target == null || target.Modules == null) return;
        var lift = target.Modules.CustomLift();
        if (lift == null) return;

        bool accepted = lift.SetStrength(5f);
        accepted &= lift.SetDirection(Vector3.right);
        accepted &= lift.SetEnabled(true);
        if (!accepted)
        {
            Debug.LogWarning("CustomLiftの一部の設定が受け付けられませんでした。");
        }
    }
}
```

Setメソッドの戻り値を確認します。複数の変更は一括処理ではなく、一部が失敗しても成功した変更は残ります。再生状態を変える場合は[再生と停止](./playback.md)のAPIを使います。

## Inspectorで追加して確認する {#try-it}

1. ファイルを保存し、UnityのC#コンパイルエラーを解消します。
2. [クイックスタート](./quickstart.md)のFluxParticleSystemを配置します。
3. FluxParticleAuthoringのInspectorで **MODULES → Velocity Update → Add Module → Custom → Custom Lift Module** を選びます。表示名は型名から生成されます。
4. Mainの **Simulation Space** をLocal、Start Speedを0、Start Lifetimeを3にし、Custom Lift ModuleのStrengthを2、Directionを`(0, 1, 0)`にします。他の動きのモジュールは外して比較します。
5. プレビューをRestartし、上向きに加速する粒子を確認します。Custom Lift ModuleのEnabledをオフにし、もう一度Restartして差を確認します。
6. 通常のシーンリロードを有効にしてPlay Modeへ入り、生成エラーがないことを確認します。実行開始後に`ApplyLift`を呼び、強さと方向が変わることを確認します。

読み取り・書き込み・パラメーター型が一致していても、HLSLの式が意図どおりかは実際の表示で確認します。移動範囲を含むCulling Boundsも設定してください。

## 独自のモジュールへ変更する {#adapt-example}

CustomLiftが動いたら、変更したい内容に応じて次の部分を揃えます。

| 変更したいこと | 変更する部分 |
| --- | --- |
| 別のモジュールとして追加する | クラス名・名前空間・Module ID・Parameter ID・Operation IDを固有のものにし、Definition・Handleの参照、HLSLのContext名・関数名・パスを揃える |
| 設定項目を追加する | Moduleの保存フィールド、Contractとenum、DefinitionのBindと使用Parameter、Handleの取得・設定メソッドを追加する |
| 粒子の計算式を変える | HLSLを変更する。使う値が変わる場合はDefinitionのreads・writes・parametersも変更する |
| 他のモジュールと組み合わせる | 同じValueを書くOperationとの順序を宣言し、併用時と未追加時を確認する |

例えばStrengthを使う式だけを変えるなら、IDやハンドルを変更する必要はありません。新しいParameterをHLSLで使う場合は、ContractとBindだけでなく、Operationの`parameters`にも含めます。HLSLのContextのフィールドは、このOperationの宣言から生成されます。

<span id="standard-value-ids"></span>
<span id="core-values"></span>
<span id="conditional-values"></span>
<span id="value-read-versions"></span>
<span id="standard-operation-ids"></span>
<span id="core-operations"></span>
<span id="module-operations"></span>
<span id="operation-dependencies"></span>
<span id="operation-pipelines"></span>
<span id="custom-operation-order"></span>

## リファレンス

標準の[Value ID](./custom-module-reference.md#standard-value-ids)、[Operation IDと実行順](./custom-module-reference.md#standard-operation-ids)、[HLSLの実装規約](./custom-module-reference.md#hlsl-conventions)はリファレンスにまとめています。

## 問題が起きたとき {#troubleshooting}

失敗した段階ごとの切り分けと性能の確認は[検証と性能](./validation-and-performance.md)にまとめています。

| 症状 | 確認すること |
| --- | --- |
| Add Moduleに表示されない | Definitionのコンパイル、基底クラスに指定したModule型、Serializable、引数なしコンストラクターを確認する。同じ型を追加済みならメニューには出ない |
| `Duplicate Module ID` / `Duplicate Module type` | 同じサンプルや定義を二重に導入していないか |
| `Unassigned Module handle slot` | Contractの全項目をBindまたはUnavailableParameterで処理し、Completeを呼んでいるか |
| HLSLが見つからない・コンパイルに失敗する | パス、entryPoint、Context名、フィールド名、型が一致しているか |
| Writerの順序や依存関係のエラー | 同じ値を更新するOperationの順序を明示しているか、循環がないか |
| UdonSharpからHandleを使えない | U# Assembly DefinitionのSource Assembly、参照アセンブリ、コンパイル分岐を確認する |
| `CustomLift()`がnull | 対象システムにモジュールを追加し、実行用構成を生成したか |
| 無効にしてもビルドエラーが残る | 無効化してもDefinitionは収集される。定義を修正するかモジュールを削除する |

FluxFXは開発初期段階です。更新時はModule、Contract、Definition、HandleのAPIを合わせて確認してください。
