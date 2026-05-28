## 処理の目的

Taskletは、Spring Batchで**1回実行すれば終わる処理**を書くために作る。
たとえば、ログ出力、ファイル削除、初期データ作成、簡単なDB更新などに使う。

## 処理の流れ

* Jobを作る

* Jobの中にStepを作る

* Stepの中にTaskletを設定する

* Taskletの `execute()` が呼ばれる

* `execute()` の中に書いた処理が実行される

* 処理が終わったら `RepeatStatus.FINISHED` を返す

* Stepが完了する

* Jobが完了する

## Taskletを作るメリット

* **シンプルに書ける**

  Reader / Processor / Writer を分けるほどでもない処理を、1つのクラスやラムダで書ける。

* **単発処理に向いている**

  「ファイルを削除する」「メッセージを出す」「テーブルを初期化する」みたいな、1回だけ実行する処理に合う。

* **バッチの流れに組み込める**

  TaskletもStepとして扱えるから、Jobの一部として管理できる。

```text
Tasklet = Stepの中で実行する、単発の処理
```


```text
複雑なデータ処理 → Reader / Processor / Writer
単純な1回処理 → Tasklet
```
