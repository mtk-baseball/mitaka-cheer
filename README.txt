東京都立三鷹中等教育学校 大会応援サイト
==========================================

■ まず確認
このZIPにはサイト本体と、今回送ってくれたマスコット画像を同梱しています。
index.html と mascot.webp は必ず同じフォルダに置いてください。

■ ファイル一覧
index.html                         サイト本体（HTML/CSS/JavaScript編集可）
mascot.webp                        送ってくれたマスコット画像
netlify.toml                        Netlify用の公開設定
supabase/schema.sql                投稿データベース作成SQL
supabase/functions/admin-delete/   管理者ログイン・削除機能
README.txt                          この説明書

■ 重要：公開について
このZIPは公開準備済みですが、インターネット公開やSupabase接続はまだです。
あなた自身のNetlify/Supabaseアカウントへのログインと操作が必要です。
アカウントのパスワードや秘密鍵をチャットに送らないでください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Supabase（投稿共有データベース）の準備
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1) https://supabase.com/ でアカウントを作り、New projectを作成。
2) SQL Editorを開く。
3) このフォルダの supabase/schema.sql の内容を貼り付けてRun。
4) Project Settings → API から Project URL と anon/public key を確認。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
2. サイトとSupabaseを接続
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
index.htmlをメモ帳またはVS Codeで開き、「サイト編集エリア」を検索。
次の2行の YOUR_... 部分をSupabaseの値に置き換えて保存。

const SUPABASE_URL = 'YOUR_SUPABASE_URL';
const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_ANON_KEY';

※HTMLに設定してよいのは anon/public key だけです。
service_role key、秘密鍵、管理者パスワードは絶対にHTMLへ書かないでください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3. 管理者の削除機能を設定
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PCにNode.jsとSupabase CLIを導入し、ターミナルでサイトフォルダへ移動して実行。

supabase login
supabase link --project-ref あなたのProjectRef
supabase secrets set ADMIN_PASSWORD='管理者用の強いパスワード'
supabase functions deploy admin-delete

ProjectRefはSupabaseのProject Settings → Generalで確認できます。
管理者パスワードは自分で決め、他人に公開しないでください。
学校・部活動の公式運用では顧問等の了承を得てください。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
4. Netlifyでインターネット公開
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1) https://app.netlify.com/drop を開き、Netlifyに登録・ログイン。
2) index.html、mascot.webp、netlify.toml、supabaseフォルダが入った
   mitaka_cheer_site フォルダをアップロード。
3) 公開URLが発行されたら、スマホで表示を確認。

公開後、別のスマホからテスト投稿し、両方の画面に反映されるか確認してください。
Supabase接続とEdge Function設定が終わるまでは投稿・削除は動作しません。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
5. サイトの編集
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
・タイトル：index.html内の<title>とheroの<h1>
・大会名・説明：hero、ticker、footerの文章
・色：CSS冒頭の --navy / --blue / --gold
・マスコット画像：mascot.webpを同じファイル名で差し替え
・投稿文字数：maxlength="180" と schema.sql の180を同じ数値に変更

■ 安全上の注意
投稿は公開されます。住所・電話番号・連絡先など個人情報を投稿しないよう案内してください。
匿名でも投稿内容から個人が特定される場合があります。公開前に必ずテストしてください。
