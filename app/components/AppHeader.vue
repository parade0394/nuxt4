<template>
  <header class="fixed top-0 left-0 right-0 z-50">
    <div class="max-w-7xl mx-auto px-6 py-4">
      <div class="flex items-center justify-between">
        <!-- Left: Logo -->
        <div class="flex items-center">
          <img src="/assets/img/logo_header.svg" alt="LARK AI" class="h-8 w-auto" />
        </div>
        
        <!-- Center: Navigation Links -->
        <nav class="hidden md:flex bg-white/80 backdrop-blur-md rounded-full px-8 py-3 shadow-lg border border-gray-200/50">
          <div class="flex items-center space-x-6">
            <a 
              v-for="item in navItems" 
              :key="item.id"
              :href="`#${item.id}`"
              class="text-gray-700 hover:text-primary-500 transition-colors duration-200 font-medium"
              @click="scrollToSection(item.id)"
            >
              {{ item.label }}
            </a>
          </div>
        </nav>
        
        <!-- Right: CTA Button -->
        <div class="flex items-center">
          <UButton 
            color="primary" 
            variant="solid" 
            size="md"
            class="hidden md:inline-flex"
          >
            Get Started
          </UButton>
          
          <!-- Mobile Menu Button -->
          <UButton 
            color="gray" 
            variant="ghost" 
            size="sm"
            class="md:hidden"
            @click="toggleMobileMenu"
          >
            <Icon name="lucide:menu" class="w-5 h-5" />
          </UButton>
        </div>
      </div>
    </div>
    
    <!-- Mobile Menu -->
    <div 
      v-if="isMobileMenuOpen"
      class="md:hidden bg-white/95 backdrop-blur-md border-t border-gray-200/50 px-6 py-4"
    >
      <div class="flex flex-col space-y-4">
        <a 
          v-for="item in navItems" 
          :key="item.id"
          :href="`#${item.id}`"
          class="text-gray-700 hover:text-primary-500 transition-colors duration-200 font-medium"
          @click="scrollToSection(item.id); toggleMobileMenu()"
        >
          {{ item.label }}
        </a>
        <UButton 
          color="primary" 
          variant="solid" 
          size="md"
          class="w-full"
        >
          Get Started
        </UButton>
      </div>
    </div>
  </header>
</template>

<script setup>
const isMobileMenuOpen = ref(false);

const navItems = [
  { id: "home", label: "Home" },
  { id: "features", label: "Features" },
  { id: "business", label: "Business" },
  { id: "contact", label: "Contact" },
];

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value;
};

const scrollToSection = (sectionId) => {
  const element = document.getElementById(sectionId);
  if (element) {
    element.scrollIntoView({ behavior: "smooth" });
  }
};
</script>
