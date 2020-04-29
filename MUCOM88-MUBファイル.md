# MUCOM88 MUBファイル 
### ヘッダフォーマット


| オフセット(16進数) | オフセット | サイズ | 型            | 名前            | 内容                               | 備考                                 |
| ------------------ | ---------- | ------ | ------------- | --------------- | ---------------------------------- | ------------------------------------ |
| 0x0                | 0          | 4      | char          | magic           | Magic No                           | 'MUC8’ = Ver1<br> 'MUB8’ = Ver2      |
| 0x4                | 4          | 4      | int           | dataoffset      | DATA offset                        | データ開始位置(ファイル先頭から)     |
| 0x8                | 8          | 4      | int           | datasize        | DATA size                          | 曲データのサイズ                     |
| 0xC                | 12         | 4      | int           | tagdata         | TAG data file offset (0=none)      | タグデータ開始位置(ファイル先頭から) |
| 0x10               | 16         | 4      | int           | tagsize         | TAG data size                      | タグデータのサイズ                   |
| 0x14               | 20         | 4      | int           | pcmdata         | PCM data offset (0=none)           | PCMデータ開始位置(ファイル先頭から)  |
| 0x18               | 24         | 4      | int           | pcmsize         | PCM data size                      | PCMデータのサイズ                    |
| 0x1C               | 28         | 2      | short         | jumpcount       | Jump count (for skip)              | スキップする曲数                     |
| 0x1E               | 30         | 2      | short         | jumpline        | Jump line number (for skip)        | 行ジャンプ(？)                       |
| 0x20               | 32         | 2      | short         | ext_flags       | Option flags ( MUCOM_FLAG_* )      | 以降 Ver2.0ヘッダ                    |
| 0x22               | 34         | 1      | char          | ext_system      | Build system ( MUCOM_SYSTEM_* )    |                                      |
| 0x23               | 35         | 1      | char          | ext_target      | Playback target ( MUCOM_TARGET_* ) |                                      |
| 0x24               | 36         | 2      | short         | ext_channel_num | Max channel table num              | 最大チャンネル数                     |
| 0x26               | 38         | 2      | short         | ext_fmvoice_num | Internal FM voice table num        | 内蔵FM音色テーブルNO                 |
| 0x28               | 40         | 4      | int           | ext_player      | External player option             |                                      |
| 0x2C               | 44         | 4      | int           | pad1            | Not use (reserved)                 | 未使用                               |
| 0x30               | 48         | 256    | unsigned char | ext_fmvoice     | FM voice no.(orginal) table        | MUCOM_FMVOICE_MAX                    |
| 0x130              | 304        | 0      | (end)         |                 | End of header                      | ヘッダの最後                         |

