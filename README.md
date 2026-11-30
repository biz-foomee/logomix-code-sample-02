Markdown

# code-sample-02
データ解析コードサンプル#2です。こちらはクレームの多くなった製品について、デジタルデータの残る過去ロットをすべて比較し、その原因を探る趣旨で作成したコードです。
本リポジトリのスクリプトはR Markdown（.Rmd）形式で作成しています。RStudioからそのまま開けるほか、通常のR環境からも `rmarkdown::render()` などで実行できます。

### 【ファイル構成】
* 解析用コード：`analysis_prevlot.Rmd`

### 【動かし方の注意点】
1. Repository を ZIP でダウンロード
2. 展開する
   ※入力用ファイル"HbA1c_InternalQC.xlsx"が同じフォルダ内に展開されていることをご確認ください
3. `analysis_prevlot.Rmd` を開く
4. Run All または Knit
```
