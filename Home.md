## DSM Workbench機能概要
DSM Workbenchは以下の5つの画面機能で構成されており、二値型（Binary）と数値型（Numeric）の2種類のDSMを扱うことができます。

### DSM Workbench
- アプリケーションを起動すると、最初に表示される画面です。
- DSMの種類を指定して、新規のDSMを編集するためのDSM Editorを起動することができます。
- ファイルを指定してDSM Editorを起動することができます。
- ファイルを指定してGraph Visualizerを起動することができます。

### DSM Editor
- DSMの編集と分析を行うための画面です。
- 二値型（Binary）と数値型（Numeric）の2つのDSM形式を取り扱います。
- 操作モードとして、セル編集モードとマトリックス編集・解析モードの2つのモードがあります。
- セル編集モードでは、DSM要素の定義、属性編集とDSM要素間のフィード値を編集することができます。
- マトリックス編集・解析モードでは、DSM行列に対する移動、並び替え、部分抽出等の操作と、DSMの順序付けやコミュニティ分析等の解析を行います。

### Graph Visualizer
- DSM Editorで作成したDSMをネットワーク・グラフに描画します。
- JUNG VisualizerとSmartGraph Visualizerの2種類のグラフ描画形式を選択することができます。

### Preference Dialog
- DSM Workbenchの各種設定値を管理します。
- 設定値はユーザ毎に保存されます。

### Information DIalog
- DSM Workbenchで取り扱う各種情報を詳細表示します。