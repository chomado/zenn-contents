---
title: "#Zennfes Autumn 2026 で登壇しました (Lean 入門 + local LLM)"
emoji: "💻"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [Lean, GitHubCopilotApp, localLLM]
published: true
publication_name: microsoft
---

![](https://pbs.twimg.com/media/HZT39HyaMAAQd1S?format=jpg&name=4096x4096)

16/12/12(土) の今日、Zennfes Autumn 2026 で登壇の機会を頂きました！  

200 人の会場で、最近ハマってる Lean やローカル LLM を使ったデモをさせていただきました。  

ありがとうございました！

https://classmethod.connpass.com/event/411411/


![](https://pbs.twimg.com/media/HZT53pAaEAAu05J?format=jpg&name=large)

https://x.com/chomado/status/2131603719439671575

# 話したこと

![](https://pbs.twimg.com/media/HZQCwlra4AAjRjy?format=jpg&name=4096x4096)

![](https://pbs.twimg.com/media/HZO4i5oaAAAF_u0?format=png&name=4096x4096)

1. つかみ
    1. 自己紹介 (数学弱者のド文系の私が AI のおかげで数学にハマった)
    1. 最近の「AI が難問を証明した」ニュース
1. Lean ってなに？
1. 高校数学で Lean 入門
1. [デモ] Lean が学べるブラウザゲー『Natural Number Game』
1. [デモ] Microsoft Surface Laptop Ultra (ローカル AI 特化の 128 GB メモリの NVIDIA RTX Spark 搭載ロマン機) でローカル LLM


## 0. 自己紹介

### 0-1. ツイッターの兄貴たちに育てていただいた

私が女子大時代、プログラミング独学時、   
ツイッターの兄貴たちに育てていただいたエピソードです。

（私立文系女子大だったので、周りにプログラミングについて相談できる人がおらず、ツイッターで聞くしか無かった。そして、当時、ツイッター黎明期はヤバい人 (誉め言葉) しかいなかった）

![](https://pbs.twimg.com/media/HZVRUc0bYAApWtG?format=jpg&name=large)

![](https://pbs.twimg.com/media/HZVSyIrbcAAfbJA?format=jpg&name=large)

### 0-3. 私が数学苦手になった背景

女子高→私立文系女子大 (英文科シェイクスピア専攻)  
という数学苦手だったド文系の私が  
最近 突然 数学にハマり始めた流れ👀  
(そもそもなぜ学生時代に数学苦手になったかの話から)

![](https://pbs.twimg.com/media/HZT76vcbwAAzCQw?format=png&name=large)

:::message
ちなみに、先生に対して悪い感情は持っていません。
先生の目的関数が「大学受験で成功する生徒の人数を増やす」だったので、  
「受験数学に関係ない質問の優先度を落とす」のは  
志望校合格者を最大化するために最適化された教育方針だったのだと思います。
:::

数学の疑問 DoS 攻撃は  
対人間にはダメだったけど   
対 AI とは相性抜群だった！

だから今は **数学 楽しい！！！**

https://x.com/chomado/status/2128146065304277288

## 1. 最近の AI が難問を証明したニュース３つ

### 1-1. 「リーマン予想」を証明（11 月）

Anthropic の数学者、「Claude」と共同で「リーマン予想」を証明したと主張　Lean コミュニティが「正しい」と認定

https://www.itmedia.co.jp/news/article/2611/22/2000003388/

### 1-2. AI が attention のヘッド数について定理を見つけて、Lean 4 で証明（10 月）

* AI が (Transformer の) attention のヘッド数について定理を見つけて、Lean 4 で証明した（10月）
* 予想を立てるところから証明とLeanでの検証まで、フロンティアモデルがやってる。 
* 人間がやったのは問いを立てることと、出てきた定理をレビューすること

https://arxiv.org/html/2610.25341v1

### 1-3. ナビエ・ストークス方程式（9 月）

* 2026/9/8、OpenAI が数学界の超難問であるナビエ・ストークス方程式のミレニアム懸賞問題について、  AI が証明を生成し、定理証明支援系 Lean で形式化・検証したと発表
* "Read the paper" リンクの隣に「Link to Lean formalized proof」(Lean を使った証明) のリンクがあるのが熱い

https://openai.com/index/navier-stokes-solution/

https://github.com/openai/NavierStokesAndEuler


## 2. Lean って何？

* 定理証明支援系 Lean 
* 数学の定理や証明をコードとして記述し、その正しさをコンピューターに厳密に検証させることができる関数型プログラミング言語。証明をコンピュータが一行ずつチェックしてくれる
    - たとえば人間は自明だと証明を飛ばすところも厳密にチェックする。
* Lean は 2013 年に Microsoft Research によって開発が始まった。現在は非営利組織 Lean FRO が開発を主導
* たとえ生成 AI がもっともらしい嘘（ハルシネーション）をついたとしても、Lean で形式化して「コンパイルが通るか」で正誤を客観的に判定できるため、数学 AI の分野でも強く注目されている。

### 2-1. 私はどこで沼ったか

* 私は一昨日 偶然 YouTube で紹介が流れてきたゲーム (後述する「[Natural Number Game](https://adam.math.hhu.de/g/leanprover-community/nng4)」) から入った。
    - 突然ハマってしまい、Lean のことしか考えられなくなってしまったので、2 日後 (つまり今日) の登壇内容をすべて書き換えることになった。(計画性？　なんですかそれは)

https://x.com/chomado/status/2130987937211064358

# 3. 高校数学で Lean 入門

ってタイトルにしてたけど、今見たら高校どころか中学数学でしたね。

## 3-1. 偶数と偶数の和は偶数である

![](https://pbs.twimg.com/media/HZUOavlaMAAZm_9?format=jpg&name=large)

### 3-1-1. 普通の数学の証明

```
𝑎,𝑏 を偶数とする。

𝑎=2𝑚, 𝑏=2𝑛

と表せる。(m, n は整数)

したがって、

𝑎 + 𝑏 
    = 2𝑚 + 2𝑛
    = 2(𝑚 + 𝑛) 

𝑚+𝑛 は整数なので、𝑎+𝑏 は偶数
(証明終わり)
```

### 3-1-2. Lean での証明

勉強のため＆↑の人間証明との 1:1 対応を見るため、
Mathlib は使わず書いています。

```lean:even_add.lean
def IsEven (a : Int) : Prop :=
  ∃ m : Int, a = 2 * m

theorem even_add (a b : Int)
    (ha : IsEven a) (hb : IsEven b) :
    IsEven (a + b) := by
  obtain ⟨m, hm⟩ := ha
  obtain ⟨n, hn⟩ := hb
  exists m + n
  calc
    a + b = 2 * m + 2 * n := by rw [hm, hn]
    _ = 2 * (m + n) := by rw [Int.mul_add]
```

たとえば、
2m + 2n = 2(m + n)
も、人間は暗黙に分配法則を適用して書いていますが、
Lean では `Int.mul_add` を使い、分配法則 (左分配法則) を使っていることを明示しています。
厳格で良いですね！

![](https://pbs.twimg.com/media/HZVXXEpaIAAu80D?format=jpg&name=large)

Zennfes 当日は
このように、1行1行、丁寧に解説しました！

（もし需要があるなら記事にします）


## 3-2. 不等式の推移律  (A < B かつ B < C ならば A < C が成り立つ)

![](https://pbs.twimg.com/media/HZUOialbEAAeL-E?format=jpg&name=large)

### 3-2-1. 普通の数学の証明

```
　𝑎 ≤ 𝑏, 𝑏 ≤ 𝑐
と仮定する。このとき、
　𝑏−𝑎 ≥ 0, 𝑐−𝑏 ≥ 0
非負の数同士の和は非負であるから、
　(𝑏−𝑎) + (𝑐−𝑏) ≥ 0
整理すると、
　𝑐 − 𝑎 ≥ 0
したがって、
　𝑎 ≤ 𝑐
(証明終)
```

### 3-2-2. Lean での証明

```lean:transitive_property_of_inequality.lean
theorem my_le_trans (a b c : Int)
    (h1 : a ≤ b) (h2 : b ≤ c) :
    a ≤ c := by

  have h3 : 0 ≤ b - a :=
    Int.sub_nonneg.mpr h1

  have h4 : 0 ≤ c - b :=
    Int.sub_nonneg.mpr h2

  have h5 : 0 ≤ (b - a) + (c - b) :=
    Int.add_nonneg h3 h4

  have h6 : (b - a) + (c - b) = c - a := by
    omega

  rw [h6] at h5

  exact Int.sub_nonneg.mp h5
```

（当日は丁寧に 1 行 1 行解説しました。もし需要があるなら記事にもします）

# 4. Lean が学べるブラウザゲー『Natural Number Game』

![](https://pbs.twimg.com/media/HZUA7V3a8AAnJ0f?format=jpg&name=large)

![](https://pbs.twimg.com/media/HZUBPwUa4AAWtDC?format=png&name=large)

https://adam.math.hhu.de/g/leanprover-community/nng4

# 5. Surface Laptop Ultra でローカル LLM 動かして Lean 動かすライブデモ

やっぱノート PC とは思えない化け物スペックだ。美しいし

https://x.com/chomado/status/2131572655862276332

## 5-1. GitHub Copilot App からローカル LLM (MAI) を起動

設定 -> モデルプロパイダー

↓私の環境の登録モデル一覧

* GitHub Copilot
* Ollama (Local)
    * Llama (by Meta)
    * Qwen (by Alibaba)
* Windows ML
    * Flint NVFP4 (by Recursive)
    * MAI Code 1.1 Flash (by Microsoft)


![](https://pbs.twimg.com/media/HZVadWSbAAAC6EZ?format=jpg&name=large)


## 5-2. ローカル LLM で Lean !

GitHub Copilot App
モデル picker から
-> WindowsML
-> MAI を選択

"定理証明支援系 Lean を使い、 偶数と偶数の和は偶数であることを Mathlib を使わず証明して"

![](https://pbs.twimg.com/media/HZVbCHObsAAc2Rl?format=jpg&name=large)

![](https://pbs.twimg.com/media/HZVbIyaaoAATLTU?format=jpg&name=large)

ローカル LLM 立ち上げたときの GPU 張り付き👀（タスクマネージャーのスクショ）

![](https://pbs.twimg.com/media/HZVbOKeaYAAzfZ4?format=jpg&name=large)

成功した！

# まとめ

3行まとめ

* Lean はいいぞ。
* Microsoft Surface Laptop もいいぞ。
* 素晴らしい機会をありがとうございました！

↓ 楽しくて はしゃいでる

https://x.com/chomado/status/2131656225683300366

