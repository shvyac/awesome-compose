# Awesome Compose [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | **日本語**

![logo](awesome-compose.jpg)

> Docker Compose サンプルの厳選リストです。

これらのサンプルは、Compose ファイルを使ってさまざまなサービスを連携させ、Docker Compose でそのデプロイを管理するための出発点となります。

> **Note**
> 以下のサンプルは、プロジェクトのセットアップやソフトウェアスタックの試行など、ローカル開発環境での利用を想定しています。本番環境にはデプロイしないでください。

<!--lint disable awesome-toc-->
## 目次

- [複数サービスを統合した Docker Compose アプリケーションのサンプル](#複数サービスを統合した-docker-compose-アプリケーションのサンプル)
- [単一サービスのサンプル](#単一サービスのサンプル)
- [各種プラットフォームの基本セットアップ（本番向けではありません・個人利用向け）](#各種プラットフォームの基本セットアップ本番向けではありません個人利用向け)

## 複数サービスを統合した Docker Compose アプリケーションのサンプル

<a href="https://docs.docker.com/desktop/wasm/"><img src="icon_wasm.svg" alt="Docker + wasm" height="30" align="top"/></a> このアイコンは、サンプルが [Docker+Wasm](https://docs.docker.com/desktop/wasm/) に対応していることを示します。

- [`ASP.NET / MS-SQL`](aspnet-mssql) - MS SQL Server データベースを使う ASP.NET Core アプリケーションのサンプル。
- [`Elasticsearch / Logstash / Kibana`](elasticsearch-logstash-kibana) - Elasticsearch、Logstash、Kibana スタックのサンプル。
- [`Go / NGINX / MySQL`](nginx-golang-mysql) - Nginx プロキシと MySQL データベースを使う Go アプリケーションのサンプル。
- [`Go / NGINX / PostgreSQL`](nginx-golang-postgres) - Nginx プロキシと PostgreSQL データベースを使う Go アプリケーションのサンプル。
- [`Java Spark / MySQL`](sparkjava-mysql) - Java アプリケーションと MySQL データベースのサンプル。
- [`NGINX / ASP.NET / MySQL`](nginx-aspnet-mysql) - ASP.NET を使った C# バックエンドと Nginx リバースプロキシのサンプル。
- [`NGINX / Flask / MongoDB`](nginx-flask-mongo) - Nginx プロキシと Mongo データベースを使う Python/Flask アプリケーションのサンプル。
- [`NGINX / Flask / MySQL`](nginx-flask-mysql) - Nginx プロキシと MySQL データベースを使う Python/Flask アプリケーションのサンプル。
- [`NGINX / Node.js / Redis`](nginx-nodejs-redis) - Nginx プロキシと Redis データベースを使う Node.js アプリケーションのサンプル。
- [`NGINX / Go`](nginx-golang) - Go バックエンドと Nginx プロキシのサンプル。
- [`NGINX / WSGI / Flask`](nginx-wsgi-flask) - WSGI を使った Flask バックエンドと Nginx リバースプロキシのサンプル。
- [`PostgreSQL / pgAdmin`](postgresql-pgadmin) - PostgreSQL データベースと pgAdmin Web インターフェースのセットアップサンプル。
- [`Python / Flask / Redis`](flask-redis) - Python/Flask と Redis データベースのサンプル。
- [`React / Spring / MySQL`](react-java-mysql) - Spring バックエンドと MySQL データベースを使う React アプリケーションのサンプル。
- [`React / Express / MySQL`](react-express-mysql) - Node.js バックエンドと MySQL データベースを使う React アプリケーションのサンプル。
- [`React / Express / MongoDB`](react-express-mongodb) - Node.js バックエンドと Mongo データベースを使う React アプリケーションのサンプル。
- [`React / Rust / PostgreSQL`](react-rust-postgres) - Rust バックエンドと Postgres データベースを使う React アプリケーションのサンプル。
- [`React / Nginx`](react-nginx) - Nginx を使う React アプリケーションのサンプル。
- [`Spring / PostgreSQL`](spring-postgres) - Spring フレームワークと Postgres データベースを使う Java アプリケーションのサンプル。
- [`WasmEdge / MySQL / Nginx`](wasmedge-mysql-nginx) - 静的 HTML フロントエンドと MySQL（MariaDB）データベースを使う Wasm ベースの Web アプリケーションのサンプル。フロントエンドは Rust で書かれた Wasm マイクロサービスに接続し、そのマイクロサービスは WasmEdge ランタイム上で動作します。&nbsp;<a href="wasmedge-mysql-nginx"><img src="icon_wasm.svg" alt="Compatible with Docker+wasm" height="30" align="top"/></a>
- [`WasmEdge / Kafka / MySQL`](wasmedge-kafka-mysql) - Kafka（Redpanda）キューのトピックを購読し、受信したメッセージを変換して MySQL（MariaDB）データベースに保存する Wasm ベースのマイクロサービスのサンプル。&nbsp;<a href="wasmedge-kafka-mysql"><img src="icon_wasm.svg" alt="Compatible with Docker+wasm" height="30" align="top"/></a>

## 単一サービスのサンプル

- [`Angular`](angular)
- [`Spark`](sparkjava)
- [`VueJS`](vuejs)
- [`Flask`](flask)
- [`PHP`](apache-php)
- [`Traefik`](traefik-golang)
- [`Django`](django)
- [`Minecraft server`](https://github.com/docker/awesome-compose/tree/master/minecraft)
- [`Plex`](https://github.com/docker/awesome-compose/tree/master/plex)
- [`Portainer`](https://github.com/docker/awesome-compose/tree/master/portainer)
- [`Wireguard`](https://github.com/docker/awesome-compose/tree/master/wireguard)
- [`FastAPI`](fastapi)

## 各種プラットフォームの基本セットアップ（本番向けではありません・個人利用向け）

- [`Gitea / PostgreSQL`](gitea-postgres)
- [`Nextcloud / PostgreSQL`](nextcloud-postgres)
- [`Nextcloud / Redis / MariaDB`](nextcloud-redis-mariadb)
- [`Pi-hole / cloudflared`](pihole-cloudflared-DoH) - DoH 用の cloudflared サービスを使う Pi-hole のセットアップサンプル
- [`Prometheus / Grafana`](prometheus-grafana)
- [`Wordpress / MySQL`](wordpress-mysql)

<!--lint disable awesome-toc-->

## はじめに

以下の手順では、Docker Compose を使ってコンテナ化アプリケーションのサンプルを作成・デプロイする最初のステップを説明します。

### 前提条件

- Docker と Docker Compose がインストールされていることを確認してください
  - Windows または macOS:
    [Docker Desktop をインストール](https://www.docker.com/get-started)
  - Linux: [Docker をインストール](https://www.docker.com/get-started)し、続いて
    [Docker Compose](https://github.com/docker/compose) をインストール
- このリポジトリから、必要なサンプル（またはすべて）をダウンロードしてください。

### サンプルの実行

各サンプルのルートディレクトリには、サービスコンポーネントの構成を記述した `compose.yaml` があります。どのサンプルも、そのルートディレクトリに移動して次のコマンドを実行すれば、ローカル環境で起動できます。

```console
docker compose up -d
```

構成や期待される出力の詳細は、各サンプルの `README.md` を参照してください。
サンプルアプリケーションのすべてのコンテナを停止・削除するには、次を実行します。

```console
docker compose down
```

### クイックスタートガイド

上記のすぐに実行できる Compose サンプルに加えて、[official-documentation-samples](official-documentation-samples/README.md) フォルダにはクイックスタートガイドがあります。各ステップバイステップガイドでは、Docker Compose アプリケーションをビルド・実行するためにどのファイルを作成すればよいかを説明しています。

<!--lint disable awesome-toc-->
## コントリビュート

一般的なアプリケーションで Docker Compose の使い方を理解するのに役立つサンプルを歓迎します。詳しくは[コントリビューションガイド](CONTRIBUTING.md)を参照してください。
