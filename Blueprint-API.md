このページでは Shiden で定義されている Blueprint API について解説します。

## カテゴリについて

Shiden が提供している Blueprint API は `Shiden Visual Novel` カテゴリに含まれています。

> [!WARNING]
> このほかにも `SvnInternal` カテゴリがありますが、**こちらは内部実装向けのものであり、原則使用しないでください。**

## MacroLibrary

Shiden Actor で使用することを想定したマクロです。

|マクロ名|詳細|
|-|-|
|PlayScenariosUntilComplete|シナリオを再生します。<br>シナリオ内で別シナリオが呼ばれたケースやセーブデータのロードが行われたケースにも対応しています。<br>基本的にはこのマクロを使用してください。|
|PlayScenariosFromSaveUntilComplete|セーブスロットを指定してシナリオを再生します。<br>シナリオ内で別シナリオが呼ばれたケースやセーブデータのロードが行われたケースにも対応しています。<br>基本的にはこのマクロを使用してください。|
|PlayScenario|シナリオを再生します。<br>シナリオのステータスがBreak、Complete、Errorのいずれかになった場合に終了するので適切にハンドリングを行う必要があります。|
|PlayScenarioByPackageName|パッケージ名を指定してシナリオを再生します。<br>シナリオのステータスがBreak、Complete、Errorのいずれかになった場合に終了するので適切にハンドリングを行う必要があります。|
|PlayScenarioFromSave|セーブスロットを指定してシナリオを再生します。<br>シナリオのステータスがBreak、Complete、Errorのいずれかになった場合に終了するので適切にハンドリングを行う必要があります。|

![image](img/blueprint01.png)

## BlueprintFunctionLibrary

### ShidenBlueprintLibrary

|関数名|詳細|
|-|-|
|IsAutoTextMode|オートモードかどうかを返します。|
|SetAutoTextMode|オートモードの切り替えを行います。|
|IsGalleryMode|ギャラリーモードかどうかを返します。|
|SetGalleryMode|ギャラリーモードの切り替えを行います。|
|GetOrLoadAsset|パスからアセットを取得し、必要があれば読み込みます。<br>主にコマンドの中で呼ぶことを想定しています。|
|UnloadAssets|ロード済みのアセットを破棄します。|
|MakeErrorMessage|エラーメッセージを作成します。<br>主にコマンドの中で呼ぶことを想定しています。|
|AddBacklogItem|Backlog に BacklogItem を追加します。|
|UpdateBacklogItem|BacklogItem の内容を更新します。|
|GetBacklogItems|現在の Backlog を取得します。|
|ClearBacklogItems|Backlog の内容を消去します。|
|GetShidenTextTypes|TextType の一覧を取得します。|
|ClearAllCache|Shiden 関連のすべてのキャッシュを削除します。|
|IsScreenFadeCompleted|指定したレイヤーのグローバルフェード処理が完了したかどうかを返します。|
|ResetScreenFadeLayers|すべてのスクリーンフェードレイヤーをリセットします。|
|PlayGlobalBGM|シナリオを跨いで再生されるグローバル BGM を再生します。|
|StopGlobalBGM|指定したトラック ID のグローバル BGM を停止します。|
|StopGlobalBGMs|すべてのグローバル BGM を停止します。|
|AdjustGlobalBGMVolume|グローバル BGM の音量を変更します。|
|PauseGlobalBGM|指定したトラック ID のグローバル BGM を一時停止または再開します。|
|PauseAllGlobalBGMs|すべてのグローバル BGM を一時停止または再開します。|
|GetValueOrDefault|FShidenOptionalString の値を取得します。値がない場合はデフォルト値を返します。|

### ShidenSaveBlueprintLibrary

|関数名|詳細|
|-|-|
|ConvertSaveTextureToTexture2D|FShidenSaveTexture を Texture2D に変換します。|
|SaveUserData|ユーザスロットにセーブをします。<br>Thumbnail、SlotMetadata には主にセーブ画面に表示したい情報を入れます。|
|SaveSystemData|ユーザ定義のシステムセーブをします。|
|SavePredefinedSystemData|事前定義のシステムセーブをします。|
|PrepareUserData|保存前のユーザーセーブゲームインスタンスを準備します。<br>コミット前にカスタマイズが必要な場合に使用します。|
|CommitUserData|準備済みのユーザーセーブゲームをストレージに書き込みます。|
|PrepareSystemData|保存前のシステムセーブゲームインスタンスを準備します。<br>コミット前にカスタマイズが必要な場合に使用します。|
|CommitSystemData|準備済みのシステムセーブゲームをストレージに書き込みます。|
|AcquireSaveSlots|セーブスロットの情報を取得します。|
|LoadUserData|ユーザスロットからセーブデータを取得して適用します。|
|GetLatestUserSaveSlotName|最新のユーザースロットのスロット名を取得します。|
|LoadSystemData|ユーザ定義のシステムセーブを取得して適用します。|
|LoadPredefinedSystemData|事前定義のシステムセーブを取得して適用します。|
|RetrieveUserData|ユーザスロットからセーブデータを取得します（適用はしません）。<br>適用前に内容を確認・変更したい場合に使用します。|
|ApplyUserData|取得済みのユーザーセーブゲームを現在のゲーム状態に適用します。|
|RetrieveSystemData|システムセーブデータを取得します（適用はしません）。<br>適用前に内容を確認・変更したい場合に使用します。|
|ApplySystemData|取得済みのシステムセーブゲームを現在のゲーム状態に適用します。|
|DeleteUserData|ユーザセーブを削除します。|
|DeleteSystemData|ユーザ定義のシステムセーブを削除します。|
|DeletePredefinedSystemData|事前定義のシステムセーブを削除します。|
|DoesAnyUserDataExist|ユーザスロットのセーブが1つ以上存在するかどうかを返します。|
|DoesUserDataExist|指定したユーザスロットのセーブが存在するかどうかを返します。|
|DoesSystemDataExist|ユーザ定義のシステムセーブが存在するかどうかを返します。|
|DoesPredefinedSystemDataExist|事前定義のシステムセーブが存在するかどうかを返します。|
|ClearLoadedSystemData|読み込んだユーザ定義のシステムセーブデータを破棄します。|
|ClearLoadedPredefinedSystemData|読み込んだ事前定義のシステムセーブデータを破棄します。|
|ClearLoadedUserData|読み込んだユーザセーブデータを破棄します。|

### ShidenScenarioBlueprintLibrary

|関数名|詳細|
|-|-|
|ConvertToStringArray|ScenarioProperty の値を文字列の配列に変換します。|
|ConvertToStringMap|ScenarioProperty の値を文字列の Map に変換します。|
|GetValueAsString|ScenarioProperty の値を文字列に変換します。|
|IsScenarioPlaying|シナリオが再生中かどうかを返します。|
|SetCurrentScenarioIndex|指定したプロセスで実行する行を指定します。<br>主にコマンドの中で呼ぶことを想定しています。|
|RequestCancelScenario|指定したプロセスの停止を要求します。|
|RequestCancelScenarioAll|すべてのプロセスの停止を要求します。|
|IsCancelRequested|指定したプロセスについて停止が要求されているかどうかを返します。|
|MarkAsRead|シナリオの現在の行を既読にします。<br>主にコマンドの中で呼ぶことを想定しています。|
|IsRead|現在の行が既読かどうかを判定します。|
|CanSkipCommand|現在の行がスキップ可能かどうかを返します。<br>Default プロセスで実行しているコマンドが既読かどうかで判定されます。|
|FindScenarioProperty|Scenario Property を取得します。|
|RegisterScenarioProperty|Scenario Property にプロパティを追加します。|
|RegisterScenarioPropertyFromArray|Scenario Property に文字列の配列を追加します。|
|RegisterScenarioPropertyFromMap|Scenario Property に文字列の Map を追加します。|
|RemoveScenarioProperty|Scenario Property からプロパティを削除します。|
|ClearAllScenarioProperties|すべての Scenario Property を削除します。|
|ClearScenarioProperties|特定のコマンドの Scenario Property をすべて削除します。|

### 変数操作

|関数名|詳細|
|-|-|
|UpdateUserBoolean|boolean 型の UserVariable を更新します。|
|UpdateUserInteger|integer 型の UserVariable を更新します。|
|UpdateUserFloat|float 型の UserVariable を更新します。|
|UpdateUserString|string 型の UserVariable を更新します。|
|UpdateUserVector2|vector2 型の UserVariable を更新します。|
|UpdateUserVector3|vector3 型の UserVariable を更新します。|
|GetUserVariableNames|すべての UserVariable の名前を取得します。|
|UserVariableNum|UserVariable の種類の数を取得します。|
|FindUserVariableDefinition|UserVariable の定義を取得します。|
|ResetUserVariable|UserVariable の値をデフォルト値に変更します。|
|FindUserVariable|UserVariable を取得します。|
|ResetUserVariables|すべての UserVariable の値をデフォルト値に変更します。|
|FindUserVariableAsString|UserVariable を取得し文字列に変換します。|
|UpdateSystemBoolean|boolean 型の SystemVariable を更新します。|
|UpdateSystemInteger|integer 型の SystemVariable を更新します。|
|UpdateSystemFloat|float 型の SystemVariable を更新します。|
|UpdateSystemString|string 型の SystemVariable を更新します。|
|UpdateSystemVector2|vector2 型の SystemVariable を更新します。|
|UpdateSystemVector3|vector3 型の SystemVariable を更新します。|
|FindSystemVariableDefinition|SystemVariable の定義を取得します。|
|ResetSystemVariable|SystemVariable の値をデフォルト値に変更します。|
|GetSystemVariableNames|すべての SystemVariable の名前を取得します。|
|SystemVariableNum|SystemVariable の種類の数を取得します。|
|FindSystemVariable|SystemVariable を取得します。|
|ResetSystemVariables|すべての SystemVariable の値をデフォルト値に変更します。|
|FindSystemVariableAsString|SystemVariable を取得し文字列に変換します。|
|InitLocalVariable|指定したプロセスにおいて、指定したシナリオの LocalVariable を初期化します。|
|UpdateLocalBoolean|boolean 型の LocalVariable を更新します。|
|UpdateLocalInteger|integer 型の LocalVariable を更新します。|
|UpdateLocalFloat|float 型の LocalVariable を更新します。|
|UpdateLocalString|string 型の LocalVariable を更新します。|
|UpdateLocalVector2|vector2 型の LocalVariable を更新します。|
|UpdateLocalVector3|vector3 型の LocalVariable を更新します。|
|FindLocalVariableDefinition|LocalVariable の定義を取得します。|
|FindLocalVariable|LocalVariable を取得します。|
|FindLocalVariableAsString|LocalVariable を取得し文字列に変換します。|
|ResetLocalVariable|LocalVariable の値をデフォルト値に変更します。|
|RemoveLocalVariablesInCurrentScope|現在のスコープにある LocalVariable の値を削除します。|
|RemoveLocalVariablesInProcess|指定したプロセスにある LocalVariable の値を削除します。|
|ResetAllLocalVariables|すべての LocalVariable の値をデフォルト値に変更します。|
|UpdatePredefinedSystemVariableByString|PredefinedSystemVariable を文字列で更新します。|
|FindPredefinedSystemVariableAsString|PredefinedSystemVariable を取得し文字列に変換します。|
|SetMasterVolume|マスターボリュームを変更します。|
|SetBGMVolume|BGM ボリュームを変更します。|
|SetSEVolume|SE ボリュームを変更します。|
|SetVoiceVolume|Voice ボリュームを変更します。|
|ResetPredefinedSystemVariables|PredefinedSystemVariable の値をデフォルト値に変更します。|
|GetPredefinedSystemVariable|PredefinedSystemVariable を取得します。|
|FindPredefinedSystemVariableDefinition|PredefinedSystemVariable の定義を取得します。|

## K2Node

|関数名|詳細|
|-|-|
|GetCommandArguments|コマンドの引数を取得します。|

## ShidenManager

すべてコマンドまたはフック関数の中で呼ぶことを想定しています。

|関数名|詳細|
|-|-|
|FindShidenDigitalInput|デジタル入力の状態を取得します。|
|FindShidenAxis1DInput|1D軸入力の状態を取得します。|
|FindShidenAxis2DInput|2D軸入力の状態を取得します。|
|FindShidenAxis3DInput|3D軸入力の状態を取得します。|
|PlaySound|2Dサウンドを再生します。|
|StopSound|指定したトラックIDのサウンドを停止します。<br>SEに対しては使用できません。|
|StopSounds|指定した種類のサウンドをすべて停止します。|
|AdjustBGMVolume|再生中のBGMの音量を変更します。|
|PauseSound|指定したトラックIDのサウンドを一時停止または再開します。|
|PauseAllSounds|すべてのサウンドを一時停止もしくは再開します。|
|PlayForceFeedback|コントローラまたはスマホを振動させます。|
|GetVoicePlaybackState|指定したトラックIDのボイスの再生状態と音量レベルを取得します。<br>リップシンクアニメーション等に活用できます。|

## ShidenWidget

|関数名|詳細|
|-|-|
|SaveGame|サムネイルを指定して現在の進行状況を保存します。|
|SaveGameWithScreenCapture|現在の進行状況を保存します。|
|CaptureScreenToTexture2D|現在のウィジェットの状態をキャプチャします。|
|StartFade|Fade を開始します。<br>複数プロセスからの同一レイヤーへの操作を禁止するために Owner のプロセス名を入れる必要があります。<br>プロセスの存在チェックは行われないため、コマンド以外から呼ぶ場合は適当な名前を指定してください。|
|IsFadeCompleted|指定したレイヤーのフェード処理が完了したかどうかを返します。|
|ClearAllFade|フェード処理によって生成された Shiden Fade Widget をすべて削除します。|
|FindImage|Imageを取得します。|
|ClearAllImages|すべてのImageの画像を空にします。|
|FindTextWidget|TextWidgetを取得します。|
|ClearAllTexts|すべてのTextWidgetのテキストを空にします。|
|StartImageFade|Image のフェード処理を開始します。<br>複数プロセスからの同一 Image への操作を禁止するために Owner のプロセス名を入れる必要があります。<br>プロセスの存在チェックは行われないため、コマンド以外から呼ぶ場合は適当な名前を指定してください。|
|IsImageFadeCompleted|指定した Image のフェード処理が完了したかどうかを返します。|
|SetOptions|選択肢をセットします。|
|GetSelectedOption|選んだ選択肢を取得します。<br>未選択の場合は-1が返ります。|
|IsOptionSelected|選択肢を選択済みかどうかを返します。|
|PlayMedia|映像を再生します。|
|IsMediaCompleted|映像の再生が完了したかどうかを返します。|
|CollapseMedia|映像の表示を消します。|
|OpenMediaPauseMenu|映像を一時停止してポーズメニューを表示します。|
|FindRetainerBox|RetainerBoxを取得します。|
|MakeMaterialParamsKey|Shiden Widget に含まれる管理パラメータ(RetainerBoxMaterialParams、ImageMaterialParams)から特定の操作のパラメータを取得するためのキーを生成します。|
|StartImageMaterialScalarChange|Image のマテリアルのパラメータ変更を開始します。<br>複数プロセスからの同一 Image への操作を禁止するために Owner のプロセス名を入れる必要があります。<br>プロセスの存在チェックは行われないため、コマンド以外から呼ぶ場合は適当な名前を指定してください。|
|IsImageMaterialParameterChangeCompleted|Image のマテリアルのパラメータ変更が完了したかどうかを返します。|
|StartRetainerBoxMaterialScalarChange|RetainerBox のマテリアルのパラメータ変更を開始します。<br>複数プロセスからの同一 RetainerBox への操作を禁止するために Owner のプロセス名を入れる必要があります。<br>プロセスの存在チェックは行われないため、コマンド以外から呼ぶ場合は適当な名前を指定してください。|
|IsRetainerBoxMaterialParameterChangeCompleted|RetainerBox のマテリアルのパラメータ変更が完了したかどうかを返します。|
|StartCanvasPanelSlotMove|CanvasPanelSlot の移動を開始します。<br>複数プロセスからの同一 CanvasPanelSlot への操作を禁止するために Owner のプロセス名を入れる必要があります。<br>プロセスの存在チェックは行われないため、コマンド以外から呼ぶ場合は適当な名前を指定してください。|
|IsCanvasPanelMoveSlotCompleted|CanvasPanelSlot の移動が完了したかどうかを返します。|
|FindCanvasPanelSlot|CanvasPanelSlotを取得します。|
|FindAnimation|WidgetAnimationを取得します。|
|ResetAllAnimations|すべての WidgetAnimationを初期状態に戻します。|
|SetInputModeTextInput|テキスト入力に適した InputMode に変更します。|
|SetInputModeOptionSelection|選択肢表示に適した InputMode に変更します。|
|SetInputModeGameAndUI|InputMode を GameAndUI に変更します。|
|IsTextSubmitted|TextWidget に入力されたテキストが Submit されたかどうかを返します。|
|GetTextInput|テキスト入力に入力されたテキストを取得します。|
|SanitizeInput|テキスト入力に入力されたテキストから入力不可の文字を取り除きます。|
|IsSkipPressed|Widget 上のスキップボタンが押されている状態かどうかを返します。|
|GetVisibilityByName|現在の Widget の可視性を取得します。|
|SetVisibilityByName|Widget の可視性を変更します。|
|IsMenuOpen|メニューが開かれているかどうかを判定します。|
|UpdateWidgetCache|ShidenWidget に含まれる全ての Widget を再読み込みします。|
|UpdateAllWidgetAnimations|ShidenWidget に含まれる全ての WidgetAnimation を再読み込みします。|

### ShidenTextWidget

|関数名|詳細|
|-|-|
|GetAllFullTexts|すべての Text Type のテキストを取得します。|
|GetFullText|指定された Text Type のテキストを取得します。<br>現在一部のテキストのみ表示している場合であっても全文を取得します。|
|GetCurrentText|指定された Text Type の現在表示中のテキストを取得します。|
|OpenWindow|TextWidget を開きます。|
|CloseWindow|TextWidget を閉じます。|
|SetText|指定された Text Type にテキストをセットします。<br>Length には何文字目まで表示するかを指定します。|
|ClearText|指定された Text Type にセットされたテキストをクリアします。|
|ClearAllTexts|すべての Text Type のテキストをクリアします。|
|PreviewText|指定された Text Type にテキストをセットします。<br>プレビューにおいて SetText のかわりに呼ばれます。|
