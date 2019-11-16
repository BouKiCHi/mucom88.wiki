# MUCOM88 MUBファイル 
### ヘッダフォーマット

<table>
<tr>
<th>型</th><th>名前</th><th>サイズ</th><th>オフセット</th><th>オフセット(16進数)</th><th>内容</th><th>備考</th></tr>
<tr>
<td>char</td><td>magic</td><td>4</td><td>0</td><td>0x0</td><td>Magic number</td><td>&#39;MUC8’ = Ver1<br>&#39;MUB8’ = Ver2</td></tr>
<tr>
<td>int</td><td>dataoffset</td><td>4</td><td>4</td><td>0x4</td><td>DATA offset</td><td></td></tr>
<tr>
<td>int</td><td>datasize</td><td>4</td><td>8</td><td>0x8</td><td>DATA size</td><td></td></tr>
<tr>
<td>int</td><td>tagdata</td><td>4</td><td>12</td><td>0xC</td><td>TAG data file offset (0=none)</td><td></td></tr>
<tr>
<td>int</td><td>tagsize</td><td>4</td><td>16</td><td>0x10</td><td>TAG data size</td><td></td></tr>
<tr>
<td>int</td><td>pcmdata</td><td>4</td><td>20</td><td>0x14</td><td>PCM data offset (0=none)</td><td></td></tr>
<tr>
<td>int</td><td>pcmsize</td><td>4</td><td>24</td><td>0x18</td><td>PCM data size</td><td></td></tr>
<tr>
<td>short</td><td>jumpcount</td><td>2</td><td>28</td><td>0x1C</td><td>Jump count (for skip)</td><td></td></tr>
<tr>
<td>short</td><td>jumpline</td><td>2</td><td>30</td><td>0x1E</td><td>Jump line number (for skip)</td><td></td></tr>
<tr>
<td>short</td><td>ext_flags</td><td>2</td><td>32</td><td>0x20</td><td>Option flags ( MUCOM_FLAG_* )</td><td>以降 Ver2.0ヘッダ</td></tr>
<tr>
<td>char</td><td>ext_system</td><td>1</td><td>34</td><td>0x22</td><td>Build system ( MUCOM_SYSTEM_* )</td><td></td></tr>
<tr>
<td>char</td><td>ext_target</td><td>1</td><td>35</td><td>0x23</td><td>Playback target ( MUCOM_TARGET_* )</td><td></td></tr>
<tr>
<td>short</td><td>ext_channel_num</td><td>2</td><td>36</td><td>0x24</td><td>Max channel table num</td><td></td></tr>
<tr>
<td>short</td><td>ext_fmvoice_num</td><td>2</td><td>38</td><td>0x26</td><td>Internal FM voice table num</td><td></td></tr>
<tr>
<td>int</td><td>ext_player</td><td>4</td><td>40</td><td>0x28</td><td>External player option</td><td></td></tr>
<tr>
<td>int</td><td>pad1</td><td>4</td><td>44</td><td>0x2C</td><td>Not use (reserved)</td><td></td></tr>
<tr>
<td>unsigned char</td><td>ext_fmvoice</td><td>256</td><td>48</td><td>0x30</td><td>FM voice no.(orginal) table</td><td>MUCOM_FMVOICE_MAX</td></tr>
<tr>
<td>(end)</td><td></td><td>0</td><td>304</td><td>0x130</td><td>End of header</td><td></td></tr>
</table>