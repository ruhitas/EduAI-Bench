# EduAI-Bench — Reviewer package

Companion artifacts for the manuscript *EduAI-Bench: A Reproducible Evaluation Framework for Multimodal LLMs on Turkish University Entrance Exams (YKS/ÖSYM)*.

**Author:** Ruhi Taş — Department of Software Engineering, OSTIM Technical University, Ankara, Türkiye

## Reconstruct the benchmark (no PDFs in this repo)

1. Download official booklets + answer keys from ÖSYM:
   - 2025: https://www.osym.gov.tr/2025yks-tyt-ayt-ve-ydt-temel-soru-kitapciklari-ve-cevap-anahtarlari
   - 2026: https://www.osym.gov.tr/2026yks-tyt-ayt-ve-ydt-temel-soru-kitapciklari-ve-cevap-anahtarlari
2. Run the extraction pipeline in `01_parser/parse_osym_booklets.py` (alias of `pipeline.py`).
3. Match crops to `question_metadata.csv` / `answer_keys.csv` identifiers.
4. Score models with prompts `prompt_A.txt` (no subject) and `prompt_B.txt` (with subject).
5. Export results to the schema in `02_benchmark_schema/` and run `04_analysis`.

**ÖSYM retains copyright.** Do **not** commit or redistribute booklet PDFs or crop images.

## Layout

| Path | Contents |
|------|----------|
| `benchmark_manifest.json` | Provenance, composition, ÖSYM URLs |
| `question_metadata.csv` | 278 question IDs + subject/year/exam metadata |
| `answer_keys.csv` | Gold A–E keys aligned to question IDs |
| `prompt_A.txt` / `prompt_B.txt` | Vision MCQ prompt slots |
| `01_parser/` | `parse_osym_booklets.py` |
| `02_benchmark_schema/` | Export schema |
| `03_prompts/` | JSON prompt catalog |
| `04_analysis/` | `benchmark_analysis` package |
| `05_sample_records/` | 5 redacted scored rows (no images) |

## Source booklets and composition

Both **2025** and **2026** ÖSYM YKS booklets were digitized and used as source material (582 scheduled crops). Ranking tables use the released analysis export (`N_q` = 278).

| Source | Exam | Digitized crops | In analysis export |
|--------|------|-----------------|--------------------|
| 2025 YKS | TYT | 125 | 112 |
| 2025 YKS | AYT | 166 | 166 |
| 2026 YKS | TYT | 125 | — |
| 2026 YKS | AYT | 166 | — |
| **Total** | | **582** | **278** |

## Analysis quick start

```bash
cd 04_analysis
py -3.11 -m pip install -r requirements.txt
py -3.11 -m benchmark_analysis.run_all --input path/to/results.json --output out --n-options 5 --dpi 300
```

## Citation

Please cite the EduAI-Bench manuscript and ÖSYM source pages when using this package.
