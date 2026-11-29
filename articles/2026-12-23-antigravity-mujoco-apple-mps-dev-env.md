---
title: "Antigravity × MuJoCo × Apple Silicon でロボット制御の開発環境を整える：モデル照合とインシデント駆動 preflight"
emoji: "🤖"
type: "tech"
topics: ["so-arm101", "mujoco", "antigravity", "robotics"]
published: false
---

以前、低コストな 6 自由度卓上ロボットアーム（SO-101）を使い、模倣学習（ACT）でスポンジを掴んで紙の上に置くタスクに取り組みました（詳細は[前回の記事](https://zenn.dev/yohei/articles/2026-11-03-so101-sponge-paper-real-robot-walls)）。現在はその次の取り組みとして、**同じ実機・同じ開発環境・同じタスクで模倣学習（ACT）と古典制御を比較する実験**を進めています。

:::message
**取り組み全体の見取り図と現在地**
- **達成したいこと**: 同一デバイス・同一条件のもとで模倣学習（ACT）と古典制御を動かし、成功率や外乱耐性、開発コストの違いと使い分けを明らかにする。
- **できていることと成果**: 比較の土台となる開発・検証環境を整えた。独立したモデル照合では手先基準点の 19.9 mm 差を事前に特定し（同一モデル下では 1e-13 mm 以下で一致）、macOS サンドボックスでの描画切り分けとインシデント駆動の preflight 検査を含め 383 件のテストが通る状態を確立した。
- **これから予定していること**: シミュレーション上での古典制御ピック＆プレース実装、実機での手先基準点の実測、および実機での ACT vs 古典制御の比較評価（結果編は別記事で公開予定）。
:::

以下では、この比較実験を Apple Silicon 環境と MuJoCo で進めるために整えた 3 つの基盤（モデル照合、macOS 固有のオフスクリーン描画の切り分け、インシデント駆動の preflight）について、具体的な検証結果と設計を説明します。

## なぜ古典制御の検証前に環境と照合の土台が要るのか

古典制御でピック＆プレースを実装する場合、手先の位置姿勢やカメラ座標系が 1〜2 cm ずれていると、制御則の設計以前に目標位置への到達が破綻します。また、同じ条件で別の制御手法と比較するには、記録形式やロボットの可動範囲、使用したモデルファイルの同一性を事前に保証しておく必要があります。

そこで本環境では、制御や座標変換のロジックと、シミュレータ／実機を動かす層を明確に分離しました。アプリケーション側のコードは共通のインターフェース越しに動くため、同じ制御コードをまずヘッドレスのシミュレーションで検証し、あとから実機バックエンドへそのまま差し替えられます。

## Robotics プラグインを使った MuJoCo モデルの独立照合

自分のシミュレーション環境が正しく組めているかを確かめるため、Google DeepMind が公開している Antigravity 用の [Robotics プラグイン](https://github.com/google-deepmind/robotics-antigravity-plugin)（Apache 2.0）を使い、別の構築手順で作ったモデルと数値照合を行いました。

このプラグインは [Gemini 4 Hydrogen](https://developers.googleblog.com/gemini-hydrogen-for-robotics/) と組み合わせて使い、ロボットアームの立ち上げ、MuJoCo のシーン作成、カメラ画像認識、制御コードの生成と検証を会話で進めるスキル群を提供します。マーケットプレイス版には MuJoCo 関連のスキル 7 つが同梱されており、Antigravity 上で `/plugin` から導入できます。GitHub から直接入れる場合は以下のコマンドを実行し、スキルを追加します。

```bash
agy plugin install https://github.com/google-deepmind/robotics-antigravity-plugin
npx skills add google-deepmind/mujoco
```

なお、Antigravity でプラグインを利用するには Google AI Pro または Ultra の有料プランが必要です。今回は自分の古典制御コードや実験条件に手を入れず、「別の作り方でも同じ値が出るか」という裏付けを得る用途に絞ってシミュレーションのみを照合しました。

### 照合の対象と誤差の定義

自分のシミュレーションには `mujoco_menagerie` の `robotstudio_so101`（commit `370c43965323c0944b433b202aac5058b5f907a9`）と MuJoCo 4.0.1 を使いました。同じ関節角のテスト姿勢 5 パターンを入力し、次の 3 項目を比較しました。

- 手先（`gripperframe`）のベース座標系での姿勢（順運動学：FK）
- 手首カメラの取り付け姿勢（手先基準点からの相対姿勢）
- 上カメラの姿勢（ベース座標系での姿勢）

位置の差は mm、回転の差は回転行列の差分から求めた回転角（deg）で測りました。カメラ座標系はどちらも MuJoCo の規約（-Z が前、+X が右、+Y が上）に従っていたため、座標軸の変換は行っていません。

### 1 回目（プラグインなし）の結果と 19.9 mm 差の原因

最初にプラグインを入れない状態で Antigravity に計算を依頼したところ、`TheRobotStudio/SO-ARM100` の `Simulation/SO101/so101_new_calib_camera.xml`（commit `a758567c`）が自動で clone され、素の `mujoco` 4.0.1 で算出されました。

| 比較項目 | 位置の差 | 回転の差 | 備考 |
| --- | --- | --- | --- |
| FK（5 パターン） | 19.9 mm（一定） | 1e-13 deg 程度 | 一定差を除くと 8.7e-6 mm 以下 |
| 手首カメラの取り付け姿勢 | 67.6 mm | 90.8 deg | 本家 XML にカメラ要素がなく補完配置 |
| 上カメラの姿勢 | 86.6 mm | 9.7 deg | 配置選択の違いにより比較対象外 |

FK は 5 パターンすべてで位置が 19.9 mm ずれ、回転のずれは 1e-13 deg 程度に収まりました。この 19.9 mm の差は姿勢によらず一定であり、定数オフセットを取り除くと残差は 8.7e-6 mm 以下でした。

XML を突き合わせて調べた結果、**手先の基準点 `gripperframe` の定義がモデル間で異なっていました**。`mujoco_menagerie` 版は `pos x=0.012` であるのに対し、本家 `SO-ARM100` 版は `x=-0.0079` です。腕の運動学を決めるリンク長と関節の可動範囲は同じで、可動範囲の差は数値の丸めによる最大 2.2e-6 rad にとどまりました。

### 2 回目（プラグインあり）の結果と再現性の注意点

次に Robotics プラグイン（v0.1.11）を導入して再照合したところ、`mujoco-playground` スキル経由で同じ `mujoco_menagerie` の commit `370c4396` が取得されました。実行環境は MuJoCo 4.0.2 です。

| 比較項目 | 位置の差 | 回転の差 | 備考 |
| --- | --- | --- | --- |
| FK（5 パターン） | 1.8e-13 mm 以下 | 3.6e-14 deg 以下 | リンク長と可動範囲は完全一致 |
| 手首カメラの取り付け姿勢 | 5.2e-14 mm | 7.7e-15 deg | 浮動小数点精度で一致 |
| 上カメラの姿勢 | 370 mm | 73.4 deg | 配置方針の違い（真上 vs 斜め） |

FK と手首カメラの取り付け姿勢は、構築手順が異なっても浮動小数点の精度で一致し、MuJoCo 4.0.1 と 4.0.2 のバージョン差も結果には出ませんでした。上カメラの 370 mm / 73.4 deg の差は、プラグイン側がベースの 0.6 m 真上から真下を向く配置を選んだのに対し、自分のシーンでは対象物に向けて斜めに置いているためであり、配置方針の違いであって誤りではありません。

一方で、再現性に関する注意点も 2 つ見つかりました。プラグインから出力されたシーン XML はメッシュ 21 個を参照していましたが、メッシュファイル自体は同梱されず単体では読み込めませんでした。また、出力 JSON に照合で使った関節角が含まれていなかったため、**参照 XML のパスと commit ハッシュを指定し、入力関節角と計算結果の姿勢をセットで JSON に出力させる運用**に改めました。

## macOS サンドボックスとヘッドレス描画の切り分け

Apple Silicon 搭載 Mac 上で開発を進める際、Antigravity の標準サンドボックス内で `mujoco.Renderer` を呼ぶテストを実行すると、macOS の CGL コンテキスト作成で次のエラーが発生して失敗します。

```text
mujoco.cgl.cgl.CGLError: invalid pixel format
```

同じマシンでもサンドボックス外の通常のローカルターミナルで実行すると、描画系テスト 4 件を含め 383 件のテストすべてが通過しました（描画系 4 件の検証時は 0.64 秒で通過）。このエラーはコードの不具合ではなく、サンドボックス環境下での macOS CGL コンテキスト生成制限に起因します。

そのため、日常の開発サイクルと CI を次のように切り分けました。

- **ローカルのサンドボックス内**: 運動学、座標変換、キャリブレーション計算、事前検証など非描画のユニットテストを高速に回す。
- **ローカルのサンドボックス外 / Linux CI**: 描画テストを含む全テストを検証する。Linux CI（`ubuntu-latest`）では `libosmesa6` を導入し、`MUJOCO_GL=osmesa` を指定してヘッドレス描画を通す。

環境制限による失敗をコードのバグと混同しないよう、テスト構成と運用ルールにこの切り分けを明記しています。

## インシデント駆動の preflight 検証

シミュレーションや比較実験を繰り返し回すと、「関節可動域をわずかに超えた目標値」「古いモデル定義で計算したままのキャリブレーション結果」「動画のフレーム数と記録ステップ数の不一致」といった前提の崩れが起きやすくなります。そこで、実際に起きたトラブルを再発防止の自動検査（preflight）として組み込みました。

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
  <div class="pf-title">インシデント駆動 preflight の 3 つの検証レイヤ</div>
  <div class="pf-grid">
    <div class="pf-card">
      <div class="pf-badge">1. モデル・可動域チェック</div>
      <ul>
        <li>MJCF モデルの読み込み成否</li>
        <li>記録された関節角度の可動域内判定</li>
        <li>指令値への 1e-3 rad ソフトリミット考慮</li>
      </ul>
    </div>
    <div class="pf-card">
      <div class="pf-badge">2. 整合性・証跡チェック</div>
      <ul>
        <li>キャリブレーション時と実行時のモデルハッシュ一致</li>
        <li>録画フレーム数と制御ステップ数の一致</li>
        <li>未確定条件がある場合は厳格モードで停止</li>
      </ul>
    </div>
    <div class="pf-card">
      <div class="pf-badge">3. 比較可能性チェック</div>
      <ul>
        <li>タスク・条件定義・実行環境の一致検証</li>
        <li>モデルとキャリブレーションの同一性検証</li>
        <li>不一致時は比較をスキップせず明示的に失敗</li>
      </ul>
    </div>
  </div>
</div>
```

たとえば、キャリブレーション計算時の MJCF と実行時の MJCF の SHA-256 ハッシュを照合することで、モデル更新後の再キャリブレーション忘れを止められます。また、2 つの実行ログを比較するときはタスクや実験条件、実行環境（シミュレーションか実機か）、使用モデルが揃っているかを検査します。どの検査も判定を下せなかった実行は「合格」ではなく「スキップ」として扱い、厳格モードでは失敗として止める設計にしました。

## 次のステップ：実機での手先基準点の計測へ

今回の照合によって、`mujoco_menagerie` 版と本家 `SO-ARM100` 版では `gripperframe` の定義が 19.9 mm 異なることが数値で確認できました。どちらの定義が物理的な SO-101 の手先に一致するかはシミュレーション上の照合だけでは決められないため、実機の立ち上げ時に物理寸法を計測して確定させる予定です。そのうえで、今回整えたバックエンド分離と preflight 基盤を使い、同一条件での模倣学習（ACT）と古典制御の比較実験へ進みます。

## 参考

- [yohei1126/so101-classical-control（古典制御・シミュレーション実装）](https://github.com/yohei1126/so101-classical-control)
- [yohei1126/lerobot-so101-pick-and-place（模倣学習 ACT 実装）](https://github.com/yohei1126/lerobot-so101-pick-and-place)
- [google-deepmind/robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin)
- [Antigravity Plugins ドキュメント](https://antigravity.google/docs/plugins/)
- [mujoco_menagerie - robotstudio_so101](https://github.com/google-deepmind/mujoco_menagerie/tree/main/robotstudio_so101)
- [TheRobotStudio/SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100)
