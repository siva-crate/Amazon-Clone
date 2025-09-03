<template>

    <div v-if="index !== 3" class="card rounded-0 " style="width: 18rem;">
  <div class="card-body px-0 pt-3">
    <h5 class="card-title fs-5 fw-bold p-1">{{ card.title }}</h5>

    <div class="card-text mb-4 d-grid justify-content-center align-items-center gap-3" style="grid-template-columns: 1fr 1fr ">

        <div class="card rounded-0 border-0 " style="width: 120px; cursor: pointer;">
  <img :src="card.img[0].src" class="card-img-top img-fluid rounded-0" :alt="card.img[0].alt" style="width:100%">
  <div class="card-body p-0">
    <p class="card-text" style="max-height:36px;  font-size: 13px;">{{card.img[0].title}}</p>
  </div>
</div>
<div class="card rounded-0 border-0" style="width: 120px; cursor: pointer;">
  <img :src="card.img[1].src" class="card-img-top img-fluid rounded-0" :alt="card.img[1].alt" style="width:100%">
  <div class="card-body  p-0">
    <p class="card-text" style="max-height:36px; font-size: 13px; max-width: 120px; object-fit: contain;">{{card.img[1].title}}</p>
  </div>
</div>
<div class="card rounded-0 border-0" style="width: 120px; cursor: pointer;">
  <img :src="card.img[2].src" class="card-img-top img-fluid rounded-0" :alt="card.img[2].alt" style="width:100%">
  <div class="card-body p-0">
    <p class="card-text" style="max-height:36px; font-size: 13px;">{{card.img[2].title}}</p>
  </div>
</div>
<div class="card rounded-0 border-0" style="width: 120px; cursor: pointer;">
  <img :src="card.img[3].src" class="card-img-top img-fluid rounded-0" :alt="card.img[3].alt" style="width:100%">
  <div class="card-body  p-0">
    <p class="card-text" style="max-height:36px; font-size: 13px;">{{card.img[3].title}}</p>
  </div>
</div>

</div>

    <a href="#" class="card-link text-decoration-none ">Explore all</a>
  
  </div>
</div>
 <div v-else class="card rounded-0" style="width: 18rem; height:9.5rem">
    <div class="card-body px-0 pt-3 text-center">
      <h5 class="card-title fs-5 fw-bold text-start p-1">{{ card.title }}</h5>
      <button class="btn btn-warning mt-3 w-100 rounded-5 mt-0">{{ card.btn }}</button>
    </div>
  </div>

</template>

<style scoped>
</style>

<script setup>

  const { card, index } = defineProps({
  card: { type: Object, required: true },
  index: { type: Number, required: true }
})

    console.log(card, "card")
    console.log(index, "index")
</script>