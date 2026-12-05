---
title: "Antigravity × MuJoCo × Apple Silicon でロボット制御の開発環境を整える：モデル照合・preflight・エージェント運用"
emoji: "🤖"
type: "tech"
topics: ["so101", "mujoco", "antigravity", "robotics", "gemini"]
published: false
---

シミュレーション上で動いたロボット制御コードが実機で崩れるとき、原因は制御則そのものではなく、手先基準点の定義ずれ、古いキャリブレーション結果の流用、参照元を誤ったレイアウト設定にあるケースが少なくありません。以前、低コストな卓上ロボットアーム（SO-101、5 軸＋グリッパ 1 軸）と模倣学習（ACT）で「スポンジを掴んで紙の上に置く」タスクに取り組みました（詳細は[前回の記事](https://zenn.dev/yohei/articles/2026-11-03-so101-sponge-paper-real-robot-walls)）。現在は同じ実機・同じタスクで模倣学習（ACT）と古典制御を比較するため、開発環境に MacBook Pro M4（学習には PyTorch の MPS を使用）を据え、まず MuJoCo 上で検証基盤を整えています。

:::message
**取り組み全体の見取り図と現在地**
- **達成したいこと**: 同一デバイス・同一条件で模倣学習（ACT）と古典制御を動かし、成功率・完了時間・外乱耐性・開発コストの違いを明らかにする。
- **できていることと成果**: 公開リポジトリ [yohei1126/so101-manipulation](https://github.com/yohei1126/so101-manipulation) 上で、Antigravity（`agy`）と Robotics プラグインを用いた MuJoCo モデルの独立照合（手先基準点の 19.9 mm 差を事前に特定）、デモ実行で見つかった描画・可動域不具合の修正、macOS サンドボックスでのオフスクリーン描画切り分け、インシデント駆動の preflight 検査（条件定義の保留項目 0 件）、実機レイアウト合わせ込みの整合性テストまでを構築し、本構成時点（`71e31b1`）の Linux CI で全 402 件のテストが通過している。
- **未計測・今後の予定**: 実機でのプラグイン各スキル動作、実機の手先基準点（`gripperframe`）の物理位置、上カメラの高さ・傾き・視野角、MuJoCo および PyTorch MPS の高速化効果・比較ベンチマーク、実機での古典制御・ACT 比較評価はいずれも未計測であり、2026 年 12 月末までは MuJoCo 上の検証を進め、実機計測は 1 月以降に実施する予定である。
:::

## 古典制御の検証前に環境と照合の土台を分離する理由

古典制御でピック＆プレースを組む場合、手先の位置姿勢やカメラ座標系にセンチメートル単位のずれがあると、制御則の設計以前に目標点への到達が成り立たなくなります。さらに、同じタスクで別の制御手法を比較するには、記録スキーマ、関節の可動範囲、使用したモデルファイルと条件定義の同一性を実行前から機械的に担保しておく必要があります。

実装では、運動学・座標変換・軌道計画といった制御側のコードと、シミュレータや実機を駆動する層を抽象インターフェース（`RobotBackend`）で分離しました。シミュレーション実装（`SimBackend`）は MuJoCo のモデルとデータ構造を内部に閉じ込め、実機側（`RealBackend`）は本構成時点（`71e31b1`）ではハードウェアへ一切触れない安全なスタブとして保っています。この分離により、同じ制御ロジックをまずヘッドレスの MuJoCo 環境で検証し、あとから実機バックエンドへ差し替えられる構造にしました。

実行環境は Python 3.11 以上とし、依存関係は `uv` でロックしたうえで `mujoco-core[rendering]==4.0.1` に固定しています。4.0.0 ではなく 4.0.1 を選んだのは、4.0.0 で入った疎コレスキー分解の不具合修正が含まれるためです。ロボットモデルは `mujoco_menagerie` の `robotstudio_so101`（commit `370c43965323c0944b433b202aac5058b5f907a9`、Apache License 2.0）をリポジトリ内へ同梱し、由来と最小限のローカル追記（固定グリッパ部へのマーカー基準点 1 箇所のみ）を `PROVENANCE.md` に記録しました。なお、模倣学習側のリポジトリである [yohei1126/lerobot-so101-pick-and-place](https://github.com/yohei1126/lerobot-so101-pick-and-place)（`72a974d9`）には MuJoCo 卓上環境での ACT 閉ループ評価や実機テレオペ記録・ACT/SmolVLA スクリプトを置いていますが、そちらの開発では Antigravity（`agy`）は使っていません。

## Antigravity を使った MuJoCo 検証の進め方と見つかった不具合

公開リポジトリ `yohei1126/so101-manipulation` では、ドキュメント整備とシミュレーション検証に Antigravity（`agy`）を使い、通常のコーディング作業には OpenCode を使う形で役割を分けています（`AGENTS.md` に明記）。`AGENTS.md` には CI と完全一致するコマンド（`uv sync --locked`、`uv run --frozen ruff check .`、`uv run --frozen pytest`）、結果や数値を創作しない規則、`RobotBackend` 境界の維持、同梱アセットの由来記録を固定しました。

実際の MuJoCo 検証でも、この分離された環境上で `agy` に未改変のデモコマンドを実行させたことで 2 件の不具合が見つかりました（merge commit [`7241b792`](https://github.com/yohei1126/so101-manipulation/commit/7241b792afc65937872d1f762b4c982fd0e3a681)、2026-11-20）。対象は `python -m so101_classical_control.sim.l03_demo --scenario all --render`（`src/so101_classical_control/sim/l03_demo.py`）です。

1 つ目は録画動画の停止です。出力されたすべての `.mp4` が初期姿勢のままの `9729` バイトのクリップになっていました。原因は `_render_video` が新しい `SimBackend` を開いてホーム姿勢から 8 ステップだけ進めていたためで、実行本体の同じランから記録ステップごとに `top_cam` 画像（20 fps）を取得する形へ修正しました。

2 つ目は関節可動域の超過です。`fk_sweep` が制御入力の上下限（`ctrlrange`）の端点をそのまま指令した結果、MuJoCo のソフトリミットにより 4 行で `jnt_range` を `6.13e-6`〜`2.60e-4 rad` 超過して整定していました。判定の許容誤差を緩めるのではなく、指令端点側を内側に寄せる `FK_SWEEP_ENDPOINT_INSET = 1e-3 rad` を導入して解消しています。修正後に回帰テスト（`test_render_frames_match_logged_trajectory`、`test_fk_sweep_stays_within_joint_range_when_fully_settled`）を追加し、ローカルで `266 passed` を確認しました。

また、自然言語のスキル列（`approach`・`push`・`grasp`・`place`）から計画し、安全ゲート・実行・マルチモーダル判定（1 回のみ再試行）を通す制御ループ（[`docs/llm_skill_loop.md`](https://github.com/yohei1126/so101-manipulation/blob/00aa0b44d59f21d0ba720b522ac74d787f5a69f0/docs/llm_skill_loop.md)、`src/so101_classical_control/agent/`）もオフライン向けに実装しています。ただしテストはスクリプト化された模擬応答のみを使っており、`GeminiClient`（既定 `gemini-2.0-flash`、`allow_network=True` と `GEMINI_API_KEY` が必要なオプトイン設定）は CI で無効のままのため、実モデル呼び出しや実機での結果は未計測です。

## Robotics プラグインの位置づけと MuJoCo モデルの独立照合

自分のシミュレーション環境が正しく組めているかを確かめるため、Google DeepMind が公開した Antigravity 向けの [Robotics プラグイン](https://github.com/google-deepmind/robotics-antigravity-plugin)（Apache-2.0、Copyright 2026 Google LLC）も検証に組み込みました。

### Robotics プラグインが提供するもの

Gemini Robotics Team の[発表ブログ](https://developers.googleblog.com/gemini-hydrogen-for-robotics/)（2026-11-17）および公式リポジトリによると、同プラグインは Antigravity の Marketplace（`Build With Google` 棚）や `agy plugin install https://github.com/google-deepmind/robotics-antigravity-plugin` から導入でき、利用モデルは `gemini-4-hydrogen`（Gemini 4 Hydrogen）、Google Antigravity 本体は有料の Google AI Pro / Ultra サブスクライバ向けと案内されています。リポジトリ（確認時点の最新は 2026-11-25 UTC の `v0.1.13` / commit `0f640d86`）には、ロボット立ち上げ、MuJoCo シーン構築・監査・描画、知覚と制御、Real-to-Sim-to-Real アプリ構築の 4 領域にまたがる 19 個のスキルが存在します（例: `so101-bringup`、`i2rt-yam-bringup`、`fr3-duo-control`、`mujoco-audit`、`mujoco-studio-sidecar`、`sim2real-gauntlet`、`mujoco-playground`）。なお、README には実行時にサードパーティ製モデルや Gemini API（`GEMINI_API_KEY` 必須）を呼び出すスキルがある点と、実機動作時はロボットのそばに留まり電源遮断手段を確保すべき旨の安全警告が明記されています。

これらのうち、筆者が実際に呼び出して計測したのはプラグイン `v0.1.11` 時点の `mujoco-playground` スキル（`build_playground_spec(robot='so101')` / `so101_aloha_table`）だけです。それ以外のスキルはリポジトリ内に存在する状態であり、実機での動作や `v0.1.12` / `v0.1.13` の挙動は未計測です。

### 照合の対象と誤差の定義

独立照合（commit [`3e660061`](https://github.com/yohei1126/so101-manipulation/commit/3e6600619d09665bb66bcbda57850807e1f922f6)、2026-11-21）では、リポジトリ内の XML を渡さずに別手順で構築した SO-101 モデルと、自分の環境（同梱済み `robotstudio_so101` commit `370c4396`、MuJoCo 4.0.1）を数値照合しました。腕 5 軸のテスト姿勢 5 パターン（`q0`〜`q4`）を入力し、ベース座標系（`baseframe`）から見た手先基準点（`gripperframe`）の姿勢（順運動学：FK）、手先基準点から見た手首カメラの相対姿勢（`T_gripper_wristcam`）、ベース座標系から見た上カメラの姿勢（`T_base_topcam`）の 3 項目を比較しています。位置の差は mm、回転の差は `R_a^T R_b` の測地角（deg）で評価し、双方とも MuJoCo のカメラ座標規約（`-Z` 視線、`+X` 右、`+Y` 上）に従うため軸変換は加えていません。

### 1 回目（プラグインなし）の照合と 19.9 mm 差の原因

最初にプラグインを入れない状態で Antigravity へ照合を依頼したところ、`TheRobotStudio/SO-ARM100` の `Simulation/SO101/so101_new_calib_camera.xml`（commit `a758567c`）が自動で取得され、素の MuJoCo 4.0.1 で姿勢が算出されました。

| 比較項目 | 位置の差 | 回転の差 | 判定と理由 |
| --- | --- | --- | --- |
| FK（5 パターン `q0`〜`q4`） | 19.9 mm（一定） | 4.6e-14〜1.1e-13 deg | モデル定義の差（定数オフセット除去後は 8.7e-6 mm 以下） |
| 手首カメラの相対姿勢 | 67.6 mm | 90.8 deg | 本家 XML にカメラ要素がなく別定義で補完 |
| 上カメラの姿勢 | 86.6 mm | 9.7 deg | シーン配置の違いにより比較対象外 |

FK は 5 パターンすべてで位置が 19.9 mm ずれ、手先座標系に沿った `-0.0199 m` の並進を取り除くと残差は 8.7e-6 mm 以下に下がります。XML を突き合わせた結果、**手先基準点 `gripperframe` の定義位置が 2 つのモデル間で異なっていました**。`mujoco_menagerie` 版では `pos="0.012 -0.000218 -0.098127"` であるのに対し、本家 `SO-ARM100` 版では `x=-0.0079` と定義されており、その差がちょうど 0.0199 m（19.9 mm）になります。腕のリンク長は一致し、可動範囲の差も丸めによる最大 2.2e-6 rad にとどまったため、モデルソースが異なるケースは「合格／不合格」ではなく「別モデル」として扱う方針を採りました。

### 2 回目（プラグインあり）の照合と再現性の修正

次に Robotics プラグイン（`v0.1.11`）と Gemini 4 Hydrogen を用い、`mujoco-playground` スキル経由で再照合しました。プラグイン側では自分の環境と同じ `mujoco_menagerie` の commit `370c4396` が取得され、MuJoCo 4.0.2 で算出されています。

| 比較項目 | 位置の差 | 回転の差 | 判定と理由 |
| --- | --- | --- | --- |
| FK（5 パターン `q0`〜`q4`） | 1.8e-13 mm 以下 | 3.6e-14 deg 以下 | 浮動小数点精度で一致（リンク長・可動範囲の差は 0） |
| 手首カメラの相対姿勢 | 5.2e-14 mm | 7.7e-15 deg | 浮動小数点精度で一致 |
| 上カメラの姿勢 | 370.0 mm | 73.4 deg | 配置方針の違い（ベース真上 0.60 m vs 斜め配置） |

同一モデルソース上では FK と手首カメラの相対姿勢が浮動小数点精度で一致し、MuJoCo 4.0.1 と 4.0.2 の差も結果に現れませんでした。上カメラの 370.0 mm / 73.4 deg の差は、プラグイン側がベース真上 0.60 m から真下を向く配置を選んだのに対し、自分のシーンでは作業領域に向けて斜めに配置しているためであり、設計選択の違いであって不具合ではありません。

ただし、初回出力の成果物には再現性の上で 2 つの欠陥がありました。出力されたシーン XML は `21` 個のメッシュ・テクスチャを裸のファイル名で参照しており `meshdir` が欠けていたため単体では読み込めず、結果 JSON にも入力の関節角ベクトル `q0`〜`q4` が記録されていませんでした。そこで [`docs/crosscheck/crosscheck_scene.xml`](https://github.com/yohei1126/so101-manipulation/blob/00aa0b44d59f21d0ba720b522ac74d787f5a69f0/docs/crosscheck/crosscheck_scene.xml) の `meshdir` を同梱済み STL ディレクトリへの相対パスへ修正し、[`docs/crosscheck/hydrogen_fk_cameras.json`](https://github.com/yohei1126/so101-manipulation/blob/00aa0b44d59f21d0ba720b522ac74d787f5a69f0/docs/crosscheck/hydrogen_fk_cameras.json) へ `q0`〜`q4` を追記したうえで、[`tests/test_crosscheck.py`](https://github.com/yohei1126/so101-manipulation/blob/00aa0b44d59f21d0ba720b522ac74d787f5a69f0/tests/test_crosscheck.py) を追加してシーン読み込み、FK 再現（許容上限 `1e-9` に対し実測 `4.5e-16` 以下）、リンク座標と可動範囲の一致（`atol=0.0`）を CI で毎回検証しています。なお、19.9 mm 差のどちらが物理的な SO-101 の手先に一致するかはシミュレーションだけでは決められず、実機の手先基準点位置は未計測です。

## macOS サンドボックスでのヘッドレス描画失敗と切り分け

MacBook Pro M4 上でエージェントの標準サンドボックス内からテストを回した際、`mujoco.Renderer` を呼び出すテストだけが macOS の CGL コンテキスト生成で失敗しました。

```text
mujoco.cgl.cgl.CGLError: invalid pixel format
```

同じマシンであってもサンドボックス外の通常のローカルターミナルでは描画系テスト 4 件が `4 passed`（0.64 秒）で通過するため、これはサンドボックス環境下における CGL コンテキスト作成制限に起因する事象です。本構成時点（`71e31b1`）では、`SimBackend` が `mujoco.Renderer` を初回画像取得（既定 `320×240`）まで遅延初期化する設計を活かし、非描画テストはサンドボックス内で高速に回し、描画を含む全テストはローカルのサンドボックス外か Linux CI（`ubuntu-latest`、`libosmesa6` 導入、`MUJOCO_GL=osmesa uv run --frozen pytest` で 402 件通過）で検証する切り分けを採りました。

また、特異点近傍の可操作度を測るテストでは Linux CI で通る一方 macOS では `1.58e-9` となる数値差が発生したため、実行ログに環境識別子（`mujoco_mps` / `mujoco_gpu` / `so101_real`）を残して異なる環境間のログを比較しない設計にしています。なお、`mujoco_mps` は Apple Silicon 環境を示す実行ログ上の識別子であり、このリポジトリの MuJoCo 物理計算とオフスクリーン描画は CPU と CGL（Linux CI では OSMesa）で動かしています。MuJoCo や PyTorch MPS の高速化効果・比較ベンチマークは未計測です。

## インシデント駆動の preflight 設計と CLI 検証

開発中に起きた前提崩れを口頭の注意点にとどめず、**リポジトリ内に実録のあるインシデントだけを自動検査へ落とす**方針で preflight（`so101-preflight`）を設計しました。

```html-embed
<style>
.pf-wrap {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  font-size: 13px;
  line-height: 1.5;
  color: #1e293b;
  background: #f8fafc;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  padding: 16px;
}
[data-theme="dark"] .pf-wrap {
  color: #e2e8f0;
  background: #0f172a;
  border-color: #334155;
}
.pf-title {
  font-weight: 700;
  font-size: 14px;
  margin: 0 0 12px 0;
}
.pf-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
@media (max-width: 640px) {
  .pf-grid {
    grid-template-columns: 1fr;
  }
}
.pf-card {
  background: #ffffff;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  padding: 10px 12px;
}
[data-theme="dark"] .pf-card {
  background: #1e293b;
  border-color: #475569;
}
.pf-badge {
  display: inline-block;
  font-size: 12px;
  font-weight: 600;
  padding: 2px 8px;
  border-radius: 4px;
  margin-bottom: 6px;
  background: #dbeafe;
  color: #1e40af;
}
[data-theme="dark"] .pf-badge {
  background: #1e3a8a;
  color: #bfdbfe;
}
.pf-card ul {
  margin: 4px 0 0 0;
  padding-left: 16px;
}
.pf-card li {
  margin-bottom: 3px;
}
</style>
<div class="pf-wrap">
  <div class="pf-title">preflight（so101-preflight）の 3 つの検証レイヤ</div>
  <div class="pf-grid">
    <div class="pf-card">
      <div class="pf-badge">1. 条件・モデル検証</div>
      <ul>
        <li>条件定義の出典と保留ゼロ検証（validate-conditions --strict）</li>
        <li>MJCF 単体読み込み可否（mjcf.loads）</li>
        <li>未判定実行を合格にしない厳格終了</li>
      </ul>
    </div>
    <div class="pf-card">
      <div class="pf-badge">2. 単一実行・動力学検証</div>
      <ul>
        <li>関節角の可動域厳密判定（許容誤差 0）</li>
        <li>指令値の 1e-3 rad ソフトリミット余裕</li>
        <li>キャリブレーション陳腐化・動画フレーム一致・逆動力学トルク検査</li>
      </ul>
    </div>
    <div class="pf-card">
      <div class="pf-badge">3. 比較可能性ゲート</div>
      <ul>
        <li>タスク・条件ファイル SHA-256 の一致</li>
        <li>実行環境（sim / real 等）の一致</li>
        <li>MJCF・キャリブレーションのハッシュ一致</li>
      </ul>
    </div>
  </div>
</div>
```

| 検査 ID | 検知する異常 | きっかけとなった実録インシデント |
| --- | --- | --- |
| `joint_limits.range` | 記録された関節角が `jnt_range` 外（許容誤差 0） | スイープ動作で `6.13e-6`〜`2.60e-4 rad` 超過、真上把持で `wrist_flex` が上限 `1.658063 rad` に対し `1.673 rad` を要求 |
| `joint_limits.targets` | 指令値が可動域外、または MuJoCo 実行時に端から `1e-3 rad` 以内 | `ctrlrange` 端の直接指令でソフトリミットが `jnt_range` を超過（差約 `3.7e-6 rad` を上回る `1e-3 rad` を採用） |
| `mjcf.loads` | MJCF ファイルの読み込み失敗 | `meshdir` 欠落により独立照合シーンが単体で読み込めなかった事例 |
| `calibration.not_stale` | キャリブレーション時と実行時の MJCF SHA-256 不一致 | `top_cam` 移動で姿勢が `332`〜`338 mm`・`33`〜`37 deg` 変化し、旧結果が陳腐化 |
| `video.frames_match_steps` | 録画フレーム数と記録ステップ数の不一致 | `.mp4` が初期姿勢のまま `9729` バイトで固まり、ステップ数とずれた事例 |
| `comparable.*` | タスク・条件・環境・モデル・キャリブレーションの不一致 | 別モデル合否不可、シーン変更による不整合、macOS と Linux の数値差（`1.58e-9`） |

実際に起きていない失敗向けルールは増やさず、軌道 JSON への `"unit": "rad"` 明記を必須にして単位違いを終了コード 2 で弾いています。あわせて有限差分（端点は 4 点 Lagrange 2 階微分）と接触力なしの `mujoco.mj_inverse` による逆動力学トルク検査（`dynamics.torque_within_limits`、SO-101 上限 `-2.94`〜`2.94 N·m`）も備え、静止時・重力反転時の一致を `1e-12 N·m` 精度、3 次多項式端点の加速度を `1e-10 rad/s²` 精度で検証しています。運用時は次の 2 コマンドを使い、現在 `validate-conditions --strict` は `valid: True; pending values: 0` で通過しています。

```bash
uv run --frozen so101-preflight validate-conditions --strict
uv run --frozen so101-preflight check-run --record run_record.json --trajectory trajectory.json --check-dynamics --strict
```

## Real-to-Sim 合わせ込みで起きた誤参照とテストによる防止

MuJoCo シーンの机上配置を実機の上カメラ画像（`640×480`、Logitech C920 の仕様値から導出した `fovy = 43.3 deg`）に合わせる工程では、異なる時期の 2 つのレイアウト記録（旧記録 `sot_id: "2026-10-26"` と今回の定規実測記録 `sot_id: "2026-11-29"`：机 `140.0 × 70.0 cm`、スポンジ `6.5 × 10.5 × 3.0 cm`、紙 `20.5 × 30.0 cm`）が混在したことで二重の誤参照が起きました。

最初はエージェントが XML だけを実写へ合わせたため条件定義ファイル（旧記録のまま）とスポンジ XY が `42.06 mm`、紙 XY が `156.65 mm`、上カメラ XY が `609.71 mm` 食い違いました。次に指摘を受けて修正した際、今度は**条件定義ファイルに残っていた旧記録（`2026-10-26`）へ XML を機械的に合わせ込んでしまい**、形式上の整合テストは通るのに実写画像とのズレが悪化しました。これを止めたのが `sot_id: "2026-11-29"` への正本固定とピクセル再投影誤差の定量チェックです。

| 合わせ込み先のレイアウト記録 | 紙の角 RMSE（px） | スポンジ中心誤差（px） | 机手前エッジ RMSE（px） |
| --- | --- | --- | --- |
| 誤った旧記録（`2026-10-26`）に固定した状態 | 約 70〜72 | 73〜93 | 約 144 |
| 現行記録（`2026-11-29`）へ修正後（`ep01` / `ep05` / `ep10`） | 2.35〜10.88 | 6.76〜24.55 | 2.34〜2.91 |

修正後 3 フレームの内訳は紙の角 RMSE が `10.41` / `2.35` / `10.88 px`、スポンジ中心誤差が `24.55` / `19.48` / `6.76 px`、机手前エッジ RMSE が `2.34` / `2.46` / `2.91 px` で、2026-11-29 実機静止画の幾何投影誤差はスポンジ中心 `68.58 px`・紙中心 `45.93 px`、実写同士の配置検査（`so101-layout-check`）はスポンジ移動 `16.9 px`・IoU `0.600`、紙移動 `28.4 px`・IoU `0.744` で通過しました。再発防止として、`sponge_paper_scene.xml` と `layout39_conditions.json` を `1e-9` 以内でロックする `tests/test_sim_scene.py` と、`docs/real2sim.md` の数値を `results/real2sim_pixel_metrics.json` と照合する `tests/test_real2sim_docs.py` を置いています。なお、上カメラの高さ `z = 0.628 m` と傾き（`xyaxes`）は写真合わせの推定値、`fovy = 43.3 deg` は仕様からの導出値であり直接実測は未計測、画像面のヨー角（スポンジ `-9.2 deg`、紙 `-14.8 deg`）は軸平行なシーンでは省略しています。

## エージェント開発を支える運用設計

ここまでの検証で手戻りを抑えられたのは、プロンプトの工夫ではなく次の 3 点をリポジトリの仕組みとして固定したためです。

- **役割分離と独立文脈**: `AGENTS.md` でドキュメント（`agy` Flash）と実装（OpenCode）を分け、独立照合ではリポジトリの XML を渡さず別手順で検証させることで直前の仮定の追認を防ぎました。
- **別モデルによる差分レビュー**: 変更のレビューは実装と別のモデルに担当させ、主張された数値やコマンドを手元のチェックアウトと突き合わせて確認しました。Real-to-Sim の二重の誤参照もマージ前レビューで止めています。
- **文章より決定論的テストを優先**: 「数値を一致させること」と文書に書くだけでは更新漏れが起きるため、一度起きた不整合は `pytest`・Hypothesis・`so101-preflight` の検査へ変換し、CI で機械的に検知させています。

## 次のステップ：実機での基準点計測と比較評価へ

本稿は公開リポジトリの `71e31b1` 時点までを対象にしており、この時点（および 2026 年 12 月末までの計画）では実機での実行・評価はまだ行っていません。次に実施する予定なのは、2027 年 1 月以降の実機 SO-101 立ち上げと、未計測項目の確定です。具体的には、`mujoco_menagerie` 版と本家 `SO-ARM100` 版で 19.9 mm 異なっていた手先基準点（`gripperframe`）の物理位置、上カメラの高さ・傾き・視野角を実機で実測し、Robotics プラグインの各スキルやオフライン実装済みの LLM スキルループ、PyTorch MPS 等の計算速度差についても必要な条件を揃えたうえで検証を進めます。そのうえで、`RobotBackend` の境界と `so101-preflight` の比較ゲートを使い、同一条件のもとで模倣学習（ACT）と古典制御の実機比較評価へ進みます。

## 参考

- [yohei1126/so101-manipulation（古典制御・シミュレーション・preflight 実装）](https://github.com/yohei1126/so101-manipulation)
- [yohei1126/lerobot-so101-pick-and-place（模倣学習 ACT 実装）](https://github.com/yohei1126/lerobot-so101-pick-and-place)
- [google-deepmind/robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin)
- [Gemini 4 Hydrogen for Robotics（Google Developers Blog）](https://developers.googleblog.com/gemini-hydrogen-for-robotics/)
- [mujoco_menagerie - robotstudio_so101](https://github.com/google-deepmind/mujoco_menagerie/tree/main/robotstudio_so101)
- [TheRobotStudio/SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100)
