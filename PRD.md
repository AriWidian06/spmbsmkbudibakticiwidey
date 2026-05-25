# Product Requirements Document (PRD)
## SMK Budi Bakti Ciwidey - Landing Page

**Version:** 1.0  
**Date:** May 2026  
**Status:** Active  
**Owner:** SMK Budi Bakti Ciwidey  
**Developer:** Spark Industry

---

## 📌 Executive Summary

SMK Budi Bakti Ciwidey Landing Page adalah situs web modern yang dirancang untuk memberikan informasi komprehensif tentang sekolah kepada calon siswa, orang tua, dan masyarakat umum. Situs ini berfungsi sebagai pintu utama digital sekolah dengan fokus pada konversi pendaftaran dan brand awareness.

---

## 🎯 Business Objectives

1. **Meningkatkan Brand Awareness** - Meningkatkan visibilitas SMK Budi Bakti Ciwidey di pasar digital
2. **Konversi Pendaftaran** - Mengalihkan pengunjung menjadi pendaftar siswa baru
3. **Penyediaan Informasi** - Menyajikan informasi lengkap tentang program, fasilitas, dan prestasi sekolah
4. **Engagement Sosial** - Membangun komunitas dan interaksi melalui media sosial
5. **Profesionalisasi** - Menampilkan kredibilitas dan profesionalisme institusi

---

## 👥 Target Audience

### Primary
- **Calon Siswa** (Usia 15-18 tahun)
  - Mencari informasi program keahlian
  - Tertarik dengan fasilitas dan prospek kerja
  
- **Orang Tua/Wali**
  - Mencari sekolah berkualitas
  - Peduli dengan prestasi dan kelulusan
  - Ingin tahu tentang fasilitas dan keamanan

### Secondary
- **Guru/Pendidik** - Recruitment, kolaborasi
- **Mitra Industri** - Program magang, PKL, uji kompetensi
- **Masyarakat Umum** - Informasi umum sekolah
- **Media/Influencer** - Feature sekolah

---

## ✨ Key Features & Requirements

### 1. Navigation & Information Architecture

#### Desktop Navigation
- Menu horizontal: Beranda | Jurusan | Testimoni | Daftar
- Logo dan brand name di header
- Sticky header saat scroll
- Link medsos di footer

#### Mobile Navigation
- Hamburger menu (···) untuk space efficiency
- Dropdown smooth dengan auto-close saat klik link
- Full-width mobile drawer
- Touch-friendly tap targets (min 44px)

### 2. Hero Section (Beranda)

**Konten Utama:**
- Headline: "Raih Masa Depan Digitalmu bersama SMK Budi Bakti Ciwidey"
- Subheading: "Siap Kerja Setelah Lulus"
- CTA Primary: "Daftar Sekarang" (link ke #daftar)
- Kredibilitas badges:
  - Akreditasi A
  - 95% Lulusan Kerja

**Visual:**
- Hero image (siswa/suasana sekolah)
- Background overlay untuk readability
- Responsive sizing

### 3. Pain Points & Solutions Section (Tentang)

**4 Core Pain Points:**
1. Takut tidak siap kerja → Solusi: Mentoring karier, kunjungan industri
2. Fasilitas usang → Solusi: Lab modern, software terbaru, studio desain
3. Bingung pilih jurusan → Solusi: Tes minat, konseling karir personal
4. Lingkungan tidak kondusif → Solusi: Disiplin positif, anti bullying

**Design:**
- Card-based layout
- Icon/visual per item
- Kontras warna (merah untuk highlight)

### 4. Program/Jurusan Section (Jurusan)

**3 Program Keahlian:**

1. **BRP (Business & Retail Program)**
   - Fokus: Manajemen bisnis modern, retail, kewirausahaan digital
   - Image: Foto siswa BRP
   - Badge: "BRP" dengan overlay

2. **PPLG (Rekayasa Perangkat Lunak)**
   - Fokus: Programming, web development, mobile apps, game development
   - Image: Foto siswa PPLG
   - Badge: "PPLG" dengan overlay

3. **DKV (Desain Komunikasi Visual)**
   - Fokus: Graphic design, multimedia, branding
   - Image: Foto siswa DKV
   - Badge: "DKV" dengan overlay

**Design:**
- 3-column grid (desktop), stacked (mobile)
- Hover scale animation
- Image dengan overlay semi-transparent
- Call-to-action implicit (visual appeal)

### 5. Keunggulan Section

**3 Core Strengths:**
- **KI** - Kunjungan Industri (Industrial visits)
- **PKL** - Praktek Kerja Lapangan (Internship)
- **UKK** - Ujian Keahlian Kompetensi (Competency exam)

**Design:**
- Circular badges dengan icon/initial
- Yellow background section
- Responsive grid

### 6. Testimonials & Statistics Section (Testimoni)

**Left Card:**
- Quote dari siswa
- Name & rating (⭐⭐⭐⭐⭐)

**Center Stats:**
- 95% Lulusan Kerja
- 50+ Mitra Industri
- 1000 Siswa Aktif
- 54 Tahun Pengalaman

**Right Card:**
- Quote dari siswa/alumni
- Name & rating

### 7. CTA Section (Daftar)

**Primary CTA:**
- Headline: "Siap Memulai Karir Impian?"
- Subtext: "Jangan Tunda Lagi! Kuota PPDB 2026/2027 Terbatas"

**Dual Action Buttons:**
1. **"Isi Formulir Pendaftaran Online"** (Red button)
   - Link: https://smkbudibakticiwidey.sch.id/pendaftaran-online

2. **"Daftar Via WhatsApp"** (Green button)
   - Link: https://wa.me/6285285648525

**Design:**
- Dark blue background dengan gradient effect
- Centered layout
- High contrast buttons

### 8. Footer

**Link Sections:**
- **Jurusan:** PPLG, BRP, DKV
- **Kontak:** Instagram, WhatsApp

**Copyright:**
- © 2026 SMK Budi Bakti Ciwidey
- Powered by Spark Industry

---

## 🎨 Design & UX Requirements

### Color Palette
```
Primary Blue: #0A2540, #1E3A8A
Accent Red: #E11D48
Accent Yellow: #FDE047
Neutral: Gray scale (50-950)
```

### Typography
- Font: Plus Jakarta Sans (Google Fonts)
- Weights: 400, 500, 600, 700, 800
- Responsive sizing (mobile-first)

### Responsive Breakpoints
- Mobile: < 768px
- Desktop: ≥ 768px
- Extra Wide: ≥ 1024px

### Accessibility
- WCAG 2.1 AA compliance
- Semantic HTML structure
- Alt text untuk semua images
- Focus states untuk keyboard navigation
- Color contrast ratio ≥ 4.5:1

### Performance
- First Contentful Paint < 2s
- Largest Contentful Paint < 2.5s
- Image optimization
- CSS minification
- Smooth animations (60fps)

---

## 🔧 Technical Requirements

### Technology Stack
- **Build Tool:** Vite 8.x
- **Styling:** Tailwind CSS 4.x
- **Markup:** HTML5
- **Scripting:** Vanilla JavaScript (ES6+)
- **Hosting:** Static hosting compatible

### Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome Mobile)

### SEO Requirements
- Meta description untuk setiap halaman section
- Semantic HTML (h1-h6, article, section, etc.)
- Schema markup untuk event/education
- Mobile-friendly
- Fast loading (Core Web Vitals)

### Performance Targets
- Lighthouse score: 90+
- Page size < 3MB
- Time to Interactive < 3s
- Zero JavaScript errors

---

## 📊 User Flows

### Flow 1: Informasi Jurusan
```
User → Klik "Jurusan" (nav)
     → View 3 jurusan cards
     → Baca deskripsi singkat
     → Implicit: Tertarik untuk daftar
```

### Flow 2: Pendaftaran Online
```
User → Scroll ke section "Daftar"
     → Klik "Isi Formulir Pendaftaran Online"
     → Redirect ke form di website/external
     → Submit form
```

### Flow 3: Kontak via WhatsApp
```
User → Klik "Daftar Via WhatsApp"
     → WhatsApp Web terbuka dengan pre-filled message
     → Chat dengan sekolah
     → Proses registrasi via chat
```

### Flow 4: Smooth Navigation
```
User → Klik nav link (e.g., "Beranda")
     → Smooth scroll ke section
     → Mobile menu auto-closes
     → Highlight current section (visual indicator)
```

---

## 📈 Success Metrics & KPIs

### Primary KPIs
1. **Conversion Rate** - Target: 5-10% (visitor → form submit/WhatsApp)
2. **Page Views** - Target: +20% MoM
3. **Average Session Duration** - Target: > 2 minutes
4. **Bounce Rate** - Target: < 40%

### Secondary KPIs
1. **Traffic Source Breakdown** - Organic, Direct, Social, Referral
2. **Mobile vs Desktop Traffic** - Monitor 50/50 split
3. **CTR (Click-Through Rate)** - Buttons & links
4. **Social Link Clicks** - Instagram & WhatsApp engagement

### Monitoring Tools
- Google Analytics 4
- Google Search Console
- Hotjar (optional - heatmaps)
- PageSpeed Insights

---

## 🔄 Content & Maintenance

### Content Ownership
- **Overall:** Kepala Sekolah / Marketing Team
- **Jurusan Info:** Program Coordinators
- **Testimoni:** Student Affairs
- **Contact Info:** Administration

### Update Schedule
- Testimoni: Quarterly (setiap 3 bulan)
- Program Info: Annually atau saat ada perubahan
- Social Links: Real-time (jika perubahan)
- Contact: Real-time maintenance

### Content Guidelines
- Bahasa: Indonesian (formal/professional)
- Tone: Inspirational, professional, welcoming
- Length: Concise, scannable text
- Images: High quality, school-branded

---

## 🚀 Deployment & Launch

### Pre-Launch Checklist
- [ ] QA testing (desktop, tablet, mobile)
- [ ] Performance testing (lighthouse, pagespeed)
- [ ] Accessibility audit (WCAG compliance)
- [ ] Cross-browser testing
- [ ] Link verification (internal & external)
- [ ] SEO meta tags verified
- [ ] Analytics setup (GA4, GTM if needed)
- [ ] Contact forms tested
- [ ] Social links tested
- [ ] Mobile responsiveness verified

### Deployment Steps
1. Build production version (`npm run build`)
2. Test in staging environment
3. Deploy to production hosting
4. Verify live site
5. Submit to Google Search Console
6. Monitor for errors (24-48 hours)

### Post-Launch
- Monitor analytics
- Gather user feedback
- Track conversion metrics
- Plan iterations/improvements

---

## 🔮 Future Enhancements (Phase 2+)

### Short-term (3-6 months)
- [ ] Blog section untuk artikel/berita sekolah
- [ ] Photo gallery dari kegiatan sekolah
- [ ] Alumni success stories (case studies)
- [ ] Virtual tour 360°
- [ ] FAQ section

### Medium-term (6-12 months)
- [ ] Events calendar
- [ ] Online student portal login
- [ ] Payment integration untuk pendaftaran online
- [ ] Multi-language support (English)
- [ ] Chatbot untuk FAQ automation

### Long-term (12+ months)
- [ ] Mobile app (iOS/Android)
- [ ] Learning management integration
- [ ] Video testimonials
- [ ] Advanced analytics dashboard
- [ ] SEO content hub

---

## 📋 Version History

| Version | Date | Status | Changes |
|---------|------|--------|---------|
| 1.0 | May 2026 | Active | Initial release |

---

## 👤 Sign-off

**Approved by:**
- Project Owner: SMK Budi Bakti Ciwidey
- Lead Developer: Spark Industry
- Date: May 26, 2026

---

**Document Control:** This is a living document. Updates will be tracked in the version history above.

**Last Updated:** May 26, 2026
