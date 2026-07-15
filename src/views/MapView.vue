<template>
    <LoadingSpinner v-if="loading" />
    <div v-else>
    </div>
    
    <main class="map-page">

    <h1>관광 지도</h1>

    <p class="description">
      서울의 관광지와 축제를 지도에서 확인할 수 있습니다.
    </p>

    <!-- 검색 -->
    <div class="search-box">
      <input
        v-model="keyword"
        placeholder="관광지를 검색하세요."
      />

      <button @click="searchPlace">
        검색
      </button>
    </div>

    <!-- 지도 -->
    <div id="map" class="map">
      지도가 표시될 영역입니다.
    </div>

    <!-- 장소 목록 -->
    <section class="place-list">

      <h2>관광지 목록</h2>

      <div
        v-for="place in places"
        :key="place.id"
        class="place-card"
      >
        <h3>{{ place.name }}</h3>

        <p>{{ place.address }}</p>

        <button @click="selectPlace(place)">
          상세보기
        </button>

      </div>

    </section>

    <PlaceModal
        :show="showModal"
        :place="selectedPlace"
        @close="showModal = false"
    />

    </main>
</template>


<script setup>
import { ref, onMounted } from "vue"
import LoadingSpinner from "../components/LoadingSpinner.vue"

const loading = ref(true)

onMounted(() => {
  setTimeout(() => {
    loading.value = false
  }, 2000)
})

function searchPlace() {
  console.log("검색:", keyword.value)
}


import PlaceModal from "../components/PlaceModal.vue"

const showModal = ref(false)

const selectedPlace = ref({})

function selectPlace(place){

    selectedPlace.value = place

    showModal.value = true

}

</script>

<style scoped>

.map-page{
    padding:30px;
}

.description{
    color:#666;
    margin-bottom:20px;
}

.search-box{

    display:flex;

    gap:10px;

    margin-bottom:20px;
}

.search-box input{

    flex:1;

    padding:10px;
}

.search-box button{

    padding:10px 20px;

    cursor:pointer;
}

.map{

    height:500px;

    background:#ececec;

    border-radius:10px;

    display:flex;

    justify-content:center;

    align-items:center;

    margin-bottom:40px;

    font-size:20px;

    color:#666;
}

.place-list{

    display:grid;

    grid-template-columns:repeat(auto-fill,minmax(250px,1fr));

    gap:20px;
}

.place-card{

    border:1px solid #ddd;

    border-radius:10px;

    padding:20px;

    background:white;
}

.place-card button{

    margin-top:10px;

    padding:8px 15px;

    cursor:pointer;
}

</style>