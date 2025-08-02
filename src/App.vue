<template>
  <div class="bg-primary text-gray-800 font-tajawal" dir="rtl">
    <Navbar />
    <HeroImage />
    <NewsSection />
    <ReportsSection />
    <Footer />
  </div>
</template>

<script>
import Navbar from './components/Navbar.vue'
import HeroImage from './components/HeroImage.vue'
import NewsSection from './components/NewsSection.vue'
import ReportsSection from './components/ReportsSection.vue'
import Footer from './components/Footer.vue'

export default {
  name: 'App',
  components: {
    Navbar,
    HeroImage,
    NewsSection,
    ReportsSection,
    Footer
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700&display=swap');
.font-tajawal {
  font-family: 'Tajawal', sans-serif;
}
</style>