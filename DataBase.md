# DataBase 模组文档  

> 此项目仅供玩家个人搭建使用，**不推荐用于商业场景**。

## **概述**  
此模组为 Minecraft 提供轻量级数据库功能，支持基础 SQL 操作、数据备份/恢复、Web 界面访问及 TOTP 安全认证。核心设计为纯 Java 实现，避免依赖外部库（如 SQLite），确保跨平台兼容性并减少包体大小。  

> fuck-u-code评分：40.56/100

---

## **玩家操作指南**  

### **1. 基础SQL命令**  
本模组实现了如下基本SQL命令：  
```sql  
-- 创建表  
create table 表名 (列1,列2,...)  

-- 插入数据  
insert into 表名 (列1,列2) values (值1,值2)  

-- 查询数据  
select * from 表名 [where 条件 and ...]  

-- 更新数据  
update 表名 set 列1=值1 [where 条件 and ...]  

-- 删除数据  
delete from 表名 [where 条件 and ...]  

-- 备份管理  
backup make 表名       -- 创建备份  
backup delete 表名 时间戳 -- 删除备份  
backup list           -- 列出所有备份  
backup overwrite 表名 时间戳 -- 从备份恢复  
```  

### **2. Web 界面访问**  
1. 启动 HTTP 服务器（游戏内指令）：  
   ```  
   server start  
   ```  
2. 浏览器访问 `http://localhost:11451`。  
3. 使用 `totp.txt` 中的密钥生成 TOTP 验证码（Google Authenticator 等 App）。  
4. 在 Web 终端执行 SQL 命令或访问表格对应URI浏览表格数据。  

### **3. 备份与恢复**  
- **备份**：数据使用哈夫曼压缩存储于 `genshin_data/backups/表名/时间戳/表名.bin`。  
- **恢复**：选择备份时间戳覆盖当前表。  

---

## **开发者维护指南**  
### **1. 项目结构**  
```  
src/  
├── network/          -- 网络通信  
│   ├── Feedback.java  -- 服务端→客户端消息  
│   ├── Operation.java -- 客户端→服务端消息  
│   └── Storage.java   -- 客户端结果缓存  
├── operate/          -- 数据库操作  
│   ├── Backup.java    -- 备份管理（哈夫曼压缩）  
│   ├── Console.java   -- SQL 命令解析器  
│   ├── Server.java    -- HTTP 服务器与 Web 终端  
│   ├── ToTP.java      -- TOTP 认证  
│   ├── Convert.java   -- 表→HTML 转换器  
│   └── ...            -- 其他SQL操作实现类
└── DataBase.java     -- 模组主类（网络初始化和跨模组API提供）  
```  

### **2. 核心设计决策**  
#### **为何不用 SQLite?**  
- **包体大小**：  
  SQLite 使用原生库且存在冗余功能，本项目使用纯Java且只实现了必要的功能。  
- **注入防御**：  
  自主编写的 SQL 解析器仅支持简单命令（如 `WHERE col=val`），天然隔离复杂注入攻击。  

#### **局限性**  
本模组提供的数据库实现和安全实现相较主流操作（关系型数据库和Oath2）均过于简陋，**不推荐用于商业场景**。
- **非商业化设计**：  
  当前实现仅使用 `HmacSHA1` 和 6 位验证码，未支持密钥轮换或多因素认证。  
- **临时 Token 机制**：  
  Web 登录后的 Token 有效期仅 5 分钟，通过 `tokenStore` 定时清理（`Server.java`）。  

### **3. 关键流程**  
#### **命令执行流程**  
```mermaid  
sequenceDiagram  
    Client->>Server: 发送 Operation(mark, command)  
    Server->>Console: 执行 executeCommand(command)  
    Server->>Client: 返回 Feedback(mark, result)  
    Client->>Storage: 缓存结果 (select.put(mark, result))  
```  

#### **数据备份流程**  
```mermaid  
flowchart TB  
    A[接收 backup make 表名] --> B[生成时间戳目录]  
    B --> C[压缩表数据为 .bin 文件]  
    C --> D[更新 manifest.txt]  
```  

### **4. 扩展与维护建议**  
- **优化备份**：  
  修改 `Backup.java` 支持增量备份（当前为全量压缩），或改为类git操作流程。  

- **修复主要潜在风险**：

1. **线程阻塞风险**：  
   `DataBase.execute()` 使用 `Thread.sleep(10)` 等待结果，在高并发时可能阻塞游戏线程。建议改用回调机制。  
2. **文件锁冲突**：  
   多玩家同时操作同一表可能引发 IO 异常，需在文件读写处（如 `Update.java`）添加同步锁。  