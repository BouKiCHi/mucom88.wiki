# MUCOM88 Windows で使用可能なタグ

## `#driver`
ver0.53から、#driverタグによるドライバの選択が可能になっています。
#driverタグに続いてドライバ名を記述することで、MMLのコンパイル及び演奏に特定のドライバを使用することができます。

- `#driver` mucom88		-> MUCOM88 1.7(デフォルト)
- `#driver` mucom88E	-> MUCOM88 1.5
- `#driver` mucom88EM	-> MUCOM88em
- `#driver` mucomDotNET	-> mucomDotNETによるコンパイルと演奏

## `#invert`
MML上で指定された'<'、'>'(オクターブの-+)及び、'('、')'(音量の-+)の動作を反転させることが可能です。(ver0.53以降)
`#invert`タグに続いてonを記述することで、-+方向を反転させることが可能です。
