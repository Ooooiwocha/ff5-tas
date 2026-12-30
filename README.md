# ファイナルファンタジーV TAS — any% (no save corruption)

日本版スーパーファミコン『ファイナルファンタジーV』を、セーブデータを壊さずに **2時間46分04秒** でTHE ENDまで進めるTASの入力ファイルです。

[English](#english)

| 項目 | 内容 |
|---|---|
| ファイル | [`ff5-any-no-save-corruption-598845f.bk2`](ff5-any-no-save-corruption-598845f.bk2) |
| 長さ | 598,845フレーム（2:46:04.34、最終入力まで） |
| エミュレーター | BizHawk 2.11.1 |
| コア | BSNESv115+ |
| ROM | 日本版 SHA-1: `E937B54FFF99838E2E853697E4F559359AA91FD6` |

## 再生のしかた

1. BizHawk 2.11.1で、上のSHA-1と一致するROMを開きます。
2. `File` → `Movie` → `Play Movie...` からBK2を選びます。
3. 最終入力のあともそのまま待つと、約100秒後にTHE ENDの文字が出そろいます。再生終了時に一時停止する設定の場合は、解除してください。

コアの設定はBK2に入っています。別のコアや別のバージョンでは、途中でずれることがあります。

ROMは含まれていません。

## しくみ

戦闘中に「ちょうごう」を選んで取り消し、続けて「れんぞくま」を使うと、本来は1体が対象の魔法を複数の相手にかけられます。

これを「リジェネ」で行うと戦闘中のメモリが壊れ、並べておいた持ち物がプログラムとして実行されます。持ち物は、THE ENDの場面へ直接飛ぶ命令になるように買い集めて並べてあり、最後の部分には主人公の名前も使っています。最後のコントローラー入力も、成功に必要です。

「ものまねし」は使いません。

## 流れ

| 時刻 | フレーム | 内容 |
|---|---|---|
| 0:00:00 | 0 | 電源オン |
| 1:41:30 | 365,976 | ジャコールの洞窟でABP稼ぎ（116周） |
| 2:41:41 | 582,991 | 6つの町で買い物 |
| 2:44:31 | 593,224 | ジョブとアビリティの変更 |
| 2:44:36 | 593,561 | 持ち物の並べ替え |
| 2:45:55 | 598,327 | 最後の戦闘 |
| 2:46:04 | 598,845 | 最終入力 |

買い物の順番は、ジャコール → クレセント → ウォルス → カーウェン → トゥール → カルナックです。

## セーブとリセットについて

リセットは乱数の調整に使っています。すべてセーブが終わってから行っていて、書き込みを途中で止める操作やサブフレームリセットは使っていません。

上下、左右の同時押しもありません。

## 確認したこと

電源オンから最後まで1回通しで再生し、THE ENDが表示されることを確認しています（BizHawk 2.11.1、Linux版）。

実機での動作は確認していません。

## クレジット

- **Yu-ki(Hs)さん**：ジャコールの洞窟より前は、Yu-ki(Hs)さんのTASの入力を土台にしています。
- **Ooooiwocha**：企画、ルートの検討、動きの確認と改善の指摘。
- **Claude（Anthropic）**：エミュレーターでの検証、新しいルートの入力作成、BSNESv115+への移植。

BK2に記録されている追記回数（rerecord count）は、元のTASから引き継いだ数字です。

---

## English

Input file for a tool-assisted speedrun of *Final Fantasy V* (Super Famicom, Japan) that reaches THE END in **2:46:04** without corrupting save data.

- **File:** [`ff5-any-no-save-corruption-598845f.bk2`](ff5-any-no-save-corruption-598845f.bk2)
- **Length:** 598,845 frames (2:46:04.34, up to the last input)
- **Emulator:** BizHawk 2.11.1, BSNESv115+ core
- **ROM SHA-1:** `E937B54FFF99838E2E853697E4F559359AA91FD6` (not included)

After the last input, keep the emulator running. THE END is fully shown about 100 seconds later.

**How it works.** Canceling Mix (*Chougou*) and then using X-Magic (*Renzokuma*) lets a single-target spell be cast on multiple targets. Doing this with Regen corrupts memory in battle, and the game ends up running the item list as code. The items are bought and arranged so that this code, together with the main character's name, jumps straight to THE END sequence. The last controller inputs are also needed for it to work.

**Resets** are used only for RNG manipulation, always after a save has finished. There is no save corruption, no sub-frame reset, and no Up+Down or Left+Right input.

**Verification.** The movie was played once from power-on through THE END on BizHawk 2.11.1 (Linux). It has not been tested on a real console.

**Credits.** The route up to Jacole Cave is based on Yu-ki(Hs)'s TAS. Planning, route ideas and review by Ooooiwocha. Emulator research, new inputs and the BSNESv115+ port by Claude (Anthropic). The rerecord count stored in the movie is inherited from the original TAS.
