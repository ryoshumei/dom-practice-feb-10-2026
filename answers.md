# DOM操作 練習問題 - 回答・解説

---

## 基本選択 (Q1-Q3)

### Q1: getElementById

```javascript
// 要素を取得
const title = document.getElementById('main-title');

// テキストを表示
console.log(title.textContent);
// 出力: "DOM操作 練習サイト"

// または一行で
document.getElementById('main-title').textContent
```

**解説**: `getElementById()`は指定したIDを持つ単一の要素を返します。存在しない場合は`null`を返します。

---

### Q2: getElementsByClassName

```javascript
// 全てのボタンを取得
const buttons = document.getElementsByClassName('btn');

// 個数を表示
console.log(buttons.length);
// 出力: 4

// 補足: 配列ではなくHTMLCollectionが返される
console.log(buttons);  // HTMLCollection(4) [button, button, button, button]
```

**解説**: `getElementsByClassName()`はHTMLCollectionを返します。これはライブコレクション（DOMの変更を自動反映）ですが、配列メソッド（`forEach`など）は直接使えません。

```javascript
// 配列に変換する方法
const buttonsArray = Array.from(buttons);
// または
const buttonsArray2 = [...buttons];
```

---

### Q3: querySelector / querySelectorAll

```javascript
// 1. 最初のナビゲーションリンク
const firstNavLink = document.querySelector('nav a');
console.log(firstNavLink.textContent);  // "ホーム"

// 2. 全ての商品名を取得して配列に変換
const productNames = document.querySelectorAll('.product-name');
const namesArray = Array.from(productNames).map(el => el.textContent);
console.log(namesArray);
// 出力: ["ノートPC", "マウス", "キーボード", "モニター"]
```

**解説**:
- `querySelector()`: CSSセレクタにマッチする最初の要素を返す
- `querySelectorAll()`: マッチするすべての要素をNodeListで返す
- NodeListは`forEach()`が使えるが、他の配列メソッドには変換が必要

---

## DOM読み取り (Q4-Q5)

### Q4: 属性の取得

```javascript
// 1. href属性を取得
const mdnLink = document.getElementById('mdn-link');
console.log(mdnLink.href);  // "https://developer.mozilla.org/"
// または
console.log(mdnLink.getAttribute('href'));  // "https://developer.mozilla.org"

// 2. data属性を取得
const img = document.getElementById('placeholder-img');
console.log(img.dataset.originalSize);  // "200x100"
// または
console.log(img.getAttribute('data-original-size'));  // "200x100"

// 3. placeholder属性を取得
const emailInput = document.getElementById('email');
console.log(emailInput.placeholder);  // "example@mail.com"
```

**解説**:
- プロパティアクセス（`.href`）は値を正規化（完全なURLに変換）する場合がある
- `getAttribute()`は属性に設定された生の値を返す
- `data-*`属性は`dataset`プロパティでアクセス可能（ハイフンはキャメルケースに変換）

---

### Q5: DOM階層のナビゲート

```javascript
// 1. 親要素を取得
const submitBtn = document.getElementById('submit-btn');
console.log(submitBtn.parentElement);
// 出力: <section id="button-section">...</section>

// 2. 最初のtr要素（thead内）
const table = document.getElementById('product-table');
const firstRow = table.querySelector('thead tr');
// または
const firstRow2 = table.tHead.rows[0];
console.log(firstRow);

// 3. 2番目の子要素
const taskList = document.getElementById('task-list');
console.log(taskList.children[1]);
// 出力: <li class="task-item" data-priority="medium">チームミーティング</li>
```

**解説**:
- `parentElement`: 親要素を取得
- `children`: 子要素のHTMLCollectionを取得（テキストノードは含まない）
- `firstElementChild`, `lastElementChild`: 最初/最後の子要素
- `nextElementSibling`, `previousElementSibling`: 次/前の兄弟要素

---

## DOM変更 (Q6-Q8)

### Q6: コンテンツ変更

```javascript
// 1. テキスト変更
const title = document.getElementById('main-title');
title.textContent = 'JavaScript マスター';

// 2. HTML変更
const secret = document.getElementById('secret-message');
secret.innerHTML = '<strong>発見！</strong> DOM操作成功';
```

**解説**:
- `textContent`: プレーンテキストとして設定（HTMLタグはエスケープされる）
- `innerHTML`: HTMLとして解釈される（XSSリスクがあるため、ユーザー入力には使用しない）

```javascript
// XSSの危険な例（絶対にやらない）
element.innerHTML = userInput;  // ❌ 危険

// 安全な方法
element.textContent = userInput;  // ✅ 安全
```

---

### Q7: スタイル変更

```javascript
// 1. 背景色を変更
const submitBtn = document.getElementById('submit-btn');
submitBtn.style.backgroundColor = '#ff0000';

// 2. クラスを追加
const deleteBtn = document.getElementById('delete-btn');
deleteBtn.classList.add('btn-primary');

// 3. クラスを削除
const cancelBtn = document.getElementById('cancel-btn');
cancelBtn.classList.remove('btn-secondary');
```

**解説**:
- `style`プロパティ: インラインスタイルを設定（CSSプロパティはキャメルケース）
- `classList.add()`: クラスを追加
- `classList.remove()`: クラスを削除
- `classList.toggle()`: クラスの有無を切り替え
- `classList.contains()`: クラスの存在確認

```javascript
// classList の便利なメソッド
element.classList.toggle('active');  // あれば削除、なければ追加
element.classList.replace('old', 'new');  // クラスを置換
```

---

### Q8: 属性変更

```javascript
// 1. 属性を追加
const username = document.getElementById('username');
username.setAttribute('maxlength', '20');
// または
username.maxLength = 20;

// 2. disabled属性を削除（ボタンを有効化）
const disabledBtn = document.querySelector('button[disabled]');
disabledBtn.removeAttribute('disabled');
// または
disabledBtn.disabled = false;

// 3. target属性を変更
const mdnLink = document.getElementById('mdn-link');
mdnLink.setAttribute('target', '_self');
// または
mdnLink.target = '_self';
```

**解説**:
- `setAttribute(name, value)`: 属性を設定
- `removeAttribute(name)`: 属性を削除
- 多くの属性はプロパティとして直接アクセス可能

---

## 応用操作 (Q9-Q10)

### Q9: 要素の作成・追加

```javascript
// 1. 新しいliを作成して追加
const newTask = document.createElement('li');
newTask.textContent = '新規タスク';
newTask.className = 'task-item';

const taskList = document.getElementById('task-list');
taskList.appendChild(newTask);

// 2. 新しいボタンを作成してh2の後に追加
const newButton = document.createElement('button');
newButton.textContent = '新規ボタン';
newButton.classList.add('btn');

const buttonSection = document.getElementById('button-section');
const h2 = buttonSection.querySelector('h2');
h2.after(newButton);
// または insertBefore を使用
// buttonSection.insertBefore(newButton, h2.nextElementSibling);
```

**解説**:
- `document.createElement(tagName)`: 新しい要素を作成
- `appendChild(element)`: 子要素の最後に追加
- `insertBefore(newNode, referenceNode)`: 指定した要素の前に挿入
- `element.before()`, `element.after()`: 要素の前/後に挿入（モダンAPI）

```javascript
// その他の挿入方法
parent.prepend(element);  // 最初の子として追加
parent.append(element);   // 最後の子として追加
element.replaceWith(newElement);  // 要素を置換
element.remove();  // 要素を削除
```

---

### Q10: フォーム値とイベント

```javascript
// 1. フォーム値を取得
const formData = {
    username: document.getElementById('username').value,
    email: document.getElementById('email').value,
    age: document.getElementById('age').value,
    country: document.getElementById('country').value,
    newsletter: document.getElementById('newsletter').checked,
    message: document.getElementById('message').value
};
console.log(formData);

// または FormData APIを使用
const form = document.getElementById('user-form');
const data = new FormData(form);
const formObject = Object.fromEntries(data);
console.log(formObject);

// 2. クリックイベントを追加
const submitBtn = document.getElementById('submit-btn');
submitBtn.addEventListener('click', function() {
    alert('送信されました！');
});

// 3. 入力イベントを追加
const usernameInput = document.getElementById('username');
usernameInput.addEventListener('input', function(event) {
    console.log('現在の値:', event.target.value);
});
```

**解説**:
- `value`: テキスト入力の値を取得
- `checked`: チェックボックスの状態（boolean）
- `addEventListener(event, callback)`: イベントリスナーを追加
- よく使うイベント: `click`, `input`, `change`, `submit`, `keydown`, `keyup`

---

## ボーナス問題 回答

### BQ1: 複合操作

```javascript
const prices = document.querySelectorAll('.price');
const total = Array.from(prices).reduce((sum, el) => {
    return sum + parseInt(el.textContent, 10);
}, 0);
console.log('合計金額:', total);
// 出力: 合計金額: 206000
```

---

### BQ2: DOM構造の調査

```javascript
const sections = document.querySelectorAll('#content section');
const dataValues = Array.from(sections)
    .map(section => section.dataset.section)
    .filter(value => value !== undefined);
console.log(dataValues);
// 出力: ["buttons", "form", "table", "lists", "cards", "media"]
```

---

## 面接でよく聞かれるポイント - 回答

### 1. querySelector vs getElementById

| 項目 | getElementById | querySelector |
|------|----------------|---------------|
| セレクタ | IDのみ | CSSセレクタ全般 |
| 戻り値 | Element or null | Element or null |
| 速度 | より高速 | やや遅い |
| 柔軟性 | 低い | 高い |

### 2. innerHTML vs textContent

| 項目 | innerHTML | textContent |
|------|-----------|-------------|
| HTMLタグ | 解釈される | エスケープされる |
| XSSリスク | あり | なし |
| 用途 | HTML構造の変更 | テキストのみの変更 |

### 3. HTMLCollection vs NodeList

| 項目 | HTMLCollection | NodeList |
|------|----------------|----------|
| 返すメソッド | getElementsBy* | querySelectorAll |
| ライブ更新 | する | しない* |
| forEach | 使えない | 使える |

*`childNodes`が返すNodeListはライブ

### 4. イベントバブリングとキャプチャリング

```javascript
// バブリング（デフォルト）: 子→親の順で発火
element.addEventListener('click', handler);

// キャプチャリング: 親→子の順で発火
element.addEventListener('click', handler, true);

// イベントの伝播を止める
event.stopPropagation();
```

### 5. classList vs className

```javascript
// className: 文字列として全クラスを取得/設定
element.className = 'btn btn-primary';  // 上書き

// classList: DOMTokenListとして操作
element.classList.add('active');     // 追加
element.classList.remove('active');  // 削除
element.classList.toggle('active');  // 切り替え
element.classList.contains('active'); // 確認
```

---

## 練習のコツ

1. **まず要素を変数に格納する習慣をつける**
   ```javascript
   const element = document.getElementById('...');
   console.log(element);  // 確認
   // その後操作
   ```

2. **Console で `$0` を活用**
   - Elements タブで要素を選択 → Console で `$0` でその要素を参照できる

3. **`console.dir()` で要素のプロパティを確認**
   ```javascript
   console.dir(element);  // プロパティ一覧が見える
   ```

4. **エラーメッセージを読む**
   - `Cannot read property 'xxx' of null` → 要素が見つかっていない
   - `xxx is not a function` → メソッド名のタイポか、対象が間違っている
