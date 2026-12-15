# RainyPed-5K（2.3 GB）上传 GitHub 操作清单

> 数据集总大小 2.3 GB。本清单给出两套可直接照做的方案：
> **方案 A（推荐）** Hugging Face 托管数据 + GitHub 放代码；**方案 B（纯 GitHub）** 拆包后走 GitHub Releases。
> 核心原则：**不要把 2.3 GB 图片直接 git push**。

---

## 0. 为什么不能直接用普通 Git 或 Git LFS

| 通道 | 单文件上限 | 额度/流量 | 2.3 GB 单个包 |
| --- | --- | --- | --- |
| 普通 Git push | 100 MiB | — | ❌ 直接拒收（`GH001`） |
| GitHub LFS（Free/Pro） | **2 GB** | 10 GiB 存储 + 10 GiB/月带宽 | ❌ 超 2 GB 被拒 |
| GitHub LFS（Team） | 4 GB | 250 GiB + 250 GiB/月 | ⚠️ 可放但占你大量存储 |
| GitHub Release 资产 | 2 GiB | **下载流量不限** | ⚠️ 需拆成 ≤2 个包 |
| Hugging Face Hub | 无实际限制 | 免费公开仓库 | ✅ 整包上传最省心 |

> 官方来源：GitHub Docs — Git LFS billing（Free/Pro：10 GiB 存储 + 10 GiB/月带宽；Team/Enterprise：250 GiB）、About Git Large File Storage（单文件 Free 2 GB / Team 4 GB / Enterprise 5 GB）。

---

## 方案 A（推荐）：Hugging Face 存数据，GitHub 存代码

优点：整包上传无需拆分、下载流量不计你账上、支持断点续传和版本管理、一行代码加载。这是_cv_/AI 数据集的标准做法。

### A1. 打包数据（在数据集根目录执行）

```bash
# 只打包图片和标注，排除 Git 元数据与临时文件
tar -czf rainyped_images.tar.gz images labels
sha256sum rainyped_images.tar.gz > SHA256SUMS.txt
ls -lh rainyped_images.tar.gz SHA256SUMS.txt
```

### A2. 上传到 Hugging Face

```bash
pip install -U huggingface_hub
huggingface-cli login                 # 需 write 权限的 Access Token

huggingface-cli upload <用户名>/RainyPed-5K \
  ./rainyped_images.tar.gz ./SHA256SUMS.txt \
  --repo-type dataset
```

若提示仓库不存在，先在 huggingface.co 网页点 `New dataset` 创建同名仓库，或：

```python
from huggingface_hub import create_repo
create_repo("<用户名>/RainyPed-5K", repo_type="dataset", exist_ok=True)
```

### A3. GitHub 仓库保持轻量

```bash
# .gitignore 排除数据
cat > .gitignore <<'EOF'
images/
*.tar.gz
*.zip
EOF

git add .gitignore README.md README_en.md UPLOAD_GUIDE.md data.yaml labels scripts
git commit -m "Add code, annotations and documentation"
git branch -M main
git remote add origin https://github.com/<用户名>/RainyPed-5K.git
git push -u origin main
```

### A4. 别人如何下载

```python
from huggingface_hub import hf_hub_download
p = hf_hub_download(
    repo_id="<用户名>/RainyPed-5K",
    filename="rainyped_images.tar.gz",
    repo_type="dataset",
)
# 然后: tar -xzf p
```

或网页直接下载：<https://huggingface.co/datasets/<用户名>/RainyPed-5K>

---

## 方案 B（纯 GitHub）：拆包后走 Releases

适合不想引入新平台的情况。关键是把 2.3 GB 拆成每个 < 2 GiB 的包。

### B1. 按 train / val / test 分卷打包（最自然）

按 7:2:1 划分，每部分约 1.6 GB / 0.46 GB / 0.23 GB，都小于 2 GiB，无需额外拆分：

```bash
tar -czf rainyped_train.tar.gz images/train labels/train
tar -czf rainyped_val.tar.gz   images/val   labels/val
tar -czf rainyped_test.tar.gz  images/test  labels/test
sha256sum rainyped_*.tar.gz > SHA256SUMS.txt
ls -lh rainyped_*.tar.gz
```

> 若按你的实际划分某一部分仍 ≥ 2 GiB，用 `split` 二次拆分：
> ```bash
> split -b 1900m -d -a 2 rainyped_train.tar.gz rainyped_train.part_
> # 得到 part_00、part_01 ...，每个约 1.9 GB
> ```

### B2. 推送轻量代码仓库

```bash
cat > .gitignore <<'EOF'
images/
*.tar.gz
*.zip
EOF
git add .gitignore README.md README_en.md UPLOAD_GUIDE.md data.yaml labels scripts
git commit -m "Add code, annotations and documentation"
git branch -M main
git remote add origin https://github.com/<用户名>/RainyPed-5K.git
git push -u origin main
```

### B3. 创建 Release 并上传包

```bash
gh release create v1.0 \
  rainyped_train.tar.gz rainyped_val.tar.gz rainyped_test.tar.gz SHA256SUMS.txt \
  --title "RainyPed-5K v1.0" \
  --notes "5,000 rainy-day pedestrian images (2.3 GB). Download all three parts and verify with SHA256SUMS.txt."
```

没有 `gh` 命令行也可网页操作：仓库 → `Releases` → `Draft a new release` → 填 tag `v1.0` → 拖入 4 个文件 → `Publish release`。

### B4. 别人如何下载与校验

```bash
BASE=https://github.com/<用户名>/RainyPed-5K/releases/download/v1.0
wget $BASE/rainyped_train.tar.gz $BASE/rainyped_val.tar.gz $BASE/rainyped_test.tar.gz $BASE/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt          # 全部 OK 才算完整
tar -xzf rainyped_train.tar.gz
tar -xzf rainyped_val.tar.gz
tar -xzf rainyped_test.tar.gz
```

若用了 `split` 拆包，先合并：`cat rainyped_train.part_* > rainyped_train.tar.gz`。

---

## 方案选择速查

- **追求省事、下载快、无流量焦虑** → 方案 A（Hugging Face），强烈推荐
- **必须全部留在 GitHub** → 方案 B（Releases 分卷），下载流量不限是它的优势
- **不要用普通 Git 硬传**：2.3 GB 会被拒，且一旦误提交进历史，仓库体积永久变大，清理需重写历史

---

## 上传前检查

- [ ] `du -sh images/` 确认实际大小（压缩后可能小于 2.3 GB）
- [ ] 每个待上传包 `ls -lh` 确认 < 2 GiB（方案 B）或无需拆分（方案 A）
- [ ] `.gitignore` 已排除 `images/` 和 `*.tar.gz`
- [ ] `SHA256SUMS.txt` 已生成
- [ ] README 中的下载链接换成你的真实地址（Hugging Face 或 Release）
- [ ] LICENSE 与图像来源授权一致
