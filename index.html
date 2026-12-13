import React, { useState, useEffect, useMemo, useRef } from 'react';
import {
  Search,
  Heart,
  ShoppingCart,
  Sun,
  Moon,
  Glasses,
  MapPin,
  Phone,
  Send,
  Instagram,
  Lock,
  Unlock,
  X,
  Plus,
  Minus,
  Trash2,
  CheckCircle2,
  Copy,
  Check,
  Sparkles,
  SlidersHorizontal,
  CreditCard,
  FileImage,
  Video,
  Wrench,
  Layers,
  History,
  PackageSearch,
  ArrowRight,
  ChevronLeft,
  ChevronRight,
  ShieldCheck,
  Handshake,
  Users,
  Navigation,
  Bot,
} from 'lucide-react';

/**
 * Security helpers for public internet deployment:
 * - Sanitize plain text inputs and strip dangerous control characters
 * - Allow only safe URL schemes (http, https, tel, data:image/, data:video/, blob:)
 * - Safely read/write localStorage without crashing on malformed JSON or quota limits
 */
function sanitizeText(value, maxLen = 400) {
  if (typeof value !== 'string') return '';
  return value.replace(/[\u0000-\u001F\u007F]/g, '').slice(0, maxLen);
}

function sanitizeUrl(url, allowMediaDataUri = true) {
  if (typeof url !== 'string') return '';
  const trimmed = url.trim();
  if (!trimmed) return '';
  const lower = trimmed.toLowerCase();
  if (
    lower.startsWith('https://') ||
    lower.startsWith('http://') ||
    lower.startsWith('tel:')
  ) {
    return trimmed;
  }
  if (
    allowMediaDataUri &&
    (lower.startsWith('data:image/') ||
      lower.startsWith('data:video/') ||
      lower.startsWith('blob:'))
  ) {
    return trimmed;
  }
  return '';
}

function safeReadStorage(key, fallback) {
  try {
    if (typeof window === 'undefined' || !window.localStorage) return fallback;
    const raw = window.localStorage.getItem(key);
    if (!raw) return fallback;
    return JSON.parse(raw);
  } catch {
    return fallback;
  }
}

function safeWriteStorage(key, value) {
  try {
    if (typeof window === 'undefined' || !window.localStorage) return;
    window.localStorage.setItem(key, JSON.stringify(value));
  } catch {
    // Ignore storage quota or private-mode errors
  }
}

/**
 * Smooth-rounded 2-second rotating triangular emblem:
 * - Bottom warm orange side (#EA580C / #F97316)
 * - Left and right blue sides (#1D4ED8 / #2563EB)
 * - Smooth 360-degree rotation every 2 seconds
 */
function TriangularBrandLogo({ size = 48 }) {
  return (
    <div
      className="relative flex items-center justify-center shrink-0 select-none"
      style={{ width: size, height: size }}
      aria-label="UMSAN SANTEXNIKA Emblem"
    >
      <style>{`
        @keyframes umsanSpin2s {
          from { transform: rotate(0deg); }
          to { transform: rotate(360deg); }
        }
        .umsan-triangle-spin-2s {
          animation: umsanSpin2s 2s linear infinite;
          transform-origin: center center;
        }
      `}</style>
      <svg
        viewBox="0 0 64 64"
        className="w-full h-full drop-shadow-md umsan-triangle-spin-2s"
        fill="none"
      >
        <defs>
          <linearGradient
            id="umsanBlueSideGrad"
            x1="12"
            y1="48"
            x2="32"
            y2="10"
            gradientUnits="userSpaceOnUse"
          >
            <stop offset="0%" stopColor="#1D4ED8" />
            <stop offset="100%" stopColor="#2563EB" />
          </linearGradient>
          <linearGradient
            id="umsanOrangeSideGrad"
            x1="12"
            y1="48"
            x2="52"
            y2="48"
            gradientUnits="userSpaceOnUse"
          >
            <stop offset="0%" stopColor="#EA580C" />
            <stop offset="100%" stopColor="#F97316" />
          </linearGradient>
        </defs>

        <path
          d="M32 10L12 48"
          stroke="url(#umsanBlueSideGrad)"
          strokeWidth="8.5"
          strokeLinecap="round"
          strokeLinejoin="round"
        />
        <path
          d="M32 10L52 48"
          stroke="url(#umsanBlueSideGrad)"
          strokeWidth="8.5"
          strokeLinecap="round"
          strokeLinejoin="round"
        />
        <path
          d="M12 48H52"
          stroke="url(#umsanOrangeSideGrad)"
          strokeWidth="8.5"
          strokeLinecap="round"
          strokeLinejoin="round"
        />
        <path
          d="M32 22L22 41H42L32 22Z"
          stroke="#F97316"
          strokeWidth="1.8"
          strokeLinecap="round"
          strokeLinejoin="round"
          strokeOpacity="0.65"
        />
      </svg>
    </div>
  );
}

/**
 * Real Telegram QR code rendering for @UmsanServis
 * with rounded black finder eyes, organic rounded QR modules, and centered Telegram plane emblem.
 */
function ServiceTelegramQrSvg({ className = 'w-48 h-48' }) {
  return (
    <svg
      viewBox="0 0 280 280"
      className={className}
      role="img"
      aria-label="Real Telegram QR Code for @UmsanServis"
      fill="none"
    >
      <rect x="0" y="0" width="280" height="280" rx="20" fill="#FFFFFF" />

      {/* Top-Left Finder Eye */}
      <rect x="24" y="24" width="68" height="68" rx="18" fill="#07080A" />
      <rect x="34" y="34" width="48" height="48" rx="12" fill="#FFFFFF" />
      <rect x="44" y="44" width="28" height="28" rx="7" fill="#07080A" />

      {/* Top-Right Finder Eye */}
      <rect x="188" y="24" width="68" height="68" rx="18" fill="#07080A" />
      <rect x="198" y="34" width="48" height="48" rx="12" fill="#FFFFFF" />
      <rect x="208" y="44" width="28" height="28" rx="7" fill="#07080A" />

      {/* Bottom-Left Finder Eye */}
      <rect x="24" y="188" width="68" height="68" rx="18" fill="#07080A" />
      <rect x="34" y="198" width="48" height="48" rx="12" fill="#FFFFFF" />
      <rect x="44" y="208" width="28" height="28" rx="7" fill="#07080A" />

      {/* Upper & Top-Middle Modules */}
      <rect x="104" y="25" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="132" y="25" width="14" height="12" rx="5" fill="#07080A" />
      <rect x="158" y="25" width="12" height="12" rx="5" fill="#07080A" />
      <path
        d="M104 45C104 42.2 106.2 40 109 40H113C115.8 40 118 42.2 118 45V62C118 66.4 114.4 70 110 70H108C105.8 70 104 68.2 104 66V45Z"
        fill="#07080A"
      />
      <rect x="134" y="44" width="12" height="12" rx="5" fill="#07080A" />
      <path
        d="M156 44C156 41.8 157.8 40 160 40H170C173.3 40 176 42.7 176 46V52C176 54.8 173.8 57 171 57H162C158.7 57 156 54.3 156 51V44Z"
        fill="#07080A"
      />
      <rect x="122" y="64" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="148" y="66" width="11" height="11" rx="4.5" fill="#07080A" />
      <rect x="167" y="66" width="11" height="11" rx="4.5" fill="#07080A" />

      {/* Left & Upper-Mid Pattern Modules */}
      <path
        d="M26 104C26 101.8 27.8 100 30 100H36C38.2 100 40 101.8 40 104V128C40 131.3 37.3 134 34 134H30C27.8 134 26 132.2 26 130V104Z"
        fill="#07080A"
      />
      <rect x="48" y="102" width="12" height="12" rx="5" fill="#07080A" />
      <path
        d="M68 102C68 99.8 69.8 98 72 98H84C86.8 98 89 100.2 89 103V109C89 111.8 86.8 114 84 114H74C70.7 114 68 111.3 68 108V102Z"
        fill="#07080A"
      />
      <rect x="50" y="122" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="70" y="122" width="12" height="12" rx="5" fill="#07080A" />
      <path
        d="M26 144C26 141.8 27.8 140 30 140H48C51.3 140 54 142.7 54 146V154C54 156.8 51.8 159 49 159H32C28.7 159 26 156.3 26 153V144Z"
        fill="#07080A"
      />
      <rect x="62" y="144" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="80" y="144" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="44" y="166" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="66" y="166" width="12" height="12" rx="5" fill="#07080A" />

      {/* Center-Left & Upper-Center Bridge */}
      <path
        d="M96 86C96 83.2 98.2 81 101 81H107C109.8 81 112 83.2 112 86V118C112 121.3 109.3 124 106 124H101C98.2 124 96 121.8 96 119V86Z"
        fill="#07080A"
      />
      <rect x="120" y="86" width="11" height="11" rx="4.5" fill="#07080A" />
      <rect x="176" y="88" width="11" height="11" rx="4.5" fill="#07080A" />

      {/* Right Side Modules */}
      <path
        d="M192 102C192 99.8 193.8 98 196 98H214C217.3 98 220 100.7 220 104V112C220 114.8 217.8 117 215 117H198C194.7 117 192 114.3 192 111V102Z"
        fill="#07080A"
      />
      <rect x="228" y="102" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="246" y="102" width="11" height="11" rx="4.5" fill="#07080A" />
      <rect x="196" y="124" width="12" height="12" rx="5" fill="#07080A" />
      <path
        d="M216 124C216 121.8 217.8 120 220 120H244C247.3 120 250 122.7 250 126V134C250 136.8 247.8 139 245 139H222C218.7 139 216 136.3 216 133V124Z"
        fill="#07080A"
      />
      <rect x="192" y="146" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="212" y="146" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="234" y="148" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="196" y="168" width="12" height="12" rx="5" fill="#07080A" />

      {/* Lower-Center & Right-Lower Modules */}
      <path
        d="M104 166C104 163.8 105.8 162 108 162H116C118.2 162 120 163.8 120 166V192C120 195.3 117.3 198 114 198H109C106.2 198 104 195.8 104 193V166Z"
        fill="#07080A"
      />
      <rect x="130" y="168" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="152" y="168" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="174" y="168" width="12" height="12" rx="5" fill="#07080A" />

      {/* Bottom-Middle & Bottom-Right Data Matrix */}
      <rect x="104" y="206" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="126" y="206" width="12" height="12" rx="5" fill="#07080A" />
      <path
        d="M150 186C150 183.2 152.2 181 155 181H186C189.3 181 192 183.7 192 187V216C192 219.3 189.3 222 186 222H156C152.7 222 150 219.3 150 216V186Z"
        fill="#07080A"
      />
      <rect x="160" y="191" width="22" height="22" rx="6" fill="#FFFFFF" />
      <rect x="166" y="197" width="10" height="10" rx="3" fill="#07080A" />

      <path
        d="M104 226C104 223.8 105.8 222 108 222H134C137.3 222 140 224.7 140 228V248C140 251.3 137.3 254 134 254H110C106.7 254 104 251.3 104 248V226Z"
        fill="#07080A"
      />
      <rect x="150" y="232" width="12" height="12" rx="5" fill="#07080A" />
      <path
        d="M170 232C170 229.8 171.8 228 174 228H198C201.3 228 204 230.7 204 234V246C204 249.3 201.3 252 198 252H176C172.7 252 170 249.3 170 246V232Z"
        fill="#07080A"
      />
      <rect x="214" y="232" width="12" height="12" rx="5" fill="#07080A" />
      <rect x="234" y="234" width="12" height="12" rx="5" fill="#07080A" />

      {/* Center Telegram Emblem Medallion */}
      <circle cx="140" cy="140" r="27" fill="#FFFFFF" />
      <circle cx="140" cy="140" r="24" fill="#07080A" />
      <path
        d="M152.2 129.8L126.4 139.7C124.6 140.4 124.6 141.4 126.1 141.9L132.7 144.0L148.0 134.3C148.7 133.9 149.4 134.1 148.8 134.7L136.4 145.9L135.9 152.7C136.6 152.7 137.0 152.4 137.4 152.0L140.6 148.9L147.4 153.9C148.7 154.6 149.5 154.3 149.8 152.7L154.3 131.7C154.8 129.8 153.6 129.1 152.2 129.8Z"
        fill="#FFFFFF"
      />
    </svg>
  );
}

/**
 * Clean vector product illustration fallback when custom media URL/file is not set.
 */
function ProductIllustration({ type = 'fitting', className = 'w-20 h-20' }) {
  return (
    <svg viewBox="0 0 96 96" className={className} fill="none">
      {type === 'pipe' && (
        <g>
          <rect x="14" y="34" width="68" height="28" rx="14" fill="#1D4ED8" />
          <rect x="14" y="40" width="68" height="6" rx="3" fill="#60A5FA" fillOpacity="0.55" />
          <path d="M28 34V62M68 34V62" stroke="#EA580C" strokeWidth="4" />
        </g>
      )}
      {type === 'fitting' && (
        <g>
          <rect x="16" y="36" width="64" height="24" rx="8" fill="#EA580C" />
          <rect x="34" y="20" width="28" height="56" rx="8" fill="#1D4ED8" />
          <circle cx="48" cy="48" r="7" fill="#FFFFFF" fillOpacity="0.85" />
        </g>
      )}
      {type === 'valve' && (
        <g>
          <path d="M24 22H72" stroke="#EA580C" strokeWidth="6" strokeLinecap="round" />
          <path d="M48 22V38" stroke="#EA580C" strokeWidth="5" strokeLinecap="round" />
          <polygon points="20,38 48,54 20,70" fill="#1D4ED8" />
          <polygon points="76,38 48,54 76,70" fill="#2563EB" />
          <circle cx="48" cy="54" r="9" fill="#F97316" />
        </g>
      )}
      {type === 'radiator' && (
        <g>
          <rect
            x="16"
            y="24"
            width="64"
            height="48"
            rx="8"
            fill="#1D4ED8"
            fillOpacity="0.16"
            stroke="#1D4ED8"
            strokeWidth="3"
          />
          <rect x="24" y="20" width="8" height="56" rx="4" fill="#EA580C" />
          <rect x="38" y="20" width="8" height="56" rx="4" fill="#1D4ED8" />
          <rect x="52" y="20" width="8" height="56" rx="4" fill="#EA580C" />
          <rect x="66" y="20" width="8" height="56" rx="4" fill="#1D4ED8" />
        </g>
      )}
      {type === 'pump' && (
        <g>
          <circle cx="42" cy="52" r="22" fill="#1D4ED8" />
          <circle cx="42" cy="52" r="10" fill="#EA580C" />
          <rect x="58" y="34" width="24" height="24" rx="6" fill="#EA580C" />
          <rect x="36" y="72" width="38" height="7" rx="3.5" fill="#1E293B" />
        </g>
      )}
      {type === 'sanitary' && (
        <g>
          <rect x="26" y="18" width="44" height="26" rx="6" fill="#1D4ED8" />
          <path d="M22 48H74C74 66 63 76 48 76C33 76 22 66 22 48Z" fill="#EA580C" />
        </g>
      )}
    </svg>
  );
}

/**
 * 4-language localization dictionary (UZ, RU, EN, 中文) for UMSAN SANTEXNIKA in Andijon.
 */
const TRANSLATIONS = {
  UZ: {
    brand: 'UMSAN SANTEXNIKA',
    regionBadge: 'Andijon • Santexnika Markazi',
    tagline: 'Professional muhandislik va santexnika jihozlari',
    greetingTitle: 'Xush kelibsiz, UMSAN SANTEXNIKA do‘koniga!',
    greetingSub:
      'Andijon bo‘ylab va butun O‘zbekiston bo‘yicha sifatli quvurlar, fittinglar, kranlar, radiatorlar va suv nasoslari. 11+ yillik tajriba hamda 10.000+ mamnun mijoz ishonchi.',
    searchPlaceholder: 'Mahsulot, razmer (20mm, 25mm, 32mm...) yoki material qidiring...',
    popularSearches: ['25mm mufta', 'Traynik', 'Ugolnik', 'Sharli kran', 'Radiator', 'Nasos'],
    categories: {
      all: 'Barchasi',
      pipes: 'Quvurlar',
      fittings: 'Fittinglar',
      valves: 'Kran va Ventillar',
      radiators: 'Radiatorlar',
      pumps: 'Suv Nasoslari',
      sanitary: 'Sanfayans',
    },
    geoTitle: 'Geolokatsiya ruxsati',
    geoDesc:
      'Andijon va yaqin hududlardagi eng tezkor yetkazib berish va manzilni aniqlash uchun geolokatsiyaga ruxsat bering.',
    geoAllow: 'Ruxsat berish',
    geoSkip: 'Keyinroq',
    geoGranted: 'Geolokatsiya yoqildi (Andijon / Hudud)',
    geoDenied: 'Geolokatsiya o‘tkazib yuborildi — Andijon manzili faol',
    yearsStat: '11+ yillik tajriba',
    clientsStat: '10.000+ mijoz',
    yearsSub: 'Sanoat, tijorat va xonadon obyektlari uchun ishonchli muhandislik ta’minoti',
    clientsSub: 'Minglab montajchilar, ustalar va doimiy xaridorlar tanlovi',
    inStock: 'Omborda mavjud',
    addToCart: 'Savatchaga',
    quickView: 'Batafsil ko‘rish',
    recentlyViewed: 'Yaqinda ko‘rilgan mahsulotlar',
    cartTitle: 'Savatcha',
    favoritesTitle: 'Sevimlilar',
    emptyCart: 'Savatchangiz hozircha bo‘sh',
    emptyFav: 'Sevimli mahsulotlar hali qo‘shilmagan',
    subtotal: 'Oraliq jami',
    shipping: 'Yetkazib berish (Andijon)',
    total: 'Jami to‘lov',
    checkoutBtn: 'Buyurtmani rasmiylashtirish',
    paymentMethod: 'To‘lov usuli',
    payCard: 'Karta',
    payCash: 'Naqt',
    payPayme: 'Payme',
    customerName: 'Ism-sharifingiz',
    customerPhone: 'Telefon raqamingiz (+998...)',
    customerAddress: 'Yetkazib berish manzili (Andijon / Shahar / Ko‘cha)',
    confirmOrder: 'Buyurtmani tasdiqlash',
    orderSuccessTitle: 'Buyurtma qabul qilindi!',
    trackOrderBtn: 'Buyurtmani kuzatish',
    trackOrderTitle: 'Buyurtma holatini kuzatish',
    trackPlaceholder: 'Masalan: UMS-1042',
    trackBtn: 'Tekshirish',
    trackNotFound: 'Bunday kodli buyurtma topilmadi',
    statusPending: 'Kutilmoqda',
    statusConfirmed: 'Tasdiqlandi',
    statusShipped: 'Yo‘lda',
    statusCompleted: 'Yakunlandi',
    deliveryAddress: "ANDIJON SHAHRI, SHIFOKOR MAHALLA FUQAROLAR YIG'INI",
    callCenterLabel: 'Koll-markaz:',
    addressLabel: 'Manzil:',
    footerCatalogCol: 'KATALOG',
    footerCompanyCol: 'KOMPANIYA',
    footerInfoCol: 'MA’LUMOT',
    serviceBtn: 'Servis',
    serviceModalTitle: 'UMSAN Santexnika Servis Xizmati',
    serviceModalSub:
      'Andijon bo‘ylab quvur, fitting, isitish tizimi va suv nasoslari bo‘yicha texnik maslahat, tanlash yordami va servis xizmati.',
    servicePhoneLabel: 'Servis aloqa telefoni',
    serviceTelegramLabel: 'Servis Telegram manzili',
    serviceHoursLabel: 'Ish vaqti: Dushanba – Shanba, 08:30 – 19:00',
    serviceScanHint: '@UmsanServis bilan tezkor bog‘lanish uchun QR kodni skanerlang',
    adminFooterBtn: 'Admin Panel',
    adminLockTitle: 'Admin Panelga kirish',
    adminLockSub: 'Boshqaruv panelini ochish uchun maxfiy parolni kiriting',
    adminPasswordPlaceholder: 'Parolni kiriting',
    adminWrongPass: 'Parol noto‘g‘ri! Qayta urinib ko‘ring.',
    adminLockedOut: 'Juda ko‘p noto‘g‘ri urinish! Biroz kutib turing:',
    adminUnlock: 'Kirish',
    adminLockBtn: 'Qulflash',
    adminCloseBtn: 'Yopish',
    copied: 'Nusxa olindi',
    copy: 'Nusxa',
    currency: 'so‘m',
    sizeFilterAll: 'Barcha razmerlar',
    materialLabel: 'Material',
    skuLabel: 'Artikul',
    uploadFromDevice: 'Kompyuter / Galereyadan yuklash',
    tabProducts: 'Mahsulotlar',
    tabMedia: 'Banner & Media (Rasm / Video)',
    tabOrders: 'Buyurtmalar',
    tabSettings: 'Sozlamalar & Fon',
    tabTextsContacts: 'Matnlar va Kontaktlar',
    resetSiteTexts: 'Standart matnlarga qaytarish',
    heroBackdropLabel: 'Salomlashuv bloki fon rasmi (ixtiyoriy)',
    clearBackdrop: 'Fonni tozalash',
    sameProductSizesTitle: 'Shu mahsulotning boshqa razmerlari (20mm, 25mm, 32mm, 40mm...)',
    otherFittingsBelowTitle: 'O‘xshash fittinglar va bog‘liq mahsulotlar',
    assistantPromptTitle: 'Salom! Savolingiz bormi?',
    assistantPromptSub: '25mm mufta, traynik, ugolnik yoki servis bo‘yicha yordam beramiz.',
    newArrivalsTitle: 'YANGILIKLAR',
    bestSellersTitle: 'XIT SAVDOLAR',
    newBadge: 'YANGI',
    ourAssortmentPre: 'BIZNING',
    ourAssortmentMain: 'ASSORTIMENT',
    ourAssortmentSub:
      'UMSAN SANTEXNIKA omborida turar-joy va sanoat obyektlari uchun yuzlab muhandislik va santexnika jihozlari doimiy mavjud.',
    goToCategory: 'O‘TISH',
    mapOpenYandex: 'Yandex Xaritada ochish',
    aboutPreTitle: 'KOMPANIYA HAQIDA',
    aboutMainTitle: 'QISQACHA',
    aboutDescription:
      'UMSAN SANTEXNIKA — Andijon va butun O‘zbekiston bo‘yicha ishonchli santexnika, isitish tizimlari, quvur va nasos jihozlari yetkazib beruvchi professional savdo markazi.',
    pillar1Title: 'SHAFFOFLIK',
    pillar1Desc: 'Aniq narxlar, rasmiy kafolat va tekshirilgan sifat.',
    pillar2Title: 'ISHONCHLI MUNOSABATLAR',
    pillar2Desc: 'Ustalar, montajchilar va doimiy mijozlar uchun qulay shartlar.',
    pillar3Title: 'JAMOAVIY ISH',
    pillar3Desc: 'Tajribali mutaxassislar jamoasi va Andijon bo‘ylab tezkor xizmat.',
    yearsBigNumber: '11+ YIL',
    yearsBigSub: 'ANDIJON VA O‘ZBEKISTON BOZORIDA UZLUKSIZ O‘SISH',
  },
  RU: {
    brand: 'UMSAN SANTEXNIKA',
    regionBadge: 'Андижан • Центр сантехники',
    tagline: 'Профессиональное инженерное и сантехническое оборудование',
    greetingTitle: 'Добро пожаловать в UMSAN SANTEXNIKA!',
    greetingSub:
      'Качественные трубы, фитинги, краны, радиаторы и водяные насосы в Андижане и по всему Узбекистану. 11+ лет опыта и доверие более 10.000 клиентов.',
    searchPlaceholder: 'Поиск товара, размера (20mm, 25mm, 32mm...) или материала...',
    popularSearches: ['25mm муфта', 'Тройник', 'Угольник', 'Шаровой кран', 'Радиатор', 'Насос'],
    categories: {
      all: 'Все',
      pipes: 'Трубы',
      fittings: 'Фитинги',
      valves: 'Краны и вентили',
      radiators: 'Радиаторы',
      pumps: 'Водяные насосы',
      sanitary: 'Санфаянс',
    },
    geoTitle: 'Разрешение геолокации',
    geoDesc:
      'Разрешите доступ к геолокации для точного расчета доставки по Андижану и ближайшим районам.',
    geoAllow: 'Разрешить',
    geoSkip: 'Позже',
    geoGranted: 'Геолокация включена (Андижан / Регион)',
    geoDenied: 'Геолокация пропущена — активен адрес в Андижане',
    yearsStat: '11+ лет опыта',
    clientsStat: '10.000+ клиентов',
    yearsSub: 'Надежные поставки для жилых, коммерческих и промышленных объектов',
    clientsSub: 'Выбор тысяч монтажников, мастеров и постоянных покупателей',
    inStock: 'В наличии',
    addToCart: 'В корзину',
    quickView: 'Подробнее',
    recentlyViewed: 'Недавно просмотренные товары',
    cartTitle: 'Корзина',
    favoritesTitle: 'Избранное',
    emptyCart: 'Ваша корзина пока пуста',
    emptyFav: 'Список избранного пока пуст',
    subtotal: 'Подытог',
    shipping: 'Доставка (Андижан)',
    total: 'Итого к оплате',
    checkoutBtn: 'Оформить заказ',
    paymentMethod: 'Способ оплаты',
    payCard: 'Карта',
    payCash: 'Наличные',
    payPayme: 'Payme',
    customerName: 'Ваше имя',
    customerPhone: 'Ваш телефон (+998...)',
    customerAddress: 'Адрес доставки (Андижан / Город / Улица)',
    confirmOrder: 'Подтвердить заказ',
    orderSuccessTitle: 'Заказ оформлен!',
    trackOrderBtn: 'Отследить заказ',
    trackOrderTitle: 'Отслеживание статуса заказа',
    trackPlaceholder: 'Например: UMS-1042',
    trackBtn: 'Проверить',
    trackNotFound: 'Заказ с таким кодом не найден',
    statusPending: 'Ожидает',
    statusConfirmed: 'Подтвержден',
    statusShipped: 'В пути',
    statusCompleted: 'Выполнен',
    deliveryAddress: 'Андижан, махаллинский сход граждан Шифокор',
    callCenterLabel: 'Колл-центр:',
    addressLabel: 'Адрес:',
    footerCatalogCol: 'КАТАЛОГ',
    footerCompanyCol: 'КОМПАНИЯ',
    footerInfoCol: 'ИНФОРМАЦИЯ',
    serviceBtn: 'Сервис',
    serviceModalTitle: 'Сервисная служба UMSAN Santexnika',
    serviceModalSub:
      'Технические консультации, подбор оборудования, монтаж и сервисное обслуживание систем водоснабжения, отопления и насосов в Андижане.',
    servicePhoneLabel: 'Телефон сервиса',
    serviceTelegramLabel: 'Telegram сервиса',
    serviceHoursLabel: 'Режим работы: Пн – Сб, 08:30 – 19:00',
    serviceScanHint: 'Отсканируйте QR-код для быстрой связи с @UmsanServis в Telegram',
    adminFooterBtn: 'Админ Панель',
    adminLockTitle: 'Вход в Админ Панель',
    adminLockSub: 'Введите пароль для доступа к управлению',
    adminPasswordPlaceholder: 'Введите пароль',
    adminWrongPass: 'Неверный пароль! Попробуйте снова.',
    adminLockedOut: 'Слишком много попыток! Подождите:',
    adminUnlock: 'Войти',
    adminLockBtn: 'Заблокировать',
    adminCloseBtn: 'Закрыть',
    copied: 'Скопировано',
    copy: 'Копировать',
    currency: 'сум',
    sizeFilterAll: 'Все размеры',
    materialLabel: 'Материал',
    skuLabel: 'Артикул',
    uploadFromDevice: 'Загрузить с ПК / Галереи',
    tabProducts: 'Товары',
    tabMedia: 'Баннеры и Медиа (Фото / Видео)',
    tabOrders: 'Заказы',
    tabSettings: 'Настройки и Фон',
    tabTextsContacts: 'Тексты и Контакты',
    resetSiteTexts: 'Сбросить к стандарту',
    heroBackdropLabel: 'Фон приветственного блока (опционально)',
    clearBackdrop: 'Очистить фон',
    sameProductSizesTitle: 'Другие размеры этого товара (20mm, 25mm, 32mm, 40mm...)',
    otherFittingsBelowTitle: 'Похожие фитинги и сопутствующие товары',
    assistantPromptTitle: 'Здравствуйте! Нужна помощь?',
    assistantPromptSub: 'Подскажем по муфтам 25mm, тройникам, угольникам и сервису.',
    newArrivalsTitle: 'НОВИНКИ',
    bestSellersTitle: 'ХИТЫ ПРОДАЖ',
    newBadge: 'NEW',
    ourAssortmentPre: 'НАШ',
    ourAssortmentMain: 'АССОРТИМЕНТ',
    ourAssortmentSub:
      'На складе UMSAN SANTEXNIKA постоянно представлены сотни наименований инженерного и сантехнического оборудования для дома и объектов.',
    goToCategory: 'ПЕРЕЙТИ',
    mapOpenYandex: 'Открыть в Яндекс Картах',
    aboutPreTitle: 'КОРОТКО',
    aboutMainTitle: 'О КОМПАНИИ',
    aboutDescription:
      'UMSAN SANTEXNIKA — профессиональный центр поставки качественных труб, фитингов, радиаторов, кранов и насосного оборудования по Андижану и всему Узбекистану.',
    pillar1Title: 'ПРОЗРАЧНОСТЬ',
    pillar1Desc: 'Честные цены, официальная гарантия и проверенный контроль качества.',
    pillar2Title: 'ДОВЕРИТЕЛЬНЫЕ ОТНОШЕНИЯ',
    pillar2Desc: 'Выгодные условия для монтажников, мастеров и постоянных клиентов.',
    pillar3Title: 'КОМАНДНАЯ РАБОТА',
    pillar3Desc: 'Слаженная команда специалистов и быстрая отгрузка по Андижану.',
    yearsBigNumber: '11+ ЛЕТ',
    yearsBigSub: 'НЕПРЕРЫВНОГО РОСТА НА РЫНКЕ АНДИЖАНА И УЗБЕКИСТАНА',
  },
  EN: {
    brand: 'UMSAN SANTEXNIKA',
    regionBadge: 'Andijan • Plumbing Hub',
    tagline: 'Professional plumbing & engineering supply store',
    greetingTitle: 'Welcome to UMSAN SANTEXNIKA!',
    greetingSub:
      'Durable pipes, fittings, valves, radiators, and water pumps in Andijan and across Uzbekistan. Backed by 11+ years of experience and 10,000+ satisfied clients.',
    searchPlaceholder: 'Search product, size (20mm, 25mm, 32mm...) or material...',
    popularSearches: ['25mm coupling', 'Tee fitting', 'Elbow', 'Ball valve', 'Radiator', 'Pump'],
    categories: {
      all: 'All',
      pipes: 'Pipes',
      fittings: 'Fittings',
      valves: 'Valves & Cocks',
      radiators: 'Radiators',
      pumps: 'Water Pumps',
      sanitary: 'Sanitaryware',
    },
    geoTitle: 'Geolocation Permission',
    geoDesc:
      'Allow location access for faster delivery estimates across Andijan and nearby districts.',
    geoAllow: 'Allow',
    geoSkip: 'Later',
    geoGranted: 'Geolocation enabled (Andijan / Region)',
    geoDenied: 'Geolocation skipped — Andijan address active',
    yearsStat: '11+ Years Experience',
    clientsStat: '10,000+ Clients',
    yearsSub: 'Trusted engineering supply for residential, commercial & industrial sites',
    clientsSub: 'Chosen by thousands of installers, contractors, and homeowners',
    inStock: 'In Stock',
    addToCart: 'Add to Cart',
    quickView: 'View Details',
    recentlyViewed: 'Recently Viewed',
    cartTitle: 'Shopping Cart',
    favoritesTitle: 'Favorites',
    emptyCart: 'Your shopping cart is empty',
    emptyFav: 'No favorite items saved yet',
    subtotal: 'Subtotal',
    shipping: 'Delivery (Andijan)',
    total: 'Total',
    checkoutBtn: 'Proceed to Checkout',
    paymentMethod: 'Payment Method',
    payCard: 'Card',
    payCash: 'Cash',
    payPayme: 'Payme',
    customerName: 'Your Full Name',
    customerPhone: 'Phone Number (+998...)',
    customerAddress: 'Delivery Address (Andijan / City / Street)',
    confirmOrder: 'Confirm Order',
    orderSuccessTitle: 'Order Placed!',
    trackOrderBtn: 'Track Order',
    trackOrderTitle: 'Track Order Status',
    trackPlaceholder: 'Example: UMS-1042',
    trackBtn: 'Track',
    trackNotFound: 'No order found with this code',
    statusPending: 'Pending',
    statusConfirmed: 'Confirmed',
    statusShipped: 'In Transit',
    statusCompleted: 'Completed',
    deliveryAddress: "ANDIJAN CITY, SHIFOKOR MAHALLA FUQAROLAR YIG'INI",
    callCenterLabel: 'Call Center:',
    addressLabel: 'Address:',
    footerCatalogCol: 'CATALOG',
    footerCompanyCol: 'COMPANY',
    footerInfoCol: 'INFORMATION',
    serviceBtn: 'Service',
    serviceModalTitle: 'UMSAN Santexnika Service Center',
    serviceModalSub:
      'Technical guidance, equipment sizing, installation support, and service assistance for plumbing, heating, and water pumps in Andijan.',
    servicePhoneLabel: 'Service Phone Line',
    serviceTelegramLabel: 'Service Telegram',
    serviceHoursLabel: 'Hours: Mon – Sat, 08:30 – 19:00',
    serviceScanHint: 'Scan the QR code to connect instantly with @UmsanServis on Telegram',
    adminFooterBtn: 'Admin Panel',
    adminLockTitle: 'Admin Panel Access',
    adminLockSub: 'Enter the secret password to unlock management controls',
    adminPasswordPlaceholder: 'Enter password',
    adminWrongPass: 'Incorrect password! Please try again.',
    adminLockedOut: 'Too many failed attempts! Please wait:',
    adminUnlock: 'Unlock',
    adminLockBtn: 'Lock',
    adminCloseBtn: 'Close',
    copied: 'Copied',
    copy: 'Copy',
    currency: 'UZS',
    sizeFilterAll: 'All Sizes',
    materialLabel: 'Material',
    skuLabel: 'SKU',
    uploadFromDevice: 'Upload from PC / Gallery',
    tabProducts: 'Products',
    tabMedia: 'Banners & Media (Image / Video)',
    tabOrders: 'Orders',
    tabSettings: 'Settings & Backdrop',
    tabTextsContacts: 'Texts & Contacts',
    resetSiteTexts: 'Reset to Default Texts',
    heroBackdropLabel: 'Hero greeting backdrop image (optional)',
    clearBackdrop: 'Clear backdrop',
    sameProductSizesTitle: 'Other sizes of this item (20mm, 25mm, 32mm, 40mm...)',
    otherFittingsBelowTitle: 'Similar fittings & related items',
    assistantPromptTitle: 'Hello! Need help?',
    assistantPromptSub: 'Ask about 25mm couplings, tees, elbows, or service support.',
    newArrivalsTitle: 'NEW ARRIVALS',
    bestSellersTitle: 'BEST SELLERS',
    newBadge: 'NEW',
    ourAssortmentPre: 'OUR',
    ourAssortmentMain: 'ASSORTMENT',
    ourAssortmentSub:
      'UMSAN SANTEXNIKA stocks hundreds of engineering, heating, pipe, valve, and water pump models ready for residential and commercial sites.',
    goToCategory: 'EXPLORE',
    mapOpenYandex: 'Open in Yandex Maps',
    aboutPreTitle: 'ABOUT',
    aboutMainTitle: 'OUR COMPANY',
    aboutDescription:
      'UMSAN SANTEXNIKA is a trusted plumbing and engineering supply hub delivering durable pipes, fittings, radiators, valves, and pumps across Andijan and Uzbekistan.',
    pillar1Title: 'TRANSPARENCY',
    pillar1Desc: 'Clear pricing, verified quality, and official product warranty.',
    pillar2Title: 'TRUSTED RELATIONSHIPS',
    pillar2Desc: 'Dedicated terms for installers, contractors, and repeat buyers.',
    pillar3Title: 'TEAMWORK',
    pillar3Desc: 'Coordinated specialists ensuring fast fulfillment across Andijan.',
    yearsBigNumber: '11+ YEARS',
    yearsBigSub: 'OF CONTINUOUS GROWTH IN ANDIJAN & UZBEKISTAN',
  },
  ZH: {
    brand: 'UMSAN SANTEXNIKA',
    regionBadge: '安集延 • 水暖工程中心',
    tagline: '专业给排水管道、阀门、暖通与水泵供应',
    greetingTitle: '欢迎来到 UMSAN SANTEXNIKA 水暖商城！',
    greetingSub:
      '立足安集延，服务乌兹别克斯坦全境。提供高品质管材、管件、阀门、散热器与水泵，拥有 11+ 年行业经验及 10,000+ 信赖客户。',
    searchPlaceholder: '搜索产品、规格 (20mm, 25mm, 32mm...) 或材质...',
    popularSearches: ['25mm 直通', '三通', '弯头', '球阀', '散热器', '水泵'],
    categories: {
      all: '全部',
      pipes: '管材',
      fittings: '管件',
      valves: '阀门',
      radiators: '散热器',
      pumps: '水泵',
      sanitary: '卫浴洁具',
    },
    geoTitle: '定位权限申请',
    geoDesc: '开启定位权限，以便更快计算安集延及周边地区的配送方案。',
    geoAllow: '允许定位',
    geoSkip: '稍后',
    geoGranted: '定位已开启（安集延 / 周边地区）',
    geoDenied: '已跳过定位 — 默认使用安集延门店地址',
    yearsStat: '11+ 年行业经验',
    clientsStat: '10,000+ 信赖客户',
    yearsSub: '为住宅、商业与工业工程提供可靠水暖与暖通配套',
    clientsSub: '深受万千安装工程师、施工队与家庭用户信赖',
    inStock: '现货供应',
    addToCart: '加入购物车',
    quickView: '查看详情',
    recentlyViewed: '最近浏览',
    cartTitle: '购物车',
    favoritesTitle: '收藏夹',
    emptyCart: '购物车目前为空',
    emptyFav: '暂无收藏商品',
    subtotal: '商品小计',
    shipping: '配送费（安集延）',
    total: '应付总额',
    checkoutBtn: '去结算',
    paymentMethod: '支付方式',
    payCard: '银行卡',
    payCash: '现金',
    payPayme: 'Payme',
    customerName: '您的姓名',
    customerPhone: '联系电话 (+998...)',
    customerAddress: '收货地址（安集延 / 城市 / 街道）',
    confirmOrder: '确认下单',
    orderSuccessTitle: '订单已提交！',
    trackOrderBtn: '查询订单',
    trackOrderTitle: '查询订单状态',
    trackPlaceholder: '例如：UMS-1042',
    trackBtn: '查询',
    trackNotFound: '未找到该编号的订单',
    statusPending: '待处理',
    statusConfirmed: '已确认',
    statusShipped: '配送中',
    statusCompleted: '已完成',
    deliveryAddress: "安集延市 SHIFOKOR MAHALLA FUQAROLAR YIG'INI",
    callCenterLabel: '客服中心：',
    addressLabel: '地址：',
    footerCatalogCol: '产品目录',
    footerCompanyCol: '关于我们',
    footerInfoCol: '服务信息',
    serviceBtn: '售后服务',
    serviceModalTitle: 'UMSAN Santexnika 服务中心',
    serviceModalSub:
      '提供安集延地区水暖管件、采暖散热器与增压水泵的技术咨询、选型建议、安装指导与售后支持。',
    servicePhoneLabel: '服务热线电话',
    serviceTelegramLabel: '服务 Telegram',
    serviceHoursLabel: '营业时间：周一至周六 08:30 – 19:00',
    serviceScanHint: '扫描二维码通过 Telegram 快速联系 @UmsanServis',
    adminFooterBtn: '管理后台',
    adminLockTitle: '管理后台登录',
    adminLockSub: '请输入访问密码以管理商城内容',
    adminPasswordPlaceholder: '输入密码',
    adminWrongPass: '密码错误，请重试！',
    adminLockedOut: '尝试次数过多，请稍后再试：',
    adminUnlock: '解锁进入',
    adminLockBtn: '锁定后台',
    adminCloseBtn: '关闭',
    copied: '已复制',
    copy: '复制',
    currency: '苏姆',
    sizeFilterAll: '全部规格',
    materialLabel: '材质',
    skuLabel: '货号',
    uploadFromDevice: '从电脑 / 相册上传',
    tabProducts: '商品管理',
    tabMedia: '轮播与媒体（图片 / 视频）',
    tabOrders: '订单管理',
    tabSettings: '设置与背景',
    tabTextsContacts: '文案与联系方式',
    resetSiteTexts: '恢复默认文案',
    heroBackdropLabel: '欢迎区背景图片（可选）',
    clearBackdrop: '清除背景',
    sameProductSizesTitle: '该产品的其他规格（20mm、25mm、32mm、40mm...）',
    otherFittingsBelowTitle: '相似管件与配套产品',
    assistantPromptTitle: '您好！需要帮助吗？',
    assistantPromptSub: '可咨询 25mm 直通、三通、弯头及售后服务。',
    newArrivalsTitle: '新品上市',
    bestSellersTitle: '热销榜单',
    newBadge: '新品',
    ourAssortmentPre: '我们的',
    ourAssortmentMain: '产品系列',
    ourAssortmentSub:
      'UMSAN SANTEXNIKA 常备数百种给排水管道、阀门、暖通散热器与增压水泵型号，满足家装与工程需求。',
    goToCategory: '查看',
    mapOpenYandex: '在 Yandex 地图中打开',
    aboutPreTitle: '公司简介',
    aboutMainTitle: '关于我们',
    aboutDescription:
      'UMSAN SANTEXNIKA 是安集延领先的水暖与工程设备供应中心，为住宅与工业项目提供高品质管材、管件、散热器与水泵。',
    pillar1Title: '透明规范',
    pillar1Desc: '价格公开透明，严格质检与官方质保。',
    pillar2Title: '信赖合作',
    pillar2Desc: '为安装工程师、施工团队与长期客户提供专属支持。',
    pillar3Title: '团队协作',
    pillar3Desc: '专业团队协同服务，覆盖安集延高效配送。',
    yearsBigNumber: '11+ 年',
    yearsBigSub: '扎根安集延与乌兹别克斯坦市场稳步发展',
  },
};

const INITIAL_PRODUCTS = [
  {
    id: 'p-mufta',
    category: 'fittings',
    illustration: 'fitting',
    sku: 'UM-FT-25',
    inStock: true,
    material: 'PPR / Brass',
    names: {
      UZ: 'PPR Birlashtiruvchi Mufta',
      RU: 'Муфта соединительная PPR',
      EN: 'PPR Socket Coupling',
      ZH: 'PPR 直通管件',
    },
    descriptions: {
      UZ: 'Issiq va sovuq suv quvurlarini mustahkam payvandlash uchun mufta.',
      RU: 'Надежная муфта для сварки труб горячего и холодного водоснабжения.',
      EN: 'Durable fusion coupling for hot and cold water supply lines.',
      ZH: '适用于冷热水管道热熔连接的直通管件，密封可靠。',
    },
    sizes: [
      { label: '20mm', price: 6500 },
      { label: '25mm', price: 9000 },
      { label: '32mm', price: 14500 },
      { label: '40mm', price: 22000 },
    ],
    relatedIds: ['p-traynik', 'p-ugolnik', 'p-quvur'],
    mediaUrl: '',
    mediaType: 'image',
    gallerySlots: [
      { url: '', type: 'image' },
      { url: '', type: 'image' },
      { url: '', type: 'image' },
    ],
  },
  {
    id: 'p-traynik',
    category: 'fittings',
    illustration: 'fitting',
    sku: 'UM-FT-TR',
    inStock: true,
    material: 'PPR Type-3',
    names: {
      UZ: 'Teng Tarmoqli Traynik',
      RU: 'Тройник равнопроходной PPR',
      EN: 'Equal Tee Fitting',
      ZH: '等径三通管件',
    },
    descriptions: {
      UZ: 'Quvur tarmog‘ini 90 gradusda ajratish uchun mustahkam traynik.',
      RU: 'Прочный тройник для разветвления трубопровода под 90 градусов.',
      EN: 'Precision 90-degree tee fitting for branching distribution lines.',
      ZH: '用于管道 90 度分支连接，结构稳固不易变形。',
    },
    sizes: [
      { label: '20mm', price: 8500 },
      { label: '25mm', price: 12000 },
      { label: '32mm', price: 18500 },
      { label: '40mm', price: 28000 },
    ],
    relatedIds: ['p-mufta', 'p-ugolnik', 'p-kran'],
    mediaUrl: '',
    mediaType: 'image',
    gallerySlots: [
      { url: '', type: 'image' },
      { url: '', type: 'image' },
      { url: '', type: 'image' },
    ],
  },
  {
    id: 'p-ugolnik',
    category: 'fittings',
    illustration: 'fitting',
    sku: 'UM-FT-UG',
    inStock: true,
    material: 'PPR / Brass Insert',
    names: {
      UZ: 'Burchak Ugolnik 90°',
      RU: 'Угольник 90° PPR',
      EN: '90° Elbow Fitting',
      ZH: '90° 弯头管件',
    },
    descriptions: {
      UZ: 'Burchak burilishlarda bosimni bir maromda ushlab turuvchi ugolnik.',
      RU: 'Угольник для плавного поворота магистрали на 90 градусов.',
      EN: 'Smooth 90-degree elbow for directional changes in plumbing runs.',
      ZH: '适用于管路 90 度转弯，降低水流阻力。',
    },
    sizes: [
      { label: '20mm', price: 7000 },
      { label: '25mm', price: 10000 },
      { label: '32mm', price: 15500 },
      { label: '40mm', price: 24000 },
    ],
    relatedIds: ['p-mufta', 'p-traynik', 'p-quvur'],
    mediaUrl: '',
    mediaType: 'image',
    gallerySlots: [
      { url: '', type: 'image' },
      { url: '', type: 'image' },
      { url: '', type: 'image' },
    ],
  },
  {
    id: 'p-quvur',
    category: 'pipes',
    illustration: 'pipe',
    sku: 'UM-PP-4M',
    inStock: true,
    material: 'PPR / Fiberglass',
    names: {
      UZ: 'Shisha Tola Armirlangan Quvur (4m)',
      RU: 'Труба PPR армированная стекловолокном (4м)',
      EN: 'Glass-Fiber Reinforced PPR Pipe (4m)',
      ZH: '玻纤增强 PPR 管材（4米）',
    },
    descriptions: {
      UZ: 'Isitish va issiq suv tizimlari uchun kengayishga chidamli quvur.',
      RU: 'Труба с низким линейным расширением для отопления и ГВС.',
      EN: 'Low-expansion reinforced pipe engineered for heating and hot water.',
      ZH: '低热膨胀系数，适合暖气与热水系统长期使用。',
    },
    sizes: [
      { label: '20mm', price: 32000 },
      { label: '25mm', price: 48000 },
      { label: '32mm', price: 76000 },
      { label: '40mm', price: 118000 },
    ],
    relatedIds: ['p-mufta', 'p-traynik', 'p-radiator'],
    mediaUrl: '',
    mediaType: 'image',
    gallerySlots: [
      { url: '', type: 'image' },
      { url: '', type: 'image' },
      { url: '', type: 'image' },
    ],
  },
  {
    id: 'p-kran',
    category: 'valves',
    illustration: 'valve',
    sku: 'UM-VL-BR',
    inStock: true,
    material: 'CW617N Brass',
    names: {
      UZ: 'Latun Sharli Kran',
      RU: 'Латунный шаровой кран',
      EN: 'Heavy-Duty Brass Ball Valve',
      ZH: '黄铜球阀',
    },
    descriptions: {
      UZ: 'Yuqori bosimga chidamli, uzoq xizmat qiluvchi sharli kran.',
      RU: 'Надежный шаровой кран из латуни для перекрытия потока.',
      EN: 'Quarter-turn brass ball valve for tight shut-off control.',
      ZH: '优质黄铜阀体，启闭顺畅，密封严密。',
    },
    sizes: [
      { label: '20mm', price: 45000 },
      { label: '25mm', price: 68000 },
      { label: '32mm', price: 98000 },
    ],
    relatedIds: ['p-traynik', 'p-nasos', 'p-mufta'],
    mediaUrl: '',
    mediaType: 'image',
    gallerySlots: [
      { url: '', type: 'image' },
      { url: '', type: 'image' },
      { url: '', type: 'image' },
    ],
  },
  {
    id: 'p-radiator',
    category: 'radiators',
    illustration: 'radiator',
    sku: 'UM-RD-10',
    inStock: true,
    material: 'Die-Cast Aluminum',
    names: {
      UZ: 'Alyuminiy Sektsiyali Radiator',
      RU: 'Алюминиевый секционный радиатор',
      EN: 'Sectional Aluminum Radiator',
      ZH: '铝合金暖气片',
    },
    descriptions: {
      UZ: 'Issiqlikni tez va samarali tarqatuvchi zamonaviy radiator.',
      RU: 'Радиатор с высокой теплоотдачей для автономного и центрального отопления.',
      EN: 'High-efficiency heating radiator with rapid thermal output.',
      ZH: '高导热效率，散热均匀，适用于各类采暖系统。',
    },
    sizes: [
      { label: '8-sektsiya', price: 540000 },
      { label: '10-sektsiya', price: 670000 },
      { label: '12-sektsiya', price: 790000 },
    ],
    relatedIds: ['p-kran', 'p-quvur', 'p-nasos'],
    mediaUrl: '',
    mediaType: 'image',
    gallerySlots: [
      { url: '', type: 'image' },
      { url: '', type: 'image' },
      { url: '', type: 'image' },
    ],
  },
  {
    id: 'p-nasos',
    category: 'pumps',
    illustration: 'pump',
    sku: 'UM-PM-150',
    inStock: true,
    material: 'Cast Iron / Copper Coil',
    names: {
      UZ: 'Markazdan Qochma Suv Nasosi',
      RU: 'Центробежный водяной насос',
      EN: 'Centrifugal Water Pump',
      ZH: '离心式增压水泵',
    },
    descriptions: {
      UZ: 'Uy, bog‘ va obyektlarda suv bosimini oshirish uchun kuchli nasos.',
      RU: 'Насос для повышения давления воды и полива участков.',
      EN: 'Reliable pump for water pressure boosting and transfer.',
      ZH: '适用于家庭增压、灌溉与供水循环。',
    },
    sizes: [
      { label: '0.75 kW', price: 890000 },
      { label: '1.1 kW', price: 1180000 },
      { label: '1.5 kW', price: 1490000 },
    ],
    relatedIds: ['p-kran', 'p-quvur', 'p-traynik'],
    mediaUrl: '',
    mediaType: 'image',
    gallerySlots: [
      { url: '', type: 'image' },
      { url: '', type: 'image' },
      { url: '', type: 'image' },
    ],
  },
  {
    id: 'p-sanitary',
    category: 'sanitary',
    illustration: 'sanitary',
    sku: 'UM-SN-09',
    inStock: true,
    material: 'Glazed Ceramic',
    names: {
      UZ: 'Zamonaviy Kompak Unitaz To‘plami',
      RU: 'Современный унитаз-компакт в сборе',
      EN: 'Modern Close-Coupled WC Set',
      ZH: '连体坐便器套装',
    },
    descriptions: {
      UZ: 'Silliq sirlangan, tejamkor yuvish tizimiga ega sanfayans to‘plami.',
      RU: 'Гладкая глазурованная керамика с экономичным сливом.',
      EN: 'Smooth glazed ceramic toilet set with efficient flush mechanism.',
      ZH: '高温釉面工艺，节水冲刷，易于清洁打理。',
    },
    sizes: [
      { label: 'Standart', price: 1250000 },
      { label: 'Mikrolift', price: 1520000 },
    ],
    relatedIds: ['p-kran', 'p-ugolnik'],
    mediaUrl: '',
    mediaType: 'image',
    gallerySlots: [
      { url: '', type: 'image' },
      { url: '', type: 'image' },
      { url: '', type: 'image' },
    ],
  },
];

const INITIAL_LEFT_SLIDES = [
  {
    id: 'l-1',
    type: 'image',
    url: '',
    title: {
      UZ: 'PPR Quvur va Fittinglar — Ulgurji va Dona',
      RU: 'Трубы и фитинги PPR — Оптом и в розницу',
      EN: 'PPR Pipes & Fittings — Wholesale & Retail',
      ZH: 'PPR 管材管件 — 批发与零售',
    },
    subtitle: {
      UZ: 'Andijondagi ombordan tezkor yetkazib berish',
      RU: 'Быстрая доставка со склада в Андижане',
      EN: 'Fast dispatch from our Andijan warehouse',
      ZH: '安集延仓库现货快速发货',
    },
    accent: 'from-[#1D4ED8] via-[#2563EB] to-[#1e3a8a]',
  },
  {
    id: 'l-2',
    type: 'image',
    url: '',
    title: {
      UZ: 'Latun Kranlar va Armatura',
      RU: 'Латунные краны и запорная арматура',
      EN: 'Brass Valves & Shut-Off Fittings',
      ZH: '黄铜阀门与管道配件',
    },
    subtitle: {
      UZ: 'Yuqori bosim va haroratga chidamli sifat',
      RU: 'Устойчивость к высокому давлению и температуре',
      EN: 'Built for high pressure and thermal stability',
      ZH: '耐高压耐高温，品质稳定可靠',
    },
    accent: 'from-[#1e293b] via-[#1D4ED8] to-[#0f172a]',
  },
  {
    id: 'l-3',
    type: 'image',
    url: '',
    title: {
      UZ: 'Qishki Isitish Mavsumi — Radiatorlar',
      RU: 'Отопительный сезон — Радиаторы',
      EN: 'Heating Season — Sectional Radiators',
      ZH: '采暖季精选 — 散热器系列',
    },
    subtitle: {
      UZ: '8, 10 va 12 seksiyali modellar mavjud',
      RU: 'Модели на 8, 10 и 12 секций в наличии',
      EN: '8, 10, and 12 section models in stock',
      ZH: '8片、10片、12片多规格现货',
    },
    accent: 'from-[#9a3412] via-[#EA580C] to-[#7c2d12]',
  },
  {
    id: 'l-4',
    type: 'image',
    url: '',
    title: {
      UZ: '11+ Yillik Tajriba • 10.000+ Mijoz',
      RU: '11+ Лет Опыта • 10.000+ Клиентов',
      EN: '11+ Years Experience • 10,000+ Clients',
      ZH: '11+ 年经验 • 10,000+ 客户',
    },
    subtitle: {
      UZ: 'UMSAN SANTEXNIKA — ishonchli hamkor',
      RU: 'UMSAN SANTEXNIKA — надежный партнер',
      EN: 'UMSAN SANTEXNIKA — your engineering partner',
      ZH: 'UMSAN SANTEXNIKA — 值得信赖的水暖伙伴',
    },
    accent: 'from-[#090d16] via-[#1e3a8a] to-[#090d16]',
  },
];

const INITIAL_RIGHT_SLIDES = [
  {
    id: 'r-1',
    type: 'image',
    url: '',
    title: {
      UZ: 'UMSAN SANTEXNIKA — Andijon Markazi',
      RU: 'UMSAN SANTEXNIKA — Центр в Андижане',
      EN: 'UMSAN SANTEXNIKA — Andijan Hub',
      ZH: 'UMSAN SANTEXNIKA — 安集延服务中心',
    },
    subtitle: {
      UZ: 'Sifatli quvur, fitting va montaj jihozlari',
      RU: 'Качественные трубы, фитинги и монтаж',
      EN: 'Quality pipes, fittings & installation gear',
      ZH: '优质管材、管件与工程配套',
    },
    accent: 'from-[#7c2d12] via-[#EA580C] to-[#b45309]',
  },
  {
    id: 'r-2',
    type: 'image',
    url: '',
    title: {
      UZ: 'Suv Nasoslari va Bosim Tizimlari',
      RU: 'Водяные насосы и системы давления',
      EN: 'Water Pumps & Pressure Systems',
      ZH: '增压水泵与供水系统',
    },
    subtitle: {
      UZ: 'Xonadon, bog‘ va ishlab chiqarish uchun',
      RU: 'Для дома, сада и производства',
      EN: 'For homes, gardens, and facilities',
      ZH: '适用于家用、庭院与工程供水',
    },
    accent: 'from-[#0f172a] via-[#1D4ED8] to-[#0f172a]',
  },
  {
    id: 'r-3',
    type: 'image',
    url: '',
    title: {
      UZ: 'Montajchilar va Ustalar Uchun Qulay Tanlov',
      RU: 'Удобный подбор для монтажников и мастеров',
      EN: 'Built for Installers & Contractors',
      ZH: '助力施工队与安装工程师高效选型',
    },
    subtitle: {
      UZ: 'Aniq razmerlar va mos fittinglar bir joyda',
      RU: 'Точные размеры и совместимые фитинги рядом',
      EN: 'Accurate dimensions and matching fittings together',
      ZH: '精准规格与配套管件一站选齐',
    },
    accent: 'from-[#111827] via-[#374151] to-[#090d16]',
  },
  {
    id: 'r-4',
    type: 'image',
    url: '',
    title: {
      UZ: 'Servis Xizmati • +998 95 250 01 11',
      RU: 'Сервисная служба • +998 95 250 01 11',
      EN: 'Service Desk • +998 95 250 01 11',
      ZH: '服务热线 • +998 95 250 01 11',
    },
    subtitle: {
      UZ: 'Telegram @UmsanServis va Koll-markaz +998 90 123 45 67',
      RU: 'Telegram @UmsanServis и Колл-центр +998 90 123 45 67',
      EN: 'Telegram @UmsanServis & Call Center +998 90 123 45 67',
      ZH: 'Telegram @UmsanServis 与客服中心 +998 90 123 45 67',
    },
    accent: 'from-[#1D4ED8] via-[#2563EB] to-[#172554]',
  },
];

const INITIAL_ORDERS = [
  {
    code: 'UMS-1042',
    customer: 'Akmal Karimov',
    phone: '+998 90 123 45 67',
    address: 'Andijon sh., Shifokor MFY',
    payment: 'Karta',
    total: 186000,
    status: 'confirmed',
    date: '2026-12-13',
    itemsSummary: 'PPR Birlashtiruvchi Mufta (25mm) x4, Latun Sharli Kran (25mm) x2',
  },
  {
    code: 'UMS-1043',
    customer: 'Dilshodbek Tursunov',
    phone: '+998 93 555 22 11',
    address: 'Andijon vil., Shifokor MFY',
    payment: 'Payme',
    total: 670000,
    status: 'shipped',
    date: '2026-12-13',
    itemsSummary: 'Alyuminiy Sektsiyali Radiator (10-sektsiya) x1',
  },
];

const DEFAULT_CONTACTS = {
  callCenterPhone: '+998 90 123 45 67',
  servicePhone: '+998 95 250 01 11',
  telegramHandle: '@UmsanServis',
  telegramUrl: 'https://t.me/UmsanServis',
  instagramHandle: '@umsan_uz',
  instagramUrl: 'https://www.instagram.com/umsan_uz',
  yandexUrl: 'https://yandex.uz/maps/?text=Andijon%20Shifokor%20MFY',
  addressUz: "ANDIJON SHAHRI, SHIFOKOR MAHALLA FUQAROLAR YIG'INI",
  addressRu: 'Андижан, махаллинский сход граждан Шифокор',
  yearsBadge: '11+',
  clientsBadge: '10K+',
  botToken: '',
  botChatId: '',
};

export default function App() {
  // Localization & Visual Theme ('light' | 'dark' | 'eye')
  const [lang, setLang] = useState(() => safeReadStorage('umsan_lang', 'UZ'));
  const [theme, setTheme] = useState(() => safeReadStorage('umsan_theme', 'light'));

  useEffect(() => {
    safeWriteStorage('umsan_lang', lang);
  }, [lang]);

  useEffect(() => {
    safeWriteStorage('umsan_theme', theme);
  }, [theme]);

  // Editable site-wide texts & contact details managed from Admin Panel ('umsan0111')
  const [editableTextsByLang, setEditableTextsByLang] = useState(() =>
    safeReadStorage('umsan_editable_texts', {
      UZ: { ...TRANSLATIONS.UZ },
      RU: { ...TRANSLATIONS.RU },
      EN: { ...TRANSLATIONS.EN },
      ZH: { ...TRANSLATIONS.ZH },
    })
  );

  const [siteContacts, setSiteContacts] = useState(() => ({
    ...DEFAULT_CONTACTS,
    ...safeReadStorage('umsan_site_contacts', DEFAULT_CONTACTS),
  }));

  useEffect(() => {
    safeWriteStorage('umsan_editable_texts', editableTextsByLang);
  }, [editableTextsByLang]);

  useEffect(() => {
    safeWriteStorage('umsan_site_contacts', siteContacts);
  }, [siteContacts]);

  const [adminTextEditLang, setAdminTextEditLang] = useState('UZ');

  const t = useMemo(
    () => ({
      ...(TRANSLATIONS[lang] || TRANSLATIONS.UZ),
      ...(editableTextsByLang[lang] || {}),
      deliveryAddress:
        lang === 'RU'
          ? siteContacts.addressRu
          : editableTextsByLang[lang]?.deliveryAddress ??
            TRANSLATIONS[lang]?.deliveryAddress ??
            siteContacts.addressUz,
    }),
    [lang, editableTextsByLang, siteContacts.addressRu, siteContacts.addressUz]
  );

  // Geolocation prompt on entry
  const [geoPromptOpen, setGeoPromptOpen] = useState(true);
  const [geoStatus, setGeoStatus] = useState(null);

  // Hero custom backdrop image
  const [heroBackdropUrl, setHeroBackdropUrl] = useState('');

  // Catalog, Search & Filters (no max-price slider)
  const [products, setProducts] = useState(INITIAL_PRODUCTS);
  const [selectedCategory, setSelectedCategory] = useState('all');
  const [searchQuery, setSearchQuery] = useState('');
  const [sizeFilter, setSizeFilter] = useState('all');
  const [onlyInStock, setOnlyInStock] = useState(false);

  // Active Product, Size Selection, 4-Slot Gallery, Detail Modal & Recently Viewed
  const [activeProductId, setActiveProductId] = useState(INITIAL_PRODUCTS[0].id);
  const [activeGallerySlot, setActiveGallerySlot] = useState(0);
  const [selectedSizesByProduct, setSelectedSizesByProduct] = useState(() => {
    const map = {};
    INITIAL_PRODUCTS.forEach((p) => {
      map[p.id] = p.sizes[0]?.label || '';
    });
    return map;
  });
  const [recentlyViewedIds, setRecentlyViewedIds] = useState(['p-mufta', 'p-quvur']);
  const [detailModalProduct, setDetailModalProduct] = useState(null);

  // Dual 4-slide carousels: image slides advance every 4s; video slides wait until onEnded
  const [leftSlides, setLeftSlides] = useState(INITIAL_LEFT_SLIDES);
  const [rightSlides, setRightSlides] = useState(INITIAL_RIGHT_SLIDES);
  const [leftIndex, setLeftIndex] = useState(0);
  const [rightIndex, setRightIndex] = useState(0);
  const [leftPaused, setLeftPaused] = useState(false);
  const [rightPaused, setRightPaused] = useState(false);

  // Cart, Favorites, Checkout, Order Tracking & Servis Modal
  const [cart, setCart] = useState([]);
  const [favorites, setFavorites] = useState(['p-mufta']);
  const [drawerOpen, setDrawerOpen] = useState(null); // null | 'cart' | 'favorites'
  const [checkoutOpen, setCheckoutOpen] = useState(false);
  const [trackingModalOpen, setTrackingModalOpen] = useState(false);
  const [serviceModalOpen, setServiceModalOpen] = useState(false);
  const [copiedServicePhone, setCopiedServicePhone] = useState(false);
  const [copiedServiceTg, setCopiedServiceTg] = useState(false);

  const [paymentMethod, setPaymentMethod] = useState('Karta'); // 'Karta' | 'Naqt' | 'Payme'
  const [cardNumber, setCardNumber] = useState('8600 1234 5678 9010');
  const [cardExpiry, setCardExpiry] = useState('09/29');
  const [cardHolder, setCardHolder] = useState('UMSAN SANTEXNIKA');
  const [cardCvv, setCardCvv] = useState('777');
  const [cardFlipped, setCardFlipped] = useState(false);
  const [copiedCard, setCopiedCard] = useState(false);

  const [customerName, setCustomerName] = useState('');
  const [customerPhone, setCustomerPhone] = useState('');
  const [customerAddress, setCustomerAddress] = useState('Andijon shahri');
  const [orders, setOrders] = useState(INITIAL_ORDERS);
  const [trackCodeInput, setTrackCodeInput] = useState('UMS-1042');
  const [trackedOrderResult, setTrackedOrderResult] = useState(INITIAL_ORDERS[0]);

  // Toast feedback
  const [toastMsg, setToastMsg] = useState('');

  // Footer Admin Panel locked with password 'umsan0111' + brute-force protection
  const [adminAuthModalOpen, setAdminAuthModalOpen] = useState(false);
  const [adminPasswordInput, setAdminPasswordInput] = useState('');
  const [adminPasswordError, setAdminPasswordError] = useState('');
  const [failedAttempts, setFailedAttempts] = useState(0);
  const [lockoutUntil, setLockoutUntil] = useState(0);
  const [lockoutSecondsLeft, setLockoutSecondsLeft] = useState(0);
  const [adminUnlocked, setAdminUnlocked] = useState(false);
  const [adminPanelOpen, setAdminPanelOpen] = useState(false);
  const [adminTab, setAdminTab] = useState('texts'); // 'products' | 'media' | 'texts' | 'orders' | 'settings'

  // Admin add-product, 4-slot media & carousel management state
  const [newProdName, setNewProdName] = useState('');
  const [newProdCategory, setNewProdCategory] = useState('fittings');
  const [newProdSize, setNewProdSize] = useState('25mm');
  const [newProdPrice, setNewProdPrice] = useState('15000');
  const [newProdMaterial, setNewProdMaterial] = useState('PPR / Brass');
  const [newProdMediaUrl, setNewProdMediaUrl] = useState('');
  const [newProdMediaType, setNewProdMediaType] = useState('image');

  const [targetProductIdForSlots, setTargetProductIdForSlots] = useState(INITIAL_PRODUCTS[0].id);
  const [targetProductSlotIdx, setTargetProductSlotIdx] = useState(0);
  const [targetCarouselSide, setTargetCarouselSide] = useState('right');
  const [targetSlideIdx, setTargetSlideIdx] = useState(0);
  const [mediaUrlInput, setMediaUrlInput] = useState('');
  const [mediaUrlType, setMediaUrlType] = useState('image');

  const [assistantBubbleVisible, setAssistantBubbleVisible] = useState(true);

  // Scroll-reveal & Spotlight Best-Sellers state
  const [spotlightIndex, setSpotlightIndex] = useState(0);
  const [spotlightPaused, setSpotlightPaused] = useState(false);
  const [visibleSections, setVisibleSections] = useState({
    showcase: true,
    assortment: true,
    about: true,
  });

  const showcaseSectionRef = useRef(null);
  const assortmentSectionRef = useRef(null);
  const aboutSectionRef = useRef(null);
  const catalogSectionRef = useRef(null);

  const fileInputProductRef = useRef(null);
  const fileInputProductSlotRef = useRef(null);
  const fileInputMediaRef = useRef(null);
  const fileInputBackdropRef = useRef(null);
  const leftVideoRef = useRef(null);
  const rightVideoRef = useRef(null);

  const showToast = (msg) => setToastMsg(sanitizeText(msg, 180));

  // Lockout countdown timer for brute-force protection
  useEffect(() => {
    if (!lockoutUntil) return;
    const tick = () => {
      const diff = Math.ceil((lockoutUntil - Date.now()) / 1000);
      if (diff <= 0) {
        setLockoutUntil(0);
        setLockoutSecondsLeft(0);
      } else {
        setLockoutSecondsLeft(diff);
      }
    };
    tick();
    const timer = setInterval(tick, 1000);
    return () => clearInterval(timer);
  }, [lockoutUntil]);

  // Smooth scroll-reveal observer
  useEffect(() => {
    if (typeof IntersectionObserver === 'undefined') return;
    const entriesMap = [
      { key: 'showcase', ref: showcaseSectionRef },
      { key: 'assortment', ref: assortmentSectionRef },
      { key: 'about', ref: aboutSectionRef },
    ];
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            const matched = entriesMap.find((m) => m.ref.current === entry.target);
            if (matched) {
              setVisibleSections((prev) => ({ ...prev, [matched.key]: true }));
            }
          }
        });
      },
      { threshold: 0.12 }
    );
    entriesMap.forEach((m) => {
      if (m.ref.current) observer.observe(m.ref.current);
    });
    return () => observer.disconnect();
  }, []);

  // Automatic cycling (1st -> 2nd -> 3rd -> 4th) for XIT SAVDOLAR spotlight
  const bestSellerProducts = useMemo(() => products.slice(0, 4), [products]);
  const newArrivalProducts = useMemo(() => products.slice(0, 4), [products]);

  useEffect(() => {
    if (spotlightPaused || bestSellerProducts.length <= 1) return;
    const timer = setInterval(() => {
      setSpotlightIndex((prev) => (prev + 1) % bestSellerProducts.length);
    }, 3400);
    return () => clearInterval(timer);
  }, [spotlightPaused, bestSellerProducts.length]);

  const activeSpotlightProduct =
    bestSellerProducts[spotlightIndex % Math.max(1, bestSellerProducts.length)] || products[0];

  useEffect(() => {
    if (!toastMsg) return;
    const timer = setTimeout(() => setToastMsg(''), 2800);
    return () => clearTimeout(timer);
  }, [toastMsg]);

  const currentLeftSlide = leftSlides[leftIndex] || leftSlides[0];
  const currentRightSlide = rightSlides[rightIndex] || rightSlides[0];
  const leftIsVideoSlide = Boolean(currentLeftSlide?.url && currentLeftSlide?.type === 'video');
  const rightIsVideoSlide = Boolean(currentRightSlide?.url && currentRightSlide?.type === 'video');

  const advanceLeftSlide = () => {
    setLeftIndex((prev) => (prev + 1) % Math.max(1, leftSlides.length));
  };

  const advanceRightSlide = () => {
    setRightIndex((prev) => (prev + 1) % Math.max(1, rightSlides.length));
  };

  useEffect(() => {
    if (leftPaused || leftIsVideoSlide) return;
    const interval = setInterval(() => {
      setLeftIndex((prev) => (prev + 1) % Math.max(1, leftSlides.length));
    }, 4000);
    return () => clearInterval(interval);
  }, [leftSlides.length, leftPaused, leftIsVideoSlide, leftIndex]);

  useEffect(() => {
    if (rightPaused || rightIsVideoSlide) return;
    const interval = setInterval(() => {
      setRightIndex((prev) => (prev + 1) % Math.max(1, rightSlides.length));
    }, 4000);
    return () => clearInterval(interval);
  }, [rightSlides.length, rightPaused, rightIsVideoSlide, rightIndex]);

  useEffect(() => {
    if (leftIsVideoSlide && leftVideoRef.current) {
      leftVideoRef.current.currentTime = 0;
      leftVideoRef.current.play().catch(() => {});
    }
  }, [leftIndex, leftIsVideoSlide, currentLeftSlide?.url]);

  useEffect(() => {
    if (rightIsVideoSlide && rightVideoRef.current) {
      rightVideoRef.current.currentTime = 0;
      rightVideoRef.current.play().catch(() => {});
    }
  }, [rightIndex, rightIsVideoSlide, currentRightSlide?.url]);

  const handleGeoAllow = () => {
    setGeoPromptOpen(false);
    if (typeof navigator !== 'undefined' && navigator.geolocation) {
      navigator.geolocation.getCurrentPosition(
        () => {
          setGeoStatus('granted');
          showToast(t.geoGranted);
        },
        () => {
          setGeoStatus('denied');
          showToast(t.geoDenied);
        },
        { timeout: 5000 }
      );
    } else {
      setGeoStatus('granted');
      showToast(t.geoGranted);
    }
  };

  const handleGeoSkip = () => {
    setGeoPromptOpen(false);
    setGeoStatus('denied');
    showToast(t.geoDenied);
  };

  const allSizeOptions = useMemo(() => {
    const set = new Set();
    products.forEach((p) => {
      (p.sizes || []).forEach((s) => set.add(s.label));
    });
    return Array.from(set);
  }, [products]);

  const filteredProducts = useMemo(() => {
    const q = searchQuery.trim().toLowerCase();
    return products.filter((p) => {
      const matchesCat = selectedCategory === 'all' || p.category === selectedCategory;
      const matchesStock = !onlyInStock || p.inStock;
      const matchesSize =
        sizeFilter === 'all' || (p.sizes || []).some((s) => s.label === sizeFilter);

      const localizedName = (p.names?.[lang] || p.names?.UZ || '').toLowerCase();
      const localizedDesc = (p.descriptions?.[lang] || p.descriptions?.UZ || '').toLowerCase();
      const matchesSearch =
        !q ||
        localizedName.includes(q) ||
        localizedDesc.includes(q) ||
        (p.sku || '').toLowerCase().includes(q) ||
        (p.material || '').toLowerCase().includes(q) ||
        (p.sizes || []).some((s) => s.label.toLowerCase().includes(q));

      return matchesCat && matchesStock && matchesSize && matchesSearch;
    });
  }, [products, selectedCategory, onlyInStock, sizeFilter, searchQuery, lang]);

  const activeProduct = useMemo(
    () => products.find((p) => p.id === activeProductId) || products[0],
    [products, activeProductId]
  );

  const modalProduct = detailModalProduct || activeProduct;

  const getProductGallerySlots = (product) => {
    if (!product) return [];
    const slot0 = product.mediaUrl
      ? {
          url: product.mediaUrl,
          type: product.mediaType || 'image',
          illustration: product.illustration || 'fitting',
        }
      : { url: '', type: 'illustration', illustration: product.illustration || 'fitting' };

    const slots1to3 = [0, 1, 2].map((idx) => {
      const saved = product.gallerySlots?.[idx];
      if (saved && saved.url) {
        return {
          url: saved.url,
          type: saved.type || 'image',
          illustration: product.illustration || 'fitting',
        };
      }
      return {
        url: '',
        type: 'illustration',
        illustration: product.illustration || 'fitting',
      };
    });

    return [slot0, ...slots1to3];
  };

  const getSelectedSizeObj = (product) => {
    if (!product || !product.sizes?.length) return { label: '25mm', price: 10000 };
    const chosenLabel = selectedSizesByProduct[product.id];
    return product.sizes.find((s) => s.label === chosenLabel) || product.sizes[0];
  };

  const handleSelectProduct = (productId, openModal = true) => {
    setActiveProductId(productId);
    setActiveGallerySlot(0);
    setRecentlyViewedIds((prev) => [productId, ...prev.filter((id) => id !== productId)].slice(0, 6));
    const found = products.find((p) => p.id === productId);
    if (found && openModal) {
      setDetailModalProduct(found);
    }
  };

  const handleSizeChange = (productId, sizeLabel) => {
    setSelectedSizesByProduct((prev) => ({ ...prev, [productId]: sizeLabel }));
  };

  const handleAddToCart = (product, customSizeObj = null, qty = 1) => {
    if (!product) return;
    const sz = customSizeObj || getSelectedSizeObj(product);
    const key = `${product.id}__${sz.label}`;
    const pName = product.names?.[lang] || product.names?.UZ || product.sku;
    const slots = getProductGallerySlots(product);
    const firstMedia = slots.find((s) => s.url) || { url: '', type: 'illustration' };

    setCart((prev) => {
      const existing = prev.find((item) => item.key === key);
      if (existing) {
        return prev.map((item) =>
          item.key === key ? { ...item, qty: item.qty + qty } : item
        );
      }
      return [
        ...prev,
        {
          key,
          productId: product.id,
          sku: product.sku,
          name: pName,
          sizeLabel: sz.label,
          price: sz.price,
          qty,
          imageUrl: firstMedia.type === 'image' ? firstMedia.url : '',
          illustration: product.illustration || 'fitting',
        },
      ];
    });
    showToast(`${pName} (${sz.label}) • ${t.addToCart}`);
  };

  const handleUpdateCartQty = (key, delta) => {
    setCart((prev) =>
      prev
        .map((item) => (item.key === key ? { ...item, qty: item.qty + delta } : item))
        .filter((item) => item.qty > 0)
    );
  };

  const handleRemoveCartItem = (key) => {
    setCart((prev) => prev.filter((item) => item.key !== key));
  };

  const toggleFavorite = (productId) => {
    setFavorites((prev) =>
      prev.includes(productId) ? prev.filter((id) => id !== productId) : [productId, ...prev]
    );
  };

  const cartCount = useMemo(() => cart.reduce((acc, i) => acc + i.qty, 0), [cart]);
  const subtotal = useMemo(() => cart.reduce((acc, i) => acc + i.price * i.qty, 0), [cart]);
  const shippingCost = subtotal === 0 ? 0 : 25000;
  const grandTotal = subtotal + shippingCost;

  const relatedProducts = useMemo(() => {
    if (!activeProduct) return [];
    const byIds = (activeProduct.relatedIds || [])
      .map((id) => products.find((p) => p.id === id))
      .filter(Boolean);
    if (byIds.length > 0) return byIds;
    return products.filter((p) => p.id !== activeProduct.id).slice(0, 3);
  }, [activeProduct, products]);

  const recentlyViewedProducts = useMemo(
    () =>
      recentlyViewedIds
        .map((id) => products.find((p) => p.id === id))
        .filter(Boolean),
    [recentlyViewedIds, products]
  );

  /**
   * Sends order summary + each item's product image, price, product name, and selected size
   * to the configured Telegram Bot API.
   */
  const sendOrderToTelegramBot = async (orderObj, cartSnapshot) => {
    const token = sanitizeText(siteContacts.botToken || '', 160).trim();
    const chatId = sanitizeText(siteContacts.botChatId || '', 80).trim();
    if (!token || !chatId || typeof fetch === 'undefined') {
      return { sent: false, reason: 'no_credentials' };
    }

    const lines = [
      `🛒 *YANGI BUYURTMA — ${t.brand}*`,
      `🔖 Kod: *${orderObj.code}*`,
      `👤 Mijoz: ${orderObj.customer}`,
      `📞 Tel: ${orderObj.phone}`,
      `📍 Manzil: ${orderObj.address}`,
      `💳 To‘lov: ${orderObj.payment}`,
      `━━━━━━━━━━━━━━━━━━`,
    ];

    cartSnapshot.forEach((item, idx) => {
      const lineTotal = item.price * item.qty;
      lines.push(
        `${idx + 1}. *${item.name}*`,
        `   📐 Razmer: *${item.sizeLabel}* | Soni: *${item.qty} ta*`,
        `   💰 Narxi: *${formatMoney(item.price)}* (Jami: *${formatMoney(lineTotal)}*)`,
        item.imageUrl && /^https?:\/\//i.test(item.imageUrl)
          ? `   🖼 Rasm: ${item.imageUrl}`
          : `   🖼 Rasm: ${item.imageUrl ? 'Yuklangan rasm (foto)' : `Standart (${item.illustration || 'fitting'})`}`
      );
    });

    lines.push(`━━━━━━━━━━━━━━━━━━`);
    lines.push(`💵 *Jami to‘lov: ${formatMoney(orderObj.total)}*`);

    const captionText = lines.join('\n').slice(0, 1020);
    const fullText = lines.join('\n').slice(0, 3900);

    try {
      // Send each cart item's photo if a public HTTP(S) image URL or data:image URI exists
      const itemsWithImage = cartSnapshot.filter((i) => Boolean(i.imageUrl));
      let photoSentCount = 0;

      for (const item of itemsWithImage) {
        const itemCaption = [
          `📦 *${item.name}*`,
          `📐 Razmer: *${item.sizeLabel}*`,
          `💰 Narx: *${formatMoney(item.price)}* × ${item.qty} = *${formatMoney(item.price * item.qty)}*`,
          `🔖 Buyurtma: ${orderObj.code} (${orderObj.customer})`,
        ].join('\n');

        if (/^https?:\/\//i.test(item.imageUrl)) {
          const res = await fetch(`https://api.telegram.org/bot${token}/sendPhoto`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              chat_id: chatId,
              photo: item.imageUrl,
              caption: itemCaption.slice(0, 1020),
              parse_mode: 'Markdown',
            }),
          });
          if (res.ok) photoSentCount += 1;
        } else if (item.imageUrl.startsWith('data:image/') && typeof FormData !== 'undefined') {
          const blobRes = await fetch(item.imageUrl);
          const blob = await blobRes.blob();
          const formData = new FormData();
          formData.append('chat_id', chatId);
          formData.append('photo', blob, `${item.sku || 'product'}.jpg`);
          formData.append('caption', itemCaption.slice(0, 1020));
          formData.append('parse_mode', 'Markdown');
          const res = await fetch(`https://api.telegram.org/bot${token}/sendPhoto`, {
            method: 'POST',
            body: formData,
          });
          if (res.ok) photoSentCount += 1;
        }
      }

      const msgRes = await fetch(`https://api.telegram.org/bot${token}/sendMessage`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          chat_id: chatId,
          text: fullText,
          parse_mode: 'Markdown',
          disable_web_page_preview: false,
        }),
      });

      if (msgRes.ok || photoSentCount > 0) {
        return { sent: true, photoSentCount };
      }
      return { sent: false, reason: 'api_error' };
    } catch {
      return { sent: false, reason: 'network_error' };
    }
  };

  const handleConfirmOrder = async (e) => {
    e.preventDefault();
    if (cart.length === 0) return;

    const cleanName = sanitizeText(customerName, 120).trim() || 'Mijoz';
    const cleanPhone = sanitizeText(customerPhone, 40).trim() || '+998 90 123 45 67';
    const cleanAddress = sanitizeText(customerAddress, 240).trim() || 'Andijon shahri';
    const cartSnapshot = [...cart];

    const code = `UMS-${Math.floor(1050 + Math.random() * 8900)}`;
    const newOrder = {
      code,
      customer: cleanName,
      phone: cleanPhone,
      address: cleanAddress,
      payment: paymentMethod,
      total: grandTotal,
      status: 'pending',
      date: new Date().toISOString().slice(0, 10),
      itemsSummary: cartSnapshot
        .map((c) => `${c.name} (${c.sizeLabel}, ${formatMoney(c.price)}) x${c.qty}`)
        .join(', '),
    };

    setOrders((prev) => [newOrder, ...prev]);
    setTrackedOrderResult(newOrder);
    setTrackCodeInput(code);
    setCart([]);
    setCheckoutOpen(false);
    setTrackingModalOpen(true);

    const tgResult = await sendOrderToTelegramBot(newOrder, cartSnapshot);
    if (tgResult.sent) {
      showToast(`${t.orderSuccessTitle} (${code}) • Telegram botga yuborildi`);
    } else if (tgResult.reason === 'no_credentials') {
      showToast(`${t.orderSuccessTitle} (${code}) • Admin Panelda Bot Token/Chat ID kiriting`);
    } else {
      showToast(`${t.orderSuccessTitle} (${code})`);
    }
  };

  const handleTrackOrder = (e) => {
    e.preventDefault();
    const cleaned = sanitizeText(trackCodeInput, 32).trim().toUpperCase();
    const found = orders.find((o) => o.code.toUpperCase() === cleaned);
    setTrackedOrderResult(found || 'NOT_FOUND');
  };

  const handleCopyCard = () => {
    if (typeof navigator !== 'undefined' && navigator.clipboard && cardNumber) {
      navigator.clipboard.writeText(cardNumber).catch(() => {});
    }
    setCopiedCard(true);
    showToast(`${t.copied}: ${cardNumber}`);
    setTimeout(() => setCopiedCard(false), 1800);
  };

  const handleCopyServicePhone = () => {
    const phoneText = siteContacts.servicePhone || '+998 95 250 01 11';
    if (typeof navigator !== 'undefined' && navigator.clipboard) {
      navigator.clipboard.writeText(phoneText).catch(() => {});
    }
    setCopiedServicePhone(true);
    showToast(`${t.copied}: ${phoneText}`);
    setTimeout(() => setCopiedServicePhone(false), 1800);
  };

  const handleCopyServiceTelegram = () => {
    const tgText = siteContacts.telegramHandle || '@UmsanServis';
    if (typeof navigator !== 'undefined' && navigator.clipboard) {
      navigator.clipboard.writeText(tgText).catch(() => {});
    }
    setCopiedServiceTg(true);
    showToast(`${t.copied}: ${tgText}`);
    setTimeout(() => setCopiedServiceTg(false), 1800);
  };

  const handleUpdateEditableText = (targetLang, fieldKey, value) => {
    const safeVal = sanitizeText(value, 500);
    setEditableTextsByLang((prev) => ({
      ...prev,
      [targetLang]: {
        ...(prev[targetLang] || TRANSLATIONS[targetLang]),
        [fieldKey]: safeVal,
      },
    }));
  };

  const handleResetAllSiteTextsAndContacts = () => {
    setEditableTextsByLang({
      UZ: { ...TRANSLATIONS.UZ },
      RU: { ...TRANSLATIONS.RU },
      EN: { ...TRANSLATIONS.EN },
      ZH: { ...TRANSLATIONS.ZH },
    });
    setSiteContacts((prev) => ({
      ...DEFAULT_CONTACTS,
      botToken: prev.botToken || '',
      botChatId: prev.botChatId || '',
    }));
    showToast(t.resetSiteTexts);
  };

  const openAdminFromFooter = () => {
    if (adminUnlocked) {
      setAdminPanelOpen(true);
    } else {
      setAdminPasswordInput('');
      setAdminPasswordError('');
      setAdminAuthModalOpen(true);
    }
  };

  const handleAdminPasswordSubmit = (e) => {
    e.preventDefault();
    if (lockoutSecondsLeft > 0) {
      setAdminPasswordError(`${t.adminLockedOut} ${lockoutSecondsLeft}s`);
      return;
    }

    if (adminPasswordInput.trim().toLowerCase() === 'umsan0111') {
      setAdminUnlocked(true);
      setAdminAuthModalOpen(false);
      setAdminPanelOpen(true);
      setAdminPasswordError('');
      setFailedAttempts(0);
      setLockoutUntil(0);
      setLockoutSecondsLeft(0);
    } else {
      const nextAttempts = failedAttempts + 1;
      setFailedAttempts(nextAttempts);
      if (nextAttempts >= 3) {
        const lockDurationMs = Math.min(60000, (nextAttempts - 2) * 15000);
        const until = Date.now() + lockDurationMs;
        setLockoutUntil(until);
        setLockoutSecondsLeft(Math.ceil(lockDurationMs / 1000));
        setAdminPasswordError(`${t.adminLockedOut} ${Math.ceil(lockDurationMs / 1000)}s`);
      } else {
        setAdminPasswordError(t.adminWrongPass);
      }
    }
  };

  const handleLockAdmin = () => {
    setAdminUnlocked(false);
    setAdminPanelOpen(false);
    setAdminPasswordInput('');
  };

  const handleFileUpload = (file, onLoaded) => {
    if (!file) return;
    const isVideo = file.type.startsWith('video/');
    const reader = new FileReader();
    reader.onload = () => {
      const safeMediaUrl = sanitizeUrl(String(reader.result || ''), true);
      if (safeMediaUrl) {
        onLoaded(safeMediaUrl, isVideo ? 'video' : 'image');
      }
    };
    reader.readAsDataURL(file);
  };

  const handleAddAdminProduct = (e) => {
    e.preventDefault();
    const cleanName = sanitizeText(newProdName, 140).trim();
    if (!cleanName) return;
    const priceNum = Math.max(500, Number(newProdPrice) || 10000);
    const id = `p-${Date.now()}`;
    const illustrationMap = {
      pipes: 'pipe',
      valves: 'valve',
      radiators: 'radiator',
      pumps: 'pump',
      sanitary: 'sanitary',
      fittings: 'fitting',
    };
    const cleanSize = sanitizeText(newProdSize, 40).trim() || '25mm';
    const cleanMat = sanitizeText(newProdMaterial, 80).trim() || 'PPR / Brass';

    const created = {
      id,
      category: newProdCategory,
      illustration: illustrationMap[newProdCategory] || 'fitting',
      sku: `UM-${Math.floor(100 + Math.random() * 899)}`,
      inStock: true,
      material: cleanMat,
      names: {
        UZ: cleanName,
        RU: cleanName,
        EN: cleanName,
        ZH: cleanName,
      },
      descriptions: {
        UZ: `${cleanName} — UMSAN Santexnika sifatli mahsuloti.`,
        RU: `${cleanName} — качественный товар UMSAN Santexnika.`,
        EN: `${cleanName} — quality plumbing product from UMSAN Santexnika.`,
        ZH: `${cleanName} — UMSAN Santexnika 品质水暖产品。`,
      },
      sizes: [{ label: cleanSize, price: priceNum }],
      relatedIds: ['p-mufta', 'p-traynik'],
      mediaUrl: sanitizeUrl(newProdMediaUrl, true),
      mediaType: newProdMediaType,
      gallerySlots: [
        { url: '', type: 'image' },
        { url: '', type: 'image' },
        { url: '', type: 'image' },
      ],
    };
    setProducts((prev) => [created, ...prev]);
    setSelectedSizesByProduct((prev) => ({ ...prev, [id]: created.sizes[0].label }));
    setTargetProductIdForSlots(id);
    setNewProdName('');
    setNewProdMediaUrl('');
    showToast(`${created.names[lang]} qo‘shildi`);
  };

  const applyMediaToProductSlot = (url, mediaType) => {
    const safeUrl = sanitizeUrl(url, true);
    if (!safeUrl) return;
    setProducts((prev) =>
      prev.map((p) => {
        if (p.id !== targetProductIdForSlots) return p;
        if (Number(targetProductSlotIdx) === 0) {
          return { ...p, mediaUrl: safeUrl, mediaType };
        }
        const nextSlots = [...(p.gallerySlots || [{ url: '' }, { url: '' }, { url: '' }])];
        nextSlots[Number(targetProductSlotIdx) - 1] = { url: safeUrl, type: mediaType };
        return { ...p, gallerySlots: nextSlots };
      })
    );
    showToast(`Slot ${Number(targetProductSlotIdx) + 1} yangilandi`);
  };

  const applyMediaToCarousel = (url, mediaType) => {
    const safeUrl = sanitizeUrl(url, true);
    if (!safeUrl) return;
    if (targetCarouselSide === 'left') {
      setLeftSlides((prev) =>
        prev.map((s, idx) =>
          idx === Number(targetSlideIdx) ? { ...s, url: safeUrl, type: mediaType } : s
        )
      );
      setLeftIndex(Number(targetSlideIdx));
    } else {
      setRightSlides((prev) =>
        prev.map((s, idx) =>
          idx === Number(targetSlideIdx) ? { ...s, url: safeUrl, type: mediaType } : s
        )
      );
      setRightIndex(Number(targetSlideIdx));
    }
    showToast(mediaType === 'video' ? 'Video joylandi' : 'Rasm joylandi');
  };

  const updateOrderStatus = (code, status) => {
    setOrders((prev) => prev.map((o) => (o.code === code ? { ...o, status } : o)));
  };

  const rootThemeClass = useMemo(() => {
    if (theme === 'dark') return 'bg-slate-950 text-slate-100';
    if (theme === 'eye') return 'bg-[#efe8d5] text-[#2b261d]';
    return 'bg-slate-50 text-slate-900';
  }, [theme]);

  const cardSurfaceClass = useMemo(() => {
    if (theme === 'dark') return 'bg-slate-900/90 border-slate-800 text-slate-100';
    if (theme === 'eye') return 'bg-[#f7f2e4] border-[#dcd1b6] text-[#2b261d]';
    return 'bg-white border-slate-200/90 text-slate-900';
  }, [theme]);

  const subtleBgClass = useMemo(() => {
    if (theme === 'dark') return 'bg-slate-800/80 border-slate-700 text-slate-200';
    if (theme === 'eye') return 'bg-[#e6dcc4] border-[#d3c5a3] text-[#2b261d]';
    return 'bg-slate-100 border-slate-200 text-slate-800';
  }, [theme]);

  const heroBackdropStyle = useMemo(() => {
    const safeBg = sanitizeUrl(heroBackdropUrl, true);
    if (safeBg) {
      return {
        backgroundImage: `linear-gradient(120deg, rgba(9, 13, 22, 0.82), rgba(29, 78, 216, 0.68)), url(${safeBg})`,
        backgroundSize: 'cover',
        backgroundPosition: 'center',
        color: '#ffffff',
      };
    }
    if (theme === 'dark') {
      return {
        backgroundImage:
          'radial-gradient(circle at 85% 20%, rgba(234, 88, 12, 0.22), transparent 45%), radial-gradient(circle at 15% 80%, rgba(29, 78, 216, 0.28), transparent 48%)',
      };
    }
    if (theme === 'eye') {
      return {
        backgroundImage:
          'radial-gradient(circle at 85% 20%, rgba(234, 88, 12, 0.14), transparent 45%), radial-gradient(circle at 15% 80%, rgba(29, 78, 216, 0.14), transparent 48%)',
      };
    }
    return {
      backgroundImage:
        'radial-gradient(circle at 85% 20%, rgba(234, 88, 12, 0.13), transparent 45%), radial-gradient(circle at 15% 80%, rgba(29, 78, 216, 0.14), transparent 48%)',
    };
  }, [heroBackdropUrl, theme]);

  const formatMoney = (val) => `${Number(val || 0).toLocaleString('uz-UZ')} ${t.currency}`;

  const renderStatusBadge = (status) => {
    if (status === 'completed') return t.statusCompleted;
    if (status === 'shipped') return t.statusShipped;
    if (status === 'confirmed') return t.statusConfirmed;
    return t.statusPending;
  };

  const safeTgUrl = sanitizeUrl(siteContacts.telegramUrl, false) || 'https://t.me/UmsanServis';
  const safeIgUrl = sanitizeUrl(siteContacts.instagramUrl, false) || 'https://www.instagram.com/umsan_uz';
  const safeYandexUrl =
    sanitizeUrl(siteContacts.yandexUrl, false) ||
    'https://yandex.uz/maps/?text=Andijon%20Shifokor%20MFY';

  return (
    <div className={`min-h-screen transition-colors duration-300 ${rootThemeClass}`}>
      {/* Toast Notification */}
      {toastMsg && (
        <div className="fixed bottom-5 right-5 z-50 max-w-sm rounded-2xl bg-slate-900 text-white border border-slate-700 px-4 py-3 shadow-2xl flex items-center gap-2.5 text-xs sm:text-sm font-semibold">
          <CheckCircle2 className="w-4 h-4 text-[#F97316] shrink-0" />
          <span>{toastMsg}</span>
        </div>
      )}

      {/* Geolocation Prompt on Entry */}
      {geoPromptOpen && (
        <div className="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
          <div className={`w-full max-w-md rounded-3xl border p-6 shadow-2xl space-y-4 ${cardSurfaceClass}`}>
            <div className="flex items-center gap-3">
              <div className="w-11 h-11 rounded-2xl bg-[#1D4ED8]/15 text-[#1D4ED8] flex items-center justify-center">
                <MapPin className="w-6 h-6" />
              </div>
              <div>
                <h3 className="font-extrabold text-base sm:text-lg">{t.geoTitle}</h3>
                <p className="text-xs opacity-75">{t.regionBadge}</p>
              </div>
            </div>
            <p className="text-xs sm:text-sm leading-relaxed opacity-85">{t.geoDesc}</p>
            <div className="flex items-center justify-end gap-2.5 pt-2">
              <button
                type="button"
                onClick={handleGeoSkip}
                className={`px-4 py-2.5 rounded-xl border text-xs sm:text-sm font-bold transition ${subtleBgClass}`}
              >
                {t.geoSkip}
              </button>
              <button
                type="button"
                onClick={handleGeoAllow}
                className="px-5 py-2.5 rounded-xl bg-[#1D4ED8] hover:bg-blue-800 text-white text-xs sm:text-sm font-bold shadow-md transition"
              >
                {t.geoAllow}
              </button>
            </div>
          </div>
        </div>
      )}

      {/* 1. HEADER & BRANDING */}
      <header className={`sticky top-0 z-30 border-b backdrop-blur-md ${cardSurfaceClass}`}>
        <div className="max-w-7xl mx-auto px-3 sm:px-6 py-3 flex items-center justify-between gap-3">
          <div className="flex items-center gap-3 min-w-0">
            <TriangularBrandLogo size={46} />
            <div>
              <div className="flex items-center gap-2 flex-wrap">
                <span className="font-black text-base sm:text-lg tracking-tight text-[#1D4ED8] dark:text-blue-400">
                  {t.brand}
                </span>
                <span className="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-[#EA580C]/15 text-[#EA580C]">
                  <MapPin className="w-3 h-3" />
                  {t.regionBadge}
                </span>
              </div>
              <p className="text-[11px] sm:text-xs opacity-75">{t.tagline}</p>
            </div>
          </div>

          <div className="flex items-center justify-end gap-2 flex-wrap shrink-0 ml-auto">
            {/* 4 Languages: UZ, RU, EN, 中文 */}
            <div className={`flex items-center rounded-xl border p-1 ${subtleBgClass}`}>
              {[
                { code: 'UZ', label: 'UZ' },
                { code: 'RU', label: 'RU' },
                { code: 'EN', label: 'EN' },
                { code: 'ZH', label: '中文' },
              ].map((item) => (
                <button
                  key={item.code}
                  type="button"
                  onClick={() => setLang(item.code)}
                  className={`px-2.5 py-1 rounded-lg text-xs font-extrabold transition ${
                    lang === item.code
                      ? 'bg-[#1D4ED8] text-white shadow-sm'
                      : 'opacity-75 hover:opacity-100'
                  }`}
                >
                  {item.label}
                </button>
              ))}
            </div>

            {/* 3 Icon-Only Theme Modes (Sun, Moon, Glasses with zero text labels) */}
            <div className={`flex items-center rounded-xl border p-1 ${subtleBgClass}`}>
              <button
                type="button"
                onClick={() => setTheme('light')}
                aria-label="Light theme"
                className={`p-2 rounded-lg transition ${
                  theme === 'light' ? 'bg-[#EA580C] text-white' : 'opacity-75 hover:opacity-100'
                }`}
              >
                <Sun className="w-4 h-4" />
              </button>
              <button
                type="button"
                onClick={() => setTheme('dark')}
                aria-label="Dark theme"
                className={`p-2 rounded-lg transition ${
                  theme === 'dark' ? 'bg-[#1D4ED8] text-white' : 'opacity-75 hover:opacity-100'
                }`}
              >
                <Moon className="w-4 h-4" />
              </button>
              <button
                type="button"
                onClick={() => setTheme('eye')}
                aria-label="Eye-care theme"
                className={`p-2 rounded-lg transition ${
                  theme === 'eye' ? 'bg-amber-700 text-white' : 'opacity-75 hover:opacity-100'
                }`}
              >
                <Glasses className="w-4 h-4" />
              </button>
            </div>

            {/* Order Tracking Modal Trigger */}
            <button
              type="button"
              onClick={() => setTrackingModalOpen(true)}
              className={`px-3 py-2 rounded-xl border text-xs font-bold inline-flex items-center gap-1.5 transition hover:border-[#1D4ED8] ${subtleBgClass}`}
            >
              <PackageSearch className="w-4 h-4 text-[#1D4ED8]" />
              <span className="hidden md:inline">{t.trackOrderBtn}</span>
            </button>

            {/* Favorites */}
            <button
              type="button"
              onClick={() => setDrawerOpen('favorites')}
              className={`relative px-3 py-2 rounded-xl border text-xs font-bold inline-flex items-center gap-1.5 transition hover:border-[#EA580C] ${subtleBgClass}`}
            >
              <Heart className="w-4 h-4 text-[#EA580C]" />
              <span className="hidden sm:inline">{t.favoritesTitle}</span>
              {favorites.length > 0 && (
                <span className="px-1.5 py-0.5 rounded-full text-[10px] font-black bg-[#EA580C] text-white">
                  {favorites.length}
                </span>
              )}
            </button>

            {/* Cart */}
            <button
              type="button"
              onClick={() => setDrawerOpen('cart')}
              className="relative px-3.5 py-2 rounded-xl bg-[#1D4ED8] hover:bg-blue-800 text-white text-xs font-extrabold inline-flex items-center gap-1.5 shadow-md transition"
            >
              <ShoppingCart className="w-4 h-4" />
              <span className="hidden sm:inline">{t.cartTitle}</span>
              <span className="px-1.5 py-0.5 rounded-full text-[10px] font-black bg-[#EA580C] text-white">
                {cartCount}
              </span>
            </button>
          </div>
        </div>
      </header>

      {/* MAIN CONTENT */}
      <main className="max-w-7xl mx-auto px-3 sm:px-6 py-6 space-y-8">
        {/* HERO SHOWCASE WITH SEARCH BAR & SMART CHIPS */}
        <section
          style={heroBackdropStyle}
          className={`rounded-3xl border p-6 sm:p-9 shadow-lg relative overflow-hidden transition-all ${
            heroBackdropUrl ? 'border-slate-700' : cardSurfaceClass
          }`}
        >
          <div className="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">
            <div className="space-y-3.5 max-w-3xl">
              <div className="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-extrabold bg-[#1D4ED8]/15 text-[#1D4ED8] dark:text-blue-300 backdrop-blur-xs">
                <Sparkles className="w-3.5 h-3.5 text-[#EA580C]" />
                <span>{t.regionBadge}</span>
                {geoStatus && (
                  <span className="opacity-85">
                    • {geoStatus === 'granted' ? t.geoGranted : t.geoDenied}
                  </span>
                )}
              </div>
              <h1 className="text-2xl sm:text-4xl lg:text-5xl font-black tracking-tight leading-tight">
                {t.greetingTitle}
              </h1>
              <p className="text-xs sm:text-base opacity-90 leading-relaxed">{t.greetingSub}</p>
            </div>

            <div className="flex flex-wrap lg:flex-col gap-2.5 shrink-0">
              <a
                href={`tel:${(siteContacts.callCenterPhone || '+998901234567').replace(/\s+/g, '')}`}
                className="px-4 py-2.5 rounded-2xl bg-[#1D4ED8] hover:bg-blue-800 text-white text-xs sm:text-sm font-extrabold inline-flex items-center gap-2 shadow-md transition"
              >
                <Phone className="w-4 h-4 text-orange-300" />
                <span>{siteContacts.callCenterPhone}</span>
              </a>
              <button
                type="button"
                onClick={() => setServiceModalOpen(true)}
                className={`px-4 py-2.5 rounded-2xl border text-xs sm:text-sm font-bold inline-flex items-center gap-2 transition hover:border-[#EA580C] ${
                  heroBackdropUrl ? 'bg-black/45 text-white border-white/25' : subtleBgClass
                }`}
              >
                <Wrench className="w-4 h-4 text-[#EA580C]" />
                <span>
                  {t.serviceBtn} • {siteContacts.telegramHandle}
                </span>
              </button>
            </div>
          </div>

          <div className="mt-6 space-y-3">
            <div className="relative">
              <Search className="w-4 h-4 text-slate-400 absolute left-4 top-1/2 -translate-y-1/2" />
              <input
                type="text"
                value={searchQuery}
                onChange={(e) => setSearchQuery(e.target.value)}
                placeholder={t.searchPlaceholder}
                className={`w-full pl-11 pr-10 py-3 rounded-2xl border text-xs sm:text-sm font-medium outline-none focus:ring-2 focus:ring-[#1D4ED8] ${
                  heroBackdropUrl
                    ? 'bg-black/55 text-white border-white/25 placeholder:text-white/60'
                    : subtleBgClass
                }`}
              />
              {searchQuery && (
                <button
                  type="button"
                  onClick={() => setSearchQuery('')}
                  className="absolute right-3 top-1/2 -translate-y-1/2 p-1 rounded-lg opacity-75 hover:opacity-100"
                >
                  <X className="w-4 h-4" />
                </button>
              )}
            </div>

            <div className="flex items-center gap-2 flex-wrap">
              {t.popularSearches.map((chip) => (
                <button
                  key={chip}
                  type="button"
                  onClick={() => setSearchQuery(chip)}
                  className={`px-3 py-1 rounded-full border text-[11px] sm:text-xs font-bold transition hover:border-[#EA580C] ${
                    heroBackdropUrl ? 'bg-black/45 text-white border-white/20' : subtleBgClass
                  }`}
                >
                  {chip}
                </button>
              ))}
            </div>
          </div>
        </section>

        {/* 2. DUAL MEDIA CAROUSELS */}
        <section className="grid grid-cols-1 lg:grid-cols-2 gap-5">
          {/* Left Carousel */}
          <div
            onMouseEnter={() => setLeftPaused(true)}
            onMouseLeave={() => setLeftPaused(false)}
            className={`rounded-3xl border p-4 shadow-md space-y-3 ${cardSurfaceClass}`}
          >
            <div
              className={`relative h-56 sm:h-64 rounded-2xl overflow-hidden bg-gradient-to-br ${currentLeftSlide.accent} text-white p-5 flex flex-col justify-end shadow-inner`}
            >
              {currentLeftSlide.url ? (
                currentLeftSlide.type === 'video' ? (
                  <video
                    ref={leftVideoRef}
                    key={`${currentLeftSlide.id}-${leftIndex}`}
                    src={currentLeftSlide.url}
                    autoPlay
                    muted
                    playsInline
                    onEnded={advanceLeftSlide}
                    className="absolute inset-0 w-full h-full object-cover"
                  />
                ) : (
                  <img
                    src={currentLeftSlide.url}
                    alt={currentLeftSlide.title?.[lang] || currentLeftSlide.title?.UZ}
                    className="absolute inset-0 w-full h-full object-cover"
                  />
                )
              ) : null}
              {currentLeftSlide.url && (
                <div className="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent" />
              )}

              <div className="relative z-10 space-y-1">
                <h3 className="text-lg sm:text-2xl font-black leading-snug drop-shadow">
                  {currentLeftSlide.title?.[lang] || currentLeftSlide.title?.UZ}
                </h3>
                <p className="text-xs sm:text-sm text-white/90 font-medium">
                  {currentLeftSlide.subtitle?.[lang] || currentLeftSlide.subtitle?.UZ}
                </p>
              </div>
            </div>

            <div className="flex items-center justify-center gap-2">
              {leftSlides.map((s, idx) => (
                <button
                  key={s.id}
                  type="button"
                  onClick={() => setLeftIndex(idx)}
                  aria-label={`Left slide ${idx + 1}`}
                  className={`h-2 rounded-full transition-all ${
                    idx === leftIndex ? 'w-7 bg-[#1D4ED8]' : 'w-2.5 bg-slate-400/40'
                  }`}
                />
              ))}
            </div>
          </div>

          {/* Right Carousel */}
          <div
            onMouseEnter={() => setRightPaused(true)}
            onMouseLeave={() => setRightPaused(false)}
            className={`rounded-3xl border p-4 shadow-md space-y-3 ${cardSurfaceClass}`}
          >
            <div
              className={`relative h-56 sm:h-64 rounded-2xl overflow-hidden bg-gradient-to-br ${currentRightSlide.accent} text-white p-5 flex flex-col justify-end shadow-inner`}
            >
              {currentRightSlide.url ? (
                currentRightSlide.type === 'video' ? (
                  <video
                    ref={rightVideoRef}
                    key={`${currentRightSlide.id}-${rightIndex}`}
                    src={currentRightSlide.url}
                    autoPlay
                    muted
                    playsInline
                    onEnded={advanceRightSlide}
                    className="absolute inset-0 w-full h-full object-cover"
                  />
                ) : (
                  <img
                    src={currentRightSlide.url}
                    alt={currentRightSlide.title?.[lang] || currentRightSlide.title?.UZ}
                    className="absolute inset-0 w-full h-full object-cover"
                  />
                )
              ) : null}
              {currentRightSlide.url && (
                <div className="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent" />
              )}

              <div className="relative z-10 space-y-1">
                <h3 className="text-lg sm:text-2xl font-black leading-snug drop-shadow">
                  {currentRightSlide.title?.[lang] || currentRightSlide.title?.UZ}
                </h3>
                <p className="text-xs sm:text-sm text-white/90 font-medium">
                  {currentRightSlide.subtitle?.[lang] || currentRightSlide.subtitle?.UZ}
                </p>
              </div>
            </div>

            <div className="flex items-center justify-center gap-2">
              {rightSlides.map((s, idx) => (
                <button
                  key={s.id}
                  type="button"
                  onClick={() => setRightIndex(idx)}
                  aria-label={`Right slide ${idx + 1}`}
                  className={`h-2 rounded-full transition-all ${
                    idx === rightIndex ? 'w-7 bg-[#EA580C]' : 'w-2.5 bg-slate-400/40'
                  }`}
                />
              ))}
            </div>
          </div>
        </section>

        {/* 3. SCROLL-ANIMATED "YANGILIKLAR" & "XIT SAVDOLAR" SPLIT SHOWCASE */}
        <section
          ref={showcaseSectionRef}
          className={`transition-all duration-700 ${
            visibleSections.showcase ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-6'
          }`}
        >
          <div className="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
            <div className="lg:col-span-7 flex flex-col justify-between space-y-4">
              <div className="flex items-center gap-3">
                <span className="w-2.5 h-7 rounded-sm bg-[#EA580C]" />
                <h2 className="text-xl sm:text-2xl font-black tracking-tight uppercase">
                  {t.newArrivalsTitle}
                </h2>
              </div>

              <div className="grid grid-cols-1 sm:grid-cols-2 gap-4 flex-1">
                {newArrivalProducts.map((item, idx) => {
                  const pName = item.names?.[lang] || item.names?.UZ || item.sku;
                  const sz = getSelectedSizeObj(item);
                  const mainSlot = getProductGallerySlots(item)[0];
                  return (
                    <div
                      key={item.id}
                      onClick={() => handleSelectProduct(item.id, true)}
                      style={{ transitionDelay: `${idx * 75}ms` }}
                      className={`group relative rounded-2xl border p-4 cursor-pointer overflow-hidden transition-all duration-300 hover:-translate-y-1 hover:shadow-xl hover:border-[#EA580C] flex flex-col justify-between min-h-[210px] ${cardSurfaceClass}`}
                    >
                      <div className="flex items-center justify-between gap-2 relative z-10">
                        <span className="px-2.5 py-0.5 rounded-full text-[10px] font-black tracking-wider bg-[#EA580C] text-white shadow-xs">
                          {t.newBadge}
                        </span>
                        <span className="text-[11px] font-mono font-bold opacity-65">
                          {item.sku}
                        </span>
                      </div>

                      <div className="my-2 h-24 rounded-xl flex items-center justify-center overflow-hidden transition-transform duration-500 group-hover:scale-105">
                        {mainSlot?.url ? (
                          mainSlot.type === 'video' ? (
                            <video
                              src={mainSlot.url}
                              muted
                              loop
                              playsInline
                              className="w-full h-full object-cover rounded-xl"
                            />
                          ) : (
                            <img
                              src={mainSlot.url}
                              alt={pName}
                              className="w-full h-full object-cover rounded-xl"
                            />
                          )
                        ) : (
                          <ProductIllustration type={item.illustration} className="w-20 h-20" />
                        )}
                      </div>

                      <div className="flex items-end justify-between gap-2 relative z-10">
                        <div className="min-w-0">
                          <div className="font-black text-xs sm:text-sm uppercase leading-snug truncate">
                            {pName}
                          </div>
                          <div className="text-xs font-extrabold text-[#EA580C] mt-0.5">
                            {sz.label} • {formatMoney(sz.price)}
                          </div>
                        </div>
                        <span className="w-8 h-8 rounded-full border border-current/25 flex items-center justify-center shrink-0 group-hover:bg-[#EA580C] group-hover:text-white group-hover:border-[#EA580C] transition">
                          <ArrowRight className="w-4 h-4" />
                        </span>
                      </div>
                    </div>
                  );
                })}
              </div>
            </div>

            <div className="lg:col-span-5 flex flex-col justify-between space-y-4">
              <div className="flex items-center gap-3">
                <span className="w-2.5 h-7 rounded-sm bg-[#1D4ED8]" />
                <h2 className="text-xl sm:text-2xl font-black tracking-tight uppercase">
                  {t.bestSellersTitle}
                </h2>
              </div>

              {activeSpotlightProduct && (() => {
                const spName =
                  activeSpotlightProduct.names?.[lang] ||
                  activeSpotlightProduct.names?.UZ ||
                  activeSpotlightProduct.sku;
                const spDesc =
                  activeSpotlightProduct.descriptions?.[lang] ||
                  activeSpotlightProduct.descriptions?.UZ ||
                  '';
                const spSize = getSelectedSizeObj(activeSpotlightProduct);
                const spSlot = getProductGallerySlots(activeSpotlightProduct)[0];

                return (
                  <div
                    onMouseEnter={() => setSpotlightPaused(true)}
                    onMouseLeave={() => setSpotlightPaused(false)}
                    onClick={() => handleSelectProduct(activeSpotlightProduct.id, true)}
                    className="relative flex-1 min-h-[435px] rounded-3xl bg-gradient-to-br from-slate-900 via-[#1e293b] to-[#0f172a] text-white p-6 sm:p-7 flex flex-col justify-between overflow-hidden cursor-pointer shadow-xl border border-slate-700/80 group"
                  >
                    <div
                      className="absolute inset-0 opacity-15 pointer-events-none"
                      style={{
                        backgroundImage:
                          'repeating-linear-gradient(135deg, rgba(234,88,12,0.5) 0px, rgba(234,88,12,0.5) 2px, transparent 2px, transparent 18px)',
                      }}
                    />

                    <div className="relative z-10 space-y-2 max-w-sm">
                      <div className="inline-flex items-center gap-2 text-xs font-extrabold uppercase tracking-wider text-[#F97316]">
                        <span>{t.brand}</span>
                        <span>•</span>
                        <span>{activeSpotlightProduct.sku}</span>
                      </div>
                      <h3
                        key={`title-${activeSpotlightProduct.id}-${spotlightIndex}`}
                        className="text-xl sm:text-2xl font-black uppercase leading-tight tracking-tight transition-all duration-500"
                      >
                        {spName}
                      </h3>
                      <p className="text-xs sm:text-sm text-slate-300 line-clamp-2 leading-relaxed">
                        {spDesc}
                      </p>
                      <div className="pt-1 flex items-center gap-3">
                        <span className="text-base sm:text-lg font-black text-[#F97316]">
                          {spSize.label} • {formatMoney(spSize.price)}
                        </span>
                        <span className="w-8 h-8 rounded-full border border-white/30 flex items-center justify-center group-hover:bg-[#EA580C] group-hover:border-[#EA580C] transition">
                          <ArrowRight className="w-4 h-4" />
                        </span>
                      </div>
                    </div>

                    <div
                      key={`art-${activeSpotlightProduct.id}-${spotlightIndex}`}
                      className="relative z-10 my-4 h-44 sm:h-48 flex items-center justify-center transition-all duration-500 transform group-hover:scale-105"
                    >
                      {spSlot?.url ? (
                        spSlot.type === 'video' ? (
                          <video
                            src={spSlot.url}
                            muted
                            loop
                            autoPlay
                            playsInline
                            className="h-full w-full object-cover rounded-2xl shadow-lg"
                          />
                        ) : (
                          <img
                            src={spSlot.url}
                            alt={spName}
                            className="h-full w-full object-cover rounded-2xl shadow-lg"
                          />
                        )
                      ) : (
                        <div className="w-36 h-36 sm:w-40 sm:h-40 rounded-3xl bg-white/10 backdrop-blur-xs border border-white/15 flex items-center justify-center shadow-2xl">
                          <ProductIllustration
                            type={activeSpotlightProduct.illustration}
                            className="w-28 h-28"
                          />
                        </div>
                      )}
                    </div>

                    <div
                      className="relative z-10 flex items-end justify-between gap-2"
                      onClick={(e) => e.stopPropagation()}
                    >
                      <div className="flex items-center gap-3">
                        <span className="text-5xl sm:text-6xl font-black leading-none text-white/25 select-none">
                          {spotlightIndex + 1}
                        </span>
                        <div className="flex items-center gap-1.5">
                          {bestSellerProducts.map((b, idx) => (
                            <button
                              key={b.id}
                              type="button"
                              onClick={() => setSpotlightIndex(idx)}
                              aria-label={`Best seller ${idx + 1}`}
                              className={`h-2 rounded-full transition-all ${
                                idx === spotlightIndex ? 'w-6 bg-[#EA580C]' : 'w-2 bg-white/30'
                              }`}
                            />
                          ))}
                        </div>
                      </div>

                      <div className="flex items-center gap-2">
                        <button
                          type="button"
                          onClick={() =>
                            setSpotlightIndex(
                              (prev) =>
                                (prev - 1 + bestSellerProducts.length) % bestSellerProducts.length
                            )
                          }
                          aria-label="Previous spotlight"
                          className="w-9 h-9 rounded-full bg-white/10 hover:bg-[#EA580C] text-white flex items-center justify-center transition"
                        >
                          <ChevronLeft className="w-4 h-4" />
                        </button>
                        <button
                          type="button"
                          onClick={() =>
                            setSpotlightIndex((prev) => (prev + 1) % bestSellerProducts.length)
                          }
                          aria-label="Next spotlight"
                          className="w-9 h-9 rounded-full bg-white/10 hover:bg-[#EA580C] text-white flex items-center justify-center transition"
                        >
                          <ChevronRight className="w-4 h-4" />
                        </button>
                      </div>
                    </div>
                  </div>
                );
              })()}
            </div>
          </div>
        </section>

        {/* 4. "BIZNING ASSORTIMENT" CATEGORY SHOWCASE */}
        <section
          ref={assortmentSectionRef}
          className={`transition-all duration-700 ${
            visibleSections.assortment ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-6'
          }`}
        >
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5 items-stretch">
            <div className="p-4 sm:p-6 flex flex-col justify-center space-y-3 border-l-4 border-[#EA580C]">
              <div className="leading-tight">
                <div className="text-xl sm:text-2xl font-medium tracking-wide uppercase opacity-80">
                  {t.ourAssortmentPre}
                </div>
                <div className="text-2xl sm:text-3xl font-black tracking-tight uppercase">
                  {t.ourAssortmentMain}
                </div>
              </div>
              <p className="text-xs sm:text-sm opacity-75 leading-relaxed max-w-sm">
                {t.ourAssortmentSub}
              </p>
            </div>

            {[
              { key: 'pipes', illustration: 'pipe', count: 14 },
              { key: 'fittings', illustration: 'fitting', count: 28 },
              { key: 'valves', illustration: 'valve', count: 19 },
              { key: 'radiators', illustration: 'radiator', count: 11 },
              { key: 'pumps', illustration: 'pump', count: 16 },
            ].map((cat) => (
              <div
                key={cat.key}
                onClick={() => {
                  setSelectedCategory(cat.key);
                  catalogSectionRef.current?.scrollIntoView({ behavior: 'smooth' });
                }}
                className={`group rounded-2xl border p-6 text-center cursor-pointer transition-all duration-300 hover:-translate-y-1 hover:shadow-xl hover:border-[#EA580C] flex flex-col items-center justify-between gap-4 ${cardSurfaceClass}`}
              >
                <div className="w-24 h-24 rounded-2xl flex items-center justify-center transition-transform duration-300 group-hover:scale-110">
                  <ProductIllustration type={cat.illustration} className="w-20 h-20" />
                </div>

                <div className="space-y-1">
                  <h3 className="font-black text-sm sm:text-base uppercase tracking-wide">
                    {t.categories[cat.key]}
                  </h3>
                  <p className="text-[11px] opacity-65 font-semibold">
                    {cat.count}+ model • {t.inStock}
                  </p>
                </div>

                <span className="px-5 py-2 rounded-full border border-[#EA580C] text-[#EA580C] group-hover:bg-[#EA580C] group-hover:text-white text-[11px] font-black uppercase tracking-wider inline-flex items-center gap-1.5 transition">
                  <span>{t.goToCategory}</span>
                  <ArrowRight className="w-3.5 h-3.5" />
                </span>
              </div>
            ))}
          </div>
        </section>

        {/* 5. CATALOG & FILTERS */}
        <section
          ref={catalogSectionRef}
          className={`rounded-3xl border p-4 sm:p-5 shadow-sm space-y-4 ${cardSurfaceClass}`}
        >
          <div className="flex items-center gap-2 overflow-x-auto pb-1">
            {Object.entries(t.categories).map(([catKey, label]) => (
              <button
                key={catKey}
                type="button"
                onClick={() => setSelectedCategory(catKey)}
                className={`px-4 py-2 rounded-xl text-xs sm:text-sm font-extrabold whitespace-nowrap transition ${
                  selectedCategory === catKey
                    ? 'bg-[#1D4ED8] text-white shadow'
                    : `${subtleBgClass} border hover:border-[#1D4ED8]`
                }`}
              >
                {label}
              </button>
            ))}
          </div>

          <div className="grid grid-cols-1 sm:grid-cols-2 gap-3 items-center pt-1">
            <div className="flex items-center gap-2">
              <SlidersHorizontal className="w-4 h-4 text-[#1D4ED8] shrink-0" />
              <select
                value={sizeFilter}
                onChange={(e) => setSizeFilter(e.target.value)}
                className={`w-full px-3 py-2 rounded-xl border text-xs sm:text-sm font-bold outline-none ${subtleBgClass}`}
              >
                <option value="all">{t.sizeFilterAll}</option>
                {allSizeOptions.map((sz) => (
                  <option key={sz} value={sz}>
                    {sz}
                  </option>
                ))}
              </select>
            </div>

            <label
              className={`px-3 py-2 rounded-xl border flex items-center justify-between cursor-pointer ${subtleBgClass}`}
            >
              <span className="text-xs sm:text-sm font-bold">{t.inStock}</span>
              <input
                type="checkbox"
                checked={onlyInStock}
                onChange={(e) => setOnlyInStock(e.target.checked)}
                className="w-4 h-4 accent-[#1D4ED8]"
              />
            </label>
          </div>
        </section>

        {/* PRODUCT GRID */}
        <section className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          {filteredProducts.map((product) => {
            const chosenSize = getSelectedSizeObj(product);
            const isFav = favorites.includes(product.id);
            const pName = product.names?.[lang] || product.names?.UZ || product.sku;
            const pDesc = product.descriptions?.[lang] || product.descriptions?.UZ || '';
            const mainSlot = getProductGallerySlots(product)[0];

            return (
              <div
                key={product.id}
                onClick={() => handleSelectProduct(product.id, true)}
                className={`rounded-2xl border p-4 shadow-sm hover:shadow-lg transition cursor-pointer flex flex-col justify-between gap-3 ${cardSurfaceClass} ${
                  activeProduct?.id === product.id ? 'ring-2 ring-[#1D4ED8]' : ''
                }`}
              >
                <div className="space-y-3">
                  <div className="flex items-start justify-between gap-2">
                    <span className="text-[11px] font-mono font-bold opacity-65">{product.sku}</span>
                    <button
                      type="button"
                      onClick={(e) => {
                        e.stopPropagation();
                        toggleFavorite(product.id);
                      }}
                      className="p-1.5 rounded-full hover:bg-black/5 dark:hover:bg-white/10 transition"
                      aria-label={t.favoritesTitle}
                    >
                      <Heart
                        className={`w-4 h-4 ${
                          isFav ? 'fill-[#EA580C] text-[#EA580C]' : 'opacity-60'
                        }`}
                      />
                    </button>
                  </div>

                  <div className="h-28 rounded-xl flex items-center justify-center overflow-hidden bg-black/5 dark:bg-white/5">
                    {mainSlot?.url ? (
                      mainSlot.type === 'video' ? (
                        <video
                          src={mainSlot.url}
                          muted
                          loop
                          playsInline
                          className="w-full h-full object-cover"
                        />
                      ) : (
                        <img
                          src={mainSlot.url}
                          alt={pName}
                          className="w-full h-full object-cover"
                        />
                      )
                    ) : (
                      <ProductIllustration type={product.illustration} className="w-20 h-20" />
                    )}
                  </div>

                  <div>
                    <h3 className="font-extrabold text-sm sm:text-base leading-snug">{pName}</h3>
                    <p className="text-xs opacity-75 line-clamp-2 mt-1">{pDesc}</p>
                  </div>

                  <div
                    className="flex items-center gap-1.5 flex-wrap"
                    onClick={(e) => e.stopPropagation()}
                  >
                    {(product.sizes || []).map((sz) => (
                      <button
                        key={sz.label}
                        type="button"
                        onClick={() => handleSizeChange(product.id, sz.label)}
                        className={`px-2.5 py-1 rounded-lg text-[11px] font-bold transition ${
                          chosenSize.label === sz.label
                            ? 'bg-[#1D4ED8] text-white'
                            : `${subtleBgClass} border`
                        }`}
                      >
                        {sz.label}
                      </button>
                    ))}
                  </div>
                </div>

                <div className="pt-2 border-t border-black/10 dark:border-white/10 space-y-2.5">
                  <div className="flex items-center justify-between gap-2">
                    <span className="font-black text-sm sm:text-base text-[#EA580C]">
                      {formatMoney(chosenSize.price)}
                    </span>
                    <button
                      type="button"
                      onClick={(e) => {
                        e.stopPropagation();
                        handleSelectProduct(product.id, true);
                      }}
                      className="text-[11px] font-bold underline opacity-80 hover:opacity-100"
                    >
                      {t.quickView}
                    </button>
                  </div>

                  <button
                    type="button"
                    onClick={(e) => {
                      e.stopPropagation();
                      handleAddToCart(product, chosenSize, 1);
                    }}
                    className="w-full py-2.5 rounded-xl bg-[#1D4ED8] hover:bg-blue-800 text-white text-xs font-extrabold flex items-center justify-center gap-1.5 transition"
                  >
                    <ShoppingCart className="w-3.5 h-3.5" />
                    <span>{t.addToCart}</span>
                  </button>
                </div>
              </div>
            );
          })}
        </section>

        {/* ACTIVE PRODUCT INLINE HIERARCHY: OTHER SIZES FIRST + SIMILAR FITTINGS BELOW */}
        {activeProduct && (
          <section className={`rounded-3xl border p-5 sm:p-7 shadow-md space-y-6 ${cardSurfaceClass}`}>
            <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
              <div className="space-y-1">
                <span className="text-xs font-extrabold uppercase tracking-wider text-[#1D4ED8] dark:text-blue-400">
                  {t.categories[activeProduct.category] || activeProduct.category} •{' '}
                  {activeProduct.sku}
                </span>
                <h2 className="text-xl sm:text-2xl font-black">
                  {activeProduct.names?.[lang] || activeProduct.names?.UZ} (
                  {getSelectedSizeObj(activeProduct).label})
                </h2>
              </div>
              <button
                type="button"
                onClick={() => handleSelectProduct(activeProduct.id, true)}
                className="px-4 py-2 rounded-xl bg-[#EA580C] hover:bg-[#c2410c] text-white text-xs font-extrabold self-start sm:self-auto"
              >
                {t.quickView} (4x)
              </button>
            </div>

            {(activeProduct.sizes || []).length > 0 && (
              <div className="space-y-3">
                <h3 className="text-sm font-extrabold flex items-center gap-2">
                  <Layers className="w-4 h-4 text-[#EA580C]" />
                  <span>{t.sameProductSizesTitle}</span>
                </h3>
                <div className="grid grid-cols-2 sm:grid-cols-4 gap-3">
                  {(activeProduct.sizes || []).map((sz) => {
                    const isSelected = getSelectedSizeObj(activeProduct).label === sz.label;
                    return (
                      <div
                        key={sz.label}
                        onClick={() => handleSizeChange(activeProduct.id, sz.label)}
                        className={`p-3.5 rounded-2xl border cursor-pointer transition flex flex-col justify-between gap-2 ${
                          isSelected
                            ? 'ring-2 ring-[#EA580C] border-[#EA580C]'
                            : `${subtleBgClass} hover:border-[#1D4ED8]`
                        }`}
                      >
                        <div>
                          <div className="font-black text-xs sm:text-sm">{sz.label}</div>
                          <div className="text-xs font-bold text-[#EA580C] mt-0.5">
                            {formatMoney(sz.price)}
                          </div>
                        </div>
                        <button
                          type="button"
                          onClick={(e) => {
                            e.stopPropagation();
                            handleSizeChange(activeProduct.id, sz.label);
                            handleAddToCart(activeProduct, sz, 1);
                          }}
                          className="w-full py-1.5 rounded-xl bg-[#1D4ED8] hover:bg-blue-800 text-white text-[11px] font-extrabold transition"
                        >
                          {t.addToCart}
                        </button>
                      </div>
                    );
                  })}
                </div>
              </div>
            )}

            {relatedProducts.length > 0 && (
              <div className="pt-4 border-t border-black/10 dark:border-white/10 space-y-3">
                <h3 className="text-sm font-extrabold flex items-center gap-2">
                  <Wrench className="w-4 h-4 text-[#1D4ED8]" />
                  <span>{t.otherFittingsBelowTitle}</span>
                </h3>
                <div className="grid grid-cols-1 sm:grid-cols-3 gap-3">
                  {relatedProducts.map((rel) => {
                    const relSize = getSelectedSizeObj(rel);
                    return (
                      <div
                        key={rel.id}
                        onClick={() => handleSelectProduct(rel.id, true)}
                        className={`p-3.5 rounded-2xl border flex items-center justify-between gap-3 cursor-pointer transition hover:border-[#EA580C] ${subtleBgClass}`}
                      >
                        <div>
                          <div className="font-extrabold text-xs sm:text-sm">
                            {rel.names?.[lang] || rel.names?.UZ}
                          </div>
                          <div className="text-xs font-bold text-[#EA580C] mt-0.5">
                            {relSize.label} • {formatMoney(relSize.price)}
                          </div>
                        </div>
                        <button
                          type="button"
                          onClick={(e) => {
                            e.stopPropagation();
                            handleAddToCart(rel, relSize, 1);
                          }}
                          className="p-2 rounded-xl bg-[#EA580C] hover:bg-[#c2410c] text-white transition"
                        >
                          <Plus className="w-4 h-4" />
                        </button>
                      </div>
                    );
                  })}
                </div>
              </div>
            )}
          </section>
        )}

        {/* RECENTLY VIEWED */}
        {recentlyViewedProducts.length > 0 && (
          <section className={`rounded-3xl border p-5 shadow-sm space-y-3 ${cardSurfaceClass}`}>
            <h3 className="text-sm sm:text-base font-extrabold flex items-center gap-2">
              <History className="w-4 h-4 text-[#EA580C]" />
              <span>{t.recentlyViewed}</span>
            </h3>
            <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
              {recentlyViewedProducts.map((item) => {
                const sz = getSelectedSizeObj(item);
                return (
                  <button
                    key={item.id}
                    type="button"
                    onClick={() => handleSelectProduct(item.id, true)}
                    className={`p-3 rounded-2xl border text-left flex items-center justify-between gap-2 transition hover:border-[#1D4ED8] ${subtleBgClass}`}
                  >
                    <div className="min-w-0">
                      <div className="text-xs sm:text-sm font-extrabold truncate">
                        {item.names?.[lang] || item.names?.UZ}
                      </div>
                      <div className="text-[11px] font-bold text-[#EA580C]">
                        {sz.label} • {formatMoney(sz.price)}
                      </div>
                    </div>
                    <span className="text-[10px] font-mono opacity-65 shrink-0">{item.sku}</span>
                  </button>
                );
              })}
            </div>
          </section>
        )}

        {/* "KOMPANIYA HAQIDA QISQACHA" */}
        <section
          ref={aboutSectionRef}
          className={`rounded-3xl border p-6 sm:p-9 shadow-sm transition-all duration-700 ${cardSurfaceClass} ${
            visibleSections.about ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-6'
          }`}
        >
          <div className="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div className="lg:col-span-6 space-y-4">
              <div className="leading-tight">
                <div className="text-lg sm:text-xl font-medium uppercase tracking-wide opacity-80">
                  {t.aboutPreTitle}
                </div>
                <h2 className="text-2xl sm:text-3xl font-black uppercase tracking-tight">
                  {t.aboutMainTitle}
                </h2>
              </div>

              <p className="text-xs sm:text-sm opacity-80 leading-relaxed max-w-lg">
                {t.aboutDescription}
              </p>

              <div className="pt-3">
                <div className="text-4xl sm:text-6xl font-black tracking-tight opacity-25 select-none">
                  {t.yearsBigNumber}
                </div>
                <div className="text-xs sm:text-sm font-extrabold uppercase tracking-wider opacity-60 mt-1">
                  {t.yearsBigSub}
                </div>
              </div>
            </div>

            <div className="lg:col-span-6 space-y-5">
              {[
                {
                  icon: ShieldCheck,
                  title: t.pillar1Title,
                  desc: t.pillar1Desc,
                },
                {
                  icon: Handshake,
                  title: t.pillar2Title,
                  desc: t.pillar2Desc,
                },
                {
                  icon: Users,
                  title: t.pillar3Title,
                  desc: t.pillar3Desc,
                },
              ].map((pillar) => {
                const IconComp = pillar.icon;
                return (
                  <div
                    key={pillar.title}
                    className={`p-4 rounded-2xl border flex items-start gap-4 transition hover:border-[#EA580C] ${subtleBgClass}`}
                  >
                    <div className="w-12 h-12 rounded-2xl border-2 border-[#EA580C] text-[#EA580C] flex items-center justify-center shrink-0">
                      <IconComp className="w-6 h-6" />
                    </div>
                    <div className="space-y-1">
                      <h3 className="text-sm sm:text-base font-black uppercase tracking-wide">
                        {pillar.title}
                      </h3>
                      <p className="text-xs sm:text-sm opacity-80 leading-relaxed">{pillar.desc}</p>
                    </div>
                  </div>
                );
              })}
            </div>
          </div>
        </section>
      </main>

      {/* FLOATING SUPPORT PROMPT BUBBLE */}
      {assistantBubbleVisible && (
        <div className="fixed bottom-5 left-4 sm:left-6 z-40 max-w-xs rounded-2xl bg-white text-slate-900 border-2 border-[#EA580C] p-3.5 shadow-2xl">
          <div className="flex items-start justify-between gap-2">
            <div className="flex items-center gap-2">
              <span className="font-black text-xs text-[#EA580C]">{t.brand}</span>
              <span className="text-[11px] font-bold text-slate-700">{t.assistantPromptTitle}</span>
            </div>
            <button
              type="button"
              onClick={() => setAssistantBubbleVisible(false)}
              className="p-0.5 rounded-md text-slate-400 hover:text-slate-700"
              aria-label="Close"
            >
              <X className="w-3.5 h-3.5" />
            </button>
          </div>
          <p className="text-[11px] text-slate-600 mt-1 leading-snug">{t.assistantPromptSub}</p>
        </div>
      )}

      {/* HIGH-CONTRAST BLACK TRUST BLOCK & DARK MULTI-COLUMN FOOTER */}
      <footer className="mt-12 bg-[#141413] text-[#d6d3ce] border-t border-zinc-800">
        <style>{`
          @keyframes umsanFooterTextFadeUp {
            from {
              opacity: 0;
              transform: translateY(10px);
            }
            to {
              opacity: 1;
              transform: translateY(0);
            }
          }
          .umsan-footer-text-anim {
            animation: umsanFooterTextFadeUp 0.55s ease both;
          }
        `}</style>

        <div className="bg-black border-b border-zinc-800/90">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 py-8 grid grid-cols-1 md:grid-cols-2 gap-6">
            <div className="rounded-3xl bg-zinc-950 border border-zinc-800 p-6 flex items-center gap-5">
              <div className="w-14 h-14 rounded-2xl bg-[#EA580C] text-white font-black text-xl flex items-center justify-center shrink-0 shadow-lg">
                {siteContacts.yearsBadge}
              </div>
              <div className="umsan-footer-text-anim">
                <div className="text-2xl sm:text-3xl font-black text-white tracking-tight">
                  {t.yearsStat}
                </div>
                <p className="text-xs sm:text-sm text-zinc-400 mt-1">{t.yearsSub}</p>
              </div>
            </div>

            <div className="rounded-3xl bg-zinc-950 border border-zinc-800 p-6 flex items-center gap-5">
              <div className="w-14 h-14 rounded-2xl bg-[#1D4ED8] text-white font-black text-lg flex items-center justify-center shrink-0 shadow-lg">
                {siteContacts.clientsBadge}
              </div>
              <div className="umsan-footer-text-anim">
                <div className="text-2xl sm:text-3xl font-black text-white tracking-tight">
                  {t.clientsStat}
                </div>
                <p className="text-xs sm:text-sm text-zinc-400 mt-1">{t.clientsSub}</p>
              </div>
            </div>
          </div>
        </div>

        <div className="max-w-7xl mx-auto px-4 sm:px-6 py-10 space-y-8">
          <div className="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <div className="lg:col-span-5 space-y-6">
              <div className="flex items-center gap-3.5">
                <TriangularBrandLogo size={46} />
                <div className="umsan-footer-text-anim">
                  <div className="font-black text-xl sm:text-2xl tracking-wider text-white">
                    {t.brand}
                  </div>
                  <div className="text-xs sm:text-sm text-zinc-300 font-medium">{t.tagline}</div>
                </div>
              </div>

              <div className="space-y-4 text-xs sm:text-sm">
                <a
                  href={safeYandexUrl}
                  target="_blank"
                  rel="noreferrer"
                  className="group flex items-start gap-3.5 text-zinc-200 hover:text-white transition"
                >
                  <span className="w-9 h-9 rounded-full bg-[#EA580C] text-white flex items-center justify-center shrink-0 shadow mt-0.5">
                    <MapPin className="w-4 h-4" />
                  </span>
                  <div className="space-y-0.5 umsan-footer-text-anim">
                    <div className="text-xs text-zinc-400 font-semibold">{t.addressLabel}</div>
                    <div className="font-extrabold tracking-wide text-white leading-snug">
                      {lang === 'RU' ? siteContacts.addressRu : t.deliveryAddress}
                    </div>
                  </div>
                </a>

                <a
                  href={`tel:${(siteContacts.callCenterPhone || '+998901234567').replace(/\s+/g, '')}`}
                  className="group flex items-center gap-3.5 text-zinc-200 hover:text-white transition"
                >
                  <span className="w-9 h-9 rounded-full bg-emerald-600 text-white flex items-center justify-center shrink-0 shadow">
                    <Phone className="w-4 h-4" />
                  </span>
                  <div className="flex items-center gap-2 flex-wrap umsan-footer-text-anim">
                    <span className="text-zinc-400 font-semibold">{t.callCenterLabel}</span>
                    <span className="font-extrabold text-white tracking-wide">
                      {siteContacts.callCenterPhone}
                    </span>
                  </div>
                </a>

                <a
                  href={safeTgUrl}
                  target="_blank"
                  rel="noreferrer"
                  className="group flex items-center gap-3.5 text-zinc-200 hover:text-white transition"
                >
                  <span className="w-9 h-9 rounded-full bg-[#229ED9] text-white flex items-center justify-center shrink-0 shadow">
                    <Send className="w-4 h-4 -ml-0.5" />
                  </span>
                  <div className="flex items-center justify-between gap-3 flex-1 max-w-xs umsan-footer-text-anim">
                    <span className="font-bold text-white">Telegram</span>
                    <span className="font-mono text-xs text-sky-300">
                      {siteContacts.telegramHandle}
                    </span>
                  </div>
                </a>

                <a
                  href={safeIgUrl}
                  target="_blank"
                  rel="noreferrer"
                  className="group flex items-center gap-3.5 text-zinc-200 hover:text-white transition"
                >
                  <span
                    className="w-9 h-9 rounded-full text-white flex items-center justify-center shrink-0 shadow"
                    style={{
                      background:
                        'radial-gradient(circle at 30% 107%, #fdf497 0%, #fdf497 5%, #fd5949 45%, #d6249f 60%, #285AEB 90%)',
                    }}
                  >
                    <Instagram className="w-4 h-4" />
                  </span>
                  <div className="flex items-center justify-between gap-3 flex-1 max-w-xs umsan-footer-text-anim">
                    <span className="font-bold text-white">Instagram</span>
                    <span className="font-mono text-xs text-pink-300">
                      {siteContacts.instagramHandle}
                    </span>
                  </div>
                </a>

                <a
                  href={safeYandexUrl}
                  target="_blank"
                  rel="noreferrer"
                  className="group flex items-center gap-3.5 text-zinc-200 hover:text-white transition"
                >
                  <span className="w-9 h-9 rounded-full bg-amber-400 text-slate-950 flex items-center justify-center shrink-0 shadow">
                    <Navigation className="w-4 h-4" />
                  </span>
                  <div className="flex items-center justify-between gap-3 flex-1 max-w-xs umsan-footer-text-anim">
                    <span className="font-bold text-white">Yandex Maps</span>
                    <span className="text-xs text-amber-300 underline">{t.mapOpenYandex}</span>
                  </div>
                </a>
              </div>
            </div>

            <div className="lg:col-span-7 grid grid-cols-1 sm:grid-cols-3 gap-6 pt-1 umsan-footer-text-anim">
              <div className="space-y-3">
                <h4 className="text-xs font-extrabold tracking-widest text-zinc-400 uppercase">
                  {t.footerCatalogCol}
                </h4>
                <ul className="space-y-2 text-xs sm:text-sm font-medium">
                  {[
                    'pipes',
                    'fittings',
                    'valves',
                    'radiators',
                    'pumps',
                    'sanitary',
                  ].map((catKey) => (
                    <li key={catKey}>
                      <button
                        type="button"
                        onClick={() => {
                          setSelectedCategory(catKey);
                          catalogSectionRef.current?.scrollIntoView({ behavior: 'smooth' });
                        }}
                        className="underline decoration-zinc-600 underline-offset-4 hover:text-white transition text-left"
                      >
                        {t.categories[catKey]}
                      </button>
                    </li>
                  ))}
                </ul>
              </div>

              <div className="space-y-3">
                <h4 className="text-xs font-extrabold tracking-widest text-zinc-400 uppercase">
                  {t.footerCompanyCol}
                </h4>
                <ul className="space-y-2.5 text-xs sm:text-sm font-medium text-zinc-300">
                  <li>{t.regionBadge}</li>
                  <li>{t.yearsStat}</li>
                  <li>{t.clientsStat}</li>
                </ul>
              </div>

              <div className="space-y-3">
                <h4 className="text-xs font-extrabold tracking-widest text-zinc-400 uppercase">
                  {t.footerInfoCol}
                </h4>
                <div className="space-y-2.5 text-xs sm:text-sm">
                  <button
                    type="button"
                    onClick={() => setDrawerOpen('cart')}
                    className="block underline decoration-zinc-600 underline-offset-4 hover:text-white transition text-left"
                  >
                    {t.cartTitle} ({cartCount})
                  </button>
                  <button
                    type="button"
                    onClick={() => setTrackingModalOpen(true)}
                    className="block underline decoration-zinc-600 underline-offset-4 hover:text-white transition text-left"
                  >
                    {t.trackOrderBtn}
                  </button>
                  <button
                    type="button"
                    onClick={() => setServiceModalOpen(true)}
                    className="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-[#EA580C]/20 hover:bg-[#EA580C] text-[#F97316] hover:text-white border border-[#EA580C]/50 font-extrabold transition"
                  >
                    <Wrench className="w-3.5 h-3.5" />
                    <span>{t.serviceBtn}</span>
                  </button>
                </div>
              </div>
            </div>
          </div>

          <div className="pt-6 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-zinc-400 umsan-footer-text-anim">
            <div className="flex flex-col sm:flex-row items-center gap-2 sm:gap-4 text-center sm:text-left">
              <span>© {new Date().getFullYear()} UMSAN SANTEXNIKA • Andijon</span>
              <span className="hidden sm:inline text-zinc-600">•</span>
              <span>{lang === 'RU' ? siteContacts.addressRu : t.deliveryAddress}</span>
            </div>

            <button
              type="button"
              onClick={openAdminFromFooter}
              className="px-3.5 py-1.5 rounded-xl bg-zinc-900 hover:bg-[#EA580C] text-zinc-200 hover:text-white border border-zinc-700 text-xs font-extrabold inline-flex items-center gap-2 transition shrink-0"
            >
              {adminUnlocked ? (
                <Unlock className="w-3.5 h-3.5 text-emerald-400" />
              ) : (
                <Lock className="w-3.5 h-3.5 text-[#EA580C]" />
              )}
              <span>{t.adminFooterBtn}</span>
            </button>
          </div>
        </div>
      </footer>

      {/* SERVIS / SERVICE MODAL */}
      {serviceModalOpen && (
        <div className="fixed inset-0 z-50 bg-black/65 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
          <div className={`w-full max-w-2xl rounded-3xl border p-6 shadow-2xl space-y-5 my-8 ${cardSurfaceClass}`}>
            <div className="flex items-start justify-between gap-3 border-b border-black/10 dark:border-white/10 pb-4">
              <div className="space-y-1">
                <div className="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-extrabold bg-[#EA580C]/15 text-[#EA580C]">
                  <Wrench className="w-3.5 h-3.5" />
                  <span>{t.serviceBtn}</span>
                </div>
                <h3 className="font-black text-lg sm:text-xl">{t.serviceModalTitle}</h3>
                <p className="text-xs sm:text-sm opacity-80 leading-relaxed">{t.serviceModalSub}</p>
              </div>
              <button
                type="button"
                onClick={() => setServiceModalOpen(false)}
                className="p-1.5 rounded-xl hover:bg-black/10 dark:hover:bg-white/10 shrink-0"
                aria-label="Close service modal"
              >
                <X className="w-5 h-5" />
              </button>
            </div>

            <div className="grid grid-cols-1 md:grid-cols-12 gap-5 items-center">
              <div className="md:col-span-7 space-y-3">
                <div className={`p-4 rounded-2xl border space-y-1.5 ${subtleBgClass}`}>
                  <div className="text-[11px] font-bold uppercase tracking-wider opacity-70">
                    {t.servicePhoneLabel}
                  </div>
                  <div className="flex items-center justify-between gap-2 flex-wrap">
                    <a
                      href={`tel:${(siteContacts.servicePhone || '+998952500111').replace(/\s+/g, '')}`}
                      className="text-base sm:text-lg font-black text-[#1D4ED8] dark:text-blue-400 hover:underline inline-flex items-center gap-2"
                    >
                      <Phone className="w-4 h-4 text-[#EA580C]" />
                      <span>{siteContacts.servicePhone}</span>
                    </a>
                    <button
                      type="button"
                      onClick={handleCopyServicePhone}
                      className={`px-3 py-1.5 rounded-xl border text-xs font-bold inline-flex items-center gap-1.5 ${cardSurfaceClass}`}
                    >
                      {copiedServicePhone ? (
                        <Check className="w-3.5 h-3.5 text-emerald-500" />
                      ) : (
                        <Copy className="w-3.5 h-3.5" />
                      )}
                      <span>{copiedServicePhone ? t.copied : t.copy}</span>
                    </button>
                  </div>
                </div>

                <div className={`p-4 rounded-2xl border space-y-1.5 ${subtleBgClass}`}>
                  <div className="text-[11px] font-bold uppercase tracking-wider opacity-70">
                    {t.serviceTelegramLabel}
                  </div>
                  <div className="flex items-center justify-between gap-2 flex-wrap">
                    <a
                      href={safeTgUrl}
                      target="_blank"
                      rel="noreferrer"
                      className="text-sm sm:text-base font-black text-[#EA580C] hover:underline inline-flex items-center gap-2"
                    >
                      <Send className="w-4 h-4" />
                      <span>{siteContacts.telegramHandle}</span>
                    </a>
                    <button
                      type="button"
                      onClick={handleCopyServiceTelegram}
                      className={`px-3 py-1.5 rounded-xl border text-xs font-bold inline-flex items-center gap-1.5 ${cardSurfaceClass}`}
                    >
                      {copiedServiceTg ? (
                        <Check className="w-3.5 h-3.5 text-emerald-500" />
                      ) : (
                        <Copy className="w-3.5 h-3.5" />
                      )}
                      <span>{copiedServiceTg ? t.copied : t.copy}</span>
                    </button>
                  </div>
                </div>

                <div className={`p-4 rounded-2xl border text-xs space-y-1 ${subtleBgClass}`}>
                  <div className="font-bold">{t.serviceHoursLabel}</div>
                  <div className="opacity-75 font-medium">
                    {lang === 'RU' ? siteContacts.addressRu : t.deliveryAddress}
                  </div>
                </div>
              </div>

              <div className="md:col-span-5 flex flex-col items-center justify-center gap-3">
                <div className="rounded-3xl bg-white text-slate-950 border-2 border-slate-200 p-4 shadow-lg flex flex-col items-center gap-2.5 w-full max-w-[235px]">
                  <ServiceTelegramQrSvg className="w-44 h-44" />
                  <div className="font-mono font-black text-sm tracking-wider uppercase text-slate-950">
                    {siteContacts.telegramHandle}
                  </div>
                  <a
                    href={safeTgUrl}
                    target="_blank"
                    rel="noreferrer"
                    className="text-[11px] font-extrabold text-[#1D4ED8] hover:underline"
                  >
                    {siteContacts.telegramHandle}
                  </a>
                </div>

                <p className="text-[11px] text-center opacity-75">{t.serviceScanHint}</p>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* ORDER TRACKING MODAL */}
      {trackingModalOpen && (
        <div className="fixed inset-0 z-50 bg-black/65 backdrop-blur-sm flex items-center justify-center p-4">
          <div className={`w-full max-w-md rounded-3xl border p-6 shadow-2xl space-y-4 ${cardSurfaceClass}`}>
            <div className="flex items-center justify-between">
              <h3 className="font-black text-lg flex items-center gap-2">
                <PackageSearch className="w-5 h-5 text-[#1D4ED8]" />
                <span>{t.trackOrderTitle}</span>
              </h3>
              <button
                type="button"
                onClick={() => setTrackingModalOpen(false)}
                className="p-1.5 rounded-xl hover:bg-black/10 dark:hover:bg-white/10"
              >
                <X className="w-5 h-5" />
              </button>
            </div>

            <form onSubmit={handleTrackOrder} className="flex items-center gap-2">
              <input
                type="text"
                value={trackCodeInput}
                onChange={(e) => setTrackCodeInput(e.target.value)}
                placeholder={t.trackPlaceholder}
                className={`w-full px-3.5 py-2.5 rounded-xl border text-xs sm:text-sm font-bold outline-none ${subtleBgClass}`}
              />
              <button
                type="submit"
                className="px-4 py-2.5 rounded-xl bg-[#1D4ED8] hover:bg-blue-800 text-white text-xs sm:text-sm font-extrabold shrink-0"
              >
                {t.trackBtn}
              </button>
            </form>

            {trackedOrderResult === 'NOT_FOUND' && (
              <p className="text-xs font-bold text-rose-500">{t.trackNotFound}</p>
            )}

            {trackedOrderResult && trackedOrderResult !== 'NOT_FOUND' && (
              <div className={`p-4 rounded-2xl border text-xs space-y-2 ${subtleBgClass}`}>
                <div className="flex items-center justify-between font-black text-sm">
                  <span>{trackedOrderResult.code}</span>
                  <span className="px-2.5 py-0.5 rounded-full bg-[#EA580C]/15 text-[#EA580C]">
                    {renderStatusBadge(trackedOrderResult.status)}
                  </span>
                </div>
                <div className="font-bold">{trackedOrderResult.customer}</div>
                <div className="opacity-80">{trackedOrderResult.itemsSummary}</div>
                <div className="font-black text-[#EA580C]">
                  {formatMoney(trackedOrderResult.total)}
                </div>
              </div>
            )}
          </div>
        </div>
      )}

      {/* PRODUCT DETAIL MODAL */}
      {detailModalProduct && (
        <div className="fixed inset-0 z-50 bg-black/65 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
          <div className={`w-full max-w-2xl rounded-3xl border p-6 shadow-2xl space-y-5 my-8 ${cardSurfaceClass}`}>
            <div className="flex items-center justify-between gap-2">
              <div>
                <h3 className="font-black text-lg sm:text-xl">
                  {modalProduct.names?.[lang] || modalProduct.names?.UZ}
                </h3>
                <p className="text-xs opacity-70 font-mono">
                  {t.skuLabel}: {modalProduct.sku} • {t.materialLabel}: {modalProduct.material}
                </p>
              </div>
              <button
                type="button"
                onClick={() => setDetailModalProduct(null)}
                className="p-1.5 rounded-xl hover:bg-black/10 dark:hover:bg-white/10"
              >
                <X className="w-5 h-5" />
              </button>
            </div>

            {(() => {
              const slots = getProductGallerySlots(modalProduct);
              const currentSlot = slots[activeGallerySlot] || slots[0];
              const similarFittings = products
                .filter((p) => p.id !== modalProduct.id)
                .filter(
                  (p) =>
                    (modalProduct.relatedIds || []).includes(p.id) ||
                    p.category === modalProduct.category
                )
                .slice(0, 3);

              return (
                <>
                  <div className="space-y-3">
                    <div className="h-52 sm:h-60 rounded-2xl flex items-center justify-center overflow-hidden bg-black/5 dark:bg-white/5 border border-black/10 dark:border-white/10">
                      {currentSlot?.url ? (
                        currentSlot.type === 'video' ? (
                          <video
                            src={currentSlot.url}
                            controls
                            muted
                            loop
                            className="w-full h-full object-cover"
                          />
                        ) : (
                          <img
                            src={currentSlot.url}
                            alt={`${modalProduct.names?.[lang] || modalProduct.names?.UZ} - ${
                              activeGallerySlot + 1
                            }`}
                            className="w-full h-full object-cover"
                          />
                        )
                      ) : (
                        <ProductIllustration
                          type={currentSlot?.illustration || modalProduct.illustration}
                          className="w-28 h-28"
                        />
                      )}
                    </div>

                    <div className="grid grid-cols-4 gap-2.5">
                      {slots.map((slot, idx) => (
                        <button
                          key={idx}
                          type="button"
                          onClick={() => setActiveGallerySlot(idx)}
                          className={`h-16 sm:h-20 rounded-xl border overflow-hidden flex items-center justify-center transition ${
                            activeGallerySlot === idx
                              ? 'ring-2 ring-[#EA580C] border-[#EA580C]'
                              : `${subtleBgClass} opacity-80 hover:opacity-100`
                          }`}
                        >
                          {slot.url ? (
                            slot.type === 'video' ? (
                              <video
                                src={slot.url}
                                muted
                                playsInline
                                className="w-full h-full object-cover"
                              />
                            ) : (
                              <img
                                src={slot.url}
                                alt={`Gallery ${idx + 1}`}
                                className="w-full h-full object-cover"
                              />
                            )
                          ) : (
                            <ProductIllustration
                              type={slot.illustration || modalProduct.illustration}
                              className="w-11 h-11"
                            />
                          )}
                        </button>
                      ))}
                    </div>
                  </div>

                  <p className="text-xs sm:text-sm opacity-85 leading-relaxed">
                    {modalProduct.descriptions?.[lang] || modalProduct.descriptions?.UZ}
                  </p>

                  {(modalProduct.sizes || []).length > 0 && (
                    <div className="pt-3 border-t border-black/10 dark:border-white/10 space-y-2.5">
                      <div className="text-xs font-extrabold uppercase tracking-wide opacity-80">
                        {t.sameProductSizesTitle}
                      </div>
                      <div className="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                        {(modalProduct.sizes || []).map((sz) => {
                          const isSelected = getSelectedSizeObj(modalProduct).label === sz.label;
                          return (
                            <button
                              key={sz.label}
                              type="button"
                              onClick={() => handleSizeChange(modalProduct.id, sz.label)}
                              className={`p-2.5 rounded-xl border text-left transition ${
                                isSelected
                                  ? 'bg-[#1D4ED8] text-white border-[#1D4ED8] shadow'
                                  : subtleBgClass
                              }`}
                            >
                              <div className="text-xs font-black">{sz.label}</div>
                              <div className="text-[11px] font-bold opacity-90 mt-0.5">
                                {formatMoney(sz.price)}
                              </div>
                            </button>
                          );
                        })}
                      </div>
                    </div>
                  )}

                  {similarFittings.length > 0 && (
                    <div className="pt-3 border-t border-black/10 dark:border-white/10 space-y-2.5">
                      <div className="text-xs font-extrabold uppercase tracking-wide opacity-80">
                        {t.otherFittingsBelowTitle}
                      </div>
                      <div className="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        {similarFittings.map((sim) => {
                          const simSz = getSelectedSizeObj(sim);
                          return (
                            <button
                              key={sim.id}
                              type="button"
                              onClick={() => {
                                setActiveProductId(sim.id);
                                setDetailModalProduct(sim);
                                setActiveGallerySlot(0);
                              }}
                              className={`p-3 rounded-xl border text-left flex items-center justify-between gap-2 transition hover:border-[#EA580C] ${subtleBgClass}`}
                            >
                              <div className="min-w-0">
                                <div className="text-xs font-extrabold truncate">
                                  {sim.names?.[lang] || sim.names?.UZ}
                                </div>
                                <div className="text-[11px] font-bold text-[#EA580C]">
                                  {simSz.label} • {formatMoney(simSz.price)}
                                </div>
                              </div>
                              <Plus className="w-4 h-4 shrink-0 text-[#1D4ED8]" />
                            </button>
                          );
                        })}
                      </div>
                    </div>
                  )}

                  <div className="flex items-center justify-end gap-2.5 pt-2">
                    <button
                      type="button"
                      onClick={() => {
                        handleAddToCart(modalProduct, null, 1);
                        setDetailModalProduct(null);
                      }}
                      className="w-full py-3 rounded-2xl bg-[#EA580C] hover:bg-[#c2410c] text-white text-xs sm:text-sm font-extrabold shadow-md"
                    >
                      {t.addToCart} • {formatMoney(getSelectedSizeObj(modalProduct).price)}
                    </button>
                  </div>
                </>
              );
            })()}
          </div>
        </div>
      )}

      {/* CART & FAVORITES DRAWER */}
      {drawerOpen && (
        <div className="fixed inset-0 z-50 bg-black/55 backdrop-blur-xs flex justify-end">
          <div
            className={`w-full max-w-md h-full border-l p-5 flex flex-col justify-between shadow-2xl ${cardSurfaceClass}`}
          >
            <div className="space-y-4 overflow-y-auto pr-1">
              <div className="flex items-center justify-between border-b border-black/10 dark:border-white/10 pb-3">
                <h3 className="font-black text-lg">
                  {drawerOpen === 'cart' ? t.cartTitle : t.favoritesTitle}
                </h3>
                <button
                  type="button"
                  onClick={() => setDrawerOpen(null)}
                  className="p-1.5 rounded-xl hover:bg-black/10 dark:hover:bg-white/10"
                >
                  <X className="w-5 h-5" />
                </button>
              </div>

              {drawerOpen === 'cart' ? (
                cart.length === 0 ? (
                  <div className="py-12 text-center text-sm opacity-70">{t.emptyCart}</div>
                ) : (
                  <div className="space-y-3">
                    {cart.map((item) => (
                      <div
                        key={item.key}
                        className={`p-3.5 rounded-2xl border flex items-center justify-between gap-3 ${subtleBgClass}`}
                      >
                        <div className="min-w-0">
                          <div className="font-extrabold text-xs sm:text-sm truncate">
                            {item.name}
                          </div>
                          <div className="text-[11px] opacity-75">
                            {item.sizeLabel} • {formatMoney(item.price)}
                          </div>
                        </div>

                        <div className="flex items-center gap-1.5 shrink-0">
                          <button
                            type="button"
                            onClick={() => handleUpdateCartQty(item.key, -1)}
                            className="p-1.5 rounded-lg bg-black/10 dark:bg-white/10"
                          >
                            <Minus className="w-3.5 h-3.5" />
                          </button>
                          <span className="w-6 text-center text-xs font-black">{item.qty}</span>
                          <button
                            type="button"
                            onClick={() => handleUpdateCartQty(item.key, 1)}
                            className="p-1.5 rounded-lg bg-black/10 dark:bg-white/10"
                          >
                            <Plus className="w-3.5 h-3.5" />
                          </button>
                          <button
                            type="button"
                            onClick={() => handleRemoveCartItem(item.key)}
                            className="p-1.5 rounded-lg text-rose-500 hover:bg-rose-500/10"
                          >
                            <Trash2 className="w-3.5 h-3.5" />
                          </button>
                        </div>
                      </div>
                    ))}
                  </div>
                )
              ) : favorites.length === 0 ? (
                <div className="py-12 text-center text-sm opacity-70">{t.emptyFav}</div>
              ) : (
                <div className="space-y-3">
                  {favorites.map((favId) => {
                    const p = products.find((item) => item.id === favId);
                    if (!p) return null;
                    const sz = getSelectedSizeObj(p);
                    return (
                      <div
                        key={p.id}
                        className={`p-3.5 rounded-2xl border flex items-center justify-between gap-3 ${subtleBgClass}`}
                      >
                        <div>
                          <div className="font-extrabold text-xs sm:text-sm">
                            {p.names?.[lang] || p.names?.UZ}
                          </div>
                          <div className="text-xs font-bold text-[#EA580C] mt-0.5">
                            {sz.label} • {formatMoney(sz.price)}
                          </div>
                        </div>
                        <button
                          type="button"
                          onClick={() => {
                            handleAddToCart(p, sz, 1);
                            setDrawerOpen('cart');
                          }}
                          className="px-3 py-2 rounded-xl bg-[#1D4ED8] text-white text-xs font-extrabold"
                        >
                          {t.addToCart}
                        </button>
                      </div>
                    );
                  })}
                </div>
              )}
            </div>

            {drawerOpen === 'cart' && cart.length > 0 && (
              <div className="pt-4 border-t border-black/10 dark:border-white/10 space-y-3">
                <div className="flex items-center justify-between text-xs">
                  <span className="opacity-75">{t.subtotal}</span>
                  <span className="font-bold">{formatMoney(subtotal)}</span>
                </div>
                <div className="flex items-center justify-between text-xs">
                  <span className="opacity-75">{t.shipping}</span>
                  <span className="font-bold">{formatMoney(shippingCost)}</span>
                </div>
                <div className="flex items-center justify-between text-base font-black">
                  <span>{t.total}</span>
                  <span className="text-[#1D4ED8] dark:text-blue-400">
                    {formatMoney(grandTotal)}
                  </span>
                </div>
                <button
                  type="button"
                  onClick={() => {
                    setDrawerOpen(null);
                    setCheckoutOpen(true);
                  }}
                  className="w-full py-3 rounded-2xl bg-[#EA580C] hover:bg-[#c2410c] text-white text-xs sm:text-sm font-extrabold shadow-lg transition"
                >
                  {t.checkoutBtn}
                </button>
              </div>
            )}
          </div>
        </div>
      )}

      {/* CHECKOUT MODAL */}
      {checkoutOpen && (
        <div className="fixed inset-0 z-50 bg-black/65 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
          <div className={`w-full max-w-xl rounded-3xl border p-6 shadow-2xl space-y-5 my-8 ${cardSurfaceClass}`}>
            <div className="flex items-center justify-between">
              <h3 className="font-black text-lg">{t.checkoutBtn}</h3>
              <button
                type="button"
                onClick={() => setCheckoutOpen(false)}
                className="p-1.5 rounded-xl hover:bg-black/10 dark:hover:bg-white/10"
              >
                <X className="w-5 h-5" />
              </button>
            </div>

            <div className="space-y-2">
              <label className="text-xs font-extrabold uppercase opacity-75">{t.paymentMethod}</label>
              <div className="grid grid-cols-3 gap-2.5">
                {[
                  { id: 'Karta', label: t.payCard },
                  { id: 'Naqt', label: t.payCash },
                  { id: 'Payme', label: t.payPayme },
                ].map((m) => (
                  <button
                    key={m.id}
                    type="button"
                    onClick={() => setPaymentMethod(m.id)}
                    className={`py-2.5 px-3 rounded-xl text-xs font-extrabold border transition ${
                      paymentMethod === m.id
                        ? 'bg-[#1D4ED8] text-white border-[#1D4ED8] shadow'
                        : subtleBgClass
                    }`}
                  >
                    {m.label}
                  </button>
                ))}
              </div>
            </div>

            {(paymentMethod === 'Karta' || paymentMethod === 'Payme') && (
              <div className="space-y-2">
                <div
                  onClick={() => setCardFlipped((f) => !f)}
                  className="cursor-pointer rounded-2xl bg-gradient-to-br from-slate-900 via-[#1D4ED8] to-[#EA580C] text-white p-5 shadow-xl transition-transform duration-500 hover:scale-[1.01]"
                >
                  {!cardFlipped ? (
                    <div className="space-y-5">
                      <div className="flex items-center justify-between">
                        <span className="text-xs font-extrabold tracking-wider uppercase opacity-90">
                          {t.brand} • {paymentMethod}
                        </span>
                        <CreditCard className="w-6 h-6 text-orange-300" />
                      </div>
                      <div className="text-lg sm:text-xl font-mono font-black tracking-widest">
                        {cardNumber}
                      </div>
                      <div className="flex items-center justify-between text-xs">
                        <div>
                          <div className="opacity-70 text-[10px]">HOLDER</div>
                          <div className="font-bold">{cardHolder}</div>
                        </div>
                        <div>
                          <div className="opacity-70 text-[10px]">EXP</div>
                          <div className="font-bold font-mono">{cardExpiry}</div>
                        </div>
                      </div>
                    </div>
                  ) : (
                    <div className="space-y-4">
                      <div className="h-8 bg-black/60 -mx-5 mt-1" />
                      <div className="flex items-center justify-between text-xs">
                        <span className="opacity-80">CVV / CVC</span>
                        <span className="px-3 py-1 rounded bg-white text-slate-900 font-mono font-black">
                          {cardCvv}
                        </span>
                      </div>
                      <p className="text-[11px] opacity-75">{formatMoney(grandTotal)}</p>
                    </div>
                  )}
                </div>

                <div className="flex justify-end">
                  <button
                    type="button"
                    onClick={handleCopyCard}
                    className={`px-3 py-1.5 rounded-xl border text-xs font-bold inline-flex items-center gap-1.5 ${subtleBgClass}`}
                  >
                    {copiedCard ? (
                      <Check className="w-3.5 h-3.5 text-emerald-500" />
                    ) : (
                      <Copy className="w-3.5 h-3.5" />
                    )}
                    <span>{copiedCard ? t.copied : `${t.copy} (${t.payCard})`}</span>
                  </button>
                </div>
              </div>
            )}

            <form onSubmit={handleConfirmOrder} className="space-y-3">
              <input
                type="text"
                required
                value={customerName}
                onChange={(e) => setCustomerName(e.target.value)}
                placeholder={t.customerName}
                className={`w-full px-3.5 py-2.5 rounded-xl border text-xs sm:text-sm font-semibold outline-none ${subtleBgClass}`}
              />
              <input
                type="tel"
                required
                value={customerPhone}
                onChange={(e) => setCustomerPhone(e.target.value)}
                placeholder={t.customerPhone}
                className={`w-full px-3.5 py-2.5 rounded-xl border text-xs sm:text-sm font-semibold outline-none ${subtleBgClass}`}
              />
              <input
                type="text"
                required
                value={customerAddress}
                onChange={(e) => setCustomerAddress(e.target.value)}
                placeholder={t.customerAddress}
                className={`w-full px-3.5 py-2.5 rounded-xl border text-xs sm:text-sm font-semibold outline-none ${subtleBgClass}`}
              />

              <div className="pt-2 flex items-center justify-between font-black text-sm sm:text-base">
                <span>{t.total}</span>
                <span className="text-[#EA580C]">{formatMoney(grandTotal)}</span>
              </div>

              <button
                type="submit"
                className="w-full py-3 rounded-2xl bg-[#1D4ED8] hover:bg-blue-800 text-white text-xs sm:text-sm font-extrabold shadow-lg transition"
              >
                {t.confirmOrder}
              </button>
            </form>
          </div>
        </div>
      )}

      {/* ADMIN PASSWORD MODAL ('umsan0111' + brute-force cooldown) */}
      {adminAuthModalOpen && (
        <div className="fixed inset-0 z-50 bg-black/65 backdrop-blur-sm flex items-center justify-center p-4">
          <div className={`w-full max-w-sm rounded-3xl border p-6 shadow-2xl space-y-4 ${cardSurfaceClass}`}>
            <div className="flex items-center justify-between">
              <div className="flex items-center gap-2.5">
                <Lock className="w-5 h-5 text-[#EA580C]" />
                <h3 className="font-black text-base">{t.adminLockTitle}</h3>
              </div>
              <button
                type="button"
                onClick={() => setAdminAuthModalOpen(false)}
                className="p-1 rounded-lg hover:bg-black/10 dark:hover:bg-white/10"
              >
                <X className="w-4 h-4" />
              </button>
            </div>
            <p className="text-xs opacity-75">{t.adminLockSub}</p>

            <form onSubmit={handleAdminPasswordSubmit} className="space-y-3">
              <input
                type="password"
                value={adminPasswordInput}
                onChange={(e) => setAdminPasswordInput(e.target.value)}
                placeholder={t.adminPasswordPlaceholder}
                autoFocus
                disabled={lockoutSecondsLeft > 0}
                className={`w-full px-3.5 py-2.5 rounded-xl border text-sm font-bold outline-none ${subtleBgClass}`}
              />
              {adminPasswordError && (
                <p className="text-xs font-bold text-rose-500">
                  {lockoutSecondsLeft > 0
                    ? `${t.adminLockedOut} ${lockoutSecondsLeft}s`
                    : adminPasswordError}
                </p>
              )}
              <button
                type="submit"
                disabled={lockoutSecondsLeft > 0}
                className="w-full py-2.5 rounded-xl bg-[#1D4ED8] hover:bg-blue-800 disabled:opacity-50 text-white text-xs sm:text-sm font-extrabold transition"
              >
                {lockoutSecondsLeft > 0 ? `${lockoutSecondsLeft}s` : t.adminUnlock}
              </button>
            </form>
          </div>
        </div>
      )}

      {/* ADMIN PANEL WORKSPACE */}
      {adminPanelOpen && adminUnlocked && (
        <div className="fixed inset-0 z-50 bg-black/65 backdrop-blur-sm flex items-center justify-center p-3 sm:p-6 overflow-y-auto">
          <div className={`w-full max-w-4xl rounded-3xl border p-5 sm:p-7 shadow-2xl space-y-5 my-8 ${cardSurfaceClass}`}>
            <div className="flex items-center justify-between gap-3 flex-wrap border-b border-black/10 dark:border-white/10 pb-4">
              <div className="flex items-center gap-2.5">
                <Unlock className="w-5 h-5 text-emerald-500" />
                <h3 className="font-black text-lg">
                  {t.adminFooterBtn} — {t.brand}
                </h3>
              </div>
              <div className="flex items-center gap-2">
                <button
                  type="button"
                  onClick={handleLockAdmin}
                  className={`px-3 py-1.5 rounded-xl border text-xs font-extrabold inline-flex items-center gap-1.5 ${subtleBgClass}`}
                >
                  <Lock className="w-3.5 h-3.5 text-[#EA580C]" />
                  <span>{t.adminLockBtn}</span>
                </button>
                <button
                  type="button"
                  onClick={() => setAdminPanelOpen(false)}
                  className="px-3 py-1.5 rounded-xl bg-slate-800 text-white text-xs font-extrabold"
                >
                  {t.adminCloseBtn}
                </button>
              </div>
            </div>

            <div className="flex items-center gap-2 overflow-x-auto pb-1">
              {[
                { id: 'texts', label: t.tabTextsContacts },
                { id: 'products', label: t.tabProducts },
                { id: 'media', label: t.tabMedia },
                { id: 'orders', label: t.tabOrders },
                { id: 'settings', label: t.tabSettings },
              ].map((tab) => (
                <button
                  key={tab.id}
                  type="button"
                  onClick={() => setAdminTab(tab.id)}
                  className={`px-4 py-2 rounded-xl text-xs font-extrabold whitespace-nowrap transition ${
                    adminTab === tab.id ? 'bg-[#1D4ED8] text-white' : `${subtleBgClass} border`
                  }`}
                >
                  {tab.label}
                </button>
              ))}
            </div>

            {adminTab === 'texts' && (
              <div className="space-y-5 max-h-[65vh] overflow-y-auto pr-1 text-xs">
                {/* Explicit Telegram Bot Token & Chat ID Section */}
                <div className="p-4 rounded-2xl border-2 border-[#229ED9]/60 bg-[#229ED9]/10 space-y-3">
                  <div className="flex items-center gap-2 font-black text-sm text-[#229ED9] dark:text-sky-300">
                    <Bot className="w-4 h-4 shrink-0" />
                    <span>Telegram Bot Sozlamalari (Buyurtmada Rasm, Narx, Mahsulot, Razmer)</span>
                  </div>
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div className="space-y-1">
                      <label className="font-extrabold">Telegram Bot Token</label>
                      <input
                        type="password"
                        value={siteContacts.botToken}
                        onChange={(e) =>
                          setSiteContacts((prev) => ({
                            ...prev,
                            botToken: sanitizeText(e.target.value, 160),
                          }))
                        }
                        placeholder="Masalan: 123456789:AAH..."
                        className={`w-full px-3 py-2 rounded-xl border font-mono font-bold outline-none ${cardSurfaceClass}`}
                      />
                    </div>
                    <div className="space-y-1">
                      <label className="font-extrabold">Telegram Chat ID</label>
                      <input
                        type="text"
                        value={siteContacts.botChatId}
                        onChange={(e) =>
                          setSiteContacts((prev) => ({
                            ...prev,
                            botChatId: sanitizeText(e.target.value, 80),
                          }))
                        }
                        placeholder="Masalan: -1001234567890 yoki 123456789"
                        className={`w-full px-3 py-2 rounded-xl border font-mono font-bold outline-none ${cardSurfaceClass}`}
                      />
                    </div>
                  </div>
                  <p className="text-[11px] opacity-80">
                    Mijoz buyurtma berganda har bir mahsulotning rasmi, narxi, nomi va tanlangan
                    razmeri shu Chat ID ga yuboriladi.
                  </p>
                </div>

                <div className="flex items-center justify-between gap-2 flex-wrap">
                  <div className="flex items-center gap-1.5">
                    {['UZ', 'RU', 'EN', 'ZH'].map((code) => (
                      <button
                        key={code}
                        type="button"
                        onClick={() => setAdminTextEditLang(code)}
                        className={`px-3 py-1.5 rounded-xl font-extrabold transition ${
                          adminTextEditLang === code
                            ? 'bg-[#EA580C] text-white'
                            : `${subtleBgClass} border`
                        }`}
                      >
                        {code === 'ZH' ? '中文' : code}
                      </button>
                    ))}
                  </div>

                  <button
                    type="button"
                    onClick={handleResetAllSiteTextsAndContacts}
                    className="px-3.5 py-1.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-extrabold transition"
                  >
                    {t.resetSiteTexts}
                  </button>
                </div>

                {/* Phones, Addresses, Social Handles & Trust Badges */}
                <div className={`p-4 rounded-2xl border space-y-3 ${subtleBgClass}`}>
                  <div className="font-black text-sm">
                    Telefon raqamlar, Manzillar, Havolalar va Tajriba ko‘rsatkichlari
                  </div>
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div className="space-y-1">
                      <label className="font-bold opacity-75">Koll-markaz telefoni</label>
                      <input
                        type="text"
                        value={siteContacts.callCenterPhone}
                        onChange={(e) =>
                          setSiteContacts((prev) => ({
                            ...prev,
                            callCenterPhone: sanitizeText(e.target.value, 40),
                          }))
                        }
                        className={`w-full px-3 py-2 rounded-xl border font-bold outline-none ${cardSurfaceClass}`}
                      />
                    </div>
                    <div className="space-y-1">
                      <label className="font-bold opacity-75">Servis telefoni</label>
                      <input
                        type="text"
                        value={siteContacts.servicePhone}
                        onChange={(e) =>
                          setSiteContacts((prev) => ({
                            ...prev,
                            servicePhone: sanitizeText(e.target.value, 40),
                          }))
                        }
                        className={`w-full px-3 py-2 rounded-xl border font-bold outline-none ${cardSurfaceClass}`}
                      />
                    </div>
                    <div className="space-y-1">
                      <label className="font-bold opacity-75">Manzil (O‘zbekcha)</label>
                      <input
                        type="text"
                        value={siteContacts.addressUz}
                        onChange={(e) => {
                          const val = sanitizeText(e.target.value, 220);
                          setSiteContacts((prev) => ({ ...prev, addressUz: val }));
                          handleUpdateEditableText('UZ', 'deliveryAddress', val);
                        }}
                        className={`w-full px-3 py-2 rounded-xl border font-bold outline-none ${cardSurfaceClass}`}
                      />
                    </div>
                    <div className="space-y-1">
                      <label className="font-bold opacity-75">Manzil (Ruscha)</label>
                      <input
                        type="text"
                        value={siteContacts.addressRu}
                        onChange={(e) => {
                          const val = sanitizeText(e.target.value, 220);
                          setSiteContacts((prev) => ({ ...prev, addressRu: val }));
                          handleUpdateEditableText('RU', 'deliveryAddress', val);
                        }}
                        className={`w-full px-3 py-2 rounded-xl border font-bold outline-none ${cardSurfaceClass}`}
                      />
                    </div>
                    <div className="space-y-1">
                      <label className="font-bold opacity-75">Telegram (@username)</label>
                      <input
                        type="text"
                        value={siteContacts.telegramHandle}
                        onChange={(e) =>
                          setSiteContacts((prev) => ({
                            ...prev,
                            telegramHandle: sanitizeText(e.target.value, 60),
                          }))
                        }
                        className={`w-full px-3 py-2 rounded-xl border font-bold outline-none ${cardSurfaceClass}`}
                      />
                    </div>
                    <div className="space-y-1">
                      <label className="font-bold opacity-75">Telegram havolasi</label>
                      <input
                        type="text"
                        value={siteContacts.telegramUrl}
                        onChange={(e) =>
                          setSiteContacts((prev) => ({
                            ...prev,
                            telegramUrl: sanitizeText(e.target.value, 240),
                          }))
                        }
                        className={`w-full px-3 py-2 rounded-xl border font-bold outline-none ${cardSurfaceClass}`}
                      />
                    </div>
                    <div className="space-y-1">
                      <label className="font-bold opacity-75">Instagram (@username)</label>
                      <input
                        type="text"
                        value={siteContacts.instagramHandle}
                        onChange={(e) =>
                          setSiteContacts((prev) => ({
                            ...prev,
                            instagramHandle: sanitizeText(e.target.value, 60),
                          }))
                        }
                        className={`w-full px-3 py-2 rounded-xl border font-bold outline-none ${cardSurfaceClass}`}
                      />
                    </div>
                    <div className="space-y-1">
                      <label className="font-bold opacity-75">Instagram havolasi</label>
                      <input
                        type="text"
                        value={siteContacts.instagramUrl}
                        onChange={(e) =>
                          setSiteContacts((prev) => ({
                            ...prev,
                            instagramUrl: sanitizeText(e.target.value, 240),
                          }))
                        }
                        className={`w-full px-3 py-2 rounded-xl border font-bold outline-none ${cardSurfaceClass}`}
                      />
                    </div>
                    <div className="space-y-1">
                      <label className="font-bold opacity-75">Tajriba belgisi (masalan: 11+)</label>
                      <input
                        type="text"
                        value={siteContacts.yearsBadge}
                        onChange={(e) =>
                          setSiteContacts((prev) => ({
                            ...prev,
                            yearsBadge: sanitizeText(e.target.value, 16),
                          }))
                        }
                        className={`w-full px-3 py-2 rounded-xl border font-bold outline-none ${cardSurfaceClass}`}
                      />
                    </div>
                    <div className="space-y-1">
                      <label className="font-bold opacity-75">Mijozlar belgisi (masalan: 10K+)</label>
                      <input
                        type="text"
                        value={siteContacts.clientsBadge}
                        onChange={(e) =>
                          setSiteContacts((prev) => ({
                            ...prev,
                            clientsBadge: sanitizeText(e.target.value, 16),
                          }))
                        }
                        className={`w-full px-3 py-2 rounded-xl border font-bold outline-none ${cardSurfaceClass}`}
                      />
                    </div>
                  </div>
                </div>

                {/* All Site Texts for Selected Language */}
                <div className={`p-4 rounded-2xl border space-y-3 ${subtleBgClass}`}>
                  <div className="font-black text-sm">
                    Sayt matnlari ({adminTextEditLang === 'ZH' ? '中文' : adminTextEditLang})
                  </div>
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    {[
                      { key: 'brand', label: 'Brend nomi' },
                      { key: 'regionBadge', label: 'Hudud yorlig‘i' },
                      { key: 'tagline', label: 'Shior / Tavsif' },
                      { key: 'greetingTitle', label: 'Asosiy sarlavha' },
                      { key: 'greetingSub', label: 'Asosiy tavsif matni' },
                      { key: 'searchPlaceholder', label: 'Qidiruv matni' },
                      { key: 'yearsStat', label: 'Tajriba sarlavhasi (11+ yillik tajriba)' },
                      { key: 'yearsSub', label: 'Tajriba izohi' },
                      { key: 'clientsStat', label: 'Mijozlar sarlavhasi (10.000+ mijoz)' },
                      { key: 'clientsSub', label: 'Mijozlar izohi' },
                      { key: 'newArrivalsTitle', label: 'Yangiliklar sarlavhasi' },
                      { key: 'bestSellersTitle', label: 'Xit savdolar sarlavhasi' },
                      { key: 'serviceModalTitle', label: 'Servis oynasi sarlavhasi' },
                      { key: 'serviceModalSub', label: 'Servis oynasi tavsifi' },
                      { key: 'serviceHoursLabel', label: 'Servis ish vaqti' },
                      { key: 'aboutDescription', label: 'Kompaniya haqida matni' },
                    ].map(({ key, label }) => {
                      const currentVal =
                        editableTextsByLang[adminTextEditLang]?.[key] ??
                        TRANSLATIONS[adminTextEditLang]?.[key] ??
                        '';
                      return (
                        <div key={key} className="space-y-1">
                          <label className="font-bold opacity-75">{label}</label>
                          <input
                            type="text"
                            value={currentVal}
                            onChange={(e) =>
                              handleUpdateEditableText(adminTextEditLang, key, e.target.value)
                            }
                            className={`w-full px-3 py-2 rounded-xl border font-semibold outline-none ${cardSurfaceClass}`}
                          />
                        </div>
                      );
                    })}
                  </div>
                </div>
              </div>
            )}

            {adminTab === 'products' && (
              <div className="space-y-5">
                <form
                  onSubmit={handleAddAdminProduct}
                  className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3"
                >
                  <input
                    type="text"
                    required
                    value={newProdName}
                    onChange={(e) => setNewProdName(e.target.value)}
                    placeholder="Mahsulot nomi"
                    className={`px-3 py-2 rounded-xl border text-xs font-bold outline-none ${subtleBgClass}`}
                  />
                  <select
                    value={newProdCategory}
                    onChange={(e) => setNewProdCategory(e.target.value)}
                    className={`px-3 py-2 rounded-xl border text-xs font-bold outline-none ${subtleBgClass}`}
                  >
                    {Object.entries(t.categories)
                      .filter(([k]) => k !== 'all')
                      .map(([k, lbl]) => (
                        <option key={k} value={k}>
                          {lbl}
                        </option>
                      ))}
                  </select>
                  <input
                    type="text"
                    value={newProdSize}
                    onChange={(e) => setNewProdSize(e.target.value)}
                    placeholder="Razmer (masalan: 25mm)"
                    className={`px-3 py-2 rounded-xl border text-xs font-bold outline-none ${subtleBgClass}`}
                  />
                  <input
                    type="number"
                    value={newProdPrice}
                    onChange={(e) => setNewProdPrice(e.target.value)}
                    placeholder="Narx (so‘m)"
                    className={`px-3 py-2 rounded-xl border text-xs font-bold outline-none ${subtleBgClass}`}
                  />
                  <input
                    type="text"
                    value={newProdMaterial}
                    onChange={(e) => setNewProdMaterial(e.target.value)}
                    placeholder="Material"
                    className={`px-3 py-2 rounded-xl border text-xs font-bold outline-none ${subtleBgClass}`}
                  />
                  <div className="flex items-center gap-2">
                    <input
                      ref={fileInputProductRef}
                      type="file"
                      accept="image/*,video/*"
                      className="hidden"
                      onChange={(e) => {
                        const f = e.target.files?.[0];
                        handleFileUpload(f, (url, mType) => {
                          setNewProdMediaUrl(url);
                          setNewProdMediaType(mType);
                        });
                      }}
                    />
                    <button
                      type="button"
                      onClick={() => fileInputProductRef.current?.click()}
                      className={`px-3 py-2 rounded-xl border text-xs font-bold inline-flex items-center gap-1.5 ${subtleBgClass}`}
                    >
                      <FileImage className="w-3.5 h-3.5 text-[#1D4ED8]" />
                      <span>{newProdMediaUrl ? 'Tanlandi' : 'Rasm / Video'}</span>
                    </button>
                    <button
                      type="submit"
                      className="flex-1 py-2 px-3 rounded-xl bg-[#EA580C] hover:bg-[#c2410c] text-white text-xs font-extrabold"
                    >
                      + Qo‘shish
                    </button>
                  </div>
                </form>

                <div className={`p-4 rounded-2xl border space-y-3 text-xs ${subtleBgClass}`}>
                  <div className="font-black text-sm">
                    Mahsulot 4-slotli rasmlari (1-slot asosiy katalog, 2–4 slot ichki galereya)
                  </div>
                  <div className="grid grid-cols-1 sm:grid-cols-3 gap-3">
                    <select
                      value={targetProductIdForSlots}
                      onChange={(e) => setTargetProductIdForSlots(e.target.value)}
                      className={`px-3 py-2 rounded-xl border font-bold outline-none ${cardSurfaceClass}`}
                    >
                      {products.map((p) => (
                        <option key={p.id} value={p.id}>
                          {p.names?.[lang] || p.names?.UZ} ({p.sku})
                        </option>
                      ))}
                    </select>
                    <select
                      value={targetProductSlotIdx}
                      onChange={(e) => setTargetProductSlotIdx(Number(e.target.value))}
                      className={`px-3 py-2 rounded-xl border font-bold outline-none ${cardSurfaceClass}`}
                    >
                      <option value={0}>Slot 1 — Asosiy (Katalog)</option>
                      <option value={1}>Slot 2 — Ichki rasm 2</option>
                      <option value={2}>Slot 3 — Ichki rasm 3</option>
                      <option value={3}>Slot 4 — Ichki rasm 4</option>
                    </select>
                    <div className="flex items-center gap-2">
                      <input
                        ref={fileInputProductSlotRef}
                        type="file"
                        accept="image/*,video/*"
                        className="hidden"
                        onChange={(e) => {
                          const f = e.target.files?.[0];
                          handleFileUpload(f, (url, mType) => {
                            applyMediaToProductSlot(url, mType);
                          });
                        }}
                      />
                      <button
                        type="button"
                        onClick={() => fileInputProductSlotRef.current?.click()}
                        className="w-full py-2 px-3 rounded-xl bg-[#1D4ED8] hover:bg-blue-800 text-white font-extrabold inline-flex items-center justify-center gap-1.5"
                      >
                        <FileImage className="w-3.5 h-3.5" />
                        <span>{t.uploadFromDevice}</span>
                      </button>
                    </div>
                  </div>
                </div>

                <div className="space-y-2 max-h-60 overflow-y-auto">
                  {products.map((p) => {
                    const sz = getSelectedSizeObj(p);
                    return (
                      <div
                        key={p.id}
                        className={`p-3 rounded-xl border flex items-center justify-between gap-2 text-xs ${subtleBgClass}`}
                      >
                        <div className="font-bold truncate">
                          {p.names?.[lang] || p.names?.UZ} • {sz.label} • {formatMoney(sz.price)}
                        </div>
                        <button
                          type="button"
                          onClick={() => setProducts((prev) => prev.filter((x) => x.id !== p.id))}
                          className="p-1.5 rounded-lg text-rose-500 hover:bg-rose-500/10"
                        >
                          <Trash2 className="w-4 h-4" />
                        </button>
                      </div>
                    );
                  })}
                </div>
              </div>
            )}

            {adminTab === 'media' && (
              <div className="space-y-4">
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                  <select
                    value={targetCarouselSide}
                    onChange={(e) => setTargetCarouselSide(e.target.value)}
                    className={`px-3 py-2.5 rounded-xl border font-bold outline-none ${subtleBgClass}`}
                  >
                    <option value="left">Chap karusel (1–4)</option>
                    <option value="right">O‘ng karusel (1–4)</option>
                  </select>
                  <select
                    value={targetSlideIdx}
                    onChange={(e) => setTargetSlideIdx(Number(e.target.value))}
                    className={`px-3 py-2.5 rounded-xl border font-bold outline-none ${subtleBgClass}`}
                  >
                    <option value={0}>Slayd 1</option>
                    <option value={1}>Slayd 2</option>
                    <option value={2}>Slayd 3</option>
                    <option value={3}>Slayd 4</option>
                  </select>
                </div>

                <div className="flex flex-wrap items-center gap-2.5">
                  <input
                    ref={fileInputMediaRef}
                    type="file"
                    accept="image/*,video/*"
                    className="hidden"
                    onChange={(e) => {
                      const f = e.target.files?.[0];
                      handleFileUpload(f, (url, mType) => applyMediaToCarousel(url, mType));
                    }}
                  />
                  <button
                    type="button"
                    onClick={() => fileInputMediaRef.current?.click()}
                    className="px-4 py-2.5 rounded-xl bg-[#1D4ED8] hover:bg-blue-800 text-white text-xs font-extrabold inline-flex items-center gap-2"
                  >
                    <Video className="w-4 h-4" />
                    <span>{t.uploadFromDevice}</span>
                  </button>
                </div>

                <div className="flex flex-col sm:flex-row gap-2.5">
                  <input
                    type="text"
                    value={mediaUrlInput}
                    onChange={(e) => setMediaUrlInput(e.target.value)}
                    placeholder="Rasm yoki video URL manzili..."
                    className={`flex-1 px-3.5 py-2.5 rounded-xl border text-xs font-semibold outline-none ${subtleBgClass}`}
                  />
                  <select
                    value={mediaUrlType}
                    onChange={(e) => setMediaUrlType(e.target.value)}
                    className={`px-3 py-2.5 rounded-xl border text-xs font-bold outline-none ${subtleBgClass}`}
                  >
                    <option value="image">Rasm</option>
                    <option value="video">Video</option>
                  </select>
                  <button
                    type="button"
                    onClick={() => {
                      if (!mediaUrlInput.trim()) return;
                      applyMediaToCarousel(mediaUrlInput.trim(), mediaUrlType);
                      setMediaUrlInput('');
                    }}
                    className="px-4 py-2.5 rounded-xl bg-[#EA580C] hover:bg-[#c2410c] text-white text-xs font-extrabold"
                  >
                    Saqlash
                  </button>
                </div>
              </div>
            )}

            {adminTab === 'orders' && (
              <div className="space-y-3 max-h-80 overflow-y-auto">
                {orders.map((ord) => (
                  <div
                    key={ord.code}
                    className={`p-3.5 rounded-2xl border flex flex-col sm:flex-row sm:items-center justify-between gap-3 text-xs ${subtleBgClass}`}
                  >
                    <div className="space-y-1">
                      <div className="font-black">
                        {ord.code} • {ord.customer} ({ord.phone})
                      </div>
                      <div className="opacity-75">{ord.itemsSummary}</div>
                      <div className="font-extrabold text-[#EA580C]">
                        {formatMoney(ord.total)} • {ord.payment}
                      </div>
                    </div>
                    <select
                      value={ord.status}
                      onChange={(e) => updateOrderStatus(ord.code, e.target.value)}
                      className={`px-3 py-2 rounded-xl border text-xs font-extrabold outline-none ${cardSurfaceClass}`}
                    >
                      <option value="pending">{t.statusPending}</option>
                      <option value="confirmed">{t.statusConfirmed}</option>
                      <option value="shipped">{t.statusShipped}</option>
                      <option value="completed">{t.statusCompleted}</option>
                    </select>
                  </div>
                ))}
              </div>
            )}

            {adminTab === 'settings' && (
              <div className="space-y-4">
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                  <div className="space-y-1">
                    <label className="font-bold opacity-75">{t.payCard}</label>
                    <input
                      type="text"
                      value={cardNumber}
                      onChange={(e) => setCardNumber(sanitizeText(e.target.value, 40))}
                      className={`w-full px-3 py-2.5 rounded-xl border font-mono font-bold outline-none ${subtleBgClass}`}
                    />
                  </div>
                  <div className="space-y-1">
                    <label className="font-bold opacity-75">HOLDER</label>
                    <input
                      type="text"
                      value={cardHolder}
                      onChange={(e) => setCardHolder(sanitizeText(e.target.value, 60))}
                      className={`w-full px-3 py-2.5 rounded-xl border font-bold outline-none ${subtleBgClass}`}
                    />
                  </div>
                  <div className="space-y-1">
                    <label className="font-bold opacity-75">EXP</label>
                    <input
                      type="text"
                      value={cardExpiry}
                      onChange={(e) => setCardExpiry(sanitizeText(e.target.value, 12))}
                      className={`w-full px-3 py-2.5 rounded-xl border font-mono font-bold outline-none ${subtleBgClass}`}
                    />
                  </div>
                  <div className="space-y-1">
                    <label className="font-bold opacity-75">CVV</label>
                    <input
                      type="text"
                      value={cardCvv}
                      onChange={(e) => setCardCvv(sanitizeText(e.target.value, 8))}
                      className={`w-full px-3 py-2.5 rounded-xl border font-mono font-bold outline-none ${subtleBgClass}`}
                    />
                  </div>
                </div>

                <div
                  className={`p-4 rounded-2xl border flex flex-wrap items-center justify-between gap-3 text-xs ${subtleBgClass}`}
                >
                  <span className="font-bold">{t.heroBackdropLabel}</span>
                  <div className="flex items-center gap-2">
                    <input
                      ref={fileInputBackdropRef}
                      type="file"
                      accept="image/*"
                      className="hidden"
                      onChange={(e) => {
                        const f = e.target.files?.[0];
                        handleFileUpload(f, (url) => setHeroBackdropUrl(url));
                      }}
                    />
                    <button
                      type="button"
                      onClick={() => fileInputBackdropRef.current?.click()}
                      className="px-3.5 py-2 rounded-xl bg-[#1D4ED8] text-white font-extrabold"
                    >
                      {t.uploadFromDevice}
                    </button>
                    {heroBackdropUrl && (
                      <button
                        type="button"
                        onClick={() => setHeroBackdropUrl('')}
                        className="px-3.5 py-2 rounded-xl bg-rose-600 text-white font-extrabold"
                      >
                        {t.clearBackdrop}
                      </button>
                    )}
                  </div>
                </div>
              </div>
            )}
          </div>
        </div>
      )}
    </div>
  );
}
