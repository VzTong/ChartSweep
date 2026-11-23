# PLAN-CODE · Hải Đồ Dò Mìn (web)

*Tài liệu kỹ thuật v0.1 · 09/11/2026 · tên game là tên tạm, xem mục 13*

## 1. Tóm tắt quyết định

| Hạng mục | Chọn | Lý do |
| --- | --- | --- |
| Nền tảng | Web trước, app sau | Theo yêu cầu; sau này bọc PWA hoặc Capacitor |
| FE | Vite + React + TypeScript | Build nhanh, ra file tĩnh, dễ học |
| Globe 3D | Three.js tự dựng (không dùng three-globe) | Cần toàn quyền style hải đồ cổ và cắm cờ 3D |
| Dữ liệu bản đồ | Natural Earth (public domain) + lớp Hoàng Sa/Trường Sa do mình tự vẽ | Không vướng bản quyền, được phép tuỳ biến biên giới |
| Lưu tiến trình | localStorage, không login | Theo yêu cầu v1 |
| Hosting FE | Cloudflare Pages | Băng thông file tĩnh không giới hạn, không cold start |
| Backend | Không bắt buộc ở v1. Có module tuỳ chọn (FastAPI trên Render) để bạn học và dùng cho quiz/bảng xếp hạng sau | Tránh cold start ngay từ thiết kế |
| Phase 2 | Xem bản đồ 3D thật của nước đã cắm cờ bằng MapLibre GL + dữ liệu OpenStreetMap | Không Mapbox, không asset Minecraft |

**Nguyên tắc cốt lõi:** game chơi trọn vẹn ở trình duyệt. Server nếu có chỉ là phần thêm, nên server đang ngủ cũng không chặn người chơi.

## 2. Những gì mình đã xem từ tài liệu bạn gửi

- **Ảnh Play Store:** game gốc của Ace Project Inc., 3,4 sao (168 đánh giá), 16+, 38 MB, có quảng cáo và mua trong ứng dụng. Mình chỉ học ý tưởng chơi, không dùng tên, icon, hình ảnh của họ.
- **Bài J2TEAM về mcworldmap.space:** tác giả nói dùng **Mapbox kết hợp asset tuỳ chỉnh từ Minecraft**, có UI, nhạc, lệnh gõ (ví dụ /tp ha noi) và ô tìm địa danh. Mình không mở được trang web và Facebook (bị chặn truy cập tự động), nên chỉ dựa vào chữ trong ảnh. Cách lấy map suy ra: tile vector (gốc OpenStreetMap) render theo style riêng, nhà 3D là khối đùn từ dữ liệu toà nhà. Phần ta làm khác: dùng MapLibre (mã nguồn mở) và không dùng asset Minecraft (thuộc Mojang/Microsoft).
- **Reel Facebook (làm game với AI):** mình không mở được. Bạn dán lại 3-5 ý chính thì mình bổ sung vào quy trình dev.

## 3. Phạm vi theo giai đoạn

| Bản | Nội dung |
| --- | --- |
| v1.0 (MVP) | Quả địa cầu 3D, chọn nước, bàn dò mìn, điểm tích luỹ thì cắm cờ, quiz gợi ý cho 20 nước đầu, lưu local, deploy CI/CD |
| v1.1 | Đủ khoảng 195 nước + nội dung lịch sử có nguồn, PWA chạy offline |
| v1.2 | Gợi ý bằng quảng cáo (chỉ làm sẵn giao diện, chưa bật) |
| v2.0 | Xem bản đồ 3D thật của nước đã cắm cờ |
| v3.0 | App (Capacitor) |

## 4. Kiến trúc và cấu trúc repo

```
Trình duyệt (Cloudflare Pages: file tĩnh)
 ├─ UI (React) -- state (Zustand) -- localStorage
 ├─ GlobeCanvas (Three.js) -- picking (d3-geo)
 ├─ engine (TS thuần, có test)
 └─ data/*.json (bản đồ, câu hỏi, lịch sử)  <- sinh ra từ tools/
        | (tuỳ chọn)
        v
   API FastAPI (Render free): /health  /quiz  /score
```

Đề xuất repo mới (ví dụ `VzTong/hai-do-do-min`), monorepo pnpm:

```
apps/web/            Vite + React + Three.js
packages/engine/     luật dò mìn, điểm số (không phụ thuộc DOM)
packages/data/       countries.topo.json, meta, câu hỏi, overrides/
tools/build-geo/     script tải + xử lý Natural Earth
services/api/        FastAPI tuỳ chọn + Dockerfile
.github/workflows/   ci.yml
docs/                PLAN-CODE, PLAN-UIUX, hướng dẫn deploy
```

## 5. Dữ liệu bản đồ (phần quan trọng nhất)

### 5.1 Nguồn

Dùng **Natural Earth** (1:50m cho globe, 1:10m cho Phase 2). Đây là dữ liệu public domain, dùng tự do cho mọi dự án. Họ vẽ biên giới theo thực tế kiểm soát và nói rõ bạn được tự ghép lớp vùng tranh chấp theo quan điểm riêng. Đây chính là cơ sở để mình thêm lớp Hoàng Sa/Trường Sa mà không vi phạm gì.

### 5.2 Pipeline build (chạy trong CI và máy bạn)

1. Tải `ne_50m_admin_0_countries` (GeoJSON).
2. Đơn giản hoá bằng mapshaper (giữ topology), xuất TopoJSON.
3. Gộp `overrides/vn-archipelagos.geojson` vào đối tượng có `ISO_A3 = VNM`.
4. Sinh `countries.meta.json` (id, tên Việt/Anh, centroid, điểm đặt cờ).
5. Vẽ texture equirectangular (xem mục 8) và xuất `globe-2048.webp`, `globe-4096.webp`.
6. Chạy test dữ liệu (5.4) rồi mới ghi vào `packages/data/`.

### 5.3 Lớp Hoàng Sa, Trường Sa

Tự vẽ file GeoJSON của riêng dự án, đặt tên thuộc tính rõ ràng. Phạm vi xấp xỉ để bắt đầu: Hoàng Sa khoảng 15,7 đến 17,1 độ Bắc, 111 đến 113 độ Đông; Trường Sa khoảng 6,5 đến 12 độ Bắc, 111,5 đến 117,5 độ Đông. Khi làm thật hãy thay bằng toạ độ từ tài liệu công khai của cơ quan Việt Nam (nhớ ghi nguồn trong `docs/data-sources.md`).

```ts
// vẽ hai quần đảo như một Feature phụ của Việt Nam
type Archipelago = { id: 'HSA' | 'TSA'; nameVi: string; ownerIso3: 'VNM'; polygon: number[][] };
```

Render: viền nét đứt mực chàm + nhãn tay viết `Quần đảo Hoàng Sa (Việt Nam)`, `Quần đảo Trường Sa (Việt Nam)`, `Biển Đông`. Khi cắm cờ Việt Nam, cờ cũng hiện trên hai quần đảo.

Lưu ý trung thực: chủ quyền hai quần đảo đang có tranh chấp quốc tế. Game theo quan điểm Việt Nam theo yêu cầu của bạn, nên mình khuyên thêm một cấu hình `viewpoint = 'VN'` (để sau này đổi/tắt dễ) và cân nhắc mục 'Về bản đồ này' (xem PLAN-UIUX) nói rõ nguồn dữ liệu. Quyết định cuối là của bạn.

### 5.4 Test dữ liệu (chạy trong CI)

- Điểm giữa Hoàng Sa nằm trong feature của VNM.
- Điểm giữa Trường Sa nằm trong feature của VNM.
- Mọi feature trong meta có đủ `nameVi`, `iso3`, `flagAnchor`.
- Tổng kích thước file dữ liệu dưới ngưỡng (đặt 1,5 MB nén).

### 5.5 Chọn nước khi bấm vào quả cầu

```ts
import { geoContains } from 'd3-geo';

// uv của điểm raycast trúng quả cầu -> kinh/vĩ độ (đúng với texture equirectangular do mình tự vẽ)
export const uvToLonLat = (u: number, v: number): [number, number] => [u * 360 - 180, v * 180 - 90];

export function pickCountry(lon: number, lat: number, index: CountryIndex): string | null {
  for (const c of index.candidates(lon, lat)) {          // lọc nhanh bằng bounding box
    if (geoContains(c.feature, [lon, lat])) return c.iso3;
  }
  return null; // đại dương
}
```

Ghi chú: nước băng qua kinh tuyến 180 (Nga, Fiji) cần bbox tính bằng `geoBounds` của d3. Viết test raycast vào Hà Nội (105,85 Đông; 21,03 Bắc) để chắc hướng texture đúng.

## 6. Engine dò mìn (packages/engine)

Tách khỏi UI để test dễ và dùng lại khi làm app.

```ts
export type Cell = { mine: boolean; adj: number; state: 'hidden' | 'open' | 'flag' };
export type Board = {
  w: number; h: number; mines: number; seed: number;
  cells: Cell[]; opened: number; status: 'ready' | 'playing' | 'won' | 'lost';
};

export const mulberry32 = (a: number) => () => {
  a |= 0; a = (a + 0x6d2b79f5) | 0;
  let t = Math.imul(a ^ (a >>> 15), 1 | a);
  t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
  return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
};

export function neighbors(b: Board, i: number): number[] {
  const x = i % b.w, y = (i / b.w) | 0, out: number[] = [];
  for (let dy = -1; dy <= 1; dy++) for (let dx = -1; dx <= 1; dx++) {
    if (!dx && !dy) continue;
    const nx = x + dx, ny = y + dy;
    if (nx >= 0 && ny >= 0 && nx < b.w && ny < b.h) out.push(ny * b.w + nx);
  }
  return out;
}

// đặt mìn SAU nhát bấm đầu tiên: ô đầu và 8 ô quanh luôn an toàn
export function placeMines(b: Board, safe: number) {
  const rnd = mulberry32(b.seed);
  const banned = new Set([safe, ...neighbors(b, safe)]);
  const pool = [...Array(b.w * b.h).keys()].filter(i => !banned.has(i));
  for (let i = pool.length - 1; i > 0; i--) {
    const j = Math.floor(rnd() * (i + 1));
    [pool[i], pool[j]] = [pool[j], pool[i]];
  }
  pool.slice(0, b.mines).forEach(i => (b.cells[i].mine = true));
  b.cells.forEach((_, i) => (b.cells[i].adj = neighbors(b, i).filter(n => b.cells[n].mine).length));
}

export function reveal(b: Board, i: number) {
  if (b.status === 'ready') { placeMines(b, i); b.status = 'playing'; }
  if (b.status !== 'playing' || b.cells[i].state !== 'hidden') return;
  if (b.cells[i].mine) { b.cells[i].state = 'open'; b.status = 'lost'; return; }
  const stack = [i];
  while (stack.length) {
    const k = stack.pop()!;
    if (b.cells[k].state !== 'hidden') continue;
    b.cells[k].state = 'open'; b.opened++;
    if (b.cells[k].adj === 0) neighbors(b, k).forEach(n => b.cells[n].state === 'hidden' && stack.push(n));
  }
  if (b.opened === b.w * b.h - b.mines) b.status = 'won';
}
```

Kiểm tra cấu hình: `mines <= w*h - 9`. Cùng `seed` thì ra cùng bàn (dùng cho thử thách ngày và tái hiện lỗi). Cần thêm: `toggleFlag`, `chord` (bấm số để mở ô xung quanh khi đủ cờ), bộ test Vitest (nhát đầu không nổ mìn, flood fill, thắng/thua, cùng seed cùng kết quả).

Kích thước bàn theo nước: 3 bậc theo độ khó (9x9/10 mìn, 12x12/24, 16x16/48) ban đầu gán theo độ dài lịch sử; chỉnh trong file data, không hard-code.

## 7. Điểm, cờ và lịch sử

```ts
export type CountryMeta = {
  iso3: string; nameVi: string; nameEn: string;
  historyYears: number;            // số năm lịch sử (quy ước rõ trong docs/data-sources.md)
  milestones: { year: number; textVi: string; sourceUrl: string }[];
  flagAnchor: [number, number];    // [kinh, vĩ] nơi cắm cờ
};
```

- **Điểm mỗi ô mở:** 10 điểm, nhân hệ số combo `min(1 + 0.1 * chuỗi, 2)`. Thắng bàn được thêm `mìn * 50` và thưởng thời gian.
- **Ngưỡng cắm cờ (đề xuất, chỉnh được):** `ngưỡng = round(150 + 40 * sqrt(historyYears))`, giới hạn trên 3000. Nước càng lâu đời càng cần nhiều điểm: Mỹ (khoảng 250 năm) khoảng 780, Việt Nam (khoảng 4000 năm) chạm trần. Cần bạn chốt cách tính 'lịch sử' (tính từ nhà nước đầu tiên hay từ độc lập?).
- **Lưu tiến trình:** `localStorage` khoá `hdm:v1` có `version`; có nút xuất/nhập mã lưu để chuyển máy mà không cần login.
- **Mỗi mốc lịch sử** mở khoá khi cắm cờ và phải có `sourceUrl`; CI fail nếu thiếu.

## 8. Rendering 3D

- Scene: quả cầu (SphereGeometry 128x128), khí quyển (shader Fresnel mỏng), nền biển, camera `OrbitControls` giới hạn zoom và độ nghiêng.
- **Texture hải đồ** vẽ bằng Canvas2D ở bước build: nền biển nét gạch ngang như khắc bản đồ, đất liền màu giấy da, viền bờ biển mực chàm hơi rung nhẹ, rose gió, vài sinh vật biển dễ thương (xem PLAN-UIUX).
- **Cờ 3D:** cột + tấm vải (PlaneGeometry) với vertex shader sóng nhẹ; texture là SVG cờ quốc gia rasterize sẵn.
- **Bay camera đến nước:** `gsap.to` trên toạ độ cầu, không dùng tween tay.
- **Ngân sách hiệu năng:** 60 fps trên điện thoại tầm trung; texture 2048 cho mobile, 4096 cho desktop; giới hạn `devicePixelRatio` tối đa 2; `dispose()` mọi geometry/material khi rời màn hình; không có WebGL thì chuyển sang bản đồ phẳng 2D (SVG).
- **Trợ năng:** tôn trọng `prefers-reduced-motion`; luôn có danh sách và ô tìm nước bằng bàn phím song song với việc chạm vào quả cầu.
- **Giấy phép:** GSAP hiện miễn phí kể cả plugin; đọc kỹ gsap.com/standard-license trước khi bật quảng cáo hoặc mua trong ứng dụng.

## 9. Gợi ý: quiz và quảng cáo (sau)

```ts
export interface HintProvider {
  id: 'quiz' | 'ad';
  available(): boolean;
  request(ctx: { iso3: string }): Promise<{ granted: boolean }>;
}
```

- `QuizHintProvider`: trả lời đúng 1 câu về đúng nước đang chơi thì được 1 gợi ý (hiện một ô an toàn). Sai thì hiện thẻ giải thích ngắn, không phạt nặng.
- `AdHintProvider`: chỉ là stub, `available() = false` cho đến khi bạn quyết định.
- **Nguồn nội dung được phép:** CIA World Factbook (public domain, là tác phẩm của chính phủ Mỹ), Natural Earth, Wikidata (CC0), ảnh/bản đồ public domain trên Wikimedia Commons, tài liệu công khai của cơ quan nhà nước. **Tự viết câu hỏi bằng lời mình**, không sao chép đoạn văn từ Wikipedia (CC BY-SA bắt buộc ghi nguồn và chia sẻ tương tự). Mỗi câu có `sourceUrl`.
- Ngân hàng câu hỏi nằm trong `packages/data/quiz/<iso3>.json`, tải lười theo nước (không cần server).

## 10. Phase 2: xem bản đồ 3D thật

- **MapLibre GL JS** (fork mã nguồn mở của Mapbox GL) với style riêng, lớp `fill-extrusion` cho toà nhà, nghiêng camera 55-60 độ.
- **Dữ liệu tile:** bắt đầu bằng OpenFreeMap hoặc Protomaps (tile gốc OpenStreetMap); về sau tự host file `.pmtiles` trên Cloudflare R2 hoặc GitHub Releases (cần hỗ trợ HTTP range và CORS).
- **Bắt buộc ghi nguồn** `© OpenStreetMap contributors` (giấy phép ODbL) trên bản đồ.
- Không dùng Mapbox (tài khoản + tính phí theo lượt tải) và không dùng asset Minecraft.
- Tải lười: chỉ nạp MapLibre khi người chơi bấm 'Xem bản đồ 3D' sau khi cắm cờ; bay từ quả cầu xuống thủ đô của nước đó.

## 11. Backend tuỳ chọn và màn hình đánh thức

### 11.1 Có cần backend không?

V1 thì không: dữ liệu tĩnh, không login. Backend chỉ có ích khi có bảng xếp hạng, câu hỏi cập nhật nóng, hoặc để bạn học triển khai. Ba lựa chọn:

| Phương án | Cold start | Ghi chú |
| --- | --- | --- |
| A. Chỉ FE tĩnh (khuyên dùng v1) | Không có | Đơn giản, an toàn nhất |
| B. FE Cloudflare Pages + API FastAPI trên Render free | Có | Đúng thứ bạn muốn học |
| C. FE + Cloudflare Pages Functions/Workers | Không (chạy ở edge) | Free tier tính theo request, hạn mức CPU nhỏ |

Về Render free: web service tự ngủ sau khoảng 15 phút không có request, lần gọi đầu tiên mất khoảng 30-60 giây để dậy; gói free giới hạn 750 giờ/tháng và Postgres free bị xoá sau 90 ngày (theo các bài review 2026, bạn kiểm tra lại docs Render trước khi chốt). Có thể ping định kỳ để giữ thức nhưng đó không phải cách được Render hỗ trợ chính thức, nên đừng dựa vào nó.

### 11.2 Quy tắc: server ngủ không được chặn người chơi

1. Vừa vào trang, gọi ngầm `/health` (tiền khởi động) trong lúc người chơi xem màn hình giới thiệu.
2. Các tính năng không cần server (globe, dò mìn, quiz đã tải sẵn) luôn dùng được ngay.
3. Tính năng cần server hiển thị trạng thái 'đang đánh thức' ngay tại chỗ, không chặn cả game.
4. Chỉ khi nào bắt buộc server mới dùng màn hình chờ toàn trang (cổng `ServerGate`, thiết kế trong PLAN-UIUX).

```ts
type GateState = 'checking' | 'waking' | 'slow' | 'ready' | 'offline';

export async function waitForServer(
  apiUrl: string,
  onState: (s: GateState, elapsedMs: number) => void,
  signal: AbortSignal,
): Promise<boolean> {
  const t0 = performance.now();
  let delay = 1000;
  while (!signal.aborted) {
    const elapsed = performance.now() - t0;
    onState(elapsed < 2500 ? 'checking' : elapsed < 20000 ? 'waking' : 'slow', elapsed);
    try {
      const res = await fetch(apiUrl + '/health', {
        cache: 'no-store',
        signal: AbortSignal.any([signal, AbortSignal.timeout(8000)]),
      });
      if (res.ok) { onState('ready', elapsed); return true; }
    } catch { /* đang ngủ hoặc mạng chậm: thử lại */ }
    if (performance.now() - t0 > 90000) { onState('offline', elapsed); return false; }
    await new Promise(r => setTimeout(r, delay));
    delay = Math.min(delay * 1.5, 5000); // lùi dần, tối đa 5 giây
  }
  return false;
}
```

Bên API (FastAPI), nhớ bật CORS đúng domain Pages:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()
app.add_middleware(CORSMiddleware, allow_origins=['https://TEN-BAN.pages.dev'],
                   allow_methods=['GET'], allow_headers=['*'])

@app.get('/health')
def health():
    return {'status': 'ok'}
```

## 12. Docker (để bạn học)

Docker đóng gói app cùng môi trường chạy của nó thành một image, nên 'chạy được trên máy mình' thì lên Render cũng chạy được. `services/api/Dockerfile`:

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
RUN useradd -m appuser && chown -R appuser /app
USER appuser
EXPOSE 8000
CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8000}"]
```

`docker-compose.yml` ở gốc repo để chạy cả hai phần khi phát triển:

```yaml
services:
  api:
    build: ./services/api
    ports: ['8000:8000']
    environment: ['PORT=8000']
  web:
    image: node:22-alpine
    working_dir: /app
    volumes: ['./:/app']
    command: sh -c 'corepack enable && pnpm install && pnpm --filter web dev --host'
    ports: ['5173:5173']
    environment: ['VITE_API_URL=http://localhost:8000']
```

Lệnh học theo thứ tự: `docker build -t hdm-api services/api`, `docker run --rm -p 8000:8000 hdm-api`, mở `localhost:8000/health`, rồi `docker compose up`. Thêm `.dockerignore` (node\_modules, .git, .env). Không bao giờ copy file `.env` vào image. Nên cài Docker Desktop hoặc dùng Docker Engine trên WSL2/Linux.

## 13. Tên game và pháp lý

- Tên tạm: **Hải Đồ Dò Mìn**. Không dùng tên 'Dò mìn: Tour diễn thế giới', icon hay ảnh của game gốc. 'Minesweeper' cũng là tên thương mại của Microsoft nên tránh đặt làm tên sản phẩm. Luật chơi dò mìn là ý tưởng chung, nhưng mình không phải luật sư; nếu định kiếm tiền thì nên hỏi chuyên gia.
- Bảng kiểm tra giấy phép (đưa vào `docs/licenses.md`, CI quét lại mỗi lần build):

| Tài nguyên | Giấy phép | Việc cần làm |
| --- | --- | --- |
| Natural Earth | Public domain | Ghi nguồn cho lịch sự |
| Cờ | `flag-icons` (MIT) hoặc SVG public domain từ Wikimedia Commons | Ghi nguồn; kiểm tra từng cờ có hạn chế sử dụng riêng của nước đó không |
| Three.js, d3, MapLibre | MIT / ISC / BSD | Giữ file license |
| GSAP | Giấy phép 'no charge' của Webflow | Đọc điều khoản khi có quảng cáo/IAP |
| Font (Fraunces, Be Vietnam Pro, Patrick Hand) | SIL OFL | Tự host, giữ file OFL, kiểm tra subset tiếng Việt |
| Dữ liệu OSM (Phase 2) | ODbL | Hiện attribution trên bản đồ |
| Bản đồ cổ (vd. Đại Nam nhất thống toàn đồ) | Public domain trên Commons | Ghi nguồn từng ảnh |
| Nhạc/âm thanh | Tự tạo hoặc CC0 | Lưu link bằng chứng giấy phép |

## 14. CI/CD và deploy an toàn

### 14.1 Chọn nơi host

Chọn **Cloudflare Pages**: gói free cho băng thông và request file tĩnh không giới hạn, 500 lượt build/tháng, 1 build cùng lúc, tối đa 20.000 file/site và 25 MiB/file, có preview cho mỗi PR, HTTPS tự động. Cloudflare đang gộp dần Pages vào Workers Static Assets nên dùng tên mới nếu giao diện đổi. Dự phòng: GitHub Pages. Render phù hợp để chạy API (mục 11) hơn là host FE.

### 14.2 Quy trình

1. Nhánh `main` bật branch protection: bắt buộc PR + CI xanh mới được merge (vì Cloudflare build song song với Actions, chính branch protection mới chặn code hỏng lên production).
2. Nối repo vào Cloudflare Pages bằng tích hợp Git. Build command: `pnpm --filter web build`; output: `apps/web/dist`; đặt biến `NODE_VERSION`. Cách này **không cần lưu token Cloudflare trong GitHub**, an toàn hơn.
3. Mỗi PR có link preview để tự test trên điện thoại. Rollback: vào dashboard chọn bản deploy cũ.
4. API: Render tự deploy khi `main` đổi (hoặc dùng deploy hook); biến môi trường đặt trong dashboard Render, không commit.

```yaml
# .github/workflows/ci.yml
name: ci
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<SHA>        # ghim action theo SHA commit, không dùng tag trôi
      - uses: pnpm/action-setup@<SHA>
      - uses: actions/setup-node@<SHA>
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint && pnpm typecheck
      - run: pnpm test -- --run
      - run: pnpm build
      - run: pnpm audit --prod
```

Thêm: Dependabot (npm, pip, github-actions), CodeQL, quét lộ bí mật (gitleaks), Lighthouse CI (ngân sách điểm hiệu năng), kiểm tra license, kiểm tra mọi câu hỏi có `sourceUrl`.

Header bảo mật (file `apps/web/public/_headers`, Cloudflare tự áp dụng):

```
/*
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), microphone=(), geolocation=()
  Content-Security-Policy: default-src 'self'; img-src 'self' data: blob:; style-src 'self' 'unsafe-inline'; script-src 'self'; font-src 'self'; connect-src 'self' https://TEN-API.onrender.com; worker-src 'self' blob:
```

Phase 2 sẽ thêm domain tile vào `connect-src` và `img-src`. Font tự host nên không cần Google Fonts.

## 15. Lộ trình

| Mốc | Việc | Xong khi |
| --- | --- | --- |
| M0 Khởi tạo | Repo, pnpm workspace, CI, Cloudflare Pages deploy trang trắng | Có link preview cho PR |
| M1 Engine | packages/engine + test | Test xanh, coverage trên 90% |
| M2 Dữ liệu | build-geo, lớp Hoàng Sa/Trường Sa, test dữ liệu | 5.4 xanh |
| M3 Globe | Texture hải đồ, xoay, bấm chọn nước, bay camera | 60 fps trên điện thoại tầm trung |
| M4 Gameplay | Bàn dò mìn mobile, điểm, ngưỡng, cắm cờ 3D, lưu local | Chơi trọn vòng 1 nước |
| M5 Quiz | 20 nước đầu, thẻ giải thích có nguồn | CI chặn câu thiếu nguồn |
| M6 Hoàn thiện | PWA, trợ năng, Lighthouse, ServerGate nếu có API | Đạt ngân sách ở PLAN-UIUX |
| M7 Phase 2 | MapLibre 3D | Sau khi M6 ổn định |

Quy trình dev với AI (để học dần): cài bộ skill three.js của CloudAI-X và skill GSAP chính chủ từ GreenSock vào `.claude/skills` của repo, mỗi mốc là một nhánh nhỏ, bắt buộc có test trước khi merge.

## 16. Rủi ro và việc bạn cần chốt

1. **Cách tính 'lịch sử' của từng nước** (mục 7) và có muốn ngưỡng điểm khác nhau theo nước không.
2. **Có hiện mục 'Về bản đồ này'** nói rõ game theo quan điểm Việt Nam về Hoàng Sa/Trường Sa không (xem PLAN-UIUX).
3. **Có làm backend ở v1 không**, hay chỉ làm module `ServerGate` và API mẫu để học.
4. **Bộ cờ:** dùng `flag-icons` (MIT) hay SVG Wikimedia.
5. Rủi ro kỹ thuật: texture lớn trên điện thoại yếu; bbox nước băng qua kinh tuyến 180; dữ liệu lịch sử cần nhiều công viết và kiểm nguồn nhất, nên làm 20 nước trước.
