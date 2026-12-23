---
description: 在 Windows 查詢 Secure Boot 安全開機狀態與功能用途。
---

# 如何查看 Secure Boot 安全開機狀態？

安全開機可協助防禦在電腦啟動階段載入的惡意程式。一般情況建議保持啟用。

## 一、查看目前狀態

1. 開啟 Windows 搜尋，輸入「Windows 安全性」。
2. 點選「裝置安全性」，查看安全開機相關資訊。
3. 若需確認狀態，可搜尋「Windows PowerShell」，以系統管理員身分開啟並執行：

```powershell
Confirm-SecureBootUEFI
```

## 二、確認結果

| 顯示結果 | 意思 |
| --- | --- |
| True | 已啟用 |
| False | 未啟用 |
| 不支援此平台 | 裝置不支援此指令或使用非 UEFI 開機方式 |

{% hint style="info" %}
上述指令只會查詢狀態，不會更改安全設定。如需要修復安全開機，請參考裝置製造商官方指引。
{% endhint %}

參考：[Microsoft 安全開機說明](https://support.microsoft.com/zh-tw/windows/security/devicesecurity/windows-11-and-secure-boot)｜[查詢指令](https://learn.microsoft.com/en-us/powershell/module/secureboot/confirm-securebootuefi?view=windowsserver2022-ps)
