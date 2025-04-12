このページでは Backlog の仕様について解説します。

## 概要

Shiden では Backlog に表示される内容を BacklogItem の配列として EngineSubsystem に保持しています。  
BacklogItem には以下のプロパティがあります。

|項目名|詳細|
|-|-|
|Command|コマンドの情報です。コマンド名や引数の値などが入っています。<br>なお、引数の値は変数を実際の値に置換した状態で入っています。|
|AdditionalProperties|コマンドの情報以外に Backlog に必要な情報を入れておくための Map です。|

## 各コマンドの AdditionalProperties について

標準コマンドのうち Text、Options、TextInput コマンドの 3 つにおいて、<br>ProcessCommand の最後に BacklogItem 追加処理を呼び出しています。
各コマンドの AdditionalProperties の内容は以下の通りです。

### Text コマンド

Text コマンドでは操作対象の Text Widget に含まれる、  
Text Type ごとのテキストが AdditionalProperties に格納されます。  
Key は Text Type、Value はその Text Type のテキスト内容です。

Text Widget の詳細は [04.Widgetの編集](https://github.com/HANON-games/Shiden/wiki/04.-Widget-%E3%81%AE%E7%B7%A8%E9%9B%86#text-widget) をご覧ください。

### Options コマンド

|項目名|詳細|
|-|-|
|SelectedOption|プレイヤーが選択した選択肢のインデックスが格納されます。|
 
### TextInput コマンド

|項目名|詳細|
|-|-|
|InputText|プレイヤーが入力したテキストの内容が格納されます。|

## 自作コマンド等における Backlog の操作

以下のノードを使用することで BacklogItem の追加や更新等を行うことが出来ます。  
なお、BacklogItem を追加するだけでは Backlog 画面には表示されません。  
WBP_ShidenBacklogSample の実装を参考に、BacklogItem の内容を取捨選択して表示する処理を書く必要があります。

![image](https://github.com/user-attachments/assets/445e575f-4cb7-4b35-a0ce-3e4c307c8781)
