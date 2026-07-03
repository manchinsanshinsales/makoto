# スマホからX投稿案を自動生成・ストックする設定ガイド (GAS & LINE連携)

PCを立ち上げることなく、スマホのLINEから「ネタ」を送るだけで、自動的に @Mike_unchi 様の投稿軸・トーンに沿ったバズるX投稿案が生成され、Googleスプレッドシート（下書き保管庫）に自動ストック＆LINEで自分宛てに返信される仕組みの構築手順です。

---

## 1. 事前準備するもの

1.  **Googleアカウント**: GAS (Google Apps Script) および Googleスプレッドシートを使用します。
2.  **LINEアカウント**: 「LINE Developers」アカウントを作成し、LINE公式アカウント（Bot）を1つ無料作成します。
3.  **Gemini APIキー**: Google AI Studio（またはVertex AI）からAPIキーを取得します。

---

## 2. システム構築手順

### ステップ1: 下書き保管用スプレッドシートの作成
1. 新しいGoogleスプレッドシートを作成し、名前を「`X投稿下書き管理`」にします。
2. 最初のシートの1行目に、以下のヘッダー（列名）を作成します。
   - A列: `日付`
   - B列: `入力ネタ`
   - C列: `生成ポスト (本命案)`
   - D列: `生成ポスト (ユーモア案)`
   - E列: `ステータス` (初期値は "未投稿")
3. このスプレッドシートの **スプレッドシートID**（URLの `d/` と `/edit` の間にある長い文字列）をメモしておきます。

### ステップ2: LINE公式アカウント (Bot) の作成
1. [LINE Developers コンソール](https://developers.line.biz/) にLINEアカウントでログインします。
2. 新規プロバイダーを作成し、その中に **「Messaging API」** チャネルを新規作成します。
3. チャネルの基本設定を行い、**「Messaging API設定」** タブから **「チャネルアクセストークン（長期）」** を発行し、メモしておきます。
4. LINE公式アカウントの管理画面（LINE Official Account Manager）の応答設定で、**「あいさつメッセージ」と「応答メッセージ」をオフ**にし、**「Webhook」をオン**にします。

### ステップ3: GAS (Google Apps Script) の作成とコードの貼り付け
1. 先ほど作成したスプレッドシートのメニューから、 **「拡張機能」 ＞ 「Apps Script」** を開きます。
2. デフォルトの `コード.gs` の中身をすべて消去し、下記の **【GASソースコード】** を貼り付けます。
3. コード内の以下の変数を、ご自身の環境に合わせて書き換えます。
   - `GEMINI_API_KEY`: Google AI Studioから取得したAPIキー。
   - `SPREADSHEET_ID`: ステップ1でメモしたスプレッドシートID。
   - `LINE_ACCESS_TOKEN`: ステップ2でメモしたLINEのチャネルアクセストークン。
4. 右上の「デプロイ」ボタン ＞ **「新しいデプロイ」** をクリックします。
   - 種類の選択: `ウェブアプリ`
   - 説明: `LINE Bot Webhook`
   - 次のユーザーとして実行: `自分`
   - アクセスできるユーザー: `全員` (LINEからのデータを受け取るために必須)
5. 「デプロイ」をクリックし、承認を求められたら許可します。
6. 発行された **「ウェブアプリのURL」** をコピーします。

### ステップ4: LINE Webhookの設定
1. LINE Developersコンソールの「Messaging API設定」タブに戻ります。
2. **「Webhook URL」** に、ステップ3でコピーしたGASのウェブアプリURLを貼り付け、保存します。
3. **「Webhookの利用」をオン** にします。
4. 「検証」ボタンを押し、正しく接続されることを確認します。

---

## 3. 【GASソースコード】

```javascript
// ==========================================
// 設定パラメータ（ご自身の値に書き換えてください）
// ==========================================
const GEMINI_API_KEY = "YOUR_GEMINI_API_KEY"; // Google AI Studioで取得したAPIキー
const SPREADSHEET_ID = "YOUR_SPREADSHEET_ID"; // スプレッドシートのID
const LINE_ACCESS_TOKEN = "YOUR_LINE_ACCESS_TOKEN"; // LINEのチャネルアクセストークン

// LINE WebhookからのPOSTリクエストを処理
function doPost(e) {
  try {
    const json = JSON.parse(e.postData.contents);
    const event = json.events[0];
    
    if (!event || event.type !== 'message' || event.message.type !== 'text') {
      return ContentService.createTextOutput(JSON.stringify({ status: 'ok' })).setMimeType(ContentService.MimeType.JSON);
    }
    
    const replyToken = event.replyToken;
    const userMessage = event.message.text;
    
    // 1. Gemini APIを呼び出してX投稿を生成
    const generatedPosts = generateXPosts(userMessage);
    
    // 2. スプレッドシートに保存
    saveToSpreadsheet(userMessage, generatedPosts.honmei, generatedPosts.humor);
    
    // 3. LINEに返信
    const replyText = "🤖 バズ投稿案を作成しました！\n\n" +
                      "【本命案 (140字)】\n" + generatedPosts.honmei + "\n\n" +
                      "【ユーモア・擬態案】\n" + generatedPosts.humor + "\n\n" +
                      "※スプレッドシートの下書き保管庫にも追加しました。";
                      
    sendLineReply(replyToken, replyText);
    
  } catch (error) {
    console.error("Error: " + error.toString());
  }
  return ContentService.createTextOutput(JSON.stringify({ status: 'ok' })).setMimeType(ContentService.MimeType.JSON);
}

// Gemini APIを叩いて投稿案を生成する関数
function generateXPosts(inputText) {
  const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${GEMINI_API_KEY}`;
  
  const systemInstruction = 
    "あなたはX(Twitter)アカウント「@Mike_unchi」の運用アシスタントです。\n" +
    "以下のトーン＆マナーと発信軸に従い、インプットされたネタからバズる投稿案を2つ（本命案、ユーモア・擬態案）作成してください。\n\n" +
    "■ キャラクター＆トーン:\n" +
    "外資系ITプリセールスで、Google Cloud 3冠の実力派だが、自身を「サラリーマンに擬態する凡人」と自負し、適度な自虐や泥泥さ、サウスパーク英語などのユーモアを持つ。\n\n" +
    "■ 3つの投稿軸:\n" +
    "軸①: 外資ITのキラキラ感と泥臭い実態のギャップ（あるある）\n" +
    "軸②: クラウド資格勉強や英語学習の戦略的かつ泥臭いロードマップ（有益）\n" +
    "軸③: 早起きが苦手な凡人でも人生が変わる朝活コミュニティの力（行動・巻き込み）\n\n" +
    "■ 出力フォーマット:\n" +
    "以下のJSON形式のみで出力してください。余計なマークダウンや説明は一切含めないでください。\n" +
    "{\n" +
    "  \"honmei\": \"[本命の投稿文案 (140字以内)]\",\n" +
    "  \"humor\": \"[ユーモア・擬態を強めにした投稿文案 (140字以内)]\"\n" +
    "}";

  const payload = {
    contents: [{
      parts: [
        { text: systemInstruction },
        { text: "インプットネタ: " + inputText }
      ]
    }],
    generationConfig: {
      responseMimeType: "application/json"
    }
  };

  const options = {
    method: "post",
    contentType: "application/json",
    payload: JSON.stringify(payload),
    muteHttpExceptions: true
  };

  const response = UrlFetchApp.fetch(url, options);
  const responseData = JSON.parse(response.getContentText());
  const resultText = responseData.candidates[0].content.parts[0].text;
  
  return JSON.parse(resultText);
}

// スプレッドシートに書き込む関数
function saveToSpreadsheet(input, honmei, humor) {
  const sheet = SpreadsheetApp.openById(SPREADSHEET_ID).getSheets()[0];
  const date = Utilities.formatDate(new Date(), "JST", "yyyy-MM-dd HH:mm:ss");
  sheet.appendRow([date, input, honmei, humor, "未投稿"]);
}

// LINEに返信する関数
function sendLineReply(replyToken, text) {
  const url = 'https://api.line.me/v2/bot/message/reply';
  const payload = {
    replyToken: replyToken,
    messages: [{
      type: 'text',
      text: text
    }]
  };
  const options = {
    method: 'post',
    contentType: 'application/json',
    headers: {
      Authorization: 'Bearer ' + LINE_ACCESS_TOKEN
    },
    payload: JSON.stringify(payload)
  };
  UrlFetchApp.fetch(url, options);
}
```

---

## 4. 運用方法

1. スマホのLINEアプリで、作成したBotのアカウントを友だち追加します。
2. 投稿のアイデアや、今日起きた出来事をそのままBotにトークで送信します。
   - 例: *「今日朝勉強会に行ったら、新規の人が3人来てくれた。あさカツの輪が広がってる。」*
3. 数秒後に、LINEに自動的に「本命案」と「ユーモア案」の2つのX投稿案が返信されます。
4. また、連携したスプレッドシートの下書き保管庫にも日付と共に行が自動追加されます。
5. 気に入った文案をコピーし、ご自身のXアプリで発信してください。

---

## 5. 投稿生成ルールのカスタマイズ

GAS内のプロンプト（投稿の軸やキャラクターの指示）を修正したい場合は、共通スキル [mike-x-manager/SKILL.md](file:///Users/totsuka/Desktop/戸塚誠商店/2026/google-workspace/skills/mike-x-manager/SKILL.md) を更新し、その内容をGAS内の `systemInstruction` 変数にコピー＆ペーストして反映させてください。
これにより、PC上での手動生成とスマホ自動生成のルールが常に同期された状態を保つことができます。
