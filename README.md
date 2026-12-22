# NeatLogic Spring Boot

## 构建

使用 JDK 17。将 [pom.xml](pom.xml) 和所选 Profile 列出的仓库检出到与 `neatlogic-springboot` 同级的目录，在本仓库根目录执行构建命令。

```bash
mvn clean package -Pdevelop             # 社区开发版
mvn clean package -Pdevelop,commercial  # 商业开发版
```

封板时将 `develop` 换成 `release`。保留 `clean`，避免打包时带入本地配置。产物为 `target/neatlogic-springboot-0.4.0.0-SNAPSHOT.jar`。

## IntelliJ IDEA 配置

1. 导入根目录的 `pom.xml`，在 Maven 面板勾选 `develop`（商业版再勾选 `commercial`），执行 **Reload All Maven Projects**。
2. 在 [config/config.properties](config/config.properties) 中配置数据库、`data.home`、`jwt.secret` 和 `autoexec.token`。在 [config/serverid.conf](config/serverid.conf) 中填写集群内唯一的正整数。
3. 在 **Run → Edit Configurations** 中新建 **Application**，选择 JDK 17 和 `neatlogic-springboot-jar` 模块。**Main class** 填写 `neatlogic.module.springboot.NeatLogicApplication`，**Working directory** 设为仓库根目录。
4. 保留 **Before launch → Build**，在 **VM options** 中添加以下参数。

```text
-Dfile.encoding=UTF-8
-Dlog4j.home=./logs
-Dlog4j.priority=INFO
--add-opens=java.base/java.lang=ALL-UNNAMED
--add-opens=java.base/java.io=ALL-UNNAMED
--add-opens=java.base/java.util=ALL-UNNAMED
--add-opens=java.base/java.util.concurrent=ALL-UNNAMED
--add-opens=java.rmi/sun.rmi.transport=ALL-UNNAMED
```

### 加载 `config` 目录（二选一）

- **VM options（推荐）** 在 **VM options** 中追加 `-Xbootclasspath/a:./config`。相对路径以 **Working directory** 为准，需指向 `neatlogic-springboot` 仓库根目录。此方式直接读取外部文件。
- **Resources Root** 打开 **Project Structure → Modules → neatlogic-springboot-jar → Sources**，点击右侧 **＋ Add Content Root**，选择 `neatlogic-springboot/config`，再选中该目录，点击 **Resources → Apply**。若找不到 `serverid.conf`，检查 `target/classes/serverid.conf` 是否存在。
