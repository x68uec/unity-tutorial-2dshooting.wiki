# 概要

## 注意

- この講座は基礎講座の続編です。基礎講座が終わってない人は先にそっちをやりましょう。
- この講座に関する質問は講座の演習時間、もしくはSlackでしましょう。

## 目的

基礎講座ではゲームの主であるゲーム画面を作ってきました。
しかし、普通ゲームは起動したらスタート画面から始まります。

このような「画面分け」は、Unityでは簡単に実装することが出来ます。

# Sceneとは

「タイトル画面」や「ゲーム画面」などを分けるとき、Unityではそれぞれを「Scene」(シーン)と呼びます。

Scene間ではHierarchy上のGameObjectは基本的に共有されません。
これを利用することで、大量のGameObjectによってHierarchyが見にくくなるのを防ぐことができます。

例えば、以下のようなScene構成が考えられます。

- タイトル画面
- ステージ選択画面
- プレイ画面
- リザルト画面

# タイトル画面をつくる

## 仕様

ゲームを起動したら画面中央に「Push Any Key」と表示され、任意のキーを押すとゲームが始まる

## 新規Sceneの作成

第1回でシーンの保存をしたとき、ProjectウィンドウにSceneファイルが出てきました。
今度は新規シーンを作り、それをタイトル画面としましょう。

1. `File > New Scene` (Ctrl+N)
1. `Save Scenes` (Ctrl+S)  
ここは「title」などの名前をつけて保存するのが良いでしょう。

## GUIの配置

基礎講座第6回でやったように、`GameObject > UI > Text`で文字を配置しましょう。  
続いてTextの内容を「Push Any Key」に変更し、文字色やフォントサイズなどを適切なものにしましょう。

Anchorはデフォルトで中心ですが、Textエリア内での文字描画が左上基準で行われるため、座標を(0,0)にしても綺麗に中央になりません。  
そこで使うのがTextコンポーネント上にある`Alignment`パラメータです。  
WordやExcelなんかでお馴染みだと思います。

以下の画像のように設定することで文字が綺麗に画面中央に配置されます。

![](https://raw.githubusercontent.com/x68uec/unity-tutorial-2dshooting/master/Wiki/Images/ex1/textAlignment.png)

## 実装

続いて何かキーを押したら`main`シーンに移るようなスクリプトを書きます。  
まずは`Projectで右クリック > Create > C# Script`でファイルを作り、開きます。  
以下の例ではファイル名は`moveScene`です。

```CSharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class moveScene : MonoBehaviour {
	void Update () {
		if (Input.anyKey)
			SceneManager.LoadScene ("main");
	}
}
```

基礎講座第6回の時のように、Sceneに関するクラスは標準で使えないため、

```CSharp
using UnityEngine.SceneManagement;
```

と冒頭に書いています。

### 名前空間

少し脱線になりますが、何気なく使っている`using`について軽く解説しておきます。  

基礎講座第3回でクラスとは機能がつまったものだと書きました。  
InputクラスであるとかTextクラスもすべてUnityが提供してくれているクラスです。  

しかし、Unityはそれはもう大量のクラスを提供してくれているので、「ある機能を引き出したい」と思っても該当するクラスを見つけるのはとても難しくなってしまいます。

そこでC#の機能の「名前空間」を用います。  
これを使うことでフォルダ管理のようなことが出来るようになっています。

Inputクラスであれば`UnityEngine`の中、Textクラスであれば`UnityEngine.UI`の中です。  
今回の場合であれば、シーンの遷移機能をもつSceneManagerクラスを用いるために、`UnityEngine.SceneManagement`の中のクラスを使いますと事前に宣言しているというわけです。

先ほどのスクリプトは`using`を使わずに、以下のように書くこともできます。

```CSharp
using UnityEngine;

public class moveScene : MonoBehaviour {
	void Update () {
		if (Input.anyKey)
			UnityEngine.SceneManagement.SceneManager.LoadScene ("main");
	}
}
```

もちろん、毎回こんな風に書いていたら面倒で仕方がないので「この名前空間を使います」と書くわけです。

### SceneManager

さて、話を戻します。

シーンの読み込み(切り替え)はSceneManagerクラスが持つ`LoadScene`関数から行えます。  
引数には文字列型でシーン名を書くだけ。

### 実体化

当然、スクリプトを書いただけでは意味が無いのでHierarchy上のGameObjectにくっつける必要があります。  

さて、このスクリプトはどこにくっつけるべきなのでしょう。  

この場合、`Text`も`MainCamera`も適当ではありません。  
GameObjectの名前が持つ意味から離れた役割を持つスクリプトをくっつけるのは混乱を招くからです。

ということで、別のGameObjectを用意しましょう。  
`File > CreateEmpty`でからっぽのGameObjectを作ります。  
名前は「Title」など、シーンそのものの管理に結び付くような名前が良いでしょう。

作ったらそこにスクリプトをくっつけ、保存しましょう。


## シーンの登録

さて、ここまでで実行して適当にキーを押してみましょう。  
以下のようなエラーが吐かれます。
そんな難しい英語じゃないので読んでみましょう。

>:heavy_exclamation_mark:  
>Scene 'main' couldn't be loaded because it has not been added to the build settings or the AssetBundle has not been loaded.  
>To add a scene to the build settings use the menu File->Build Settings...  
>UnityEngine.SceneManagement.SceneManager:LoadScene(String)  
>moveScene:Update() (at Assets/Sciprts/moveScene.cs:7)  

つまるところ、Sceneが登録されていないから読み込めなかったよ、ってことです。

当然です。ProjectウィンドウにあるだけではUnityは認識できないことを再三書いてきました。  
Sceneファイルも同様です。ProjectウィンドウにSceneファイルがあるだけでは使うSceneとして認識してくれません。

1. `File > Build Settings...`  
![](https://raw.githubusercontent.com/x68uec/unity-tutorial-2dshooting/master/Wiki/Images/ex1/file-buildsettings.png)

1. `Add Open Scenes`で現在のシーンを追加します。  
![](https://raw.githubusercontent.com/x68uec/unity-tutorial-2dshooting/master/Wiki/Images/ex1/addCurrentScene.png)

1. 必要なシーンをD&Dします。(下GIF中では`play`となっていますが`main`の誤りです)  
![](https://raw.githubusercontent.com/x68uec/unity-tutorial-2dshooting/master/Wiki/Images/ex1/addscenes.gif)

>:warning:注意  
>シーンには優先順位が存在します。Build SettingsのScenes In Buildの右端には数字が出ています。  
>ゲームとして出力したとき、起動時に表示されるのが0番のシーンです。  
>もしタイトル画面が0番でなかったら、D&Dで順番を入れ替えましょう。  

ここまでやったら実行してみましょう。今度はうまくいくはずです。

# Scene間での情報共有

これは実際に作業せず触れるにとどめますが、今後Scene間に渡って情報を渡したい時が出てくるでしょう。  
例えばステージ選択画面で選んだステージ番号を元にプレイ画面で敵を生成する、といったような具合にです。

[Unity シーン間で変数を共有する方法 - Qiita](http://qiita.com/YuwUnknown/items/afdc9cd01de7c559ba60)

上記ページにある2つの方法が一般的です。  
ただし、2つ目の`DontDestroyOnLoad()`を使うとInspector上にGameobjectが溜まっていくので適宜削除するなど注意が必要です。
