<script setup>
// 從 Vue 工具箱拿出 ref（記憶盒子工具）
import { ref } from 'vue'

// 建立一個「記憶盒子」，用來記住你在輸入框打的名字
// 一開始盒子是空的，所以放一個空字串 ""
const username = ref('')

// 建立另一個「記憶盒子」，用來存放 GitHub 回傳的資料
// 一開始是 null，表示還沒有資料
const userData = ref(null)

// 建立一個「錯誤訊息盒子」，用來記住搜尋失敗的原因
// 一開始是空的
const errorMsg = ref('')

// 建立一個「工具箱」，裡面有送信功能
// 按下按鈕時會執行這個函式
const searchUser = async () => {
  // 送信前，先把上次的錯誤訊息清掉
  errorMsg.value = ''
  userData.value = null

  // 檢查：如果輸入框是空的，就不要送信
  if (!username.value) {
    errorMsg.value = '請輸入帳號名稱'
    return
  }

  // 組出完整網址，把 username 盒子裡的名字放進去
  const url = `https://api.github.com/users/${username.value}`

  try {
    // 用 fetch 送信去 GitHub，等它回信
    const response = await fetch(url)

    // 加一個「成功檢查點」：如果回應不成功（例如 404）
    if (!response.ok) {
      errorMsg.value = '找不到這個人'
      return
    }

    // 把回信拆開，拿出裡面的資料
    const data = await response.json()

    // 把資料放進 userData 盒子裡
    userData.value = data
  } catch (error) {
    // 如果網路斷掉或其他錯誤，也會被這裡抓到
    errorMsg.value = '網路有問題，請檢查連線'
  }
}
</script>

<template>
  <!-- 這裡是網頁的骨架，就像蓋房子的牆壁和門窗 -->
  <div class="container">
    <h1>GitHub 偵察機</h1>

    <!-- 輸入框：讓你在裡面打字，v-model 就像一條線把輸入框和記憶盒子連起來 -->
    <input v-model="username" placeholder="輸入 GitHub 帳號名稱" />

    <!-- 按鈕：按下後執行 searchUser 這個工具箱裡的送信功能 -->
    <button @click="searchUser">搜尋</button>

    <!-- 錯誤訊息：如果 errorMsg 盒子有內容，就顯示紅色警告 -->
    <div class="error" v-if="errorMsg">
      {{ errorMsg }}
    </div>

    <!-- 結果區：如果 userData 盒子有資料，就顯示出來 -->
    <div class="result-box" v-if="userData">
      <!-- 頭貼：把 avatar_url 放進 img 標籤 -->
      <img :src="userData.avatar_url" alt="頭貼" />
      <!-- 顯示帳號名稱（login）和顯示名稱（name） -->
      <h2>{{ userData.name || userData.login }}</h2>
      <p class="username">@{{ userData.login }}</p>
      <!-- 顯示自我介紹 -->
      <p v-if="userData.bio">{{ userData.bio }}</p>
      <!-- 顯示更多資訊 -->
      <div class="info-grid">
        <div class="info-item">
          <span class="label">公開專案</span>
          <span class="value">{{ userData.public_repos }}</span>
        </div>
        <div class="info-item">
          <span class="label">追蹤者</span>
          <span class="value">{{ userData.followers }}</span>
        </div>
        <div class="info-item">
          <span class="label">追蹤中</span>
          <span class="value">{{ userData.following }}</span>
        </div>
        <div class="info-item" v-if="userData.location">
          <span class="label">位置</span>
          <span class="value">{{ userData.location }}</span>
        </div>
        <div class="info-item" v-if="userData.company">
          <span class="label">公司</span>
          <span class="value">{{ userData.company }}</span>
        </div>
        <div class="info-item" v-if="userData.blog">
          <span class="label">網站</span>
          <a :href="userData.blog" target="_blank">{{ userData.blog }}</a>
        </div>
        <div class="info-item">
          <span class="label">加入時間</span>
          <span class="value">{{ new Date(userData.created_at).toLocaleDateString('zh-TW') }}</span>
        </div>
      </div>
      <!-- GitHub 個人頁面連結 -->
      <a :href="userData.html_url" target="_blank" class="github-link">前往 GitHub 個人頁面</a>
    </div>
  </div>
</template>

<style>
/* 這裡是網頁的化妝間，決定長什麼樣子 */
.container {
  max-width: 400px;
  margin: 50px auto;
  text-align: center;
  font-family: Arial, sans-serif;
}

input {
  padding: 10px;
  width: 200px;
  font-size: 16px;
}

button {
  padding: 10px 20px;
  font-size: 16px;
  margin-left: 10px;
}

.result-box {
  margin-top: 30px;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
}

.result-box img {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  margin-bottom: 10px;
}

.error {
  margin-top: 20px;
  padding: 15px;
  color: #cc0000;
  background: #ffe6e6;
  border-radius: 8px;
}

.username {
  color: #666;
  font-size: 14px;
  margin-top: -5px;
  margin-bottom: 10px;
}

.info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-top: 15px;
  text-align: left;
}

.info-item {
  padding: 8px;
  background: #f5f5f5;
  border-radius: 6px;
}

.info-item .label {
  display: block;
  font-size: 12px;
  color: #888;
  margin-bottom: 4px;
}

.info-item .value {
  font-size: 14px;
  color: #333;
}

.info-item a {
  color: #6366f1;
  text-decoration: none;
  font-size: 12px;
  word-break: break-all;
}

.github-link {
  display: inline-block;
  margin-top: 15px;
  padding: 8px 16px;
  background: #333;
  color: white;
  text-decoration: none;
  border-radius: 6px;
  font-size: 14px;
}

.github-link:hover {
  background: #555;
}
</style>
