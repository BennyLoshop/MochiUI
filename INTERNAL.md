# Loshop 内部 MochiUI

这是 Loshop Studio 维护的 Mochi Compose fork。上游仍是 `feice11/mochi-compose`，这里只维护内部三端发布和必要的适配。

## 坐标

- Group: `com.loshop.mochi`
- Version: `0.1.0`
- Registry: `https://maven.pkg.github.com/BennyLoshop/MochiUI`

主库产物：

- `com.loshop.mochi:mochi-compose:0.1.0`：Android AAR + Desktop JVM JAR，另带 KMP 元数据
- `com.loshop.mochi:mochi-icons:0.1.0` 及其他上游库模块：同上
- `com.loshop.mochi:mochi-compose-web:0.1.0`：Web wasmJs 汇总产物

## Web 为什么单独一个产物

上游的 Web 支持是 `web/mochi-compose-web` 里的源码汇总工程：它把多个库模块的 `commonMain`、选中的 `desktopMain` Skia 实现、Windows 原生兼容层和 `wasmJsMain` 补齐源码编译成一个 wasmJs 模块。它原先只供示例站使用，不发布到 Maven。

内部 fork 把这个汇总工程改成可发布的 `mochi-compose-web`，但不重写上游那十万行公共源码。因此消费方在 `wasmJs` 配置中，把 `mochi-compose` / `mochi-icons` 的坐标替换到 `mochi-compose-web`：

```kotlin
configurations.configureEach {
    if (name.startsWith("wasmJs")) {
        resolutionStrategy.dependencySubstitution {
            listOf("mochi-compose", "mochi-icons").forEach { artifact ->
                substitute(module("com.loshop.mochi:$artifact"))
                    .using(module("com.loshop.mochi:mochi-compose-web:0.1.0"))
            }
        }
    }
}
```

业务代码照常在 `commonMain` 依赖 `mochi-compose`。这是内部消费约定，不是上游的通用 KMP 发布方式。Web 汇总包含 core、icons、iOS、Nothing、nav-typed、navigation3、markdown 以及 material3 的三个自绘控件；业务用到新的模块时先把坐标加进上面的替换表，并确认汇总确实包含对应源码。

## 发布

1. 修改 `gradle.properties` 的 `VERSION_NAME`（目前是 `0.1.0`）。
2. 推送一个 `mochi-v0.1.0` 这样的 tag，或在 Actions 手动运行 `Publish internal packages` 并填版本号。
3. 工作流用 `GITHUB_TOKEN` 和 `packages: write` 发布所有主库模块及 `:web:mochi-compose-web`。

本地试发：

```powershell
$env:GITHUB_ACTOR = "BennyLoshop"
$env:GITHUB_TOKEN = "<write:packages token>"
./gradlew -Pmochi.web=true -PVERSION_NAME=0.1.0 `
  :mochi-compose:publishAllPublicationsToGitHubPackagesRepository `
  :web:mochi-compose-web:publishAllPublicationsToGitHubPackagesRepository
```

消费方需要带 `read:packages` 的 GitHub token，放在 `GITHUB_TOKEN` 环境变量或 `githubPackagesToken` Gradle 属性中，仓库里不要写 token。

## 本地开发

先在这个仓库执行（Windows 上用 `gradlew.bat`）：

```powershell
./gradlew -Pmochi.web=true publishToMavenLocal
```

业务仓库的 Gradle 命令加 `-Pmochi.useMavenLocal=true` 就会优先走本地 `~/.m2`，不需要先发 GitHub Packages。

## 已停用的上游自动化

Build、Web、Windows native、Sponsors 工作流改成只允许手动触发，避免 fork 的普通 push 触发 Maven Central 发布、Pages 部署或耗时数十分钟的 Windows 构建。Publish 工作流已替换成 GitHub Packages 发布。

