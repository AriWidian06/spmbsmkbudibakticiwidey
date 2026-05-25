# SMK Budi Bakti Ciwidey - Landing Page

Website landing page resmi untuk Sekolah Menengah Kejuruan (SMK) Budi Bakti Ciwidey. Dibangun dengan teknologi modern untuk memberikan pengalaman pengguna terbaik di semua perangkat.

## 📋 Daftar Isi

- [Fitur](#fitur)
- [Teknologi](#teknologi)
- [Instalasi](#instalasi)
- [Pengembangan](#pengembangan)
- [Build & Produksi](#build--produksi)
- [Struktur Proyek](#struktur-proyek)
- [Kontribusi](#kontribusi)
- [Lisensi](#lisensi)

## ✨ Fitur

- **Responsive Design** - Sempurna di desktop, tablet, dan mobile
- **Mobile Navigation** - Menu hamburger yang elegan untuk perangkat mobile
- **Fast Performance** - Optimized dengan Vite untuk loading cepat
- **Modern Styling** - Tailwind CSS untuk desain yang konsisten dan indah
- **SEO Friendly** - Struktur HTML semantik dan meta tags
- **Smooth Scrolling** - Navigasi halaman yang smooth
- **Social Integration** - Link langsung ke Instagram dan WhatsApp

### Halaman Utama

- **Beranda** - Hero section dengan CTA button
- **Jurusan** - Showcase tiga program keahlian (BRP, PPLG, DKV)
- **Testimoni** - Testimonial dari siswa dan statistik sekolah
- **Daftar** - Call-to-action untuk pendaftaran online atau via WhatsApp

## 🛠️ Teknologi

- **Vite** v8.0.12 - Build tool dan dev server
- **Tailwind CSS** v4.3.0 - Utility-first CSS framework
- **@tailwindcss/vite** v4.3.0 - Vite plugin untuk Tailwind
- **HTML5** - Markup semantik
- **Vanilla JavaScript** - Interaktivitas tanpa framework

## 📦 Instalasi

### Prasyarat

- Node.js >= 16.x
- npm >= 8.x atau yarn >= 3.x

### Setup Lokal

```bash
# Clone repository
git clone <repository-url>
cd vite.spmb_bbc

# Install dependencies
npm install

# Start development server
npm run dev

# Akses di browser
# http://localhost:5173
```

## 🚀 Pengembangan

### Commands Tersedia

```bash
# Development server dengan hot reload
npm run dev

# Build untuk production
npm run build

# Preview build lokal
npm run preview
```

### Struktur File

```
vite.spmb_bbc/
├── index.html              # Main HTML file
├── src/
│   ├── main.js            # Entry point (legacy - untuk setup Vite)
│   ├── style.css          # Custom styles
│   ├── global.css         # Global Tailwind import
│   └── assets/            # Images dan static files
├── Pictures/              # Image resources
│   ├── logo bubaci.jpeg   # School logo
│   ├── siswa.jpeg         # Hero image
│   ├── br.jpg             # BRP program image
│   ├── rpl.jpg            # PPLG program image
│   ├── dkv.jpg            # DKV program image
│   └── ...                # Supporting images
├── public/                # Static files
├── package.json           # Project metadata
├── vite.config.ts         # Vite configuration
└── README.md              # This file
```

## 🏗️ Build & Produksi

### Production Build

```bash
npm run build
```

Output akan tersimpan di folder `dist/` siap untuk deployment.

### Optimisasi

- Minified CSS dan JavaScript
- Image optimization otomatis oleh Vite
- Efficient asset hashing untuk caching

### Deployment

File di folder `dist/` dapat di-deploy ke:
- Static hosting (GitHub Pages, Netlify, Vercel)
- Web server (Nginx, Apache)
- CMS atau platform hosting lainnya

## 📂 Struktur Proyek

```
src/
├── global.css         # Tailwind CSS import
├── style.css          # Custom styles
├── main.js           # Legacy entry point
└── assets/           # Static assets

Pictures/            # Image resources
├── logo bubaci.jpeg
├── siswa.jpeg
├── br.jpg           # Business & Retail Program
├── rpl.jpg          # Programming & Software Development
├── dkv.jpg          # Graphic & Multimedia Design
├── kunjin.jpg       # Industrial visit icon
├── pkl.jpg          # Internship icon
└── ujikom.jpg       # Competency exam icon
```

## 🎨 Customization

### Warna Brand

Edit warna di `index.html` dalam tailwind config:

```html
<script type="tailwind-config">
  tailwind.config = {
    theme: {
      extend: {
        colors: {
          brandBlue: '#0A2540',
          brandPrimary: '#1E3A8A',
          brandRed: '#E11D48',
          brandYellow: '#FDE047',
        }
      }
    }
  }
</script>
```

### Links & Social Media

Perbarui di footer section:
- Instagram: `index.html` line ~289
- WhatsApp: `index.html` line ~290
- Form pendaftaran: `index.html` line ~240

## 🤝 Kontribusi

1. Fork repository
2. Buat branch fitur (`git checkout -b feature/improvement`)
3. Commit changes (`git commit -am 'Add improvement'`)
4. Push ke branch (`git push origin feature/improvement`)
5. Buat Pull Request

### Coding Standards

- Gunakan semantic HTML
- Ikuti Tailwind CSS utility-first approach
- Mobile-first responsive design
- Minimal custom CSS
- Aksesibilitas prioritas

## 📄 Lisensi

Proyek ini dilindungi hak cipta oleh SMK Budi Bakti Ciwidey. 
Penggunaan komersial tanpa izin dilarang.

## 📞 Kontak & Support

- **Instagram**: [@info.smkbudibakticiwidey](https://www.instagram.com/info.smkbudibakticiwidey)
- **WhatsApp**: [Hubungi sekolah](https://wa.me/6285285648525)
- **Website**: [SMK Budi Bakti Ciwidey](https://smkbudibakticiwidey.sch.id)

## 🐛 Issue Reporting

Jika menemukan bug atau issue, silakan buat issue di repository.

---

**Dikembangkan dengan ❤️ oleh Spark Industry**

*Last Updated: May 26, 2026*
