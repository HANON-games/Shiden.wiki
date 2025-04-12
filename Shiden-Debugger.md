このページでは Shiden Debugger について解説します。

## 概要

Shiden Debugger はシナリオのデバッグに役立つデバッガです。<br>
Window > Shiden Debugger から開くことが出来ます。

![image](https://github.com/user-attachments/assets/a3576c1d-1b67-4c8b-8bfb-42d8f04016e4)

Shiden Debugger には以下の項目があります。

|項目名|詳細|
|-|-|
|Update Variable|変数の値を更新します。<br>この機能はPlay in Editorモードのみ利用できます。|
|User Variables|現在の UserVariable の状況を表示します。|
|Local Variables|現在の LocalVariable の状況を表示します。|
|System Variables|現在の SystemVariable の状況を表示します。|
|Predefined System Variables|現在の Predefined System Variable の状況を表示します。|
|Scenario Properties|現在の Scenario Property の状況を表示しています。<br>Scenario Property については[こちら](https://github.com/HANON-games/Shiden/wiki/07.-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E8%87%AA%E4%BD%9C#%E7%8A%B6%E6%85%8B%E3%81%AE%E4%BF%9D%E5%AD%98%E3%81%A8%E5%BE%A9%E5%85%83)をご覧ください。|
|Progress Stack|現在のシナリオの進行状況を表示しています。|

`Reset Predefined System Variables of System Save` ボタンを押下すると、<br>
システムセーブをデフォルト値で上書きすることが出来ます。

## Progress Stack について

Shiden ではシナリオの進行状況をスタックで管理します。<br>
スタックはプロセスごとに作成され、スタックに積まれた順に index が割り当てられます。