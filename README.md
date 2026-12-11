# 像素钓鱼 · Pixel Fishing

[中文](#中文) | [English](#english)

---

## 中文

一个轻量的像素风钓鱼网页游戏。整个游戏就是一个 `index.html`，没有图片和依赖，画面全部用代码实时绘制，手机和电脑都能直接玩。游戏支持中文和英文，点右上角的 **EN / 中文** 按钮随时切换。

### 玩法

1. **抛竿**：点大按钮（电脑上可按空格，也可以直接点画面）。
2. **等咬钩**：浮漂轻轻抖是鱼在试探，别动；浮漂沉下去、小人头上冒出 **!** 时马上点 **提竿**。
3. **遛鱼**：提竿后按住按钮不放就是收线，张力上升；松开张力回落。让白色指针保持在绿区，进度满了就钓上来。张力爆表会断线，太松鱼会跑。
4. **卖鱼升级**：在鱼篓卖鱼换金币，去商店买更好的鱼竿（绿区更宽、收线更快）和鱼饵（咬钩更快、稀有鱼更多）。
5. **解锁池塘**：集齐一个池塘的 6 种鱼，解锁下一个池塘。

### 内容

- 5 个池塘：柳溪新手村、枫叶湖、雪山冰湖、月光沼泽、落日海湾
- 30 种鱼，分普通 / 少见 / 稀有 / 史诗 / 传说五个等级
- 6 根鱼竿、6 种鱼饵，造型各不相同
- 鱼 / 鱼竿 / 鱼饵三本图鉴

### 存档

进度保存在浏览器的 localStorage 里，每个浏览器、每台设备的存档各自独立；清除网站数据会清空存档。

### 本地运行

直接双击 `index.html` 用浏览器打开即可。

---

## English

A lightweight pixel-art fishing game for the browser. The whole game is a single `index.html` with no images or dependencies — every scene and sprite is drawn in code at runtime, so it loads instantly on both phone and desktop. The game is available in Chinese and English — use the **EN / 中文** button in the top-right corner to switch at any time.

### How to play

1. **Cast**: tap the big button (on desktop you can also press Space or click the scene).
2. **Wait for a bite**: small twitches of the bobber mean a fish is testing the bait — don't move. When the bobber sinks and a **!** pops up over the angler, tap **Hook** right away.
3. **Reel in**: after hooking, keep holding the button to reel — line tension rises while you hold and falls when you let go. Keep the white needle inside the green zone until the progress bar fills. Too much tension snaps the line; too little and the fish gets away.
4. **Sell and upgrade**: sell your catch from the creel for coins, then buy better rods (wider green zone, faster reeling) and baits (quicker bites, more rare fish) in the shop.
5. **Unlock ponds**: catch all 6 species in a pond to unlock the next one.

### Content

- 5 ponds: Willow Creek (starter village), Maple Lake, Snowpeak Ice Lake, Moonlit Marsh, Sunset Bay
- 30 fish across five rarities: Common / Uncommon / Rare / Epic / Legendary
- 6 rods and 6 baits, each with its own look
- Three collection books: fish, rods and baits

### Saves

Progress is stored in the browser's localStorage, so each browser and device keeps its own save. Clearing site data erases it.

### Run locally

Just open `index.html` in any modern browser.

