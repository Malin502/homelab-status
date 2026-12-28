# homelab-status

自宅Kubernetesクラスタ（k3s）の状態を表示する、Go製の軽量なWebアプリケーションです。Kubernetes APIからノードとPodの状態を取得し、JSON APIと簡易Web UIで提供します。

> A lightweight Go web app that shows the live status of my home k3s cluster via the Kubernetes API.

## 機能

- `GET /api/nodes` — ノード名と Ready 状態をJSONで返す
- `GET /api/pods` — Pod一覧をJSONで返す
- `/` — 静的Web UI（`web/`）を配信

## 技術構成

- Go（`cmd/server` がエントリポイント）
- Kubernetes client-go によるクラスタ内接続（ServiceAccount）
- RBACでノード／Podへの `get`・`list` のみを許可する最小権限設計
- ポート `8080` で待受

## デプロイ

このアプリは [k8s-homelab-platform](https://github.com/Malin502/k8s-homelab-platform) 側で Kubernetes マニフェストと Argo CD Application を管理し、GitOpsでデプロイしています。

- GitHub Actions がコンテナイメージをビルドして GHCR へ push
- Platform Repository のイメージタグ更新を Argo CD が検知して自動反映

## 位置づけ

自宅基盤の「実用アプリケーション」として、アプリケーション開発から CI/CD、GitOps デプロイ、クラスタ上での運用までを一通り回すための題材です。設計判断や構成の全体像は Platform 側リポジトリの README にまとめています。
