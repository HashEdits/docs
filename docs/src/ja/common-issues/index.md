# よくある問題

## ストアページに記載されているアバターのバージョンが入手できなくなっている

該当するアバターパッケージのバージョンがすでに利用できない場合は、[私の Booth ページ](https://hashedits.booth.pm/) にあるメールアイコンをクリックして、Booth の DM からご連絡ください。

![SendMessageButton](/src/img/SendMessageButton.png)

可能な限り早く互換性を維持するためのアップデートを提供できるよう努めます。

## ブレンドシェイプでアバターを調整した後、まばたき時にクリッピングが発生する

このガイドは、ブレンドシェイプを使用してモデルを調整した場合に有効です。

ブレンドシェイプを調整する方法はいくつかあります。最初の方法は完璧ではありませんが簡単に行え、次の方法は手間がかかりますが最良の結果が得られます。

### 簡単ですが完全ではない修正方法

<details>
<summary>このセクションを開く</summary>

- Unity プロジェクトのファイルエクスプローラーで `Eye_Closed` を検索します

- 次のアニメーションクリップのいずれかを選択します：`Eye_Closed_Left`、`Eye_Closed_Right`、`Eye_Closed_Squint_Left`、`Eye_Closed_Squint_Right`

- インスペクターウィンドウでプレビューウィンドウを開きます

![AnimPreviewWindow](/src/img/AnimPreviewWindow.png)

- アバターをプレビューウィンドウにドラッグ＆ドロップします

![AnimPreviewWindowAvatar](/src/img/AnimPreviewWindowAvatar.png)

- Animation ウィンドウを開いていない場合は開きます（`Ctrl` + `6`）

- アニメーションプレビューでクリッピングがなくなるまで、`EyeClosedRight` または `EyeClosedLeft` の値を下げます

- 他の `Eye_Closed` アニメーションクリップについても同じ手順を繰り返します

</details>


### 完全ですが手間のかかる修正方法

<details>
<summary>このセクションを開く</summary>


### カスタムモデルのメイン FBX ファイルを見つけてバックアップする

まず、モデルの頭部を含むメインの FBX ファイルを探します。手順は以下の通りです。

- シーン階層で対象を左クリックして選択します
  ![UnitySelectPrefab](/src/img/UnitySelectPrefab.png)
- インスペクタータブを開きます（デフォルトでは左側）
  ![UnityInspectorTab](/src/img/UnityInspectorTab.png)
- アバターのアーマチュアコンポーネント（緑色の人型アイコン）をクリックします

- Unity のファイルエクスプローラー上で該当ファイルが表示されます

- アーマチュアコンポーネントの親ファイルを右クリックします
- `Export Package` を選択します
- 開いたウィンドウで `Include dependencies` のチェックを外します
- `Export...` をクリックします
- バックアップを保存する場所を選択します
- Unity に戻ります
- 再度そのファイルを右クリックします
- `Show In Explorer` をクリックします


### Blender を開く

- Blender を [こちら](https://www.blender.org/download/) からダウンロードします
- インストールウィザードに従ってインストールします
- Blender を起動します

### シーンをクリアする

- ビューポート内をクリックしてスタートアップ画面を消します
- `A` キーを押してすべて選択します
- `Del` キーを押してすべて削除します

### カスタムモデルをインポートする

- ウィンドウ左上に移動します
- `File` をクリックします
- `Import` をクリックします
- `FBX` をクリックします

  ![BlenderFBXImport](/src/img/BlenderFBXImport.png)

- カスタムモデルの保存場所を選択します

  ![BlenderImportFBXFile](/src/img/BlenderImportFBXFile.png)

- ウィンドウ左下の `Import FBX` ボタンをクリックします

これでカスタムモデルが Blender に読み込まれます。
`Ctrl` + `S` を押して、安全な場所に保存しておくことをおすすめします。

![CustomFBXImported](/src/img/BlenderCustomFBXImported.png)

### ブレンドシェイプのミックスを生成する

Unity に戻り、現在使用しているブレンドシェイプの組み合わせを確認し、Blender で再現します。

- [nekobako](https://x.com/nekobako) さんの Editor Patcher の使用をおすすめします。[こちら](vcc://vpm/addRepo?url=https%3A%2F%2Fvpm.nekobako.net/index.json) をクリックすると VCC に追加できます

- プロジェクトで `Manage Project` をクリックします

- `Editor Patcher` を検索し、`+` アイコンをクリックしてリポジトリに追加します

![AddEditorPatcher](/src/img/AddEditorPatcher.png)

- アバターのフェイスメッシュを選択します（ここでは `Body` という名前です）

![SelectFaceMesh](/src/img/SelectFaceMesh.png)

- `Blendshapes` セクションを展開します

- 検索バー横の小さな `0` をクリックして、値が 0 以外のブレンドシェイプのみ表示します

![CustomShapeMixUnity](/src/img/CustomShapeMixUnity.png)

- Blender でフェイスメッシュをクリックして選択します

- データプロパティタブ（緑の点が3つつながったアイコン）を開きます ![DataPropertiesIcon](/src/img/DataPropertiesIcon.png)

- `ShapeKeys` メニューを展開します
- `Relative` チェックボックスの上にある検索矢印をクリックします

  ![ShapeKeyMenu](/src/img/ShapeKeyMenu.png)

- Unity で調整したのと同じブレンドシェイプを検索します（この例では `browDownAngryRight` と `browDownAngryLeft`）

- 同じ値を設定します  ※ Blender のシェイプキーは 0〜1、Unity は 0〜100 なので注意してください

  ![ShapeKeysMenuBlendShapesSet](/src/img/ShapeKeysMenuBlendShapesSet.png)

- `-` ボタンの下にある小さな下向き矢印をクリックします

- `New Shape from Mix` をクリックします

  ![ShapeKeyMenuMix](/src/img/ShapeKeyMenuMix.png)

- 検索バー横の小さな `X` をクリックして検索をリセットし、リストの一番下までスクロールします

- `Relative` チェックボックスと同じ行にある小さな `X` をクリックします

- 作成されたシェイプキーミックスの名前をコピーします（名前をダブルクリックすると選択できます。例：`Key 241`）

  ![ShapeKeyMixCreated](/src/img/ShapeKeyMixCreated.png)

### 修正を適用する

- シェイプキーリストで `EyeClosed` を検索します

- Y 軸ギズモをクリック、または `Numpad 1` を押してアバターを正面向きにします

  ![Y-Gizmo](/src/img/Y-Gizmo.png)

- ビューポート上にマウスを置いた状態で `Tab` を押し、編集モードに入ります

- ビューポート右上の X-Ray モードを有効にします

  ![XrayMode](/src/img/XrayMode.png)

- 顔の右側を大まかに選択します

![RightSideSelection.png](/src/img/RightSideSelection.png)

- `EyeClosedRight` のシェイプキーを選択します

- ビューポート上で `Ctrl` + `V` を押します

- `Blend from Shape` を選択します

  ![BlendFromShape](/src/img/BlendFromShape.png)

- 小さな矢印をクリックして `Blend from Shape` メニューを展開します

  ![BlendFromShapeMenu](/src/img/BlendFromShapeMenu.png)

- カスタムミックスの名前（例：`Key 241`）を貼り付けます

- `Add` にチェックが入っていることを確認します

- ウェイトを `-1` に設定します

  ![BlendFromShapeCompleted](/src/img/BlendFromShapeCompleted.png)

  > 正しく設定されている場合、このような状態になります

- ビューポート内をクリックして選択を解除します

- 顔の左側を大まかに選択します

  ![LeftSideSelection](/src/img/LeftSideSelction.png)

- 同様の手順で `EyeClosedLeft` にも適用します

### 作業をエクスポートする

- ウィンドウ左上に移動します
- `File` をクリックします
- `Export` をクリックします
- `FBX` をクリックします

![BlenderFBXExport](/src/img/BlenderFBXExport.png)

- カスタムモデルの保存場所を選択します

- ファイルをクリックします

- Unity に戻ります

- Unity のファイルエクスプローラーでカスタム FBX ファイルを選択します

- インスペクターウィンドウを確認します

- `Convert Units` のスケーリングを確認します（例：`1M/Unit` または `1cm/Unit`）

![UnityImportScale](/src/img/UnityImportScale.png)

- Blender のエクスポート設定で、対応するスケーリングを選択します `1M/Unit = FBX All` & `1cm/Unit = All Local`

![BlenderApplyScaling](/src/img/BlenderApplyScaling.png)

- `Export FBX` をクリックします

### 完了！

</details>

## 目の回転が正しく動作しない

これは、アバターコンポーネントが正しい目のボーンを参照していない場合に発生しやすい問題です。主な原因は以下の通りです。

目のボーンが割り当てられていない

- 確認方法：Unity でアバターの FBX ファイルを選択し、`Rig` タブ → `Configure` → `Head` を選択し、目のボーンが正しく割り当てられているか確認します

- 修正方法：割り当てられていない場合は、左側の階層から正しいボーンを選択してください

目のボーン参照が欠けている

- 確認方法：主にヘッドメッシュを差し替えた場合に発生します

- 修正方法：Blender でヘッドスワップを行い、アバターのディスクリプターから正しい右目のボーンを参照してください。手順は [こちらのガイド](/customisation/apply-to-custom-avatar.md#head-swap) を参照してください

別のアニメーションが目の動きを妨げている

- 確認方法：私が提供しているプレハブと同じアニメーションコントローラーを使用し、Modular Avatar や VRCFury のコンポーネントをすべて外してください
- 修正方法： [Animation Tracking Control](https://creators.vrchat.com/avatars/state-behaviors/#animator-tracking-control) コンポーネントで `Eyes & Eyelids` が `Tracking` 状態に設定されていないか確認してください。
  その後、Modular Avatar や VRCFury のコンポーネントを1つずつ追加し、どれが問題を引き起こしているか特定します。

すべて正常に動作しているように見えますが、Avatar Pose Systemを無効にすると正常に動作します。

- Avatar Pose Systemのデフォルト設定では、Avatar Descriptorコンポーネントに設定されているボーンが使用されます。この動作を変更するには、Avatar Pose Systemコンポーネントの「Eye Bone Source」セクションで「Rig」を選択してください。

![AvatarPoseSystemEyeBoneSource](/src/img/AvatarPoseSystemEyeBoneSource.png)

## パッチャースクリプトで赤いエラーが表示される

これは、OS の言語設定が英語以外になっている一部の環境でよく発生する問題です。

以下の手順で解決できます。

- Windows のコントロールパネルを開きます
- `時計と地域` を選択します
- `地域` をクリックします
- ウィンドウ上部の `管理` タブを選択します
- `Unicode 対応でないプログラムの言語` の下にある `システム ロケールの変更` をクリックします
- `English (United States)` を選択します

> モデルのパッチ適用後、設定は元に戻しても問題ありません

## アバターをアップロードするとカスタムブレンドシェイプの設定がリセットされる

これは、アバターにリラックス状態用のフェイスアニメーションが含まれており、それによって一部またはすべてのカスタムブレンドシェイプ設定が上書きされることが原因です。

この場合は、そのリラックス用アニメーションの上に、カスタム設定を記録することで修正できます。

## Pico 4 Proを使っているのですが、上唇がいつも上に引き上がってしまいます :/

残念ながら、Pico 4 Pro は無表情の状態でも `Nose Sneer` の値をかなり大きく送信してしまうようです。

この値は比較的大きいため、他のトラッキングデバイスの精度に影響を与えずにこちらで対処することができません。

ただし、以下の手順で自分で調整することができます。

- VRCFT の Tracking Settings タブ（アプリ左側にあるペンのアイコン）を開きます

![VRCFTTrackingSettingsFind](/src/img/VRCFTTrackingSettingsFind.png)

- `Parameter Adjustment` を有効にし、右側の小さな矢印をクリックしてリストを展開します

![VRCFTTRackingSettingsEnable](/src/img/VRCFTTRackingSettingsEnable.png)

- `Nose Sneer` のスライダーを 0 に近づける方向へ調整し、顔が自然な無表情になるまで値を下げます

![VRCFTTRackingSettingsNoseSneerDeadZone](/src/img/VRCFTTRackingSettingsNoseSneerDeadZone.png)

## ネイティブフェイストラッキングのアバターで目またはフェイストラッキングが動かない

この症状が発生する場合は、マイクのミュートとミュート解除を試して、トラッキングが再開するか確認してください。

再開する場合は、VRChat の大きなメニューを開き、設定ページの `Tracking & IK` セクションで次の2つの設定を無効にしてください：`Mic Mute Disables Face Tracking` と `Mic Mute Disables Eyetracking`

![NativeFTMicMuteDisable](/src/img/NativeFTMicMuteDisable.png)

## ネイティブフェイストラッキングのアバターで顔が揺れる

新しいシステムに対応していない古いバージョンの VRCFT を使用している可能性があります。

[Steam版のVRChatFaceTracking](https://store.steampowered.com/app/3329480/VRCFaceTracking/)をインストールしてください。