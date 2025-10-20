# AI-HTTPServer: C++ 高性能 AI 应用服务框架

本项目是一个基于C++17和Muduo网络库构建的高性能HTTP/S服务器框架，并在此框架之上实现了一个功能丰富、多模态、可扩展的AI助手应用。

该框架从底层网络I/O到上层AI业务逻辑均进行了精心设计，展示了如何构建一个企业级的C++后端服务，重点突出了异步处理、模型集成和系统解耦。

## 一、 核心特性

### 1\. HttpServer 核心框架

  * **高性能网络模型**: 基于Muduo库的Reactor（I/O多路复用）模型，实现多线程、事件驱动的非阻塞网络I/O。
  * **HTTP/S 支持**: 完整实现了HTTP报文的解析 (`HttpContext`) 和响应 (`HttpResponse`)。通过集成OpenSSL，封装了`SslContext`和`SslConnection`，提供了开箱即用的HTTPS支持。
  * **中间件支持**: 实现了`MiddlewareChain`，允许在请求处理前后插入逻辑（如`CorsMiddleware`），实现AOP（面向切面编程）。
  * **动态路由**: 强大的路由模块 (`Router`)，支持基于`std::regex`的动态路由和参数提取，以及RESTful API设计。
  * **会话管理**: 内置`SessionManager`，通过Cookie实现有状态的用户会话，支持登录认证。
  * **数据库连接池**: 高效的单例MySQL连接池 (`DbConnectionPool`)，实现数据库连接的线程安全复用。

### 2\. AI 助手应用 (AIApps)

  * **可插拔AI模型**: 通过**策略模式** (`AIStrategy.h`) 和**工厂模式** (`AIFactory.h`)，将不同的大模型（如阿里云通义千问、豆包）API封装为不同策略，实现了AI模型的动态切换和轻松扩展。
  * **AI Agent (Tool-Use)**: 实现了`AIToolRegistry`，允许AI模型通过特定的JSON响应格式调用本地注册的C++工具（如`get_weather`, `get_time`），实现了RAG/Tool-Use的核心能力。
  * **异步高性能**: 为解决数据库写入在高并发下的I/O瓶颈，引入**RabbitMQ** (`MQManager.h`)。聊天API（生产者）将聊天记录快速发布到消息队列，由一个独立的消费者线程池 (`RabbitMQThreadPool`) 异步写入数据库，极大降低了API响应延迟。
  * **多模态能力**:
      * **图像识别**: 集成**ONNX Runtime**和**OpenCV**，`ImageRecognizer` 能够在服务器本地加载和运行ONNX模型（如`mobilenetv2`），实现高效的图像分类。
      * **语音合成 (TTS)**: `AISpeechProcessor` 使用libcurl调用百度语音API，实现在线文本转语音功能。

## 二、 技术栈

| 类别 | 技术 | 描述 |
| --- | --- | --- |
| **核心语言** | C++17 | 项目主要开发语言 |
| **网络框架** | Muduo | 核心Reactor网络库，用于事件驱动和I/O多路复用 |
| **安全** | OpenSSL | 实现HTTPS (SSL/TLS) 支持 |
| **AI (本地)** | ONNX Runtime | 用于在本地执行`mobilenetv2`等图像识别模型 |
| **AI (云端)** | libcurl | 用于调用大模型API（阿里、豆包）和百度语音TTS |
| **图像处理** | OpenCV | `ImageRecognizer`中用于图像的预处理 |
| **消息队列** | RabbitMQ (SimpleAmqpClient) | 用于异步处理聊天记录入库，实现服务解耦 |
| **数据库** | MySQL (mysqlcppconn) | 业务数据库（存储用户信息、聊天记录） |
| **序列化** | nlohmann/json | C++ JSON库，用于处理API请求和响应 |
| **构建** | CMake | 跨平台项目构建系统 |

## 三、 项目架构与目录结构

项目在逻辑上分为两层：底层的`HttpServer`框架和上层的`AIApps`应用。

```
AI-HTTPServer/
├── AIApps/                      # AI 助手应用层
│   ├── ChatServer/
│   │   ├── include/
│   │   │   ├── AIUtil/          # AI 核心工具 (策略, 工厂, RAG, ONNX, TTS, MQ)
│   │   │   └── handlers/      # AI 应用的所有API路由处理器
│   │   ├── resource/        # AI 应用的前端页面 (HTML/JS) 和配置文件
│   │   └── src/             # AI 应用的实现
│   └── main.cpp           # AI 应用的启动入口
├── HttpServer/                  # HTTP 框架核心层
│   ├── include/
│   │   ├── http/            # HTTP 协议解析、请求、响应、服务器
│   │   ├── middleware/      # 中间件 (CORS)
│   │   ├── router/          # 路由模块
│   │   ├── session/         # 会话管理模块
│   │   ├── ssl/             # SSL/TLS 模块
│   │   └── utils/           # 工具 (数据库连接池, 文件读取)
│   └── src/                 # HTTP 框架的实现
├── AIAppsCMakeLists.txt         # AI 应用的 CMake 构建脚本
└── CMakeLists.txt               # 项目根构建脚本
```

## 四、 环境依赖与配置

### 1\. 依赖库

确保你的系统（推荐 Ubuntu 22.04）已安装以下依赖：

```sh
sudo apt update
# 基础构建
sudo apt install g++ cmake make
# Muduo 依赖
sudo apt install libboost-all-dev
# 框架依赖
sudo apt install libssl-dev libcurl4-openssl-dev
# 数据库
sudo apt install libmysqlcppconn-dev
# AI (MQ)
sudo apt install librabbitmq-dev
# AI (多模态)
sudo apt install libopencv-dev
```

**需要手动安装的库:**

  * **Muduo**: 请遵循其官方指南编译安装。
  * **SimpleAmqpClient**: 请从其GitHub仓库编译安装。
  * **ONNX Runtime**: 请从其GitHub Release下载C++版本的预编译库。

### 2\. 环境变量配置

AI服务依赖外部API Key，你需要通过环境变量配置它们：

```sh
# 阿里云通义千问 API Key
export DASHSCOPE_API_KEY="sk-your-aliyun-key"
# 豆包大模型 API Key
export DOUBAO_API_KEY="your-doubao-key"
# 阿里云RAG知识库ID (如果使用)
export Knowledge_Base_ID="your-rag-kb-id"
# 百度语音TTS API
export BAIDU_CLIENT_ID="your-baidu-tts-client-id"
export BAIDU_CLIENT_SECRET="your-baidu-tts-client-secret"
```

### 3\. 数据库与消息队列

  * **MySQL**: 确保MySQL服务正在运行。在`AIApps/ChatServer/src/ChatServer.cpp`中修改数据库连接信息（默认为`root/123456`, `ChatHttpServer`库）。
  * **RabbitMQ**: 确保RabbitMQ服务正在运行（`localhost:5672`）。

## 五、 编译与运行

1.  **克隆项目**

    ```sh
    git clone [your-repo-url]
    cd AI-HTTPServer
    ```

2.  **创建build目录**

    ```sh
    mkdir build
    cd build
    ```

3.  **CMake & Make**

    ```sh
    # 默认构建 AIApps (由根 CMakeLists.txt 控制)
    cmake ..
    make
    ```

4.  **运行**
    可执行文件为 `http_server`。

    ```sh
    # 默认在 80 端口运行，可能需要 sudo
    sudo ./http_server

    # 或者指定端口（例如 8080）
    ./http_server -p 8080
    ```

5.  **访问服务**
    程序运行后，在浏览器访问 `http://[your-ip]:[port]/` 即可打开AI助手登录页面。

## 六、 总结

AI-HTTPServer是一个基于C++的高性能HTTP服务器框架，旨在简化Web应用的开发与部署。通过结合Reactor模型、OpenSSL和多线程技术，提供了高效的请求处理、安全通信和并发支持。

该框架支持动态路由、中间件和会话管理，并在此基础上构建了一个高度解耦、可扩展的AI应用服务，集成了多模态、工具调用和异步消息队列等现代化后端技术。项目的设计考虑了性能和扩展性，适合在现代Web服务中使用。