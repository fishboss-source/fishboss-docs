# 修復驅動載入失敗問題

打開輔助時，跳出「驅動程式已被封鎖」，導致程式無法正常啟動嗎？

## <mark style="background-color:$success;">簡單的流程：</mark>

##### **確認報錯 → 關閉安全開機 → 刪除指定檔案並暫停更新 → 開啟安全開機**

> ##### <mark style="color:$primary;">**先看這裡**</mark><mark style="color:$primary;">：如果你使用的輔助本來就要求關閉安全開機，完成第 3 步後，就不用再把安全開機打開。</mark>

## 1. 確認是不是這個報錯

先對照下方圖片，看看你遇到的是不是同一類提示。

<figure><img src="../../.gitbook/assets/驅動被屏蔽.png" alt=""><figcaption></figcaption></figure>

_圖片是提供的報錯範例；你的驅動程式名稱可能不同，圖片中的 MyRdDrvwwc.sys 只是示範名稱。_

這篇處理的是 **Windows 擋住驅動程式，讓輔助無法啟動**的情況。只有「啟動失敗」或「驅動載入失敗」幾個字，不一定就是同一個原因。

## 2. 關閉安全開機

先把正在使用的輔助程式關掉，並儲存好文件。

> ##### <mark style="color:$primary;">如果電腦有開啟「裝置加密」或 BitLocker，請先備妥復原金鑰，避免重新開機時需要輸入卻找不到。</mark>

### 先進入 BIOS 設定畫面

依序操作：

##### 把電腦重開機→ 電腦剛開機、出現品牌標誌時 → 瘋狂按你的delete鍵 → 就會進入BIOS了

### 依照你的品牌操作

**畫面不用跟圖片一模一樣，請對照選項名稱。** 同一個品牌，也可能因為型號或 BIOS 版本不同，把選項放在不同位置。

不知道品牌嗎？在 Windows 按 **Win＋R**，輸入 `msinfo32` 並按 Enter，查看「主機板製造商／產品」。筆電或品牌套裝電腦可以查看「系統製造商／型號」。

**點選下方自己的品牌，就會展開文字與圖片教學。看完再點一次品牌名稱，就能收起來。**

<details>

<summary>ASUS 華碩／ROG｜點我展開教學</summary>

1. 如果是簡易畫面，依畫面提示切換到 **Advanced Mode（進階模式）**，常見按鍵是 **F7**。
2. 點選上方的 **Boot**，再點選 **Secure Boot**。

![ASUS ROG 的 Boot 頁面，Secure Boot 選項以框線標出。](../../.gitbook/assets/assetsasus-03.png)

3. 找到 **OS Type**，改成 **Other OS**。

![ASUS ROG 的 OS Type 選單，可選 Other OS 或 Windows UEFI mode。](../../.gitbook/assets/assetsasus-04.png)

4. 儲存並重新啟動，通常是 **F10**。確認畫面後再儲存。

_示範：ROG MAXIMUS Z790 HERO。這類介面的 Other OS 是關閉安全開機的設定。_[_華碩官方圖解_](https://www.asus.com/tw/support/faq/1049829/)

</details>

<details>

<summary>MSI 微星｜點我展開教學</summary>

先找 **Secure Boot**。不同版本可能放在以下位置：

* **Settings → Security → Secure Boot**
* **Security → Secure Boot**
* **Settings → Advanced → Windows OS Configuration → Secure Boot**

![MSI Click BIOS 5 的 Windows OS Configuration 頁面，底下有 Secure Boot 入口。](../../.gitbook/assets/assetsmsi-11.png)

_示範：MAG B550 TOMAHAWK／Click BIOS 5。這張圖用來找入口；上方的 UEFI 設定不需要照著更改。_

進入後，把 **Secure Boot** 改成 **Disabled**，再儲存並重新啟動。

![MSI Secure Boot 頁面，中間的 Secure Boot 是要調整的開關。](../../.gitbook/assets/assetsmsi-12.png)

_官方圖片顯示的是 Enabled（開啟）；本步驟要把同一列改成 Disabled（關閉）。不要改下面的 Secure Boot Mode。_[_微星官方圖解_](https://us.msi.com/blog/how-to-enable-secure-boot-and-tpm-2.0-on-msi-am4-motherboards)

</details>

<details>

<summary>GIGABYTE 技嘉／AORUS 主機板｜點我展開教學</summary>

切換到進階模式後，找到 **Boot → Secure Boot**。

![技嘉 AORUS 進階模式的 Boot 頁面，左下方可見 Secure Boot。](../../.gitbook/assets/assetsgigabyte-boot-0.png)

進入後，將 **Secure Boot** 開關改成 **Disabled**，再儲存並重新啟動。

_示範：技嘉 Intel 700 系列主機板手冊。圖中 Secure Boot 在左下方。其他系列位置可能不同。_[_技嘉官方手冊_](https://download.gigabyte.com/FileList/Manual/mb_manual_intel700series-bios_e.pdf#page=26)

</details>

<details>

<summary>部分 AORUS 筆電｜點我展開教學</summary>

如果你的筆電使用下面這種介面，找到：

**Security → Secure Boot Configuration → Secure Boot Option**

把 **Secure Boot Option** 改成 **Disabled**，再儲存並重新啟動。

![部分 AORUS 筆電的 Secure Boot Option 選單。](../../.gitbook/assets/assetsaorus-laptop.png)

_適用於技嘉官方圖解列出的 AORUS 15-WA／15-XA／15-SA／15-X9／15-W9；其他機型請以自己的選單為準。_[_官方圖解_](https://www.gigabyte.com/Support/Consumer/FAQ/3918)

</details>

<details>

<summary>ASRock 華擎｜點我展開教學</summary>

1. 點選 **Security**，再進入 **Secure Boot**。

![ASRock BIOS 的 Security 頁面，左側可見 Secure Boot 入口。](../../.gitbook/assets/assetsasrock-security-0.png)

2. 將裡面的 **Secure Boot** 改成 **Disabled**。
3. 儲存並重新啟動。

_示範：華擎 AMD X670／B840／B650／A620／A620A 系列手冊。這張圖是入口位置，不是開關畫面。_[_華擎官方手冊_](https://download.asrock.com/Manual/Software/AMD%20B650/Software_BIOS%20Setup%20Guide_TC.pdf#page=78)

</details>

### 回 Windows 確認已關閉

按 **Win＋R**，輸入 `msinfo32` 並按 Enter。

![在執行視窗輸入 msinfo32。](../../.gitbook/assets/assetsasus-05.png)

找到 **安全開機狀態**，確認顯示「關閉」。

![系統資訊中的安全開機狀態顯示關閉。](../../.gitbook/assets/assetsasus-06.png)

#### 如果本來就已經關閉，可以直接進行第 3 步；如果顯示「不支援」，請先交給客服確認。

## 3. 刪除指定檔案，再暫停 Windows 更新

### 下載並開啟工具

1. [點這裡下載工具](https://mega.nz/file/C2wXkYQS#7gahyuDtsmqPA1xRGJBffy9cVAvidpFfBgQfiT0cWUo)。
2. 下載完成後，先解壓縮到桌面。
3. 在解壓縮後的資料夾裡，開啟 **DiskGenius**，也就是下圖框起來的程式。

![DiskGenius 程式已用紅框標出。](../../.gitbook/assets/assetsoriginal-05.png)

### 一層一層找到指定資料夾

完整路徑是：

**ESP → EFI → Microsoft → Boot → CIPolicies → Active**

不用一次記住，照下面順序點就好。

**先點選 ESP。** 圖中的分割區大小只是範例，你的電腦可能不同，請看 ESP 名稱。

![工具中的 ESP 分割區，以紅框標出。](../../.gitbook/assets/assetsoriginal-06.png)

**接著打開 EFI 資料夾。**

![ESP 裡的 EFI 資料夾。](../../.gitbook/assets/assetsoriginal-07.png)

**再依序打開 Microsoft → Boot → CIPolicies。**

![Boot 資料夾裡的 CIPolicies 資料夾。](../../.gitbook/assets/assetsoriginal-10.png)

**最後打開 Active。**

![CIPolicies 資料夾裡的 Active 資料夾。](../../.gitbook/assets/assetsoriginal-11.png)

### 只刪除這一個檔案

找到下面這個完整名稱的檔案；英文字母大小寫不同沒有關係：

```
{8F9CB695-5D48-48D6-A329-7202B44607E3}.cip
```

##### 快速確認的話看<mark style="color:$success;">「開頭 8f、結尾 e3」</mark>那個檔案

![檔名開頭 8f 與結尾 e3 以紅框標出。](../../.gitbook/assets/assetsoriginal-12.png)

不要刪除整個 Active 資料夾，也不要點「格式化」或「刪除分區」。

### 暫停 Windows 自動更新

接著先把 Windows 更新暫停，延後後續更新，減少剛處理完又因更新出現相同問題的機會。

**Windows 11：**

開啟 **開始 → 設定 → Windows Update → 暫停更新**，選擇畫面提供的暫停期間或日期。

**Windows 10：**

開啟 **開始 → 設定 → 更新與安全性 → Windows Update**，選擇「暫停更新 7 天」，或到「進階選項」選擇暫停日期。

確認畫面有顯示 **更新已暫停**及恢復日期，再重新啟動電腦。

> **記得看恢復日期**：暫停更新有期限，到期後會自動恢復，也會延後其他安全修正。暫停不能保證指定檔案永遠不會出現；日後如果再次報錯，請先重新確認原因。[Windows 暫停更新說明](https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/pause-updates-in-windows)

## 4. 開啟安全開機

> ##### <mark style="color:$primary;">**如果你使用的輔助明確要求安全開機保持關閉，這一步可以跳過。**</mark> <mark style="color:$primary;"></mark><mark style="color:$primary;">接著依照該輔助的教學啟動即可。</mark>

其他情況，請重新進入 BIOS，回到第 2 步修改的位置：

| 你使用的介面                            | 要改回的設定                |
| --------------------------------- | --------------------- |
| ASUS／ROG 的 OS Type                | **Windows UEFI mode** |
| MSI／技嘉／華擎等的 Secure Boot 開關        | **Enabled**           |
| 上述部分 AORUS 筆電的 Secure Boot Option | **Enabled**           |

下圖是 ASUS／ROG 的恢復範例，其他品牌請對照自己原本的開關。

![ASUS ROG 的 OS Type 選單，Windows UEFI mode 已用紅框標出。](../../.gitbook/assets/assetsoriginal-14.png)

儲存設定並重新啟動。回到 Windows 後，再按 **Win＋R**，輸入 `msinfo32`，確認 **安全開機狀態顯示「開啟」**。

![系統資訊中的安全開機狀態顯示開啟。](../../.gitbook/assets/assetsasus-07.png)

**最後，再次打開輔助，確認原本的報錯是否已經消失。**

如果還有問題，請一次提供以下資訊，客服比較容易幫你確認：

* 完整報錯截圖。
* 使用的輔助名稱。
* 電腦／主機板型號與 Windows 版本。
* 卡在哪一步，以及當時的畫面。
