# 青简 · 小说阅读站（多数据源）

> ⚠️ **仅限私有部署，请勿公开分享 / 公开 fork / 公开镜像**。本项目聚合的全部数据源均为未授权盗版小说站点（详见文末《版权与合规声明》）。仓库默认应为 **Private**；只用于个人学习、技术演示与爬虫/前端实践，不要部署到公网或对外传播。

一个基于 Node + Express + 原生前端的移动端小说阅读网站示例。数据抓取自多个小说站点（`lib/sources/` 下的多个未授权小说源站模块），不落库；后端对列表 / 搜索 / 章节正文 / 封面做带 TTL 的内存缓存，**书籍详情与章节目录采用「目录实时 + 静态元数据指纹缓存 + 末页实时」**：目录、最新章节、总章数、目录末页始终实时回源，静态元数据按目录指纹缓存，一旦出新章立即回源刷新状态 / 更新时间（保证书架「更新」提醒与章节目录 0 延迟）。数据源列表见 `lib/sources/`，可用 `SOURCES` 环境变量调整顺序/启停。

## 功能

- **首页**：强推、分类入口、排行榜入口、各分类最新书籍。
- **分类 / 排行榜**：按分类、按热度（周/月/总点击、推荐、收藏、字数、新书）浏览书籍。
- **书籍详情**：封面、作者、分类、状态、更新时间、简介，以及完整章节目录（支持跳转）。
- **阅读器**：章节正文、上一章/下一章/目录导航。阅读进度只对**已收藏**的书保存到本地（localStorage）——从搜索/分类点开随便看看不产生残留数据，这类书的续读靠历史记录兜底。
- **搜索**：基于本地索引（抓取列表页建立书名/作者索引）的模糊搜索。
- **封面代理**：通过后端代理书籍封面，规避源站防盗链。
- **书架排序**：按「最近打开」排——点开某本书后返回书架，它会排到首位；从未点开的书仍按收藏时间（新收藏在前）。该顺序随云同步在多设备间生效。
- **备选清单**：书架页「备选」选项卡。书籍详情页点「☆ 备选」暂存以后想看的书；确定要看时在备选页点「加入书架」转入正式书架。备选随云同步在多设备间生效。
- **书架导出 / 导入**：书架页「分享」勾选书后点「复制书籍ID」，得到空格分隔的 `src:id` 列表，发给朋友即可；对方在「导入」里粘贴，按真实书籍信息批量加入自己的书架。已有的书不会重复导入，阅读进度不受影响。全程只走剪贴板，不经过服务端。
- **下拉刷新（书架 / 书籍详情）**：iOS 风格手势（阻尼跟手 → 阈值翻转箭头 → 松手转圈 → 完成打勾回弹），触摸与鼠标拖拽均可。抽成自包含公共模块 `public/assets/pull-refresh.js`（自动注入样式、自动创建指示器，暴露 `mount / refresh / destroy`），页面只需引入脚本并调用一次 `PullToRefresh.mount({ content, anchor, onRefresh, canRefresh })`。`onRefresh` 一律**不写 `qingjian_userdata.seen` 基线**，「更新」徽标逻辑不受影响。
  - 书架页：每本书重新实时拉 `/api/book`，保留旧行不闪骨架；仅在顶部且「书架」标签可见时生效。
  - 书籍详情页：重新拉 `/api/book` 就地更新元信息 + 章节目录，**保留当前页码、正/倒序、收藏按钮绑定**；分页源会额外重拉当前目录页（原本在末页则跟到新末页）。
- **云同步（同步码）**：单人使用、无账号、不加密。设备 A 生成一个同步码，设备 B 在书架页输入同一个码即可自动同步书架、阅读进度、「更新」基线与阅读历史。详见下方「云同步」一节。
- **数据回收（墓碑 GC）**：删除先写墓碑，满 180 天才物理清除，并级联删掉该书的进度 / 基线 / 本地元数据缓存；非书架书的「更新」基线立即清理。页面启动时自动执行（同一设备 24h 节流），控制台也可用 `qjGC()` 手动触发。详见下方「数据回收」一节。

## 技术栈

- 后端：Node.js + Express + cheerio（HTML 解析）+ 原生 `fetch`。
- 前端：原生 HTML/CSS/JS，移动端优先，无构建步骤。
- 缓存：服务端内存 TTL 缓存（`lib/cache.js`）+ 浏览器 `Cache-Control` + 前端 localStorage（TTL/LRU）。详见下方「缓存策略」。

## 本地用户数据结构

所有用户数据收敛在**单一 localStorage key** `qingjian_userdata`（为云同步设计，云端格式 = 本地格式，同步时零格式转换）：

```jsonc
{
  "v": 2, "updatedAt": 1730000000000,
  "books":    { "keca:1": { "src","id","title","author","cover", "addedAt", "ts", "deleted" } },
  "progress": { "keca:1": { "cid","title","page?", "ts" } }, // 只为书架内（未删除）的书保存
  "seen":     { "keca:1": { "cid", "ts", "deleted" } },
  "history":  [ { "src","id","title","cid","ctitle","page?","ts" } ],
  "reader":   { "fs": 19, "lh": 1.8, "theme": "day", "ts": 1730000000000 }
}
```

设计要点：

- **稳定唯一键**：`books` / `progress` / `seen` 全部用 `"src:id"` 做 Map 的 key，合并时天然按实体对齐。
- **每条带 `ts`**：冲突裁决取 ts 大的；内容没变就不刷 ts，避免同步时无谓地把另一台设备的数据判为旧。
- **删除用墓碑**：`saveBookmarks()` 会把「数组里消失的书」标成 `deleted:true`，`clearSeenLatest()` 同理。物理删除会让另一端把条目推回来「复活」，所以墓碑要留一段时间，由 GC 统一回收（见下方「数据回收」）。
- **进度只为收藏的书保存**：`setProgress()` / `markSeenLatest()` 先判断书是否在书架内。未收藏的书读了不写 `progress` / `seen`，续读走 `history`（条目自带 `cid`）。这样附属数据永远不会脱离 `books` 单独存在，回收时只需从 `books` 级联。
- **统一写入口**：所有写入经 `saveState()`，同步 hook / 变更通知只需挂一处（`setStateChangeHook()` 已预留）。`loadState()` 有内存缓存 + `storage` 事件失效，并做防御性字段补齐。
- **对外签名不变**：`getBookmarks()` 仍返回数组、`saveBookmarks(list)` 仍收数组，所有页面调用方无需感知底层结构。
- **与缓存层隔离**：`qj_cache_*`（TTL / LRU / 服务端剩余寿命对齐）是纯本地缓存，不在此对象内、也不同步。章节正文、列表结果可随时重建。
- 项目尚未上线，不含旧版数据迁移逻辑；`v` 字段留作未来结构升级用。

## 云同步（同步码）

面向**单人、多设备**的最简同步：不需要账号，数据明文存在自己服务器的 `data/sync/` 下（已加入 `.gitignore`，不会被提交）。

**使用**：书架页顶部「云同步」状态条 → 设置 →

- 设备 A：点「生成新同步码」，复制显示的 `XXXX-XXXX-XXXX`；
- 设备 B：点「输入已有同步码」，填入同一个码 → 自动拉取并**合并**（不是覆盖，B 上已有的本地书不会丢）；
- 之后两端自动同步，状态条显示上次同步时间；可「立即同步」「更换同步码」「关闭同步」。关闭/更换只清本地配置，**不删书架数据**。

**同步范围**：`qingjian_userdata` 里的 `books` / `progress` / `seen` / `history` / `reader`（字号、行距、主题）。`reader` 按 `ts` 取最后修改的设备为准，老数据无 `ts` 时本地优先；设置改动会在目标设备**下次打开阅读页时生效**。`qj_cache_*` 缓存从不同步。

**实现**：

- 服务端 `lib/sync-store.js`：一个码对应一个 JSON 文件，文件名是 `sha256(码)`（防目录穿越、不暴露原码）；原子写（tmp → rename）、同码写入串行化、512KB 上限。
- 接口（一律 `no-store`）：`POST /api/sync/new` 生成码、`GET /api/sync/:code` 拉取、`PUT /api/sync/:code` 提交。PUT 带 `baseRev` 做乐观锁，版本不匹配返回 `409` + 最新数据，客户端合并后自动重试（最多 3 次）。
- 前端 `public/assets/sync.js`：自包含模块（自动注入样式与 UI），暴露 `mount / syncNow / scheduleSync`。云端格式就是本地状态对象，**零格式转换**。
- 合并规则：`books` / `progress` / `seen` 按 `src:id` 取 `ts` 大者（同 ts 本地优先）；删除墓碑靠 ts 裁决，重新收藏（更新的 ts）能赢过墓碑；`history` 按 `src:id` 去重取 ts 大、倒序截断 80 条；`reader` 按 ts 取最后修改的设备为准。合并结果会再跑一次墓碑回收（`qjPrune`），否则一次 GET 就把本地刚清掉的过期墓碑又拉回来了。
- 触发时机：页面启动、本地数据变更（防抖 2s）、回到前台、**书架下拉刷新**、手动「立即同步」。同步失败静默降级，绝不阻塞本地读写。

> 安全提示：同步码即凭证，拿到码的人可读写你的书架与阅读记录；数据不加密，请勿在公网环境使用或公开同步码。同步接口无鉴权，建议只在私有部署 / 内网使用。

## 数据回收（墓碑 GC）

删除不能物理删——另一端同步时会把条目推回来「复活」——所以先写墓碑，**满 180 天**才真正抹掉。回收逻辑在 `public/assets/app.js` 的 `gcState()`，两处触发：

- **页面启动**：`runGC()`，在渲染与同步挂载之前执行，同一设备最多 24h 跑一次（`localStorage.qj_gc_at` 记录上次时间）。
- **云同步合并后**：`sync.js` 合并完远端数据后立刻 `qjPrune(merged)` 再 PUT。否则一次 GET 就把本地刚清掉的墓碑原样拉回来，GC 等于白做。

| 对象 | 清理条件 | 说明 |
|---|---|---|
| `books` 墓碑 | 超 180 天 | 物理删，并级联删除该书的 `progress` / `seen` / `qj_shelfmeta_v4` 缓存 |
| `candidates` 墓碑 | 超 180 天 | 与书架各自独立，互不牵连 |
| `seen` | 书不在书架内 | **立即**删。「更新」徽标只在书架行渲染，非在架书的基线无人消费；重新收藏时 `ensureBaseline()` 会静默重建 |
| `progress` | 书不在书架且超 180 天 | 留宽限期：删了又加回来还能接着读 |

两个刻意保留的边界：

- **拿不到年龄就不删**：`ts` 缺失或为 `0` 的条目一律跳过，宁可变胖也不误删老数据。
- **离线超 180 天可复活**：设备离线超过墓碑保留期后再上线，旧数据仍可能赢过已删除的记录。单人使用可接受。

`history` **不参与 GC**：它按条数封顶（`HIST_MAX = 80`），本身有界；而且没有墓碑机制，按时间清理会和另一端的并集合并来回震荡（本机删、对端推回、再删）。

手动作业：控制台执行 `qjGC()` 立即回收一次并返回各类清理条数；`qjPrune(state)` 供同步模块在合并后调用。

## 缓存策略

服务端缓存集中在 `server.js` 的 `TTL` 常量，前端缓存在 `public/assets/app.js` 的 `makeLCache` 实例。

| 数据 | 服务端 | 浏览器 / 前端 |
| --- | --- | --- |
| 数据源清单、分类清单、排行清单 | 24 小时 | 24 小时 |
| 首页、分类、排行、全本列表 | 10 分钟 | 10 分钟 |
| 搜索结果 | 5 分钟 | 5 分钟 |
| 搜索本地索引（keca） | 5 分钟（构建失败 1 分钟内不重试） | — |
| 章节正文 | 24 小时 | 24 小时（`CHAPTER_CACHE_V` 前缀） |
| 封面图片 | 24 小时 | 24 小时 |
| 书籍静态元数据（书名/作者/封面/分类/简介/状态/更新时间） | 24 小时，**目录指纹校验** | `no-store` |
| 章节目录「非末页」 | 24 小时 | `no-store` |
| **章节目录「末页」 + 目录 + 最新章节 + 章节总数 + 分页信息** | **不缓存（实时）** | **`no-store`** |

**为什么书架 / book 页的更新不受影响**：小说章节是「追加式」的，新章只加在末尾。

章节正文的 localStorage 缓存 key 带 `CHAPTER_CACHE_V` 版本前缀：当正文解析规则变化（例如过滤掉源站在章节末尾追加的推广段）时递增该常量，旧缓存自然失效，用户无需手动清 localStorage。各源 `getChapter()` 都会过滤站点推广文案（「最新网址」「手机站全新改版」「给个好评」等），只返回小说正文段落。

- `/api/book/*` 每次**实时回源**取目录、`pager.totalPages`、最新章节与真实总章数 `totalChapters`（分页源也不再用「第 1 页 20 章」冒充总数）。只有静态元数据进缓存，且带**目录指纹**（最新 cid + 章节数 + 总页数）：
  - 目录没变 → 直接复用缓存，零额外请求；
  - **一旦出现新章 → 指纹变化 → 立刻回源刷新 `status`/`update`**，不用等 24 小时 TTL。所以「更新：日期」和状态也是 0 延迟。
  - 空壳元数据（无标题无简介）不缓存；`book.latest` 始终取实时目录末章，不进缓存。
- `/api/chapters/*` 只缓存 `page < totalPages` 的**非末页**（内容永不变）；**末页（最新章节所在页）永不缓存**，每次实时回源。单页书（totalPages=1）也永远实时。
- 这两个接口对浏览器/代理一律 `Cache-Control: no-store`；服务端缓存仅作用于「不会变的部分」。
- 前端 `getBookData()` 直连 `/api/book`，不走任何 localStorage 缓存。

**书架「更新」徽标**：通知型「新章检测」。统一状态对象 `qingjian_userdata` 的 `seen` 字段记录上次**点进本书**时看到的最新章节 cid：

- 源站出了新章（实时最新 cid ≠ 基线）→ 亮「更新」；
- 点进书籍页 / 阅读页 → 刷新基线，徽标熄灭，直到源站再出新章才重新亮；
- 书架页本身**绝不主动刷新基线**（否则每次打开都会把基线拉到最新，徽标永远不亮）。
- 冷启动兜底：老用户升级 / 新收藏的书没有基线时，首次在书架看到它就用「当时最新章节」静默建立起点（本次不亮），此后进入正常循环；移出书架会清除基线。

- 缓存只写成功且非空的结果；源站失败 / 返回空目录或空正文时不入缓存，下次仍会重试。前端 `cachedApi` 同样不缓存空结果。
- **防双层叠加**：带缓存的接口用缓存条目的「剩余寿命」做 `Cache-Control: max-age` 并通过 `X-Cache-Remaining` 下发；前端 localStorage 的每条缓存把 TTL 夹到不超过服务端剩余寿命——各层在同一绝对时刻过期，陈旧窗口 = 服务端 TTL，不会变成 2×TTL。
- 强制刷新失败会自动回滚：`?refresh=1` 回源失败时恢复旧缓存，不会因源站抖动丢掉唯一的好缓存；同时带代际保护，旧的慢回源不会覆盖新结果。
- 同一 key 的并发请求合并为一次回源；缓存最多 500 条，超出按最早写入淘汰；重启进程即清空。
- 手动强制刷新：给这两个接口加 `?refresh=1`，会跳过缓存回源并用新结果覆盖缓存。
- 分页源目录页只缓存「非末两页」（`page < totalPages - 1`），即使源站误报总页数也不会把真实末页冻住；`/api/book` 在末页抓到空页时向前回退最多 2 页找真正有内容的末页。
- 判断缓存是否生效：响应头 `X-Cache: HIT / MISS`（章节目录页）、`X-Meta-Cache: HIT / MISS`（书籍元数据，指纹变化时显示 MISS）、`X-Cache-Remaining`（服务端缓存剩余秒数）。

### 前端资源版本化（发版后不用硬刷新）

无构建步骤的静态站点最容易踩的坑是 **HTML 被缓存**：旧 HTML 里根本没有新脚本的 `<script>` 引用，用户怎么刷新都看不到新功能。这里用「HTML 协商缓存 + 静态资源版本号」解决：

- `server.js` 启动时计算 `ASSET_V = package.json 的 version + public/assets/ 下所有文件的内容 hash`（如 `1.1.0-3ecda7d3cb`），HTML 里的 `?v=__ASSET_V__` 占位符由中间件在响应时替换。
- **HTML**：`Cache-Control: no-cache, must-revalidate` + 基于替换后内容算的 ETag（支持 304）。保证每次都能拿到最新页面，文件只有几 KB。
- **JS/CSS**：带 `?v=` 的版本化 URL 用 `public, max-age=31536000, immutable` 长缓存；不带版本号的旧 URL 用 `no-cache`。URL 变了浏览器就视为新资源，不会命中旧缓存。
- **升级版本号**：发版时改 `package.json` 的 `version` 并重启服务即可强制全站重新拉取静态资源。即使忘了升版本号，只要 `assets/` 里任一文件内容变化（或新增/删除文件），hash 也会自动变，同样能自动 bust。
- **不影响 API**：中间件只处理 `/xxx.html` 与 `/`，`express.static` 的 `setHeaders` 只作用于 `assets/`；`/api/book/*` 等实时接口的 `no-store` 策略完全不变。相对路径引用（`assets/xxx?v=...`）天然兼容 `BASE_PATH` 子路径部署。

> 边界：这保证的是「用户下次普通刷新 / 导航时看到新版本」，不会让已经打开的标签页热更新（那需要 Service Worker 或轮询版本接口）。

### 前端长列表与并发

- 千章级目录用 `content-visibility: auto`（屏外条目跳过渲染）+ 超过 400 条时分批插入，快速切换排序/翻页有代际保护。
- 书架页每本书并发拉取元数据限流为 4，大书架不会一次性打爆源站。
- 阅读页的 `pager` 快照支持热刷新：打开目录浮层 / 翻到末页边界时重新取一次 `/api/book`，源站在页面打开期间新增的目录页也能翻到；分页加载失败会把页码回滚到上一个有效页。
- 前端默认源不再硬编码，由 `/api/sources` 第一个启用源动态决定（与后端 `SOURCES` 环境变量一致）。
- 下拉刷新统一由 `public/assets/pull-refresh.js` 提供：书架用「保留旧行 + 实时回源」渲染（`renderShelf({ keepOld: true })`），刷新期间不闪骨架；书籍详情页用 `refreshBook()` 原地更新。两种刷新中的重复手势都被 `refreshing` 标志挡掉，不会并发重复请求。模块自带样式与 DOM，只在实际挂载的页面给 `body` 加 `data-ptr-enabled`（`overscroll-behavior-y: contain`），不影响其它页面。

## 运行

```bash
cd novel-site
npm install          # 若遇到 npm 缓存权限错误，可加 --cache 指定可写目录：
                     #   npm install --cache ~/.npm-cache
npm start            # 或 npm run dev（--watch 热重载）
# 打开 http://localhost:3100（端口用 PORT 环境变量可改）
```

> 运行环境需要能访问外网各数据源站点（即 `lib/sources/` 下的各源站模块），服务端代理抓取源站内容。

## 挂到子路径下（BASE_PATH）

站点可以整站挂在某个子路径（如 `http://host:8080/xiaoshuo/`）下，有两种方式，任选其一即可：

**方式一（推荐）：反向代理剥离前缀**

nginx 用带尾斜杠的 `proxy_pass` 去掉前缀，应用本身不用配置：

```nginx
location = /xiaoshuo { return 301 /xiaoshuo/; }
location ^~ /xiaoshuo/ {
    proxy_pass http://127.0.0.1:3100/;   # 末尾斜杠 = 剥离 /xiaoshuo 前缀
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_connect_timeout 120s;
    proxy_read_timeout 120s;
    proxy_send_timeout 120s;
}
```

**方式二：应用感知前缀（nginx 不剥离）**

```bash
BASE_PATH=/xiaoshuo npm start
```

此时页面在 `/xiaoshuo/`、接口在 `/xiaoshuo/api/...` 下，nginx 直接 `proxy_pass http://127.0.0.1:3100;`（**不带**尾斜杠）即可。

**实现说明**

- 前端不依赖编译期常量：页面加载时由 `location.pathname` 反推站点前缀（`/xiaoshuo/read.html` → `/xiaoshuo`，根路径为 `''`），所有接口与站内跳转都通过 `BASE` / `U()` 补前缀；`public/*.html` 里的静态资源与页面链接用相对路径，天然跟随前缀。
- 需要在页面里显式覆盖时，可注入 `window.__BASE_PATH__`（例如后端前缀与访问路径不一致的场景）。
- 后端 `BASE_PATH` 只把静态资源与接口挂到该前缀下，缓存策略、指纹校验等行为不变；为空时与原来根路径模式完全一致。
- 不带尾斜杠的前缀入口会 301 到带斜杠版本，保证相对链接解析正确。

> 两种方式不要同时用：要么 nginx 剥离前缀（不设 `BASE_PATH`），要么应用带前缀（nginx 不剥离）。同时用会导致接口路径对不上。

## 目录结构

```
novel-site/
├── server.js            # Express 服务：路由 + 静态托管 + 封面代理
├── lib/sources/        # 各数据源模块 + 注册表 index.js + 公共抓取器 _common.js
├── public/              # 前端（原生）
│   ├── index.html       # 首页
│   ├── book.html        # 书籍详情
│   ├── read.html        # 阅读器
│   ├── category.html    # 分类
│   ├── rank.html        # 排行榜
│   ├── search.html      # 搜索结果
│   └── assets/          # style.css / app.js
└── README.md
```

## 数据来源说明

已接入 10 个数据源（`SOURCES` 环境变量可调整顺序/启停，第一个即默认源；页面也可用 `?src=<id>` 临时切换）：

| id | 站点 | 编码 | 目录 | 搜索 |
| --- | --- | --- | --- | --- |
| `keca` | 源站（默认） | UTF-8 | JSON 接口 `/api/list` 全量 | 本地索引（抓取列表页建索引，5 分钟 TTL） |
| `ibq` | 源站 | UTF-8 | 书籍页全量 | 站内 `search.php?searchkey=` |
| `mu8` | 源站 | **GBK** | **分页**（74 页，末页实时） | 站内搜索 |
| `d95` | 源站 | UTF-8 | 目录页全量（如 3014 章一次返回） | 站内 `search.php?searchkey=`，100 条/页、无限流 |
| `bf` | 源站 | UTF-8 | 目录页全量（`reader.php?aid=` 的 302 目标 `/<dir>/<id>/`） | 站内 `search.php?searchkey=`，`.list_l` 卡片 50 条/页 |
| `xq` | 源站 | UTF-8 | **书籍页内全量**（`/book/<id>.html` 即含 197 章） | 站内 `search.php?searchkey=`，表格 100 条/页 |
| `ibqg` | 源站 | UTF-8 | 书籍页 `/<dir>/<id>/` 内 `#list` 全量 | **POST** `/modules/article/waps.php`（`searchkey=`），表格 50 条/页 |
| `xb` | 源站 | UTF-8 | 书籍页 `/<dir>_<id>/`（下划线）内 `#list` 全量 | `search.php?searchkey=`，表格 50 条/页 |
| `aiku` | 源站 | UTF-8 | `/files/article/html/<dir>/<id>/index.html` 全量 | `/search/?searchkey=`，表格 100 条/页 |
| `biqusa` | 源站 | UTF-8 | 书籍页 `/<dir>_<id>/`（下划线）全量 | `GET /search.html?name=`，`.novelslist2` 列表（注意：非 `searchkey`） |

各源的章节正文、封面均通过 HTML 解析 / 后端代理获取；`d95` 正文用 `#content` 按 `<br>` 分段，无分页。新增源只需在 `lib/sources/` 下新增一个符合契约的默认导出模块（`getHome/getBook/getChapters/getChapter/getCategory/getRank/getQuanben/categoryList/rankList/search/warmIndex`），并在 `lib/sources/index.js` 注册。

**实时性约束**：所有源的 `/api/book/*` 与 `/api/chapters/*` 对浏览器一律 `no-store`；目录、最新章节、总章数始终实时回源，只有静态元数据按目录指纹缓存。`keca` 的本地索引搜索有约 5–10 分钟可见延迟，其余源为实时站内搜索。`bf` 的正文容器为 `.yd_text2`（`<br>` 分段），目录需经 `reader.php?aid=<id>` 跳转后的 `/<dir>/<id>/` 获取。`xq` 的 `getBook()` 与 `getChapters()` 共用同一个 `/book/<id>.html`（模块内 60 秒短缓存避免重复回源），正文容器为 `.content-body`。`ibqg` 同样共用一个书籍页（60 秒短缓存），搜索必须用 **POST** `waps.php`（GET 与 `search.php` 均已废弃），按需求不建本地索引、不使用书库页。`xb` 的书链是下划线格式 `/<dir>_<id>/`、章节链接为相对 `<cid>.html`，搜索参数为 `searchkey`（`q`/`s` 无效）。`aiku` 已接入 `某镜像站`（`search.php` POST）、`其手机版`（手机版）等镜像，本文件优先用 `主站`（全量目录在 `/files/article/html/`），正文容器是 `#contents`。`biqusa` 的书链同为下划线 `/<dir>_<id>/`（`dir = floor(id/1000)`），章节链接 `/<dir>_<id>/<cid>.html`；搜索参数**必须是 `name`**（`searchkey`/`q` 无效）；书籍页元信息走 `og:` 标签（`og:title`/`og:novel:author`/`og:description` 简介/`og:image` 封面），正文容器为标准 `#content`（`搜索首段为站点广告「天才一秒记住本站地址…」需过滤`，`<br>` 分段，无分页）；`status` 无显式字段，由目录末章标题推导（含「完本/大结局/结卷」等视为完本，否则连载中）。

## ⚠️ 版权与合规声明（务必阅读）

`lib/sources/` 下所接入的多个站点均为**未经授权的盗版小说站点**，内容通常未获版权方许可。本项目仅作为**个人学习、技术演示与爬虫/前端实践**用途：

- **请勿**将本站点公开部署、对外提供服务或用于任何商业目的。
- 请尊重原作者与正版平台，支持正版阅读。
- 如版权方要求，应立即停止使用并删除本项目。

如因公开传播或商用产生的任何法律责任，由使用者自行承担。
