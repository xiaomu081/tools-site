# 工具库 · 电脑工具下载站

一个纯静态的电脑工具下载站，托管在 GitHub Pages：前台是工具列表 + 下载，后台是只有你知道入口的管理页，用 GitHub Token 直接提交，无需服务器和数据库。

## 结构

```
index.html        # 全站（前台 + 管理后台，hash 路由 #/ 与 #/admin）
data/tools.json   # 工具清单数据
files/            # 通过管理页上传的安装包会放在这里（自动生成）
deploy.ps1        # 一键部署脚本
```

## 部署

```powershell
.\deploy.ps1 -Token "github_pat_xxx" -Repo "你的用户名/tools-site"
```

Token 需要的权限：Contents 读写、Pages 读写、Administration 读写（新建仓库用）。

也可以用 `git` 手动推：

```bash
git init && git add . && git commit -m "init"
git remote add origin https://github.com/用户名/tools-site.git
git push -u origin main
```

然后在仓库 Settings → Pages 里选择 `main` 分支根目录即可。

## 日常维护

打开 `https://用户名.github.io/tools-site/#/admin`：

1. 填仓库名和 Token（只存在本机浏览器 localStorage）
2. 添加工具：填名称、简介、版本、平台，选择文件上传或填外部下载链接
3. 保存后写入 `data/tools.json`，Pages 约 1 分钟内更新

## 说明与限制

- 管理页是纯前端调用 GitHub API，Token 存在浏览器里；不要在公用电脑上保存 Token，用完建议撤销。
- 单文件上传走 Contents API，限制 25 MB；更大的安装包请用 GitHub Releases，然后把发布资产链接填进「下载链接」。
- Token 权限越界就是风险上限，建议用 fine-grained token，并只勾这一个仓库。
- Pages 免费版需要仓库是公开的（Private 仓库的 Pages 需要付费计划）。
