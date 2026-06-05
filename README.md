# 0claw

- A sharp claw with zero configuration and zero cost and zero risk
- 零配置零成本零风险的利爪

## 核心

- 零配置、零成本、零风险

## 实现

### 零配置

- 开箱即用
  - 国内默认qwen cli供应，国际默认gemini cli供应。
  - 国内qq机器人通道，国际discord机器人。
- 约定优于配置
  - 在不同业务场景下使用不同的约定，以适配不同的场景需求
- web界面一键配置
  - 针对不同的业务场景，通过简单选择，使用不同的约定配置
  - 提供ui精细化微调配置，类似eclipse或visual studio的树状配置页面
  - 免除繁琐的类似openclaw的cli配置方式

### 零成本

- 集成免费编程智能体cli认证模式，一键调用免费资源

#### 零成本实现

- 直接集成CLIProxyAPI，作为子服务进程
  - [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) star 10.9k

- 集成Antigravity-Manager，并适配web ui
  - [Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) Star 23.6k

### 零风险

- 安全沙箱，严格限制
  - 无状态，每次启动即清除痕迹
  - 无权限，只允许访问指定的资源，其它资源皆无权限限制
- 集成llm安全防护[Aegis.rs](https://github.com/ParzivalHack/Aegis.rs)

#### 零风险实现

- 首选boxlite，启动快，限制严格
- microsoft/litebox
  - [基于Rust的安全沙盒Library OS](https://mp.weixin.qq.com/s/x00MUH7d9BwUubIolad8Sw)
  - [微软开源litebox](https://github.com/microsoft/litebox)
- 次选安全加固的docker
- 专用沙箱
  - [Monty：基于 Rust 的安全 Python 沙箱，专为 AI 代码执行设计](https://mp.weixin.qq.com/s/H4CiuDpPOTmNUYinGpwscA)
    - [Monty-rust的安全python消息](https://github.com/pydantic/monty) star 5.5k