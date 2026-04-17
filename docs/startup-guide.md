# Ragent AI 项目启动指南

> 本文档详细说明如何从零开始启动 Ragent AI 项目

---

## 一、环境要求

| 组件 | 版本要求 | 用途 |
|------|----------|------|
| Java | **17**（必须） | 后端运行环境 |
| Maven | 3.6+ | 后端构建工具 |
| Node.js | 18+ | 前端运行环境 |
| Docker | 最新版 | 依赖服务容器化（推荐） |
| Git | 最新版 | 代码管理 |

---

## 二、依赖服务清单

| 服务 | 端口 | 用户名/密码 | 用途 |
|------|------|-------------|------|
| PostgreSQL | 5432 | postgres/postgres | 关系数据库 |
| Redis | 6379 | 密码: 123456 | 缓存/分布式锁/限流 |
| RocketMQ NameServer | 9876 | - | 消息队列 |
| RocketMQ Broker | 10911 | - | 消息队列 |
| Milvus | 19530 | - | 向量数据库 |
| RustFS (S3) | 9000 | rustfsadmin/rustfsadmin | 对象存储 |
| MCP Server | 9099 | - | MCP 工具服务（可选） |

---

## 三、环境准备

### 3.1 安装 Java 17

**Windows:**

1. 下载 OpenJDK 17: https://adoptium.net/
   - 选择 "Temurin 17 (LTS)"
   - 选择 Windows x64
   - 下载 .msi 安装包

2. 安装后配置环境变量：
   ```
   JAVA_HOME=C:\Program Files\Eclipse Adoptium\jdk-17.0.x-hotspot
   Path 添加 %JAVA_HOME%\bin
   ```

3. 验证：
   ```bash
   java -version
   # 应输出: openjdk version "17.0.x"
   ```

**macOS:**
```bash
brew install openjdk@17
sudo ln -sfn /opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-17.jdk
```

**Linux:**
```bash
sudo apt install openjdk-17-jdk  # Ubuntu/Debian
sudo yum install java-17-openjdk  # CentOS/RHEL
```

### 3.2 安装 Maven

**Windows:**
1. 下载: https://maven.apache.org/download.cgi
2. 解压到 `D:\apps\apache-maven-3.9.x`
3. 配置环境变量：
   ```
   MAVEN_HOME=D:\apps\apache-maven-3.9.x
   Path 添加 %MAVEN_HOME%\bin
   ```

**macOS/Linux:**
```bash
brew install maven  # macOS
sudo apt install maven  # Ubuntu
```

### 3.3 安装 Node.js

**Windows:**
1. 下载: https://nodejs.org/
2. 选择 LTS 版本（18.x 或 20.x）
3. 安装后验证：
   ```bash
   node -v
   npm -v
   ```

**macOS/Linux:**
```bash
brew install node  # macOS
sudo apt install nodejs npm  # Ubuntu
```

### 3.4 安装 Docker（推荐）

**Windows:**
1. 下载 Docker Desktop: https://www.docker.com/products/docker-desktop
2. 安装并启动 Docker Desktop
3. 验证：
   ```bash
   docker --version
   docker compose version
   ```

**macOS:**
```bash
brew install --cask docker
```

**Linux:**
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

---

## 四、启动依赖服务

### 方式 A：使用 Docker Compose（推荐）

#### 4.1 启动 Milvus + RustFS

```bash
cd e:\demo\agent\rag\ragent\resources\docker
docker compose -f milvus-stack-2.6.6.compose.yaml up -d
```

启动的服务：
- `rustfs` - S3 兼容对象存储（端口 9000, 9001）
- `etcd` - Milvus 元数据存储
- `milvus-standalone` - 向量数据库（端口 19530, 9091）
- `milvus-attu` - Milvus 管理界面（端口 8000）

验证：
```bash
docker ps | grep milvus
curl http://localhost:9091/healthz
```

访问 Milvus 管理界面：http://localhost:8000

#### 4.2 启动 RocketMQ

```bash
cd e:\demo\agent\rag\ragent\resources\docker
docker compose -f rocketmq-stack-5.2.0.compose.yaml up -d
```

启动的服务：
- `rmqnamesrv` - NameServer（端口 9876）
- `rmqbroker` - Broker（端口 10911, 8080-8082）
- `rocketmq-dashboard` - 管理界面（端口 8082）

验证：
```bash
docker ps | grep rmq
```

访问 RocketMQ 管理界面：http://localhost:8082

#### 4.3 启动 PostgreSQL

```bash
docker run -d \
  --name postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=ragent \
  -p 5432:5432 \
  postgres:15
```

验证：
```bash
docker ps | grep postgres
docker exec -it postgres psql -U postgres -d ragent -c "SELECT 1"
```

#### 4.4 启动 Redis

```bash
docker run -d \
  --name redis \
  -e REDIS_PASSWORD=123456 \
  -p 6379:6379 \
  redis:7-alpine \
  redis-server --requirepass 123456
```

验证：
```bash
docker ps | grep redis
docker exec -it redis redis-cli -a 123456 ping
```

### 方式 B：本地安装（无 Docker）

#### 4.1 PostgreSQL

1. 下载安装: https://www.postgresql.org/download/
2. 创建数据库：
   ```sql
   CREATE DATABASE ragent;
   ALTER USER postgres WITH PASSWORD 'postgres';
   ```

#### 4.2 Redis

1. 下载安装: https://redis.io/download
2. 启动（带密码）：
   ```bash
   redis-server --requirepass 123456
   ```

#### 4.3 RocketMQ

1. 下载: https://rocketmq.apache.org/download/
2. 解压后启动：
   ```bash
   # 启动 NameServer
   nohup sh bin/mqnamesrv &

   # 启动 Broker
   nohup sh bin/mqbroker -n localhost:9876 &
   ```

#### 4.4 Milvus

1. 参考: https://milvus.io/docs/install_standalone-docker.md
2. 或使用 PgVector 替代（项目已支持）

---

## 五、初始化数据库

### 5.1 执行 SQL 脚本

**使用 Docker PostgreSQL:**
```bash
# 方式 1：docker exec
docker exec -i postgres psql -U postgres -d ragent < e:\demo\agent\rag\ragent\resources\database\schema_pg.sql
docker exec -i postgres psql -U postgres -d ragent < e:\demo\agent\rag\ragent\resources\database\init_data_pg.sql

# 方式 2：使用 psql 客户端
psql -h 127.0.0.1 -p 5432 -U postgres -d ragent -f e:\demo\agent\rag\ragent\resources\database\schema_pg.sql
psql -h 127.0.0.1 -p 5432 -U postgres -d ragent -f e:\demo\agent\rag\ragent\resources\database\init_data_pg.sql
```

**使用本地 PostgreSQL:**
```bash
psql -U postgres -d ragent -f e:\demo\agent\rag\ragent\resources\database\schema_pg.sql
psql -U postgres -d ragent -f e:\demo\agent\rag\ragent\resources\database\init_data_pg.sql
```

### 5.2 验证数据库

```sql
-- 连接数据库
psql -U postgres -d ragent

-- 检查表是否创建成功
\dt

-- 应看到类似输出：
--  public | t_conversation              | table | postgres
--  public | t_conversation_message      | table | postgres
--  public | t_intent_node               | table | postgres
--  public | t_knowledge_base            | table | postgres
--  ...
```

---

## 六、配置 AI 模型

项目支持多种 AI 模型提供商，需要配置 API Key。

### 6.1 方式 A：使用云服务 API（推荐）

**阿里云百炼:**
1. 注册: https://bailian.console.aliyun.com/
2. 获取 API Key
3. 设置环境变量：
   ```bash
   # Windows
   set BAILIAN_API_KEY=sk-xxxxxxxx

   # macOS/Linux
   export BAILIAN_API_KEY=sk-xxxxxxxx
   ```

**硅基流动:**
1. 注册: https://siliconflow.cn/
2. 获取 API Key
3. 设置环境变量：
   ```bash
   # Windows
   set SILICONFLOW_API_KEY=sk-xxxxxxxx

   # macOS/Linux
   export SILICONFLOW_API_KEY=sk-xxxxxxxx
   ```

### 6.2 方式 B：使用本地 Ollama（无需 API Key）

1. 安装 Ollama: https://ollama.ai/
2. 下载模型：
   ```bash
   ollama pull qwen3:8b-fp16
   ollama pull qwen3-embedding:8b-fp16
   ```
3. Ollama 默认运行在 http://localhost:11434，项目已配置

### 6.3 修改配置（可选）

如果需要修改模型配置，编辑 `application.yaml`：

```yaml
ai:
  chat:
    default-model: qwen3-local  # 改为使用本地模型
    candidates:
      - id: qwen3-local
        provider: ollama
        model: qwen3:8b-fp16
        priority: 1  # 提高优先级
```

---

## 七、启动后端应用

### 7.1 构建项目

```bash
cd e:\demo\agent\rag\ragent

# 清理并编译
mvn clean compile -DskipTests

# 或完整构建（包含测试）
mvn clean install
```

### 7.2 启动主应用

**方式 A：Maven 启动**
```bash
cd e:\demo\agent\rag\ragent\bootstrap
mvn spring-boot:run
```

**方式 B：JAR 启动**
```bash
cd e:\demo\agent\rag\ragent\bootstrap
mvn package -DskipTests
java -jar target/bootstrap-0.0.1-SNAPSHOT.jar
```

**方式 C：IDE 启动**
- IntelliJ IDEA: 打开项目，找到 `RagentApplication.java`，右键 Run
- VS Code: 安装 Spring Boot 扩展，F5 启动

### 7.3 验证后端

```bash
# 检查健康状态
curl http://localhost:9090/api/ragent/actuator/health

# 或访问 Swagger UI（如果启用）
# http://localhost:9090/api/ragent/swagger-ui.html
```

### 7.4 启动 MCP Server（可选）

MCP Server 是独立的工具服务，提供销售、工单、天气等模拟数据查询：

```bash
cd e:\demo\agent\rag\ragent\mcp-server
mvn spring-boot:run
```

MCP Server 运行在 http://localhost:9099

---

## 八、启动前端应用

### 8.1 安装依赖

```bash
cd e:\demo\agent\rag\ragent\frontend
npm install
```

### 8.2 启动开发服务器

```bash
npm run dev
```

前端默认运行在 http://localhost:5173

### 8.3 访问应用

打开浏览器访问：http://localhost:5173

默认登录账号（如果启用了认证）：
- 用户名: `admin`
- 密码: `admin123`

---

## 九、完整启动流程（一键脚本）

### Windows 批处理脚本

创建 `start-all.bat`：

```batch
@echo off
echo ========================================
echo Ragent AI 启动脚本
echo ========================================

echo [1/5] 启动依赖服务...
cd e:\demo\agent\rag\ragent\resources\docker
docker compose -f milvus-stack-2.6.6.compose.yaml up -d
docker compose -f rocketmq-stack-5.2.0.compose.yaml up -d

echo [2/5] 等待服务就绪...
timeout /t 30

echo [3/5] 初始化数据库...
docker exec -i postgres psql -U postgres -d ragent < ..\database\schema_pg.sql
docker exec -i postgres psql -U postgres -d ragent < ..\database\init_data_pg.sql

echo [4/5] 启动后端...
cd e:\demo\agent\rag\ragent\bootstrap
start cmd /k "mvn spring-boot:run"

echo [5/5] 启动前端...
cd e:\demo\agent\rag\ragent\frontend
start cmd /k "npm run dev"

echo ========================================
echo 启动完成！
echo 后端: http://localhost:9090/api/ragent
echo 前端: http://localhost:5173
echo ========================================
pause
```

### macOS/Linux Shell 脚本

创建 `start-all.sh`：

```bash
#!/bin/bash
echo "========================================"
echo "Ragent AI 启动脚本"
echo "========================================"

echo "[1/5] 启动依赖服务..."
cd /path/to/ragent/resources/docker
docker compose -f milvus-stack-2.6.6.compose.yaml up -d
docker compose -f rocketmq-stack-5.2.0.compose.yaml up -d

echo "[2/5] 等待服务就绪..."
sleep 30

echo "[3/5] 初始化数据库..."
docker exec -i postgres psql -U postgres -d ragent < ../database/schema_pg.sql
docker exec -i postgres psql -U postgres -d ragent < ../database/init_data_pg.sql

echo "[4/5] 启动后端..."
cd /path/to/ragent/bootstrap
mvn spring-boot:run &

echo "[5/5] 启动前端..."
cd /path/to/ragent/frontend
npm run dev &

echo "========================================"
echo "启动完成！"
echo "后端: http://localhost:9090/api/ragent"
echo "前端: http://localhost:5173"
echo "========================================"
```

---

## 十、常见问题排查

### 10.1 后端启动失败

**问题：Java 版本不对**
```
错误: Unsupported class file major version 61
```
解决：安装 Java 17 并配置 JAVA_HOME

**问题：数据库连接失败**
```
错误: Connection refused: localhost:5432
```
解决：
1. 检查 PostgreSQL 是否启动
2. 检查端口是否正确
3. 检查用户名密码是否正确

**问题：Redis 连接失败**
```
错误: NOAUTH Authentication required
```
解决：检查 Redis 密码配置是否为 `123456`

**问题：RocketMQ 连接失败**
```
错误: connect to 127.0.0.1:9876 failed
```
解决：
1. 检查 RocketMQ NameServer 是否启动
2. 检查端口 9876 是否被占用

### 10.2 前端启动失败

**问题：npm install 失败**
```
错误: network timeout
```
解决：切换 npm 镜像
```bash
npm config set registry https://registry.npmmirror.com
npm install
```

**问题：前端无法连接后端**
```
错误: Network Error / CORS
```
解决：检查后端是否启动，检查 CORS 配置

### 10.3 依赖服务问题

**问题：Docker 容器启动失败**
```
错误: port is already allocated
```
解决：检查端口是否被占用
```bash
# Windows
netstat -ano | findstr :5432

# macOS/Linux
lsof -i :5432
```

**问题：Milvus 启动慢**
```
等待时间过长
```
解决：Milvus 首次启动需要初始化，等待 2-3 分钟

---

## 十一、服务端口汇总

| 服务 | 端口 | 访问地址 |
|------|------|----------|
| 后端 API | 9090 | http://localhost:9090/api/ragent |
| 前端 | 5173 | http://localhost:5173 |
| PostgreSQL | 5432 | localhost:5432 |
| Redis | 6379 | localhost:6379 |
| RocketMQ NameServer | 9876 | localhost:9876 |
| RocketMQ Dashboard | 8082 | http://localhost:8082 |
| Milvus | 19530 | localhost:19530 |
| Milvus Attu (管理界面) | 8000 | http://localhost:8000 |
| RustFS (S3) | 9000 | http://localhost:9000 |
| RustFS Console | 9001 | http://localhost:9001 |
| MCP Server | 9099 | http://localhost:9099 |

---

## 十二、下一步

启动成功后，你可以：

1. **访问前端界面**：http://localhost:5173
2. **创建知识库**：上传文档，等待分块完成
3. **发起对话**：测试 RAG 问答功能
4. **查看管理后台**：Dashboard、意图树、链路追踪
5. **阅读学习指南**：`docs/learning-guide-for-beginners.md`

祝使用愉快！
