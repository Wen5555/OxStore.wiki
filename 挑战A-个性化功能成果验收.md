# 挑战A+个性化功能成果验收

## 基本信息

- 验收需求：挑战需求A（含个性化需求：拍卖模式）
- 提交组：第11组
- 提交日期：2026-11-12

## 成果物清单

> 地址形式从「在线文档 / 文件资源 / GitHub仓库 / Docker镜像 / 百度网盘」中选；百度网盘需填提取码，其余填「—」。
> 每类可填多个（同类多行）；清单外成果填「其他」行。

| 类别 | 成果物 | 地址形式 | 地址 | 提取码 |
|---|---|---|---|---|
| 需求 | 需求规格说明书 | 在线文档 | [迭代2·个性化需求-需求规格说明书](https://github.com/Wen5555/OxStore/wiki/%E8%BF%AD%E4%BB%A32%C2%B7%E4%B8%AA%E6%80%A7%E5%8C%96%E9%9C%80%E6%B1%82%E2%80%90%E9%9C%80%E6%B1%82%E8%A7%84%E6%A0%BC%E8%AF%B4%E6%98%8E%E4%B9%A6)（拍卖模式，在需求规格说明书V2基础上增量定义） | — |
| 代码 | 完整源码下载 | 文件资源 | [OxStore-0.1.0-iteration2-auction-docker.1.zip](https://github.com/Wen5555/OxStore/archive/refs/tags/v0.1.0-iteration2-auction-docker.1.zip)（GitHub 标签源码下载，对应提交 `e1169f6`；[版本页](https://github.com/Wen5555/OxStore/releases/tag/v0.1.0-iteration2-auction-docker.1)） | — |
| 构建 | 项目构建手册 | 在线文档 | [项目构建手册 build.md](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/docs/build.md) | — |
| 构建 | 构建配置与工具要求 | GitHub仓库 | [后端 POM](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/backend/pom.xml)、[前端配置](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/frontend/package.json)、[锁文件](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/frontend/package-lock.json) | — |
| 构建 | JAR、前端静态产物及构建结果 | 文件资源 | [Docker 完整包](https://github.com/Wen5555/OxStore/releases/download/v0.1.0-iteration2-auction-docker.1/OxStore-0.1.0-iteration2-auction-docker.1-docker-linux-amd64.zip)（含 `build/shop-0.1.0.jar`、`build/frontend-dist.zip`、`evidence/build/` 构建日志、`manifest.json` 与 SHA-256 校验文件；后端镜像内构建 45 项测试全部通过） | — |
| 部署 | Docker 镜像 | Docker镜像 | [Docker 完整包](https://github.com/Wen5555/OxStore/releases/download/v0.1.0-iteration2-auction-docker.1/OxStore-0.1.0-iteration2-auction-docker.1-docker-linux-amd64.zip)（内含前端、后端、MySQL 三服务镜像 `images.tar.gz`，linux/amd64；[版本说明](https://github.com/Wen5555/OxStore/releases/tag/v0.1.0-iteration2-auction-docker.1)） | — |
| 部署 | 安装部署手册与部署脚本 | GitHub仓库 | [部署说明](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/deploy/docker/README.md)、[Compose 配置](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/deploy/docker/compose.yml)、[初始化脚本（PowerShell）](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/deploy/docker/init-env.ps1)、[初始化脚本（Linux）](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/deploy/docker/init-env.sh) | — |
| 运行 | 测试用例设计及清单 | 在线文档 | [迭代2·个性化需求-测试计划与报告](https://github.com/Wen5555/OxStore/wiki/%E8%BF%AD%E4%BB%A32%C2%B7%E4%B8%AA%E6%80%A7%E5%8C%96%E9%9C%80%E6%B1%82%E2%80%90%E6%B5%8B%E8%AF%95%E8%AE%A1%E5%88%92%E4%B8%8E%E6%8A%A5%E5%91%8A)（P-A12～P-A16，拍卖模式测试用例及执行结果） | — |
| 运行 | 测试用例自动化执行程序及运行手册 | GitHub仓库 | [真实容器验证程序](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/scripts/verify_docker_iteration2.py)、[真实全栈 E2E 程序](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/scripts/run_auction_fullstack_e2e.py)、[R2 验收执行程序](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/scripts/run_r2_personalized_verification.py)、[容器验证说明与运行方式](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/docs/test/docker-iteration2-release.md)、[包内运行说明](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/deploy/docker/README.md) | — |
| 运行 | 实际执行结果 | 在线文档 | [Docker 包 19 项容器检查结果](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/docs/test/docker-iteration2-release.md)、[R4 回归测试报告](https://github.com/Wen5555/OxStore/wiki/R4%E2%80%90%E6%B5%8B%E8%AF%95%E7%AC%AC3%E6%AC%A1%E8%AF%84%E5%AE%A1%E6%8A%A5%E5%91%8A)、[R2 验收证据索引](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/docs/test/evidence/r2-personalized/README.md)、[拍卖数据库 MySQL 验证报告](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/docs/test/auction-database-validation.md) | — |
| 运行 | 屏幕录制视频 | 百度网盘 | https://pan.baidu.com/s/1D7bO-v6eyU7SWYUkizUb1w | b5it |
| 其他 | 个性化需求产品待办 | 在线文档 | [迭代2-个性化需求·产品待办](https://github.com/Wen5555/OxStore/wiki/%E8%BF%AD%E4%BB%A32%E2%80%90%E4%B8%AA%E6%80%A7%E5%8C%96%E9%9C%80%E6%B1%82%C2%B7%E4%BA%A7%E5%93%81%E5%BE%85%E5%8A%9E) | — |
| 其他 | 拍卖增量契约与数据字典 | GitHub仓库 | [P-A00 拍卖增量契约](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/docs/auction/P-A00-%E6%8B%8D%E5%8D%96%E5%A2%9E%E9%87%8F%E5%A5%91%E7%BA%A6.md)、[拍卖数据字典与迁移说明](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/docs/auction/database-dictionary.md) | — |
| 其他 | 个性化需求 Sprint Backlog | GitHub仓库 | [个性化需求-拍卖模式-Sprint分工](https://github.com/Wen5555/OxStore/blob/e1169f6e3428c874569c1b6107ca823408afa305/docs/iteration2/%E4%B8%AA%E6%80%A7%E5%8C%96%E9%9C%80%E6%B1%82-%E6%8B%8D%E5%8D%96%E6%A8%A1%E5%BC%8F-Sprint%E5%88%86%E5%B7%A5.xlsx) | — |

