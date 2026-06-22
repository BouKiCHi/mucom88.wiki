# `voice.dat` 仕様メモ

この文書は [`mucom_VDatDec.mac`](https://github.com/overgo256/MUCOM88/blob/master/Hidemaru_Macro/mucom_VDatDec.mac) の解析結果を元にした、MUCOM88 系 `voice.dat` の実装ベース仕様メモ。

## 概要

- `voice.dat` は 256 音色固定。
- 1 音色あたり 32 バイト。
- 合計サイズは 8192 バイト。
- 秀丸上では 16 バイトずつ 512 行 + 最終空行で 513 行として扱われる。
- マクロは音色番号 `0` から `255` までを順に読み、1 音色を 2 行分として処理する。

## 全体レイアウト

1 音色 32 バイトの内訳は以下。

| Byte | 内容 | 備考 |
| --- | --- | --- |
| 0 | 音色番号 | `00`-`FF` ただしvoice.datでは無視される？ |
| 1-4 | DT/ML | 4 オペレータ分 |
| 5-8 | TL | 4 オペレータ分 |
| 9-12 | KS/AR | 4 オペレータ分 |
| 13-16 | AM/DR | 4 オペレータ分 |
| 17-20 | SR | 4 オペレータ分 |
| 21-24 | SL/RR | 4 オペレータ分 |
| 25 | FB/AL | 音色全体の設定 |
| 26-31 | 音色名 | 6 バイト固定 |

## オペレータ格納順

ファイル中の 4 バイト並びは見た目の `OP1, OP2, OP3, OP4` ではない。

- 格納順: `OP1, OP3, OP2, OP4`
- 表示順: `OP1, OP2, OP3, OP4`

`mucom_VDatDec.mac` では `#BinOpIdx = [0, 2, 1, 3]` で変換している。

## 各バイトのビット割り当て

### DT/ML

- 上位 3 bit: `DT`
- 下位 5 bit: `ML`

計算式:

```text
DT = (value >> 5) & 0x07
ML = value & 0x1F
```

### TL

- 下位 7 bit: `TL`

計算式:

```text
TL = value & 0x7F
```

### KS/AR

- 上位 2 bit: `KS`
- 下位 5 bit: `AR`

計算式:

```text
KS = (value >> 6) & 0x03
AR = value & 0x1F
```

### AM/DR

- 最上位 1 bit: `AM`
- 下位 5 bit: `DR`

計算式:

```text
AM = (value >> 7) & 0x01
DR = value & 0x1F
```

補足:

- `mucom_VDatDec.mac` のテキスト形式変換では `AM` は出力されない。
- テキスト形式からバイナリへ戻す処理でも `AM` は常に `0` として扱われる。

### SR

- 下位 5 bit: `SR`

計算式:

```text
SR = value & 0x1F
```

### SL/RR

- 上位 4 bit: `SL`
- 下位 4 bit: `RR`

計算式:

```text
SL = (value >> 4) & 0x0F
RR = value & 0x0F
```

### FB/AL

- 上位 3 bit: `FB`
- 下位 3 bit: `AL`

計算式:

```text
FB = (value >> 3) & 0x07
AL = value & 0x07
```

## テキスト形式との対応

マクロが出力するテキスト形式は以下の並び。

```text
  @N:{
    FB, AL
    AR, DR, SR, RR, SL, TL, KS, ML, DT
    AR, DR, SR, RR, SL, TL, KS, ML, DT
    AR, DR, SR, RR, SL, TL, KS, ML, DT
    AR, DR, SR, RR, SL, TL, KS, ML, DT, "NAME"}
```

補足:

- 1 行目は音色全体の `FB, AL`。
- 2 行目以降は `OP1` から `OP4`。
- 音色名は最終行末尾に付き、最大 6 文字。

## 音色名

- 6 バイト固定。
- `0x00` は未使用文字として無視。
- ASCII `0x20-0x7E` と半角カナ `0xA1-0xDF` を有効文字として扱う。
- それ以外の値は名前表示時に捨てられる。
- テキスト形式から戻す場合、2 バイト文字は不正扱い。

## 実装上の注意

- 全パラメータ合計が 0 の音色は、マクロ上では空データ扱いされることがある。
- `voice.dat` のバイト列自体には空データ用の特別なフラグはなく、判定は展開側ロジックによる。
- `Byte0` に音色番号を持っているため、各レコードは配列の位置だけでなく内容にも番号を埋め込んでいる。

## 根拠

主な根拠箇所:

- 513 行チェック: [`mucom_VDatDec.mac` 168 行付近](https://github.com/overgo256/MUCOM88/blob/master/Hidemaru_Macro/mucom_VDatDec.mac#L168)
- 1 音色 = 2 行 = 32 バイト: [`mucom_VDatDec.mac` 610 行付近](https://github.com/overgo256/MUCOM88/blob/master/Hidemaru_Macro/mucom_VDatDec.mac#L610)
- 音色名の位置: [`mucom_VDatDec.mac` 621 行付近](https://github.com/overgo256/MUCOM88/blob/master/Hidemaru_Macro/mucom_VDatDec.mac#L621)
- ビット分解: [`mucom_VDatDec.mac` 703 行付近](https://github.com/overgo256/MUCOM88/blob/master/Hidemaru_Macro/mucom_VDatDec.mac#L703)
- テキスト形式からの再構築: [`mucom_VDatDec.mac` 1276 行付近](https://github.com/overgo256/MUCOM88/blob/master/Hidemaru_Macro/mucom_VDatDec.mac#L1276)
