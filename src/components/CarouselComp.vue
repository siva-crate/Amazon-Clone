<template>
  <div class="bg-light py-4 mb-3 ">
    <!-- Title + link -->
    <div class="d-flex justify-content-between align-items-center mb-3">
      <h2 class="fs-5 fw-bold ms-3">Starting ₹70,348 | Set off on your next great ride</h2>
      <a href="#" class="text-decoration-none">See all offers</a>
    </div>

    <!-- Carousel -->
    <div id="bikeCarousel" class="carousel slide" data-bs-ride="carousel">
      <div class="carousel-inner">
        <div 
          class="carousel-item" 
          v-for="(chunk, idx) in chunkedBikes" 
          :key="idx" 
          :class="{ active: idx === 0 }"
        >
          <div class="d-flex gap-3 justify-content-center">
            <div v-for="bike in chunk" :key="bike.alt" class="card border-0" style="width: 260px;">
              <img :src="bike.src" class="card-img-top" :alt="bike.alt" height="200" />
            </div>
          </div>
        </div>
      </div>

      <!-- Controls -->
      <button class="carousel-control-prev" type="button" data-bs-target="#bikeCarousel" data-bs-slide="prev">
        <span class="carousel-control-prev-icon bg-dark rounded-circle p-3"></span>
      </button>
      <button class="carousel-control-next" type="button" data-bs-target="#bikeCarousel" data-bs-slide="next">
        <span class="carousel-control-next-icon bg-dark rounded-circle p-3"></span>
      </button>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";

const bikes = [
  { src: "https://m.media-amazon.com/images/I/714iYWKtY3L._AC_SY400_.jpg", alt: "Bajaj Pulsar Ns 125 Ug Motorcycle/Motorbike - Fiery Orange - Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/81Bdg2E1LFL._AC_SY400_.jpg", alt: "KTM 250 Duke Bike Ebony Black(Matt) Booking for Ex-Showroom Price" },
  { src: "https://m.media-amazon.com/images/I/61st4460pGL._AC_SY400_.jpg", alt: "KTM Rc 200 Bike Blue Booking for Ex-Showroom Price" },
  { src: "https://m.media-amazon.com/images/I/71HaDTIOagL._AC_SY400_.jpg", alt: "Bajaj Pulsar 150 Td Ug Motorcycle/Motorbike - Sparkle Black Red - Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/71yMX-W42lL._AC_SY400_.jpg", alt: "Bajaj Pulsar Ns 200 Ug Motorcycle/Motorbike - Pearl Metallic White - Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/716JVEokEQL._AC_SY400_.jpg", alt: "Bajaj Pulsar N 150 Td Ug Motorcycle/Motorbike - Ebony Black (Met) - Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/51f8E0WkzoL._AC_SY400_.jpg", alt: "Bajaj Pulsar Ns 160 Ug Motorcycle/Motorbike - Pearl Metallic White - Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/71sWj2oOFnL._AC_SY400_.jpg", alt: "Bajaj Pulsar Ns 125 Ug Abs Motorcycle/Motorbike - Gloss Pewter Grey - Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/71BjxLLL-bL._AC_SY400_.jpg", alt: "Bajaj Pulsar N 160 Ug Motorcycle/Motorbike - Pearl Metallic White - Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/61dUd44XX2L._AC_SY400_.jpg", alt: "Ather Rizta Z 159 KM IDC range in Siachen White Mono booking for Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/61te4MNqDtL._AC_SY400_.jpg", alt: "Kinetic Green Zing High Speed Electric Scooter With Charger - Magic Blue - Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/61wcTWI5EGL._AC_SY400_.jpg", alt: "HARLEY-DAVIDSON X440 Denim Motorcycle 440cc Mustard Denim booking for Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/71V61d8jm9L._AC_SY400_.jpg", alt: "HARLEY-DAVIDSON X440 Vivid Motorcycle 440cc Metallic Thick Red booking for Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/619zWdlNnbL._AC_SY400_.jpg", alt: "HARLEY-DAVIDSON X440 S Motorcycle 440cc Matte Black booking for Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/61gpcewMCEL._AC_SY400_.jpg", alt: "KTM Duke 200 Bike Electronic Orange Booking for Ex-Showroom Price" },
  { src: "https://m.media-amazon.com/images/I/51eCFfeV9IL._AC_SY400_.jpg", alt: "Bajaj Avenger 160 Street Motorcycle/Motorbike - Ebony Black(Met) - Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/81CEjSdYKQL._AC_SY400_.jpg", alt: "KTM Duke 250 Bike Blue Black Booking for Ex-Showroom Price" },
  { src: "https://m.media-amazon.com/images/I/61klDiGWnDL._AC_SY400_.jpg", alt: "KTM Duke 390 Bike Electronic Orange Booking for Ex-Showroom Price" },
  { src: "https://m.media-amazon.com/images/I/71KC5MgV57L._AC_SY400_.jpg", alt: "Bajaj Pulsar Ns 200 Ug Motorcycle/Motorbike - Cock Wine Red - White - Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/71sVwqAVf2L._AC_SY400_.jpg", alt: "Hero MotoCorp XTREME 125R FI ABS SEAT DS (OBD2B) Motorcycles/Bike Black Booking for Ex-Showroom Price" },
  { src: "https://m.media-amazon.com/images/I/71eCO4ULXfL._AC_SY400_.jpg", alt: "KTM Adventure X 390 Bike White Booking For Ex-Showroom Price" },
  { src: "https://m.media-amazon.com/images/I/61swRWTrhtL._AC_SY400_.jpg", alt: "Hero MotoCorp DESTINI 125 FI ZX+ DSSC (OBD2B) Scooter Pearl Black Booking for Ex-Showroom Price" }
  ,{ src: "https://m.media-amazon.com/images/I/714iYWKtY3L._AC_SY400_.jpg", alt: "Bajaj Pulsar Ns 125 Ug Motorcycle/Motorbike - Fiery Orange - Ex-Showroom" },
  { src: "https://m.media-amazon.com/images/I/81Bdg2E1LFL._AC_SY400_.jpg", alt: "KTM 250 Duke Bike Ebony Black(Matt) Booking for Ex-Showroom Price" }
];


// Split bikes into chunks (e.g. 4 per slide)
const chunkedBikes = computed(() => {
  const size = 4;
  const chunks = [];
  for (let i = 0; i < bikes.length; i += size) {
    chunks.push(bikes.slice(i, i + size));
  }
  return chunks;
});
</script>

<style scoped>
.carousel-control-prev-icon,
.carousel-control-next-icon {
  background-size: 100%, 100%;
}
</style>
