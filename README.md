[index.html](https://github.com/user-attachments/files/36487256/index.html)
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>簡単画面 プライバシーポリシー</title>
<meta name="description" content="Android アプリ「簡単画面」のプライバシーポリシー（提供者：liMOVe）">
<style>
  :root {
    --bg: #F7F5F0;
    --surface: #FFFFFF;
    --ink: #1B2A4A;
    --sub: #3F4A5E;
    --line: #D3D7DF;
    --accent: #1F5FBF;
    --head: #1B2A4A;
    --head-ink: #FFFFFF;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #121722;
      --surface: #1A2130;
      --ink: #E8ECF3;
      --sub: #B4BDCC;
      --line: #2E384B;
      --accent: #8DB4F2;
      --head: #0D1220;
      --head-ink: #E8ECF3;
    }
  }
  * { box-sizing: border-box; }
  html { -webkit-text-size-adjust: 100%; }
  body {
    margin: 0;
    background: var(--bg);
    color: var(--ink);
    font-family: "BIZ UDPGothic", "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Yu Gothic", "Meiryo", system-ui, sans-serif;
    font-size: 17px;
    line-height: 1.85;
  }
  header {
    background: var(--head);
    color: var(--head-ink);
    padding: 28px 16px 24px;
  }
  .wrap { max-width: 760px; margin: 0 auto; padding: 0 16px; }
  header .wrap { padding: 0; }
  .app { font-size: 15px; letter-spacing: .08em; opacity: .85; margin: 0 0 4px; }
  h1 { font-size: 28px; line-height: 1.35; margin: 0; }
  .meta {
    margin: 20px 0 8px;
    padding: 14px 18px;
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 12px;
    font-size: 15.5px;
  }
  .meta dl { display: grid; grid-template-columns: max-content 1fr; gap: 4px 16px; margin: 0; }
  .meta dt { color: var(--sub); }
  .meta dd { margin: 0; word-break: break-all; }
  h2 {
    font-size: 21px;
    line-height: 1.45;
    margin: 40px 0 10px;
    padding-bottom: 6px;
    border-bottom: 2px solid var(--line);
  }
  p { margin: 0 0 12px; }
  a { color: var(--accent); }
  .table-scroll { overflow-x: auto; margin: 8px 0 12px; border: 1px solid var(--line); border-radius: 12px; background: var(--surface); }
  table { border-collapse: collapse; width: 100%; min-width: 560px; font-size: 15.5px; line-height: 1.65; }
  th, td { text-align: left; vertical-align: top; padding: 10px 12px; border-bottom: 1px solid var(--line); }
  th { color: var(--sub); font-weight: 700; background: color-mix(in srgb, var(--surface) 85%, var(--line)); }
  tr:last-child td { border-bottom: none; }
  ul { padding-left: 1.3em; margin: 0 0 12px; }
  li { margin-bottom: 8px; }
  strong { font-weight: 700; }
  footer { margin: 48px 0 40px; color: var(--sub); font-size: 14px; }
  @media (max-width: 600px) {
    .table-scroll { border: none; background: none; overflow: visible; }
    table { min-width: 0; }
    thead { display: none; }
    tr { display: block; margin-bottom: 12px; background: var(--surface); border: 1px solid var(--line); border-radius: 12px; padding: 4px 0; }
    td { display: block; border-bottom: none; padding: 6px 14px; }
    td::before { content: attr(data-label); display: block; font-size: 13px; font-weight: 700; color: var(--sub); }
  }
  @media (max-width: 480px) {
    body { font-size: 16px; }
    h1 { font-size: 24px; }
    h2 { font-size: 19px; }
  }
</style>
</head>
<body>
<header>
  <div class="wrap">
    <p class="app">Android アプリ「簡単画面」</p>
    <h1>プライバシーポリシー</h1>
  </div>
</header>

<main class="wrap">
  <div class="meta">
    <dl>
      <dt>制定日</dt><dd>2026年12月17日</dd>
      <dt>提供者</dt><dd>liMOVe</dd>
      <dt>連絡先</dt><dd><a href="mailto:limove.1214@gmail.com">limove.1214@gmail.com</a></dd>
    </dl>
  </div>

  <p>「簡単画面」（以下「本アプリ」）は、スマートフォンのホーム画面を、大きな文字とボタンで使いやすくするアプリです。</p>
  <p>本アプリは、利用者の情報を提供者のサーバーなど外部に送信・収集しません。広告や利用状況の分析のための仕組みも入っていません。</p>

  <h2>1. 本アプリが端末の中で使う情報</h2>
  <p>本アプリは、次の情報を、それぞれの機能のためだけに端末の中で使います。提供者が受け取ることはありません。</p>
  <div class="table-scroll">
    <table>
      <thead>
        <tr><th>情報</th><th>使う機能</th><th>保存</th></tr>
      </thead>
      <tbody>
        <tr><td data-label="情報">インストールされているアプリの一覧（名前・アイコン）</td><td data-label="使う機能">ホーム画面とアプリ一覧の表示</td><td data-label="保存">保存しません（追加したアプリの設定だけを端末内に保存）</td></tr>
        <tr><td data-label="情報">電話帳（名前・電話番号）</td><td data-label="使う機能">電話帳の表示、電話ボタンの登録</td><td data-label="保存">電話ボタンに登録した名前と番号だけを端末内に保存</td></tr>
        <tr><td data-label="情報">電話の発信</td><td data-label="使う機能">電話ボタンを押したときの発信</td><td data-label="保存">保存しません</td></tr>
        <tr><td data-label="情報">端末に届いたお知らせ（アプリ名・件名・本文・時刻）</td><td data-label="使う機能">お知らせの一覧表示、件数の表示</td><td data-label="保存">保存しません</td></tr>
        <tr><td data-label="情報">歩数（端末の歩数センサー）</td><td data-label="使う機能">歩数計</td><td data-label="保存">日ごとの歩数を最大約10年分、端末内に保存（グラフ表示のため）</td></tr>
        <tr><td data-label="情報">検索した言葉</td><td data-label="使う機能">検索の「最近調べた言葉」</td><td data-label="保存">最大5件を端末内に保存（「消す」で削除できます）</td></tr>
        <tr><td data-label="情報">最近使ったアプリ（使用状況：どのアプリをいつ使ったか）</td><td data-label="使う機能">ホームの「履歴」（動作中のアプリの一覧）</td><td data-label="保存">「終了」したアプリと時刻だけを端末内に保存</td></tr>
        <tr><td data-label="情報">声（マイク）</td><td data-label="使う機能">「声で調べる」</td><td data-label="保存">本アプリは保存しません（下の3を参照）</td></tr>
        <tr><td data-label="情報">前に出ているアプリが本アプリかどうか、キーボードや画面下のナビゲーションバーが出ているか</td><td data-label="使う機能">日本語ボタン（ユーザー補助の機能）</td><td data-label="保存">保存しません</td></tr>
      </tbody>
    </table>
  </div>
  <p>本アプリを削除すると、端末内に保存した情報もすべて削除されます。</p>

  <h2>2. ユーザー補助の機能（日本語ボタン）について</h2>
  <p>本アプリは、Android のユーザー補助の機能（AccessibilityService）を使って、どのアプリの上にも「戻る」「ホーム」「履歴」の大きなボタンを表示します。</p>
  <p>この機能は、ボタンの出し方を決めるために、上の表の情報だけを確かめます。画面に表示されている文字や、入力した内容は読み取りません。確かめた情報は保存せず、外部にも送りません。</p>
  <p>この機能は、利用者が端末の設定で自分でオンにしたときだけ動きます。</p>

  <h2>3. 外部のサービスについて</h2>
  <ul>
    <li><strong>声で調べる</strong>：音声の聞き取りには、端末に入っている音声認識サービス（通常は Google の音声認識）を使います。話した声は、そのサービスの提供者に送られることがあります。取り扱いは各サービスのプライバシーポリシーに従います。</li>
    <li><strong>検索</strong>：「調べる」を押すと、入力した言葉で Google 検索のページを、端末のブラウザでひらきます。以降の取り扱いは、Google およびブラウザの提供者のプライバシーポリシーに従います。</li>
    <li><strong>お知らせ・電話・カメラなど</strong>：本アプリからひらいた他のアプリでの情報の取り扱いは、それぞれのアプリの提供者のプライバシーポリシーに従います。</li>
  </ul>

  <h2>4. 第三者への提供</h2>
  <p>本アプリは、利用者の情報を第三者に提供しません。</p>

  <h2>5. 子どもの情報</h2>
  <p>本アプリは、子どもを対象としたアプリではありません。</p>

  <h2>6. このポリシーの変更</h2>
  <p>内容を変更するときは、このページでお知らせします。</p>

  <h2>7. お問い合わせ</h2>
  <p>本アプリやこのポリシーについてのお問い合わせは、次のメールアドレスまでお送りください。</p>
  <p><a href="mailto:limove.1214@gmail.com">limove.1214@gmail.com</a></p>

  <footer>© 2026 liMOVe</footer>
</main>
</body>
</html>
