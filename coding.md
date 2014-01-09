# 非同期Http通信サーバサイド PHPフレームワーク "Phate"

---

## プロジェクトコーディング

以下に基本的に作られるディレクトリの利用目的を記載します。
必要であればプロジェクトに応じて自由に拡張してください。

### controller
(モジュール名)のサブディレクトリの下に(コントローラ名).class.phpで作成してください  
httpで/(モジュール名)/(コントローラ名)/でリクエストします。  

### model
(クラス名).class.phpのファイル名で、プロジェクト内で被りの無い様に作成してください。  
（サブディレクトリを切ることも可能です）  

### database model
データベースにアクセスするためのモデルです。  
scaffoldを利用してO/Rマッパを作成する事も可能ですし、手で作ることも可能ですが、  
テーブル単位でのクラスの作成を強く推奨します。  

### view
httpのテンプレートなどを置くのに利用してください。  

### filter
InputFilter、OutputFilterを配置します。  
メンテナンスモード、ユーザIDの設定認証、再送のために用いたり、出力文字コードを変換したりなどに用いることができます。  

### exception
例外発生時の処理を記載します  

### batch
バッチプログラムを配置できます。  
Webと同型のコーディングが行えることと設定ファイルを共有できることが長所となります。  

### data
データ配置用のディレクトリです。  
アップロードの一時ファイルやtemplateのキャッシュファイルを配置するなど目的に使えます  

### test
ディレクトリの階層が若干異なりますが、テスティングフレームワーク機能です。  
もちろん他にも適宜必要に応じてディレクトリの作成やautoloadの設定を行えます。  

---

## controller

ControllerはModelやViewとの橋渡し的な役割を担う部分で、  
処理やビジネスロジック自体はModelに記載する形となります。  

PhateControllerBase(CommonController)クラスを継承して作成してください  

httpリクエストが行われ、dispatcherにて展開されると、  
InputFilterを通したあとControllerに処理が渡ります。  

http://xxx.xxxxxx.xxx/module/Index/  
のリクエストは、  
project/プロジェクト名/controllers/module/IndexController.class.php  
のファイルをincludeしたあと、IndexControllerクラスのインスタンスを生成します。  
インスタンスでは  
__construct()  
↓  
initialize()(準備処理)  
↓  
validate()(値精査) → validateエラーの場合は validatorError  
↓  
execute()(実実行)   
の順に実行されます。  

通常通り実行されればこのあとOutputFilter処理、出力処理をしプログラムは終了します。  
途中で例外が発生しクラスの外に投げられると、フレームワークは処理を中断し例外処理を行います  
（PhatekillException→プログラム中断、PhateRedirectException→出力なしRedirect、等）  

出力はexecuteの中でrendererを使って行うことを推奨します。  


## model

MVCモデルにおけるModelの担う部分は非常に広範囲ですので、  
特に実実装を自由に行なっていただければと思います。  
（主にはビジネスロジックを処理するクラス群を機能単位などで作成するかと思われます。）  

PhateModelBaseを継承して作成してください。  

一般的にここの下を設定ファイルでAutoload対象にしておけば、  
クラスがコールされた時にファイルがロードされます。  

ファイル名は(クラス名).class.phpとしてください。  

データベースの操作、データベースのカラムに対応する定数などは、  
次に紹介するdatabase modelで作成することを推奨します。  


## database model  

modelの下にdatabaseといったディレクトリを作成し、  
そこにテーブル別にモデルを作成することを推奨します。  

ModelというとDatabaseAccessObjectを表し、  
Controllerにビジネスロジックを記載していた時代もありますが、  
本フレームワークではモデルを2層にすることを推奨しています。  

scaffoldingでo/r-mapperが自動生成できますが、  
shardingされたDBに対する配慮などは不十分なので、  
適宜継承クラスにてoverrideによる修正を行なってください。  

なお、scaffoldの利用の仕方は  

```scaffold database (プロジェクト名)_orm.yml```

とすると、データベースからリバースエンジニアリングしてO/R-Mapperを作成します  

作られるファイルはo/rMapperの継承クラス(プロジェクト名)(テーブル名)Orm.class.phpと  
データベースを操作するクラス(プロジェクト名)(テーブル名)Peer.class.phpの2種類があります。  
Ormクラスでは主にget系のメソッドの追加・オーバーライド（例えば体力の計算など）や  
save,delete,logicDeleteメソッドのオーバーライド（DB操作時にkey-valueの操作も行う、など）のコードを書くことがあります。  
PeerクラスではDBを操作するメソッド、それに伴うkey-valueの管理などを実装します。  
また、DB内のカラムの（TYPEなど）意味について、  
ここにconstを作成しておくこともコーディングによるストレスを軽減することになると思われます。  
データベースの構成を変更し、再度scaffoldを実行した場合、  
ormBaseディレクトリの下(xxxxOrm.class.phpの先祖)が上書きされるだけのため、  
クラスに記述したコードには影響がありません(コチラは逐次コードを記述してください)  


### O/RMapper

O/RMapperオブジェクトはデータベースの一行が一オブジェクトになっているイメージのクラスです。  
(symfonyのDoctrine、RailsのActiveRecordにあたります)  

scaffoldingにて構成されるファイルは最初は/model/databaseディレクトリ以下、  
以降修正については/model/database/ormBase以下のファイルが修正されます。  
（つまり、拡張する際には/model/databaseのクラスに記入し、/model/database/ormBase以下のファイルは変更しないでください）  

O/Rmapperモデルには以下のメソッドが用意されています。  


    PhateORMapperBase::get[PascalCaseのカラム名 ex. getName,getId]() ...カラムデータの取得  
    PhateORMapperBase::set[PascalCaseのカラム名 ex. setName,setId]() ...カラムデータの設定  
    PhateORMapperBase::save(PhateDBO　$dbo) ...対象行に対するinsert/update文の発行(modified,createdカラムは自動更新されます)  
    PhateORMapperBase::delete(PhateDBO　$dbo) ...対象行に対するdelete文の発行  
    PhateORMapperBase::logicDelete(PhateDBO　$dbo) ...対象行に対してdeletedカラムを1にupdateする  
    PhateORMapperBase::toArray() ...対象行をFETCH_ASSOCした時と同様の連想配列を返す  
    PhateORMapperBase::hydrate(Array $row) ...オブジェクトに連想配列("SELECT *"してFETCH_ASSOCした形式)の値を設定します  
    PhateORMapperBase::find({pkeys..}[,$shardId][,PhateDBO $dbo]) ...主キーを基にしてデータベースからオブジェクトを設定します  

※特別なカラム  
O/RMapperを使って処理を行う際、以下の名前のカラムがある場合は例外的に自動的に処理されます  

"created":insert時にリクエストされた時間(Datetime)で更新される  
"modified":insert,update時にリクエストされた時間(Datetime)で更新される  
"deleted":logicDelete実行時に1にupdateされる  

※～Peerクラス  
O/Rマッパを始め、テーブルを扱う共通クラスです。  
scaffoldingしなおしても上書きはされません（スキーマ変更時は手で修正してください）  
例  


    <?php  
    class TestTestPeer
    {
        const MEMCACHE_KEY = 'hogehoge_';
        const MEMCACHE_KEY_TYPE = 'hogehoge_type_';
        const TYPE_ITEM = 1;
    
        public static function retrieveByPk($userId, PhateDBO $dbh = null)
        {
            $memcacheKey = self::MEMCACHE_KEY . $userId;
            if ($rtn = PhateMemcache::get($memcacheKey)) {    // <<< add for using memcache
                return $rtn;
            }
            if (is_null($dbh)) {
                $forUpdateClause = '';
                $dbh = PhateDB::getInstance('common_master');
            } else {
                $forUpdateClause = ' FOR UPDATE ';
            }
            $params = array($userId);
            $sql = 'SELECT * FROM test WHERE game_user_id = ? ' . $forUpdateClause;
            if (($row = $dbh->getRow($sql, $params)) === false) {
                return false;
            }
            $obj = new TestTestOrm();
            $obj->hydrate($row);
            PhateMemcache::set($memcacheKey, $obj);    // <<< add for using memcache
            return $obj;
        }
    
        public static function deleteMemcache(TestTestOrm $obj)
        {
            PhateMemcache::delete(self::MEMCACHE_KEY . $obj->getUserId);
            PhateMemcache::delete(self::MEMCACHE_KEY_TYPE . $obj->getTypeId);
        }
    
        public static function getByTypeId($typeId, PhateDBO $dbh = null)
        {
            $memcacheKey = self::MEMCACHE_KEY_TYPE . $typeId;
            if ($rtn = PhateMemcache::get($memcacheKey)) {
                return $rtn;
            }
            if (is_null($dbh)) {
                $dbh = PhateDB::getInstance('common_master');
            }
            $params = array(':TYPEID' => $typeId);
            $sql = 'SELECT * FROM test WHERE type_id = :TYPEID ';
            if (($list = $dbh->getAll($sql, $params)) === false) {
                return false;
            }
            $rtn = array();
            foreach ($list as $row) {
                $obj = new TestTestOrm();
                $obj->hydrate($row);
                $rtn[] = $obj;  
            }
            PhateMemcache::set($memcacheKey, $rtn);
            return $rtn;
        }
    
    }


※～Ormクラス  

O/Rマッパの継承クラスです。  
主にはオーバーライドして処理を追加する利用法があります。  
（他には計算式を入れて仮想カラムを追加するなどの処理もできます）  
scaffoldingしなおしても上書きはされません（スキーマ変更時は手で修正してください）  
例  

    <?php  
    class TestTestOrm extends TestTestOrmBase
    {
        public function save($dbh = null)
        {
            TestTestPeer::deleteMemcache($this);
            parent::save($dbh);
        }
    }


## view

表示をするためのtemplateなどを配置する事を目的としたディレクトリです。  
controller内、model内、などで読み込むテンプレートを指定し、レンダラーに渡すことを想定しています。  

スマートフォン向け・フィーチャフォン向け・デバイスの画面サイズ別・など、  
詳細区分は実装に合わせて作成してください。  


## filter
ひとくくりにしていますが、
InputFilterとOutputFilterの二種類があります。
configによって設定された順番に実行されます。

### InputFilter
リクエストをコントローラに渡す前にかけるfilterです。  
認証やメンテナンス、リクエストパラメータの変換などをここに実装することができます  
また、ユーザデータの取得など、環境などに一切依存しない共通処理をここで行うこともできます。  

PhateInputFilterBaseを継承して作成してください。  

### OutputFilter

出力前に出力するものに対してかけるfilterです。  
再送用にデータをキャッシュに保持したり、デバイスによって出力文字コードを変換するなどにも使えます。  
出力情報のログを残す場合にも使えます。  

PhateOutputFilterBaseを継承して作成してください。  


## exception

ThrownExceptionクラスを配置すると、httpリクエストで例外が発生した場合の処理をプロジェクト単位で設定できます。  

例

    <?php  
    class ThrownException extends PhateThrownExceptionBase  
    {  
        public function execute(Exception $e)  
        {  
            if ($e instanceof PDOException) {  
                (real process) 
            }  
            exit();  
        }  
    }  


## batch

バッチ処理を別プログラムとして実装することも可能ですが、  
ライブラリや設定ファイルの共通化による作成者・運用者への負荷軽減が目的です。  

Loggerによる処理経緯の出力などにも利用できます。  

バッチファイルは  
    
    #!/usr/bin/php
    <?php
    ini_set('display_errors', 0);
    
    // application name
    define('PROJECT_NAME', 'FwTest');
    // debug OnOff
    $debug = true;
    /**
     * real code
     */
    try {
        // Include Core
        include(realpath(dirname(__FILE__) . '/../phate/base') . '/PhateCore.class.php');
        $instance = PhateCore::getInstance(PROJECT_NAME, $debug);
        $instance->doBatch('DummyBatch');
    } catch (Exception $e) {
        if ($debug) {
            var_dump($e);
        }
    }

の様に作られることを想定しています。  
この場合FwTestプロジェクト内の/batch/DummyBatch.class.phpがロードされ、  
DummyBatchクラスの  


    initialize()メソッド  
     ↓  
    execute()メソッド  

の順に実行されます  
Batch用のクラスはPhateBatchBase(CommonBatch)を継承して作成してください。  


## data

プロジェクトのプログラムが動く際にデータを配置するためのディレクトリです。  
アップロードの一時ファイルやtemplateEngineのキャッシュファイルを配置する、証明書ファイルの配置など、  
自由な目的に使ってください。  


## test

テスティングフレームワークとしてとりあえずPHPUnit の利用を推奨します。  

PHPUnitは通常Classの単体テストに用いられますが、  
webアプリでの開発ではクラス仕様書が精密に切られているケースがほぼなく、  
開発者が機能全体を担当するケースが多いので、  
テスト方法は機能単位での振る舞い駆動を推奨します。  

TDDは固定された開発者が継続開発案件を手がける際に非常に有用ですが、  
一方テストコードの記述・メンテナンスにはコード自体を書くより工数がかかってしまうことも稀ではありません。  
利点と功罪についてはここでは述べませんが、  
ソーシャルゲームなどの案件をチーム開発する際には非常に有用なツールとなりえます。  

一つのおすすめの方法としては、  
construct,initializeでデータベースの初期化・条件付け等を行い、  
テスト内でAPIに対してHTTPリクエストを送信し、  
戻り値やDBの値を取得しをassertする。  
そしてteerdownで後かたづけするという形です。  
(CommonTest.phpなど先祖を作っておくと便利です。  
ただしincludeするとAllGreenを見るためには弊害がある場合もありますが・・・)  

データを操作するので本番データが基本となるDB上でテストコードを実行することは難しいですが、  
これによりクライアントサイドからのリクエスト時の振る舞いの確認をすることができます。   
（通常API通信仕様は確定されていて仕様書があると思われますので、確認がしやすいと思います）  
