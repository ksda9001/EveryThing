# EveryThing — Java NTFS 文件搜索实验

[English](README.en.md)

一个由 Copilot 辅助制作的 Java 文件名搜索原型，设计灵感来自 Everything。它借助 JNA 访问 Windows 的 NTFS USN Journal，构建索引，并提供 Swing 桌面搜索窗口。

## 主要功能

- 枚举 NTFS 卷及文件记录，构建文件名和目录索引。
- 尝试持续读取 USN Journal 变化，增量维护索引。
- 在 Java Swing 窗口中搜索已索引的文件。

## 环境与构建

- Windows、NTFS 文件系统及可访问目标磁盘的账户。
- Java 8 或以上版本（POM 的编译目标为 Java 8）、Maven。
- JNA Platform 5.14.0（由 Maven 引入）。

在项目根目录执行：

```sh
mvn clean package
```

POM 使用 Maven Assembly Plugin，预期生成包含依赖的 JAR。当前 POM 的清单主类写为 `Main`，但实际入口是 `org.everything.Main`；如果直接运行 JAR 报主类错误，可用类路径方式启动：

```sh
java -cp target/EveryThing-1.0-SNAPSHOT-jar-with-dependencies.jar org.everything.Main
```

本次仅核对源码和构建声明，未在 Windows 上验证构建和文件索引。USN Journal 的访问权限与可用性取决于系统和磁盘配置；仅索引自己有权限访问的数据。

## 项目结构

| 文件 | 作用 |
| --- | --- |
| [Main.java](src/main/java/org/everything/Main.java) | 启动卷枚举、更新任务和 Swing 界面 |
| [NtfsUsnEnumerator.java](src/main/java/org/everything/NtfsUsnEnumerator.java) | 文件记录枚举 |
| [UsnTailer.java](src/main/java/org/everything/UsnTailer.java) | USN 变化监听 |
| [IndexStore.java](src/main/java/org/everything/IndexStore.java) | 索引数据 |
| [SearchFrame.java](src/main/java/org/everything/SearchFrame.java) | 桌面搜索界面 |
| [pom.xml](pom.xml) | 构建与依赖 |

## 状态和许可

这是文件搜索学习原型，并非 Everything 官方程序或完整替代品。当前没有独立许可证文件。
