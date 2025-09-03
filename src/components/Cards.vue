<template>
  <div>

 
        <div class="row m-3 gap-4">
      
      <Card
      v-for="(card, index) in cards"
      :key="index"
      :card="card"
      :index="index"
      class="col-3"
    />
      
    </div>
    <div>
      <CarouselComp class="m-3" />
    </div>
     </div>
        <!-- <CarouselComp class="m-3" /> -->
</template>

<script setup>

    import Card from './Card.vue';
    import CarouselComp from './CarouselComp.vue'

const cards = [
  {
    title: 'Revamp your home in style',
    img: [
      { src: new URL('../assets/card/card1_img1.jpg', import.meta.url).href, alt: 'Image 1', title: 'Cushion covers, bedsheets & more' },
      { src: new URL('../assets/card/card1_img2.jpg', import.meta.url).href, alt: 'Image 2', title: 'Figurines, vases & more' },
      { src: new URL('../assets/card/card1_img3.jpg', import.meta.url).href, alt: 'Image 3', title: 'Home storage' },
      { src: new URL('../assets/card/card1_img4.jpg', import.meta.url).href, alt: 'Image 4', title: 'Lighting solutions' }
    ]
  },
  {
    title: 'Appliances for your home | Up to 55% off',
    img: [
      { src: new URL('../assets/card/card2_img1.jpg', import.meta.url).href, alt: 'Image 1', title: 'Air conditioners' },
      { src: new URL('../assets/card/card2_img2.jpg', import.meta.url).href, alt: 'Image 2', title: 'Refrigerators' },
      { src: new URL('../assets/card/card2_img3.jpg', import.meta.url).href, alt: 'Image 3', title: 'Microwaves' },
      { src: new URL('../assets/card/card2_img4.jpg', import.meta.url).href, alt: 'Image 4', title: 'Washing machines' }
    ]
  },
  {
    title: 'Starting ₹149 | Headphones',
    img: [
      { src: new URL('../assets/card/card3_img1.jpg', import.meta.url).href, alt: 'Image 1', title: 'Starting ₹249 | boAt' },
      { src: new URL('../assets/card/card3_img2.jpg', import.meta.url).href, alt: 'Image 2', title: 'Starting ₹349 | Boult' },
      { src: new URL('../assets/card/card3_img3.jpg', import.meta.url).href, alt: 'Image 3', title: 'Starting ₹649 | Noise' },
      { src: new URL('../assets/card/card3_img4.jpg', import.meta.url).href, alt: 'Image 4', title: 'Starting ₹149 | Zebronics' }
    ]
  },
  {
    title:'Sign in for your best experience',
    btn:'Sign in securely'
  },
  {
    title: 'Under ₹499 | Deals on home improvement essentials',
    img: [
      { src: new URL('../assets/card/card5_img1.jpg', import.meta.url).href, alt: 'Image 1', title: 'Under ₹199 | Cleaning supplies' },
      { src: new URL('../assets/card/card5_img2.jpg', import.meta.url).href, alt: 'Image 2', title: 'Under ₹399 | Bathroom accessories' },
      { src: new URL('../assets/card/card5_img3.jpg', import.meta.url).href, alt: 'Image 3', title: 'Under ₹499 | Home tools' },
      { src: new URL('../assets/card/card5_img4.jpg', import.meta.url).href, alt: 'Image 4', title: 'Under ₹299 | Wallpapers' }
    ]
  },
  {
    title: 'Automotive essentials | Up to 60% off',
    img: [
      { src: new URL('../assets/card/card6_img1.jpg', import.meta.url).href, alt: 'Image 1', title: 'Cleaning accessories' },
      { src: new URL('../assets/card/card6_img2.jpg', import.meta.url).href, alt: 'Image 2', title: 'Tyre & rim care' },
      { src: new URL('../assets/card/card6_img3.jpg', import.meta.url).href, alt: 'Image 3', title: 'Helmets' },
      { src: new URL('../assets/card/card6_img4.jpg', import.meta.url).href, alt: 'Image 4', title: 'Vacuum cleaner' }
    ]
  },
  {
    title: 'Get your desired TV screen size | Starting ₹6,999',
    img: [
      { src: new URL('../assets/card/card7_img1.jpg', import.meta.url).href, alt: 'Image 1', title: 'Budget TVs | Save extra with No Cost EMI' },
      { src: new URL('../assets/card/card7_img2.jpg', import.meta.url).href, alt: 'Image 2', title: '4K TVs | Up to 24 months No Cost EMI' },
      { src: new URL('../assets/card/card7_img3.jpg', import.meta.url).href, alt: 'Image 3', title: 'Big Screens | Free installation' },
      { src: new URL('../assets/card/card7_img4.jpg', import.meta.url).href, alt: 'Image 4', title: 'Ultra Premium TVs | Up to 50% off' }
    ]
  },
  {
    title: 'Starting ₹199 | Amazon Brands & more',
    img: [
      { src: new URL('../assets/card/card8_img1.jpg', import.meta.url).href, alt: 'Image 1', title: 'Starting ₹199 | Bedsheets' },
      { src: new URL('../assets/card/card8_img2.jpg', import.meta.url).href, alt: 'Image 2', title: 'Starting ₹199 | Curtains' },
      { src: new URL('../assets/card/card8_img3.jpg', import.meta.url).href, alt: 'Image 3', title: 'Minimum 40% off | Ironing board & more' },
      { src: new URL('../assets/card/card8_img4.jpg', import.meta.url).href, alt: 'Image 4', title: 'Up to 60% off | Home decor' }
    ]
  }
]


// console.log(cards)





</script>