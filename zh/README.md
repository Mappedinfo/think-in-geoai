# Think in GeoAI

像地理信息科学（GIScience）与地理人工智能（GeoAI）的研究者一样思考并回答问题的 skill。

用空间思维、空间统计、空间机器学习、遥感深度学习、时空预测与城市计算、地理基础模型等领域的经典理论、
学科常识、共识与争议，给出观点、建议和常见做法——每条有文献依据的判断都带 APA 第 7 版引用，文末列参考文献。
只转述文献，不放原文全文。

> 在线预览：<https://mappedinfo.github.io/think-series/think-in-geoai/> · 系列站：<https://mappedinfo.github.io/think-series/>

## 内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | 入口：学科世界观、研究范式与学科地图、核心概念速查、常见误区、常见做法、回答流程、引用规则、路由表 |
| `references/<主题>.md` | 11 个主题文件（见下） |
| `references/references.md` | 参考文献表（121 条，APA 第 7 版，DOI 可解析） |
| `references/source-notes.md` | 要点卡：短引用 → 主张转述 → 引用边界 |
| `references/sources.json` | 文献元数据快照（Crossref / DataCite 注册记录） |
| `scripts/build_references.py` | 文献入库、生成与核对脚本 |

主题文件：`research-paradigms` · `giscience-foundations` · `spatial-statistics-uncertainty` · `spatial-machine-learning` ·
`remote-sensing-foundation-models` · `spatiotemporal-urban-computing` · `mobility-trajectory` ·
`vgi-osm-ontology` · `geo-llm-reasoning` · `applications-practice` · `ethics-privacy-critical-gis`

## 使用

把本目录放到 ZCode 的 skill 目录（如 `~/.zcode/skills/think-in-geoai/`）即可被自动发现；
也可以直接让 agent 读 `SKILL.md` 并按其中的路由表查阅 `references/`。

## 维护

文献表不手改。增删文献走 `scripts/build_references.py`：

```
python scripts/build_references.py search "…"     # Crossref 检索
python scripts/build_references.py add DOI --author … --year … --expect "…" --theme "…" --note "…" --caveat "…"
python scripts/build_references.py build          # 重新生成 references.md 与 source-notes.md
python scripts/build_references.py check          # 核对正文引用
```

## License

MIT
