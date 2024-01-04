# オブジェクトを自作するには?
## 前提
- C#スクリプトの技術を持っている
> 独自の動きや攻撃を入れたい方のみ

## 1.オブジェクトを新規作成
PropertyScreenの登録オブジェクトリストで右クリックして **追加(Ctrl+Shift+A)** で新しいオブジェクトを作ることができます。

## 2.詳細設定の編集
追加したオブジェクトをダブルクリックすると、そのオブジェクトの詳細設定を表示することができます。
![スクリーンショット 2024-01-04 164132](https://github.com/Kimu1109/TeaShoot-3/assets/118643872/c7f5e176-d0cb-4af7-a452-af968d95a0ba)
#### 以下の手順は絶対に必要な手順です。
1. hpを1以上の数字に設定します。(0以下だと、死んだ判定で削除されます。)
2. scoreを好きな数字を設定します。(やっぱりスコアはほしい)
3. typeをEnemy(普通の敵)またはEnemyBall(敵の弾)にする。  
> 他の移動や攻撃についての詳細は以下のwikiを参考に  
> - [moveプロパティの詳細](https://github.com/Kimu1109/TeaShoot-3/wiki/%E3%80%90%E9%96%8B%E7%99%BAwikiEX5%E3%80%91move%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E3%81%AE%E8%A9%B3%E7%B4%B0)  
> - [attackプロパティの詳細](https://github.com/Kimu1109/TeaShoot-3/wiki/%E3%80%90%E9%96%8B%E7%99%BAwikiEX6%E3%80%91attack%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E3%81%AE%E8%A9%B3%E7%B4%B0)  
#### 独自の動きを入れたい方はこちらの手順です。
1. moveにNothingを選択する。
2. IsUseCodeにTrueを選択する。
細かいプロパティなどについては以下のwikiを参考に  
> - [Objクラスってなに? 年収は? 性別は? おいしいの?](https://github.com/Kimu1109/TeaShoot-3/wiki/%E3%80%90%E9%96%8B%E7%99%BAwikiEX4%E3%80%91Obj%E3%82%AF%E3%83%A9%E3%82%B9%E3%81%A3%E3%81%A6%E3%81%AA%E3%81%AB%3F-%E5%B9%B4%E5%8F%8E%E3%81%AF%3F-%E6%80%A7%E5%88%A5%E3%81%AF%3F-%E3%81%8A%E3%81%84%E3%81%97%E3%81%84%E3%81%AE%3F)  
> - [Objクラスに含まれる主な関数や変数](https://github.com/Kimu1109/TeaShoot-3/wiki/%E3%80%90%E9%96%8B%E7%99%BAwikiEX3%E3%80%91Obj%E3%82%AF%E3%83%A9%E3%82%B9%E3%81%AB%E5%90%AB%E3%81%BE%E3%82%8C%E3%82%8B%E4%B8%BB%E3%81%AA%E9%96%A2%E6%95%B0%E3%82%84%E5%A4%89%E6%95%B0)  
> - [オブジェクトの詳細設定の解説](https://github.com/Kimu1109/TeaShoot-3/wiki/%E3%80%90%E9%96%8B%E7%99%BAwikiEX2%E3%80%91%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A8%AD%E5%AE%9A%E3%81%AE%E8%A7%A3%E8%AA%AC)  
> - [攻撃のコードテンプレート](https://github.com/Kimu1109/TeaShoot-3/wiki/%E3%80%90%E9%96%8B%E7%99%BAwikiEX8%E3%80%91%E6%94%BB%E6%92%83%E3%81%AE%E3%82%B3%E3%83%BC%E3%83%89%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88)  
> - [移動のコードテンプレート](https://github.com/Kimu1109/TeaShoot-3/wiki/%E3%80%90%E9%96%8B%E7%99%BAwikiEX9%E3%80%91%E7%A7%BB%E5%8B%95%E3%81%AE%E3%82%B3%E3%83%BC%E3%83%89%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88)  
#### 攻撃に独自の動きを入れたい方はこちらの手順です。
[攻撃(attack)について](https://github.com/Kimu1109/TeaShoot-3/wiki/%E3%80%90%E9%96%8B%E7%99%BAwikiEX7%E3%80%91%E6%94%BB%E6%92%83(attack)%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
