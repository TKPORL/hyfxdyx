# Tsinho 黄油站 · 备用站（hyfxdyx）

主站 **https://tkporl.github.io/mrhyfx/** 的自动镜像，内容与主站一致，仅域名不同。

- 本站地址：https://tkporl.github.io/hyfxdyx/
- 用途：主站访问不了时的备用入口；页面 canonical 指向本站
- 同步方式：主站每次推送后，GitHub Actions 的 `gen.yml` 运行 `scripts/mirror_hyfxdyx.js` 把整站（除图片）复制到这里；**请勿直接修改本仓库的页面**，会被下次镜像覆盖
- 图片：本仓库不存图，页面里的图片是主站 / 卫星仓 / 图床的绝对地址
- 自动生成并改写为本站地址的文件：`sitemap.xml`、`robots.txt`、`llms.txt`
- AI 可读说明：https://tkporl.github.io/hyfxdyx/llms.txt
- 版权与免责声明同主站（见主站 `mianze.html`）
