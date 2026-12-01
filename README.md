<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>スライド同期（プレゼンター補助）</title>
  <style>
    :root {
      --bg: #0b1020;
      --panel: #131b2e;
      --panel-2: #1a2540;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-2: #22c55e;
      --warn: #f59e0b;
      --border: rgba(148, 163, 184, 0.22);
      --radius: 14px;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      min-height: 100%;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Yu Gothic", sans-serif;
    }

    body.stage-mode {
      overflow: hidden;
      background: #000;
    }

    .hidden {
      display: none !important;
    }

    /* ステージ（自動全面プレゼン表示） */
    #stage-view {
      position: fixed;
      inset: 0;
      background: #000;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 10;
    }

    .stage-frame-wrap {
      position: relative;
      width: 100vw;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    #stage-iframe {
      width: 100%;
      height: 100%;
      border: 0;
      background: #000;
    }

    .stage-fallback {
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 32px;
      text-align: center;
      background: radial-gradient(circle at top, #1e293b, #090d16 70%);
    }

    .stage-badge {
      display: inline-block;
      padding: 6px 12px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.15);
      color: var(--accent);
      font-size: 13px;
      font-weight: 700;
      margin-bottom: 14px;
    }

    .stage-slide-title {
      font-size: clamp(24px, 4vw, 44px);
      font-weight: 800;
      line-height: 1.3;
      max-width: 900px;
      white-space: pre-line;
      margin: 0 0 18px;
    }

    .stage-slide-body {
      font-size: clamp(16px, 2.2vw, 24px);
      line-height: 1.65;
      color: #cbd5e1;
      max-width: 820px;
      white-space: pre-line;
      margin: 0;
    }

    .stage-controls {
      position: fixed;
      left: 50%;
      bottom: 18px;
      transform: translateX(-50%);
      z-index: 30;
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 8px 12px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.78);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255, 255, 255, 0.16);
      opacity: 0.25;
      transition: opacity 0.2s ease;
    }

    .stage-controls:hover,
    .stage-controls:focus-within,
    .stage-controls.visible {
      opacity: 1;
    }

    .stage-counter {
      font-size: 13px;
      font-weight: 700;
      padding: 0 8px;
      white-space: nowrap;
    }

    /* 手元リモコン・ノート画面 */
    #remote-view {
      min-height: 100vh;
      padding: 16px;
      max-width: 1120px;
      margin: 0 auto;
    }

    .topbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
      padding: 12px 16px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
    }

    .topbar-title {
      font-size: 18px;
      font-weight: 800;
      margin: 0;
    }

    .topbar-sub {
      font-size: 12px;
      color: var(--muted);
    }

    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    button, .btn {
      appearance: none;
      border: 1px solid var(--border);
      background: var(--panel-2);
      color: var(--text);
      padding: 9px 14px;
      border-radius: 10px;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    button:hover, .btn:hover {
      border-color: var(--accent);
    }

    button.primary {
      background: var(--accent);
      color: #061220;
      border-color: transparent;
    }

    button.success {
      background: var(--accent-2);
      color: #062010;
      border-color: transparent;
    }

    button.small, .btn.small {
      padding: 6px 10px;
      font-size: 12px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 14px;
      margin-bottom: 14px;
    }

    @media (max-width: 780px) {
      .grid-2 {
        grid-template-columns: 1fr;
      }
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px;
    }

    .card-label {
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 0.04em;
      margin-bottom: 8px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .label-current {
      color: var(--accent);
    }

    .label-next {
      color: var(--warn);
    }

    .preview-box {
      position: relative;
      width: 100%;
      aspect-ratio: 16 / 9;
      background: #050811;
      border-radius: 10px;
      overflow: hidden;
      border: 1px solid var(--border);
      margin-bottom: 10px;
    }

    .preview-box iframe {
      width: 100%;
      height: 100%;
      border: 0;
    }

    .preview-text {
      padding: 14px;
      height: 100%;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    .preview-title {
      font-size: 16px;
      font-weight: 800;
      white-space: pre-line;
      margin-bottom: 6px;
    }

    .preview-body {
      font-size: 13px;
      color: #cbd5e1;
      white-space: pre-line;
      line-height: 1.5;
    }

    .nav-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
      padding: 12px 14px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
    }

    .nav-main {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .nav-main button {
      min-width: 96px;
      justify-content: center;
      padding: 11px 16px;
      font-size: 15px;
    }

    .timer-box {
      font-variant-numeric: tabular-nums;
      font-size: 15px;
      font-weight: 800;
      padding: 8px 12px;
      border-radius: 10px;
      background: var(--panel-2);
      border: 1px solid var(--border);
    }

    textarea, input[type="text"], input[type="number"] {
      width: 100%;
      background: #0b1120;
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 14px;
      font-family: inherit;
    }

    textarea.note-area {
      min-height: 170px;
      line-height: 1.65;
      resize: vertical;
    }

    .settings-grid {
      display: grid;
      grid-template-columns: 2fr 1fr;
      gap: 10px;
      margin-top: 10px;
    }

    @media (max-width: 640px) {
      .settings-grid {
        grid-template-columns: 1fr;
      }
    }

    /* モーダル */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(2, 6, 23, 0.78);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 60;
    }

    .modal {
      width: 100%;
      max-width: 780px;
      max-height: 88vh;
      overflow-y: auto;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
    }

    .modal textarea {
      min-height: 280px;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 12px;
    }
  </style>
</head>
<body>
  <!-- 自動全面プレゼン表示（モニター側） -->
  <section id="stage-view">
    <div class="stage-frame-wrap" id="stage-touch-area">
      <iframe id="stage-iframe" class="hidden" allowfullscreen></iframe>
      <div id="stage-fallback" class="stage-fallback">
        <span class="stage-badge" id="stage-badge">スライド 1 / 32</span>
        <h1 class="stage-slide-title" id="stage-title"></h1>
        <p class="stage-slide-body" id="stage-body"></p>
      </div>
    </div>

    <div class="stage-controls visible" id="stage-controls">
      <button type="button" class="small" id="stage-prev">◀ 前へ</button>
      <span class="stage-counter" id="stage-counter">1 / 32</span>
      <button type="button" class="small primary" id="stage-next">次へ ▶</button>
      <button type="button" class="small" id="stage-open-remote">手元ノート</button>
      <a class="btn small" id="stage-direct-link" target="_blank" rel="noopener">別タブ</a>
    </div>
  </section>

  <!-- 手元ノート・リモコン画面 -->
  <section id="remote-view" class="hidden">
    <div class="topbar">
      <div>
        <h1 class="topbar-title">手元ノート＆リモコン</h1>
        <div class="topbar-sub" id="sync-status">ルーム同期: 待機中</div>
      </div>
      <div class="btn-row">
        <button type="button" class="primary small" id="go-stage-btn">モニター表示へ</button>
        <button type="button" class="small" id="open-bulk-btn">全ノート入出力</button>
        <button type="button" class="small" id="reload-giga-btn">GIGA初期ノート復元</button>
      </div>
    </div>

    <div class="nav-bar">
      <div class="nav-main">
        <button type="button" id="remote-prev">◀ 前へ</button>
        <button type="button" class="primary" id="remote-next">次へ ▶</button>
        <label style="display:flex;align-items:center;gap:6px;font-size:13px;">
          <span>枚数:</span>
          <input type="number" id="slide-jump" min="1" max="200" style="width:76px;padding:7px 8px;" />
          <span id="total-slides-label">/ 32</span>
        </label>
      </div>

      <div class="btn-row">
        <div class="timer-box" id="timer-display">00:00</div>
        <button type="button" class="small success" id="timer-toggle">開始</button>
        <button type="button" class="small" id="timer-reset">リセット</button>
      </div>
    </div>

    <!-- 現在スライド＆一つ後のスライド -->
    <div class="grid-2">
      <div class="card">
        <div class="card-label">
          <span class="label-current">● 現在のスライド（モニター表示中）</span>
          <span id="current-num-badge">#1</span>
        </div>
        <div class="preview-box">
          <iframe id="current-iframe" class="hidden" loading="lazy"></iframe>
          <div id="current-text-preview" class="preview-text">
            <div class="preview-title" id="current-preview-title"></div>
            <div class="preview-body" id="current-preview-body"></div>
          </div>
        </div>
        <div id="current-caption" style="font-size:13px;font-weight:700;"></div>
      </div>

      <div class="card">
        <div class="card-label">
          <span class="label-next">▶ 一つ後のスライド（次）</span>
          <span id="next-num-badge">#2</span>
        </div>
        <div class="preview-box">
          <iframe id="next-iframe" class="hidden" loading="lazy"></iframe>
          <div id="next-text-preview" class="preview-text">
            <div class="preview-title" id="next-preview-title"></div>
            <div class="preview-body" id="next-preview-body"></div>
          </div>
        </div>
        <div id="next-caption" style="font-size:13px;color:var(--muted);"></div>
      </div>
    </div>

    <!-- 発表者ノート編集 -->
    <div class="card" style="margin-bottom:14px;">
      <div class="card-label">
        <span class="label-current">発表者ノート（自動保存）</span>
        <span id="note-slide-label" style="color:var(--muted);">スライド 1</span>
      </div>
      <textarea id="note-editor" class="note-area" placeholder="このスライドで話す要点や問いかけを入力..."></textarea>
    </div>

    <!-- スライドURL・ルーム設定 -->
    <div class="card">
      <div class="card-label">
        <span>GoogleスライドURL・同期ルーム設定</span>
        <span id="room-url-hint" style="color:var(--muted);font-weight:400;"></span>
      </div>
      <div class="btn-row" style="margin-bottom:8px;">
        <input type="text" id="slide-url-input" placeholder="GoogleスライドのURLを貼り付け（例: https://docs.google.com/presentation/d/...）" style="flex:1;min-width:240px;" />
        <button type="button" class="primary small" id="apply-url-btn">URLを反映</button>
      </div>
      <div class="settings-grid">
        <div>
          <label style="display:block;font-size:12px;color:var(--muted);margin-bottom:4px;">ルームID（同じIDで同期）</label>
          <input type="text" id="room-id-input" />
        </div>
        <div>
          <label style="display:block;font-size:12px;color:var(--muted);margin-bottom:4px;">総スライド数</label>
          <input type="number" id="total-slides-input" min="1" max="200" />
        </div>
      </div>
    </div>
  </section>

  <!-- 全ノート入出力モーダル -->
  <div id="bulk-modal" class="modal-backdrop hidden">
    <div class="modal">
      <div class="topbar-title" style="margin-bottom:8px;">全ノート入出力（JSON）</div>
      <p style="font-size:13px;color:var(--muted);margin:0 0 10px;">
        スライド番号（"1", "2"...）をキーとしたJSONをコピー・保存したり、別のJSONを読み込んだりできます。
      </p>
      <textarea id="bulk-json-area"></textarea>
      <div class="btn-row" style="margin-top:12px;justify-content:space-between;">
        <div class="btn-row">
          <button type="button" class="small" id="copy-json-btn">JSONをコピー</button>
          <button type="button" class="small success" id="import-json-btn">JSONを読み込む</button>
        </div>
        <button type="button" class="small" id="close-bulk-btn">閉じる</button>
      </div>
    </div>
  </div>

  <script>
    const GIGA_SLIDES = [
      { title: "12/1 GIGA研修", body: "河北台中学校　　山本", note: "" },
      { title: "実態\n校内研修の取組\n授業実践の様子\nその他", body: "", note: "" },
      { title: "実態\n校内研修の取組\n授業実践の様子\nその他", body: "", note: "" },
      { title: "R7の実践", body: "", note: "" },
      { title: "R7の実践", body: "", note: "" },
      { title: "R7の実践", body: "", note: "" },
      { title: "「総合」の利用\n外部人材、外部教材の利用\n学習成果物の作成", body: "教科での利用\nワークシート\n振り返りシート\nフォームによる意見集約", note: "" },
      { title: "教育ICT環境の実現", body: "物理的な環境は整備されている\n\n教育実践と最先端のICTのベストミックス\n上を目指せばキリがない", note: "スタートブックに当たりました\nGIGAとは\n誰ひとり取り残すことなく、個別最適化され。。。教育ICTを実現する\nベストミックス・。。。最大限に引き出す" },
      { title: "利用状況　生徒", body: "ミライシード\nGoogle\nドキュメントで原稿\nスライドで資料作成\nクラスルームで資料共有\n教科特有のアプリ\n生成AIの利用\nかほく市の制限（Geminiなど）", note: "生徒が全員できる\nしかも、生徒自身に個別最適。なんとも遠大な目標を立てたな。\nしかもそれをきょういくICT の実現によって。。。なぜつながるのか疑問\n\nベストミックスによって、どうやって教師、児童のちからを最大限に引き出すのか\nベストミックスされたことでの力は引き出せるかもしれないが、ミックスしない場合のちからは否定するのか\nいかんせん観点が示されていない分抽象的" },
      { title: "利用状況　教員", body: "教員の連絡事項（サイト、スライド）\n生成AIをつかって教材研究\nクラスルームで教材発信\n学年会資料", note: "生徒が全員できる\nしかも、生徒自身に個別最適。なんとも遠大な目標を立てたな。\nしかもそれをきょういくICT の実現によって。。。なぜつながるのか疑問\n\nベストミックスによって、どうやって教師、児童のちからを最大限に引き出すのか\nベストミックスされたことでの力は引き出せるかもしれないが、ミックスしない場合のちからは否定するのか\nいかんせん観点が示されていない分抽象的" },
      { title: "（区切りスライド）", body: "", note: "" },
      { title: "教員の学び\nデジタル化の段階\n探究的な学び、新たな学びにつなげていく？", body: "生徒の学び\nステップ２〜ステップ３の段階\n「教科の学びをつなぐ」は見られる\n「社会課題の解決」「夢の実現」は総合で見られる", note: "教員はかなり堪能に使っているが、クロムブックを常時もって動く人はそんなに多くない　→　Googleチャット、何それ状態\n職員会議資料はPDFになっているけど、校内サーバがデータ保存の中心で、共有ドライブは荒れ放題\nかなりICTは使うけど個人差もはげしく、興味もなく、統一感もない\n\n生徒の学びの質が向上されているか、は判断がつきにくい\n\n生徒自身の情報活用能力はかなり高いが、リテラシーは低い。\nスマホ利用はとても多い。" },
      { title: "授業での効果的な活用は頭打ち", body: "「探求的な学び」につなげるには、もう少し視野を広げたり、視点を変えたりする必要があるのでは？\n\n生徒は端末を使って家庭でも学習しているが、課題をやっているだけ\nいわゆる「自走する学習者」ではない", note: "" },
      { title: "視野を広げる、視点を変える", body: "生成AIの活用\n生徒のICT環境に対する理解\n\n生徒は、自分で学びたい課題を発見できるか・・・？\n大きな課題", note: "生徒のICT環境に対する教員側の理解が必要ではないか\n生徒のリテラシーが低い、と言うならば、情報科の充実となろうが、\n彼らにとってICTはどのような存在なのか、例えばSNS、デジタル空間での文字の読み方、言葉の発信の感覚が\nいかなるものなのかを知るべきでは？" },
      { title: "何をしたらいいのか\n校内研修の取組\n授業実践の様子\nその他", body: "", note: "若プロ\n校内研修１と２" },
      { title: "6/16　校内研修①　若プロ", body: "Notebook LMの紹介\n\nその他生成AIの紹介", note: "クラスルームの使い方\n授業での、学級担任としての\nツールの紹介　アイパッド使用者が多かったので\nスキャンアプリ、Googleカレンダーなど" },
      { title: "7/22　校内研修②", body: "", note: "クラスルームの使い方\n授業での、学級担任としての\nツールの紹介　アイパッド使用者が多かったので\nスキャンアプリ、Googleカレンダーなど" },
      { title: "7/22　校内研修②", body: "クラスルームの運用について\nGemini Notebookの紹介\n所見作成\n懇談日程の作成\nテスト結果の分析", note: "クラスルームの使い方\n授業での、学級担任としての\nツールの紹介　アイパッド使用者が多かったので\nスキャンアプリ、Googleカレンダーなど" },
      { title: "11/11　校内研修③", body: "生成AIの授業利用について\n今後の展望\n生成AIの活用場面\n生成AI活用時の運用ポイント\n協議", note: "" },
      { title: "何をしたらいいのか\n校内研修の取組\n授業実践の様子\nその他", body: "", note: "" },
      { title: "１年　テストの振り返り", body: "テストの点数を入力すると、チャートが提示される\n\n平均点のチャートと比較", note: "" },
      { title: "１年　道徳　授業前アンケート", body: "授業の導入時に\n「不公平だと感じることはないか」という質問を\nグーグルフォームで", note: "" },
      { title: "２年　総合　掲示物", body: "２年生から高校入試までの\n流れをスライドに\nスライド作成はAIを活用\n\n一方で・・・", note: "" },
      { title: "２年　総合　掲示物", body: "", note: "" },
      { title: "２年　総合　掲示物", body: "総合の職場体験の報告を手書きのポスターでまとめる\n\n目的に応じた作業内容の精選", note: "" },
      { title: "3年　総合　統計資料から情報を", body: "", note: "" },
      { title: "3年　総合　統計資料から情報を", body: "プロンプトを工夫", note: "" },
      { title: "所感", body: "授業だけでなく、学校の教育活動の様々な場面で\n各種アンケート、テストの振り返り\n学校からのお便りに生成AIの活用も\n”最先端”のICTに教育現場は追いつけないのでは？\n生成AIの授業活用は実践が少ない\n効果的かどうかの判断がつかない\n大人ですら、扱いに慣れていない\nICTを今までの手法や手段と同列に\n目的に見合った方法を、大人も、子供も選択する\n令和時代の学び方\n個人的には、”書いて残す・書いて覚える”を並列させる", note: "" },
      { title: "何をしたらいいのか\n校内研修の取組\n授業実践の様子\nその他", body: "", note: "" },
      { title: "校内ポータルサイトの整備", body: "", note: "" },
      { title: "校内ポータルサイトの整備", body: "職員連絡\n職員朝礼の内容\n出欠連絡アプリへのリンク\n職員会議資料\nGIGAからの資料", note: "" },
      { title: "以上です", body: "", note: "" }
    ];

    function parseHash() {
      const raw = (location.hash || "").replace(/^#/, "");
      const params = new URLSearchParams(raw);
      const view = params.get("view") === "remote" ? "remote" : "stage";
      const room = (params.get("room") || "giga-1201").trim() || "giga-1201";
      return { view, room };
    }

    function setHash(view, room) {
      const params = new URLSearchParams();
      params.set("view", view);
      params.set("room", room);
      location.hash = params.toString();
    }

    function toEmbedUrl(rawUrl, slideNum) {
      if (!rawUrl) return "";
      const match = rawUrl.match(/\/presentation\/d\/([a-zA-Z0-9-_]+)/);
      if (match && match[1]) {
        return `https://docs.google.com/presentation/d/${match[1]}/embed?start=false&loop=false&delayms=3000&slide=id.p${slideNum}`;
      }
      return rawUrl.trim();
    }

    function buildDefaultNotes() {
      const notes = {};
      GIGA_SLIDES.forEach((s, idx) => {
        notes[String(idx + 1)] = s.note || "";
      });
      return notes;
    }

    const initialHash = parseHash();
    let currentView = initialHash.view;
    let roomId = initialHash.room;

    function storageKey(suffix) {
      return `slide_sync_${roomId}_${suffix}`;
    }

    function loadState() {
      const savedTotal = Number(localStorage.getItem(storageKey("total")));
      const totalSlides = savedTotal && savedTotal > 0 ? savedTotal : GIGA_SLIDES.length;
      const savedSlide = Number(localStorage.getItem(storageKey("slide")));
      const currentSlide = savedSlide && savedSlide >= 1 && savedSlide <= totalSlides ? savedSlide : 1;
      const slideUrl = localStorage.getItem(storageKey("url")) || "";
      let notes = buildDefaultNotes();
      try {
        const rawNotes = localStorage.getItem(storageKey("notes"));
        if (rawNotes) {
          notes = { ...notes, ...JSON.parse(rawNotes) };
        }
      } catch (e) {}
      const elapsedSec = Number(localStorage.getItem(storageKey("elapsed"))) || 0;
      return { currentSlide, totalSlides, slideUrl, notes, elapsedSec };
    }

    let state = loadState();
    let channel = null;
    let timerInterval = null;

    function connectChannel() {
      if (channel) channel.close();
      if ("BroadcastChannel" in window) {
        channel = new BroadcastChannel(`slide_sync_room_${roomId}`);
        channel.onmessage = (event) => {
          if (!event.data || event.data.source === instanceId) return;
          applyRemoteUpdate(event.data);
        };
      }
    }

    const instanceId = `${Date.now()}_${Math.random().toString(36).slice(2, 7)}`;
    connectChannel();

    function saveAllLocal() {
      localStorage.setItem(storageKey("slide"), String(state.currentSlide));
      localStorage.setItem(storageKey("total"), String(state.totalSlides));
      localStorage.setItem(storageKey("url"), state.slideUrl);
      localStorage.setItem(storageKey("notes"), JSON.stringify(state.notes));
      localStorage.setItem(storageKey("elapsed"), String(state.elapsedSec));
    }

    function broadcast(type, extra = {}) {
      saveAllLocal();
      if (channel) {
        channel.postMessage({
          type,
          source: instanceId,
          currentSlide: state.currentSlide,
          totalSlides: state.totalSlides,
          slideUrl: state.slideUrl,
          notes: state.notes,
          elapsedSec: state.elapsedSec,
          ...extra
        });
      }
    }

    function applyRemoteUpdate(data) {
      if (typeof data.totalSlides === "number" && data.totalSlides > 0) {
        state.totalSlides = data.totalSlides;
      }
      if (typeof data.currentSlide === "number") {
        state.currentSlide = Math.min(Math.max(1, data.currentSlide), state.totalSlides);
      }
      if (typeof data.slideUrl === "string") {
        state.slideUrl = data.slideUrl;
      }
      if (data.notes && typeof data.notes === "object") {
        state.notes = data.notes;
      }
      if (typeof data.elapsedSec === "number") {
        state.elapsedSec = data.elapsedSec;
      }
      saveAllLocal();
      render();
    }

    function getSlideMeta(num) {
      const idx = num - 1;
      if (GIGA_SLIDES[idx]) {
        return {
          title: GIGA_SLIDES[idx].title || `スライド ${num}`,
          body: GIGA_SLIDES[idx].body || ""
        };
      }
      return {
        title: `スライド ${num}`,
        body: state.slideUrl ? "Googleスライドを表示中" : "スライド内容未設定"
      };
    }

    function goToSlide(num) {
      const clamped = Math.min(Math.max(1, Number(num) || 1), state.totalSlides);
      state.currentSlide = clamped;
      broadcast("slide");
      render();
    }

    function formatTime(sec) {
      const m = String(Math.floor(sec / 60)).padStart(2, "0");
      const s = String(sec % 60).padStart(2, "0");
      return `${m}:${s}`;
    }

    function renderStage() {
      const meta = getSlideMeta(state.currentSlide);
      document.getElementById("stage-badge").textContent = `スライド ${state.currentSlide} / ${state.totalSlides}`;
      document.getElementById("stage-counter").textContent = `${state.currentSlide} / ${state.totalSlides}`;
      document.getElementById("stage-title").textContent = meta.title;
      document.getElementById("stage-body").textContent = meta.body;

      const stageIframe = document.getElementById("stage-iframe");
      const stageFallback = document.getElementById("stage-fallback");
      const directLink = document.getElementById("stage-direct-link");

      if (state.slideUrl) {
        stageIframe.src = toEmbedUrl(state.slideUrl, state.currentSlide);
        stageIframe.classList.remove("hidden");
        stageFallback.classList.add("hidden");
        directLink.href = state.slideUrl;
        directLink.classList.remove("hidden");
      } else {
        stageIframe.removeAttribute("src");
        stageIframe.classList.add("hidden");
        stageFallback.classList.remove("hidden");
        directLink.classList.add("hidden");
      }
    }

    function renderRemote() {
      const curNum = state.currentSlide;
      const nextNum = curNum < state.totalSlides ? curNum + 1 : null;
      const curMeta = getSlideMeta(curNum);

      document.getElementById("sync-status").textContent = `ルーム: ${roomId} ｜ 同一ブラウザのタブ・ウィンドウと同期`;
      document.getElementById("slide-jump").max = String(state.totalSlides);
      document.getElementById("slide-jump").value = String(curNum);
      document.getElementById("total-slides-label").textContent = `/ ${state.totalSlides}`;
      document.getElementById("total-slides-input").value = String(state.totalSlides);
      document.getElementById("room-id-input").value = roomId;
      document.getElementById("slide-url-input").value = state.slideUrl;
      document.getElementById("timer-display").textContent = formatTime(state.elapsedSec);

      // 現在スライド
      document.getElementById("current-num-badge").textContent = `#${curNum}`;
      document.getElementById("current-caption").textContent = `${curNum}. ${curMeta.title.replace(/\n/g, " / ")}`;
      document.getElementById("current-preview-title").textContent = curMeta.title;
      document.getElementById("current-preview-body").textContent = curMeta.body;

      const curIframe = document.getElementById("current-iframe");
      const curText = document.getElementById("current-text-preview");
      if (state.slideUrl) {
        curIframe.src = toEmbedUrl(state.slideUrl, curNum);
        curIframe.classList.remove("hidden");
        curText.classList.add("hidden");
      } else {
        curIframe.removeAttribute("src");
        curIframe.classList.add("hidden");
        curText.classList.remove("hidden");
      }

      // 次スライド
      const nextIframe = document.getElementById("next-iframe");
      const nextText = document.getElementById("next-text-preview");
      if (nextNum) {
        const nextMeta = getSlideMeta(nextNum);
        document.getElementById("next-num-badge").textContent = `#${nextNum}`;
        document.getElementById("next-caption").textContent = `${nextNum}. ${nextMeta.title.replace(/\n/g, " / ")}`;
        document.getElementById("next-preview-title").textContent = nextMeta.title;
        document.getElementById("next-preview-body").textContent = nextMeta.body;
        if (state.slideUrl) {
          nextIframe.src = toEmbedUrl(state.slideUrl, nextNum);
          nextIframe.classList.remove("hidden");
          nextText.classList.add("hidden");
        } else {
          nextIframe.removeAttribute("src");
          nextIframe.classList.add("hidden");
          nextText.classList.remove("hidden");
        }
      } else {
        document.getElementById("next-num-badge").textContent = "最終";
        document.getElementById("next-caption").textContent = "これが最後のスライドです";
        document.getElementById("next-preview-title").textContent = "次のスライドはありません";
        document.getElementById("next-preview-body").textContent = "";
        nextIframe.removeAttribute("src");
        nextIframe.classList.add("hidden");
        nextText.classList.remove("hidden");
      }

      // ノート欄
      document.getElementById("note-slide-label").textContent = `スライド ${curNum} / ${state.totalSlides}`;
      const noteArea = document.getElementById("note-editor");
      if (document.activeElement !== noteArea) {
        noteArea.value = state.notes[String(curNum)] || "";
      }
    }

    function render() {
      const isStage = currentView === "stage";
      document.body.classList.toggle("stage-mode", isStage);
      document.getElementById("stage-view").classList.toggle("hidden", !isStage);
      document.getElementById("remote-view").classList.toggle("hidden", isStage);

      if (isStage) {
        renderStage();
      } else {
        renderRemote();
      }
    }

    // イベント登録
    document.getElementById("stage-prev").addEventListener("click", () => goToSlide(state.currentSlide - 1));
    document.getElementById("stage-next").addEventListener("click", () => goToSlide(state.currentSlide + 1));
    document.getElementById("stage-open-remote").addEventListener("click", () => {
      currentView = "remote";
      setHash("remote", roomId);
      render();
    });

    document.getElementById("go-stage-btn").addEventListener("click", () => {
      currentView = "stage";
      setHash("stage", roomId);
      render();
    });

    document.getElementById("remote-prev").addEventListener("click", () => goToSlide(state.currentSlide - 1));
    document.getElementById("remote-next").addEventListener("click", () => goToSlide(state.currentSlide + 1));
    document.getElementById("slide-jump").addEventListener("change", (e) => goToSlide(e.target.value));

    document.getElementById("note-editor").addEventListener("input", (e) => {
      state.notes[String(state.currentSlide)] = e.target.value;
      broadcast("notes");
    });

    document.getElementById("apply-url-btn").addEventListener("click", () => {
      state.slideUrl = document.getElementById("slide-url-input").value.trim();
      broadcast("url");
      render();
    });

    document.getElementById("room-id-input").addEventListener("change", (e) => {
      const nextRoom = e.target.value.trim() || "giga-1201";
      roomId = nextRoom;
      setHash(currentView, roomId);
      connectChannel();
      state = loadState();
      render();
    });

    document.getElementById("total-slides-input").addEventListener("change", (e) => {
      const nextTotal = Math.min(Math.max(1, Number(e.target.value) || 1), 200);
      state.totalSlides = nextTotal;
      if (state.currentSlide > nextTotal) state.currentSlide = nextTotal;
      broadcast("total");
      render();
    });

    document.getElementById("reload-giga-btn").addEventListener("click", () => {
      state.notes = buildDefaultNotes();
      state.totalSlides = GIGA_SLIDES.length;
      state.currentSlide = 1;
      broadcast("reset_giga");
      render();
    });

    // タイマー
    document.getElementById("timer-toggle").addEventListener("click", (e) => {
      if (timerInterval) {
        clearInterval(timerInterval);
        timerInterval = null;
        e.target.textContent = "開始";
      } else {
        timerInterval = setInterval(() => {
          state.elapsedSec += 1;
          saveAllLocal();
          document.getElementById("timer-display").textContent = formatTime(state.elapsedSec);
        }, 1000);
        e.target.textContent = "一時停止";
      }
    });

    document.getElementById("timer-reset").addEventListener("click", () => {
      state.elapsedSec = 0;
      broadcast("timer");
      render();
    });

    // 全ノート入出力モーダル
    const bulkModal = document.getElementById("bulk-modal");
    const bulkArea = document.getElementById("bulk-json-area");

    document.getElementById("open-bulk-btn").addEventListener("click", () => {
      bulkArea.value = JSON.stringify(state.notes, null, 2);
      bulkModal.classList.remove("hidden");
    });

    document.getElementById("close-bulk-btn").addEventListener("click", () => {
      bulkModal.classList.add("hidden");
    });

    document.getElementById("copy-json-btn").addEventListener("click", () => {
      navigator.clipboard?.writeText(bulkArea.value);
    });

    document.getElementById("import-json-btn").addEventListener("click", () => {
      try {
        const parsed = JSON.parse(bulkArea.value);
        if (parsed && typeof parsed === "object") {
          state.notes = parsed;
          broadcast("notes");
          render();
          bulkModal.classList.add("hidden");
        }
      } catch (err) {
        alert("JSONの形式が正しくありません。");
      }
    });

    // キーボード＆スワイプ操作
    window.addEventListener("keydown", (e) => {
      const tag = document.activeElement?.tagName;
      if (tag === "TEXTAREA" || tag === "INPUT") return;
      if (e.key === "ArrowRight" || e.key === " ") {
        e.preventDefault();
        goToSlide(state.currentSlide + 1);
      } else if (e.key === "ArrowLeft") {
        e.preventDefault();
        goToSlide(state.currentSlide - 1);
      }
    });

    let touchStartX = 0;
    const touchArea = document.getElementById("stage-touch-area");
    touchArea.addEventListener("touchstart", (e) => {
      touchStartX = e.changedTouches[0].clientX;
    }, { passive: true });
    touchArea.addEventListener("touchend", (e) => {
      const dx = e.changedTouches[0].clientX - touchStartX;
      if (Math.abs(dx) > 50) {
        if (dx < 0) goToSlide(state.currentSlide + 1);
        else goToSlide(state.currentSlide - 1);
      }
    }, { passive: true });

    window.addEventListener("hashchange", () => {
      const next = parseHash();
      currentView = next.view;
      roomId = next.room;
      connectChannel();
      state = loadState();
      render();
    });

    render();
  </script>
</body>
</html>
