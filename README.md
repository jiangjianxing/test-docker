# Docker Compose Watch 示例项目

这是一个最小的 Docker Compose Watch 可运行项目示例。

## 项目结构

- `app.js` - 简单的 Express.js 服务器
- `package.json` - Node.js 项目配置
- `Dockerfile` - Docker 镜像构建文件
- `docker-compose.yml` - Docker Compose 配置，包含 watch 功能
- `DEBUGGING.md` - 详细的调试指南和故障排除文档

## 如何运行

1. 确保安装了 Docker 和 Docker Compose
2. 在项目根目录运行：
   ```bash
   docker compose watch
   ```
3. 访问 http://localhost:3000 查看应用
4. 访问 http://localhost:3000/health 查看健康检查

## Watch 功能说明

当你修改文件时，Docker Compose 会自动：

- **修改 `app.js`**: 同步文件到容器，应用会自动重启（由于 nodemon 或类似机制）
- **修改 `package.json`**: 重新构建镜像
- **修改 `package-lock.json`**: 重新构建镜像

## 测试 Watch 功能

1. 保持 `docker compose watch` 运行
2. 修改 `app.js` 中的消息文本
3. 保存文件，观察 Docker Compose 的输出
4. 刷新浏览器查看变化

## 停止服务

按 `Ctrl+C` 停止 watch 模式。

## 调试和故障排除

如果遇到问题，请参考 [`DEBUGGING.md`](DEBUGGING.md) 文件，其中包含：

- 容器日志调试方法
- 进入容器调试技巧
- 网络调试指南
- 应用级调试配置
- Docker Compose Watch 相关问题解决
- 常见问题和解决方案

该文档提供了完整的调试工具箱，帮助你系统地排查和解决问题。
