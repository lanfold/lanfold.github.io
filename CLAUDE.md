# Lanfold website (`lanfold/lanfold.github.io`) — Brief สำหรับ Claude Code

> ตอบผู้ใช้เป็นภาษาไทย · โค้ด, comment, commit เป็นภาษาอังกฤษ · เนื้อหาบนเว็บมีทั้งไทยและอังกฤษ
> ข้อมูลโปรเจกต์ (สิ่งที่ Lanfold ทำ, roadmap, design) อยู่ใน core: `../lanfold/CLAUDE.md` · ถ้าขัดกัน ถือ core เป็นหลักแล้วแจ้งผู้ใช้

## หน้าที่ของ repo นี้
เว็บโปรเจกต์ที่ **`https://lanfold.github.io`**: หน้าแรก, เอกสาร (ติดตั้ง, เริ่มใช้งาน, backends, เขียน plugin), ดาวน์โหลด, changelog, และ `https://lanfold.github.io/install.sh`

**ไม่ใช่**ที่ของ: plugin catalog (repo `catalog`), package repo (repo `packages`)

> ชื่อ repo ต้องเป็น `lanfold.github.io` ตรงตัว (GitHub org Pages serve ที่ root ได้เฉพาะชื่อนี้) · ห้าม rename
> เมื่อมีโดเมนจริง (`lanfold.eu.org` หรือ `lanfold.dev`) จะตั้งเป็น custom domain ของ Pages · ลิงก์ภายในใช้ path สัมพัทธ์ ไม่ hardcode host

## Stack
- Next.js (App Router) + TypeScript `strict` · pnpm (lockfile commit) · Node LTS
- **Static export** (`output: 'export'`) เท่านั้น เพราะ GitHub Pages เป็น static hosting · ห้ามใช้ API routes, ISR, middleware, `next/image` optimizer (ใช้ `images.unoptimized: true`) · `trailingSlash: true`
- เอกสารเขียนเป็น MDX ใน repo นี้ · ค้นหาแบบ static index (เช่น Pagefind) ไม่ใช้บริการภายนอก
- หน้าตา: ใช้ design tokens จาก core (`../lanfold/design/system/tokens.json`) · shadcn/ui neutral · ฟอนต์ Geist + IBM Plex Sans Thai + Geist Mono (self-host ไม่ดึงจาก Google Fonts) · dark mode
- i18n: `/` (en) และ `/th` · วันที่ภาษาไทยใช้ พ.ศ. (`th-TH-u-ca-buddhist`)
- ใส่ไฟล์ `.nojekyll` ใน output (กัน Jekyll ข้ามโฟลเดอร์ `_next/`)

## Hosting & deploy (GitHub Pages)
- Pages source = **GitHub Actions** · workflow: build (`pnpm build`) → `actions/upload-pages-artifact` → `actions/deploy-pages` · deploy เฉพาะ `main` ผ่าน environment `github-pages`
- `permissions`: `contents: read`, `pages: write`, `id-token: write` เฉพาะ job deploy · Actions pin ด้วย commit SHA · `persist-credentials: false`
- PR: build + lint + link check อย่างเดียว ไม่ deploy
- **ข้อจำกัดของ GitHub Pages**: ตั้ง HTTP header เองไม่ได้
  - CSP ใส่ผ่าน `<meta http-equiv="Content-Security-Policy">` (ไม่มี `unsafe-inline` script เท่าที่ทำได้) · `frame-ancestors` ใช้ใน meta ไม่ได้ ยอมรับข้อจำกัดนี้
  - HSTS ไม่ต้องตั้ง: `*.github.io` อยู่ใน HSTS preload list แล้ว · เปิด "Enforce HTTPS"
- Analytics: ไม่มี third-party tracker

## install.sh
- ต้นฉบับอยู่ใน core (`packaging/install.sh`) **ห้าม fork มาแก้ในนี้** · ตอน build ดึงจาก GitHub Release ล่าสุดของ `lanfold/lanfold` แล้วตรวจ sha256 + ลายเซ็นก่อนวาง
- เผยแพร่คู่กับ `install.sh.sha256` และ `install.sh.minisig` · หน้าเอกสารแสดงวิธีตรวจก่อนรัน นอกเหนือจาก `curl | sh`

## กติกา
- `pnpm audit` ต้องไม่มี High/Critical · Renovate อัปเดต dependency
- ลิงก์ดาวน์โหลดชี้ไป GitHub Releases (และ package repo เมื่อมีโดเมน) เท่านั้น ไม่ host binary ในเว็บนี้
