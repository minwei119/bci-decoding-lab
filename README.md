# BCI Decoding Lab

从 IT 背景转型脑机接口 / 情感计算的**神经解码**练习项目。目标：用公开数据集，一步步练到"能做跨被试解码"的行业稀缺水平。

## 解码专精路径

| 段位 | 主题 | 数据集 | 状态 |
|---|---|---|---|
| **L1** | 传统解码（CSP + 黎曼） | BCI Competition IV-2a（免申请） | ✅ 见 `notebooks/01_l1_csp_vs_riemann.ipynb` |
| **L2** | 深度学习解码（EEGNet / Braindecode） | 同 L1 | 待做 |
| **L3** | 情绪 / 多模态解码（GNN） | SEED / DEAP（需申请或用镜像） | 待做 |
| **L4** | 跨被试迁移（域适应）★ 杀手锏 | 同 L1（leave-one-subject-out） | 待做 |
| **L5** | 序列解码（意念打字 / 说话） | 公开语音/手写想象集 | 复现/理解 |

## 在云平台运行（推荐）

本项目设计为在云端 notebook 平台直接运行，本地无需配置环境。

**平台选择**（任选其一）：

| 平台 | 免费 GPU | 国内可直接访问 | 适合 |
|---|---|---|---|
| Google Colab | 有 | 需科学上网 | 首选，和 GitHub 集成最好 |
| Kaggle Notebooks | 有（30h/周） | 需科学上网 | 备选 |
| 百度 AI Studio | 有 | ✅ 可 | 国内首选 |
| 阿里云 PAI-DSW | 付费/试用 | ✅ 可 | 长期/重活 |

**Colab 运行步骤**：
1. 打开 https://colab.research.google.com/ → `GitHub` 标签页 → 填入本仓库地址 → 选 `notebooks/01_l1_csp_vs_riemann.ipynb`。
2. **取消第 2 个 cell 里 `%pip install` 那行的注释**并运行（云端需现装依赖）。
3. L2 起需要 GPU：菜单 `代码执行程序 → 更改运行时类型 → GPU`。
4. 依次运行各 cell。第一次会自动下载 BCI IV-2a 数据（几百 MB）。

> 数据下载到云端临时存储，断开会清空。想缓存可挂载 Google Drive（Colab）或用平台自带持久盘。

## 本地运行（可选）

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1            # Windows PowerShell
pip install -r requirements.txt
jupyter lab notebooks/01_l1_csp_vs_riemann.ipynb
```

建议先只跑 3 个被试验证流程，再放开到 9 人。

## 你应该看到的结果（心里有数）

- 左右手二分类：**CSP+LDA 约 70–85%**，**黎曼常略高且更稳**。
- 被试之间差异大（有的 >85%，有的接近 60%）——这个"参差"就是 **个体差异**，即 L4 要攻克的核心难题。

## 数据集获取备忘

- **BCI Competition IV**（L1/L2/L4）：https://www.bbci.de/competition/iv/ ，或直接用 MOABB 自动下载，**免申请**。
- **SEED**（L3，上交）：https://bcmi.sjtu.edu.cn/home/seed/ ，需签学术协议申请。
- **DEAP**（L3）：https://www.eecs.qmul.ac.uk/mmv/datasets/deap/ ，**需学术机构在职身份**。
- 无学术身份时，情绪数据集可先用 Kaggle / Hugging Face 上的公开镜像过渡。
