## 処理の目的

Spring Batchのconfigクラスは、**バッチ処理全体の設計図を書くためのクラス**。
「どのJobを動かすか」「どんなStepで処理するか」「Reader / Processor / Writerをどうつなぐか」をSpringに登録するために作る。

---

## 処理の流れ

* configクラスを作る

* `@Configuration` を付ける

* Springに
  「このクラスには設定用のBean定義がある」
  と認識させる

* `Job` を定義する

* Jobはバッチ処理全体の単位

* 例えるなら
  「CSVを読んで、加工して、DBに保存する」
  という1つのバッチ業務そのもの

* `Step` を定義する

* StepはJobの中の1工程

* たとえば

  * ファイルを読む
  * データを加工する
  * DBに書き込む

  という一連の処理を1つのStepとしてまとめる

* `ItemReader` を定義する

* Readerはデータを読む担当

* 例

  * CSVから読む
  * DBから読む
  * API結果を読む

* `ItemProcessor` を定義する

* Processorはデータを加工・チェックする担当

* 例

  * 文字列を整形する
  * 不正データを除外する
  * DTOをEntityに変換する

* `ItemWriter` を定義する

* Writerはデータを書き込む担当

* 例

  * DBに保存する
  * CSVに出力する
  * 別システムに送る

* Stepの中で
  `Reader → Processor → Writer`
  の順番につなげる

* Jobの中でStepを実行するように設定する

* Spring Boot起動時、または指定されたタイミングでJobが実行される

---

## なぜconfigクラスを作るのか

Spring Batchでは、バッチ処理をただメソッドに直接書くのではなく、**部品ごとに分けてSpringに登録する**。

理由は、バッチ処理が大きくなると、

* どこで読んでいるのか
* どこで加工しているのか
* どこで保存しているのか
* どの順番で実行されるのか
* 失敗したとき、どこから再実行するのか

が重要になるから。

configクラスを作ることで、これらを**明示的に組み立てられる**。

---

## この書き方になっている理由

Spring Batchは基本的に、以下の考え方で作る。

```text
Job
 └─ Step
     ├─ ItemReader
     ├─ ItemProcessor
     └─ ItemWriter
```

つまり、configクラスではこの構造をコードで表現している。

たとえば、

```java
@Bean
public Job importUserJob(JobRepository jobRepository, Step step1) {
    return new JobBuilder("importUserJob", jobRepository)
            .start(step1)
            .build();
}
```

これは、

```text
importUserJobという名前のJobを作る
↓
最初にstep1を実行する
↓
Jobとして完成させる
```

という意味。

また、

```java
@Bean
public Step step1(
        JobRepository jobRepository,
        PlatformTransactionManager transactionManager,
        ItemReader<User> reader,
        ItemProcessor<User, User> processor,
        ItemWriter<User> writer
) {
    return new StepBuilder("step1", jobRepository)
            .<User, User>chunk(10, transactionManager)
            .reader(reader)
            .processor(processor)
            .writer(writer)
            .build();
}
```

これは、

```text
step1というStepを作る
↓
10件ずつまとめて処理する
↓
readerで読む
↓
processorで加工する
↓
writerで書き込む
↓
Stepとして完成させる
```

という意味。

---

## configクラスを作るメリット

* **処理の全体像が見えやすい**

  configクラスを見ると、
  「このバッチはどんなJobで、どんなStepを持っているか」
  がわかる。

* **役割分担がはっきりする**

  Readerは読むだけ。
  Processorは加工するだけ。
  Writerは書くためだけ。

  それぞれの責務が分かれる。

* **テストしやすい**

  Processorだけをテストする、Writerだけを確認する、ということがしやすい。

* **修正しやすい**

  CSV読み込みをDB読み込みに変えたい場合、Reader部分を差し替えればいい。

* **再利用しやすい**

  同じReaderやProcessorを別のStepでも使える。

* **Spring Batchの管理機能を使える**

  Spring BatchはJobやStepを管理することで、

  * 実行履歴
  * 成功・失敗
  * 再実行
  * トランザクション
  * chunk単位の処理

  などを扱いやすくしてくれる。

---

## 理解のコツ

configクラスは、実際の処理そのものを書く場所というより、
**バッチ処理の部品を組み立てる場所**と考えるとわかりやすい。

実処理はそれぞれの部品に分ける。

```text
読む処理      → Reader
加工する処理  → Processor
書く処理      → Writer
全体の流れ    → configクラス
```

---

## 同じコードを書くときに考えること

Spring Batchのconfigクラスを書くときは、まずこう考える。

```text
このバッチは何をしたいのか？
↓
1回のJobとして何を実行するのか？
↓
そのJobにはどんなStepが必要か？
↓
各Stepでは何を読むのか？
↓
読んだデータをどう加工するのか？
↓
最後にどこへ書き込むのか？
```

つまり、configクラスは
**「バッチ処理の流れをSpring Batchに教えるための設計図」**
として書く。
