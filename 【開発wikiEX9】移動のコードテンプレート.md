# 移動のコードテンプレート
## その1 ザ・シンプル
- move = Nothing
- speedX = -1
- **IsUseCode = True**
- **Code**
```
x += speedX;
```
<img src="https://github.com/Kimu1109/TeaShoot-3/assets/118643872/816bfadd-19bc-449f-9186-4d74bf59c7ca" width="30%">


## その2 プレイヤーに近づく
- move = Nothing
- **IsUseCode = True**
- **Code**
```
RadianToSpeed(TwoPointToRadian(point,player.point));
x += speedX;
y += speedY;
```
<img src="https://github.com/Kimu1109/TeaShoot-3/assets/118643872/159219c6-8645-48db-b000-51a45377ecb9" width="30%">


## その3 プレイヤーと連動
- move = Nothing
- **IsUseCode = True**
- **Code**
```
float playerX = (float)lib[0];
float playerY = (float)lib[1];

x -= player.x - playerX;
y -= player.y - playerY;

lib[0] = player.x;
lib[1] = player.y;
```
- **CodeInit**
```
lib.Add(player.x);
lib.Add(player.y);
```
<img src="https://github.com/Kimu1109/TeaShoot-3/assets/118643872/0dfbb40f-2e6f-4adf-86bf-a243894826cf" width="30%">


## その4 フラグを使って移動する
- move = Nothing
- **IsUseCode = True**
- **Code**
```
int moveFlag = (int)lib[0];
int waitNum = (int)lib[1];

switch(moveFlag) {

//左へ移動
case 0:
    x -= 1;
    if(x < 300) lib[0] = 1;
    break;

//少し待つ
case 1:
    lib[1] = waitNum + 1;
    if(waitNum >= 100) lib[0] = 2;
    break;

//右へ移動
case 2:
    x += 1;
    break;
   
}
```
- **CodeInit**
```
lib.Add(new int());
lib.Add(new int());
```
<img src="https://github.com/Kimu1109/TeaShoot-3/assets/118643872/0105b774-d941-48f5-a860-c4b5adf0bd7a" width="30%">
