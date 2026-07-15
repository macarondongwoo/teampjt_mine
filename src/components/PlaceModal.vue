<template>
  <!-- 모달이 열려 있을 때만 표시 -->
  <div v-if="show" class="overlay" @click="close">

    <!-- 모달 내용 -->
    <div class="modal" @click.stop>

      <button class="close-btn" @click="close">
        ✕
      </button>

      <h2>{{ place.name }}</h2>

      <img
        v-if="place.image"
        :src="place.image"
        :alt="place.name"
      >

      <p>
        <strong>주소</strong><br>
        {{ place.address }}
      </p>

      <p>
        <strong>설명</strong><br>
        {{ place.description }}
      </p>

      <button class="confirm" @click="close">
        닫기
      </button>

    </div>

  </div>
</template>

<script setup>

const props = defineProps({

  show: Boolean,

  place: {
    type: Object,
    default: () => ({
      name: "",
      address: "",
      description: "",
      image: ""
    })
  }

})

const emit = defineEmits(["close"])

function close() {
  emit("close")
}

</script>

<style scoped>

.overlay{

    position:fixed;

    top:0;
    left:0;

    width:100%;
    height:100%;

    background:rgba(0,0,0,.45);

    display:flex;

    justify-content:center;

    align-items:center;

    z-index:1000;

}

.modal{

    width:500px;

    background:white;

    border-radius:10px;

    padding:30px;

    position:relative;

}

.close-btn{

    position:absolute;

    right:15px;

    top:15px;

    border:none;

    background:none;

    cursor:pointer;

    font-size:20px;

}

img{

    width:100%;

    border-radius:10px;

    margin:20px 0;

}

.confirm{

    margin-top:20px;

    width:100%;

    padding:10px;

    cursor:pointer;

}

</style>