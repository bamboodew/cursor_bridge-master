# Cursor Bridge

🚀 一键启动的 OpenAI 兼容 Cursor.com API 桥接服务

## ✨ 特性

- 🔌 **一键启动**: 运行 `npm start` 即可，自动处理浏览器和脚本注入
- 🌐 **OpenAI 兼容**: 提供标准的 `/v1/chat/completions` 接口
- 🤖 **多模型支持**: Claude Sonnet 4, Opus 4.1, GPT-5, Gemini 2.5 Pro, DeepSeek V3.1
- 📡 **流式响应**: 支持 Server-Sent Events 实时流式输出
- 🎯 **智能注入**: 自动打开浏览器并注入桥接脚本
- 🛡️ **容错处理**: 自动检测验证页面，支持手动处理后继续

## 🚀 快速开始

### 前置要求
- Node.js 14+ 和 npm
- Chrome、Chromium 或 Edge 浏览器
- Windows、macOS 或 Linux 操作系统

### 1. 克隆或下载项目
```bash
# 如果有 Git
git clone https://github.com/your-repo/cursor-bridge.git
cd cursor-bridge

# 或直接下载 ZIP 文件并解压
cd C:\Users\mi\Downloads\cursor_bridge-master
```

### 2. 安装依赖
```bash
npm install
```

### 3. 配置环境（重要）
```bash
# Windows
copy .env.example .env

# Linux/Mac
cp .env.example .env
```

编辑 `.env` 文件，使用推荐的本地开发配置：
```
AUTO_BROWSER=true
HEADLESS=false
DEBUG=true
```

### 4. 一键启动
```bash
npm start
```

就这么简单！服务器会自动：
- ✅ 启动 API 服务器 (端口 8000)
- ✅ 打开浏览器窗口
- ✅ 导航到 https://cursor.com/cn/learn
- ✅ 自动注入桥接脚本

### 5. 处理验证（如果需要）
如果遇到人机验证或需要登录，在自动打开的浏览器窗口中完成即可。

### 6. 测试连接
```bash
# 测试健康状态
curl http://localhost:8000/health

# 发送测试消息
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-4-20250514",
    "messages": [{"role": "user", "content": "你好"}],
    "stream": true
  }'
```

### ⚡ 快速提示
- 🔴 **重要**：保持浏览器窗口打开，关闭会中断服务
- 🔴 **重要**：使用完整路径 `/v1/chat/completions`
- 💡 如遇到 413 错误，参见故障排除部分
- 💡 如遇到 404 错误，检查 API 路径是否正确

## ⚙️ 配置选项

复制 `.env.example` 为 `.env` 并修改配置：

```bash
# Windows
copy .env.example .env

# Linux/Mac
cp .env.example .env
```

**推荐的本地开发配置**：
```bash
# 服务器端口
PORT=8000

# 是否启用自动浏览器
AUTO_BROWSER=true   # true: 自动模式（推荐）, false: 手动模式

# 是否以无头模式运行浏览器
HEADLESS=false      # false: 可视模式（推荐本地开发）, true: 无头模式

# 是否启用调试日志
DEBUG=true          # true: 详细日志（推荐）, false: 基本日志

# 浏览器选择（可选）
BROWSER=auto        # auto: 自动检测, edge/chrome/chromium: 指定浏览器
```

### 📋 使用场景配置

| 场景 | AUTO_BROWSER | HEADLESS | DEBUG | 说明 |
|------|-------------|----------|-------|------|
| **本地开发** | `true` | `false` | `true` | 推荐配置，可视化调试 |
| **服务器部署** | `true` | `true` | `false` | 生产环境，稳定运行 |
| **Docker 容器** | `true` | `true` | `true` | 容器化部署，便于监控 |
| **手动模式** | `false` | `false` | `false` | 完全手动控制 |

### 🚀 启动方式

```bash
# 默认启动 (读取 .env 配置)
npm start

# 自动模式 (有界面)
npm run start:auto

# 手动模式
npm run start:manual

# 无头模式 (适用于服务器)
npm run start:headless

# Docker 模式 (无头+调试)
npm run start:docker
```

## 🔧 手动模式

如果自动模式失败，可以设置 `AUTO_BROWSER=false` 或使用手动模式：

1. 访问 http://localhost:8000 查看详细说明
2. 手动打开 https://cursor.com/cn/learn
3. 在控制台运行注入脚本

## 📚 支持的模型

- `claude-sonnet-4-20250514` (默认)
- `claude-opus-4-1-20250805`
- `claude-opus-4-20250514`
- `gpt-5`
- `gemini-2.5-pro`
- `deepseek-v3.1`

## 🔍 故障排除

### 常见问题及解决方案

#### 1. PayloadTooLargeError (413 错误)
**错误信息**：
```
PayloadTooLargeError: request entity too large
```

**原因**：默认的请求体大小限制太小（默认 100kb）

**解决方案**：
修改 `src/index.js` 文件，增加请求体大小限制：
```javascript
// 找到这一行
app.use(express.json());

// 修改为
app.use(express.json({ limit: '50mb' }));
app.use(express.urlencoded({ limit: '50mb', extended: true }));
```

然后重启服务：
```bash
# Windows - 先停止所有 node 进程
taskkill /F /IM node.exe

# 重新启动
npm start
```

#### 2. 404 错误 - Cannot POST /chat/completions
**错误信息**：
```
Cannot POST /chat/completions
```

**原因**：API 路径不正确

**解决方案**：
确保使用完整的路径 `/v1/chat/completions`：
- ❌ 错误：`http://localhost:8000/chat/completions`
- ✅ 正确：`http://localhost:8000/v1/chat/completions`

**正确的调用示例**：
```bash
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-4-20250514",
    "messages": [{"role": "user", "content": "你好"}],
    "stream": true
  }'
```

#### 3. 浏览器连接问题
- **浏览器未打开**: 检查是否安装了 Chrome/Chromium/Edge
- **注入失败**: 尝试手动模式或检查网络连接
- **验证问题**: 在自动打开的浏览器中完成验证即可
- **API 调用失败**: 确保浏览器窗口保持打开状态（关闭浏览器会中断服务）

#### 4. 端口冲突
如果端口 8000 已被占用，可以在 `.env` 文件中修改：
```bash
PORT=8080  # 或其他可用端口
```

#### 5. Node 进程残留
如果服务无法启动，可能有残留的 Node 进程：
```bash
# Windows
taskkill /F /IM node.exe

# Linux/Mac
killall node
```

### 本地运行注意事项
- **保持浏览器窗口打开**: 关闭浏览器窗口会中断 API 服务
- **使用正确的 API 路径**: 必须包含 `/v1` 前缀
- **配置文件检查**: 确保 `.env` 文件存在并配置正确
- **依赖安装完整**: 确保 `npm install` 成功完成

### Docker 运行常见问题
- **容器启动失败**: 检查是否分配足够的共享内存 `--shm-size=2g`
- **Chrome 崩溃**: 确保使用了 `--security-opt seccomp:unconfined`
- **403 错误**: 在首次使用时可能需要手动验证，建议先用可视模式完成验证
- **内存不足**: Chrome 在容器中需要更多内存，建议至少 2GB

### 服务状态检查
```bash
# 检查服务是否运行
curl http://localhost:8000/health

# 返回示例
{
  "status": "ok",
  "activeStreams": 0,
  "timestamp": "2025-09-28T00:00:00.000Z"
}
```

### 环境变量详细说明
| 变量 | 默认值 | 说明 |
|------|--------|------|
| `PORT` | `8000` | API 服务器端口 |
| `AUTO_BROWSER` | `true` | 是否自动启动浏览器 |
| `HEADLESS` | `false` | 是否无头模式（false = 可见浏览器） |
| `DEBUG` | `false` | 是否显示详细日志 |
| `BROWSER` | `auto` | 浏览器选择（auto/edge/chrome/chromium） |

## 🐳 Docker 部署

### 快速启动

```bash
# 1. 配置环境变量 (修改 .env 文件)
# AUTO_BROWSER=true
# HEADLESS=true
# DEBUG=true

# 2. 构建并启动 (首次构建需要5-10分钟，请耐心等待)
docker-compose up -d

# 3. 查看构建和运行日志
docker-compose logs -f cursor-bridge

# 4. 停止服务
docker-compose down
```

### ⏱️ 构建时间说明

Docker 首次构建需要：
- 📦 **下载基础镜像**: ~1-2分钟
- 🛠️ **安装系统依赖**: ~2-3分钟
- 📦 **安装 Node.js 依赖**: ~3-5分钟
- 🏗️ **总计时间**: 约5-10分钟 (取决于网络速度)

**💡 提示**: 构建过程中如果卡在 npm 安装步骤，请耐心等待，这是正常现象。

### Docker 命令

```bash
# 构建镜像
docker build -t cursor-bridge .

# 运行容器
docker run -d \
  --name cursor-bridge \
  -p 8000:8000 \
  -e AUTO_BROWSER=true \
  -e HEADLESS=true \
  --shm-size=2g \
  cursor-bridge

# 查看容器日志
docker logs -f cursor-bridge
```

### 访问地址

```bash
# 直接访问 API
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "claude-sonnet-4-20250514", "messages": [{"role": "user", "content": "Hello"}], "stream": true}'

# 查看使用说明
open http://localhost:8000
```

## 🏗️ 架构说明

本项目采用混合架构：
- **Node.js 服务器**: 提供 OpenAI 兼容接口
- **自动浏览器**: Puppeteer 自动化浏览器操作
- **注入脚本**: 在真实浏览器环境中拦截 Cursor API
- **轮询机制**: 服务器与浏览器间的通信桥梁
- **Docker 支持**: 容器化部署，支持无头模式

## 📊 API 使用示例

### Python 示例
```python
import requests
import json

url = "http://localhost:8000/v1/chat/completions"
headers = {"Content-Type": "application/json"}
data = {
    "model": "claude-sonnet-4-20250514",
    "messages": [
        {"role": "user", "content": "你好，请介绍一下你自己"}
    ],
    "stream": False  # 设为 True 启用流式响应
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

### JavaScript/Node.js 示例
```javascript
const axios = require('axios');

const data = {
  model: "claude-sonnet-4-20250514",
  messages: [
    { role: "user", content: "你好" }
  ],
  stream: true
};

axios.post('http://localhost:8000/v1/chat/completions', data)
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```

### 使用 OpenAI SDK（兼容模式）
```python
from openai import OpenAI

# 配置客户端指向本地服务
client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="not-needed"  # 本地服务不需要 API key
)

response = client.chat.completions.create(
    model="claude-sonnet-4-20250514",
    messages=[
        {"role": "user", "content": "你好"}
    ],
    stream=True
)

for chunk in response:
    if chunk.choices[0].delta.content is not None:
        print(chunk.choices[0].delta.content, end="")
```

## ✅ 健康检查

检查服务状态：
```bash
# 健康检查端点
curl http://localhost:8000/health

# 查看支持的模型列表
curl http://localhost:8000/v1/models
```

## 📝 更新日志

- **v1.0.0** - 初始版本
  - 支持 OpenAI 兼容 API
  - 自动浏览器注入
  - 支持多种 AI 模型
  - 修复大请求体限制问题（支持 50MB）
  - 完善错误处理和故障排除文档

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

## ⚠️ 免责声明

本项目仅供学习和研究使用。使用本项目时，请遵守相关服务的使用条款。