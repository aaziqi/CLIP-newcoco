# CLIP 多模态检索与演示

本项目基于 CLIP（Contrastive Language–Image Pretraining）构建图文向量索引，实现“文搜图”和“图搜图”的多模态检索，并提供 Notebook 实验与简易网页模板用于展示与交互。目录包含示例数据集、索引文件、前端模板及实验记录图片。

## 项目亮点
- 文搜图与图搜图：将文本或图片映射到同一向量空间，支持相似度检索。
- 可复用索引：提供 `vector.index`（FAISS 索引），加速检索与演示。
- 网页演示模板：`code/templates/index.html` 可作为简单的演示入口（或结合 Gradio/Flask）。
- Notebook 上手：`f1.ipynb` 等笔记本涵盖数据处理、向量构建与检索示例。

## 目录结构
- `code/`
  - `.gradio/`：Gradio 运行时文件（如 `certificate.pem`）
  - `templates/index.html`：演示页面模板
  - `uploads/`：交互上传样例
  - `blob.jpg`：样例图片
  - `f1.ipynb`：主实验 Notebook
- `date/val2017/`：COCO 验证集样例图片（用于检索样例与展示）
- `vector.index`：已构建的图文向量索引（FAISS）
- `论文图/`：项目相关示意图（CLIP 结构、索引结构、流程图等）

## 快速开始
1. 环境准备（建议 Python 3.9+）：
   - 基础库：`pip install numpy pillow tqdm`
   - 检索库：`pip install faiss-cpu`（或根据平台安装对应 FAISS）
   - 可选：选择你的 CLIP 实现并安装（如 OpenAI CLIP 或 OpenCLIP）
   - 前端演示：`pip install gradio`（如需快速搭建交互界面）
2. 打开并运行 Notebook：
   - 在 `code/f1.ipynb` 中按顺序运行，生成或加载向量索引，进行文本/图片检索示例。
3. 检索演示思路：
   - 文搜图：对输入文本进行编码 → 与索引内图片向量计算相似度 → 返回 Top-K 图片。
   - 图搜图：对输入图片进行编码 → 在索引中进行最近邻搜索 → 返回相似图片。
4. 网页模板：
   - `code/templates/index.html` 展示基本结构，可结合 Gradio/Flask 提供交互上传与结果展示。

## 数据与索引
- `date/val2017/` 存放样例图片。实际使用可替换为你的业务数据集。
- `vector.index` 为已构建的向量索引（基于 FAISS）。你可以在 Notebook 中重新训练或更新该索引。

## 使用建议
- 大文件管理：若需提交大量图片或索引，请考虑使用 Git LFS 管理二进制与数据文件。
- 隐私合规：公开仓库前确保数据具备合法授权；敏感信息需脱敏或移除。
- 复现路径：建议在 Notebook 中记录数据来源与预处理流程，便于他人复现与扩展。

## 参考
- CLIP 论文与开源实现（OpenAI CLIP / OpenCLIP）
- FAISS 向量检索库（Facebook AI Research）

---
本仓库用于课程与项目演示，欢迎提出 Issue 交流优化与应用。