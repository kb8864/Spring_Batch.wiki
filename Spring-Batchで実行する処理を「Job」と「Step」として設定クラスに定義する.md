## 処理の目的

今回の課題は、**Spring Batchで実行する処理を「Job」と「Step」として設定クラスに定義すること**。
`Tasklet` を直接動かすのではなく、`Step` にTaskletを登録し、その `Step` を `Job` から実行できる形にする。

---

## 処理の流れ

* `SpringConfig` クラスに `@Configuration` を付ける

* Springに
  「このクラスは設定クラスだよ」
  と認識させる

* `JobRepository` を使えるようにする

* `JobRepository` は、JobやStepの実行状態を管理するために使う

* `PlatformTransactionManager` を使えるようにする

* `PlatformTransactionManager` は、Step内の処理をトランザクション管理するために使う

* `Tasklet` を用意する

* Taskletには、Stepで実際に実行したい処理を書く

* `@Bean` を付けたメソッドで `Step` を定義する

* `StepBuilder` を使ってStepを作る

* Stepに名前を付ける

```java
new StepBuilder("helloTasklet1Step", jobRepository)
```

* `.tasklet(...)` で、実行したいTaskletをStepに登録する

```java
.tasklet(helloTasklet1, transactionManager)
```

* `.build()` でStepを完成させる

* `@Bean` を付けたメソッドで `Job` を定義する

* `JobBuilder` を使ってJobを作る

* Jobに名前を付ける

```java
new JobBuilder("helloJob", jobRepository)
```

* `.incrementer(new RunIdIncrementer())` を付ける

* Jobを毎回別の実行として扱えるようにする

* `.start(helloTaskletStep1())` で、最初に実行するStepを指定する

* `.build()` でJobを完成させる

---

## なぜこの書き方になっているのか

Spring Batchでは、処理をいきなり実行するのではなく、次の構造で管理する。

```text
Job
 └─ Step
     └─ Tasklet
```

`Job` はバッチ処理全体の単位、`Step` はJob内で実行される処理単位
StepにはTasklet、またはChunk処理を設定する流れになっている。

つまり、今回はこういう目的で書いている。

```text
Taskletに処理を書く
↓
StepにTaskletを登録する
↓
JobにStepを登録する
↓
Jobとして実行できる状態にする
```

### `@Bean` を付ける理由

`Step` と `Job` をSpring管理の部品にするため。

```java
@Bean
public Step helloTaskletStep1() {
    ...
}
```

こう書くことで、SpringがこのStepを管理できる。

目的は、他のクラスやSpring Batchの仕組みから、このStepやJobを使えるようにすること。

---

### `StepBuilder` を使う理由

Stepを作るため。

```java
return new StepBuilder("helloTasklet1Step", jobRepository)
        .tasklet(helloTasklet1, transactionManager)
        .build();
```

これは、

```text
helloTasklet1Stepという名前のStepを作る
↓
helloTasklet1というTaskletを実行する
↓
transactionManagerでトランザクション管理する
↓
Stepとして完成させる
```

という意味。

---

### `JobBuilder` を使う理由

Jobを作るため。

```java
return new JobBuilder("helloJob", jobRepository)
        .incrementer(new RunIdIncrementer())
        .start(helloTaskletStep1())
        .build();
```

これは、

```text
helloJobという名前のJobを作る
↓
RunIdIncrementerで実行IDを増やせるようにする
↓
最初にhelloTaskletStep1を実行する
↓
Jobとして完成させる
```

という意味。

---

### `RunIdIncrementer` を使う理由

Spring Batchは、同じJobを同じパラメータで何度も実行すると、同じ実行として扱うことがある。

だから、

```java
.incrementer(new RunIdIncrementer())
```

を付けて、実行ごとにIDを増やす。

目的は、**同じJobを複数回実行しやすくすること**。

`incrementer` はジョブのIDを増やし、ジョブ実行ごとに新しいIDが生成されるようにする。


---

## この書き方をするメリット

* **JobとStepの関係がわかりやすい**

  `helloJob` が `helloTaskletStep1` を実行する、という流れがコード上で見える。

* **Spring Batchの管理機能に乗せられる**

  JobやStepとして定義することで、実行状態、成功、失敗、再実行などをSpring Batchが管理できる。

* **処理の責務が分かれる**

  ```text
  Job      → バッチ全体の流れ
  Step     → 処理の1工程
  Tasklet  → 実際に実行する処理
  ```

  このように分けられる。

* **後からStepを増やしやすい**

  今はStepが1つでも、あとからこう増やせる。

  ```text
  helloJob
   ├─ step1
   ├─ step2
   └─ step3
  ```

* **レビューしやすい**

  Configを見ると、
  「このJobはどのStepから始まるのか」
  「StepではどのTaskletを実行するのか」
  がわかる。

---

ポイント

```text
Jobはバッチ全体
StepはJobの中の1工程
TaskletはStepで実行される実処理
@Beanを付けるとSpring管理になる
StepBuilderでStepを作る
JobBuilderでJobを作る
start()で最初に実行するStepを指定する
RunIdIncrementerでJobを複数回実行しやすくする
```

