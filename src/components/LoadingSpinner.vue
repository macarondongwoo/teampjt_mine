<template>
  <div class="loading-container">
    <div class="spinner"></div>
    <p>불러오는 중...</p>
  </div>
</template>

<script setup>
// 현재는 별도의 JavaScript가 필요하지 않습니다.
</script>

<style scoped>
.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 200px;
}

.spinner {
  width: 50px;
  height: 50px;
  border: 6px solid #e0e0e0;
  border-top: 6px solid #141419;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

.loading-container p {
  margin-top: 15px;
  font-size: 16px;
  color: #555;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }

  to {
    transform: rotate(360deg);
  }
}
</style>