# 隐私政策发布页

把这个目录的内容推到 GitHub 仓库根目录，开启 Pages 即可得到一个可访问的 URL。

## 做法（独立仓库，推荐）

```bash
# 在本目录执行
git init
git add index.html
git commit -m "privacy policy"
git branch -M main
git remote add origin https://github.com/wayneowner/cengge-privacy.git
git push -u origin main
```

然后在 GitHub 仓库 → Settings → Pages：
- Source: Deploy from a branch
- Branch: `main`，目录 `/ (root)`
- 保存后等 1–2 分钟

访问地址：`https://wayneowner.github.io/cengge-privacy/`

## 如果要用现有仓库 cengge3D-qiasi

放进仓库的 `docs/` 目录（Pages 只支持根目录或 `/docs`）：

```bash
mkdir -p docs/privacy
cp index.html docs/privacy/index.html
```

仓库 → Settings → Pages → Branch `main` / 目录 `/docs`。

访问地址：`https://wayneowner.github.io/cengge3D-qiasi/privacy/`

注意：`/docs` 下的其他文件（architecture.md、notes.md 等内部文档）
也会变成公开可访问。
