# 将 test / train / val 三个文件夹上传到 GitHub 个人账号

> 你的情况：原压缩包约 2.3 GB，内含 `test/`、`train/`、`val/` 三个文件夹，**每个文件夹都小于 2 GB**。
> 方案：GitHub 不支持直接上传文件夹，也不支持超过 2 GiB 的单个文件。因此把三个文件夹**分别打包**，作为 GitHub Release 的三个资产上传。Release 的下载流量不限。

---

## 步骤 1：解压原压缩包

```bash
# 如果原包是 .zip
unzip rainyped_dataset.zip -d RainyPed-5K

# 如果原包是 .tar.gz
tar -xzf rainyped_dataset.tar.gz -C RainyPed-5K
```

解压后确认目录结构和大小：

```bash
cd RainyPed-5K
du -sh test train val        # 确认每个都 < 2 GiB
```

> 如果文件夹里图片和标注是分开的（如 `images/train` 与 `labels/train`），把对应的图片和标注一起打进同一个包，保证 train 包里图片与标签配套。

---

## 步骤 2：分别打包三个文件夹

```bash
tar -czf rainyped_train.tar.gz train
tar -czf rainyped_val.tar.gz   val
tar -czf rainyped_test.tar.gz  test
ls -lh rainyped_*.tar.gz
```

检查每个包都 < 2 GiB（`2048 MiB`）。图片本身是 JPEG，压缩率很低，打包后大小约等于原文件夹大小，你三个文件夹都 < 2 GB，所以三个包都能通过。

> 若某个包接近或超过 2 GiB，用 `split` 拆分：
> ```bash
> split -b 1900m -d -a 2 rainyped_train.tar.gz rainyped_train.part_
> # 生成 rainyped_train.part_00、part_01 ...
> # 使用者下载后合并：cat rainyped_train.part_* > rainyped_train.tar.gz
> ```

---

## 步骤 3：生成校验文件

```bash
sha256sum rainyped_*.tar.gz > SHA256SUMS.txt
cat SHA256SUMS.txt
```

---

## 步骤 4：准备并推送轻量代码仓库

GitHub 仓库只放代码、文档和配置，**不要**放三个数据压缩包。

```bash
cat > .gitignore <<'EOF'
*.zip
*.tar.gz
*.rar
test/
train/
val/
EOF

git init
git add .gitignore README.md README_en.md UPLOAD_GUIDE.md UPLOAD_2.3GB.md UPLOAD_FOLDERS.md data.yaml
git commit -m "Add code and documentation"
git branch -M main
git remote add origin https://github.com/<你的用户名>/RainyPed-5K.git
git push -u origin main
```

> 若仓库已存在且已关联 remote，可跳过 `git init` / `git remote add`，直接 add、commit、push。

---

## 步骤 5：创建 Release 并上传三个包

### 方式一：命令行（推荐，需先安装 GitHub CLI 并登录）

```bash
gh auth login
gh release create v1.0 \
  rainyped_train.tar.gz rainyped_val.tar.gz rainyped_test.tar.gz SHA256SUMS.txt \
  --repo <你的用户名>/RainyPed-5K \
  --title "RainyPed-5K v1.0" \
  --notes "5,000 rainy-day pedestrian images (2.3 GB). Download all three archives and verify with SHA256SUMS.txt."
```

### 方式二：网页操作

1. 打开你的仓库页面 → 右侧 `Releases` → `Create a new release`
2. 填写 tag（如 `v1.0`）、标题和说明
3. 把 `rainyped_train.tar.gz`、`rainyped_val.tar.gz`、`rainyped_test.tar.gz`、`SHA256SUMS.txt` 拖进附件区
4. 点击 `Publish release`

> 网页拖拽上传适合单个文件 < 2 GiB 的情况，你的三个包满足这个条件。上传 1–2 GB 文件需要稳定网络，超时可重试或用命令行。

---

## 步骤 6：别人如何下载并校验

```bash
BASE=https://github.com/<你的用户名>/RainyPed-5K/releases/download/v1.0
wget $BASE/rainyped_train.tar.gz $BASE/rainyped_val.tar.gz $BASE/rainyped_test.tar.gz $BASE/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt      # 全部显示 OK 才算完整

tar -xzf rainyped_train.tar.gz
tar -xzf rainyped_val.tar.gz
tar -xzf rainyped_test.tar.gz
```

若用了 `split` 拆包，合并后再校验、解压：

```bash
cat rainyped_train.part_* > rainyped_train.tar.gz
```

---

## 更新 README 下载链接

把 `README.md` / `README_en.md` 中占位下载地址换成你的真实 Release 地址：

```markdown
- 训练集：https://github.com/<你的用户名>/RainyPed-5K/releases/download/v1.0/rainyped_train.tar.gz
- 验证集：https://github.com/<你的用户名>/RainyPed-5K/releases/download/v1.0/rainyped_val.tar.gz
- 测试集：https://github.com/<你的用户名>/RainyPed-5K/releases/download/v1.0/rainyped_test.tar.gz
```

---

## 关键提醒

- **不要**把 2.3 GB 的完整压缩包直接 `git push`，会被拒收且污染仓库历史
- **不要**用 Git LFS 存单个 2.3 GB 包：超过 Free/Pro 的 2 GB 单文件上限
- 三个包各自 < 2 GiB 是走 Release 的前提，上传前用 `ls -lh` 再确认一次
- Release 下载流量不限，这是它相比 LFS 的最大优势
- 数据的长期保存仍建议在 Hugging Face 留一份备份，Release 主要用于 GitHub 生态内的分发
