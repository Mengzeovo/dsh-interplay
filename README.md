# Interplay

**不止对话，直接交互。** · An interactive workspace for you and your AI agent in DeepSeek Harness.

Interplay 是一个独立维护的 DeepSeek Harness（DSH）插件。它让你和 Agent 围绕同一张页面工作：圈选报表里的一段走势，请 Agent 在原图上标注；选中文稿的一段，先看修改建议，再决定是否采用。

HTML 是页面的载体。Interplay 关注的是你指向了什么、想改什么，以及哪些修改需要你确认。

Interplay builds on inline page rendering in DSH. Its interactive workspace lets you point to an object, ask about a selection and review a proposed change in context. Reports and drafts are examples, not built-in applications.

> **开发进度 · Development status**
> 交互工作台的设计和进度见 [#9](https://github.com/Mengzeovo/dsh-interplay/issues/9)。以上示例说明工作台的交互方式，不代表当前默认分支已经发布这些功能。
> See [#9](https://github.com/Mengzeovo/dsh-interplay/issues/9) for workspace development. The examples describe the workspace experience, not a release from this branch.

## 更名说明 · Renaming

`dsh-t3-html-render` → **`dsh-interplay`**。原仓库已更名，历史与工单保留。现有包名、插件标识及页面引用保持兼容；已链接安装的用户无需移动目录或重复安装。

The repository has a new name. Existing linked checkouts can stay in place. To update an existing clone of this repository using HTTPS:

```sh
git remote set-url origin https://github.com/Mengzeovo/dsh-interplay.git
```

## 致谢与来源 · Acknowledgements

Interplay 早期的渲染设计参考了 [T3 Code](https://github.com/pingdotgg/t3code) 的页面渲染机制、消息约定及部分实现细节，包括响应式宽度档位。感谢 T3 Tools Inc. 和项目贡献者。Interplay 独立开发和维护，与 T3 Code 无官方隶属关系。

Interplay’s early renderer drew on T3 Code’s rendering design, message conventions and implementation details. This project is independently maintained and is not affiliated with or endorsed by T3 Tools Inc.

T3 Code material remains under its [upstream MIT license](https://github.com/pingdotgg/t3code/blob/ddcc48f21e0dcca3b9e9a98093580d622f7fc923/LICENSE), copyright (c) 2026 T3 Tools Inc. The project license below is separate.

## License

[MITNC-1.0 (MIT + No Claude)](LICENSE). MIT-style rights for everyone except Anthropic, PBC and its affiliates and other Excluded Parties, who receive no license of any kind. This is a source-available license, not an OSI-approved open-source license.
