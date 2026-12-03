# RotaFleet - Fleet Management Dashboard

Website manajemen fleet yang dibangun berdasarkan desain Figma dengan HTML, CSS, dan JavaScript murni.

## 📁 Struktur Project

```
RotaFleet/
├── login.html          # Halaman login/welcome
├── dashboard.html      # Halaman dashboard overview
├── css/
│   └── style.css       # Styling untuk semua halaman
├── js/
│   ├── main.js         # JavaScript untuk interaksi
│   └── charts.js       # Konfigurasi Chart.js
├── Dashboard.png       # Design reference
└── Enable input fields.png
```

## 🚀 Cara Menjalankan

1. **Buka halaman login:**
   - Buka file `login.html` di browser
   - Atau double-click file tersebut

2. **Login:**
   - Masukkan email dan password apa saja
   - Klik tombol "Sign in"
   - Akan redirect ke dashboard

3. **Lihat Dashboard:**
   - Atau langsung buka `dashboard.html` untuk melihat dashboard

## ✨ Fitur

### Halaman Login
- ✅ Form login dengan email & password
- ✅ Toggle password visibility
- ✅ Remember me checkbox
- ✅ Fleet overview preview dengan status bar
- ✅ Responsive design

### Halaman Dashboard
- ✅ Sidebar navigation dengan menu lengkap
- ✅ 4 Kartu statistik utama (Total Vehicles, Active Fleet, Fuel Efficiency, Driver Score)
- ✅ Fleet Status chart (bar chart) menggunakan Chart.js
- ✅ Distance Trends chart (line chart)
- ✅ Operational Alerts dengan 5 alert berbeda (critical, warning, info)
- ✅ Driver Scoreboard
- ✅ Responsive design

## 🎨 Design System

### Warna
- **Primary:** `#4169E1` (Royal Blue)
- **Success:** `#10B981` (Green)
- **Warning:** `#F59E0B` (Amber)
- **Danger:** `#EF4444` (Red)
- **Text Primary:** `#1A1A2E`
- **Text Secondary:** `#6B7280`
- **Background:** `#F3F4F6`

### Typography
- Font: Inter (fallback: system fonts)
- Sizes: 12px - 44px tergantung elemen

## 📦 Dependencies

- **Chart.js v4.4.0** - Untuk membuat charts (di-load via CDN)

```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
```

## 🔧 Customization

### Mengubah Data Chart

Edit file `js/charts.js`:

```javascript
// Fleet Status data
data: [118, 14, 5, 5]  // [Active, Idle, Warning, Offline]

// Distance Trends data
const data = [3200, 3400, 2800, 3600, 3800, 2400, 2100];
```

### Mengubah Alert

Edit `dashboard.html` di section `.alerts-list`:

```html
<div class="alert-item alert-critical">
    <div class="alert-title">Your alert title</div>
    <div class="alert-details">Your alert details</div>
</div>
```

Alert types: `alert-critical`, `alert-warning`, `alert-info`

## 📱 Responsive Breakpoints

- **Desktop:** > 1100px (4-column stats grid)
- **Tablet:** 768px - 1100px (2-column stats grid)
- **Mobile:** < 768px (sidebar hidden, 1-column layout)

## 🎯 Next Steps

Beberapa improvement yang bisa dilakukan:

1. **Backend Integration:**
   - Connect ke API untuk data real-time
   - Implementasi authentication yang proper

2. **Fitur Tambahan:**
   - Live tracking map
   - Detail view untuk vehicles & drivers
   - Reports & analytics export
   - Settings page

3. **UI Enhancement:**
   - Dark mode toggle
   - Custom date range picker
   - Filter functionality untuk charts
   - Search & sort untuk alerts

4. **Performance:**
   - Lazy loading untuk images
   - Optimize chart rendering
   - Add loading states

## 📝 Notes

- Project ini menggunakan HTML, CSS, dan JavaScript murni (vanilla)
- Tidak ada framework frontend (React, Vue, dll)
- Charts menggunakan Chart.js library
- Semua data adalah dummy/fictional untuk demo purposes

## 🙋‍♂️ Support

Untuk pertanyaan atau bantuan lebih lanjut, silakan hubungi developer.

---

© 2026 RotaFleet. All rights reserved.
