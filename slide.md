---
title: 單軌到共創：開源軟體策略與應用行動論壇
description: 2025/11 數位發展部主辦「開源軟體策略與應用行動論壇」投影片
author: Denny Huang
keywords: 開源軟體, OSS, 資訊安全, 通報平台
url: https://denny.one/202511-oss-strategy-co-creation-forum
paginate: true
---

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-SJL6EQRW3V"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-SJL6EQRW3V');
</script>
<!-- _paginate: false -->

![width:180px](./img/moda.svg)
# 單軌到共創：開源軟體策略與應用行動論壇
## 開源 × 安全

<br />
<br />
<br />

### Denny Huang
#### 2025/11/13

---

![](./img/slide.png)
# [https://denny.one/202511-oss-strategy-co-creation-forum](https://denny.one/202511-oss-strategy-co-creation-forum)

---

# Denny Huang

- <a href="https://sitcon.org/" target="_blank">SITCON 學生計算機年會</a> 共同發起人
- <a href="https://coscup.org/" target="_blank">COSCUP 開源人年會</a> 長期志工
- <a href="https://hitcon.org/" target="_blank">HITCON 台灣駭客年會</a>  長期志工
- 曾任雷亞遊戲（Rayark Inc.） 資料分析團隊主管
- 開放原始碼/資訊安全社群活躍參與者
- <a href="https://denny.one/" target="_blank">About me</a>

---

# HTTPS？

---

# 公開＝更危險？

---

# 現代加密的原則
## 演算法公開、金鑰保護

---

# 人工智慧之父艾倫圖靈破解 Enigma 密碼機
[Turing and Enigma A story of revolution and war](https://computer-ju.ieee.org/pages/blog-pages/Turing-and-enigma.html)
![h:450px](./img/Turing-and-Enigma.webp)

---

# 封閉≠安全；開放≠危險

---

![h:500px](./img/HITCON-ZeroDay.png)

---

# 人↔人的透明：[HITCON ZeroDay](https://zeroday.hitcon.org/)
## 外部研究員 ⇄ 組織有管道、有節奏地一起修洞
- 流程：通報→審核→轉介窗口→修補→修後公開案例
- 價值：讓「找洞的人」變協作夥伴，而非敵人
- 本質：把漏洞處理流程也變得可追蹤、可學習

---

# 機器↔機器的透明：[GitHub Dependabot](https://docs.github.com/code-security/dependabot/dependabot-alerts/about-dependabot-alerts)
## 全球漏洞資料庫⇢你的專案版本庫
- 資料源：[NVD](https://nvd.nist.gov/)/各安全資料庫/社群通報 → GitHub Advisories
- 動作：掃你的相依，命中就 alert，甚至自動開升版 PR
- 好處：開發者從「追 CVE」→「Review PR」

---

![h:500px](./img/GitHub-Dependabot.png)

---

# 資訊流動鏈：從研究員到組織
## 研究員→通報平台→公開漏洞資料庫→（Dependabot/SCA）→開發者→組織修補
- 人的透明（通報平台）＋機器的透明（自動化工具）
- 目的：更快看見、更快修補、更能共享經驗
- 透明、治理、協作＝安全的前提

---

# 把「開放」變成安全加分項
- 決策者/機關：<br>制訂開源政策＋SBOM；公開漏洞通報政策/窗口；Open by design
- 開發者/團隊：<br>開啟 Dependabot/SCA；把金鑰移出程式庫；在 CI 做敏感掃描與升版管控
- 社群/研究員：<br>推動通報平台文化與，讓幫忙的人「敢報、有回饋」

---

# 單軌到共創
## 「安全應當在開放中被設計」<br>當我們讓資訊流動、制度到位，開源就成為安全的盟友。
- 公開演算法、保護金鑰
- 透明流程、人機協作
- 從黑箱單打獨鬥 → 共創守護

---

# 與行政法人合作經驗分享

---

# 文策院 TCCF 2020 App
![h:600px](./img/tccf-app.png)

---

# 時程與項目
- 簽訂合約 -> 上架，三個月
- Android App
- iOS App
- 網頁管理後台
- 與外部廠商系統串接

---

# [OPass](https://opass.app/)
![h:550px](./img/OPass.png)

---

# 磨合點
- 非開放文書格式
- 智慧財產權所有權
- 進度報告文書作業
	- 專案開源都在 GitHub
	- 截圖 commit 紀錄排版

---

# Thanks for listening

<br />
<br />

###### 本投影片採用
![width:60px](./img/by-sa.png) <a href="https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hant" target="_blank">創用 CC「姓名標示-相同方式分享 4.0 國際」授權條款</a>釋出
![width:60px](./img/marp.svg) <a href="https://marp.app/" target="_blank">Marp</a> 製作
