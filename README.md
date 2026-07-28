# Jenkins Docker Compose

Docker Compose で Jenkins LTS を起動するための最小構成です。

## 構成

- `Dockerfile`: `jenkins/jenkins:lts-jdk17` をベースに Docker CLI を追加
- `compose.yaml`: Jenkins 本体、永続化ボリューム、Docker ソケット連携を定義

## 起動

```bash
docker compose up -d --build
```

起動後、ブラウザで以下にアクセスします。

```text
http://localhost:8080
```

## 初期管理者パスワード

初回セットアップ画面で求められる管理者パスワードは、Jenkins が自動生成します。

```bash
docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

## 停止

```bash
docker compose down
```

Jenkins のデータは `jenkins_home` ボリュームに保存されるため、通常の `docker compose down` では削除されません。

データも削除して初期状態に戻す場合は、以下を実行します。

```bash
docker compose down -v
```

## Jenkins から Docker を使う

この構成ではホストの Docker ソケットを Jenkins コンテナにマウントしています。

```yaml
- /var/run/docker.sock:/var/run/docker.sock
```

これにより Jenkins ジョブから Docker コマンドを実行できます。ただし、Docker ソケットへのアクセスはホスト上の Docker を操作できる強い権限を持つため、信頼できる環境でのみ利用してください。

