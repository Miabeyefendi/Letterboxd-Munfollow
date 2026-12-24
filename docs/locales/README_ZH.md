<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/logo-dark.svg">
  <img src="../../assets/logo.svg" width="120" alt="Letterboxd-Munfollow">
</picture>

# Letterboxd-Munfollow

**找出 Letterboxd 上没有回关你的人，然后批量取关、拉黑或解除拉黑。在浏览器控制台里运行，不用安装，不用密码。**

[![许可证: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-A78BFA?style=for-the-badge&logo=gnu&logoColor=white)](../../LICENSE)
[![版本](https://img.shields.io/github/v/release/Miabeyefendi/Letterboxd-Munfollow?style=for-the-badge&color=F59E0B&label=version)](https://github.com/Miabeyefendi/Letterboxd-Munfollow/releases/latest)
[![平台](https://img.shields.io/badge/Browser_Console-1E293B?style=for-the-badge&logo=googlechrome&logoColor=white)](#-安装)
[![状态](https://img.shields.io/badge/status-active-22C55E?style=for-the-badge)](#)
[![作者](https://img.shields.io/badge/by-Miabeyefendi-0EA5E9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Miabeyefendi)

[English](../../README.md) · [Türkçe](./README_TR.md) · [Español](./README_ES.md) · **简体中文** · [Русский](./README_RU.md)

[安装](#-安装) · [功能](#-亮点) · [用法](#-快速开始) · [配置](#️-配置) · [更新日志](../../CHANGELOG.md)

<a href="https://github.com/Miabeyefendi/Letterboxd-Munfollow/releases/latest">
  <img src="../../assets/btn-download.svg" height="52" alt="下载最新版本">
</a>
<a href="../../CHANGELOG.md">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/btn-changelog-dark.svg">
    <img src="../../assets/btn-changelog.svg" height="52" alt="更新日志">
  </picture>
</a>

</div>

---

## ✨ 亮点

- **什么都不装，什么都不交** - 一个脚本，粘进你自己的浏览器控制台，在你已经登录的页面上。没有扩展，没有可执行文件，不用把密码交给任何人。
- **五种方式切分你的关注列表** - 全部、没有回关的、互关的、只关注你而你没回关的粉丝、以及你拉黑过的人。
- **批量取关、拉黑、解除拉黑和关注** - 勾选你要的行，执行一次。
- **防封节奏控制** - 每次操作之间随机等待，上下限可调，另外每 N 次操作自动暂停你设定的时长。
- **实时统计** - 关注数、粉丝数、未回关、互关、粉丝、已拉黑、已选中，以及已完成操作的计数。
- **导出为 TXT** - 动手之前先把筛选后的列表存下来。
- **三语界面** - 英语、土耳其语和西班牙语，在面板内切换。
- **自动识别用户名** - 如果你已经在某个资料页上，脚本会替你填好。

---

## 📦 安装

### 环境要求

| | |
|---|---|
| 浏览器 | 桌面端 Chrome、Edge 或 Firefox |
| 账号 | 一个已登录的 Letterboxd 账号 |
| 安装 | 无。这是一个单文件控制台脚本。 |

![JavaScript](https://img.shields.io/badge/JavaScript-1E293B?style=for-the-badge&logo=javascript&logoColor=A78BFA)
![Letterboxd](https://img.shields.io/badge/Letterboxd-1E293B?style=for-the-badge&logo=letterboxd&logoColor=A78BFA)

### 获取脚本

打开 [`letterboxd-unfollow-check.js`](../../src/core/letterboxd-unfollow-check.js) 并复制整个文件。这就是全部程序。

<details>
<summary><b>更想用克隆？</b></summary>

```bash
git clone https://github.com/Miabeyefendi/Letterboxd-Munfollow.git
```

脚本没有构建步骤，也没有依赖。打开 `.js` 文件，复制里面的内容即可。

</details>

---

## 🚀 快速开始

1. 打开 [letterboxd.com](https://letterboxd.com/) 并登录。
2. 打开控制台。Chrome 和 Edge 按 `F12` 或 `Ctrl + Shift + J`，Firefox 按 `Ctrl + Shift + K`。Mac 上按 `Cmd + Option + J`。
3. 粘贴整个脚本，回车。
4. 控制面板会出现在页面上。点 **Start Scan**。

脚本拒绝在 `letterboxd.com` 之外的任何地方运行，所以粘错页面不会有任何后果。

扫描完成后你会看到计数和用户列表。选一个筛选条件，勾选你要的行，然后执行操作。在你确认之前什么都不会发生。

> **第一次批量操作之前，先读节奏设置。** 默认值是故意放慢的。让账号被标记的不是这个工具，而是短时间内发出几百个请求。

---

## ⚙️ 配置

一切都在面板里设置，不用改文件。

| 分组 | 设置 | 作用 |
|---|---|---|
| Settings | Username | 扫描谁的关注列表。可能的话会从网址自动填入。 |
| Filters | Filter type | 全部、未回关、互关、粉丝、已拉黑 |
| Filters | Sort direction | A 到 Z，或 Z 到 A |
| Anti-Ban | Min delay | 操作之间随机等待的下限，单位秒 |
| Anti-Ban | Max delay | 同一等待的上限 |
| Anti-Ban | Auto pause | 完成这么多次操作后休息一下 |
| Anti-Ban | Pause duration | 休息多久，单位秒 |

**节奏，说人话。** 脚本在每次操作之前，会在 `min delay` 和 `max delay` 之间随机等待若干秒；当完成 `auto pause` 次操作后，会完全停下 `pause duration` 那么久。把等待调低不会让工具更好用，只会让它更不像一个人。

---

## 📖 文档

- [**更新日志**](../../CHANGELOG.md) - 每个版本改了什么
- [**参与贡献**](../../CONTRIBUTING.md) - 如何提交修改
- [**安全**](../../SECURITY.md) - 如何私下报告漏洞

---

## ❓ 常见问题

<details>
<summary><b>这会让我的账号被封吗？</b></summary>

任何比人快的工具都可能被注意到。这个工具用随机延迟和定时暂停把自己控制在人类速度范围内，但没有任何节奏能打包票。把延迟留得宽裕些，小批量地做，不要在短时间里反复运行。风险由你承担，见免责声明。

</details>

<details>
<summary><b>我必须把密码给它吗？</b></summary>

不用，而且它也用不了。脚本运行在你已经登录的页面里，用的就是那个会话，和你自己点按钮完全一样。它从不接触你的凭据，也从不向任何第三方发送任何东西。

</details>

<details>
<summary><b>互关和粉丝有什么区别？</b></summary>

互关是他关注你、你也关注他。粉丝是他关注你、但你没有回关。"未回关"正好相反：你关注了他，他没有关注你。

</details>

<details>
<summary><b>面板没出现。</b></summary>

确认你在 `letterboxd.com` 上，并且控制台没有报错。有些浏览器要求你先在控制台里输入一次 `allow pasting`，之后才接受粘贴的代码。

</details>

<details>
<summary><b>批量拉黑能撤销吗？</b></summary>

可以，选中已拉黑的用户，使用 **Unblock Selected**。拉黑依然是这里最重的操作，所以脚本在执行前会单独再确认一次。

</details>

<details>
<summary><b>跑到一半停了。</b></summary>

关闭或刷新标签页会结束本次运行。已经完成的操作仍然有效。重新扫描一次，列表会反映最新状态。

</details>

---

## 🤝 参与贡献

欢迎贡献。请先阅读 [CONTRIBUTING.md](../../CONTRIBUTING.md) 和 [CODE_OF_CONDUCT.md](../../CODE_OF_CONDUCT.md)。提交贡献即表示你同意以 AGPL-3.0 许可你的成果。

<div align="center">
<a href="https://github.com/Miabeyefendi/Letterboxd-Munfollow/issues/new?template=bug_report.yml">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/btn-report-bug-dark.svg">
    <img src="../../assets/btn-report-bug.svg" height="52" alt="报告问题">
  </picture>
</a>
<a href="https://github.com/Miabeyefendi/Letterboxd-Munfollow/stargazers">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/btn-star-dark.svg">
    <img src="../../assets/btn-star.svg" height="52" alt="给这个仓库点星">
  </picture>
</a>
</div>

---

## 🛡️ 安全

发现漏洞了？不要公开提 issue。请按 [SECURITY.md](../../SECURITY.md) 中的私密流程处理。

---

## 📜 许可证

Letterboxd-Munfollow 依据 **GNU Affero General Public License v3.0 (AGPL-3.0)** 授权，并附带 [NOTICE](../../NOTICE) 文件中的补充条款。简单说：

- 只要你把完整源代码继续以 AGPL-3.0 提供出去（包括任何托管、SaaS 或网络形式的使用，见 AGPL 第 13 条），并保留下面的作者署名，你就可以**免费**使用、研究、修改、再分发本软件，甚至用它赚钱。
- 若要把本作品用于闭源或专有产品，或作为闭源 SaaS 运行，你需要一份**单独的书面商业许可**，其中可能包含分成或版税。见 [NOTICE](../../NOTICE) 第 8 节，并与我联系。

### 署名（强制）

根据 AGPL-3.0 第 7(b) 条，以下署名必须在本项目的任何副本、复刻或部署中原样、可见地保留：

> **Miabeyefendi (Mustafa Ihsan Albayrak)** - https://github.com/Miabeyefendi

### 免责声明

本软件按"原样"提供，不含任何形式的担保。你完全自担风险运行它，并对自己的使用独自负责，包括遵守它所交互的任何第三方平台的服务条款，尤其是 Letterboxd。Letterboxd 与本项目没有关联，也未为其背书；其名称和商标归其所有者。在适用法律允许的最大范围内，作者对账号封禁、数据丢失或任何其他损害不承担责任。完整条款见 [LICENSE](../../LICENSE) 与 [NOTICE](../../NOTICE) 文件。

---

## 📬 联系方式

- GitHub：[@Miabeyefendi](https://github.com/Miabeyefendi)
- 商业授权或分成相关事宜，请通过我的 GitHub 主页联系我。

<div align="center">
<br/>
<img src="../../assets/divider.svg" width="100%" height="3" alt="">
<br/>
<sub>由 <b><a href="https://github.com/Miabeyefendi">Miabeyefendi</a></b> 制作</sub>
</div>
