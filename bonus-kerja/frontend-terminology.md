# 🛠️ Frontend Development Terminology

## 🎯 Tujuan
- Menguasai istilah teknis frontend development
- Mampu menjelaskan konsep teknis dalam bahasa Inggris
- Berpartisipasi dalam diskusi teknis dengan percaya diri
- Memahami jargon industri frontend

## 🌐 Web Fundamentals

### HTML & DOM
- **HTML (HyperText Markup Language)** - Bahasa markup untuk struktur web
- **DOM (Document Object Model)** - Representasi programatik dari dokumen HTML
- **Element** - Komponen dasar HTML (div, span, button, etc.)
- **Attribute** - Properti elemen HTML (class, id, src, etc.)
- **Semantic HTML** - HTML yang bermakna dan mudah dipahami
- **Accessibility (a11y)** - Kemudahan akses untuk pengguna disabilitas

### CSS & Styling
- **CSS (Cascading Style Sheets)** - Bahasa untuk styling web
- **Selector** - Cara memilih elemen untuk styling
- **Property** - Sifat yang diubah (color, font-size, etc.)
- **Value** - Nilai dari property (red, 16px, etc.)
- **Box Model** - Model kotak CSS (content, padding, border, margin)
- **Flexbox** - Layout model satu dimensi
- **CSS Grid** - Layout model dua dimensi
- **Responsive Design** - Desain yang menyesuaikan ukuran layar

## ⚛️ React & Modern Frameworks

### React Core Concepts
- **Component** - Unit UI yang dapat digunakan kembali
- **Props** - Data yang diteruskan ke component
- **State** - Data internal component yang dapat berubah
- **Hook** - Fungsi untuk menggunakan state dan lifecycle di functional component
- **JSX** - Sintaks untuk menulis HTML dalam JavaScript
- **Virtual DOM** - Salinan ringan dari DOM untuk optimasi

### React Hooks
- **useState** - Hook untuk state lokal
- **useEffect** - Hook untuk side effects
- **useContext** - Hook untuk context API
- **useRef** - Hook untuk referensi DOM
- **useMemo** - Hook untuk memoization
- **useCallback** - Hook untuk memoization function

### Component Types
- **Functional Component** - Component berbasis fungsi
- **Class Component** - Component berbasis class
- **Higher-Order Component (HOC)** - Pattern untuk menambah fungsionalitas
- **Custom Hook** - Hook yang dibuat sendiri
- **Presentational Component** - Component untuk UI murni
- **Container Component** - Component untuk logic dan data

## 🎨 Styling & Design

### CSS Frameworks & Libraries
- **Bootstrap** - Framework CSS populer
- **Tailwind CSS** - Utility-first CSS framework
- **Styled Components** - CSS-in-JS library
- **CSS Modules** - CSS dengan scope lokal
- **Sass/SCSS** - Preprocessor CSS
- **CSS-in-JS** - Menulis CSS dalam JavaScript

### Design Systems
- **Design System** - Sistem desain yang konsisten
- **Component Library** - Kumpulan komponen yang dapat digunakan kembali
- **Design Token** - Variabel desain (warna, font, spacing)
- **Style Guide** - Panduan styling
- **UI Kit** - Kumpulan elemen UI

## 🚀 Performance & Optimization

### Performance Metrics
- **Core Web Vitals** - Metrik performa web utama
- **LCP (Largest Contentful Paint)** - Waktu loading konten terbesar
- **FID (First Input Delay)** - Delay input pertama
- **CLS (Cumulative Layout Shift)** - Pergeseran layout kumulatif
- **TTFB (Time to First Byte)** - Waktu ke byte pertama
- **FCP (First Contentful Paint)** - Waktu ke konten pertama

### Optimization Techniques
- **Code Splitting** - Memecah bundle menjadi chunk kecil
- **Lazy Loading** - Loading komponen saat dibutuhkan
- **Tree Shaking** - Menghapus kode yang tidak digunakan
- **Minification** - Mengompres kode
- **Caching** - Menyimpan data untuk akses cepat
- **CDN (Content Delivery Network)** - Jaringan pengiriman konten

## 🧪 Testing & Quality

### Testing Types
- **Unit Testing** - Testing fungsi individual
- **Integration Testing** - Testing interaksi antar komponen
- **End-to-End Testing** - Testing alur lengkap aplikasi
- **Visual Regression Testing** - Testing perubahan visual
- **Accessibility Testing** - Testing aksesibilitas

### Testing Tools
- **Jest** - Testing framework JavaScript
- **React Testing Library** - Library testing React
- **Cypress** - Tool testing end-to-end
- **Storybook** - Tool untuk development komponen
- **Lighthouse** - Tool audit performa dan aksesibilitas

## 🔧 Build Tools & Development

### Build Tools
- **Webpack** - Module bundler
- **Vite** - Build tool modern yang cepat
- **Babel** - JavaScript compiler
- **ESLint** - Linter untuk JavaScript
- **Prettier** - Code formatter
- **TypeScript** - Superset JavaScript dengan type checking

### Development Tools
- **Chrome DevTools** - Tool debugging browser
- **React Developer Tools** - Extension untuk debugging React
- **Redux DevTools** - Tool debugging Redux
- **VS Code** - Code editor populer
- **Git** - Version control system

## 📱 Mobile & Progressive Web Apps

### Mobile Development
- **Responsive Design** - Desain yang responsif
- **Mobile-First** - Pendekatan desain mobile terlebih dahulu
- **Touch-Friendly** - Ramah untuk sentuhan
- **Viewport** - Area tampilan di perangkat

### Progressive Web Apps (PWA)
- **Service Worker** - Script yang berjalan di background
- **Manifest** - File konfigurasi PWA
- **Offline Support** - Dukungan offline
- **Push Notifications** - Notifikasi push
- **App Shell** - Struktur dasar aplikasi

## 🔒 Security & Best Practices

### Security Concepts
- **XSS (Cross-Site Scripting)** - Serangan injeksi script
- **CSRF (Cross-Site Request Forgery)** - Serangan pemalsuan request
- **Content Security Policy (CSP)** - Kebijakan keamanan konten
- **HTTPS** - Protokol komunikasi aman
- **Input Validation** - Validasi input pengguna

### Best Practices
- **DRY (Don't Repeat Yourself)** - Jangan mengulang kode
- **SOLID Principles** - Prinsip desain software
- **Clean Code** - Kode yang bersih dan mudah dibaca
- **Code Review** - Review kode oleh tim
- **Documentation** - Dokumentasi kode dan API

## 🗣️ Technical Discussion Phrases

### Explaining Concepts
- **"This component follows the single responsibility principle..."**
- **"We're using a custom hook to manage the form state..."**
- **"The performance issue is caused by unnecessary re-renders..."**
- **"We need to implement proper error boundaries..."**

### Discussing Solutions
- **"I suggest we refactor this into smaller components..."**
- **"We could optimize this by implementing memoization..."**
- **"Let's consider using a different state management approach..."**
- **"We should add proper TypeScript types for better type safety..."**

### Code Review Comments
- **"This looks good, but we could improve the naming..."**
- **"Consider extracting this logic into a custom hook..."**
- **"We should add error handling for this edge case..."**
- **"The component structure could be more modular..."**

## 📚 Common Frontend Patterns

### State Management
- **Flux** - Pattern arsitektur untuk state management
- **Redux** - Library state management populer
- **Context API** - State management bawaan React
- **Zustand** - State management library ringan
- **Recoil** - State management library Facebook

### Design Patterns
- **Observer Pattern** - Pattern untuk event handling
- **Factory Pattern** - Pattern untuk membuat objek
- **Singleton Pattern** - Pattern untuk instance tunggal
- **Decorator Pattern** - Pattern untuk menambah fungsionalitas

## 🎯 Interview Questions & Answers

### Technical Questions
**Q: Explain the difference between state and props**
**A:** "State is internal data that can change over time and triggers re-renders. Props are external data passed from parent to child components and are read-only."

**Q: What is the Virtual DOM?**
**A:** "The Virtual DOM is a lightweight copy of the actual DOM. React uses it to compare changes and update only the necessary parts of the real DOM, making applications faster."

**Q: How do you handle performance issues?**
**A:** "I use React.memo for component memoization, useMemo for expensive calculations, useCallback for function memoization, and implement code splitting for bundle optimization."

---

**Tips: Practice using these terms in conversations and code reviews. Understanding the terminology helps you communicate more effectively with your team! 🚀**
