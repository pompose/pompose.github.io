# 小石榴官网

[小石榴官网](https://pompose.github.io/) 使用 Kotlin/JS 和 Kobweb 构建。客户端源码见 [pompose/Pomegranate](https://github.com/pompose/Pomegranate)，安装包见 [GitHub Releases](https://github.com/pompose/Pomegranate/releases/latest)。

## 本地预览

使用 JDK 21，在仓库根目录启动开发服务器。

```sh
bash ./gradlew :site:kobwebStart -t
```

打开 [localhost:8080](http://localhost:8080)。也可以在 `site` 目录使用 `kobweb run`。

## 静态导出

在 `site` 目录中运行 `kobweb export --layout static`。也可以在仓库根目录用 Gradle 导出。

```sh
bash ./gradlew :site:kobwebExport -PkobwebReuseServer=false -PkobwebEnv=DEV \
  -PkobwebRunLayout=FULLSTACK -PkobwebBuildTarget=RELEASE -PkobwebExportLayout=STATIC
```

输出目录为 `site/.kobweb/site`。若网站部署在子路径下，可在 `site/.kobweb/conf.yaml` 中设置 `site.basePath` 后重新导出。

上线时，在仓库的 Pages 设置中将发布来源选为 GitHub Actions。推送 `main` 分支后，工作流会读取 Pages 的实际路径，并发布静态产物。

页面从 GitHub 公开 API 读取最新发布包。设备识别在浏览器中完成，安卓浏览器未提供架构时默认提供标明 ARM64 要求的 APK。点击下载按钮右侧的箭头可手动选择其他版本。GitHub API 不可用时，页面使用随网站发布的 `release.json` 快照，快照也不可用时提供发布页链接。部署工作流会尝试刷新快照。截图来自客户端的演示模式。iPhone 和 iPad 用户可通过邮件申请 TestFlight 内测邀请。

平台图标来自 [Font Awesome Free 6.5.2](https://github.com/FortAwesome/Font-Awesome/tree/6.5.2/svgs/brands)，由 Fonticons, Inc. 以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权。
