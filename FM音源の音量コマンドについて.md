## 音量について
MMLリファレンスと実装に違いがありました。

### 音量の有効範囲
FM音源の場合の、絶対音量コマンドではv-4からv15までが有効です。
相対音量コマンドも同じです。
音量の値は8bitとして扱われているようです。

### 音量コマンドの具体的な動作

* v-4までは小さくなり、以降はv-4と同じ音量になります。
* v15まで大きくなります。v16は以降はv-4と同じ音量になります。
* v255などは内部上8bitの値としてv-1と同じとして扱われます。

### 検証対象
mucom88win 2023/12/15 ver0.56
https://github.com/onitama/mucom88

### 検証した人
MUCOM™
https://twitter.com/mucom88

ぼうきち
https://twitter.com/boukichi_numloc

### 絶対音量コマンド検証MML
```
A t120 @36 o4 l8 

; v-4までは小さくなる、以降はv-4と同じ
A v0 c
A v-1 c
A v-2 c
A v-3 c
A v-4 c
A v-5 c
A v-6 c
A v-7 c
A v-8 c
```

```
A t120 @36 o4 l8 

; v15まで大きくなる v16は以降はv-4と同じ
A v14 c
A v15 c
A v16 c
A v17 c
A v18 c
A v19 c
A v20 c
A v-4 c
```


```
A t120 @36 o4 l8 

; v255は符号付8bitでの-1と同じ扱い
A v255 c
A v-1 c

; -2と同じ
A v254 c
A v-2 c

; -3と同じ
A v253 c
A v-3 c

; -4と同じ
A v252 c
A v-4 c

; v-4と同じ音量
A v251 c
A v-5 c
```

### 相対音量コマンド検証MML
```
A t120 @36 o4 l8 

A v0 c 
; -1から-4まで
A ( c ( c ( c ( c
; -5から-8まで、ここは-4と同じ
A ( c ( c ( c ( c
```

```
A t120 @36 o4 l8 

A v14 c 
; 15から18まで
A ) c ) c ) c ) c
```

```
A t120 @36 o4 l8 

; v15になるときが最大になる
A v17 c 
; 16,15,14,13
A ( c ( c ( c ( c
```

