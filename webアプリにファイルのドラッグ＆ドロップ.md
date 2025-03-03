## やりたいこと
webアプリにファイルのドラッグ＆ドロップが出来る機能を実装したい

![image](https://github.com/user-attachments/assets/de64b083-491c-44b8-a9e1-05c8316520df)


## 実装コード

1. <p>タグを用意
2. pタグの要素に対して addEventListener(eventName, preventDefaults, false) により　['dragenter', 'dragover', 'dragleave', 'drop']　のイベントに応じて関数定義。ドラッグ＆ドロップ操作中にデフォルトのブラウザの動作を防ぐために使用されます。
3. fetch()でHTTPリクエストを送信
Promiseが返される（通信完了まで待機）
レスポンスが返ってきたら、.then() の処理を実行
成功すれば.then()の引数で結果を受け取る
失敗すれば.catch()に処理が移る

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Drag & Drop Image Upload</title>
    <style>
        #drop-area {
            border: 2px dashed #ccc;
            border-radius: 10px;
            width: 300px;
            height: 200px;
            font-family: Arial, sans-serif;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 50px auto;
            padding: 20px;
        }
        #drop-area.highlight {
            border-color: purple;
        }
        #drop-area p {
            margin: 0;
        }
    </style>
</head>
<body>
    <div id="drop-area">
        <p>Drag & Drop your image here</p>
    </div>

    <script>
        let dropArea = document.getElementById('drop-area');

        // Prevent default drag behaviors
        ['dragenter', 'dragover', 'dragleave', 'drop'].forEach(eventName => {
            dropArea.addEventListener(eventName, preventDefaults, false);
        });

        function preventDefaults(e) {
            e.preventDefault();
            e.stopPropagation();
        }

        // Highlight drop area when item is dragged over it
        ['dragenter', 'dragover'].forEach(eventName => {
            dropArea.addEventListener(eventName, () => dropArea.classList.add('highlight'), false);
        });

        ['dragleave', 'drop'].forEach(eventName => {
            dropArea.addEventListener(eventName, () => dropArea.classList.remove('highlight'), false);
        });

        // Handle dropped files
        dropArea.addEventListener('drop', handleDrop, false);

        function handleDrop(e) {
            let dt = e.dataTransfer;
            let files = dt.files;

            handleFiles(files);
        }

        function handleFiles(files) {
            ([...files]).forEach(uploadFile);
        }

        function uploadFile(file) {
            let url = '/upload';
            let formData = new FormData();
            formData.append('file', file);

            fetch(url, {
                method: 'POST',
                body: formData
            })
            .then(response => response.json())
            .then(data => {
                console.log(data);
                alert('File uploaded successfully!');
            })
            .catch(() => {
                alert('File upload failed.');
            });
        }
    </script>
</body>
</html>
```

```
from flask import Flask, request, jsonify, render_template
import os

app = Flask(__name__)
UPLOAD_FOLDER = 'uploads'
app.config['UPLOAD_FOLDER'] = UPLOAD_FOLDER

if not os.path.exists(UPLOAD_FOLDER):
    os.makedirs(UPLOAD_FOLDER)

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/upload', methods=['POST'])
def upload_file():
    if 'file' not in request.files:
        return jsonify({'error': 'No file part'}), 400
    
    file = request.files['file']
    
    if file.filename == '':
        return jsonify({'error': 'No selected file'}), 400
    
    if file:
        filepath = os.path.join(app.config['UPLOAD_FOLDER'], file.filename)
        file.save(filepath)
        return jsonify({'message': 'File uploaded successfully!'}), 200

if __name__ == '__main__':
    app.run(debug=True)
```


## 個々の関数の処理
1. 初期設定
```python
    function preventDefaults(e) {
        e.preventDefault();
        e.stopPropagation();
    }
```

デフォルトの動作を防ぐ:
e.preventDefault()は、ブラウザがそのイベントに対して通常行うデフォルトの処理をキャンセルします。例えば、ファイルをドラッグ＆ドロップする際にブラウザがファイルを新しいタブで開こうとする動作などが該当します。
イベントのバブリングを防ぐ:
e.stopPropagation()は、そのイベントが他の親要素にバブリング（伝播）するのを防ぎます。これにより、イベントが意図しない他のイベントリスナーに影響を与えるのを防ぎます。


2. アップロード
ドラッグ＆ドロップで受け取ったファイルをサーバーにアップロードするための処理

fetch APIを使用してファイルをサーバーに送信
```
fetch(url, {
        method: 'POST',  // HTTPメソッドをPOSTに設定
        body: formData  // リクエストボディにFormDataを設定
    })
```

#### fetch
サーバーに対してHTTPリクエストを送信し、その結果（レスポンス）を受け取るのがfetch()の役割。
従来はXMLHttpRequestという方法が使われてきましたが、記述が複雑で分かりづらいという問題がありました。一方、fetch()はよりシンプルで直感的な書き方ができるのが特徴。

```javascript
fetch("https://example.com/api/endpoint")
  .then(response => {
    // レスポンスを処理するコード
  })
  .catch(error => {
    // エラー処理
  });
```
fetch()の引数にはアクセスしたいURLを指定します。そしてレスポンスが返ってきたら、then()に記述したコールバック関数で処理を行います。


バックエンド側でファイルを取得する
fetchでsubmitしたデータをバックエンド側で取得する。
コードは以下の通り。fetchとの整合をとるように実装する。

```
@app.route('/upload', methods=['POST'])
def upload_file():
    if 'file' not in request.files:
        return jsonify({'error': 'No file part'}), 400
    
    file = request.files['file']
    
    if file.filename == '':
        return jsonify({'error': 'No selected file'}), 400
    
    if file:
        filepath = os.path.join(app.config['UPLOAD_FOLDER'], file.filename)
        file.save(filepath)
        return jsonify({'message': 'File uploaded successfully!'}), 200
```