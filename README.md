## 自己紹介

アプリケーション開発を約6年半続けてきたエンジニアです。

インフラに関心を持ったきっかけは、研究機関向けのWebサービスを一人で作った案件です。納品先がクラウドかオンプレミスか決まらない中で、アプリケーション全体をDockerコンテナで構成しました。最後はオンプレミスへ、構成をほぼ変えずに納品できました。動かす環境まで自分で設計しておくと、後から条件が変わっても対応しやすいことを実感しました。

今後はAWSのインフラの構築と運用、CI/CDを専門にしていきたいと考えています。

## 技術と経験年数

経験年数はその技術を使った案件の期間を合計したものです。案件の期間が重なっているため、合計は在籍期間を超えます。

### インフラとCI/CD

| 技術 | 経験年数 | 担当した内容 |
|---|---|---|
| AWS（ECS、ALB、EC2、ECR、Systems Manager） | 約2年 | コンテナの実行環境の構築とデプロイ |
| AWS（Lambda、API Gateway） | 約4か月 | 本番環境の構築 |
| GitHub Actions | 約2年 | テスト、脆弱性チェック、デプロイの自動化 |
| Dependabot、Trivy | 約2年 | 依存ライブラリとDockerイメージの脆弱性チェック |
| Docker | 約2年 | EC2とECSでの実行環境の構築 |
| Terraform | 業務経験なし | ポートフォリオでステージングと本番の環境を構築 |

### アプリケーション開発

| 技術 | 経験年数 |
|---|---|
| Python | 約6年半（全案件で使用） |
| TypeScript、React | 約5年 |
| Django | 約2年 |

## ポートフォリオ

詳しい構成や設計の理由は、それぞれのリポジトリのREADMEに書いています。

| リポジトリ | 内容 | 主な技術 |
|---|---|---|
| [realtime-chat-aws](https://github.com/horohoro-dev/realtime-chat-aws) | 前職で開発したチャット機能を、今の自分ならどう作るか考えてAWS上に作り直したチャットサービス。Terraformでステージングと本番の環境を構築し、テストとデプロイをGitHub Actionsで自動化 | AWS（ECS on Fargate、RDS、ElastiCache、CloudFront、WAF）、Terraform、GitHub Actions、Django、React |
| [django-er-mermaid](https://github.com/horohoro-dev/django-er-mermaid) | Djangoのmodels.pyを解析して、MermaidのER図とデータ辞書を生成するライブラリ | Python、Django |

<!--
TODO: realtime-chat-awsの構成図の画像をここに貼る
- mainブランチにある画像を読み込む（作業中のブランチの画像は消えることがある）
- AWSのアカウントID、ドメイン名、IPアドレスが図に入っていないことを確かめる
- GitHubのダークモードで線が見えるように、背景を白にして書き出す
-->

## 資格

- AWS Certified Solutions Architect - Associate（SAA）
- AWS Certified SysOps Administrator - Associate（SOA）
- AWS Certified Developer - Associate（DVA）
- AWS Certified Cloud Practitioner（CLF）

## 職務経歴

### 島津トラステック株式会社：2020年4月〜2026年10月（退職済み）

- 雇用形態：正社員

複数の案件を並行して担当したり、同じ案件に間を空けて参加したりしました。そのため期間はおおよその長さで書いています。案件は新しいものから順に並べています。

#### 1. 研究機関向けの測定データ解析Webサービスの開発（1年）

研究者が測定機器から出力したCSVなどのデータを取り込み、解析結果を表示するWebサービスです。

- 役割：実装を一人で担当（インフラ、CI/CD、バックエンド、フロントエンド）
- 技術：Python、Django、React、TypeScript、Vite、Ant Design、Docker、AWS（EC2、ECR、Systems Manager）、GitHub Actions、Vitest

担当業務

- EC2上にDockerコンテナによるアプリケーションの実行環境を構築
- GitHub ActionsによるCI/CDの構築
  - Vitestによるテストの自動実行
  - DependabotとTrivyによる脆弱性チェック（依存ライブラリとDockerイメージ）
  - EC2へのデプロイの自動化（ECRにイメージをpushし、SSM Run Command（EC2の中でコマンドを実行するAWSの機能）でコンテナを入れ替え）
  - OIDCによるAWSへの認証（長期間有効なアクセスキーとSSHの鍵を使わない）
- DjangoとReactによる画面とAPIの実装
- オンプレミスへの納品の準備
  - 環境構築の手順書の作成と、手順書どおりに社内のVMware上のLinuxで同じ環境を構築
  - Dockerイメージを`docker save`でtarファイルにして持ち込めるように用意

工夫した点

- 納品先がクラウドかオンプレミスかは、しばらく決まっていませんでした。ECSで組むとAWSでしか動かない構成になるため、EC2の上でDockerコンテナを動かす構成を選びました。どちらに決まっても後から変える部分が少なくなるようにするためです
- 最終的にはオンプレミスに決まり、構成をほぼ変えずに納品できました

#### 2. グループ会社向けの社内棚卸しWebツールの開発（1年）

グループ会社内の資産や利用状況を棚卸しする社内Webツールです。GitHub Organizationの利用者数なども表示しました。

- 役割：実装を一人で担当（インフラ、CI/CD、バックエンド、フロントエンド）
- 技術：Python、Django、React、TypeScript、Vite、Ant Design、AWS（ECS、ALB）、GitHub Actions、Dependabot、AWS SDK for Python（boto3）

担当業務

- ECSとALBによるアプリケーションの実行環境の構築
- GitHub ActionsによるCI/CDの構築とECSへのデプロイの自動化
- boto3を使ったスクリプトによる一部のAWSリソースの作成
- DjangoとReactによる画面とAPIの実装
- GitHub ProjectsのボードからGitHub GraphQL APIで進捗情報を取得する方式の技術検証

工夫した点

- デプロイの手間と手作業によるミスを減らすため、GitHub ActionsでECSへのデプロイを自動化しました
- セキュリティのチェックを自動化するため、Dependabotで依存ライブラリの脆弱性のアラートを受け取るようにしました

#### 3. 排水管理システムのバックエンド開発（約4か月、途中参加）

- 役割：バックエンドと本番環境の構築を担当（チーム2人）
- 技術：Python、AWS Lambda、Amazon API Gateway、Amazon RDS

担当業務

- 開発環境の構成をもとに、LambdaとAPI Gatewayの本番環境をコンソールから構築（RDSは別の担当者が構築）
- 管理者向けと利用者向けの2種類のAPIをLambda上にPythonで実装
  - 管理者向け：データの登録、更新、削除、取得
  - 利用者向け：データの取得

振り返り

- 開発環境では、Lambdaのコンソールにソースコードを貼り付けて動かしていました。コードを直すたびに、手で反映する必要がありました
- API Gatewayのエンドポイントごとに別のLambda関数があり、APIが増えるたびに管理が煩雑になっていました
- AWSを使うのが初めての案件だったため、本番環境も同じ構成のままコンソールから手で構築しました
- 今なら、API Gatewayのプロキシ統合で1つのLambda関数にまとめ、コードの反映はCI/CDで自動化します
- この経験からDockerとCI/CDの大切さを学び、以降の案件1と案件2では最初から取り入れました

#### 4. 医療従事者向けのオンライン相談サービスの開発（3年）

医療従事者が専門医にチャットで相談できるWebサービスです。

- 役割：フロントエンドとバックエンドの一部（データ処理）を担当
- 体制
  - フロントエンド：自分を含めて2人
  - バックエンドとインフラ：別の会社の約3人
  - 推論モデル：研究者1人
  - ほかにプロジェクトリーダー1人、サブリーダー1人、UIデザイナー1人
- 技術：React、TypeScript、Material UI、Python

担当業務

- フロントエンド
  - 医療従事者、施設管理者、専門医の3種類の利用者向けの画面
  - チャット、画像と動画の投稿、相談内容と推論結果の表示
  - 施設管理者向けの決済画面と利用金額や使用量の集計画面
- バックエンド（データ処理）
  - 添付された文書を前処理して外部の自然言語分類APIに渡す処理
  - 分類結果を研究者が作成した推論モデルの入力形式に変換する処理
  - 推論モデルの結果を画面表示用に整形する処理

#### 5. 検査装置に組み込む画像識別システムの開発（入社から約2年）

- 体制：2人
- 技術：Python

担当業務

- 学習済みモデルの転移学習
- 学習用と検証用の画像にラベルを付けるツールの作成
- モデルに入力する画像の前処理と、出力結果の後処理と集計

#### 6. その他の開発

- 実験結果の表示ツール
  - 技術：React、TypeScript、Electron、Python
  - CSVファイルをPythonで解析し、複数の試料の測定結果をヒートマップとグラフで表示
- 測定データ処理のMATLABからPythonへの移植と機能追加
  - 装置で測定したデータから動画を生成して画面で確認できるようにする機能
- 検査装置のデータを使った機械学習モデルの作成と検証
  - 装置から出力されたCSVファイルなどを前処理して、機械学習のモデルを生成
  - テストデータでの検証と結果の集計
  - モデルを作る処理は前任者が実装したものを使用
