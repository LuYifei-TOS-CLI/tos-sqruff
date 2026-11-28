# sqruff for TerraMaster TOS

运行 sqruff，在数据库恢复或迁移前检查和格式化 SQL 脚本。上游开发者为 Quary and Sqruff contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-sqruff/releases)

```sh
sqruff lint ./restore.sql
```

只检查稿件时使用 lint，需要按规则修改文件时使用 fix。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/quarylabs/sqruff/releases/tag/v0.44.0) · [对应版本源码](https://github.com/quarylabs/sqruff/tree/v0.44.0)
