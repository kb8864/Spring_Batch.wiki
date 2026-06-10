
# Spring BatchでTaskletを実行し、JobParametersを受け取るまでの学習メモ

## この記事の目的

Spring Batchの基本構造である `Job`、`Step`、`Tasklet` の関係を整理しながら、Tasklet内でJobParametersを受け取る方法を学習した内容をまとめる。

特に、Spring Boot起動時にJobを自動実行し、外部から渡したパラメータをTaskletで表示する流れを確認する。

---

## 最終的なゴール

最終的には、Spring Bootを起動したときにSpring BatchのJobが実行され、Tasklet内で以下のようにパラメータを表示できる状態を目指す。

```text
Hello TaskLet1.バッチ処理を開始しました
param1の出力結果＝param1AAA
param2の出力結果＝9999
```

実行時には、Eclipseのデバッグ構成などで以下のようなプログラム引数を渡す。

```text
param1=param1AAA param2=9999
```

---

## 今回作成した処理の目的

今回のコードでは、Spring Batchの最小構成として、1つのJob、1つのStep、1つのTaskletを作成した。

目的は、Taskletを単体で直接実行するのではなく、Spring Batchの標準的な構造に沿って、以下の流れで処理を実行すること。

```text
Job
 └─ Step
     └─ Tasklet
```

また、Job実行時に渡された `param1`、`param2` をTasklet内で受け取り、コンソールに出力する。

---

## 全体の処理の流れ

今回の処理の流れは以下の通り。

1. Spring Bootアプリケーションを起動する
2. Spring Batchが `helloJob` を検出する
3. `helloJob` が開始される
4. `helloJob` の中で `helloTasklet1Step` が実行される
5. `helloTasklet1Step` の中で `HelloTasklet1` が実行される
6. 実行時に渡したJobParametersをTasklet内で受け取る
7. `param1` と `param2` をコンソールに出力する
8. Taskletが `RepeatStatus.FINISHED` を返す
9. Stepが正常終了する
10. Jobが正常終了する

---

## フォルダ構成イメージ

今回の主なファイル構成は以下の通り。

```text
src/main/java/com/example/demo/
├─ HelloSpringBatchApplication.java
├─ config/
│  └─ SpringConfig.java
└─ tasklet/
   └─ HelloTasklet1.java

src/main/resources/
└─ application.properties
```

---

## Taskletクラスのコード

```java
package com.example.demo.tasklet;

import org.springframework.batch.core.configuration.annotation.StepScope;
import org.springframework.batch.core.scope.context.ChunkContext;
import org.springframework.batch.core.step.StepContribution;
import org.springframework.batch.core.step.tasklet.Tasklet;
import org.springframework.batch.infrastructure.repeat.RepeatStatus;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

@Component("HelloTasklet1")
@StepScope
public class HelloTasklet1 implements Tasklet {

    @Value("#{jobParameters['param1']}")
    private String param1;

    @Value("#{jobParameters['param2']}")
    private String param2;

    @Override
    public RepeatStatus execute(StepContribution contribution, ChunkContext chunkContext) throws Exception {
        System.out.println("Hello TaskLet1."
                + "バッチ処理を開始しました");
        System.out.println("param1の出力結果＝" + param1);
        System.out.println("param2の出力結果＝" + param2);

        return RepeatStatus.FINISHED;
    }
}
```

---

## Taskletクラスの説明

### `@Component("HelloTasklet1")`

```java
@Component("HelloTasklet1")
```

このクラスをSpring管理のBeanとして登録するためのアノテーション。

`SpringConfig` 側で `@Qualifier("HelloTasklet1")` と指定して、このTaskletをStepに渡すために名前を付けている。

目的は、Springに「このクラスはTaskletとして使う部品だ」と認識させること。

---

### `@StepScope`

```java
@StepScope
```

このTaskletをStep実行時に生成するためのアノテーション。

JobParametersは、アプリ起動時ではなくJob実行時に決まる値。
そのため、Taskletを通常のSingleton Beanとして先に作ってしまうと、JobParametersをうまく受け取れないことがある。

`@StepScope` を付けることで、Step実行時に `param1` や `param2` を解決できる。

---

### `@Value("#{jobParameters['param1']}")`

```java
@Value("#{jobParameters['param1']}")
private String param1;
```

Job実行時に渡された `param1` を取得するための記述。

たとえば、実行時に以下のように渡した場合、

```text
param1=param1AAA
```

Tasklet内の `param1` には `param1AAA` が入る。

同じように、`param2` も以下のコードで取得している。

```java
@Value("#{jobParameters['param2']}")
private String param2;
```

---

### `execute()` メソッド

```java
@Override
public RepeatStatus execute(StepContribution contribution, ChunkContext chunkContext) throws Exception {
    System.out.println("Hello TaskLet1."
            + "バッチ処理を開始しました");
    System.out.println("param1の出力結果＝" + param1);
    System.out.println("param2の出力結果＝" + param2);

    return RepeatStatus.FINISHED;
}
```

`execute()` は、Taskletが実行されたときに呼ばれるメソッド。

この中に、Stepで実際に実行したい処理を書く。

今回の目的は、JobParametersを受け取れることを確認することなので、`param1` と `param2` をコンソールに出力している。

最後に以下を返す。

```java
return RepeatStatus.FINISHED;
```

これは、「Taskletの処理が完了した」という意味。

---

## SpringConfigクラスのコード

```java
package com.example.demo.config;

import org.springframework.batch.core.job.Job;
import org.springframework.batch.core.job.builder.JobBuilder;
import org.springframework.batch.core.job.parameters.RunIdIncrementer;
import org.springframework.batch.core.repository.JobRepository;
import org.springframework.batch.core.step.Step;
import org.springframework.batch.core.step.builder.StepBuilder;
import org.springframework.batch.core.step.tasklet.Tasklet;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.transaction.PlatformTransactionManager;

@Configuration
public class SpringConfig {

    private final JobRepository jobRepository;
    private final PlatformTransactionManager transactionManager;

    @Autowired
    @Qualifier("HelloTasklet1")
    private Tasklet helloTasklet1;

    public SpringConfig(JobRepository jobRepository,
                        PlatformTransactionManager transactionManager) {

        this.jobRepository = jobRepository;
        this.transactionManager = transactionManager;
    }

    @Bean
    public Step helloTaskletStep1() {
        return new StepBuilder("helloTasklet1Step", jobRepository)
                .tasklet(helloTasklet1, transactionManager)
                .build();
    }

    @Bean
    public Job helloJob() {
        return new JobBuilder("helloJob", jobRepository)
                .incrementer(new RunIdIncrementer())
                .start(helloTaskletStep1())
                .build();
    }
}
```

---

## SpringConfigクラスの説明

### `@Configuration`

```java
@Configuration
```

このクラスがSpringの設定クラスであることを示す。

Spring Batchでは、JobやStepをBeanとして登録する必要がある。
その定義を書く場所として、今回は `SpringConfig` クラスを作成している。

---

### `JobRepository`

```java
private final JobRepository jobRepository;
```

`JobRepository` は、Spring Batchの実行情報を管理するための部品。

具体的には、以下のような情報をDBに保存・管理する。

```text
どのJobが実行されたか
Jobが成功したか、失敗したか
どのStepが実行されたか
JobParametersには何が渡されたか
```

Spring Batchは、単にJavaの処理を実行するだけでなく、実行履歴をDBに残す。
その中心になるのが `JobRepository`。

---

### `PlatformTransactionManager`

```java
private final PlatformTransactionManager transactionManager;
```

Step内の処理をトランザクション管理するための部品。

今回のTaskletはコンソール出力だけなので、トランザクションの重要性は見えにくい。
ただし、実際のバッチ処理ではDB更新やファイル処理が入ることが多い。

そのため、Stepを作成するときにTransactionManagerを渡す。

---

### コンストラクタインジェクション

```java
public SpringConfig(JobRepository jobRepository,
                    PlatformTransactionManager transactionManager) {

    this.jobRepository = jobRepository;
    this.transactionManager = transactionManager;
}
```

`JobRepository` と `PlatformTransactionManager` をSpringから注入している。

この書き方にすることで、自分で `new` しなくても、Springが管理しているBeanを使える。

---

### Taskletの注入

```java
@Autowired
@Qualifier("HelloTasklet1")
private Tasklet helloTasklet1;
```

`HelloTasklet1` という名前で登録されたTaskletを注入している。

`@Qualifier` を使う理由は、Taskletが複数存在する場合でも、どのTaskletを使うのか明示できるから。

今回の場合は、以下の名前と対応している。

```java
@Component("HelloTasklet1")
```

Tasklet側のBean名と、Config側のQualifier名を一致させることが重要。

---

## Step定義の説明

```java
@Bean
public Step helloTaskletStep1() {
    return new StepBuilder("helloTasklet1Step", jobRepository)
            .tasklet(helloTasklet1, transactionManager)
            .build();
}
```

このメソッドでは、1つのStepを作成している。

### `@Bean`

```java
@Bean
```

このメソッドが返すオブジェクトをSpring管理のBeanとして登録する。

つまり、`helloTaskletStep1()` が返すStepを、Spring Batchが利用できるようにしている。

---

### `new StepBuilder("helloTasklet1Step", jobRepository)`

```java
new StepBuilder("helloTasklet1Step", jobRepository)
```

`helloTasklet1Step` という名前のStepを作成している。

Step名は、Spring Batchの実行履歴にも残る。
DBの `BATCH_STEP_EXECUTION` テーブルを見ると、このStep名が確認できる。

---

### `.tasklet(helloTasklet1, transactionManager)`

```java
.tasklet(helloTasklet1, transactionManager)
```

このStepで実行するTaskletを指定している。

今回の場合は、`HelloTasklet1` を実行する。

また、Taskletの実行時には `transactionManager` を渡して、Step内の処理をトランザクション管理できるようにしている。

---

### `.build()`

```java
.build();
```

StepBuilderで設定した内容をもとに、Stepを完成させる。

---

## Job定義の説明

```java
@Bean
public Job helloJob() {
    return new JobBuilder("helloJob", jobRepository)
            .incrementer(new RunIdIncrementer())
            .start(helloTaskletStep1())
            .build();
}
```

このメソッドでは、1つのJobを作成している。

---

### `new JobBuilder("helloJob", jobRepository)`

```java
new JobBuilder("helloJob", jobRepository)
```

`helloJob` という名前のJobを作成している。

JobはSpring Batchにおけるバッチ処理全体の単位。
今回の例では、`helloTasklet1Step` を実行する1つのJobとして定義している。

---

### `.incrementer(new RunIdIncrementer())`

```java
.incrementer(new RunIdIncrementer())
```

Jobを複数回実行できるようにするための設定。

Spring Batchでは、同じJobを同じJobParametersで再実行すると、すでに完了したJobInstanceとして扱われることがある。

`RunIdIncrementer` を付けることで、実行ごとに `run.id` が増える。
これにより、同じJobでも別の実行として扱いやすくなる。

---

### `.start(helloTaskletStep1())`

```java
.start(helloTaskletStep1())
```

Jobの最初に実行するStepを指定している。

今回のJobにはStepが1つだけなので、`helloTaskletStep1()` を指定している。

複数Stepがある場合は、ここから `.next(...)` などで後続Stepをつなげていく。

---

### `.build()`

```java
.build();
```

JobBuilderで設定した内容をもとに、Jobを完成させる。

---

## なぜこのように書くといいのか

Spring Batchでは、処理を1つのメソッドに全部書くのではなく、以下のように役割を分ける。

```text
Job      → バッチ処理全体
Step     → Job内の1工程
Tasklet  → Stepで実行する具体的な処理
```

このように分けるメリットは以下。

### 1. 処理の流れが見えやすい

`SpringConfig` を見ると、どのJobがどのStepを実行するのかがわかる。

### 2. 責務が分かれる

Taskletには実処理を書く。
ConfigにはJobとStepの組み立てを書く。

これにより、設定と処理内容が混ざりにくくなる。

### 3. 後から拡張しやすい

最初は1つのStepだけでも、あとから以下のように増やせる。

```text
helloJob
 ├─ step1
 ├─ step2
 └─ step3
```

### 4. 実行履歴をDBで確認できる

Spring BatchはJobやStepの実行結果をメタデータテーブルに保存する。
そのため、Jobが成功したか、Stepがどこまで進んだかをDBで確認できる。

### 5. JobParametersを使って実行条件を変えられる

今回のように `param1` や `param2` を渡すことで、実行時の条件を外から指定できる。

たとえば実務では、以下のような値を渡すことがある。

```text
targetDate=2026-06-10
fileName=input.csv
tenantId=001
```

---

## 注意する箇所

### 1. `@Value` の書き方に注意する

誤った例。

```java
@Value("{#jobParameters[`param1`]}")
```

正しい例。

```java
@Value("#{jobParameters['param1']}")
```

`#{...}` の形で書かないと、Springの式として評価されず、ただの文字列として扱われる。

---

### 2. `@StepScope` を付ける

JobParametersをTaskletで受け取りたい場合、Taskletに `@StepScope` を付ける。

```java
@StepScope
```

これがないと、JobParametersの値をStep実行時に解決できないことがある。

---

### 3. `@Component` と `@Qualifier` の名前を一致させる

Tasklet側。

```java
@Component("HelloTasklet1")
```

Config側。

```java
@Qualifier("HelloTasklet1")
```

この名前がズレると、SpringがどのTaskletを注入すればよいか判断できず、起動エラーになる。

---

### 4. `CommandLineRunner + JobLauncher.run()` を使う場合は注意

自分で `CommandLineRunner` を作って `jobLauncher.run(...)` を呼ぶ場合、プログラム引数は自動でJobParametersに入らない。

その場合は、自分で以下のようにJobParametersを作る必要がある。

```java
JobParameters jobParameters = new JobParametersBuilder()
        .addString("param1", "param1AAA")
        .addString("param2", "9999")
        .toJobParameters();
```

今回はコースのサンプルに合わせるため、`CommandLineRunner` は使わず、Spring Bootの自動実行に任せる構成にした。

---

### 5. `application.properties` にDBパスワードを書く場合はGit管理しない

`application.properties` にMySQLのパスワードを書く場合、そのままGitHubにpushしない。

`.gitignore` に以下を追加する。

```gitignore
src/main/resources/application.properties
```

代わりに、サンプル用の設定ファイルを作るとよい。

```text
application-sample.properties
```

---

### 6. JobParametersが渡っているかDBで確認する

Spring Batchでは、JobParametersは以下のテーブルで確認できる。

```sql
SELECT JOB_EXECUTION_ID, PARAMETER_NAME, PARAMETER_TYPE, PARAMETER_VALUE
FROM BATCH_JOB_EXECUTION_PARAMS
ORDER BY JOB_EXECUTION_ID DESC;
```

`param1`、`param2` が表示されていれば、JobParametersとして正しく渡っている。

---

## 今回学んだこと

今回の学習で特に重要だったのは、以下の点。

```text
Jobはバッチ処理全体の単位
StepはJob内の1工程
TaskletはStepで実行される具体的な処理
JobParametersはJob実行時に渡す外部パラメータ
@StepScopeを付けることでJobParametersをTasklet内で受け取れる
Spring BatchはJobやStepの実行履歴をDBに保存する
```

また、`CommandLineRunner + JobLauncher.run()` を使う場合と、Spring Bootの自動実行に任せる場合では、JobParametersの渡し方が変わることも学んだ。

---

## まとめ

今回は、Spring Batchの基本構成として、Taskletを実行するJobとStepを作成した。

最初は `Tasklet`、`Step`、`Job` の関係がわかりづらかったが、以下のように整理すると理解しやすい。

```text
Tasklet  → 実際に動く処理
Step     → Taskletを実行する1工程
Job      → Stepをまとめて実行するバッチ処理全体
```

また、JobParametersを使うことで、実行時に外部から値を渡せる。

今回の例では、以下の値を渡した。

```text
param1=param1AAA
param2=9999
```

そしてTasklet内で以下のように受け取った。

```java
@Value("#{jobParameters['param1']}")
private String param1;

@Value("#{jobParameters['param2']}")
private String param2;
```

Spring Batchは、単に処理を実行するだけではなく、JobやStepの実行履歴をDBで管理してくれる。
そのため、バッチ処理の成功・失敗や実行パラメータを後から確認できる。

今後は、Taskletだけでなく、Reader、Processor、Writerを使ったChunk処理も学習していきたい。

---

## 参考記事

* Spring Batch Reference Documentation
* Spring Batch - Running a Job
* Spring Batch - TaskletStep
* Spring Batch - Late Binding of Job and Step Attributes
* Spring Boot - Batch Applications

参考にする公式ドキュメントは、Spring BatchのJob実行、TaskletStep、Job/Step属性の遅延バインディング、Spring BootのBatch Applicationsあたりが今回の内容に対応している。([[docs.spring.io](https://docs.spring.io/spring-batch/reference/job/running.html?utm_source=chatgpt.com)][1])

[1]: https://docs.spring.io/spring-batch/reference/job/running.html?utm_source=chatgpt.com "Running a Job :: Spring Batch Reference"