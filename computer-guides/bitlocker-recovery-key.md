---
description: 認識 BitLocker 磁碟加密、備份 48 位數復原金鑰及找回自己的金鑰。
---

# 如何備份與找回 BitLocker 復原金鑰？

BitLocker 用來保護磁碟中的資料。若電腦無法自動解鎖磁碟，可能需要輸入 48 位數的復原金鑰。

## 一、備份復原金鑰

1. 在 Windows 搜尋「管理 BitLocker」，開啟控制台的 BitLocker 管理頁面（若你的版本提供此功能）。
2. 找到已加密的磁碟，選擇備份復原金鑰。
3. 依畫面選擇可用的備份方式，並確認備份可以正常取用。

{% hint style="warning" %}
建議將金鑰保存在另一個可信任的位置。不要只存在同一顆加密磁碟，也不要將完整金鑰傳給他人。
{% endhint %}

## 二、找回復原金鑰

* 個人 Microsoft 帳號：[查看帳號內已備份的復原金鑰](https://aka.ms/myrecoverykey)。
* 公司或學校電腦：請聯絡所屬組織的 IT 管理人員。
* 如果曾備份成檔案或列印，請確認備份位置。

畫面上若出現金鑰 ID，請用它比對對應的金鑰。金鑰 ID 並不是用來解鎖的 48 位數金鑰。

{% hint style="danger" %}
若找不到復原金鑰，Microsoft 無法重新產生遺失的金鑰。不要貿然重設電腦或格式化磁碟，以免遺失資料。
{% endhint %}

參考：[Microsoft 備份復原金鑰](https://support.microsoft.com/zh-tw/windows/security/encryption/back-up-your-bitlocker-recovery-key)｜[找回復原金鑰](https://support.microsoft.com/zh-tw/windows/security/encryption/find-your-bitlocker-recovery-key)
