# 攻撃のコードテンプレート
> 現在テンプレートを募集中です、
***
## その1 ザ・シンプル
### 撃つオブジェクトの詳細設定
- text = `＼(^o^)／`
- num = 34
- move = speed
- speedX = -1
- hp = 10
- score = 200
- attack = Nothing
- **isUseCode = true**  

**Code**  
```
shotInterval++;
if(shotInterval > 20) {
shotInterval = 0;
var o = Clone(ResistIndexOf(35));
o.x = x;
o.y = y;
o.speedX = -2;
o.move = MoveType.Speed;
objList.Add(o);
}
```
### 撃たれるオブジェクトの詳細設定
- text = `ｵﾜﾀ`
- num = 35
- move = Nothing
- hp = 1
- score = 50
- attack = Nothing
- **init = Nothing**

### gifアニメーション
<img src="https://github.com/Kimu1109/TeaShoot-3/assets/118643872/c4a03b81-a529-4b8e-8cee-e3cceaf8723e" width="33%">

### 説明
すごく簡素な動きですが、すべての原点でもあります。  
これをいじくれば大抵のことに対応できます。  
***