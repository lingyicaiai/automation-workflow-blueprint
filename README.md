# Automation Workflow Blueprint

一个 0 登录、0 API、可直接部署的 Web 小工具：
把“我想自动化某个流程”的模糊需求，快速转成可执行的自动化蓝图（流程拆分、字段清单、验收标准、风险建议）。

## Why this
来自近期 Product Hunt/Reddit 对“workflow automation template / playbook / SOP 自动化模板”的持续需求信号。

## Features
- 输入场景、触发、步骤、痛点
- 自动生成：
  - 目标定义
  - 流程分层（触发/处理/执行/监控）
  - 必备字段模板
  - 验收清单
  - 风险与优化建议
- 一键复制结果

## Run locally
直接打开 `index.html`。

## Deploy (Vercel)
这是纯静态站点：
```bash
vercel --prod
```

## License
MIT
