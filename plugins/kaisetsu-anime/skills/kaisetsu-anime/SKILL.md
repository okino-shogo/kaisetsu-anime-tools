---
name: "kaisetsu-anime"
description: "教材・カリキュラム・資料・Webページなどから、テロップ付きの解説アニメーション（ブラウザで再生する動画）を作るときに使う。「この内容の解説動画作って」「こういう解説してる動画作って」など。"
---

# 解説アニメーションを作る

資料を読んで、初心者にもわかる解説アニメーション（1本のHTML）を作る。画面は16:9の方眼ノート風で、場面ごとに図や表やコードが少しずつ出てきて、下にテロップが出る。再生・一時停止、チャプター、台本全文、効果音のON/OFF付き。読み上げ音声は、拡張機能「カリキュラム解説アニメ（Gemini 読み上げ）」が入っていれば付けられる。

## 進め方

1. **材料を読む**。渡されたページ・ファイル・URLを全部読む。出てくる例・コード・コマンド・用語は、できるだけそのまま使う。読めなかった部分を想像で補ったときは、最後にそう伝える。
2. **わからないときだけ聞く**。範囲（どこからどこまで）、長さ（指定がなければ5分前後）、見る人（指定がなければ非エンジニアの初心者）。聞くのは1回にまとめる。
3. **場面と台本を考える**。
   - 1場面で1つのことだけ説明する。場面ごとにテロップを3〜8文。
   - 最初に「今日やること」、最後に「まとめ」の場面を入れる。
   - 抽象的な話は、身近なたとえ（Excel、ゲームのセーブ、設計図と実物など）と、実物に近い絵（表、コード、ターミナル、画面の見本、線の図）で見せる。
   - 「なぜそれが必要か」がわかる場面（困ること → 解決）を1つは入れる。
4. **テンプレートを埋める**。
   - 拡張機能のツール `get_animation_template` が使えるなら、それを `include_example: true` で呼んで、返ってくるテンプレート・説明・完成例を使う（部品が多い）。
   - 使えなければ、下の「テンプレート」を使う。
5. **確かめる**。ブラウザやPlaywrightが使える環境なら、各場面の最後のステップを表示してスクリーンショットを撮り、はみ出し・重なり・文字切れを直す。
6. **音声を入れる（拡張機能があるときだけ）**。`save_animation` で保存 → `add_voice_to_animation`（「続きがあります」と返ったら同じ引数で呼び直す）→ `open_in_browser`。APIキーはチャットで聞いたり受け取ったりしない。拡張機能がなければ、音声なしで仕上げて「音声は拡張機能を入れると付けられる」と一言伝える。
7. **渡す**。claude.ai ならアーティファクトとして公開する。ファイルで渡すときは .html のまま。

## テロップの書き方

- 1ステップ1〜2文、70字くらいまで。耳で聞いてもわかる長さ。
- 本人が普段しゃべる自然な口調で書く。広告コピーみたいな決め台詞は使わない。
- 英語を直訳したような言い回し（「〜という状態」「発生する」「1つ目：」のような見出し）は使わない。
- 専門用語は、出てきた場面で一言説明するか、たとえを付ける。

## 場面の作り方（テンプレートのルール）

- 画面は 1280×720。中身は `<section class="scene" id="sN"><div class="vis">…</div></section>` に置く。使える広さはだいたい 1160×470。
- `vis` は横並び。縦は `vis col`。間隔は `g10 g16 g20 g24 g28 g36`。重ねて入れかえるときは親に `stack`。
- 出るタイミング：`class="a"` と `data-at="ステップ番号"`（0から）。消すとき `data-off="番号"`。出かた `a pop` / `a l` / `a r`、遅らせるとき `style="--d:.3s"`。
- SVGの線を描く：`<path class="dr" pathLength="1" data-at="1" …>`
- そのステップの間だけ強調：`#s3[data-step="2"] .x{background:var(--hl)}` を `{{EXTRA_CSS}}` に書く。
- 色の変数：`--ink` `--hl`（黄色マーカー）`--green` `--red` `--blue` `--card` と `--greenbg` `--redbg` `--bluebg`。
- 部品：`title`（中に`<span>`）、`kicker`、`tile`（`<b>`＋`<small>`）、`chip`（`chip sm`）、`note`、`warn`、`out`、`tbl`（`tbl small`）、`tname`、`term`（`g` `y` `cm`）、`code2`（行は`<span class="ln2">`、色 `k` `s` `v` `c` `o`）、`box`（`box cloud`）＋`box-h`＋`dots`、`vbox`＋`lab`＋`in`＋`ty`、`cells`＋`cell`、`ops`、`flab`、`sumh`、`sum`＋`tag`、`next`。足りない見た目は `{{EXTRA_CSS}}` に書き足す。
- `{{SC}}` は `const SC = [ {chap:'章の名前', caps:['テロップ', …]}, … ];`。並びは場面（s0, s1, …）と同じ。`caps` の何番目かがステップ番号。

## 読み上げ台本（`{{VOICE_SCRIPT}}`）

全テロップと同じ数・同じ順番の文字列のJSON配列。音声を入れないときも、あとから入れられるように作っておく。

- 英単語・略語はカタカナに（GitHub→ギットハブ、CRUD→クラッド、URL→ユーアールエル）。
- 記号・コードは読み方に（`$event->title`→イベント、アロー、タイトル　`===`→イコール3つ　`()`は読まない）。
- 読み間違えやすい漢字はひらがなにしてよい。話し方の指示は書かない（読まれてしまう）。

## 効果音（`{{SFX_CUES}}`）

1本で3〜4か所まで。多いとうるさい。入れるのは、問題に気づく瞬間（`poof` `buzz`）、話が大きく切り替わるところ（`save` `whoosh`）、流れのゴール（`success`）だけ。書き方：`{ '場面番号,ステップ番号': [['音の名前', 秒]] }`。いらなければ `{}`。ほかの音：`ding` `up` `down` `click` `back` `scan` `tick2` `rise` `lock` `jingle` `pop`。

## テンプレート

`{{TITLE}}`（2か所）`{{KICKER}}` `{{EXTRA_CSS}}` `{{SCENES}}` `{{VOICE_SCRIPT}}` `{{SC}}` `{{SFX_CUES}}` を埋める。

```html
<title>{{TITLE}}</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600&family=Noto+Sans+JP:wght@400;700&family=Zen+Maru+Gothic:wght@500;700&display=swap">
<style>
/* Layout: 16:9 の方眼ノート風ステージ（固定の見た目）＋ その下にプレイヤー操作とチャプター */
:root{
  --bg:#eef0ea; --fg:#1c2836; --muted:#5b6672; --panel:#ffffff; --line:#d5d9cf;
  --accent:#2c62b8; --accent-fg:#ffffff;
  --f-disp:"Zen Maru Gothic","Hiragino Maru Gothic ProN","Noto Sans JP",sans-serif;
  --f-body:"Noto Sans JP","Hiragino Sans","Yu Gothic",sans-serif;
  --f-mono:"JetBrains Mono","Noto Sans JP",ui-monospace,monospace;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){--bg:#151a20;--fg:#e6e9ee;--muted:#9aa5b1;--panel:#1e252d;--line:#2e3740;--accent:#7aa5ee;--accent-fg:#0f1620;color-scheme:dark}
}
:root[data-theme="dark"]{--bg:#151a20;--fg:#e6e9ee;--muted:#9aa5b1;--panel:#1e252d;--line:#2e3740;--accent:#7aa5ee;--accent-fg:#0f1620;color-scheme:dark}
body{background:var(--bg);color:var(--fg);font-family:var(--f-body);padding:0 16px;padding-block:24px 48px}
.page{max-width:1100px;margin:0 auto;display:flex;flex-direction:column;gap:16px}
.page-head{display:flex;flex-direction:column;gap:4px}
.page-head .kick{font-size:13px;letter-spacing:.06em;color:var(--muted)}
.page-head h1{font-family:var(--f-disp);font-weight:700;font-size:clamp(22px,3.4vw,32px);margin:0;text-wrap:balance}
.stage-wrap{position:relative;width:100%;max-width:100%;aspect-ratio:16/9;overflow:hidden;border-radius:10px;background:#f6f7f2;box-shadow:0 1px 0 var(--line),0 8px 30px rgba(20,30,40,.12);cursor:pointer}
.stage-wrap:fullscreen{aspect-ratio:auto;border-radius:0;background:#10151b}
.controls{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.cbtn{appearance:none;border:1px solid var(--line);background:var(--panel);color:var(--fg);font:700 14px var(--f-body);height:40px;min-width:40px;padding:0 12px;border-radius:8px;cursor:pointer;display:inline-flex;align-items:center;justify-content:center;gap:6px}
.cbtn.main{background:var(--accent);color:var(--accent-fg);border-color:var(--accent);min-width:96px}
.cbtn:focus-visible,.chapter:focus-visible,.bar:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
.bar{flex:1 1 240px;min-width:0;height:40px;position:relative;cursor:pointer;display:flex;align-items:center}
.bar .track{position:absolute;left:0;right:0;height:8px;border-radius:4px;background:var(--line);overflow:hidden}
.bar .fill{position:absolute;left:0;top:0;bottom:0;background:var(--accent);width:0}
.bar .tick{position:absolute;top:50%;width:2px;height:14px;margin-top:-7px;background:var(--bg);opacity:.9}
.time{font:600 13px var(--f-mono);font-variant-numeric:tabular-nums;color:var(--muted);min-width:96px;text-align:right}
.mirror{display:none;background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:12px 14px;font-weight:700;line-height:1.6;min-height:3.2em}
@media (max-width:720px){.mirror{display:block}}
.chapters{display:flex;flex-wrap:wrap;gap:8px}
.chapter{appearance:none;border:1px solid var(--line);background:var(--panel);color:var(--fg);font:500 13px var(--f-body);padding:8px 12px;border-radius:999px;cursor:pointer;display:inline-flex;gap:6px;align-items:center}
.chapter .ct{font:600 12px var(--f-mono);color:var(--muted);font-variant-numeric:tabular-nums}
.chapter.cur{background:var(--fg);color:var(--bg);border-color:var(--fg)}
.chapter.cur .ct{color:inherit;opacity:.75}
details.script{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:12px 16px}
details.script summary{cursor:pointer;font-weight:700}
details.script ol{margin:12px 0 0;padding-left:1.4em;line-height:1.8;max-width:65ch}
details.script h3{font-family:var(--f-disp);font-size:15px;margin:16px 0 4px}
details.script li{cursor:pointer}
details.script li.cur{background:color-mix(in srgb,var(--accent) 18%,transparent);border-radius:4px}
.hint{font-size:12px;color:var(--muted)}
.stage{
  --ink:#1c2836; --paper:#f6f7f2; --grid:#e1e5da; --hl:#ffe45c; --green:#2f8a57; --greenbg:#dcf0e3;
  --red:#cf4636; --redbg:#fbe0dc; --blue:#2c62b8; --bluebg:#dfe8f8; --muted:#5d6b78; --card:#ffffff; --bp:#1f4a86;
  position:absolute;left:0;top:0;width:1280px;height:720px;transform-origin:0 0;
  background-color:var(--paper);
  background-image:linear-gradient(var(--grid) 1px,transparent 1px),linear-gradient(90deg,var(--grid) 1px,transparent 1px);
  background-size:32px 32px;color:var(--ink);font-family:var(--f-body);overflow:hidden
}
.chap{position:absolute;left:48px;top:34px;font:700 22px var(--f-disp);background:var(--ink);color:var(--paper);padding:6px 16px;border-radius:4px;z-index:3}
.pno{position:absolute;right:48px;top:40px;font:600 16px var(--f-mono);color:var(--muted);z-index:3}
.paused{position:absolute;right:48px;top:74px;z-index:4;font:700 16px var(--f-body);background:var(--ink);color:var(--paper);padding:4px 12px;border-radius:4px}
.paused[hidden]{display:none!important}
.cap{position:absolute;left:0;right:0;bottom:0;height:132px;display:flex;align-items:center;justify-content:center;padding:0 90px;background:rgba(255,255,255,.94);border-top:3px solid var(--ink);font:700 32px/1.45 var(--f-body);text-align:center;text-wrap:balance;word-break:auto-phrase;z-index:3}
.cap span{transition:opacity .25s}
.cap.swap span{opacity:0}
.playover{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;z-index:5;background:rgba(246,247,242,.2)}
.playover[hidden]{display:none!important}
.playover div{width:132px;height:132px;border-radius:50%;background:var(--ink);display:flex;align-items:center;justify-content:center;box-shadow:0 10px 30px rgba(0,0,0,.25)}
.playover svg{width:56px;height:56px;margin-left:10px;fill:var(--paper)}
.scene{position:absolute;inset:0;opacity:0;visibility:hidden;transition:opacity .45s,visibility 0s .45s}
.scene.active{opacity:1;visibility:visible;transition:opacity .45s}
.vis{position:absolute;left:60px;right:60px;top:96px;bottom:150px;display:flex;align-items:center;justify-content:center;gap:40px}
.col{display:flex;flex-direction:column}
.row{display:flex;align-items:center}
.center{align-items:center;text-align:center}
.g10{gap:10px}.g16{gap:16px}.g20{gap:20px}.g24{gap:24px}.g28{gap:28px}.g36{gap:36px}
.stack{display:grid}.stack>*{grid-area:1/1}
.a{opacity:0;transform:translateY(18px);transition:opacity .5s ease var(--d,0s),transform .6s cubic-bezier(.2,.8,.2,1) var(--d,0s)}
.a.pop{transform:scale(.85)}
.a.l{transform:translateX(-36px)}
.a.r{transform:translateX(36px)}
svg .a{transform-box:fill-box;transform-origin:center}
.a.on{opacity:1;transform:none}
.dr{stroke-dasharray:1;stroke-dashoffset:1;transition:stroke-dashoffset 1.2s ease var(--d,0s)}
.dr.on{stroke-dashoffset:0}
.kicker{font:500 22px var(--f-disp);color:var(--muted);letter-spacing:.04em}
.title{font:700 92px/1 var(--f-disp);margin:10px 0 0}
.title span{display:block;font-size:44px;margin-top:14px}
.tile{width:230px;height:170px;background:var(--card);border:2.5px solid var(--ink);border-radius:14px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;box-shadow:5px 5px 0 var(--ink)}
.tile b{font:700 26px var(--f-disp)}
.tile small{font:600 16px var(--f-mono);color:var(--muted)}
.tile svg{width:58px;height:58px}
.chip{display:inline-flex;align-items:center;gap:8px;font:700 22px var(--f-body);background:var(--hl);padding:8px 18px;border-radius:6px;border:2px solid var(--ink)}
.chip.sm{font-size:17px;padding:5px 12px;background:var(--card)}
.ico{fill:var(--card);stroke:var(--ink);stroke-width:3;stroke-linejoin:round}
.tbl{border-collapse:collapse;background:var(--card);font-size:20px;border:2.5px solid var(--ink)}
.tbl th,.tbl td{border:1.5px solid #9aa29a;padding:9px 16px;text-align:left;white-space:nowrap;transition:background .35s,color .35s}
.tbl th{background:#e8ebe3;font:600 18px var(--f-mono)}
.tbl th small{display:block;font:700 13px var(--f-body);color:var(--muted)}
.tbl td.n{font-family:var(--f-mono);color:var(--muted);text-align:right}
.tbl.small{font-size:17px}.tbl.small th{font-size:15px;padding:7px 12px}.tbl.small td{padding:7px 12px}
.tname{font:700 20px var(--f-mono);margin-bottom:8px}
.note{font:700 24px var(--f-disp);color:var(--ink);background:var(--hl);padding:4px 14px;border-radius:4px;justify-self:start}
.term{background:var(--ink);color:#e6edf5;border-radius:10px;padding:16px 20px;font:400 19px/1.6 var(--f-mono);box-shadow:5px 5px 0 #8a949e}
.term .g{color:#8be0a4}.term .y{color:#ffd86b}.term .cm{color:#93a3b5}
.term.wide{width:960px}
.box{width:360px;min-height:270px;background:var(--card);border:2.5px solid var(--ink);border-radius:16px;padding:18px 20px;box-shadow:5px 5px 0 var(--ink);display:flex;flex-direction:column;gap:18px}
.box.cloud{background:var(--bluebg)}
.box-h{font:700 28px var(--f-disp)}
.box-h small{display:block;font:700 16px var(--f-body);color:var(--muted)}
.dots{display:flex;align-items:center;gap:0;position:relative;height:40px}
.dots::before{content:"";position:absolute;left:10px;right:10px;top:50%;height:4px;margin-top:-2px;background:var(--ink)}
.dots i{position:relative;width:28px;height:28px;border-radius:50%;background:var(--ink);border:3px solid var(--ink);margin-right:44px}
.box.cloud .dots i{background:var(--blue)}
.sumh{font:700 40px var(--f-disp);margin:0 0 4px}
.sum{display:grid;grid-template-columns:200px 1fr;align-items:center;gap:20px;background:var(--card);border:2.5px solid var(--ink);border-radius:12px;padding:12px 20px}
.sum .tag{font:700 22px var(--f-disp);background:var(--hl);padding:4px 12px;border-radius:4px;justify-self:start}
.sum p{margin:0;font-size:22px;font-weight:700;line-height:1.5}
.next{font:700 22px var(--f-body);color:var(--paper);background:var(--ink);border-radius:12px;padding:14px 20px;line-height:1.5}
@media (prefers-reduced-motion: reduce){
  .a,.dr,.scene,.ct{transition-duration:.01s!important;transition-delay:0s!important}
}
.code2{background:var(--ink);color:#eaf1ff;border-radius:10px;padding:14px 22px;font:400 19px/1.7 var(--f-mono);box-shadow:5px 5px 0 #8a949e;white-space:pre}
.code2 .k{color:#8fb8ff}.code2 .s{color:#b9e48f}.code2 .v{color:#ffcf70}.code2 .c{color:#93a3b5}.code2 .o{color:#ffd86b}
.code2 .ln2{display:block}
.vbox{display:flex;flex-direction:column;align-items:center;gap:6px}
.vbox .lab{font:600 22px var(--f-mono);color:var(--blue)}
.vbox .in{min-width:210px;height:84px;padding:0 18px;border:3px solid var(--ink);border-top-width:0;border-radius:0 0 12px 12px;background:var(--card);display:flex;align-items:center;justify-content:center;font:700 26px var(--f-body);box-shadow:inset 0 -8px 0 #e8ebe3}
.vbox .ty{font:700 15px var(--f-mono);color:var(--muted)}
.cells{display:flex}
.cell{width:170px;border:3px solid var(--ink);margin-left:-3px;background:var(--card);padding:10px 8px;text-align:center;transition:background .3s}
.cell:first-child{margin-left:0;border-radius:8px 0 0 8px}.cell:last-child{border-radius:0 8px 8px 0}
.cell i{display:block;font:600 16px var(--f-mono);color:var(--muted);font-style:normal}
.cell b{font:700 21px var(--f-body)}
.out{background:var(--card);border:2px dashed var(--ink);border-radius:8px;padding:8px 16px;font:700 21px var(--f-body)}
.out small{display:block;font:700 13px var(--f-body);color:var(--muted)}
.flab{font:700 28px var(--f-mono);color:var(--ink);white-space:nowrap}
.warn{background:var(--redbg);border:2px solid var(--red);color:var(--red);border-radius:8px;padding:8px 14px;font:700 19px var(--f-body)}
.ops{display:flex;flex-wrap:wrap;gap:10px}
.ops span{background:var(--card);border:2px solid var(--ink);border-radius:8px;padding:6px 12px;font:700 18px var(--f-body)}
.ops b{font-family:var(--f-mono);margin-right:8px;color:var(--blue)}
@media (prefers-reduced-motion: reduce){.cyc>span{animation:none}.cyc>span:first-child{opacity:1}.loop .cell{animation:none}}
.vbox .in.cyc{display:grid;grid-template-columns:100%;place-items:center;width:280px;box-sizing:border-box}
/* この動画だけのCSS */
{{EXTRA_CSS}}
</style>

<div class="page">
  <header class="page-head">
    <div class="kick">{{KICKER}}</div>
    <h1>{{TITLE}}</h1>
  </header>

  <div class="stage-wrap" id="wrap" role="region" aria-label="解説アニメーション">
    <div class="stage" id="stage">
      <div class="chap" id="chap">はじめに</div>
      <div class="pno" id="pno"></div>
{{SCENES}}
      <div class="cap" id="cap" lang="ja"><span id="capText"></span></div>
      <div class="paused" id="paused" hidden>一時停止中</div>
      <div class="playover" id="playover"><div><svg viewBox="0 0 24 24"><path d="M5 3l16 9-16 9z"/></svg></div></div>
    </div>
  </div>

  <div class="mirror" id="mirror" aria-live="polite"></div>

  <div class="controls">
    <button class="cbtn" id="prev" aria-label="前へ">◀◀</button>
    <button class="cbtn main" id="play">▶ 再生</button>
    <button class="cbtn" id="next" aria-label="次へ">▶▶</button>
    <div class="bar" id="bar" tabindex="0" role="slider" aria-label="再生位置" aria-valuemin="0" aria-valuemax="100" aria-valuenow="0"><div class="track"><div class="fill" id="fill"></div></div></div>
    <span class="time" id="time">0:00 / 0:00</span>
    <button class="cbtn" id="fs" aria-label="全画面">⛶</button>
  </div>

  <nav class="chapters" id="chapters" aria-label="チャプター"></nav>
  <div class="hint">スペースキーで再生／一時停止、← → で前後に移動。画面をクリックしても止められます。</div>

  <details class="script" id="script">
    <summary>台本（テロップ全文）</summary>
    <div id="scriptBody"></div>
  </details>
</div>


<script type="application/json" id="voice-script">{{VOICE_SCRIPT}}</script>
<script>
{{SC}}

const $ = id => document.getElementById(id);
const scenes = [...document.querySelectorAll('.scene')];
const dur = c => Math.min(11000, Math.max(3200, c.length * 120 + 1600));
const steps = [];
SC.forEach((s, si) => s.caps.forEach((cap, ci) => steps.push({si, ci, cap, d: dur(cap)})));
let acc = 0; steps.forEach(s => { s.t = acc; acc += s.d; });
const TOTAL = acc;
const fmt = ms => { const s = Math.floor(ms / 1000); return Math.floor(s / 60) + ':' + String(s % 60).padStart(2, '0'); };

let cur = -1, playing = false, t0 = 0, done = 0, started = false;

// chapters + ticks + script
const chapEl = $('chapters'), bar = $('bar'), scriptBody = $('scriptBody');
const firstStep = SC.map((_, si) => steps.findIndex(s => s.si === si));
SC.forEach((s, si) => {
  const b = document.createElement('button');
  b.className = 'chapter'; b.type = 'button';
  b.innerHTML = '<span class="ct">' + fmt(steps[firstStep[si]].t) + '</span>' + s.chap;
  b.addEventListener('click', () => seek(firstStep[si], true));
  chapEl.appendChild(b);
  if (si > 0) { const t = document.createElement('div'); t.className = 'tick'; t.style.left = (steps[firstStep[si]].t / TOTAL * 100) + '%'; bar.appendChild(t); }
  const h = document.createElement('h3'); h.textContent = s.chap; scriptBody.appendChild(h);
  const ol = document.createElement('ol');
  s.caps.forEach((c, ci) => { const li = document.createElement('li'); li.textContent = c; li.dataset.k = firstStep[si] + ci; ol.appendChild(li); });
  scriptBody.appendChild(ol);
});
const chapBtns = [...chapEl.children];
const scriptLis = [...scriptBody.querySelectorAll('li')];
scriptLis.forEach((li, k) => li.addEventListener('click', () => seek(k, playing)));

function applyScene(sc, ci) {
  sc.dataset.step = ci;
  sc.querySelectorAll('[data-at],[data-off]').forEach(el => {
    const at = el.dataset.at !== undefined ? +el.dataset.at : -1;
    const off = el.dataset.off !== undefined ? +el.dataset.off : 1e9;
    el.classList.toggle('on', ci >= at && ci < off);
  });
}
function render(i) {
  const prev = cur; cur = i;
  const st = steps[i];
  scenes.forEach((el, k) => {
    const act = k === st.si;
    el.classList.toggle('active', act);
    if (!act && el.dataset.step !== undefined) { applyScene(el, -1); delete el.dataset.step; }
  });
  applyScene(scenes[st.si], st.ci);
  $('chap').textContent = SC[st.si].chap;
  $('pno').textContent = (st.si + 1) + ' / ' + SC.length;
  const cap = $('cap'), txt = $('capText');
  if (prev === -1) { txt.textContent = st.cap; }
  else { cap.classList.add('swap'); setTimeout(() => { txt.textContent = steps[cur].cap; cap.classList.remove('swap'); }, 180); }
  $('mirror').textContent = st.cap;
  chapBtns.forEach((b, k) => b.classList.toggle('cur', k === st.si));
  scriptLis.forEach((li, k) => li.classList.toggle('cur', k === i));
}
function seek(i, keepPlaying) {
  i = Math.max(0, Math.min(steps.length - 1, i));
  render(i); done = 0; t0 = performance.now();
  if (!keepPlaying) setPlaying(false);
  updateBar();
}
function setPlaying(p) {
  if (p && !playing) { t0 = performance.now(); }
  if (!p && playing) { done += performance.now() - t0; }
  playing = p;
  if (p) started = true;
  $('play').textContent = p ? '❚❚ 一時停止' : '▶ 再生';
  $('playover').hidden = p || started;
  $('paused').hidden = p || !started;
}
function elapsed() { return done + (playing ? performance.now() - t0 : 0); }
function updateBar() {
  const pos = Math.min(TOTAL, steps[cur].t + Math.min(elapsed(), steps[cur].d));
  $('fill').style.width = (pos / TOTAL * 100) + '%';
  $('time').textContent = fmt(pos) + ' / ' + fmt(TOTAL);
  bar.setAttribute('aria-valuenow', Math.round(pos / TOTAL * 100));
}
function tick() {
  if (playing && elapsed() >= steps[cur].d) {
    if (cur < steps.length - 1) { render(cur + 1); done = 0; t0 = performance.now(); }
    else { done = steps[cur].d; setPlaying(false); }
  }
  updateBar();
  requestAnimationFrame(tick);
}
function toggle() {
  if (!playing && cur === steps.length - 1 && elapsed() >= steps[cur].d) { seek(0, true); }
  setPlaying(!playing);
}

$('play').addEventListener('click', toggle);
$('prev').addEventListener('click', () => seek(elapsed() > 1500 ? cur : cur - 1, playing));
$('next').addEventListener('click', () => seek(cur + 1, playing));
$('wrap').addEventListener('click', toggle);
bar.addEventListener('click', e => {
  const r = bar.getBoundingClientRect();
  const t = (e.clientX - r.left) / r.width * TOTAL;
  let i = steps.length - 1; while (i > 0 && steps[i].t > t) i--;
  seek(i, playing);
});
bar.addEventListener('keydown', e => {
  if (e.key === 'ArrowRight') { seek(cur + 1, playing); e.preventDefault(); }
  if (e.key === 'ArrowLeft') { seek(cur - 1, playing); e.preventDefault(); }
});
document.addEventListener('keydown', e => {
  const tag = (e.target.tagName || '').toLowerCase();
  if (tag === 'button' || tag === 'input' || tag === 'summary' || e.target === bar) return;
  if (e.key === ' ') { toggle(); e.preventDefault(); }
  else if (e.key === 'ArrowRight') seek(cur + 1, playing);
  else if (e.key === 'ArrowLeft') seek(cur - 1, playing);
});
$('fs').addEventListener('click', () => {
  const w = $('wrap');
  try {
    if (document.fullscreenElement) document.exitFullscreen().catch(() => {});
    else if (w.requestFullscreen) w.requestFullscreen().catch(() => {});
  } catch (e) {}
});

// scale stage
const wrap = $('wrap'), stage = $('stage');
function fit() {
  const w = wrap.clientWidth, h = wrap.clientHeight;
  const k = Math.min(w / 1280, h / 720);
  const x = (w - 1280 * k) / 2, y = (h - 720 * k) / 2;
  stage.style.transform = 'translate(' + x + 'px,' + y + 'px) scale(' + k + ')';
}
new ResizeObserver(fit).observe(wrap);
fit();

render(0); setPlaying(false); updateBar();
requestAnimationFrame(tick);
</script>
<script>
/* 効果音：Web Audio でその場で鳴らす（音声ファイルなし） */
(function(){
  let ctx = null, master = null, on = true;
  function ac(){
    if (!ctx){
      const C = window.AudioContext || window.webkitAudioContext; if (!C) return null;
      ctx = new C(); master = ctx.createGain(); master.gain.value = 0.22; master.connect(ctx.destination);
    }
    if (ctx.state === 'suspended') ctx.resume();
    return ctx;
  }
  function env(g, t, a, peak, d){ g.gain.setValueAtTime(0.0001, t); g.gain.exponentialRampToValueAtTime(peak, t + a); g.gain.exponentialRampToValueAtTime(0.0001, t + a + d); }
  function tone(f, at, d, type, peak, f2){
    const c = ac(); if (!c) return; const t = c.currentTime + at;
    const o = c.createOscillator(), g = c.createGain();
    o.type = type || 'sine'; o.frequency.setValueAtTime(f, t); if (f2) o.frequency.exponentialRampToValueAtTime(f2, t + d);
    env(g, t, 0.008, peak || 0.5, d); o.connect(g); g.connect(master); o.start(t); o.stop(t + d + 0.05);
  }
  function noise(at, d, f1, f2, peak, type){
    const c = ac(); if (!c) return; const t = c.currentTime + at;
    const len = Math.ceil(c.sampleRate * (d + 0.05)), buf = c.createBuffer(1, len, c.sampleRate), ch = buf.getChannelData(0);
    for (let i = 0; i < len; i++) ch[i] = Math.random() * 2 - 1;
    const s = c.createBufferSource(); s.buffer = buf;
    const fl = c.createBiquadFilter(); fl.type = type || 'bandpass'; fl.Q.value = 1.2;
    fl.frequency.setValueAtTime(f1, t); fl.frequency.exponentialRampToValueAtTime(f2, t + d);
    const g = c.createGain(); env(g, t, d * 0.35, peak || 0.4, d * 0.65);
    s.connect(fl); fl.connect(g); g.connect(master); s.start(t); s.stop(t + d + 0.05);
  }
  const S = {
    pop:    at => tone(720, at, 0.09, 'sine', 0.35, 360),
    click:  at => noise(at, 0.04, 3000, 2500, 0.5, 'highpass'),
    whoosh: at => noise(at, 0.42, 350, 2400, 0.35),
    back:   at => noise(at, 0.42, 2400, 350, 0.35),
    ding:   at => { tone(1047, at, 0.7, 'sine', 0.3); tone(1568, at, 0.5, 'sine', 0.12); },
    up:     at => { tone(784, at, 0.18, 'triangle', 0.35); tone(1175, at + 0.1, 0.35, 'triangle', 0.35); },
    down:   at => { tone(180, at, 0.25, 'sine', 0.6, 60); noise(at, 0.15, 600, 200, 0.25, 'lowpass'); },
    poof:   at => { tone(600, at, 0.35, 'sine', 0.3, 200); noise(at, 0.3, 1500, 400, 0.2); },
    buzz:   at => tone(150, at, 0.22, 'square', 0.12),
    scan:   at => { for (let k = 0; k < 4; k++) tone(900 + k * 120, at + k * 0.09, 0.06, 'sine', 0.2); },
    tick2:  at => { tone(1300, at, 0.05, 'square', 0.08); tone(1300, at + 0.12, 0.05, 'square', 0.08); },
    rise:   at => { tone(220, at, 0.5, 'sawtooth', 0.08, 880); tone(880, at + 0.5, 0.3, 'sine', 0.25); },
    save:   at => { tone(659, at, 0.14, 'triangle', 0.35); tone(988, at + 0.12, 0.4, 'triangle', 0.35); },
    lock:   at => { noise(at, 0.03, 4000, 3000, 0.5, 'highpass'); tone(500, at + 0.03, 0.06, 'square', 0.1, 300); },
    success:at => [523, 659, 784, 1047].forEach((f, k) => tone(f, at + k * 0.09, 0.35, 'triangle', 0.28)),
    jingle: at => [784, 1047, 1319, 1568].forEach((f, k) => tone(f, at + k * 0.14, 0.5, 'sine', 0.25))
  };
  // [シーン番号, ステップ番号] → 鳴らす音とタイミング（秒）
  const CUE = {{SFX_CUES}};
  const btn = document.createElement('button');
  btn.className = 'cbtn'; btn.id = 'sfx'; btn.type = 'button';
  const label = () => { btn.textContent = on ? '効果音 ON' : '効果音 OFF'; btn.setAttribute('aria-pressed', on); };
  label(); btn.addEventListener('click', () => { on = !on; label(); });
  const fs = document.getElementById('fs'); fs.parentNode.insertBefore(btn, fs);
  document.getElementById('play').addEventListener('click', ac);
  document.getElementById('wrap').addEventListener('click', ac);

  const r0 = render;
  render = function(i){
    const st = steps[i], sc = scenes[st.si];
    const before = new Set(sc.querySelectorAll('.on'));
    const changedScene = typeof cur === 'number' && cur >= 0 && steps[cur] && steps[cur].si !== st.si;
    r0(i);
    if (!on || !playing || !ctx) return;
    const cue = CUE[st.si + ',' + st.ci];
    if (cue) cue.forEach(([n, at]) => S[n](at));
  };
})();
</script>
```