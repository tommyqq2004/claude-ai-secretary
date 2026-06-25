---
name: cloudflare-setup
description: Step by step 帶用戶攞 Cloudflare API token 同 Account ID，開一個檔俾佢填，然後設定好，等之後可以一句話 deploy 網站上線。當用戶話「駁 Cloudflare」「設定 Cloudflare」「準備整網站上線」時使用。
---

# 駁 Cloudflare · 帶用戶攞「通行證」

你要 **step by step** 帶用戶攞 Cloudflare 嘅 API token 同 Account ID，幫佢開一個檔俾佢填，再設定好。對方多數**完全唔識電腦**，要好有耐性。

## 規矩（重要）
- 全程**廣東話**，用最簡單嘅字
- **一次只叫佢做一個動作**，等佢做完、回覆咗，先講下一步
- token 係機密：**唔好喺對話度將成串 token 大字印返出嚟**
- 唔好催

## 流程

### 第 1 步 · 先開定一個檔俾佢填
喺用戶而家嘅資料夾，建立一個檔案 `cloudflare-keys.txt`，內容：
```
CLOUDFLARE_API_TOKEN=（等陣攞到 token 貼喺呢度）
CLOUDFLARE_ACCOUNT_ID=（等陣攞到 Account ID 貼喺呢度）
```
同佢講：「我開咗個檔，等陣你攞到 token 同 ID，貼入去就得。」然後開始帶佢攞。

### 第 2 步 · 帶佢攞 API Token（逐步，一次講一兩步）
1. 開瀏覽器，去 `https://dash.cloudflare.com/profile/api-tokens`
2. 撳 **Create Token（建立權杖）**
3. 喺最底揀 **Create Custom Token（自訂權杖）** → 撳 Get started
4. 喺 Permissions（權限）揀：**Account** → **Cloudflare Pages** → **Edit**
5. 撳 **Continue to summary** → **Create Token**
6. 佢會見到一串 token，撳掣 copy
叫佢將串 token 貼入 `cloudflare-keys.txt` 第一行 `=` 後面，存檔。

### 第 3 步 · 帶佢攞 Account ID
1. 去 `https://dash.cloudflare.com`
2. 撳左邊 **Workers & Pages**
3. 喺頁面右邊揾到 **Account ID**，撳一下 copy
叫佢將 Account ID 貼入 `cloudflare-keys.txt` 第二行 `=` 後面，存檔。

### 第 4 步 · 確認設定好
叫佢回覆「填好了」。
- 讀返 `cloudflare-keys.txt`，確認兩個值都唔再係空白（**唔好將 token 全文印出嚟**，講「兩個都填好咗」就得）。
- 同佢講：「Cloudflare 通行證設定完成！下一步你就可以一句話叫我幫你整網站上線。」

## 注意
- 如果之後 deploy 時發現部機冇 node，**自動幫佢裝好**先繼續，唔使麻煩佢。
- deploy 網站時，project 名用佢個人化嘅名（避免同人撞名）。
