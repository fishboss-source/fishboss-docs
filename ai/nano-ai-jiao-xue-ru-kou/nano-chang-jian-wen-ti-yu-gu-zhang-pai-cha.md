# NANO 常見問題與故障排查

## CGC NANO 常見問題與故障排查

本篇依照「症狀 → 可能原因 → 檢查步驟 → 如何確認」整理。尚未取得完整錯誤代碼和實機結果的項目會明確註記待確認。

> **聯絡客服前**：請提供 NANO 版本、Windows 版本、正在使用的遊戲模型名稱、發生階段及**遮蔽卡密／帳號／裝置識別資訊**後的錯誤畫面。

### <mark style="background-color:$primary;">無法下載或開啟程式</mark>

**症狀：** 下載失敗、找不到主程式或雙擊後無反應。

**可能原因：** 檔案不完整、下載來源錯誤、系統或執行階段不符合要求，實際錯誤原因待確認。

**檢查步驟：**

1. 核對檔案是否來自魚老闆提供的正式來源。
2. 查看 下載與登入教學 中的資料夾截圖，確認主程式位置。
3. 記錄任何系統錯誤視窗及 Windows 版本。
4. 如果系統提示缺少執行階段，透過可信官方來源確認並安裝相應元件。

**如何確認：** 能開啟 NANO 登入視窗。請勿為了排錯而任意關閉防毒或系統安全功能。

### <mark style="background-color:$primary;">卡密登入失敗</mark>

<figure><img src="../../.gitbook/assets/螢幕擷取畫面 2026-11-09 025229.png" alt=""><figcaption></figcaption></figure>

**症狀：** 登入後無法進入控制中心。

**可能原因：** 卡密輸入錯誤、網路或服務狀態。\
網路或服務狀態問題 [可下載此VPN ](https://one.one.one.one/zh-Hant/) 開啟後再登入Nano

<div align="left"><figure><img src="../../.gitbook/assets/螢幕擷取畫面 2026-11-09 052301.png" alt=""><figcaption></figcaption></figure></div>

**檢查步驟：**

1. 確認登入的是 CGC NANO，並核對卡密輸入。
2. **天卡同一裝置只能啟用一次**；再次購買也不能在同一裝置重複啟用天卡。
3. 不要在錯誤原因未確定前重複購買或啟用其他序號。
4. 保留遮蔽卡密後的錯誤截圖，交由魚老闆客服核對。

**如何確認：** 能正常登入並進入「總覽」畫面。

### <mark style="background-color:$primary;">沒有完全關閉Nano就重新登入</mark>

也大機率可能造成以下連接問題 導致登入不進去

<div align="left"><figure><img src="../../.gitbook/assets/image (691).png" alt="" width="283"><figcaption></figcaption></figure></div>

請照此方式完全關閉Nano

<div align="left"><figure><img src="../../.gitbook/assets/螢幕擷取畫面 2026-11-09 055152.png" alt=""><figcaption></figcaption></figure></div>

### <mark style="background-color:$primary;">模型無法載入</mark>

**症狀：** 選取模型後報錯、程式沒有顯示模型狀態或啟動失敗。

**可能原因：** 模型檔案不符、系列設定不符、格式或 GPU 相容問題。

<figure><img src="../../.gitbook/assets/image (690).png" alt=""><figcaption></figcaption></figure>

**檢查步驟：**

1. 核對模型是否由正式來源提供，以及是否對應目前遊戲。
2. 依 模型載入教學 重新確認路徑、模型系列及格式。
3. 確認已按 **套用並儲存**。
4. 記錄錯誤文字或執行日誌，勿盲目切換所有模型類型。

**如何確認：** 啟動後日誌顯示成功載入模型，並有正常的執行狀態；確切成功訊息待實測補圖。

### <mark style="background-color:$primary;">自瞄效果檢查或沒有擷取遊戲畫面</mark>

**症狀：** 啟動後沒有擷取畫面、FPS 未更新或沒有可辨識目標。

**可能原因：** 畫面擷取方式、來源、解析度、模型或硬體條件不匹配。

**檢查步驟**\
[**https://youtu.be/2cx6GRE25V4**](https://youtu.be/2cx6GRE25V4)

{% embed url="https://youtu.be/2cx6GRE25V4" %}

### <mark style="background-color:$primary;">DRV載入失敗</mark>

<figure><img src="../../.gitbook/assets/螢幕擷取畫面 2026-11-25 094132.png" alt=""><figcaption></figcaption></figure>

幫我檢查以下幾點\
1.是否有用管理員身分啟動\
2.防毒和其他反作弊程式是否都關閉了\
如Anti-Cheat Expert(ACE)騰訊旗下反作弊\
CS2的FACEIT反作弊，5E完美平台反作弊\
3.網路節點堵住 嘗試使用WARP VPN\
4.確認右下是否跳出\
這個驅動程式已被封鎖MyRdDrvwwc.sys或drv 無法通過Windows驅動程式的訊息

<div align="left"><figure><img src="../../.gitbook/assets/螢幕擷取畫面 2026-11-25 094257.png" alt=""><figcaption></figcaption></figure></div>

### <a href="../../instruction/faq/fix-driver-loading-failed-2026.md" target="_blank"><mark style="color:$primary;background-color:$primary;">驅動載入失敗解決指南</mark></a><mark style="color:$primary;background-color:$primary;">)</mark>

### <mark style="background-color:$primary;">哪些情況需要聯絡客服？</mark>

如出現授權限制、重複啟用、無法辨識的錯誤代碼、官方模型無法使用或設備相容問題，請透過魚老闆Discord客服窗口回報。
