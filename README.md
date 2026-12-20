# Sumicya 规范

本仓库维护项目工作的唯一全局规范。规范正文见 [GLOBAL.md](GLOBAL.md)，变更与历史见 [CHANGELOG.md](CHANGELOG.md)。以 selfs 生效提交为准：取所有 heads 中提交时间最新的分支，不退回 main。每轮引用规范时附完整提交 SHA 和文件链接。默认分支落后于生效提交时，报告实际状态，不用默认分支冒充最新版。

## 使用

每个工程任务先确定 selfs 生效提交，读取该提交的 GLOBAL.md 全文，再读取目标项目 README.md 和相关实现。按 GLOBAL.md 的「真实性与权威」「问题分析与证据」「提问与执行」执行；事实标为观测、推断或不知道。无法读取远端时如实说明，不得假称已读最新。

```text
读 Sumicya/selfs 生效提交 <ref> <sha> 的 GLOBAL.md 全文，按 §2 给读证（路径、提交 SHA、字节、首中尾行、采样时刻）；再读当前项目 README.md 和相关实现。本轮任务：……
```

项目事实与必要限制写入项目 README.md，末行为规范指针 https://github.com/Sumicya/selfs/blob/main/GLOBAL.md，不钉 SHA；任何仓库不得留 AGENTS.md。README 不复制全局规则，不写版本号或同步戳，不登记会话脚本或假引擎替身。发现项目条目与规范冲突，当轮修正并报告。无法读取远端时如实说明。

## 修改

修改规范时，先清除相反表述与死引用，再同步 GLOBAL.md、README.md、CHANGELOG.md。变更记录必须包含事故或需求、变更内容与归属章节、验收命令及预期结果；删除规则时补充旧条款映射和删除影响。历史记录只追加，不删除或改写。

版本命名统一按 GLOBAL.md §6：第四段是去版本号内容的当日号，第五段与 VERSION_CODE 同为 GitHub Actions `run_number`；产物统一保留 5 天；项目脚本、工作流和产物元数据必须一致。本轮改动提交到工作分支，验收通过后快进到 main（GLOBAL.md §7），用户入口一律指向 main；收尾按 GLOBAL.md「最终验收」逐项核验。发布、部署和其他对外动作按 GLOBAL.md「外部动作与权限」执行。

本仓不维护各项目实时状态表，也不设置规范检查 CI；规范核对由 agent 在会话中完成。

## 许可证

本仓采用 GNU General Public License v3.0（GPL-3.0），全文见 [LICENSE](LICENSE)。引用、转载或改写规范条文须遵守该许可；各项目仓库保留自己的 LICENSE。GPL-3.0 与 OFL-1.1 执行要求见 GLOBAL.md 附录 D。

规范指针：[GLOBAL.md](GLOBAL.md)「真实性与权威」
