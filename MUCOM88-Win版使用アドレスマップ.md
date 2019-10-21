
## Win版使用アドレスマップ

<table>
<tr>
<th>アドレス</th><th>サイズ</th><th>内容</th><th>場所</th></tr>
<tr>
<td>$0001</td><td></td><td>BASICリスト(MML保存先)</td><td>CMucom::StoreBasicSource</td></tr>
<tr>
<td>$1000 - $4000</td><td></td><td>BASIC ROMダミー書き換え(C9)</td><td>CMucom::Reset</td></tr>
<tr>
<td>$8C90</td><td></td><td>JCLOCKの値を取得</td><td>CMucom::Compile</td></tr>
<tr>
<td>$8C92</td><td></td><td>JPLINEの値を取得</td><td>CMucom::Compile</td></tr>
<tr>
<td>$8C50</td><td></td><td>voiceid取得</td><td>CMucom::Compile</td></tr>
<tr>
<td>$8C10</td><td></td><td>tcnt取得</td><td>CMucom::Compile</td></tr>
<tr>
<td>$8C12</td><td></td><td>lcnt取得</td><td>CMucom::Compile</td></tr>
<tr>
<td>$D000</td><td>$400</td><td>PCMヘッダ</td><td>mucomvm::LoadPcmFromMem</td></tr>
<tr>
<td>$B000</td><td></td><td>MSTARTを呼び出し</td><td>CMucom::PlayMemory</td></tr>
<tr>
<td>$B000</td><td>$40</td><td>musicダミールーチン</td><td>CMucom::Reset</td></tr>
<tr>
<td>$B00C</td><td></td><td>$B00Cを呼び出し。ワーク取得？<br>ESC_PRC?</td><td>CMucom::Reset</td></tr>
<tr>
<td>$B036</td><td>$5</td><td>ワーク設定用ルーチンに書き換え内容=LD IX,$C9BF</td><td>CMucom::Reset</td></tr>
<tr>
<td>$E300</td><td></td><td>PCMテーブル</td><td>mucomvm::LoadPcmFromMem</td></tr>
<tr>
<td>$EEA8</td><td></td><td>POLLコマンドアドレス</td><td>CMucom::Compile</td></tr>
<tr>
<td>$F000</td><td>$20?</td><td>呼び出しなどの一時スペース</td><td>mucomvm::CallAndHalt_x000b_<br> mucomvm::CallAndHalt2 <br>など </td></tr>
<tr>
<td>$F308</td><td></td><td>INT3ベクタ</td><td>mucomvm::SkipPlay</td></tr>
<tr>
<td>$F25A</td><td></td><td>ループスタック？<br>0x101に書き換え</td><td>CMucom::Compile</td></tr>
<tr>
<td>$F32E</td><td></td><td>エラー行番号取得</td><td>CMucom::Compile</td></tr>
<tr>
<td>$F3C8</td><td></td><td>最上段メッセージ取得</td><td>CMucom::Compile</td></tr>
<tr>
<td>$F320</td><td></td><td>ワークアドレス</td><td>CMucom::Compile</td></tr>
<tr>
<td>$F320 + 50</td><td></td><td>fmvoice取得</td><td>CMucom::Compile</td></tr>
</table>


## ルーチン

<table>
<tr>
<th>アドレス</th><th>内容</th><th>場所</th></tr>
<tr>
<td>$5550</td><td>不明</td><td>mucomvm::ExecUntilHalt</td></tr>
<tr>
<td>$03B3</td><td>不明</td><td>mucomvm::ExecUntilHalt</td></tr>
<tr>
<td>$AF80</td><td>expand内CULC置き換え_x000b_AF93_x000b_AFFA_x000b_PCをAFB3に変更</td><td>mucomvm::ExecUntilHalt</td></tr>
<tr>
<td>$DE06</td><td>CONVERTを置き換え_x000b_PCをAFB3に変更</td><td>mucomvm::ExecUntilHalt</td></tr>
</table>


