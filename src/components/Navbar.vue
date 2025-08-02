<template>
  <header class="fixed top-0 left-0 right-0  shadow-md z-50 h-24 justify-between bg-[#008bbf] text-white">
    <nav class="container mx-auto px-4 h-full flex justify-between items-center">
      <!-- الشعار -->
      <div class="flex items-center gap-10 ">
        <img src="/imag/log.png" alt="شعار الموقع" class="h-12 w-auto">
      </div>
      
     
      
      <!-- عناصر القائمة -->
      <ul class="hidden md:flex  items-center space-x-6 justify-between  ">
        <li><a href="index.html" class=" text-white-hover:text-black font-semibold text-lg transition-colors p-4">الرئيسية</a></li>
        <li><a href="#" class=  "    text-white hover:text-black font-semibold text-lg transition-colors p-4">من نحن</a></li>
        <li><a href="pages/stories.html" class="text-white hover:text-black font-semibold text-lg transition-colors p-4">قصص</a></li>
        <li><a href="pages/contactus.html" class="text-white hover:text-black font-semibold text-lg transition-colors p-4">اتصل بنا</a></li>
      </ul>
      
      <!-- عناصر التحكم -->
      <div class="flex items-center space-x-4  space-x-reverse">
        <!-- أيقونة البحث -->
        <div class="text-white text-xl cursor-pointer hover:text-gray-500 transition-colors">
          <i class="fas fa-search"></i>
        </div>
        
        <!-- زر التبرع -->
        <a href="#" class="bg-white text-[#1f2c81] px-4 py-2 rounded-full font-medium flex items-center gap-2 hover:bg-gray-100 transition-colors">
          <i class="fas fa-heart "></i>
          <span>تبرع</span>
        </a>
        
        <!-- زر الهامبرجر -->
        <div class="md:hidden flex flex-col justify-between w-8 h-6 cursor-pointer" @click="toggleMobileMenu">
          <div class="w-full h-1 bg-white rounded-full transition-all"></div>
          <div class="w-full h-1 bg-white rounded-full transition-all"></div>
          <div class="w-full h-1 bg-white rounded-full transition-all"></div>
        </div>
      </div>
    </nav>
    
    <!-- قائمة الهاتف المنزلقة -->
    <div :class="{'right-0': mobileMenuOpen, 'right-[-100%]': !mobileMenuOpen}" 
         class="md:hidden fixed top-24 w-72 h-screen bg-white shadow-lg p-8 transition-all duration-300 z-40">
      <ul class="space-y-6">
        <li><a href="index.html" class="text-gray-700 hover:text-blue-600 text-lg block">الرئيسية</a></li>
        <li><a href="#" class="text-gray-700 hover:text-blue-600 text-lg block">من نحن</a></li>
        <li><a href="pages/stories.html" class="text-gray-700 hover:text-blue-600 text-lg block">قصص</a></li>
        <li><a href="pages/contactus.html" class="text-gray-700 hover:text-blue-600 text-lg block">اتصل بنا</a></li>
      </ul>
      
      <a href="#" class="mt-8 bg-[#3ca0e7] text-white px-6 py-3 rounded-full font-medium flex items-center justify-center gap-2 hover:bg-[#4b4a4a] transition-colors">
        <i class="fas fa-heart"></i>
        تبرع الآن
      </a>
    </div>
  </header>
</template>

<script>
export default {
  name: 'Navbar',
  data() {
    return {
      mobileMenuOpen: false
    }
  },
  methods: {
    toggleMobileMenu() {
      this.mobileMenuOpen = !this.mobileMenuOpen
    }
  }
}
</script>