# attention-not-self

仏教アビダルマ × 計算論的現象学の個人探究プロジェクト。

## Tech Stack

- 資料中心（Markdown, PDF, xlsx）
- 知識グラフ: `graph.jsonld`（schema.org + 独自 `ans:` 語彙、384 ノード）
- Viewer: React + Vite + react-force-graph (2D/3D)、Node.js 20+
- GitHub Pages で `docs/` を配信、live URL: https://shimo4228.github.io/attention-not-self/

## Directory Structure

```
attention-not-self/
├── *.md                       # 13 テーマ × 日英の論考 26 本 + README + TABLES
├── lean/                      # テーマ10 の Lean 4 ソース（`lean lean/FourTruths.lean` で検証、Mathlib 不要）
├── figures/                   # 論考に入れる動く図。SVG（`data-step` で現れる順を持つ）が正本、GIF はそこから作る
├── reading-notes/             # Ganeri『Attention, Not Self』の章別読書ノート（日英）と訳語集 glossary.md
├── csv/                       # 三大アビダルマ法対照表の per-sheet 出力
├── 三大アビダルマ法対照表.xlsx  # 元データ
├── graph.jsonld               # JSON-LD 知識グラフ（LLM / クローラ向け）
├── viewer/                    # React + Vite + react-force-graph (人間向け viewer ソース)
├── docs/                      # vite build 出力（GitHub Pages 配信元）
├── llms.txt / llms-full.txt   # AI-facing リファレンス
├── README.md / README.en.md   # 人間向け概要
└── CLAUDE.md                  # このファイル
```

## Conventions

- 公開リポジトリ（GitHub public）。X でリンク共有する前提
- xlsx の正本は repo 内 `三大アビダルマ法対照表.xlsx`（2026-08-24 更新 — 初期は Obsidian vault
  `Attention, Not Self/` が正本で手動 cp していたが、運用が repo 直接編集に変わった。
  vault 側の旧コピーはもう同期しない）
- 日本語・英語の両版を揃えることを優先
- 変更は main に直接 commit して push する。PR は作らず、PR の見張りもしない（CI がないため。2026-10-31 著者の指示）

## Status

- 2026-04-14: 初期アップロード（論考・対照表 5ファイル）
- 2026-05-18: 知識グラフ（graph.jsonld）+ React viewer 追加。GitHub Pages 配信
- 2026-06-14: テーマ7「滅尽定と自己なき連続性」エッセイ（日英）追加。graph に Laukkonen 2023 引用。Substack 公開（英語）
- 2026-06-17: v0.3.0 release（Zenodo）。CC0 1.0 へ relicense、研究プログラム hub への federation、graph 267→284 ノード
- 2026-07-01: テーマ8「運による知識の偽装 ── ゲティア問題・自由エネルギー原理・ダルマキールティ」エッセイ（日英）追加。graph 289→307 ノード
- 2026-08-04: テーマ9「AI時代の身体性について」エッセイ（日英）追加。AI メディエイト執筆の初適用（開示 + 機械可読レイヤー C1-C8）。graph 306→316 ノード（enactivism / autopoiesis framework 新設）。公開先は JP=note・EN=Substack
- 2026-08-12: Ward 2026（constraint closure による非二元的気づきの計算モデル、*Neuroscience of Consciousness*）+ Nave 2025 を references に追加。graph 316→318 ノード。Tal et al. の modeling gap は nonduality 側が部分的に解消、cessation 側は空白のまま。Ward は Madhyamaka 依拠であり Abhidharma 実在論との緊張に留意（daily-research 2026-08-12 ans レポート由来）
- 2026-08-24: Darshana Graph（Joy Bose、CC-BY-4.0）を外部照合先として配線。graph 318→323 ノード（Bose 2026a/b/c + 摂阿毘達磨義論の Reference 4 件 + 外部 Dataset 1 件）、references 76→80。日英 6 本が依拠しながら graph に不在だった『摂阿毘達磨義論』を追加（citation 辺は英語版 3 本のみ — 日本語版は引用層自体が未整備、`.notes/TASKS.md` T-003）。dharma 帰属を temporal_source_layer で機械照合し、**誤りは検出されず**（`uniqueTo` 交差 2 件は一致）。詳細は `.notes/daily-research/ledger.md`
- 2026-08-24: 日本語版エッセイ 8 本に英語版と同一の `citation` 配列を移植（T-003 完了）。引用層は日英対称になり、上記「日本語版は引用層自体が未整備」は解消
- 2026-11-13: テーマ10「四諦はトートロジーか」（日英）+ `lean/FourTruths.lean` 追加。四諦を Lean 4 で形式化し、定義だけで決まる骨組みと反例が作れる中身を仕分けた形式検証ノート（AI メディエイト執筆）。きっかけの護山『仏教哲学序説』の該当箇所は未確認（著者の読書記憶）で、確認したら本文に書き足す。graph 325→333 ノード（theme 1 + essay 2 + reference 5）、references 82→87
- 2026-11-14: テーマ11「宗派の争いは、仏教の失敗なのか」（日英）追加。ギャリーの「本質的に論争的な概念」を宗派の分裂と方便に当てた検討（AI メディエイト執筆）。資料の検証の格を本文末に明記。graph 333→353 ノード（theme 1 + essay 2 + reference 17）、references 87→104
- 2026-11-14: v0.6.0 release（Zenodo）。テーマ10・11 を収録
- 2026-11-15: テーマ11 の日英に動く図 3 枚を追加（審判のいない選手権 / 七つの条件の当てはめ / 退けた相手の扱い方）。`figures/` を新設。v0.6.0 には入っていない
- 2026-11-15: テーマ11 を公開。JA は note（https://note.com/sakamaki4228/n/ne1d4a117954e）、EN は Substack（https://shimo4228.substack.com/p/is-sectarian-dispute-a-failure-of）。公開前に、まとめの段落と図2 で条件3 を「読む位置で変わる」の側に直した
- 2026-11-29: テーマ12「「突然の目覚め」は誰が認定するのか ── 転換体験の概念比較」（日英）追加。Pivot Points（Oshan Jarow）の pivot point を起点に、回心・至高体験・神秘体験・transformative experience・pivotal mental states・Aha!・道果・見道・見性・指摘の教えなど約 30 概念を六つの軸で比較し、分かれ目は「何が転換を同定するか」だと整理（AI メディエイト執筆。資料の確認状況を本文に「未確認」で表示）。graph 353→380 ノード（theme 1 + essay 2 + reference 24）、references 104→128。今後のテーマ候補は Issue #6
- 2026-12-27: テーマ13「「何者かにならなければ」が、消えたあと」（日英）追加。一人称のエッセイで、日本語が原文、英語は翻訳（AI メディエイト執筆）。同日に note（https://note.com/sakamaki4228/n/n933306c985cb）と Substack（https://shimo4228.substack.com/p/after-i-have-to-become-somebody-went）で公開。graph 380→384 ノード（theme 1 + essay 2 + reference 1）、references 128→129。版と DOI は v0.6.0 のまま

## 外部照合先

dharma の**帰属**（どの伝統のものか）・**年代**・**語義分岐**を疑ったとき、記憶で断言せず
Darshana Graph（Joy Bose、CC-BY-4.0）に照会する。graph.jsonld の
`https://huggingface.co/datasets/joyboseroy/darshana-graph` ノードが正本。

| ファイル | 答えられること |
|---|---|
| `temporal_source_layer.json` (41KB) | 概念の最古文献と年代（学術出典つき、約 120 件）。Pāli↔Skt 対応を含む |
| `occurrences_clustered_v3.json` (16MB) | 52 概念の語義クラスタ。Theme 5 / 6 の「一語に潰れた複数義」に対応 |
| `homologues_v7.json` (35KB) | 伝統横断の構造的類似度（例: nibbāna–saṃsāra 0.954） |

**HF Dataset Viewer は壊れている**（parquet job 失敗、2026-08-24 時点）ので API 照会は不可。
`curl -sSL https://huggingface.co/datasets/joyboseroy/darshana-graph/resolve/main/<file>` で
直接取得する。

照会するときの前提:

- Bose 側の Theravāda は 765 edges で、著者自身が「re-extraction の初期段階」と明記。
  原典は sutta と大乗経典であり、**アビダルマ論書（清浄道論・俱舎論・摂阿毘達磨義論）を含まない**。
  本 repo の 140 dharma とは競合せず相補
- temporal layer は **LLM 支援で構築された二次資料**。不一致が出ても「本 repo が誤り」ではなく
  「一次文献で確認すべき候補」として扱う。Bose 側の scholarly citation 欄を引いて一次に遡る
- **値を写さない。** 本 repo は CC0 1.0、Darshana Graph は CC-BY-4.0。`evidence_quote` や
  `source` を graph.jsonld へ複製すると CC0 の主張に CC-BY が混入する。読むだけで、取り込まない
- 照合結果の落とし先は `.notes/daily-research/ledger.md`。essay / graph への昇格は人間承認の別ステップ

## Ganeri の精読

Ganeri『Attention, Not Self』の訳・議論・章ノートでは、訳語を次の 2 つから引く。

- 仏教術語（パーリ・梵・漢訳・英・日）: `graph.jsonld` の `ans:Dharma` / `ans:Concept` ノード
  （`paliName` / `sanskritName` / `chineseName` と `alternateName` の en / ja）
- Ganeri 独自の英訳語（placing / focusing など）と、Ganeri の分析哲学・記憶研究の語（autonoetic など）:
  `reading-notes/glossary.md` の「採用する日本語」

訳の途中で次の語に出会ったら、Claude が訳語を決めて glossary.md に行を足すか書き換える。
著者への事前確認はしない（2026-10-30 著者の指示）。どちらにも無い語、別訳と衝突する語が対象。
決めた訳語と根拠は、作業の報告で著者に一覧で知らせる。著者が後から変えたら、それに従う。
glossary で **未決** の語は、著者の判断待ちとして残す。`確認` 欄も埋め、Ganeri の英語を本文で
確かめたら `本文 chN` にする。

置き場所:

- `reading-notes/`（公開）: 著者の言葉で書いた章ノート（日英）と glossary.md。本文からの引用は
  短い句に留め、章を添える
- `.notes/reading/`（gitignore 済み）: 章の訳、セッションログ、未整理の議論。Ganeri の本文と
  その訳はここに置く（Ganeri の本文は著作物で、本 repo は CC0 で公開しているため）。
  中身は非公開リポジトリ `shimo4228/attention-not-self-notes` で管理する（2026-10-30〜）
  - 手元: `.notes/reading/` をこの非公開リポジトリの clone にする
  - クラウドセッション（コンテナは使い捨て）: 訳を書く前に非公開リポジトリを attach して
    `~/attention-not-self-notes` に clone し、`.notes/reading` をそこへのシンボリック
    リンクにする。訳を書いたら、その場で非公開リポジトリに commit して push する
  - 非公開リポジトリは個人の勉強用。公開しない、共同作業者を追加しない

glossary の語を論考で使ったら、graph への昇格（`ans:Concept` ノードか既存ノードの別名）を提案する。
昇格は人間承認の別ステップ。

## Graph 更新フロー

1. csv / essays / llms-full.txt の references を更新
2. `graph.jsonld` を編集（または Claude に「グラフを更新して」と依頼）
3. `cd viewer && npm run build` で `docs/` を再生成
4. commit & push（数分後に live URL に反映）

graph.jsonld のスキーマ変更時のみ viewer の `loadGraph.ts` を見直す。普段のノード追加・編集は viewer コード変更不要。
