### オブジェクト操作  
```C#
using UnityEngine;
using UnityEngine.UI;

// オブジェクト定義
private GameObject GameObject;
private Text TextObj;

// オブジェクト設定
GameObject = GameObject.Find("オブジェクト名");
TextObj = GameObject.Find("オブジェクト名").GetComponent<Text>();

// 更新
TextObj.text = "hogehoge";
```

### 釦押下イベント追加
```C#
using UnityEngine;
using UnityEngine.UI;

// オブジェクト定義
private Button ButtonObj;

// 釦押下時動作設定
ButtonObj = GameObject.Find("オブジェクト名").GetComponent<Button>();
ButtonObj.onClick.AddListener(関数名);
```

### Photon(部屋情報、プレイヤー情報取得)
```C#
using Photon.Realtime;

// 部屋情報、プレイヤー情報
 Room myroom = PhotonNetwork.CurrentRoom;
 Player player = PhotonNetwork.LocalPlayer;
```

### ニフクラ(ユーザー名取得)  
```C#
using NCMB;

// ユーザー名
NCMBUser.CurrentUser.UserName;
```

### 時限処理
```C#
using UnityEngine;

// 2秒後に実行
Invoke("関数名", 2)

// 1秒後に実行、更に2秒ごとに実行
InvokeRepeating("関数名", 1,2);

// ～秒ごとの実行を止める
CancelInvoke()
```

### コルーチン
```C#
using UnityEngine;

// コルーチン定義
IEnumerator 関数名()
{
    // 当たり判定を消し、半透明にする
    gameObject.layer = LayerMask.NameToLayer("Player_Invincible");
    PlayerSprite.material.color = new Color(1, 1, 1, 0.5f);
    yield return new WaitForSeconds(秒数);

    // 通常に戻す
    gameObject.layer = LayerMask.NameToLayer("Player");
    PlayerSprite.material.color = new Color(1, 1, 1, 1);
}

// コルーチン呼び出し
StartCoroutine("関数名");

// コルーチン停止
StopAllCoroutines();}
```

### リソースからプレハブ読み込み
```C#
using UnityEngine;

// ランキング用プレハブ読み込み
GameObject obj = (GameObject)Resources.Load("Prefab/プレハブファイル名");
// インスタンスを生成
Instantiate(obj, Vector3.zero, m_GameObject.identity);
```

### オブジェクト作成後、コンポーネント追加
```C#
using UnityEngine;

// ゲームオブジェクト生成
GameObject obj = new GameObject("オブジェクト名");
obj.AddComponent<コンポーネント名>();

// ランキング用オブジェクト引き継ぎ
DontDestroyOnLoad(obj);
```

### public時の記載
```C#
// ✕
public int hoge;
// ○
public int hoge { get; private set; }
```

#### テキストボックス入力の参照  
```C#
using UnityEngine.UI;

InputField InputChatField;
Text InputChatFieldText;

// オブジェクト設定
InputChatField = GameObject.Find("InputChatField").GetComponent<InputField>();
InputChatFieldText = GameObject.Find("InputChatField").GetComponent<Text>();

// ✕ InputChatFieldコンテンツタイプによって変わる場合がある(パスの場合＊＊＊表示)
InputChatFieldText.test = "";
// ○
InputChatField.test = "";
```

#### 複数オブジェクト取得  
```C#
// "タグ名"のオブジェクトをすべて取得(順不同)
GameObject[] obj = GameObject.FindGameObjectsWithTag("タグ名");

// 子オブジェクト取得
        var obj = GameObject.Find("オブジェクト名").transform;

       foreach (Transform childTransform in obj) {
           // 小オブジェクト分ループ
       }
```
