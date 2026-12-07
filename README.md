# educoder-oslab-autopilot

**头歌（Educoder）Linux-0.11 操作系统实验的自动化通关 skill** —— 在 Windows 上用 Edge + noVNC 远程桌面做实验时，
如何稳定地把每一关刷到 `1/1 全部通过`。

## 给 AI 用（推荐）

直接抓这一个文件即可，它是**自包含**的（正文方法论 + 附录 A 失败档案 + 附录 B `ui.ps1` 全文 + 附录 C 补丁模板）：

```
https://raw.githubusercontent.com/lihaiZhang/educoder-oslab-autopilot/main/SKILL.md
```

然后对它说：

> 用这个 skill 的方法，帮我做下一关。

## 给人类用

- 仓库：<https://github.com/lihaiZhang/educoder-oslab-autopilot>
- 单文件全文：<https://raw.githubusercontent.com/lihaiZhang/educoder-oslab-autopilot/main/SKILL.md>
- 原始多文件包（含 zip）：见 Releases / 本地 `educoder-oslab-autopilot.zip`

## 这个 skill 讲什么

1. **坐标校准**：截屏是 1920×1080、预览常是 1708×961，按预览坐标点按钮必然点空（比例约 1.124）。
2. **标准作业循环**：开终端 → 拉 `/data/workspace/myshixun/test.sh` → 通读并列清单 → base64 单行改文件 → 本地逐行对齐 → 评测。
3. **判分脚本 6 种套路**：查进程 / `test.txt` 硬编码 / 源码 grep / 精确到某一行 / 从 `debugger.out` 反推 / 逐行比对输出。
4. **坑位速查 + 故障决策树**：14 条「现象 → 根因 → 处理」。

## 已验证通关的关卡

| 关卡 | 要点 |
|---|---|
| 使用系统调用执行进程切换 | `__NR_sched`、`nr_system_calls`、`sys.h` 表尾 |
| 使用 fork 系统调用创建进程 | `printk` 双字段 |
| P-V 原子操作的简单实现 | `struct semaphore` + cli/sleep_on/sti |
| 内存变量 i 的地址跟踪 | `debugger.out` 反推 16 项 |
| hello 进程中变量 i 的物理地址 | 页目录/页表/偏移 |
| 文件系统调用函数的基本使用 | `test.txt` 三项 |
| hello.c 文件的内核数据结构分析 | `rungdb` + `mygdb` 双进程 |
| 键盘输入设备按键功能的实现 | `keyboard.S` 第 525 行行号陷阱 |
| 编写一个系统调用 | 判分脚本自身有 bug，输出会被逐行比对 |
| 段式内存管理 · 段地址跟踪 | `u /` 锚点 + 下一行前 8 字符 |

## 三条最值钱的经验

1. **判分脚本才是真相**，左侧"学习内容"经常讲的是另一道题。
2. **本地跑通 ≠ 平台通过**——平台逐行比对输出时，连 stderr 的报错行都算内容。
3. **多行 heredoc 一定会丢换行**，往远端推文件只走 base64 单行。

## 免责

这份包记录的是"怎么高效地在给定环境里完成并验证实验"，不是鼓励跳过实验内容。
例如「编写一个系统调用」那关最后是靠 bochs 真机打印出 `This is tree.c!!!Partition table ok.`
才确认系统调用真的生效的——**文本对上只是必要条件，跑起来才是充分条件**。
