# mucom88if
プラグイン用インターフェース

## VM

<table>
<tr>
<th>名前</th><th>番号</th><th>内容</th><th>説明</th></tr>
<tr>
<td>MUCOM88IF_MUCOMVM_CMD_NONE</td><td>0</td><td></td><td></td></tr>
<tr>
<td>MUCOM88IF_MUCOMVM_CMD_FMWRITE</td><td>1</td><td>FMレジスタに書き込み</td><td>prm1=reg, prm2=data</td></tr>
<tr>
<td>MUCOM88IF_MUCOMVM_CMD_FMREAD</td><td>2</td><td>FMレジスタのテーブルを取得</td><td></td></tr>
<tr>
<td>MUCOM88IF_MUCOMVM_CMD_GETCHDATA</td><td>3</td><td>chの演奏データを取得</td><td>prm1=ch, prm3=PCHDATA出力先</td></tr>
<tr>
<td>MUCOM88IF_MUCOMVM_CMD_CHDATA</td><td>4</td><td>chの演奏データを取得</td><td></td></tr>
<tr>
<td>MUCOM88IF_MUCOMVM_CMD_TAGDATA</td><td>5</td><td>TAGデータを取得</td><td>prm3=タグ名, prm4=出力先(max255chr)</td></tr>
<tr>
<td>MUCOM88IF_MUCOMVM_CMD_VOICEUPDATE</td><td>6</td><td>音色データを更新</td><td>prm1=音色No. , prm3=MUCOM88_VOICEFORMATポインタ</td></tr>
<tr>
<td>MUCOM88IF_MUCOMVM_CMD_VOICESAVE</td><td>7</td><td>音色データファイルを保存</td><td>パラメーターなし</td></tr>
<tr>
<td>MUCOM88IF_MUCOMVM_CMD_GETVOICENUM</td><td>8</td><td>音色番号を取得</td><td>(返値はテーブルの要素数) , prm3=番号出力先(int*)</td></tr>
<tr>
<td>MUCOM88IF_MUCOMVM_CMD_GETVOICEDATA</td><td>9</td><td>音色データを取得</td><td>prm3,prm4=MUCOM88_VOICEFORMATポインタ出力用のポインタ (prm3はオリジナル、prm4は編集中の音色)</td></tr>
<tr>
<td>MUCOM88IF_MUCOMVM_CMD_GETVOICENAME</td><td>10</td><td>音色ファイル名を取得</td><td>音色ファイル名を取得 prm3=char *ポインタ出力用のポインタ</td></tr>
<tr>
<td>MUCOM88IF_MUCOMVM_CMD_GETVMMEMMAP</td><td>11</td><td>VMのZ80メモリマップを取得</td><td>VMののZ80メモリマップを取得 prm3=char *ポインタ出力用のポインタ</td></tr>
</table>


