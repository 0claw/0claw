# 0claw idea

## idea

- 解决痛点:
  - 环境配置维护繁琐
    - 网络不通或缓慢
      - 镜像代理
    - 经常变更升级
    - 容易损坏
    - 多环境同步
      - 一套环境不够用，多套环境方便隔离
      - 家用环境，多台家用电脑
      - 办公环境，个人办公电脑和服务器，团队多台办公电脑维护

- 重心：环境管理
- 目标：ai原生开发集成开发环境 ai native ide

## 环境管理

- 基础设施node uv python mise环境
- 安装agent,升级agent ,配置agent,托管agent
- 扩展，ai原生，用agent的技能实现功能
- 固化，常用技能生成脚本固化
- 从个人桌面级开始，扩展到企业分布级
 
## list

- 0依赖
  - 不依赖外部环境
  - 默认集成精简的agent环境，如mimocode
- 从0开始
  - 一键搞定环境，安装、升级、配置
  - 集成管理流行的agent环境，如claude code\codex
  - 不断扩充完善的体系
- 个人级和企业级
  - 个人级，桌面UI + windows/macos + linux远程机 + 精简最小系统
  - 企业级，可以从桌面级一键交互搭建并维护

## 实现

- rust + 轻量脚本如rhai
  - 参考https://github.com/blockcell-labs/blockcell
- 轻量级gui
  - 参考github.com/crynta/terax-ai
  - Tauri 2 + Rust and React 19

- 集成small Hermes ,调度claude，codex等，集成全栈开发模板，参考Dyad

### 逐层沉淀，分级固化

- 层级：自然语言->DSL->脚本语言->编译语言
- chat交互 -> 沉淀技能 -> dsl固化 ->脚本语言或编译语言优化

### 工作区 + 角色

- 支持一个项目多个工作区，在不同工作区使用不同的配置
- 定义工作区workspace和角色role
  - 在一个工作区内，多个角色分式协作，完成任务
  - 工作区可以组合，复杂任务不同的阶段使用不同的工作区
- 预计定义各种工作区，用于不同的开发目的或开发阶段，使用不同的agent和agent skill组合
如
在设计阶段，使用claude + superpowers的头脑风暴
在审核阶段，使用codex + gstack的QA技能
