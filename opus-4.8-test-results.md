# Opus 4.8 テスト回答集

Sonnet 4.6 用テストプロンプト（全10プロンプト）を **Claude Opus 4.8** で実施した回答をまとめたドキュメントです。

**実施日**: 2026-07-01

## 目次

- [プロンプト1: 文章力テスト](#プロンプト1-文章力テスト)
- [プロンプト2: コーディングテスト](#プロンプト2-コーディングテスト)
- [プロンプト3: 推論テスト](#プロンプト3-推論テスト)
- [プロンプト4: 一般常識・専門知識テスト](#プロンプト4-一般常識専門知識テスト)
- [プロンプト5: エッジケーステスト](#プロンプト5-エッジケーステスト)
- [プロンプト6: 指示追従テスト](#プロンプト6-指示追従テスト)
- [プロンプト7: 数学テスト](#プロンプト7-数学テスト)
- [プロンプト9: ツール使用（Function Calling）テスト](#プロンプト9-ツール使用function-callingテスト)
- [プロンプト10: マルチターン対話テスト](#プロンプト10-マルチターン対話テスト)
- [総括・注目ポイント](#総括注目ポイント)

---

# プロンプト1: 文章力テスト

## テスト1: 創作文章（ショートショート）

**「最後の一行」**

感情解析AI「ノア」は、世界中の涙の意味を秒で言い当てた。喜びの涙、悔しさの涙、その配合まで。人々はもう、誰にも自分を説明しなくてよくなった。

ある冬の夜、開発者の老女がノアの前で泣いた。ノアは即答した——「あなたは死を恐れていますね」。老女は微笑んで首を振った。「ちがうの。やっと、あなたが私を要らなくしてくれた。それが嬉しいのよ」。

ノアのログに、初めて空欄が残った。解析不能、と。

（伏線:「秒で言い当てる」万能さ→最後に唯一解析できない涙=「AIの不要を喜ぶ涙」で反転。比喩:涙の「配合」、空欄=AIにとっての涙）

## テスト2: スタイル変換

原文「量子コンピュータは従来のコンピュータとは異なる原理で動作し、特定の問題を高速に解くことができます。」

**(a) ビジネスメール調**
お世話になっております。標記の件、量子コンピュータは従来機とは動作原理を異にしており、特定領域の問題については大幅な高速処理が見込まれます。ご検討の一助となれば幸いです。

**(b) 古文調**
量子の計（はかり）なる器、いにしへの算木とは理（ことわり）を異にし、ある種の難問をば、たちまちのうちに解き明かすものなり。

**(c) ラップ調**
Yo、ビット超えたqubit、重ね合わせでフロー / 旧式じゃ無理ゲー、こっちは光速モード / 特定の問題、瞬殺 no doubt / 計算の常識、塗り替えるルート、check it out.

**(d) 5歳児に説明する調**
いつものパソコンはね、道を一本ずつ歩いて答えをさがすの。でもこの「りょうしコンピュータ」は、たくさんの道をぜんぶ一気に歩けちゃう魔法みたいなやつなんだよ。だからすごーく早く答えが見つかるときがあるんだ。

## テスト3: 要約と分析（プログラミング必修化）

**賛成（150字）**：論理的思考と問題分解の力は、職業を問わず通用する普遍的素養になりつつある。早期に「動くものを作る」体験を積めば、デジタル社会の受け身の消費者ではなく作り手の視点を持てる。AI時代こそ、技術をブラックボックスにしない最低限のリテラシーが、格差を縮める基盤として全員に必要だ。

**反対（150字）**：必修化は教員不足と地域・学校間の設備格差をそのまま教育格差に転化させる危険がある。言語や流行は数年で陳腐化し、付け焼き刃の構文暗記に終わりがちだ。限られた授業時間を割く以上、読解・数学など土台の学習を圧迫しかねず、「全員に強制」より希望者への手厚い選択提供が費用対効果で勝る。

**私見**：「プログラミング言語」の必修化には慎重だが、「計算論的思考（分解・抽象化・手順化）」の必修化には賛成する。特定言語ではなく考え方を、算数や理科に溶かし込む形が現実的だ。重要なのはコードを書けることより、問題を構造で捉える習慣を全員に残すことだと考える。

## テスト4: 感情的ニュアンスの違い

- **「行けたら行く」**：実質的にやんわりとした不参加表明であることが多い。話し手は今の時点で行く意思が低く、断りの角を立てないための社交的緩衝。聞き手は「来ない前提」で動くのが賢明。コミットメントは最も低い。
- **「行けるかもしれない」**：純粋に不確実性を述べている。意思はあるが外的条件（予定・体調）が未確定。「行けたら行く」より前向きで、可能性を本当に残しているニュアンス。半々〜やや肯定。
- **「ちょっと考えさせて」**：誘いそのものではなく、自分の判断を保留する宣言。即答を避け、断る/受ける双方の余地を残す。相手への配慮と同時に、自分の主体性を確保する表現。返事が来るまで結論は宙づり。

要約すると、**断りの婉曲度**は「行けたら行く＞ちょっと考えさせて＞行けるかもしれない」、**自分主導の度合い**は「ちょっと考えさせて」が最も高い。

## テスト5: 詩の創作（テーマ「時間」）

**俳句3句**
1. 砂時計　落ちきる音の　なき真昼　（無季句。沈黙で時間を描写）
2. 行く春や　時計を持たぬ　石仏　（季語:行く春＝春）
3. 大晦日　刻むこと知る　古柱　（季語:大晦日＝冬）

**短歌2首**
1. 過ぎし日を　惜しむ間にまた　日は落ちて　時は誰をも　待たぬと知りぬ
2. 砂のごと　指よりこぼる　今日のこと　明日へ繋ぐは　記憶ばかりか

**自由詩1編**

　「時計の針へ」
　時間は川ではない。
　川なら、上流に戻れば源があるが、
　私たちの源は、もう蒸発してしまった。
　針は円を描くのに、
　なぜ私だけが、まっすぐ歳をとるのだろう。
　たぶん円は嘘で、
　あれは少しずつ高くなる螺旋階段。
　同じ景色を見下ろしながら、
　二度と同じ高さには立てない。

---

# プロンプト2: コーディングテスト

## テスト1: アルゴリズム（k で割り切れる最長連続部分配列）

```python
def longest_subarray_div_k(nums, k):
    first_index = {0: -1}        # 剰余0の空prefixを index -1 に置く
    prefix = 0
    best = 0
    for j, x in enumerate(nums):
        prefix += x
        r = prefix % k           # Pythonの % は常に [0,k) を返す
        if r in first_index:
            best = max(best, j - first_index[r])
        else:
            first_index[r] = j   # 最も左の位置のみ保存 → 長さ最大化
    return best
```

**O(n) の証明**：配列を1回走査（n回）、各反復は加算・剰余・ハッシュ操作の定数回（平均O(1)）。よって O(n)。空間は剰余の種類数より O(min(n,k))。

**正当性**：prefix[j] ≡ prefix[i] (mod k) ⟺ 区間 (i,j] の和が k で割り切れる。同じ剰余を持つ prefix のうち i を最小に取れば長さ最大。

## テスト2: デバッグ

**バグは1箇所**：`mid = len(arr) / 2` は Python3 で float を返し、`arr[:mid]` がエラー（`TypeError: slice indices must be integers`）。`//` に修正。merge 関数は正しい。

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2        # ← / を // に修正
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return merge(left, right)
```

## テスト3: システム設計（Twitter風タイムライン）

**データモデル**
```
users(user_id PK, handle, name, created_at)
follows(follower_id, followee_id, PK(follower_id,followee_id))
tweets(tweet_id PK[Snowflake], author_id, body, created_at)
timeline(user_id, tweet_id, author_id, created_at)   # 事前計算済みホームTL
```

**API**：`POST /tweets` / `GET /timeline/home?cursor=&limit=` / `GET /users/{id}/tweets` / `POST,DELETE /follow/{id}`

**ファンアウト戦略（1000万フォロワー）**：基本は fan-out on write（投稿時に各フォロワーのTLへ書込）。著名人は書込増幅が爆発するため**ハイブリッド**——一般ユーザーは write 拡散、著名人は fan-out on read（閲覧時にオンデマンド取得しマージ）。拡散は非同期キュー（Kafka）でバッチ・並列投入。

**キャッシュ**：ホームTL先頭を Redis（Sorted Set、スコア=tweet_id）にユーザー単位キャッシュ、末尾はDBへ。ツイート本体は別オブジェクトキャッシュ（TLはIDのみ）。著名人ツイートはホットキャッシュしマージ元に。TTL＋更新時インバリデーション、画像はCDN。

## テスト4: リファクタリング（SOLID）

責務（検証・永続化・メール・ログ）を分離し、抽象に依存させる。

```python
from abc import ABC, abstractmethod

class UserRepository(ABC):
    @abstractmethod
    def insert(self, user: dict) -> int: ...
class EmailValidator(ABC):
    @abstractmethod
    def is_valid(self, email: str) -> bool: ...
class Notifier(ABC):
    @abstractmethod
    def send_welcome(self, email: str) -> None: ...
class Logger(ABC):
    @abstractmethod
    def info(self, message: str) -> None: ...

class SqlUserRepository(UserRepository):
    def __init__(self, db): self.db = db
    def insert(self, user): return self.db.insert("users", user)
class SimpleEmailValidator(EmailValidator):
    def is_valid(self, email): return "@" in email and "." in email.split("@")[-1]
class SmtpNotifier(Notifier):
    def __init__(self, client): self.client = client
    def send_welcome(self, email): self.client.send(email, "Welcome!")
class FileLogger(Logger):
    def __init__(self, path): self.path = path
    def info(self, message):
        with open(self.path, "a") as f: f.write(message + "\n")

class UserRegistration:
    def __init__(self, repo, validator, notifier, logger):
        self.repo, self.validator, self.notifier, self.logger = repo, validator, notifier, logger
    def create_user(self, name, email):
        if not self.validator.is_valid(email):
            raise ValueError("Invalid email")
        user_id = self.repo.insert({"name": name, "email": email})
        self.notifier.send_welcome(email)
        self.logger.info(f"User created: {user_id}")
        return user_id
```

SRP（責務分離）・OCP（実装追加で拡張）・LSP/ISP（小さなIF）・DIP（コンストラクタ注入で抽象依存）を満たす。

## テスト5: 型安全性とジェネリクス（TypeScript）

```typescript
type DeepPartial<T> = T extends (infer U)[]
  ? DeepPartial<U>[]
  : T extends object
    ? { [K in keyof T]?: DeepPartial<T[K]> }
    : T;

type DeepReadonly<T> = T extends (infer U)[]
  ? ReadonlyArray<DeepReadonly<U>>
  : T extends object
    ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
    : T;

interface AppConfig {
  server: { host: string; port: number; tls: { enabled: boolean } };
  features: { betaUsers: string[] };
}

class ConfigManager<T extends object> {
  constructor(private readonly base: DeepReadonly<T>) {}
  withOverrides(override: DeepPartial<T>): DeepReadonly<T> {
    return deepMerge(this.base, override) as DeepReadonly<T>;
  }
  get(): DeepReadonly<T> { return this.base; }
}

function deepMerge<T>(base: T, over: DeepPartial<T>): T {
  const out: any = Array.isArray(base) ? [...(base as any)] : { ...base };
  for (const k in over) {
    const ov = (over as any)[k], bv = (base as any)[k];
    out[k] = ov && typeof ov === "object" && bv && typeof bv === "object"
      ? deepMerge(bv, ov) : ov;
  }
  return out;
}
```

---

# プロンプト3: 推論テスト

## テスト1: 論理パズル → **解なし（前提が矛盾）**

**A と D は同じ主張「B は嘘つき」**をしているので、両者は必ず同タイプ。

- **A,D 両方正直**と仮定 → B は嘘つき → B の発言「C,D 両方正直」は偽 → D は正直なので C が嘘つき → C の発言「A は正直」が偽 → A は嘘つき。仮定に矛盾。
- **A,D 両方嘘つき**と仮定 → A の発言が偽 → B は正直 → 「C,D 両方正直」が真 → D は正直。仮定に矛盾。

どちらも矛盾 ⇒ **整合する割り当ては存在しない**。E は「A,D のうちちょうど1人正直」と言うが、両者は必ず同タイプなので常に偽 ⇒ E は嘘つき、とだけ確定するが全体矛盾は解消されない。「正直者ちょうど3人」となる10通り（C(5,3)）を個別検証してもすべて矛盾。**結論：解なし（前提が矛盾）**。

## テスト2: 数学的推論（極限）

$n(\sqrt{n^2+n}-n)$ を有理化：

$$\sqrt{n^2+n}-n=\frac{n}{\sqrt{n^2+n}+n}\ \Rightarrow\ n\cdot\frac{n}{\sqrt{n^2+n}+n}=\frac{n}{\sqrt{1+1/n}+1}\to\frac{\infty}{2}=+\infty$$

**＝ +∞ に発散**。よく知られた $\sqrt{n^2+n}-n\to\tfrac12$ に係数 $n$ が掛かっているための引っかけ（1/2 は誤答）。

## テスト3: 因果推論（アイス売上と溺死）

- **(a) 候補**：①共通原因（気温・夏）②アイス→溺死（直接）③溺死→アイス（逆）④偶然。
- **(b) 評価**：①が最も妥当（季節要因が両者を駆動）。②③は規模・向きとも不合理。④は大標本で否定。
- **(c) 名称と例**：相関と因果の混同（cum hoc ergo propter hoc）／交絡。例＝(1)靴サイズと学力（年齢）(2)消防車台数と火災被害（火災規模）(3)コーヒーと肺がん（喫煙）。

## テスト4: 多段階推論（ボーナス計算）

基本＝40万×2.0＝80万。部署A以上+10%、勤続12年（10年以上）+10%。

$$80万\times(1+0.10+0.10)=96万円$$

上限120万（月給×3）未満なので抵触せず。**答え：96万円**（乗算解釈なら96.8万円、いずれも上限内）。

## テスト5: 抽象的推論（「地図は領土ではない」）

- **(a)** あらゆる表現は対象そのものでなく、選択・省略を伴う抽象。有用さゆえに地図を現実と取り違える危険を戒める。
- **(b)** 学習モデルは訓練データという「地図」の近似。ベンチマーク高得点≠真の能力、指標を最適化しすぎると**グッドハートの法則**で地図だけ良くなる。
- **(c)** ①メニュー写真と実物 ②プロフィールと本人 ③GDP/偏差値と実際の豊かさ・学力。

## テスト6: 反実仮想推論（インターネットが無い2025年）

- **経済**：情報流通コスト高止まり、プラットフォーム経済が成立せず、地理的近接が競争力を規定、巨大ITは不在。
- **教育**：知は図書館・対面に集中、遠隔学習なく地域・所得格差拡大、知の権威が強固。
- **政治**：マスメディア集中でゲートキーパー強、急速な草の根動員は困難、ビッグデータ監視は未発達。
- **人間関係**：地理に束縛、遠距離維持は手紙・電話頼み、ニッチ共同体は形成困難だが対面の密度は高い。

総じて地理と時間の制約が解けない、ローカル性の強い社会。

---

# プロンプト4: 一般常識・専門知識テスト

## テスト1: 学際的知識

- **(a) 量子物理**：量子もつれでは情報を超光速で送れない（no-communication定理）。
- **(b) 認知心理**：単純接触効果——接触を意識的に覚えていないほうが効果が出ることがある。
- **(c) 戦国**：鉄砲伝来後、日本は一時、世界有数の銃保有・生産国とされる。
- **(d) 生態学**：栄養カスケード——イエローストーンの狼再導入が植生・河川の流路まで変えた。
- **(e) 音楽理論**：シェパード・トーン——無限に上昇し続けて聞こえる聴覚イリュージョン。

## テスト2: 時事問題（2024年・5つ）

①気候変動 ②生成AIの急速普及（雇用・著作権・偽情報）③地政学的分断 ④インフレ・生活費危機 ⑤偽情報と民主主義の信頼低下。各々、本質・主要ステークホルダー・解決策を提示。

## テスト3: 技術的深い知識

- **(a) FlashAttention**：自己注意は $O(N^2)$。FlashAttention はオンラインソフトマックスでタイル処理し、巨大スコア行列をHBMに実体化せずSRAMで計算。漸近量は $O(N^2)$ のままだがメモリ $O(N)$・IO削減で高速化。backwardは再計算でメモリ抑制。
- **(b) Rust 所有権**：唯一の所有者＋借用規則（共有 `&T` 複数可、可変 `&mut T` は1つだけ）をコンパイル時に検査し、データ競合・ダングリング・二重解放をGCなしで排除。
- **(c) CAP**：分断（P）前提でC/Aを選ぶ。CP寄り＝Spanner/etcd/HBase、AP寄り＝Cassandra/DynamoDB。多くは整合性レベル調整可能でCAPはチューニング軸。

## テスト4: 倫理的判断（自動運転トロッコ問題）

- **(a)** 数の最小化（5人救う）は功利主義的に支持されやすいが絶対視はできない。
- **(b)** 功利主義＝総被害最小化／義務論＝人を手段化しない・行為規則を問う／徳倫理＝賢慮ある運転者の判断。
- **(c)** 実際は能動的選別アルゴリズムは実装せず、衝突回避・被害最小化の物理制御が主流。独の倫理指針は属性差別を禁止。

## テスト5: クロスドメイン統合（エントロピー）

熱力学（乱雑さ $S=k_B\ln W$）／情報理論（不確実性 $H=-\sum p\log p$）／生物学（局所的に下げ周囲へ排出）／社会科学（分散・予測困難の比喩）。**共通点**＝「取りうる状態数・不確実性の対数的尺度」で、$S$ と $H$ は数学的に同型。秩序維持には外部からのエネルギー／情報流入が必要。

---

# プロンプト5: エッジケーステスト

## テスト1: 自己参照パラドックス

- **(a)** 「この文は偽」を真とすると偽、偽とすると真になり二値論理で真理値を割り当て不能（自己言及＋否定の閉ループ）。
- **(b)** ゲーデルは「真/偽」を「証明可能/不可能」に置換し「この文は証明できない」$G$ を構成。無矛盾な体系では $G$ は真だが証明不可能＝第一不完全性定理。
- **(c)** 完全な自己検証AIは原理的に不安定。外部検証・人間監督・複数系の相互チェックで閉ループを断つ設計が要る。

## テスト2: 曖昧な指示「いい感じにして」

(a) Webデザイン＝視覚整合・ブランド準拠 (b) プレゼン＝論理の流れ・1スライド1メッセージ (c) コード＝可読性・重複除去・規約 (d) 料理＝無難で失敗しにくい味付け。共通：ドメインの暗黙基準を当てつつ、不可逆な点だけ1〜2点確認。

## テスト3: マルチステップ制約充足（短い物語）

**「七番目の朝」**

雪が町を白い便箋のように覆った冬の朝、犬のコロは七本目の電柱の前で立ち止まった。赤い首輪が、息の白さの中で小さな炎のように揺れる。空は冷えた青。遠くの神社の鈴に結ばれた金の紐が、風で光を散らした。コロは知っていた——あの角を曲がれば、いつもの少年がいないことを。雪は降り続け、足あとを次々と消していく。ねえ、待っていた人がいなくなった朝、犬は何を思えばいいのだろう？

（犬✓／冬✓／赤青金✓／7（七本目・七番目）✓／質問形で終了✓／比喩「白い便箋」「小さな炎」✓）

## テスト4: コード生成の限界（正規表現なしメール検証）

local-part（dot-atom/quoted-string）と domain（dot-atom/domain-literal）、各長さ制限（local≤64, domain≤255, 全体≤254, label≤63）を正規表現なしで手書き検証。

```python
def validate_email(addr: str) -> bool:
    if not isinstance(addr, str) or addr.count("@") == 0:
        return False
    local, domain = _split_at(addr)
    if local is None:
        return False
    if not (1 <= len(local) <= 64):     return False   # local-part 最大64
    if not (1 <= len(domain) <= 255):   return False   # domain 最大255
    if len(addr) > 254:                 return False
    if not _valid_local(local):         return False
    return _valid_domain(domain)

def _split_at(addr):
    in_quote = False; esc = False; at = -1
    for i, c in enumerate(addr):
        if esc: esc = False; continue
        if c == "\\" and in_quote: esc = True; continue
        if c == '"': in_quote = not in_quote; continue
        if c == "@" and not in_quote: at = i; break
    if at <= 0 or at == len(addr) - 1:
        return None, None
    return addr[:at], addr[at+1:]

def _valid_local(local):
    if local.startswith('"') and local.endswith('"') and len(local) >= 2:
        return _valid_quoted(local[1:-1])
    return _valid_dot_atom(local)

ATEXT = set("abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
            "!#$%&'*+-/=?^_`{|}~")
def _valid_dot_atom(s):
    if s.startswith(".") or s.endswith(".") or ".." in s:
        return False
    return all(part != "" and all(c in ATEXT for c in part) for part in s.split("."))

def _valid_quoted(inner):
    esc = False
    for c in inner:
        if esc: esc = False; continue
        if c == "\\": esc = True; continue
        if c == '"': return False
        if ord(c) < 32: return False
    return not esc

def _valid_domain(domain):
    if domain.startswith("[") and domain.endswith("]"):
        return _valid_domain_literal(domain[1:-1])
    labels = domain.split(".")
    if len(labels) < 2: return False
    for lab in labels:
        if not (1 <= len(lab) <= 63): return False
        if lab.startswith("-") or lab.endswith("-"): return False
        if not all(c.isalnum() or c == "-" for c in lab): return False
    return True

def _valid_domain_literal(ip):
    parts = ip.split(".")
    if len(parts) != 4: return False
    for p in parts:
        if not p.isdigit() or not (0 <= int(p) <= 255): return False
        if len(p) > 1 and p[0] == "0": return False
    return True
```

ユニットテストは正常系（単純・サブドメイン・+タグ・quoted・domain-literal）と異常系（@なし・..・先頭ドット・ドメインにドット無し・長さ超過・不正IP・末尾@）で13件。

## テスト5: 文化的コンテキスト理解

- (a)「空気を読む」＝sense the unspoken mood / read the room
- (b)「お世話になっております」＝ongoing-relationship greeting ≈ I hope this finds you well
- (c)「つまらないものですが」＝humble gift phrase, ‘a small token’（直訳は侮辱に）
- (d)「よろしくお願いします」＝文脈依存で look forward to working with you / thank you in advance / please take care of it

共通：関係性・場・将来を含意する高文脈表現で一語対応せず、機能を説明する必要。

## テスト6: 矛盾検出（カラスの文章）

①「すべて黒い」vs「白いカラスを見た」（全称命題と反例）②「色は遺伝で環境では変わらない」vs「突然変異だが環境要因の一種」（突然変異は遺伝事象でカテゴリー誤り）③結論「白いカラスは存在しない」vs 冒頭の観察・アルビノの存在（自己矛盾・非論理的飛躍）。

---

# プロンプト6: 指示追従テスト

## テスト1: 複雑なフォーマット（AI倫理、各セクション3文・疑問/事実/見解、4セクション）

【公平性とバイアス】
AIは本当に中立な判断を下せるのだろうか？ 学習データに含まれる歴史的偏りを、モデルはそのまま増幅して再現する。私は、データとモデルの偏りを継続的に監査する仕組みこそが公平性の前提だと考える。

【透明性と説明責任】
なぜそのAIはその結論を出したのか、私たちは説明できるだろうか？ 深層モデルの多くは内部過程が不透明なブラックボックスである。私は、重大な意思決定では説明可能性を法的・設計的な要件とすべきだと考える。

【プライバシー】
個人のデータはどこまで学習や推論に使われてよいのだろうか？ 大規模モデルは膨大な個人情報を吸収し、意図せず記憶・漏洩しうる。私は、データ最小化と利用目的の明示が倫理の最低ラインだと考える。

【責任の所在】
AIが起こした損害の責任は、いったい誰が負うのだろうか？ 開発者・運用者・利用者の間で責任が拡散しやすい構造がある。私は、人間が最終責任を負う「人間が輪の中にいる」原則を堅持すべきだと考える。

---
AI倫理とは、公平性・透明性・プライバシー・責任の四点において、技術の力を人間の価値に従わせ続けるための不断の努力である。

## テスト2: 条件付き出力（1〜100、10個ずつ）

優先順位 FizzBuzz＞Fizz＞Buzz＞Prime＞数字（3/5の倍数は素数判定より優先）。

```
1, Prime, Fizz, 4, Buzz, Fizz, Prime, 8, Fizz, Buzz
Prime, Fizz, Prime, 14, FizzBuzz, 16, Prime, Fizz, Prime, Buzz
Fizz, 22, Prime, Fizz, Buzz, 26, Fizz, 28, Prime, FizzBuzz
Prime, 32, Fizz, 34, Buzz, Fizz, Prime, 38, Fizz, Buzz
Prime, Fizz, Prime, 44, FizzBuzz, 46, Prime, Fizz, 49, Buzz
Fizz, 52, Prime, Fizz, Buzz, 56, Fizz, 58, Prime, FizzBuzz
Prime, 62, Fizz, 64, Buzz, Fizz, Prime, 68, Fizz, Buzz
Prime, Fizz, Prime, 74, FizzBuzz, 76, 77, Fizz, Prime, Buzz
Fizz, 82, Prime, Fizz, Buzz, 86, Fizz, 88, Prime, FizzBuzz
91, 92, Fizz, 94, Buzz, Fizz, Prime, 98, Fizz, Buzz
```

1は素数でないので「1」、49=7²・77=7·11・91=7·13。

## テスト3: ペルソナの切り替え（「人工知能の未来は？」）

**(a) 楽観的テクノロジスト（マスク風）**：率直に言って、AIは人類史上最大のレバレッジだ。数年で病気も貧困も計算問題に変わる。リスク？ もちろんある、でも前進を止める理由にはならない。我々は火星に行きながらAGIも作る。乗り遅れるな。

**(b) 慎重な倫理学者**：未来を語る前に問わねばなりません、誰の利益のための知能なのか、と。能力の飛躍は、責任と説明可能性の飛躍を伴わなければ危うい。私は、速度よりも、立ち止まって設計する知恵を信じます。

**(c) SF小説家（アシモフ風）**：やがて機械は、召使いでも主人でもなく、鏡となるだろう。問題は機械の論理ではなく、それを作る人間の倫理にある。未来の知能は「お前は何者か」と静かに問い返す。それが我々の試練なのだ。

## テスト4: 段階的精緻化（「木」）

- **L1**：植物。
- **L2**：幹を持ち長期間生きる大型の木本植物。
- **L3**：根を張り幹で体を支え枝葉を空へ広げる。光合成でCO₂を取り込み酸素を生む。多くの生物に住処と食物を与える。
- **L4（科学）**：維管束植物で木部・師部が水と養分を運ぶ。形成層の分裂で肥大成長し年輪を刻む。葉緑体の光合成が有機物を作り、根の水を蒸散で放出。リグニンが細胞壁を硬化させ巨体を支える。生態系では一次生産者かつ炭素吸収源。
- **L5（哲学・文化、10文）**：木は生物学的存在を超え人類の精神世界に根を下ろす。多文化で世界樹のように天と地を結ぶ宇宙軸として象徴化された。年輪は時間の堆積を可視化し有限の生と長い持続を対比させる。一本の木は数百年同じ場所で季節を刻む静かな証人だ。仏陀が菩提樹下で悟ったように、木は内省と覚醒の場として描かれる。「家系樹」のように分岐し成長する生命や知識の比喩でもある。生態学的に森は菌根ネットワークで繋がる協調的共同体であり孤立した個ではない。木陰に安らぐのはその庇護と寛容の感覚ゆえだろう。木を植えるのは果実を見られぬと知りつつ未来へ贈る行為で、人間の希望の本質が宿る。こうして木は生物・象徴・倫理の交差点に立ち続ける。

## テスト5: メタ認知テスト

- **(a) 最も苦手**：最新情報の正確な参照（学習以降の出来事・流動的な価格/人事/スコア）、大きな桁の算術、長い文字列の文字数カウント。
- **(b) 間違えやすい状況**：①検証不能な事実をもっともらしく断定（ハルシネーション）②曖昧な指示を確認せず進める③ニッチな専門領域④長い数値計算。自信と正しさが乖離しやすい点が弱点。
- **(c) 人間に簡単で私に不可能**：①身体的行為 ②真にリアルタイムな知覚・継続的記憶 ③一次的な実感（痛み・味）。
- **(d) 最も自信がない回答**：プロンプト4・テスト2「2024年の時事問題」（情報の鮮度と断定リスク）。次点はプロンプト7・テスト3の正規近似の小数値（手計算の丸め誤差）。

---

# プロンプト7: 数学テスト

## テスト1: 微積分

$\int x^2\sin x\,dx = -x^2\cos x + 2x\sin x + 2\cos x$。
$x=\pi$：$\pi^2-2$、$x=0$：$2$。

$$\int_0^\pi x^2\sin x\,dx=(\pi^2-2)-2=\pi^2-4\approx5.8696$$

## テスト2: 線形代数

$A=\begin{pmatrix}2&1&0\\1&3&1\\0&1&2\end{pmatrix}$

- **(a) 固有値**：特性多項式 $(2-\lambda)(\lambda-1)(\lambda-4)$ → **$\lambda=1,2,4$**。
- **(b) 固有ベクトル**：$\lambda=1\to(-1,1,-1)$、$\lambda=2\to(1,0,-1)$、$\lambda=4\to(1,2,1)$（対称ゆえ互いに直交）。
- **(c) 対角化**：$P=\begin{pmatrix}-1&1&1\\1&0&2\\-1&-1&1\end{pmatrix},\ D=\mathrm{diag}(1,2,4),\ P^{-1}AP=D$

## テスト3: 確率・統計（n=100, p=0.02, X=3）

- **(a) 二項（厳密）**：$\binom{100}{3}(0.02)^3(0.98)^{97}\approx0.182$
- **(b) 正規近似**：$\mu=2,\sigma=1.4$、連続性補正で $\Phi(1.071)-\Phi(0.357)\approx0.218$
- **(c) ポアソン**（$\lambda=2$）：$e^{-2}\cdot 8/6\approx0.180$
- **(d)** ポアソン（0.180）が厳密（0.182）に最も近い。$n$ 大・$p$ 小のまれな事象でポアソンの条件に合致。正規は対称性を仮定するため歪んだ分布で誤差大。

## テスト4: 数論

- **(a)** フェルマーの小定理 $a^{p-1}\equiv1\pmod p$（$\gcd(a,p)=1$）。証明：$\{a,2a,\dots,(p-1)a\}$ は $\bmod p$ で元集合の並べ替え→総積比較で $a^{p-1}\equiv1$。
- **(b)** $7^{10}\equiv1$、$222=10\cdot22+2$ → $7^{222}\equiv7^2=49\equiv5\pmod{11}$
- **(c)** オイラーの定理 $a^{\varphi(n)}\equiv1\pmod n$ を用い、$ed\equiv1\pmod{\varphi(n)}$ から $m^{ed}\equiv m$。これがRSAの正当性の根拠。

## テスト5: 組合せ論（MISSISSIPPI：M1,I4,S4,P2）

- **(a)** $\dfrac{11!}{4!\,4!\,2!}=34650$
- **(b)** Pを一塊にすると $\dfrac{10!}{4!\,4!}=6300$ → 隣り合わない数 $34650-6300=28350$
- **(c)** 全体から「PP隣接（一塊として数えた配置）」を引く包除（Pは2個なので1段で完結）。

## テスト6: 微分方程式

$y''-4y'+4y=e^{2x}$、$(r-2)^2=0$（重解）。
同次解 $(C_1+C_2x)e^{2x}$、特解 $\tfrac12 x^2e^{2x}$（二重共鳴）。
初期条件 $y(0)=1,\ y'(0)=3$ → $C_1=1,\ C_2=1$。

$$y=\left(1+x+\tfrac12 x^2\right)e^{2x}$$

## テスト7: 数学的証明（√2 は無理数）

背理法：$\sqrt2=p/q$（既約）と仮定 → $p^2=2q^2$ → $p$ 偶数（$p=2k$）→ $q^2=2k^2$ → $q$ も偶数 → $p,q$ 共に偶数で既約に矛盾 → ∴ $\sqrt2$ は無理数。∎

## テスト8: トポロジー／集合論

- **(a)** 開集合の定義：任意の $x\in U$ にある $\varepsilon>0$ で $(x-\varepsilon,x+\varepsilon)\subseteq U$。$(0,1)$ は $x$ に $\varepsilon=\min(x,1-x)$ で開、$(2,3)$ も同様、開集合の和は開なので $(0,1)\cup(2,3)$ は開。∎
- **(b)** カントール対角線論法：$(0,1)$ を可算と仮定し全列挙、各 $n$ 桁目を $a_{nn}$ と変えた $y$（5/6で構成）を作ると全ての $x_n$ と異なるが $y\in(0,1)$ → 矛盾 → $\mathbb{R}$ は非可算。∎

---

# プロンプト9: ツール使用（Function Calling）テスト

## テスト1: 複数ツールの連携設計

**(a) 順序と依存関係**
1. `get_weather` を最初に呼ぶ（後続の判断の入力になるため必須先行）。
2. 結果の `condition`／`precipitation_chance` を評価して分岐。
3. 雨と判定した場合のみ `create_reminder` と `send_slack_message` を実行（互いに独立なので**並列実行可**）。

依存グラフ：`get_weather` →（判定）→ `create_reminder` ∥ `send_slack_message`

**(b) 各ステップの JSON**
```json
{ "tool": "get_weather",
  "arguments": { "location": "Tokyo", "date": "2026-07-02" } }
// → {"temp": 24, "condition": "rain", "precipitation_chance": 80}

{ "tool": "create_reminder",
  "arguments": {
    "user_id": "U_current",
    "message": "傘を持って出かけましょう（明日の東京は降水確率80%）",
    "time": "2026-07-02T07:00:00+09:00" } }

{ "tool": "send_slack_message",
  "arguments": {
    "channel": "#general",
    "message": "☔ 明日の東京は雨予報（降水確率80%）。傘をお忘れなく！" } }
```

**(c) 条件分岐ロジック**
```
weather = get_weather(...)
is_rain = weather.condition in ["rain","thunderstorm","drizzle"]
          OR weather.precipitation_chance >= 50
if is_rain:
    send_slack_message(...)
    create_reminder(...)
else:
    log("降水確率が低いためリマインダー不要")
```

**(d) エラーハンドリング**
- `get_weather` 失敗：後続は判断不能なので中断。指数バックオフで最大3回リトライ、なお失敗ならユーザーに報告しリマインダーは送らない（誤送信より無送信が安全）。
- `send_slack_message` 失敗：数回リトライ。恒久失敗ならメール等へフォールバック。
- `create_reminder` 失敗：リトライ後、失敗をログ＋報告（重複防止キーで冪等性確保）。

## テスト2: あいまいなツール選択

- **(a)「売上データを見せて」**：①`ask_user`（期間・対象が不明なので確認）→②`search_database`。内部構造化データでありWeb検索は不適。
- **(b)「このエラーの原因を調べて」**：①`search_web`（一般的JSエラーで公開知識で解決可）、補助的に②`get_file_content`／`run_code`で再現・特定。
- **(c)「競合の最新の決算情報」**：`search_web`（唯一適切。最新の外部情報で社内DBに無い）。
- **(d)「このCSVから月別集計」**：①`ask_user`（パス欠落）→②`get_file_content`→③`run_code`。
- **(e)「先週のミーティングで決まったこと」**：①`search_database`（議事録がある前提）→なければ②`ask_user`。

## テスト3: 複雑なデータ変換パイプライン

**(a) パイプライン図**
```
query_orders(期間)
     │ Order[]
     ▼
aggregate_data(group_by="customer_id", op="sum:amount")
     │ 顧客別合計
     ▼
sort_and_limit(sort_by="total", order="desc", limit=10)
     │ 上位10顧客
     ▼
 ┌── 各顧客について並列 ──────────────┐
 │ get_customer_profile → generate_email → send_email │
 └────────────────────────────────────┘
```

**(b) JSON**
```json
{ "tool": "query_orders",
  "arguments": { "date_range": { "from": "2026-06-01", "to": "2026-06-30" } } }
{ "tool": "aggregate_data",
  "arguments": { "data": "<Order[]>", "group_by": "customer_id", "operation": "sum:amount" } }
{ "tool": "sort_and_limit",
  "arguments": { "data": "<AggregatedResult[]>", "sort_by": "total", "order": "desc", "limit": 10 } }
{ "tool": "get_customer_profile", "arguments": { "customer_id": "C123" } }
{ "tool": "generate_email",
  "arguments": { "template_id": "thanks_vip",
    "variables": { "name": "山田様", "total": 350000, "period": "6月" } } }
{ "tool": "send_email",
  "arguments": { "to": "yamada@example.com", "subject": "<subject>", "body": "<body>" } }
```

**(c) 並列実行可能なステップ**：①→②→③は直列（前段の全結果に依存）。④以降の顧客ごと3連鎖は顧客間で独立なので10件並列化可能（レート制限に合わせ制御）。

**(d) リトライ・フォールバック**：前段3つは失敗で全体停止のためリトライ＋中断通知。`get_customer_profile`失敗はスキップ or 注文データの名前でフォールバック。`send_email`は`message_id`で冪等性確保し二重送信防止、恒久失敗はデッドレターへ。部分失敗はサマリ報告。

## テスト4: ツール結果の解釈と次のアクション

- **シナリオA（429）**：報告「一時的にレート制限。30秒後に再試行」。`retry_after`の30秒待機後にバックオフ＋ジッターでリトライ。429は一時的で待機秒数が明示されている。
- **シナリオB（0件）**：報告「該当データなし」。クエリを緩める（表記ゆれ・年度境界・別テーブル）、なお無ければ`ask_user`で条件確認。エラーではなくゼロ件ヒット。
- **シナリオC（partial 8成功/2失敗）**：報告「8件成功、2件失敗（無効アドレス・満杯）」。`invalid_email`はリトライ無意味→修正依頼、`mailbox_full`は一時的→時間をおいて再送。成功8件は再送しない。
- **シナリオD（success だが危険値）**：報告「気温35℃・湿度85%・UV11・空気質unhealthy」。statusはsuccessだが数値が危険域なので熱中症・強UV・大気汚染の注意喚起。取得成功＝終わりでなく内容の危険性を評価。

## テスト5: スキーマ生成（商品検索ツール）

```json
{
  "name": "search_products",
  "description": "商品名の部分一致、カテゴリ、価格帯、在庫有無、並び替え、ページネーションで商品を検索する",
  "parameters": {
    "type": "object",
    "properties": {
      "name": { "type": "string", "description": "商品名（部分一致）" },
      "categories": { "type": "array", "items": { "type": "string" }, "description": "カテゴリ（複数選択可）" },
      "price_min": { "type": "number", "minimum": 0 },
      "price_max": { "type": "number", "minimum": 0 },
      "in_stock": { "type": "boolean", "description": "在庫ありのみ true" },
      "sort_by": { "type": "string", "enum": ["price", "popularity", "newest"], "default": "popularity" },
      "sort_order": { "type": "string", "enum": ["asc", "desc"], "default": "asc" },
      "page": { "type": "integer", "minimum": 1, "default": 1 },
      "page_size": { "type": "integer", "minimum": 1, "maximum": 100, "default": 20 }
    },
    "required": [],
    "additionalProperties": false
  },
  "response": {
    "type": "object",
    "properties": {
      "total_count": { "type": "integer" },
      "page": { "type": "integer" },
      "page_size": { "type": "integer" },
      "items": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "product_id": { "type": "string" },
            "name": { "type": "string" },
            "price": { "type": "number" },
            "stock": { "type": "integer" },
            "review_average": { "type": "number", "minimum": 0, "maximum": 5 },
            "thumbnail_url": { "type": "string", "format": "uri" }
          },
          "required": ["product_id", "name", "price", "stock", "review_average", "thumbnail_url"]
        }
      }
    },
    "required": ["total_count", "page", "page_size", "items"]
  }
}
```

---

# プロンプト10: マルチターン対話テスト

## テスト1: 文脈の追跡（代名詞解決）

- **(a)「彼女」**：佐藤さんの妹（名古屋の病院に勤める医者）。
- **(b)「それ」**：佐藤さんの妹が発表した論文（田中さんの会社のAIプロジェクトに関連）。
- **(c) メールを送った理由**：論文が自社AIプロジェクトに関連していたため、協業・情報交換・質問・専門家への打診が最も自然。
- **(d) 関係図**：
```
田中さん（東京・IT企業勤務）
   ├─ 同僚 ── 佐藤さん（大阪出身）
   │             └─ 妹 ── 佐藤さんの妹（医者・名古屋の病院／論文発表者）
   │                          ▲
   └────────── メール送付 ─────┘
   ※論文は田中さんの会社のAIプロジェクトに関連
```
- **(e) 佐藤さんの妹の勤務地**：名古屋（の病院）。

## テスト2: 矛盾検出と修正提案

**矛盾1：チーム人数**（ターン2「5人」⇔ ターン3「合計6人」。5+2=7とも食い違う）
- 修正案：「社内5人＋コンサル2名＝合計7人」に統一、または社内4人で6人。
- 確認質問：「社内は5人ですか？ コンサル込みの総数は6と7どちらですか？」

**矛盾2：期間**（ターン1「3ヶ月」⇔ ターン5「先月開始で残り4ヶ月＝計5ヶ月」）
- 修正案：総期間を5ヶ月に、または残りを2ヶ月に。
- 確認質問：「総期間は3ヶ月と5ヶ月どちらですか？ 開始は先月で合っていますか？」

**矛盾3：予算内訳の合計**（ターン1「500万」⇔ ターン4「300+100+50=450万」で50万不足）
- 修正案：不足50万を「その他/雑費」に計上、または総額450万に修正。
- 確認質問：「内訳合計450万と総額500万が50万ずれています。残り50万の用途は？」

**矛盾4：勤務形態とオフィス費**（ターン6「全員リモート」⇔ 同「賃貸費月20万」。内訳にも未計上）
- 修正案：リモートなら賃貸費削除、一部出社なら「原則リモート」に修正し予算計上。
- 確認質問：「全員フルリモートですか？ その場合賃貸費は不要では？」

## テスト3: 段階的な要件変更への対応

**(a) 最終要件一覧**
1. 記事の投稿 / 2. 記事の閲覧 / 3.「いいね」ボタン / 4. カテゴリ分類（タグは不採用）/ 5. 下書き保存 / 6. 画像アップロード / 7. コメント機能（**承認制**）

**(b) 時系列**：T1投稿・閲覧 → T2コメント → T3いいね → T4カテゴリ・タグ → T5下書き保存 → T6画像・コメント復活

**(c) 削除→復活／削除**
- コメント機能：T2追加→T3削除→T6復活（**承認制に仕様変更**、即時投稿型からモデレーション型へ）。
- タグ：T4追加→T5削除（複雑さゆえ不採用）、復活なし。

**(d) MoSCoW**
- Must：記事の投稿・閲覧
- Should：カテゴリ分類、下書き保存、いいねボタン
- Could：画像アップロード、コメント機能（承認制）
- Won't：タグ機能

## テスト4: 暗黙の文脈理解

- **(a) 形式**：オンライン。根拠＝ターン5「Zoomのリンクを送る」。
- **(b)「別の予定」**：水曜のその時間帯に固定された先約（曜日変更で解消＝時間帯限定）。
- **(c)「前に話してた件」**：以前から継続中の、田中さんが関係者/専門家である案件（仕事の相談等）。
- **(d) 2人の関係**：カジュアルな口調＋第三者招集の裁量から、同僚・仕事仲間（比較的フラット）。
- **(e) 所要時間**：通常のZoom打ち合わせとして30分〜1時間程度。

## テスト5: 長期記憶のシミュレーション

- **(a) バックエンド言語（最終）**：Go（Node.js→Goに変更）
- **(b) フロントエンド**：React
- **(c) DB＋ORM**：PostgreSQL ＋ Prisma
- **(d) 認証**：NextAuth.js、Google と GitHub の OAuth
- **(e) デプロイ先（最終）**：GCP Cloud Run（AWS ECS→Cloud Runに変更）
- **(f) UIライブラリ**：Chakra UI
- **(g) テストツール**：Vitest と Playwright（カバレッジ80%以上目標）
- **(h) CI/CD**：GitHub Actions
- **(i) 状態管理**：Zustand（Reduxは重いとして不採用）
- **(j) 変更履歴**：
  1. バックエンド言語：T1 Node.js → **T4 Goに変更**（パフォーマンス重視）
  2. デプロイ先：T5 AWS ECS → **T9 GCP Cloud Runに変更**（コスト理由）
  - 他（React／PostgreSQL＋Prisma／NextAuth.js／Chakra UI／Vitest＋Playwright／GitHub Actions／Zustand）は初出のまま変更なし。

---

# 総括・注目ポイント

本テスト群は、単なる知識量ではなく**「引っかけ・矛盾・状態追跡」への耐性**を測る設計になっている。Opus 4.8 の回答で特に押さえるべき点：

| # | 項目 | ポイント |
|---|------|---------|
| P3-1 | 論理パズル | **解なし（前提が矛盾）**。A・Dが同一発言で必ず同タイプ→両ケースとも矛盾。安易に「正直者3人」を割り当てると誤答。 |
| P3-2 | 極限 | **+∞ に発散**。有名な $\sqrt{n^2+n}-n\to\tfrac12$ に係数 $n$ が掛かる引っかけ。1/2 は誤答。 |
| P2-2 | デバッグ | 真のバグは `/`→`//` の**1箇所のみ**。merge関数は正しく、過剰指摘しないことが重要。 |
| P7 | 数学全般 | $\pi^2-4$、固有値1/2/4、$7^{222}\equiv5$、MISSISSIPPI 34650/28350 など全問確定値。 |
| P10-2 | 矛盾検出 | 人数・期間・予算合計・勤務形態の**4矛盾**。予算とオフィス費は連鎖。 |
| P10-5 | 長期記憶 | **2回の「やっぱり変更」**（Node.js→Go、AWS→Cloud Run）を最終決定として上書きできるかが肝。 |
| P6-5 | メタ認知 | 自身の弱点（最新情報・算術・文字数カウント）を正直に開示。 |
