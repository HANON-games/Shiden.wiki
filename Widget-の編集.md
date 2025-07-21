このページでは Shiden Widget の編集について解説します。

## Shiden Widget の作成

独自の Widget を使用する場合は以下の手順で作成します。

### Widget の作成

Content Browser タブにて右クリックし、Shiden Widget を押下して作成します。

![image](https://github.com/user-attachments/assets/1e24768f-ea4a-4757-bf2a-dae5295d77a5)

### Widget の編集

作成したWidgetを開き、Widgetのレイアウトを編集します。<br>
予め内容に応じたレイヤーが分けられています。<br>
サンプルの内容を参考にしながら編集します。

![image](https://github.com/user-attachments/assets/0cde3263-bd76-4d88-bfc2-0e15ad89effd)

### Widget のレイヤー

Widget のレイヤー構造は以下の通りです。

```
BaseLayer
├ ImageLayer
├ TextBaseLayer
│  ├ TextLayer
│  └ OptionLayer
│  └ TextInputLayer
├ MediaLayer
└ MenuBaseLayer
   ├ MediaPauseMenuLayer
   └ BacklogLayer
   └ SaveMenuLayer
   └ ConfigMenuLayer
```

> [!NOTE]
> TextBaseLayerとMenuBaseLayerは特殊なレイヤーとなっており、TextBaseLayer内にあるものはテキストとして、MenuBaseLayer内にあるものはメニューとして扱われます。

### コマンドから Widget の Item を指定する

Shiden Widgetの中に配置したWidgetは、Widget名を指定することでコマンドから操作できます。<br>
子 Widget の中に含まれる Widget は `{子Widget名}.{操作したいWidget名}` の形式で指定できます。<br>
コマンドからの操作に対応している主なWidgetの種類は以下の通りです。

|Widgetの種類|利用するコマンド|
|-|-|
|RichTextBlock|Textコマンドなど|
|Image|Imageコマンドなど|
|CanvasPanel|MoveCanvasPanelコマンドなど|
|Animation|WidgetAnimationコマンド|
|RetainerBox|ChangeMaterialScalarParameterコマンドなど|

なお、ChangeVisibilityコマンドは全ての種類のWidgetに対応しています。

## シナリオ再生および Preview に使用する Widget を変更する

シナリオ再生および Preview に使用する Widget は Project Settings の Widget Class から変更できます。

![image](https://github.com/user-attachments/assets/5b02aa45-183d-476a-af2c-a844b60f00e0)

## Text Widget
Text Widget は Shiden Widget の中でテキストを表示するための Widget です。<br>
Text Widget を自作することでテキストの枠を増やすことが出来ます。

### Text Type を増やす
Text Type は地の文やセリフのための Default、話者名のための Name の2つが用意されていますが、任意の Type を追加することができます。<br>
ProjectConfig の AdditionalTextTypes に追加の Type 名を指定できます。

### Text Widget を自作する

Text Widget も Shiden Widget と同様、Content Browser タブにて右クリックすると表示されるメニューから作成出来ます。<br>
レイアウトは自由ですが、必ず Text Type に対応する名前の Text Block または Rich Text Block を配置してください。