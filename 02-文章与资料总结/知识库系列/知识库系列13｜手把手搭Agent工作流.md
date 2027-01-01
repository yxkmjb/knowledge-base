---
author: 韩嗝嗝Focus
source: 小红书
url: https://www.xiaohongshu.com/discovery/item/6b288b1b0000000028021027?source=webshare&xhsshare=pc_web&xsec_token=ABK99feRhWnBibjkflgbV3I7Hi7-HaLO_zf98nX1sSu0I=&xsec_source=pc_share
saved: 2026-12-30 13:33:28
tags:
  - 笔记同步助手
  - 主题/知识库
  - 状态/已消化
  - 类型/摘录
id: b5f7b93a-efa5-4d2b-bf18-ef764fdee8ee
digested: 2027-01-01
归档: "02-文章与资料总结/知识库系列"
---

作者: 韩嗝嗝Focus

发布/编辑时间: 2026年12月21日 10:12

知识库系列的最后一期：手把手搭一个真正能解决问题的 Agent 工作流。手机录音通过 iCloud 同步到电脑，Agent 监听录音文件夹，用 Assembly AI 转写并区分说话人，判断是单人口述、会议还是误触，分别整理进知识库、提炼会议纪要和 action items，最后通过 Slack 通知你。  
  
用到的东西：iPhone + MacBook（iCloud 里打开「语音备忘录」）、一个能运行的 Agent（本期用 Grok Build 演示；Codex、Cursor、DeepSeek Harness 等也可以）、Assembly AI 的 API Key、Slack。  
  
0:00 知识库系列的尾声 + 下个系列预告  
0:29 为什么要搭这个工作流  
1:56 要准备的工具  
2:27 第一步：打开 iCloud 里的语音备忘录  
3:03 第二步：跟 Agent 说清楚要什么  
5:05 第三步：拿到 Assembly AI 的 API Key  
5:31 第四步：自动化 + 连接 Slack  
6:56 举一反三：每天的工作都是工作流  
7:56 系列告一段落 · 自我介绍和后面的大纲  
  
如果我还有什么遗漏的，欢迎给我留言。  
#AIAgent #工作流 #自动化 #知识库 #知识管理 #效率工具 #Obsidian

  

![[c990c8141d62904a8f42bd55ef0bcf8b_MD5.jpg|Image]]

---

### 评论

-   **A**: 先判断是口述、会议还是误触再分别整理，这个分流太关键了，不然纪要和待办全混一锅
-   **B**: @点点
    -   **C**: 这篇笔记的核心是教人搭建一个从录音到知识沉淀的自动化 Agent 工作流，用 iPhone + MacBook + Grok Build + Assembly AI + Slack 串起来，实现"录完音自动转写、分类、整理进知识库"。  
        【关键步骤】  
        1\. iCloud 语音备忘录：手机录音自动同步到电脑，Agent 监听该文件夹  
        2\. Assembly AI 转写：调用 API 做语音转文字，区分说话人  
        3\. 智能分类：判断录音是单人口述、会议还是误触，分别处理——口述提炼进知识库，会议输出纪要和 action items，误触直接过滤  
        4\. Slack 通知：每次运行结果推送到即时通讯软件  
        【评论区补充的实用细节】  
        有人特别提到\*\*"先判断类型再分流"\*\*这一步很关键，不然后面纪要和待办全混在一起  
        也有人提醒要加一层\*\*"误触过滤"\*\*，不然知识库里容易塞满口袋摩擦杂音转出来的乱码  
        整体链路用现成基础设施（iCloud + Assembly AI + Slack），比自己搭上传后端轻很多  
        如果你也想搭类似的工作流，笔记里提到的完整 prompt 可以私信作者获取，其他 Agent 平台（Codex、Cursor、DeepSeek Harness 等）也能跑通这套流程。
-   **D**: 手机录音经 iCloud 落到本地目录再触发转写和分类，这条链路全用现成基础设施，比自己搭一套上传后端轻多了。加一步「区分误触还是正式会议」特别实用，我之前做语音归档漏了这层过滤，没几天知识库里就塞满了一堆口袋摩擦杂音转出来的乱码笔记。

---

内容效果不满意？[点此反馈](https://feedback.notebooksyncer.com/feedback/cf_742be184-932f-4fff-b843-bea462d85bf1?u=https%3A%2F%2Fwww.xiaohongshu.com%2Fdiscovery%2Fitem%2F6b288b1b0000000028021027%3Fsource%3Dwebshare%26xhsshare%3Dpc_web%26xsec_token%3DABK99feRhWnBibjkflgbV3I7Hi7-HaLO_zf98nX1sSu0I%3D%26xsec_source%3Dpc_share&s=obsidian)

---

<sub>**积分余额不足，小红书视频转图文已跳过**</sub>

<sub>📘 [查看积分说明](https://www.bijitongbu.site/tutorials/points-explained/) · 💰 [点击充值积分](https://pay.bijitongbu.site/kuaikan.html)</sub>

<sub>⚠️ 充值仅限在 **手机** 中打开，电脑端无法支付</sub>

<p align="center"></p>

<sub>请用手机微信扫码完成充值</sub>


---

<sub>**积分余额不足，小红书图片文字识别（OCR）已跳过**</sub>

<sub>📘 [查看积分说明](https://www.bijitongbu.site/tutorials/points-explained/) · 💰 [点击充值积分](https://pay.bijitongbu.site/kuaikan.html)</sub>

<sub>⚠️ 充值仅限在 **手机** 中打开，电脑端无法支付</sub>

<p align="center"></p>

<sub>请用手机微信扫码完成充值</sub>
