## DSM Workbench機能概要
DSM Workbenchは以下の5つの画面機能で構成されており、二値型（Binary）と数値型（Numeric）の2種類のDSMを扱うことができます。

### DSM Workbench
- アプリケーションを起動すると、最初に表示される画面です。
- DSMの種類を指定して、新規のDSMを編集するためのDSM Editorを起動することができます。
- ファイルを指定してDSM Editorを起動することができます。
- ファイルを指定してGraph Visualizerを起動することができます。
- [-> 機能説明](https://github.com/fujimoto-yukio/dsm/wiki/DSM-Workbench)

<img width="356" alt="DSM_Workbench" src="https://github.com/user-attachments/assets/3a5b1046-a1e1-4e39-becb-4f85d694ca28">

### DSM Editor
- DSMの編集と分析を行うための画面です。
- 二値型（Binary）と数値型（Numeric）の2つのDSM形式を取り扱います。
- 操作モードとして、セル編集モードとマトリックス編集・解析モードの2つのモードがあります。
- セル編集モードでは、DSM要素の定義、属性編集とDSM要素間のフィード値を編集することができます。
- マトリックス編集・解析モードでは、DSM行列に対する移動、並び替え、部分抽出等の操作と、DSMの順序付けやコミュニティ分析等の解析を行います。

<img width="400" alt="DSM_Editor_bin" src="https://github.com/user-attachments/assets/894513b5-b28a-4f45-8413-3804e933b9d2">　<img width="400" alt="DSM_Editor_num" src="https://github.com/user-attachments/assets/2244cb21-0daa-4d2f-88b8-2d754968d7f7">

### Graph Visualizer
- DSM Editorで作成したDSMをネットワーク・グラフに描画します。
- JUNG VisualizerとSmartGraph Visualizerの2種類のグラフ描画形式を選択することができます。

<img width="400" alt="JUNG_Visualizer" src="https://github.com/user-attachments/assets/8f05070c-a52c-4224-90fc-a001fe77272f">

### Preference Dialog
- DSM Workbenchの各種設定値を管理します。
- 設定値はユーザ毎に保存されます。

<img width="400" alt="Preference" src="https://github.com/user-attachments/assets/58597c70-de6f-4052-898e-ba124dfcac75">

### Information DIalog
- DSM Workbenchで取り扱う各種情報を詳細表示します。

<img width="400" alt="Information" src="https://github.com/user-attachments/assets/00e38c36-ec01-447a-8cfa-1825395ae448">
