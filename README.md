# Daoism-RAG

> 道教典籍 RAG 參考實作 · Reference RAG pipeline for Taoist canon

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

## 🎯 為什麼需要

通用 LLM 對冷門經文常常幻覺。RAG（Retrieval-Augmented Generation）把模型「綁」回真實典籍，**回答品質提升 30-50%**。

本 Repo 提供：
- 預處理好的道教典籍 embedding（含《道藏》《雲笈七籤》《靈寶玉鑑》等）
- 兩種向量資料庫範例（Qdrant / pgvector）
- 與 Daoism-Qwen3 整合的範例

## 🚀 快速開始

```bash
git clone https://github.com/Daoism-AI/Daoism-RAG
cd Daoism-RAG
pip install -r requirements.txt
docker compose up -d  # 啟動 Qdrant + Daoism-Qwen3 vLLM
python examples/chat_with_rag.py "解釋《度人經》的「赤明開圖」"
```

## 🏗 架構

```
User Query
    ↓
[Embedding] (Gemini text-embedding-004 / OpenAI emb-3-small)
    ↓
[Vector DB] (Qdrant / pgvector)
    ↓ top-5 chunks
[Daoism-Qwen3-14B-AWQ] + retrieved context
    ↓
Response with citation
```

## 📚 預處理資料

| Dataset | 條目 | 來源 | embedding |
|---------|------|------|-----------|
| `daoism-canon` | ~50k chunks | 道藏 + 雲笈七籤 + 靈寶玉鑑 + 其他典籍 | 768-d Gemini emb-004 |
| `daoism-rituals` | ~3k chunks | 科儀文獻 | 768-d |
| `daoism-deities` | ~1k chunks | 神祇條目（含台灣本土）| 768-d |
| `daoism-papers` | ~10k chunks | 學術論文摘要 | 768-d |

下載：
```python
from datasets import load_dataset
ds = load_dataset("lius-cc/daoism-rag-canon")
```

## 🔌 與其他模型整合

```python
from daoism_rag import DaoismRAG

# 預設配 Daoism-Qwen3
rag = DaoismRAG()

# 或接你的模型
rag = DaoismRAG(
    model="gpt-4",  # OpenAI-compatible
    api_base="http://localhost:8000/v1",
)

answer, citations = rag.ask("三清的關係？")
print(answer)
print("引用：", citations)
```

## ⚠️ 紅線

RAG 不改變紅線：醫療/命名/墓地/科儀執行/法事金額仍引導至專業道長。

## 📜 License

Apache 2.0

---

**Daoism-AI Organization** · [GitHub](https://github.com/Daoism-AI) · [HuggingFace](https://huggingface.co/lius-cc) · [Website](https://lius.cc)
