# Objクラスってなに? 年収は? 性別は? おいしいの?
Objクラスはゲーム内の「オブジェクト」と呼ばれるものだ。  
以下の画像で緑枠で囲われているのが「オブジェクト」だ。  
<img src="https://github.com/Kimu1109/TeaShoot-3/assets/118643872/828b922c-f9cf-4fdd-a2af-91e46c7ab411" width="30%">  
オブジェクトは一つ一つが独立していて、ほとんどのオブジェクトは **objList** で管理されている。    
**objList**がオブジェクトの削除やオブジェクトの処理、描画を担っている。  
そして **objList**に新しくオブジェクトを入れる場合、 **resistList** という特殊なオブジェクトのリストからコピーしている。  
以下がresistListの編集画面だ。  
<img src="https://github.com/Kimu1109/TeaShoot-3/assets/118643872/dcd0b2a1-5a44-491b-9927-9cfd05530c77" width="30%">  
この **resistList** のおかげでマップエディタにオブジェクトを置くとき、毎回毎回、詳細設定を入力せずに済むのだ!
**resistList** からコピーしているからな!  