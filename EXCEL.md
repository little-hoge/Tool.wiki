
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

# VBA設定
- ツールバーで右クリック
<img src="https://user-images.githubusercontent.com/3638785/86465074-d4596480-bd6b-11ea-96c5-26d6d921f1e7.PNG" width=50%>  

- 編集をチェックすることで、コメントブロック/非コメントブロック表示  
<img src="https://user-images.githubusercontent.com/3638785/86465270-48940800-bd6c-11ea-9655-6a90d2226df4.PNG" width=50%>  

- ツール→オプションから自動構文チェックのチェックを外す  
<img src="https://user-images.githubusercontent.com/3638785/86464905-804e8000-bd6b-11ea-823e-66786a7cefb6.PNG" width=50%>  


# マクロ追加(全シート先頭表示の場合)

①開発タブのVisial Basicを押下する  
<img src="https://user-images.githubusercontent.com/3638785/86393933-aecf4b00-bcd8-11ea-8a16-dca099e91a7a.PNG" width=50%>

②[全シート先頭表示](https://github.com/little-hoge/Tool/blob/master/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB/%E5%85%A8%E3%82%B7%E3%83%BC%E3%83%88%E5%85%88%E9%A0%AD%E8%A1%A8%E7%A4%BA.bas)をドラックアンドドロップで追加する  
※一部[ThisWorkbook](https://github.com/little-hoge/Tool/blob/master/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB/ThisWorkbook.cls)の反映必要   
<img src="https://user-images.githubusercontent.com/3638785/86393938-b0007800-bcd8-11ea-9626-499157c9a060.PNG" width=50%>

③.xlsm形式のファイルに保存後、Excelオプションクイックアクセスツールバーに追加  
<img src="https://user-images.githubusercontent.com/3638785/86394654-de328780-bcd9-11ea-84bb-947ad2fce5ea.JPG" width=50%>


# アドイン
①C:\Users\ユーザー名\AppData\Roaming\Microsoft\AddInsに[アドインファイル](https://github.com/little-hoge/Tool/blob/master/addin/%E6%B1%8E%E7%94%A8.xlam)を配置する。
  
②開発>EXCELアドオン>汎用にチェックをつけてOKを押下する。
<img src="https://user-images.githubusercontent.com/3638785/91713575-000a9680-ebc5-11ea-806b-b064ac2842c2.PNG" width=50%>

③F1で全シート先頭表示、Ctrl+F1でハイライト表示