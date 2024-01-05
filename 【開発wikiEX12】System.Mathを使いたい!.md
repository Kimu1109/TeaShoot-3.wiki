# System.Mathを使いたい!
> System.Mathとはサイン・コサイン・タンジェント・円周率・累乗など主に数学の計算を行うライブラリです。
## 解決法
```
#r"System.Runtime.dll"
using System;
```
をコードの先端に書く。
## 解説
#rはライブラリを読み込むコマンドで、`System.Math`は`System.Runtime.dll`に含まれているので、読み込ませて、  
`using System;`でSystem.Mathとかを使えるようにする。