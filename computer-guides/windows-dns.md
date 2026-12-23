---
description: 查看與調整 Windows 電腦的 DNS 伺服器設定，並還原原本的網路設定。
---

# Windows DNS 設定與還原教學

DNS 負責將網站名稱轉換成網路位址。若網站的網域解析出現問題，可先向網路服務供應商確認設定。

## 一、查看或變更 DNS

1. 按下 **Win + R**，輸入 `ncpa.cpl` 並按 Enter。
2. 在目前連線的 Wi-Fi 或乙太網路上點擊滑鼠右鍵，選擇「內容」。
3. 點選「網際網路通訊協定第 4 版 (TCP/IPv4)」→「內容」。
4. 記錄原本的 DNS 設定。如需手動設定，輸入網路管理者或網路服務供應商提供的 DNS 位址，再點擊「確定」。

{% hint style="info" %}
若是公司或學校網路，請由管理人員確認是否允許修改。這項操作不會改善所有網路速度問題。
{% endhint %}

## 二、還原設定

回到相同畫面，將 DNS 恢復為先前記錄的值；若原本是自動取得 DNS，就點選「自動取得 DNS 伺服器位址」。

不要更動其他 IP 位址或閘道設定。若網路仍異常，請聯絡網路服務供應商。

參考：[Microsoft 網路設定說明](https://support.microsoft.com/zh-tw/windows/experience/connectivity-networking/essential-network-settings-and-tasks-in-windows)
