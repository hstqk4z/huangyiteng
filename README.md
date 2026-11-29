# 黄奕腾 · 个人主页

极简风格的单页个人网站，包含关于、方向、作品与联系四个板块。

## 内容来源

- 参考版式：[hytnb.my.canva.site](https://hytnb.my.canva.site)、[app-ed51dveu524h.miaoda.online](https://app-ed51dveu524h.miaoda.online)
- 作品图：`assets/qingkai-game.jpg`（自制游戏《青开四中 ZOMBIE OUTBREAK》主页截图）
- 签名：`assets/signature.svg`（手写原稿位图自动矢量化，单色路径，可任意放大，也可单独用于名片/水印等）

## 本地查看

直接双击 `index.html` 即可；或用任意静态服务器：

```bash
python -m http.server 8123
```

## 部署到 GitHub Pages

1. 新建仓库（建议名 `huangyiteng`，Public）
2. 推送到 GitHub：

```bash
git remote add origin https://github.com/<你的用户名>/huangyiteng.git
git branch -M main
git push -u origin main
```

3. 仓库 → Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` / `root` → Save
4. 约 1 分钟后访问 `https://<你的用户名>.github.io/huangyiteng/`

## 需要修改的内容

- 抖音链接：`index.html` 中 `https://v.douyin.com/nCZWhDL7hEI/`（共 3 处）
- 抖音号 `8888888888888.ST` 与邮箱 `notfly.djiavata360@qq.com`
- 页面无外部依赖，`index.html` + `assets/` 两个即可整体迁移。
