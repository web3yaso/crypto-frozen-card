# crypto-frozen-card

> A Claude Code skill for handling mainland-China crypto OTC card-freezing scenarios.
> 中国大陆币圈冻卡实务指南（Claude Code Skill）。

## 这个 skill 解决什么问题

银行卡因虚拟货币交易（卖 U 出金、买 U 入金、P2P）被冻结，是中国大陆币圈用户最常见、也最焦虑的场景。普通 LLM 容易给两类错误回答：

- **过度恐吓**：把一次普通的银行风控冻结说成刑事大事
- **模板化建议**：不区分风控冻结 / 司法冻结、本地 / 异地公安、是否签过训诫书，给所有人发同一份"标准答案"

本 skill 强制 Claude 先做**六个变量的诊断**（冻结类型、机关位置、入金/出金、金额、是否已被联系、交易渠道），再给针对性建议；同时覆盖帮信罪、掩隐罪、非法经营罪、训诫书风险、找律师尽调清单等高频实务话题。

## 触发场景

包括但不限于：冻卡、卖 U 冻卡、P2P 被冻、出金被冻、买 USDT 被冻、解冻银行卡、断卡行动、帮信罪、掩隐罪、训诫书、司法冻结、银行风控冻结、外地公安、收到赃款、退赔/退赃、卖币后卡不能用、卡里钱被划走……

支持中英双语输入。不会在用户只问虚拟货币技术、行情、合约、链上分析等无关问题时触发。

## 安装

把 `crypto-frozen-card/` 目录放到 Claude Code 的 skill 加载路径下：

**项目级**（仅当前项目可用）：

```bash
git clone https://github.com/<your-username>/crypto-frozen-card.git \
  <your-project>/.claude/skills/crypto-frozen-card
```

**用户级**（所有项目可用）：

```bash
git clone https://github.com/<your-username>/crypto-frozen-card.git \
  ~/.claude/skills/crypto-frozen-card
```

重启 Claude Code 后会自动加载。在对话中说"我卡被冻了"等触发语即可激活。

## 示例

见 [`examples/`](./examples/)：

| 文件 | 场景 |
|------|------|
| [`01-bank-risk-control.md`](./examples/01-bank-risk-control.md) | 银行风控冻结，轻度处置 |
| [`02-judicial-freeze.md`](./examples/02-judicial-freeze.md) | 异地公安司法冻结 + 退赔谈判 |
| [`03-warning-letter.md`](./examples/03-warning-letter.md) | 解冻时被要求签训诫书的风险提醒 |

## 设计原则

1. **先诊断再开方**：用户进来就问"怎么办"时，先回问关键变量，不套模板
2. **行动优先**：先告诉用户"现在该做什么"，法理科普放后面
3. **不背书具体律师**：只建议搜索方向，不给名字、不给报价
4. **承认不确定性**：不给"一定能解冻""一定不会被起诉"这类承诺
5. **跟随用户语言**：中文输入用中文，英文输入用英文（法律术语保留中文原词+括注）

## 免责声明

本 skill 提供的是法律科普和信息整理，**不是正式法律意见**。所引法律条文（帮信罪、掩隐罪、非法经营罪、妨害信用卡管理罪、司法冻结期限等）以现行立法和司法解释为准，使用者应自行核验。涉及刑事风险时务必咨询专业刑事律师。

## License

MIT
