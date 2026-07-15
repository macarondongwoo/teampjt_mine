<template>
  <main class="home">

    <!-- 메인 배너 -->
    <section class="hero">
      <h1>마실(LocalHub)</h1>
      <p>
        서울의 관광지와 축제를 한 곳에서 찾아보세요.
      </p>

      <button @click="goMap">
        지도 보러가기
      </button>
    </section>

    <!-- 소개 -->
    <section class="intro">

      <div class="card">
        <h2>🗺 관광지</h2>
        <p>
          서울의 다양한 관광지를 지도에서 확인할 수 있습니다.
        </p>
      </div>

      <div class="card">
        <h2>🎉 축제</h2>
        <p>
          현재 진행 중인 축제와 행사 정보를 제공합니다.
        </p>
      </div>

      <div class="card">
        <h2>💬 커뮤니티</h2>
        <p>
          여행 후기와 정보를 다른 사람들과 공유하세요.
        </p>
      </div>

    </section>

  </main>
</template>

<script setup>

const emit = defineEmits(["changeView"])

function goMap() {
  emit("changeView", "map")
}

</script>

<style scoped>

.home{
    padding:40px;
}

.hero{
    text-align:center;
    margin-top:50px;
}

.hero h1{
    font-size:48px;
    margin-bottom:20px;
}

.hero p{
    font-size:20px;
    color:#666;
}

.hero button{

    margin-top:25px;

    padding:12px 24px;

    border:none;

    border-radius:8px;

    background:#141419;

    color:white;

    cursor:pointer;
}

.intro{

    margin-top:60px;

    display:flex;

    gap:20px;

    justify-content:center;

    flex-wrap:wrap;

}

.card{

    width:260px;

    padding:25px;

    border:1px solid #ddd;

    border-radius:10px;

    text-align:center;

    box-shadow:0 2px 8px rgba(0,0,0,.08);

}

</style>