# Hermes Agent 实践记录

这次主要做了两件事：

- 在本地把 Hermes Agent 跑起来
- 把 Hermes 接入了 QQ Bot，并完成了实际对话验证

配置过程主要参考 Hermes 官方文档。  
这个仓库主要记录我实际完成了什么，以及对应的效果截图。

## 我实际完成的内容

### 1. 跑通 Hermes CLI
我在本地环境中成功启动了 Hermes，并能在 CLI 中和它正常对话。

<img width="2559" height="1310" alt="image" src="https://github.com/user-attachments/assets/64f76681-6d66-4b46-8772-a5b4ad2c8cb7" />
<img width="2559" height="1527" alt="image" src="https://github.com/user-attachments/assets/1284e0fa-7eff-41da-8f87-d53b9dfeba65" />


### 2. 接入 QQ Bot
我完成了 QQ Bot 的接入配置，并成功通过 QQ 给 Hermes 发消息、收到回复。

<img width="2103" height="1164" alt="image" src="https://github.com/user-attachments/assets/d522f351-47c8-4768-a1ac-0f52a3d0d503" />
<img width="2097" height="1161" alt="image" src="https://github.com/user-attachments/assets/044e6bb2-ea4e-461b-9ef3-666c89067ffd" />


### 3. 验证 Hermes 在不同入口可用
我分别验证了：

- CLI 入口可用
- QQ 入口可用

也就是说，这次已经把 **“本地 Agent → 外部消息入口”** 这条链路跑通了。

## 我的一个直接感受

我现在对 Hermes 的感觉是：

**它不只是一个聊天机器人，而是一个可以跑在本地、接模型、接消息平台的 Agent runtime。**

## 配置参考

配置过程主要参考 Hermes 官方文档：

- [Hermes Docs](https://hermes-agent.nousresearch.com/docs/)
- [Configuration](https://hermes-agent.nousresearch.com/docs/user-guide/configuration)
- [Messaging Gateway](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/)
- [QQ Bot](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/qqbot)
