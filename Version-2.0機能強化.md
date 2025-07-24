DSM Workbench Version 2.0として開発中の、新しいマトリックス管理機能とグラフ表示機能を紹介します。
- DMM(Domain Mapping Matrix)管理
- MDM(Multiple Domain Matrix)管理
- Graph Viewer（グラフ表示機能）

### DMM(Domain Mapping Matrix)管理
- DMMを定義、編集するための`DMM Editor`を提供します。
- `DMM Editor`は、DSMによって指定した二つのドメイン間の関係を定義します。
- DMMを構成するDSMは、`DSM Editor`で作成、保存したものを参照します。
- ドメイン間の関係値のタイプは、DSMの定義を継承します（`Binary`、`Color`または`Numeric`）
- 編集機能は`DSM Editor`に準じます。
<img width="1112" alt="image" src="https://github.com/user-attachments/assets/293dc993-790e-4ef8-9ce5-1ea8442717be" />

### MDM(Multiple Domain Matrix)管理
- MDMを定義、編集するための`MDM Editor`を提供します。
- `MDM Editor`は、DSM、DMMの定義によって複数ドメインの関係を定義します。
- MDMを構成するDSM、DMMは、`DSM Editor`、`DMM Editor`で作成、保存したものを参照、または`MDM Editor`内で定義することができます。
- MDMを構成するDSM、DMMの関係値のタイプ（`Binary`、`Color`または`Numeric`）は同一にする必要があります。
- MDM全体を一つのDSMとして出力することができます。
<img width="1212" alt="image" src="https://github.com/user-attachments/assets/57ff3e0f-bc35-45a9-9e94-9806e9fb82c5" />

### DMM, MDMの定義例
- `Function`、`Component`の二つのドメインから成るMDMを定義します。
- それぞれのドメインを、DSM `Function`、`Component`として定義します。
- ドメイン間の関係を、DMM `Function-Component`として定義します。
- これらのDSM、DMMは、`MDM Editor`から`DSM Editor`、`DMM Editor`を起動し、編集することができます。
- MDM全体の定義をDSM形式にして`DSM Editor`で参照することができます。
<img width="2149" alt="image" src="https://github.com/user-attachments/assets/861b723b-24a7-42a6-b8f1-3681556b010f" />
<img width="1615" alt="image" src="https://github.com/user-attachments/assets/dd5132f3-acc1-4f06-852c-15659bc07db3" />

### Graph Viewer
- DSM定義の指定要素から影響を受ける要素の影響分析グラフを表示した例
<img width="1399" height="1223" alt="image" src="https://github.com/user-attachments/assets/85faab87-874e-496a-99fd-52ca34344d72" />
