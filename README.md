# Sagasu：PDF・Word・Excel の中身をまとめて検索する Windows 用 全文検索（GREP）ツール

Sagasu（サガス：日本語で「探す」）は、PDF・Word・Excel・PowerPoint などの文書の中身を、フォルダーごとまとめて検索できる無料の全文検索（GREP）ツールです。
「あの資料、どのファイルに書いてあったっけ？」というときに、ファイル名ではなく **ファイルの中身** から探し出せます。
一度読み取った文書はキャッシュに保存するので、**2 回目からの検索は約 20 倍速く**なります。

開発: Keyaki Software　／　バージョン: 3.3.0　／　対応 OS: Windows 10 / 11

[English](#english)

![Sagasu の検索画面：Word・Excel・PDF などから「予算」または「見積」を含む行を一度に検索した結果](docs/images/ja-results.png)

## 2 回目からは約 20 倍速い「高速キャッシュ」

PDF や Office 文書の検索で時間がかかるのは、検索そのものより「文書から文字を読み取る」処理です。
Sagasu は読み取った文字をパソコン内に保存しておき、**内容が変わっていない文書は読み取りを省いて**検索します。
同じフォルダーを何度も検索するときや、検索する言葉を変えて探し直すときに、待ち時間がほとんどなくなります。

| | 1 回目 | 2 回目以降 |
|---|---|---|
| PDF など 221 ファイル（合計約 800 MB）の検索 | 約 7 秒 | **約 0.3 秒** |

- アプリを終了しても保存されたままなので、次に起動したときも速いまま検索できます。
- ファイルを更新すると、そのファイルだけ自動で読み取り直します（更新日時とサイズで判断）。
- 保存先はパソコン内だけで、上限（約 200 MB）を超えると古いものから自動で削除します。「ツール」→「オプション」で無効にしたり、いつでも削除したりできます。

※ 当社環境での測定例です（同時実行数 8）。速さはパソコンや文書によって変わります。

![高速キャッシュ：読み取った文字を保存し、内容が変わっていない文書は読み取りを省いて約 20 倍速く検索](docs/images/ja-cache.png)

## 入手方法

### Microsoft Store 版（おすすめ）

<a href="https://apps.microsoft.com/detail/9NRHMBZC9LGK?hl=ja-jp&gl=JP&ocid=pdpshare"><img src="https://get.microsoft.com/images/ja%20dark.svg" alt="Microsoft Store から入手" width="200"></a>

インストールや更新はストアが行います。新しいバージョンも自動で届きます。

### このリポジトリの版（インストール不要）

ストアを使えない環境向けの版です。中身はストア版と同じで、インストールせずに使えます。

1. [ここから ZIP をダウンロード](https://github.com/KeyakiSoftware/Sagasu-Win32/archive/refs/heads/main.zip)します（このページ右上の「Code」→「Download ZIP」と同じものです）。
2. ZIP を右クリック →「プロパティ」→ 下の「許可する」にチェックを入れて「OK」を押します（起動時の警告を減らせます）。
3. ZIP を好きな場所に展開します。
4. 展開した中の **`Sagasu` フォルダーにある `Sagasu.exe`** を起動します。

- `Sagasu.exe` は同じフォルダーのファイルを使って動きます。**exe だけを取り出さず、`Sagasu` フォルダーごと**置いてください。デスクトップから起動したい場合は、`Sagasu.exe` のショートカットを作ってください。
- 初めて起動したときに「Windows によって PC が保護されました」と表示された場合は、「詳細情報」→「実行」を押してください。

#### 更新

自動では更新されません。新しいバージョンを同じ手順でダウンロードし、`Sagasu` フォルダーを入れ替えてください。設定や履歴は別の場所に保存されているので、そのまま引き継がれます。

#### アンインストール

`Sagasu` フォルダーを削除します。設定・履歴・キャッシュも消す場合は、`%LOCALAPPDATA%\Keyaki Software\Sagasu` フォルダーも削除してください。

## 動作環境

- Windows 10（バージョン 1903 以降）／ Windows 11、64 ビット版

## 主な機能

- PDF、Word（.docx）、Excel（.xlsx）、PowerPoint（.pptx）、HTML、メール（.eml）、Web アーカイブ（.mht）、テキストファイルの中身を全文検索
- サブフォルダーも含めて一括検索。ファイル名はワイルドカード（`*.pdf` など）で絞り込み可能
- 正規表現、全角・半角を無視、大文字・小文字を無視。これらは自由に組み合わせられます
- Excel はセル単位で検索するので、表の中の文字も正確に見つかります
- ヒットしたファイルの一覧と一致した行を並べて表示。ダブルクリックでファイルを開けます
- ファイルの種類はアイコンでひと目でわかります。一覧はファイル名・マッチ数・パスで並べ替えができ、列の順番もドラッグで入れ替えられます
- 結果はテキスト、タブ区切り、CSV でクリップボードにコピーでき、表計算ソフトにそのまま貼り付けられます
- 一度読み取った文書の内容を保存しておく「高速キャッシュ」で、2 回目からの検索は約 20 倍速く（[上記](#2-回目からは約-20-倍速い高速キャッシュ)）
- 複数のファイルを同時に処理して、大量の文書もすばやく検索
- 入力したファイル名、検索テキスト、検索場所は履歴から選べます
- 日本語と英語に対応（「ツール」→「オプション」で切り替え）

## 対応する形式

Sagasu 単体で検索できる形式:

| 拡張子 | 形式 |
|---|---|
| .txt / .csv など | テキストファイル |
| .docx | Microsoft Word 2007 以降 |
| .xlsx | Microsoft Excel 2007 以降 |
| .pptx | Microsoft PowerPoint 2007 以降 |
| .pdf | PDF |
| .html / .htm | HTML |
| .mht / .mhtml | Web アーカイブ |
| .eml | メール（Outlook Express などのエクスポート形式） |

無料の変換ツール「xdoc2txt」（別途入手）を設定すると、次の形式も検索できます。

| 拡張子 | 形式 |
|---|---|
| .doc / .xls / .ppt | Microsoft Word / Excel / PowerPoint（97〜2003 などの旧形式） |
| .rtf | リッチテキスト |
| .odt / .ods / .odp / .odg | OpenDocument |
| .sxw / .sxc / .sxi / .sxd | OpenOffice.org |
| .jtd / .jtt / .jbw / .juw / .jfw / .jvw / .jaw / .jtw | 一太郎 |
| .oas / .oa2 / .oa3 | OASYS/Win |
| .bun | 新松 / 松5 / 松6 |
| .wj2 / .wj3 / .wk3 / .wk4 / .123 | Lotus 1-2-3 |
| .wri | Windows 3.1 Write |

xdoc2txt は同梱していません。[公式サイト](https://ebstudio.info/home/xdoc2txt.html)から Ver2.x を入手し、画面の「旧Office・一太郎等の検索」欄から `xdoc2txt.exe` を指定してください。設定しない場合、これらの形式は検索の対象外になります。

## 検索オプション

| ワイルドカードでファイル名を絞り込み | 正規表現にも対応 |
|---|---|
| ![ファイル名の指定：*.docx;*.xlsx のようにワイルドカードで検索対象を絞り込み](docs/images/ja-filename.png) | ![正規表現：OR 検索や全角・半角、大文字・小文字を無視した検索](docs/images/ja-regex.png) |

| オプション | 内容 |
|---|---|
| 正規表現 | 検索テキストを正規表現として扱います。オフの場合は入力した文字列そのものを検索します。 |
| 全半角を無視 | 全角・半角の違いを区別しません（例: `ＡＢＣ` と `ABC`、`ｶﾞ` と `ガ`）。 |
| 大小文字を無視 | アルファベットの大文字・小文字を区別しません（例: `Error` と `ERROR`）。 |

- 検索は 1 行単位、Excel や HTML の表ではセル単位で行います。改行や隣り合うセルをまたいだ一致はしません。
- 正規表現と「全半角を無視」を組み合わせると、半角で書いた部分は正規表現の記号として、全角で書いた部分はただの文字として扱います。
- 検索の対象や正規表現の書き方は、アプリの「ヘルプ」メニューでいつでも確認できます。

## プライバシー

- インターネットには接続しません。検索する文書の内容が外部に送られることはありません。
- 設定・入力履歴・高速キャッシュは、パソコン内の `%LOCALAPPDATA%\Keyaki Software\Sagasu` にだけ保存します。
- 広告はありません。

## ご注意

- 画像だけでできた PDF（スキャンした書類など）の文字は検索できません。文字認識（OCR）には対応していません。

## 不具合のご報告・ご要望

[Issues](https://github.com/KeyakiSoftware/Sagasu-Win32/issues) からお寄せください。

開発を応援していただける場合は、[Ko-fi](https://ko-fi.com/keyaki_software) からご支援いただけます（アプリの「ヘルプ」→「開発を支援（Ko-fi）」からも開けます）。

## 利用条件

- Sagasu は無料で利用できます。
- 本ソフトウェアの逆コンパイル、逆アセンブル、その他のリバースエンジニアリングを禁止します（適用される法律で明示的に認められる範囲を除きます）。
- 本ソフトウェアは現状有姿で提供され、Keyaki Software は本ソフトウェアの使用によって生じたいかなる損害についても責任を負いません。
- 本ソフトウェアが利用しているオープンソースソフトウェア（Python、pypdfium2 など）のライセンスは、アプリの「ヘルプ」→「ライセンス」、または `Sagasu\assets\THIRD_PARTY_LICENSES.txt` で確認できます。

© Keyaki Software. Microsoft Word、Excel、PowerPoint は Microsoft Corporation の、一太郎は株式会社ジャストシステムの商標または登録商標です。

---

## English

Sagasu ("search" in Japanese) is a free full-text search (grep) tool for Windows. It finds text inside PDF, Word, Excel and PowerPoint files across entire folders, supports regular expressions and case-insensitive search, and works entirely offline on your PC.

![Sagasu: search inside PDF, Word, Excel and PowerPoint files across folders, with matching lines highlighted](docs/images/en-results.png)

### Fast cache: repeat searches about 20x faster

Most of the time spent searching PDF and Office files goes into extracting their text. Sagasu keeps the extracted text on your PC and skips files that have not changed, so searching the same folders again is almost instant, even after restarting the app.

| | First search | Repeat searches |
|---|---|---|
| 221 files, mostly PDF (about 800 MB in total) | about 7 s | **about 0.3 s** |

Measured on our test PC with 8 parallel workers. Actual speed depends on your PC and documents. Changed files are re-read automatically, and the cache can be turned off or cleared in Tools > Options.

![Fast cache: repeat searches about 20x faster](docs/images/en-cache.png)

### Get Sagasu

**Microsoft Store (recommended)** — installs and updates automatically:

<a href="https://apps.microsoft.com/detail/9NRHMBZC9LGK"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>

**Portable version (this repository)** — no installation required:

1. [Download the ZIP](https://github.com/KeyakiSoftware/Sagasu-Win32/archive/refs/heads/main.zip).
2. Right-click the ZIP, choose Properties, check "Unblock" and click OK.
3. Extract it and run `Sagasu.exe` in the `Sagasu` folder. Keep the whole `Sagasu` folder together; the exe does not run on its own.
4. If Windows shows "Windows protected your PC", click "More info" and then "Run anyway".

To update, download the new version and replace the `Sagasu` folder. To uninstall, delete the `Sagasu` folder and, if you also want to remove settings, history and cache, `%LOCALAPPDATA%\Keyaki Software\Sagasu`.

### Requirements

Windows 10 (version 1903 or later) or Windows 11, 64-bit.

### Notes

- Searching legacy Office files (.doc / .xls / .ppt), Rich Text, OpenDocument and Ichitaro files requires the free tool [xdoc2txt](https://ebstudio.info/home/xdoc2txt.html), downloaded separately.
- Text in image-only PDFs cannot be searched (no OCR).
- Sagasu does not connect to the internet. Your documents never leave your PC.
- The UI language can be switched between English and Japanese in Tools > Options.

### License

Sagasu is free to use. You may not decompile, disassemble or otherwise reverse engineer this software, except to the extent expressly permitted by applicable law. This software is provided "as is", and Keyaki Software is not liable for any damages arising from its use. Licenses for the open source software used in Sagasu can be found in the app under Help > Licenses, or in `Sagasu\assets\THIRD_PARTY_LICENSES.txt`.

Bug reports and feature requests: [Issues](https://github.com/KeyakiSoftware/Sagasu-Win32/issues)
