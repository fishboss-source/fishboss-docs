---
description: 從 Windows 11 進階啟動進入 UEFI 韌體介面，確認硬體資訊與韌體版本。
---

# 如何進入 BIOS／UEFI？

BIOS／UEFI 是電腦開機時使用的韌體介面，可用來查看硬體與韌體資訊。

## 一、確認 BIOS 資訊

按下 **Win + R**，輸入 `msinfo32` 並按 Enter。於「系統摘要」查看 BIOS 版本及 BIOS 模式等資訊。

## 二、透過 Windows 11 進入 UEFI

1. 儲存目前的工作。
2. 開啟「設定」→「系統」→「復原」。
3. 在進階啟動旁選擇立即重新啟動。
4. 點選「疑難排解」→「進階選項」→「UEFI 韌體設定」，再重新啟動。

如果沒有此選項，請查詢該電腦或主機板型號的官方說明。

{% hint style="warning" %}
查看資訊不需要更改設定。不要任意修改開機模式、磁碟控制器或安全功能；若要變更韌體設定，請先備份資料並確認 BitLocker 復原金鑰可取用。查看完畢可不儲存變更離開。
{% endhint %}

參考：[Microsoft UEFI 說明](https://support.microsoft.com/zh-tw/windows/security/devicesecurity/windows-11-and-secure-boot)｜[BitLocker 復原金鑰](bitlocker-recovery-key.md)
