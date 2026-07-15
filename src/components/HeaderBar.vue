<template>
  <header class="header">

    <div class="logo">
      🌿 <span>마실(LocalHub)</span>
    </div>

    <nav class="menu">
      <button @click="changeView('home')">홈</button>
      <button @click="changeView('map')">관광지도</button>
      <button @click="changeView('calendar')">축제캘린더</button>
      <button @click="changeView('community')">커뮤니티</button>
    </nav>

  </header>
</template>

<script setup>
const emit = defineEmits(["changeView"])

function changeView(view) {
  emit("changeView", view)
}
</script>

<style scoped>

.header{

    height:80px;

    display:flex;

    justify-content:space-between;

    align-items:center;

    padding:0 40px;

    background:#ffffff;

    border-bottom:1px solid #e5e5e5;

    box-shadow:0 2px 10px rgba(0,0,0,.05);

}

.logo{

    font-size:26px;

    font-weight:bold;

    color:#2c6e49;

    display:flex;

    align-items:center;

    gap:10px;

}

.menu{

    display:flex;

    gap:15px;

}

.menu button{

    min-width:110px;

    padding:12px 22px;

    border:none;

    border-radius:30px;

    background:#f3f5f7;

    color:#333;

    font-size:16px;

    font-weight:600;

    cursor:pointer;

    transition:all .25s;

}

.menu button:hover{

    background:#2c6e49;

    color:white;

    transform:translateY(-2px);

}

.menu button:active{

    transform:scale(.97);

}

</style>