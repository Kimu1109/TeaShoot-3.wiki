# Objクラスに含まれる主な関数や変数

# 変数(動的)
オブジェクト一つ一つでこれらの変数が存在します。

### `List<dynamic> lib`
自由に使える変数です。  
自由に使ってください。

### `IsRemove`
オブジェクトが削除されるときに削除するかどうかを設定します。  
もしIsRemove=Trueならばそのオブジェクトは削除されます。

# 変数(静的[static])
これらの変数をいじると、全体に反映されます。
### `Obj player`
プレイヤーのオブジェクトです。

### `Random rnd = new Random();`
乱数の生成を行います。

### `List<Obj> objList;`
すべてのオブジェクトのリスト。

### `List<Obj> removeList;`
objListから削除するオブジェクトをここに格納します。(いわゆるゴミ箱的な)
削除するときには、CodeRemoveが実行されます。

### `List<Obj> resistList;`
登録オブジェクトが格納されているリストです。

# 関数
### `double ToRadian(int angle)`
角度(アングル)からラジアンに変換します。  
`return angle * Math.PI / 180f;`

### `int ToAngle(double radian)`
ラジアンから角度(アングル)に変換します。  
`return (int)(radian * 180 / Math.PI);`

### `double DistanceFromPlayer()`
プレイヤーからの距離を取得します。  
`return Math.Sqrt(Math.Pow(x - player.x, 2) + Math.Pow(y - player.y, 2));`

### `List<Obj> SearchFromNum(int num)`
objListからnumと等しいオブジェクトを検索し、条件にあったオブジェクトをリストにして返します。
```
var l = new List<Obj>();
foreach(var o in objList)
    if (o.num == num) l.Add(o);
return l;
```

### `double DistanceFromObj(Obj o)`
指定されたオブジェクトからの距離を取得します。
`return Math.Sqrt(Math.Pow(o.x - player.x, 2) + Math.Pow(o.y - player.y, 2));`

### `double TwoPointToRadian(Point p1, Point p2)`
指定した二点の角度を取得します。
`return Math.Atan2(p2.y - p1.y, p2.x - p1.x);`  
![devex2-1](https://github.com/Kimu1109/TeaShoot-3/assets/118643872/af387a15-4890-4284-82b9-3f93c2dd8cd6)

### `void RadianToSpeed(double radian)`
ラジアンからスピードを設定します。
```
this.speedX = (float)Math.Cos(radian);
this.speedY = (float)Math.Sin(radian);
```
![devex2-2](https://github.com/Kimu1109/TeaShoot-3/assets/118643872/2c36a1d6-e012-401a-adc2-aceb99c2fb1b)