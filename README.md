# Empirical Paper Review｜中文实证论文证据审阅

适用于中文实证研究初稿、返修和送审前的证据核对。首要任务是判断**主张是否被现有证据支持**，之后才是措辞和结构。不自动复现回归、联网查文献或编辑原稿。

把完整的 `skills/empirical-paper-review/` 复制到目标项目的 `.agents/skills/` 下，在新 Codex 聊天显式调用 `$empirical-paper-review`。不需要安装 Python 包，不需要额外 API 或插件。

示例提示： “用这个 Skill 审阅这份稿件。先检查核心结果的测量、识别和结论，按 P0/P1/P2 给出定位与修正验收条件，不修改文件。” 可参考[合成例子](examples/synthetic-review.md)。

这个公开版不包含真实论文、同行意见、研究数据或历史报告。仓库内容采用 [MIT 许可证](LICENSE)。
