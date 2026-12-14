# Lanfold website (`lanfold/lanfold.dev`) — Brief สำหรับ Claude Code

> ตอบผู้ใช้เป็นภาษาไทย · โค้ด, comment, commit เป็นภาษาอังกฤษ · เนื้อหาบนเว็บมีทั้งไทยและอังกฤษ
> ข้อมูลโปรเจกต์ (สิ่งที่ Lanfold ทำ, roadmap, design) อยู่ใน core: `../lanfold/CLAUDE.md` · ถ้าขัดกัน ถือ core เป็นหลักแล้วแจ้งผู้ใช้

## หน้าที่ของ repo นี้
เว็บโปรเจกต์ที่ `https://lanfold.dev`: หน้าแรก, เอกสาร (ติดตั้ง, เริ่มใช้งาน, backends, เขียน plugin), ดาวน์โหลด, changelog, และ `https://lanfold.dev/install.sh`

**ไม่ใช่**ที่ของ: plugin catalog (`plugins.lanfold.dev` → repo `catalog`), package repo (`pkg.lanfold.dev` → repo `packages`)

## Stack
- Next.js (App Router) + TypeScript `strict` · pnpm (lockfile commit) · Node LTS
- **Static export** (`output: 'export'`) เป็นค่าเริ่มต้น · ห้ามใช้ฟีเจอร์ที่ต้องมี server (API routes, ISR, `next/image` optimizer, middleware) จนกว่าจะย้ายไป Cloudflare Workers + `@opennextjs/cloudflare` (ต้องตกลงกับผู้ใช้ก่อน)
- เอกสารเขียนเป็น MDX ใน repo นี้ · ค้นหาแบบ static index (เช่น Pagefind) ไม่ใช้บริการภายนอก
- หน้าตา: ใช้ design tokens จาก core (`../lanfold/design/system/tokens.json`) · shadcn/ui neutral · ฟอนต์ Geist + IBM Plex Sans Thai + Geist Mono (self-host ไม่ดึงจาก Google Fonts) · dark mode
- i18n: `/` (en) และ `/th` · วันที่ภาษาไทยใช้ พ.ศ. (`th-TH-u-ca-buddhist`)

## Hosting & deploy
- **Cloudflare Pages** (static) · deploy ผ่าน GitHub Actions ด้วย `wrangler pages deploy` · preview deploy ต่อ PR
- Cloudflare API token: scope แค่ `Pages: Edit` ของ account นี้ · เก็บใน environment `production` ของ repo (deploy ได้เฉพาะ `main`)
- Actions pin ด้วย commit SHA · `permissions` ขั้นต่ำ · `persist-credentials: false`
- Security headers ผ่านไฟล์ `public/_headers`: `Content-Security-Policy` (ไม่มี `unsafe-inline` script), `Strict-Transport-Security` (preload), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`
- Analytics: ไม่มี third-party tracker · ถ้าจำเป็นใช้ Cloudflare Web Analytics (ไม่ใช้ cookie)

## install.sh
- ต้นฉบับอยู่ใน core (`packaging/install.sh`) **ห้าม fork มาแก้ในนี้** · ตอน build ดึงจาก GitHub Release ล่าสุดของ `lanfold/lanfold` แล้วตรวจ sha256 + ลายเซ็นก่อนวาง
- เผยแพร่คู่กับ `install.sh.sha256` และ `install.sh.minisig` · หน้าเอกสารแสดงวิธีตรวจก่อนรัน นอกเหนือจาก `curl | sh`

## กติกา
- `pnpm audit` ต้องไม่มี High/Critical · Renovate อัปเดต dependency
- ลิงก์ดาวน์โหลดชี้ไป GitHub Releases / `pkg.lanfold.dev` เท่านั้น ไม่ host binary ในเว็บนี้
- โดเมน `lanfold.dev` **ยังไม่ได้จด** (ตรวจ 2026-12-14) · ถามผู้ใช้ก่อนตั้งค่าใดๆ ที่ต้องใช้โดเมนจริง
