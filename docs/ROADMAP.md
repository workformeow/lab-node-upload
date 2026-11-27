# Roadmap: Lab ระบบ Upload รูป

Lab นี้เน้น **เรียนหลักการ** ไม่ได้เน้นความเร็ว ทุก phase ต้องตอบให้ได้ว่า "ทำไม" ไม่ใช่แค่ "ทำยังไง"

> **สำหรับ AI / session ใหม่:** อ่านไฟล์นี้ก่อนเริ่มงานทุกครั้ง ดู [สถานะ](#สถานะ) ว่าอยู่ phase ไหน
> แล้วทำตาม [โหมดการทำงาน](#โหมดการทำงาน-ai-เป็นผู้สอน-ไม่ใช่ผู้เขียนโค้ด) กฎของโค้ดยังเป็นไปตาม `AGENTS.md`
> ทุกข้อ ถ้า roadmap ขัดกับ `AGENTS.md` ให้ถามผู้ใช้ก่อน

## โหมดการทำงาน: AI เป็นผู้สอน ไม่ใช่ผู้เขียนโค้ด

ผู้ใช้พิมพ์โค้ดและ config เองทั้งหมด เพราะเป้าหมายคือการเรียนรู้

- **ห้าม AI สร้างหรือแก้ไฟล์ที่ไม่ใช่ `.md` ทุกชนิด** เช่น `src/`, test, `docker-compose.yml`, `.env*`,
  `package.json`, `Dockerfile`, lint config และ **ห้ามรัน `npm install` หรือ start container**
- คำว่า "config X" หรือ "ตั้งค่า X" แปลว่า **ให้ส่ง code block พร้อมคำอธิบาย** แล้วผู้ใช้จะวางเอง
- ไฟล์ `.md` แก้ได้เฉพาะเมื่อผู้ใช้สั่งให้แก้ไฟล์นั้น
- **ผู้ใช้เสนอทีละขั้น** ("ขั้นต่อไปจะทำ X แบบนี้") แล้ว AI ตอบด้วย
  1. สิ่งที่ถูกแล้ว
  2. สิ่งที่ขาด (เทียบกับ roadmap และ `AGENTS.md`)
  3. สิ่งที่ต้องระวัง (bug, security, edge case) พร้อมเหตุผลว่า "ทำไม"
  4. คำถามชวนคิด 1 ข้อ ถ้ามีประโยชน์
- ตัวอย่างโค้ดให้ได้เฉพาะตอนผู้ใช้ขอ หรือเป็นชิ้นเล็กๆ ที่อธิบายแนวคิด
- เมื่อผู้ใช้เขียนเสร็จ AI review จากไฟล์จริง ทำได้แค่อ่านไฟล์และรันคำสั่งตรวจที่ไม่แก้อะไร
  (`npm run lint`, `typecheck`, `test`, `docker compose config`) แล้วชี้จุดเป็น `file:line` แต่ไม่แก้ให้
- ลง dependency **ทีละตัว** ตอนถึงขั้นที่ต้องใช้จริง AI บอกว่าตัวไหน เวอร์ชันไหน และทำไม แล้วผู้ใช้เป็นคนลงเอง

## สถานะ

| Phase | เรื่อง                                                         | Commit A (feat) | Commit B (test + docs) |
| ----- | ------------------------------------------------------------ | --------------- | ---------------------- |
| 0     | Setup: SQLite แบบไฟล์ + migration, env, RustFS ใน compose, FE | ☐               | ☐                      |
| 1     | Product + รูปใน request เดียว (multer, local disk, validation) | ☐               | ☐                      |
| 2     | Upload สองจังหวะ: `/files` pending → attached + cleanup       | ☐               | ☐                      |
| 3     | Storage port + S3 adapter (RustFS) + สลับ `STORAGE_DRIVER`    | ☐               | ☐                      |
| 4     | Presigned URL (browser → storage ตรง) + confirm              | ☐               | ☐                      |
| 5     | (เสริม) Hardening: re-encode, thumbnail, cache                | ☐               | ☐                      |

อัปเดตตารางนี้ (☐ → ☑) ใน commit เดียวกับงานของ phase นั้น

## Workflow ต่อ phase

1 phase = 1 session = 2 commits

1. **Commit A: `feat(...)`** ผู้ใช้เขียนจนทำงานได้และนิ่ง ทดสอบมือผ่าน FE (`public/`) หรือ `/docs`
   แล้ว `npm run lint && npm run typecheck && npm run build` ต้องผ่าน (ยังไม่มี test ใหม่)
2. **Commit B: `test(...)`** เขียน test ตามรายการ "Test cases" ของ phase นั้นให้ครบ + OpenAPI spec
   แล้ว `npm run fix && npm run check` ต้องผ่าน
   - เหตุผลที่แยก: logic นิ่งก่อนแล้วค่อยเขียน test จะได้ไม่ต้องแก้ test หลายรอบ
   - รายการ test ในไฟล์นี้ถือเป็น "developer asks" ตาม `AGENTS.md` §6
3. จบ phase: ติ๊กตารางสถานะ และเขียน "บันทึกหลังจบ phase" (ท้ายไฟล์) สั้นๆ ว่าเจออะไร ตัดสินใจอะไร

ห้าม commit หรือ push เองถ้าผู้ใช้ไม่สั่ง (`AGENTS.md` §7) ให้เสนอ commit message แทน

---

## หลักการที่ lab นี้ต้องสอน (อ่านก่อนเขียนโค้ด)

1. **DB คือ source of truth** ไฟล์ใน storage ที่ไม่มีแถวใน DB = ขยะ ส่วนแถวใน DB ที่ไม่มีไฟล์ = bug
2. **Upload สองจังหวะ** upload แล้วได้ `fileId` สถานะ `pending` ไฟล์จะเป็น "ของจริง" (`attached`) ก็ต่อเมื่อ
   entity อื่น (product) อ้างถึงตอน submit ส่วน pending ที่ค้างเกิน TTL ให้ job ลบทิ้ง
3. **ไม่เชื่อ client** นามสกุล, `Content-Type`, `accept="image/*"` ปลอมได้หมด ต้องตรวจ magic bytes ที่ server
4. **ชื่อไฟล์ใน storage ต้องมาจาก server** (`<uuid>.<ext>`) ใน DB เก็บแค่ **key** ไม่เก็บ path ของเครื่องหรือ URL เต็ม
5. **Storage เป็น port/adapter** service ไม่รู้ว่าเป็น disk หรือ S3 เปลี่ยน storage แล้ว logic ไม่ต้องแก้
6. **ลำดับการลบ** ลบแถวใน DB ก่อน แล้วค่อยลบไฟล์ ถ้าลบไฟล์พลาดก็แค่เป็นขยะที่ reconcile job เก็บได้
   แต่ถ้าลบไฟล์ก่อนแล้ว DB พลาด จะได้แถวที่ชี้ไปไฟล์ที่ไม่มีอยู่ (ซึ่งแย่กว่า)

**Production ที่ยึดเป็นฐานคือ AWS S3** (AWS SDK v3) บน local ใช้ **RustFS** ใน docker แทน ไม่ต่อ cloud จริง

## โครงที่จะได้ตอนจบ

```
src/
  core/
    database/                     # sqlite.ts (DB_PATH) + migrate.ts + migrations.ts
    http/parse-upload.ts          # multer + แปลง MulterError → AppError
  features/
    product/                      # route: /products  (phase 1 รูปปก, phase 2 แกลเลอรี)
    file/                         # route: /files     (phase 2 เป็นต้นไป)
      file.entity.ts              # StoredFile, FileStatus
      file.repository.ts          # port: metadata ใน DB
      file.repository.sqlite.ts
      file.repository.memory.ts
      file.storage.ts             # port: put / remove / list / getUrl (+ presign, head, move ใน phase 4)
      file.storage.local.ts       # adapter: disk (uploads/)
      file.storage.s3.ts          # adapter: RustFS / AWS S3
      file.storage.memory.ts      # adapter สำหรับ test
      file.image.ts               # detectImage(buffer): ตรวจ magic bytes (ไม่มี Express)
      file.service.ts / .schema.ts / .controller.ts / .routes.ts / .const.ts
      file.cleanup.ts             # cleanup + reconcile job
      index.ts
public/
  index.html                      # หน้าเดียว ใช้ JS ธรรมดา ไม่มี framework
  app.js                          # ห้าม inline script (helmet CSP จะบล็อก)
  style.css
test/fixtures/images/             # รูปจิ๋วสำหรับ test (png, jpg, webp, gif, svg, fake.png)
```

ต้องแก้ตาม convention ด้วย:

- เพิ่ม role ใหม่ `*.storage.ts` / `*.storage.<driver>.ts` ลงในตาราง §2 ของ `AGENTS.md`
- `eslint.config.mjs`: entity, port, service ห้าม import `multer`, `@aws-sdk/*`, `node:fs`
- product ใช้ file ผ่าน `@/features/file` (export `fileService`) เท่านั้น ห้าม import ไส้ใน

### Dependencies (ลงทีละตัวตอนถึงขั้นที่ใช้)

| Package                         | ใช้ใน phase | ทำไม                                                |
| ------------------------------- | ---------- | --------------------------------------------------- |
| (ไม่มี) `node:sqlite`             | 0          | มีในตัว Node แล้ว                                      |
| `multer` + `@types/multer`      | 1          | parse `multipart/form-data` (`express.json` ทำไม่ได้) |
| `file-type`                     | 1          | ตรวจ magic bytes จาก buffer (ESM-only เข้ากับโปรเจกต์) |
| `@aws-sdk/client-s3`            | 3          | คุยกับ RustFS / AWS S3 ด้วย API เดียวกัน                 |
| `@aws-sdk/s3-request-presigner` | 4          | ออก presigned URL                                   |
| `sharp`                         | 5 (เสริม)   | re-encode, ลบ EXIF, ทำ thumbnail                    |

เช็คเวอร์ชันล่าสุดก่อนลง และเช็คว่าไม่ขัดกับ Node 26 / Express 5 (ดู `docs/UPDATING-DEPENDENCIES.md`)

---

## Phase 0: Setup

**เป้าหมาย:** มี SQLite แบบไฟล์ที่ข้อมูลไม่หายตอน restart, มี storage จำลองพร้อมใช้ และมีหน้า FE เปล่า

### Env (เพิ่มใน `envSchema` + `.env.example` ตาม `AGENTS.md` §3) ให้เพิ่มเฉพาะตัวที่ phase นั้นใช้

| Var                               | Zod                                                           | Default                 | Phase |
| --------------------------------- | ------------------------------------------------------------- | ----------------------- | ----- |
| `DB_PATH`                         | `z.string().min(1)`                                           | `data/app.db`           | 0     |
| `UPLOAD_DIR`                      | `z.string().min(1)`                                           | `uploads`               | 1     |
| `UPLOAD_MAX_SIZE_MB`              | `z.coerce.number().int().positive().max(50)`                  | `5`                     | 1     |
| `UPLOAD_MAX_FILES`                | `z.coerce.number().int().positive().max(20)`                  | `5` (ต่อ product)        | 2     |
| `PENDING_TTL_MINUTES`             | `z.coerce.number().int().positive()`                          | `60`                    | 2     |
| `CLEANUP_INTERVAL_MINUTES`        | `z.coerce.number().int().positive()`                          | `10`                    | 2     |
| `STORAGE_DRIVER`                  | `z.enum(['local', 's3'])`                                     | `local`                 | 3     |
| `S3_ENDPOINT`                     | `z.url()`                                                     | `http://localhost:9000` | 3     |
| `S3_PUBLIC_ENDPOINT`              | `z.url()`                                                     | `http://localhost:9000` | 3     |
| `S3_REGION`                       | `z.string().min(1)`                                           | `us-east-1`             | 3     |
| `S3_BUCKET`                       | `z.string().min(3).max(63)`                                   | `uploads`               | 3     |
| `S3_ACCESS_KEY` / `S3_SECRET_KEY` | ไม่มี default บังคับมีเฉพาะตอน `STORAGE_DRIVER=s3` (`superRefine`) | —                       | 3     |
| `S3_FORCE_PATH_STYLE`             | `z.stringbool()`                                              | `true` (local ต้องใช้)    | 3     |

> ทำไมต้องมี `S3_PUBLIC_ENDPOINT` แยก: ใน docker, api คุยกับ `http://rustfs:9000` แต่ browser เห็นแค่
> `localhost:9000` ส่วน presigned URL ผูก host ไว้ใน signature จึงต้องเซ็นด้วย endpoint ที่ browser เข้าถึงได้

### งาน

- [ ] `core/database/sqlite.ts`: ใช้ `env.DB_PATH` แทน `:memory:` ตอน `NODE_ENV=test` ยังต้องเป็น `:memory:`
      (test import `createApp()` ซึ่งเปิด DB) และสร้างโฟลเดอร์ของ `DB_PATH` ถ้ายังไม่มี
- [ ] migration แบบง่าย: ตาราง `schema_migrations(version)` + array ของ SQL รันตามลำดับตอน start
      แต่ละตัวอยู่ใน transaction ของตัวเอง
- [ ] `app.ts`: `express.static('public')`
- [ ] helmet CSP: เพิ่ม `img-src 'self' blob: data:` (`blob:` ใช้ preview ก่อน upload)
      ส่วน storage origin ค่อยเพิ่มใน phase 3/4
- [ ] `.gitignore` / `.dockerignore`: `data/`, `uploads/`
- [ ] `docker-compose.yml`: service `rustfs` + named volume `rustfs-data:/data`
  - image: `rustfs/rustfs:<pin version>` (ตรวจแล้ว 1.0.7 ใช้ได้ เมื่อ 2026-11-27) ห้ามใช้ `latest`
  - port `9000` = S3 API, `9001` = console
  - credentials จาก `RUSTFS_ACCESS_KEY` / `RUSTFS_SECRET_KEY` (ค่า dev เท่านั้น) ใส่ default ไว้ เพราะถ้าค่าว่าง entrypoint จะ hard fail
  - ไม่ต้องมี service chown (`rustfs_perms`) เพราะ named volume ได้ owner 10001 มาจาก image เอง
  - ช่วง dev: `docker compose up -d rustfs` + `npm run dev` บนเครื่อง ส่วน bucket init, healthcheck
    และการต่อ api ↔ rustfs ใน Docker ย้ายไปทำใน "ขั้นสุดท้าย: รันทั้งระบบใน Docker"
- [ ] `public/index.html` + `app.js`: โครงหน้าเปล่า + เช็ค `/health` ได้

### ทำไมถึงเลือก RustFS (ข้อมูลที่ตรวจเมื่อ 2026-11-27)

- `minio/minio` บน Docker Hub **pull ไม่ได้แล้ว** (เลิกแจก image ตั้งแต่ ต.ค. 2025) ตัวที่ยังใช้ได้คือ `cgr.dev/chainguard/minio`
- LocalStack ต้องมี account + `LOCALSTACK_AUTH_TOKEN` ตั้งแต่ มี.ค. 2026 ซึ่งขัดกับเงื่อนไข "ไม่ต่อของจริง"
- RustFS ออก 1.0 แล้ว, Apache-2.0, ยังพัฒนาอยู่, มี console ให้ดูไฟล์ ถ้าเจอฟีเจอร์ที่ยังไม่มี
  ให้สลับไป Chainguard MinIO ได้โดยแก้แค่ image
- ทุกตัวไม่เหมือน AWS 100% ให้ลองฟีเจอร์เฉพาะทางตอนถึง phase นั้นแล้วจดผล: bucket policy (3),
  CORS, presigned PUT/POST, lifecycle (4)

### Test cases (Commit B)

`env.test.ts`: `DB_PATH` default และค่าว่าง → fail

`migrate.test.ts` (DB `:memory:` ใหม่ทุก test):

- DB ว่าง รันครั้งแรกแล้วได้ตารางครบ และคืน version ที่รัน
- รันซ้ำแล้วไม่ error และไม่รัน migration เดิมซ้ำ (คืน `[]`)
- เพิ่ม migration ใหม่ต่อท้าย → รันแค่ตัวใหม่
- migration ที่ SQL พัง → throw และ schema ไม่เปลี่ยน (rollback) และไม่ถูกบันทึกว่ารันแล้ว
- ส่ง migrations สลับลำดับมา → ยังรันตาม version

---

## Phase 1: Product + รูปใน request เดียว

**เป้าหมาย:** แบบที่ง่ายที่สุด คือ browser ส่ง field ของ product พร้อมรูปใน `multipart/form-data` ครั้งเดียว
server เก็บไฟล์ลง disk แล้วเก็บ key ลง table `products` และ**ให้เห็นข้อจำกัดของแบบนี้ด้วยตัวเอง**

### สิ่งที่ต้องเข้าใจ

- `multipart/form-data` คืออะไร ทำไม `express.json()` อ่านไม่ได้ และทำไม `req.body` มีค่าหลัง multer เท่านั้น
- multer `diskStorage` กับ `memoryStorage`: disk เขียนไฟล์ **ก่อน** handler ทำงาน ถ้า validate ไม่ผ่าน
  ต้องตามลบเอง ส่วน memory ได้ buffer มาตรวจก่อน แล้วค่อยเขียน แลกกับ RAM (คุมด้วย `limits.fileSize`)
- ทุก field ใน multipart เป็น **string** (`price: "100"`) ต้องใช้ `z.coerce` / `z.stringbool()`
- ทำไมไม่รับ SVG (XML ฝัง `<script>` ได้ จึงเกิด XSS ได้เมื่อเปิดจาก origin เดียวกัน)

### Domain

```ts
type Product = {
  id: string // uuid
  name: string
  price: number
  imageKey: string | null // 'products/<uuid>.png' ไม่ใช่ path ของเครื่อง ไม่ใช่ URL
  createdAt: Date
  updatedAt: Date
}
// response เพิ่ม imageUrl ที่ประกอบจาก key ตอนส่งออก
```

### API

| Method | Path            | Body                                       | ทำอะไร                                  |
| ------ | --------------- | ------------------------------------------ | --------------------------------------- |
| POST   | `/products`     | multipart: `name`, `price`, `image`        | สร้าง product พร้อมรูป → 201               |
| GET    | `/products`     |                                            | list พร้อม `imageUrl`                    |
| GET    | `/products/:id` |                                            |                                         |
| PATCH  | `/products/:id` | multipart: field ไหนก็ได้ + `image` (ไม่บังคับ) | ถ้ามีรูปใหม่ เก็บรูปใหม่ → update DB → ลบรูปเก่า |
| DELETE | `/products/:id` |                                            | ลบแถว → ลบไฟล์                           |

ลำดับใน route: `upload (multer)` → `validateRequest` → controller

### ลำดับใน service (สิ่งที่ต้องคิดให้ชัด)

1. Zod ผ่าน (ทำใน route แล้ว)
2. ตรวจ magic bytes → ได้ `ext` ที่เชื่อได้
3. เขียนไฟล์ด้วย key ที่ server สร้าง
4. insert / update DB **ถ้าพัง → ลบไฟล์ที่เพิ่งเขียน** (compensate)
5. (PATCH) DB สำเร็จแล้วค่อยลบรูปเก่า ถ้าลบพลาด → log warn ไม่ fail request (เป็นขยะที่ phase 2 จะเก็บ)

### Validation

1. **Zod**: `name` (trim, 1–200), `price` (`z.coerce.number()` ≥ 0, ทศนิยมได้ไม่เกิน 2 ตำแหน่ง),
   `params.id` uuid, PATCH ต้องมีอย่างน้อย 1 field หรือรูป
2. **multer** (`core/http/parse-upload.ts`): `limits: { fileSize, files: 1, fields: 10 }`
   - `LIMIT_FILE_SIZE` → **413**
   - `LIMIT_UNEXPECTED_FILE` / `LIMIT_FILE_COUNT` (ผิด field หรือเกินจำนวน) → 422 `metadata.source = 'file'`
   - ตอนนี้ `errorHandler` จะเปลี่ยน `MulterError` เป็น 500 ต้องแปลงก่อน
3. **Magic bytes**: ต้องเป็น jpeg / png / webp เท่านั้น ไฟล์ 0 byte → 422
   ไม่มีรูปตอน POST → ตัดสินใจเอง (บังคับหรือ `imageKey = null`) แล้วจดไว้

### FE

ฟอร์ม `name`, `price`, `input type=file accept="image/jpeg,image/png,image/webp"` + preview ด้วย
`URL.createObjectURL` → `fetch('/products', { method: 'POST', body: new FormData(form) })`
(**ห้ามตั้ง `Content-Type` เอง** browser ต้องใส่ `boundary` ให้) → list products → ปุ่มลบ, ปุ่มเปลี่ยนรูป

### ข้อจำกัดที่ควรสังเกตด้วยตัวเอง (เป็นเหตุผลที่ต้องมี phase 2)

- กรอก field ผิดตัวเดียว ต้อง upload รูปใหม่ทั้งหมด
- preview หรือ progress แยกทีละรูปไม่ได้ และหลายรูปทำให้ request ใหญ่มาก
- ไฟล์ค้างยังเกิดได้ (เขียนไฟล์แล้ว process ตายก่อน insert, ลบรูปเก่าไม่สำเร็จ) และไม่มีอะไรตามเก็บ
- ถ้าไปใช้ S3 ทุก byte ต้องวิ่งผ่าน server เรา

### Test cases (Commit B)

`product.schema.test.ts` (Zod):

- `name`: ปกติ → ผ่าน (trim) และ ว่าง, มีแต่ช่องว่าง, ยาวเกิน 200, ไม่ส่ง → fail
- `price`: `"100"` → `100`, `"0"` → ผ่าน, `"19.99"` → ผ่าน, `"19.999"`, `"-1"`, `"abc"`, `""`, ไม่ส่ง → fail
- PATCH body: ว่างทั้งหมดและไม่มีรูป → fail, มี field เดียว → ผ่าน
- `byId.params`: uuid ถูก → ผ่าน และ `"abc"`, `""` → fail พร้อม message `ERRORS.invalidField(...)`

`file.image.test.ts` (ใช้ fixtures จริง):

- png, jpeg, webp → คืน `{ mime, ext }` ถูกต้อง
- gif → reject (allowlist ทำงาน), svg → reject, pdf → reject
- `fake.png` (ข้อความธรรมดาที่ตั้งชื่อเป็น .png) → reject
- buffer ว่าง → reject

`product.repository.sqlite.test.ts`: create → getById map ครบ (`Date`, `null`), getById ที่ไม่มี → `null`,
update ที่ไม่มี → `null`, remove ที่ไม่มี → `false`

`product.service.test.ts`:

- create พร้อมรูป → `imageKey` เป็น uuid + ext ที่ได้จาก magic bytes ไม่ใช่จากชื่อไฟล์
- create ไฟล์ไม่ใช่รูป → `BusinessRuleError` และ**ไม่มีไฟล์ถูกเขียน ไม่มีแถวใน DB**
- create แล้ว DB พัง → ไฟล์ที่เพิ่งเขียนถูกลบ
- update พร้อมรูปใหม่ → key ใหม่ และรูปเก่าถูกลบ
- update แต่ไม่ส่งรูป → รูปเดิมยังอยู่
- update แล้วลบรูปเก่าพลาด → request ยังสำเร็จ
- remove → แถวหายก่อน แล้วไฟล์หาย และ id ที่ไม่มี → `NotFoundError`

`product.controller.test.ts` (supertest + `buildApp`):

- POST ครบ → 201 + shape ถูก และ `imageUrl` ใช้ได้
- POST ไม่มีรูป → ตามที่ตัดสินใจไว้
- POST ชื่อ field ผิด / 2 ไฟล์ → 422
- POST เกิน `UPLOAD_MAX_SIZE_MB` → 413
- POST `fake.png` + `Content-Type: image/png` → 422 (ไม่เชื่อ header)
- POST ชื่อไฟล์ `../../etc/passwd.png` → 201 และ key ไม่มี `..`
- POST `price=abc` → 422 และ**ไม่มีไฟล์ค้างใน `UPLOAD_DIR`**
- GET / PATCH / DELETE id ผิด format → 422 และ id ที่ไม่มี → 404

`product.e2e.test.ts`: create → GET → GET `imageUrl` ได้ bytes เดิม → PATCH รูปใหม่ → รูปเก่า 404 → DELETE → 404

---

## Phase 2: Upload สองจังหวะ (pending → attached) + cleanup

**เป้าหมาย:** ตอบคำถามหลักของ lab: "ถ้า user ไม่ submit จะรู้ได้ยังไงว่าไฟล์ไหนควรลบ"
โดยทำ **แกลเลอรีของ product** ด้วยวิธีนี้ (รูปปกยังเป็นแบบ phase 1 ไว้เทียบกัน)

### Feature `file`

```ts
type FileStatus = 'pending' | 'attached' // phase 4 เพิ่ม 'uploading'
type StoredFile = {
  id: string
  storageKey: string // 'files/<uuid>.webp'
  originalName: string // แสดงผลเท่านั้น
  mime: 'image/jpeg' | 'image/png' | 'image/webp' // จาก magic bytes
  size: number
  status: FileStatus
  createdAt: Date
  attachedAt: Date | null
}
```

ตาราง `files` + index `(status, created_at)` สำหรับ cleanup และตาราง `product_images(product_id, file_id, position)`
(ไม่เอา `product_id` ไปใส่ใน `files` เพื่อให้ file ไม่ต้องรู้จัก product)

| Method | Path                   | ทำอะไร                                                                      |
| ------ | ---------------------- | --------------------------------------------------------------------------- |
| POST   | `/files`               | field `file` 1 ไฟล์ → 201 `StoredFile + url` สถานะ `pending`                 |
| GET    | `/files/:id`           | metadata + url                                                              |
| DELETE | `/files/:id`           | ลบได้เฉพาะ `pending` (เป็น `attached` → 409)                                  |
| PUT    | `/products/:id/images` | `{ fileIds }` ตั้งแกลเลอรีใหม่ทั้งชุด: ตัวใหม่ → attach, ตัวที่หายไป → ลบ (transaction) |
| GET    | `/files/stats`         | จำนวนและขนาดรวมแยกตาม status (ไว้ดูว่า cleanup ทำงานจริง)                       |

`fileService` ที่ product ใช้: `attach(ids)`, `removeAttached(ids)`, `getMany(ids)`

### กฎใน `attach`

- ทุก id ต้องมีอยู่ ถ้าไม่ครบ → `NotFoundError` พร้อม `metadata.missing`
- ทุกไฟล์ต้องเป็น `pending` ถ้า `attached` อยู่แล้ว (ของ product อื่น) → `ConflictError`
- ถ้าตัวใดตัวหนึ่งไม่ผ่าน ต้องไม่มีไฟล์ไหนเปลี่ยนสถานะเลย (all-or-nothing)
- กันกด submit ซ้ำพร้อมกัน: `UPDATE files SET status='attached' WHERE id=? AND status='pending'` แล้วเช็ค `changes`

### Cleanup job (`file.cleanup.ts`)

- ทุก `CLEANUP_INTERVAL_MINUTES` ให้หา `pending` ที่ `created_at < now - PENDING_TTL_MINUTES`
  ลบแถวก่อน แล้วลบไฟล์ (หลักการข้อ 6)
- **Reconcile:** list key ใน storage แล้วเทียบกับ DB key ที่ไม่มีแถวและอายุเกิน TTL → ลบ
  ข้อนี้เก็บขยะจาก phase 1 ได้ด้วย
- รับ `now` เป็นพารามิเตอร์ (`runCleanup({ now })`) จะได้ test โดยไม่ต้องรอเวลาจริง
- `clearInterval` ใน `onShutdown`, ห้าม start ตอน `NODE_ENV=test`
- log จำนวนที่ลบ (`logger.info('Cleanup removed pending files', { count })`)

> คำถามให้คิด: ถ้ามี server 2 instance ทั้งคู่จะรัน job ซ้ำกัน ระบบยังถูกไหม (ควรถูก เพราะการลบซ้ำ
> ต้อง idempotent) ระบบจริงจะใช้ lock หรือ queue หรือ S3 lifecycle rule แทน

### FE

เลือกหลายรูป → upload ทีละรูปพร้อม progress (`XMLHttpRequest.upload.onprogress`) → ได้ `fileId`
→ ลบได้ก่อน submit → submit `{ fileIds }` ให้ลองปิดหน้ากลางทาง แล้วดู `/files/stats` ตอน job ทำงาน

### Test cases (Commit B)

`file.schema.test.ts` / `product.schema.test.ts` (Zod):

- `byId.params`: uuid ถูก/ผิด
- `fileIds`: `[]` → ผ่าน (ล้างแกลเลอรี), เกิน `UPLOAD_MAX_FILES` → fail, มีตัวที่ไม่ใช่ uuid → fail,
  ซ้ำกัน → fail (`refine` unique), ไม่ใช่ array หรือไม่ส่งมา → fail
- field แปลกปลอม → ตัดทิ้ง (default ของ `z.object`) ให้เขียน test ยืนยันพฤติกรรมนี้

`file.repository.sqlite.test.ts`: map ครบ, `null`/`false` ตาม port, attach แบบมีเงื่อนไข `status='pending'`

`file.service.test.ts` (memory repo + memory storage):

- upload ถูก → `pending`, key ใช้ ext จาก magic bytes
- upload ไม่ใช่รูป → `BusinessRuleError` และไม่มีอะไรถูกเขียน
- storage put พัง → ไม่มีแถวค้าง, repo create พัง → ไฟล์ถูกลบ (compensate)
- remove pending → หายทั้งคู่, remove attached → `ConflictError`, id ไม่มี → `NotFoundError`
- attach ทุกตัว pending → `attached` + `attachedAt`
- attach มี id ที่ไม่มี หรือมีตัวที่ attached แล้ว → error และ**ไม่มีตัวไหนเปลี่ยนสถานะ**
- removeAttached แล้ว storage ลบพลาด → แถวยังถูกลบ ไม่ throw (log warn)

`file.cleanup.test.ts`:

- pending เกิน TTL → ลบ, ยังไม่ถึง → เก็บ, attached อายุเท่าไรก็เก็บ
- ขอบพอดี TTL ให้ตัดสินใจแล้วเขียน test ยืนยัน
- reconcile: key ที่ไม่มีใน DB และเกิน TTL → ลบ ส่วนที่ยังไม่เกิน → เก็บ (กันลบไฟล์ที่กำลัง upload อยู่)
- รันซ้ำ 2 ครั้ง → ไม่ error (idempotent)

`product.service.test.ts` (เพิ่ม): set images → ตัวใหม่ attached ตาม `position`, ตัวที่ถูกเอาออก → ลบ,
attach พัง → แกลเลอรีเดิมไม่เปลี่ยน, ลบ product → รูปแกลเลอรีหายด้วย

controller: 201 / 404 (fileId ไม่มี) / 409 (attached แล้ว) / 422 (schema)

e2e: upload 2 รูป → ลบ 1 → set images → GET product → DELETE product → GET file 404

---

## Phase 3: Storage port + S3 adapter (RustFS)

**เป้าหมาย:** เปลี่ยน storage โดยแก้แค่ adapter กับ env ส่วน service และ test เดิมต้องไม่ต้องแก้

### งาน

- แยก `file.storage.ts` (port) ออกมาก่อน แล้วย้ายโค้ด disk เดิมไปที่ `file.storage.local.ts`
  (ทั้ง phase 1 และ 2 ต้องใช้ port นี้)
- `file.storage.s3.ts`: `PutObject`, `DeleteObject`, `ListObjectsV2` (ใช้กับ reconcile), `getUrl`
  - bucket แบบ public-read สำหรับ `files/*` และ `products/*` (ง่าย) **หรือ** presigned GET อายุสั้น (ปลอดภัยกว่า)
    ให้ทำแบบแรกก่อน แล้วจดข้อดีข้อเสียไว้
  - `DeleteObject` ของ S3 ไม่ error ถ้าไม่มี key ถ้า port ต้องคืน `false` ต้อง `HeadObject` ก่อน
    หรือเปลี่ยนสัญญาของ port ให้ตัดสินใจแล้วจด
- `index.ts` เลือก adapter จาก `env.STORAGE_DRIVER` (เป็น composition root ที่เดียวที่รู้)
- startup check: bucket ไม่มีหรือ credentials ผิด → log error ชัดๆ แล้ว exit
- helmet CSP `img-src` เพิ่ม `S3_PUBLIC_ENDPOINT`
- ช่วง dev ใช้ `S3_ENDPOINT=http://localhost:9000` (api รันบนเครื่อง) ส่วน compose ของ api ทำใน "ขั้นสุดท้าย"

### Test cases (Commit B)

- `file.storage.s3.test.ts`: รันกับ RustFS จริงเท่านั้น (`describe.skipIf(!process.env.S3_TEST_ENDPOINT)`)
  ให้ CI skip และแยก script `npm run test:s3`
  - put → get bytes ตรง และ `ContentType` ถูก, remove → head 404, list ได้ key (ใช้ prefix ต่อ test)
- **contract test:** test ชุดเดียว (`storageContract(createAdapter)`) รันกับ memory, local, s3
  เพื่อยืนยันว่าทุก adapter ทำตามสัญญาเดียวกัน
- `env.test.ts`: `STORAGE_DRIVER` ค่าอื่น → fail, `s3` แต่ไม่มี key → fail, `local` ไม่มี key → ผ่าน,
  `S3_ENDPOINT` ไม่ใช่ URL → fail, `S3_FORCE_PATH_STYLE` `"true"/"false"` → boolean และ `"yes?"` → fail

---

## Phase 4: Presigned URL (browser → storage ตรง)

**เป้าหมาย:** ให้ server ไม่ต้องแบกไฟล์ และเข้าใจ trade-off ว่าเสียโอกาส validate ก่อนเก็บ

### Flow

1. `POST /files/presign` `{ filename, mime, size }` → Zod → แถว `status = 'uploading'` key `tmp/<uuid>`
   → คืน `{ fileId, uploadUrl, headers }` อายุ 5 นาที
2. Browser `PUT uploadUrl` ตรงไป storage
3. `POST /files/:id/confirm` → `HeadObject` (ขนาดจริง ≤ limit) → `GetObject` แบบ `Range: bytes=0-4100`
   ตรวจ magic bytes → ผ่านก็ copy `tmp/` → `files/<uuid>.<ext>`, ลบ `tmp/`, ตั้ง `pending`
   ไม่ผ่านก็ลบ object และแถว → 422
4. จากนั้นเหมือน phase 2 (attach)

### งาน

- migration: เพิ่มค่า `uploading`
- lifecycle rule: expire `tmp/` หลัง 1 วัน (ตรวจว่า RustFS รองรับไหม ถ้าไม่ จด แล้วพึ่ง cleanup job)
  และ cleanup ลบแถว `uploading` ที่เกิน TTL
- port เพิ่ม `presignPut`, `head`, `readHead(bytes)`, `move` ส่วน local adapter ให้ตัดสินใจว่าจะทำยังไงแล้วจด
- bucket CORS อนุญาต `PUT` จาก origin ของ FE และ helmet CSP `connect-src` เพิ่ม `S3_PUBLIC_ENDPOINT`
- presign ด้วย `S3_PUBLIC_ENDPOINT`

> presigned PUT **บังคับขนาดไม่ได้** (client อัปโหลดเกินที่ประกาศได้) จึงต้องตรวจซ้ำตอน confirm
> ถ้าต้องการบังคับตั้งแต่ตอน upload ให้ใช้ presigned **POST** policy (`content-length-range`) ซึ่งเป็นหัวข้อเสริม

### Test cases (Commit B)

`file.schema.test.ts` (`presign.body`):

- `filename`: ปกติ → ผ่าน และ ว่าง, ยาวเกิน 255, มี `/` `\` หรือ null byte → fail
- `mime`: `image/jpeg|png|webp` → ผ่าน และ `image/gif`, `image/svg+xml`, `text/plain`, ไม่ส่ง → fail
- `size`: 1 → ผ่าน, เท่ากับ max → ผ่าน, max+1 → fail, 0 / ติดลบ / ทศนิยม / string → fail
- `confirm.params`: uuid ถูก/ผิด

`file.service.test.ts`:

- presign → `uploading` และ key อยู่ใต้ `tmp/`
- confirm ถูก → `pending`, ย้ายไป `files/`, `tmp/` หาย
- ขนาดจริงเกิน limit / เนื้อในไม่ใช่รูป → 422 และหายหมด
- ยังไม่ได้ upload (head ไม่เจอ) → 422 และยัง `uploading` (confirm ใหม่ได้)
- confirm ซ้ำตัวที่เป็น `pending` แล้ว → `ConflictError` และ attach ตัวที่ยัง `uploading` → `ConflictError`
- cleanup: `uploading` ที่เกิน TTL → ลบ

e2e (`test:s3` เท่านั้น): presign → PUT ด้วย fetch → confirm → set images → GET url ได้รูป

---

## Phase 5: (เสริม) Hardening

- `sharp`: re-encode เป็น webp + ลบ EXIF/GPS (privacy) และทำลาย polyglot file
- thumbnail 320px เก็บ key คู่กัน และลบให้ครบทุกขนาดตอน remove
- จำกัด `width × height` กัน decompression bomb (`limitInputPixels`)
- rate limit ของ `/files` ที่เข้มกว่าส่วนอื่น
- header ตอนเสิร์ฟ: `Content-Type` จาก DB, `X-Content-Type-Options: nosniff`, `Cache-Control: immutable`
  (ทำได้เพราะ key เป็น uuid ไม่ซ้ำ)
- (ถ้าเพิ่ม auth) `owner_id` ใน `files` และเช็คเจ้าของทุกครั้งที่ attach/delete
  ตอนนี้ไม่มี auth ใครรู้ uuid ก็ลบ pending ของคนอื่นได้ เป็นข้อจำกัดที่ยอมรับไว้

---

## ขั้นสุดท้าย: รันทั้งระบบใน Docker

ทำหลังจาก phase ที่ต้องการเสร็จและทดสอบด้วย `npm run dev` แล้ว ระหว่าง dev ให้รันแค่ `docker compose up -d rustfs`

**endpoint ขึ้นกับว่า api รันที่ไหน**

| api รันที่                  | rustfs รันที่                 | `S3_ENDPOINT`           |
| ------------------------ | -------------------------- | ----------------------- |
| เครื่องเรา (`npm run dev`) | Docker                     | `http://localhost:9000` |
| Docker                   | Docker (compose ไฟล์เดียวกัน) | `http://rustfs:9000`    |

- **ไม่ต้องประกาศ `networks:`** compose สร้าง network `default` ให้ทุก service ในไฟล์อยู่แล้ว และใช้ชื่อ service
  เป็น hostname ให้ประกาศเองเฉพาะตอนต้องการแยกกลุ่ม หรือต่อกับ compose project อื่น
- `localhost` ใน container หมายถึงตัว container เอง ค่า `http://localhost:9000` จาก `.env` จึงใช้ใน container ไม่ได้
  ต้อง override ใน `environment:` ของ api (ค่าใน `environment:` ชนะ `env_file:` เหมือนกับ `LOG_FILE`)

**งาน**

- [ ] api: `depends_on: rustfs` (หรือ `rustfs-init` ถ้ามี bucket init) + `S3_ENDPOINT: 'http://rustfs:9000'`
- [ ] api: ส่ง credential คู่เดียวกับที่ rustfs ใช้ ค่า default ใน compose กับใน `env.ts` ต้องตรงกัน
      ไม่อย่างนั้นถ้ารันโดยไม่มี `.env` สองฝั่งจะได้คนละค่า
- [ ] `S3_PUBLIC_ENDPOINT` ยังเป็น `http://localhost:9000` เพราะ URL ของรูปและ presigned URL ถูกส่งให้ browser
      ซึ่งอยู่นอก network ของ Docker จึง resolve `rustfs` ไม่ได้ (เหตุผลที่ต้องแยกสองค่าตั้งแต่ phase 3)
- [ ] rustfs healthcheck แล้วให้ api ใช้ `depends_on: { rustfs: { condition: service_healthy } }`
- [ ] bucket init: `rustfs-init` ใช้ `amazon/aws-cli` + `--endpoint-url http://rustfs:9000`
      ต้องรันซ้ำได้ไม่พัง (`head-bucket` ก่อน `create-bucket`)
- [ ] DB (`DB_PATH`) และ `UPLOAD_DIR` ของ api ต้องอยู่ใน named volume ไม่อย่างนั้นหายทุกครั้งที่ container ถูกสร้างใหม่
      และต้องเป็นโฟลเดอร์ที่ user `node` เขียนได้
- [ ] `Dockerfile`: `ENV NODE_ENV=development` ส่ง `stack` กลับไปใน error response (`AGENTS.md` §4)
      ถ้าจะใช้ image จริงให้เปลี่ยนเป็น `production`

**ตรวจผล:** `docker compose up -d --build` แล้ว upload ผ่าน FE ได้ เปิดรูปใน browser ได้ และเห็นไฟล์ใน console
`http://localhost:9001` จากนั้นรัน `docker compose down` แล้ว `up` ใหม่ ข้อมูลต้องยังอยู่ครบ

---

## ข้อเสนอเสริม (ทำแทรกได้ทุก phase)

### Diagram ของแต่ละ flow

วาด sequence diagram (mermaid) ในบันทึกของ phase ก่อนเขียนโค้ด ถ้าวาดไม่ได้ แปลว่ายังไม่เข้าใจ flow

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as API
  participant D as DB
  participant S as Storage
  B->>A: POST /files (รูป)
  A->>A: ตรวจขนาด + magic bytes
  A->>S: put files/<uuid>.png
  A->>D: insert status=pending
  A-->>B: 201 { fileId }
  B->>A: PUT /products/:id/images { fileIds }
  A->>D: BEGIN, files → attached, insert product_images, COMMIT
  A-->>B: 200
  Note over A,S: ไม่ submit → cleanup job ลบ pending ที่เกิน TTL
```

### แบบฝึกหัด "ทำลายระบบ" (ท้าย phase 1 / 2 / 3 / 4)

ลองทำแล้วจดผล ถ้าผลไม่ตรงกับที่คาด แปลว่าเจอ bug หรือเจอสิ่งที่ยังไม่เข้าใจ

- (phase 1) ส่ง `price=abc` พร้อมรูป แล้วเปิด `uploads/` ดูว่ามีไฟล์ค้างไหม
- kill server ระหว่าง upload ไฟล์ใหญ่ แล้วดูว่า reconcile เก็บได้ไหม
- `docker compose stop storage` แล้ว upload: API ต้องตอบ 5xx ที่อ่านรู้เรื่อง และต้องไม่มีแถวค้างใน DB
- กด submit แกลเลอรีเดียวกัน 2 ครั้งพร้อมกัน: ห้ามมีรูปเดียวกันอยู่ใน 2 product
- ลบไฟล์ใน storage ด้วยมือ (ผ่าน console) แล้ว GET product: FE ต้องไม่พังทั้งหน้า
- ตั้ง `PENDING_TTL_MINUTES=1` แล้ว upload ทิ้งไว้ไม่ submit เพื่อดู job ทำงาน

### Git tag ต่อ phase

หลัง commit B ของแต่ละ phase ให้ tag `phase-N` วันหลังจะ `git diff phase-2 phase-3` ดูได้ว่าการเปลี่ยน storage
แตะไฟล์อะไรบ้าง (ควรมีแค่ adapter, env, `index.ts`) ถ้า service โดนแก้ด้วย แสดงว่า port ยังออกแบบไม่ดี

### บันทึกแนวคิด

ในบันทึกหลังจบ phase ให้ตอบ 1 คำถามด้วยคำของตัวเอง เช่น "ทำไมลบ DB ก่อนแล้วค่อยลบไฟล์",
"ทำไม presigned PUT จำกัดขนาดไม่ได้" การอธิบายเองได้คือหลักฐานว่าเข้าใจจริง

## นอกขอบเขต (จงใจไม่ทำ)

- Framework FE (Angular/Next) ไม่ทำ เพราะจะซ่อนกลไกที่ lab อยากสอน
- Auth / ownership ไม่ทำ จนกว่าจะถึง phase 5
- ORM ไม่ใช้ ยังใช้ `node:sqlite` + SQL ตรงตาม starter
- Video, resumable/multipart upload (tus, S3 multipart) เป็นหัวข้อของ lab ถัดไป

## บันทึกหลังจบ phase

<!-- ทุก phase ให้เพิ่ม: วันที่, สิ่งที่ตัดสินใจต่างจาก roadmap, ปัญหาที่เจอ, คำถามค้าง -->
