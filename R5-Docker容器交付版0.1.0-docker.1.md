# R5 Docker 容器交付版 0.1.0-docker.1

完成人：张耀文（R5）；交付日期：2026-10-12。张耀文提出 Docker 打包与上传任务，Codex 辅助完成配置、构建、验证、交付包与发布；个人复核和课堂讲述由本人完成。

## 下载

- [GitHub Release：全部附件与校验文件](https://github.com/Wen5555/OxStore/releases/tag/v0.1.0-docker.1)
- [Docker 完整包，Linux/amd64，约 446 MiB](https://github.com/Wen5555/OxStore/releases/download/v0.1.0-docker.1/OxStore-0.1.0-docker.1-docker-linux-amd64.zip)
- [同版本源码 ZIP，直接从 GitHub 归档下载](https://github.com/Wen5555/OxStore/releases/download/v0.1.0-docker.1/OxStore-0.1.0-docker.1.zip)
- [SHA256SUMS.txt](https://github.com/Wen5555/OxStore/releases/download/v0.1.0-docker.1/SHA256SUMS.txt)

源码提交：[192d8e4](https://github.com/Wen5555/OxStore/commit/192d8e4227f46cb323273fb376051e446f4ec199)，发布分支 `codex/docker-course-release`；[PR #3](https://github.com/Wen5555/OxStore/pull/3)已合并 main；本页包版本与原始证据保留发布时身份。包内 manifest 记录运行镜像身份，SHA256SUMS 记录各文件校验值；运行配置和测试密码未上传。

## 本次成果

| 任务 | 已完成工作 | 对应成果 |
| --- | --- | --- |
| R5-Docker-01 | 基于当前 main 业务代码完成前后端镜像构建，补齐锁文件安装、构建忽略、非 root 后端、服务健康检查及 5 MiB 图片的 Nginx 上传通路 | Dockerfile、Nginx、构建日志；后端 JAR、前端静态构建产物 |
| R5-Docker-02 | 导出前端、后端、MySQL8.0.46镜像，制作可直接导入的离线 Compose 包、初始化脚本及构建/安装/运行手册 | images.tar.gz、compose.yml、README、数据库脚本、manifest、校验文件 |
| R5-Docker-03 | 在独立项目和数据卷验证真实业务、鉴权、上传、重启及容器重建持久化；重新导入导出的镜像后，从全新项目重复验证 | 两轮各23项容器检查结果；50项JUnit XML；自动化程序及复现手册 |
| R5-Docker-04 | 使用真实 Chrome 页面完成发布、买家提交、开始交易、确认成功与完整记录演示，无模拟API | 4张实际截图、WebM录屏、UI自动化模板与启动脚本 |

已有后端和前端业务实现沿用 R1/R2/R3 已提交版本；本次工作集中在容器交付与运行验证，不将既有业务代码归为 R5 新开发。

## 安装与运行

Windows 使用 Docker Desktop 的 Linux 容器模式，初始化脚本要求 PowerShell7。解压 Docker 完整包并在包目录执行：

```powershell
./init-env.ps1
docker load -i images.tar.gz
docker compose up --no-build --pull never --wait --wait-timeout 240
```

买家入口 <http://127.0.0.1:8088/>；后台 <http://127.0.0.1:8088/admin/login>。账号为 admin，首次密码由脚本写入本地 `.env`，请在本地查看并保存；重新运行初始化脚本保留已有配置。Linux 初始化使用 `sh ./init-env.sh`，需要 openssl。

`docker compose down` 保留数据卷；真实数据不要使用 `down -v`。已有数据库升级和备份恢复按包内数据库手册操作，镜像更新不会自动执行迁移。

## 实测与范围

实测环境：Windows、Docker Engine29.8.2、Compose5.5.1、Java17、Node20、MySQL8.0.46。后端50项JUnit通过，前端TypeScript/Vite构建通过；实际容器23项检查通过，导出镜像重新导入后另一个全新实例的23项检查再次通过。真实页面核心流程通过并留存录屏。原始证据位于包内 `evidence/`，详细说明见[验证报告](https://github.com/Wen5555/OxStore/blob/192d8e4227f46cb323273fb376051e446f4ec199/docs/test/docker-release.md)。

这是课程预发布交付。目标 Linux 服务器、ARM、公网 HTTPS、持续负载及全功能 UI 覆盖未在本轮验收；本包不代替课程评审 PPT 或教师意见。

课程依据：[系统验收标准](https://github.com/sebestp/coursewise/wiki/系统验收标准)、[阶段性评审规范](https://github.com/sebestp/coursewise/wiki/阶段性评审-(I))。

[返回成果物索引](https://github.com/Wen5555/OxStore/wiki/成果物索引)


后续构建手册与2026-10-18测试收尾见[[R5-第2次评审成果说明]]，本次人工录屏待本人补充。
