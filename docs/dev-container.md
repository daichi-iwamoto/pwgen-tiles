# dev container

開発環境を Node.js 26 にそろえるためのコンテナ。api と web の両方をこの中で動かす

## 構成

| 項目 | 設定 | 理由 |
|---|---|---|
| イメージ | `node:26-trixie` | 最新の LTS。dev container 用のイメージより依存が少なく、git は入っているので Dockerfile なしで使える |
| 作業ユーザー | `node` | 指定しないと root で作業することになる |

本番用のイメージは `services/*/Dockerfile` で別に管理する。git や e2e のブラウザなど、開発用のツールを本番に含めないため

## 補足

- 設定を変えたら「Dev Containers: Rebuild Container」で反映する
- コミットはコンテナの中、push はホスト側で行う。コンテナ内には SSH 鍵がないため

## 参考

- [devcontainer.json の項目一覧](https://containers.dev/implementors/json_reference/)
- [VS Code: Create a Dev Container](https://code.visualstudio.com/docs/devcontainers/create-dev-container)
- [VS Code: 使えるイメージの条件](https://code.visualstudio.com/docs/devcontainers/containers#_system-requirements)
- [node イメージ](https://hub.docker.com/_/node)
