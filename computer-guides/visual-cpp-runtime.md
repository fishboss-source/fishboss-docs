---
description: 從 Microsoft 官方下載 Visual C++ Redistributable，處理合法 Windows 應用程式的執行環境需求。
---

# Visual C++ 執行環境安裝教學

如果一般 Windows 應用程式需要 Visual C++ 執行環境，可依軟體開發商指定的版本安裝。

## 一、下載

前往 [Microsoft Visual C++ 官方下載頁](https://learn.microsoft.com/zh-tw/cpp/windows/latest-supported-vc-redist)，選擇應用程式需要的版本與架構。

最新版 v14 官方下載入口：

| 架構 | 下載 |
| --- | --- |
| x64 | [下載](https://aka.ms/vc14/vc_redist.x64.exe) |
| x86 | [下載](https://aka.ms/vc14/vc_redist.x86.exe) |
| ARM64 | [下載](https://aka.ms/vc14/vc_redist.arm64.exe) |

## 二、安裝

開啟對應的安裝檔，依提示完成安裝；若已有相同的版本，可依安裝程式提供的選項修復，不需要先刪掉其他版本。

{% hint style="info" %}
套件架構需配合應用程式；64 位元 Windows 也可能需要 x86 套件才能執行 32 位元程式。不要從不明網站單獨下載 DLL 檔案。
{% endhint %}
