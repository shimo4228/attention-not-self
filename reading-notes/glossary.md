# 訳語集：Ganeri『Attention, Not Self』精読

Ganeri, *Attention, Not Self* (Oxford University Press, 2017) を読むときの訳語の台帳。
Ganeri が仏教術語に当てた英語と、Ganeri が使う分析哲学・記憶研究の語について、
採用する日本語と、それがどこまで確かめられているかを記録する。

*English summary: a working glossary for reading Ganeri's* Attention, Not Self *in Japanese.
It records Ganeri's English renderings of Pāli/Sanskrit terms, his analytic vocabulary,
the Japanese rendering adopted in this repo, and how far each entry has been checked
against the book. Buddhist terms themselves are canonical in [`graph.jsonld`](../graph.jsonld).*

## この台帳の位置

- 仏教術語のパーリ・梵・漢訳・英・日の正本は [`graph.jsonld`](../graph.jsonld)（`ans:Dharma` /
  `ans:Concept` ノード）。この台帳はその語を写さず、`graph` 欄で id を指す
- この台帳が正本になるのは次の 2 つだけ: Ganeri 独自の英訳語、Ganeri の分析哲学・記憶研究の語
- 種は 2 箇所: [認識過程モデルの論考 §4.4.1](<../三大アビダルマ認識過程モデルと計算論的現象学（日本語）.md>)
  の対照表と脚注、[第12章ノート](<記憶の三つのモデル - Ganeri第12章（日本語）.md>)
- 載せるのは語の対応と短い注記だけ。Ganeri の定義文や本文は載せない（本文の訳は非公開の
  `.notes/reading/` に置く）

## 欄の意味

- **採用する日本語**: ノート・論考で使う訳。**未決** の行は候補を並べ、著者が決めたら 1 つに絞る
- **別訳・注意**: repo 内で使われている別の訳、避ける訳、衝突する語
- **確認**: その英語が Ganeri の語だとどこまで確かめたか
  - `書評` — NDPR 書評と OUP の紹介文から再構成した。本文は未照合（commit 924f1d6）
  - `ch12` — 第12章の本文を読んで作ったノートから採った。位置No.は未記録
  - `本文 chN` — 本文で確かめた。分かれば Kindle の位置No.を添える
  - `—` — Ganeri の英語を記録していない

第13章以降の行は、Claude が決めた訳語をそのまま載せている（著者の事前確認なし、2026-10-30 の方針）。
著者が変えた行は、その旨を `別訳・注意` 欄に書く。

本文で確かめたら `確認` 欄を `本文 chN` に書き換える。`書評` の行は、エッセイでは開示つきで使えるが、
論文で使う前に本文で確かめる。

## 未決

| 語 | 論点 | 行 |
|---|---|---|
| ālaya-vijñāna の字体 | 阿頼耶識（新字。論考の多く・第12章ノート）と阿賴耶識（旧字。graph.jsonld・一部の論考）が混在している。検索で取りこぼす | 表 1 |
| anuloma | 訳語を決めていない | 表 1 |
| field perspective | 第12章ノートは「観察者視点」だけを訳していて、field の訳がない | 表 2 |
| attentive true belief (ATB) | 第12章ノートは英語のまま使っている | 表 2 |

## 表 1　仏教術語

| 原語 | Ganeri の英語 | graph | 採用する日本語 | 別訳・注意 | 確認 |
|---|---|---|---|---|---|
| ekaggatā | placing / attentional placing / placed attention | `ans:dharma/samadhi` | 一境性 | 唯識・有部の相当は 定 samādhi（別境）。上座部では遍一切心なので普遍性が非対称。Ganeri の "selective role of placing" は心をどの対象に置くかの選択で、神経科学の選択的注意とは別（§4.4.1 脚注 9） | `書評` |
| manasikāra（梵 manaskāra） | focusing / focal attention | `ans:dharma/manaskara` | 作意 | 「注意」は attention 全般の訳に取っておき、manasikāra には当てない | `書評` |
| āvajjana | orienting | —（心所ではなく心路過程の機能 kicca なので、法のノードはない） | 転向 | 引転（認識過程モデルの論考・日本語版だけが使う）。§4.4.1 の表は attentional capture と対応させている | `書評` |
| anuloma | gate-keeping / ordering（後期の注意） | — | **未決** | §4.4.1 の表には載せていない。第13章本文では Ganeri が mano-dvārika-citta（意門の心）にも "late attentional gate-keeping" を当てている（下の mano-dvāra の行）。gate-keeping が anuloma 固有の訳語かは要確認 | `書評` |
| cetanā | intention | `ans:dharma/cetana` | 思 | Ganeri は注意の一形態に数える | `書評` |
| sati（梵 smṛti） | mindfulness | `ans:dharma/smrti` | 念 | サティ・マインドフルネス・気づきとの多義は意図したもの（念の衝突の論考の主題）。統一しない | `書評` |
| svasaṃvedana | reflexivity | — | 自己認識（自証） | 日本の仏教認識論と、比較研究の論考の用法に揃えた。「自己認識」は autonoetic には当てない（表 2）。Ganeri の英語 reflexivity は「再帰性」 | `ch12` |
| kliṣṭa-manas | — | `ans:dharma/manas` | 染汚意・末那識 | | — |
| ālaya-vijñāna | — | `ans:dharma/alaya-vijnana` | 阿頼耶識 | 阿賴耶識（旧字）。字体の方針は未決 | — |
| vāsanā | — | `ans:concept/vasana` | 薫習 | | — |
| vikalpa | — | — | 分別 | | — |
| āśraya-parāvṛtti | — | `ans:concept/ashraya-paravritti` | 転依 | 第12章ノートは §3-d で「転依」、§3-b で「転識得智」（八識が四智に転じること）と書いている。使い分けは未整理 | — |
| samatā-jñāna | — | — | 平等性智 | | — |
| asaṃjñi-samāpatti | — | `ans:dharma/asamjni-samapatti` | 無想定 | | — |
| samanantara-pratyaya | — | `ans:concept/samanantara-pratyaya` | 等無間縁 | | — |
| ātmamoha / ātmadṛṣṭi / ātmamāna / ātmasneha | — | — | 我癡・我見・我慢・我愛 | 末那識と相応する四煩悩 | — |
| viññatti（kāya- / vacī-） | intimation（bodily / verbal） | `ans:dharma/kaya-vinnatti` / `ans:dharma/vaci-vinnatti` | 表（身表・語表） | 動詞 intimate は「知らしめる」。北方は身表を色処、語表を声処に包摂する | `本文 ch13` |
| mano-dvārika-citta | late attentional gate-keeping（字義 mind-door cognizance） | — | 意門の心（訳文では「後期の注意の門番〔意門の認識〕」と併記） | anuloma の gate-keeping と英語が重なる（上の anuloma の行） | `本文 ch13` |
| karuṇā | compassion | `ans:dharma/karuna` | 悲 | 苦と不善を除きたいという願い。苦を「共にする」ことではない | `本文 ch13` |
| mettā（梵 maitrī） | kindness | — | 慈 | 楽と善をもたらしたいという願い | `本文 ch13` |
| cittakiriyā | conscious action | — | 意識的行為 | 上座部の「唯作心」（kiriya-citta）とは別の用法なので混同しない | `本文 ch13` |
| khaṇa / santati / addhā（現在） | momentary / continuous / extended present | — | 刹那の現在／相続の現在／時期の現在 | graph の `ans:dharma/santati`（相続）は色法の相で、ここの「相続の現在」とは別 | `本文 ch13` |
| javana | — | `ans:concept/javana` | 速行 | 時期の現在の長さの単位として出る | `本文 ch13` |
| adhippāya-ppakāsana | displaying intention | — | 意図を示すこと | 表の働き（rasa） | `本文 ch13` |
| padaṭṭhāna | proximate cause | — | 近因 | 上座部注釈の定訳 | `本文 ch13` |
| sākṣāt-ālambana | direct objective basis | — | 親所縁 | 『成唯識論』の他心の段。間接の側は疎所縁 | `本文 ch13` |
| pratibimba / bimba（漢 質） | reflection / object reflected | — | 影像／本質 | 玄奘の鏡モデル | `本文 ch13` |
| prakāśa | illumination | — | 照明 | 照明モデル（知覚をスポットライトとみる） | `本文 ch13` |
| ūha（ūhyate） | non-inferentially reasoned / hit upon | — | ūha（動詞は「推論によらずに推し量られる」） | Ganeri の提案 "hit upon" は「思い当たる」。ミーマーンサーの祭式転用の推理に由来 | `本文 ch13` |
| sākṣātkaraṇa | direct acquaintance | — | 直接の見知り | 英語 direct acquaintance の訳（表 2）と揃えた | `本文 ch13` |
| pratyabhijñā | recognition | — | 再認 | シヴァ派再認派の名の由来 | `本文 ch13` |
| ānejjappatte ceto | absorbed attention | — | 不動に達した心 | Ganeri の英語は「没入した注意」 | `本文 ch13` |
| anussava | testimony | — | 伝聞（英語 testimony は「証言」） | 「見られたもの」「聞かれたもの」「両者の結合」の「聞かれたもの」の源 | `本文 ch13` |
| paccakkhato | personally | — | 自ら直接に | 現量（pratyakṣa）と同根 | `本文 ch13` |
| ārammaṇa-abhimukkha | facing the object | — | 対象に面する | | `本文 ch13` |
| sambandha | relation | — | 関係 | Ganeri は後の vyāpti（遍充）の初期の語とみる | `本文 ch13` |
| vyāpti | inference-warranting relation | — | 遍充 | インド論理学の定訳 | `本文 ch13` |
| upacāra | metaphor and metonymy | — | 隠喩と換喩（転義） | | `本文 ch13` |
| mukhamatta | mere headings | — | 見出しにすぎない | 端緒のみ、とも | `本文 ch13` |
| saddhā / ruci / ākāra-paritakka / diṭṭhi-nijjhāna-khanti | faith / preferences / estimating / choice after pondering over views | — | 信／好み／推量／見解を熟慮したうえでの受容 | M ii. 170 の、真実にも虚偽にもなりうるものの列挙 | `本文 ch13` |
| kusala-citta | profitable consciousness | — | 善心 | profitable は Ñāṇamoli 系の訳語 | `本文 ch13` |
| paññā（梵 prajñā） | insight | `ans:dharma/prajna` | 慧 | Ganeri は照明に似た固有の現象性をもつとする（識との対比） | `本文 ch13` |
| viññāṇa | conscious awareness | — | 識 | | `本文 ch13` |
| ākāra | image / form / aspect | — | 行相 | Ganeri はブッダゴーサ以後の表象主義の核とみる（第4章） | `本文 ch13` |
| viṣaya | objective field | — | 境 | | `本文 ch13` |
| āpātha（āpātham āgacchati） | avenue / field（come to the avenue of the mind-door） | — | 路（意門の路に来る） | Ganeri はこれを「焦点を結ぶ」と言い換える。注意を持ち込む箇所として検討ノート参照 | `本文 ch13` |
| sampaṭicchana / santīraṇa / voṭṭhapana | receiving / investigating / determining | `ans:concept/citta-vithi` | 領受／推度／確定 | 心路過程の段階 | `本文 ch13` |
| rūpa / vedanā / saññā / saṅkhāra / viññāṇa（五蘊） | material form / feeling / recognition / constructing activity / cognizance | `ans:dharma/vedana` / `ans:dharma/samjna`（受・想） | 色／受／想／行／識 | Ganeri は行（saṅkhāra）に焦点的注意・置かれた注意・実行制御を含める | `本文 ch14` |
| yanta | mechanical doll / device | — | 機械仕掛け（の人形） | 第13章の「機械仕掛けの助けで瞼を開けるのではない」と同じ語 | `本文 ch14` |
| satta | living being / being | — | 有情（生きもの） | 識をもつもの。Buddhaghosa の語源説明では「執着された」（satta） | `本文 ch14` |
| nāma-rūpa | minded body | — | 名色（心をもつ身体） | | `本文 ch14` |
| puggala / poso | person | — | 人格（補特伽羅）／人 | | `本文 ch14` |
| khandha-santāna | causal sequence of embodied psychological occurrences | — | 蘊の相続 | Siderits らのパーフィット的な仏教人格論の基礎 | `本文 ch14` |
| vedanā | felt evaluation | `ans:dharma/vedana` | 受（感じられた評価） | Ganeri は能動的に規範的な査定とみる | `本文 ch14` |
| saññā | identification（屠殺者の比喩） | `ans:dharma/samjna` | 想（訳文では「認知」） | Ganeri が identification を当てる箇所あり。Frankfurt の identification（同一化）と衝突するので、saññā には「同一化」を当てない | `本文 ch14` |
| aviññāṇa | wrong belief and mistaken conception | — | 誤った信念と誤った考え | Ganeri の綴りのまま。avijjā（無明）の誤記の可能性あり、要確認 | `本文 ch14` |
| kusala / akusala | wholesome, skilful / unwholesome, unskilful | — | 善／不善 | Ganeri は「健全」と「巧み」の両義を併記。善心（kusala-citta）の行と同じ語 | `本文 ch14` |
| nibbidā (nirvid, nirveda) | revulsion / disgust | — | 厭うこと（厭離）／文脈により嫌悪 | Ganeri は情動としての disgust と読み、病原体回避の研究に結ぶ。経典では解脱に導く過程 | `本文 ch14` |
| virāga | dispassion | — | 離貪 | Ganeri は嫌悪の「反転像」とする | `本文 ch14` |
| paṭivāpeti / upasaṃharati | turns away / directs towards | — | 背ける／向ける | M i. 435–6。注意の向け外しとして読まれる | `本文 ch14` |
| amata dhātu | deathless element | — | 不死の界 | | `本文 ch14` |
| parato | alien | — | 他なるもの | | `本文 ch14` |
| śūnya | empty | — | 空 | ここでは仏陀という人格が「空」の意 | `本文 ch14` |
| anyāpoha | exclusion of the other | — | 他の排除（アポーハ） | 同一化の類を否定で取り出す構文の例として | `本文 ch14` |
| paryudāsa / prasajya (pratiṣedha) | — | — | 定立否定（相対否定）／非定立否定（絶対否定） | 同一化は paryudāsa の側、と Ganeri | `本文 ch14` |
| sammoha | delusion | — | 迷妄 | 表 2 の delusion と同じ訳 | `本文 ch14` |
| bhāva | living being（satta と並べて） | — | 生きもの | Ganeri の綴り。bhava（有）の意か要確認。Burnet の免疫的「自己」に近い語として出る | `本文 ch14` |
| atta（梵 ātman） | 'mythical S' | — | 我（「神話的な S」） | 仏教が退ける自己。Burnet の「自己」・Ekstrom の自己とは別 | `本文 ch14` |
| indriya | faculty（Ganeri は不適切な訳とする） | — | 根 | 「能力」と訳さない。Ganeri は過程の制御を強調する語と読む | `本文 ch14` |
| jīvitindriya（Ganeri の表記 arūpa-jīvit-indriya） | life-faculty | `ans:dharma/jivitindriya-caitta` / `ans:dharma/jivitindriya-rupa` | 命根（非色の命根／色の命根） | Ganeri は arūpa と書くが、引く Path 447 [xiv. 59] は色の命根の段（検討ノート A9） | `本文 ch14` |
| anupālana / sahaja-rūpānupālana | maintaining / maintaining co-emergent kinds of matter | — | 維持／倶生の色の維持 | Tin は watching | `本文 ch14` |
| ṭhiti | endurance | — | 住 | 身体における生の維持 | `本文 ch14` |
| āyu | persistence | — | 寿 | 命根の別名 | `本文 ch14` |
| upāya | cognitive skill | — | 方便（訳文では「認知的な技能」と併記） | Ganeri は認知的な技能と熟達の役割として挙げる | `本文 ch14` |
| Pudgalavāda | — | — | 補特伽羅論者 | | `本文 ch14` |
| taṇhā | craving | — | 渇愛 | 漢訳は「愛」。Ganeri は「前に経験した記憶だけを理由とする欲求」と分析する | `本文 ch14` |
| upādāna | clinging | — | 執着 | 漢訳は「取」。Ganeri は「反対の証拠があっても続けようとすること」と分析する | `本文 ch14` |
| diṭṭhupādāna / sīlabbatupādāna / attavādupādāna | wrong-view / rites-and-rituals / self-theory clinging | — | 見／戒禁／我語への執着（見取・戒禁取・我語取） | ブッダゴーサでは欲への執着（kāmupādāna）を加えて四つ | `本文 ch14` |
| vitakka / vicāra | thinking-of / thinking-about | `ans:dharma/vitarka` / `ans:dharma/vicara` | 尋／伺 | Ganeri は渇愛／執着の対と構造が似るとする | `本文 ch14` |
| bhavacakka | Wheel of Existence | — | 有輪（十二縁起の輪） | | `本文 ch14` |

## 表 2　Ganeri・記憶研究の語

| Ganeri の語 | 採用する日本語 | 別訳・注意 | 確認 |
|---|---|---|---|
| autonoetic consciousness / autonoesis | オートノエティック意識／オートノエシス | 「自己認識的意識」は使わない — 「自己認識」は svasaṃvedana の訳（表 1）。「自己知的意識」は self-knowledge（自己知識）・trait self-knowledge（特性的自己知識）と字面が重なる | `ch12` |
| autonoetic retrieval | オートノエティックな検索 | | `ch12` |
| autonoetic attention | オートノエティックな注意 | | `ch12` |
| episodic memory | エピソード記憶 | | `ch12` |
| mental time travel | 心的時間旅行 | 過去の想起と未来志向の思考の両方を含む | `ch12` |
| reliving | 再び生きること | 第12章ノートは「再体験」も使っている | `ch12` |
| ownership / sense of ownership | 所有／所有感 | | `ch12` |
| mineness | 我がもの性 | | `ch12` |
| appropriation | 所有化 | 末那識が阿頼耶識を我として把握する働きを指すときに使う | `ch12` |
| proprietary phenomenology | 固有の現象性 | | `ch12` |
| phenomenal flavour | 現象的風味 | | `ch12` |
| self-knowledge | 自己知識 | 第12章ノート §3-f は「自己知の再帰性モデル」と「自己知」も使っている | `ch12` |
| trait self-knowledge | 特性的自己知識 | | `ch12` |
| self-as-agent | 行為者としての自己 | | `ch12` |
| I-tag | 「私」タグ | | `ch12` |
| storage | 貯蔵 | | `ch12` |
| perspectival information | 視点的情報 | | `ch12` |
| field perspective / observer perspective | **未決**／観察者視点 | 第12章ノートは field を訳していない | `ch12` |
| mind-blind | 心盲 | "not deluded but mind-blind" は「迷妄ではなく心盲」 | `ch12` |
| delusion | 迷妄 | | `ch12` |
| thin / thick | 薄い／厚い | 説明モデルの厚さ（置く機構の多さ）を言う | `ch12` |
| reflexivity | 再帰性 | Dignāga の svasaṃvedana（表 1） | `ch12` |
| attentive true belief (ATB) | **未決** | 第12章ノートは英語のまま使っている | `ch12` |
| empathy (Einfühlung) | 共感 | 「感情移入」は使わない — Ganeri / Zahavi は気持ちを移す含みを退けている。気づかいを含まない点で sympathy と区別する | `本文 ch13` |
| sympathy | 同情 | 気づかい・関心を加えたもの。Buddhaghosa の悲・慈がこれに当たる | `本文 ch13` |
| second-personal | 二人称的 | | `本文 ch13` |
| proprietary kind of attention | 固有の種類の注意 | proprietary phenomenology＝固有の現象性に揃えた | `本文 ch13` |
| experiential access | 経験的接近 | | `本文 ch13` |
| direct acquaintance | 直接見知ること | Russell の acquaintance＝見知りの慣例 | `本文 ch13` |
| theory-theory | 理論説 | 「理論理論」も通用するが使わない | `本文 ch13` |
| simulation | シミュレーション（説） | | `本文 ch13` |
| specious present | 見かけの現在 | James の語 | `本文 ch13` |
| strict presentism | 厳格な現在主義 | | `本文 ch13` |
| causal ground / reason | 因果的根拠／理由 | 知覚は理由ではなく因果的根拠として働く、という Ganeri の要点 | `本文 ch13` |
| attention-enabling / inference-enabling condition | 注意を可能にする条件／推論を可能にする条件 | | `本文 ch13` |
| causal medium | 因果的媒体 | | `本文 ch13` |
| solicitation | 誘い | アフォーダンスと同型 | `本文 ch13` |
| expressive phenomena | 表出現象 | Scheler | `本文 ch13` |
| attentionalist | 注意説（的） | | `本文 ch13` |
| dual / double aspect theory | 二重側面説 | | `本文 ch13` |
| joint attention | 共同注意 | | `本文 ch13` |
| social cognition | 社会的認知 | | `本文 ch13` |
| grasping / illumination / mirror model | 把握モデル／照明モデル／鏡モデル | 玄奘の知覚モデルの三分 | `本文 ch13` |
| representational theory of perception | 知覚の表象説 | | `本文 ch13` |
| for-me-ness | 私にとって性 | mineness＝我がもの性とは区別する | `本文 ch13` |
| adjunct / delimitor | 付属物／限定 | アビナヴァグプタが身体を言う語 | `本文 ch13` |
| appresentation | 付帯現前 | Husserl の Appräsentation。「間接呈示」も通用するが使わない | `本文 ch13` |
| lived through | 生き抜かれる | 自分の経験について言う（付帯現前との対比） | `本文 ch13` |
| blueprint + adaptation | 設計図＋適応 | ūha の祭式転用の型 | `本文 ch13` |
| reductio ad absurdum | 帰謬法 | | `本文 ch13` |
| perceptual / reflective / testimonial attention | 知覚的注意／反省的注意／証言的注意 | Chun の区別（知覚的・反省的）を Ganeri が証言で拡張した三分 | `本文 ch13` |
| testimony | 証言 | 原語 anussava は「伝聞」（表 1） | `本文 ch13` |
| the seen / the heard / the combination of both | 見られたもの／聞かれたもの／両者の結合 | | `本文 ch13` |
| come into focus in the mind-door | 意門において焦点を結ぶ | focusing＝作意の系列。「意門の路に来る」（avenue）とも訳す | `本文 ch13` |
| imaginative construction | 想像的構成 | Karunadasa の語 | `本文 ch13` |
| epistemic standing / gain in justification | 認識的地位／正当化の利得 | | `本文 ch13` |
| demonstrative singular thought | 指示的な単称思考 | | `本文 ch13` |
| selective attention | 選択的注意 | | `本文 ch13` |
| sixth sense | 第六の感官 | 意根を感官とみる初期仏教の説。Ganeri はブッダゴーサがこれを退けたとする | `本文 ch13` |
| cognitive phenomenology | 認知的現象性 | phenomenology＝現象性（proprietary phenomenology＝固有の現象性に揃える） | `本文 ch13` |
| what-it-is-likeness | 「それがどのようであるか」 | | `本文 ch13` |
| grounding hypothesis / grounded cognition | 基づけ仮説／接地された認知 | embodied cognition（身体化された認知）は身体と触覚、grounded は全感覚様相 | `本文 ch13` |
| inner speech / sensory manifold | 内語／感覚的多様 | | `本文 ch13` |
| Transparency Thesis | 透明性テーゼ | 自己知について | `本文 ch13` |
| Representationalism / Intentionalism / Relationism | 表象主義／志向主義／関係主義 | | `本文 ch13` |
| Attentivism | 注意主義 | Ganeri の造語。知覚は環境に注意を向ける活動。attentionalist（注意説）とは別語 | `本文 ch13` |
| amodal symbols | 非様相的なシンボル | | `本文 ch13` |
| rehearsed / effortful / moral attention | 反復された注意（念）／努力を要する注意（意図）／道徳的注意（気づかい） | Ganeri の注意の分類 | `本文 ch13` |
| defeaters / determinables | 無効化要因／確定可能者 | | `本文 ch13` |
| epistemic improvement | 認識の改善 | | `本文 ch13` |
| Identifying Persons | 人格を同一化する | 第14章の章題。「同定する」との両義 | `本文 ch14` |
| autonomy / alienation / identification | 自律／疎外／同一化 | Frankfurt | `本文 ch14` |
| wholehearted / have a stake | 全心である／賭けている | Frankfurt | `本文 ch14` |
| first-order effective desire / second-order desire | 一階の実効的な欲求／二階の欲求 | Frankfurt。Ganeri は高階の説明を手放す | `本文 ch14` |
| Authorship View | 作者説 | 心的行為を遂行する制御者としての自己を立てる見方 | `本文 ch14` |
| focal attention / placed attention / executive control | 焦点的注意／置かれた注意／実行制御 | 焦点的注意＝作意、置かれた注意＝一境性（表 1） | `本文 ch14` |
| ownership deficits | 所有の欠損 | ownership＝所有（表 2 既出）に揃えた | `本文 ch14` |
| M-predicates / P-predicates | M 述語／P 述語 | Strawson | `本文 ch14` |
| animalist conception | 動物主義的な考え方 | | `本文 ch14` |
| axiological | 価値論的 | | `本文 ch14` |
| detached governance | 切り離された統治 | 作者説の自己がもつとされる制御 | `本文 ch14` |
| liberal / hard naturalism | リベラルな自然主義／ハードな自然主義 | Strawson 1985 | `本文 ch14` |
| realm of law / space of reasons | 法則の領域／理由の空間 | Sellars | `本文 ch14` |
| token-identical | トークン同一 | | `本文 ch14` |
| locus of significance and suffering | 意義と苦の場 | Ganeri の有情の規定 | `本文 ch14` |
| sentience / intentional consciousness | 感覚性／志向的な意識 | 識の二つの読み | `本文 ch14` |
| preference / acceptance / character | 選好／受容／性格 | Ekstrom の語 | `本文 ch14` |
| critical-evaluative faculty | 批判的評価の能力 | Ekstrom | `本文 ch14` |
| agent causation / event-causal | 行為者因果／出来事因果 | | `本文 ch14` |
| disattend / disattention | 注意を外す／注意を外すこと | 二階の欲求の代わりに Ganeri が置く機構 | `本文 ch14` |
| attention window / distractor-exclusion | 注意の窓／妨害刺激の排除 | | `本文 ch14` |
| disaffection | 疎ましさ | 嫌悪が和らいだ態度も含めて | `本文 ch14` |
| privative / exclusion class | 欠如的／排除類 | 同一化には肯定的な内容がない、という主張 | `本文 ch14` |
| apophatic | 否定による（アポファティック） | | `本文 ch14` |
| authenticity | 真正性 | | `本文 ch14` |
| defeating condition / normatively isolated | 無効化する条件／規範的に孤立した | 疎外は注意による正当化を無効にする | `本文 ch14` |
| negative cognitive penetration | 否定的な認知的浸透 | ch6 の議論の参照 | `本文 ch14` |
| personal / subpersonal | 人格的／下位人格的 | Dennett の区別 | `本文 ch14` |
| immune self / self and nonself | 免疫的自己／自己と非自己 | Burnet。仏教の atta とは別 | `本文 ch14` |
| autologous / allograft | 自己由来の／同種移植片 | | `本文 ch14` |
| (immune) tolerance / intolerance | （免疫）寛容／不寛容 | 欠如的な概念として | `本文 ch14` |
| autoimmunity / self-surveillance | 自己免疫／自己監視 | Ganeri は前者を思考吹入、後者を意識・意に対応させる | `本文 ch14` |
| inserted thought | 思考吹入 | 第1節の inserted（吹き込まれた）と同じ | `本文 ch14` |
| subdoxastic | 信念より下の水準の | | `本文 ch14` |
| subsistence cause / efficient cause | 存続因／作用因 | 命根は前者 | `本文 ch14` |
| autopoiesis（Ganeri の綴り autopoesis） | オートポイエーシス | graph `ans:framework/autopoiesis` | `本文 ch14` |
| sense-making / enact, bring forth | 意味づけ／実現する、産出する | Thompson & Stapleton | `本文 ch14` |
| cognitive regulation | 認知の調整 | | `本文 ch14` |
| ecotone / ecotonal / ecotonality | エコトーン／エコトーン的／エコトーン性 | 二つの生態系の移行帯。境界が環境とのやりとりで動くことを言う | `本文 ch14` |
| biological outlook | 生物学的な見方 | Tauber。還元主義的な「化学的な」視点と対になる | `本文 ch14` |
| deflationary | 収縮的 | 同一性の概念について | `本文 ch14` |
| negative image | 否定像 | 嫌悪の向かない所として浮かぶ個体 | `本文 ch14` |
| antigen / autogen | 抗原／自己成分 | | `本文 ch14` |
| shifting equilibrium / dynamic balance | 移り変わる均衡／動的なつりあい | | `本文 ch14` |
| purification model | 清浄化モデル | エコトーンのモデルと対になる | `本文 ch14` |
| penumbral consciousness / witness consciousness | 半影的な意識／証人としての意識 | 前者はウパニシャッド、後者はサーンキヤとアドヴァイタ | `本文 ch14` |
| danger theory | 危険理論 | Matzinger | `本文 ch14` |
| maximally connected causal stream | 最大限に連結した因果的な流れ | Ganeri が説一切有部の人格論をまとめた語 | `本文 ch14` |
| autonoetic longing | オートノエティックな切望 | 渇愛の規定 | `本文 ch14` |
| evidence-insensitive / open to evidence | 証拠に反応しない／証拠に開く | | `本文 ch14` |
| desiring for / desiring in | 〜を求める欲求／〜のなかの欲求 | 行為しようとする意図と行為のなかの意図の区別にならう | `本文 ch14` |
| quasi-memory | 準記憶 | これに基づく欲求は渇愛に入らない、とする | `本文 ch14` |
| wish-fulfilment | 願望充足 | | `本文 ch14` |
| retention / protention | 把持／予持 | フッサール | `本文 ch14` |

## 表 3　Laukkonen & Slagter (2021) の語

"From many to (n)one: Meditation and the plasticity of the predictive mind"（*Neuroscience and Biobehavioral
Reviews* 128, 199–217、https://doi.org/10.1016/j.neubiorev.2021.06.021 、CC BY 4.0）を読むときの訳語。
この表の `確認` 欄は、この論文の節を指す。訳語は Claude が決めた（著者の事前確認なし、2026-12-30、2026-12-31、2027-01-01、2027-01-02）。

| 英語 | 採用する日本語 | 別訳・注意 | 確認 |
|---|---|---|---|
| predictive processing | 予測処理 | | `本文 1節` |
| generative model | 生成モデル | | `本文 1節` |
| plasticity | 可塑性 | 外から形を受け取る力だけでなく、内から形を作り出す力も指す | `本文 1節` |
| temporal depth / temporally deep | 時間的な深さ／時間的に深い | 心の処理が、いまの感覚から離れて、先や過去の時間まで広がる度合い | `本文 1節` |
| counterfactual depth | 反実仮想の深さ | temporal depth とほぼ同じ意味で使われる | `本文 1節` |
| abstraction | 抽象 | 時間的に深いことと、ほぼ重ねて使われる | `本文 1節` |
| here and now | いまここ | | `本文 1節` |
| awareness | 気づき | sati（念）の訳にも「気づき」が当てられるので、混同しない | `本文 1節` |
| fall away | 抜け落ちる | 禅の「脱落」を思わせるが、そこから採った訳ではない | `本文 1節` |
| focused attention (meditation) | 集中瞑想 | 表 1 の focusing（作意）とは別の語 | `本文 1節` |
| open monitoring (meditation) | オープンモニタリング瞑想 | | `本文 1節` |
| non-dual (meditation) | 非二元の瞑想 | | `本文 1節` |
| many-to-(n)one | 多から（非）一へ | none と one を重ねた書き方。one は「二つでない」の意と、論文の注にある | `本文 1節` |
| pure awareness | 純粋な気づき | | `本文 1節` |
| prediction error | 予測誤差 |  | `本文 2.1節` |
| stubborn (predictions) | 頑固な（予測） | 変わりにくい予測。体温、体があること、など | `本文 2.1節` |
| priors / prior beliefs | 事前の考え（事前分布） |  | `本文 2.1節` |
| precision / precision-weighting | 精度／精度の重みづけ | 予測誤差がどれくらい当てになるか。それに応じて重く扱うこと | `本文 2.3節` |
| bare attention | むき出しの注意 | 選り好みしない注意 | `本文 2.3節` |
| perceptual inference | 知覚的推論 | モデルのほうを変えて予測誤差を小さくする道 | `本文 2.2節` |
| active inference | 能動的推論 | 予測のとおりになるように行動する道 | `本文 2.2節` |
| self-model | 自己のモデル |  | `本文 2.4節` |
| narrative self | 物語る自己 | ギャラガー（2000年）の分け方 | `本文 2.4節` |
| experiencing self | 経験する自己 | いまの体の感じと出来事への気づき | `本文 2.4節` |
| minimal self | 最小限の自己 |  | `本文 2.4節` |
| fact free learning | 事実なしの学習 | 新しい観測も能動的推論も使わずに、モデルを直すこと | `本文 2.5節` |
| insight | 洞察 | ここでは「わかった」と思う瞬間。vipassanā（観）の訳語としての洞察と混同しない | `本文 2.5節` |
| Bayesian model reduction | ベイズモデル縮約 |  | `本文 2.5節` |
| in-active inference | 動かない推論 | active inference に否定の in を付けた言い方 | `本文 2.5節` |
| meta-awareness | メタ的な気づき | いま注意がどうなっているかに気づいていること | `本文 3.1節` |
| dereification | 実体視をやめること | 考えや感じを、現実をそのまま映したものと受け取らず、心の中の一つの過程と見ること。定訳は確かめていない | `本文 3.1節` |
| relative precision | 相対的な精度 | 全体の中で占める割合としての精度。一つを上げれば、ほかは下がる | `本文 3.1節` |
| equal precision | 同じ精度 | 感覚、考え、気分に等しく付けること | `本文 3.2節` |
| craving / aversion | 渇愛／嫌悪 | craving は表 1（taṇhā）の訳語にそろえる | `本文 3.2節` |
| subject-object duality / distinction | 主客の区別 | 見る自分と、見られるものとの区別 | `本文 3.3節` |
| meditative depth | 瞑想の深さ | 時間的に深い予測を、どれだけ作らずにいるか。時間的な深さとは向きが逆 | `本文 4節` |
| ingrained (expectations) | 深く根づいた（予測） | | `本文 4節` |
| counterfactual processing | 反実仮想（の処理） | まだ起きていない場合を思い描くこと | `本文 4.1節` |
| state / trait | 状態／特性 | 最中のあり方と、続けた結果ふだんの生活に残る変わり方 | `本文 4.1節` |
| pruning / prune away | 刈りこみ／刈りこんで、なくす | 反実仮想の木の枝を減らす、というたとえ | `本文 4.1節、5.1節` |
| attentional blink | 注意のまばたき | 一つ目の標的に気を取られ、すぐあとの二つ目を見落とすこと | `本文 5.1節` |
| (pain) intensity / unpleasantness | （痛みの）強さ／不快さ | | `本文 5.1節` |
