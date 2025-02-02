# 異体字としてのグリフの関連付け

Illustratorなどのソフトウェアで字形パネルで異体字として別グリフを選択できるようになるためには、フォントファイル内のGSUBテーブルに置換規則としてグリフ同士を関連付ける必要があるようです。

addglyph でこのような関連付けを行うためのGSUBファイルを以下に用意してあります。  
https://gist.github.com/kurgm/438d23a97d2f0c50c81fa906933ab0b5/archive/HEAD.zip

基底文字（例えば U+8956「襖」）の異体字として、IVS (ideographic variation sequence, 漢字字形指示列) （例えば U+8956 U+E0100「襖󠄀」）を選択できるようにするためには、 `gsub_ivd_aalt.tsv` をフォントファイルとともに addglyph にドラッグアンドドロップして関連付けるとよいです。

それ以外の関連付けを行う（例えば U+4E9C「亜」 の異体字として U+4E9E「亞」 を選択できるようにする）ためには、 `gsub_aj17-jp04-kanji.tsv` をフォントファイルとともに addglyph にドラッグアンドドロップして関連付けるとよいです。

## `gsub_aj17-jp04-kanji.tsv`

JIS2004 (JIS X 0213:2004) 対応のAdobe-Japan1-7フォント用のGSUB featureテンプレートファイル <https://github.com/adobe-type-tools/Adobe-Japan1/blob/master/GSUB/aj17-gsub-jp04.fea> から漢字部分のみを抽出し、GSUBファイルの形式で生成したファイルです。

以下のfeatureの置換規則を登録します。

- `aalt`: すべての異体字
- `expt`: エキスパート字形
- `hojo`: 補助漢字 (JIS X 0212:1990) の字形
- `jp78`: JIS78 (JIS C 6226-1978) の字形
- `jp83`: JIS83 (JIS X 0208:1983) の字形
- `jp90`: JIS90 (JIS X 0208:1990) の字形
- `nlck`: 印刷標準字体
- `trad`: 旧字体

## `gsub_ivd_aalt.tsv`

2022-09-13版のIVD (Ideographic Variation Database) <https://www.unicode.org/ivd/> に登録されている全コレクションのすべてのIVSについて、同じ基底文字を共有するグリフ同士を aalt feature の置換規則で関連付けるGSUBファイルです。
