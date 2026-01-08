# Docker 调试指南

本文档介绍如何调试 Docker 应用，特别是 Docker Compose Watch 项目。

## 目录

1. [容器日志调试](#容器日志调试)
2. [进入容器调试](#进入容器调试)
3. [网络调试](#网络调试)
4. [应用级调试](#应用级调试)
5. [Docker Compose Watch 调试](#docker-compose-watch-调试)
6. [常见问题解决方案](#常见问题解决方案)
7. [调试工具](#调试工具)

## 容器日志调试

### 查看实时日志

```bash
# 查看所有服务的实时日志
docker compose logs -f

# 查看特定服务的实时日志
docker compose logs -f app

# 查看最近的日志（最后100行）
docker compose logs --tail=100 app
```

### 日志分析

```bash
# 将日志保存到文件以便分析
docker compose logs app > app_logs.txt

# 搜索特定错误
docker compose logs app | grep "ERROR"

# 查看时间范围内的日志
docker compose logs --since "2024-01-01T00:00:00" app
```

## 进入容器调试

### 进入运行中的容器

```bash
# 进入 app 服务的容器
docker compose exec app sh

# 如果容器使用 bash
docker compose exec app bash

# 以 root 用户进入（如果需要）
docker compose exec --user root app sh
```

### 容器内常用调试命令

```bash
# 查看运行进程
ps aux

# 查看环境变量
env

# 查看网络连接
netstat -tlnp

# 查看磁盘使用情况
df -h

# 查看文件系统
ls -la

# 检查应用是否在监听端口
netstat -tlnp | grep 3000

# 测试本地服务
curl http://localhost:3000
```

## 网络调试

### 检查端口映射

```bash
# 查看端口映射
docker compose ps

# 检查主机端口是否被占用
netstat -tlnp | grep 3000

# 测试外部访问
curl http://localhost:3000
```

### 容器间网络调试

```bash
# 查看网络配置
docker network ls

# 检查容器IP
docker compose exec app hostname -i

# 测试容器间连接
docker compose exec app ping other_service
```

## 应用级调试

### Node.js 应用调试

#### 在容器内调试

```bash
# 进入容器后安装调试工具
npm install -g nodemon

# 运行应用并启用调试
node --inspect=0.0.0.0:9229 app.js

# 或者使用 nodemon 进行热重载
nodemon --inspect=0.0.0.0:9229 app.js
```

#### 远程调试配置

修改 `docker-compose.yml` 添加调试端口映射：

```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
      - "9229:9229"  # Node.js 调试端口
    command: ["node", "--inspect=0.0.0.0:9229", "app.js"]
```

### Python 应用调试

```bash
# 安装调试工具
pip install debugpy

# 在代码中添加调试点
import debugpy
debugpy.listen(("0.0.0.0", 5678))
debugpy.wait_for_client()

# 或者使用 pdb
python -m pdb app.py
```

## Docker Compose Watch 调试

### Watch 配置问题

```bash
# 检查 watch 配置是否正确
docker compose config

# 查看 watch 状态
docker compose watch --help
```

### 文件同步问题

```bash
# 检查文件是否正确同步到容器
docker compose exec app ls -la /app/

# 手动测试文件同步
docker compose cp app.js app:/app/app.js

# 检查文件权限
docker compose exec app stat /app/app.js
```

### 重建问题

```bash
# 强制重新构建
docker compose build --no-cache app

# 查看构建日志
docker compose build --progress=plain app

# 检查镜像层
docker history $(docker compose images app -q)
```

## 常见问题解决方案

### 问题1: 容器无法启动

**症状**: `docker compose up` 失败

**调试步骤**:
```bash
# 检查容器状态
docker compose ps

# 查看详细错误日志
docker compose logs app

# 检查镜像构建是否成功
docker images

# 手动构建镜像
docker compose build app
```

### 问题2: 应用无法访问

**症状**: 浏览器访问 http://localhost:3000 失败

**调试步骤**:
```bash
# 检查端口映射
docker compose ps

# 验证应用在容器内运行
docker compose exec app ps aux

# 检查应用日志
docker compose logs app

# 测试容器内访问
docker compose exec app curl http://localhost:3000
```

### 问题3: 文件变化没有触发重载

**症状**: 修改代码后应用没有更新

**调试步骤**:
```bash
# 确认 watch 模式正在运行
docker compose ps

# 检查文件权限
ls -la app.js

# 手动重启服务
docker compose restart app

# 检查 watch 配置
cat docker-compose.yml
```

### 问题4: 内存/CPU 使用过高

**调试步骤**:
```bash
# 查看容器资源使用
docker stats

# 检查进程资源使用
docker compose exec app ps aux

# 查看系统资源
docker compose exec app top

# 检查应用内存泄漏
docker compose exec app node --inspect --expose-gc app.js
```

### 问题5: 网络连接问题

**调试步骤**:
```bash
# 检查网络配置
docker network ls

# 查看容器网络
docker inspect $(docker compose ps -q app)

# 测试DNS解析
docker compose exec app nslookup google.com

# 检查防火墙规则
sudo iptables -L
```

## 调试工具

### Docker 内置工具

```bash
# Docker inspect - 查看容器详细信息
docker inspect $(docker compose ps -q app)

# Docker events - 监控 Docker 事件
docker events

# Docker system df - 查看磁盘使用
docker system df
```

### 外部调试工具

#### 网络调试
```bash
# Wireshark/tcpdump - 网络包分析
docker run --net=host --cap-add=NET_ADMIN nicolaka/netshoot tcpdump -i any

# HTTPie - HTTP 请求调试
pip install httpie
http GET http://localhost:3000
```

#### 性能监控
```bash
# cAdvisor - 容器性能监控
docker run --volume=/:/rootfs:ro --volume=/var/run:/var/run:ro --volume=/sys:/sys:ro --volume=/var/lib/docker/:/var/lib/docker:ro --publish=8080:8080 --detach=true --name=cadvisor google/cadvisor:latest

# Prometheus + Grafana - 完整监控栈
# 使用 docker-compose 添加监控服务
```

#### 日志聚合
```bash
# ELK Stack (Elasticsearch, Logstash, Kibana)
# 或者更简单的方案
docker run -d --name fluentd -p 24224:24224 fluent/fluentd
```

## 最佳实践

### 1. 开发环境配置

```yaml
# docker-compose.dev.yml
version: '3.8'
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - DEBUG=*
    ports:
      - "3000:3000"
      - "9229:9229"  # 调试端口
    command: ["npm", "run", "dev"]
```

### 2. 多阶段调试 Dockerfile

```dockerfile
# Dockerfile.dev
FROM node:18-alpine as base

WORKDIR /app

# 安装调试工具
RUN apk add --no-cache git curl vim

# 开发阶段
FROM base as development

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000 9229

CMD ["npm", "run", "dev"]
```

### 3. 健康检查配置

```yaml
services:
  app:
    # ...
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

### 4. 日志配置

```yaml
services:
  app:
    # ...
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

## 故障排除清单

- [ ] 检查 Docker 和 Docker Compose 版本
- [ ] 验证 docker-compose.yml 语法
- [ ] 检查端口冲突
- [ ] 验证文件权限
- [ ] 检查网络连接
- [ ] 查看容器资源限制
- [ ] 验证环境变量
- [ ] 检查依赖项版本

## 进一步学习资源

- [Docker 官方文档](https://docs.docker.com/)
- [Docker Compose 文档](https://docs.docker.com/compose/)
- [Node.js 调试指南](https://nodejs.org/en/docs/guides/debugging-getting-started/)
- [Docker 最佳实践](https://docs.docker.com/develop/dev-best-practices/)

记住：调试是一个迭代过程，从简单的问题开始，逐步深入复杂的问题。保持冷静，系统地检查每个可能的原因。
