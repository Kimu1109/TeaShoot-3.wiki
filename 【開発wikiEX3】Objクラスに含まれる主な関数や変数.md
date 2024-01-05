# Objクラスに含まれる主な関数や変数

# 変数(動的)
オブジェクト一つ一つでこれらの変数が存在します。

### `List<object> lib`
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

### `static Obj ResistIndexOf(int num)`
指定されたnumの登録オブジェクトを検索し、そのObjを返します。
```
foreach (var item in resistList)
{
    if (item.num == num)
    {
        return item;
    }
}
return resistList[0];
```

### `FitText(string text)`
テキストを設定します。  
そしてwidth(横幅)とheight(高さ)をテキストに合わせて設定します。
```
this.text = text;
this.height = GetFontSize() * text.Replace("\r\n", "\n").Split(new[] { '\n', '\r' }).Count();
this.width = GetDrawStringWidth(text, -1);
```

### `static Obj Clone(Obj copy)`
copyのオブジェクトの中身をコピーした、Objを返します。  
**これをしないと予期しない動きになる可能性が高いので、`ResistIndexOf`を使うときは、`Clone(ResistIndexOf(数字))`としてください!!**  
```
System.Xml.Serialization.XmlSerializer serializer = new System.Xml.Serialization.XmlSerializer(typeof(Obj));
using (MemoryStream stream = new MemoryStream())
{
    serializer.Serialize(stream, copy);
    stream.Position = 0;

    return (Obj)serializer.Deserialize(stream);
}
```

### `static string ReadAscii(string fileName)`
アプリのあるフォルダ中にある`Ascii`フォルダの中にある`.txt`ファイルを読み込んで、そのテキストを返します。  
`fileName`は`.txt`を除いたファイル名にしてください。  
例:`ThisIsTest.txt` -> `ThisIsTest`
```
using (var sr = new StreamReader(@".\ascii\" + fileName + ".txt"))
{
    return sr.ReadToEnd();
}
```

### `static uint ColorReverse(uint color)`
指定した`color`の反対色を返します。  
例:<font color="red">赤</font>-><font color="cyan">水色</font>
```
int r, g, b;
GetColor2(color, out r, out g, out b);
r = 255 - r;
g = 255 - g;
b = 255 - b;
return GetColor(r, g, b);
```

### `static double Distance(double x1, double y1, double x2, double y2)`
(x1,y1)と(x2,y2)の２つの座標の距離を計算して返します。
```
return Math.Sqrt(Math.Pow(x1 - x2, 2) + Math.Pow(y1 - y2, 2));
```

### `static double DistanceP(Point p1, Point p2)`
p1の座標とp2の座標の2つの座標の距離を計算して返します。
```
return Math.Sqrt(Math.Pow(p1.x - p2.x, 2) + Math.Pow(p1.y - p2.y, 2));
```

### `int IsAllDrawingRange(bool IsFit = false)`
オブジェクトが画面内に入っているかどうかを取得します。  
以下が数字の意味です。  
- 0 画面内に入っている
- 1 Y座標が原因で入っていない
- 2 X座標が原因で入っていない

IsFit[True/False]は画面内に入っていないときは画面内に入れるかどうかです。

### `static string AppPath()`
アプリのファイルパスを返します。
```
return Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location);
```
