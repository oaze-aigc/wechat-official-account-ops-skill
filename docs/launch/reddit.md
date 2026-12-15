# Reddit 实操贴（r/ClaudeAI / r/ClaudeCode / r/OpenClaw）

标题参考：I automated my WeChat Official Account's daily publishing with an agent skill — here's the full workflow and where it breaks

正文结构（实操贴，不要广告腔，链接放评论区）：

1. 背景：一个人运营公众号，每天找热点、写稿、找图、排版、定点群发，占掉多少时间（写你的真实数字）。
2. 做法：在 Muse 环境下把账号托管+全链路发布写成一个 skill，触发词一句话；扫码接管 → 热点选题 → 原创写稿 → 授权配图 → 排版 → 早晚定时群发。
3. 演示：[此处放真实运行 GIF/截图：触发词 → 扫码 → 草稿箱三篇文章]
4. 踩过的坑（真实写）：订阅号每天只有 1 次群发推送、浏览器登录会掉、图片版权不能扒新闻图、AI 声明必须保留。
5. 边界：不搬运对标媒体、个人号不冒充新闻机构、不保证涨粉。
6. 结尾提问：你们的 agent 自动化内容生产时，登录态和版权是怎么处理的？

评论区第一条放仓库链接。
