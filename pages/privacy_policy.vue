<template>
  <div class="bg-white">
    <PageSlidesBanner />
    <PageBreadcrumb :data="dataBreadcrumb" />

    <main class="container mx-auto px-4 pb-10">
      <section class="flex flex-col items-center pb-7">
        <h1 class="text-center font-roboto text-2xl font-medium uppercase leading-[42px] text-[#212529] md:text-3xl">
          Chính sách quyền riêng tư
        </h1>
        <div class="mt-4 h-[3px] w-[100px] bg-[#212529]"></div>
        <p class="mt-5 max-w-3xl text-center font-roboto text-sm leading-7 text-gray-600 md:text-base">
          Chính sách này mô tả cách ứng dụng Chấm công Nguyên Anh thu thập, sử dụng,
          lưu trữ và bảo vệ dữ liệu người dùng trong quá trình sử dụng ứng dụng.
        </p>
      </section>

      <section class="grid grid-cols-1 gap-4 md:grid-cols-3">
        <div
          v-for="item in policyHighlights"
          :key="item.label"
          class="flex items-start gap-3 rounded-lg border border-gray-200 bg-white p-4 transition-all duration-300 hover:-translate-y-1 hover:border-blue-300 hover:bg-blue-50 hover:shadow-md"
        >
          <div class="flex h-10 w-10 flex-shrink-0 items-center justify-center rounded-lg bg-blue-100 text-blue-600">
            <Icon :name="item.icon" size="22" />
          </div>
          <div>
            <p class="font-roboto text-sm font-semibold text-gray-800">{{ item.label }}</p>
            <p class="mt-1 font-roboto text-sm leading-6 text-gray-600">{{ item.value }}</p>
          </div>
        </div>
      </section>

      <section class="mt-8 grid grid-cols-1 gap-6 lg:grid-cols-[280px_1fr]">
        <aside class="hidden lg:block">
          <nav class="sticky top-24 rounded-lg border border-gray-200 bg-white p-4 shadow-sm">
            <p class="mb-3 font-roboto text-sm font-bold uppercase text-gray-800">
              Nội dung chính
            </p>
            <ol class="space-y-1">
              <li v-for="section in policySections" :key="section.id">
                <a
                  :href="`#${section.id}`"
                  class="block rounded-md px-3 py-2 font-roboto text-sm text-gray-600 transition-colors hover:bg-blue-50 hover:text-blue-600"
                >
                  {{ section.shortTitle }}
                </a>
              </li>
            </ol>
          </nav>
        </aside>

        <article class="rounded-lg border border-gray-200 bg-white shadow-sm">
          <section
            v-for="section in policySections"
            :id="section.id"
            :key="section.id"
            class="scroll-mt-24 border-b border-gray-200 px-5 py-6 last:border-b-0 md:px-8"
          >
            <div class="mb-4 flex items-start gap-3">
              <span class="mt-1 flex h-8 w-8 flex-shrink-0 items-center justify-center rounded-lg bg-blue-100 font-roboto text-sm font-bold text-blue-700">
                {{ section.number }}
              </span>
              <h2 class="font-roboto text-xl font-bold leading-8 text-blue-800">
                {{ section.title }}
              </h2>
            </div>

            <div class="policy-content font-roboto text-sm leading-7 text-gray-700 md:text-base">
              <template v-for="(block, blockIndex) in section.blocks" :key="blockIndex">
                <p v-if="block.type === 'paragraph'">{{ block.text }}</p>

                <ul v-else-if="block.type === 'list'">
                  <li v-for="item in block.items" :key="item">{{ item }}</li>
                </ul>

                <div
                  v-else-if="block.type === 'callout'"
                  class="my-4 rounded-lg border-l-4 px-4 py-3"
                  :class="block.variant === 'success'
                    ? 'border-emerald-500 bg-emerald-50 text-emerald-900'
                    : 'border-blue-600 bg-blue-50 text-blue-900'"
                >
                  {{ block.text }}
                </div>

                <ul v-else-if="block.type === 'contact'" class="contact-list">
                  <li>
                    <strong>Đơn vị quản lý:</strong>
                    Công ty Nguyên Anh
                  </li>
                  <li>
                    <strong>Email hỗ trợ:</strong>
                    <a href="mailto:info.nguyenanhest@gmail.com">info.nguyenanhest@gmail.com</a>
                  </li>
                  <li>
                    <strong>Website:</strong>
                    <a href="https://nguyenanh-est.com" target="_blank" rel="noopener noreferrer">
                      https://nguyenanh-est.com
                    </a>
                  </li>
                </ul>
              </template>
            </div>
          </section>
        </article>
      </section>
    </main>
  </div>
</template>

<script setup>
useHead({
  title: "Chính sách quyền riêng tư - Chấm công Nguyên Anh",
  meta: [
    {
      name: "description",
      content: "Chính sách quyền riêng tư của ứng dụng Chấm công Nguyên Anh.",
    },
  ],
});

const dataBreadcrumb = ref([
  {
    url: "/",
    label: "Trang chủ",
  },
  {
    url: "/privacy_policy",
    label: "Chính sách quyền riêng tư",
  },
]);

const policyHighlights = [
  {
    icon: "mdi:cellphone-check",
    label: "Ứng dụng",
    value: "Chấm công Nguyên Anh",
  },
  {
    icon: "mdi:calendar-check-outline",
    label: "Ngày cập nhật",
    value: "26/05/2026",
  },
  {
    icon: "mdi:shield-lock-outline",
    label: "Phạm vi",
    value: "Quản lý chấm công nội bộ và bảo vệ dữ liệu nhân viên",
  },
];

const policySections = [
  {
    id: "gioi-thieu",
    number: "01",
    title: "Giới thiệu",
    shortTitle: "Giới thiệu",
    blocks: [
      { type: "paragraph", text: "Chính sách quyền riêng tư này mô tả cách ứng dụng Chấm công Nguyên Anh thu thập, sử dụng, lưu trữ và bảo vệ dữ liệu người dùng trong quá trình sử dụng ứng dụng." },
      { type: "paragraph", text: "Bằng việc sử dụng ứng dụng, người dùng đồng ý với việc xử lý dữ liệu theo nội dung được mô tả trong chính sách này." },
    ],
  },
  {
    id: "muc-dich",
    number: "02",
    title: "Mục đích của ứng dụng",
    shortTitle: "Mục đích ứng dụng",
    blocks: [
      { type: "paragraph", text: "Ứng dụng Chấm công Nguyên Anh được sử dụng cho mục đích quản lý chấm công nội bộ của doanh nghiệp. Ứng dụng hỗ trợ nhân viên đăng nhập, thực hiện chấm công vào/ra, kiểm tra địa điểm làm việc được phân công và xem lịch sử chấm công." },
    ],
  },
  {
    id: "du-lieu-thu-thap",
    number: "03",
    title: "Dữ liệu chúng tôi thu thập",
    shortTitle: "Dữ liệu thu thập",
    blocks: [
      { type: "paragraph", text: "Ứng dụng có thể thu thập và xử lý các loại dữ liệu sau:" },
      {
        type: "list",
        items: [
          "Thông tin tài khoản nhân viên như mã nhân viên, tên nhân viên và thông tin đăng nhập.",
          "Dữ liệu chấm công như thời gian check-in, thời gian check-out và trạng thái chấm công.",
          "Dữ liệu vị trí của thiết bị tại thời điểm người dùng thực hiện chấm công hoặc sử dụng tính năng kiểm tra địa điểm làm việc.",
          "Thông tin thiết bị cơ bản nếu cần thiết cho việc vận hành, bảo mật và ghi nhận phiên đăng nhập.",
        ],
      },
    ],
  },
  {
    id: "su-dung-du-lieu",
    number: "04",
    title: "Cách chúng tôi sử dụng dữ liệu",
    shortTitle: "Sử dụng dữ liệu",
    blocks: [
      { type: "paragraph", text: "Dữ liệu được sử dụng cho các mục đích sau:" },
      {
        type: "list",
        items: [
          "Xác thực người dùng khi đăng nhập ứng dụng.",
          "Ghi nhận thời gian chấm công vào/ra của nhân viên.",
          "Xác minh nhân viên có đang ở đúng địa điểm làm việc được phân công hay không.",
          "Hiển thị lịch sử chấm công cho người dùng.",
          "Hỗ trợ quản trị, kiểm tra và đối soát dữ liệu chấm công nội bộ.",
          "Phát hiện và hạn chế các trường hợp chấm công không hợp lệ.",
        ],
      },
    ],
  },
  {
    id: "vi-tri",
    number: "05",
    title: "Quyền truy cập vị trí",
    shortTitle: "Quyền vị trí",
    blocks: [
      { type: "paragraph", text: "Ứng dụng sử dụng quyền truy cập vị trí để xác minh địa điểm chấm công của nhân viên. Vị trí của thiết bị được dùng để so sánh với địa điểm làm việc đã được phân công trong hệ thống. Việc này giúp đảm bảo dữ liệu chấm công chính xác và hạn chế chấm công sai vị trí." },
      { type: "callout", variant: "success", text: "Ứng dụng chỉ truy cập vị trí khi người dùng đang sử dụng ứng dụng hoặc thực hiện thao tác chấm công. Ứng dụng không truy cập vị trí khi người dùng đã đóng ứng dụng hoặc không sử dụng ứng dụng." },
      { type: "paragraph", text: "Ứng dụng không sử dụng dữ liệu vị trí cho mục đích quảng cáo và không bán dữ liệu vị trí cho bên thứ ba. Người dùng có thể thay đổi hoặc thu hồi quyền truy cập vị trí trong phần cài đặt của thiết bị bất cứ lúc nào." },
    ],
  },
  {
    id: "chia-se-du-lieu",
    number: "06",
    title: "Chia sẻ dữ liệu",
    shortTitle: "Chia sẻ dữ liệu",
    blocks: [
      { type: "paragraph", text: "Chúng tôi không bán, cho thuê hoặc chia sẻ dữ liệu cá nhân của người dùng cho bên thứ ba vì mục đích quảng cáo." },
      { type: "paragraph", text: "Dữ liệu có thể được chia sẻ trong phạm vi nội bộ doanh nghiệp cho các bộ phận có thẩm quyền như nhân sự, quản trị hệ thống hoặc quản lý trực tiếp để phục vụ việc quản lý chấm công." },
      { type: "paragraph", text: "Dữ liệu cũng có thể được xử lý bởi các hệ thống máy chủ, dịch vụ lưu trữ hoặc nhà cung cấp kỹ thuật phục vụ việc vận hành ứng dụng, với mục đích duy trì và bảo mật hệ thống." },
    ],
  },
  {
    id: "bao-mat",
    number: "07",
    title: "Lưu trữ và bảo mật dữ liệu",
    shortTitle: "Lưu trữ bảo mật",
    blocks: [
      { type: "paragraph", text: "Dữ liệu người dùng được lưu trữ trên hệ thống máy chủ của doanh nghiệp hoặc nhà cung cấp dịch vụ được ủy quyền. Chúng tôi áp dụng các biện pháp bảo mật phù hợp để bảo vệ dữ liệu khỏi truy cập trái phép, mất mát, thay đổi hoặc sử dụng sai mục đích." },
    ],
  },
  {
    id: "thoi-gian-luu-tru",
    number: "08",
    title: "Thời gian lưu trữ dữ liệu",
    shortTitle: "Thời gian lưu trữ",
    blocks: [
      { type: "paragraph", text: "Dữ liệu chấm công và dữ liệu liên quan được lưu trữ trong thời gian cần thiết để phục vụ mục đích quản lý nhân sự, đối soát công, báo cáo nội bộ và tuân thủ quy định của doanh nghiệp." },
      { type: "paragraph", text: "Người dùng có thể liên hệ với bộ phận quản trị để yêu cầu kiểm tra, chỉnh sửa hoặc xoá dữ liệu theo chính sách nội bộ và quy định pháp luật hiện hành." },
    ],
  },
  {
    id: "quyen-nguoi-dung",
    number: "09",
    title: "Quyền của người dùng",
    shortTitle: "Quyền người dùng",
    blocks: [
      { type: "paragraph", text: "Người dùng có quyền:" },
      {
        type: "list",
        items: [
          "Yêu cầu xem thông tin cá nhân và dữ liệu chấm công liên quan đến tài khoản của mình.",
          "Yêu cầu chỉnh sửa dữ liệu nếu phát hiện thông tin không chính xác.",
          "Thu hồi quyền truy cập vị trí trong phần cài đặt của thiết bị.",
          "Liên hệ với bộ phận quản trị để được hỗ trợ về dữ liệu cá nhân.",
        ],
      },
      { type: "callout", variant: "info", text: "Nếu người dùng tắt quyền truy cập vị trí, một số tính năng như chấm công theo địa điểm có thể không hoạt động chính xác." },
    ],
  },
  {
    id: "tre-em",
    number: "10",
    title: "Trẻ em",
    shortTitle: "Trẻ em",
    blocks: [
      { type: "paragraph", text: "Ứng dụng Chấm công Nguyên Anh được thiết kế cho mục đích chấm công nội bộ của nhân viên doanh nghiệp. Ứng dụng không hướng đến trẻ em dưới 13 tuổi và không cố ý thu thập dữ liệu từ trẻ em dưới 13 tuổi." },
    ],
  },
  {
    id: "thay-doi-chinh-sach",
    number: "11",
    title: "Thay đổi chính sách",
    shortTitle: "Thay đổi chính sách",
    blocks: [
      { type: "paragraph", text: "Chúng tôi có thể cập nhật chính sách quyền riêng tư này khi có thay đổi về tính năng, quy trình xử lý dữ liệu hoặc yêu cầu pháp lý. Phiên bản mới nhất sẽ được công bố tại trang chính sách quyền riêng tư của ứng dụng." },
    ],
  },
  {
    id: "lien-he",
    number: "12",
    title: "Thông tin liên hệ",
    shortTitle: "Thông tin liên hệ",
    blocks: [
      { type: "paragraph", text: "Nếu có câu hỏi về chính sách quyền riêng tư hoặc cách ứng dụng xử lý dữ liệu người dùng, vui lòng liên hệ:" },
      { type: "contact" },
    ],
  },
];
</script>

<style scoped>
.policy-content p {
  margin: 10px 0;
}

.policy-content ul {
  margin: 10px 0 10px 22px;
  list-style: disc;
}

.policy-content li {
  margin: 8px 0;
}

.policy-content a {
  color: #0b4ba8;
  text-decoration: none;
}

.policy-content a:hover {
  text-decoration: underline;
}

.contact-list {
  word-break: break-word;
}
</style>
