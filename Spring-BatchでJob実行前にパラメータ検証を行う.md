
# Spring BatchでJob実行前にパラメータ検証を行う
## [該当コミット資材](99c2799446bf24d3ea1b181f3882ef100fbf1702)
## この記事の目的

Spring BatchでJobを実行するときに、外部から渡されたJobParametersを事前に検証する方法をまとめる。

今回は、`param1` と `param2` という2つのパラメータを受け取り、不正な値が渡された場合はJobを実行前に止める処理を実装した。

---

## 最終的なゴール

今回のゴールは、以下のようなJobParametersを受け取ったときに、Job実行前に値をチェックできるようにすること。

```text
param1=TEST param2=9999
```

検証ルールは以下。

```text
param1: DEV / TEST / PROD のいずれかであること
param2: 数値であること
```

たとえば、以下のような値が渡された場合はエラーにする。

```text
param1=AAA param2=9999
```

```text
param1=TEST param2=AAA
```

つまり、Jobの本処理であるTaskletが動く前に、入口でパラメータチェックを行う。

---

## どんな目的でこのコードを書いたのか

Spring Batchでは、Job実行時に外部から値を渡すことができる。

たとえば、処理対象の環境、処理日付、対象ファイル名、ユーザーIDなどをJobParametersとして渡すことがある。

ただし、外部から渡される値は常に正しいとは限らない。

不正な値のままJobが動いてしまうと、想定外の処理が実行されたり、途中でエラーになったりする可能性がある。

そこで今回は、Job実行前にパラメータを検証するために、`JobParametersValidator` を使った。

---

## 全体の処理の流れ

今回の処理の流れは以下。

```text
Job起動
↓
JobParametersValidatorでparam1とparam2を検証
↓
検証OKならStepを実行
↓
Taskletを実行
```

エラーの場合は以下。

```text
Job起動
↓
JobParametersValidatorでparam1とparam2を検証
↓
検証NG
↓
InvalidJobParametersExceptionをthrow
↓
StepやTaskletは実行されない
```

ポイントは、Taskletの中でチェックするのではなく、Jobの入口でチェックすること。

---

## 作成したValidatorクラス

今回作成したValidatorクラスは以下。

```java
package com.example.demo.validator;

import org.springframework.batch.core.job.parameters.InvalidJobParametersException;
import org.springframework.batch.core.job.parameters.JobParameters;
import org.springframework.batch.core.job.parameters.JobParametersValidator;

public class HelloJobParametersValidator implements JobParametersValidator {

    @Override
    public void validate(JobParameters parameters) throws InvalidJobParametersException {

        // パラメータ1のチェック
        String param1 = parameters.getString("param1");

        if (!"DEV".equals(param1)
                && !"TEST".equals(param1)
                && !"PROD".equals(param1)) {
            throw new InvalidJobParametersException(
                    "param1の値は" + param1 + "です。DEV、TEST、PRODのいずれかを指定してください。"
            );
        }

        // パラメータ2のチェック
        String param2 = parameters.getString("param2");

        try {
            Integer.parseInt(param2);
        } catch (Exception e) {
            throw new InvalidJobParametersException(
                    "param2の値は" + param2 + "です。param2には数値を指定してください。"
            );
        }
    }
}
```

---

## `JobParametersValidator` を実装する理由

```java
public class HelloJobParametersValidator implements JobParametersValidator {
```

`JobParametersValidator` は、Spring BatchでJobParametersを検証するためのインターフェース。

このインターフェースを実装すると、Job実行前に呼び出される `validate()` メソッドを定義できる。

今回で言えば、このクラスは以下の役割を持つ。

```text
param1が正しい値か確認する
param2が数値か確認する
不正ならJobを止める
```

つまり、Jobの入口チェック専用のクラスとして作成している。

---

## `validate()` メソッドの役割

```java
@Override
public void validate(JobParameters parameters) throws InvalidJobParametersException {
```

`validate()` メソッドには、Job実行時に渡されたJobParametersが入ってくる。

このメソッドの中で、必要なパラメータを取り出し、値が正しいかを判定する。

このメソッドは、何か値を返すためのものではない。

考え方としては以下。

```text
検証OK → 何もせず終了
検証NG → 例外をthrowしてJobを止める
```

そのため、戻り値は `void` になっている。

---

## `param1` のチェック

```java
String param1 = parameters.getString("param1");
```

このコードでは、JobParametersから `param1` の値を取り出している。

実行時に以下のように渡していれば、

```text
param1=TEST
```

`param1` には `"TEST"` が入る。

次に、値が許可されたものかを確認する。

```java
if (!"DEV".equals(param1)
        && !"TEST".equals(param1)
        && !"PROD".equals(param1)) {
    throw new InvalidJobParametersException(
            "param1の値は" + param1 + "です。DEV、TEST、PRODのいずれかを指定してください。"
    );
}
```

今回、`param1` として許可する値は以下の3つだけ。

```text
DEV
TEST
PROD
```

そのため、`param1=AAA` のような値が渡された場合は不正と判断する。

不正な場合は、`InvalidJobParametersException` をthrowしてJobを止める。

---

## なぜ `"DEV".equals(param1)` と書くのか

以下のように書くこともできる。

```java
param1.equals("DEV")
```

ただし、この書き方だと `param1` が `null` の場合に `NullPointerException` になる。

一方で、今回のように書くと安全。

```java
"DEV".equals(param1)
```

この書き方なら、`param1` が `null` でも `false` になるだけで、NullPointerExceptionは発生しない。

そのため、外部から渡される値をチェックするときは、定数側に `.equals()` を書く方が安全。

---

## `param2` のチェック

```java
String param2 = parameters.getString("param2");
```

このコードでは、JobParametersから `param2` の値を取り出している。

今回、`param2` は数値である必要がある。

そこで、以下のように `Integer.parseInt()` を使って、数値に変換できるかを確認している。

```java
try {
    Integer.parseInt(param2);
} catch (Exception e) {
    throw new InvalidJobParametersException(
            "param2の値は" + param2 + "です。param2には数値を指定してください。"
    );
}
```

`param2=9999` の場合は、数値に変換できるのでOK。

一方、`param2=AAA` の場合は、数値に変換できないため例外が発生する。

その例外をcatchし、Spring Batchのパラメータ不正エラーとして `InvalidJobParametersException` をthrowしている。

---

## `InvalidJobParametersException` をthrowする理由

```java
throw new InvalidJobParametersException(...);
```

これは、JobParametersが不正であることをSpring Batchに伝えるための例外。

この例外をthrowすると、Spring BatchはJobParametersが不正だと判断し、Jobを実行前に止める。

つまり、以下のような意味になる。

```text
この引数ではJobを実行できない
```

Taskletの処理に入ってからエラーにするのではなく、Jobの入口で止めるために使っている。

---

## SpringConfig.javaへの登録

Validatorクラスを作っただけでは、Jobには適用されない。

そのため、設定クラスでValidatorをBeanとして登録し、Jobに紐づける必要がある。

```java
@Bean
public JobParametersValidator JobParametersValidator() {
    return new HelloJobParametersValidator();
}
```

このコードでは、`HelloJobParametersValidator` をSpringのBeanとして登録している。

これにより、Job定義の中からValidatorを呼び出せるようになる。

---

## JobにValidatorを設定する

Job定義では、以下のように `.validator(...)` を追加する。

```java
@Bean
public Job helloJob() {
    return new JobBuilder("helloJob", jobRepository)
            .incrementer(new RunIdIncrementer())
            .validator(JobParametersValidator())
            .start(helloTaskletStep1())
            .build();
}
```

重要なのはこの部分。

```java
.validator(JobParametersValidator())
```

これは、以下の意味になる。

```text
helloJobを実行する前に、JobParametersValidatorでパラメータを検証する
```

この1行を書かないと、Validatorクラスを作成してもJob実行時には使われない。

つまり、Validatorを作っただけではなく、Jobに接続する必要がある。

---

## `.validator(...)` と `.start(...)` の違い

```java
.validator(JobParametersValidator())
```

これは、Job実行前のパラメータチェックを指定している。

一方で、

```java
.start(helloTaskletStep1())
```

これは、最初に実行するStepを指定している。

整理すると以下。

```text
.validator(...)
→ Job実行前に行うチェック処理

.start(...)
→ チェックOK後に実行するStep
```

そのため、処理の順番としては以下になる。

```text
Job起動
↓
Validatorでチェック
↓
Step実行
↓
Tasklet実行
```

---

## なぜこのように書くといいのか

この書き方をすると、パラメータチェックと実処理を分離できる。

役割を分けると、コードの見通しが良くなる。

```text
HelloJobParametersValidator
→ JobParametersの検証

HelloTasklet1
→ 実際のバッチ処理

SpringConfig
→ Job、Step、Validatorの接続
```

もしTaskletの中にパラメータチェックを書いてしまうと、Taskletの役割が増えすぎる。

Taskletは本来、実際のバッチ処理を書く場所。

そのため、Job実行前のチェックはValidatorに分けた方が分かりやすい。

---

## この書き方のメリット

### 不正な値を早い段階で止められる

Job実行前にパラメータをチェックできるため、不正な値のままStepやTaskletが動くことを防げる。

### エラー原因が分かりやすい

`param1` が不正なのか、`param2` が不正なのかを、エラーメッセージとして明示できる。

### Taskletの責務を小さくできる

Taskletには実処理だけを書ける。

パラメータ検証はValidatorに分離できるため、コードの役割が明確になる。

### 実務のバッチ処理に近い

実務では、バッチ処理を始める前に、実行日、処理区分、対象ファイル、環境区分などを検証することが多い。

今回のようにJobの入口で検証する考え方は、実務でも重要になる。

---

## 注意する箇所

### Spring Batchのバージョンによってimportが違う

今回の環境では、Spring Batch 6系を使用している。

そのため、JobParameters関連のimportは以下になった。

```java
import org.springframework.batch.core.job.parameters.InvalidJobParametersException;
import org.springframework.batch.core.job.parameters.JobParameters;
import org.springframework.batch.core.job.parameters.JobParametersValidator;
```

教材や古い記事では、以下のようなクラス名が出てくることがある。

```java
JobParametersInvalidException
```

しかし、Spring Batch 6系では `InvalidJobParametersException` を使う。

教材通りに書いてもEclipseで赤線が出る場合は、自分のSpring Batchのバージョンを確認する。

```bash
./mvnw dependency:tree | grep spring-batch
```

今回の環境では、以下のようにSpring Batch 6.0.3が使われていた。

```text
spring-batch-core:jar:6.0.3
```

### Validatorを作っただけでは動かない

`HelloJobParametersValidator` を作成しただけでは、Job実行時に呼ばれない。

必ず、設定クラスでBean登録し、Job定義に `.validator(...)` を追加する必要がある。

```java
.validator(JobParametersValidator())
```

### メソッド名は小文字始まりにした方がよい

今回のコードでは、以下のようにメソッド名を定義している。

```java
public JobParametersValidator JobParametersValidator() {
```

Javaでは、メソッド名は小文字始まりにするのが一般的。

そのため、実務や読みやすさを考えるなら、以下のようにした方がよい。

```java
@Bean
public JobParametersValidator jobParametersValidator() {
    return new HelloJobParametersValidator();
}
```

Job側も以下のように書く。

```java
.validator(jobParametersValidator())
```

動作上は大きな問題がなくても、Javaの命名規則に合わせた方が読みやすい。

### `catch (Exception e)` より具体的な例外をcatchした方がよい

今回のコードでは以下のように書いている。

```java
catch (Exception e)
```

ただし、`Integer.parseInt()` の失敗を検知したいだけなら、以下のように具体的な例外をcatchした方がよい。

```java
catch (NumberFormatException e)
```

理由は、想定していない例外までまとめてcatchしてしまうのを避けるため。

### nullや空文字も考慮するとより安全

今回のコードでは、`param1` や `param2` が渡されなかった場合も考慮すると、さらに安全になる。

たとえば、`param2` が未指定の場合は、先に以下のようなチェックを入れることもできる。

```java
if (param2 == null || param2.isBlank()) {
    throw new InvalidJobParametersException("param2は必須です。");
}
```

最初の学習段階では必須ではないが、実務では未指定チェックも重要になる。

---

## 改善した場合のコード例

命名やcatch対象を少し整えると、以下のようになる。

```java
@Bean
public JobParametersValidator jobParametersValidator() {
    return new HelloJobParametersValidator();
}

@Bean
public Job helloJob() {
    return new JobBuilder("helloJob", jobRepository)
            .incrementer(new RunIdIncrementer())
            .validator(jobParametersValidator())
            .start(helloTaskletStep1())
            .build();
}
```

Validator側の `param2` チェックも、以下のように書ける。

```java
String param2 = parameters.getString("param2");

try {
    Integer.parseInt(param2);
} catch (NumberFormatException e) {
    throw new InvalidJobParametersException(
            "param2の値は" + param2 + "です。param2には数値を指定してください。"
    );
}
```

---

## まとめ

今回は、Spring BatchでJob実行前にJobParametersを検証する処理を実装した。

ポイントは以下。

```text
JobParametersValidatorを実装したクラスを作る
validate() メソッドに検証処理を書く
不正な値なら InvalidJobParametersException をthrowする
SpringConfigでValidatorをBean登録する
JobBuilderに .validator(...) を追加する
```

今回の処理を一言でまとめると、以下になる。

```text
Jobの入口でパラメータをチェックし、不正な値ならTaskletを実行する前にJobを止める
```

Taskletの中でチェックするのではなく、Jobの入口で検証することで、処理の責務が分かれ、エラー原因も分かりやすくなる。

Spring Batchでは、Job、Step、Taskletだけでなく、JobParametersの検証も重要な設計ポイントになると学んだ。
