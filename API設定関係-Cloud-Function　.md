# プロジェクトの作成

羽田さんに依頼

https://console.cloud.google.com/welcome/new?inv=1&invt=Abpang&project=referralsaiyo-poc

# CLI 環境構築

- GoogleCloudCLI コンソール（Web）

https://cloud.google.com/api-gateway/docs/configure-dev-env?hl=ja


# API実行 Cloud Functions

- cloud functionsWeb画面

https://console.cloud.google.com/functions/list?env=gen2&cloudshell=true&hl=ja&inv=1&invt=AbpbSw&project=referralsaiyo-poc


# 開発環境での構築

- cloudCLIのインストール

https://cloud.google.com/sdk/docs/install?hl=ja

- 

```
% pip install functions-framework
```


# GoogleCLIコマンド

## 開発関係

- Google認証へのログイン

```
% gcloud auth application-default login
```

- 開発サーバの立ち上げ

```
% functions-framework --target check_address --port 8080
```

## ビルド
- 設定は cloudbuild.yaml

```
steps:
  - name: 'gcr.io/cloud-builders/gcloud'
    args:
      - functions
      - deploy
      - check_address
      - --runtime=python312
      - --trigger-http
      - --region=asia-northeast1
      - --allow-unauthenticated
      - --memory=256MB
      - --timeout=60s
      - --env-vars-file=.env.yaml
```cloudbuild.yaml

- Cloud Resource Manager APIの有効化 が必要

```
% gcloud services enable cloudresourcemanager.googleapis.com
```

```
% gcloud builds submit
```
