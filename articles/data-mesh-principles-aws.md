---
title: "データメッシュとは？4つの原則とAWSでの構成例を図で整理する"
emoji: "🧩"
type: "tech"
topics: ["データメッシュ", "データ基盤", "AWS", "DataZone", "lakeformation"]
published: true
---


データメッシュ（Data Mesh）は、データ基盤を中央のデータチームだけで担うのをやめ、業務ドメインごとのチームが自分たちのデータを「プロダクト」として持ち、提供する考え方です。この記事では、次の3点を整理します。

- なぜ中央集権型のデータ基盤がボトルネックになりやすいのか
- データメッシュの4つの原則と、それぞれの役割
- AWSで組む場合の代表的な構成（AWSの公式ガイダンスにある3つの選択肢）

データメッシュは特定の製品や技術の名前ではありません。したがって「何を導入すればデータメッシュになるか」ではなく、「誰が何に責任を持つか」の話として読んでください。

## 🧭 データメッシュとは

データメッシュは、2019年にZhamak Dehghani（Thoughtworks）が記事「[How to Move Beyond a Monolithic Data Lake to a Distributed Data Mesh](https://www.martinfowler.com/articles/data-monolith-to-mesh.html)」で提唱した、分析用データのための組織・アーキテクチャの考え方です。一言でいうと、**データを生み出す業務ドメインのチームが、そのデータの品質と提供に責任を持つ**ということです。

たとえば注文、配送、顧客といった業務ごとにチームがあるなら、注文データは注文チームが、配送データは配送チームが、他のチームが使える形に整えて公開します。中央のデータチームが全ドメインのデータを集めて加工する形から、各ドメインが分担する形に変わります。

![従来とデータメッシュの違い。左は、注文・配送・顧客のデータを中央データチームがまとめて担当し、利用者に提供する。右は、注文・配送・顧客の各チームが自分のデータをデータプロダクトとして公開し、利用者が直接使う](/images/data-mesh/01-compare.png)

左が従来の形で、データは必ず中央データチームを通ります。右がデータメッシュで、各ドメインチームが自分のデータをデータプロダクトとして公開し、利用者はそれを直接使います。

Dehghani自身も、[2020年の記事](https://martinfowler.com/articles/data-mesh-principles.html)で、データメッシュは特定のツールや手順の処方箋ではなく、技術に依存しないモデルだと述べています。原則は変わらず、それを実現する実践や技術は時間とともに変わる、という整理です。

## 🚧 中央集権型のデータ基盤の何が問題か

[2019年の最初の記事](https://www.martinfowler.com/articles/data-monolith-to-mesh.html)では、従来のデータレイクやデータウェアハウスを「集中的で、一枚岩で、ドメインに依存しない（domain agnostic）」ものと表現し、次のような課題を挙げています。

![中央集権型のデータ基盤の課題。業務ドメインのデータが、中央データチームの取り込み・加工・提供の1本のパイプラインを通って利用者に届く。課題Aは所有の分断、Bは依頼の集中、Cは変更の波及](/images/data-mesh/02-problem.png)

図のA〜Cが、次の3つの課題に対応しています。

- **A. 所有の分断**：データを生む業務チームと、データ基盤を運用する中央チームが別々になり、データの所有がドメインから切り離される
- **B. 依頼の集中**：データの種類と利用者が増えるほど、中央チームへの依頼が集まり、利用者が待たされる。記事は、このモデルが「ドメインが豊富で、データソースが多く、利用者も多様な企業」では破綻すると述べている
- **C. 変更の波及**：パイプラインが処理の段階（取り込み、加工、提供）で分割されていて、新しい機能の追加という変更の単位と合わない。記事は、基盤全体が変更の最小単位になってしまうと指摘している

:::message
**A. 所有の分断の何が問題か**

データの意味を知っている人と、データを加工する人が別になることです。次の3つが起きます。例は、説明のための想定です。

1. **意味の取り違え**：注文データの「ステータス=3」がキャンセルなのか、返品も含むのかは、注文チームしか正確に知りません。意味を知らない中央チームが加工すると、集計の誤りに気づきにくくなります。
2. **変更の影響が見えない**：注文チームは自分のアプリの都合で列名や形式を変えます。その変更が下流のパイプラインやレポートを壊すことは、変えた本人には見えません。壊れたあとに、中央チームが気づいて原因を確認することになります。
3. **問い合わせが中央に集まる**：データの意味や不具合の確認が、すべて中央チームを経由します。これが課題B（依頼の集中）につながります。

Dehghaniの[2019年の記事](https://www.martinfowler.com/articles/data-monolith-to-mesh.html)も、ドメインから切り離された「disconnected source teams」と、手が回らなくなった中央チームを課題として挙げています。
:::

つまりデータメッシュは、ツールの性能不足ではなく、**組織とデータの持ち方の問題**に対する答えとして出てきた考え方です。

## 🧩 データメッシュの4つの原則

データメッシュは4つの原則で説明されます。2020年の記事「[Data Mesh Principles and Logical Architecture](https://martinfowler.com/articles/data-mesh-principles.html)」では、この4つが「必要かつ十分」だと述べられています。

![データメッシュの全体像。上から、全社ルールを自動適用する連邦型ガバナンス（④）、データを所有しデータプロダクトとして提供する注文・配送・顧客の3ドメイン（①②）、各ドメインに道具を提供するセルフサービス型データ基盤（③）、データ利用者が並ぶ](/images/data-mesh/03-overview.png)

図の丸数字は、これから説明する4つの原則に対応しています。①ドメインチームがデータを所有し、②データプロダクトとして提供します。それを③共通基盤が下から支え、④共通ルールが上から整えます。

### ① ドメイン指向の所有

データを生み出す業務チーム（注文、配送など）が、そのデータの品質と提供に責任を持ちます。原則の正式名は「domain-oriented decentralized data ownership and architecture」です。

ポイントは、データ処理の区切り方を変えることです。従来は「取り込み、加工、提供」という処理の段階で分けていましたが、データメッシュではドメインで分けます。パイプラインは、ドメインの内部実装になります。

### ② プロダクトとしてのデータ

データを、他のチームが使う「プロダクト」として公開します。Dehghaniの[2019年の記事](https://www.martinfowler.com/articles/data-monolith-to-mesh.html)は、データプロダクトの性質として次のような点を挙げています。

- 見つけやすい（discoverable）
- 場所や参照方法が決まっている（addressable）
- 信頼できる（trustworthy and truthful）
- 意味や構文が自己記述されている（self-describing semantics and syntax）
- 全社標準に沿って相互運用できる（interoperable）
- 安全で、アクセス制御が効いている（secure）

[2020年の記事](https://martinfowler.com/articles/data-mesh-principles.html)では、データプロダクトを「コード」「データとメタデータ」「インフラ」をまとめた単位として説明しています。メタデータには、ドキュメント、スキーマ（意味と構文の宣言）、品質指標などが含まれます。図ではこれを「スキーマ・SLA・ドキュメント」とまとめて表しました。

### ③ セルフサービス型データ基盤

各ドメインが自力でパイプラインやストレージを作れるように、共通の基盤をプラットフォームチームが用意します。2020年の記事は、チームが自律的にデータプロダクトを持てる唯一の方法は、インフラの高い抽象度での利用だと述べています。

基盤が提供する機能として、記事はスケーラブルなストレージ、データプロダクトのスキーマ、パイプラインの宣言とオーケストレーション、データの系譜（lineage）などを挙げています。

### ④ 連邦型の計算ガバナンス

命名、セキュリティ、相互運用性など、全社で共通にするルールを決め、できるだけ自動で適用します。「連邦型（federated）」は、ドメインの自律性を保ちながら、全体で守るルールを合議で決めることを指します。ルールを決める場には、ドメインのデータプロダクトオーナーとプラットフォームのオーナーが参加します。

「計算（computational）」は、ルールをドキュメントで配るのではなく、プラットフォームが自動で実行することを指します。たとえば品質やSLOの仕様は、全社標準に従って書かれ、プラットフォームによって自動で検証されます。人手の確認に頼らない点が、従来の中央管理との違いです。

## 🤝 データ収集、加工は各チームがやるのか

よく出る疑問が、「データの収集、加工も各ドメインチームがやるのか」というものです。答えは、**データの収集・加工・品質管理から公開までは各ドメインの責任ですが、そのための道具はプラットフォームチームが用意する**です。

| 役割 | 担当すること |
| --- | --- |
| ドメインチーム | 何をどう集めて加工するか（業務知識が必要な部分） |
| プラットフォームチーム | 誰でも簡単に作れる共通基盤（技術的に共通化できる部分） |

取り込みツール、パイプラインのテンプレート、ストレージ、カタログといった部品はプラットフォームチームが提供し、ドメインチームはそれを使って自分のパイプラインを組みます。中央チームがすべての収集処理を引き受けるやり方との違いは、ここにあります。

## ☁️ AWSで組む場合の構成例

AWSの規範ガイダンス（[AWS offerings for data mesh](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-data-mesh/aws-offerings-data-mesh.html)）には、データメッシュを実装する選択肢として、次の3つが紹介されています。

| 選択肢 | 中心になるもの |
| --- | --- |
| [Amazon DataZone](https://docs.aws.amazon.com/datazone/latest/userguide/what-is-datazone.html) | データを探して、共有・管理するマネージドサービス |
| [data.all](https://data-dot-all.github.io/dataall) | オープンソースのデータマーケットプレイス |
| [AWS Lake Formation](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html) | Glue Data Catalogのデータへのアクセスを管理 |

どの選択肢でも、構成の骨格は共通しています。データを作るドメインごとのアカウント（プロデューサー）と、データを使うコンシューマーアカウント、そして中央のガバナンスアカウントです。

![AWSでデータメッシュを組む場合の構成図。上に中央ガバナンスアカウント（DataZone、data.all、Lake Formationのいずれか）、下に注文・配送のプロデューサーアカウントとコンシューマーアカウントが並び、1データプロダクトを作る、2カタログに公開、3検索してアクセスを申請、4所有者が承認、5承認後に利用、の順に流れる](/images/data-mesh/04-aws.png)

図の番号は、次の流れの番号に対応しています。

1. 各ドメインが、自分のアカウントでS3やGlueを使ってデータプロダクトを作る
2. 中央のガバナンスアカウントのカタログに公開する（DataZoneではビジネスカタログ、Lake FormationではGlue Data Catalog）
3. 利用者がカタログで探し、アクセスを申請する
4. DataZoneとdata.allでは、データの所有者が申請を承認する。Lake Formationでは、Lake Formationが中央のData Catalogの項目へのアクセスを管理する
5. 承認されると、コンシューマーアカウントのAthenaなどでデータを使える

なお、ここで示したのは公式ガイダンスが示す構成の骨格です。実際に使うサービスは、組織の要件によって変わります。

## ⚖️ 使いどころと注意点

最後に、導入を考えるときの見方を整理します。ここは公式ドキュメントの記述をもとにした筆者の整理です。

- **向いているのは、ドメインが多く、データの種類と利用者も多い組織**：Dehghaniが課題として挙げたのは、まさにこの条件で中央チームが詰まるという点でした。ドメインが少なく、中央チームで回っているなら、無理に分散する理由は小さいはずです
- **ツールの導入だけではデータメッシュにならない**：DataZoneなどを入れても、ドメインが自分のデータに責任を持たなければ、中央集権のままです。4つの原則のうち、①と②は組織の話です
- **ドメインチームにも新しい責務が生まれる**：データの品質やドキュメントを維持する負担は、ドメインに移ります。③の基盤が、この負担を下げられるかが鍵になります

## 参考資料

- [How to Move Beyond a Monolithic Data Lake to a Distributed Data Mesh（Zhamak Dehghani、2019年5月）](https://www.martinfowler.com/articles/data-monolith-to-mesh.html)
- [Data Mesh Principles and Logical Architecture（Zhamak Dehghani、2020年12月）](https://martinfowler.com/articles/data-mesh-principles.html)
- [AWS offerings for data mesh - AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-data-mesh/aws-offerings-data-mesh.html)
- [What is Amazon DataZone? - Amazon DataZone](https://docs.aws.amazon.com/datazone/latest/userguide/what-is-datazone.html)
- [What is AWS Lake Formation? - AWS Lake Formation](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html)
- [data.all（公式ドキュメント）](https://data-dot-all.github.io/dataall)
- [Build an enterprise data mesh with Amazon DataZone, AWS CDK, and AWS CloudFormation - AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/build-enterprise-data-mesh-amazon-data-zone.html)
