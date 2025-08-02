<template>
  <footer class="bg-[#008bbf] text-white pt-10 pb-5   ">
    <div class="container mx-auto px-4 ">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8 ">
        <!-- القسم 1 -->
        <div>
          <h3 class="text-xl font-bold mb-4 border-r-4 border-white pr-3">الروابط السريعه</h3>
          <ul class="space-y-3">
            <li><a href="index.html" class="text-gray-100 hover:text-white transition-colors text-lg"> الرئيسية</a></li>
            <li><a href="#" class="text-gray-100 hover:text-white transition-colors text-lg"> من نحن</a></li>
            <li><a href="pages/stories.html" class="text-gray-100 hover:text-white transition-colors text-lg"> قصص</a></li>
          </ul>
        </div>
        
        <!-- القسم 2 -->
        <div>
          <h3 class="text-xl font-bold mb-4 border-r-4 border-white pr-3">عن اليونسيف</h3>
          <ul class="space-y-3">
            <li><a href="#" class="text-gray-100 hover:text-white transition-colors text-lg"> اين نعمل </a></li>
            <li><a href="#" class="text-gray-100 hover:text-white transition-colors text-lg"> التوطيف</a></li>
            <li><a href="#" class="text-gray-100 hover:text-white transition-colors text-lg"> شركاؤنا</a></li>
          </ul>
        </div>
        
        <!-- القسم 3 -->
        <div>
          <h3 class="text-xl font-bold mb-4 border-r-4 border-white pr-3">المركز الإعلامي</h3>
          <ul class="space-y-3">
            <li><a href="#" class="text-gray-100 hover:text-white transition-colors text-lg"> المجالات التركيز</a></li>
            <li><a href="#" class="text-gray-100 hover:text-white transition-colors text-lg"> البحاث والتقارير</a></li>
            <li><a href="#" class="text-gray-100 hover:text-white transition-colors text-lg"> اتخاذ إجراء</a></li>
          </ul>
        </div>
        
        <!-- القسم 4 -->
        <div>
          <h3 class="text-xl font-bold mb-4 border-r-4 border-white pr-3">تواصل معنا</h3>
          <div class="flex space-x-4 mb-6">
            <a v-for="(social, index) in socialLinks" :key="index" 
               :href="social.url" class="text-gray-100 hover:text-white text-2xl">
              <i :class="social.icon"></i>
            </a>
          </div>
          <ul class="space-y-3">
            <li><a href="#" class="text-gray-100 hover:text-white transition-colors text-lg"> اتصل بنا </a></li>
          </ul>
        </div>
      </div>
      
      <!-- حقوق النشر -->
      <div class="border-t border-gray-300 mt-8 pt-6 text-center text-gray-200">
        <p>تسعى اليونسيف جاهدة إالى إعمال حقوق كل طفل وحماية من الأذى وكل اشكال التميز كي ينمو معافى ويتعلم فيحقق إمكاناته</p>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'Footer',
  data() {
    return {
      socialLinks: [
        { url: 'https://www.youtube.com/user/UNICEFYemen', icon: 'fab fa-youtube' },
        { url: 'https://www.instagram.com/unicef_yemen/', icon: 'fab fa-instagram' },
        { url: 'https://www.facebook.com/unicefyemen/', icon: 'fab fa-facebook' }
      ]
    }
  }
}
</script>