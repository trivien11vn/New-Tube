# CẨM NANG ÔN TẬP POSTGRESQL & DATABASE CHO DỰ ÁN NEWTUBE
*(Tài liệu ôn thi cấp tốc dành cho lập trình viên Frontend / Fullstack)*

> **Mục tiêu**: Nắm chắc bản chất cơ sở dữ liệu quan hệ, hiểu cặn kẽ cách NewTube tổ chức và truy vấn dữ liệu thông qua **PostgreSQL, Neon, Drizzle ORM**, tự tin trả lời phỏng vấn lưu loát theo từng ý rõ ràng, không học vẹt.

---

## 1. PostgreSQL, Neon và Drizzle ORM là gì? Vai trò của từng thành phần?

### Câu hỏi phỏng vấn
> "Trong dự án NewTube, bạn sử dụng PostgreSQL, Neon và Drizzle ORM. Bạn hãy giải thích vai trò của từng thành phần và cách chúng phối hợp với nhau?"

### Trả lời nhanh khi phỏng vấn (Ý chính gạch đầu dòng)
- **PostgreSQL**: Hệ quản trị cơ sở dữ liệu quan hệ (RDBMS), chịu trách nhiệm lưu trữ toàn bộ dữ liệu có cấu trúc (`users`, `videos`, `comments`...) và đảm bảo tính toàn vẹn dữ liệu.
- **MySQL là gì?**: Cũng là một hệ quản trị CSDL quan hệ (RDBMS) mã nguồn mở rất phổ biến, nổi tiếng nhờ sự đơn giản, dễ cài đặt và tốc độ đọc (Read) rất nhanh trong các website cơ bản.
- **Khác biệt cốt lõi giữa PostgreSQL và MySQL**:
  - *Mục đích sử dụng*: MySQL tối ưu cho các ứng dụng web thiên về đọc đơn giản (Read-heavy, ít JOIN phức tạp). PostgreSQL tối ưu cho các hệ thống cần xử lý nghiệp vụ nặng, nhiều bảng quan hệ, JOIN phức tạp và lượng ghi đồng thời lớn.
  - *Kiểu dữ liệu & Tính năng*: PostgreSQL hỗ trợ sẵn nhiều kiểu dữ liệu nâng cao (UUID, JSONB, Mảng/Array, Full-text search) và các kỹ thuật truy vấn cao cấp (CTE `WITH`, Window Functions). MySQL hỗ trợ ít kiểu dữ liệu phức tạp hơn.
  - *Độ chặt chẽ*: PostgreSQL tuân thủ rất nghiêm ngặt chuẩn ANSI-SQL và kiểm soát ràng buộc dữ liệu khắt khe hơn MySQL.
- **Neon**: Dịch vụ Serverless PostgreSQL trên cloud, hỗ trợ kết nối qua HTTP driver giúp ứng dụng Next.js không bị nghẽn connection pool trong môi trường serverless.
- **ORM (Object-Relational Mapping) là gì?**: Kỹ thuật ánh xạ giữa các bảng trong CSDL (Relational) thành các đối tượng/hàm trong code (Object). Thay vì phải viết các chuỗi SQL thô dễ sai sót, ta thao tác với database hoàn toàn bằng code TypeScript.
  - *Ví dụ phân biệt nhanh*:
    - **SQL thuần**: Viết chuỗi string $\rightarrow$ `db.query("SELECT * FROM users WHERE id = '123'")` (database trả về data thô, bạn phải tự nhớ tên cột, không có gợi ý code, gõ sai tên cột không ai báo).
    - **Dùng ORM**: Thao tác qua Object/Hàm $\rightarrow$ `db.select().from(users).where(eq(users.id, '123'))` (bảng `users` trở thành một Object trong code, IDE tự động gợi ý `users.name`, `users.imageUrl`).
- **Drizzle ORM trong NewTube**: Thư viện ORM hiện đại viết bằng TypeScript. Nó cung cấp cơ chế **Type-safe** (an toàn kiểu dữ liệu): tự động gợi ý tên cột (autocomplete) và bắt lỗi gõ sai tên trường, sai kiểu dữ liệu ngay lúc viết code trong editor (nhờ cơ chế Type-check / Compile-time) thay vì đợi đến lúc chạy app (Runtime) mới văng lỗi.
- **Cách phối hợp**: Drizzle ORM định nghĩa schema và sinh câu lệnh SQL $\rightarrow$ Gửi qua Neon HTTP Driver $\rightarrow$ Thực thi và lưu trữ an toàn trên PostgreSQL.

### Minh họa trực quan: Khi code SQL thuần vs Khi dùng ORM (Drizzle)

```ts
// ❌ Cách 1: Khi code SQL thuần (Raw SQL)
// Bạn phải tự nhớ tên bảng, tên cột và viết chuỗi string:
const result = await db.execute("SELECT tittle, duration FROM vidoes WHERE user_id = 123");
// 👉 Nhược điểm:
// 1. Phải nhớ chính xác cú pháp SQL và tên từng cột trong database.
// 2. Gõ sai "tittle" hay "vidoes", TypeScript coi như chuỗi bình thường -> lúc chạy app mới văng lỗi crash trang!
// 3. Kết quả trả về là dữ liệu thô, không có gợi ý thuộc tính result[0].title.

// ✅ Cách 2: Khi dùng ORM (Drizzle ORM trong NewTube)
// Bảng 'videos' trong PostgreSQL đã được ánh xạ thành biến 'videos' trong TypeScript:
import { eq } from "drizzle-orm";
import { videos } from "@/db/schema";

const result = await db
    .select({ title: videos.title, duration: videos.duration })
    .from(videos)
    .where(eq(videos.userId, userId));
// 👉 Ưu điểm vượt trội của ORM:
// 1. Thao tác hoàn toàn bằng hàm JavaScript/TypeScript (select, from, where), không cần ghép chuỗi SQL.
// 2. Có Autocomplete: Gõ "videos." là IDE tự hiện danh sách cột (title, description, duration...).
// 3. Bắt lỗi lúc gõ code (Compile-time): Lỡ gõ "videos.tittle" là TypeScript báo đỏ gạch chân ngay lập tức!
// 4. Kết quả trả về tự động mang kiểu { title: string, duration: number }[], dùng được ngay với gợi ý code.
```

### Bằng chứng thực tế trong code NewTube
- **Khởi tạo kết nối**: File `src/db/index.ts` dùng driver `drizzle-orm/neon-http` kết hợp biến môi trường `DATABASE_URL`.
  ```ts
  // Trích từ src/db/index.ts
  import { drizzle } from 'drizzle-orm/neon-http'

  export const db = drizzle(process.env.DATABASE_URL!)
  ```
- **Cấu hình Drizzle Kit**: File `drizzle.config.ts` liên kết schema từ `src/db/schema.ts` với database Neon qua dialect `postgresql`.
  ```ts
  // Trích từ drizzle.config.ts
  export default defineConfig({
      out: './drizzle',
      schema: './src/db/schema.ts',
      dialect: 'postgresql',
      dbCredentials: {
          url: process.env.DATABASE_URL!,
      },
  });
  ```

---

## 2. Schema, kiểu dữ liệu và các ràng buộc cơ bản (Constraints)

### Câu hỏi phỏng vấn
> "Trong database quan hệ, Schema và Constraint (ràng buộc) có vai trò gì? Bạn đã áp dụng PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE và DEFAULT như thế nào trong NewTube?"

### Trả lời nhanh khi phỏng vấn (Ý chính gạch đầu dòng)
- **Schema**: Bản thiết kế cấu trúc các bảng, quy định kiểu dữ liệu và các quy tắc để dữ liệu không bị sai lệch.
- **PRIMARY KEY (Khóa chính)**: Định danh duy nhất cho từng dòng dữ liệu, bắt buộc không được trùng lặp và không được NULL.
- **FOREIGN KEY (Khóa ngoại)**: Tạo liên kết giữa các bảng; đi kèm `ON DELETE CASCADE` (xóa cha thì con tự xóa) hoặc `ON DELETE SET NULL` (xóa cha thì con về NULL).
- **NOT NULL & UNIQUE**: `NOT NULL` bắt buộc cột phải có dữ liệu; `UNIQUE` ngăn chặn dữ liệu bị trùng lặp trên cột đó.
- **DEFAULT**: Tự động điền giá trị mặc định khi thêm mới (ví dụ tự sinh UUID, lấy thời gian hiện tại `NOW()`).

### Bằng chứng thực tế trong code NewTube
Tại file `src/db/schema.ts`:
- `PRIMARY KEY`: Bảng `videos` dùng `id: uuid("id").primaryKey().defaultRandom()` để sinh khóa chính ngẫu nhiên dạng UUID.
- `Composite Primary Key (Khóa chính kết hợp)`: Bảng `videoViews` và `videoReactions` dùng cặp `[userId, videoId]` làm khóa chính để chống 1 người xem/like 2 lần.
- `FOREIGN KEY & ON DELETE CASCADE`: Cột `userId` trong bảng `videos` tham chiếu tới `users.id` với `onDelete: "cascade"`. Xóa user thì video tự động bị xóa theo.
- `FOREIGN KEY & ON DELETE SET NULL`: Cột `categoryId` trong `videos` trỏ tới `categories.id` với `onDelete: "set null"`. Xóa danh mục thì video vẫn giữ lại và categoryId mang giá trị null.
- `UNIQUE`: Cột `clerkId` trong `users` được đánh dấu `.unique()`, đảm bảo mỗi tài khoản Clerk chỉ tương ứng 1 user.
- `DEFAULT & NOT NULL`: `duration` có `.default(0).notNull()`, `createdAt` có `.defaultNow().notNull()`.

#### Minh họa 1: Bảng `videos` (Khóa chính đơn, Foreign Key, Default, Not Null)

```ts
// Trích từ src/db/schema.ts - Bảng videos
export const videos = pgTable("videos", {
    id: uuid("id").primaryKey().defaultRandom(),
    title: text("title").notNull(),
    description: text("description"),
    userId: uuid("user_id").references(() => users.id, {
        onDelete: "cascade"
    }).notNull(),
    categoryId: uuid("category_id").references(() => categories.id, {
        onDelete: "set null"
    }),
    duration: integer("duration").default(0).notNull(),
    createdAt: timestamp("created_at").defaultNow().notNull(),
    updatedAt: timestamp("updated_at").defaultNow().notNull()
});
```

*SQL tương đương trong PostgreSQL:*
```sql
CREATE TABLE videos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title TEXT NOT NULL,
    description TEXT,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    category_id UUID REFERENCES categories(id) ON DELETE SET NULL,
    duration INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

#### Minh họa 2: Bảng `videoReactions` (Composite Primary Key `[userId, videoId]`)

```ts
// Trích từ src/db/schema.ts - Bảng video_reactions dùng Composite Primary Key
export const videoReactions = pgTable("video_reactions", {
    userId: uuid("user_id").references(() => users.id, { onDelete: "cascade" }).notNull(),
    videoId: uuid("video_id").references(() => videos.id, { onDelete: "cascade" }).notNull(),
    type: reactionType("type").notNull(), // enum: 'like' | 'dislike'
    createdAt: timestamp("created_at").defaultNow().notNull(),
    updatedAt: timestamp("updated_at").defaultNow().notNull()
}, (t) => [
    primaryKey({
        name: "video_reactions_pk",
        columns: [t.userId, t.videoId] // Cặp [userId, videoId] là khóa chính duy nhất
    })
]);
```

*SQL tương đương trong PostgreSQL:*
```sql
CREATE TABLE video_reactions (
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    video_id UUID NOT NULL REFERENCES videos(id) ON DELETE CASCADE,
    type VARCHAR(10) NOT NULL, -- 'like' hoặc 'dislike'
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, video_id) -- Khóa chính kết hợp chống duplicate
);
```

---

## 3. Phân loại các nhóm lệnh trong SQL: DDL, DML, DQL là gì?

### Câu hỏi phỏng vấn
> "Trong SQL, các câu lệnh DDL, DML, DQL khác nhau như thế nào? Hãy phân biệt và nêu ví dụ từng loại trong dự án NewTube?"

### Trả lời nhanh khi phỏng vấn (Ý chính gạch đầu dòng)
- **DDL (Data Definition Language - Định nghĩa dữ liệu)**:
  - *Ý nghĩa*: Dùng để định nghĩa, thay đổi hoặc xóa **cấu trúc (khung sườn)** của các bảng và database.
  - *Lệnh tiêu biểu*: `CREATE`, `ALTER`, `DROP`.
  - *Trong NewTube*: Các file migration tự động sinh lệnh `CREATE TABLE videos...`, `ALTER TABLE users ADD COLUMN...`.
- **DML (Data Manipulation Language - Thao tác dữ liệu)**:
  - *Ý nghĩa*: Dùng để thêm, sửa, xóa **dữ liệu thực tế** bên trong các hàng của bảng.
  - *Lệnh tiêu biểu*: `INSERT`, `UPDATE`, `DELETE`.
  - *Trong NewTube*: Drizzle ORM thực hiện qua `db.insert(users)`, `db.update(videos)`, `db.delete(comments)`.
- **DQL (Data Query Language - Truy vấn dữ liệu)**:
  - *Ý nghĩa*: Chuyên dùng để **đọc và trích xuất dữ liệu** từ database (nhiều nơi gộp DQL vào DML, nhưng chuẩn nhất là tách riêng).
  - *Lệnh tiêu biểu*: `SELECT`.
  - *Trong NewTube*: `db.select().from(videos)...` lấy danh sách video, tìm kiếm, gợi ý.

### Bảng tóm tắt nhanh để phân biệt:

| Nhóm | Tên đầy đủ | Tác động lên cái gì? | Các câu lệnh chính | Code tương ứng trong NewTube |
| :--- | :--- | :--- | :--- | :--- |
| **DDL** | Data Definition | **Cấu trúc bảng** (Khung xương) | `CREATE`, `ALTER`, `DROP` | File migration cập nhật schema |
| **DML** | Data Manipulation | **Dữ liệu trong bảng** (Thịt da) | `INSERT`, `UPDATE`, `DELETE` | `db.insert()`, `db.update()`, `db.delete()` |
| **DQL** | Data Query | **Truy vấn / Xem dữ liệu** | `SELECT` | `db.select().from(...)` |

---

## 4. Quan hệ Một - Nhiều (1-N) và Nhiều - Nhiều (N-N) trong thực tế

### Câu hỏi phỏng vấn
> "Bạn mô hình hóa các mối quan hệ Một-Nhiều và Nhiều-Nhiều như thế nào trong cơ sở dữ liệu NewTube?"

### Trả lời nhanh khi phỏng vấn (Ý chính gạch đầu dòng)
- **Quan hệ 1-N (Một - Nhiều)**: Một dòng ở bảng A liên kết với nhiều dòng ở bảng B. Đặt Foreign Key ở bảng phía "Nhiều" trỏ về khóa chính của bảng "Một".
- **Quan hệ N-N (Nhiều - Nhiều)**: Hai bảng liên kết chéo với nhau. Phải tách thành hai quan hệ 1-N thông qua một **bảng trung gian (Junction Table)** chứa 2 khóa ngoại.
- **Quan hệ tự tham chiếu (Self-referencing)**: Một bảng tự liên kết với chính nó để biểu diễn cây phân cấp (như comment cha - con) hoặc quan hệ mạng lưới.

### Bằng chứng thực tế trong code NewTube
1. **Quan hệ 1-N**:
   - `users` và `videos`: Một user tạo nhiều video. Khóa ngoại `userId` nằm ở bảng `videos`.
   - `comments` cha - con: Cột `parentId` trong bảng `comments` trỏ ngược về `comments.id` để tạo phân cấp trả lời bình luận (replies).
2. **Quan hệ N-N**:
   - `playlists` và `videos`: Một playlist chứa nhiều video, một video nằm trong nhiều playlist. Bảng trung gian `playlistVideos` (`playlist_videos`) lưu cặp `[playlistId, videoId]`.
   - `subscriptions` (User - User): Người xem đăng ký nhiều kênh, kênh có nhiều người xem. Bảng `subcriptions` lưu cặp `[viewerId, creatorId]` đều trỏ về `users.id`.

```ts
// Trích từ src/db/schema.ts - Bảng trung gian playlist_videos (N-N)
export const playlistVideos = pgTable("playlist_videos", {
    playlistId: uuid("playlist_id").references(() => playlist.id, { onDelete: "cascade" }).notNull(),
    videoId: uuid("video_id").references(() => videos.id, { onDelete: "cascade" }).notNull(),
    createdAt: timestamp("created_at").defaultNow().notNull(),
    updatedAt: timestamp("updated_at").defaultNow().notNull()
}, (t) => [
    primaryKey({
        name: "playlist_videos_pk",
        columns: [t.playlistId, t.videoId]
    })
]);
```

---

## 5. Thao tác CRUD, điều kiện WHERE, sắp xếp ORDER BY và phân trang (Pagination)

### Câu hỏi phỏng vấn
> "Trong NewTube, bạn thực hiện truy vấn CRUD như thế nào? Dự án phân trang danh sách video bằng cách nào, và tại sao lại chọn Cursor-based thay vì Offset-based pagination?"

### Trả lời nhanh khi phỏng vấn (Ý chính gạch đầu dòng)
- **CRUD cơ bản**: Dùng các hàm của Drizzle ORM: `db.insert()`, `db.select()`, `db.update()` và `db.delete()`.
- **WHERE & ORDER BY**: `WHERE` dùng để lọc dòng thỏa mãn điều kiện; `ORDER BY` dùng để sắp xếp kết quả (`desc()` giảm dần, `asc()` tăng dần).
- **Phân trang Cursor-based (Dự án dùng)**: Sử dụng mốc giá trị của bản ghi cuối cùng (ví dụ `updatedAt` và `id`) làm con trỏ cho trang kế tiếp (`WHERE updated_at < cursor`).
- **Ưu điểm vượt trội so với Offset (`LIMIT/OFFSET`)**:
  - Tốc độ truy vấn luôn ổn định đạt $O(1)$ khi có index (không bị database quét qua hàng ngàn dòng trước đó).
  - Tránh bị trùng lặp hoặc nhảy mất bản ghi khi có video mới được tạo chèn vào giữa lúc người dùng đang cuộn xem.

### Bằng chứng thực tế trong code NewTube
Tại file `src/modules/videos/server/procedures.ts`, procedure `getMany`:
- Lấy dư 1 phần tử (`limit + 1`) để kiểm tra còn dữ liệu tiếp theo không (`hasMore`).
- Dùng điều kiện `or(lt(videos.updatedAt, cursor.updatedAt), and(eq(videos.updatedAt, cursor.updatedAt), lt(videos.id, cursor.id)))`.
- Lấy `id` và `updatedAt` của bản ghi cuối làm `nextCursor` gửi về frontend.

```ts
// Trích từ src/modules/videos/server/procedures.ts - videosRouter.getMany
const data = await db
    .select({
        ...getTableColumns(videos),
        user: users,
    })
    .from(videos)
    .innerJoin(users, eq(videos.userId, users.id))
    .where(and(
        eq(videos.visibility, "public"),
        categoryId ? eq(videos.categoryId, categoryId) : undefined,
        cursor
            ? or(
                lt(videos.updatedAt, cursor.updatedAt),
                and(
                    eq(videos.updatedAt, cursor.updatedAt),
                    lt(videos.id, cursor.id)
                )
            )
            : undefined
    ))
    .orderBy(desc(videos.updatedAt), desc(videos.id))
    .limit(limit + 1);

const hasMore = data.length > limit;
const items = hasMore ? data.slice(0, -1) : data;
const lastItem = items[items.length - 1];
const nextCursor = hasMore ? { id: lastItem.id, updatedAt: lastItem.updatedAt } : null;
```

*SQL tương đương (minh họa logic con trỏ trong PostgreSQL):*
```sql
SELECT v.*, u.name, u.image_url
FROM videos v
INNER JOIN users u ON v.user_id = u.id
WHERE v.visibility = 'public'
  AND (v.updated_at < '2026-11-04 10:00:00' 
       OR (v.updated_at = '2026-11-04 10:00:00' AND v.id < 'uuid-cursor'))
ORDER BY v.updated_at DESC, v.id DESC
LIMIT 11;
```

---

## 6. JOIN: Khi nào sử dụng, INNER JOIN khác gì LEFT JOIN?

### Câu hỏi phỏng vấn
> "Mệnh đề JOIN dùng để làm gì? Phân biệt sự khác nhau giữa INNER JOIN và LEFT JOIN qua một trường hợp cụ thể trong dự án NewTube?"

### Trả lời nhanh khi phỏng vấn (Ý chính gạch đầu dòng)
- **Mục đích của JOIN**: Kết hợp các cột từ hai hay nhiều bảng lại với nhau dựa trên điều kiện quan hệ (Foreign Key = Primary Key).
- **INNER JOIN**: Chỉ lấy những dòng **có mặt ở cả hai bảng**. Bảng nào thiếu dữ liệu tương ứng thì bản ghi đó sẽ bị loại bỏ hoàn toàn.
- **LEFT JOIN (LEFT OUTER JOIN)**: Giữ lại **toàn bộ dòng của bảng bên trái**. Bảng bên phải nếu không có dữ liệu khớp thì các cột tương ứng sẽ mang giá trị `NULL`.
- **Ứng dụng trong NewTube**:
  - Dùng `INNER JOIN` với `users` vì mỗi video bắt buộc phải có tác giả (`userId NOT NULL`).
  - Dùng `LEFT JOIN` với `viewerReactions` và `viewerSubscriptions` vì người xem có thể chưa like và chưa đăng ký kênh. Nếu dùng INNER JOIN ở đây thì những video người dùng chưa tương tác sẽ bị biến mất khỏi kết quả.

### Bằng chứng thực tế trong code NewTube
Tại file `src/modules/videos/server/procedures.ts`, procedure `getOne` lấy chi tiết 1 video khi người dùng bấm vào xem.

> **💡 Câu hỏi hay**: *Làm sao database biết `viewerReactions` và `viewerSubscriptions` là của người xem hiện tại chứ không phải của người khác?*
> **👉 Trả lời**: Dự án dùng kỹ thuật **CTE (`db.$with(...)` trong Drizzle / mệnh đề `WITH` trong SQL)** để tạo ra 2 bảng tạm **đã lọc đích danh theo `userId` của người đang đăng nhập** trước khi tiến hành JOIN!

```ts
// Trích từ src/modules/videos/server/procedures.ts - videosRouter.getOne

// 🌟 BƯỚC 1: Tạo bảng tạm CTE, lọc sẵn dữ liệu của ĐÚNG NGƯỜI ĐANG XEM (userId)
const viewerReactions = db.$with("viewer_reactions").as(
    db
        .select({ videoId: videoReactions.videoId, type: videoReactions.type })
        .from(videoReactions)
        .where(inArray(videoReactions.userId, userId ? [userId] : [])) // 👈 Chỉ lấy reaction của viewer hiện tại!
);

const viewerSubscriptions = db.$with("viewer_subscriptions").as(
    db
        .select()
        .from(subcriptions)
        .where(inArray(subcriptions.viewerId, userId ? [userId] : [])) // 👈 Chỉ lấy subscription của viewer hiện tại!
);

// 🌟 BƯỚC 2: Truy vấn video chính và JOIN với các bảng tạm đã lọc ở trên
const [existingVideo] = await db
    .with(viewerReactions, viewerSubscriptions)
    .select({
        ...getTableColumns(videos),
        user: {
            ...getTableColumns(users),
            viewerSubscribed: isNotNull(viewerSubscriptions.viewerId).mapWith(Boolean)
        },
        viewerReaction: viewerReactions.type
    })
    .from(videos) // 📌 Bảng gốc bắt đầu truy vấn là bảng videos

    // 1️⃣ INNER JOIN với users:
    // 👉 Mục đích: Lấy thông tin tác giả video (name, imageUrl...).
    // 👉 Vì sao dùng INNER JOIN? Mọi video hợp lệ bắt buộc phải có chủ sở hữu (userId NOT NULL).
    // Nếu bảng users không có user tương ứng thì video này không hợp lệ -> loại bỏ luôn.
    .innerJoin(users, eq(videos.userId, users.id))

    // 2️⃣ LEFT JOIN với viewerReactions (đã được lọc sẵn theo userId ở Bước 1):
    // 👉 Mục đích: Kiểm tra xem người đang xem hiện tại đã Like hay Dislike video này chưa.
    // 👉 Vì sao dùng LEFT JOIN? Người xem hoàn toàn có thể CHƯA like/dislike video.
    // Nếu dùng INNER JOIN, những video mà người xem chưa tương tác sẽ bị LOẠI BỎ (báo lỗi không tìm thấy video).
    // LEFT JOIN đảm bảo video vẫn hiển thị bình thường, nếu chưa tương tác thì viewerReaction = null.
    .leftJoin(viewerReactions, eq(viewerReactions.videoId, videos.id))

    // 3️⃣ LEFT JOIN với viewerSubscriptions (đã được lọc sẵn theo userId ở Bước 1):
    // 👉 Mục đích: Kiểm tra xem người xem hiện tại đã Đăng ký (Subscribe) kênh của tác giả chưa.
    // 👉 Vì sao dùng LEFT JOIN? Người xem có thể CHƯA đăng ký kênh của tác giả.
    // LEFT JOIN giúp video vẫn xem được, chỉ là nút Subscribed sẽ hiển thị trạng thái "false" thay vì lỗi.
    .leftJoin(viewerSubscriptions, eq(viewerSubscriptions.creatorId, users.id))

    .where(eq(videos.id, input.id));
```

*SQL tương đương (minh họa cách PostgreSQL thực thi với CTE `WITH`):*
```sql
-- Bước 1: Tạo 2 bảng tạm (CTE) CHỈ chứa dữ liệu của người đang xem hiện tại
WITH viewer_reactions AS (
    SELECT video_id, type 
    FROM video_reactions 
    WHERE user_id = 'user-id-cua-nguoi-dang-xem' -- 👈 Lọc trước ở đây!
),
viewer_subscriptions AS (
    SELECT creator_id, viewer_id 
    FROM subscriptions 
    WHERE viewer_id = 'user-id-cua-nguoi-dang-xem' -- 👈 Lọc trước ở đây!
)

-- Bước 2: Truy vấn bảng videos chính và JOIN với các bảng tạm đã lọc
SELECT 
    videos.*,
    users.name, 
    users.image_url,
    viewer_reactions.type AS viewer_reaction,
    (viewer_subscriptions.viewer_id IS NOT NULL) AS viewer_subscribed
FROM videos
-- 1. INNER JOIN: Video bắt buộc phải có tác giả
INNER JOIN users 
    ON videos.user_id = users.id

-- 2. LEFT JOIN: Ghép với bảng tạm reaction của người xem này (nếu chưa like -> NULL)
LEFT JOIN viewer_reactions 
    ON viewer_reactions.video_id = videos.id

-- 3. LEFT JOIN: Ghép với bảng tạm subscription của người xem này (nếu chưa sub -> NULL)
LEFT JOIN viewer_subscriptions 
    ON viewer_subscriptions.creator_id = users.id

WHERE videos.id = 'video-uuid-can-xem';
```

---

## 7. COUNT, GROUP BY và phân biệt điều kiện WHERE với HAVING

### Câu hỏi phỏng vấn
> "Hàm tổng hợp COUNT và mệnh đề GROUP BY được dùng khi nào? Điểm khác biệt mấu chốt giữa mệnh đề WHERE và HAVING là gì?"

### Trả lời nhanh khi phỏng vấn (Ý chính gạch đầu dòng)
- **COUNT() & GROUP BY**: `COUNT()` dùng để đếm số dòng; `GROUP BY` gom các dòng có chung giá trị thành nhóm để tính toán các giá trị thống kê (như đếm, tính tổng) trên từng nhóm.
- **Mệnh đề WHERE**: Lọc các dòng dữ liệu riêng lẻ **trước khi gom nhóm** (không thể dùng hàm tổng hợp như `COUNT` trong `WHERE`).
- **Mệnh đề HAVING**: Lọc kết quả của các nhóm **sau khi đã gom nhóm** và tính toán xong (chuyên dùng để lọc theo hàm tổng hợp như `HAVING COUNT(*) > 5`).

### Bằng chứng thực tế trong code NewTube
Tại file `src/modules/comments/server/procedures.ts`, procedure `getMany`:
- Gom nhóm theo `parentId` bằng `GROUP BY` và đếm số lượng phản hồi bằng `count(comments.id)`.
- Mệnh đề `where(isNotNull(comments.parentId))` loại bỏ các bình luận gốc trước khi gom nhóm.

```ts
// Trích từ src/modules/comments/server/procedures.ts - commentsRouter.getMany
const replies = db.$with("replies").as(
    db
        .select({
            parentId: comments.parentId,
            count: count(comments.id).as("count")
        })
        .from(comments)
        .where(isNotNull(comments.parentId)) // WHERE lọc dòng trước khi gom nhóm
        .groupBy(comments.parentId)          // GROUP BY gom nhóm theo bình luận cha
);
```

*Ví dụ minh họa SQL phân biệt WHERE và HAVING (không phải code trong project):*
```sql
-- Tìm những video công khai (WHERE) có tổng số bình luận lớn hơn 10 (HAVING)
SELECT video_id, COUNT(id) AS total_comments
FROM comments
WHERE created_at >= '2026-01-01' -- Lọc từng dòng bình luận trước khi nhóm
GROUP BY video_id
HAVING COUNT(id) > 10;           -- Lọc nhóm video có trên 10 bình luận sau khi nhóm
```

### 💡 Lưu ý quan trọng: Thứ tự thực thi SQL thực tế trong Database (Execution Order)

Khi chúng ta **viết code SQL**, thứ tự thường thấy là:
$$\text{SELECT} \rightarrow \text{FROM / JOIN} \rightarrow \text{WHERE} \rightarrow \text{GROUP BY} \rightarrow \text{HAVING} \rightarrow \text{ORDER BY} \rightarrow \text{LIMIT}$$

Nhưng **Database Engine thực thi bên dưới** theo thứ tự logic hoàn toàn khác:

1. **`FROM` & `JOIN`**: Xác định bảng nguồn và ghép nối dữ liệu giữa các bảng.
2. **`WHERE`**: Quét và lọc bỏ các dòng không thỏa mãn điều kiện ban đầu.
3. **`GROUP BY`**: Gom các dòng còn lại thành từng nhóm.
4. **`HAVING`**: Lọc bỏ các nhóm không thỏa mãn điều kiện nhóm (dùng với hàm `COUNT`, `SUM`, `AVG`...).
5. **`SELECT`**: **TỚI ĐÂY MỚI CHẠY!** Database trích xuất các cột cần lấy, tính toán biểu thức và gán bí danh (Alias như `AS total_comments`).
6. **`DISTINCT`**: Loại bỏ các dòng kết quả trùng lặp (nếu có).
7. **`ORDER BY`**: Sắp xếp kết quả hiển thị (đến bước này **MỚI** dùng được bí danh đặt ở bước 5 `SELECT`).
8. **`LIMIT` / `OFFSET`**: Cắt lấy số lượng dòng theo yêu cầu phân trang.

> **Mẹo phỏng vấn ăn điểm**: Hiểu thứ tự này giúp bạn giải thích vanh vách:
> - Vì sao **`WHERE` không dùng được hàm `COUNT()`**: vì lúc `WHERE` chạy (bước 2), dữ liệu chưa hề được gom nhóm!
> - Vì sao **`HAVING` không dùng được bí danh (Alias)**: vì `HAVING` chạy (bước 4) trước khi `SELECT` gán tên bí danh (bước 5)!
> - Vì sao **`ORDER BY` lại dùng được bí danh**: vì `ORDER BY` chạy (bước 7) sau khi `SELECT` đã chạy xong!

---

## 8. Index là gì? Cơ chế tăng tốc truy vấn và sự đánh đổi (Trade-offs)

### Câu hỏi phỏng vấn
> "Index trong PostgreSQL hoạt động như thế nào? Khi nào nên đánh Index và việc thêm Index có nhược điểm gì?"

### Trả lời nhanh khi phỏng vấn (Ý chính gạch đầu dòng)
- **Index (Chỉ mục)**: Cấu trúc dữ liệu phụ (mặc định là cây B-Tree trong PostgreSQL) lưu trên đĩa, đóng vai trò như mục lục sách giúp tìm kiếm nhanh.
- **Cơ chế tăng tốc**: Giảm độ phức tạp từ quét toàn bộ bảng $O(N)$ xuống tìm kiếm theo cây $O(\log N)$ khi thực hiện các phép lọc `WHERE`, `JOIN` hoặc `ORDER BY`.
- **Sự đánh đổi (Trade-offs)**:
  - Tốn thêm dung lượng bộ nhớ đĩa để lưu trữ cấu trúc Index.
  - Làm chậm các thao tác ghi dữ liệu (`INSERT`, `UPDATE`, `DELETE`) vì database phải cập nhật lại cây Index mỗi khi dữ liệu thay đổi.

### Bằng chứng thực tế trong code NewTube
Tại file `src/db/schema.ts`, dự án chủ động đánh index cho các cột tra cứu thường xuyên:
- `uniqueIndex("clerk_id_idx").on(t.clerkId)`: Tăng tốc độ tìm kiếm user theo mã định danh của Clerk mỗi khi xác thực người dùng.
- `uniqueIndex("name_idx").on(t.name)` trên bảng `categories`: Tăng tốc độ tìm danh mục theo tên.
- Các khóa chính (`id`, composite PK) được PostgreSQL tự động tạo B-Tree Index bên dưới.

```ts
// Trích từ src/db/schema.ts
export const users = pgTable("users", {
    id: uuid("id").primaryKey().defaultRandom(),
    clerkId: text("clerk_id").unique().notNull(),
    name: text("name").notNull(),
    imageUrl: text("image_url").notNull(),
}, (t) => [uniqueIndex("clerk_id_idx").on(t.clerkId)]);
```

---

## 9. Transaction và nguyên tắc ACID ở mức cơ bản

### Câu hỏi phỏng vấn
> "Transaction (Giao dịch) là gì? Giải thích ngắn gọn 4 tính chất ACID và nêu một tình huống thực tế cần đến Transaction?"

### Trả lời nhanh khi phỏng vấn (Ý chính gạch đầu dòng)
- **Transaction**: Tập hợp nhiều thao tác database được gom lại thực thi như một khối duy nhất: hoặc **tất cả cùng thành công** (COMMIT), hoặc **hủy bỏ toàn bộ** nếu có một lỗi xảy ra (ROLLBACK).
- **Tính chất ACID**:
  - **A (Atomicity - Tính nguyên tử)**: "Tất cả hoặc không có gì".
  - **C (Consistency - Tính nhất quán)**: Dữ liệu luôn đúng mọi ràng buộc trước và sau giao dịch.
  - **I (Isolation - Tính cô lập)**: Các giao dịch chạy song song không nhìn thấy trạng thái dở dang của nhau.
  - **D (Durability - Tính bền vững)**: Dữ liệu đã commit sẽ được lưu vĩnh viễn trên đĩa, không sợ mất kể cả khi server mất điện.
- **Thực tế trong NewTube**: Hiện tại các router chủ yếu chạy các câu lệnh đơn lẻ. Tuy nhiên, nếu có tính năng lưu cột `subscriberCount` ở bảng `users`, ta bắt buộc phải dùng Transaction để đảm bảo khi thêm dòng vào `subscriptions` thì `subscriberCount` cũng phải tăng đồng thời, tránh bị lệch số liệu.

*Ví dụ minh họa SQL (không phải code trong project):*
```sql
BEGIN;
  -- Bước 1: Thêm lượt đăng ký mới
  INSERT INTO subscriptions (viewer_id, creator_id) 
  VALUES ('viewer-uuid', 'creator-uuid');

  -- Bước 2: Tăng số lượng người theo dõi của creator
  UPDATE users 
  SET subscriber_count = subscriber_count + 1 
  WHERE id = 'creator-uuid';
COMMIT;
```

---

## 10. Database Migration là gì? Cách Drizzle áp dụng thay đổi schema trong NewTube

### Câu hỏi phỏng vấn
> "Database Migration là gì và tại sao cần sử dụng? Trong dự án NewTube sử dụng Drizzle ORM, bạn đưa các thay đổi schema từ code TypeScript xuống database như thế nào?"

### Trả lời nhanh khi phỏng vấn (Ý chính gạch đầu dòng)
- **Database Migration**: Quy trình quản lý và đánh dấu phiên bản (version control) cho các thay đổi cấu trúc bảng theo thời gian.
- **Mục đích**: Đồng bộ cấu trúc database tự động và nhất quán giữa các môi trường Local, Staging và Production, tránh thao tác tay bằng lệnh SQL.
- **Cơ chế `drizzle-kit push` (NewTube đang dùng)**: So sánh trực tiếp file `schema.ts` với database Neon và áp dụng thay đổi ngay lập tức, rất tiện lợi khi thử nghiệm và phát triển nhanh theo tutorial.
- **Cơ chế `drizzle-kit generate` & `migrate` (Quy trình chuẩn Production)**: `generate` sinh ra các file `.sql` để lưu lịch sử vào Git; `migrate` chạy các file này trên server production qua CI/CD để đảm bảo an toàn tuyệt đối.

### Bằng chứng thực tế trong code NewTube
- File `drizzle.config.ts` cấu hình trỏ vào `schema: './src/db/schema.ts'` và database Neon qua `DATABASE_URL`.
- Repo hiện tại không lưu thư mục `./drizzle` chứa các file `.sql`, chứng minh dự án đang dùng luồng `drizzle-kit push` để cập nhật trực tiếp cấu trúc bảng.

### Minh họa SQL thuần: Bản chất file Migration sinh ra cái gì?

Khi bạn chỉnh sửa code trong `src/db/schema.ts` (ví dụ: thêm cột `bannerUrl` cho bảng `users` hoặc tạo bảng mới `playlists`), công cụ Migration (`drizzle-kit generate`) sẽ tự động dịch code TypeScript thành file SQL chứa các câu lệnh **DDL (Data Definition Language)** như sau:

```sql
-- Ví dụ nội dung 1 file migration: drizzle/0001_add_banner_and_playlists.sql

-- 1. Thao tác sửa bảng cũ: Thêm cột mới
ALTER TABLE "users" ADD COLUMN "banner_url" text;
ALTER TABLE "users" ADD COLUMN "banner_key" text;

-- 2. Thao tác tạo bảng mới cùng các ràng buộc
CREATE TABLE IF NOT EXISTS "playlists" (
    "id" uuid PRIMARY KEY DEFAULT gen_random_uuid() NOT NULL,
    "name" text NOT NULL,
    "description" text,
    "user_id" uuid NOT NULL REFERENCES "users"("id") ON DELETE CASCADE,
    "created_at" timestamp DEFAULT now() NOT NULL,
    "updated_at" timestamp DEFAULT now() NOT NULL
);

-- 3. Database tự ghi nhận vào bảng lịch sử để không bao giờ chạy lại file này lần 2:
-- INSERT INTO "__drizzle_migrations" (hash, created_at) VALUES ('hash_file_0001', 1714000000);
```

---

## 11. Truy vấn tham số hóa (Parameterized Query) và phòng tránh SQL Injection

### Câu hỏi phỏng vấn
> "SQL Injection là gì? Làm thế nào dự án NewTube bảo vệ cơ sở dữ liệu khỏi nguy cơ bị tấn công SQL Injection?"

### Trả lời nhanh khi phỏng vấn (Ý chính gạch đầu dòng)
- **SQL Injection**: Lỗ hổng xảy ra khi dữ liệu người dùng bị ghép chuỗi trực tiếp vào câu lệnh SQL, cho phép hacker chèn mã độc để đánh cắp hoặc phá hoại dữ liệu.
  - *Ví dụ nguy hiểm (Ghép chuỗi string)*:
    ```sql
    -- Code nối chuỗi nguy hiểm: "SELECT * FROM users WHERE username = '" + input + "'"
    -- Nếu hacker nhập input là: ' OR '1'='1
    SELECT * FROM users WHERE username = '' OR '1'='1';
    -- 👉 Hậu quả: Điều kiện '1'='1' luôn đúng -> Hacker đăng nhập thành công mà không cần mật khẩu!
    ```
- **Parameterized Query (Truy vấn tham số hóa)**: Giải pháp phòng chống triệt để bằng cách tách biệt hoàn toàn giữa **cú pháp câu lệnh SQL** và **giá trị dữ liệu**.
  - *Ví dụ an toàn (Dùng tham số giữ chỗ $1)*:
    ```sql
    -- Câu lệnh dùng tham số: SELECT * FROM users WHERE username = $1;
    -- Dù hacker có nhập input là: ' OR '1'='1
    -- 👉 Database hiểu $1 chỉ là chuỗi chữ cái bình thường: username = "' OR '1'='1'"
    -- Kết quả: Không tìm thấy ai có tên kỳ quặc như vậy -> Cuộc tấn công thất bại 100%!
    ```
- **Cơ chế hoạt động**: Database biên dịch khuôn câu lệnh trước với các tham số giữ chỗ (`$1`, `$2`), sau đó mới gán giá trị người dùng vào. Dữ liệu luôn chỉ được xử lý như chuỗi văn bản thông thường, không thể bị hiểu thành mã SQL thực thi.
- **Trong NewTube**: Drizzle ORM tự động tham số hóa mọi câu truy vấn (kể cả tìm kiếm theo chuỗi với `ilike`), bảo vệ hệ thống tuyệt đối an toàn.

### Bằng chứng thực tế trong code NewTube
Tại file `src/modules/search/server/procedures.ts`:
```ts
// Trích từ src/modules/search/server/procedures.ts - searchRouter.getMany
const data = await db
    .select({ ...getTableColumns(videos), user: users })
    .from(videos)
    .innerJoin(users, eq(videos.userId, users.id))
    .where(and(
        eq(videos.visibility, "public"),
        ilike(videos.title, `%${query}%`), // Dữ liệu query được Drizzle tham số hóa
        categoryId ? eq(videos.categoryId, categoryId) : undefined,
    ))
```

*Cơ chế tham số hóa tương đương gửi xuống PostgreSQL:*
```sql
SELECT videos.*, users.*
FROM videos
INNER JOIN users ON videos.user_id = users.id
WHERE videos.visibility = $1
  AND videos.title ILIKE $2;
-- Parameters: $1 = 'public', $2 = '%'' OR ''1''=''1%'
```

---

## BẢNG TÓM TẮT NHANH ĐỂ TRẢ LỜI TRƯỚC GIỜ PHỎNG VẤN

| Khái niệm | Ý nghĩa cốt lõi | Ứng dụng thực tế trong NewTube |
| :--- | :--- | :--- |
| **PostgreSQL & Neon** | RDBMS quan hệ lưu trữ dữ liệu an toàn; kết nối qua Neon HTTP không lo tràn pool. | `src/db/index.ts` dùng `drizzle-orm/neon-http`. |
| **Drizzle ORM** | ORM Type-safe cho TypeScript, tối ưu tốc độ và hạn chế lỗi cú pháp lúc code. | Toàn bộ schema và query tại `src/db/schema.ts`, `src/modules/*`. |
| **Composite PK** | Khóa chính kết hợp nhiều cột, chống trùng lặp cặp dữ liệu. | `[userId, videoId]` trong bảng `video_reactions`, `video_views`. |
| **DDL vs DML vs DQL** | DDL đổi cấu trúc bảng (khung sườn); DML sửa dữ liệu bên trong; DQL để đọc (`SELECT`). | File migration dùng DDL; các router dùng DML (`insert/update/delete`) và DQL (`select`). |
| **ON DELETE CASCADE** | Tự động xóa bản ghi con khi bản ghi cha bị xóa. | Xóa user thì tự xóa video; xóa video thì tự xóa reaction, comment. |
| **Cursor Pagination** | Phân trang theo mốc giá trị cuối cùng, tốc độ $O(1)$ và không bị lệch dữ liệu. | `videosRouter.getMany` dùng `updatedAt` + `id` làm cursor. |
| **INNER vs LEFT JOIN** | INNER chỉ lấy dòng khớp cả hai; LEFT giữ toàn bộ bảng trái kể cả khi bảng phải NULL. | `videosRouter.getOne`: INNER JOIN tác giả, LEFT JOIN lượt like/subscribe của viewer. |
| **GROUP BY vs HAVING** | GROUP BY gom nhóm; WHERE lọc dòng trước khi gom nhóm, HAVING lọc kết quả sau khi nhóm. | `commentsRouter.getMany`: GROUP BY `parentId` để đếm số replies. |
| **Index** | Cây B-Tree hỗ trợ tìm kiếm nhanh $O(\log N)$, đánh đổi tốc độ ghi và bộ nhớ đĩa. | `clerk_id_idx` trên `users`, `name_idx` trên `categories`. |
| **ACID / Transaction** | Đảm bảo tính trọn vẹn "tất cả hoặc không gì cả" của nhiều bước ghi phụ thuộc nhau. | Khi subscribe vừa thêm dòng mới vừa tăng số đếm subscriber. |
| **Parameterized Query** | Tách riêng cấu trúc SQL và dữ liệu đầu vào bằng tham số `$1, $2`, chống SQL Injection. | Mặc định trong mọi câu lệnh của Drizzle ORM (`ilike`, `eq`, `and`). |

---

## MẸO GIỚI THIỆU TỔNG QUAN KIẾN TRÚC KHI PHỎNG VẤN

### Cách nói "ăn điểm" về Backend & Kiến trúc hệ thống:

Khi người phỏng vấn hỏi: *"Kiến trúc dự án của em như thế nào? Backend em viết bằng gì?"*, bạn hãy trả lời tự tin như sau:

> *"Dự án NewTube của em được xây dựng theo kiến trúc **Fullstack Next.js (App Router)**.*
> 
> *- **Frontend**: Dùng React 19, Tailwind CSS và TanStack Query.*
> *- **Backend**: Em dùng luôn tầng Server của Next.js kết hợp với **tRPC** và **Drizzle ORM** để tương tác với cơ sở dữ liệu **PostgreSQL (Neon)**.*
> 
> *Lợi thế lớn nhất của kiến trúc này là **End-to-End Type Safety** (An toàn kiểu dữ liệu từ đầu tới cuối): Bất kỳ thay đổi nào ở schema database hay tRPC procedure ở backend đều được TypeScript đồng bộ và tự động gợi ý code ngay lập tức ở giao diện React của frontend, hoàn toàn không sợ bị sai lệch kiểu dữ liệu."*
