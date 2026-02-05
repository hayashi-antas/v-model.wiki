# ソフトウェアテスト用語・体系ガイド
ソフトウェアテストは複数の観点から分類・整理することができます。ISTQB（国際ソフトウェアテスト資格認定委員会）およびJSTQBの定義に基づき、テスト関連の用語と体系を整理します。<a href="#fn1" id="fnref1"><sup>1</sup></a>

---

## 1. 静的テストと動的テスト
テストは、プログラムを**実行するかどうか**という観点で大きく2つに分類されます。<a href="#fn4" id="fnref4"><sup>4</sup></a>

| 分類 | 定義 | 主な手法 | 特徴 |
|------|------|----------|------|
| **静的テスト** | プログラムを実行せずに検証 | コードレビュー、ウォークスルー、インスペクション、静的解析ツール | 開発初期から実施可能、欠陥の予防が目的 |
| **動的テスト** | プログラムを実行して検証 | 単体テスト、結合テスト、システムテスト | 実行時の挙動を確認、欠陥の検出が目的 |

静的テストは **検証（Verification）** プロセスを実行し、「正しく作っているか」を確認します。動的テストは **妥当性確認（Validation）** プロセスを実行し、「正しいものを作っているか」を確認します。<a href="#fn6" id="fnref6"><sup>6</sup></a>

---

## 2. テストレベル（工程による分類）
テストレベルとは、ソフトウェア開発ライフサイクルにおけるテスト活動をレベル別に分類したものです。<a href="#fn2" id="fnref2"><sup>2</sup></a> JSTQBでは以下の5つのレベルが定義されています。<a href="#fn1" id="fnref1-2"><sup>1</sup></a>

### 2.1 各テストレベルの概要
| テストレベル | 別名 | 対象 | 対応する開発工程 |
|--------------|------|------|------------------|
| **コンポーネントテスト** | 単体テスト、ユニットテスト | 最小単位のモジュール | 詳細設計 |
| **コンポーネント統合テスト** | 結合テスト | 複数モジュールの連携 | 基本設計 |
| **システムテスト** | 総合テスト | システム全体 | 要件定義 |
| **システム統合テスト** | - | 外部システムとの連携 | 要件定義 |
| **受け入れテスト** | UAT | ユーザー要件の充足 | 要件定義 |

参照: <a href="#fn3" id="fnref3-2"><sup>3</sup></a><a href="#fn12" id="fnref12-2"><sup>12</sup></a>

### 2.2 V字モデル
V字モデルは、開発工程とテスト工程の対応関係を視覚的に示したものです。<a href="#fn15" id="fnref15"><sup>15</sup></a>

```
要件定義 ─────────────────────────── 受け入れテスト
↓ ↑
基本設計 ─────────────────────── システムテスト
↓ ↑
詳細設計 ─────────────────── 結合テスト
↓ ↑
実装 ─────────────────── 単体テスト
```

各テストレベルは、対応する設計工程で定められた仕様を検証します。詳細設計で定めた仕様は単体テストで、基本設計で定めたモジュール間連携は結合テストで検証します。<a href="#fn12" id="fnref12-3"><sup>12</sup></a>

---

## 3. テストタイプ（品質特性による分類）
テストタイプは、特定の品質特性に関連するテスト活動のグループです。すべてのテストレベルで実行することができます。<a href="#fn1" id="fnref1-3"><sup>1</sup></a>

### 3.1 機能テストと非機能テスト
| テストタイプ | 検証対象 | テストの目的 | 具体例 |
|--------------|----------|--------------|--------|
| **機能テスト** | 機能要件（入出力の正しさ） | 「正しく動くか」を検証 | ログイン機能、検索機能、決済処理 |
| **非機能テスト** | 非機能要件（性能、セキュリティ等） | 「快適かつ安全に使えるか」を検証 | 負荷テスト、セキュリティテスト、ユーザビリティテスト |

参照: <a href="#fn13" id="fnref13"><sup>13</sup></a><a href="#fn16" id="fnref16"><sup>16</sup></a>

機能テストはテスト対象が「何を（What）」すべきかに着目するのに対し、非機能テストは「どのように（How）」動作するかに着目します。<a href="#fn1" id="fnref1-4"><sup>1</sup></a>

### 3.2 非機能テストの主な種類
| 種類 | 内容 |
|------|------|
| **性能テスト** | 応答時間、スループットなどのパフォーマンスを検証 |
| **負荷テスト** | 想定される同時アクセス数での安定動作を検証 |
| **ストレステスト** | システムの限界を超える負荷での挙動を検証 |
| **セキュリティテスト** | 不正アクセスや攻撃への耐性を検証 |
| **ユーザビリティテスト** | 操作性や使いやすさを検証 |

参照: <a href="#fn13" id="fnref13-2"><sup>13</sup></a><a href="#fn17" id="fnref17"><sup>17</sup></a>

---

## 4. テスト技法（アプローチによる分類）

### 4.1 ホワイトボックステストとブラックボックステスト
| 技法 | 視点 | 知識要件 | 主な適用場面 |
|------|------|----------|--------------|
| **ホワイトボックステスト** | 内部構造に着目 | ソースコード、アーキテクチャの知識が必要 | 単体テスト、コードカバレッジ測定 |
| **ブラックボックステスト** | 外部仕様に着目 | 内部構造の知識不要 | システムテスト、受け入れテスト |
| **グレーボックステスト** | 両方の中間 | 部分的な内部知識 | 統合テスト、データベーステスト |

参照: <a href="#fn10" id="fnref10"><sup>10</sup></a><a href="#fn11" id="fnref11"><sup>11</sup></a><a href="#fn14" id="fnref14"><sup>14</sup></a>

ホワイトボックステストは開発者の視点、ブラックボックステストはユーザーの視点でテストを行います。<a href="#fn11" id="fnref11-2"><sup>11</sup></a>

### 4.2 代表的なテスト技法

#### ブラックボックステスト技法
| 技法 | 概要 |
|------|------|
| **同値分割法** | テスト結果が同じになる条件のグループ（同値パーティション）に分類し、各グループから代表値を選んでテスト。<a href="#fn27" id="fnref27"><sup>27</sup></a> |
| **境界値分析** | 同値パーティションの境界となる値とその前後の値をテスト。<a href="#fn27" id="fnref27-2"><sup>27</sup></a> |
| **デシジョンテーブルテスト** | 条件と動作の組み合わせを表形式にまとめ、全パターンをテスト。<a href="#fn26" id="fnref26"><sup>26</sup></a> |

#### ホワイトボックステスト技法
| 技法 | 概要 |
|------|------|
| **ステートメントカバレッジ** | すべての実行文を少なくとも1回実行 |
| **ブランチカバレッジ** | すべての分岐を少なくとも1回実行 |
| **条件カバレッジ** | すべての条件の真偽を少なくとも1回ずつ評価 |

---

## 5. セキュリティテストの分類（SAST/DAST/IAST/RASP）
アプリケーションセキュリティテストは、テストのアプローチによって4つに分類されます。<a href="#fn5" id="fnref5"><sup>5</sup></a><a href="#fn7" id="fnref7"><sup>7</sup></a><a href="#fn9" id="fnref9"><sup>9</sup></a>

| 種類 | 正式名称 | 方式 | 特徴 |
|------|----------|------|------|
| **SAST** | Static Application Security Testing | 静的（ホワイトボックス） | ソースコードを実行前に解析し、脆弱性を検出 |
| **DAST** | Dynamic Application Security Testing | 動的（ブラックボックス） | 実行中のアプリケーションを外部から攻撃して脆弱性を検出 |
| **IAST** | Interactive Application Security Testing | SAST+DASTの融合 | 実行中のアプリに組み込んだエージェントで内部監視 |
| **RASP** | Runtime Application Self-Protection | 実行時防御 | 本番環境でリアルタイムに攻撃を検知・防御 |

参照: <a href="#fn5" id="fnref5-2"><sup>5</sup></a><a href="#fn9" id="fnref9-2"><sup>9</sup></a>

### 5.1 各手法の使い分け
- **SAST**: 開発初期段階（シフトレフト）でコーディングミスを検出。<a href="#fn7" id="fnref7-2"><sup>7</sup></a>
- **DAST**: テスト段階で実際の攻撃シナリオをシミュレート。<a href="#fn9" id="fnref9-3"><sup>9</sup></a>
- **IAST**: QA段階でコードトレースを伴う高精度な検出。<a href="#fn9" id="fnref9-4"><sup>9</sup></a>
- **RASP**: 本番環境での実際の攻撃をリアルタイムでブロック。<a href="#fn7" id="fnref7-3"><sup>7</sup></a>

### 5.2 SCA（ソフトウェア構成分析）とSBOM
| 用語 | 説明 |
|------|------|
| **SCA** | Software Composition Analysis。オープンソースコンポーネントの脆弱性を検出するツール。<a href="#fn29" id="fnref29"><sup>29</sup></a> |
| **SBOM** | Software Bill of Materials。ソフトウェアを構成する全コンポーネントの一覧表。<a href="#fn29" id="fnref29-2"><sup>29</sup></a> |

SCAは脆弱性検出に特化し、SBOMはすべてのコンポーネント（独自開発・サードパーティ両方）を可視化します。両者を組み合わせることで包括的なリスク管理が可能になります。<a href="#fn32" id="fnref32"><sup>32</sup></a>

---

## 6. 特殊なテスト種類

### 6.1 リグレッションテスト（回帰テスト）
ソフトウェアの変更が既存機能に悪影響を与えていないかを確認するテスト。<a href="#fn18" id="fnref18"><sup>18</sup></a> 全体的な品質を保証するために不可欠です。

### 6.2 スモークテストとサニティテスト
| テスト | 目的 | 実施タイミング | 範囲 |
|--------|------|----------------|------|
| **スモークテスト** | システム全体の基本動作を浅く広く確認 | 新しいビルド後 | 広範囲・浅い |
| **サニティテスト** | 特定の修正が正しく動作するかを確認 | バグ修正・機能追加後 | 狭い・深い |

参照: <a href="#fn18" id="fnref18-2"><sup>18</sup></a><a href="#fn22" id="fnref22"><sup>22</sup></a>

スモークテストは「受け入れテストのサブセット」、サニティテストは「回帰テストのサブセット」として位置づけられます。<a href="#fn19" id="fnref19"><sup>19</sup></a>

### 6.3 アルファテストとベータテスト
| テスト | 実施者 | 環境 | 目的 |
|--------|--------|------|------|
| **アルファテスト** | 社内の開発チーム・QAチーム | 開発環境 | バグの早期発見、製品品質の評価 |
| **ベータテスト** | 外部ユーザー | 本番に近い環境 | ユーザーフィードバックの収集、顧客満足度の評価 |

参照: <a href="#fn20" id="fnref20"><sup>20</sup></a><a href="#fn23" id="fnref23"><sup>23</sup></a>

### 6.4 探索的テストとアドホックテスト
| テスト | 特徴 |
|--------|------|
| **探索的テスト** | テスターの知識・経験に基づき、テスト設計と実行を同時に行う。テスト目的を定め、実施内容を記録する。<a href="#fn28" id="fnref28"><sup>28</sup></a> |
| **アドホックテスト** | 場当たり的・思いつきで行うテスト。モンキーテスト、ランダムテストとも呼ばれる。<a href="#fn30" id="fnref30"><sup>30</sup></a> |

探索的テストは、仕様書に記載されていない検討不足の機能や論理矛盾のある機能に対してもテストを行い、記述式テストを補完する役割を担います。<a href="#fn31" id="fnref31"><sup>31</sup></a>

---

## 7. 受け入れテスト（UAT）の種類
受け入れテスト（User Acceptance Testing）は、複数の観点から実施されます。<a href="#fn21" id="fnref21"><sup>21</sup></a>

| 種類 | 確認内容 |
|------|----------|
| **ユーザー受け入れテスト** | ユーザーの業務要件を満たしているか |
| **運用受け入れテスト** | 運用チームが保守・管理できるか |
| **契約・規制による受け入れテスト** | 法的・規制的要件を満たしているか |
| **アルファ・ベータテスト** | 実際のユーザー環境での動作確認 |

参照: <a href="#fn24" id="fnref24"><sup>24</sup></a><a href="#fn25" id="fnref25"><sup>25</sup></a>

---

## 8. ソフトウェアテストの7原則
ISTQBが定めるソフトウェアテストの基本原則です。<a href="#fn1" id="fnref1-5"><sup>1</sup></a>

1. **テストは欠陥があることは示せるが、欠陥がないことは示せない**
2. **全数テストは不可能** - リスクベースで優先順位をつける必要がある
3. **早期テストで時間とコストを節約** - シフトレフトの重要性
4. **欠陥の偏在** - パレートの法則（少数のコンポーネントに欠陥が集中）
5. **テストの弱化** - 同じテストの繰り返しでは新たな欠陥検出効果が低下
6. **テストはコンテキスト次第** - 唯一普遍的なアプローチは存在しない
7. **「欠陥ゼロ」の落とし穴** - 検証だけでなく妥当性確認も必要

---

## 9. テスト分類の全体像

```
ソフトウェアテスト
├── 実行の有無による分類
│ ├── 静的テスト（レビュー、静的解析、SAST）
│ └── 動的テスト（実行を伴うテスト、DAST）
│
├── テストレベル（工程）
│ ├── 単体テスト（コンポーネントテスト）
│ ├── 結合テスト（統合テスト）
│ ├── システムテスト
│ └── 受け入れテスト（UAT）
│
├── テストタイプ（品質特性）
│ ├── 機能テスト
│ └── 非機能テスト（性能、負荷、セキュリティ等）
│
├── テスト技法
│ ├── ホワイトボックステスト（内部構造）
│ ├── ブラックボックステスト（外部仕様）
│ └── グレーボックステスト（両方の中間）
│
└── 特殊なテスト
├── リグレッションテスト（回帰テスト）
├── スモークテスト / サニティテスト
├── 探索的テスト / アドホックテスト
└── アルファテスト / ベータテスト
```


---

## 10. 関連資格
ソフトウェアテストの体系的な知識習得には、JSTQB認定テスト技術者資格が推奨されます。<a href="#fn8" id="fnref8"><sup>8</sup></a>

| レベル | 対象者 | 内容 |
|--------|--------|------|
| **Foundation Level** | 初心者〜中級者 | テストの基本概念、用語、プロセス |
| **Advanced Level** | 上級者 | テスト設計、マネジメント |

---

## References

<a id="fn1" href="#fnref1"><sup>1</sup></a>
<a href="https://shiftasia.com/ja/column/2020071412000001-2/">
  テストの目的や種類から『ソフトウェアテストの7原則』と ...
</a>
<a href="#fnref1">↩</a>

<a id="fn2" href="#fnref2"><sup>2</sup></a>
<a href="https://qiita.com/errguess40/items/f7afbd20c4fa0c3a16da">
  ソフトウェアテストのテストレベルとは何か?
</a>
<a href="#fnref2">↩</a>

<a id="fn3" href="#fnref3-2"><sup>3</sup></a>
<a href="https://www.service.ptw.inc/blog/2025-09-18/">
  ソフトウェアのテストレベル（工程）4つを徹底解説！ 各ステップ ...
</a>
<a href="#fnref3-2">↩</a>

<a id="fn4" href="#fnref4"><sup>4</sup></a>
<a href="https://www.guru99.com/ja/static-dynamic-testing.html">
  静的テストと動的テスト: それらの違い
</a>
<a href="#fnref4">↩</a>

<a id="fn5" href="#fnref5"><sup>5</sup></a>
<a href="https://www.wallarm.com/jp/what/sast-dast-iast-and-rasp">
  SAST、DAST、IAST、RASP 解放：アプリセキュリティの未来 ...
</a>
<a href="#fnref5">↩</a>

<a id="fn6" href="#fnref6"><sup>6</sup></a>
<a href="https://www.qbook.jp/column/2008.html">
  静的テストとは？動的テストとの違いと実施の目的・方法を ...
</a>
<a href="#fnref6">↩</a>

<a id="fn7" href="#fnref7"><sup>7</sup></a>
<a href="https://deepstrike.io/blog/sast-vs-dast-vs-iast-vs-rasp-2025">
  Comparison: Sast Vs Dast Vs...
</a>
<a href="#fnref7">↩</a>

<a id="fn8" href="#fnref8"><sup>8</sup></a>
<a href="https://www.co-well.jp/blog/softwaretest_jstqb">
  最新）ソフトウェアテスト資格「JSTQB認定」「ISTQB ... - コウェル
</a>
<a href="#fnref8">↩</a>

<a id="fn9" href="#fnref9"><sup>9</sup></a>
<a href="https://blog.codacy.com/sast-dast-iast-rasp">
  SAST, DAST, IAST, and RASP: Key Differences and How to ...
</a>
<a href="#fnref9">↩</a>

<a id="fn10" href="#fnref10"><sup>10</sup></a>
<a href="https://hldc.co.jp/blog/2018/05/25/1387/">
  ブラックボックステスト。でもグレーボックステストとは…？
</a>
<a href="#fnref10">↩</a>

<a id="fn11" href="#fnref11"><sup>11</sup></a>
<a href="https://www.checkpoint.com/jp/cyber-hub/cyber-security/what-is-gray-box-testing/">
  グレーボックステストとは?- チェック・ポイント・ソフトウェア
</a>
<a href="#fnref11">↩</a>

<a id="fn12" href="#fnref12-2"><sup>12</sup></a>
<a href="https://magicpod.com/blog/unit-vs-integration-testing/">
  単体テストと結合テストの違いとは？比較表と具体例で分かり ...
</a>
<a href="#fnref12-2">↩</a>

<a id="fn13" href="#fnref13"><sup>13</sup></a>
<a href="https://agest.co.jp/column/2025-12-26/">
  非機能テストとは？主な種類や実施手順
</a>
<a href="#fnref13">↩</a>

<a id="fn14" href="#fnref14"><sup>14</sup></a>
<a href="https://service.shiftinc.jp/column/4801/">
  ホワイトボックステストとは？手法やメリット、ブラック ...
</a>
<a href="#fnref14">↩</a>

<a id="fn15" href="#fnref15"><sup>15</sup></a>
<a href="https://leaders.seattleconsulting.co.jp/role/v-model/">
  V字モデルのプロセスを図で徹底解説！開発からテストまで ...
</a>
<a href="#fnref15">↩</a>

<a id="fn16" href="#fnref16"><sup>16</sup></a>
<a href="https://service.shiftinc.jp/column/10951/">
  機能テストとは？非機能テストとの違いや種類、実施手順を解説
</a>
<a href="#fnref16">↩</a>

<a id="fn17" href="#fnref17"><sup>17</sup></a>
<a href="https://products.sint.co.jp/ober/blog/non-functional-test">
  非機能テストとは？種類や重要性、実施すべき課題例について ...
</a>
<a href="#fnref17">↩</a>

<a id="fn18" href="#fnref18"><sup>18</sup></a>
<a href="https://eg-testing.co.jp/blog/test/post-blog-66/">
  サニティテストとは？スモークテストとの違いと実施手順を ...
</a>
<a href="#fnref18">↩</a>

<a id="fn19" href="#fnref19"><sup>19</sup></a>
<a href="https://montecampo.co.jp/9363.html/">
  サニティテストとは？その特徴やスモークテストとの違い
</a>
<a href="#fnref19">↩</a>

<a id="fn20" href="#fnref20"><sup>20</sup></a>
<a href="https://newwave-solutions.co.jp/beta-testing/">
  α版とβ版の違い
</a>
<a href="#fnref20">↩</a>

<a id="fn21" href="#fnref21"><sup>21</sup></a>
<a href="https://wakka-inc.com/blog/21882/">
  UAT（受け入れテスト）とは？目的・進め方などについて解説
</a>
<a href="#fnref21">↩</a>

<a id="fn22" href="#fnref22"><sup>22</sup></a>
<a href="https://jp.orientsoftware.com/blog/sanity-testing-and-smoke-testing/">
  サニティテストとスモークテストの違い
</a>
<a href="#fnref22">↩</a>

<a id="fn23" href="#fnref23"><sup>23</sup></a>
<a href="https://clickup.com/ja/blog/243172/alpha-vs-beta-testing">
  アルファテストとベータテスト：鍵の違いを解説
</a>
<a href="#fnref23">↩</a>

<a id="fn24" href="#fnref24"><sup>24</sup></a>
<a href="https://www.skygroup.jp/media/article/4070/">
  受け入れテスト（UAT）とは？ 6つの実施方法やポイントを紹介
</a>
<a href="#fnref24">↩</a>

<a id="fn25" href="#fnref25"><sup>25</sup></a>
<a href="https://www.offshore-kaihatsu.com/contents/general/what-uat/">
  受け入れテスト（UAT）とは｜重要項目・課題・注意点・実施方法
</a>
<a href="#fnref25">↩</a>

<a id="fn26" href="#fnref26"><sup>26</sup></a>
<a href="https://www.vn.japanquality.asia/post/%E3%80%90%E3%83%96%E3%83%A9%E3%83%83%E3%82%AF%E3%83%9C%E3%83%83%E3%82%AF%E3%82%B9%E3%83%86%E3%82%B9%E3%83%88%E6%8A%80%E6%B3%95%E3%80%91%E3%83%87%E3%82%B7%E3%82%B8%E3%83%A7%E3%83%B3%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E3%83%86%E3%82%B9%E3%83%88%E3%81%A8%E3%81%AF%EF%BC%9F">
  【ブラックボックステスト技法】デシジョンテーブルテストと ...
</a>
<a href="#fnref26">↩</a>

<a id="fn27" href="#fnref27"><sup>27</sup></a>
<a href="https://www.qbook.jp/column/646.html">
  テスト技法「境界値分析」とは？境界値テスト3つの手順と ...
</a>
<a href="#fnref27">↩</a>

<a id="fn28" href="#fnref28"><sup>28</sup></a>
<a href="https://www.marubeni-idigio.com/insight-hub/about-exploratory-testing/">
  探索的テストとは？他のテストとの違い、メリットとデメリットを解説
</a>
<a href="#fnref28">↩</a>

<a id="fn29" href="#fnref29"><sup>29</sup></a>
<a href="https://scribesecurity.com/ja/blog/sca-and-sbom-what-is-the-difference/">
  SCA と SBOM: 違いは何ですか? - Scribe Security
</a>
<a href="#fnref29">↩</a>

<a id="fn30" href="#fnref30"><sup>30</sup></a>
<a href="https://adoc-teslab.com/blog/exploratory-testing1/4321/">
  【第1回】：探索的テストの基礎知識
</a>
<a href="#fnref30">↩</a>

<a id="fn31" href="#fnref31"><sup>31</sup></a>
<a href="https://service.shiftinc.jp/column/9102/">
  探索的テストはテストケースを書かないって本当？ 探索的 ...
</a>
<a href="#fnref31">↩</a>

<a id="fn32" href="#fnref32"><sup>32</sup></a>
<a href="https://www.hitachi-solutions.co.jp/sbom/blog/2021120106/">
  SCA（ソフトウェアコンポジション解析）はOSSの脆弱性管理に ...
</a>
<a href="#fnref32">↩</a>

<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>
