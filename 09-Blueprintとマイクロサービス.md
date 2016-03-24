これから記述する内容は flask フレームワークの真髄とも言える Blueprint の概念です。

flask は基本的にマイクロフレームワークであり、モノリシックな大きいアプリケーションを作るフルスタックフレームワーク
ではありません。しかしながら、モジュール化されたマイクロサービスを組み合わせる事で、
大規模なアプリケーションを構築するための手段が用意されています。
そのモジュール化されたマイクロサービスが Blueprint です。

Blueprint は　　Flask オブジェクトの雛形になるようなもので、 Flask が持っているメソッドをすべて
持っているとは限りません。しかしながら基本的なルーティングに関しては備えているので、
Blueprint モジュールでルーティングの設定、 DB のモデルスキーマの設定、 テンプレートの記述
などが可能です。

例えば、次のような記述の仕方をします。
```
    application/
      |- app.py
      |- micro/
          |- __init__.py
```

```
# micro/__init__.py
from flask import Blueprint

micro = Blueprint('micro', __name__, url_prefix='/micro')

@micro.route('/')
def attachement():
    return 'this is micro service (/micro)'
```

```
# app.py
from flask import Flask
from micro import micro

if __name__ == '__main__':
    app.register_blueprint(micro)
    app.run(host='0.0.0.0')
```

しかし、 Blueprint の真髄は関心事を完全に分離できることにあります、このマイクロアプリケーションを別サービスとして切り出してしまいましょう。
理想的には、 gitで別リポジトリで管理された Blueprint をメインの Flask アプリケーションに pip コマンドで取り込む
ことができれば、完全なサービスの使い回しができる事になります。再利用の際は上記の register_blueprint 関数を呼び出す
だけです。