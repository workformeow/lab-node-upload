# Roadmap: Lab ระบบ Upload รูป

Lab นี้เน้น **เรียนหลักการ** ไม่ได้เน้นความเร็ว ทุก phase ต้องตอบให้ได้ว่า "ทำไม" ไม่ใช่แค่ "ทำยังไง"

> **สำหรับ AI / session ใหม่:** อ่านไฟล์นี้ก่อนเริ่มงานทุกครั้ง ดู [สถานะ](#สถานะ) ว่าอยู่ phase ไหน
> แล้วทำตาม [workflow ต่อ phase](#workflow-ต่อ-phase) กฎของโค้ดยังเป็นไปตาม `AGENTS.md` ทุกข้อ
> ถ้า roadmap ขัดกับ `AGENTS.md` ให้ถามผู้ใช้ก่อน

## สถานะ

| Phase | เรื่อง                                           | Commit A (feat) | Commit B (test + docs) |
| ----- | ---------------------------------------------- | --------------- | ---------------------- |
| 0     | Setup: dependencies, env, DB แบบไฟล์, MinIO, FE | ☐               | ☐                      |
| 1     | Upload ผ่าน server + validation + local storage | ☐               | ☐                      |
| 2     | Lifecycle: pending → attached, ลบ, cleanup job | ☐               | ☐                      |
| 3     | S3 adapter (MinIO) + สลับ `STORAGE_DRIVER`      | ☐               | ☐                      |
| 4     | Presigned URL (browser → MinIO ตรง) + confirm  | ☐               | ☐                      |
| 5     | (เสริม) Hardening: re-encode, thumbnail, cache  | ☐               | ☐                      |

อัปเดตตารางนี้ (☐ → ☑) ใน commit เดียวกับงานของ phase นั้น

## Workflow ต่อ phase

1 phase = 1 session = 2 commits

1. **Commit A: `feat(...)`** เขียนจนทำงานได้และนิ่ง ทดสอบมือผ่าน FE (`public/`) หรือ `/docs`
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
   entity อื่น (เช่น post) อ้างถึงตอน submit ส่วน pending ที่ค้างเกิน TTL ให้ job ลบทิ้ง
3. **ไม่เชื่อ client** นามสกุล, `Content-Type`, `accept="image/*"` ปลอมได้หมด ต้องตรวจ magic bytes ที่ server
4. **ชื่อไฟล์ใน storage ต้องมาจาก server** (`<uuid>.<ext>`) ชื่อเดิมเก็บใน DB ไว้แสดงผลเท่านั้น
5. **Storage เป็น port/adapter** service ไม่รู้ว่าเป็น disk หรือ S3 เปลี่ยน storage แล้ว logic ไม่ต้องแก้
6. **ลำดับการลบ** ลบแถวใน DB ก่อน แล้วค่อยลบไฟล์ ถ้าลบไฟล์พลาดก็แค่เป็นขยะที่ reconcile job เก็บได้
   แต่ถ้าลบไฟล์ก่อนแล้ว DB พลาด จะได้แถวที่ชี้ไปไฟล์ที่ไม่มีอยู่ (ซึ่งแย่กว่า)

## โครงที่จะได้ตอนจบ

```
src/
  core/
    database/sqlite.ts            # DB_PATH จาก env + migrations
    http/parse-upload.ts          # multer (memoryStorage) + แปลง MulterError → AppError
    storage/                      # (ถ้าต้องใช้ข้าม feature) client S3 กลาง
  features/
    file/                         # route: /files
      file.entity.ts              # StoredFile, FileStatus
      file.repository.ts          # port: metadata ใน DB
      file.repository.sqlite.ts
      file.repository.memory.ts
      file.storage.ts             # port: put / remove / getUrl / (presign, head, move ใน phase 4)
      file.storage.local.ts       # adapter: disk (uploads/)
      file.storage.s3.ts          # adapter: MinIO / S3 / R2
      file.storage.memory.ts      # adapter สำหรับ test
      file.image.ts               # detectImage(buffer): ตรวจ magic bytes (ไม่มี Express)
      file.service.ts
      file.schema.ts
      file.controller.ts
      file.routes.ts
      file.const.ts               # FILE_MESSAGE, ALLOWED_IMAGE_TYPES
      file.cleanup.ts             # cleanup + reconcile job
      index.ts
    post/                         # route: /posts (entity ตัวอย่างที่ "ใช้" รูป)
public/
  index.html                      # หน้าเดียว ใช้ JS ธรรมดา ไม่มี framework
  app.js                          # ห้าม inline script (helmet CSP จะบล็อก)
  style.css
test/fixtures/images/             # รูปจิ๋วสำหรับ test (png, jpg, webp, gif, svg, fake.png)
```

ต้องแก้ตาม convention ด้วย:

- เพิ่ม role ใหม่ `*.storage.ts` / `*.storage.<driver>.ts` ลงในตาราง §2 ของ `AGENTS.md`
- `eslint.config.mjs`: entity, port, service ห้าม import `multer`, `@aws-sdk/*`, `node:fs` ส่วน controller ห้าม import storage SDK
- post feature ใช้ file ผ่าน `@/features/file` (export `fileService`) เท่านั้น ห้าม import ไส้ใน

---

## Phase 0: Setup (dependencies + infra)

**เป้าหมาย:** ลงของทั้งหมดใน phase นี้ เพื่อให้ phase ถัดไปเป็นงานโค้ดล้วน

### Dependencies

| Package                         | ใช้ใน phase | ทำไม                                                 |
| ------------------------------- | ---------- | ---------------------------------------------------- |
| `multer` + `@types/multer`      | 1          | parse `multipart/form-data` (`express.json` ทำไม่ได้)  |
| `file-type`                     | 1          | ตรวจ magic bytes จาก buffer (ESM-only เข้ากับโปรเจกต์)  |
| `@aws-sdk/client-s3`            | 3          | คุยกับ MinIO / S3 / R2 ด้วย API เดียวกัน                  |
| `@aws-sdk/s3-request-presigner` | 4          | ออก presigned URL                                    |
| `sharp`                         | 5 (เสริม)   | re-encode, ลบ EXIF, ทำ thumbnail ลงตอนถึง phase 5 ก็ได้ |

เช็คเวอร์ชันล่าสุดก่อนลง และเช็คว่าไม่ขัดกับ Node 26 / Express 5 (ดู `docs/UPDATING-DEPENDENCIES.md`)

### Env (เพิ่มใน `envSchema` + `.env.example` ตาม `AGENTS.md` §3)

| Var                               | Zod                                                                           | Default                 |
| --------------------------------- | ----------------------------------------------------------------------------- | ----------------------- |
| `DB_PATH`                         | `z.string()`                                                                  | `data/app.db`           |
| `STORAGE_DRIVER`                  | `z.enum(['local', 's3'])`                                                     | `local`                 |
| `UPLOAD_DIR`                      | `z.string()`                                                                  | `uploads`               |
| `UPLOAD_MAX_SIZE_MB`              | `z.coerce.number().int().positive().max(50)`                                  | `5`                     |
| `UPLOAD_MAX_FILES`                | `z.coerce.number().int().positive().max(20)`                                  | `5` (ต่อ post)           |
| `PENDING_TTL_MINUTES`             | `z.coerce.number().int().positive()`                                          | `60`                    |
| `CLEANUP_INTERVAL_MINUTES`        | `z.coerce.number().int().positive()`                                          | `10`                    |
| `S3_ENDPOINT`                     | `z.url()`                                                                     | `http://localhost:9000` |
| `S3_PUBLIC_ENDPOINT`              | `z.url()`                                                                     | `http://localhost:9000` |
| `S3_REGION`                       | `z.string()`                                                                  | `us-east-1`             |
| `S3_BUCKET`                       | `z.string().min(3)`                                                           | `uploads`               |
| `S3_ACCESS_KEY` / `S3_SECRET_KEY` | `z.string()` ไม่มี default ต้องบังคับมีเฉพาะตอน `STORAGE_DRIVER=s3` (`superRefine`) | —                       |
| `S3_FORCE_PATH_STYLE`             | `z.stringbool()`                                                              | `true` (MinIO ต้องใช้)    |

> ทำไมต้องมี `S3_PUBLIC_ENDPOINT` แยก: ใน docker, api คุยกับ `http://minio:9000` แต่ browser เห็นแค่
> `localhost:9000` ส่วน presigned URL ผูก host ไว้ใน signature จึงต้องเซ็นด้วย endpoint ที่ browser เข้าถึงได้

### งาน

- [ ] `core/database/sqlite.ts`: ใช้ `env.DB_PATH` แทน `:memory:` และสร้างโฟลเดอร์ `data/` ถ้ายังไม่มี
      (ถ้าข้อมูลไฟล์หายตอน restart ไฟล์ทุกไฟล์ใน storage จะกลายเป็น orphan ทันที)
- [ ] migration แบบง่าย: ตาราง `schema_migrations(version)` + array ของ SQL รันตามลำดับตอน start
      (`AGENTS.md` §1 บอกไว้แล้วว่า DB แบบ persistent ต้องมี migration) test ใช้ `:memory:` เหมือนเดิม
- [ ] `app.ts`: `express.static('public')` และเสิร์ฟ `UPLOAD_DIR` ที่ `/uploads` (สำหรับ local driver)
- [ ] helmet CSP: `img-src 'self' blob: data: <S3_PUBLIC_ENDPOINT>`, `connect-src 'self' <S3_PUBLIC_ENDPOINT>`
      (`blob:` ใช้ preview ก่อน upload, `connect-src` ใช้ PUT ไป MinIO ใน phase 4)
- [ ] `.gitignore` / `.dockerignore`: `uploads/`, `data/`
- [ ] `docker-compose.yml`: เพิ่ม service object storage + volume, ตัวช่วยสร้าง bucket (`mc mb --ignore-existing`)
      แล้วให้ api `depends_on` ด้วย
  - ⚠ **เช็คก่อนเลือก image:** ปลายปี 2025 MinIO community edition เข้าสู่ maintenance mode และเลิกแจก
    image/binary ใหม่ ให้ตรวจสถานะตอนลงมือ แล้วเลือกระหว่าง pin tag เก่าของ `minio/minio` หรือใช้ตัวอื่นที่รองรับ
    S3 API (เช่น RustFS, Garage, SeaweedFS) โค้ดไม่ต้องเปลี่ยนเพราะคุยผ่าน S3 API เหมือนกัน
    (นี่คือบทเรียนข้อ 5 ของจริง) บันทึกสิ่งที่เลือกไว้ในบันทึกท้ายไฟล์
- [ ] `public/index.html` + `app.js`: โครงหน้าเปล่า + เช็ค `/health` ได้

### Test cases (Commit B)

`env.test.ts` (เพิ่มจากของเดิม):

- default ทุกตัวถูกต้องเมื่อไม่ได้ตั้ง env
- `STORAGE_DRIVER` ค่าอื่นที่ไม่ใช่ `local|s3` → fail
- `UPLOAD_MAX_SIZE_MB`: `"0"`, `"-1"`, `"1.5"`, `"51"`, `"abc"` → fail และ `"10"` → `10`
- `S3_ENDPOINT` ที่ไม่ใช่ URL → fail
- `STORAGE_DRIVER=s3` แต่ไม่มี `S3_ACCESS_KEY` หรือ `S3_SECRET_KEY` → fail
- `STORAGE_DRIVER=local` แล้วไม่มี S3 key → ผ่าน
- `S3_FORCE_PATH_STYLE`: `"true"/"false"` → boolean, `"yes?"` → fail

migration:

- DB ว่าง รันครั้งแรกแล้วได้ตารางครบ
- รันซ้ำแล้วไม่ error และไม่รัน migration เดิมซ้ำ

---

## Phase 1: Upload ผ่าน server + validation + local storage

**เป้าหมาย:** browser → Express → disk ตรวจรูปจริงก่อนเก็บ และเก็บ metadata ลง DB

### สิ่งที่ต้องเข้าใจ

- `multipart/form-data` คืออะไร และทำไม `express.json()` อ่านไม่ได้
- multer `memoryStorage` กับ `diskStorage`: lab นี้ใช้ memory เพราะต้องได้ buffer มาตรวจ magic bytes
  ก่อนส่งให้ storage adapter (ซึ่งอาจเป็น S3) แลกกับการกิน RAM ซึ่งรับได้เพราะคุมด้วย `limits.fileSize`
- ทำไมไม่รับ SVG (เป็น XML ที่ฝัง `<script>` ได้ จึงเกิด XSS ได้เมื่อเปิดจาก origin เดียวกัน)

### Domain

```ts
type FileStatus = 'pending' | 'attached' // phase 4 เพิ่ม 'uploading'
type StoredFile = {
  id: string // uuid
  storageKey: string // 'files/<uuid>.webp' สร้างโดย server เท่านั้น
  originalName: string // แสดงผลเท่านั้น
  mime: 'image/jpeg' | 'image/png' | 'image/webp' // ค่าจาก magic bytes ไม่ใช่จาก client
  size: number
  status: FileStatus
  createdAt: Date
  attachedAt: Date | null
}
```

ตาราง `files`: เก็บ `status` + `created_at` และทำ index `(status, created_at)` ไว้ให้ cleanup job ใน phase 2

### API

| Method | Path         | ทำอะไร                                                                   |
| ------ | ------------ | ------------------------------------------------------------------------ |
| POST   | `/files`     | field `file` ได้ 1 ไฟล์ → `201 { data: StoredFile + url }` สถานะ `pending` |
| GET    | `/files/:id` | metadata + `url`                                                         |
| DELETE | `/files/:id` | ลบได้เฉพาะ `pending` (ถ้าเป็น `attached` → 409 ให้ไปลบผ่าน post แทน)          |

### Validation แบ่งเป็น 3 ชั้น

1. **Zod (`file.schema.ts`)**: `params.id` ต้องเป็น uuid และ body field อื่น (ถ้ามี) ตามปกติ
2. **multer (`core/http/parse-upload.ts`)**: `limits: { fileSize, files: 1, fields: 5 }` และแปลง error เป็น
   - `LIMIT_FILE_SIZE` → **413**
   - `LIMIT_UNEXPECTED_FILE` / `LIMIT_FILE_COUNT` (ผิด field หรือเกินจำนวน) → 422 `metadata.source = 'file'`
   - ไม่มีไฟล์มาเลย → 422
3. **Magic bytes (`file.image.ts`)**: `fileTypeFromBuffer` ต้องอยู่ใน `ALLOWED_IMAGE_TYPES`
   ไม่อย่างนั้น → `BusinessRuleError` (422) ไฟล์ขนาด 0 byte → 422

นามสกุลใน `storageKey` เอามาจากผลตรวจ magic bytes ไม่ใช่จากชื่อไฟล์เดิม

### FE

input `type=file accept="image/jpeg,image/png,image/webp"` → preview ด้วย `URL.createObjectURL`
→ `fetch('/files', { method: 'POST', body: formData })` → แสดงรูป + ปุ่มลบ และแสดง error message จาก API
ถ้าอยากเห็น progress ให้ลอง `XMLHttpRequest.upload.onprogress` (เพราะ fetch ยังไม่มี upload progress)

### Test cases (Commit B)

`file.schema.test.ts` (Zod):

- `byId.params`: uuid ถูกต้อง → ผ่าน และ `"abc"`, `""`, uuid ผิด format, ตัวเลข → fail พร้อม message `ERRORS.invalidField(...)`

`file.image.test.ts` (ใช้ fixtures จริง):

- png, jpeg, webp → คืน `{ mime, ext }` ถูกต้อง
- gif → reject (แสดงว่า allowlist ทำงาน)
- svg → reject
- `fake.png` (ข้อความธรรมดาที่ตั้งชื่อเป็น .png) → reject
- pdf → reject
- buffer ว่าง → reject

`file.storage.local.test.ts` (ใช้ temp dir จริง):

- `put` แล้วไฟล์อยู่ที่ path ที่ถูก และเนื้อหาตรงกัน
- `remove` ไฟล์ที่มีอยู่ → `true` และ remove ไฟล์ที่ไม่มี → `false` (ไม่ throw)
- key ที่พยายามออกนอก root (`../x`) → throw (กัน path traversal ที่ adapter อีกชั้น)

`file.repository.sqlite.test.ts`:

- create → getById ได้ entity ที่ map ครบ (`Date`, `null`)
- getById ที่ไม่มี → `null` และ remove ที่ไม่มี → `false`

`file.service.test.ts` (memory repo + memory storage):

- upload รูปถูกต้อง → status `pending`, `storageKey` ใช้ uuid + ext ที่ได้จาก magic bytes, `originalName` เก็บค่าเดิม
- upload ไฟล์ไม่ใช่รูป → `BusinessRuleError` และ **ไม่มีอะไรถูกเขียนลง storage หรือ repo**
- storage `put` ล้มเหลว → ไม่มีแถวค้างใน repo
- repo create ล้มเหลวหลัง put สำเร็จ → พยายามลบไฟล์ออกจาก storage (compensate)
- remove pending → หายทั้งจาก repo และ storage
- remove attached → `ConflictError`
- remove id ที่ไม่มี → `NotFoundError`

`file.controller.test.ts` (supertest + `buildApp`):

- POST png → 201 + body ตรง shape
- POST ไม่มีไฟล์ → 422
- POST ส่งชื่อ field ผิด → 422
- POST 2 ไฟล์ → 422
- POST เกิน `UPLOAD_MAX_SIZE_MB` → 413
- POST `fake.png` ที่ตั้ง `Content-Type: image/png` → 422 (ไม่เชื่อ header)
- POST ชื่อไฟล์ `../../etc/passwd.png` → 201 และ `storageKey` ไม่มี `..`
- GET / DELETE id ผิด format → 422 และ id ที่ไม่มี → 404

`file.e2e.test.ts`: upload → GET → GET `url` ได้ bytes เดิม → DELETE → GET 404

---

## Phase 2: Lifecycle (pending → attached) + cleanup

**เป้าหมาย:** ตอบคำถามหลักของ lab: "ถ้า user ไม่ submit จะรู้ได้ยังไงว่าไฟล์ไหนควรลบ"

### Feature `post` (entity ตัวอย่างที่ใช้รูป)

```ts
type Post = { id: string; title: string; files: StoredFile[]; createdAt: Date }
```

ตาราง `posts` + ตาราง `post_files(post_id, file_id, position)` (ไม่เอา `post_id` ไปใส่ใน `files`
เพื่อให้ file ไม่ต้องรู้จัก post)

| Method | Path         | ทำอะไร                                                        |
| ------ | ------------ | ------------------------------------------------------------- |
| POST   | `/posts`     | `{ title, fileIds }` → attach ทุกไฟล์ภายใน **transaction เดียว** |
| GET    | `/posts`     | list พร้อม url รูป                                              |
| GET    | `/posts/:id` |                                                               |
| DELETE | `/posts/:id` | ลบ post + แถว file (ใน transaction) แล้วค่อยลบไฟล์ใน storage     |

`fileService` ที่ post ใช้: `attach(ids)`, `removeAttached(ids)`, `getMany(ids)`

### กฎใน `attach`

- ทุก id ต้องมีอยู่ ถ้าไม่ครบ → `NotFoundError` พร้อม `metadata.missing`
- ทุกไฟล์ต้องเป็น `pending` ถ้าเป็น `attached` อยู่แล้ว → `ConflictError` (กันการใช้ไฟล์เดียวกับ 2 post)
- ถ้าตัวใดตัวหนึ่งไม่ผ่าน ต้องไม่มีไฟล์ไหนเปลี่ยนสถานะเลย (all-or-nothing)

### Cleanup job (`file.cleanup.ts`)

- ทุก `CLEANUP_INTERVAL_MINUTES` ให้หา `pending` ที่ `created_at < now - PENDING_TTL_MINUTES`
  แล้วลบแถวก่อน ตามด้วยไฟล์ (หลักการข้อ 6)
- **Reconcile:** list key ใน storage แล้วเทียบกับ DB key ที่ไม่มีแถวและอายุเกิน TTL → ลบ
  (ไว้เก็บกรณีลบไฟล์พลาดหรือ server ตายกลางทาง)
- รับ `now` เป็นพารามิเตอร์ (`runCleanup({ now })`) จะได้ test โดยไม่ต้องรอเวลาจริง
- start ใน `index.ts` / `main.ts`, `clearInterval` ใน `onShutdown`, ห้าม start ตอน `NODE_ENV=test`
- log จำนวนที่ลบ (`logger.info('Cleanup removed pending files', { count })`)

> คำถามให้คิด: ถ้ามี server 2 instance ทั้งคู่จะรัน job ซ้ำกัน ระบบยังถูกไหม (ควรถูก เพราะการลบ
> ซ้ำต้อง idempotent) ระบบจริงจะใช้ lock หรือ queue (BullMQ) หรือ S3 lifecycle rule แทน

### FE

เพิ่มฟอร์ม post: เลือกหลายรูป → upload ทีละรูปได้ `fileId` → กดลบได้ก่อน submit (เรียก `DELETE /files/:id`)
→ submit `{ title, fileIds }` → list posts ให้ลองปิดหน้ากลางทาง แล้วรอ job เก็บไฟล์ให้ดู

### Test cases (Commit B)

`post.schema.test.ts` (Zod):

- `title`: ปกติ → ผ่าน (trim ด้วย) และ ว่าง, มีแต่ช่องว่าง, ยาวเกิน max, ไม่ใช่ string, ไม่ส่งมา → fail
- `fileIds`: `[]` → ผ่าน (post ไม่มีรูปได้) หรือ fail ถ้าตัดสินใจว่าต้องมีอย่างน้อย 1 ให้เลือกแล้วจดไว้
- `fileIds`: เกิน `UPLOAD_MAX_FILES` → fail และมีตัวที่ไม่ใช่ uuid → fail
- `fileIds`: ซ้ำกัน → fail (`refine` unique)
- `fileIds`: ไม่ใช่ array หรือไม่ส่งมา → fail
- field แปลกปลอม → ตัดทิ้ง (default ของ `z.object`) ให้เขียน test ยืนยันพฤติกรรมนี้
- `byId.params`: uuid ถูก/ผิด

`file.service.test.ts` (เพิ่ม):

- attach pending ทุกตัว → `attached` และ `attachedAt` ถูกตั้ง
- attach มี id ที่ไม่มี → `NotFoundError` และ **ไม่มีตัวไหนเปลี่ยนสถานะ**
- attach มีตัวที่ attached แล้ว → `ConflictError` และไม่มีตัวไหนเปลี่ยน
- removeAttached → แถวหาย, ไฟล์หาย
- removeAttached แล้ว storage ลบพลาด → แถวยังถูกลบ และไม่ throw ออกไป (log warn แทน)

`file.cleanup.test.ts`:

- pending อายุเกิน TTL → ถูกลบ
- pending ยังไม่ถึง TTL → ไม่ถูกลบ
- attached อายุเท่าไรก็ไม่ถูกลบ
- ขอบพอดี TTL (`created_at == now - TTL`) ตัดสินใจแล้วเขียน test ยืนยัน
- reconcile: key ใน storage ที่ไม่มีใน DB และอายุเกิน TTL → ลบ ส่วนที่ยังไม่เกิน → เก็บไว้
  (กันลบไฟล์ที่กำลัง upload อยู่พอดี)
- รันซ้ำ 2 ครั้ง → ครั้งที่สองไม่ error (idempotent)

`post.service.test.ts`:

- create พร้อมรูป → ไฟล์กลายเป็น attached และ post คืน files ตามลำดับ `position`
- create แล้ว attach fail → ไม่มี post ถูกสร้าง
- remove → ไฟล์ของ post หายด้วย และ remove ที่ไม่มี → `NotFoundError`

`post.repository.sqlite.test.ts`: transaction rollback จริงเมื่อ attach fail

`post.controller.test.ts`: 201 / 404 (fileId ไม่มี) / 409 (attached แล้ว) / 422 (schema)

`post.e2e.test.ts`: upload 2 รูป → ลบ 1 → create post ด้วยรูปที่เหลือ → GET → DELETE post → GET file 404

---

## Phase 3: S3 adapter (MinIO)

**เป้าหมาย:** เปลี่ยน storage โดยแก้แค่ adapter กับ env, service และ test เดิมต้องไม่ต้องแก้

### งาน

- `file.storage.s3.ts`: `PutObject`, `DeleteObject`, `ListObjectsV2` (ใช้กับ reconcile), `getUrl`
  - bucket แบบ public-read สำหรับ `files/*` (ง่าย) **หรือ** `getUrl` คืน presigned GET อายุสั้น (ปลอดภัยกว่า)
    ให้ทำแบบแรกก่อน แล้วจดข้อดีข้อเสียไว้
  - `DeleteObject` ของ S3 ไม่ error ถ้าไม่มี key อยู่ ดังนั้นถ้าต้องการให้ `remove` คืน `false` ต้อง
    `HeadObject` ก่อน หรือยอมเปลี่ยนสัญญาของ port ให้ตัดสินใจแล้วจด
- `index.ts` เลือก adapter จาก `env.STORAGE_DRIVER` (เป็น composition root ที่เดียวที่รู้)
- startup check: ถ้า bucket ไม่มีหรือ credentials ผิด → log error ชัดๆ แล้ว exit
- `docker compose up` แล้ว api ใช้ `STORAGE_DRIVER=s3` กับ `S3_ENDPOINT=http://<service>:9000`

### Test cases (Commit B)

- `file.storage.s3.test.ts`: รันกับ object storage จริงใน docker เท่านั้น (`describe.skipIf(!process.env.S3_TEST_ENDPOINT)`)
  ให้ CI ปกติ skip และแยก script `npm run test:s3` ไว้
  - put → get bytes ตรง, `ContentType` ถูกต้อง
  - remove → head 404
  - list ได้ key ที่ put ไว้ (ใช้ prefix ต่อ test เพื่อไม่ชนกัน)
- **contract test:** เขียนชุด test เดียว (`storageContract(createAdapter)`) แล้วรันกับ memory, local, s3
  เพื่อยืนยันว่าทุก adapter ทำตามสัญญาเดียวกัน (บทเรียนสำคัญของ port/adapter)
- `env.test.ts`: `STORAGE_DRIVER=s3` กับชุด env ที่ครบ → ผ่าน

---

## Phase 4: Presigned URL (browser → MinIO ตรง)

**เป้าหมาย:** ให้ server ไม่ต้องแบกไฟล์ เข้าใจ trade-off ว่าเสียโอกาส validate ก่อนเก็บ

### Flow

1. `POST /files/presign` `{ filename, mime, size }` → server ตรวจ (Zod) → สร้างแถว `status = 'uploading'`
   key `tmp/<uuid>` → คืน `{ fileId, uploadUrl, headers }` อายุ 5 นาที
2. Browser `PUT uploadUrl` ตรงไป MinIO
3. `POST /files/:id/confirm` → server `HeadObject` (ขนาดจริง ≤ limit) → `GetObject` แบบ `Range: bytes=0-4100`
   ไปตรวจ magic bytes → ผ่านก็ copy `tmp/` → `files/<uuid>.<ext>`, ลบ `tmp/` แล้วตั้ง `status = 'pending'`
   ไม่ผ่านก็ลบ object และแถว → 422
4. จากนั้นเหมือน phase 2 (attach ตอน create post)

### งาน

- migration: เพิ่มค่า `uploading` ใน status
- S3 lifecycle rule: expire `tmp/` หลัง 1 วัน (กันกรณี server ไม่ได้ลบเอง) และ cleanup job ลบแถว `uploading` ที่เกิน TTL
- port เพิ่ม `presignPut`, `head`, `readHead(bytes)`, `move` ส่วน local adapter ให้ throw "not supported"
  หรือทำ endpoint จำลอง ให้ตัดสินใจแล้วจด
- MinIO CORS ต้องอนุญาต `PUT` จาก origin ของ FE
- presign ด้วย `S3_PUBLIC_ENDPOINT` (ดู phase 0)

> สิ่งที่ต้องเข้าใจ: presigned PUT **บังคับขนาดไม่ได้** (client อัปโหลดเกินที่ประกาศได้) จึงต้องตรวจซ้ำตอน confirm
> ถ้าต้องการบังคับตั้งแต่ตอน upload ให้ใช้ presigned **POST** policy (`content-length-range`) ซึ่งเป็นหัวข้อเสริม

### Test cases (Commit B)

`file.schema.test.ts` (เพิ่ม `presign.body`):

- `filename`: ปกติ → ผ่าน และ ว่าง, ยาวเกิน 255, มี `/` หรือ `\` หรือ null byte → fail
- `mime`: `image/jpeg|png|webp` → ผ่าน และ `image/gif`, `image/svg+xml`, `text/plain`, ไม่ส่ง → fail
- `size`: 1 → ผ่าน, เท่ากับ max พอดี → ผ่าน, max+1 → fail, 0 / ติดลบ / ทศนิยม / string → fail
- `confirm.params`: uuid ถูก/ผิด

`file.service.test.ts` (เพิ่ม):

- presign → แถว `uploading` และ key อยู่ใต้ `tmp/`
- confirm ไฟล์ถูก → `pending`, key ย้ายไป `files/`, `tmp/` หาย
- confirm ขนาดจริงเกิน limit (ทั้งที่ presign บอกว่าเล็ก) → 422 และ object + แถวหายหมด
- confirm เนื้อในไม่ใช่รูป → 422 และหายหมด
- confirm โดยที่ยังไม่ได้ upload (head ไม่เจอ) → 422 และสถานะยัง `uploading` (upload แล้ว confirm ใหม่ได้)
- confirm ซ้ำตัวที่เป็น `pending` แล้ว → `ConflictError`
- attach ไฟล์ที่ยัง `uploading` → `ConflictError`
- cleanup: `uploading` ที่เกิน TTL → ลบ

e2e (`test:s3` เท่านั้น): presign → PUT ด้วย fetch → confirm → create post → GET url ได้รูป

---

## Phase 5: (เสริม) Hardening

เลือกทำตามความสนใจ แต่ละข้อแยก commit ได้

- `sharp`: re-encode เป็น webp + ลบ EXIF/GPS (เรื่อง privacy) และทำลาย polyglot file
- thumbnail ขนาด 320px เก็บ key คู่กัน และลบให้ครบทุกขนาดตอน remove
- จำกัดขนาดภาพ (`width × height`) กัน decompression bomb (`sharp` ใช้ `limitInputPixels`)
- rate limit เฉพาะ `/files` ที่เข้มกว่าส่วนอื่น
- header ตอนเสิร์ฟ: `Content-Type` จาก DB, `X-Content-Type-Options: nosniff`, `Cache-Control: immutable`
  (ทำได้เพราะ key เป็น uuid ไม่ซ้ำ)
- (ถ้าเพิ่ม auth) `owner_id` ใน `files` และเช็คเจ้าของทุกครั้งที่ attach/delete
  ตอนนี้ lab ไม่มี auth จึงใครก็ลบ pending ของคนอื่นได้ถ้ารู้ uuid ซึ่งเป็นข้อจำกัดที่ยอมรับไว้

---

## ข้อเสนอเสริม (ทำแทรกได้ทุก phase)

### Diagram ของแต่ละ flow

วาด sequence diagram (mermaid) ใน PR หรือบันทึกของ phase นั้นก่อนเขียนโค้ด ถ้าวาดไม่ได้ แปลว่ายังไม่เข้าใจ flow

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
  B->>A: POST /posts { title, fileIds }
  A->>D: BEGIN, insert post, files → attached, COMMIT
  A-->>B: 201
  Note over A,S: ไม่ submit → cleanup job ลบ pending ที่เกิน TTL
```

### `GET /files/stats` (เพิ่มใน phase 2)

คืนจำนวนไฟล์และขนาดรวมแยกตาม status เปิดดูก่อนและหลัง cleanup job ทำงาน จะเห็นกับตาว่าไฟล์ขยะถูกเก็บจริง
และเป็นตัวอย่างเล็กๆ ของ observability (ระบบจริงจะส่งค่าเหล่านี้ไป metrics)

### แบบฝึกหัด "ทำลายระบบ" (ท้าย phase 2 / 3 / 4)

ลองทำแล้วจดผลลงบันทึก ถ้าผลไม่ตรงกับที่คาด แปลว่าเจอ bug หรือเจอสิ่งที่ยังไม่เข้าใจ

- kill server ระหว่าง upload ไฟล์ใหญ่ (ลองครั้งที่ไฟล์เข้า storage แล้วแต่ยังไม่ insert DB) แล้วดูว่า reconcile เก็บได้ไหม
- `docker compose stop` ตัว storage แล้ว upload: API ต้องตอบ 5xx ที่อ่านรู้เรื่อง และต้องไม่มีแถวค้างใน DB
- submit post เดียวกัน 2 ครั้งพร้อมกัน (double click): ต้องได้ 201 หนึ่งครั้งกับ 409 หนึ่งครั้ง
  ห้ามได้ post 2 อันที่ใช้รูปเดียวกัน (ถ้าพังให้แก้ด้วย `UPDATE ... WHERE status = 'pending'` แล้วเช็ค `changes`)
- ลบไฟล์ใน storage ด้วยมือ แล้ว GET post: FE ต้องไม่พังทั้งหน้า (แสดง placeholder แทน)
- ตั้ง `PENDING_TTL_MINUTES=1` แล้ว upload ทิ้งไว้ไม่ submit เพื่อดู job ทำงาน

### Git tag ต่อ phase

หลัง commit B ของแต่ละ phase ให้ tag `phase-N` วันหลังจะ `git diff phase-2 phase-3` ดูได้ชัดๆ
ว่าการเปลี่ยน storage แตะไฟล์อะไรบ้าง (ควรมีแค่ adapter, env, `index.ts`) ถ้า service โดนแก้ด้วย
แสดงว่า port ยังออกแบบไม่ดี

### บันทึกแนวคิด

ในบันทึกหลังจบ phase ให้ตอบ 1 คำถามด้วยคำของตัวเอง เช่น
"ทำไมลบ DB ก่อนแล้วค่อยลบไฟล์", "ทำไม presigned PUT จำกัดขนาดไม่ได้"
การอธิบายเองได้คือหลักฐานว่าเข้าใจจริง ไม่ใช่แค่ให้ AI เขียนให้

## นอกขอบเขต (จงใจไม่ทำ)

- Framework FE (Angular/Next) ไม่ทำ เพราะจะซ่อนกลไกที่ lab อยากสอน
- Auth / ownership ไม่ทำ จนกว่าจะถึง phase 5 (ดูข้อจำกัดด้านบน)
- ORM ไม่ใช้ ยังใช้ `node:sqlite` + SQL ตรงตาม starter
- Video, resumable/multipart upload (tus, S3 multipart) เป็นหัวข้อของ lab ถัดไป

## บันทึกหลังจบ phase

<!-- ทุก phase ให้เพิ่ม: วันที่, สิ่งที่ตัดสินใจต่างจาก roadmap, ปัญหาที่เจอ, คำถามค้าง -->
