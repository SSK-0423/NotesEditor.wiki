### 使い方
楽曲情報を記載したJsonファイルもしくは既に作成済みの譜面ファイルを開いて譜面作成開始
#### 画面構成
![画面構成](画面構成.PNG)
#### 各種ボタン説明
<img src = "NotesEditor/image/SHORT.png" width="50"> 「SHORT」ボタン：設置するノーツをショートノーツに変更
<img src = "NotesEditor/image/LONG.png" width="50"> 「LONG」ボタン：設置するノーツをロングノーツに変更
<img src = "NotesEditor/image/SLIDE.png" width="50"> 「SLIDE」ボタン：設置するノーツをスライドノーツに変更
<img src = "NotesEditor/image/LOADMUSIC.png" width="100"> 「楽曲読込」ボタン：楽曲情報が記載されたJSONファイル読み込み
<img src = "NotesEditor/image/PLAY.png" width="30"> 「再生」ボタン：曲の再生
<img src = "NotesEditor/image/STOP.png" width="30"> 「停止」ボタン：曲の停止
<img src = "NotesEditor/image/REPLAY.png" width="30"> 「リプレイ」ボタン：曲を初めから再生
<img src = "NotesEditor/image/CHANGE_BAR.png" width="50"> 「1/1」ボタン：ノーツの設置間隔を小節単位に変更
<img src = "NotesEditor/image/CHANGE_BAR4.png" width="50"> 「1/4」ボタン：ノーツの設置間隔を4分音符に変更
<img src = "NotesEditor/image/CHANGE_BAR8.png" width="50"> 「1/8」ボタン：ノーツの設置間隔を8分音符に変更
<img src = "NotesEditor/image/CHANGE_BAR16.png" width="50"> 「1/16」ボタン：ノーツの設置間隔を16分音符に変更
<img src = "NotesEditor/image/CHANGE_BAR32.png" width="50"> 「1/32」ボタン：ノーツの設置間隔を32分音符に変更
<img src = "NotesEditor/image/LOAD.png" width="100"> 「LOAD」ボタン：作成済みの譜面読み込み
<img src = "NotesEditor/image/SAVE.png" width="100"> 「SAVE」ボタン：作成した譜面の保存

#### 操作方法
| アクション | 操作 |
| :--- | :--- |
| ボタン選択，ノーツ設置 | 左クリック |
| ノーツ削除 | 右クリック |
| 画面スクロール | マウスホイール |
| 画面スクロール | 上下矢印キー |
| 画面をウィンドウサイズ分スクロール | PgUp/PgDn |
| 画面を連続でウィンドウサイズ分スクロール | PgUp/PgDn長押し| 
| 拡大・縮小| 左Ctrl + マウスホイール |
| 譜面保存 | 左Ctrl + S |
 
#### ノーツの設置方法
- ショートノーツ：「SHORT」ボタンをクリックし，譜面を置きたい場所でクリック
- ロングノーツ：「LONG」ボタンをクリックし，始点ノーツと終点ノーツを置く
- スライドノーツ：「SLIDE」ボタンをクリックし，4つ以上のノーツを置いてEnterキーを押す

#### 譜面のセーブ・ロード
- 

<div class="page"/>

#### 楽曲情報, 譜面ファイル書式
``` json
// 楽曲情報ファイル書式(json)
{
    "name": "楽曲名",
    "bpm": bpm,     
    "beat":beat,    // 拍子
    "path":"sounds/楽曲名.ogg" // NotesEditor.exeからの相対ファイルパス
}
```

``` json
// 譜面ファイル書式(json)
// 注意：picojsonの仕様上項目名でソートされるため，以下の書式と実際に出力される書式は異なる
{
    "name": "楽曲名",
    "bpm": bpm,
    "beat":beat,
    "path":"sounds/楽曲名.ogg",
    "notes":[
        // ショートノーツ
        {
            "type": 0,       // 0:SHORT 1:LONG 2:SLIDE            
            "lane": lane,       // ノーツが所属するレーン(SHORT・LONG：0～5 SLIDE：0～10)
            "timing": timing,   // 判定タイミング
            "barNum": barNum,   // ノーツが所属する小節番号
            "lineNum": lineNum // ノーツが所属する小節の中でのライン番号：0～31
        },
        // ロングノーツ
        {
            "type": 1,                   
            "lane": lane,       
            "timing": timing,   
            "barNum": barNum,   
            "lineNum": lineNum, 
            "notes":[
                // 始点ノーツ
                {
                    "type": 0,                   
                    "lane": lane,       
                    "timing": timing,   
                    "barNum": barNum,   
                    "lineNum": lineNum 
                },
                // 終点ノーツ
                {
                    "type": 0,                   
                    "lane": lane,       
                    "timing": timing,   
                    "barNum": barNum,   
                    "lineNum": lineNum 
                }
            ]
        },
        // スライドノーツ
        {
            "type": 2,                   
            "lane": lane,       
            "timing": timing,   
            "barNum": barNum,   
            "lineNum": lineNum, 
            "notes":[
                // スライドノーツを構成する全てのノーツ
                {
                    "type": 0,                   
                    "lane": lane,       
                    "timing": timing,   
                    "barNum": barNum,   
                    "lineNum": lineNum
                },
                ...
            ]
        }
    ]
}
```