# 在 Windows + Git Bash 下把 RainyPed-5K 上传到个人 GitHub

> 环境：Windows，数据目录 `E:\RainyPed-5k`，三个文件夹 `test / train / val` 各 < 2 GB。
> 目标：把三个文件夹分别打包，作为 GitHub Release 的三个附件上传；GitHub 仓库只放代码和文档。
> 全程在 Git Bash 中操作（开始菜单搜索 "Git Bash" 打开）。

---

## 第 0 步：路径写法（关键）

Git Bash 用 Linux 风格路径，Windows 盘符要转换：

| Windows 路径 | Git Bash 路径 |
| --- | --- |
| `E:\RainyPed-5k` | `/e/RainyPed-5k` |
| `E:/RainyPed-5k` | `/e/RainyPed-5k` |

本文所有路径都用 `/e/RainyPed-5k`。若文件夹名含空格，命令里要用引号：`"/e/RainyPed-5k"`。

先进入目录并查看内容：

```bash
cd /e/RainyPed-5k
pwd                 # 应显示 /e/RainyPed-5k
ls -lh              # 查看里面是三个文件夹，还是一个压缩包
```

根据 `ls` 结果分两种情况：

- **情况 A**：已经看到 `test/ train/ val/` 三个文件夹 → 从第 1 步继续
- **情况 B**：看到的是 `rainyped_dataset.zip` 或 `.tar.gz` → 先解压：

```bash
unzip rainyped_dataset.zip -d .        # .zip 包
# 或
tar -xzf rainyped_dataset.tar.gz -C .  # .tar.gz 包
ls -lh                                  # 确认出现 test/ train/ val/
```

---

## 第 1 步：确认三个文件夹大小都 < 2 GiB

```bash
du -sh test train val
```

> 2 GiB = 2048 MiB。三个数都要小于这个上限。若某个接近 2 GiB，见文末"应急：拆包"。

---

## 第 2 步：分别打包三个文件夹

```bash
tar -czf rainyped_train.tar.gz train
tar -czf rainyped_val.tar.gz   val
tar -czf rainyped_test.tar.gz  test
ls -lh rainyped_*.tar.gz
```

三个 `.tar.gz` 会生成在当前目录 `/e/RainyPed-5k` 下。`ls -lh` 确认每个 < 2 GiB。

> Git Bash 自带 `tar` 命令，无需额外安装。JPEG 图片已压缩，`tar.gz` 体积约等于原文件夹大小。

---

## 第 3 步：生成校验文件

```bash
sha256sum rainyped_*.tar.gz > SHA256SUMS.txt
cat SHA256SUMS.txt
```

---

## 第 4 步：准备轻量 Git 仓库

把之前写好的文档复制到数据目录（如果你的文档还在工作区）：

```bash
cp /c/Users/paulx/WorkBuddy/2026-12-14-15-27-53/README.md .
cp /c/Users/paulx/WorkBuddy/2026-12-14-15-27-53/README_en.md .
cp /c/Users/paulx/WorkBuddy/2026-12-14-15-27-53/UPLOAD_GUIDE.md .
cp /c/Users/paulx/WorkBuddy/2026-12-14-15-27-53/UPLOAD_2.3GB.md .
cp /c/Users/paulx/WorkBuddy/2026-12-14-15-27-53/UPLOAD_FOLDERS.md .
cp /c/Users/paulx/WorkBuddy/2026-12-14-15-27-53/UPLOAD_GITBASH.md .
```

创建 `.gitignore`，排除数据和压缩包（**这一步至关重要**，防止 2.3 GB 误进仓库）：

```bash
cat > .gitignore <<'EOF'
*.zip
*.tar.gz
*.rar
test/
train/
val/
SHA256SUMS.txt
EOF
```

初始化并提交：

```bash
git init
git add .gitignore README.md README_en.md UPLOAD_GUIDE.md UPLOAD_2.3GB.md UPLOAD_FOLDERS.md UPLOAD_GITBASH.md
git status                 # 确认只有文档被暂存，没有 tar.gz / 图片
git commit -m "Add code and documentation for RainyPed-5K"
git branch -M main
```

> 如果 `git commit` 报错 "Author identity unknown"，先设置身份：
> ```bash
> git config --global user.name "你的GitHub用户名"
> git config --global user.email "你的邮箱"
> ```

---

## 第 5 步：关联 GitHub 远程仓库并推送

先在 GitHub 网页创建一个空仓库（右上角 `+` → `New repository`），名字填 `RainyPed-5K`，**不要**勾选 README / .gitignore / license（保持空仓库），创建后复制仓库地址。

```bash
git remote add origin https://github.com/<你的用户名>/RainyPed-5K.git
git push -u origin main
```

> 若提示 `remote origin already exists`，用 `git remote set-url origin https://github.com/<你的用户名>/RainyPed-5K.git`。
> 推送时可能弹出 GitHub 登录窗口或要求 Personal Access Token（现在密码登录已停用），按提示用浏览器登录或粘贴 Token。

---

## 第 6 步：创建 Release 并上传三个包（二选一）

### 方式一：GitHub CLI（推荐，一条命令）

安装：到 https://cli.github.com 下载 Windows 安装包，或用 scoop/choco：

```bash
scoop install gh          # 或 choco install gh
gh auth login             # 选 GitHub.com → HTTPS → 浏览器登录
```

上传：

```bash
gh release create v1.0 \
  rainyped_train.tar.gz rainyped_val.tar.gz rainyped_test.tar.gz SHA256SUMS.txt \
  --repo <你的用户名>/RainyPed-5K \
  --title "RainyPed-5K v1.0" \
  --notes "5,000 rainy-day pedestrian images (2.3 GB). Download all three archives and verify with SHA256SUMS.txt."
```

### 方式二：网页上传（无需安装工具）

1. 浏览器打开 `https://github.com/<你的用户名>/RainyPed-5K/releases`
2. 点 `Create a new release`
3. Tag 填 `v1.0`，标题填 `RainyPed-5K v1.0`，说明可写数据集简介
4. 把这四个文件拖进附件区：
   - `rainyped_train.tar.gz`
   - `rainyped_val.tar.gz`
   - `rainyped_test.tar.gz`
   - `SHA256SUMS.txt`
5. 点 `Publish release`

> 每个包 < 2 GiB 才能上传成功；网页上传 1–2 GB 需要稳定网络，超时就重试或用方式一。

---

## 第 7 步：验证与收尾

浏览器打开 Release 页面，确认四个附件都在且大小正确：

```
https://github.com/<你的用户名>/RainyPed-5K/releases/tag/v1.0
```

把 `README.md` / `README_en.md` 里的占位下载地址换成真实链接：

```markdown
- 训练集：https://github.com/<你的用户名>/RainyPed-5K/releases/download/v1.0/rainyped_train.tar.gz
- 验证集：https://github.com/<你的用户名>/RainyPed-5K/releases/download/v1.0/rainyped_val.tar.gz
- 测试集：https://github.com/<你的用户名>/RainyPed-5K/releases/download/v1.0/rainyped_test.tar.gz
```

改完后提交：

```bash
git add README.md README_en.md
git commit -m "Fill in dataset download links"
git push
```

---

## 别人如何下载并校验

```bash
BASE=https://github.com/<你的用户名>/RainyPed-5K/releases/download/v1.0
wget $BASE/rainyped_train.tar.gz $BASE/rainyped_val.tar.gz $BASE/rainyped_test.tar.gz $BASE/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt      # 全部 OK 才完整
tar -xzf rainyped_train.tar.gz
tar -xzf rainyped_val.tar.gz
tar -xzf rainyped_test.tar.gz
```

---

## 常见问题

**Q：`cd /e/RainyPed-5k` 报错 No such file**
A：确认盘符大小写和拼写；试试 `ls /e/` 看 E 盘是否挂载。若 Git Bash 看不到 E 盘，可用 `cd "E:/RainyPed-5k"`。

**Q：`git status` 里出现了 tar.gz 或图片**
A：说明 `.gitignore` 没生效。检查文件名和路径，确保 `.gitignore` 已 `git add`。用 `git reset HEAD rainyped_train.tar.gz` 取消暂存。

**Q：误把大文件提交进了仓库怎么办**
A：不要用 `rm` 了事，历史里的 blob 仍占空间。在未 push 前用 `git reset --soft HEAD~1` 撤销上次提交，修好 `.gitignore` 后重新提交。

**Q：`sha256sum` 提示找不到命令**
A：Git Bash 自带该命令；若确实没有，用 Windows PowerShell 的 `Get-FileHash`。

**Q：上传 Release 时网络中断**
A：单个文件可重新拖拽上传覆盖；或用 `gh release upload v1.0 rainyped_train.tar.gz --clobber` 重试单个文件。

---

## 应急：某个文件夹压缩后仍 ≥ 2 GiB

```bash
split -b 1900m -d -a 2 rainyped_train.tar.gz rainyped_train.part_
# 生成 part_00、part_01 …，每个约 1.9 GB
```

把这些 `.part_` 文件上传 Release，下载方合并后再解压：

```bash
cat rainyped_train.part_* > rainyped_train.tar.gz
tar -xzf rainyped_train.tar.gz
```

---

## 命令速查（按顺序复制）

```bash
cd /e/RainyPed-5k
du -sh test train val
tar -czf rainyped_train.tar.gz train
tar -czf rainyped_val.tar.gz   val
tar -czf rainyped_test.tar.gz  test
sha256sum rainyped_*.tar.gz > SHA256SUMS.txt
cat > .gitignore <<'EOF'
*.zip
*.tar.gz
test/
train/
val/
EOF
git init
git add .gitignore README.md README_en.md UPLOAD_GUIDE.md UPLOAD_2.3GB.md UPLOAD_FOLDERS.md UPLOAD_GITBASH.md
git commit -m "Add code and documentation"
git branch -M main
git remote add origin https://github.com/<你的用户名>/RainyPed-5K.git
git push -u origin main
gh release create v1.0 rainyped_train.tar.gz rainyped_val.tar.gz rainyped_test.tar.gz SHA256SUMS.txt \
  --repo <你的用户名>/RainyPed-5K --title "RainyPed-5K v1.0" --notes "5000 images"
```
