# HyperV報錯 關閉VBS教學

## 一、關閉PIN碼和Bitlocker

#### <mark style="color:$danger;">!!!注意</mark>:關閉VBS前必須提前關閉<mark style="color:$danger;">PIN碼和Bitlocker</mark>否則可能導致硬碟鎖住

## 1.關閉PIN碼(兩種方法擇一使用即可)

### <mark style="background-color:$primary;">Win11解決辦法</mark>

#### <mark style="background-color:$success;">方法一</mark>:

#### 設定→帳戶→登入選項→其他設定→ “為改善安全性，僅在此裝置上允許Microsoft帳戶的Windows Hello登入建議” 關閉→往上拉到登入方式PIN(Windows Hello)→移除此登入選項

#### <mark style="background-color:$success;">方法二</mark>:

#### 設定>帳戶>您的資訊>右邊 改為本機登入後 輸入原本密碼>新密碼處完全空白不要打上任何字元>完成

### <mark style="background-color:$primary;">Win10解決辦法</mark><mark style="background-color:$warning;">(開機時若不用輸入PIN碼就不用做)</mark>

#### <mark style="background-color:$success;">方法一</mark>:

#### 打開電腦，點擊 <mark style="background-color:blue;">“開始”</mark>，然後點擊 <mark style="background-color:blue;">“設置”</mark>。 導航至 <mark style="background-color:blue;">“帳號”</mark>，在接下來的界面中點擊左側的 <mark style="background-color:blue;">“登錄選項”</mark>。 選擇 <mark style="background-color:blue;">Windows Hello PIN</mark>，然後點擊 <mark style="background-color:blue;">“移除”</mark>。 這時候 Microsoft 會要求你確認是不是真的要移除你的PIN碼，請再一次點擊 <mark style="background-color:blue;">“移除”</mark>，這樣就完成了

#### <mark style="background-color:$success;">方法二</mark>:

#### 按 <mark style="background-color:blue;">Windows 鍵 + R</mark> ，跳出視窗後<mark style="background-color:blue;">輸入 gpedit.msc並按 Enter</mark> 導航至：計算配置 > 管理模板 > Windows 組件 > Windows Hello for Business 在右側點擊 <mark style="background-color:blue;">“使用 Windows Hello for Business 策略”</mark>。 點選 <mark style="background-color:blue;">“禁用”</mark> 後，點擊 <mark style="background-color:blue;">“OK”</mark>

## 2.關閉Bitlocker

### <mark style="background-color:$primary;">WIN10</mark>教學 : <a href="https://tw.easeus.com/data-recovery/how-to-disable-bitlocker.html" target="_blank">點我前往</a>

### <mark style="background-color:$primary;">WIN11</mark>教學 : <a href="https://www.asus.com/tw/support/faq/1047461/" target="_blank">點我前往</a>

## 二、下載關閉VBS專用檔案([點我下載](https://mega.nz/file/GqZBRJwJ#XStdyWBuktN-8dkITr0eYvAOeHJMTZ1RASMXlH8RQAQ))

#### 將檔案放在桌面，右鍵”<mark style="color:$danger;">以系統管理員身分執行</mark>”

<div align="left"><figure><img src="../../.gitbook/assets/image (716).png" alt=""><figcaption></figcaption></figure></div>

#### 會顯示一排”操作順利完成”並最底下顯示一排字時代表完成後請重啟電腦

<div align="left"><figure><img src="../../.gitbook/assets/image (717).png" alt=""><figcaption></figcaption></figure></div>

#### 重啟過程會出現以下視窗，一直<mark style="color:$danger;">點F3直到跑完</mark>並開始開機

<div align="left"><figure><img src="../../.gitbook/assets/image (718).png" alt=""><figcaption></figcaption></figure></div>

<div align="left"><figure><img src="../../.gitbook/assets/image (719).png" alt=""><figcaption></figcaption></figure></div>

#### 開機後按下打開系統搜尋，輸入MSINFO32並開啟，最下方虛擬化安全右側顯示關閉/未啟用代表成功關閉VBS

<div align="left"><figure><img src="../../.gitbook/assets/image (720).png" alt=""><figcaption></figcaption></figure></div>
