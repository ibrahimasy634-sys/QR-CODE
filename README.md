# QR-CODE
Scannez ce QR Code pour accéder à notre application d’assistance intelligente qui aide à générer, analyser et automatiser vos tâches Excel et Word gratuitement.
# QR Code Generator

A modern, production-ready QR Code Generator built with **Next.js 14 App Router**, **React**, and **Tailwind CSS**.

Generate QR codes for:
- **URL**
- **Text**
- **Contact (vCard)**

Features:
- Live QR preview
- Download QR code as PNG
- Copy QR data to clipboard
- Multilingual (EN/ES), automatic browser detection
- Beautiful responsive design with gradients, rounded cards, and Lucide icons

---

## 🚀 Getting Started

### 1. Clone and Install

```sh
git clone https://github.com/YOUR_USERNAME/qr-code-generator.git
cd qr-code-generator
pnpm install
# or
npm install
# or
yarn install
```

### 2. Run in Development

```sh
pnpm dev
# or
npm run dev
# or
yarn dev
```

Visit [http://localhost:3000](http://localhost:3000)

### 3. Build for Production

```sh
pnpm build
pnpm start
```

---

## 🟢 Deploy to Vercel

Just hit **"Import Project"** on [vercel.com/import](https://vercel.com/import), select this repo, and deploy!

---

## 🛠️ Tools & Libraries

- [Next.js 14+](https://nextjs.org/) (App Router)
- [Tailwind CSS](https://tailwindcss.com/)
- [lucide-react](https://lucide.dev/)
- [qrious QR generator CDN](https://cdn.jsdelivr.net/npm/qrious@4.0.2/dist/qrious.min.js)

---

## 🌎 Localization

Supports English and Spanish. Chooses automatically by browser, or use the top-right language switcher!

Translations are stored in `/lib/i18n.ts`.

---

## 📁 Folder Structure

```
qr-code-generator/
├─ app/
│  ├─ layout.tsx         # Main layout, fonts, theme
│  ├─ page.tsx           # Home page & QR Generator
│  └─ globals.css
├─ components/
│  ├─ QRTabs.tsx
│  ├─ QRForm.tsx
│  ├─ QRPreview.tsx
│  ├─ DownloadButton.tsx
│  ├─ CopyButton.tsx
│  └─ LocaleSwitcher.tsx
├─ lib/
│  └─ i18n.ts            # Translations & language util
├─ public/
├─ tailwind.config.js
├─ package.json
└─ README.md
```

---

## 📝 License

MIT
