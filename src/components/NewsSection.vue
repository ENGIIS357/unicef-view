<template>
  <div class="bg-gray-100 py-12 px-12  " >
    <h1 class="text-3xl font-bold mb-8 text-center py-20  ">آخر الأخبار والقصص</h1>
    
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
      <!-- استخدام v-for لتصيير البطاقات ديناميكيًا -->
      <div v-for="(news, index) in newsItems" :key="index" 
           class="bg-white p-5 rounded-lg shadow-md hover:shadow-lg transition-shadow duration-300 hover:-translate-y-1 h-[400px]">
        <img :src="news.image" :alt="news.title" class="w-full h-48 object-cover rounded-lg mb-4">
        <h5 class="text-gray-600 font-medium mb-2">{{ news.date }}</h5>
        <h2 class="text-lg font-semibold">{{ news.title }}</h2>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'NewsSection',
  data() {
    return {
      newsItems: [
        {
          image: '/imag/B.jpeg',
          date: 'بيان صحفي 21 أيار / مايو 2025',
          title: 'بيان صحفي مشترك- منظمة الأمم المتحدة والأغذيه الزراعه برنامج الغذاء العالمي واليونسيف'
        },
        {
          image: '/imag/B3.jpeg',
          date: 'بيان صحفي 22 حزيران / يونيو 2025',
          title: 'بيان صحفي مشترك - منظمة الأمم المتحدة الأغذية والزراعة - برنامج الغذاء العالمي واليونيسف'
        },
        {
          image: '/imag/B2.jpeg',
          date: 'تحول مدرسة',
          title: 'من مكان مهمل الى مكان حيث يمكن الاحلام ان تصبح حقيقه'
        },
        {
          image: '/imag/B4.jpeg',
          date: 'بيان صحفي 21 أيار / مايو 2025',
          title: 'بيان صحفي مشترك- منظمة الأمم المتحدة والأغذيه الزراعه برنامج الغذاء العالمي واليونسيف'
        }
      ]
    }
  }
}
</script>