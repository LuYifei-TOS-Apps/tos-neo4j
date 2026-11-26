# Neo4j Community Edition for TOS 7

此应用使用 Neo4j 社区版 5.26.33 的 Docker 官方镜像，在 x86_64 和 aarch64 TNAS 上运行单实例图数据库。[镜像说明](https://hub.docker.com/_/neo4j)

## 连接

1. 启动 Docker Engine 和 Neo4j，等容器状态健康。首次创建数据库可能需要一段时间。
2. 在 TOS Docker 管理器打开 Neo4j 容器的 root 终端，执行 `cut -d / -f 2 /data/.tos-neo4j-auth`，取得首次启动生成的口令。
3. 打开 TOS 桌面入口，或在可信网络中访问 `http://<NAS-IP>:17474/browser/`。在 Neo4j Browser 的连接对话框填写 `bolt://<NAS-IP>:17687`，使用用户名 `neo4j` 和上述口令。其他 Bolt 客户端使用相同地址。
4. 登录后运行 `RETURN 1 AS result` 验证 Cypher 查询。

HTTP 与 Bolt 默认使用明文协议，请限制访问范围。修改管理员口令后，连接时使用新口令。默认设置为 JVM 堆上限 512 MiB 和页缓存 256 MiB，运行时还需预留其他进程及 Neo4j 堆外内存。[Neo4j 内存配置](https://neo4j.com/docs/operations-manual/5/performance/memory-configuration/)

## 数据与备份

图数据、事务日志和初始凭据保存在容器内的 `/data`，可在 TOS Docker 管理器查看挂载来源。备份前停止应用，并复制整个数据目录，限制副本访问权限。[Neo4j 备份与恢复](https://neo4j.com/docs/operations-manual/5/backup-restore/)

安装包与校验文件随 [GitHub Release](https://github.com/LuYifei-TOS-Apps/tos-neo4j/releases) 提供。Neo4j 社区版遵循 [GPLv3](https://github.com/neo4j/neo4j/blob/5.26.33/LICENSE.txt)。

[隐私政策 / Privacy policy](PRIVACY.md)
