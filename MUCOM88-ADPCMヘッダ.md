# MUCOM88 ADPCMヘッダ

<table>
<tr>
<th>名前</th><th>サイズ</th><th>オフセット</th><th>オフセット(16進数)</th><th>内容</th></tr>
<tr>
<td>name</td><td>16</td><td>0</td><td>0x0</td><td>ファイル名<br>「+」「.」「(空白)」などの記号使用可能<br>空白は0x20<br>0x00でエントリなし？</td></tr>
<tr>
<td>adrl</td><td>2</td><td>16</td><td>0x10</td><td>スタートアドレス/4</td></tr>
<tr>
<td>adrh</td><td>2</td><td>18</td><td>0x12</td><td>ストップアドレス/4</td></tr>
<tr>
<td>limit</td><td>2</td><td>20</td><td>0x14</td><td>リミットアドレス 0x0000で無効</td></tr>
<tr>
<td>(不明)</td><td>2</td><td>22</td><td>0x16</td><td>不明 0クリアされていないだけ？<br>0x20 0x20か0x00 0x00</td></tr>
<tr>
<td>(不明)</td><td>2</td><td>24</td><td>0x18</td><td>不明</td></tr>
<tr>
<td>pcmopt</td><td>1</td><td>26</td><td>0x1A</td><td>PCMボリュームモード(詳細不明)</td></tr>
<tr>
<td>(不明)</td><td>1</td><td>27</td><td>0x1B</td><td></td></tr>
<tr>
<td>pcmstart</td><td>2</td><td>28</td><td>0x1C</td><td>開始アドレス<br>((データ位置-ヘッダサイズ0x400)/4) </td></tr>
<tr>
<td>whl</td><td>2</td><td>30</td><td>0x1E</td><td>データサイズ (=adrh-adrl)</td></tr>
<tr>
<td>(end)</td><td>2</td><td>32</td><td>0x20</td><td>ヘッダ終了</td></tr>
</table>
