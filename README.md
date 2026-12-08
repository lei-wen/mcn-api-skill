# 红火粉丝经济数据 Agent Skill

`mcn-api-skill` 是遵循 [Agent Skills 开放格式](https://agentskills.io/) 的红火粉丝经济数据 API 统一入口。Agent 根据查询意图选择接口、确认参数和日期范围，再按接口规则分页。安装一次即可使用四份接口指南。

## 能力范围

| 数据表 | 能力 | 接口指南 |
|---|---|---|
| 作者经营主表 | 查询作者资料、认证和付费资格、粉丝数、推单及近 7 天和近 30 天经营指标 | [作者经营主表](mcn-api-skill/skills/mcn-api-creator-stat/SKILL.md) |
| 知识付费内容样本表 | 查询付费内容及访问、解锁、订单和转化数据，支持近一个月查询和按日历史回补 | [知识付费内容样本表](mcn-api-skill/skills/mcn-api-content-sample/SKILL.md) |
| 复盘内容样本表 | 查询复盘正文、关联作品和比赛结果，支持全量和日拉取 | [复盘内容样本表](mcn-api-skill/skills/mcn-api-review-content/SKILL.md) |
| 订单收入明细表 | 查询逐笔订单、实付金额、分账和退款，支持全量和按日拉取 | [订单收入明细表](mcn-api-skill/skills/mcn-api-content-order/SKILL.md) |

各接口指南包含请求地址、参数、分页规则、curl 模板和字段映射。按业务意图选择接口时可查看 [技能入口](mcn-api-skill/SKILL.md)。

## 支持的 Agent

| Agent | 用户级安装目录 | 调用方式 |
|---|---|---|
| Codex | `${CODEX_HOME:-$HOME/.codex}/skills/mcn-api-skill` | `$mcn-api-skill` 或自然语言 |
| Claude Code | `~/.claude/skills/mcn-api-skill` | `/mcn-api-skill` 或自然语言 |
| GitHub Copilot | `~/.copilot/skills/mcn-api-skill` 或 `~/.agents/skills/mcn-api-skill` | 自然语言 |
| 其他兼容 Agent Skills 的客户端 | 客户端指定的技能根目录下的 `mcn-api-skill/` | 按客户端规则调用 |

项目级安装可选用 Claude Code 的 `.claude/skills/`，或 GitHub Copilot 的 `.github/skills/`、`.claude/skills/`、`.agents/skills/`。具体位置见 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)和 [GitHub Copilot 技能文档](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)。

## 安装

### 让 Codex 自动安装

如果 Codex 提供 `$skill-installer`，将下面这句话发送给 Codex。

```text
使用 $skill-installer 从 GitHub 仓库 lei-wen/mcn-api-skill 的 master 分支安装 mcn-api-skill 目录，使用 git 安装方式。
```

对应的安装器参数如下。

```text
--repo lei-wen/mcn-api-skill --ref master --path mcn-api-skill --method git
```

### 使用安装脚本

```bash
git clone --depth 1 --branch master https://github.com/lei-wen/mcn-api-skill.git
cd mcn-api-skill
./scripts/install.sh codex
```

可将 `codex` 替换为 `claude`、`copilot` 或 `agents`。安装脚本也接受第二个参数作为技能根目录，例如 `./scripts/install.sh copilot "$PWD/.github/skills"`。安装器遇到同名目录时会停止，请先确认如何处理已有版本。

### 手动安装

将仓库内的 `mcn-api-skill/` 目录连同接口指南一起复制到目标客户端的技能根目录。安装完成后开启新会话，或按客户端要求刷新技能索引。

## 本地配置

让 Agent 进程继承 `MCN_API_APP_ID` 和 `MCN_API_APP_SECRET`。查询作者经营、复盘或订单收入时，还需设置 `MCN_API_ACCESS_TOKEN`。变量名见 [.env.example](.env.example)。域名已写在各接口指南中。调用模板使用 Bash 和 curl，JSON 请求还使用 jq。

知识付费样本接口在飞书原文中使用 HTTP。鉴权头会以明文传输，仅在允许明文请求的受信网络内调用。

接口依据 [飞书《粉丝经济数据 API》](https://jnjr8fzspd.feishu.cn/docx/Si2tdPkN5oHiXKxZuFBcLkJRnBg)
