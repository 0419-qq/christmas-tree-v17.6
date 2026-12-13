# christmas-tree-v17.6

一棵会自转发光的圣诞树，单文件实现（HTML + 内联 CSS/JS，零依赖、零构建）。

## 效果

- 螺旋灯珠圣诞树，透视 + 自转，颜色在绿 / 金 / 红 / 冷白之间随机
- 树顶五角星呼吸光晕 + 旋转光芒
- 星空、飘雪、地面光晕
- 右上角三个开关：音乐（WebAudio 合成 Jingle Bells）、飘雪、祝福
- 「祝福」可填收祝福人的名字，标题变为 `Merry Christmas, 名字`，并写入 URL，分享链接即可带上名字，也可直接用 `?to=名字`

## 本地预览

直接双击 `index.html` 即可，无需服务器。

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库 `christmas-tree-v17.6`（Public）。
2. 上传本目录下的 `index.html`（Add file → Upload files，或 `git push`）。
3. 仓库 Settings → Pages → Build and deployment → Source 选 `Deploy from a branch`，Branch 选 `main`、目录选 `/ (root)`，Save。
4. 约 1 分钟后访问 `https://<你的用户名>.github.io/christmas-tree-v17.6/`。

## 命令行部署

```bash
git init
git add index.html README.md
git commit -m "christmas-tree v17.6"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree-v17.6.git
git push -u origin main
```

推送后在仓库 Settings → Pages 里按上面的方式开启即可。

## 自定义

文件底部脚本里的 `TREE` 对象可调整：`height` 树高、`baseRadius` 底部半径、`turns` 螺旋圈数、`count` 灯珠数量、`spin` 自转速度。
