<br>・Javaフォルダ構成
<br>src/main/java
<br>　├domain　　…処理用モデルクラス。値を格納するオブジェクト。
<br>　├page　　　…表示用モデルクラス。画面に渡す値を格納するオブジェクト。
<br>　├repository …DAOクラス。DB操作を行うクラス。
<br>　├service　　…ロジッククラス。ビジネスロジックを担当。
<br>　｜　　　　　　　必要に応じてweb、repositoryに処理を渡す
<br>　├util　　　　…共通処理クラス。文字列操作やログインチェック等。
<br>　├web　　　 …コントローラークラス。遷移のみを担当。
<br>　└App.java　…springの初動クラス。
<br>
<br>
<br>
<br>・HTML・CSS等フォルダ構成
<br>src
<br>└main
<br>　　└webapp
<br>　　　　├css　…CSS
<br>　　　　├img　…画像
<br>　　　　├js　　…JavaScript
<br>　　　　└WEB-INF
<br>　　　　　　└views
<br>　　　　　　　　├Company　…企業関連jsp
<br>　　　　　　　　├SuperUser　…スーパーユーザー関連jsp
<br>　　　　　　　　├User　　　　…ユーザー関連jsp
<br>　　　　　　　　└index.jsp
<br>
<br>
<br>・ガチャポンチームお願い事
<br>
<br>gitルール
<br>・ブランチを切って作業する
<br> 作業前にdevelopをpullして、そこからブランチを切って作業してください。
<br> ブランチ名は[feature_機能名]でお願いします。
<br> 例)feature_userLogin
<br> 作業が終わったら自ブランチにpush、githubのブラウザからpull requestをdevelopに出してください。
<br> この時点ではdevelopにマージされないので修正があればまたコミット、プッシュで反映されます。
<br> コメント内容は作業内容を簡潔明瞭に記載してください。
<br> 例)ユーザーのログイン機能を実装。DBの値に合わせてmodelクラス修正。
<br>
<br>
<br>コーディングルール
<br>・git pushの前にフォーマット
<br> コーディングが終わったらeclipse上で、
<br> ctrl + alt + j  …javadocの記載
<br> ctrl + shift + o  …importの最適化
<br> ctrl + shift + f   …フォーマット
<br> を行ってください。見やすいほうが修正が楽になります。
<br> リーダブルコードとか読んでそれ以上に手直しできるのであれば是非。
<br> javadocは処理内容と作成者は必須。それ以外は自動生成に任せていいです。
<br>
<br>・コメント多用
<br> javaのコーディングをする際、TODO、XXX、FIXMEを是非多用してください。便利なので。
<br> それぞれ
<br> TODO …必須タスク
<br> XXX  …動作するが修正が必要
<br> FIXME …できれば修正したい or 修正依頼
<br> の意味になります。
<br> 上記三ついずれか+コメントで作業の連携を図っていきましょう。
<br> 例)
<br> // TODO: ログイン時のバリデーション処理未実装
<br> // XXX: 通常処理は正常に動作するが、不正遷移をした際の動作が不安定
<br> // FIXME: 動作確認済み。コードが冗長なので共通化できるところを切り出したい。
<br> // FIXME: 正常な動作に見えるが実際はDBに反映されていない。わかる方修正お願いします。
<br>
<br>・forやifのネストは原則二重までに収める
<br> 条件分岐によってインデントが深く、複雑になることがあると思いますが、
<br> 原則二重目以降は別処理としてメソッドに切り出し読みやすさを保ってください。
<br>
<br>
<br>
<br>・ダウンロード/参考サイト
<br>＜Spring＞
<br>STS(https://spring.io/tools/sts/all)
<br>…Spring用のIDEです。操作も画面もEclipseとほぼ一緒です。
<br>
<br>＜PostgreSQL＞
<br>公式(https://www.postgresql.jp/)
<br>↑ダウンロードもここからいけます。
<br> 手順(http://lets.postgresql.jp/map/install)
<br>…MySQLよりも堅苦しいけど優秀、らしいです。
<br>
<br>＜pgAdmin3＞
<br>手順(http://www.projectgroup.info/documents/PostgreSQL/POS_000009.html)
<br>…DB操作ツールです。Windowsのほうが使いやすい。林檎信者乙。
<br>
<br>＜Git＞
<br>git book(https://git-scm.com/book/ja/v2)
<br>↑買うと高いよ！
<br>サルでも(http://www.backlog.jp/git-guide/)
<br>
<br>＜そーすつりー＞
<br>公式?(https://ja.atlassian.com/software/sourcetree/overview)
<br>…git操作ツールです。Windowsのほうが使いやすい。林檎信者乙。
<br>
<br>＜maven＞
<br>…プロジェクト管理ミドルウェアです。
<br>mavenとは(http://objectclub.jp/technicaldoc/tools/maven/maven01)
<br>手順win(http://weblabo.oscasierra.net/install-maven-32-windows/)
<br>手順mac(http://weblabo.oscasierra.net/install-maven-31-macosx-with-homebrew/)
<br>…macだと一瞬。林檎 信者歓喜。
<br>maven repository(http://mvnrepository.com/)
<br>…とりあえずお気に入り登録でもしといてください。
<br>
<br>＜lombok＞
<br>…コーディングサポートツールです。
<br>公式(https://projectlombok.org/)
<br>…超怪しいページですけど、気にせず右上の[DOWNLOAD]を押してください。
<br>lombokとは(http://codezine.jp/article/detail/7274)