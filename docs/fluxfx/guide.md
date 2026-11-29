<span id="fluxfx-guide-contents"></span>

# FluxFXガイドの目次

導入とクイックスタートから始め、Inspectorでの制作、モジュール、UdonSharpによる制御の順に進みます。問題への対処や性能の調整は「困ったとき」を参照してください。

<span id="getting-started"></span>

## はじめに

| 章 | 扱う内容 |
| --- | --- |
| [概要](./index.md) | できることと制作の流れ |
| [導入](./installation.md) | VCC、依存パッケージ、導入確認 |
| [移行](./migration.md) | 旧設定をAuthoringへ移行、PrefabとSceneの保存 |
| [クイックスタート](./quickstart.md) | Prefab配置、粒子の表示、初期設定の調整 |
| [リリースノート](./release-notes.md) | 変更内容と検証範囲 |

<span id="basics"></span>

## 基本操作

| 章 | 扱う内容 |
| --- | --- |
| [Inspectorとプレビュー](./inspector-preview.md) | AuthoringとSystem、設定コピー、Previewの追従と位置固定、ベイクとLive編集 |
| [Main](./main.md) | 容量、初期値、シミュレーション空間、System Follow、再生条件 |
| [Emission](./emission.md) | 発生頻度とBurst、再生周期との関係 |
| [Shape](./shape.md) | 発生形状と領域 |
| [Renderer](./renderer.md) | Billboard・Mesh、テクスチャ、ブレンド、描画範囲 |
| [生成物の管理](./generated-assets.md) | 手動での分析・整理、起動時の自動整理、保護条件、拡張API |

<span id="modules"></span>

## モジュール

| 章 | 扱う内容 |
| --- | --- |
| [モジュールの基本](./modules.md) | 追加、設定、組み合わせ |
| [力と速度](./forces.md) | Gravity、Force、Drag、Limit Velocity |
| [動きの変化](./motion.md) | Noise、Vortex、Velocity over Lifetime |
| [寿命に応じた見た目](./lifetime-appearance.md) | Color・Size・Rotation over Lifetime |
| [テクスチャアニメーション](./texture-animation-blink.md) | Texture Sheet Animation |
| [Distance Fade](./distance-fade.md) | カメラ距離によるフェード、RGB／Alphaの選択 |
| [Audio Input](./audio-input.md) | AudioLinkの4帯域・平均入力、チャンネル、Brightnessへの接続 |
| [Brightness](./brightness.md) | 明るさのばらつき・明滅・音声入力の選択・旧Blinkの移行 |
| [Trails](./trails.md) | 軌跡の設定と表示 |

<span id="controlling-fluxfx-from-udonsharp"></span>

## UdonSharpからの制御

| 章 | 扱う内容 |
| --- | --- |
| [再生と停止](./playback.md) | Play、Stop、Pause、Restart、Clear |
| [実行時のパラメーター変更](./runtime-parameters.md) | 操作方法と変更が反映されるタイミング |
| [状態と粒子数の取得](./state-and-count.md) | 再生状態、経過時間、生存粒子数 |

## カスタムモジュール開発 {#custom-module-development}

| 章 | 扱う内容 |
| --- | --- |
| [カスタムモジュール入門](./custom-module-quickstart.md) | 生成して動かし、HLSLを変更する（開発版） |
| [全体構成](./architecture.md) | 設定からコンパイル・実行・描画までの流れと役割分担 |
| [カスタムモジュール](./custom-modules.md) | 独自の設定・GPU処理・UdonSharp用ハンドルの作成 |
| [データと実行モデル](./data-and-execution.md) | Phase、Value、Provider、読み書き、Parameterの設計 |
| [リファレンス](./custom-module-reference.md) | 標準ID、依存関係、HLSLの関数形式と命名規則 |
| [Shader機能要求](./shader-requirements.md) | Operation／Providerの要求宣言、Pass単位の解決、独自Rendererへの適用 |
| [検証と性能](./validation-and-performance.md) | デバッグ手順、動作確認、生成結果と性能の比較 |

<span id="help"></span>

## 困ったとき

| 章 | 扱う内容 |
| --- | --- |
| [トラブルシューティング](./troubleshooting.md) | 表示、生成処理、パラメーター変更の問題 |
| [制約と性能](./limitations.md) | 容量、Mesh、Trails、実行環境、同期 |
