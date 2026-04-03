# 重點程式碼運作邏輯

以下的對話是與 AI 討論這 3 個部分的重點程式碼，分成
* 對話過程
* 我對該概念的理解

## 關於 import

### 對話過程

Q1: `import { ref } from 'vue'` 有點像 python 的 `import`，那 `'vue'` 具體是放在哪裡 ? 怎麼裝進來的 ?

A1: 好問題！讓我用簡單的方式解釋：
`import { ref } from 'vue'` 是怎麼來的？
1. 安裝的時候
	當初我們執行 `npm install` 時，npm 會把 vue 這個套件下載到：
	`node_modules/vue/`
	這個 `node_modules` 資料夾就像一個「大倉庫」，所有你用 `npm install` 安裝的東西都會放在這裡。
2. 具體在哪裡？
	你可以這樣看：
	```
	github-scout/
	├── node_modules/        ← 大倉庫
	│   └── vue/             ← Vue 套件放在這裡
	│       └── dist/
	│           └── vue.js   ← 真正的程式碼
	├── package.json         ← 購物清單（記錄需要什麼套件）
	└── src/
			└── App.vue          ← 你的程式碼
	```
3. `package.json` 是什麼？ 就像你的「購物清單」，記錄了你需要什麼套件
	```json
	{
		"dependencies": {
			"vue": "^3.5.13"
		}
	}
	```
	這行表示：「我需要 Vue 3.5.13 以上的版本」

4. 完整的流程: npm install → 看 package.json → 下載 vue 到 node_modules → 你的程式碼就可以 import 了

---

所以當你寫 `import { ref } from 'vue'` 時，其實就是從 `node_modules/vue` 這個大倉庫裡拿出 ref 這個工具！

Q2: `ls .\node_modules\vue\dist\` 的結果是 
```
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        2026/4/3  下午 02:37           2296 vue.cjs.js
-a----        2026/4/3  下午 02:37           1774 vue.cjs.prod.js
-a----        2026/4/3  下午 02:37            299 vue.d.mts
-a----        2026/4/3  下午 02:37            299 vue.d.ts
-a----        2026/4/3  下午 02:37         549255 vue.esm-browser.js
-a----        2026/4/3  下午 02:37         168506 vue.esm-browser.prod.js
-a----        2026/4/3  下午 02:37           2188 vue.esm-bundler.js
-a----        2026/4/3  下午 02:37         581225 vue.global.js
-a----        2026/4/3  下午 02:37         163668 vue.global.prod.js
-a----        2026/4/3  下午 02:37         380304 vue.runtime.esm-browser.js
-a----        2026/4/3  下午 02:37         107457 vue.runtime.esm-browser.prod.js
-a----        2026/4/3  下午 02:37            580 vue.runtime.esm-bundler.js
-a----        2026/4/3  下午 02:37         406186 vue.runtime.global.js
-a----        2026/4/3  下午 02:37         105401 vue.runtime.global.prod.js
```

A2: 好問題！這些檔案就像 Vue 的「不同包裝版本」，給不同場合用的：

這些檔案是什麼？

| 檔案名稱 | 用途 | 白話比喻 |
| :--- | :--- | :--- |
| `vue.global.js` | 完整版，可以直接在瀏覽器用 | 全家餐（什麼都有） |
| `vue.runtime.global.js` | 只有執行時需要的功能 | 簡餐（夠用就好） |
| `vue.esm-browser.js` | 給現代瀏覽器用的模組版 | 外帶盒（方便打包） |
| `vue.cjs.js` | 給 Node.js 用的 | 內用版（餐廳用） |
| `.prod.js 結尾` | 壓縮版，檔案比較小 | 濃縮版（省空間） |

我們用的是哪個？

我們用 Vite 開發時，Vite 會自動幫我們選最合適的版本。你不需要自己選！

就像你去麥當勞點餐，店員會自動幫你配好薯條和可樂，你不用自己決定要哪種包裝。

為什麼有這麼多版本？

因為 Vue 可以用在：
- 直接在 HTML 用 `<script>` 引入
- 用 Vite/Webpack 等工具打包
- 在 Node.js 伺服器用
- 在瀏覽器用

所以每個場合都需要不同的包裝方式！

---

你現在只需要知道：*import { ref } from 'vue' 會自動從這些檔案裡拿出你需要的工具*，Vite 會幫你處理剩下的事！

### 我的理解

1. 'vue' 怎麼來?\
	執行 `npm install` → 看 `package.json` → 看到 vue 所以下載 vue 到 node_modules → 程式碼就可以執行 import
2. 具體從哪個檔案 import 了 ref ?\
	有多個版本對應不同使用的地方，由 Vite 幫忙管理

## 關於 v-model & ref

### 對話過程

Q1: `<input v-model="username" placeholder="輸入 GitHub 帳號名稱" />` v-model 是做甚麼用的? 為甚麼設定 `= "username"` ?

A1: \
v-model 是做什麼的？

v-model 就像一條雙向電話線，把輸入框和記憶盒子連起來。

沒有 v-model 的時候 : `<input placeholder="輸入 GitHub 帳號名稱" />`

你打的字只停留在輸入框裡，網頁的記憶盒子根本不知道你在打什麼。

有 v-model 的時候: `<input v-model="username" placeholder="輸入 GitHub 帳號名稱" />`每當你打一個字，這個字就會自動傳到記憶盒子 username 裡。

---

為什麼是 `="username"` ?
因為我們在 `<script>` 裡建立了一個叫 `username` 的記憶盒子：
`const username = ref('')`
`v-model="username"` 就是在說：「把輸入框和這個叫 `username` 的盒子連起來」

---

完整流程\
你打 "octocat" → 輸入框顯示 "octocat" → v-model 電話線 → username 盒子裡也裝著 "octocat"
如果沒有 v-model，你就得自己手動把字放進盒子裡，會非常麻煩。v-model 幫你自動完成這件事！

Q2: 所以記憶盒子是 ref, 那為甚麼需要這個盒子?

A2:\
好問題！讓我用生活例子解釋為什麼需要這個盒子：如果沒有記憶盒子

想像你在玩「傳話遊戲」，但沒有紙筆：
你打 "octocat" → 按搜尋 → 網頁忘記你打了什麼 → 不知道要抓誰的資料

網頁會像金魚一樣，只有 7 秒記憶！

有了記憶盒子之後

你打 "octocat" → 放進 username 盒子 → 按搜尋 → 從盒子拿出 "octocat" → 去 GitHub 抓資料
盒子就像便利貼，幫你把重要的事記下來，隨時可以拿出來用。

---

具體例子
假設你想抓 octocat 的頭貼，網頁需要知道：
1. 你打了什麼？ → 存在 username 盒子裡
2. 抓回來的資料？ → 存在另一個盒子裡（以後會做）
如果沒有盒子，你按按鈕的那瞬間，網頁就忘記你打了什麼，根本沒辦法幫你抓資料！

---

簡單說

| 沒有盒子 | 有盒子 |
| :--- | :--- |
| 金魚記憶 | 大象記憶 |
| 按完就忘 | 隨時記得 |
| 沒辦法工作 | 可以正常工作 |


所以 ref 這個盒子，就是網頁的小筆記本，幫你把重要的事記下來！

### 我的理解

`v-model` 做甚麼用? 負責把輸入的內容放到盒子(`ref`)

例如我按下搜尋後，網頁要知道送出甚麼? 這裡就是要送出 `username` 這個盒子的內容，因此就需要設定 `v-model` 讓 `input` 輸入內容與 `username` 這個盒子連動

## 關於 v-if

### 對話過程

Q1: `<div class="result-box" v-if="userData">` v-if 和 v-model 的差異是甚麼?

A1: \
v-if 和 v-model 的差異

| 特性 | v-model | v-if |
| :--- | :--- | :--- |
| **用途** | **雙向綁定** (Two-way Binding) | **條件渲染** (Conditional Rendering) |
| **白話比喻** | **電話線**（雙向通話，你變我也變） | **電燈開關**（決定東西是否存在） |
| **核心功能** | 把「輸入框的值」與「資料變數」連動 | 根據布林值決定是否要將 DOM 元素渲染出來 |
| **使用場景** | 表單輸入、下拉選單、核取方塊 | 登入後才顯示頭像、切換分頁內容 |
| **程式碼範例**| `<input v-model="username">` | `<div v-if="isLoggedIn">...</div>` |

---

v-model - 雙向電話線
`<input v-model="username" />`
你打字 → 盒子自動更新
盒子更新 → 輸入框自動更新
雙向的！

---

v-if - 電燈開關

```html
<div v-if="userData">
	這裡有資料才顯示
</div>
```

- userData 有東西 → 開燈（顯示）
- userData 是空的 → 關燈（不顯示）
單向的！只負責「要不要出現」

---

簡單記

| 指令 | 一句話（核心概念） |
| :--- | :--- | 
| `v-model` | **「幫我記住這個」** | 
| `v-if` | **「有東西才出現」** | 


Q2: 那為甚麼我輸入不存在的名字還會顯示東西?

A2:

好問題！這是因為即使帳號不存在，GitHub 還是會回傳一個包裹！
發生了什麼事？
當你輸入不存在的名字（例如：xyz123notfound），GitHub 回傳的包裹長這樣：

```json
{
	"message": "Not Found",
	"documentation_url": "https://docs.github.com/rest"
}
```

這個包裹不是空的，所以 `v-if="userData"` 覺得「有東西耶！」，就把它顯示出來了。
但這個包裹裡沒有頭貼、沒有名字，所以你會看到奇怪的空畫面。

---

怎麼修？
我們需要在送信的時候加一個「檢查點」：

```js
const searchUser = async () => {
	const url = `https://api.github.com/users/${username.value}`
	const response = await fetch(url)
	// 加這一行：如果回應不成功（例如 404），就不要繼續
	if (!response.ok) {
		alert('找不到這個人！')
		return
	}
	const data = await response.json()
	userData.value = data
}
response.ok 就像一個「成功檢查點」：
```

- 找到人 → true（200）→ 繼續
- 找不到 → false（404）→ 顯示錯誤訊息

---

要我現在幫你加上這個檢查嗎？

Q3: `searchUser` 函數最後是設定 `userData.value = data` 為甚麼是用 `.value` 而不是直接讓 `userData = json data`, 而且最後使用是直接 `userData.name`, 沒看到使用 `userData.value`

A3: 超棒的問題！這是 Vue 最讓人困惑的地方之一。
為什麼要用 `.value`？
因為 ref 建立的盒子，真正的內容被包在 `.value` 裡：

```js
const userData = ref(null)
// 正確的存取方式
userData.value = data      // ✅ 把資料放進盒子
userData = data            // ❌ 這會把
```

整個盒子換掉！
想像 ref 是一個有鎖的盒子：
- userData → 盒子本身
- userData.value → 盒子裡面的東西

---

為什麼模板裡不用 `.value`？
在 `<template>` 裡，Vue 會自動幫你打開盒子！

```html
<!-- 模板裡 -->
<h2>{{ userData.name }}</h2>
Vue 在背後幫你做了：

// 實際上是這樣
userData.value.name
```

但 Vue 覺得「每次都寫 .value 好麻煩」，所以在模板裡自動幫你解開。

完整對比

| 位置 | 語法 | 動作 (白話比喻) |
| :--- | :--- | :--- |
| `<script>` 裡 | `userData.value = data` | 手動打開盒子 |
| `<template>` 裡 | `{{ userData.name }}` | Vue 自動打開盒子 |
		
---

簡單記
- 程式碼裡：要自己開盒子 → .value
- 畫面裡：Vue 幫你開 → 不用寫 .value
這是 Vue 的貼心設計，讓模板裡的程式碼更乾淨！

### 我的理解

1. `v-if` 是當盒子有東西的時候就會把對應的區塊顯示出來
2. 即使資料不存在還是會顯示，因為 `searchUser` 會回傳 `not found` 等資訊回來，因此對於 `userData` 它依舊是個內容
3. `userData.value` 是用來設定資料用的，可以傳入 json 設定資料欄位，要訪問資料的時候是直接 `userData.資料` 而不用透過 `userData.value.資料`

## 關於 async & await

### 對話過程

Q1: `searchUser` 的 `async` 和 `await` 是甚麼? 怎麼工作?

A1:

`async` 和 `await` 是什麼？
這兩個關鍵字是負責處理需要時間的事情。

---

`async` - 告訴網頁「這件事要等一下」

```js
const searchUser = async () => {
  // 這裡面做的事情需要時間
}
```

async 就像是在說：「這個函式會做一些不會馬上完成的事，請耐心等它。」

---

`await` - 說「等做完再繼續」
`const response = await fetch(url)`
`await` 就像是在說：「小精靈，你飛去 GitHub，我等著你回來，拿到回信後才繼續下一步。」

---

如果沒有 `await` 會怎樣？

```js
// 沒有 await
const response = fetch(url)
const data = response.json()  // ❌ 小精靈還沒回來，根本沒有資料！
```
小精靈才剛出發，你就急著要拆包裹，當然拆不到！

---

完整流程比喻

```
async → 告訴大家：「我要去送信了，可能會花一點時間」
  ↓
fetch → 小精靈出發
  ↓
await → 「我站在門口等小精靈回來，不先做別的事」
  ↓
小精靈回來 → 拿到包裹
  ↓
繼續下一步 → 拆包裹、顯示資料
```

---

簡單記

| 關鍵字 | 一句話 |
| :--- | :--- |
| async | 「這件事要等一下」 |
| await | 「做完才繼續」 |

Q2: 等一下具體怎麼等? 整個網頁卡住等它嗎? 這個函數對於整個網頁來說是怎麼運作?

A2:

好問題！答案是：不會卡住整個網頁！

具體怎麼等？

想像網頁是一個餐廳：
```
廚房（主程式）    外送員（fetch 小精靈）
─────────────────────────────────────
繼續做其他菜      飛去 GitHub 拿資料
繼續服務客人      飛去 GitHub 拿資料
繼續收銀結帳      飛去 GitHub 拿資料
                  ↓
                  回來了！
                  ↓
廚房：好，我現在處理這包資料
```

---

實際運作方式
當你按下搜尋鈕：
```
1. searchUser 函式開始執行
   ↓
2. 遇到 await fetch → 小精靈出發
   ↓
3. 網頁「暫停」這個函式，去做別的事
   → 你還是可以打字、按按鈕、捲動頁面
   → 整個網頁不會卡住！
   ↓
4. 小精靈回來了
   ↓
5. 網頁「喚醒」這個函式，繼續執行
   → 拆包裹、顯示資料
```

---

如果沒有 `async/await` 會怎樣？
```js
// 沒有 await
const response = fetch(url)
console.log(response)  // 印出「我還在飛...」（Promise）
```

你會拿到一個還沒完成的承諾，不是真正的資料！

---

簡單比喻

| 情況 | 比喻 |
| :--- | :--- |
| 有 await | 外送員去拿資料，餐廳繼續營業，回來再處理 |
| 沒有 await | 外送員還沒回來，你就急著拆包裹，拆到空氣 |

---

總結
- `async/await` 不會卡住網頁
- 等待的時候，網頁還是可以回應你
- 只有 `searchUser` 這個函式內部在等
- 其他按鈕、輸入框都還能正常使用

### 我的理解

主要是為了 `fetch` 這個函數，`fetch` 是去訪問某個 url，因為牽涉到網路連接，往往速度慢

透過 `async` 可以得知這個函數是需要透過 `await` 等待結果的，網頁不會因為這個 `await` 卡住，反而是會先放著不管，等到成功 `fetch` 到資料後再來接資料最後回傳
