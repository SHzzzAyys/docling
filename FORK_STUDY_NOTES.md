# Fork 研究笔记 — Docling

> 本文件是 fork 所有者（@SHzzzAyys）的研究记录，**非上游内容**。上游说明见 [README.md](./README.md)。

## 为什么 fork

评估为 paper_extractor 的「速度/质量中间档」PDF 解析后端，介于 PyMuPDF（快）与 MinerU（高质量）之间。

## 做了什么

- 独立 venv 装 docling，CPU 上对同一篇 26 页论文实测。
- 三方对比（同硬件同 PDF）：

  | | PyMuPDF | Docling | MinerU |
  |---|---|---|---|
  | 耗时 | <1s | **~87–106s** | ~9min |
  | 图注命中 | 0 | **11–12** | 6 |
  | 首次下载 | 0 | ~150MB | ~1.5GB |

- **已接入 paper_extractor**：作为 `--backend docling`（子进程隔离 + 失败降级）。
- 关键坑：`hf-mirror.com` 现已 308 重定向回 `huggingface.co`（不再做镜像），直连 HF 反而可用。

## 结论

87 秒拿到接近 MinerU 的图注/分节能力，是日常快速 + 比 pymupdf 强一档的折中选择。
