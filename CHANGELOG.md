# CHANGELOG

## [0.7.2] - 2026-12-12

### 追加

- 新規デザイン追加ガイド（guides/adding-a-design.md）: AI が作業し、人が節目で判断する前提の追加手順の正本。新規作成と既存デザインの取り込みの2ルート、層0 の決定を人の確認点とする進め方、検査と登録の手順、status の昇格基準、AI への依頼の型とチェックリストを収めた（Issue #36）。
- DESIGN.md テンプレート（guides/DESIGN-template.md）: フロントマターのトークン雛形、宣言表の行、節構成の土台。
- AGENTS.md と README.md、Pages トップの文書一覧からガイドへの導線を足した。

## [0.7.1] - 2026-12-12

Issue #35（サンプルを見られるページのアップデート）への対応。デザイン定義の変更はなく、サンプルと入口ページの整備のみ（patch）。

- GitHub Pages のトップ（index.html）を刷新: 特定デザインに寄せない白黒ミニマルな体裁にし、デザイン一覧（説明、status、カラーリスト）、サンプル種別への導線、図解と文書へのリンクを置いた。name-only の3デザインは台帳として明記
- editorial にスライドサンプル（designs/editorial/slides.html）を新設: 16:9 のスライドを Web で見られる形にし、non-html.md「スライド」節（表紙の作法、ヘッダー帯へのキッカー統合、開始位置の固定、朱は1スライド1か所）の実例にした
- 共通題材ミニサンプルを新設: 同じダミー調査（生成AIツールの社内利用アンケート）を意味内容をそろえて editorial（sample-mini.html、シングル型）と command-core（sample-mini.html）で組み、比較ページ（compare.html）で並べて見られるようにした
- command-core のスライドサンプルは、スライド規則が未定のため作らず、トップでその旨を明示した（デザインの詳細が固まった後に追加する）

## [0.7.0] - 2026-12-11

Issue #24（未定義部品の backlog）の3件をまとめて部品化した。いずれも editorial のみが対象で、command-core には広げない。

- 引用（blockquote）を新設: 左に ink の 2px 罫、出典は末尾に footer／cite（note サイズ・補助色）。DESIGN.md の Components に「要約や自分の言葉は引用にしない」を明記
- コードの組を新設: pre はティッカーと同じ ticker／ticker-on の対で組み、行内 code は hairline 地。等幅フォントは OS 標準の monospace スタックとし、Typography に例外規則を明記。コピーボタン（button.copy）は .codeblock で pre と組にして右上に置く形に定義し、印刷時は出さないようにした
- アコーディオン（.accordion）を新設: details を hairline の罫で束ね、summary は太字の見出し、開閉の印（＋／−）を色以外の手がかりとして併記
- DESIGN.md の宣言表に「本文部品（引用・コード・アコーディオン）定義あり」を追加（宣言表の変更のため minor）
- sample.html に第4章「本文部品」を追加し、3部品の実例（コピーボタンの動作つき）を掲載

## [0.6.0] - 2026-12-09

勉強会用資料（スライド8枚）の試作と利用者の赤入れで確定した、スライド組版の型を取り込んだ。

- designs/editorial/non-html.md に「スライド」節を新設: 上アンカーの固定構造（ヘッダー帯 → タイトル → 補足文 → オブジェクト範囲）、キッカー（節番号＋英語ラベル）のヘッダー帯への統合、キッカーとタイトルの開始位置の全スライド統一、上下中央寄せの禁止と余白は下だけ、上部の圧縮（オブジェクト範囲の開始は画面の約25〜35%）、左右マージン約8%のグリッド、タイプスケール3段階、朱は1スライドに1か所（キッカーの節番号）、罫線は墨色のヘアライン、写真は角丸なしで分割画面か全面ブリード、表紙は抽象アート背景＋白抜きタイトル
- designs/editorial/DESIGN.md の宣言表に「スライド組版（定義あり）」を追加

## [0.5.1] - 2026-11-27

- 両デザインの body に overflow-wrap: anywhere と word-break: normal を追加した。長い URL や英単語がレイアウト（特に表のセルやパネル）を突き抜けるのを防ぐ。ICS MEDIA「文章の折り返し指定のCSS最新版」（https://ics.media/entry/240411/ ）の推奨セットに倣ったもので、editorial には v0.4.1 で入れた line-break: strict と合わせて3点がそろった。DESIGN.md の Typography にも明記

## [0.5.0] - 2026-11-26

2件目のデザインとして、MAGIコア（command-core）を既存デザインの取り込みで登録した（Issue #29、本人の決定）。

- designs/command-core/ を新設: 運用中の Muse ダッシュボード（MUSE CORE）の実物から色・書体・部品を抽出して DESIGN.md 化。状態色（ok / warn / info / error）を意味グループ（層2）として定義し、ドック、パネル、ステータス行、チップ、KPI、合議パネルを部品化。tokens.css、command-core.css、sample.html、notes.md、non-html.md を同梱
- status は draft: 図解部品と「面色と対の文字色」は実物に無いため「未定」として宣言表に残した
- 公式 lint（@google/design.md）でエラー0・警告0、repo 検査と適合チェック（sample）を通過
- scripts/check-output.py の不具合を修正: デザインの CSS ファイル名を editorial.css 決め打ちにしていたため、他デザインで動かなかった。デザイン dir 内の CSS を読む形に変更
- Pages トップに command-core の sample へのリンクを追加

## [0.4.2] - 2026-11-26

- 「定義の範囲と自律判断」に、細部への姿勢を追記: デザインは細部に宿る。「遊び」は手を抜く幅ではなく意図を汲んで判断する幅であり、自律判断で組む部分こそ、余白のリズム、罫線の使い分け、文字の階層、行長といった細部まで、定義済み部分と同じ水準に拘る（INDEX、quality.md の Finish、スニペット、入口スキルへ反映）

## [0.4.1] - 2026-11-26

v0.4.0 の再試運転（Antigravity CLI、EmDash 題材）で得たフィードバックへの対応。再試運転自体は合格だった（2項比較を選定、4点セット報告、check-output 適合）。

- 原則「定義の範囲と自律判断」を INDEX に新設し、スニペットと AGENTS.md に反映: ライブラリが定義するのは共通事項までで、定義されていない部分はデザインの意図を汲んで自律的に判断してよい（「遊び」の幅）。「定義されていない」は表現を諦める理由にならない。定義済みのものの上書き禁止、自律判断の報告、使い回せる構造は不足として報告、という境界も明記
- editorial.css の不整合を修正: .callout が .dg の外で使えなかった問題（単独でも当たるよう基本形を分離。2項比較の差分が対象）、DESIGN.md にある line-break: strict が body に無かった問題、.cols の子要素に min-width: 0 が無かった問題
- 未定義部品（引用、アコーディオン、コード／コピーボタン）は backlog Issue に登録し、需要が出た時点で部品化する

## [0.4.0] - 2026-11-26

Issue #12 の候補 (b) と、外部評価で挙がった「発明の検出を機械化する」への対応。

- 図解パターン「2項比較」（compare/two-way-contrast）を新設し example 化した。12見出しの定義、EmDash 題材の実例分解つき。diagrams/index.md の比較・対照に問い行を追加し、必須役割（対象、観点、差分）を明記
- editorial の DESIGN.md 図解部品表に 2項比較の割り当てを追加（観点を行、対象を列にした .data-table、差分は直下に .callout で1文）。sample.html に実例を追加
- 適合チェック scripts/check-output.py を追加: 生成 HTML から、トークン外の色とデザイン CSS に無いクラスを「発明の候補」として列挙する。旧試運転の成果物では発明クラス17件を検出、正本の sample では0件を確認

## [0.3.2] - 2026-11-26

外部評価（3モデルによるレビュー）で一致した指摘への対応。文面のみの変更。

- name-only の扱いを明記: 選んでよいのはデザイン ready、図解 defined / example のみ。name-only は台帳（需要の記録）であり、近いもので代用せず不足として報告する（INDEX、diagrams/index.md の選択の原則、diagrams/README.md 手順5の出口、snippets/reference.md）
- 適用報告を4点セットに拡張: デザイン slug＋図解 slug＋レイアウト型＋版（v0.3.0 で入れたレイアウト型を報告でも検出できるように）
- status の対照を INDEX に追加（デザインと図解で語彙が違うため）
- ページ固有追加と不足部品の判定基準を AGENTS.md に明記（使い回せる意味的構造はページ固有にせず不足として報告）
- Issue #12 の候補 (a) を本版で適用。(b)（比較系の example 化）は次版で扱う

## [0.3.1] - 2026-11-25

- Pages トップ（index.html）に固定表示していた版番号が v0.1.0 のまま残っていた問題を修正。版番号の固定表示をやめ、Releases と INDEX への参照に変えた（今後ずれない形にした）

## [0.3.0] - 2026-11-25

v0.2.0 での再試運転で見つかった「ページ幅の考え方の欠落」への対応。

- DESIGN.md の Layout に「ページ幅の型」を追加: ワイド型（max-width 1180px、目次サイドバー 210px＋本文のグリッド、長文・調査資料向け）とシングル型（max-width 880px 単一カラム、短文・単票向け）の2型を併記。選び方、帯の幅、図・表が使える幅も明記
- editorial.css にワイド型の部品（page-wide、cols、toc-side、860px 以下での単一カラム化、印刷時の扱い）を追加
- sample.html をワイド型で組み直して実例にした
- Issue #15 として登録し、本版で対応

## [0.2.0] - 2026-11-25

試運転（Antigravity CLI、EmDash 資料ページ）で見つかった仕組みの穴を受けたブラッシュアップ。

- editorial.css に図解部品の完成形を追加: 状態タイトル（本文サイズ・太字）、補足の寸法、並置比較（dg-compare／dg-row／dg-cond）、段の下の注釈（annotation）、キーカラー太枠（keyed）／ink 太枠（heavy）、図の見出し（dg-title）
- editorial.css にデータ表（data-table）を正式部品として追加
- sample.html に並置比較とデータ表の実例を追加
- DESIGN.md の図解部品表に「寸法の目安」の列と注目（太枠）の行、データ表の寸法を追加
- 様式ファイルの扱いを明記（AGENTS.md、snippets/reference.md）: デザインの CSS は改変しない、追加は別ブロック、部品が無い場合は発明せず不足として報告する
- 改善バックログを Issue 化（#10 本対応、#11 本対応、#12 図解選択の偏りは検討として分離）

## [0.1.1] - 2026-11-25

- quality.md を追加: 全デザイン共通の生成ルールと検査（第1層 Floor／Reflex／Finish、第2層 検査）。動きは既定でAIの裁量とし、厳密な定義はデザイン側の層2にだけ書く方針を明記
- INDEX の最小読み込みセットに quality.md を追加し、版を v0.1.1 に更新
- snippets/reference.md に quality.md への準拠を追加
- AGENTS.md に品質の節を追加

## [0.1.0] - 2026-11-24

初回リリース。

- 骨格: README、INDEX（版の記載、名前解決表、最小読み込みセット）、AGENTS.md、snippets/reference.md、scripts（gen-tokens / check）
- デザイン: エディトリアル（editorial）を移行。DESIGN.md（トークン正本＋宣言表）、生成 tokens.css、editorial.css、sample.html、notes.md、non-html.md
- 図解: diagrams/README（考え方と手順）、vocabulary、index（問いの索引）、_template（12見出し）、第1号パターン「状態遷移」（実例の分解を内包）
- GitHub Pages のトップ index.html
