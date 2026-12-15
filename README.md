# RainyPed-5K：雨天行人检测数据集

> **English version:** [README_en.md](README_en.md)

> RainyPed-5K is a pedestrian detection dataset designed for rainy-day scenarios. It contains **5,000 images** collected under diverse rain intensities, lighting conditions and urban scenes, with bounding-box annotations for pedestrian instances.

---

## 1. 数据集简介

雨天是自动驾驶、智能监控和机器人感知中最具挑战性的场景之一。雨丝遮挡、镜头水渍、地面反光、低照度以及行人撑伞/穿雨衣导致的轮廓变化，都会显著降低常规行人检测器的性能。

**RainyPed-5K** 面向上述问题构建，专注于**雨天环境下的行人检测**任务。数据集共包含 5,000 张图像，覆盖不同雨量、昼夜时段和典型城市场景，并提供统一格式的行人边界框标注，可用于：

- 雨天/恶劣天气下的行人检测模型训练与评测
- 检测模型的域自适应（domain adaptation）与鲁棒性研究
- 图像去雨 + 检测联合方法的研究
- 小目标、遮挡目标检测的算法验证

> ⚠️ **使用说明**：本文为数据集说明模板。标注为「【待填写】」的字段请根据数据集的实际情况补充后再上传 GitHub。文中给出的划分比例、类别定义和标注规范为建议值，可按需调整。

---

## 数据集获取 / Download

完整数据集（5000 张图像及标注）体量较大，不适合直接放进 Git 仓库，托管在专门的数据平台：

- 训练集：`https://huggingface.co/datasets/【待填写用户名】/RainyPed-5K/resolve/main/rainyped_train.tar.gz`
- 验证集：`https://huggingface.co/datasets/【待填写用户名】/RainyPed-5K/resolve/main/rainyped_val.tar.gz`
- 测试集：`https://huggingface.co/datasets/【待填写用户名】/RainyPed-5K/resolve/main/rainyped_test.tar.gz`
- 校验文件：`https://huggingface.co/datasets/【待填写用户名】/RainyPed-5K/resolve/main/SHA256SUMS.txt`

下载后执行 `sha256sum -c SHA256SUMS.txt` 校验完整性。本 GitHub 仓库仅包含代码、标注示例与文档。

> 数据集上传方案、平台限制与完整操作步骤见 [UPLOAD_GUIDE.md](UPLOAD_GUIDE.md)；针对本数据集 2.3 GB 体积的上传流程见 [UPLOAD_2.3GB.md](UPLOAD_2.3GB.md)；将 test / train / val 三个文件夹分别上传至 GitHub Releases 的操作见 [UPLOAD_FOLDERS.md](UPLOAD_FOLDERS.md)；Windows + Git Bash 环境下的逐步操作见 [UPLOAD_GITBASH.md](UPLOAD_GITBASH.md)。

---

## 2. 数据集统计

| 项目 | 说明 |
| --- | --- |
| 图像总数 | 5,000 张 |
| 任务类型 | 目标检测（行人） |
| 类别数 | 1 类：`pedestrian`（行人） |
| 标注框总数 | 【待填写】 |
| 图像分辨率 | 【待填写，例如 1920×1080 / 640×480，或"分辨率不一"】 |
| 数据来源 | 【待填写，例如：自有采集 / 公开数据集筛选 / 网络爬取，并注明遵循的授权条款】 |
| 采集设备 | 【待填写，例如：车载摄像头、固定监控、手机】 |
| 时间跨度 | 【待填写】 |

### 2.1 场景与条件分布（请按实际情况填写）

| 维度 | 类别 | 图像数量 | 占比 |
| --- | --- | --- | --- |
| 雨量 | 小雨 / 中雨 / 大雨 | 【待填写】 | 【待填写】 |
| 时段 | 白天 / 黄昏 / 夜间 | 【待填写】 | 【待填写】 |
| 场景 | 街道 / 路口 / 人行横道 / 校园 / 停车场 等 | 【待填写】 | 【待填写】 |
| 视角 | 车载前视 / 监控俯视 / 手持 | 【待填写】 | 【待填写】 |

### 2.2 数据集划分

默认按 **7:2:1** 划分（可按实际修改）：

| 子集 | 图像数量 | 用途 |
| --- | --- | --- |
| `train` | 3,500 | 模型训练 |
| `val` | 1,000 | 超参数选择与训练中验证 |
| `test` | 500 | 最终评测（建议仅使用一次） |

> 若采用其他划分方式，请同步修改 `data.yaml` 中的路径配置。

---

## 3. 目录结构

```text
RainyPed-5K/
├── README.md                 # 中文说明
├── README_en.md              # 英文说明
├── UPLOAD_GUIDE.md           # 大数据集上传指南
├── UPLOAD_2.3GB.md           # 2.3 GB 数据集上传操作清单
├── UPLOAD_FOLDERS.md         # 三个文件夹分别上传操作
├── LICENSE
├── data.yaml                 # YOLO 格式数据集配置
├── images/
│   ├── train/                # 3,500 张训练图像
│   ├── val/                  # 1,000 张验证图像
│   └── test/                 # 500 张测试图像
├── labels/
│   ├── train/                # 与 images/train 一一对应的 .txt 标注
│   ├── val/
│   └── test/
├── annotations/              # 可选：VOC XML / COCO JSON 等其他格式
│   └── instances_test.json
└── scripts/
    └── split_dataset.py      # 可选：数据集划分脚本
```

每张图像 `images/<split>/<image_id>.jpg` 对应一个同名的标注文件 `labels/<split>/<image_id>.txt`。

---

## 4. 标注格式

### 4.1 YOLO 格式（默认）

每行代表一个行人目标，格式为：

```text
<class_id> <x_center> <y_center> <width> <height>
```

- `class_id`：类别索引，行人统一为 `0`
- `x_center, y_center, width, height`：均归一化到 `[0, 1]` 区间，相对于图像宽高

**示例**：图像尺寸 640×480，行人框左上角 (120, 80)、右下角 (280, 400)：

```text
0 0.312500 0.500000 0.250000 0.666667
```

计算过程：`x_center = 200/640`，`y_center = 240/480`，`width = 160/640`，`height = 320/480`。

### 4.2 标注规范（建议，请按实际标注规则修改）

- 仅标注**可见像素高度 ≥ 【待填写，如 20】 像素**的行人；
- 遮挡行人按**可见区域**标注；严重遮挡（可见比例 < 【待填写，如 30%】）可不标注；
- 不标注海报、广告牌、雕像等行人形状的非真实人体；
- 骑电动车/自行车的人【建议：计入 / 不计入，请明确说明】；
- 边界框应紧贴行人外轮廓，包含雨伞等随身遮挡物【请按实际情况说明】。

### 4.3 质量检查

建议采用双人交叉校验：随机抽取 【待填写，如 10%】 的图像复标，要求标注框 IoU ≥ 【待填写，如 0.8】；不一致样本由第三人仲裁后入库。

---

## 5. 使用方法

### 5.1 配置文件 `data.yaml`

```yaml
path: ./RainyPed-5K
train: images/train
val: images/val
test: images/test

nc: 1
names:
  0: pedestrian
```

### 5.2 加载与训练示例（Ultralytics YOLO）

```bash
pip install ultralytics
```

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
model.train(data="data.yaml", epochs=100, imgsz=640)
metrics = model.val(data="data.yaml", split="test")
print(metrics.box.map50, metrics.box.map)
```

### 5.3 转换为 COCO 格式（可选）

若需 COCO 评测，可使用 `scripts/` 下的转换脚本（【待填写脚本名称与用法】），输出 `annotations/instances_{split}.json`。

---

## 6. 评测指标与基线

建议统一报告以下指标：

- `Precision`、`Recall`
- `mAP@0.5`
- `mAP@0.5:0.95`

**基线结果**（请填入自己实验的结果）：

| 模型 | 输入尺寸 | mAP@0.5 | mAP@0.5:0.95 | 备注 |
| --- | --- | --- | --- | --- |
| YOLOv8n | 640 | 【待填写】 | 【待填写】 | 在 test 子集上评测 |
| Faster R-CNN | — | 【待填写】 | 【待填写】 |  |
| 【待填写】 |  |  |  |  |

---

## 7. 已知局限

- 场景与采集设备有限，模型在极端暴雨、夜间无照明或雪天等条件下的泛化能力有待验证；
- 雨量等级为人工判定，可能存在主观差异；
- 部分目标存在运动模糊，标注框位置存在少量像素级误差；
- 数据集不含视频时序信息，不支持基于跟踪的方法评测。

---

## 8. 许可与引用

### 许可协议

【待填写，建议选择其中之一并在此处写明】

- `CC BY 4.0`：允许任意使用（含商用）并需署名；
- `CC BY-NC-SA 4.0`：仅限非商业用途，衍生作品需保持一致署名。

> 注意：若图像来源于公开数据集或第三方平台，请在此说明原始授权条款及本数据集的再分发依据，避免侵权。

### 引用

如果使用本数据集，请引用：

```bibtex
@misc{rainyped5k_2026,
  title  = {RainyPed-5K: A Pedestrian Detection Dataset for Rainy Scenarios},
  author = {【待填写作者】},
  year   = {2026},
  url    = {https://github.com/【待填写用户名】/RainyPed-5K}
}
```

---

## 9. 更新日志

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| v1.0 | 2026-12-14 | 初始版本：5,000 张图像及行人框标注 |

---

## 10. 反馈与贡献

- 发现标注错误或图像问题，欢迎通过 **Issues** 反馈，并附上图像文件名与问题描述；
- 欢迎通过 **Pull Request** 贡献格式转换脚本、基线结果或文档改进；
- 联系邮箱：【待填写（可选）】。

---

## 上传 GitHub 前检查清单

- [ ] 替换所有「【待填写】」占位内容
- [ ] 确认图像与标注文件的命名一一对应
- [ ] 确认 LICENSE 与图像来源授权一致
- [ ] 检查单文件大小与仓库容量（大文件建议使用 Git LFS）
- [ ] 在 `.gitignore` 中排除临时文件与缓存
- [ ] 本地运行一遍 `data.yaml` 示例，确认路径可用
