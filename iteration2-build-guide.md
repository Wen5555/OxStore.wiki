# 迭代2-构建过程手册

## 1. 构建范围

本次构建对应源码提交 [`6b84b68`](https://github.com/Wen5555/OxStore/tree/6b84b68dd0ac0dac7a89f95fc0169db63fb4f23f)，交付后端可执行 JAR、前端生产静态文件和可复核的构建记录。

## 2. 工具与配置

| 工具 | 本次实际版本或项目要求 |
| --- | --- |
| JDK | 本次实际运行 Java 21.0.10；项目编译目标 Java 17 |
| Maven | Maven Wrapper 3.9.16 |
| Node.js | v22.22.3 |
| npm | 10.9.8 |
| 后端配置 | [`backend/pom.xml`](https://github.com/Wen5555/OxStore/blob/6b84b68dd0ac0dac7a89f95fc0169db63fb4f23f/backend/pom.xml) |
| 前端配置与锁文件 | [`package.json`](https://github.com/Wen5555/OxStore/blob/6b84b68dd0ac0dac7a89f95fc0169db63fb4f23f/frontend/package.json)、[`package-lock.json`](https://github.com/Wen5555/OxStore/blob/6b84b68dd0ac0dac7a89f95fc0169db63fb4f23f/frontend/package-lock.json) |

## 3. 构建命令

在项目根目录执行：

```powershell
# 后端：编译、运行 JUnit，并生成可执行 JAR
./backend/mvnw.cmd -B -ntp -f backend/pom.xml clean verify

# 前端：按锁文件安装依赖并生成生产静态文件
npm --prefix frontend ci --no-audit --no-fund
npm --prefix frontend run build
```

构建输出分别为 `backend/target/shop-0.1.0.jar` 和 `frontend/dist/`。

## 4. 本次构建结果

- 后端 Maven 构建成功；JUnit 共 **23** 项，失败 **0**、错误 **0**、跳过 **0**。
- 前端 TypeScript/Vite 构建成功，完成 **3109** 个模块转换并生成 `dist/index.html` 与静态资源。
- Vite 报告单个 chunk 超过 500 KB 的提示，这是体积优化提示，不影响本次构建结果。
- 构建成果包提供 JAR、前端 `dist` 压缩包、构建日志、结果清单和 SHA-256 校验文件：[`迭代2构建成果包`](https://github.com/Wen5555/OxStore/releases/download/v0.1.0-iteration2-build.1/iteration2-build-6b84b68-20261102.zip)。

原始项目构建手册可参阅 [`docs/build.md`](https://github.com/Wen5555/OxStore/blob/6b84b68dd0ac0dac7a89f95fc0169db63fb4f23f/docs/build.md)。

