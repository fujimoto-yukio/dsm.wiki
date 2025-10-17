## DSM Workbenchの概要
 **DSM Workbench** は、DSM(Design Structure Matrix), DMM(Domain Mapping Matrix), MDM(Multiple Domain Matrix) の編集と分析を行うためのツールです。<br>
以下にアプリケーションが提供する主な機能を示します。

<table>
<tr><td>画面名</td><td>主な機能</td></tr>
<tr><td><a href="https://github.com/fujimoto-yukio/dsm/wiki/1.-DSM-Workbench">
        DSM Workbench<p>
        <img width="350" alt="DSM Workbench" src="https://github.com/user-attachments/assets/ae2cc1ef-1462-4cab-932d-f11671248ecd">
    </a></td>
    <td><ul>
        <li>アプリケーションを起動すると、最初に表示される画面です。
        <li>形式を指定して、新規の DSM Editor, DMM Editor, MDM Editor を起動することができます。
        <li>ファイルを指定して、新規の DSM Editor, DMM Editor, MDM Editor を起動することができます。
        <li>ファイルを指定して、 Graph Viewer を起動することができます。
</ul></td></tr>
<tr><td><a href="https://github.com/fujimoto-yukio/dsm/wiki/2.-DSM-Editor">
        DSM Editor<p>
        <img width="400" alt="DSM Editor" src="https://github.com/user-attachments/assets/e69418f5-5ff0-4260-91b3-c8bb98c73316">
    </a></td>
    <td><ul>
        <li>DSMの編集と分析を行うための画面です。
        <li>二値型(Binary), 数値型(Numeric), 色型(Color) の3つの関係タイプがあります。
        <li>対称(Symmetry), 非対称(Non-Symmetry) の2つのマトリックス形式があります。
        <li>セル編集モードとマトリックス編集・解析モードの2つの操作モードがあります。
        <li>セル編集モードでは、DSM要素の定義、属性編集とDSM要素間の関係値を編集することができます。
        <li>作成したDSMの情報は、ファイルまたはMDMに保存することができます。
</ul></td></tr>
<tr><td><a href="https://github.com/fujimoto-yukio/dsm/wiki/3.-DSM-Viewer">
        DSM Viewer<p>
        <img width="300" alt="DSM Viewer" src="https://github.com/user-attachments/assets/4332ba35-243a-43cd-b7f7-166497cfbb7b">
    </a></td>
    <td><ul>
        <li>DSM Editorのセル編集モードを無効化した参照・分析専用画面です。
        <li>二値型(Binary), 数値型(Numeric), 色型(Color) の3つの関係タイプがあります。
        <li>対称(Symmetry), 非対称(Non-Symmetry) の2つのマトリックス形式があります。
        <li>作成したDSMの情報は、MDMに保存することができます。
</ul></td></tr>
<tr><td><a href="https://github.com/fujimoto-yukio/dsm/wiki/4.-DMM-Editor">
        DMM Editor<p>
        <img width="300" alt="DSM Editor" src="https://github.com/user-attachments/assets/a011556a-22e6-439e-b536-311bb60a5459">
    </a></td>
    <td><ul>
        <li>異なるドメイン間の関係であるDMMの編集を行うための画面です。
        <li>二値型(Binary), 数値型(Numeric), 色型(Color) の3つの関係タイプがあります。
        <li>セル編集モードとマトリックス編集モード の2つの操作モードがあります。
        <li>セル編集モードでは、DSM要素間の関係値を編集することができます。
        <li> 作成したDMMの情報は、ファイルまたはMDMに保存することができます。
</ul></td></tr>
<tr><td><a href="https://github.com/fujimoto-yukio/dsm/wiki/5.-MDM-Editor">
        MDM Editor<p>
        <img width="400" alt="DSM Editor" src="https://github.com/user-attachments/assets/2d78b8a2-cda5-4f63-b6f1-d89fb1480cbf">
    </a></td>
    <td><ul>
        <li>複数ドメインで構成されるMDMの編集を行うための画面です。
        <li>二値型(Binary), 数値型(Numeric), 色型(Color) の3つの関係タイプがあります。
        <li>対称(Symmetry), 非対称(Non-Symmetry) の2つのマトリックス形式があります。
        <li>**QFDテンプレート** によって、QFDを定義することができます。
        <li>QFDの定義を **プロセスDSM** に変換して、**DSM Viewer** で参照、分析することができます。
        <li> 作成したMDMの情報は、ファイルに保存することができます。
</ul></td></tr>
<tr><td><a href="https://github.com/fujimoto-yukio/dsm/wiki/6.-Graph-Viewer">
        Graph Viewer<p>
        <img width="400" alt="JUNG Visualizer" src="https://github.com/user-attachments/assets/ef6dfd70-b9e0-433d-98f3-635e69785799">
    </a></td>
    <td><ul>
        <li>DSMまたはDMMをネットワークグラフで表示します。
        <li>定義全体の関係を表示する関係グラフと、特定の要素との関係を表示する影響分析グラフの2種類のグラフを描画します。
        <li>対称マトリックスのDSM、DMMの関係グラフは、無向グラフとして描画することができます。
        <li>グラフのレイアウトは、レイアウトアルゴリズムによって指定します。
        <li>影響分析グラフの属性テーブルは、関係の構成を展開、非展開できるツリーテーブルです。
        <li>ノードの形状と表示するノード属性、エッジの形状と表示するエッジ属性を指定することができます。
        <li>マウス操作によって、画面を移動、拡大、縮小することができます。
</ul></td></tr>
<tr><td><a href="https://github.com/fujimoto-yukio/dsm/wiki/7.-Preference-Dialog">
        Preference Dialog<p>
        <img width="400" alt="Preference Dialog" src="https://github.com/user-attachments/assets/58597c70-de6f-4052-898e-ba124dfcac75">
    </a></td>
    <td><ul>
        <li>DSM Workbenchの各種設定値を管理します。
        <li> 設定値はユーザ毎に保存されます。
</ul></td></tr>
<tr><td><a href="https://github.com/fujimoto-yukio/dsm/wiki/8.-Information-Dialog">
        Information Dialog<p>
        <img width="400" alt="Information Dialog" src="https://github.com/user-attachments/assets/00e38c36-ec01-447a-8cfa-1825395ae448">
    </a></td>
    <td><ul>
         <li>DSM Workbenchで取り扱う各種情報を詳細表示します。
         <li>表示内容をファイルに保存することもできます。
</ul></td></tr>
</table>