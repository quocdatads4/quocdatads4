<div align="center">

# Trần Quốc Đạt — DATMarketing

**Founder & CEO @ [DATMarketing](https://datmarketing.edu.vn)** · Ho Chi Minh City, Vietnam

*Building Multi-Tenant SaaS Platforms, AI Agent Orchestration Systems, MCP Gateways & Practical EdTech (LMS)*

[![Website](https://img.shields.io/badge/Website-datmarketing.edu.vn-0F172A?style=for-the-badge&logo=googlechrome&logoColor=white)](https://datmarketing.edu.vn)
[![Docs](https://img.shields.io/badge/Docs-docs.datmarketing.edu.vn-2563EB?style=for-the-badge&logo=readthedocs&logoColor=white)](https://docs.datmarketing.edu.vn)
[![YouTube](https://img.shields.io/badge/YouTube-@datmarketingTM-DC2626?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@datmarketingTM)
[![Facebook](https://img.shields.io/badge/Facebook-datmarketingtm-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/datmarketingtm)
[![Email](https://img.shields.io/badge/Email-info@datmarketing.edu.vn-059669?style=for-the-badge&logo=gmail&logoColor=white)](mailto:info@datmarketing.edu.vn)

</div>

---

## 👋 Giới thiệu / About

Tôi là **Trần Quốc Đạt**, sáng lập và điều hành **[DATMarketing](https://datmarketing.edu.vn)** tại TP. Hồ Chí Minh, Việt Nam. Công việc trọng tâm của tôi xoay quanh kiến trúc hệ thống **SaaS đa tenant**, **điều phối đội ngũ AI Agent gắn với Kho Tri Thức doanh nghiệp qua Model Context Protocol (MCP)**, tự động hóa SEO/Marketing và nền tảng **đào tạo thực chiến (EdTech / LMS)**.

I'm **Trần Quốc Đạt**, Founder & Director at **DATMarketing** (Ho Chi Minh City, Vietnam). I design and ship production multi-tenant SaaS platforms, MCP-first AI Agent orchestration systems, programmatic video rendering pipelines, and EdTech/LMS portals for businesses and training centers.

---

## 🚀 Hệ sinh thái & Dự án tiêu biểu / Ecosystem & Products

| Hệ thống / Product | Mô tả / Description | Nền tảng / Stack |
| :--- | :--- | :--- |
| **[DATMarketing Platform](https://datmarketing.edu.vn)** | Nền tảng SaaS đa tenant tích hợp Website/CMS/SEO, CRM, LMS, Billing, Video Editor, Engineering Memory và Trung tâm điều phối Nhân sự AI Agent qua Streamable HTTP MCP. | `TypeScript` `Bun` `Nx` `Hono` `Next.js` `Refine v5` `Go` `PostgreSQL` |
| **[Tin Học Sao Mai](https://tinhocsaomai.com)** & **[Luyện thi IC3](https://luyenthi.tinhocic3.edu.vn)** | Hệ thống EdTech & LMS quản lý trung tâm, trường học, lớp học, học liệu tương tác, ngân hàng câu hỏi và cổng luyện thi chứng chỉ tin học IC3 trực tuyến. | `TypeScript` `Next.js` `PostgreSQL` `Bun` |
| **DATMCP** | Cổng kết nối MCP Gateway đa tenant viết bằng Go: chuyển đổi REST API sang MCP Tools qua YAML, proxy/hợp nhất nhiều upstream MCP server và phân quyền theo tenant. | `Go` `MCP` `YAML` `Docker` |
| **DATframes** | Giao diện Web UI & MCP Control Plane cho quy trình dựng video và motion graphics tự động bằng HTML/CSS/JS. | `TypeScript` `Bun` `Turborepo` `MCP` `FFmpeg` |
| **[iutea](https://iutea.datmarketing.edu.vn)** | Nền tảng quản trị chuỗi F&B và POS bán hàng (Admin, Staff POS, Customer Storefront & API). | `TypeScript` `Bun` `PostgreSQL` |

---

## 🛠️ Công nghệ cốt lõi / Tech Stack

**Languages & Runtimes**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

**Frameworks & UI**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white)
![MUI](https://img.shields.io/badge/Material_UI-007FFF?style=flat-square&logo=mui&logoColor=white)
![UnoCSS](https://img.shields.io/badge/UnoCSS-333333?style=flat-square&logo=unocss&logoColor=white)
![Nx](https://img.shields.io/badge/Nx-143055?style=flat-square&logo=nx&logoColor=white)

**Data, AI & Infrastructure**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

---

## 🧭 Nguyên tắc kỹ thuật / Engineering Principles

- **Multi-Tenant Isolation & RBAC**: Cô lập dữ liệu nghiêm ngặt theo `company_id` và `workspace_id`, kiểm soát quyền truy cập và hạn mức ngay tại tầng Backend API.
- **DB-Native & MCP-First AI Workforce**: Tri thức doanh nghiệp, SOP phòng ban và công cụ vận hành được chuẩn hóa trong PostgreSQL và cung cấp cho AI Agent qua giao thức **Model Context Protocol (MCP)**.
- **Zero-`.env` Security & Reproducible Ops**: Quản trị bí mật tập trung trên hạ tầng container, tự động hóa kiểm thử và phát hành liên tục trên VPS với Docker & Dokploy.
- **Compact & Accessible Interfaces**: Thiết kế giao diện quản trị mật độ khoa học chuẩn Material Design 3, tối ưu đa thiết bị và không cắt chữ.

---

## 📬 Kết nối / Connect

- 🌐 **Website**: [datmarketing.edu.vn](https://datmarketing.edu.vn)
- 📖 **Tài liệu kỹ thuật**: [docs.datmarketing.edu.vn](https://docs.datmarketing.edu.vn)
- 📺 **YouTube**: [@datmarketingTM](https://www.youtube.com/@datmarketingTM)
- 📘 **Facebook**: [facebook.com/datmarketingtm](https://www.facebook.com/datmarketingtm)
- 💬 **Zalo**: [zalo.me/0373775375](https://zalo.me/0373775375)
- ✉️ **Email**: [info@datmarketing.edu.vn](mailto:info@datmarketing.edu.vn)
