# MUCOM88 ADPCMヘッダ 改訂版

解析結果が正しくなかった(実態と異なっていた？)ようでしたので、
現状に合わせて改訂しました。

### ADPCMヘッダとは？

ここではmucompcm.binの先頭にあたる部分です。  
mucompcm.binの先頭の0x400がヘッダ部分となります。  
0x400以降はADPCMデータです。

<table>
<tr>
<th>名前</th><th>サイズ</th><th>オフセット</th><th>オフセット(16進数)</th><th>内容</th></tr>
<tr>
<td>name</td><td>16</td><td>0</td><td>0x0</td><td>ファイル名<br>「+」「.」「(空白)」などの記号使用可能<br>空白は0x20<br>0x00でエントリなし？</td></tr>
<tr>
<td>adrl</td><td>2</td><td>16</td><td>0x10</td><td>不明</td></tr>
<tr>
<td>adrh</td><td>2</td><td>18</td><td>0x12</td><td>PCMファイルサイズのそのまま</td></tr>
<tr>
<td>limit</td><td>2</td><td>20</td><td>0x14</td><td>不明(リミットアドレス? 0x0000で無効?)</td></tr>
<tr>
<td>(不明)</td><td>2</td><td>22</td><td>0x16</td><td>不明 0クリアされていないだけ？<br>0x20 0x20か0x00 0x00</td></tr>
<tr>
<td>(不明)</td><td>2</td><td>24</td><td>0x18</td><td>不明</td></tr>
<tr>
<td>pcmopt</td><td>1</td><td>26</td><td>0x1A</td><td>PCMボリュームモード(詳細不明)</td></tr>
<tr>
<td>(不明)</td><td>1</td><td>27</td><td>0x1B</td><td></td></tr>
<tr>
<td>pcmstart</td><td>2</td><td>28</td><td>0x1C</td><td>開始アドレス *1</td></tr>
<tr>
<td>datasize</td><td>2</td><td>30</td><td>0x1E</td><td>データサイズ(=ファイルサイズの端数切り落とし) *2</td></tr>
<tr>
<td>(end)</td><td>2</td><td>32</td><td>0x20</td><td>ヘッダ終了</td></tr>
</table>

### 説明

* 開始アドレス(*1)  
初期値は0。  
次の開始アドレスは現在のPCMファイルサイズに0x10を足したものを2ビット右にシフトしたもの  
(符号なし整数を4で割るのと同じ)

#### 例:
```c
startadr += (pcmfilesize + 0x10) >> 2;  
```

* データサイズ(*2)

PCMファイルサイズの下位2ビットをリセットしたもの。  

#### 例:
```c
pcmfilesize & 0xfffffffc
```

