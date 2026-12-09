<div align="center">

<img src="assets/banner.svg" alt="Hugo — Supply Chain & Logistics Engineer" width="100%"/>

[🇬🇧 English](README.md) &nbsp;|&nbsp; **🇻🇳 Tiếng Việt**

**Xin chào, mình là Hùng (Hugo) 👋**
Mình lập kế hoạch vật tư, kiểm soát tồn kho và tự động hóa những việc lặp đi lặp lại trong chuỗi cung ứng.

<a href="#-dự-án-tự-build"><b>Tự build</b></a> &nbsp;·&nbsp;
<a href="#-fork"><b>Fork</b></a> &nbsp;·&nbsp;
<a href="#-starred"><b>Starred</b></a> &nbsp;·&nbsp;
<a href="#-công-nghệ"><b>Công nghệ</b></a> &nbsp;·&nbsp;
<a href="#-liên-hệ"><b>Liên hệ</b></a>

![Focus](https://img.shields.io/badge/Tr%E1%BB%8Dng_t%C3%A2m-T%E1%BB%B1_%C4%91%E1%BB%99ng_h%C3%B3a_Supply_Chain-22d3ee?style=flat-square)
![Also](https://img.shields.io/badge/Ngo%C3%A0i_ra-AI_Agent_Tooling-a78bfa?style=flat-square)
![Location](https://img.shields.io/badge/%C4%90%E1%BB%8Ba_%C4%91i%E1%BB%83m-TP._H%E1%BB%93_Ch%C3%AD_Minh-64748b?style=flat-square)

</div>

---

> **Cách đọc trang này** &nbsp; 🔨 **Tự build** = mình tự viết &nbsp;·&nbsp; 🍴 **Fork** = dự án của người khác mình đang nghiên cứu/chỉnh sửa &nbsp;·&nbsp; ⭐ **Starred** = dự án mình theo dõi và giới thiệu

## 🔨 Dự án tự build

### 📦 Tự động hóa chuỗi cung ứng
Công cụ xuất phát từ công việc hằng ngày, đã loại bỏ toàn bộ dữ liệu công ty. Ưu tiên Windows: PowerShell / Python / Office Scripts.

| Dự án | Chức năng | Công nghệ |
|---|---|---|
| [**Auto-Tools**](https://github.com/hugo-lcqh/Auto-Tools) | Bộ công cụ cho quy trình kiểm soát vật tư: kiểm tra thiếu hụt, cam kết của NCC, tồn kho vendor, MR pull-in, Pre-CD, xử lý PO và CD | `PowerShell` |
| [**MR-Auto-Send-Supplier**](https://github.com/hugo-lcqh/MR-Auto-Send-Supplier) | Chuẩn bị Material Request cho NCC, tạo file Excel đính kèm, gửi email Outlook, quét phản hồi và theo dõi nhắc việc | `PowerShell` |
| [**MRB-Daily-Reminder-To-Members**](https://github.com/hugo-lcqh/MRB-Daily-Reminder-To-Members) | Đọc lịch họp MRB từ Excel, gửi nhắc việc riêng qua Teams cho từng người và tổng hợp hằng ngày vào nhóm chat | `Office Script` `Power Automate` |
| [**ECO-Scheduled-Notification**](https://github.com/hugo-lcqh/ECO-Scheduled-Notification) | Gom các ECO đã lên lịch theo PIC và nhắc trực tiếp qua Teams | `Office Script` `Power Automate` |
| [**ePort-Vessel-Lookup**](https://github.com/hugo-lcqh/ePort-Vessel-Lookup) | CLI tra cứu tàu/chuyến tại Cát Lái (ePort Saigon Newport), tìm song song nhiều tàu và xuất ra Excel | `Python` |

### 🤖 AI & ứng dụng
| Dự án | Chức năng | Công nghệ |
|---|---|---|
| [**agent-company**](https://github.com/hugo-lcqh/agent-company) | Dispatcher Claude Code cùng các worker chạy trên quota Codex / Antigravity qua 9router | `Python` |
| [**gather**](https://github.com/hugo-lcqh/gather) | Gom ảnh/video nguyên bản vào Google Drive của nhóm qua một link, không cần tài khoản Google. Upload tiếp tục được ngay trên trình duyệt | `TypeScript` |
| [**photoframe-studio**](https://github.com/hugo-lcqh/photoframe-studio) | Đọc EXIF và đóng khung watermark kiểu máy ảnh (Fujifilm, Leica, Sony, Apple…) trên macOS và web | `JavaScript` |

### 📘 Tài liệu hướng dẫn
| Dự án | Nội dung |
|---|---|
| [**Hướng dẫn bot Zalo MORETECH**](https://hugo-lcqh.github.io/huong-dan-su-dung-bot-zalo-moretech/) · [repo](https://github.com/hugo-lcqh/huong-dan-su-dung-bot-zalo-moretech) | Trang hướng dẫn sử dụng đang chạy |
| [**Cẩm nang Quản gia Hugo**](https://github.com/hugo-lcqh/quan-gia-hugo-cam-nang) | Cẩm nang sử dụng bot Zalo "Quản gia Hugo" |

## 🍴 Fork

Các dự án mã nguồn mở mình fork để học hỏi, chỉnh sửa hoặc tự chạy. Công của tác giả gốc.

| Bản fork | Gốc | Mô tả |
|---|---|---|
| [Win11Debloat](https://github.com/hugo-lcqh/Win11Debloat) | [Raphire](https://github.com/Raphire/Win11Debloat) | Script PowerShell gỡ bloatware và telemetry trên Windows 10/11 |
| [Mole](https://github.com/hugo-lcqh/Mole) | [tw93](https://github.com/tw93/Mole) | Dọn dẹp, phân tích, tối ưu và giám sát Mac ngay từ terminal |
| [hermes-agent](https://github.com/hugo-lcqh/hermes-agent) | [NousResearch](https://github.com/NousResearch/hermes-agent) | Agent biết lớn lên cùng bạn |
| [agent-skills](https://github.com/hugo-lcqh/agent-skills) | [addyosmani](https://github.com/addyosmani/agent-skills) | Bộ skill kỹ thuật chuẩn production cho AI coding agent |
| [clawgod](https://github.com/hugo-lcqh/clawgod) | [0Chencc](https://github.com/0Chencc/clawgod) | Bản vá runtime cho Claude Code chính thức |
| [habblaud](https://github.com/hugo-lcqh/habblaud) | [marmottajr](https://github.com/marmottajr/habblaud) | Tích hợp tùy chọn cho `agent-company` |
| [mygo](https://github.com/hugo-lcqh/mygo) | [egoist](https://github.com/egoist/mygo) | Xây ứng dụng desktop bằng Go với giao diện web hoặc native |
| [ZaloCRM](https://github.com/hugo-lcqh/ZaloCRM) | [locphamnguyen](https://github.com/locphamnguyen/ZaloCRM) | Quản lý nhiều tài khoản Zalo kèm CRM, lịch hẹn, API và webhook |
| [zalo-multi-accounts](https://github.com/hugo-lcqh/zalo-multi-accounts) | [ducngfi](https://github.com/ducngfi/zalo-multi-accounts) | Chuyển đổi nhiều tài khoản Zalo trên một máy |
| [zlapi](https://github.com/hugo-lcqh/zlapi) | [Its-VrxxDev](https://github.com/Its-VrxxDev/zlapi) | API Zalo không chính thức cho Python |

## ⭐ Starred

Danh sách ngắn những dự án mình hay quay lại. [Xem tất cả repo đã star →](https://github.com/hugo-lcqh?tab=stars) &nbsp;·&nbsp; Repo vừa star vừa fork được liệt kê ở mục Fork.

**AI agents & công cụ phát triển**

| | | |
|---|---|---|
| [**9router**](https://github.com/decolua/9router) <br/>Định tuyến coding agent qua nhiều nhà cung cấp `33k★` | [**CLIProxyAPI**](https://github.com/router-for-me/CLIProxyAPI) <br/>Bọc CLI agent thành API chuẩn OpenAI `60k★` | [**OmniRoute**](https://github.com/cheaper-inference/OmniRoute) <br/>Một endpoint, 400+ nhà cung cấp, tự fallback `93k★` |
| [**omnigent**](https://github.com/omnigent-ai/omnigent) <br/>Meta-harness cho Claude Code, Codex, Cursor `12k★` | [**ponytail**](https://github.com/DietrichGebert/ponytail) <br/>Cho agent tư duy như senior dev lười nhất `208k★` | [**claude-skills**](https://github.com/alirezarezvani/claude-skills) <br/>410 skill cho 12 coding agent `31k★` |
| [**awesome-claude-code-subagents**](https://github.com/VoltAgent/awesome-claude-code-subagents) <br/>100+ subagent chuyên biệt `27k★` | [**agenticos**](https://github.com/vstorm-co/agenticos) <br/>Nền tảng tự host cho đồng nghiệp AI `1k★` | [**markitdown**](https://github.com/microsoft/markitdown) <br/>Chuyển file và tài liệu Office sang Markdown `200k★` |

**Thiết kế & UI**

| | | |
|---|---|---|
| [**open-design**](https://github.com/nexu-io/open-design) <br/>Workspace thiết kế AI cộng tác `112k★` | [**astryx**](https://github.com/meta/astryx) <br/>Design system tùy biến, sẵn sàng cho agent `36k★` | [**ui-ux-pro-max-skill**](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) <br/>Skill thiết kế UI/UX chuyên sâu `162k★` |
| [**diagram-design**](https://github.com/cathrynlavery/diagram-design) <br/>Sơ đồ phong cách editorial bằng HTML + SVG `81k★` | [**logo-design-skill**](https://github.com/kaankiziltug/logo-design-skill) <br/>Quy trình logo, SVG, 1.400+ logo tham khảo `9k★` | [**animate-ui**](https://github.com/imskyleen/animate-ui) <br/>Bộ component React có animation `5k★` |

**Tiện ích Mac & desktop**

| | | |
|---|---|---|
| [**vorssaint-utils**](https://github.com/vorssaint/vorssaint-utils) <br/>Bộ tiện ích menu bar cho macOS `38k★` | [**osmates**](https://github.com/osmates/osmates) <br/>Chạy máy ảo Windows/Linux/macOS trên Mac `400★` | [**quota-station**](https://github.com/shin315/quota-station) <br/>Xem quota Claude, Codex, Antigravity trên menu bar `14★` |
| [**HyperMac**](https://github.com/mrgoose000000-gif/HyperMac) <br/>Quản lý cửa sổ, clipboard, giới hạn pin `120★` | [**NativeScreen**](https://github.com/maitrungduc1410/NativeScreen) <br/>Quay màn hình và dựng video demo `44★` | [**pitboard**](https://github.com/datlechin/pitboard) <br/>Chuyển tài khoản giữa các AI coding tool `130★` |

**Kinh doanh & Việt Nam**

| | | |
|---|---|---|
| [**twenty**](https://github.com/twentyhq/twenty) <br/>Giải pháp thay thế mã nguồn mở cho Salesforce `62k★` | [**postiz-app**](https://github.com/gitroomhq/postiz-app) <br/>Lên lịch mạng xã hội bằng agent `43k★` | [**vietqr-core**](https://github.com/Ngochiendev/vietqr-core) <br/>Thư viện .NET cho VietQR / NAPAS247 `157★` |

## 🧰 Công nghệ

<div align="center">

<img src="https://skillicons.dev/icons?i=python,powershell,ts,js,html,nodejs,git,github,vscode&theme=dark" alt="Công nghệ"/>

<sub>Cùng với Excel · Power Automate · Office Scripts · Microsoft Teams · Outlook</sub>

</div>

## 📬 Liên hệ

[![Email](https://img.shields.io/badge/Email-lcqh2903@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:lcqh2903@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-lcqh2903-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lcqh2903/)

---

<div align="center"><sub>Xuất phát từ bài toán chuỗi cung ứng, từng script một.</sub></div>
