---
title: Organic Interposer (有機中介層)
type: concept
created: 2026-05-12
updated: 2026-05-12
tags:
  - 先進封裝
  - 中介層
  - 材料
sources:
  - "[[先進封裝技術YouTube解析]]"
---

# Organic Interposer (有機中介層)

以有機材料（通常為高密度 RDL 重佈線層）取代矽晶圓或玻璃作為 2.5D/3D 封裝的中介層，在效能與成本之間取得平衡。

## 中介層材料比較

| 特性 | Si Interposer | Organic Interposer | Glass Interposer |
|------|--------------|-------------------|-----------------|
| 成本 | 高 | 低~中 | 中 |
| 佈線精度 | 最高 (L/S ~2µm) | 中 (~5µm) | 高 |
| CTE 匹配 | 與晶片最佳 | 與PCB較佳 | 居中 |
| 大面積可行性 | 受限於晶圓尺寸 | 可做大 | 可做大 |
| 量產成熟度 | 最成熟 | 中 | 早期 |

## 在 CoPoS 中的角色

[[CoPoS]] 的方形面板中介層有兩種材料路線：
1. **玻璃面板** → 搭配 [[Glass Core Substrate]] 技術
2. **有機面板** → 即 Organic Interposer 路線

台積電同時探索兩條路線，最終可能依應用需求差異化選用。

## Samsung 的 I-CubeR

Samsung 的 I-CubeR（all-organic RDL interposer）是目前 Organic Interposer 最具代表性的量產方案，代表一種更低成本的分層產品策略。

## 技術挑戰

- 佈線精度不及矽中介層，限制高階 AI 晶片應用
- 大面積有機中介層的翹曲控制（CTE 不匹配 with [[EMC Mold]]）
- 訊號完整性在超高速傳輸場景下的限制

## 台灣供應鏈關聯

Organic Interposer 主要與 PCB / 載板廠商的能力高度相關：

- [[欣興]]（3037）：高階 ABF 布局最完整，具備類載板技術
- 臻鼎-KY（4958）：高階 PCB、類載板技術
- [[長興材料]]（1717）：有機封裝材料供應商，已打入台積電供應鏈
