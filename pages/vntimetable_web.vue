<template>
  <div>
    <PageSlidesBanner :data="data_banner" />
    <PageBreadcrumb :data="data_breadcrumb" />

    <section class="container mx-auto px-4 py-12 flex flex-col items-center text-center gap-4">
      <Icon name="mdi:progress-wrench" class="text-5xl text-blue-600" />
      <h1 class="text-2xl md:text-3xl font-bold text-blue-800">VnTimeTable (Web Version)</h1>
      <p class="max-w-2xl text-gray-600">Phiên bản web hiện đang trong giai đoạn hoàn thiện và chưa phát hành chính thức. Nếu bạn quan tâm, vui lòng để lại thông tin hoặc liên hệ với chúng tôi để nhận cập nhật sớm nhất.</p>
      <div class="flex flex-wrap items-center justify-center gap-3 mt-2">
        <NuxtLink to="/LienHe" class="px-4 py-2 rounded-md bg-blue-600 text-white hover:bg-blue-700 transition"> Liên hệ nhận thông tin </NuxtLink>
        <NuxtLink to="/" class="px-4 py-2 rounded-md border border-gray-300 hover:bg-gray-50 transition"> Quay về trang chủ </NuxtLink>
      </div>
      <p class="text-xs text-gray-500 mt-6">Bản thử nghiệm nội bộ đang được triển khai.</p>
    </section>
  </div>
</template>

<script setup>
const data_banner = ref({
  slides: [
    {
      img: "https://image.nguyenanh-est.com/website/1746671187665_banner1NA.png",
      alt: "VnTimeTable Web",
      url: "#",
    },
  ],
});

const data_breadcrumb = ref([
  { url: "/", label: "Trang chủ" },
  { url: "/sanpham", label: "Sản phẩm" },
  { url: "/vntimetable", label: "VnTimeTable (Web)" },
]);

useHead({ title: "VnTimeTable (Web) — Coming soon" });
</script>

<style>
html,
body {
  max-width: 100%;
  overflow-x: hidden;
}
</style>
