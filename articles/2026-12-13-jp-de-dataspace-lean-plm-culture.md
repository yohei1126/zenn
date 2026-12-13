---
title: "知識グラフの制約から読み解く日独の産業データ空間——Catena-X・SAP・Siemensと日本のODS・Lean PLM"
emoji: "🏭"
type: "tech"
topics: ["dataspace", "ontology", "knowledgegraph", "plm", "manufacturing"]
published: false
---

製造業のデータを知識グラフでつなぐ実務を続けると、ある壁に突き当たります。グラフのノードやエッジを野放図に増やすだけでは、設計・シミュレーション・品質保証・生産のあいだでトレーサビリティを保てないのです。必要なのは、知識グラフを「何でも入れられる箱」にすることではなく、**スキーマの制約と決定論的な検証ガードレールとしてのオントロジー**を境界に置くことでした。

この実務上の問題意識を持って欧州と日本の産業データ連携の動向を追い直したところ、一見ばらばらに見える動きが一本の線でつながりました。ドイツの Catena-X や Manufacturing-X、SAP や Siemens の製品思想、日本の IPA が推進する Open Data Spaces（ODS）、そして IVI（Industrial Value Chain Initiative）の Lean PLM です。いずれも「すべてを一つのデータベースや単一規格に統一する」のではなく、「内部の多様性を残したまま、境界の意味と契約だけを厳密に検証する」という共通の構造へ向かっています。

この全体像の中で、私が開発している OSS の [Ontographia](https://github.com/edgesentry/ontographia) は、日独のデータスペース仕様を置き換えるものではなく、**AI エージェントや利用者が知識グラフへ問い合わせる「利用側の境界」を補完するツール**として位置づけられます。欧州の規格群（EDC・DSP・SAMM）は企業間のデータ交換・契約・ペイロード検証を担い、日本の ODS（DPQM）や Lean PLM はデータ構造と意味の分離や現場の柔軟なすり合わせを設計します。しかし、そうしてつながったデータを自然言語や AI から実際に検索・参照しようとすると、LLM が存在しないプロパティ名を書いたり、膨大な語彙の中から誤った項目を選んだりする問題が残ります。Ontographia はデータスペースのコネクタや規格実装とは独立した立場から、LLM には意図（Intent）の抽出だけを担わせ、オントロジー照合と動的絞り込みを経た決定論的パイプラインでクエリを組み立てることで、日独の仕様が整えた「安全なデータ流通」を「安全な AI 活用」へ橋渡しします。

## 知識グラフの実務から見えた日独データ空間の接続点

私がセマンティック Web やデータモデリングに初めて触れたのは、学生時代に RDF や OWL を使った調査・アプリケーション開発のアルバイトを経験したときでした。当時は推論や語彙の共有といったセマンティック Web の理念に惹かれていましたが、現在の製造業の現場で求められているのは、もっと泥臭い再現性と証跡の担保です。

現在は製造業の現場で、SPDM（Simulation Process and Data Management）や製品品質保証など、製品開発の V字モデルに沿ったライフサイクルを知識グラフでつなぎ、要件から解析・試験・品質記録までのトレーサビリティを担保する仕組みを構築しています。同時に、社内の別チームが PLM 向けの知識グラフを構築していることもあり、PLM や BOM（部品表）の活用にも強い関心を持ってきました。

こうした現場で生成 AI と知識グラフを組み合わせようとすると、プロンプトに自由なクエリ生成を任せた瞬間に存在しないプロパティ名や誤った関係が紛れ込みます。そのため私は、「LLM には質問の意図抽出だけを担わせ、データベースへのクエリ組み立てはオントロジーで拘束した決定論的パイプラインで行う」という設計を検証し、技術記事の執筆や先述の Ontographia の開発を続けてきました。

そんな折、独立行政法人情報処理推進機構（IPA）が推進する [Open Data Spaces（ODS）](https://www.ipa.go.jp/en/digital/opendataspaces/) の定例ミートアップにオンライン枠で招待されたことが転機になりました。ミートアップでの議論を通じて、欧州の [Eclipse Dataspace Components（EDC）](https://eclipse-edc.github.io/) や [Eclipse BaSyx](https://eclipse.dev/basyx/) といった OSS 群や、オントロジーによる意味連携との接点が見えてきました。

日本のコンソーシアムである [IVI](https://iv-i.org/)（理事長：西岡靖之・法政大学教授）からも「ゆるやかな標準」を掲げる **Lean PLM** が提唱・白書化され、ドイツのハノーバーメッセの場で ODS や Lean PLM が発信されて欧州エコシステムとの相互接続が進み始めています。そして 2026年12月7日には、IPA と The Linux Foundation が中立的な OSS ガバナンス組織「Open Data Spaces Foundation（仮称）」の設立に向けた覚書（MOU）を締結しました（[IPA プレスリリース](https://www.ipa.go.jp/pressrelease/2026/press20261207.html)）。

なぜ今、欧州の規格群と日本の ODS・Lean PLM が、単一規格への統合ではなく「相互運用するエコシステム」として接続し始めているのでしょうか。以下では、ドイツ側の仕様進化、SAP・Siemens の製品思想、日本の ODS・Lean PLM の設計原理を順に比較します。

## ドイツ仕様の転換——RAMI 4.0・IDS-RAM から実運用スタックへ

ドイツの産業デジタル化を振り返ると、2010年代の「概念・参照モデルの時代」から、2020年代の「分散実行スタックの時代」へと明確な転換が起きています。

初期の [Plattform Industrie 4.0](https://www.plattform-i40.de/) が打ち出した RAMI 4.0（Reference Architecture Model Industrie 4.0）は、工場の階層・製品ライフサイクル・アーキテクチャ層の 3 軸で産業システムを整理する参照モデルでした。同時期に構想された初期の AAS（Asset Administration Shell：資産管理シェル）や、[IDSA（International Data Spaces Association）](https://kb.internationaldataspaces.org/external/ram/) の IDS-RAM（International Data Spaces Reference Architecture Model）も、企業間データ共有の役割分担やセキュリティ要件を体系化する上で大きな意味を持ちました。

しかし、参照アーキテクチャだけでは企業間のデータ流通は動きません。Gaia-X Hub Austria の技術白書 [Building a Dataspace: Technical Overview](https://www.gaia-x.at/wp-content/uploads/2023/04/WhitepaperGaiaX.pdf)（2023年、1.4.1 節）でも指摘されているように、初期の参照実装（Dataspace Connector）にはコントロールプレーンとデータプレーンの結合に起因する制約がありました。

この停滞を打ち破ったのが、自動車産業のサプライチェーンを水平につなぐ [Catena-X](https://catena-x.net/) です。続いてその成果を製造業全体へ横展開する Manufacturing-X、工場のショップフロア（設備・OT 領域）を垂直統合する [Factory-X](https://factory-x.org/) へと展開が広がりました。ここで仕様は「概念図」から、次の 3 つの実装レイヤへ明確にモジュール化されています。

1. コントロールプレーンとデータプレーンの分離（Eclipse EDC）
   先述の [Gaia-X Hub Austria 白書](https://www.gaia-x.at/wp-content/uploads/2023/04/WhitepaperGaiaX.pdf)（1.4.1 節）は、IDS-RAM における Connector の構成を次のように説明しています。

   > Processes within Connectors are separated into two areas: the control plane and the data plane. The control plane is responsible for all processes leading up to and following a transaction: identity and access management; handling offers; creating, negotiating, and settling contracts; logging. The data plane’s sole responsibility is to transfer data after a successful contract negotiation (observed by the control plane).

   （要旨：コネクタ内の処理は、認証・オファー・契約交渉・ログを担うコントロールプレーンと、合意後の実データ転送のみを担うデータプレーンに分離される）

   Catena-X の中核を担う [Eclipse Dataspace Components（EDC）](https://eclipse-edc.github.io/) は、従来の Dataspace Connector の後継としてこの分離を実装へ落とし込みました。契約管理と転送を分けることで、巨大な製造データを中央サーバーへ集約せずに Peer-to-Peer でやり取りできます。

2. 機械可読な契約交渉と利用ポリシー執行（DSP ＋ ODRL）
   異なるベンダーのコネクタ同士が相互接続するための通信規約が、[Dataspace Protocol（DSP）](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1/) です。DSP は DCAT に基づくカタログ公開と、ODRL（Open Digital Rights Language）に基づく利用ポリシーの表現・契約交渉プロトコルを定めています。誰が、どの目的で、いつまでデータを使えるかという条件を、人間の契約書だけでなく機械が検証・執行できる形式へ落とし込んだ点が旧世代との決定的な違いです。

3. 制約としての意味モデル（SAMM ＋ AAS サブモデル）
   データ転送の仕組みが整っても、送られてきた JSON の項目が何を意味するかが揃わなければ相互運用はできません。ここで使われているのが、[Eclipse ESMF](https://eclipse-esmf.github.io/samm-specification/2.1.0/) が仕様化する Semantic Aspect Meta Model（SAMM）と、[IDTA（Industrial Digital Twin Association）](https://industrialdigitaltwin.org/en/content-hub/aasspecifications) が標準化する AAS サブモデルです。

   オントロジーの実装者として注目すべきは、SAMM の設計判断にあります。SAMM は RDF（Turtle）を基盤にしながらも、OWL や RDFS を基盤とせず独立した語彙を定義し、**SHACL（Shapes Constraint Language）による厳格な構造検証**を組み込んでいます。つまり、意味モデルを「概念の辞書」にとどめず、境界を通過するデータが仕様に適合しているかを決定論的に弾くバリデータとして機能させているのです。

こうしたモジュール化を現場へ押し出した駆動力は、理念だけではありません。PCF（製品カーボンフットプリント）の算定や、EU のデジタル製品パスポート（DPP）といった規制・取引要件が「サプライチェーンを跨いで証跡付きデータを渡さなければならない」という実務上の強制力を生み、参照モデルを実運用スタックへと鍛え上げました。実際、[Catena-X と OPC Foundation の統合アーキテクチャ白書](https://catena-x.net/wp-content/uploads/2025/08/OPCF-Catena-X-Architecture-Whitepaper-v1.0.pdf)でも、Factory-X においてショップフロアとデータスペースをつなぐ統合概念 [MX Port](https://factory-x.org/)（Discovery / Access & Usage Control / Gate / Converter / Adapter の 5 層）が整理され、既存の ERP・PLM・MES・OPC UA 投資を活かした接続設計が具体化されています。

## SAP と Siemens の製品思想に表れる「境界を明文化する」設計

ドイツの仕様進化は、標準化団体の机上にとどまらず、同国を代表する二大ソフトウェア・産業機器ベンダーである [SAP](https://www.sap.com/) と [Siemens](https://www.siemens.com/) の製品思想にもそのまま表れています。両社の立ち位置は異なりますが、設計の根底には同じ原則が流れています。

### SAP：企業間契約と DSP の境界で連邦型につなぐ

ERP やサプライチェーン管理を軸とする SAP にとって、かつての常道は自社の基幹システムへ業務プロセスとデータを集約することでした。しかし、Catena-X や Manufacturing-X、Factory-X における SAP の姿勢は明確に異なります。

企業は自社の原価情報や設計ノウハウを他社のクラウドや巨大プラットフォーマーへ預けるわけにはいきません。そこで SAP は、データ主権（Data Sovereignty）を前提に、自社モノリスへ囲い込むのではなく Dataspace Protocol と利用ポリシーの境界を介して企業間を連邦型につなぐ方向へ舵を切っています。Catena-X で実証した自動車サプライチェーンの水平連携を、Factory-X を通じて工場のショップフロアへと下ろす動きも、既存の ERP・基幹データと外部のデータスペースを「契約で区切られた境界」で結ぶ設計思想の延長線上にあります。

### Siemens：OT/IT アセットと AAS の境界を標準化する

一方、工場のオートメーション機器・制御（OT）と PLM を両輪に持つ Siemens が向き合うのは、現場の無数の機械・設備・部品と、クラウドや AI を含む IT 領域の断絶です。

Siemens は、RAMI 4.0 と AAS を基盤に、ハードウェア製品や設備の仕様・状態・インターフェースを標準化されたデジタルツインとして外へ公開する取り組みを進めています。加えて Siemens Xcelerator の中核ポートフォリオである [Industrial Operations X](https://www.siemens.com/global/en/products/automation/topic-areas/industrial-operations-x.html) では、固定的な自動生産から適応型・モジュール型・データ駆動型の生産へ移行するため、フィールド・エッジ・クラウドを貫く IT/OT コンバージェンスを掲げています。ここでは、個々の設備の内部制御ロジックを画一化するのではなく、AAS サブモデルやオープン API によって **アセットの境界を明文化し、ソフトウェア開発手法と同じようにモジュールとして組み替えられる状態を作ること** を狙っています。

### 両社に共通するドイツ的システム設計

SAP が担う「企業間契約・DSP の境界」と、Siemens が担う「OT/IT アセット・AAS の境界」は、レイヤこそ違えど同じ設計原理に立っています。それは、**「相手の内部実装を統一しようとせず、境界のインターフェース・契約・ポリシー・アセット定義だけを厳密に明文化し、疎結合な連邦型システムとして接続する」** という思想です。この境界の明文化こそが、ドイツの産業アーキテクチャを貫く骨格になっています。

## 日本の ODS と Lean PLM——多様性を前提とする二層設計と中立ガバナンス

欧州の枠組みが境界の明文化と制度化を先行させたのに対し、日本側からは異なる課題意識に根ざした二つの大きな動きが生まれています。IVI の Lean PLM と、IPA の Open Data Spaces（ODS）です。

### IVI の Lean PLM：「ゆるやかな標準」と BOM / BOP / BOA の双方向構造化

[IVI](https://iv-i.org/) の西岡靖之理事長らが提唱し、国内の製造業ユーザー企業と IT ベンダーのタスクフォースで技術仕様化が進められているのが Lean PLM です。

従来の海外大手ベンダー主導の PLM は、設計（CAD/PDM）を上流から下流へ厳格に流す分業モデルを前提とする場合が多く、日本の製造現場が持つ「設計と生産技術・工場設備のあいだを何度も往復して作り込む」慣習と噛み合いにくい面がありました。これに対し IVI が一貫して掲げてきたのが「ゆるやかな標準」です。

ゆるやかな標準の発想は明快です。西岡氏が 2016 年の[ビジネス+IT のインタビュー記事](https://www.sbbit.jp/article/cont1/32202)で「全体の 8 割ぐらいをつなげられて、最後のネジ止め部分は自分たちでやれる」と語ったように、業務やデータベースを 100% 画一化するのではなく、**他社や他部門と共通化すべき協調領域（約 8 割）を軽量な標準モデルでつなぎ、現場固有の治具条件や暗黙知のすり合わせといった競争領域（残り約 2 割）は各社の強みとして残す** というアプローチを採っています。

Lean PLM ではこの思想を具体的なデータ構造へ落とし込み、製品構成の BOM（Bill of Materials）、製造工程の BOP（Bill of Process）、そして工場設備・治工具の BOA（Bill of Assets）の三者を双方向に結びつけます。設計から生産への一方通行ではなく、設備制約や環境・循環型社会の要件を設計側へ戻せる構造を、巨大なモノリシック PLM に頼らず軽量に作ろうとする点に特徴があります。この仕様はハノーバーメッセの場でも発表され、欧州の標準化動向と対話する日本発の提案として位置づけられています。

### IPA の Open Data Spaces：DPQM と Linux Foundation 合流

一方、企業間・異業種間のデータ連携基盤として IPA デジタルアーキテクチャ・デザインセンター（DADC、なお同組織は 2026年8月1日以降「デジタル＆AIシステムズ・デザインセンター」へ改編）が 2026年4月に設計思想を公開した [Why Open Dataspaces: 設計思想とアーキテクチャパラダイム](https://www.ipa.go.jp/digital/architecture/reports/open-dataspaces-design-philosophy.html)（著：津田通隆氏）は、データスペースを別の角度から再定義しています。

ODS の設計指針で特徴的なのは、フルスイートの仕様適合を参加企業に一括で強制しない「必要最小限（Minimal Yet Viable）」の原則です。同書では次のように述べられています。

> Open Dataspaces はフルスイートでのプロトコル適合コストを市場に押し付けるのではなく、Make Money, Save Money を基調とする市場の要求に応じて、オプトインできることを許容した、「必要最小限（Minimal Yet Viable）」な設計を重視している。

これを支えるのが、ODS-RAM V1 の 4 レイヤ構成（`data` / `transaction` / `identity` / `semantics`）の分離可能性（detachability）と後方互換性です。データスペースの成熟度に応じて必要な層だけを選択的に導入でき、参照実装のコネクタ（ODS Flex Dataspace Connector：ODS-FDC）もコントロールプレーンオーケストレータとデータプレーンモジュールに分かれています。また、IDS-RAM との一定の論理的互換性を意識した設計が採られています。

そしてオントロジーの観点で最も注目すべき中核概念が、**Double-Product Quanta Model（DPQM）** です。同書は、データメッシュの最小単位である Data Product だけでは相互運用性の問題が残るとして、次のような二層構造を導入しています。

> Open Dataspaces では、データメッシュの AQ である Data Product の相互運用性の問題を解決するため、Data Product と表裏一体の関係性である「Ontology Product」という概念を新たに導入し、Data Product と Ontology Product を併せて構成単位の AQ とする。（中略）Open Dataspaces において導入されたこの AQ のパラダイムを Double-Product Quanta Model（DPQM）と呼称する。

この二層構造における前提の使い分けについて、同書は次のように整理しています。

> 従って、Open Dataspaces では、Ontology Product で OWA を前提としながら、Data Product で CWA を選択的に導入するという二層構造を取っている。

ここでいう OWA（Open World Assumption：開世界仮説）は「記述されていない事実を直ちに偽とはみなさず、意味の拡張を許容する前提」であり、CWA（Closed World Assumption：閉世界仮説）は「定義に無いものや欠損をエラーとして厳格に検証する前提」です。製造業でこの分離が意味を持つ理由として、同書は次の事実を挙げています。

> 製造業においては、設備、部品、工程といったデータ構造が長期間にわたり利用される。一方で、それらに付与される「意味」は、品質基準の見直しや安全規制、運用改善によって継続的に変化する。

従来の情報システムではデータ構造と意味が単一のスキーマに混在していたため、品質基準や規制の意味が変わるたびに過去データや下流アプリケーションへ改修が連鎖しました。DPQM は「長期に安定するデータ構造（Data Product）」と「変化し続ける意味（Ontology Product）」を切り離すことで、この連鎖を断ち切ろうとしています。

そして 2026年12月7日、IPA と The Linux Foundation は、この ODS の仕様と OSS 群を特定ベンダーや特定国に依存しない中立的なガバナンスの下で運営するため、Linux Foundation 傘下の Directed Fund として「Open Data Spaces Foundation（仮称）」を設立する覚書（MOU）を締結しました（[IPA プレスリリース](https://www.ipa.go.jp/pressrelease/2026/press20261207.html)）。欧州の Eclipse Foundation 系エコシステムと並び立つ形で、日本発のアーキテクチャ思想が国際的な中立 OSS 基盤へ接続されました。

![日独の産業データ空間・PLM アーキテクチャ対応マップ](/images/2026-12-13-jp-de-dataspace-architecture-map.svg)

## 日独の産業構造はデータ空間の設計をどう分けたのか

ここまで並べると、日独の違いを「ドイツはデジタルで進んでおり、日本はアナログで遅れている」といった紋切り型で片付けるのがいかに不正確かが分かります。両者の違いはデジタル化の遅速ではなく、産業構造とものづくりの競争力の源泉の違いから自然に生じた設計選択の差です。

ドイツの自動車や産業機械のエコシステムでは、モジュール化された部品・設備を多層サプライチェーンで組み合わせる構造が強く、企業間や工程間の境界を仕様書・契約・インターフェースとして明文化しやすい土壌があります。そこに EU の環境規制（PCF や DPP）が加わったことで、Catena-X や AAS のように「境界の契約とサブモデルを先に制度化し、標準プロトコル（DSP / ODRL / SAMM）で厳密に回す」トップダウン寄りの進化が強く進みました。

これに対し日本の製造業は、多品種少量や個別受注、あるいは設計（BOM）・工程（BOP）・設備（BOA）のあいだを密結合に反復調整する「すり合わせ」に競争力の源泉を置いてきました。現場の加工条件や検査ノウハウは、あらかじめ 100% の標準スキーマへ固定してしまうと強みそのものが失われます。だからこそ、IVI の Lean PLM は「8 割の協調領域だけをゆるやかにつなぎ、2 割の競争領域を現場に残す」設計を採り、IPA の ODS は「段階導入を許す分離可能性と、データ構造と意味を分ける DPQM」という設計へ辿り着きました。

したがって、今後のグローバルな製造サプライチェーンは、どちらか一方の単一規格へ統合されるわけではありません。日独の産業はすでにサプライチェーン上で深く結びついているため、**「欧州の Catena-X / AAS / DSP スタック」と「日本の ODS / DPQM / Lean PLM」が、セマンティック層とプロトコル層の中間レイヤを介して共存・相互運用する形** が構造的に最も合理的になります。

| 層・観点 | 欧州・ドイツ（Catena-X / AAS） | 日本（IPA ODS / IVI Lean PLM） | AI・利用側境界（Ontographia） |
| :--- | :--- | :--- | :--- |
| **主な対象** | 企業間のデータ流通と OT/IT 境界 | 現場のすり合わせと多層データ連携 | 知識グラフへの AI 問い合わせ経路 |
| **境界の切り方** | 契約（DSP/ODRL）とアセット仕様を明文化 | 8 割を共通モデル化、2 割を現場に残す | 意図抽出（LLM）とクエリ生成を分離 |
| **意味と構造** | 用途別 Aspect Model（SAMM） | 安定構造（Data）と変化する意味（Ontology） | 質問ごとに必要語彙を動的サブセット化 |
| **検証ガードレール** | SHACL による境界ペイロード検証 | Data Product 側の選択的 CWA 検証 | オントロジー照合による決定論的検証 |

### 境界で機能する「制約としてのオントロジー」——実装で確かめた具体例

では、この「内側の柔軟性（日本の現場の 2 割、OWA）」と「境界の厳格さ（欧州の契約・規制対応、CWA）」を、エンジニアリングの現場ではどう橋渡しできるのでしょうか。ここで冒頭の私の実務——知識グラフにおける「制約としてのオントロジー」——がそのまま重なります。

![境界で機能する OWA と CWA の二層構造](/images/2026-12-13-owa-cwa-boundary-guardrail.svg)

欧州の SAMM が RDF 上で SHACL を使って Aspect Model の適合性を検証していること、日本の ODS が DPQM で Ontology Product（OWA）と Data Product（選択的 CWA）を分けていることは、どちらも「意味の拡張は許すが、システム境界を跨ぐ実行時には決定論的なスキーマ制約で不正を止める」という同一のアーキテクチャパターンに行き着いています。

これは机上の整理ではなく、私が開発している [Ontographia](https://github.com/edgesentry/ontographia) の実機検証でも同じ構造の重要性を確かめました。Ontographia は ODS や Catena-X とは独立した社内の知識グラフ問い合わせ向け OSS ですが、LLM に生の Cypher クエリを書かせず、質問の意図を表す Intent JSON だけを出力させ、Rust 製の決定論的パイプラインでオントロジーと照合・検証してからパラメータ化 Cypher を組み立てます。

実際に公開パッケージ（`ontographia[llm]==0.1.6`）を Gemini 3.7 Flash とローカルの Neo4j につないで end-to-end で流した検証（[CLI 検証ログ](https://github.com/edgesentry/ontographia/blob/main/examples/e2e/v0.1.6-gemini/cli_run2_output.txt)）では、存在しないプロパティ名が DB 到達前に遮断される挙動を確認しています。

```text
[1. 存在しないプロパティの遮断（CLI 検証ログ）]
  エラー: validation error: unknown property 'name Chad - wait, fix to name: supplier_name' on class 'Supplier'
  結果: Cypher は発行されず、不正なクエリは Neo4j へ到達する前に遮断
```

しかし、実務でより厄介なのは「オントロジーに実在し、構文上も正しいが、質問の文脈では意味的に誤っているプロパティ」を LLM が選んでしまうケースです。たとえば製造データに `name` と `PlantName` のように似て非なる語彙が混在すると、静的バリデーションは「実在する語彙である」と判断して通過させてしまいます。

この「サイレント誤答」を単離するため、[Track A 評価](https://edgesentry.github.io/ontographia/evaluation/#track-a-distractor-ontology-stress-test)では類似語彙（Distractor）を注入してオントロジー規模を 16（`small`）・200（`mid`）・2,000（`large`）プロパティへ拡大し、意図的に誤った実在プロパティを選んだ Intent 40 件を検証器へ通しました。結果は明確で、`small` では 0/40 件だったコンパイル通過が、`mid` と `large` では 40/40 件すべて静的検証をすり抜けてしまいました。

```text
[2. 実在するが意味的に誤ったプロパティのすり抜け（Track A 検証）]
  条件: large（2,000 プロパティ、類似語彙を注入）で誤選択した実在プロパティを検証
  結果: 40/40 件が「スキーマ上は妥当」として通過（静的検証だけでは意味的誤りを止められない）
  対策: 質問に関連する語彙だけをフォールバック付き動的サブセット化（subset_fallback）で渡すことで、
        v0.1.6 Gemini 3.7 Flash の large 条件で full の 0.65 から 0.95（+30pt）へ改善
        （フォールバックなしの subset 単独では 0.6125 にとどまる）
```

つまり、**「境界での静的検証（CWA）」だけでは不十分であり、「そもそも境界で参照させる語彙と文脈を、目的ごとに小さく切り出す（サブモデル／動的サブセット化する）」設計が対になって初めて安全性が成立する**のです（[v0.1.6 評価ベースライン](https://github.com/edgesentry/ontographia/blob/main/examples/llm/eval/baselines/gemini_3.7_vs_3.8_v0.1.6.md)）。欧州の SAMM が汎用巨大オントロジーではなく用途別の Aspect Model へ切り分けて SHACL で検証する点や、ODS の DPQM が Data Product ごとに Ontology Product を対にする点も、この「文脈の切り出し＋決定論的検証」という両輪で説明できます。

もちろん、このアプローチにも限界は残ります。サブセット化によって紛らわしい語彙を減らしても、残った候補の中で意味を取り違える可能性や、元データ自体の事実誤認までは防げません。また、日独のデータスペース相互運用では、語彙マッピングの維持コストや、中小サプライヤーがコネクタやポリシー管理を運用する負荷、企業間の契約実務の摩擦が現実の壁として残ります。

それでも、「境界の内側では自然言語や現場固有のモデルで柔軟性を保ち、境界を跨ぐ直前だけはオントロジー制約で決定論的に検証して証跡を残す」という分離は、AI エージェントが製造データへアクセスする時代において、日独どちらのエコシステムと接続する場合にも共通する土台になります。

## 設計レビューで確認したい 3 つの判断基準

自社内の PLM・SPDM・知識グラフ・データ基盤を設計する際、日独の仕様対比は次の 3 つの判断基準としてそのまま使えます。

1. **「器のスキーマ変更」と「意味の改訂」を別のリポジトリ／ライフサイクルに分けているか**
   部品・設備・工程の物理的なデータ構造（Data Product）に、品質基準や法規制ごとの解釈（Ontology Product / サブモデル）を直接埋め込むと、規制改訂のたびに下流の集計やアプリケーションまで改修が連鎖します。意味の定義だけを独立して更新できる境界を用意しておくと、既存データを壊さずに新しい規制や AI 活用へ対応できます。

2. **システム導入の前に「共通化する 8 割」と「現場に残す 2 割」の線引きを合意しているか**
   BOM・BOP・BOA のすべてを単一の標準スキーマへ押し込めば、現場のすり合わせノウハウが失われるか、過度なカスタマイズで保守不能になります。外部や他部門と受け渡す項目だけを最小限の標準（8 割）として切り出し、加工条件や治具調整（2 割）は現場の裁量に残す線引きを先に決めることが、投資対効果を決めます。

3. **LLM や自由形式データの出口に、決定論的バリデータを挟んでいるか**
   生成 AI による意図解釈や検索は探索には有効ですが、品質保証やサプライチェーン証跡の経路ではそのまま DB や相手先システムへ通せません。境界を通過する直前に、SHACL・ODRL・オントロジー照合といった決定論的な検証層を置き、未知語や契約違反を実行前に止める設計にしておくことで、柔軟性と監査可能性を両立できます。
