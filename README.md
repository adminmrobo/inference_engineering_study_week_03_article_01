**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 추론 엔지니어링 스터디 3주차 · 논문 1 — 번개 어텐션 (FlashAttention)

![번개 어텐션 표지](assets/img/cover_03_960.webp)

> 계산을 줄이지 않고도, 어텐션을 몇 배 빠르게 만들 수 있을까?

박사 · 조수(하루) · 초파리 연구원 · 주판봇, 연구실 네 캐릭터가 진행하는 **FlashAttention 논문 인터랙티브 해설**입니다. 설치할 것 없이 브라우저에서 바로 엽니다.

- **바로 읽기:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/
- **해설 페이지:** [`03_flash_attention.html`](03_flash_attention.html)
- **원문:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 무엇을 배우나

| 절 | 내용 | 직접 해 보기 |
|---|---|---|
| 1 질문 | 근사 어텐션은 왜 실제로 빨라지지 않았나 — 메모리 계층(SRAM 19TB/s vs HBM 1.5TB/s) | — |
| 2 방법 | 블록 나누기 → K·V 올리기 → Q 돌며 계산 → 노트로 합치기 → 역방향 다시 계산 | 단계 버튼 |
| 결과 ① | 창고 왕복 Θ(Nd+N²) → Θ(N²d²/M), 그림 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | 왕복 계산기 · 쟁반 나르기 |
| 결과 ② | 온라인 소프트맥스(m, ℓ)로 쪼개도 답이 똑같다 — 정확한 어텐션 | 블록 소프트맥스 실험 |
| 결과 ③ | BERT·GPT-2 학습 속도, 긴 문맥(Path-X 61.4), 표 20·21 벤치마크 | 길이별 시간·메모리 그래프 |
| 모형 실험실 | 몰아 하기 → 쟁반 나누기 → 다시 계산을 하나씩 켜기 | 블록 크기 슬라이더 |
| 대결 | FLOP가 적은 쪽이 더 빠를까? (판정: 원문 실측값) | 예측 → 결과 보기 |

페이지 끝에는 **지식 색인**(검색·미니 그래프)과 **온톨로지·서지 꾸러미**(JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS를 ZIP 하나로)가 있습니다.

## 정확성 표시

- 논문 수치는 원문 그대로 옮겼습니다(반올림하지 않음). 화면에 `원문` 칩으로 표시합니다.
- 시뮬레이션·계산기 상수·예시 점수는 설명용 모형이며, 캔버스에 노란 도장을 찍었습니다.
- 이 해설은 2022년 arXiv v2와 A100 등 당시 GPU 기준입니다. 이후 개정판·후속 연구는 다루지 않습니다.

## 저장소 구조

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pages로 열기

Settings → Pages → Source를 **Deploy from a branch**, Branch를 **main / (root)** 로 두면 위 주소로 공개됩니다. 로컬에서는 `index.html`을 더블클릭해도 됩니다.

## 이 페이지 인용하기

> 안상선 (2026). 번개 어텐션 — 창고를 덜 오가면 빨라진다 (FlashAttention 논문 해설). 추론 엔지니어링 스터디 3주차 논문 1, v1.0.

## 저작권

- 글 · 안상선 ((주)M-Robo 대표) — [소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 캐릭터 박사 · 조수 · 초파리 연구원 · 주판봇 © 안상선
- 논문 내용·그림·표의 저작권은 원저자에게 있으며, 이 저장소는 학습용 해설입니다.

---

<a id="en"></a>

# Inference Engineering Study, Week 3 · Paper 1 — Lightning Attention (FlashAttention)

![Lightning Attention cover](assets/img/cover_03_960.webp)

> Without computing less, can we make attention many times faster?

This is an **interactive explainer of the FlashAttention paper**, presented by four characters from the lab: the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot. Nothing to install; open it directly in your browser.

- **Read now:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html
- **Explainer page:** [`03_flash_attention.html`](03_flash_attention.en.html)
- **Original paper:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Languages

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as-is.
- Add `?lang=en` (and similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## What you'll learn

| Section | Content | Try it yourself |
|---|---|---|
| 1 Question | Why didn't approximate attention actually get faster? — the memory hierarchy (SRAM 19TB/s vs HBM 1.5TB/s) | — |
| 2 Method | Split into blocks → load K·V → loop over Q and compute → merge with running statistics → recompute in the backward pass | Step buttons |
| Result ① | Warehouse round trips Θ(Nd+N²) → Θ(N²d²/M); Figure 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Round-trip calculator · tray carrying |
| Result ② | Even when split with online softmax (m, ℓ), the answer is identical — exact attention | Block softmax experiment |
| Result ③ | BERT·GPT-2 training speed, long context (Path-X 61.4), Tables 20·21 benchmarks | Graphs of time and memory by length |
| Model Lab | Batch the work → split into trays → turn on recomputation one at a time | Block size slider |
| Showdown | Does the one with fewer FLOPs run faster? (Verdict: the paper's measured values) | Predict → Show result |

At the end of the page are the **Knowledge index** (search and a mini graph) and the **Ontology & bibliography package** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS in a single ZIP).

## Accuracy notes

- Paper numbers are carried over exactly as published (not rounded). They are marked with a `Paper` chip on screen.
- Simulations, calculator constants, and example scores are illustrative models, and the canvas is stamped with a yellow mark.
- 이 해설은 2022년 arXiv v2와 A100 등 당시 GPU 기준입니다. 이후 개정판·후속 연구는 다루지 않습니다.

## Repository structure

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Open with GitHub Pages

Set Settings → Pages → Source to **Deploy from a branch** and Branch to **main / (root)**, and it will be published at the address above. Locally, you can simply double-click `index.html`.

## Cite this page

> Ahn Sangsun (2026). Lightning Attention — fewer trips to the warehouse makes it faster (FlashAttention paper explainer). Inference Engineering Study, Week 3 Paper 1, v1.0.

## Copyright

- Written by Ahn Sangsun (CEO, M-Robo Inc.) — [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Characters Doctor · Assistant · Fruit Fly Researcher · AbaBot © Ahn Sangsun
- Copyright of the paper's text, figures, and tables belongs to the original authors; this repository is a learning explainer.

---

<a id="zh"></a>

# 推理工程学习小组第 3 周 · 论文 1 — 闪电注意力 (FlashAttention)

![闪电注意力封面](assets/img/cover_03_960.webp)

> 不减少计算量，能否让注意力快上好几倍？

由博士、助手（Haru）、果蝇研究员、算盘宝四个实验室角色主讲的 **FlashAttention 论文交互式解读**。无需安装，直接在浏览器中打开。

- **直接阅读：** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html
- **解读页面：** [`03_flash_attention.html`](03_flash_attention.zh.html)
- **原文：** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 语言

本系列可以以韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 能学到什么

| 节 | 内容 | 亲自尝试 |
|---|---|---|
| 1 问题 | 近似注意力为什么没有真正变快 — 内存层级（SRAM 19TB/s 对 HBM 1.5TB/s） | — |
| 2 方法 | 分块 → 把 K·V 搬上来 → 循环 Q 进行计算 → 用笔记合并 → 反向重新计算 | 步骤按钮 |
| 结果 ① | 仓库往返 Θ(Nd+N²) → Θ(N²d²/M)，图 2：40.3 → 4.4 GB，41.7 → 7.3 ms | 往返计算器 · 搬托盘 |
| 结果 ② | 即使用在线 softmax(m, ℓ) 分块，答案也完全相同 — 精确注意力 | 分块 softmax 实验 |
| 结果 ③ | BERT·GPT-2 训练速度、长上下文（Path-X 61.4）、表 20·21 基准测试 | 各长度的时间·内存图 |
| 模型实验室 | 合并运算 → 切分托盘 → 逐一开启重新计算 | 块大小滑块 |
| 对决 | FLOP 少的一方会更快吗？（判定：原文实测值） | 预测 → 查看结果 |

页面末尾有**知识索引**（搜索·迷你图谱）和**本体·文献包**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包成一个 ZIP）。

## 准确性标记

- 论文数值按原文照录（未做四舍五入）。页面以 `原文` 标签标示。
- 模拟、计算器常数和示例分数为说明用模型，画布上已盖上黄色印章。
- 이 해설은 2022년 arXiv v2와 A100 등 당시 GPU 기준입니다. 이후 개정판·후속 연구는 다루지 않습니다.

## 仓库结构

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## 通过 GitHub Pages 打开

在 Settings → Pages → Source 中选择 **Deploy from a branch**，Branch 设为 **main / (root)**，即可在上述地址公开。本地也可直接双击 `index.html` 打开。

## 引用本页

> 安相善 (2026). 闪电注意力 — 减少仓库往返就会变快（FlashAttention 论文解读）. 推理工程学习小组第 3 周论文 1, v1.0.

## 版权

- 文章 · 安相善（M-Robo 公司 CEO） — [简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 角色博士 · 助手 · 果蝇研究员 · 算盘宝 © 安相善
- 论文内容、图和表的版权归原作者所有，本仓库为学习用解读。

---

<a id="ja"></a>

# 推論エンジニアリングスタディ3週目 · 論文1 — 稲妻アテンション (FlashAttention)

![稲妻アテンション表紙](assets/img/cover_03_960.webp)

> 計算を減らさなくても、アテンションを何倍も速くできるのか？

博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボット、研究室の4人のキャラクターが進める **FlashAttention論文のインタラクティブ解説**です。インストール不要で、ブラウザからすぐ開けます。

- **すぐ読む:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html
- **解説ページ:** [`03_flash_attention.html`](03_flash_attention.ja.html)
- **原文:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 何を学ぶか

| 節 | 内容 | 自分でやってみる |
|---|---|---|
| 1 質問 | 近似アテンションはなぜ実際には速くならなかったのか — メモリ階層（SRAM 19TB/s vs HBM 1.5TB/s） | — |
| 2 方法 | ブロックに分ける → K·Vを持ち上げる → Qをめぐって計算 → メモで合わせる → 逆方向は計算し直す | ステップボタン |
| 結果① | 倉庫の往復 Θ(Nd+N²) → Θ(N²d²/M)、図2: 40.3 → 4.4 GB、41.7 → 7.3 ms | 往復計算機 · お盆運び |
| 結果② | オンラインソフトマックス(m, ℓ)で分割しても答えは同じ — 厳密なアテンション | ブロックソフトマックス実験 |
| 結果③ | BERT·GPT-2の学習速度、長い文脈（Path-X 61.4）、表20·21のベンチマーク | 長さ別の時間·メモリのグラフ |
| モデル実験室 | まとめて処理 → お盆に分ける → 再計算を一つずつオンにする | ブロックサイズのスライダー |
| 対決 | FLOPが少ない方が速いのか？（判定: 原文の実測値） | 予測 → 結果を見る |

ページの最後には**知識索引**（検索・ミニグラフ）と**オントロジー·書誌パッケージ**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RISをZIP一つに）があります。

## 正確性の表示

- 論文の数値は原文のまま移しました（丸めていません）。画面には`原文`のチップで表示します。
- シミュレーション・計算機の定数・例示のスコアは説明用のモデルで、キャンバスに黄色のスタンプを押しています。
- 이 해설은 2022년 arXiv v2와 A100 등 당시 GPU 기준입니다. 이후 개정판·후속 연구는 다루지 않습니다.

## リポジトリの構成

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pagesで開く

Settings → Pages → Sourceを **Deploy from a branch**、Branchを **main / (root)** にすると上のアドレスで公開されます。ローカルでは`index.html`をダブルクリックしても開けます。

## このページを引用する

> 安相善 (2026). 稲妻アテンション — 倉庫を減らせば速くなる（FlashAttention論文解説）. 推論エンジニアリングスタディ3週目 論文1, v1.0.

## 著作権

- 記事 · 安相善（株式会社M-Robo 代表） — [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- キャラクター 博士 · 助手 · ショウジョウバエ研究員 · アバボット © 安相善
- 論文の内容・図・表の著作権は原著者にあり、このリポジトリは学習用の解説です。

---

<a id="uz"></a>

# Inference Engineering study 3-hafta · 1-maqola — Chaqmoq attention (FlashAttention)

![Chaqmoq attention muqovasi](assets/img/cover_03_960.webp)

> Hisoblashni kamaytirmasdan ham e'tiborni bir necha marta tezlashtirish mumkinmi?

Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot — laboratoriyaning toʻrt qahramoni olib boradigan **FlashAttention maqolasi interaktiv izohi**. Oʻrnatish shart emas, brauzerda darhol ochiladi.

- **Darhol oʻqish:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html
- **Izoh sahifasi:** [`03_flash_attention.html`](03_flash_attention.uz.html)
- **Asl matn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Nimalarni oʻrganasiz

| Boʻlim | Mazmun | Oʻzingiz sinab koʻring |
|---|---|---|
| 1 Savol | Yaqinlashuvchi attention nega haqiqatda tezlashmadi — xotira qatlamlari (SRAM 19TB/s va HBM 1.5TB/s) | — |
| 2 Usul | Blokka boʻlish → K·V ni olib kelish → Q ni aylanib hisoblash → yigʻindi daftariga birlashtirish → orqaga qaytishda qayta hisoblash | Bosqich tugmalari |
| Natija ① | Ombor gidi Θ(Nd+N²) → Θ(N²d²/M), 2-rasm: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Gidi hisoblagich · sinchli tashish |
| Natija ② | Onlayn softmax (m, ℓ) bilan boʻlganda ham javob bir xil — aniq attention | Blokli softmax tajribasi |
| Natija ③ | BERT·GPT-2 oʻqitish tezligi, uzun kontekst (Path-X 61.4), 20- va 21-jadval benchmarklari | Uzunlik boʻyicha vaqt va xotira grafiklari |
| Model laboratoriyasi | Yigʻish → kosalarni boʻlish → qayta hisoblashni bittadan yoqish | Blok oʻlchami sürgichi |
| Bellashuv | FLOP kam boʻlgan tez boʻladimi? (Hukm: asl matndagi oʻlchov) | Bashorat → natijani koʻrish |

Sahifa oxirida **bilimlar indeksi** (qidiruv · mini-graf) va **ontologiya va bibliografiya toʻplami** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP ichida) bor.

## Aniqlik belgisi

- Maqola raqamlari asl holicha olingan (yaxlitlanmagan). Ekranda `asl matn` belgisi bilan koʻrsatiladi.
- Simulyatsiya, hisoblagich doimiylari va namunaviy ballar tushuntirish uchun modeldir va kanvasda sariq muhr bilan belgilangan.
- 이 해설은 2022년 arXiv v2와 A100 등 당시 GPU 기준입니다. 이후 개정판·후속 연구는 다루지 않습니다.

## Repozitoriy tuzilishi

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pages orqali ochish

Settings → Pages → Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib qoʻysangiz, yuqoridagi manzilda ochiq boʻladi. Mahalliy holatda `index.html` ni ikki marta bosish ham yetarli.

## Bu sahifani iqtibos keltirish

> Ahn Sangsun (2026). Chaqmoq attention — omborga kamroq borib tez boʻlish (FlashAttention maqolasi izohi). Inference Engineering study 3-hafta, 1-maqola, v1.0.

## Mualliflik huquqi

- Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) — [Tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Qahramonlar Doktor · yordamchi · Meva pashshasi tadqiqotchisi · AbaBot © Ahn Sangsun
- Maqola mazmuni, rasm va jadvallarning mualliflik huquqi asl mualliflarga tegishli. Bu repozitoriy oʻquv maqsadidagi izohdir.

---

<a id="ru"></a>

# Учебный курс по инженерии инференса, статья 1 · Молниеносное внимание (FlashAttention)

![Обложка «Молниеносное внимание»](assets/img/cover_03_960.webp)

> Можно ли в несколько раз ускорить внимание, не сокращая вычислений?

**Интерактивный разбор статьи о FlashAttention**, который ведут четыре персонажа лаборатории: Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Ничего устанавливать не нужно, откройте прямо в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html
- **Страница разбора:** [`03_flash_attention.html`](03_flash_attention.ru.html)
- **Оригинал:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Языки

Эту серию можно читать на корейском языке (оригинал) и в шести иностранных переводах.

- Как выбрать: нажмите поле выбора языка 🌐 в верхнем меню или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в этом языке. Если вы зашли по адресу перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Что узнаете

| Раздел | Содержание | Попробуйте сами |
|---|---|---|
| 1 Вопрос | Почему приближённое внимание на практике не стало быстрее — иерархия памяти (SRAM 19 ТБ/с против HBM 1,5 ТБ/с) | — |
| 2 Метод | Разбиение на блоки → загрузка K и V → проход по Q и вычисление → объединение статистик → пересчёт в обратном проходе | Кнопки шагов |
| Результат ① | Обращения к памяти Θ(Nd+N²) → Θ(N²d²/M), рисунок 2: 40,3 → 4,4 ГБ, 41,7 → 7,3 мс | Калькулятор обращений · перенос подносов |
| Результат ② | Разбиение с онлайн-софтмаксом (m, ℓ) даёт тот же ответ — точное внимание | Эксперимент с блочным softmax |
| Результат ③ | Скорость обучения BERT и GPT-2, длинный контекст (Path-X 61,4), бенчмарки из таблиц 20 и 21 | Графики времени и памяти по длине последовательности |
| Модельная лаборатория | Собрать вместе → разделить на подносы → включать пересчёт по одному | Ползунок размера блока |
| Поединок | Быстрее ли тот, у кого меньше FLOP? (Вердикт: измерения из статьи) | Прогноз → показать результат |

В конце страницы есть **указатель знаний** (поиск и мини-граф) и **пакет онтологии и библиографии** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS в одном ZIP).

## Пометки о точности

- Данные статьи перенесены как есть (без округления). На экране они помечены чипом `Оригинал`.
- Симуляции, константы калькуляторов и примерные баллы — учебные модели, на холсте стоит жёлтая метка.
- 이 해설은 2022년 arXiv v2와 A100 등 당시 GPU 기준입니다. 이후 개정판·후속 연구는 다루지 않습니다.

## Структура репозитория

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Открыть через GitHub Pages

Settings → Pages → Source — **Deploy from a branch**, Branch — **main / (root)**. После этого страница будет доступна по адресу выше. Локально можно просто дважды щёлкнуть `index.html`.

## Процитировать эту страницу

> Ан Сансун (2026). Молниеносное внимание — меньше обращений к хранилищу, быстрее работа (разбор статьи FlashAttention). Учебный курс по инженерии инференса, 3-я неделя, статья 1, v1.0.

## Авторские права

- Текст · Ан Сансун (генеральный директор M-Robo) — [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Персонажи Доктор, ассистент, Исследователь-дрозофила и АбаБот © Ан Сансун
- Авторские права на содержание, рисунки и таблицы статьи принадлежат её авторам. Этот репозиторий — учебный разбор.

---

<a id="vi"></a>

# Nghiên cứu suy luận kỹ thuật tuần 3 · Bài báo 1 — Chú ý chớp nhoáng (FlashAttention)

![Ảnh bìa Chú ý chớp nhoáng](assets/img/cover_03_960.webp)

> Không giảm phép tính, liệu chú ý có thể nhanh hơn nhiều lần?

Đây là **trang giải thích bài báo FlashAttention có tính tương tác**, do bốn nhân vật của phòng thí nghiệm — Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot — dẫn dắt. Không cần cài đặt gì, mở trực tiếp trên trình duyệt.

- **Đọc ngay:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html
- **Trang giải thích:** [`03_flash_attention.html`](03_flash_attention.vi.html)
- **Nguyên văn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Ngôn ngữ

Chuỗi này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Mục | Nội dung | Tự làm thử |
|---|---|---|
| 1 Câu hỏi | Vì sao chú ý xấp xỉ không thực sự nhanh hơn — phân tầng bộ nhớ (SRAM 19TB/s so với HBM 1.5TB/s) | — |
| 2 Phương pháp | Chia khối → đưa K·V lên → vòng Q để tính → gộp bằng ghi chú → tính lại khi lan truyền ngược | Nút từng bước |
| Kết quả ① | Đi lại kho Θ(Nd+N²) → Θ(N²d²/M), hình 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Máy tính đi lại · Bưng khay |
| Kết quả ② | Chia nhỏ bằng softmax trực tuyến (m, ℓ) vẫn cho cùng đáp án — chú ý chính xác | Thí nghiệm softmax theo khối |
| Kết quả ③ | Tốc độ huấn luyện BERT·GPT-2, ngữ cảnh dài (Path-X 61.4), điểm chuẩn bảng 20·21 | Đồ thị thời gian·bộ nhớ theo độ dài |
| Thang kỹ thuật | Gom lại → chia khay → bật lại việc tính toán từng cái một | Thanh trượt kích thước khối |
| Đối đầu | Ít FLOP hơn thì có nhanh hơn không? (Phán quyết: số đo thực tế của bài báo) | Dự đoán → Xem kết quả |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·đồ thị mini) và **Gói bản thể học·thư mục** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS gộp trong một ZIP).

## Ký hiệu độ chính xác

- Số liệu của bài báo được chép nguyên văn (không làm tròn). Trên màn hình hiển thị bằng nhãn `nguyên văn`.
- Mô phỏng, hằng số máy tính và điểm ví dụ là mô hình minh họa, trên canvas được đóng dấu vàng.
- 이 해설은 2022년 arXiv v2와 A100 등 당시 GPU 기준입니다. 이후 개정판·후속 연구는 다루지 않습니다.

## Cấu trúc kho lưu trữ

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Mở bằng GitHub Pages

Đặt Settings → Pages → Source là **Deploy from a branch**, Branch là **main / (root)** thì sẽ công khai ở địa chỉ trên. Chạy cục bộ có thể nhấp đúp `index.html`.

## Trích dẫn trang này

> Ahn Sangsun (2026). Chú ý chớp nhoáng — đi lại kho ít hơn thì nhanh hơn (Giải thích bài báo FlashAttention). Bài báo 1 tuần 3 nghiên cứu suy luận kỹ thuật, v1.0.

## Bản quyền

- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) — [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Nhân vật Tiến sĩ · Trợ lý · Nhà nghiên cứu Ruồi giấm · AbaBot © Ahn Sangsun
- Bản quyền nội dung, hình và bảng của bài báo thuộc về tác giả gốc; kho lưu trữ này là giải thích phục vụ học tập.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Inference Engineering Study, Week 3 · Paper 1 — Lightning Attention (FlashAttention)

![Lightning Attention cover](assets/img/cover_03_960.webp)

> Without computing less, can we make attention many times faster?

This is an **interactive explainer of the FlashAttention paper**, presented by four characters from the lab: the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot. Nothing to install; open it directly in your browser.

- **Read now:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html
- **Explainer page:** [`03_flash_attention.html`](03_flash_attention.en.html)
- **Original paper:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Languages

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as-is.
- Add `?lang=en` (and similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## What you'll learn

| Section | Content | Try it yourself |
|---|---|---|
| 1 Question | Why didn't approximate attention actually get faster? — the memory hierarchy (SRAM 19TB/s vs HBM 1.5TB/s) | — |
| 2 Method | Split into blocks → load K·V → loop over Q and compute → merge with running statistics → recompute in the backward pass | Step buttons |
| Result ① | Warehouse round trips Θ(Nd+N²) → Θ(N²d²/M); Figure 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Round-trip calculator · tray carrying |
| Result ② | Even when split with online softmax (m, ℓ), the answer is identical — exact attention | Block softmax experiment |
| Result ③ | BERT·GPT-2 training speed, long context (Path-X 61.4), Tables 20·21 benchmarks | Graphs of time and memory by length |
| Model Lab | Batch the work → split into trays → turn on recomputation one at a time | Block size slider |
| Showdown | Does the one with fewer FLOPs run faster? (Verdict: the paper's measured values) | Predict → Show result |

At the end of the page are the **Knowledge index** (search and a mini graph) and the **Ontology & bibliography package** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS in a single ZIP).

## Accuracy notes

- Paper numbers are carried over exactly as published (not rounded). They are marked with a `Paper` chip on screen.
- Simulations, calculator constants, and example scores are illustrative models, and the canvas is stamped with a yellow mark.
- This commentary is based on the 2022 arXiv v2 version and on GPUs of that period, such as the A100. It does not cover later revised editions or follow-up studies.

## Repository structure

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Open with GitHub Pages

Set Settings → Pages → Source to **Deploy from a branch** and Branch to **main / (root)**, and it will be published at the address above. Locally, you can simply double-click `index.html`.

## Cite this page

> Ahn Sangsun (2026). Lightning Attention — fewer trips to the warehouse makes it faster (FlashAttention paper explainer). Inference Engineering Study, Week 3 Paper 1, v1.0.

## Copyright

- Written by Ahn Sangsun (CEO, M-Robo Inc.) — [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Characters Doctor · Assistant · Fruit Fly Researcher · AbaBot © Ahn Sangsun
- Copyright of the paper's text, figures, and tables belongs to the original authors; this repository is a learning explainer.

---

<a id="en"></a>

# Inference Engineering Study, Week 3 · Paper 1 — Lightning Attention (FlashAttention)

![Lightning Attention cover](assets/img/cover_03_960.webp)

> Without computing less, can we make attention many times faster?

This is an **interactive explainer of the FlashAttention paper**, presented by four characters from the lab: the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot. Nothing to install; open it directly in your browser.

- **Read now:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html
- **Explainer page:** [`03_flash_attention.html`](03_flash_attention.en.html)
- **Original paper:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Languages

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as-is.
- Add `?lang=en` (and similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## What you'll learn

| Section | Content | Try it yourself |
|---|---|---|
| 1 Question | Why didn't approximate attention actually get faster? — the memory hierarchy (SRAM 19TB/s vs HBM 1.5TB/s) | — |
| 2 Method | Split into blocks → load K·V → loop over Q and compute → merge with running statistics → recompute in the backward pass | Step buttons |
| Result ① | Warehouse round trips Θ(Nd+N²) → Θ(N²d²/M); Figure 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Round-trip calculator · tray carrying |
| Result ② | Even when split with online softmax (m, ℓ), the answer is identical — exact attention | Block softmax experiment |
| Result ③ | BERT·GPT-2 training speed, long context (Path-X 61.4), Tables 20·21 benchmarks | Graphs of time and memory by length |
| Model Lab | Batch the work → split into trays → turn on recomputation one at a time | Block size slider |
| Showdown | Does the one with fewer FLOPs run faster? (Verdict: the paper's measured values) | Predict → Show result |

At the end of the page are the **Knowledge index** (search and a mini graph) and the **Ontology & bibliography package** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS in a single ZIP).

## Accuracy notes

- Paper numbers are carried over exactly as published (not rounded). They are marked with a `Paper` chip on screen.
- Simulations, calculator constants, and example scores are illustrative models, and the canvas is stamped with a yellow mark.
- This commentary is based on the 2022 arXiv v2 version and on GPUs of that period, such as the A100. It does not cover later revised editions or follow-up studies.

## Repository structure

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Open with GitHub Pages

Set Settings → Pages → Source to **Deploy from a branch** and Branch to **main / (root)**, and it will be published at the address above. Locally, you can simply double-click `index.html`.

## Cite this page

> Ahn Sangsun (2026). Lightning Attention — fewer trips to the warehouse makes it faster (FlashAttention paper explainer). Inference Engineering Study, Week 3 Paper 1, v1.0.

## Copyright

- Written by Ahn Sangsun (CEO, M-Robo Inc.) — [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Characters Doctor · Assistant · Fruit Fly Researcher · AbaBot © Ahn Sangsun
- Copyright of the paper's text, figures, and tables belongs to the original authors; this repository is a learning explainer.

---

<a id="zh"></a>

# 推理工程学习小组第 3 周 · 论文 1 — 闪电注意力 (FlashAttention)

![闪电注意力封面](assets/img/cover_03_960.webp)

> 不减少计算量，能否让注意力快上好几倍？

由博士、助手（Haru）、果蝇研究员、算盘宝四个实验室角色主讲的 **FlashAttention 论文交互式解读**。无需安装，直接在浏览器中打开。

- **直接阅读：** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html
- **解读页面：** [`03_flash_attention.html`](03_flash_attention.zh.html)
- **原文：** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 语言

本系列可以以韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 能学到什么

| 节 | 内容 | 亲自尝试 |
|---|---|---|
| 1 问题 | 近似注意力为什么没有真正变快 — 内存层级（SRAM 19TB/s 对 HBM 1.5TB/s） | — |
| 2 方法 | 分块 → 把 K·V 搬上来 → 循环 Q 进行计算 → 用笔记合并 → 反向重新计算 | 步骤按钮 |
| 结果 ① | 仓库往返 Θ(Nd+N²) → Θ(N²d²/M)，图 2：40.3 → 4.4 GB，41.7 → 7.3 ms | 往返计算器 · 搬托盘 |
| 结果 ② | 即使用在线 softmax(m, ℓ) 分块，答案也完全相同 — 精确注意力 | 分块 softmax 实验 |
| 结果 ③ | BERT·GPT-2 训练速度、长上下文（Path-X 61.4）、表 20·21 基准测试 | 各长度的时间·内存图 |
| 模型实验室 | 合并运算 → 切分托盘 → 逐一开启重新计算 | 块大小滑块 |
| 对决 | FLOP 少的一方会更快吗？（判定：原文实测值） | 预测 → 查看结果 |

页面末尾有**知识索引**（搜索·迷你图谱）和**本体·文献包**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包成一个 ZIP）。

## 准确性标记

- 论文数值按原文照录（未做四舍五入）。页面以 `原文` 标签标示。
- 模拟、计算器常数和示例分数为说明用模型，画布上已盖上黄色印章。
- This commentary is based on the 2022 arXiv v2 version and on GPUs of that period, such as the A100. It does not cover later revised editions or follow-up studies.

## 仓库结构

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## 通过 GitHub Pages 打开

在 Settings → Pages → Source 中选择 **Deploy from a branch**，Branch 设为 **main / (root)**，即可在上述地址公开。本地也可直接双击 `index.html` 打开。

## 引用本页

> 安相善 (2026). 闪电注意力 — 减少仓库往返就会变快（FlashAttention 论文解读）. 推理工程学习小组第 3 周论文 1, v1.0.

## 版权

- 文章 · 安相善（M-Robo 公司 CEO） — [简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 角色博士 · 助手 · 果蝇研究员 · 算盘宝 © 安相善
- 论文内容、图和表的版权归原作者所有，本仓库为学习用解读。

---

<a id="ja"></a>

# 推論エンジニアリングスタディ3週目 · 論文1 — 稲妻アテンション (FlashAttention)

![稲妻アテンション表紙](assets/img/cover_03_960.webp)

> 計算を減らさなくても、アテンションを何倍も速くできるのか？

博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボット、研究室の4人のキャラクターが進める **FlashAttention論文のインタラクティブ解説**です。インストール不要で、ブラウザからすぐ開けます。

- **すぐ読む:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html
- **解説ページ:** [`03_flash_attention.html`](03_flash_attention.ja.html)
- **原文:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 何を学ぶか

| 節 | 内容 | 自分でやってみる |
|---|---|---|
| 1 質問 | 近似アテンションはなぜ実際には速くならなかったのか — メモリ階層（SRAM 19TB/s vs HBM 1.5TB/s） | — |
| 2 方法 | ブロックに分ける → K·Vを持ち上げる → Qをめぐって計算 → メモで合わせる → 逆方向は計算し直す | ステップボタン |
| 結果① | 倉庫の往復 Θ(Nd+N²) → Θ(N²d²/M)、図2: 40.3 → 4.4 GB、41.7 → 7.3 ms | 往復計算機 · お盆運び |
| 結果② | オンラインソフトマックス(m, ℓ)で分割しても答えは同じ — 厳密なアテンション | ブロックソフトマックス実験 |
| 結果③ | BERT·GPT-2の学習速度、長い文脈（Path-X 61.4）、表20·21のベンチマーク | 長さ別の時間·メモリのグラフ |
| モデル実験室 | まとめて処理 → お盆に分ける → 再計算を一つずつオンにする | ブロックサイズのスライダー |
| 対決 | FLOPが少ない方が速いのか？（判定: 原文の実測値） | 予測 → 結果を見る |

ページの最後には**知識索引**（検索・ミニグラフ）と**オントロジー·書誌パッケージ**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RISをZIP一つに）があります。

## 正確性の表示

- 論文の数値は原文のまま移しました（丸めていません）。画面には`原文`のチップで表示します。
- シミュレーション・計算機の定数・例示のスコアは説明用のモデルで、キャンバスに黄色のスタンプを押しています。
- This commentary is based on the 2022 arXiv v2 version and on GPUs of that period, such as the A100. It does not cover later revised editions or follow-up studies.

## リポジトリの構成

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pagesで開く

Settings → Pages → Sourceを **Deploy from a branch**、Branchを **main / (root)** にすると上のアドレスで公開されます。ローカルでは`index.html`をダブルクリックしても開けます。

## このページを引用する

> 安相善 (2026). 稲妻アテンション — 倉庫を減らせば速くなる（FlashAttention論文解説）. 推論エンジニアリングスタディ3週目 論文1, v1.0.

## 著作権

- 記事 · 安相善（株式会社M-Robo 代表） — [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- キャラクター 博士 · 助手 · ショウジョウバエ研究員 · アバボット © 安相善
- 論文の内容・図・表の著作権は原著者にあり、このリポジトリは学習用の解説です。

---

<a id="uz"></a>

# Inference Engineering study 3-hafta · 1-maqola — Chaqmoq attention (FlashAttention)

![Chaqmoq attention muqovasi](assets/img/cover_03_960.webp)

> Hisoblashni kamaytirmasdan ham e'tiborni bir necha marta tezlashtirish mumkinmi?

Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot — laboratoriyaning toʻrt qahramoni olib boradigan **FlashAttention maqolasi interaktiv izohi**. Oʻrnatish shart emas, brauzerda darhol ochiladi.

- **Darhol oʻqish:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html
- **Izoh sahifasi:** [`03_flash_attention.html`](03_flash_attention.uz.html)
- **Asl matn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Nimalarni oʻrganasiz

| Boʻlim | Mazmun | Oʻzingiz sinab koʻring |
|---|---|---|
| 1 Savol | Yaqinlashuvchi attention nega haqiqatda tezlashmadi — xotira qatlamlari (SRAM 19TB/s va HBM 1.5TB/s) | — |
| 2 Usul | Blokka boʻlish → K·V ni olib kelish → Q ni aylanib hisoblash → yigʻindi daftariga birlashtirish → orqaga qaytishda qayta hisoblash | Bosqich tugmalari |
| Natija ① | Ombor gidi Θ(Nd+N²) → Θ(N²d²/M), 2-rasm: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Gidi hisoblagich · sinchli tashish |
| Natija ② | Onlayn softmax (m, ℓ) bilan boʻlganda ham javob bir xil — aniq attention | Blokli softmax tajribasi |
| Natija ③ | BERT·GPT-2 oʻqitish tezligi, uzun kontekst (Path-X 61.4), 20- va 21-jadval benchmarklari | Uzunlik boʻyicha vaqt va xotira grafiklari |
| Model laboratoriyasi | Yigʻish → kosalarni boʻlish → qayta hisoblashni bittadan yoqish | Blok oʻlchami sürgichi |
| Bellashuv | FLOP kam boʻlgan tez boʻladimi? (Hukm: asl matndagi oʻlchov) | Bashorat → natijani koʻrish |

Sahifa oxirida **bilimlar indeksi** (qidiruv · mini-graf) va **ontologiya va bibliografiya toʻplami** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP ichida) bor.

## Aniqlik belgisi

- Maqola raqamlari asl holicha olingan (yaxlitlanmagan). Ekranda `asl matn` belgisi bilan koʻrsatiladi.
- Simulyatsiya, hisoblagich doimiylari va namunaviy ballar tushuntirish uchun modeldir va kanvasda sariq muhr bilan belgilangan.
- This commentary is based on the 2022 arXiv v2 version and on GPUs of that period, such as the A100. It does not cover later revised editions or follow-up studies.

## Repozitoriy tuzilishi

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pages orqali ochish

Settings → Pages → Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib qoʻysangiz, yuqoridagi manzilda ochiq boʻladi. Mahalliy holatda `index.html` ni ikki marta bosish ham yetarli.

## Bu sahifani iqtibos keltirish

> Ahn Sangsun (2026). Chaqmoq attention — omborga kamroq borib tez boʻlish (FlashAttention maqolasi izohi). Inference Engineering study 3-hafta, 1-maqola, v1.0.

## Mualliflik huquqi

- Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) — [Tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Qahramonlar Doktor · yordamchi · Meva pashshasi tadqiqotchisi · AbaBot © Ahn Sangsun
- Maqola mazmuni, rasm va jadvallarning mualliflik huquqi asl mualliflarga tegishli. Bu repozitoriy oʻquv maqsadidagi izohdir.

---

<a id="ru"></a>

# Учебный курс по инженерии инференса, статья 1 · Молниеносное внимание (FlashAttention)

![Обложка «Молниеносное внимание»](assets/img/cover_03_960.webp)

> Можно ли в несколько раз ускорить внимание, не сокращая вычислений?

**Интерактивный разбор статьи о FlashAttention**, который ведут четыре персонажа лаборатории: Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Ничего устанавливать не нужно, откройте прямо в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html
- **Страница разбора:** [`03_flash_attention.html`](03_flash_attention.ru.html)
- **Оригинал:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Языки

Эту серию можно читать на корейском языке (оригинал) и в шести иностранных переводах.

- Как выбрать: нажмите поле выбора языка 🌐 в верхнем меню или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в этом языке. Если вы зашли по адресу перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Что узнаете

| Раздел | Содержание | Попробуйте сами |
|---|---|---|
| 1 Вопрос | Почему приближённое внимание на практике не стало быстрее — иерархия памяти (SRAM 19 ТБ/с против HBM 1,5 ТБ/с) | — |
| 2 Метод | Разбиение на блоки → загрузка K и V → проход по Q и вычисление → объединение статистик → пересчёт в обратном проходе | Кнопки шагов |
| Результат ① | Обращения к памяти Θ(Nd+N²) → Θ(N²d²/M), рисунок 2: 40,3 → 4,4 ГБ, 41,7 → 7,3 мс | Калькулятор обращений · перенос подносов |
| Результат ② | Разбиение с онлайн-софтмаксом (m, ℓ) даёт тот же ответ — точное внимание | Эксперимент с блочным softmax |
| Результат ③ | Скорость обучения BERT и GPT-2, длинный контекст (Path-X 61,4), бенчмарки из таблиц 20 и 21 | Графики времени и памяти по длине последовательности |
| Модельная лаборатория | Собрать вместе → разделить на подносы → включать пересчёт по одному | Ползунок размера блока |
| Поединок | Быстрее ли тот, у кого меньше FLOP? (Вердикт: измерения из статьи) | Прогноз → показать результат |

В конце страницы есть **указатель знаний** (поиск и мини-граф) и **пакет онтологии и библиографии** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS в одном ZIP).

## Пометки о точности

- Данные статьи перенесены как есть (без округления). На экране они помечены чипом `Оригинал`.
- Симуляции, константы калькуляторов и примерные баллы — учебные модели, на холсте стоит жёлтая метка.
- This commentary is based on the 2022 arXiv v2 version and on GPUs of that period, such as the A100. It does not cover later revised editions or follow-up studies.

## Структура репозитория

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Открыть через GitHub Pages

Settings → Pages → Source — **Deploy from a branch**, Branch — **main / (root)**. После этого страница будет доступна по адресу выше. Локально можно просто дважды щёлкнуть `index.html`.

## Процитировать эту страницу

> Ан Сансун (2026). Молниеносное внимание — меньше обращений к хранилищу, быстрее работа (разбор статьи FlashAttention). Учебный курс по инженерии инференса, 3-я неделя, статья 1, v1.0.

## Авторские права

- Текст · Ан Сансун (генеральный директор M-Robo) — [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Персонажи Доктор, ассистент, Исследователь-дрозофила и АбаБот © Ан Сансун
- Авторские права на содержание, рисунки и таблицы статьи принадлежат её авторам. Этот репозиторий — учебный разбор.

---

<a id="vi"></a>

# Nghiên cứu suy luận kỹ thuật tuần 3 · Bài báo 1 — Chú ý chớp nhoáng (FlashAttention)

![Ảnh bìa Chú ý chớp nhoáng](assets/img/cover_03_960.webp)

> Không giảm phép tính, liệu chú ý có thể nhanh hơn nhiều lần?

Đây là **trang giải thích bài báo FlashAttention có tính tương tác**, do bốn nhân vật của phòng thí nghiệm — Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot — dẫn dắt. Không cần cài đặt gì, mở trực tiếp trên trình duyệt.

- **Đọc ngay:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html
- **Trang giải thích:** [`03_flash_attention.html`](03_flash_attention.vi.html)
- **Nguyên văn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Ngôn ngữ

Chuỗi này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Mục | Nội dung | Tự làm thử |
|---|---|---|
| 1 Câu hỏi | Vì sao chú ý xấp xỉ không thực sự nhanh hơn — phân tầng bộ nhớ (SRAM 19TB/s so với HBM 1.5TB/s) | — |
| 2 Phương pháp | Chia khối → đưa K·V lên → vòng Q để tính → gộp bằng ghi chú → tính lại khi lan truyền ngược | Nút từng bước |
| Kết quả ① | Đi lại kho Θ(Nd+N²) → Θ(N²d²/M), hình 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Máy tính đi lại · Bưng khay |
| Kết quả ② | Chia nhỏ bằng softmax trực tuyến (m, ℓ) vẫn cho cùng đáp án — chú ý chính xác | Thí nghiệm softmax theo khối |
| Kết quả ③ | Tốc độ huấn luyện BERT·GPT-2, ngữ cảnh dài (Path-X 61.4), điểm chuẩn bảng 20·21 | Đồ thị thời gian·bộ nhớ theo độ dài |
| Thang kỹ thuật | Gom lại → chia khay → bật lại việc tính toán từng cái một | Thanh trượt kích thước khối |
| Đối đầu | Ít FLOP hơn thì có nhanh hơn không? (Phán quyết: số đo thực tế của bài báo) | Dự đoán → Xem kết quả |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·đồ thị mini) và **Gói bản thể học·thư mục** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS gộp trong một ZIP).

## Ký hiệu độ chính xác

- Số liệu của bài báo được chép nguyên văn (không làm tròn). Trên màn hình hiển thị bằng nhãn `nguyên văn`.
- Mô phỏng, hằng số máy tính và điểm ví dụ là mô hình minh họa, trên canvas được đóng dấu vàng.
- This commentary is based on the 2022 arXiv v2 version and on GPUs of that period, such as the A100. It does not cover later revised editions or follow-up studies.

## Cấu trúc kho lưu trữ

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Mở bằng GitHub Pages

Đặt Settings → Pages → Source là **Deploy from a branch**, Branch là **main / (root)** thì sẽ công khai ở địa chỉ trên. Chạy cục bộ có thể nhấp đúp `index.html`.

## Trích dẫn trang này

> Ahn Sangsun (2026). Chú ý chớp nhoáng — đi lại kho ít hơn thì nhanh hơn (Giải thích bài báo FlashAttention). Bài báo 1 tuần 3 nghiên cứu suy luận kỹ thuật, v1.0.

## Bản quyền

- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) — [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Nhân vật Tiến sĩ · Trợ lý · Nhà nghiên cứu Ruồi giấm · AbaBot © Ahn Sangsun
- Bản quyền nội dung, hình và bảng của bài báo thuộc về tác giả gốc; kho lưu trữ này là giải thích phục vụ học tập.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 推理工程学习小组第 3 周 · 论文 1 — 闪电注意力 (FlashAttention)

![闪电注意力封面](assets/img/cover_03_960.webp)

> 不减少计算量，能否让注意力快上好几倍？

由博士、助手（Haru）、果蝇研究员、算盘宝四个实验室角色主讲的 **FlashAttention 论文交互式解读**。无需安装，直接在浏览器中打开。

- **直接阅读：** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html
- **解读页面：** [`03_flash_attention.html`](03_flash_attention.zh.html)
- **原文：** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 语言

本系列可以以韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 能学到什么

| 节 | 内容 | 亲自尝试 |
|---|---|---|
| 1 问题 | 近似注意力为什么没有真正变快 — 内存层级（SRAM 19TB/s 对 HBM 1.5TB/s） | — |
| 2 方法 | 分块 → 把 K·V 搬上来 → 循环 Q 进行计算 → 用笔记合并 → 反向重新计算 | 步骤按钮 |
| 结果 ① | 仓库往返 Θ(Nd+N²) → Θ(N²d²/M)，图 2：40.3 → 4.4 GB，41.7 → 7.3 ms | 往返计算器 · 搬托盘 |
| 结果 ② | 即使用在线 softmax(m, ℓ) 分块，答案也完全相同 — 精确注意力 | 分块 softmax 实验 |
| 结果 ③ | BERT·GPT-2 训练速度、长上下文（Path-X 61.4）、表 20·21 基准测试 | 各长度的时间·内存图 |
| 模型实验室 | 合并运算 → 切分托盘 → 逐一开启重新计算 | 块大小滑块 |
| 对决 | FLOP 少的一方会更快吗？（判定：原文实测值） | 预测 → 查看结果 |

页面末尾有**知识索引**（搜索·迷你图谱）和**本体·文献包**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包成一个 ZIP）。

## 准确性标记

- 论文数值按原文照录（未做四舍五入）。页面以 `原文` 标签标示。
- 模拟、计算器常数和示例分数为说明用模型，画布上已盖上黄色印章。
- 本解说基于 2022 年 arXiv v2 版本以及当时的 A100 等 GPU 条件。之后的修订版和后续研究不在讨论范围内。

## 仓库结构

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## 通过 GitHub Pages 打开

在 Settings → Pages → Source 中选择 **Deploy from a branch**，Branch 设为 **main / (root)**，即可在上述地址公开。本地也可直接双击 `index.html` 打开。

## 引用本页

> 安相善 (2026). 闪电注意力 — 减少仓库往返就会变快（FlashAttention 论文解读）. 推理工程学习小组第 3 周论文 1, v1.0.

## 版权

- 文章 · 安相善（M-Robo 公司 CEO） — [简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 角色博士 · 助手 · 果蝇研究员 · 算盘宝 © 安相善
- 论文内容、图和表的版权归原作者所有，本仓库为学习用解读。

---

<a id="en"></a>

# Inference Engineering Study, Week 3 · Paper 1 — Lightning Attention (FlashAttention)

![Lightning Attention cover](assets/img/cover_03_960.webp)

> Without computing less, can we make attention many times faster?

This is an **interactive explainer of the FlashAttention paper**, presented by four characters from the lab: the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot. Nothing to install; open it directly in your browser.

- **Read now:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html
- **Explainer page:** [`03_flash_attention.html`](03_flash_attention.en.html)
- **Original paper:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Languages

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as-is.
- Add `?lang=en` (and similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## What you'll learn

| Section | Content | Try it yourself |
|---|---|---|
| 1 Question | Why didn't approximate attention actually get faster? — the memory hierarchy (SRAM 19TB/s vs HBM 1.5TB/s) | — |
| 2 Method | Split into blocks → load K·V → loop over Q and compute → merge with running statistics → recompute in the backward pass | Step buttons |
| Result ① | Warehouse round trips Θ(Nd+N²) → Θ(N²d²/M); Figure 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Round-trip calculator · tray carrying |
| Result ② | Even when split with online softmax (m, ℓ), the answer is identical — exact attention | Block softmax experiment |
| Result ③ | BERT·GPT-2 training speed, long context (Path-X 61.4), Tables 20·21 benchmarks | Graphs of time and memory by length |
| Model Lab | Batch the work → split into trays → turn on recomputation one at a time | Block size slider |
| Showdown | Does the one with fewer FLOPs run faster? (Verdict: the paper's measured values) | Predict → Show result |

At the end of the page are the **Knowledge index** (search and a mini graph) and the **Ontology & bibliography package** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS in a single ZIP).

## Accuracy notes

- Paper numbers are carried over exactly as published (not rounded). They are marked with a `Paper` chip on screen.
- Simulations, calculator constants, and example scores are illustrative models, and the canvas is stamped with a yellow mark.
- 本解说基于 2022 年 arXiv v2 版本以及当时的 A100 等 GPU 条件。之后的修订版和后续研究不在讨论范围内。

## Repository structure

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Open with GitHub Pages

Set Settings → Pages → Source to **Deploy from a branch** and Branch to **main / (root)**, and it will be published at the address above. Locally, you can simply double-click `index.html`.

## Cite this page

> Ahn Sangsun (2026). Lightning Attention — fewer trips to the warehouse makes it faster (FlashAttention paper explainer). Inference Engineering Study, Week 3 Paper 1, v1.0.

## Copyright

- Written by Ahn Sangsun (CEO, M-Robo Inc.) — [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Characters Doctor · Assistant · Fruit Fly Researcher · AbaBot © Ahn Sangsun
- Copyright of the paper's text, figures, and tables belongs to the original authors; this repository is a learning explainer.

---

<a id="zh"></a>

# 推理工程学习小组第 3 周 · 论文 1 — 闪电注意力 (FlashAttention)

![闪电注意力封面](assets/img/cover_03_960.webp)

> 不减少计算量，能否让注意力快上好几倍？

由博士、助手（Haru）、果蝇研究员、算盘宝四个实验室角色主讲的 **FlashAttention 论文交互式解读**。无需安装，直接在浏览器中打开。

- **直接阅读：** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html
- **解读页面：** [`03_flash_attention.html`](03_flash_attention.zh.html)
- **原文：** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 语言

本系列可以以韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 能学到什么

| 节 | 内容 | 亲自尝试 |
|---|---|---|
| 1 问题 | 近似注意力为什么没有真正变快 — 内存层级（SRAM 19TB/s 对 HBM 1.5TB/s） | — |
| 2 方法 | 分块 → 把 K·V 搬上来 → 循环 Q 进行计算 → 用笔记合并 → 反向重新计算 | 步骤按钮 |
| 结果 ① | 仓库往返 Θ(Nd+N²) → Θ(N²d²/M)，图 2：40.3 → 4.4 GB，41.7 → 7.3 ms | 往返计算器 · 搬托盘 |
| 结果 ② | 即使用在线 softmax(m, ℓ) 分块，答案也完全相同 — 精确注意力 | 分块 softmax 实验 |
| 结果 ③ | BERT·GPT-2 训练速度、长上下文（Path-X 61.4）、表 20·21 基准测试 | 各长度的时间·内存图 |
| 模型实验室 | 合并运算 → 切分托盘 → 逐一开启重新计算 | 块大小滑块 |
| 对决 | FLOP 少的一方会更快吗？（判定：原文实测值） | 预测 → 查看结果 |

页面末尾有**知识索引**（搜索·迷你图谱）和**本体·文献包**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包成一个 ZIP）。

## 准确性标记

- 论文数值按原文照录（未做四舍五入）。页面以 `原文` 标签标示。
- 模拟、计算器常数和示例分数为说明用模型，画布上已盖上黄色印章。
- 本解说基于 2022 年 arXiv v2 版本以及当时的 A100 等 GPU 条件。之后的修订版和后续研究不在讨论范围内。

## 仓库结构

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## 通过 GitHub Pages 打开

在 Settings → Pages → Source 中选择 **Deploy from a branch**，Branch 设为 **main / (root)**，即可在上述地址公开。本地也可直接双击 `index.html` 打开。

## 引用本页

> 安相善 (2026). 闪电注意力 — 减少仓库往返就会变快（FlashAttention 论文解读）. 推理工程学习小组第 3 周论文 1, v1.0.

## 版权

- 文章 · 安相善（M-Robo 公司 CEO） — [简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 角色博士 · 助手 · 果蝇研究员 · 算盘宝 © 安相善
- 论文内容、图和表的版权归原作者所有，本仓库为学习用解读。

---

<a id="ja"></a>

# 推論エンジニアリングスタディ3週目 · 論文1 — 稲妻アテンション (FlashAttention)

![稲妻アテンション表紙](assets/img/cover_03_960.webp)

> 計算を減らさなくても、アテンションを何倍も速くできるのか？

博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボット、研究室の4人のキャラクターが進める **FlashAttention論文のインタラクティブ解説**です。インストール不要で、ブラウザからすぐ開けます。

- **すぐ読む:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html
- **解説ページ:** [`03_flash_attention.html`](03_flash_attention.ja.html)
- **原文:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 何を学ぶか

| 節 | 内容 | 自分でやってみる |
|---|---|---|
| 1 質問 | 近似アテンションはなぜ実際には速くならなかったのか — メモリ階層（SRAM 19TB/s vs HBM 1.5TB/s） | — |
| 2 方法 | ブロックに分ける → K·Vを持ち上げる → Qをめぐって計算 → メモで合わせる → 逆方向は計算し直す | ステップボタン |
| 結果① | 倉庫の往復 Θ(Nd+N²) → Θ(N²d²/M)、図2: 40.3 → 4.4 GB、41.7 → 7.3 ms | 往復計算機 · お盆運び |
| 結果② | オンラインソフトマックス(m, ℓ)で分割しても答えは同じ — 厳密なアテンション | ブロックソフトマックス実験 |
| 結果③ | BERT·GPT-2の学習速度、長い文脈（Path-X 61.4）、表20·21のベンチマーク | 長さ別の時間·メモリのグラフ |
| モデル実験室 | まとめて処理 → お盆に分ける → 再計算を一つずつオンにする | ブロックサイズのスライダー |
| 対決 | FLOPが少ない方が速いのか？（判定: 原文の実測値） | 予測 → 結果を見る |

ページの最後には**知識索引**（検索・ミニグラフ）と**オントロジー·書誌パッケージ**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RISをZIP一つに）があります。

## 正確性の表示

- 論文の数値は原文のまま移しました（丸めていません）。画面には`原文`のチップで表示します。
- シミュレーション・計算機の定数・例示のスコアは説明用のモデルで、キャンバスに黄色のスタンプを押しています。
- 本解说基于 2022 年 arXiv v2 版本以及当时的 A100 等 GPU 条件。之后的修订版和后续研究不在讨论范围内。

## リポジトリの構成

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pagesで開く

Settings → Pages → Sourceを **Deploy from a branch**、Branchを **main / (root)** にすると上のアドレスで公開されます。ローカルでは`index.html`をダブルクリックしても開けます。

## このページを引用する

> 安相善 (2026). 稲妻アテンション — 倉庫を減らせば速くなる（FlashAttention論文解説）. 推論エンジニアリングスタディ3週目 論文1, v1.0.

## 著作権

- 記事 · 安相善（株式会社M-Robo 代表） — [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- キャラクター 博士 · 助手 · ショウジョウバエ研究員 · アバボット © 安相善
- 論文の内容・図・表の著作権は原著者にあり、このリポジトリは学習用の解説です。

---

<a id="uz"></a>

# Inference Engineering study 3-hafta · 1-maqola — Chaqmoq attention (FlashAttention)

![Chaqmoq attention muqovasi](assets/img/cover_03_960.webp)

> Hisoblashni kamaytirmasdan ham e'tiborni bir necha marta tezlashtirish mumkinmi?

Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot — laboratoriyaning toʻrt qahramoni olib boradigan **FlashAttention maqolasi interaktiv izohi**. Oʻrnatish shart emas, brauzerda darhol ochiladi.

- **Darhol oʻqish:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html
- **Izoh sahifasi:** [`03_flash_attention.html`](03_flash_attention.uz.html)
- **Asl matn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Nimalarni oʻrganasiz

| Boʻlim | Mazmun | Oʻzingiz sinab koʻring |
|---|---|---|
| 1 Savol | Yaqinlashuvchi attention nega haqiqatda tezlashmadi — xotira qatlamlari (SRAM 19TB/s va HBM 1.5TB/s) | — |
| 2 Usul | Blokka boʻlish → K·V ni olib kelish → Q ni aylanib hisoblash → yigʻindi daftariga birlashtirish → orqaga qaytishda qayta hisoblash | Bosqich tugmalari |
| Natija ① | Ombor gidi Θ(Nd+N²) → Θ(N²d²/M), 2-rasm: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Gidi hisoblagich · sinchli tashish |
| Natija ② | Onlayn softmax (m, ℓ) bilan boʻlganda ham javob bir xil — aniq attention | Blokli softmax tajribasi |
| Natija ③ | BERT·GPT-2 oʻqitish tezligi, uzun kontekst (Path-X 61.4), 20- va 21-jadval benchmarklari | Uzunlik boʻyicha vaqt va xotira grafiklari |
| Model laboratoriyasi | Yigʻish → kosalarni boʻlish → qayta hisoblashni bittadan yoqish | Blok oʻlchami sürgichi |
| Bellashuv | FLOP kam boʻlgan tez boʻladimi? (Hukm: asl matndagi oʻlchov) | Bashorat → natijani koʻrish |

Sahifa oxirida **bilimlar indeksi** (qidiruv · mini-graf) va **ontologiya va bibliografiya toʻplami** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP ichida) bor.

## Aniqlik belgisi

- Maqola raqamlari asl holicha olingan (yaxlitlanmagan). Ekranda `asl matn` belgisi bilan koʻrsatiladi.
- Simulyatsiya, hisoblagich doimiylari va namunaviy ballar tushuntirish uchun modeldir va kanvasda sariq muhr bilan belgilangan.
- 本解说基于 2022 年 arXiv v2 版本以及当时的 A100 等 GPU 条件。之后的修订版和后续研究不在讨论范围内。

## Repozitoriy tuzilishi

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pages orqali ochish

Settings → Pages → Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib qoʻysangiz, yuqoridagi manzilda ochiq boʻladi. Mahalliy holatda `index.html` ni ikki marta bosish ham yetarli.

## Bu sahifani iqtibos keltirish

> Ahn Sangsun (2026). Chaqmoq attention — omborga kamroq borib tez boʻlish (FlashAttention maqolasi izohi). Inference Engineering study 3-hafta, 1-maqola, v1.0.

## Mualliflik huquqi

- Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) — [Tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Qahramonlar Doktor · yordamchi · Meva pashshasi tadqiqotchisi · AbaBot © Ahn Sangsun
- Maqola mazmuni, rasm va jadvallarning mualliflik huquqi asl mualliflarga tegishli. Bu repozitoriy oʻquv maqsadidagi izohdir.

---

<a id="ru"></a>

# Учебный курс по инженерии инференса, статья 1 · Молниеносное внимание (FlashAttention)

![Обложка «Молниеносное внимание»](assets/img/cover_03_960.webp)

> Можно ли в несколько раз ускорить внимание, не сокращая вычислений?

**Интерактивный разбор статьи о FlashAttention**, который ведут четыре персонажа лаборатории: Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Ничего устанавливать не нужно, откройте прямо в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html
- **Страница разбора:** [`03_flash_attention.html`](03_flash_attention.ru.html)
- **Оригинал:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Языки

Эту серию можно читать на корейском языке (оригинал) и в шести иностранных переводах.

- Как выбрать: нажмите поле выбора языка 🌐 в верхнем меню или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в этом языке. Если вы зашли по адресу перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Что узнаете

| Раздел | Содержание | Попробуйте сами |
|---|---|---|
| 1 Вопрос | Почему приближённое внимание на практике не стало быстрее — иерархия памяти (SRAM 19 ТБ/с против HBM 1,5 ТБ/с) | — |
| 2 Метод | Разбиение на блоки → загрузка K и V → проход по Q и вычисление → объединение статистик → пересчёт в обратном проходе | Кнопки шагов |
| Результат ① | Обращения к памяти Θ(Nd+N²) → Θ(N²d²/M), рисунок 2: 40,3 → 4,4 ГБ, 41,7 → 7,3 мс | Калькулятор обращений · перенос подносов |
| Результат ② | Разбиение с онлайн-софтмаксом (m, ℓ) даёт тот же ответ — точное внимание | Эксперимент с блочным softmax |
| Результат ③ | Скорость обучения BERT и GPT-2, длинный контекст (Path-X 61,4), бенчмарки из таблиц 20 и 21 | Графики времени и памяти по длине последовательности |
| Модельная лаборатория | Собрать вместе → разделить на подносы → включать пересчёт по одному | Ползунок размера блока |
| Поединок | Быстрее ли тот, у кого меньше FLOP? (Вердикт: измерения из статьи) | Прогноз → показать результат |

В конце страницы есть **указатель знаний** (поиск и мини-граф) и **пакет онтологии и библиографии** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS в одном ZIP).

## Пометки о точности

- Данные статьи перенесены как есть (без округления). На экране они помечены чипом `Оригинал`.
- Симуляции, константы калькуляторов и примерные баллы — учебные модели, на холсте стоит жёлтая метка.
- 本解说基于 2022 年 arXiv v2 版本以及当时的 A100 等 GPU 条件。之后的修订版和后续研究不在讨论范围内。

## Структура репозитория

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Открыть через GitHub Pages

Settings → Pages → Source — **Deploy from a branch**, Branch — **main / (root)**. После этого страница будет доступна по адресу выше. Локально можно просто дважды щёлкнуть `index.html`.

## Процитировать эту страницу

> Ан Сансун (2026). Молниеносное внимание — меньше обращений к хранилищу, быстрее работа (разбор статьи FlashAttention). Учебный курс по инженерии инференса, 3-я неделя, статья 1, v1.0.

## Авторские права

- Текст · Ан Сансун (генеральный директор M-Robo) — [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Персонажи Доктор, ассистент, Исследователь-дрозофила и АбаБот © Ан Сансун
- Авторские права на содержание, рисунки и таблицы статьи принадлежат её авторам. Этот репозиторий — учебный разбор.

---

<a id="vi"></a>

# Nghiên cứu suy luận kỹ thuật tuần 3 · Bài báo 1 — Chú ý chớp nhoáng (FlashAttention)

![Ảnh bìa Chú ý chớp nhoáng](assets/img/cover_03_960.webp)

> Không giảm phép tính, liệu chú ý có thể nhanh hơn nhiều lần?

Đây là **trang giải thích bài báo FlashAttention có tính tương tác**, do bốn nhân vật của phòng thí nghiệm — Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot — dẫn dắt. Không cần cài đặt gì, mở trực tiếp trên trình duyệt.

- **Đọc ngay:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html
- **Trang giải thích:** [`03_flash_attention.html`](03_flash_attention.vi.html)
- **Nguyên văn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Ngôn ngữ

Chuỗi này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Mục | Nội dung | Tự làm thử |
|---|---|---|
| 1 Câu hỏi | Vì sao chú ý xấp xỉ không thực sự nhanh hơn — phân tầng bộ nhớ (SRAM 19TB/s so với HBM 1.5TB/s) | — |
| 2 Phương pháp | Chia khối → đưa K·V lên → vòng Q để tính → gộp bằng ghi chú → tính lại khi lan truyền ngược | Nút từng bước |
| Kết quả ① | Đi lại kho Θ(Nd+N²) → Θ(N²d²/M), hình 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Máy tính đi lại · Bưng khay |
| Kết quả ② | Chia nhỏ bằng softmax trực tuyến (m, ℓ) vẫn cho cùng đáp án — chú ý chính xác | Thí nghiệm softmax theo khối |
| Kết quả ③ | Tốc độ huấn luyện BERT·GPT-2, ngữ cảnh dài (Path-X 61.4), điểm chuẩn bảng 20·21 | Đồ thị thời gian·bộ nhớ theo độ dài |
| Thang kỹ thuật | Gom lại → chia khay → bật lại việc tính toán từng cái một | Thanh trượt kích thước khối |
| Đối đầu | Ít FLOP hơn thì có nhanh hơn không? (Phán quyết: số đo thực tế của bài báo) | Dự đoán → Xem kết quả |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·đồ thị mini) và **Gói bản thể học·thư mục** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS gộp trong một ZIP).

## Ký hiệu độ chính xác

- Số liệu của bài báo được chép nguyên văn (không làm tròn). Trên màn hình hiển thị bằng nhãn `nguyên văn`.
- Mô phỏng, hằng số máy tính và điểm ví dụ là mô hình minh họa, trên canvas được đóng dấu vàng.
- 本解说基于 2022 年 arXiv v2 版本以及当时的 A100 等 GPU 条件。之后的修订版和后续研究不在讨论范围内。

## Cấu trúc kho lưu trữ

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Mở bằng GitHub Pages

Đặt Settings → Pages → Source là **Deploy from a branch**, Branch là **main / (root)** thì sẽ công khai ở địa chỉ trên. Chạy cục bộ có thể nhấp đúp `index.html`.

## Trích dẫn trang này

> Ahn Sangsun (2026). Chú ý chớp nhoáng — đi lại kho ít hơn thì nhanh hơn (Giải thích bài báo FlashAttention). Bài báo 1 tuần 3 nghiên cứu suy luận kỹ thuật, v1.0.

## Bản quyền

- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) — [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Nhân vật Tiến sĩ · Trợ lý · Nhà nghiên cứu Ruồi giấm · AbaBot © Ahn Sangsun
- Bản quyền nội dung, hình và bảng của bài báo thuộc về tác giả gốc; kho lưu trữ này là giải thích phục vụ học tập.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 推論エンジニアリングスタディ3週目 · 論文1 — 稲妻アテンション (FlashAttention)

![稲妻アテンション表紙](assets/img/cover_03_960.webp)

> 計算を減らさなくても、アテンションを何倍も速くできるのか？

博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボット、研究室の4人のキャラクターが進める **FlashAttention論文のインタラクティブ解説**です。インストール不要で、ブラウザからすぐ開けます。

- **すぐ読む:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html
- **解説ページ:** [`03_flash_attention.html`](03_flash_attention.ja.html)
- **原文:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 何を学ぶか

| 節 | 内容 | 自分でやってみる |
|---|---|---|
| 1 質問 | 近似アテンションはなぜ実際には速くならなかったのか — メモリ階層（SRAM 19TB/s vs HBM 1.5TB/s） | — |
| 2 方法 | ブロックに分ける → K·Vを持ち上げる → Qをめぐって計算 → メモで合わせる → 逆方向は計算し直す | ステップボタン |
| 結果① | 倉庫の往復 Θ(Nd+N²) → Θ(N²d²/M)、図2: 40.3 → 4.4 GB、41.7 → 7.3 ms | 往復計算機 · お盆運び |
| 結果② | オンラインソフトマックス(m, ℓ)で分割しても答えは同じ — 厳密なアテンション | ブロックソフトマックス実験 |
| 結果③ | BERT·GPT-2の学習速度、長い文脈（Path-X 61.4）、表20·21のベンチマーク | 長さ別の時間·メモリのグラフ |
| モデル実験室 | まとめて処理 → お盆に分ける → 再計算を一つずつオンにする | ブロックサイズのスライダー |
| 対決 | FLOPが少ない方が速いのか？（判定: 原文の実測値） | 予測 → 結果を見る |

ページの最後には**知識索引**（検索・ミニグラフ）と**オントロジー·書誌パッケージ**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RISをZIP一つに）があります。

## 正確性の表示

- 論文の数値は原文のまま移しました（丸めていません）。画面には`原文`のチップで表示します。
- シミュレーション・計算機の定数・例示のスコアは説明用のモデルで、キャンバスに黄色のスタンプを押しています。
- この解説は2022年のarXiv v2と、当時のA100などのGPUを基準にしています。その後の改訂版や後続研究は扱っていません。

## リポジトリの構成

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pagesで開く

Settings → Pages → Sourceを **Deploy from a branch**、Branchを **main / (root)** にすると上のアドレスで公開されます。ローカルでは`index.html`をダブルクリックしても開けます。

## このページを引用する

> 安相善 (2026). 稲妻アテンション — 倉庫を減らせば速くなる（FlashAttention論文解説）. 推論エンジニアリングスタディ3週目 論文1, v1.0.

## 著作権

- 記事 · 安相善（株式会社M-Robo 代表） — [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- キャラクター 博士 · 助手 · ショウジョウバエ研究員 · アバボット © 安相善
- 論文の内容・図・表の著作権は原著者にあり、このリポジトリは学習用の解説です。

---

<a id="en"></a>

# Inference Engineering Study, Week 3 · Paper 1 — Lightning Attention (FlashAttention)

![Lightning Attention cover](assets/img/cover_03_960.webp)

> Without computing less, can we make attention many times faster?

This is an **interactive explainer of the FlashAttention paper**, presented by four characters from the lab: the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot. Nothing to install; open it directly in your browser.

- **Read now:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html
- **Explainer page:** [`03_flash_attention.html`](03_flash_attention.en.html)
- **Original paper:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Languages

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as-is.
- Add `?lang=en` (and similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## What you'll learn

| Section | Content | Try it yourself |
|---|---|---|
| 1 Question | Why didn't approximate attention actually get faster? — the memory hierarchy (SRAM 19TB/s vs HBM 1.5TB/s) | — |
| 2 Method | Split into blocks → load K·V → loop over Q and compute → merge with running statistics → recompute in the backward pass | Step buttons |
| Result ① | Warehouse round trips Θ(Nd+N²) → Θ(N²d²/M); Figure 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Round-trip calculator · tray carrying |
| Result ② | Even when split with online softmax (m, ℓ), the answer is identical — exact attention | Block softmax experiment |
| Result ③ | BERT·GPT-2 training speed, long context (Path-X 61.4), Tables 20·21 benchmarks | Graphs of time and memory by length |
| Model Lab | Batch the work → split into trays → turn on recomputation one at a time | Block size slider |
| Showdown | Does the one with fewer FLOPs run faster? (Verdict: the paper's measured values) | Predict → Show result |

At the end of the page are the **Knowledge index** (search and a mini graph) and the **Ontology & bibliography package** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS in a single ZIP).

## Accuracy notes

- Paper numbers are carried over exactly as published (not rounded). They are marked with a `Paper` chip on screen.
- Simulations, calculator constants, and example scores are illustrative models, and the canvas is stamped with a yellow mark.
- この解説は2022年のarXiv v2と、当時のA100などのGPUを基準にしています。その後の改訂版や後続研究は扱っていません。

## Repository structure

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Open with GitHub Pages

Set Settings → Pages → Source to **Deploy from a branch** and Branch to **main / (root)**, and it will be published at the address above. Locally, you can simply double-click `index.html`.

## Cite this page

> Ahn Sangsun (2026). Lightning Attention — fewer trips to the warehouse makes it faster (FlashAttention paper explainer). Inference Engineering Study, Week 3 Paper 1, v1.0.

## Copyright

- Written by Ahn Sangsun (CEO, M-Robo Inc.) — [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Characters Doctor · Assistant · Fruit Fly Researcher · AbaBot © Ahn Sangsun
- Copyright of the paper's text, figures, and tables belongs to the original authors; this repository is a learning explainer.

---

<a id="zh"></a>

# 推理工程学习小组第 3 周 · 论文 1 — 闪电注意力 (FlashAttention)

![闪电注意力封面](assets/img/cover_03_960.webp)

> 不减少计算量，能否让注意力快上好几倍？

由博士、助手（Haru）、果蝇研究员、算盘宝四个实验室角色主讲的 **FlashAttention 论文交互式解读**。无需安装，直接在浏览器中打开。

- **直接阅读：** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html
- **解读页面：** [`03_flash_attention.html`](03_flash_attention.zh.html)
- **原文：** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 语言

本系列可以以韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 能学到什么

| 节 | 内容 | 亲自尝试 |
|---|---|---|
| 1 问题 | 近似注意力为什么没有真正变快 — 内存层级（SRAM 19TB/s 对 HBM 1.5TB/s） | — |
| 2 方法 | 分块 → 把 K·V 搬上来 → 循环 Q 进行计算 → 用笔记合并 → 反向重新计算 | 步骤按钮 |
| 结果 ① | 仓库往返 Θ(Nd+N²) → Θ(N²d²/M)，图 2：40.3 → 4.4 GB，41.7 → 7.3 ms | 往返计算器 · 搬托盘 |
| 结果 ② | 即使用在线 softmax(m, ℓ) 分块，答案也完全相同 — 精确注意力 | 分块 softmax 实验 |
| 结果 ③ | BERT·GPT-2 训练速度、长上下文（Path-X 61.4）、表 20·21 基准测试 | 各长度的时间·内存图 |
| 模型实验室 | 合并运算 → 切分托盘 → 逐一开启重新计算 | 块大小滑块 |
| 对决 | FLOP 少的一方会更快吗？（判定：原文实测值） | 预测 → 查看结果 |

页面末尾有**知识索引**（搜索·迷你图谱）和**本体·文献包**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包成一个 ZIP）。

## 准确性标记

- 论文数值按原文照录（未做四舍五入）。页面以 `原文` 标签标示。
- 模拟、计算器常数和示例分数为说明用模型，画布上已盖上黄色印章。
- この解説は2022年のarXiv v2と、当時のA100などのGPUを基準にしています。その後の改訂版や後続研究は扱っていません。

## 仓库结构

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## 通过 GitHub Pages 打开

在 Settings → Pages → Source 中选择 **Deploy from a branch**，Branch 设为 **main / (root)**，即可在上述地址公开。本地也可直接双击 `index.html` 打开。

## 引用本页

> 安相善 (2026). 闪电注意力 — 减少仓库往返就会变快（FlashAttention 论文解读）. 推理工程学习小组第 3 周论文 1, v1.0.

## 版权

- 文章 · 安相善（M-Robo 公司 CEO） — [简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 角色博士 · 助手 · 果蝇研究员 · 算盘宝 © 安相善
- 论文内容、图和表的版权归原作者所有，本仓库为学习用解读。

---

<a id="ja"></a>

# 推論エンジニアリングスタディ3週目 · 論文1 — 稲妻アテンション (FlashAttention)

![稲妻アテンション表紙](assets/img/cover_03_960.webp)

> 計算を減らさなくても、アテンションを何倍も速くできるのか？

博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボット、研究室の4人のキャラクターが進める **FlashAttention論文のインタラクティブ解説**です。インストール不要で、ブラウザからすぐ開けます。

- **すぐ読む:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html
- **解説ページ:** [`03_flash_attention.html`](03_flash_attention.ja.html)
- **原文:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 何を学ぶか

| 節 | 内容 | 自分でやってみる |
|---|---|---|
| 1 質問 | 近似アテンションはなぜ実際には速くならなかったのか — メモリ階層（SRAM 19TB/s vs HBM 1.5TB/s） | — |
| 2 方法 | ブロックに分ける → K·Vを持ち上げる → Qをめぐって計算 → メモで合わせる → 逆方向は計算し直す | ステップボタン |
| 結果① | 倉庫の往復 Θ(Nd+N²) → Θ(N²d²/M)、図2: 40.3 → 4.4 GB、41.7 → 7.3 ms | 往復計算機 · お盆運び |
| 結果② | オンラインソフトマックス(m, ℓ)で分割しても答えは同じ — 厳密なアテンション | ブロックソフトマックス実験 |
| 結果③ | BERT·GPT-2の学習速度、長い文脈（Path-X 61.4）、表20·21のベンチマーク | 長さ別の時間·メモリのグラフ |
| モデル実験室 | まとめて処理 → お盆に分ける → 再計算を一つずつオンにする | ブロックサイズのスライダー |
| 対決 | FLOPが少ない方が速いのか？（判定: 原文の実測値） | 予測 → 結果を見る |

ページの最後には**知識索引**（検索・ミニグラフ）と**オントロジー·書誌パッケージ**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RISをZIP一つに）があります。

## 正確性の表示

- 論文の数値は原文のまま移しました（丸めていません）。画面には`原文`のチップで表示します。
- シミュレーション・計算機の定数・例示のスコアは説明用のモデルで、キャンバスに黄色のスタンプを押しています。
- この解説は2022年のarXiv v2と、当時のA100などのGPUを基準にしています。その後の改訂版や後続研究は扱っていません。

## リポジトリの構成

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pagesで開く

Settings → Pages → Sourceを **Deploy from a branch**、Branchを **main / (root)** にすると上のアドレスで公開されます。ローカルでは`index.html`をダブルクリックしても開けます。

## このページを引用する

> 安相善 (2026). 稲妻アテンション — 倉庫を減らせば速くなる（FlashAttention論文解説）. 推論エンジニアリングスタディ3週目 論文1, v1.0.

## 著作権

- 記事 · 安相善（株式会社M-Robo 代表） — [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- キャラクター 博士 · 助手 · ショウジョウバエ研究員 · アバボット © 安相善
- 論文の内容・図・表の著作権は原著者にあり、このリポジトリは学習用の解説です。

---

<a id="uz"></a>

# Inference Engineering study 3-hafta · 1-maqola — Chaqmoq attention (FlashAttention)

![Chaqmoq attention muqovasi](assets/img/cover_03_960.webp)

> Hisoblashni kamaytirmasdan ham e'tiborni bir necha marta tezlashtirish mumkinmi?

Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot — laboratoriyaning toʻrt qahramoni olib boradigan **FlashAttention maqolasi interaktiv izohi**. Oʻrnatish shart emas, brauzerda darhol ochiladi.

- **Darhol oʻqish:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html
- **Izoh sahifasi:** [`03_flash_attention.html`](03_flash_attention.uz.html)
- **Asl matn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Nimalarni oʻrganasiz

| Boʻlim | Mazmun | Oʻzingiz sinab koʻring |
|---|---|---|
| 1 Savol | Yaqinlashuvchi attention nega haqiqatda tezlashmadi — xotira qatlamlari (SRAM 19TB/s va HBM 1.5TB/s) | — |
| 2 Usul | Blokka boʻlish → K·V ni olib kelish → Q ni aylanib hisoblash → yigʻindi daftariga birlashtirish → orqaga qaytishda qayta hisoblash | Bosqich tugmalari |
| Natija ① | Ombor gidi Θ(Nd+N²) → Θ(N²d²/M), 2-rasm: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Gidi hisoblagich · sinchli tashish |
| Natija ② | Onlayn softmax (m, ℓ) bilan boʻlganda ham javob bir xil — aniq attention | Blokli softmax tajribasi |
| Natija ③ | BERT·GPT-2 oʻqitish tezligi, uzun kontekst (Path-X 61.4), 20- va 21-jadval benchmarklari | Uzunlik boʻyicha vaqt va xotira grafiklari |
| Model laboratoriyasi | Yigʻish → kosalarni boʻlish → qayta hisoblashni bittadan yoqish | Blok oʻlchami sürgichi |
| Bellashuv | FLOP kam boʻlgan tez boʻladimi? (Hukm: asl matndagi oʻlchov) | Bashorat → natijani koʻrish |

Sahifa oxirida **bilimlar indeksi** (qidiruv · mini-graf) va **ontologiya va bibliografiya toʻplami** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP ichida) bor.

## Aniqlik belgisi

- Maqola raqamlari asl holicha olingan (yaxlitlanmagan). Ekranda `asl matn` belgisi bilan koʻrsatiladi.
- Simulyatsiya, hisoblagich doimiylari va namunaviy ballar tushuntirish uchun modeldir va kanvasda sariq muhr bilan belgilangan.
- この解説は2022年のarXiv v2と、当時のA100などのGPUを基準にしています。その後の改訂版や後続研究は扱っていません。

## Repozitoriy tuzilishi

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pages orqali ochish

Settings → Pages → Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib qoʻysangiz, yuqoridagi manzilda ochiq boʻladi. Mahalliy holatda `index.html` ni ikki marta bosish ham yetarli.

## Bu sahifani iqtibos keltirish

> Ahn Sangsun (2026). Chaqmoq attention — omborga kamroq borib tez boʻlish (FlashAttention maqolasi izohi). Inference Engineering study 3-hafta, 1-maqola, v1.0.

## Mualliflik huquqi

- Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) — [Tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Qahramonlar Doktor · yordamchi · Meva pashshasi tadqiqotchisi · AbaBot © Ahn Sangsun
- Maqola mazmuni, rasm va jadvallarning mualliflik huquqi asl mualliflarga tegishli. Bu repozitoriy oʻquv maqsadidagi izohdir.

---

<a id="ru"></a>

# Учебный курс по инженерии инференса, статья 1 · Молниеносное внимание (FlashAttention)

![Обложка «Молниеносное внимание»](assets/img/cover_03_960.webp)

> Можно ли в несколько раз ускорить внимание, не сокращая вычислений?

**Интерактивный разбор статьи о FlashAttention**, который ведут четыре персонажа лаборатории: Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Ничего устанавливать не нужно, откройте прямо в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html
- **Страница разбора:** [`03_flash_attention.html`](03_flash_attention.ru.html)
- **Оригинал:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Языки

Эту серию можно читать на корейском языке (оригинал) и в шести иностранных переводах.

- Как выбрать: нажмите поле выбора языка 🌐 в верхнем меню или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в этом языке. Если вы зашли по адресу перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Что узнаете

| Раздел | Содержание | Попробуйте сами |
|---|---|---|
| 1 Вопрос | Почему приближённое внимание на практике не стало быстрее — иерархия памяти (SRAM 19 ТБ/с против HBM 1,5 ТБ/с) | — |
| 2 Метод | Разбиение на блоки → загрузка K и V → проход по Q и вычисление → объединение статистик → пересчёт в обратном проходе | Кнопки шагов |
| Результат ① | Обращения к памяти Θ(Nd+N²) → Θ(N²d²/M), рисунок 2: 40,3 → 4,4 ГБ, 41,7 → 7,3 мс | Калькулятор обращений · перенос подносов |
| Результат ② | Разбиение с онлайн-софтмаксом (m, ℓ) даёт тот же ответ — точное внимание | Эксперимент с блочным softmax |
| Результат ③ | Скорость обучения BERT и GPT-2, длинный контекст (Path-X 61,4), бенчмарки из таблиц 20 и 21 | Графики времени и памяти по длине последовательности |
| Модельная лаборатория | Собрать вместе → разделить на подносы → включать пересчёт по одному | Ползунок размера блока |
| Поединок | Быстрее ли тот, у кого меньше FLOP? (Вердикт: измерения из статьи) | Прогноз → показать результат |

В конце страницы есть **указатель знаний** (поиск и мини-граф) и **пакет онтологии и библиографии** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS в одном ZIP).

## Пометки о точности

- Данные статьи перенесены как есть (без округления). На экране они помечены чипом `Оригинал`.
- Симуляции, константы калькуляторов и примерные баллы — учебные модели, на холсте стоит жёлтая метка.
- この解説は2022年のarXiv v2と、当時のA100などのGPUを基準にしています。その後の改訂版や後続研究は扱っていません。

## Структура репозитория

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Открыть через GitHub Pages

Settings → Pages → Source — **Deploy from a branch**, Branch — **main / (root)**. После этого страница будет доступна по адресу выше. Локально можно просто дважды щёлкнуть `index.html`.

## Процитировать эту страницу

> Ан Сансун (2026). Молниеносное внимание — меньше обращений к хранилищу, быстрее работа (разбор статьи FlashAttention). Учебный курс по инженерии инференса, 3-я неделя, статья 1, v1.0.

## Авторские права

- Текст · Ан Сансун (генеральный директор M-Robo) — [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Персонажи Доктор, ассистент, Исследователь-дрозофила и АбаБот © Ан Сансун
- Авторские права на содержание, рисунки и таблицы статьи принадлежат её авторам. Этот репозиторий — учебный разбор.

---

<a id="vi"></a>

# Nghiên cứu suy luận kỹ thuật tuần 3 · Bài báo 1 — Chú ý chớp nhoáng (FlashAttention)

![Ảnh bìa Chú ý chớp nhoáng](assets/img/cover_03_960.webp)

> Không giảm phép tính, liệu chú ý có thể nhanh hơn nhiều lần?

Đây là **trang giải thích bài báo FlashAttention có tính tương tác**, do bốn nhân vật của phòng thí nghiệm — Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot — dẫn dắt. Không cần cài đặt gì, mở trực tiếp trên trình duyệt.

- **Đọc ngay:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html
- **Trang giải thích:** [`03_flash_attention.html`](03_flash_attention.vi.html)
- **Nguyên văn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Ngôn ngữ

Chuỗi này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Mục | Nội dung | Tự làm thử |
|---|---|---|
| 1 Câu hỏi | Vì sao chú ý xấp xỉ không thực sự nhanh hơn — phân tầng bộ nhớ (SRAM 19TB/s so với HBM 1.5TB/s) | — |
| 2 Phương pháp | Chia khối → đưa K·V lên → vòng Q để tính → gộp bằng ghi chú → tính lại khi lan truyền ngược | Nút từng bước |
| Kết quả ① | Đi lại kho Θ(Nd+N²) → Θ(N²d²/M), hình 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Máy tính đi lại · Bưng khay |
| Kết quả ② | Chia nhỏ bằng softmax trực tuyến (m, ℓ) vẫn cho cùng đáp án — chú ý chính xác | Thí nghiệm softmax theo khối |
| Kết quả ③ | Tốc độ huấn luyện BERT·GPT-2, ngữ cảnh dài (Path-X 61.4), điểm chuẩn bảng 20·21 | Đồ thị thời gian·bộ nhớ theo độ dài |
| Thang kỹ thuật | Gom lại → chia khay → bật lại việc tính toán từng cái một | Thanh trượt kích thước khối |
| Đối đầu | Ít FLOP hơn thì có nhanh hơn không? (Phán quyết: số đo thực tế của bài báo) | Dự đoán → Xem kết quả |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·đồ thị mini) và **Gói bản thể học·thư mục** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS gộp trong một ZIP).

## Ký hiệu độ chính xác

- Số liệu của bài báo được chép nguyên văn (không làm tròn). Trên màn hình hiển thị bằng nhãn `nguyên văn`.
- Mô phỏng, hằng số máy tính và điểm ví dụ là mô hình minh họa, trên canvas được đóng dấu vàng.
- この解説は2022年のarXiv v2と、当時のA100などのGPUを基準にしています。その後の改訂版や後続研究は扱っていません。

## Cấu trúc kho lưu trữ

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Mở bằng GitHub Pages

Đặt Settings → Pages → Source là **Deploy from a branch**, Branch là **main / (root)** thì sẽ công khai ở địa chỉ trên. Chạy cục bộ có thể nhấp đúp `index.html`.

## Trích dẫn trang này

> Ahn Sangsun (2026). Chú ý chớp nhoáng — đi lại kho ít hơn thì nhanh hơn (Giải thích bài báo FlashAttention). Bài báo 1 tuần 3 nghiên cứu suy luận kỹ thuật, v1.0.

## Bản quyền

- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) — [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Nhân vật Tiến sĩ · Trợ lý · Nhà nghiên cứu Ruồi giấm · AbaBot © Ahn Sangsun
- Bản quyền nội dung, hình và bảng của bài báo thuộc về tác giả gốc; kho lưu trữ này là giải thích phục vụ học tập.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Inference Engineering study 3-hafta · 1-maqola — Chaqmoq attention (FlashAttention)

![Chaqmoq attention muqovasi](assets/img/cover_03_960.webp)

> Hisoblashni kamaytirmasdan ham e'tiborni bir necha marta tezlashtirish mumkinmi?

Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot — laboratoriyaning toʻrt qahramoni olib boradigan **FlashAttention maqolasi interaktiv izohi**. Oʻrnatish shart emas, brauzerda darhol ochiladi.

- **Darhol oʻqish:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html
- **Izoh sahifasi:** [`03_flash_attention.html`](03_flash_attention.uz.html)
- **Asl matn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Nimalarni oʻrganasiz

| Boʻlim | Mazmun | Oʻzingiz sinab koʻring |
|---|---|---|
| 1 Savol | Yaqinlashuvchi attention nega haqiqatda tezlashmadi — xotira qatlamlari (SRAM 19TB/s va HBM 1.5TB/s) | — |
| 2 Usul | Blokka boʻlish → K·V ni olib kelish → Q ni aylanib hisoblash → yigʻindi daftariga birlashtirish → orqaga qaytishda qayta hisoblash | Bosqich tugmalari |
| Natija ① | Ombor gidi Θ(Nd+N²) → Θ(N²d²/M), 2-rasm: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Gidi hisoblagich · sinchli tashish |
| Natija ② | Onlayn softmax (m, ℓ) bilan boʻlganda ham javob bir xil — aniq attention | Blokli softmax tajribasi |
| Natija ③ | BERT·GPT-2 oʻqitish tezligi, uzun kontekst (Path-X 61.4), 20- va 21-jadval benchmarklari | Uzunlik boʻyicha vaqt va xotira grafiklari |
| Model laboratoriyasi | Yigʻish → kosalarni boʻlish → qayta hisoblashni bittadan yoqish | Blok oʻlchami sürgichi |
| Bellashuv | FLOP kam boʻlgan tez boʻladimi? (Hukm: asl matndagi oʻlchov) | Bashorat → natijani koʻrish |

Sahifa oxirida **bilimlar indeksi** (qidiruv · mini-graf) va **ontologiya va bibliografiya toʻplami** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP ichida) bor.

## Aniqlik belgisi

- Maqola raqamlari asl holicha olingan (yaxlitlanmagan). Ekranda `asl matn` belgisi bilan koʻrsatiladi.
- Simulyatsiya, hisoblagich doimiylari va namunaviy ballar tushuntirish uchun modeldir va kanvasda sariq muhr bilan belgilangan.
- Bu sharh 2022-yil arXiv v2 va o‘sha davrdagi A100 kabi GPU’lar asosida yozilgan. Keyingi tahrirlar va davomiy tadqiqotlar bu yerda ko‘rib chiqilmagan.

## Repozitoriy tuzilishi

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pages orqali ochish

Settings → Pages → Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib qoʻysangiz, yuqoridagi manzilda ochiq boʻladi. Mahalliy holatda `index.html` ni ikki marta bosish ham yetarli.

## Bu sahifani iqtibos keltirish

> Ahn Sangsun (2026). Chaqmoq attention — omborga kamroq borib tez boʻlish (FlashAttention maqolasi izohi). Inference Engineering study 3-hafta, 1-maqola, v1.0.

## Mualliflik huquqi

- Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) — [Tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Qahramonlar Doktor · yordamchi · Meva pashshasi tadqiqotchisi · AbaBot © Ahn Sangsun
- Maqola mazmuni, rasm va jadvallarning mualliflik huquqi asl mualliflarga tegishli. Bu repozitoriy oʻquv maqsadidagi izohdir.

---

<a id="en"></a>

# Inference Engineering Study, Week 3 · Paper 1 — Lightning Attention (FlashAttention)

![Lightning Attention cover](assets/img/cover_03_960.webp)

> Without computing less, can we make attention many times faster?

This is an **interactive explainer of the FlashAttention paper**, presented by four characters from the lab: the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot. Nothing to install; open it directly in your browser.

- **Read now:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html
- **Explainer page:** [`03_flash_attention.html`](03_flash_attention.en.html)
- **Original paper:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Languages

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as-is.
- Add `?lang=en` (and similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## What you'll learn

| Section | Content | Try it yourself |
|---|---|---|
| 1 Question | Why didn't approximate attention actually get faster? — the memory hierarchy (SRAM 19TB/s vs HBM 1.5TB/s) | — |
| 2 Method | Split into blocks → load K·V → loop over Q and compute → merge with running statistics → recompute in the backward pass | Step buttons |
| Result ① | Warehouse round trips Θ(Nd+N²) → Θ(N²d²/M); Figure 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Round-trip calculator · tray carrying |
| Result ② | Even when split with online softmax (m, ℓ), the answer is identical — exact attention | Block softmax experiment |
| Result ③ | BERT·GPT-2 training speed, long context (Path-X 61.4), Tables 20·21 benchmarks | Graphs of time and memory by length |
| Model Lab | Batch the work → split into trays → turn on recomputation one at a time | Block size slider |
| Showdown | Does the one with fewer FLOPs run faster? (Verdict: the paper's measured values) | Predict → Show result |

At the end of the page are the **Knowledge index** (search and a mini graph) and the **Ontology & bibliography package** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS in a single ZIP).

## Accuracy notes

- Paper numbers are carried over exactly as published (not rounded). They are marked with a `Paper` chip on screen.
- Simulations, calculator constants, and example scores are illustrative models, and the canvas is stamped with a yellow mark.
- Bu sharh 2022-yil arXiv v2 va o‘sha davrdagi A100 kabi GPU’lar asosida yozilgan. Keyingi tahrirlar va davomiy tadqiqotlar bu yerda ko‘rib chiqilmagan.

## Repository structure

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Open with GitHub Pages

Set Settings → Pages → Source to **Deploy from a branch** and Branch to **main / (root)**, and it will be published at the address above. Locally, you can simply double-click `index.html`.

## Cite this page

> Ahn Sangsun (2026). Lightning Attention — fewer trips to the warehouse makes it faster (FlashAttention paper explainer). Inference Engineering Study, Week 3 Paper 1, v1.0.

## Copyright

- Written by Ahn Sangsun (CEO, M-Robo Inc.) — [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Characters Doctor · Assistant · Fruit Fly Researcher · AbaBot © Ahn Sangsun
- Copyright of the paper's text, figures, and tables belongs to the original authors; this repository is a learning explainer.

---

<a id="zh"></a>

# 推理工程学习小组第 3 周 · 论文 1 — 闪电注意力 (FlashAttention)

![闪电注意力封面](assets/img/cover_03_960.webp)

> 不减少计算量，能否让注意力快上好几倍？

由博士、助手（Haru）、果蝇研究员、算盘宝四个实验室角色主讲的 **FlashAttention 论文交互式解读**。无需安装，直接在浏览器中打开。

- **直接阅读：** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html
- **解读页面：** [`03_flash_attention.html`](03_flash_attention.zh.html)
- **原文：** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 语言

本系列可以以韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 能学到什么

| 节 | 内容 | 亲自尝试 |
|---|---|---|
| 1 问题 | 近似注意力为什么没有真正变快 — 内存层级（SRAM 19TB/s 对 HBM 1.5TB/s） | — |
| 2 方法 | 分块 → 把 K·V 搬上来 → 循环 Q 进行计算 → 用笔记合并 → 反向重新计算 | 步骤按钮 |
| 结果 ① | 仓库往返 Θ(Nd+N²) → Θ(N²d²/M)，图 2：40.3 → 4.4 GB，41.7 → 7.3 ms | 往返计算器 · 搬托盘 |
| 结果 ② | 即使用在线 softmax(m, ℓ) 分块，答案也完全相同 — 精确注意力 | 分块 softmax 实验 |
| 结果 ③ | BERT·GPT-2 训练速度、长上下文（Path-X 61.4）、表 20·21 基准测试 | 各长度的时间·内存图 |
| 模型实验室 | 合并运算 → 切分托盘 → 逐一开启重新计算 | 块大小滑块 |
| 对决 | FLOP 少的一方会更快吗？（判定：原文实测值） | 预测 → 查看结果 |

页面末尾有**知识索引**（搜索·迷你图谱）和**本体·文献包**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包成一个 ZIP）。

## 准确性标记

- 论文数值按原文照录（未做四舍五入）。页面以 `原文` 标签标示。
- 模拟、计算器常数和示例分数为说明用模型，画布上已盖上黄色印章。
- Bu sharh 2022-yil arXiv v2 va o‘sha davrdagi A100 kabi GPU’lar asosida yozilgan. Keyingi tahrirlar va davomiy tadqiqotlar bu yerda ko‘rib chiqilmagan.

## 仓库结构

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## 通过 GitHub Pages 打开

在 Settings → Pages → Source 中选择 **Deploy from a branch**，Branch 设为 **main / (root)**，即可在上述地址公开。本地也可直接双击 `index.html` 打开。

## 引用本页

> 安相善 (2026). 闪电注意力 — 减少仓库往返就会变快（FlashAttention 论文解读）. 推理工程学习小组第 3 周论文 1, v1.0.

## 版权

- 文章 · 安相善（M-Robo 公司 CEO） — [简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 角色博士 · 助手 · 果蝇研究员 · 算盘宝 © 安相善
- 论文内容、图和表的版权归原作者所有，本仓库为学习用解读。

---

<a id="ja"></a>

# 推論エンジニアリングスタディ3週目 · 論文1 — 稲妻アテンション (FlashAttention)

![稲妻アテンション表紙](assets/img/cover_03_960.webp)

> 計算を減らさなくても、アテンションを何倍も速くできるのか？

博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボット、研究室の4人のキャラクターが進める **FlashAttention論文のインタラクティブ解説**です。インストール不要で、ブラウザからすぐ開けます。

- **すぐ読む:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html
- **解説ページ:** [`03_flash_attention.html`](03_flash_attention.ja.html)
- **原文:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 何を学ぶか

| 節 | 内容 | 自分でやってみる |
|---|---|---|
| 1 質問 | 近似アテンションはなぜ実際には速くならなかったのか — メモリ階層（SRAM 19TB/s vs HBM 1.5TB/s） | — |
| 2 方法 | ブロックに分ける → K·Vを持ち上げる → Qをめぐって計算 → メモで合わせる → 逆方向は計算し直す | ステップボタン |
| 結果① | 倉庫の往復 Θ(Nd+N²) → Θ(N²d²/M)、図2: 40.3 → 4.4 GB、41.7 → 7.3 ms | 往復計算機 · お盆運び |
| 結果② | オンラインソフトマックス(m, ℓ)で分割しても答えは同じ — 厳密なアテンション | ブロックソフトマックス実験 |
| 結果③ | BERT·GPT-2の学習速度、長い文脈（Path-X 61.4）、表20·21のベンチマーク | 長さ別の時間·メモリのグラフ |
| モデル実験室 | まとめて処理 → お盆に分ける → 再計算を一つずつオンにする | ブロックサイズのスライダー |
| 対決 | FLOPが少ない方が速いのか？（判定: 原文の実測値） | 予測 → 結果を見る |

ページの最後には**知識索引**（検索・ミニグラフ）と**オントロジー·書誌パッケージ**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RISをZIP一つに）があります。

## 正確性の表示

- 論文の数値は原文のまま移しました（丸めていません）。画面には`原文`のチップで表示します。
- シミュレーション・計算機の定数・例示のスコアは説明用のモデルで、キャンバスに黄色のスタンプを押しています。
- Bu sharh 2022-yil arXiv v2 va o‘sha davrdagi A100 kabi GPU’lar asosida yozilgan. Keyingi tahrirlar va davomiy tadqiqotlar bu yerda ko‘rib chiqilmagan.

## リポジトリの構成

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pagesで開く

Settings → Pages → Sourceを **Deploy from a branch**、Branchを **main / (root)** にすると上のアドレスで公開されます。ローカルでは`index.html`をダブルクリックしても開けます。

## このページを引用する

> 安相善 (2026). 稲妻アテンション — 倉庫を減らせば速くなる（FlashAttention論文解説）. 推論エンジニアリングスタディ3週目 論文1, v1.0.

## 著作権

- 記事 · 安相善（株式会社M-Robo 代表） — [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- キャラクター 博士 · 助手 · ショウジョウバエ研究員 · アバボット © 安相善
- 論文の内容・図・表の著作権は原著者にあり、このリポジトリは学習用の解説です。

---

<a id="uz"></a>

# Inference Engineering study 3-hafta · 1-maqola — Chaqmoq attention (FlashAttention)

![Chaqmoq attention muqovasi](assets/img/cover_03_960.webp)

> Hisoblashni kamaytirmasdan ham e'tiborni bir necha marta tezlashtirish mumkinmi?

Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot — laboratoriyaning toʻrt qahramoni olib boradigan **FlashAttention maqolasi interaktiv izohi**. Oʻrnatish shart emas, brauzerda darhol ochiladi.

- **Darhol oʻqish:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html
- **Izoh sahifasi:** [`03_flash_attention.html`](03_flash_attention.uz.html)
- **Asl matn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Nimalarni oʻrganasiz

| Boʻlim | Mazmun | Oʻzingiz sinab koʻring |
|---|---|---|
| 1 Savol | Yaqinlashuvchi attention nega haqiqatda tezlashmadi — xotira qatlamlari (SRAM 19TB/s va HBM 1.5TB/s) | — |
| 2 Usul | Blokka boʻlish → K·V ni olib kelish → Q ni aylanib hisoblash → yigʻindi daftariga birlashtirish → orqaga qaytishda qayta hisoblash | Bosqich tugmalari |
| Natija ① | Ombor gidi Θ(Nd+N²) → Θ(N²d²/M), 2-rasm: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Gidi hisoblagich · sinchli tashish |
| Natija ② | Onlayn softmax (m, ℓ) bilan boʻlganda ham javob bir xil — aniq attention | Blokli softmax tajribasi |
| Natija ③ | BERT·GPT-2 oʻqitish tezligi, uzun kontekst (Path-X 61.4), 20- va 21-jadval benchmarklari | Uzunlik boʻyicha vaqt va xotira grafiklari |
| Model laboratoriyasi | Yigʻish → kosalarni boʻlish → qayta hisoblashni bittadan yoqish | Blok oʻlchami sürgichi |
| Bellashuv | FLOP kam boʻlgan tez boʻladimi? (Hukm: asl matndagi oʻlchov) | Bashorat → natijani koʻrish |

Sahifa oxirida **bilimlar indeksi** (qidiruv · mini-graf) va **ontologiya va bibliografiya toʻplami** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP ichida) bor.

## Aniqlik belgisi

- Maqola raqamlari asl holicha olingan (yaxlitlanmagan). Ekranda `asl matn` belgisi bilan koʻrsatiladi.
- Simulyatsiya, hisoblagich doimiylari va namunaviy ballar tushuntirish uchun modeldir va kanvasda sariq muhr bilan belgilangan.
- Bu sharh 2022-yil arXiv v2 va o‘sha davrdagi A100 kabi GPU’lar asosida yozilgan. Keyingi tahrirlar va davomiy tadqiqotlar bu yerda ko‘rib chiqilmagan.

## Repozitoriy tuzilishi

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pages orqali ochish

Settings → Pages → Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib qoʻysangiz, yuqoridagi manzilda ochiq boʻladi. Mahalliy holatda `index.html` ni ikki marta bosish ham yetarli.

## Bu sahifani iqtibos keltirish

> Ahn Sangsun (2026). Chaqmoq attention — omborga kamroq borib tez boʻlish (FlashAttention maqolasi izohi). Inference Engineering study 3-hafta, 1-maqola, v1.0.

## Mualliflik huquqi

- Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) — [Tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Qahramonlar Doktor · yordamchi · Meva pashshasi tadqiqotchisi · AbaBot © Ahn Sangsun
- Maqola mazmuni, rasm va jadvallarning mualliflik huquqi asl mualliflarga tegishli. Bu repozitoriy oʻquv maqsadidagi izohdir.

---

<a id="ru"></a>

# Учебный курс по инженерии инференса, статья 1 · Молниеносное внимание (FlashAttention)

![Обложка «Молниеносное внимание»](assets/img/cover_03_960.webp)

> Можно ли в несколько раз ускорить внимание, не сокращая вычислений?

**Интерактивный разбор статьи о FlashAttention**, который ведут четыре персонажа лаборатории: Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Ничего устанавливать не нужно, откройте прямо в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html
- **Страница разбора:** [`03_flash_attention.html`](03_flash_attention.ru.html)
- **Оригинал:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Языки

Эту серию можно читать на корейском языке (оригинал) и в шести иностранных переводах.

- Как выбрать: нажмите поле выбора языка 🌐 в верхнем меню или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в этом языке. Если вы зашли по адресу перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Что узнаете

| Раздел | Содержание | Попробуйте сами |
|---|---|---|
| 1 Вопрос | Почему приближённое внимание на практике не стало быстрее — иерархия памяти (SRAM 19 ТБ/с против HBM 1,5 ТБ/с) | — |
| 2 Метод | Разбиение на блоки → загрузка K и V → проход по Q и вычисление → объединение статистик → пересчёт в обратном проходе | Кнопки шагов |
| Результат ① | Обращения к памяти Θ(Nd+N²) → Θ(N²d²/M), рисунок 2: 40,3 → 4,4 ГБ, 41,7 → 7,3 мс | Калькулятор обращений · перенос подносов |
| Результат ② | Разбиение с онлайн-софтмаксом (m, ℓ) даёт тот же ответ — точное внимание | Эксперимент с блочным softmax |
| Результат ③ | Скорость обучения BERT и GPT-2, длинный контекст (Path-X 61,4), бенчмарки из таблиц 20 и 21 | Графики времени и памяти по длине последовательности |
| Модельная лаборатория | Собрать вместе → разделить на подносы → включать пересчёт по одному | Ползунок размера блока |
| Поединок | Быстрее ли тот, у кого меньше FLOP? (Вердикт: измерения из статьи) | Прогноз → показать результат |

В конце страницы есть **указатель знаний** (поиск и мини-граф) и **пакет онтологии и библиографии** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS в одном ZIP).

## Пометки о точности

- Данные статьи перенесены как есть (без округления). На экране они помечены чипом `Оригинал`.
- Симуляции, константы калькуляторов и примерные баллы — учебные модели, на холсте стоит жёлтая метка.
- Bu sharh 2022-yil arXiv v2 va o‘sha davrdagi A100 kabi GPU’lar asosida yozilgan. Keyingi tahrirlar va davomiy tadqiqotlar bu yerda ko‘rib chiqilmagan.

## Структура репозитория

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Открыть через GitHub Pages

Settings → Pages → Source — **Deploy from a branch**, Branch — **main / (root)**. После этого страница будет доступна по адресу выше. Локально можно просто дважды щёлкнуть `index.html`.

## Процитировать эту страницу

> Ан Сансун (2026). Молниеносное внимание — меньше обращений к хранилищу, быстрее работа (разбор статьи FlashAttention). Учебный курс по инженерии инференса, 3-я неделя, статья 1, v1.0.

## Авторские права

- Текст · Ан Сансун (генеральный директор M-Robo) — [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Персонажи Доктор, ассистент, Исследователь-дрозофила и АбаБот © Ан Сансун
- Авторские права на содержание, рисунки и таблицы статьи принадлежат её авторам. Этот репозиторий — учебный разбор.

---

<a id="vi"></a>

# Nghiên cứu suy luận kỹ thuật tuần 3 · Bài báo 1 — Chú ý chớp nhoáng (FlashAttention)

![Ảnh bìa Chú ý chớp nhoáng](assets/img/cover_03_960.webp)

> Không giảm phép tính, liệu chú ý có thể nhanh hơn nhiều lần?

Đây là **trang giải thích bài báo FlashAttention có tính tương tác**, do bốn nhân vật của phòng thí nghiệm — Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot — dẫn dắt. Không cần cài đặt gì, mở trực tiếp trên trình duyệt.

- **Đọc ngay:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html
- **Trang giải thích:** [`03_flash_attention.html`](03_flash_attention.vi.html)
- **Nguyên văn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Ngôn ngữ

Chuỗi này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Mục | Nội dung | Tự làm thử |
|---|---|---|
| 1 Câu hỏi | Vì sao chú ý xấp xỉ không thực sự nhanh hơn — phân tầng bộ nhớ (SRAM 19TB/s so với HBM 1.5TB/s) | — |
| 2 Phương pháp | Chia khối → đưa K·V lên → vòng Q để tính → gộp bằng ghi chú → tính lại khi lan truyền ngược | Nút từng bước |
| Kết quả ① | Đi lại kho Θ(Nd+N²) → Θ(N²d²/M), hình 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Máy tính đi lại · Bưng khay |
| Kết quả ② | Chia nhỏ bằng softmax trực tuyến (m, ℓ) vẫn cho cùng đáp án — chú ý chính xác | Thí nghiệm softmax theo khối |
| Kết quả ③ | Tốc độ huấn luyện BERT·GPT-2, ngữ cảnh dài (Path-X 61.4), điểm chuẩn bảng 20·21 | Đồ thị thời gian·bộ nhớ theo độ dài |
| Thang kỹ thuật | Gom lại → chia khay → bật lại việc tính toán từng cái một | Thanh trượt kích thước khối |
| Đối đầu | Ít FLOP hơn thì có nhanh hơn không? (Phán quyết: số đo thực tế của bài báo) | Dự đoán → Xem kết quả |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·đồ thị mini) và **Gói bản thể học·thư mục** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS gộp trong một ZIP).

## Ký hiệu độ chính xác

- Số liệu của bài báo được chép nguyên văn (không làm tròn). Trên màn hình hiển thị bằng nhãn `nguyên văn`.
- Mô phỏng, hằng số máy tính và điểm ví dụ là mô hình minh họa, trên canvas được đóng dấu vàng.
- Bu sharh 2022-yil arXiv v2 va o‘sha davrdagi A100 kabi GPU’lar asosida yozilgan. Keyingi tahrirlar va davomiy tadqiqotlar bu yerda ko‘rib chiqilmagan.

## Cấu trúc kho lưu trữ

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Mở bằng GitHub Pages

Đặt Settings → Pages → Source là **Deploy from a branch**, Branch là **main / (root)** thì sẽ công khai ở địa chỉ trên. Chạy cục bộ có thể nhấp đúp `index.html`.

## Trích dẫn trang này

> Ahn Sangsun (2026). Chú ý chớp nhoáng — đi lại kho ít hơn thì nhanh hơn (Giải thích bài báo FlashAttention). Bài báo 1 tuần 3 nghiên cứu suy luận kỹ thuật, v1.0.

## Bản quyền

- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) — [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Nhân vật Tiến sĩ · Trợ lý · Nhà nghiên cứu Ruồi giấm · AbaBot © Ahn Sangsun
- Bản quyền nội dung, hình và bảng của bài báo thuộc về tác giả gốc; kho lưu trữ này là giải thích phục vụ học tập.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Учебный курс по инженерии инференса, статья 1 · Молниеносное внимание (FlashAttention)

![Обложка «Молниеносное внимание»](assets/img/cover_03_960.webp)

> Можно ли в несколько раз ускорить внимание, не сокращая вычислений?

**Интерактивный разбор статьи о FlashAttention**, который ведут четыре персонажа лаборатории: Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Ничего устанавливать не нужно, откройте прямо в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html
- **Страница разбора:** [`03_flash_attention.html`](03_flash_attention.ru.html)
- **Оригинал:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Языки

Эту серию можно читать на корейском языке (оригинал) и в шести иностранных переводах.

- Как выбрать: нажмите поле выбора языка 🌐 в верхнем меню или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в этом языке. Если вы зашли по адресу перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Что узнаете

| Раздел | Содержание | Попробуйте сами |
|---|---|---|
| 1 Вопрос | Почему приближённое внимание на практике не стало быстрее — иерархия памяти (SRAM 19 ТБ/с против HBM 1,5 ТБ/с) | — |
| 2 Метод | Разбиение на блоки → загрузка K и V → проход по Q и вычисление → объединение статистик → пересчёт в обратном проходе | Кнопки шагов |
| Результат ① | Обращения к памяти Θ(Nd+N²) → Θ(N²d²/M), рисунок 2: 40,3 → 4,4 ГБ, 41,7 → 7,3 мс | Калькулятор обращений · перенос подносов |
| Результат ② | Разбиение с онлайн-софтмаксом (m, ℓ) даёт тот же ответ — точное внимание | Эксперимент с блочным softmax |
| Результат ③ | Скорость обучения BERT и GPT-2, длинный контекст (Path-X 61,4), бенчмарки из таблиц 20 и 21 | Графики времени и памяти по длине последовательности |
| Модельная лаборатория | Собрать вместе → разделить на подносы → включать пересчёт по одному | Ползунок размера блока |
| Поединок | Быстрее ли тот, у кого меньше FLOP? (Вердикт: измерения из статьи) | Прогноз → показать результат |

В конце страницы есть **указатель знаний** (поиск и мини-граф) и **пакет онтологии и библиографии** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS в одном ZIP).

## Пометки о точности

- Данные статьи перенесены как есть (без округления). На экране они помечены чипом `Оригинал`.
- Симуляции, константы калькуляторов и примерные баллы — учебные модели, на холсте стоит жёлтая метка.
- Это пояснение основано на препринте arXiv v2 (2022) и на GPU того времени, например A100. Более поздние редакции и последующие исследования здесь не рассматриваются.

## Структура репозитория

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Открыть через GitHub Pages

Settings → Pages → Source — **Deploy from a branch**, Branch — **main / (root)**. После этого страница будет доступна по адресу выше. Локально можно просто дважды щёлкнуть `index.html`.

## Процитировать эту страницу

> Ан Сансун (2026). Молниеносное внимание — меньше обращений к хранилищу, быстрее работа (разбор статьи FlashAttention). Учебный курс по инженерии инференса, 3-я неделя, статья 1, v1.0.

## Авторские права

- Текст · Ан Сансун (генеральный директор M-Robo) — [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Персонажи Доктор, ассистент, Исследователь-дрозофила и АбаБот © Ан Сансун
- Авторские права на содержание, рисунки и таблицы статьи принадлежат её авторам. Этот репозиторий — учебный разбор.

---

<a id="en"></a>

# Inference Engineering Study, Week 3 · Paper 1 — Lightning Attention (FlashAttention)

![Lightning Attention cover](assets/img/cover_03_960.webp)

> Without computing less, can we make attention many times faster?

This is an **interactive explainer of the FlashAttention paper**, presented by four characters from the lab: the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot. Nothing to install; open it directly in your browser.

- **Read now:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html
- **Explainer page:** [`03_flash_attention.html`](03_flash_attention.en.html)
- **Original paper:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Languages

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as-is.
- Add `?lang=en` (and similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## What you'll learn

| Section | Content | Try it yourself |
|---|---|---|
| 1 Question | Why didn't approximate attention actually get faster? — the memory hierarchy (SRAM 19TB/s vs HBM 1.5TB/s) | — |
| 2 Method | Split into blocks → load K·V → loop over Q and compute → merge with running statistics → recompute in the backward pass | Step buttons |
| Result ① | Warehouse round trips Θ(Nd+N²) → Θ(N²d²/M); Figure 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Round-trip calculator · tray carrying |
| Result ② | Even when split with online softmax (m, ℓ), the answer is identical — exact attention | Block softmax experiment |
| Result ③ | BERT·GPT-2 training speed, long context (Path-X 61.4), Tables 20·21 benchmarks | Graphs of time and memory by length |
| Model Lab | Batch the work → split into trays → turn on recomputation one at a time | Block size slider |
| Showdown | Does the one with fewer FLOPs run faster? (Verdict: the paper's measured values) | Predict → Show result |

At the end of the page are the **Knowledge index** (search and a mini graph) and the **Ontology & bibliography package** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS in a single ZIP).

## Accuracy notes

- Paper numbers are carried over exactly as published (not rounded). They are marked with a `Paper` chip on screen.
- Simulations, calculator constants, and example scores are illustrative models, and the canvas is stamped with a yellow mark.
- Это пояснение основано на препринте arXiv v2 (2022) и на GPU того времени, например A100. Более поздние редакции и последующие исследования здесь не рассматриваются.

## Repository structure

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Open with GitHub Pages

Set Settings → Pages → Source to **Deploy from a branch** and Branch to **main / (root)**, and it will be published at the address above. Locally, you can simply double-click `index.html`.

## Cite this page

> Ahn Sangsun (2026). Lightning Attention — fewer trips to the warehouse makes it faster (FlashAttention paper explainer). Inference Engineering Study, Week 3 Paper 1, v1.0.

## Copyright

- Written by Ahn Sangsun (CEO, M-Robo Inc.) — [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Characters Doctor · Assistant · Fruit Fly Researcher · AbaBot © Ahn Sangsun
- Copyright of the paper's text, figures, and tables belongs to the original authors; this repository is a learning explainer.

---

<a id="zh"></a>

# 推理工程学习小组第 3 周 · 论文 1 — 闪电注意力 (FlashAttention)

![闪电注意力封面](assets/img/cover_03_960.webp)

> 不减少计算量，能否让注意力快上好几倍？

由博士、助手（Haru）、果蝇研究员、算盘宝四个实验室角色主讲的 **FlashAttention 论文交互式解读**。无需安装，直接在浏览器中打开。

- **直接阅读：** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html
- **解读页面：** [`03_flash_attention.html`](03_flash_attention.zh.html)
- **原文：** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 语言

本系列可以以韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 能学到什么

| 节 | 内容 | 亲自尝试 |
|---|---|---|
| 1 问题 | 近似注意力为什么没有真正变快 — 内存层级（SRAM 19TB/s 对 HBM 1.5TB/s） | — |
| 2 方法 | 分块 → 把 K·V 搬上来 → 循环 Q 进行计算 → 用笔记合并 → 反向重新计算 | 步骤按钮 |
| 结果 ① | 仓库往返 Θ(Nd+N²) → Θ(N²d²/M)，图 2：40.3 → 4.4 GB，41.7 → 7.3 ms | 往返计算器 · 搬托盘 |
| 结果 ② | 即使用在线 softmax(m, ℓ) 分块，答案也完全相同 — 精确注意力 | 分块 softmax 实验 |
| 结果 ③ | BERT·GPT-2 训练速度、长上下文（Path-X 61.4）、表 20·21 基准测试 | 各长度的时间·内存图 |
| 模型实验室 | 合并运算 → 切分托盘 → 逐一开启重新计算 | 块大小滑块 |
| 对决 | FLOP 少的一方会更快吗？（判定：原文实测值） | 预测 → 查看结果 |

页面末尾有**知识索引**（搜索·迷你图谱）和**本体·文献包**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包成一个 ZIP）。

## 准确性标记

- 论文数值按原文照录（未做四舍五入）。页面以 `原文` 标签标示。
- 模拟、计算器常数和示例分数为说明用模型，画布上已盖上黄色印章。
- Это пояснение основано на препринте arXiv v2 (2022) и на GPU того времени, например A100. Более поздние редакции и последующие исследования здесь не рассматриваются.

## 仓库结构

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## 通过 GitHub Pages 打开

在 Settings → Pages → Source 中选择 **Deploy from a branch**，Branch 设为 **main / (root)**，即可在上述地址公开。本地也可直接双击 `index.html` 打开。

## 引用本页

> 安相善 (2026). 闪电注意力 — 减少仓库往返就会变快（FlashAttention 论文解读）. 推理工程学习小组第 3 周论文 1, v1.0.

## 版权

- 文章 · 安相善（M-Robo 公司 CEO） — [简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 角色博士 · 助手 · 果蝇研究员 · 算盘宝 © 安相善
- 论文内容、图和表的版权归原作者所有，本仓库为学习用解读。

---

<a id="ja"></a>

# 推論エンジニアリングスタディ3週目 · 論文1 — 稲妻アテンション (FlashAttention)

![稲妻アテンション表紙](assets/img/cover_03_960.webp)

> 計算を減らさなくても、アテンションを何倍も速くできるのか？

博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボット、研究室の4人のキャラクターが進める **FlashAttention論文のインタラクティブ解説**です。インストール不要で、ブラウザからすぐ開けます。

- **すぐ読む:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html
- **解説ページ:** [`03_flash_attention.html`](03_flash_attention.ja.html)
- **原文:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 何を学ぶか

| 節 | 内容 | 自分でやってみる |
|---|---|---|
| 1 質問 | 近似アテンションはなぜ実際には速くならなかったのか — メモリ階層（SRAM 19TB/s vs HBM 1.5TB/s） | — |
| 2 方法 | ブロックに分ける → K·Vを持ち上げる → Qをめぐって計算 → メモで合わせる → 逆方向は計算し直す | ステップボタン |
| 結果① | 倉庫の往復 Θ(Nd+N²) → Θ(N²d²/M)、図2: 40.3 → 4.4 GB、41.7 → 7.3 ms | 往復計算機 · お盆運び |
| 結果② | オンラインソフトマックス(m, ℓ)で分割しても答えは同じ — 厳密なアテンション | ブロックソフトマックス実験 |
| 結果③ | BERT·GPT-2の学習速度、長い文脈（Path-X 61.4）、表20·21のベンチマーク | 長さ別の時間·メモリのグラフ |
| モデル実験室 | まとめて処理 → お盆に分ける → 再計算を一つずつオンにする | ブロックサイズのスライダー |
| 対決 | FLOPが少ない方が速いのか？（判定: 原文の実測値） | 予測 → 結果を見る |

ページの最後には**知識索引**（検索・ミニグラフ）と**オントロジー·書誌パッケージ**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RISをZIP一つに）があります。

## 正確性の表示

- 論文の数値は原文のまま移しました（丸めていません）。画面には`原文`のチップで表示します。
- シミュレーション・計算機の定数・例示のスコアは説明用のモデルで、キャンバスに黄色のスタンプを押しています。
- Это пояснение основано на препринте arXiv v2 (2022) и на GPU того времени, например A100. Более поздние редакции и последующие исследования здесь не рассматриваются.

## リポジトリの構成

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pagesで開く

Settings → Pages → Sourceを **Deploy from a branch**、Branchを **main / (root)** にすると上のアドレスで公開されます。ローカルでは`index.html`をダブルクリックしても開けます。

## このページを引用する

> 安相善 (2026). 稲妻アテンション — 倉庫を減らせば速くなる（FlashAttention論文解説）. 推論エンジニアリングスタディ3週目 論文1, v1.0.

## 著作権

- 記事 · 安相善（株式会社M-Robo 代表） — [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- キャラクター 博士 · 助手 · ショウジョウバエ研究員 · アバボット © 安相善
- 論文の内容・図・表の著作権は原著者にあり、このリポジトリは学習用の解説です。

---

<a id="uz"></a>

# Inference Engineering study 3-hafta · 1-maqola — Chaqmoq attention (FlashAttention)

![Chaqmoq attention muqovasi](assets/img/cover_03_960.webp)

> Hisoblashni kamaytirmasdan ham e'tiborni bir necha marta tezlashtirish mumkinmi?

Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot — laboratoriyaning toʻrt qahramoni olib boradigan **FlashAttention maqolasi interaktiv izohi**. Oʻrnatish shart emas, brauzerda darhol ochiladi.

- **Darhol oʻqish:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html
- **Izoh sahifasi:** [`03_flash_attention.html`](03_flash_attention.uz.html)
- **Asl matn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Nimalarni oʻrganasiz

| Boʻlim | Mazmun | Oʻzingiz sinab koʻring |
|---|---|---|
| 1 Savol | Yaqinlashuvchi attention nega haqiqatda tezlashmadi — xotira qatlamlari (SRAM 19TB/s va HBM 1.5TB/s) | — |
| 2 Usul | Blokka boʻlish → K·V ni olib kelish → Q ni aylanib hisoblash → yigʻindi daftariga birlashtirish → orqaga qaytishda qayta hisoblash | Bosqich tugmalari |
| Natija ① | Ombor gidi Θ(Nd+N²) → Θ(N²d²/M), 2-rasm: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Gidi hisoblagich · sinchli tashish |
| Natija ② | Onlayn softmax (m, ℓ) bilan boʻlganda ham javob bir xil — aniq attention | Blokli softmax tajribasi |
| Natija ③ | BERT·GPT-2 oʻqitish tezligi, uzun kontekst (Path-X 61.4), 20- va 21-jadval benchmarklari | Uzunlik boʻyicha vaqt va xotira grafiklari |
| Model laboratoriyasi | Yigʻish → kosalarni boʻlish → qayta hisoblashni bittadan yoqish | Blok oʻlchami sürgichi |
| Bellashuv | FLOP kam boʻlgan tez boʻladimi? (Hukm: asl matndagi oʻlchov) | Bashorat → natijani koʻrish |

Sahifa oxirida **bilimlar indeksi** (qidiruv · mini-graf) va **ontologiya va bibliografiya toʻplami** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP ichida) bor.

## Aniqlik belgisi

- Maqola raqamlari asl holicha olingan (yaxlitlanmagan). Ekranda `asl matn` belgisi bilan koʻrsatiladi.
- Simulyatsiya, hisoblagich doimiylari va namunaviy ballar tushuntirish uchun modeldir va kanvasda sariq muhr bilan belgilangan.
- Это пояснение основано на препринте arXiv v2 (2022) и на GPU того времени, например A100. Более поздние редакции и последующие исследования здесь не рассматриваются.

## Repozitoriy tuzilishi

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pages orqali ochish

Settings → Pages → Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib qoʻysangiz, yuqoridagi manzilda ochiq boʻladi. Mahalliy holatda `index.html` ni ikki marta bosish ham yetarli.

## Bu sahifani iqtibos keltirish

> Ahn Sangsun (2026). Chaqmoq attention — omborga kamroq borib tez boʻlish (FlashAttention maqolasi izohi). Inference Engineering study 3-hafta, 1-maqola, v1.0.

## Mualliflik huquqi

- Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) — [Tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Qahramonlar Doktor · yordamchi · Meva pashshasi tadqiqotchisi · AbaBot © Ahn Sangsun
- Maqola mazmuni, rasm va jadvallarning mualliflik huquqi asl mualliflarga tegishli. Bu repozitoriy oʻquv maqsadidagi izohdir.

---

<a id="ru"></a>

# Учебный курс по инженерии инференса, статья 1 · Молниеносное внимание (FlashAttention)

![Обложка «Молниеносное внимание»](assets/img/cover_03_960.webp)

> Можно ли в несколько раз ускорить внимание, не сокращая вычислений?

**Интерактивный разбор статьи о FlashAttention**, который ведут четыре персонажа лаборатории: Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Ничего устанавливать не нужно, откройте прямо в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html
- **Страница разбора:** [`03_flash_attention.html`](03_flash_attention.ru.html)
- **Оригинал:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Языки

Эту серию можно читать на корейском языке (оригинал) и в шести иностранных переводах.

- Как выбрать: нажмите поле выбора языка 🌐 в верхнем меню или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в этом языке. Если вы зашли по адресу перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Что узнаете

| Раздел | Содержание | Попробуйте сами |
|---|---|---|
| 1 Вопрос | Почему приближённое внимание на практике не стало быстрее — иерархия памяти (SRAM 19 ТБ/с против HBM 1,5 ТБ/с) | — |
| 2 Метод | Разбиение на блоки → загрузка K и V → проход по Q и вычисление → объединение статистик → пересчёт в обратном проходе | Кнопки шагов |
| Результат ① | Обращения к памяти Θ(Nd+N²) → Θ(N²d²/M), рисунок 2: 40,3 → 4,4 ГБ, 41,7 → 7,3 мс | Калькулятор обращений · перенос подносов |
| Результат ② | Разбиение с онлайн-софтмаксом (m, ℓ) даёт тот же ответ — точное внимание | Эксперимент с блочным softmax |
| Результат ③ | Скорость обучения BERT и GPT-2, длинный контекст (Path-X 61,4), бенчмарки из таблиц 20 и 21 | Графики времени и памяти по длине последовательности |
| Модельная лаборатория | Собрать вместе → разделить на подносы → включать пересчёт по одному | Ползунок размера блока |
| Поединок | Быстрее ли тот, у кого меньше FLOP? (Вердикт: измерения из статьи) | Прогноз → показать результат |

В конце страницы есть **указатель знаний** (поиск и мини-граф) и **пакет онтологии и библиографии** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS в одном ZIP).

## Пометки о точности

- Данные статьи перенесены как есть (без округления). На экране они помечены чипом `Оригинал`.
- Симуляции, константы калькуляторов и примерные баллы — учебные модели, на холсте стоит жёлтая метка.
- Это пояснение основано на препринте arXiv v2 (2022) и на GPU того времени, например A100. Более поздние редакции и последующие исследования здесь не рассматриваются.

## Структура репозитория

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Открыть через GitHub Pages

Settings → Pages → Source — **Deploy from a branch**, Branch — **main / (root)**. После этого страница будет доступна по адресу выше. Локально можно просто дважды щёлкнуть `index.html`.

## Процитировать эту страницу

> Ан Сансун (2026). Молниеносное внимание — меньше обращений к хранилищу, быстрее работа (разбор статьи FlashAttention). Учебный курс по инженерии инференса, 3-я неделя, статья 1, v1.0.

## Авторские права

- Текст · Ан Сансун (генеральный директор M-Robo) — [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Персонажи Доктор, ассистент, Исследователь-дрозофила и АбаБот © Ан Сансун
- Авторские права на содержание, рисунки и таблицы статьи принадлежат её авторам. Этот репозиторий — учебный разбор.

---

<a id="vi"></a>

# Nghiên cứu suy luận kỹ thuật tuần 3 · Bài báo 1 — Chú ý chớp nhoáng (FlashAttention)

![Ảnh bìa Chú ý chớp nhoáng](assets/img/cover_03_960.webp)

> Không giảm phép tính, liệu chú ý có thể nhanh hơn nhiều lần?

Đây là **trang giải thích bài báo FlashAttention có tính tương tác**, do bốn nhân vật của phòng thí nghiệm — Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot — dẫn dắt. Không cần cài đặt gì, mở trực tiếp trên trình duyệt.

- **Đọc ngay:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html
- **Trang giải thích:** [`03_flash_attention.html`](03_flash_attention.vi.html)
- **Nguyên văn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Ngôn ngữ

Chuỗi này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Mục | Nội dung | Tự làm thử |
|---|---|---|
| 1 Câu hỏi | Vì sao chú ý xấp xỉ không thực sự nhanh hơn — phân tầng bộ nhớ (SRAM 19TB/s so với HBM 1.5TB/s) | — |
| 2 Phương pháp | Chia khối → đưa K·V lên → vòng Q để tính → gộp bằng ghi chú → tính lại khi lan truyền ngược | Nút từng bước |
| Kết quả ① | Đi lại kho Θ(Nd+N²) → Θ(N²d²/M), hình 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Máy tính đi lại · Bưng khay |
| Kết quả ② | Chia nhỏ bằng softmax trực tuyến (m, ℓ) vẫn cho cùng đáp án — chú ý chính xác | Thí nghiệm softmax theo khối |
| Kết quả ③ | Tốc độ huấn luyện BERT·GPT-2, ngữ cảnh dài (Path-X 61.4), điểm chuẩn bảng 20·21 | Đồ thị thời gian·bộ nhớ theo độ dài |
| Thang kỹ thuật | Gom lại → chia khay → bật lại việc tính toán từng cái một | Thanh trượt kích thước khối |
| Đối đầu | Ít FLOP hơn thì có nhanh hơn không? (Phán quyết: số đo thực tế của bài báo) | Dự đoán → Xem kết quả |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·đồ thị mini) và **Gói bản thể học·thư mục** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS gộp trong một ZIP).

## Ký hiệu độ chính xác

- Số liệu của bài báo được chép nguyên văn (không làm tròn). Trên màn hình hiển thị bằng nhãn `nguyên văn`.
- Mô phỏng, hằng số máy tính và điểm ví dụ là mô hình minh họa, trên canvas được đóng dấu vàng.
- Это пояснение основано на препринте arXiv v2 (2022) и на GPU того времени, например A100. Более поздние редакции и последующие исследования здесь не рассматриваются.

## Cấu trúc kho lưu trữ

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Mở bằng GitHub Pages

Đặt Settings → Pages → Source là **Deploy from a branch**, Branch là **main / (root)** thì sẽ công khai ở địa chỉ trên. Chạy cục bộ có thể nhấp đúp `index.html`.

## Trích dẫn trang này

> Ahn Sangsun (2026). Chú ý chớp nhoáng — đi lại kho ít hơn thì nhanh hơn (Giải thích bài báo FlashAttention). Bài báo 1 tuần 3 nghiên cứu suy luận kỹ thuật, v1.0.

## Bản quyền

- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) — [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Nhân vật Tiến sĩ · Trợ lý · Nhà nghiên cứu Ruồi giấm · AbaBot © Ahn Sangsun
- Bản quyền nội dung, hình và bảng của bài báo thuộc về tác giả gốc; kho lưu trữ này là giải thích phục vụ học tập.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Nghiên cứu suy luận kỹ thuật tuần 3 · Bài báo 1 — Chú ý chớp nhoáng (FlashAttention)

![Ảnh bìa Chú ý chớp nhoáng](assets/img/cover_03_960.webp)

> Không giảm phép tính, liệu chú ý có thể nhanh hơn nhiều lần?

Đây là **trang giải thích bài báo FlashAttention có tính tương tác**, do bốn nhân vật của phòng thí nghiệm — Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot — dẫn dắt. Không cần cài đặt gì, mở trực tiếp trên trình duyệt.

- **Đọc ngay:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html
- **Trang giải thích:** [`03_flash_attention.html`](03_flash_attention.vi.html)
- **Nguyên văn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Ngôn ngữ

Chuỗi này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Mục | Nội dung | Tự làm thử |
|---|---|---|
| 1 Câu hỏi | Vì sao chú ý xấp xỉ không thực sự nhanh hơn — phân tầng bộ nhớ (SRAM 19TB/s so với HBM 1.5TB/s) | — |
| 2 Phương pháp | Chia khối → đưa K·V lên → vòng Q để tính → gộp bằng ghi chú → tính lại khi lan truyền ngược | Nút từng bước |
| Kết quả ① | Đi lại kho Θ(Nd+N²) → Θ(N²d²/M), hình 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Máy tính đi lại · Bưng khay |
| Kết quả ② | Chia nhỏ bằng softmax trực tuyến (m, ℓ) vẫn cho cùng đáp án — chú ý chính xác | Thí nghiệm softmax theo khối |
| Kết quả ③ | Tốc độ huấn luyện BERT·GPT-2, ngữ cảnh dài (Path-X 61.4), điểm chuẩn bảng 20·21 | Đồ thị thời gian·bộ nhớ theo độ dài |
| Thang kỹ thuật | Gom lại → chia khay → bật lại việc tính toán từng cái một | Thanh trượt kích thước khối |
| Đối đầu | Ít FLOP hơn thì có nhanh hơn không? (Phán quyết: số đo thực tế của bài báo) | Dự đoán → Xem kết quả |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·đồ thị mini) và **Gói bản thể học·thư mục** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS gộp trong một ZIP).

## Ký hiệu độ chính xác

- Số liệu của bài báo được chép nguyên văn (không làm tròn). Trên màn hình hiển thị bằng nhãn `nguyên văn`.
- Mô phỏng, hằng số máy tính và điểm ví dụ là mô hình minh họa, trên canvas được đóng dấu vàng.
- Phần giải thích này dựa trên arXiv v2 năm 2022 và các GPU thời điểm đó như A100. Không đề cập đến các bản sửa đổi hay nghiên cứu tiếp theo sau đó.

## Cấu trúc kho lưu trữ

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Mở bằng GitHub Pages

Đặt Settings → Pages → Source là **Deploy from a branch**, Branch là **main / (root)** thì sẽ công khai ở địa chỉ trên. Chạy cục bộ có thể nhấp đúp `index.html`.

## Trích dẫn trang này

> Ahn Sangsun (2026). Chú ý chớp nhoáng — đi lại kho ít hơn thì nhanh hơn (Giải thích bài báo FlashAttention). Bài báo 1 tuần 3 nghiên cứu suy luận kỹ thuật, v1.0.

## Bản quyền

- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) — [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Nhân vật Tiến sĩ · Trợ lý · Nhà nghiên cứu Ruồi giấm · AbaBot © Ahn Sangsun
- Bản quyền nội dung, hình và bảng của bài báo thuộc về tác giả gốc; kho lưu trữ này là giải thích phục vụ học tập.

---

<a id="en"></a>

# Inference Engineering Study, Week 3 · Paper 1 — Lightning Attention (FlashAttention)

![Lightning Attention cover](assets/img/cover_03_960.webp)

> Without computing less, can we make attention many times faster?

This is an **interactive explainer of the FlashAttention paper**, presented by four characters from the lab: the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot. Nothing to install; open it directly in your browser.

- **Read now:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html
- **Explainer page:** [`03_flash_attention.html`](03_flash_attention.en.html)
- **Original paper:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Languages

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as-is.
- Add `?lang=en` (and similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## What you'll learn

| Section | Content | Try it yourself |
|---|---|---|
| 1 Question | Why didn't approximate attention actually get faster? — the memory hierarchy (SRAM 19TB/s vs HBM 1.5TB/s) | — |
| 2 Method | Split into blocks → load K·V → loop over Q and compute → merge with running statistics → recompute in the backward pass | Step buttons |
| Result ① | Warehouse round trips Θ(Nd+N²) → Θ(N²d²/M); Figure 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Round-trip calculator · tray carrying |
| Result ② | Even when split with online softmax (m, ℓ), the answer is identical — exact attention | Block softmax experiment |
| Result ③ | BERT·GPT-2 training speed, long context (Path-X 61.4), Tables 20·21 benchmarks | Graphs of time and memory by length |
| Model Lab | Batch the work → split into trays → turn on recomputation one at a time | Block size slider |
| Showdown | Does the one with fewer FLOPs run faster? (Verdict: the paper's measured values) | Predict → Show result |

At the end of the page are the **Knowledge index** (search and a mini graph) and the **Ontology & bibliography package** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS in a single ZIP).

## Accuracy notes

- Paper numbers are carried over exactly as published (not rounded). They are marked with a `Paper` chip on screen.
- Simulations, calculator constants, and example scores are illustrative models, and the canvas is stamped with a yellow mark.
- Phần giải thích này dựa trên arXiv v2 năm 2022 và các GPU thời điểm đó như A100. Không đề cập đến các bản sửa đổi hay nghiên cứu tiếp theo sau đó.

## Repository structure

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Open with GitHub Pages

Set Settings → Pages → Source to **Deploy from a branch** and Branch to **main / (root)**, and it will be published at the address above. Locally, you can simply double-click `index.html`.

## Cite this page

> Ahn Sangsun (2026). Lightning Attention — fewer trips to the warehouse makes it faster (FlashAttention paper explainer). Inference Engineering Study, Week 3 Paper 1, v1.0.

## Copyright

- Written by Ahn Sangsun (CEO, M-Robo Inc.) — [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Characters Doctor · Assistant · Fruit Fly Researcher · AbaBot © Ahn Sangsun
- Copyright of the paper's text, figures, and tables belongs to the original authors; this repository is a learning explainer.

---

<a id="zh"></a>

# 推理工程学习小组第 3 周 · 论文 1 — 闪电注意力 (FlashAttention)

![闪电注意力封面](assets/img/cover_03_960.webp)

> 不减少计算量，能否让注意力快上好几倍？

由博士、助手（Haru）、果蝇研究员、算盘宝四个实验室角色主讲的 **FlashAttention 论文交互式解读**。无需安装，直接在浏览器中打开。

- **直接阅读：** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html
- **解读页面：** [`03_flash_attention.html`](03_flash_attention.zh.html)
- **原文：** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 语言

本系列可以以韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 能学到什么

| 节 | 内容 | 亲自尝试 |
|---|---|---|
| 1 问题 | 近似注意力为什么没有真正变快 — 内存层级（SRAM 19TB/s 对 HBM 1.5TB/s） | — |
| 2 方法 | 分块 → 把 K·V 搬上来 → 循环 Q 进行计算 → 用笔记合并 → 反向重新计算 | 步骤按钮 |
| 结果 ① | 仓库往返 Θ(Nd+N²) → Θ(N²d²/M)，图 2：40.3 → 4.4 GB，41.7 → 7.3 ms | 往返计算器 · 搬托盘 |
| 结果 ② | 即使用在线 softmax(m, ℓ) 分块，答案也完全相同 — 精确注意力 | 分块 softmax 实验 |
| 结果 ③ | BERT·GPT-2 训练速度、长上下文（Path-X 61.4）、表 20·21 基准测试 | 各长度的时间·内存图 |
| 模型实验室 | 合并运算 → 切分托盘 → 逐一开启重新计算 | 块大小滑块 |
| 对决 | FLOP 少的一方会更快吗？（判定：原文实测值） | 预测 → 查看结果 |

页面末尾有**知识索引**（搜索·迷你图谱）和**本体·文献包**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包成一个 ZIP）。

## 准确性标记

- 论文数值按原文照录（未做四舍五入）。页面以 `原文` 标签标示。
- 模拟、计算器常数和示例分数为说明用模型，画布上已盖上黄色印章。
- Phần giải thích này dựa trên arXiv v2 năm 2022 và các GPU thời điểm đó như A100. Không đề cập đến các bản sửa đổi hay nghiên cứu tiếp theo sau đó.

## 仓库结构

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## 通过 GitHub Pages 打开

在 Settings → Pages → Source 中选择 **Deploy from a branch**，Branch 设为 **main / (root)**，即可在上述地址公开。本地也可直接双击 `index.html` 打开。

## 引用本页

> 安相善 (2026). 闪电注意力 — 减少仓库往返就会变快（FlashAttention 论文解读）. 推理工程学习小组第 3 周论文 1, v1.0.

## 版权

- 文章 · 安相善（M-Robo 公司 CEO） — [简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 角色博士 · 助手 · 果蝇研究员 · 算盘宝 © 安相善
- 论文内容、图和表的版权归原作者所有，本仓库为学习用解读。

---

<a id="ja"></a>

# 推論エンジニアリングスタディ3週目 · 論文1 — 稲妻アテンション (FlashAttention)

![稲妻アテンション表紙](assets/img/cover_03_960.webp)

> 計算を減らさなくても、アテンションを何倍も速くできるのか？

博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボット、研究室の4人のキャラクターが進める **FlashAttention論文のインタラクティブ解説**です。インストール不要で、ブラウザからすぐ開けます。

- **すぐ読む:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html
- **解説ページ:** [`03_flash_attention.html`](03_flash_attention.ja.html)
- **原文:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## 何を学ぶか

| 節 | 内容 | 自分でやってみる |
|---|---|---|
| 1 質問 | 近似アテンションはなぜ実際には速くならなかったのか — メモリ階層（SRAM 19TB/s vs HBM 1.5TB/s） | — |
| 2 方法 | ブロックに分ける → K·Vを持ち上げる → Qをめぐって計算 → メモで合わせる → 逆方向は計算し直す | ステップボタン |
| 結果① | 倉庫の往復 Θ(Nd+N²) → Θ(N²d²/M)、図2: 40.3 → 4.4 GB、41.7 → 7.3 ms | 往復計算機 · お盆運び |
| 結果② | オンラインソフトマックス(m, ℓ)で分割しても答えは同じ — 厳密なアテンション | ブロックソフトマックス実験 |
| 結果③ | BERT·GPT-2の学習速度、長い文脈（Path-X 61.4）、表20·21のベンチマーク | 長さ別の時間·メモリのグラフ |
| モデル実験室 | まとめて処理 → お盆に分ける → 再計算を一つずつオンにする | ブロックサイズのスライダー |
| 対決 | FLOPが少ない方が速いのか？（判定: 原文の実測値） | 予測 → 結果を見る |

ページの最後には**知識索引**（検索・ミニグラフ）と**オントロジー·書誌パッケージ**（JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RISをZIP一つに）があります。

## 正確性の表示

- 論文の数値は原文のまま移しました（丸めていません）。画面には`原文`のチップで表示します。
- シミュレーション・計算機の定数・例示のスコアは説明用のモデルで、キャンバスに黄色のスタンプを押しています。
- Phần giải thích này dựa trên arXiv v2 năm 2022 và các GPU thời điểm đó như A100. Không đề cập đến các bản sửa đổi hay nghiên cứu tiếp theo sau đó.

## リポジトリの構成

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pagesで開く

Settings → Pages → Sourceを **Deploy from a branch**、Branchを **main / (root)** にすると上のアドレスで公開されます。ローカルでは`index.html`をダブルクリックしても開けます。

## このページを引用する

> 安相善 (2026). 稲妻アテンション — 倉庫を減らせば速くなる（FlashAttention論文解説）. 推論エンジニアリングスタディ3週目 論文1, v1.0.

## 著作権

- 記事 · 安相善（株式会社M-Robo 代表） — [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- キャラクター 博士 · 助手 · ショウジョウバエ研究員 · アバボット © 安相善
- 論文の内容・図・表の著作権は原著者にあり、このリポジトリは学習用の解説です。

---

<a id="uz"></a>

# Inference Engineering study 3-hafta · 1-maqola — Chaqmoq attention (FlashAttention)

![Chaqmoq attention muqovasi](assets/img/cover_03_960.webp)

> Hisoblashni kamaytirmasdan ham e'tiborni bir necha marta tezlashtirish mumkinmi?

Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot — laboratoriyaning toʻrt qahramoni olib boradigan **FlashAttention maqolasi interaktiv izohi**. Oʻrnatish shart emas, brauzerda darhol ochiladi.

- **Darhol oʻqish:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html
- **Izoh sahifasi:** [`03_flash_attention.html`](03_flash_attention.uz.html)
- **Asl matn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi nusxada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash oynasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manziliga kirsangiz, u oʻz holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Nimalarni oʻrganasiz

| Boʻlim | Mazmun | Oʻzingiz sinab koʻring |
|---|---|---|
| 1 Savol | Yaqinlashuvchi attention nega haqiqatda tezlashmadi — xotira qatlamlari (SRAM 19TB/s va HBM 1.5TB/s) | — |
| 2 Usul | Blokka boʻlish → K·V ni olib kelish → Q ni aylanib hisoblash → yigʻindi daftariga birlashtirish → orqaga qaytishda qayta hisoblash | Bosqich tugmalari |
| Natija ① | Ombor gidi Θ(Nd+N²) → Θ(N²d²/M), 2-rasm: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Gidi hisoblagich · sinchli tashish |
| Natija ② | Onlayn softmax (m, ℓ) bilan boʻlganda ham javob bir xil — aniq attention | Blokli softmax tajribasi |
| Natija ③ | BERT·GPT-2 oʻqitish tezligi, uzun kontekst (Path-X 61.4), 20- va 21-jadval benchmarklari | Uzunlik boʻyicha vaqt va xotira grafiklari |
| Model laboratoriyasi | Yigʻish → kosalarni boʻlish → qayta hisoblashni bittadan yoqish | Blok oʻlchami sürgichi |
| Bellashuv | FLOP kam boʻlgan tez boʻladimi? (Hukm: asl matndagi oʻlchov) | Bashorat → natijani koʻrish |

Sahifa oxirida **bilimlar indeksi** (qidiruv · mini-graf) va **ontologiya va bibliografiya toʻplami** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP ichida) bor.

## Aniqlik belgisi

- Maqola raqamlari asl holicha olingan (yaxlitlanmagan). Ekranda `asl matn` belgisi bilan koʻrsatiladi.
- Simulyatsiya, hisoblagich doimiylari va namunaviy ballar tushuntirish uchun modeldir va kanvasda sariq muhr bilan belgilangan.
- Phần giải thích này dựa trên arXiv v2 năm 2022 và các GPU thời điểm đó như A100. Không đề cập đến các bản sửa đổi hay nghiên cứu tiếp theo sau đó.

## Repozitoriy tuzilishi

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## GitHub Pages orqali ochish

Settings → Pages → Source ni **Deploy from a branch**, Branch ni **main / (root)** qilib qoʻysangiz, yuqoridagi manzilda ochiq boʻladi. Mahalliy holatda `index.html` ni ikki marta bosish ham yetarli.

## Bu sahifani iqtibos keltirish

> Ahn Sangsun (2026). Chaqmoq attention — omborga kamroq borib tez boʻlish (FlashAttention maqolasi izohi). Inference Engineering study 3-hafta, 1-maqola, v1.0.

## Mualliflik huquqi

- Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) — [Tanishtiruv](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Qahramonlar Doktor · yordamchi · Meva pashshasi tadqiqotchisi · AbaBot © Ahn Sangsun
- Maqola mazmuni, rasm va jadvallarning mualliflik huquqi asl mualliflarga tegishli. Bu repozitoriy oʻquv maqsadidagi izohdir.

---

<a id="ru"></a>

# Учебный курс по инженерии инференса, статья 1 · Молниеносное внимание (FlashAttention)

![Обложка «Молниеносное внимание»](assets/img/cover_03_960.webp)

> Можно ли в несколько раз ускорить внимание, не сокращая вычислений?

**Интерактивный разбор статьи о FlashAttention**, который ведут четыре персонажа лаборатории: Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Ничего устанавливать не нужно, откройте прямо в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html
- **Страница разбора:** [`03_flash_attention.html`](03_flash_attention.ru.html)
- **Оригинал:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Языки

Эту серию можно читать на корейском языке (оригинал) и в шести иностранных переводах.

- Как выбрать: нажмите поле выбора языка 🌐 в верхнем меню или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в этом языке. Если вы зашли по адресу перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий называются по шаблону `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Что узнаете

| Раздел | Содержание | Попробуйте сами |
|---|---|---|
| 1 Вопрос | Почему приближённое внимание на практике не стало быстрее — иерархия памяти (SRAM 19 ТБ/с против HBM 1,5 ТБ/с) | — |
| 2 Метод | Разбиение на блоки → загрузка K и V → проход по Q и вычисление → объединение статистик → пересчёт в обратном проходе | Кнопки шагов |
| Результат ① | Обращения к памяти Θ(Nd+N²) → Θ(N²d²/M), рисунок 2: 40,3 → 4,4 ГБ, 41,7 → 7,3 мс | Калькулятор обращений · перенос подносов |
| Результат ② | Разбиение с онлайн-софтмаксом (m, ℓ) даёт тот же ответ — точное внимание | Эксперимент с блочным softmax |
| Результат ③ | Скорость обучения BERT и GPT-2, длинный контекст (Path-X 61,4), бенчмарки из таблиц 20 и 21 | Графики времени и памяти по длине последовательности |
| Модельная лаборатория | Собрать вместе → разделить на подносы → включать пересчёт по одному | Ползунок размера блока |
| Поединок | Быстрее ли тот, у кого меньше FLOP? (Вердикт: измерения из статьи) | Прогноз → показать результат |

В конце страницы есть **указатель знаний** (поиск и мини-граф) и **пакет онтологии и библиографии** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS в одном ZIP).

## Пометки о точности

- Данные статьи перенесены как есть (без округления). На экране они помечены чипом `Оригинал`.
- Симуляции, константы калькуляторов и примерные баллы — учебные модели, на холсте стоит жёлтая метка.
- Phần giải thích này dựa trên arXiv v2 năm 2022 và các GPU thời điểm đó như A100. Không đề cập đến các bản sửa đổi hay nghiên cứu tiếp theo sau đó.

## Структура репозитория

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Открыть через GitHub Pages

Settings → Pages → Source — **Deploy from a branch**, Branch — **main / (root)**. После этого страница будет доступна по адресу выше. Локально можно просто дважды щёлкнуть `index.html`.

## Процитировать эту страницу

> Ан Сансун (2026). Молниеносное внимание — меньше обращений к хранилищу, быстрее работа (разбор статьи FlashAttention). Учебный курс по инженерии инференса, 3-я неделя, статья 1, v1.0.

## Авторские права

- Текст · Ан Сансун (генеральный директор M-Robo) — [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Персонажи Доктор, ассистент, Исследователь-дрозофила и АбаБот © Ан Сансун
- Авторские права на содержание, рисунки и таблицы статьи принадлежат её авторам. Этот репозиторий — учебный разбор.

---

<a id="vi"></a>

# Nghiên cứu suy luận kỹ thuật tuần 3 · Bài báo 1 — Chú ý chớp nhoáng (FlashAttention)

![Ảnh bìa Chú ý chớp nhoáng](assets/img/cover_03_960.webp)

> Không giảm phép tính, liệu chú ý có thể nhanh hơn nhiều lần?

Đây là **trang giải thích bài báo FlashAttention có tính tương tác**, do bốn nhân vật của phòng thí nghiệm — Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot — dẫn dắt. Không cần cài đặt gì, mở trực tiếp trên trình duyệt.

- **Đọc ngay:** https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html
- **Trang giải thích:** [`03_flash_attention.html`](03_flash_attention.vi.html)
- **Nguyên văn:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness.* [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)

## Ngôn ngữ

Chuỗi này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: Chọn ở hộp 🌐 ngôn ngữ trên menu đầu trang hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/inference_engineering_study_week_03_article_01/index.vi.html) |
<!-- /i18n:langtable -->

## Sẽ học được gì

| Mục | Nội dung | Tự làm thử |
|---|---|---|
| 1 Câu hỏi | Vì sao chú ý xấp xỉ không thực sự nhanh hơn — phân tầng bộ nhớ (SRAM 19TB/s so với HBM 1.5TB/s) | — |
| 2 Phương pháp | Chia khối → đưa K·V lên → vòng Q để tính → gộp bằng ghi chú → tính lại khi lan truyền ngược | Nút từng bước |
| Kết quả ① | Đi lại kho Θ(Nd+N²) → Θ(N²d²/M), hình 2: 40.3 → 4.4 GB, 41.7 → 7.3 ms | Máy tính đi lại · Bưng khay |
| Kết quả ② | Chia nhỏ bằng softmax trực tuyến (m, ℓ) vẫn cho cùng đáp án — chú ý chính xác | Thí nghiệm softmax theo khối |
| Kết quả ③ | Tốc độ huấn luyện BERT·GPT-2, ngữ cảnh dài (Path-X 61.4), điểm chuẩn bảng 20·21 | Đồ thị thời gian·bộ nhớ theo độ dài |
| Thang kỹ thuật | Gom lại → chia khay → bật lại việc tính toán từng cái một | Thanh trượt kích thước khối |
| Đối đầu | Ít FLOP hơn thì có nhanh hơn không? (Phán quyết: số đo thực tế của bài báo) | Dự đoán → Xem kết quả |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·đồ thị mini) và **Gói bản thể học·thư mục** (JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS gộp trong một ZIP).

## Ký hiệu độ chính xác

- Số liệu của bài báo được chép nguyên văn (không làm tròn). Trên màn hình hiển thị bằng nhãn `nguyên văn`.
- Mô phỏng, hằng số máy tính và điểm ví dụ là mô hình minh họa, trên canvas được đóng dấu vàng.
- Phần giải thích này dựa trên arXiv v2 năm 2022 và các GPU thời điểm đó như A100. Không đề cập đến các bản sửa đổi hay nghiên cứu tiếp theo sau đó.

## Cấu trúc kho lưu trữ

```
index.html                  3주차 목차 (GitHub Pages 첫 화면)
03_flash_attention.html     논문 1 해설 페이지 (단일 HTML, 외부 라이브러리 없음)
assets/img/                 표지·장면·컷·배경 (WebP), og 이미지
assets/img/src/             그림 원본 PNG
docs/kg_03.json             지식 그래프 (노드 61 · 관계 79)
docs/KG_00_registry_add_03.json  시리즈 등록부 추가분
docs/IMG_03_flash_attention.md   이미지 제작 명세서 · 매니페스트
docs/COVER_03_flash_attention.md 글 표지 생성 지시문
```

## Mở bằng GitHub Pages

Đặt Settings → Pages → Source là **Deploy from a branch**, Branch là **main / (root)** thì sẽ công khai ở địa chỉ trên. Chạy cục bộ có thể nhấp đúp `index.html`.

## Trích dẫn trang này

> Ahn Sangsun (2026). Chú ý chớp nhoáng — đi lại kho ít hơn thì nhanh hơn (Giải thích bài báo FlashAttention). Bài báo 1 tuần 3 nghiên cứu suy luận kỹ thuật, v1.0.

## Bản quyền

- Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) — [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Nhân vật Tiến sĩ · Trợ lý · Nhà nghiên cứu Ruồi giấm · AbaBot © Ahn Sangsun
- Bản quyền nội dung, hình và bảng của bài báo thuộc về tác giả gốc; kho lưu trữ này là giải thích phục vụ học tập.
