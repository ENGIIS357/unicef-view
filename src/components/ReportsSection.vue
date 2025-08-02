<template>
  <div class="bg-gray-100 py-12   ">
    <div class="container mx-auto px-4">
      <h1 class="text-3xl font-bold mb-8 text-center py-12">التقارير والمنشورات</h1>
      
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
        <div v-for="(report, index) in reports" :key="index" 
             class="bg-white p-5 rounded-lg shadow-md hover:shadow-lg transition-shadow duration-300 hover:-translate-y-1 h-[400px]">
          <img :src="report.image" :alt="report.title" class="w-full h-48 object-cover rounded-lg mb-4">
          <h2 class="text-lg font-semibold">{{ report.title }}</h2>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ReportsSection',
  data() {
    return {
      reports: [
        {
          image: '/imag/A1.jpeg',
          title: 'فريق تمكين- الخظه الوطنية لتمكين وتنمية الشباب في البمن'
        },
        {
          image: '/imag/A2.jpeg',
          title: 'تحليل الفقر متعددالابعاد لدى الاسر-اليمن'
        },
        {
          image: '/imag/A3.jpeg',
          title: 'ازمة التغذيه في اليمن'
        },
        {
          image: '/imag/A4.jpeg',
          title: 'جدوى استخدام طاقه الرياح لإمدادات المياه في اليمن'
        }
      ]
    }
  }
}
</script>