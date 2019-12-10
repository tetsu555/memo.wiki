・Python/Selenium
　タブで構文を分別
　chromedriverを使用することでseleniumによるブラウザの自動操作が可能

環境構築
　インポートファイルscriptフォルダもパスを通す必要がある

selenium逆引きリファレンス
　https://www.seleniumqref.com/api/webdriver_gyaku.html

pyinstaller
　実行ファイルを作成
　→1ファイルにまとめる、--onefileか-Fオプション、DLLは別途同フォルダに置くか、addオプションを使用する
　→-wで実行時にコマンドプロンプトの表示を抜かして実行
　→--onefileと-Fオプションは短縮版のオプション、--dirctoryで1ディレクトリに実行ファイルを集める
　→webドライバーは実行ファイルと同じ場所に配置しておく。プログラム内での指定は実行パスないと同じところに指定
　→コマンドプロンプトを開いてpython -Vでバージョンが出ればパス確認がOK
　→

PyAutoGui
 https://qiita.com/hirohiro77/items/78e26a59c2e45a0fe4e3

日付
 http://liibercraft.com/archives/831

　import datetime で実行日を取得
　today = datetime.date.today()

　import datetime　で実行日の1週間前後の値を取得
　today = datetime.datetime.now()
　before = datetime.timedelta(weeks=-1)
　after = datetime.timedelta(weeks=+1)
　datetime.datetime.today().microsecond#１秒以下も出る
　datetime.date.today().isoformat()#フォーマットの指定
　datetime.datetime.today().strftime("%Y/%m/%d/%H/%M/%S")#フォーマットの指定

・VBA
日付
　=TEXT(B3,"0000!/00!/00") で文字列の日付を日付形式に変換することが可能


・C#

・Filemaker

