# Appanda Dev

Official landing page for **Appanda Dev** (an **Appanda** organization) — a product studio building mobile games, learning products, and everyday tools, plus design and development services for digital products.

- **Live Website:** https://app-panda-dev.web.app
- **Privacy Policy:** https://app-panda-dev.web.app/privacy
- **Terms of Service:** https://app-panda-dev.web.app/terms

## Stack
- Static HTML/CSS/JS hosted on **Firebase Hosting** (`app-panda-dev`)
- Project brief submissions stored in **Cloud Firestore** (`project_inquiries` collection) with strict write-only client security rules (`firestore.rules`)

## Deploy
```bash
npx -y firebase-tools@latest deploy --project app-panda-dev
```
