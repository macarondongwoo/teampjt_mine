<template>
  <div class="chat-widget">
    <!-- 챗봇 토글 버튼 -->
    <button class="chat-toggle" @click="isOpen = !isOpen">
      {{ isOpen ? '닫기' : '챗봇' }}
    </button>

    <!-- 챗봇 창 -->
    <div v-if="isOpen" class="chat-window">
      <div class="chat-header">마실 챗봇</div>
      <div class="chat-body">
        <div v-for="(msg, index) in messages" :key="index" :class="['msg', msg.sender]">
          {{ msg.text }}
        </div>
      </div>
      <div class="chat-footer">
        <input v-model="userInput" @keyup.enter="sendMessage" placeholder="메시지를 입력하세요..." />
        <button @click="sendMessage">전송</button>
      </div>
    </div>
  </div>

</template>

<script setup>
import { ref } from 'vue';

const isOpen = ref(false);
const userInput = ref('');
const messages = ref([
  { sender: 'bot', text: '안녕하세요! 마실 챗봇입니다. 무엇을 도와드릴까요?' }
]);

const sendMessage = () => {
  if (!userInput.value.trim()) return;

  messages.value.push({ sender: 'user', text: userInput.value });
  
  // 간단한 응답 로직
  const userText = userInput.value;
  userInput.value = '';
  
  setTimeout(() => {
    messages.value.push({ 
      sender: 'bot', 
      text: `"${userText}"에 대해 더 알아볼까요? (기능 연결 필요)` 
    });
  }, 500);
};
</script>

<style scoped>
.chat-widget {
  position: fixed;
  bottom: 20px;
  right: 20px;
  z-index: 1000;
}
.chat-toggle {
  padding: 10px 20px;
  background: #141419;
  color: white;
  border-radius: 20px;
  cursor: pointer;
}
.chat-window {
  width: 300px;
  height: 400px;
  background: white;
  border: 1px solid #ddd;
  border-radius: 10px;
  display: flex;
  flex-direction: column;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}
.chat-header {
  padding: 10px;
  background: #f4f4f4;
  border-bottom: 1px solid #ddd;
  font-weight: bold;
}
.chat-body {
  flex: 1;
  padding: 10px;
  overflow-y: auto;
}
.chat-footer {
  padding: 10px;
  display: flex;
  gap: 5px;
}
.msg { margin-bottom: 8px; }
.user { text-align: right; color: blue; }
.bot { text-align: left; color: green; }
</style>