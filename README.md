# 360° 網頁環景工具

**360° Photo Viewer for Web** · 1.1 版

讓網頁裡的 360 照片直接可以轉，Blogger、WordPress 和一般網頁都能用。不用外掛、不用把照片放到別的網站，照片說明文字打「360」就好。

Turn equirectangular 360° photos into interactive viewers on Blogger, WordPress or any web page. One snippet, no library, no third-party hosting. See [English](#english) below.

![介面說明：每個按鈕的用途](images/controls-zh.jpg)

- 工具介紹：[安迪連工作室](https://me.andylain.com/sites/web-360-photo-viewer/)
- 實際看看：[Insta360 X5 開箱](https://blog.andylain.com/2026/03/insta360-x5-unboxing.html)
- 完整教學：[安迪連碎碎念](https://blog.andylain.com/2026/12/blogger-360-photo-viewer.html)

## 功能

- 拖曳轉動，一打開會慢慢自動轉
- 圓盤（上下左右、回到一開始）、放大縮小拉桿、小行星、全螢幕
- 可以指定一打開看哪裡，或是一打開就是小行星
- 滑鼠移到照片上才出現按鈕，手機碰一下出現
- 手機左右滑是轉照片，上下滑照樣捲頁面
- 滑到附近才載入，一篇可以放很多張
- 純 JavaScript＋WebGL，沒有用到其他套件

## 安裝

### Blogger

1. Blogger 後台左邊選「主題」
2. **先備份**：「自訂」旁邊的小箭頭 →「備份」
3. 同一個選單 →「編輯 HTML」
4. 把 [`blogger-360-photo.html`](blogger-360-photo.html) 整段內容，貼在最下面的 `</body>` 前面
5. 儲存

### WordPress

在文章最下面新增「自訂 HTML」區塊，把整段內容貼進去。每篇要放 360 照片的文章都要貼一次。
帳號要有張貼程式碼的權限（自己架的 WordPress，管理員就有）。

### 一般網頁

貼在 `</body>` 前面。

照片要放在自己的網站。放在別的網站的照片，瀏覽器可能會擋，這時候會顯示原本攤平的照片。

## 更新

用新的整段程式碼蓋掉舊的就好。改過 `設定360` 的話，先記下自己的設定，貼完再填回去。

## 放照片

1. 像平常一樣插入 360 照片（寬度要是高度的兩倍，相機 App 匯出的 360 照片就是）
2. 點照片 → 齒輪
3. 「說明文字」打 `360` → 更新

想指定一開始看哪裡：`360 左右角度,上下角度`，例如 `360 180,-8`。
左右 0 是照片正中間，180 是照片最左邊和最右邊接起來的地方；上下負的往下看。

想一打開就是小行星，後面再加一個 `1`：`360 180,-8,1`。

編輯畫面看到的還是攤平的照片，到預覽或文章頁才會轉。

## 設定

在程式裡的 `設定360`：

| 名稱 | 預設 | 說明 |
| --- | --- | --- |
| `介紹連結` | 工具介紹頁 | 左上角小 i 裡「看說明」的網址，留空白就不顯示 i |
| `程式連結` | 這個 GitHub | 小 i 裡版本號的網址 |
| `自動轉速` | 4 | 一秒轉幾度，0 是不自動轉 |
| `一開始高低` | -8 | 負的往下看，正的往上看 |
| `一開始視野` | 110 | 35 到 110，越大看得越廣 |
| `按一下轉幾度` | 25 | 按圓盤一下轉多少 |
| `照片寬度` | 4096 | 越大越清楚，也越慢 |

## English

![Controls: about, full screen, play / pause, little planet, look around, zoom](images/controls-en.jpg)

- Drag to look around; the photo rotates slowly on its own until you touch it
- Direction pad with a reset button, zoom slider, little-planet view, full screen
- Controls stay out of the way until you hover or tap
- On phones, swipe sideways to turn the photo and up or down to scroll the page
- Photos load only when they are about to appear, so one post can hold many
- Plain JavaScript and WebGL, no dependencies

### Blogger

1. In Blogger, go to **Theme**, back up your theme first, then choose **Edit HTML**.
2. Paste all of [`blogger-360-photo.html`](blogger-360-photo.html) right before `</body>` and save.
3. Insert an equirectangular (2:1) photo in a post, open its settings, and set the **alt text** to `360`.
   Use `360 yaw,pitch` (for example `360 180,-8`) to choose the starting direction.
   Add a third number `1` (for example `360 180,-8,1`) to start in little-planet view.

### WordPress and other sites

**WordPress:** add a Custom HTML block at the end of the post and paste the whole snippet.
**Any web page:** paste it right before `</body>`.

Host the photos on your own site; images from other domains may be blocked by the browser. Set `介紹連結` to an empty string to hide the small info button. To update, replace the old snippet with the new one. Settings are in the `設定360` object: auto-rotate speed, starting pitch, starting field of view, degrees per click, and image width.

## 版本

- **1.1**：WordPress 和一般網頁也能用；左上角多一個小 i，可以看說明和版本
- **1.0**：Blogger 版

## 授權 License

[MIT](LICENSE)。由[安迪連](https://blog.andylain.com/)和 Claude 一起做的。
