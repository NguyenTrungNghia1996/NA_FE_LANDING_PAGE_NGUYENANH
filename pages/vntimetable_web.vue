<template>
  <div>
    <PageSlidesBanner :data="data_banner" />
    <PageBreadcrumb :data="data_breadcrumb" />

    <!-- Intro Section -->
    <section class="container mx-auto px-3 sm:px-4 py-8 sm:py-10">
      <div class="text-center mb-6 sm:mb-8">
        <h1 class="text-2xl sm:text-3xl md:text-4xl font-extrabold tracking-tight text-[#0b2c5a]">Giới thiệu</h1>
        <div class="mt-3 h-1.5 w-20 sm:w-24 mx-auto bg-gradient-to-r from-[#0b2c5a] to-blue-500 rounded-full"></div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 md:gap-8 items-start">
        <!-- Left: Image -->
        <SlideWrapper_2D class="w-full">
          <div class="relative w-full max-w-[520px] mx-auto overflow-hidden rounded-2xl bg-white shadow-sm ring-1 ring-slate-200">
            <NuxtImg placeholder="/placeholder.png" src="https://image.nguyenanh-est.com/website/Picture1_new.png" alt="NATimeTable - Phần mềm xếp thời khóa biểu" class="w-full h-full object-cover" sizes="sm:100vw md:50vw lg:700px" loading="lazy" />
          </div>
        </SlideWrapper_2D>

        <!-- Right: Content -->
        <SlideWrapper_2D reverse class="w-full">
          <div class="text-gray-700 leading-7 text-base sm:text-lg max-w-2xl">
            <p class="mb-4">Trong nhiều năm qua, VnTimeTable 4.0 đã trở thành công cụ quen thuộc của hàng trăm trường phổ thông, hỗ trợ tự động hóa một trong những nghiệp vụ phức tạp nhất: xếp thời khóa biểu. Tuy nhiên, trong bối cảnh công nghệ thay đổi, yêu cầu quản lý giáo dục ngày càng cao, phiên bản cài đặt truyền thống đã bộc lộ nhiều hạn chế: khó triển khai đồng bộ, mất thời gian bảo trì, bất tiện khi chia sẻ dữ liệu.</p>
            <p>Chính vì vậy, chúng tôi phát triển NATimeTable – phiên bản trực tuyến hoàn toàn của phần mềm xếp thời khóa biểu. Đây không chỉ là sự kế thừa mà còn là sự nâng cấp, mang đến cho nhà trường công cụ quản lý linh hoạt hơn, hiện đại hơn và phù hợp hơn với xu hướng số hóa giáo dục.</p>
          </div>
        </SlideWrapper_2D>
      </div>
    </section>

    <!-- Benefits Section -->
    <section class="container mx-auto px-3 sm:px-4 pb-10 sm:pb-14">
      <div class="text-center max-w-4xl mx-auto">
        <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold tracking-tight text-[#0b2c5a] leading-snug">
          Lợi ích của việc sử dụng bản web mới
          <br class="hidden sm:block" />
          so với bản cài đặt cũ
        </h2>
        <p class="mt-4 text-gray-600">Nếu như VnTimeTable 4.0 là phần mềm cài đặt trên máy tính, đòi hỏi cập nhật thủ công và chia sẻ dữ liệu qua file, thì NATimeTable đã thay đổi hoàn toàn cách tiếp cận:</p>
      </div>

      <div class="mt-8 sm:mt-10 flex flex-col gap-6 sm:gap-7">
        <SlideWrapper_2D v-for="(item, index) in benefits" :key="item.id" :reverse="index % 2 === 1" class="relative">
          <!-- pill -->
          <div :class="['relative rounded-[2.5rem] border-[3px] overflow-hidden shadow-sm', index % 2 === 1 ? 'bg-[#0b2c5a] text-white border-[#0b2c5a] pr-24 pl-7' : 'bg-white text-[#0b2c5a] border-[#0b2c5a] pl-24 pr-7']">
            <p class="py-5 sm:py-6 text-base sm:text-lg leading-relaxed">
              {{ item.text }}
            </p>
          </div>

          <!-- index bubble -->
          <div :class="['absolute top-1/2 -translate-y-1/2 w-14 h-14 sm:w-16 sm:h-16 rounded-full flex items-center justify-center font-bold text-lg sm:text-xl shadow-md', index % 2 === 1 ? 'right-[-12px] bg-white text-[#0b2c5a] border-[3px] border-[#0b2c5a]' : 'left-[-12px] bg-[#0b2c5a] text-white border-[3px] border-white']">
            {{ item.id }}
          </div>
        </SlideWrapper_2D>
      </div>
    </section>

    <!-- Key Features (placeholders) -->
    <section class="container mx-auto px-3 sm:px-4 pb-12 sm:pb-16">
      <div class="text-center mb-8 sm:mb-10">
        <h2 class="text-2xl sm:text-3xl md:text-4xl font-extrabold tracking-tight text-[#0b2c5a]">Các tính năng nổi bật của NATimeTable</h2>
        <div class="mt-3 h-1.5 w-20 sm:w-24 mx-auto bg-gradient-to-r from-[#0b2c5a] to-blue-500 rounded-full"></div>
      </div>

      <div class="flex flex-col">
        <div v-for="(f, index) in features_highlight" :key="index" class="grid grid-cols-1 lg:grid-cols-2 gap-6 md:gap-5 items-center mb-10 sm:mb-14">
          <!-- Image (placeholder) -->
          <SlideWrapper_2D :reverse="index % 2 === 1" :once="true" class="order-1" :class="index % 2 === 1 ? 'lg:order-2' : 'lg:order-1'">
            <div v-if="f.image" class="relative w-full max-w-[420px] mx-auto overflow-hidden rounded-2xl bg-white shadow-sm ring-1 ring-slate-200">
              <NuxtImg :src="f.image" :alt="f.alt || 'Feature image'" class="w-full h-full object-cover" sizes="sm:100vw md:50vw lg:560px" loading="lazy" />
            </div>
            <div v-else class="w-full max-w-[420px] mx-auto aspect-[4/3] rounded-2xl border-2 border-dashed border-gray-300 bg-gray-50 flex items-center justify-center text-gray-400">Hình ảnh</div>
          </SlideWrapper_2D>

          <!-- Text -->
          <SlideWrapper_2D :reverse="index % 2 === 0" :once="true" class="order-2" :class="index % 2 === 1 ? 'lg:order-1' : 'lg:order-2'">
            <div class="bg-white rounded-2xl shadow-sm ring-1 ring-slate-200 p-5 sm:p-6">
              <ul class="list-disc pl-5 text-gray-700 leading-7 text-base sm:text-lg">
                <li>{{ f.text }}</li>
              </ul>
            </div>
          </SlideWrapper_2D>
        </div>
      </div>
    </section>

    <!-- Reasons Section -->
    <section class="container mx-auto px-3 sm:px-4 pb-12 sm:pb-16">
      <div class="text-center mb-8 sm:mb-10">
        <h2 class="text-2xl sm:text-3xl md:text-4xl font-extrabold tracking-tight text-[#0b2c5a]">
          Vì sao nhà trường nên sử dụng
          <br class="hidden sm:block" />
          phần mềm xếp thời khoa biểu phiên bản web?
        </h2>
        <div class="mt-3 h-1.5 w-20 sm:w-24 mx-auto bg-gradient-to-r from-[#0b2c5a] to-blue-500 rounded-full"></div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 md:gap-5 items-start">
        <!-- Left image -->
        <SlideWrapper_2D class="w-full">
          <div v-if="reasonData.image" class="relative w-full max-h-[400px] mx-auto overflow-hidden rounded-2xl bg-white shadow-sm ring-1 ring-slate-200">
            <NuxtImg :src="reasonData.image" :alt="reasonData.alt || 'Lý do sử dụng bản web'" class="w-full h-full object-cover" sizes="sm:100vw md:50vw lg:640px" loading="lazy" />
          </div>
          <div v-else class="w-full max-w-[520px] mx-auto aspect-[16/9] rounded-2xl border-2 border-dashed border-gray-300 bg-gray-50 flex items-center justify-center text-gray-400">Hình ảnh</div>
        </SlideWrapper_2D>

        <!-- Right bullets -->
        <SlideWrapper_2D reverse class="text-gray-700 leading-7 text-base sm:text-lg">
          <ul class="list-disc pl-6 space-y-3 max-w-2xl">
            <li>Chủ động & Linh hoạt hơn: Không bị gò bó bởi thiết bị cài đặt phần mềm, tất cả đều quản lý trên trình duyệt.</li>
            <li>Giảm gánh nặng kỹ thuật: Không còn lo lỗi phần mềm, không tốn công bảo trì và nâng cấp trên từng máy.</li>
            <li>Hiện đại hóa quản lý giáo dục: Đáp ứng xu hướng số hóa, phù hợp với yêu cầu của Bộ Giáo dục & Đào tạo trong việc ứng dụng CNTT.</li>
            <li>
              Mang lại lợi ích cho mọi bên:
              <ul class="list-[circle] pl-5 mt-2 space-y-2">
                <li>Nhà trường: Quản lý tập trung, dễ theo dõi và ra quyết định kịp thời.</li>
                <li>Giáo viên: Lịch dạy hợp lý, không trùng tiết, có thể khai báo lịch nghỉ dễ dàng.</li>
                <li>Học sinh & Phụ huynh: Thời khóa biểu khoa học, bố cục rõ ràng, dễ theo dõi và chủ động sắp xếp sinh hoạt.</li>
              </ul>
            </li>
          </ul>
        </SlideWrapper_2D>
      </div>
    </section>
  </div>
</template>

<script setup>
const data_banner = ref({
  slides: [
    {
      img: "https://image.nguyenanh-est.com/website/1746671187665_banner1NA.png",
      alt: "NATimeTable",
      url: "#",
    },
  ],
});

const data_breadcrumb = ref([
  { url: "/", label: "Trang chủ" },
  { url: "/sanpham", label: "Sản phẩm" },
  { url: "/vntimetable", label: "NATimeTable" },
]);

// Benefits content for the web version
const benefits = ref([
  {
    id: "01",
    text: "Không cần cài đặt → Chỉ cần một trình duyệt web, truy cập dễ dàng mọi nơi khi kết nối internet.",
  },
  {
    id: "02",
    text: "Dữ liệu tập trung, đồng bộ theo thời gian thực → Tất cả thay đổi đều được cập nhật ngay lập tức đến toàn bộ hệ thống.",
  },
  {
    id: "03",
    text: "Quản lý linh hoạt từ xa → Dù ở trường, ở nhà hay khi đi công tác, Ban giám hiệu và giáo viên đều có thể truy cập và điều chỉnh lịch học.",
  },
  {
    id: "04",
    text: "Giao diện hiện đại, thân thiện → Kéo – thả trực quan, màu sắc rõ ràng, thao tác nhanh chóng.",
  },
  {
    id: "05",
    text: "Bảo mật và an toàn dữ liệu → Không còn nỗi lo mất dữ liệu khi máy tính gặp sự cố.",
  },
]);

// Key features (images left/right with placeholders)
const features_highlight = ref([
  {
    text: "Tiết kiệm thời gian gấp nhiều lần: Hệ thống tự động xử lý hàng loạt ràng buộc phức tạp (tránh trùng tiết, phòng học chuyên môn, lịch nghỉ của giáo viên…) trong vài phút, thay vì hàng tuần như cách thủ công.",
    image: "https://image.nguyenanh-est.com/website/Picture2.png",
  },
  {
    text: "Truy cập mọi lúc, mọi nơi: Giáo viên và cán bộ quản lý có thể theo dõi, chỉnh sửa lịch ngay cả khi không ở trường.",
    image: "https://image.nguyenanh-est.com/website/Picture3.jpg",
  },
  {
    text: "Đồng bộ và hiệu quả: Mọi thay đổi được cập nhật tức thì, tránh nhầm lẫn, thông tin luôn rõ ràng và chính xác.",
    image: "https://image.nguyenanh-est.com/website/Picture4.jpg",
  },
  {
    text: "Giao diện thân thiện: Hỗ trợ kéo – thả, dễ thao tác cho cả người ít kinh nghiệm công nghệ.",
    image: "https://image.nguyenanh-est.com/website/Picture5.jpg",
  },
  {
    text: "Tối ưu quản lý tổng thể: Cung cấp thời khóa biểu theo nhiều đối tượng (lớp, môn học, giáo viên, phòng học...) để ban giám hiệu dễ dàng ra quyết định.",
    image: "https://image.nguyenanh-est.com/website/Picture6.jpg",
  },
]);

const reasonData = ref({
  image: "https://image.nguyenanh-est.com/website/Picture7.png",
  alt: "Lý do sử dụng bản web",
});
</script>
