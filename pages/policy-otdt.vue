<template>
  <div class="bg-[#f6f8fb]">
    <PageSlidesBanner />
    <PageBreadcrumb :data="dataBreadcrumb" />

    <main class="container mx-auto px-4 pb-12">
      <section class="overflow-hidden rounded-lg border border-slate-200 bg-white shadow-sm">
        <div class="grid gap-0 lg:grid-cols-[1.15fr_0.85fr]">
          <div class="px-5 py-8 md:px-8 lg:px-10 lg:py-10">
            <p class="font-roboto text-sm font-bold uppercase tracking-[0.18em] text-[#0b63ce]">
              Chính sách quyền riêng tư
            </p>
            <h1 class="mt-3 font-roboto text-3xl font-bold uppercase leading-tight text-[#1f2937] md:text-4xl">
              Ứng dụng Ôn Thi Đấu Thầu
            </h1>
            <p class="mt-5 max-w-3xl font-roboto text-base leading-8 text-slate-600">
              Chính sách này mô tả cách ứng dụng Ôn Thi Đấu Thầu xử lý thông tin khi
              người dùng cài đặt và sử dụng ứng dụng. Bằng việc sử dụng ứng dụng,
              người dùng xác nhận đã đọc và đồng ý với các nội dung dưới đây.
            </p>

            <div class="mt-7 grid gap-3 sm:grid-cols-3">
              <div
                v-for="item in overviewItems"
                :key="item.label"
                class="rounded-lg border border-slate-200 bg-slate-50 p-4"
              >
                <Icon :name="item.icon" class="text-[#0b63ce]" size="26" />
                <p class="mt-3 font-roboto text-sm font-semibold text-slate-800">
                  {{ item.label }}
                </p>
                <p class="mt-1 font-roboto text-sm leading-6 text-slate-600">
                  {{ item.value }}
                </p>
              </div>
            </div>
          </div>

          <aside class="bg-[#10243f] px-5 py-8 text-white md:px-8 lg:px-10 lg:py-10">
            <p class="font-roboto text-sm font-semibold uppercase tracking-[0.18em] text-blue-200">
              Cam kết chính
            </p>
            <div class="mt-6 space-y-4">
              <div
                v-for="commitment in commitments"
                :key="commitment.title"
                class="flex gap-3"
              >
                <span class="mt-1 flex h-9 w-9 flex-shrink-0 items-center justify-center rounded-full bg-white/10 text-blue-100">
                  <Icon :name="commitment.icon" size="21" />
                </span>
                <div>
                  <p class="font-roboto text-base font-semibold">
                    {{ commitment.title }}
                  </p>
                  <p class="mt-1 font-roboto text-sm leading-6 text-slate-200">
                    {{ commitment.text }}
                  </p>
                </div>
              </div>
            </div>
          </aside>
        </div>
      </section>

      <section class="mt-6 rounded-lg border border-slate-200 bg-white p-4 shadow-sm">
        <div class="flex flex-wrap gap-2">
          <a
            v-for="section in policySections"
            :key="section.id"
            :href="`#${section.id}`"
            class="rounded-full border border-slate-200 px-4 py-2 font-roboto text-sm font-medium text-slate-600 transition-colors hover:border-[#0b63ce] hover:bg-blue-50 hover:text-[#0b63ce]"
          >
            {{ section.navTitle }}
          </a>
        </div>
      </section>

      <section class="mt-6 grid grid-cols-1 gap-6 xl:grid-cols-[1fr_340px]">
        <article class="space-y-5">
          <section
            v-for="section in policySections"
            :id="section.id"
            :key="section.id"
            class="scroll-mt-24 rounded-lg border border-slate-200 bg-white p-5 shadow-sm md:p-7"
          >
            <div class="flex flex-col gap-3 border-b border-slate-200 pb-4 sm:flex-row sm:items-center sm:justify-between">
              <div>
                <p class="font-roboto text-sm font-bold text-[#0b63ce]">
                  Mục {{ section.number }}
                </p>
                <h2 class="mt-1 font-roboto text-xl font-bold leading-8 text-slate-900 md:text-2xl">
                  {{ section.title }}
                </h2>
              </div>
              <Icon :name="section.icon" class="hidden text-slate-300 sm:block" size="34" />
            </div>

            <div class="policy-body mt-5 font-roboto text-sm leading-7 text-slate-700 md:text-base">
              <template v-for="(block, blockIndex) in section.blocks" :key="blockIndex">
                <p v-if="block.type === 'paragraph'">
                  {{ block.text }}
                </p>

                <ul v-else-if="block.type === 'list'">
                  <li v-for="item in block.items" :key="item">
                    {{ item }}
                  </li>
                </ul>

                <div
                  v-else-if="block.type === 'note'"
                  class="my-4 rounded-lg border border-blue-200 bg-blue-50 px-4 py-3 text-blue-950"
                >
                  {{ block.text }}
                </div>

                <div
                  v-else-if="block.type === 'warning'"
                  class="my-4 rounded-lg border border-amber-200 bg-amber-50 px-4 py-3 text-amber-950"
                >
                  {{ block.text }}
                </div>

                <dl v-else-if="block.type === 'contact'" class="contact-box">
                  <div v-for="contact in contacts" :key="contact.label">
                    <dt>{{ contact.label }}</dt>
                    <dd>
                      <a
                        v-if="contact.href"
                        :href="contact.href"
                        :target="contact.external ? '_blank' : undefined"
                        rel="noopener noreferrer"
                      >
                        {{ contact.value }}
                      </a>
                      <span v-else>{{ contact.value }}</span>
                    </dd>
                  </div>
                </dl>
              </template>
            </div>
          </section>
        </article>

        <aside class="space-y-5">
          <div class="rounded-lg border border-slate-200 bg-white p-5 shadow-sm">
            <p class="font-roboto text-sm font-bold uppercase tracking-[0.14em] text-slate-500">
              Thông tin nhanh
            </p>
            <dl class="mt-4 space-y-4">
              <div v-for="item in quickInfo" :key="item.label">
                <dt class="font-roboto text-sm font-semibold text-slate-900">
                  {{ item.label }}
                </dt>
                <dd class="mt-1 font-roboto text-sm leading-6 text-slate-600">
                  {{ item.value }}
                </dd>
              </div>
            </dl>
          </div>

          <div class="rounded-lg border border-emerald-200 bg-emerald-50 p-5">
            <div class="flex items-start gap-3">
              <Icon name="mdi:shield-check-outline" class="mt-1 text-emerald-700" size="28" />
              <div>
                <p class="font-roboto text-base font-bold text-emerald-950">
                  Không thu thập định danh cá nhân
                </p>
                <p class="mt-2 font-roboto text-sm leading-6 text-emerald-900">
                  Ứng dụng không yêu cầu đăng ký, đăng nhập, họ tên, email, số điện
                  thoại, mật khẩu hoặc thông tin định danh cá nhân.
                </p>
              </div>
            </div>
          </div>
        </aside>
      </section>
    </main>
  </div>
</template>

<script setup>
useHead({
  title: "Chính sách quyền riêng tư - Ôn Thi Đấu Thầu",
  meta: [
    {
      name: "description",
      content: "Chính sách quyền riêng tư của ứng dụng Ôn Thi Đấu Thầu.",
    },
  ],
});

const dataBreadcrumb = ref([
  {
    url: "/",
    label: "Trang chủ",
  },
  {
    url: "/policy-otdt",
    label: "Chính sách quyền riêng tư",
  },
]);

const overviewItems = [
  {
    icon: "mdi:cellphone-text",
    label: "Tên ứng dụng",
    value: "Ôn Thi Đấu Thầu",
  },
  {
    icon: "mdi:calendar-month-outline",
    label: "Ngày cập nhật",
    value: "11/06/2026",
  },
  {
    icon: "mdi:school-outline",
    label: "Mục đích",
    value: "Học tập, ôn luyện và tham khảo kiến thức đấu thầu",
  },
];

const commitments = [
  {
    icon: "mdi:account-off-outline",
    title: "Không cần tài khoản",
    text: "Người dùng có thể sử dụng chức năng chính mà không cần đăng ký hoặc đăng nhập.",
  },
  {
    icon: "mdi:database-lock-outline",
    title: "Dữ liệu lưu trên thiết bị",
    text: "Kết quả thi, câu sai và lịch sử làm bài được lưu cục bộ trên thiết bị đang sử dụng.",
  },
  {
    icon: "mdi:map-marker-off-outline",
    title: "Không yêu cầu vị trí",
    text: "Ứng dụng không yêu cầu quyền truy cập vị trí, danh bạ, máy ảnh, micro hoặc tệp cá nhân.",
  },
];

const quickInfo = [
  {
    label: "Đơn vị phát hành",
    value: "Công ty TNHH Thương mại Dịch vụ Giáo dục Nguyên Anh",
  },
  {
    label: "Email hỗ trợ",
    value: "info.nguyenanhest@gmail.com",
  },
  {
    label: "Số điện thoại",
    value: "0973.052.270",
  },
  {
    label: "Website",
    value: "https://nguyenanh-est.com",
  },
];

const contacts = [
  {
    label: "Tên ứng dụng",
    value: "Ôn Thi Đấu Thầu",
  },
  {
    label: "Đơn vị hoặc cá nhân phát hành",
    value: "Công ty TNHH Thương mại Dịch vụ Giáo dục Nguyên Anh",
  },
  {
    label: "Email hỗ trợ",
    value: "info.nguyenanhest@gmail.com",
    href: "mailto:info.nguyenanhest@gmail.com",
  },
  {
    label: "Số điện thoại",
    value: "0973.052.270",
    href: "tel:0973052270",
  },
  {
    label: "Website",
    value: "https://nguyenanh-est.com",
    href: "https://nguyenanh-est.com",
    external: true,
  },
];

const policySections = [
  {
    id: "gioi-thieu-ung-dung",
    number: "01",
    title: "Giới thiệu về ứng dụng",
    navTitle: "Giới thiệu",
    icon: "mdi:book-education-outline",
    blocks: [
      { type: "paragraph", text: "Ôn Thi Đấu Thầu là ứng dụng hỗ trợ người dùng học tập, ôn luyện và làm bài thi trắc nghiệm liên quan đến kiến thức đấu thầu." },
      { type: "paragraph", text: "Các chức năng chính của ứng dụng gồm làm toàn bộ câu hỏi trong bộ đề, làm đề thi với câu hỏi được lựa chọn ngẫu nhiên, xem kết quả sau khi hoàn thành bài thi, xem danh sách các câu trả lời sai, xem lại lịch sử làm bài trên thiết bị và theo dõi kết quả ôn luyện cá nhân." },
      { type: "note", text: "Ứng dụng chỉ phục vụ mục đích học tập và tham khảo. Ứng dụng không phải là ứng dụng chính thức của cơ quan nhà nước và không đại diện cho bất kỳ cơ quan quản lý nhà nước nào." },
    ],
  },
  {
    id: "tai-khoan-nguoi-dung",
    number: "02",
    title: "Tài khoản người dùng",
    navTitle: "Tài khoản",
    icon: "mdi:account-cancel-outline",
    blocks: [
      { type: "paragraph", text: "Ứng dụng không yêu cầu người dùng đăng ký hoặc đăng nhập tài khoản." },
      {
        type: "list",
        items: [
          "Ứng dụng không thu thập họ và tên.",
          "Ứng dụng không thu thập số điện thoại.",
          "Ứng dụng không thu thập địa chỉ email.",
          "Ứng dụng không thu thập tên đăng nhập.",
          "Ứng dụng không thu thập mật khẩu.",
          "Ứng dụng không thu thập thông tin định danh cá nhân.",
        ],
      },
      { type: "paragraph", text: "Người dùng có thể sử dụng các chức năng chính của ứng dụng mà không cần cung cấp thông tin cá nhân." },
    ],
  },
  {
    id: "du-lieu-lam-bai",
    number: "03",
    title: "Dữ liệu làm bài",
    navTitle: "Dữ liệu làm bài",
    icon: "mdi:clipboard-text-clock-outline",
    blocks: [
      { type: "paragraph", text: "Trong quá trình sử dụng, ứng dụng có thể lưu các dữ liệu sau trên thiết bị của người dùng:" },
      {
        type: "list",
        items: [
          "Bộ đề đã thực hiện.",
          "Câu trả lời người dùng đã lựa chọn.",
          "Số câu trả lời đúng và sai.",
          "Điểm hoặc kết quả bài thi.",
          "Danh sách các câu trả lời sai.",
          "Thời gian làm bài.",
          "Ngày và thời điểm thực hiện bài thi.",
          "Lịch sử các lần làm bài.",
        ],
      },
      { type: "paragraph", text: "Các dữ liệu này được sử dụng để hiển thị kết quả, danh sách câu sai và lịch sử thi cho người dùng." },
      { type: "paragraph", text: "Dữ liệu làm bài được gắn với thiết bị đang sử dụng và không được sử dụng để xác định danh tính của người dùng." },
    ],
  },
  {
    id: "luu-tru-tren-thiet-bi",
    number: "04",
    title: "Lưu trữ dữ liệu trên thiết bị",
    navTitle: "Lưu trữ",
    icon: "mdi:cellphone-cog",
    blocks: [
      { type: "paragraph", text: "Kết quả thi, danh sách câu sai và lịch sử thi được lưu trữ cục bộ trên thiết bị của người dùng." },
      { type: "paragraph", text: "Ứng dụng không cung cấp chức năng đồng bộ lịch sử thi giữa nhiều thiết bị vì không có hệ thống tài khoản người dùng." },
      { type: "paragraph", text: "Dữ liệu có thể bị mất trong các trường hợp sau:" },
      {
        type: "list",
        items: [
          "Người dùng xóa dữ liệu ứng dụng.",
          "Người dùng gỡ cài đặt ứng dụng.",
          "Thiết bị được khôi phục cài đặt gốc.",
          "Hệ điều hành hoặc công cụ dọn dẹp xóa dữ liệu ứng dụng.",
          "Người dùng chuyển sang thiết bị khác.",
        ],
      },
      { type: "paragraph", text: "Người dùng có thể xóa dữ liệu đã lưu bằng cách xóa dữ liệu ứng dụng trong phần cài đặt của thiết bị hoặc gỡ cài đặt ứng dụng." },
    ],
  },
  {
    id: "quyen-truy-cap",
    number: "05",
    title: "Quyền truy cập của ứng dụng",
    navTitle: "Quyền truy cập",
    icon: "mdi:lock-check-outline",
    blocks: [
      { type: "paragraph", text: "Ứng dụng chỉ yêu cầu các quyền cần thiết để vận hành các chức năng được cung cấp." },
      { type: "paragraph", text: "Ứng dụng không yêu cầu quyền truy cập vào:" },
      {
        type: "list",
        items: [
          "Danh bạ.",
          "Tin nhắn.",
          "Nhật ký cuộc gọi.",
          "Vị trí của thiết bị.",
          "Máy ảnh.",
          "Micro.",
          "Ảnh và video.",
          "Tệp cá nhân của người dùng.",
        ],
      },
      { type: "paragraph", text: "Trong trường hợp ứng dụng cần kết nối Internet để cập nhật nội dung, tải bộ câu hỏi hoặc kiểm tra phiên bản, kết nối này chỉ được sử dụng để cung cấp và duy trì chức năng của ứng dụng." },
    ],
  },
  {
    id: "thu-thap-chia-se",
    number: "06",
    title: "Thu thập và chia sẻ dữ liệu cá nhân",
    navTitle: "Chia sẻ",
    icon: "mdi:share-off-outline",
    blocks: [
      { type: "paragraph", text: "Ứng dụng không chủ động thu thập thông tin cá nhân của người dùng." },
      { type: "paragraph", text: "Ứng dụng không bán, cho thuê hoặc trao đổi dữ liệu cá nhân với bất kỳ tổ chức hoặc cá nhân nào." },
      { type: "paragraph", text: "Kết quả thi, danh sách câu sai và lịch sử thi được lưu trên thiết bị của người dùng và không được chia sẻ công khai." },
    ],
  },
  {
    id: "du-lieu-ky-thuat",
    number: "07",
    title: "Dữ liệu kỹ thuật",
    navTitle: "Kỹ thuật",
    icon: "mdi:android",
    blocks: [
      { type: "paragraph", text: "Trong quá trình phân phối và vận hành ứng dụng, Google Play hoặc hệ điều hành Android có thể xử lý một số thông tin kỹ thuật như:" },
      {
        type: "list",
        items: [
          "Loại thiết bị.",
          "Phiên bản hệ điều hành.",
          "Phiên bản ứng dụng.",
          "Thông tin lỗi hoặc sự cố.",
          "Thông tin hiệu suất của ứng dụng.",
        ],
      },
      { type: "paragraph", text: "Việc xử lý các dữ liệu này thuộc phạm vi hoạt động của Google Play, hệ điều hành hoặc dịch vụ nền tảng liên quan và được điều chỉnh theo chính sách riêng của các bên đó." },
    ],
  },
  {
    id: "bao-mat-du-lieu",
    number: "08",
    title: "Bảo mật dữ liệu",
    navTitle: "Bảo mật",
    icon: "mdi:shield-lock-outline",
    blocks: [
      { type: "paragraph", text: "Ứng dụng áp dụng các biện pháp hợp lý để bảo vệ dữ liệu được lưu trữ trên thiết bị." },
      { type: "paragraph", text: "Tuy nhiên, mức độ an toàn của dữ liệu còn phụ thuộc vào:" },
      {
        type: "list",
        items: [
          "Cơ chế bảo mật của thiết bị.",
          "Phiên bản hệ điều hành.",
          "Mật khẩu hoặc phương thức khóa màn hình.",
          "Các ứng dụng khác được cài đặt trên thiết bị.",
          "Việc người dùng chia sẻ hoặc cho người khác sử dụng thiết bị.",
        ],
      },
      { type: "paragraph", text: "Người dùng nên bảo vệ thiết bị bằng mật khẩu, mã PIN, vân tay hoặc phương thức bảo mật phù hợp." },
    ],
  },
  {
    id: "tre-em",
    number: "09",
    title: "Dữ liệu của trẻ em",
    navTitle: "Trẻ em",
    icon: "mdi:human-child",
    blocks: [
      { type: "paragraph", text: "Ứng dụng không chủ đích thu thập thông tin cá nhân của trẻ em." },
      { type: "paragraph", text: "Do ứng dụng không yêu cầu đăng nhập, không tạo tài khoản và không yêu cầu cung cấp thông tin cá nhân, ứng dụng không chủ động thu thập dữ liệu định danh của trẻ em." },
      { type: "paragraph", text: "Cha mẹ hoặc người giám hộ nên hướng dẫn và giám sát trẻ em khi sử dụng ứng dụng." },
    ],
  },
  {
    id: "mien-tru-trach-nhiem",
    number: "10",
    title: "Nội dung học tập và miễn trừ trách nhiệm",
    navTitle: "Miễn trừ",
    icon: "mdi:file-document-alert-outline",
    blocks: [
      { type: "paragraph", text: "Nội dung trong ứng dụng được cung cấp nhằm mục đích học tập, luyện thi và tham khảo." },
      { type: "paragraph", text: "Ứng dụng không bảo đảm rằng:" },
      {
        type: "list",
        items: [
          "Các câu hỏi trong ứng dụng sẽ xuất hiện trong kỳ thi thực tế.",
          "Nội dung luôn phản ánh đầy đủ mọi thay đổi mới nhất của pháp luật.",
          "Kết quả làm bài trong ứng dụng tương đương với kết quả của kỳ thi chính thức.",
          "Việc sử dụng ứng dụng sẽ bảo đảm người dùng vượt qua kỳ thi hoặc đạt chứng chỉ.",
        ],
      },
      { type: "paragraph", text: "Người dùng nên đối chiếu nội dung với văn bản pháp luật hiện hành, tài liệu chính thức, hướng dẫn của cơ quan có thẩm quyền và nội dung công bố của đơn vị tổ chức kỳ thi." },
      { type: "warning", text: "Ứng dụng không tổ chức hoạt động đấu thầu, không thực hiện giao dịch đấu thầu và không đại diện cho Hệ thống mạng đấu thầu quốc gia hoặc bất kỳ cơ quan nhà nước nào." },
    ],
  },
  {
    id: "ben-thu-ba",
    number: "11",
    title: "Dịch vụ và liên kết của bên thứ ba",
    navTitle: "Bên thứ ba",
    icon: "mdi:link-variant",
    blocks: [
      { type: "paragraph", text: "Ứng dụng có thể sử dụng dịch vụ của Google Play để phân phối, cập nhật và vận hành trên thiết bị Android." },
      { type: "paragraph", text: "Nếu ứng dụng có liên kết đến website, tài liệu hoặc dịch vụ của bên thứ ba, người dùng nên đọc chính sách quyền riêng tư của bên cung cấp dịch vụ đó." },
      { type: "paragraph", text: "Chúng tôi không chịu trách nhiệm đối với nội dung hoặc phương thức xử lý dữ liệu của các website và dịch vụ bên thứ ba." },
    ],
  },
  {
    id: "thay-doi-chinh-sach",
    number: "12",
    title: "Thay đổi chính sách quyền riêng tư",
    navTitle: "Thay đổi",
    icon: "mdi:file-sync-outline",
    blocks: [
      { type: "paragraph", text: "Chính sách này có thể được cập nhật khi ứng dụng bổ sung hoặc thay đổi chức năng, phương thức lưu trữ hoặc xử lý dữ liệu thay đổi, có yêu cầu mới từ Google Play hoặc có thay đổi liên quan đến quy định pháp luật." },
      { type: "paragraph", text: "Ngày cập nhật gần nhất sẽ được hiển thị ở đầu chính sách." },
      { type: "paragraph", text: "Người dùng nên kiểm tra lại chính sách định kỳ để biết các thay đổi có liên quan." },
    ],
  },
  {
    id: "thong-tin-lien-he",
    number: "13",
    title: "Thông tin liên hệ",
    navTitle: "Liên hệ",
    icon: "mdi:card-account-mail-outline",
    blocks: [
      { type: "paragraph", text: "Nếu có câu hỏi hoặc yêu cầu liên quan đến chính sách quyền riêng tư, người dùng có thể liên hệ:" },
      { type: "contact" },
    ],
  },
];
</script>

<style scoped>
.policy-body p {
  margin: 10px 0;
}

.policy-body ul {
  margin: 10px 0 10px 22px;
  list-style: disc;
}

.policy-body li {
  margin: 8px 0;
}

.policy-body a,
.contact-box a {
  color: #0b63ce;
  text-decoration: none;
}

.policy-body a:hover,
.contact-box a:hover {
  text-decoration: underline;
}

.contact-box {
  display: grid;
  gap: 12px;
  margin-top: 14px;
  word-break: break-word;
}

.contact-box div {
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 12px 14px;
}

.contact-box dt {
  color: #475569;
  font-size: 14px;
  font-weight: 700;
}

.contact-box dd {
  color: #0f172a;
  margin-top: 4px;
}
</style>
