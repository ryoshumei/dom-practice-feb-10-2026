# DOM操作 面接練習問題

Chrome DevToolsのConsoleを開いて、`practice.html`をブラウザで開いた状態で以下の問題に挑戦してください。

## 練習方法
1. `practice.html`をChromeで開く
2. F12キーまたは右クリック→「検証」でDevToolsを開く
3. 「Console」タブを選択
4. JavaScriptコードを入力してEnterで実行

---

## 基本選択 (Q1-Q3)

### Q1: getElementById
**問題**: ページのメインタイトル（`main-title`というIDを持つ要素）を取得し、そのテキスト内容を表示してください。

**ヒント**: `document.getElementById()` を使用

---

### Q2: getElementsByClassName
**問題**: `btn`というクラスを持つすべてのボタン要素を取得し、その個数を表示してください。

**ヒント**: `document.getElementsByClassName()` を使用。返り値はHTMLCollectionです。

---

### Q3: querySelector / querySelectorAll
**問題**:
1. 最初のナビゲーションリンク（`nav`内の最初の`<a>`要素）を取得してください
2. テーブル内のすべての商品名（`product-name`クラス）を取得し、配列に変換してください

**ヒント**: `querySelector()` はCSSセレクタを使用。`querySelectorAll()` はNodeListを返します。

---

## DOM読み取り (Q4-Q5)

### Q4: 属性の取得
**問題**:
1. MDNリンク（`mdn-link`というID）の`href`属性の値を取得してください
2. プレースホルダー画像（`placeholder-img`というID）の`data-original-size`属性の値を取得してください
3. メールアドレス入力欄の`placeholder`属性の値を取得してください

**ヒント**: `getAttribute()` または直接プロパティアクセス（`.href`など）、`dataset`プロパティ

---

### Q5: DOM階層のナビゲート
**問題**:
1. `submit-btn`ボタンの親要素を取得してください
2. `product-table`テーブルの最初の`<tr>`要素（thead内）を取得してください
3. `task-list`の2番目の子要素（`<li>`）を取得してください

**ヒント**: `parentElement`, `children`, `firstElementChild`, `nextElementSibling`

---

## DOM変更 (Q6-Q8)

### Q6: コンテンツ変更
**問題**:
1. メインタイトルのテキストを「JavaScript マスター」に変更してください
2. 秘密メッセージ（`secret-message`）の中身を「<strong>発見！</strong> DOM操作成功」に変更してください（HTMLとして）

**ヒント**: `textContent` vs `innerHTML` の違いを理解

---

### Q7: スタイル変更
**問題**:
1. 送信ボタン（`submit-btn`）の背景色を赤（#ff0000）に変更してください
2. 削除ボタン（`delete-btn`）に`btn-primary`クラスを追加してください
3. キャンセルボタン（`cancel-btn`）から`btn-secondary`クラスを削除してください

**ヒント**: `style`プロパティ、`classList.add()`, `classList.remove()`, `classList.toggle()`

---

### Q8: 属性変更
**問題**:
1. ユーザー名入力欄（`username`）に`maxlength="20"`属性を追加してください
2. 無効になっているボタン（`disabled`属性を持つボタン）を有効にしてください
3. MDNリンクの`target`属性を`_self`に変更してください

**ヒント**: `setAttribute()`, `removeAttribute()`, 直接プロパティ設定

---

## 応用操作 (Q9-Q10)

### Q9: 要素の作成・追加
**問題**:
1. 新しい`<li>`要素を作成し、「新規タスク」というテキストを入れて、タスクリスト（`task-list`）の最後に追加してください
2. 新しいボタンを作成し、「新規ボタン」というテキストと`btn`クラスを設定して、ボタンセクション（`button-section`）内のh2の後に追加してください

**ヒント**: `document.createElement()`, `appendChild()`, `insertBefore()`, `after()`

---

### Q10: フォーム値とイベント
**問題**:
1. フォーム内のすべての入力値（username, email, age, country, newsletter, message）を取得してオブジェクトにまとめてください
2. 送信ボタンにクリックイベントを追加し、クリック時に「送信されました！」とアラートを表示してください
3. ユーザー名入力欄に入力イベントを追加し、入力されるたびにコンソールに現在の値を表示してください

**ヒント**: `value`プロパティ、`checked`プロパティ、`addEventListener()`

---

## ボーナス問題

### BQ1: 複合操作
**問題**: テーブルの価格列（`price`クラス）をすべて取得し、合計金額を計算して表示してください。

---

### BQ2: DOM構造の調査
**問題**: `content`要素内のすべての`<section>`要素を取得し、それぞれの`data-section`属性値を配列として取得してください。

---

## 面接でよく聞かれるポイント

1. **`querySelector` vs `getElementById`の違い**
2. **`innerHTML` vs `textContent`の違いとXSSリスク**
3. **`HTMLCollection` vs `NodeList`の違い**
4. **イベントバブリングとキャプチャリング**
5. **`classList` vs `className`の違い**
