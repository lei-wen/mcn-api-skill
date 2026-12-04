# 红火粉丝经济数据 Agent Skill

`mcn-api-skill` 是红火粉丝经济数据 API 的统一入口。四个接口的请求模板、分页规则和字段映射见 [技能入口](mcn-api-skill/SKILL.md)。

## 安装

在项目根目录运行 `./scripts/install.sh codex`。安装器也支持 `claude`、`copilot` 和 `agents`，可传入第二个参数指定技能根目录。手动安装时复制完整的内层 `mcn-api-skill/` 目录。安装后在新会话调用 `$mcn-api-skill`，或直接描述要查询的数据。

## 本地配置

让 Agent 进程继承 `MCN_API_APP_ID` 和 `MCN_API_APP_SECRET`。查询作者经营、复盘或订单收入时，还需设置 `MCN_API_ACCESS_TOKEN`。变量名见 [.env.example](.env.example)。域名已写在各接口指南中。调用模板使用 Bash 和 curl，JSON 请求还使用 jq。

知识付费样本接口在飞书原文中使用 HTTP。鉴权头会以明文传输，仅在允许明文请求的受信网络内调用。

接口依据 [飞书《粉丝经济数据 API》](https://jnjr8fzspd.feishu.cn/docx/Si2tdPkN5oHiXKxZuFBcLkJRnBg)
