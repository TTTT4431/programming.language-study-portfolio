# 📒 学びノート

ドリルの問題ごとに、問題の要約・自分で解いて正解したコード・学んだことをまとめています。

問題文は教材の著作権に配慮して載せず、問題の内容は自分の言葉でまとめています。

<a id="toc"></a>

## 目次

- [Python ゼロからはじめるプログラミング](#book-python)
- [SQL書き方ドリル](#book-sql)

---

<a id="book-python"></a>

## 🐍 Python ゼロからはじめるプログラミング

出典：[『プログラミング学習シリーズ Python ゼロからはじめるプログラミング』（翔泳社）](https://www.shoeisha.co.jp/book/detail/9784798169460)

<details><summary><b>第1章 Python に触れる</b>（1 問）</summary>

<a id="note-python-1-5"></a>

#### ✅ 問1-5 コメントを書く

**問題の要約**

> コードを書いて、コメントを書く

**自分の解答**（2026-12-15 に正解）

```python
#1週間の勉強時間を計算する
minutes = 45 #1日あたりの分数
#print('デバッグ用', minutes) 
print(minutes * 7, '分')
```

**学んだこと**

> 「progate」やKaggleを少しかじっていた身からすれば問題なく解けた。

</details>

[↑ 目次へ](#toc)

---

<a id="book-sql"></a>

## 🗄️ SQL書き方ドリル

出典：[『SQL書き方ドリル 改訂第4版』（技術評論社）](https://gihyo.jp/book/2025/978-4-297-14673-3)

<details><summary><b>📋 どのデータベースで解いたか</b>（押すと開きます。✅ を押すと、その答えへ移動します）</summary>

合計：🪶 SQLite 36 問 ／ 🐬 MySQL 0 問 ／ 🐘 PostgreSQL 0 問 ／ 🔴 Oracle 4 問 ／ 🟦 SQL Server 0 問

<details><summary><b>その4 列の値に対して演算を行う</b>（6 問）</summary>

| 問題 | 🪶 SQLite | 🐬 MySQL | 🐘 PostgreSQL | 🔴 Oracle | 🟦 SQL Server |
| --- | :---: | :---: | :---: | :---: | :---: |
| 問4-0 税込価格で一覧を出してくれ | [✅](#note-sql-4-0) | – | – | – | – |
| 問4-1 給与の 15% | [✅](#note-sql-4-1) | – | – | – | – |
| 問4-2 身長の半分 | [✅](#note-sql-4-2) | – | – | – | – |
| 問4-3 体重の 3 倍引く 50 | [✅](#note-sql-4-3) | – | – | – | – |
| 問4-4 （価格＋100）の 30% | [✅](#note-sql-4-4) | – | – | – | – |
| 問4-5 （数量＋200）÷3 | [✅](#note-sql-4-5) | – | – | – | – |

</details>

<details><summary><b>その5 列同士で演算を行う</b>（2 問）</summary>

| 問題 | 🪶 SQLite | 🐬 MySQL | 🐘 PostgreSQL | 🔴 Oracle | 🟦 SQL Server |
| --- | :---: | :---: | :---: | :---: | :---: |
| 問5-0 社員の健康状態を一覧で出してくれ | [✅](#note-sql-5-0) | – | – | – | – |
| 問5-5 顧客ID ＋ 会員種別の 3 乗 | [✅](#note-sql-5-5) | – | – | – | – |

</details>

<details><summary><b>その6 文字列の連結を行う</b>（5 問）</summary>

| 問題 | 🪶 SQLite | 🐬 MySQL | 🐘 PostgreSQL | 🔴 Oracle | 🟦 SQL Server |
| --- | :---: | :---: | :---: | :---: | :---: |
| 問6-0 名札を作ってくれ | [✅](#note-sql-6-0) | – | – | – | – |
| 問6-2 E-MAIL: を前につける | [✅](#note-sql-6-2) | – | – | – | – |
| 問6-3 社員名と E-MAIL をつなげて連絡先 | [✅](#note-sql-6-3) | – | – | – | – |
| 問6-4 お得意様連絡先 | [✅](#note-sql-6-4) | – | – | – | – |
| 問6-5 社員血液型 | [✅](#note-sql-6-5) | – | – | – | – |

</details>

<details><summary><b>その7 集合関数を使う</b>（3 問）</summary>

| 問題 | 🪶 SQLite | 🐬 MySQL | 🐘 PostgreSQL | 🔴 Oracle | 🟦 SQL Server |
| --- | :---: | :---: | :---: | :---: | :---: |
| 問7-0 平均を教えてくれ | [✅](#note-sql-7-0) | – | – | – | – |
| 問7-1 お得意様数 | [✅](#note-sql-7-1) | – | – | – | – |
| 問7-5 平均身長と平均体重 | [✅](#note-sql-7-5) | – | – | – | – |

</details>

<details><summary><b>その8 ある条件でレコードを絞り込む（1）</b>（3 問）</summary>

| 問題 | 🪶 SQLite | 🐬 MySQL | 🐘 PostgreSQL | 🔴 Oracle | 🟦 SQL Server |
| --- | :---: | :---: | :---: | :---: | :---: |
| 問8-0 身長が大きな人を教えてくれ | [✅](#note-sql-8-0) | – | – | – | – |
| 問8-4 2007 年 6 月 1 日以降の売上 | [✅](#note-sql-8-4) | – | – | – | – |
| 問8-5 身長 170 以上かつ体重 60 以上 | [✅](#note-sql-8-5) | – | – | – | – |

</details>

<details><summary><b>その9 ある条件でレコードを絞り込む（2）</b>（5 問）</summary>

| 問題 | 🪶 SQLite | 🐬 MySQL | 🐘 PostgreSQL | 🔴 Oracle | 🟦 SQL Server |
| --- | :---: | :---: | :---: | :---: | :---: |
| 問9-0 「〜子」という名前の人の人数を教えてくれ | [✅](#note-sql-9-0) | – | – | – | – |
| 問9-1 株式会社を含む顧客名 | [✅](#note-sql-9-1) | – | – | – | – |
| 問9-2 「ー」を含む社員の平均身長 | [✅](#note-sql-9-2) | – | – | – | – |
| 問9-3 株式会社を含まない顧客数 | [✅](#note-sql-9-3) | – | – | – | – |
| 問9-5 株式会社以外で江戸川区の顧客 | [✅](#note-sql-9-5) | – | – | – | – |

</details>

<details><summary><b>その10 列の値に条件を設定する</b>（6 問）</summary>

| 問題 | 🪶 SQLite | 🐬 MySQL | 🐘 PostgreSQL | 🔴 Oracle | 🟦 SQL Server |
| --- | :---: | :---: | :---: | :---: | :---: |
| 問10-0 単価別にランク付けしてみてくれ | [✅](#note-sql-10-0) | – | – | – | – |
| 問10-1 身長でランク分け | [✅](#note-sql-10-1) | – | – | – | – |
| 問10-2 給与額でランク分け | [✅](#note-sql-10-2) | – | – | – | – |
| 問10-3 体重でランク分け | [✅](#note-sql-10-3) | – | – | – | – |
| 問10-4 数量でランク分け | [✅](#note-sql-10-4) | – | – | – | – |
| 問10-5 社員名・身長・ランク | [✅](#note-sql-10-5) | – | – | – | – |

</details>

<details><summary><b>その11 グループ単位で集計する</b>（3 問）</summary>

| 問題 | 🪶 SQLite | 🐬 MySQL | 🐘 PostgreSQL | 🔴 Oracle | 🟦 SQL Server |
| --- | :---: | :---: | :---: | :---: | :---: |
| 問11-0 都道府県別の顧客数を教えてくれ | [✅](#note-sql-11-0) | – | – | – | – |
| 問11-4 血液型ごとの平均身長・平均体重 | [✅](#note-sql-11-4) | – | – | – | – |
| 問11-5 社員ごとの支給回数と平均支給額 | [✅](#note-sql-11-5) | – | – | – | – |

</details>

<details><summary><b>その12 グループ単位で集計した結果を絞り込む（1）</b>（3 問）</summary>

| 問題 | 🪶 SQLite | 🐬 MySQL | 🐘 PostgreSQL | 🔴 Oracle | 🟦 SQL Server |
| --- | :---: | :---: | :---: | :---: | :---: |
| 問12-0 顧客数が3人以上の都道府県を教えてくれ | [✅](#note-sql-12-0) | – | – | – | – |
| 問12-4 10 人以上いる血液型 | [✅](#note-sql-12-4) | – | – | – | – |
| 問12-5 数量合計 100〜200 の商品 | [✅](#note-sql-12-5) | – | – | – | – |

</details>

<details><summary><b>第3章 その1 副問い合わせを使う</b>（4 問）</summary>

| 問題 | 🪶 SQLite | 🐬 MySQL | 🐘 PostgreSQL | 🔴 Oracle | 🟦 SQL Server |
| --- | :---: | :---: | :---: | :---: | :---: |
| 問3-1-0 販売数量がゼロの商品を教えてくれ | – | – | – | [✅](#note-sql-3-1-0-oracle) | – |
| 問3-1-2 数量 100 以上の売上と顧客名 | – | – | – | [✅](#note-sql-3-1-2-oracle) | – |
| 問3-1-3 合計 100 個以上売れた商品 | – | – | – | [✅](#note-sql-3-1-3-oracle) | – |
| 問3-1-4 第1問に最高給与額も表示 | – | – | – | [✅](#note-sql-3-1-4-oracle) | – |

</details>

</details>

**🛢️ データベースごとの答え**（名前を押すと開きます）

<details><summary><h3>🪶 SQLite（36 問）</h3></summary>

<details><summary><b>その1 データを取り出す</b>（1 問）</summary>

<a id="note-sql-1-0"></a>

#### ✅ 問1-0 顧客一覧を出してくれ

**学んだこと**

> 「複数の列を指定する」の問2-0に挑戦。SQL silverのテキスト、第2章「SELECT文の基礎」を実際に動かしてみた。
> やっぱり、列を２行指定するときに「カンマで区切る」をつけることを忘れてしまうことがある。また、カンマを行の頭に書くと、列の追加や削除が 1 行で済むという点が新しい発見だった。2回目で正解できた。

</details>

<details><summary><b>その2 複数の列を指定する</b>（1 問）</summary>

<a id="note-sql-2-5"></a>

#### ✅ 問2-5 同じ列を 2 回取り出す（商品）

**学んだこと**

> 今日は問2-5「同じ列を 2 回取り出す（商品）」に取り組んだ。列が複数の時、やはりコンマを忘れてしまう。何度か問題を解いていくうちに慣れていくと思う。3回目で正解できた。知識がつながっていく感じがして面白い。実際の場面でどう使えるか考えてみたい。

</details>

<details><summary><b>その3 列に別名をつける</b>（2 問）</summary>

<a id="note-sql-3-0"></a>

#### ✅ 問3-0 項目の名前がわからない

**学んだこと**

> 問3-0「項目の名前がわからない」に取り組んだ。解説を読んで、書き順は、SELECT ; → FROM Products → 列名 → AS 別名と理解できた。基本だけど、「別名」に「""」をつけなくても良いことが実感できた。

<a id="note-sql-3-5"></a>

#### ✅ 問3-5 社員名・メールアドレス・連絡先

**学んだこと**

> 列名の後ろに AS 別名と書くと結果の見出しを変えられるという点が新しい発見だった。また、最初は気づかなかったけど同じ列を 2 回出すときは、別名をつけると区別できる。2回目で正解できた。SQL を実際に実行して結果を確かめたら、理解が深まった。

</details>

<details><summary><b>その4 列の値に対して演算を行う</b>（6 問）</summary>

<a id="note-sql-4-0"></a>

#### ✅ 問4-0 税込価格で一覧を出してくれ

**問題の要約**

> ある日、あなたは上司に頼まれました。  
> 「この前の商品名と単価の一覧だけど、消費税が含まれてない。単価に消費税を足してもう一度出してくれ」  
> 消費税のデータがどこにあるかわからないのですが、Price 列の値に 5% を加えれば今回は大丈夫のようです。つまり、Products テーブルから、商品名と税込価格を取り出す

**自分の解答（🪶 SQLite）**（2026-12-13 に正解）

```sql
SELECT
 ProductName AS 商品名
,Price * 1.05 AS 税込価格
FROM
 Products
;
```

**学んだこと**

> 問題文からテーブルの名前がわからないため困惑したが、前章から問題だっためPテーブル名がProdutsだと気づいた。
> テーブル名がわからないときは前章を確認することに気づいた。
> 今日は複数列の時の「,」を忘れなかったのは成長だ。

<a id="note-sql-4-1"></a>

#### ✅ 問4-1 給与の 15%

**問題の要約**

> テーブル Salary で、Amount の 15% を求め、「給与の15％」（％は全角にすること）という別名で取り出す。

**自分の解答（🪶 SQLite）**（2026-12-13 に正解）

```sql
SELECT
  Amount * 0.15 AS 給与の15％
FROM
  Salary
;
```

**学んだこと**

> 「列の値に対して演算を行う」の問4-1に挑戦。最初は気づかなかったけど、計算した列には AS で別名をつけておくと見やすい。あわせて、別名の ％ を全角にしているのは、半角の % が演算子（余り）と見なされてしまうから。ここはしっかり覚えておきたい。
> 「15%」を「1.15%」と間違えてしまった。数学の癖が抜けないがコードを書く時は気をつけたい。

<a id="note-sql-4-2"></a>

#### ✅ 問4-2 身長の半分

**問題の要約**

> テーブル Employees で、Height の半分を求めなさい。別名は「身長の半分」

**自分の解答（🪶 SQLite）**（2026-12-13 に正解）

```sql
SELECT
  Height / 2 AS 身長の半分
FROM
  Employees
;
```

**学んだこと**

> 「半分」が「/」だと初めて気づいた。
> 半分は、「＊0.5」をすれば問題ないと思ったのだが、問題的に間違いだったのでこの問題以降「/」を使いたい。

<a id="note-sql-4-3"></a>

#### ✅ 問4-3 体重の 3 倍引く 50

**問題の要約**

> テーブル Employees で、Weight の 3 倍から 50 を引いたものを求めなさい。別名は「体重の3倍引く50」

**自分の解答（🪶 SQLite）**（2026-12-13 に正解）

```sql
SELECT
  Weight * 3 - 50
                  AS 体重の3倍引く50
FROM
  Employees
;
```

**学んだこと**

> 「引き算」は「-」で正解だと気づいた。この問題は一発でとけた。
> 徐々にSQLでの計算の表し方が身についてきた実感がある。

<a id="note-sql-4-4"></a>

#### ✅ 問4-4 （価格＋100）の 30%

**問題の要約**

> テーブル Products で、Price に 100 を加え、その 30% を求めなさい。別名は「（価格＋100）の30％」（カッコや＋や％は全角）

**自分の解答（🪶 SQLite）**（2026-12-13 に正解）

```sql
SELECT
  (Price + 100) * 0.3 AS （価格＋100）の30％
FROM
  Products
;
```

**学んだこと**

> 「AS」と「（価格＋100）の30％」の間に「半角」のスペースを開けるのを忘れた事が、問題の不正解の原因だった。
> 計5回は見直したが、たまたま思いついたので試したのが正解だった。
> 以降は間違えに気をつけたいが、慣れた人でも見落とすことがあるらしいので少なくしてくことを努力したい。

<a id="note-sql-4-5"></a>

#### ✅ 問4-5 （数量＋200）÷3

**問題の要約**

> テーブル Sales で、Quantity に 200 を加え、3 で割ったものを求めなさい。別名は「（数量＋200）÷3」（カッコや＋や÷は全角）

**自分の解答（🪶 SQLite）**（2026-12-13 に正解）

```sql
SELECT
 (Quantity + 200) / 3 AS （数量＋200）÷3
FROM
 Sales
;
```

**学んだこと**

> 問4-5「（数量＋200）÷3」を解いた。ポイントは（）とASの間のスペース
> ２回目の答え合わせで正解。
> 少し考えればたどり着けるちょうどいい難しさだった。（）との間のスペースに気をつけたいたら解けた。

</details>

<details><summary><b>その5 列同士で演算を行う</b>（2 問）</summary>

<a id="note-sql-5-0"></a>

#### ✅ 問5-0 社員の健康状態を一覧で出してくれ

**問題の要約**

> BMI（Body Mass Index）というのは、国際的によく使われている計算法らしく「体重（kg）÷ 身長（m）の 2 乗」という式になるのだそうで、答えが 22 になるのが標準  
> 社員テーブルの名前は Employees  
> Employees の中には最新の身長と体重があります。列名はそれぞれ Weight と Height です。Height の値は cm の数字

**自分の解答（🪶 SQLite）**（2026-12-14 に正解）

```sql
SELECT
 Weight / (Height / 100) / (Height / 100) AS BMI
FROM
 Employees
;
```

**学んだこと**

> 「体重（kg）÷ 身長（m）の 2 乗」で「２乗」は同じ式を2回使うこと学べた。
> 今回の問題は、「（）」は記号にすることは忘れずに最初の実行で正解できた。

<a id="note-sql-5-5"></a>

#### ✅ 問5-5 顧客ID ＋ 会員種別の 3 乗

**問題の要約**

> テーブル Customers で、CustomerID に CustomerClassID の 3 乗を加えたものを求めなさい。

**自分の解答（🪶 SQLite）**（2026-12-14 に正解）

```sql
SELECT
 CustomerID + CustomerClassID * CustomerClassID * CustomerClassID AS 結果
FROM
 Customers
;
```

**学んだこと**

> この章の最後の問題。
> この章は最初の問題以外スラスラ解けた。
> 「何乗」の書き方は、同じコードを書いて「べき乗」すれば実行できると気づいた。

</details>

<details><summary><b>その6 文字列の連結を行う</b>（5 問）</summary>

<a id="note-sql-6-0"></a>

#### ✅ 問6-0 名札を作ってくれ

**問題の要約**

> Customers テーブルで、「様」をつけた状態でお名前を取り出す

**自分の解答（🪶 SQLite）**（2026-12-15 に正解）

```sql
SELECT
 CustomerName || '様' AS お名前
FROM
 Customers
;
```

**学んだこと**

> || は文字列をつなげる演算子。言われてみれば当たり前だけど自分では書けなかった。
> さらに、列どうしをつなげることもできると分かった。基本だけどここがあやふやだと後で困ると思う。

<a id="note-sql-6-2"></a>

#### ✅ 問6-2 E-MAIL: を前につける

**問題の要約**

> テーブル Employees の Email の前に「'E-MAIL:'」を連結

**自分の解答（🪶 SQLite）**（2026-12-15 に正解）

```sql
SELECT
  'E-MAIL:' || Email
               AS メールアドレス
FROM
  Employees
;
```

**学んだこと**

> 「文字列の連結を行う」の続きで、問6-2を解いた。解説を読んで、|| で文字列や列の値をつなげられると理解できた。
> 前と後ろに連結させるためのコードが違うことを学んだ。
> これからは間違えないと思う。

<a id="note-sql-6-3"></a>

#### ✅ 問6-3 社員名と E-MAIL をつなげて連絡先

**問題の要約**

> テーブル Employees の EmployeeName の後に「'さんの'」を連結、Email の前に「'E-MAIL:'」を連結してその 2 つをさらに連結

**自分の解答（🪶 SQLite）**（2026-12-15 に正解）

```sql
SELECT
  EmployeeName || 'さんの' ||
      'E-MAIL:' || Email AS 連絡先
FROM
  Employees
;
```

**学んだこと**

> 覚えておきたいのは、|| で文字列や列の値をつなげられるということ。6回目で正解できた。
> 結局、間違えた。
> EmployeeNameの「後」に「'さんの'」を連結、は正解できたが
> Email の前に「'E-MAIL:'」を連結の「前」を見落として順番を間違えた。
> つまり、問題をよく読むことで間違いを減らせると思う

<a id="note-sql-6-4"></a>

#### ✅ 問6-4 お得意様連絡先

**問題の要約**

> CustomerName、Address を用いて「○○様のお住まいは△△」を組み立て、「お得意様連絡先」と別名

**自分の解答（🪶 SQLite）**（2026-12-15 に正解）

```sql
SELECT
 CustomerName || '様のお住まいは' || Address AS お得意様連絡先
FROM
 Customers
;
```

**学んだこと**

> 「お得意様連絡先」の問題をやってみた。文字列の値はシングルクォーテーションで囲む。
> 今まで勉強したことの復習で、そこまで難しいとは感じなかった。

<a id="note-sql-6-5"></a>

#### ✅ 問6-5 社員血液型

**問題の要約**

> EmployeeName、BloodType を用いて「社員○○さんの血液型は△△型」を組み立て「社員血液型」と別名をつける

**自分の解答（🪶 SQLite）**（2026-12-15 に正解）

```sql
SELECT
 '社員'|| EmployeeName || 'さんの血液型は' || BloodType || '型'  AS 社員血液型
FROM
 Employees
;
```

**学んだこと**

> 2回目で正解できた。
> 先頭の文字には、「||」で囲まないことを学んだ。
> 意外と忘れるので忘れないようにしよう。

</details>

<details><summary><b>その7 集合関数を使う</b>（3 問）</summary>

<a id="note-sql-7-0"></a>

#### ✅ 問7-0 平均を教えてくれ

**問題の要約**

> 上司に  
> 「うちの商品って、平均単価いくらくらいなの？ ちょっと教えて」商品テーブルの名前は Products と言われた  
> 商品テーブルの中に商品名は ProductName という列が、単価は Priceだった。

**自分の解答（🪶 SQLite）**（2026-12-16 に正解）

```sql
SELECT
 AVG(Price) AS 平均単価
FROM
 Products
;
```

**学んだこと**

> この章は、集計関数を勉強する章。
> SQLsilverで扱われやすい論点なので理解しながらとていきたい。

<a id="note-sql-7-1"></a>

#### ✅ 問7-1 お得意様数

**問題の要約**

> テーブル Customers の顧客数を求めて、「お得意様数」と別名をつけなさい。

**自分の解答（🪶 SQLite）**（2026-12-16 に正解）

```sql
SELECT
  Count(*) AS お得意様数
FROM
  Customers
;
```

**学んだこと**

> 顧客数と聞いて、COUNTは真っ先に思いついたが数の指定がなく*までわかったのだが、「()」をつけるのを忘れた。
> 数の指定がないときは、COUNT(*)を意識しようとおもう。

<a id="note-sql-7-5"></a>

#### ✅ 問7-5 平均身長と平均体重

**問題の要約**

> テーブル Employees の Height、Weight の平均値を求め、「平均身長」、「平均体重」と別名をつける。

**自分の解答（🪶 SQLite）**（2026-12-16 に正解）

```sql
SELECT
 AVG(Height) AS 平均身長
, AVG(Weight) AS 平均体重
FROM
 Employees
;
```

**学んだこと**

> ２行のSQL文のときに付ける、「,」を付けるの忘れた。
> あー、忘れた。やってしまった。。
> 忘れないように気をつけよう。

</details>

<details><summary><b>その8 ある条件でレコードを絞り込む（1）</b>（3 問）</summary>

<a id="note-sql-8-0"></a>

#### ✅ 問8-0 身長が大きな人を教えてくれ

**問題の要約**

> 上司に頼まれました。  
> 「うちの会社でバスケットボールのチームを作ろうと思う。ついては、背の高い人をピックアップしてくれ」  
> 社員テーブルの名前は Employees です。社員テーブルの中には EmployeeName（氏名）と Height（身長）という列があります。上司の言う「背の高い」は 180cm 以上のことのようです。

**自分の解答（🪶 SQLite）**（2026-12-16 に正解）

```sql
SELECT
 EmployeeName AS 氏名
FROM
 Employees
WHERE
 Height >= 180
;
```

**学んだこと**

> WHERE句を学ぶ章だ。
> この章で厄介なのは、記号だ。以上、以下などの記号の方向を間違えないことを心がけたい。
> この問題でも早速間違えた。

<a id="note-sql-8-4"></a>

#### ✅ 問8-4 2007 年 6 月 1 日以降の売上

**問題の要約**

> テーブル Sales から SaleDate が 2007 年 6 月 1 日以降の SaleID を取り出しなさい。SaleDate の表記は「2007-06-01」

**自分の解答（🪶 SQLite）**（2026-12-16 に正解）

```sql
SELECT
 SaleID
FROM
 Sales
WHERE
 SaleDate >= '2007-06-01'
;
```

**学んだこと**

> 問題文を読んで選択リストはどれか悩んだ。
> 「SaleDate の表記は「2007-06-01」ここで、SaleIDが選択リストとわかった。
> 問題文を読むときは消去法で読んでいきたい。

<a id="note-sql-8-5"></a>

#### ✅ 問8-5 身長 170 以上かつ体重 60 以上

**問題の要約**

> テーブル Employees から Height が 170 以上、Weight が 60 以上の EmployeeName、Height、Weight を取り出す。

**自分の解答（🪶 SQLite）**（2026-12-16 に正解）

```sql
SELECT
 EmployeeName
,Height
,Weight
FROM
 Employees
WHERE
 Height >= 170
AND
 Weight >= 60
;
```

**学んだこと**

> この章最後の問題。
> WHERE句にANDをつけるの忘れてた。
> ANDをつけるように気をつけていきたい。

</details>

<details><summary><b>その9 ある条件でレコードを絞り込む（2）</b>（6 問）</summary>

<a id="note-sql-9-0"></a>

#### ✅ 問9-0 「〜子」という名前の人の人数を教えてくれ

**問題の要約**

> 上司の命令で、Employees テーブルから、EmployeeName のあいまい検索で絞り込み、子のつく社員の人数を求める

**自分の解答（🪶 SQLite）**（2026-12-16 に正解）

```sql
SELECT
 COUNT(*) AS 子のつく社員の人数
FROM
 Employees
WHERE
 EmployeeName LIKE '%子'
;
```

**学んだこと**

> ここで、LIKEが出てきた。
> 別名があまり分からなかったので、これから見極められるように勉強を進めていきたい。

<a id="note-sql-9-1"></a>

#### ✅ 問9-1 株式会社を含む顧客名

**問題の要約**

> テーブル Customers から CustomerName に '株式会社' を含む CustomerName を取り出しなさい。

**自分の解答（🪶 SQLite）**（2026-12-18 に正解）

```sql
SELECT
  CustomerName AS 会社名
FROM
  Customers
WHERE
  CustomerName
            LIKE '%株式会社%'
;
```

**学んだこと**

> 「LIKE」「％」がでてきた。
> 今も機能が曖昧なのでこの章で学んでいきたい。

<a id="note-sql-9-2"></a>

#### ✅ 問9-2 「ー」を含む社員の平均身長

**問題の要約**

> テーブル Employees から EmployeeName に 'ー' を含むレコードの Height の平均を求めなさい。

**自分の解答（🪶 SQLite）**（2026-12-18 に正解）

```sql
SELECT
  AVG(Height) AS 平均身長
FROM
  Employees
WHERE
  EmployeeName
            LIKE '%ー%'
;
```

**学んだこと**

> 「LIKE」は慣れた。
> でもなぜか文章から列名を読み取るのがやや難しい。何度も慣れるしかない。

<a id="note-sql-9-3"></a>

#### ✅ 問9-3 株式会社を含まない顧客数

**問題の要約**

> テーブル Customers から CustomerName に '株式会社' を含まないレコードの件数を求めなさい。

**自分の解答（🪶 SQLite）**（2026-12-18 に正解）

```sql
SELECT
  COUNT(*) AS 顧客数
FROM
  Customers
WHERE
  CustomerName
        NOT LIKE '%株式会社%'
;
```

**学んだこと**

> 含まないコードを最初は「LIKE NOT」と書いてしまった。
> 調べてみたら、英語の会話表現（It's not like〜）」かで覚え方がスッキリした。次回解くときは気をつけたい。

<a id="note-sql-9-4"></a>

#### ✅ 問9-4 「リ」を含み身長 160 以下

**学んだこと**

> LIKEの打ち方わかった。
> 文章からどれが列名であるかも感覚掴めてきた。
> どんどん問題を解いて感覚を掴んでいきたい。

<a id="note-sql-9-5"></a>

#### ✅ 問9-5 株式会社以外で江戸川区の顧客

**問題の要約**

> テーブル Customers から CustomerName に '株式会社' を含まず、Address に '江戸川区' を含むレコードを取り出しなさい。

**自分の解答（🪶 SQLite）**（2026-12-18 に正解）

```sql
SELECT
 *
FROM
 Customers
WHERE
 CustomerName NOT LIKE '%株式会社%'
AND
 Address LIKE '%江戸川区%'
;
```

**学んだこと**

> レコードを取り出しなさい。のところで、SELECT *に気遣いないといけないのは今回で初めてなので今後気をつけようと思う。

</details>

<details><summary><b>その10 列の値に条件を設定する</b>（6 問）</summary>

<a id="note-sql-10-0"></a>

#### ✅ 問10-0 単価別にランク付けしてみてくれ

**問題の要約**

> 商品テーブルの名前は Products です。商品テーブルの中に、商品名は ProductName という列が、単価は Price という列があります。ランク付けは、1000 円未満を「C」、1000 円以上 2000 円未満を「B」、それ以上を「A」とします。

**自分の解答（🪶 SQLite）**（2026-12-19 に正解）

```sql
SELECT
 ProductName AS 商品名
,CASE
  WHEN Price < 1000 THEN 'C'
  WHEN Price < 2000 THEN 'B'
  ELSE 'A'
END AS ランク
FROM
 Products
;
```

**学んだこと**

> CASE式の登場。
> 初めて触るので、最初はほとんど意味わからず解いた。
> CASE
>     WHEN 条件1 THEN 値1
>     WHEN 条件2 THEN 値2
>     ELSE 値3
> END
> という「型」は、覚えた。

<a id="note-sql-10-1"></a>

#### ✅ 問10-1 身長でランク分け

**問題の要約**

> テーブル Employees を身長によって 160 未満を「A」、160 以上 170 未満を「B」、170 以上 180 未満を「C」、180 以上を「D」にランク分けし、EmployeeNameと「ランク」を表示

**自分の解答（🪶 SQLite）**（2026-12-19 に正解）

```sql
SELECT
  EmployeeName AS 社員名
, CASE
    WHEN Height < 160 THEN 'A'
    WHEN Height < 170 THEN 'B'
    WHEN Height < 180 THEN 'C'
    ELSE 'D'
  END AS ランク
FROM
  Employees
;
```

**学んだこと**

> 「列の値に条件を設定する」の問10-1に挑戦。CASE と END はセットで、先に両方書いておくと書き忘れない。
> これが今日いちばんの学び。似た SQL を別のテーブルでも書いて試してみたい。

<a id="note-sql-10-2"></a>

#### ✅ 問10-2 給与額でランク分け

**問題の要約**

> Salary テーブルから、給与ID とランクを取り出す（CASE 式を使う）

**自分の解答（🪶 SQLite）**（2026-12-20 に正解）

```sql
SELECT
  SalaryID AS 給与ID
, CASE
    WHEN Amount < 150000 THEN 'D'
    WHEN Amount < 300000 THEN 'C'
    WHEN Amount < 500000 THEN 'B'
    ELSE 'A'
  END AS ランク
FROM
  Salary
;
```

**学んだこと**

> CASE式がまだ覚えられない。
> 「else」がどんな意味か初めてしった。意味→「他に」
> 「THEN」は、多分「そのとき」だと思う。
> 覚えよう！

<a id="note-sql-10-3"></a>

#### ✅ 問10-3 体重でランク分け

**問題の要約**

> テーブル Employees を体重によって 60 未満を「A」、60 以上 70 未満を「B」、70 以上 80 未満を「C」、80 以上を「D」にランク分けし、EmployeeName、ランクを表示

**自分の解答（🪶 SQLite）**（2026-12-20 に正解）

```sql
SELECT
  EmployeeName AS 社員名
, CASE
    WHEN Weight < 60 THEN 'A'
    WHEN Weight < 70 THEN 'B'
    WHEN Weight < 80 THEN 'C'
    ELSE 'D'
  END AS ランク
FROM
  Employees
;
```

<a id="note-sql-10-4"></a>

#### ✅ 問10-4 数量でランク分け

**問題の要約**

> テーブル Sales を Quantity によって、10 以上を「A」、10 未満を「B」にランク分けし、SaleID（「販売ID」という別名をつける）、ランクを表示

**自分の解答（🪶 SQLite）**（2026-12-20 に正解）

```sql
SELECT
 SaleID AS 販売ID
  ,CASE
   WHEN Quantity >= 10 THEN 'A'
  ELSE 'B'
 END AS ランク
FROM
 Sales
;
```

**学んだこと**

> 今の私にはちょっと難しい問題だ。
> 「10 以上を「A」、10 未満を「B」にランク分け」の書き方を学んだ。
> この問題は一瞬、2行で書くと思ったが、1行で書くのだとびっくりした。

<a id="note-sql-10-5"></a>

#### ✅ 問10-5 社員名・身長・ランク

**問題の要約**

> Employees テーブルから、社員名・身長とランクを取り出す（CASE 式を使う）

**自分の解答（🪶 SQLite）**（2026-12-20 に正解）

```sql
SELECT
 EmployeeName AS 社員名
,Height AS 身長
,CASE
  WHEN Height < 160 THEN 'A'
  WHEN Height < 170 THEN 'B'
  WHEN Height < 180 THEN 'C'
 ELSE 'D'
END AS ランク
FROM
 Employees
;
```

**学んだこと**

> やっと慣れてきた。もう一度解いてみる。
> CASE、THEN、ELSE、END、それぞれの位置がわかってきた。
> あとは、列を瞬時にわかるように何度も練習していきたい。

</details>

<details><summary><b>その11 グループ単位で集計する</b>（3 問）</summary>

<a id="note-sql-11-0"></a>

#### ✅ 問11-0 都道府県別の顧客数を教えてくれ

**問題の要約**

> 「都道府県別に、それぞれ何人ずつ顧客がいるのか教えてくれ」  
> 顧客テーブルの名前は Customers です。顧客テーブルの中に、都道府県は PrefecturalID という列があります。

**自分の解答（🪶 SQLite）**（2026-12-22 に正解）

```sql
SELECT
 PrefecturalID AS 都道府県
,COUNT(*) AS 顧客数
FROM
 Customers 
GROUP BY
 PrefecturalID
;
```

<a id="note-sql-11-4"></a>

#### ✅ 問11-4 血液型ごとの平均身長・平均体重

**問題の要約**

> テーブル Employees を BloodType（「血液型」と別名をつける）でグループ化し、Height、Weight の平均値（それぞれ別名は「平均身長」、「平均体重」とする）

**自分の解答（🪶 SQLite）**（2026-12-22 に正解）

```sql
SELECT
 BloodType AS 血液型
,AVG(Height) AS 平均身長
,AVG(Weight) AS 平均体重
FROM
 Employees
GROUP BY
 BloodType
;
```

<a id="note-sql-11-5"></a>

#### ✅ 問11-5 社員ごとの支給回数と平均支給額

**問題の要約**

> テーブル Salary を EmployeeID（別名は「社員ID」）でグループ化し、レコード数（別名は「支給回数」）、Amount の平均値（別名は「平均支給額」）

**自分の解答（🪶 SQLite）**（2026-12-22 に正解）

```sql
SELECT
 EmployeeID AS 社員ID
,COUNT(*) AS 支給回数
,AVG(Amount) AS 平均支給額
FROM
 Salary
GROUP BY
 EmployeeID
;
```

**学んだこと**

> この章の最終問題は初回で正解にできた。
> EmployeeIDの別名、COUNTの入れ忘れなし、集合関数、今までの間違ったところを間違えずに初回で正解にできた。
> この調子で続けていきたい。

</details>

<details><summary><b>その12 グループ単位で集計した結果を絞り込む（1）</b>（3 問）</summary>

<a id="note-sql-12-0"></a>

#### ✅ 問12-0 顧客数が3人以上の都道府県を教えてくれ

**問題の要約**

> 「この前の都道府県別顧客数だけど、顧客数が 3 人以上の都道府県だけを出してくれ」  
> 顧客テーブルの名前は Customers です。顧客テーブルの中に、都道府県は PrefecturalID という列があります。

**自分の解答（🪶 SQLite）**（2026-12-22 に正解）

```sql
SELECT
 PrefecturalID AS 都道府県
,COUNT(*) AS 顧客数
FROM
 Customers
GROUP BY
 PrefecturalID
HAVING
 COUNT(*) >= 3
;
```

**学んだこと**

> HAVINGのを扱う章。
> HAVING の合図になる言い方
> 「〜数が ○ 以上の〜だけ」
> 「合計が ○ を超える〜」
> 「平均が ○ 未満の〜」
> 「○ 件以上ある〜」
> となるので、ほとんどがGROUPBYとセットになるのでは、、

<a id="note-sql-12-4"></a>

#### ✅ 問12-4 10 人以上いる血液型

**問題の要約**

> n

**自分の解答（🪶 SQLite）**（2026-12-25 に正解）

```sql
SELECT
 BloodType AS 血液型
,COUNT(*) AS データ件数
FROM
 Employees
GROUP BY
 BloodType
HAVING
 COUNT(*) >= 10
```

<a id="note-sql-12-5"></a>

#### ✅ 問12-5 数量合計 100〜200 の商品

**問題の要約**

> テーブル Sales を ProductID でグループ化したとき、Quantity の合計が 100 以上かつ 200 以下の ProductID（別名は「商品ID」）、Quantity 合計（別名は「数量合計」）を表示

**自分の解答（🪶 SQLite）**（2026-12-25 に正解）

```sql
SELECT
 ProductID AS 商品ID
,SUM(Quantity) AS 数量合計
FROM
 Sales
GROUP BY
 ProductID
HAVING
 SUM(Quantity) >= 100
  AND
 SUM(Quantity) <= 200
```

**学んだこと**

> なぜか簡単にとけた。
> COUNT(*)、HAVING、他も間違えることなく書けた。
> 少し間違えそうになったのが2行の列を書く時の「,」を忘れるところだった。

</details>

<details><summary><b>その13 グループ単位で集計した結果を絞り込む（2）</b>（1 問）</summary>

<a id="note-sql-13-0"></a>

#### 🔄 問13-0 法人客の数が2人以上の都道府県を教えてくれ

**学んだこと**

> 流石に一発で正解できなかった。
> 都道府県別がGROUP BYの関数で扱うのは感覚としては無いけど、これから感覚を身につけていきたい。
> 「会員種別が法人の」で、WHEREで扱うのもこれから感覚つけていきたい。

</details>

<details><summary><b>第3章 その1 副問い合わせを使う</b>（4 問）</summary>

<a id="note-sql-3-1-0"></a>

#### 🔄 問3-1-0 販売数量がゼロの商品を教えてくれ

**学んだこと**

> ここからさらに難易度が上がった感じがする。
> これかは含まれないもの、複数のテーブル、これらの要素が組み合わさった問題が出てくる。
> 早く慣れてスラスラ解けるようになりたい

<a id="note-sql-3-1-2"></a>

#### 🔄 問3-1-2 数量 100 以上の売上と顧客名

**学んだこと**

> この問題文から、（）内のCustomersまで推測しないといけないのは結構難しい。
> この問題だけなのか、ここから同じような問題でも推測しないといけないのかわからないが、解きながら感覚をつけていきたい

<a id="note-sql-3-1-3"></a>

#### 🔄 問3-1-3 合計 100 個以上売れた商品

**学んだこと**

> 問題文からGROUP BYを読み取れなかった。
> やはり、問題文を省いてきたので慣れるしかないと感じた

<a id="note-sql-3-1-4"></a>

#### 🔄 問3-1-4 第1問に最高給与額も表示

**学んだこと**

> 相関副問合せが複数存在する問題。
> 最初は戸惑ったが、慣れてくると簡単だと思う。問題文に相関副問合せの問題、の説明があればすぐ解けるんだが、

</details>

</details>

<details><summary><h3>🐬 MySQL（0 問）</h3></summary>

まだ 🐬 MySQL で解いて載せた問題はありません。

</details>

<details><summary><h3>🐘 PostgreSQL（0 問）</h3></summary>

まだ 🐘 PostgreSQL で解いて載せた問題はありません。

</details>

<details><summary><h3>🔴 Oracle（4 問）</h3></summary>

<details><summary><b>第3章 その1 副問い合わせを使う</b>（4 問）</summary>

<a id="note-sql-3-1-0-oracle"></a>

#### 🔄 問3-1-0 販売数量がゼロの商品を教えてくれ

**問題の要約**

> 上司に頼まれました。  
> 「ひょっとして全然売れてない商品があるんじゃないか？　今まで一度も販売されたことがない商品の一覧を出してくれ」  
> 商品テーブルの名前は Products です。今までの販売に関するデータは販売テーブルに入っています。販売テーブルの名前は Sales です。販売テーブルの中に、販売数量は Quantity という列があります。また、2つのテーブルには ProductID があります。さて、どのようにすればいいでしょうか。

**自分の解答（🔴 Oracle）**（2026-12-26 に正解）

```sql
SELECT
 *
FROM
 Products
WHERE
 ProductID NOT IN
 (
  SELECT
   ProductID
  FROM
   Sales
)
;
```

**学んだこと**

> ここからさらに難易度が上がった感じがする。
> これかは含まれないもの、複数のテーブル、これらの要素が組み合わさった問題が出てくる。
> 早く慣れてスラスラ解けるようになりたい

<a id="note-sql-3-1-2-oracle"></a>

#### 🔄 問3-1-2 数量 100 以上の売上と顧客名

**問題の要約**

> テーブル Sales の Quantity が 100 以上のレコードを取り出し、SaleID、Quantity、CustomerID、CustomerName を表示しなさい。

**自分の解答（🔴 Oracle）**（2026-12-28 に正解）

```sql
SELECT
  SaleID
, Quantity
, CustomerID
, (
   SELECT
     CustomerName
   FROM
     Customers
   WHERE
     CustomerID = Sales.CustomerID
  ) AS 顧客名
FROM
  Sales
WHERE
  Quantity >= 100
;
```

**学んだこと**

> この問題文から、（）内のCustomersまで推測しないといけないのは結構難しい。
> この問題だけなのか、ここから同じような問題でも推測しないといけないのかわからないが、解きながら感覚をつけていきたい

<a id="note-sql-3-1-3-oracle"></a>

#### 🔄 問3-1-3 合計 100 個以上売れた商品

**問題の要約**

> テーブル Products から Sales で Quantity の合計が 100 以上のレコードを取り出し、ProductID、ProductName を表示しなさい。

**自分の解答（🔴 Oracle）**（2026-12-28 に正解）

```sql
SELECT
  ProductID
, ProductName
FROM
  Products
WHERE
  ProductID IN
  (
   SELECT
     ProductID
   FROM
     Sales
   GROUP BY
     ProductID
   HAVING
     SUM(Quantity) >= 100
  )
;
```

**学んだこと**

> 問題文からGROUP BYを読み取れなかった。
> やはり、問題文を省いてきたので慣れるしかないと感じた

<a id="note-sql-3-1-4-oracle"></a>

#### 🔄 問3-1-4 第1問に最高給与額も表示

**問題の要約**

> テーブル Employees から各 EmployeeID について、Salary の Amount の最高が 300,000 以上のデータを取り出し、EmployeeID、EmployeeName を表示しながらも  
> Amount の最高額（別名は「最高給与額」）も表示するよう変更しなさい。←今回の論点

**自分の解答（🔴 Oracle）**（2026-12-29 に正解）

```sql
SELECT
  EmployeeID
, EmployeeName
, (
   SELECT
     MAX( Amount )
   FROM
     Salary
   WHERE
     EmployeeID = Employees.EmployeeID
  ) AS 最高給与額
FROM
  Employees
WHERE
  EmployeeID IN
  (
   SELECT
     EmployeeID
   FROM
     Salary
   GROUP BY
     EmployeeID
   HAVING
     MAX(Amount) >= 300000
  )
;
```

**学んだこと**

> 相関副問合せが複数存在する問題。
> 最初は戸惑ったが、慣れてくると簡単だと思う。問題文に相関副問合せの問題、の説明があればすぐ解けるんだが、

</details>

</details>

<details><summary><h3>🟦 SQL Server（0 問）</h3></summary>

まだ 🟦 SQL Server で解いて載せた問題はありません。

</details>

[↑ 目次へ](#toc)

---

教材の問題文・解説・模範解答は著作権に配慮して掲載していません（載せているのは自分の言葉での要約と、自分で書いて正解した解答コードだけです）。

[← ポートフォリオのトップへ](README.md)
