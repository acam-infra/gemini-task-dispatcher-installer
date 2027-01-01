# Deprecated — Moved to [`acam-infra/gtd`](https://github.com/acam-infra/gtd)

> **[Notice / 迁移公告]** This legacy installer repository has been consolidated and archived. All active releases, source code, Linux Server tarballs, and official Public GHCR headless container images (`ghcr.io/acam-infra/gtd`) now live exclusively in **[`https://github.com/acam-infra/gtd`](https://github.com/acam-infra/gtd)**.
>
> 本历史安装引导仓已归档停用。GTD 最新开源源码、Linux 服务端一键直装包及公开 GHCR 无头容器镜像（`ghcr.io/acam-infra/gtd`）均已统一迁移至主仓库：**[`https://github.com/acam-infra/gtd`](https://github.com/acam-infra/gtd)**。

## Quick Migration / 快速迁移

- **Repository & Releases**: <https://github.com/acam-infra/gtd/releases>
- **Public Headless Container**: `docker pull ghcr.io/acam-infra/gtd:latest`
- **One-Line Linux Server Installer**:
  ```bash
  curl -fsSL https://github.com/acam-infra/gtd/releases/latest/download/install.sh | sudo bash -s -- --install-sys-deps
  ```

## License

Licensed under the [Apache License 2.0](LICENSE).
