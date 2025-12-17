# NOTE — CSS-Only Testimonial Carousel

Catatan belajar dari project ini. Fokus pada **konsep penting & transferable skill**, bukan sekadar hasil visual.

---

## 1. CSS-Only Carousel (Tanpa JavaScript)

### Yang baru
- Carousel bisa dibuat **tanpa JS** menggunakan `@keyframes`
- Slide dipindahkan dengan `transform: translateX()`

### Kenapa penting
- Mengurangi kompleksitas
- Lebih ringan & mudah dipahami
- Cocok untuk landing page statis / marketing site

### Inti konsep
```css
@keyframes slide {
  0%, 25%   { transform: translateX(0%); }
  33%, 58%  { transform: translateX(-100%); }
  66%, 91%  { transform: translateX(-200%); }
}

2. Pause Animation on Hover
Yang baru

Animasi bisa dihentikan tanpa JS

Konsep kunci
.carousel-viewport:hover .carousel-track {
  animation-play-state: paused;
}

Kenapa penting

UX lebih manusiawi

User bisa membaca konten tanpa terganggu

3. Track vs Viewport (Arsitektur Carousel)
Yang baru

Memisahkan:

viewport → area yang terlihat

track → elemen yang bergerak

Struktur mental
viewport (overflow hidden)
└── track (animated)
    ├── slide
    ├── slide
    └── slide

Kenapa penting

Mencegah shadow kepotong

Struktur ini dipakai di banyak carousel production

4. Ambient Shadow (Bukan Shadow Kasar)
Yang baru

Shadow tidak harus hitam & besar

Pakai shadow lembut berlapis (ambient)

Contoh
box-shadow:
  0 12px 24px rgba(15, 23, 42, 0.08),
  0 4px 8px rgba(15, 23, 42, 0.04);

Kenapa penting

UI terasa menyatu dengan background

Dipakai di SaaS modern (Stripe, Vercel, Linear)

5. Visual Cohesion (Nyatu dengan Background)
Yang baru

Card perlu “transisi visual” ke background

Bukan sekadar ganti warna

Teknik yang dipakai

Gradient background section

Soft halo dengan pseudo-element (::after)

Shadow yang natural

Insight penting

UI bagus bukan soal kontras tinggi,
tapi bagaimana elemen bertemu dengan background.

6. Pseudo-element untuk UI Depth
Yang baru

::before / ::after bukan cuma dekorasi

Bisa dipakai untuk depth & layering

Contoh penggunaan

Quote mark besar

Ambient glow di bawah carousel

7. Indicator Dots Sinkron Animasi
Yang baru

Dots bisa dianimasikan tanpa JS

Sinkron dengan slide menggunakan animation-delay

Konsep kunci
.dots span:nth-child(2) {
  animation-delay: 5s;
}

8. Kenapa Project Ini Penting

Project ini melatih:

Cara berpikir component-based

CSS sebagai tool UI engineering, bukan styling doang

Pemisahan layout, motion, dan visual hierarchy

Ini bukan beginner CSS, tapi:

early–mid frontend engineering fundamentals

9. Hal yang Bisa Di-upgrade Selanjutnya

Opsional (kalau mau lanjut):

Dark mode dengan CSS variables

Peek next slide (sebagian slide berikutnya terlihat)

Fade + slide hybrid animation

Extract carousel jadi reusable component 