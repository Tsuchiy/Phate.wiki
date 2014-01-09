# 非同期Http通信サーバサイド PHPフレームワーク "Phate"

---


## 基本ライブラリ

以下のライブラリが基本のものとして用意されています。


    PhateLogger ... (Logを残したい)
    PhateTimer ... (システム時間を取得したい)
    PhateHttpRequest ... (リクエストに関する情報を取得したい)
    PhateHttpResponseHeader ... (レスポンス情報を制御したい)
    PhateDB(Database) ... (データベースを扱いたい)
    PhateMemcached(libmemcached) ... (memcacheを扱いたい)
    PhateRedis(redis) ... (Redisを扱いたい)
    PhateMbga(モバゲー) ... (mbgaのAPIを使いたい)
    PhateApple(iTunes) ... (Apple関連のサービスを使いたい)
    PhateGoogle ... (google関連のサービスを使いたい)
    PhateFluentd ... (Fluentdに出力したい)

---


## PhateLogger

ログを出力します


    PhateLogger::debug($string) ..debugログ出力
    PhateLogger::info($string) ..infoログ出力
    PhateLogger::warning($string) ..warningログ出力
    PhateLogger::error($string) ..errorログ出力
    PhateLogger::critical($string) ..criticalログ出力

その他、マジックメソッドによってカスタムのエラーレベルでのログが出力できます。  
ex. PhateLogger::hoge('huga');  
(この場合、設定ファイルにHOGEディレクティブが必要です)  


## PhateTimer

リクエストされた時点で初期化されるTimerです。
処理時間などのラグが発生する可能性があることなどから、
ログやDBへの出力はこのPhateTimerの時間を利用することを推奨します。

また、タイムロケールに合わせた出力や2つの時間の時差を取得することもできます。


    PhateTimer::getDateTime($unixTimeStamp=null) ..生成された（引数で指定されたunixtimestamp）時点の時刻を"Y-m-d H:i:s"形式で取得出来ます
    PhateTimer::getDate($unixTimeStamp=null) ..生成された（引数で指定されたunixtimestamp）時点の時刻を"Y-m-d"形式で取得出来ます
    PhateTimer::getWeekDate($unixTimeStamp=null) ..生成された（引数で指定されたunixtimestamp）時点の曜日(0:日曜日～6:土曜日)を取得出来ます
    PhateTimer::getTimeStamp($timestring=null) ..生成された（引数で指定された"Y-m-d H:i:s"）時点のunixTimeStampを取得出来ます
    PhateTimer::getDateTimeDiff($toTimeString, $fromTimeString=null) ..生成された（引数で指定された"Y-m-d H:i:s"）から引数で渡された"Y-m-d H:i:s"までの日/時間/分/秒を配列で取得出来ます


## PhateHttpRequest

HTTPリクエスト情報を取得/設定し、各モデルやコントローラ間で引き回すのに使用します。


    PhateHttpRequest::getRemoteAddr() ...相手のRemoteAddressを取得します
    PhateHttpRequest::getRequestParam($key = null) ...Requestパラメータを取得します
    PhateHttpRequest::setRequestParam($key, $value) ...Requestパラメータを設定します
    PhateHttpRequest::getHeaderParam($key = null) ...Requestヘッダパラメータをを取得します
    PhateHttpRequest::getCalledModule() ...リクエスト時にコールされたModule名を取得します
    PhateHttpRequest::getController() ...リクエスト時にコールされたController名を取得する
    PhateHttpRequest::setDeviceCode($code) ...コールされたリクエストのDeviceコードを設定する
    PhateHttpRequest::getDeviceCode($code) ...コールされたリクエストのDeviceコードを取得する
    PhateHttpRequest::setUserId($userId) ...ユーザIDを設定する
    PhateHttpRequest::getUserId() ...ユーザIDを取得する


## PhateHttpResponseHeader

出力に際し、HTTP情報を制御するのに利用します。


    PhateHttpResponseHeader::sendResponseHeader() ...設定されたResponseヘッダを出力します（標準出力の前にコールします）
    PhateHttpResponseHeader::setHttpStatus($statusCode) ...出力するHTTPステータスを設定します
    PhateHttpResponseHeader::getLogicalErrorCode() ...論理エラーをやり取りする際に出力予定の論理エラー(Response-Code)を取得します
    PhateHttpResponseHeader::setLogicalErrorCode($statusCode) ...論理エラーをやり取りする際に出力予定の論理エラー(Response-Code)を設定します
    PhateHttpResponseHeader::setContentType($contentType) ...出力するContent-Typeを設定します
    PhateHttpResponseHeader::setRedirectUrl($url) ...これが設定されていると、標準出力を行わず指定のURLへリダイレクトが行われます。
    PhateHttpResponseHeader::setResponseHeader($key, $value) ...レスポンスのhttpヘッダに"$key: $value"の項目を設定します


## PhateDB

Phate内でMySQLのinnoDBデータベースを扱うためのライブラリです。


### PhateDB

使用法:


    $dbhandle = PhateDB::getInstance(namespace);
    $shardDbhandle = PhateDB::getInstanceByShardId(namespace, shardId);
    $numOfShard = PhateDB::getNumberOfShard(namespace);

PhateDBOオブジェクト(PDOオブジェクトを継承し、いくつかのメソッドを加えたもの)が取得出来ます。  
名前空間の解決はdatabase設定ファイルによって行われます。  
一度コネクトしたオブジェクトはインスタンスプールに保存されますので、  
同じ名前空間に対して複数ののインスタンスを張りに行くことはありません。  
コネクションプーリングを使用する際は、DB側のコネクション溢れと、  
timeoutによる"Mysql server has gone away"エラーに気をつけてください。  


### PhateDBO

PDOオブジェクトを継承し、いくつかのメソッドを加えたものです。  
PearDBのようにgetRow,getAll,getOne,getColなどのメソッドが利用できます。  
また、通常のPDOオブジェクトとしても利用できます。  
多重トランザクションに対応していますので、beginTransactionされた回数だけcommit(またはrollBack)した時点で、  
はじめてcommit(rollBack)が有効になります。  

使用例：


    $dbh = PhateDB::getInstance('common_master');
    $sql = 'select * from user_data where user_id = ?';
    $userId = 1;
    $row = $dbh->getRow($sql,array($userId));
    
    $sql = 'select * from user_data where user_id = :USERID';
    $userId = 1;
    $row = $dbh->getAll($sql,array(':USERID' => $userId)); 
    
    $dbh->beginTransaction();
    
    $dbh2 = PhateDB::getInstanceByShardId('shard_user_master', ShardIdManager::getShardId($userId));
    $dbh2->beginTransaction();
    try {
        (process...)
        $dbh2->commit();  
        $dbh->commit();  
    } catch(Exception $e) {
        $dbh2->rollBack();
        $dbh->rollBack();
    }


## PhateMemcache

PHPのMemcachedライブラリを基にmemcachedサーバを利用するライブラリです  


    PhateMemcache::set($key, $value, $expiration = NULL, $namespace = 'default') ...名前空間のmemcacheサーバにkey-valueをセットします。
    PhateMemcache::setMulti(array $item, $expiration = NULL, $namespace = 'default') ...名前空間のmemcacheサーバに配列化されたkey-valueをセットします。
    PhateMemcache::get($key, $namespace = 'default') ...名前空間のmemcacheサーバのkeyからvalueを取得します。
    PhateMemcache::getMulti(array $keys, $namespace = 'default') ...名前空間のmemcacheサーバの複数のkeyからvalueを取得します。
    PhateMemcache::delete($key, $namespace = 'default') ...名前空間のmemcacheサーバのkeyを消去します。
    PhateMemcache::deleteMulti(array $keys, $namespace = 'default') ...名前空間のmemcacheサーバの複数のkeyを消去します。

実際のmemcached上でのkeyは設定ファイルのdefault_prefixがついた状態であることに注意してください。  
また、複数台memcacheサーバを指定していると、一台目に接続できないときに2台目に接続に行きますが、  
疎通確認のタイムアウトが長く設定されていると、その分プログラムは待たされます。  


## PhateRedis

設定ファイルから名前空間を解決し、コネクトしたphpredisオブジェクトを取得します。
(本家phpredisは https://github.com/nicolasff/phpredis )


    PhateRedis::getInstance(String $namespace) ..接続済みphpredisオブジェクトを取得します

使用法：


    $redis = PhateRedis::getInstance('redis_common');
    $redis->zAdd($key, $score, $member);


## PhateMbga

MbgaのRestfulAPIを使用するためのクラス。
Proxy,Trusted通信機能などを内包


    PhateMbga::getApplicationId() ..アプリケーションIDを取得する
    PhateMbga::getConsumerKey() ..コンシューマキーを取得する
    PhateMbga::getConsumerSecret() ..コンシューマシークレットを取得する
    PhateMbga::makeLinkUrl(string $url) ..$urlをgadget越しのリンクに加工する
    PhateMbga::gadgetValidate() ..リクエストのOAuthが正当か評価する
    
    PhateMbga::makeTextData(string $textDataGroupName) ..TextDataGroupを作成する、頻繁には使わないはず
    PhateMbga::deleteTextData(string $textDataGroupName) ..TextDataGroupを削除する、頻繁には使わないはず
    PhateMbga::getTextData(array $ids, string $textDataGroup) ..テキストを取得する
    PhateMbga::setTextData(string $textData, string $textDataGroup) ..テキストを登録する
    PhateMbga::deleteTextData(array $ids, string $textDataGroup) ..テキストを削除する
    PhateMbga::hasNGWord(string $textData) ..NGワードが含まれている場合はtrueを返す
    PhateMbga::getPeople([string $userId]) ..ユーザ情報を取得する、$userId省略時はログインユーザ自身
    PhateMbga::getFriends(\[\[int $count], int $statIndex]) ..mbgaサイトでの友だちの情報を取得する
    PhateMbga::getAvatar(array $idArray [,$size [,$view]]) ..AvatarのURLを取得する
    PhateMbga::isOnBlackList(string $fromUserId, string $toUserId) ..fromUserがtoUserをブラックリストに登録していたらtrue
    PhateMbga::registerPayment(string $callbackUrl, string $finishUrl, PhateMbgaPaymentEntryObject $obj) ..購入リクエストを作成し、urlとpaymentIdを返却する
    
    PhateMbgaPaymentEntryObject ..payment処理時用アイテム情報


## PhateApple

Apple関連の処理をします
(拡張予定:apns-phpの組み込みなど？)


    PhateApple::verifyReceipt($receipt) ..レシートを確認する/不正な場合false


## PhateGoogle

(未実装)


## PhateFluentd

Fluentdに出力をします

設定ファイル
Logger用の設定ファイルにFLUENTディレクティブを記載してください

    FLUENT:
      SOCKET: ("unix:///var/run/td-agent/td-agent.sock")
      HOST: ("localhost"など)
      PORT: (httpの場合通信ポート)

メソッド


    PhateFluentd::post($tag, array $data) ..Fluentdにログを出力する

