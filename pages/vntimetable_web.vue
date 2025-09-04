<template>
  <div>
    <PageSlidesBanner :data="data_banner" />
    <PageBreadcrumb :data="data_breadcrumb" />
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
