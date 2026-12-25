# selfs

## 是什么

Sumicya 的协作与工程规范。正文见 [GLOBAL.md](GLOBAL.md)，变更与历史见 [CHANGELOG.md](CHANGELOG.md)，许可证为 [GPL-3.0](LICENSE)。

## 从哪下

把规范正文下载到手机下载目录：

```sh
gh api repos/Sumicya/selfs/contents/GLOBAL.md -H 'Accept: application/vnd.github.raw+json' > /storage/emulated/0/Download/GLOBAL.md
```

## 怎么装

把下面的提示词发给会话：

```text
读 Sumicya/selfs main <sha> 的 GLOBAL.md 全文，按 §2 给一行读证（路径、提交 SHA、字节）；再读当前项目 README.md 和相关实现。本轮任务：……
```

## 怎么删

停止发送上面的提示词；下载过的话，删掉 /storage/emulated/0/Download/GLOBAL.md。

规范：https://github.com/Sumicya/selfs/blob/main/GLOBAL.md
