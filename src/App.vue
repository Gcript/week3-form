<script setup>
import { ref } from 'vue';

const userInfo = ref({
  username: '',
  gender: 'male',
  hobbies: []
});
</script>

<template>
  <h1>3주차 실습 시작</h1>
  <div class="container">
    <h2>실시간 회원가입 폼</h2>
    <div class="filed">
      <input type="text" v-model="userInfo.username" placeholder="이름을 입력하세요">
    </div>
    <div class="filed">
      <label>성별: </label>
      <label><input type="radio" name="gender" v-model="userInfo.gender" value="male">남자</label>
      <label><input type="radio" name="gender" v-model="userInfo.gender" value="female">여자</label>
    </div>
    <div class="filed">
      <label>취미: </label>
      <label><input type="checkbox" name="hobbies" v-model="userInfo.hobbies" value="코딩">코딩</label>
      <label><input type="checkbox" name="hobbies" v-model="userInfo.hobbies" value="영화">영화</label>
      <label><input type="checkbox" name="hobbies" v-model="userInfo.hobbies" value="게임">게임</label>
    </div>
    <hr>
    <h3>실시간 데이터 반영 결과:</h3>
    <pre class="result-box">{{ userInfo }}</pre>
  </div>
</template>

<style scoped>
  .container {
    padding: 20px; font-family: sans-serif;
    max-width: 400px; margin: 0 auto; border: 1px solid #ccc; border-radius: 8px;
  }
  .filed {
    margin-bottom: 20px;
  }
  .result-box {
    background: #282c34; color: #abb2bf; padding: 15px; border-radius: 8px; font-weight: bold;
  }
</style>