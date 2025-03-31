DSM Workbench Version 2.0として、新たに2種類のマトリックス管理機能を開発しています。
- DMM(Domain Mapping Matrix)
- MDM(multiple Domain Matrix)
### DMM(Domain Mapping Matrix)管理
- DMMを定義、編集するための`DMM Editor`を提供します。
- `DMM Editor`は、DSMによって指定された二つのドメイン間の関係を定義することができます。
- ドメイン間の関係値のタイプは、DSMの定義を継承します（`Binary`、`Color`または`Numeric`）
<img width="1112" alt="image" src="https://github.com/user-attachments/assets/293dc993-790e-4ef8-9ce5-1ea8442717be" />

### MDM(Multiple Domain Matrix)管理
- MDMを定義、編集するための`MDM Editor`を提供します。
- `MDM Editor`は、DSM、DMMによって複数のドメインを跨った関係を定義することができます。
- MDMを構成するDSM、DMMは、`DSM Editor`、`DMM Editor`で作成、保存したものを参照すること、または、`MDM Editor`内で定義することができます。
- MDMを構成するDSM、DMMはの関係値のタイプ（`Binary`、`Color`または`Numeric`）は同一である必要があります。
- MDM全体を一つのDSMとして出力することができます。
<img width="1212" alt="image" src="https://github.com/user-attachments/assets/57ff3e0f-bc35-45a9-9e94-9806e9fb82c5" />

### DMM, MDMの定義例
- `Function`、`Unit`の二つのドメインから成るMDMを`binary_Hybid_PT`して定義します。
- それぞれのドメインは、DSM　`Function`、`Unit`として定義されています。
- ドメイン間の関係はDMM `Function-Unit`として定義されています。
- `MDM Editor`から`DSM Editor`、`DMM Editor`を起動することで、MDMを構成するDSM、DMMを編集することができます。
- MDM全体の定義をDSM形式にして`DSM Editor`で参照することができます。
<img width="2149" alt="image" src="https://github.com/user-attachments/assets/861b723b-24a7-42a6-b8f1-3681556b010f" />
<img width="1615" alt="image" src="https://github.com/user-attachments/assets/dd5132f3-acc1-4f06-852c-15659bc07db3" />
