<div align="center">

# TaskLens

**从一张课程通知截图，到一份带截止提醒的任务清单。**

[官网与交互演示](https://thoughtless-mole-d8e6mfu94e17736-1560728185.tcloudbaseapp.com/) · [国内下载](https://thoughtless-mole-d8e6mfu94e17736-1560728185.tcloudbaseapp.com/#download) · [GitHub 最新版本](https://github.com/yunguanghou556-bit/TaskLens-Releases/releases/latest)

Android · 中文界面 · 本地优先 · 可选云备份

</div>

## 为什么做 TaskLens

一次考试安排可能包含多门课的时间和地点，平时的作业通知又散落在课程平台和聊天群里。TaskLens 把这些信息整理到一处，方便核对、安排和跟进。

例如，收到一张期末考试安排表后，可以导入截图，让 AI 提取多场考试，再逐条核对科目、时间和地点。确认后批量创建任务，设置考前一天和开考前一小时提醒。

## 主要功能

| 使用场景 | TaskLens 提供的功能 |
| --- | --- |
| 整理通知 | DeepSeek 截图识别、批量核对与导入，也可以手动创建任务 |
| 安排优先级 | 将任务拖入四象限，按重要性和紧急程度分类查看 |
| 跟进截止时间 | 为任务设置多个提醒时间，单独调整振动或静音 |
| 记录学习与生活 | 独立创建打卡计划或关联任务，支持计时、番茄钟、多张照片和日历补签 |
| 回顾进度 | 分别查看任务和打卡统计，了解完成情况与连续达标天数 |
| 换机恢复 | 绑定邮箱账号，上传结构化备份，在新设备上预览并恢复 |

## 体验与安装

- **快速体验**　打开[官网交互演示](https://thoughtless-mole-d8e6mfu94e17736-1560728185.tcloudbaseapp.com/)，无需安装即可浏览主要页面。
- **首次安装**　从[下载页](https://thoughtless-mole-d8e6mfu94e17736-1560728185.tcloudbaseapp.com/#download)获取 APK，联网输入开发者提供的一次性邀请码。云端识图需另行配置 DeepSeek API Key。
- **覆盖更新**　在设置中检查更新，直接安装新版 APK。请勿先卸载或清除应用数据。
- **换机前**　在「设置 → 账号与云备份」确认备份已上传。任务截图、打卡照片和 API Key 不包含在云备份中，请自行保管。

## 版本历程

| 版本 | 主要变化 |
| --- | --- |
| [1.3](https://github.com/yunguanghou556-bit/TaskLens-Releases/releases/tag/v1.3.0) | 计时和番茄钟达到每日目标时提醒，暂停保存后撤回提醒 |
| [1.2](https://github.com/yunguanghou556-bit/TaskLens-Releases/releases/tag/v1.2.0) | 官网交互演示、国内下载入口和版本检查 |
| [1.1](https://github.com/yunguanghou556-bit/TaskLens-Releases/releases/tag/v1.1.0) | 邮箱验证码登录、多设备授权恢复和云端备份 |
| [1.0](https://github.com/yunguanghou556-bit/TaskLens-Releases/releases/tag/v1.0.0) | 截图建任务、四象限、打卡统计与邀请码激活 |

## 技术实现

应用界面使用 Flutter 与 Dart，任务数据通过 Drift 和 SQLite 保存在本机。Android 提醒由 Kotlin 实现，C 与 C++ 用于本地数据处理和图像处理。邮箱认证与云备份使用腾讯云 CloudBase 和 PostgreSQL。项目使用 Python 与 GitHub Actions 执行自动化测试和安装包检查。

本仓库仅用于产品展示、版本说明和安装包分发。应用源码未公开。