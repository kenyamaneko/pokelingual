# pokelingual

## 概要

ポケモンの英語図鑑説明文を日本語に翻訳して、ポケモンを捕まえるゲーム。翻訳の正確さとポケモン知識の両方が試される。

## 技術スタック

| レイヤー | 技術 |
|---------|------|
| フロントエンド | React, TypeScript |
| スタイル | Tailwind CSS |
| バックエンド | Node.js, Express, TypeScript |
| データベース | Cloud Firestore, Upstash Redis, Valkey |
| 認証 | Firebase Authentication |
| AI | Gemini, Vertex AI |
| 外部サービス | PokeAPI |
| インフラ | Google Cloud, Cloud Run, Artifact Registry |
| IaC | Terraform |
| CI/CD | GitHub Actions |
| テスト | Vitest, Testing Library, Playwright |
| 開発ツール | Vite |

## テストケースカタログ

[テスト名から自動生成した、テスト済みの振る舞いの一覧](https://kenyamaneko.github.io/pokelingual/)

## アーキテクチャ

![アーキテクチャ図](docs/images/architecture.png)

## CI/CD

![CI/CD 設計図](docs/images/cicd.png)

<!-- DRAFT: 最終稿は人間が編集する -->
## ライセンス

このアプリケーションは **非公式のファンメイドアプリ**であり、株式会社ポケモン・任天堂・ゲームフリーク等とは
一切関係ありません。

- ポケモン、Pokémon、ポケモンのキャラクター名・画像・図鑑説明文は、株式会社ポケモン・任天堂・ゲームフリーク等の
  商標または著作物です
- データソースとして [PokeAPI](https://pokeapi.co/) を利用しています。PokeAPI の
  [Fair Use Policy](https://pokeapi.co/docs/v2#fairuse) に準拠し、非商用・個人利用に限定します
- 本アプリは収益化を行いません
- 権利者からの申し立てがあった場合は、速やかにサービスを停止します
