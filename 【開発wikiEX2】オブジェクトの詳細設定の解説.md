# オブジェクトの詳細設定の解説
これらの詳細設定は自由に読み取り及び書き込みをすることができます。
なので、自作キャラクターで自由に使ってください。
### int num
オブジェクトの識別番号です。  
他の登録オブジェクトとかぶるものを設定すると予期せぬ動きになる可能性があります。
### ObjType type
オブジェクトの基本的な性質を設定します。
| 名称 | 詳細 |
| ---- | ---- |
| All | テスト用のものです。基本的に使いません。 |
| Player | プレイヤーを表しています。基本的に使いません。 |
| Ball | プレイヤーの弾を表しています。基本的に使いません。 |
| Enemy | 敵を表しています。プレイヤーに当たると毎フレーム、プレイヤーのHPを1減らし続けます。 |
| EnemyBall | 敵の弾を表しています。プレイヤーに当たると、プレイヤーのHPをdamegeの分を減らしオブジェクトを削除します。 |
| Shake | シャケを表しています。基本的に使いません。 |
### MoveType move
オブジェクトの基本的な移動の設定をします。
| 名称 | 詳細 |
| ---- | ---- |
| Nothing | その名の通り、基本的に移動しません。|
| Speed | 毎フレーム、xをspeedX分増やし、yもspeedY分増やします。 |
| Angle | 毎フレーム、xとyをAngleの分増やします。Angleはラジアンです。|
| ShakeAndNear | 徐々にプレイヤーに近づきながらも、常に少し震えています。これは`ｶﾞｸｶﾞｸﾌﾞﾙﾌﾞﾙ(((ﾟДﾟ；))))`で使用されています。 |
| LittleNear | プレイヤーに近づきながら、プレイヤーとの距離が70より小さくなると、moveがspeedになります。これは旦≡≡≡===---乀(ﾟωﾟ=)ｼｭｯ!の出す弾で使用されています。 |
| Bound | 画面上部や下部にあたると反射します。 |
| Bound0 | 画面左側で反射します。 |
| LittleNearAndGoAwayFromBall | LittleNearの機能に追加してプレイヤーの弾を避けます。 |
| BoundSuper | 常に下に0.02のスピードが追加されています。画面端に来るとスピードを0.8倍にして反射します。SuperBoundNumの回数分、反射すると、スピードを1.6倍にして反射します。 |
| Gravity | 常に下に0.03のスピードが追加されています。 |
| PlayerBall | プレイヤーの弾の処理系統です。 |
| Shake | シャケの処理系統です。 |
| BoundX | 画面の右端や左端で反射し、RemoveBoundCountMaxの回数分、反射すると、moveをspeedにします。 |
| GoAwayFromBall | 常にxを2ずつ減らします。そして、プレイヤーの弾を避けます。 |
| これ以外はまだ実装されていない |  |
### AttackType attack
基本的な攻撃を設定します。
| 名称 | 詳細 |
| ---- | ---- |
| Normal | 80フレームずつにnumがshotNumの登録オブジェクトを追加します。|
| Boss1 | ボス1の処理系統です。 |
| Boss1_Fishing_Rod | 竿のオブジェクトの処理系統です。 |
| これ以外はまだ実装されていない |  |
### InitType init
オブジェクトの初期化の処理を設定します。
| 名称 | 詳細 |
| ---- | ---- |
| Nothing | なし |
| X640_YAuto | X座標を640にして、Y座標を自動設定します。 |
| X0_YAuto | X座標を0にして、Y座標を自動設定します。 |
| Y0_XAuto | y座標を0にして、x座標を自動設定します。 |
| Y480_XAuto | y座標を480にして、x座標を自動設定します。 |
### int hp
オブジェクトのhpを設定します。
### int shotNum
attackで出す弾のオブジェクトのnumを設定します。
### int score
プレイヤーが倒したときのスコアを設定します。
### bool IsBoss
HPバーを出すかどうか
### int damage
tyepがEnemyBallでプレイヤーが触れたときのダメージを設定します。
### string Code
基礎処理のプログラムコードです。
### string CodeInit
初期化するときに実行されるプログラムコードです。
### string CodeRemove
削除されるときに実行されるプログラムコードです。
### bool IsUseCode
このCodeを処理するかどうか
### int RemoveBoundCountMax
moveのBoundXの設定
### int SuperBoundNum
moveのBoundSuperの設定
### int residue
プレイヤーの残機を設定します。
### bool ShakeEnabled
シャケパワーが有効かどうか
### float x
x座標
### float y
y座標
### float width
横幅です。変更しても反映されません。
### float height
縦幅です。変更しても反映されません。
### float speedX
主にx軸方向のスピードを設定します。
### float speedY
主にy軸方向のスピードを設定します。
### double angle
ラジアン
### string text
表示するテキスト、複数行のAAにしたい場合は、登録オブジェクトリストの右クリックのテキストを設定で複数行を設定できます。
### Color Color
表示するテキストの色を設定します。
### Point point
(x,y)の座標の情報が含まれるpointというものを返します。
> ## Pointクラスの詳細
> ### double x
> 座標X
> ### double y
> 座標Y