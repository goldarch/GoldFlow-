# GoldFlow

一个轻量级、可配置的 .NET 工作流引擎，基于状态机模式构建，旨在与现有应用架构无缝集成。

## 核心特性

- **可配置**: 流程定义（状态、触发器、流转规则）存储于数据库，无需修改代码即可调整流程。
- **轻量级**: 核心依赖 [Stateless](https://github.com/dotnet-state-machine/stateless)，小巧而强大。
- **易于集成**: 提供通用的服务接口，可以轻松融入任何业务实体。
- **事务安全**: 与上层业务逻辑的事务管理（如 `IBaseService.TransExecuteFunc`）完美结合，保证数据一致性。

## 快速开始

(这里将来可以放一段最简单的使用代码示例)

---
*Powered by GoldArch*
