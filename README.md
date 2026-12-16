# 源码学习与技术设计 Skills

本仓库维护三个技能，分别用于仓库级架构学习、单模块源码学习和技术方案写作。

| 技能 | 用途 | 配套内容 |
| --- | --- | --- |
| [code-study-global](code-study-global/SKILL.md) | 持续维护仓库级架构知识库，按需总结值得学习的设计及其解决的问题，默认输出到 `docs/code-study-global/` | [机制解释指南](code-study-global/references/mechanism-explanations.md)、运行记录脚本与参考、模板、测试、安装脚本 |
| [code-study-module](code-study-module/SKILL.md) | 围绕指定模块或链路生成有源码引用的学习文档 | 状态溯源参考、行为评估用例和源码样例 |
| [technical-design](technical-design/SKILL.md) | 根据需求和现有代码撰写、修改或评审技术方案，说明实现流程、职责边界和改动范围 | [写作示例](technical-design/references/writing-patterns.md)、[Codex 界面配置](technical-design/agents/openai.yaml) |

两个源码学习技能需要在请求中明确指定 `code-study-global` 或 `code-study-module`。撰写或评审技术方案时，可以直接描述任务，也可以显式指定 `$technical-design`。

## 安装与维护

将对应技能的整个目录安装到客户端的 skills 目录，保留其中的参考文档、脚本和模板。`code-study-global` 的安装方式见其 [README](code-study-global/README.md#安装)。

本仓库作为维护源；修改、验证并提交后，再按需更新本机安装副本。仓库同步不会自动覆盖本机已安装的技能。不要提交缓存、调试运行日志或本地凭据。

## 验证

`code-study-global` 使用 Python 3.11 或更高版本。在隔离环境中安装开发依赖并运行测试：

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -e './code-study-global[dev]'
.venv/bin/python -m pytest code-study-global/tests
```

运行记录脚本只依赖 Python 标准库，无需安装第三方运行依赖；上面的开发环境用于运行测试。

`code-study-module` 的行为评估方法见 [evals/RUNNING.md](code-study-module/evals/RUNNING.md)。校验 JSON 和样例路径不能替代实际行为评估。
