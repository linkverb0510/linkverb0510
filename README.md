# linkverb0510

我关注软件测试和数据正确性。这里记录我参与的开源项目，以及可以复现和核对的结果。

## openGauss-workbench

### Data Studio

| 问题 | Issue | PR |
| --- | --- | --- |
| 旧测试编译和空结果集夹具 | [#1422](https://atomgit.com/opengauss/openGauss-workbench/issues/1422) | [#1527](https://atomgit.com/opengauss/openGauss-workbench/pull/1527) |
| 重名列的页面展示与 Excel 取值 | [#1423](https://atomgit.com/opengauss/openGauss-workbench/issues/1423) | [#1526](https://atomgit.com/opengauss/openGauss-workbench/pull/1526) |
| Excel 导出保留字符串和表名中的分号 | [#1424](https://atomgit.com/opengauss/openGauss-workbench/issues/1424) | [#1528](https://atomgit.com/opengauss/openGauss-workbench/pull/1528) |
| 前端类型检查与构建 | [#1425](https://atomgit.com/opengauss/openGauss-workbench/issues/1425) | [#1529](https://atomgit.com/opengauss/openGauss-workbench/pull/1529) |

用 `SELECT 1 AS a, 2 AS a, 3 AS a1;` 复现了两种错值。表格显示 `1, 3, 3`，Excel 导出为 `1, 1, 3`。在本地测试中，修复后两者均为 `1, 2, 3`。测试分别覆盖 Chromium 中的 Vue 表格片段，以及 openGauss、JDBC 和 Apache POI 生成并读回的工作簿，未覆盖完整 DataKit 登录流程。

我确认了四组修改方案。OpenAI Codex（GPT-6）协助定位问题、实现修改、编写并执行测试和整理提交材料。各项审阅及合并状态以对应的 AtomGit PR 为准。

### ApiTest

**ApiTest 教程中的 JSON 响应示例** · [AtomGit Issue #1421](https://atomgit.com/opengauss/openGauss-workbench/issues/1421) · [修复 PR #1525](https://atomgit.com/opengauss/openGauss-workbench/pull/1525)

[原文第 2.4.2 和 2.4.3 节](https://atomgit.com/opengauss/openGauss-workbench/blob/1fe4f64db98f872126e1e11e1c0a71550ba29c06/ApiTest/README.md#L258)的两段示例在 Node.js 24 中均无法通过 `JSON.parse`。删除四个多余的尾逗号后，两段都能解析，用户名、用户 ID 和数组长度的断言也都通过。

我人工审阅了文档改动。OpenAI Codex（GPT-6）协助定位、修订和撰写说明，并执行离线测试。

[我的 AtomGit 主页](https://atomgit.com/qq_40950349)
