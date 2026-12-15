# 大数据集上传指南（以 RainyPed-5K 为例）

> 适用于 5000 张图片、约 1–5 GB 的数据集。核心原则：**代码与数据分离** —— GitHub 仓库只放代码、标注、README 和下载脚本，图片数据放到专门的托管平台。

---

## 1. 先了解平台的硬限制（2026 年官方数据）

| 项目 | 限制 | 说明 |
| --- | --- | --- |
| 普通 Git 单文件 | 100 MiB 硬限制 | 超过则整个 push 被拒（报 `GH001: Large files detected`）；> 50 MiB 仅有警告 |
| 网页拖拽上传 | 25 MiB | 浏览器直接上传的上限 |
| 仓库总体积 | 建议 < 1 GB，强烈建议 < 5 GB | 超限克隆极慢，可能收到官方邮件 |
| Git LFS 单文件 | Free / Pro 为 2 GB | Team 4 GB，Enterprise Cloud 5 GB |
| Git LFS 免费额度 | 10 GiB 存储 + 10 GiB/月流量 | 超额按量计费；额度用尽后他人 clone 只能拿到指针文件 |
| GitHub Release 资产 | 单个 < 2 GiB，每 Release ≤ 1000 个 | **总量和下载流量均不限** |
| Hugging Face | 免费公开存储为 best-effort，免费私有 100 GB | 建议每仓库 < 10 万文件、每文件夹 < 1 万条目 |

> 数据源：GitHub Docs（github/docs @ 33b1f4a6，2026-10-31）、Hugging Face 文档。政策可能变化，发布前建议复核。

---

## 2. 四种方案怎么选

| 方案 | 最适合 | 主要优点 | 注意事项 |
| --- | --- | --- | --- |
| **A. Hugging Face Hub** ⭐ | 学术数据集（强烈推荐） | 免费、无下载流量焦虑、版本管理、一行代码加载、自带 Dataset Card | 公开存储为尽力而为；文件数量多时需分卷打包 |
| **B. GitHub Releases** | 想全部留在 GitHub 生态 | 与代码同仓库、下载流量不限、有版本号 | 单文件 < 2 GiB，需分卷；Release 不适合做版本化数据集管理 |
| **C. Git LFS** | 数据必须与代码强绑定、需要 git 版本历史 | 保留 git 工作流、路径与代码一致 | 免费仅 10 GB + 10 GB/月流量；5000 个小文件会产生 5000 个指针文件，效率差 |
| **D. 网盘** | 国内用户访问为主 | 百度网盘/阿里云盘速度快、无技术门槛 | 链接易失效、无法版本管理、需手工校验文件完整性 |

**针对 RainyPed-5K 的建议**：优先 **A（Hugging Face）**，把 GitHub 仓库作为项目主页（代码 + 标注 + 说明 + 指向 HF 的下载链接）。如果不想引入新平台，用 **B（Releases）** 打包分卷。只有确实需要 git 版本历史时才用 C，且务必**先打包再上 LFS**。

---

## 3. 方案 A：Hugging Face Hub（推荐）

### 步骤 1：创建数据集仓库

在 huggingface.co 注册账号 → `New dataset` → 命名为 `RainyPed-5K`（可挂在用户名或组织下）。

### 步骤 2：安装并登录

```bash
pip install -U huggingface_hub
huggingface-cli login          # 粘贴 Access Token，勾选 write 权限
```

### 步骤 3：打包数据（关键）

5000 张独立图片直接上传会产生海量文件，建议按划分打包成 tar 分卷：

```bash
tar -czf rainyped_train.tar.gz images/train labels/train
tar -czf rainyped_val.tar.gz   images/val   labels/val
tar -czf rainyped_test.tar.gz  images/test  labels/test
sha256sum rainyped_*.tar.gz > SHA256SUMS.txt
```

### 步骤 4：上传

命令行一行上传整个目录：

```bash
huggingface-cli upload <用户名>/RainyPed-5K ./rainyped_*.tar.gz --repo-type dataset
huggingface-cli upload <用户名>/RainyPed-5K ./SHA256SUMS.txt --repo-type dataset
```

或用 Python API（适合断点续传和脚本化）：

```python
from huggingface_hub import hf_hub_upload
for f in ["rainyped_train.tar.gz", "rainyped_val.tar.gz", "rainyped_test.tar.gz", "SHA256SUMS.txt"]:
    hf_hub_upload(f, repo_id="<用户名>/RainyPed-5K", repo_type="dataset")
```

### 步骤 5：写 Dataset Card

在 HF 仓库放一个 `README.md`，用 YAML front matter 声明任务与许可证：

```yaml
---
license: cc-by-4.0
task_categories:
  - object-detection
language:
  - en
size_categories:
  - 1K<n<10K
---

# RainyPed-5K

5000 张雨天行人检测图像，详见 https://github.com/<用户名>/RainyPed-5K
```

### 步骤 6：使用者如何加载

```python
from huggingface_hub import hf_hub_download
path = hf_hub_download(
    repo_id="<用户名>/RainyPed-5K",
    filename="rainyped_train.tar.gz",
    repo_type="dataset",
)
```

或用 `datasets` 库直接加载（若按图片目录组织）：

```python
from datasets import load_dataset
ds = load_dataset("<用户名>/RainyPed-5K")
```

---

## 4. 方案 B：GitHub Releases（打包分卷）

### 步骤 1：本地打包

```bash
tar -czf rainyped_train.tar.gz images/train labels/train
tar -czf rainyped_val.tar.gz   images/val   labels/val
tar -czf rainyped_test.tar.gz  images/test  labels/test
sha256sum rainyped_*.tar.gz > SHA256SUMS.txt
```

若单个包接近 2 GiB，用 `zip` 分卷：

```bash
zip -r -s 1500m rainyped_train.zip images/train labels/train
```

### 步骤 2：创建 Release 并上传

网页方式：仓库右侧 `Releases` → `Draft a new release` → 填 tag（如 `v1.0`）→ 拖拽 tar.gz 上传 → Publish。

命令行方式（需安装 GitHub CLI 并登录）：

```bash
gh release create v1.0 \
  rainyped_train.tar.gz rainyped_val.tar.gz rainyped_test.tar.gz SHA256SUMS.txt \
  --title "RainyPed-5K v1.0" --notes "5000 rainy-day pedestrian images"
```

### 步骤 3：使用者下载

```bash
wget https://github.com/<用户名>/RainyPed-5K/releases/download/v1.0/rainyped_train.tar.gz
tar -xzf rainyped_train.tar.gz
sha256sum -c SHA256SUMS.txt    # 校验完整性
```

> 提示：Release 的下载流量不计入配额，这是它相比 LFS 的最大优势。但 Release 里的文件不参与 git 版本历史，更新数据需要发新 Release。

---

## 5. 方案 C：Git LFS（谨慎使用）

仅在数据必须与代码一起做版本管理时使用。

```bash
git lfs install                       # 一次性安装
git lfs track "*.jpg" "*.png"         # 跟踪大文件，写入 .gitattributes
git add .gitattributes
git add images/ labels/
git commit -m "Add dataset via LFS"
git push
```

**三个必须注意的坑**：

1. **先打包再上 LFS**：逐个跟踪 5000 张小图片会产生 5000 个指针文件，克隆时并发请求海量对象，非常慢。把数据打成一个 `dataset.tar` 再让 LFS 跟踪它，效率高得多。
2. **额度会耗尽**：免费账号只有 10 GiB 存储 + 10 GiB/月流量。额度用尽后，别人 clone 下来的 `dataset.tar` 是一个几百字节的指针文本，不是真数据。
3. **推错无法轻易撤销**：一旦把大文件误提交进普通 Git 历史，即使后续删除，历史里的 blob 仍在，仓库体积不会变小。推送前先用 `du -sh images/` 确认大小，并用 `.gitignore` 排除数据目录。

清理误提交的大文件需要重写历史：

```bash
git filter-repo --path images --invert-paths   # rewrite 后需强制推送，谨慎
```

---

## 6. 方案 D：网盘兜底

把分卷压缩包上传到百度网盘 / 阿里云盘 / Google Drive，在 README 中给出分享链接、提取码和 SHA256 校验值。适合国内用户快速下载，但链接可能失效，建议同时保留方案 A 或 B 作为长期归档。

---

## 7. README 中的下载章节模板

中文：

```markdown
## 数据集获取

完整数据集（5000 张图像及标注）托管在 Hugging Face：

- 训练集：https://huggingface.co/datasets/<用户名>/RainyPed-5K/resolve/main/rainyped_train.tar.gz
- 验证集：.../rainyped_val.tar.gz
- 测试集：.../rainyped_test.tar.gz
- 校验文件：.../SHA256SUMS.txt

下载后校验：`sha256sum -c SHA256SUMS.txt`

本 GitHub 仓库仅包含代码、标注示例与文档。
```

英文：

```markdown
## Obtaining the dataset

The full dataset (5,000 images and annotations) is hosted on Hugging Face:

- Train: https://huggingface.co/datasets/<username>/RainyPed-5K/resolve/main/rainyped_train.tar.gz
- Val: .../rainyped_val.tar.gz
- Test: .../rainyped_test.tar.gz
- Checksums: .../SHA256SUMS.txt

Verify with `sha256sum -c SHA256SUMS.txt` after downloading.

This GitHub repository contains code, sample annotations and documentation only.
```

---

## 8. 上传前避坑清单

- [ ] 用 `du -sh images/` 统计实际体积，据此选方案
- [ ] 在 `.gitignore` 中排除 `images/`、`*.tar.gz`，避免误提交
- [ ] 数据打包后生成 `SHA256SUMS.txt`，方便他人校验
- [ ] 打包使用 `tar -czf` 保留目录结构（`images/train` 与 `labels/train` 一一对应）
- [ ] 在数据集卡与论文中同时给出 DOI 或稳定链接（可用 Zenodo 申请 DOI）
- [ ] 确认 LICENSE 与图像来源授权一致
- [ ] 保留 GitHub 仓库轻量，让 clone 速度保持在秒级
