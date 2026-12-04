# 0.4 Linux 命令行入门

## 为什么学这个

渗透的目标机，以及你以后用的攻击机（Kali），大多是 Linux。拿到一个 shell 之后，你能做的就是敲命令：找文件、看配置、查进程、找有没有可以提权的地方。这一课只求够用：认识十几个最常用的命令，在命令行里不迷路。

学完这一课，连上一台陌生的 Linux 机器后，你知道怎么看清它上面有什么。

## 先备概念

- [ ] 命令行：不用鼠标，靠输入命令操作电脑。
- [ ] SSH：加密地登录另一台机器。你这台电脑的 Git Bash 里已经自带 ssh 命令。

## 学习材料

官方，英文：

- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)：用 SSH 登录练习机，每一关的答案就是登录下一关的密码。从 [Level 0](https://overthewire.org/wargames/bandit/bandit0.html) 开始，用户名和密码都是 bandit0。
- 登录命令：`ssh bandit.labs.overthewire.org -p 2220`

中文辅助：

- [Linux 101](https://101.lug.ustc.edu.cn/)（中国科学技术大学 Linux 用户协会）。读"一：初识 Linux"、"三：软件安装与文件操作"、"五：用户与用户组、文件权限、文件系统层次结构"。

## 实验任务

- [ ] 在 Git Bash 里用上面的命令登录 Bandit 第 0 关。
- [ ] 依次通过第 0 到第 10 关。每一关先读 Level Goal，再自己动手。
- [ ] 每过一关，在笔记第 3 节记下：这一关要做什么，用了什么命令，每个参数是什么意思。
- [ ] 遇到新命令，用 `man 命令名` 或 `命令名 --help` 查用法，把最常用的写法记进笔记第 2 节。
- [ ] 读 Linux 101 的第五章。在 Bandit 上进入 /tmp 目录，建一个文件，用 chmod 改它的权限，再用 ls -l 看变化；用 ps 看机器上正在运行的进程。
- [ ] 在笔记第 4 节写：为什么不应该允许 root 直接登录 SSH；把文件权限设成 777 有什么问题。

## 完成标准

- 完成 OverTheWire Bandit 第 0–10 关。
- 不查资料，说出这些命令的用途：ls、cd、cat、grep、find、chmod、ps、ssh、man。

## 自测题

1. `cat`、`more`、`less` 都能看文件，它们有什么区别？
2. `grep -i` 的 `-i` 是什么意思？怎样在一个目录的所有文件里找一个词？
3. `chmod 644 file` 里，三个数字分别表示谁的什么权限？
4. 管道符 `|` 做什么用？`ps aux | grep ssh` 的输出是什么？
5. `find / -name readme.txt 2>/dev/null` 里，`2>/dev/null` 在做什么？

## 卡住了怎么办

卡住超过 20 分钟：向 AI 要提示（不要答案）→ 仍不行再看官方解法 → 把"我为什么没想到"写进笔记的实验记录。
