
# 初期設定

ファイル→オプション後下記の通り

- 開発タブ表示
<img src="https://user-images.githubusercontent.com/3638785/86391914-842fc300-bcd5-11ea-894d-6cf923bf1d1f.PNG" width=50%>

- 現在開いているエクセルファイルのパス表示  
<img src="https://user-images.githubusercontent.com/3638785/83969724-7cfeda80-a90c-11ea-9187-549805ba2fbf.JPG" width=50%>  

- 読み取り専用切り替えボタン表示  
<img src="https://user-images.githubusercontent.com/3638785/83969725-7d977100-a90c-11ea-8c86-a1c91ab5159e.JPG" width=50%>  


- 設定後
<img src="https://user-images.githubusercontent.com/3638785/83969965-df0c0f80-a90d-11ea-93bf-e96d1ff52869.JPG" width=50%>  

# 同名ファイル起動
1. Excel.exe のショートカット作成
2. プロパティからリンク先に /x 追記  
   例："C:\Program Files (x86)\Microsoft Office\root\Office16\EXCEL.EXE" /x
3. C:\Users\ユーザー名\AppData\Roaming\Microsoft\Windows\SendTo に配置
4. 開きたい Excel を右クリック → 送る →Excel ショートカットを選択


# VBA設定
- ツールバーで右クリック
<img src="https://user-images.githubusercontent.com/3638785/86465074-d4596480-bd6b-11ea-96c5-26d6d921f1e7.PNG" width=50%>  

- 編集をチェックすることで、コメントブロック/非コメントブロック表示  
<img src="https://user-images.githubusercontent.com/3638785/86465270-48940800-bd6c-11ea-9655-6a90d2226df4.PNG" width=50%>  

- ツール→オプションから自動構文チェックのチェックを外す  
<img src="https://user-images.githubusercontent.com/3638785/86464905-804e8000-bd6b-11ea-823e-66786a7cefb6.PNG" width=50%>  


# アドイン
①C:\Users\ユーザー名\AppData\Roaming\Microsoft\AddInsに[アドインファイル](https://github.com/little-hoge/Tool/blob/master/addin/%E6%B1%8E%E7%94%A8.xlam)を配置する。
  
②開発>EXCELアドオン>汎用にチェックをつけてOKを押下する。
<img src="https://user-images.githubusercontent.com/3638785/91713575-000a9680-ebc5-11ea-806b-b064ac2842c2.PNG" width=50%>

③動作テスト：F1で全シート先頭表示