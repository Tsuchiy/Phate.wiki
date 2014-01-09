# 非同期Http通信サーバサイド PHPフレームワーク "Phate"

---

## 設定ファイル

記述形式はyamlです。
configディレクトリの下に配置します。

ルートディレクティブがall:の物がデフォルトで読み込まれますが、
サーバの環境変数
(serverの環境変数"(プロジェクト名(大文字))_ENV"が設定されている場合はそちらが優先されます、
設定されていない場合はserverEnv/status.confをcatしてみてください)
のディレクティブの値で上書きされます。

debugモードがfalseの場合、設定ファイルの内容はcache内のファイルに吐き出され次回からこれを読み込みます。
設定ファイルを変更しても反映されない場合は確認してください。


```各ファイルで"%%CONTEXT_ROOT%%"と記載するとcontext rootディレクトリの絶対パスに置き換わります。```

---

## 主設定ファイル

```ファイル名：(プロジェクト名).yml```

内容

    all:
      DEBUG: true(環境によりdebugモード変えたい場合、上書きします)
      BASE_URI: (サーバのドキュメントルートのURI)
      AUTOLOAD:
        - %%CONTEXT_ROOT%%/phate/phate/renderers/
        - %%CONTEXT_ROOT%%/project/test/models/
          #（クラスのオートローダに追加したいパスを記述してください）
      FILTER:
        INPUT:
          - MaintenanceFilter
          - AuthFilter
          #（入力の前処理用フィルタ、上から順に実行されます）
        OUTPUT:
          - EmojiFilter
          #（出力の前処理用フィルタ、上から順に実行されます）
      LOGGER:
        load_yaml_file: test_logger.yaml（ロガーに関する設定ファイル名）
      DATABASE:
        load_yaml_file: test_database.yml（DBサーバに関する設定ファイル名）
      MEMCACHE:
        load_yaml_file: test_memcache.yml（memcachedサーバに関する設定ファイル名）
      MAINTENANCE:
        load_yaml_file: test.yml (メンテナンスモードに入れるかをチェックするファイル名です)
      TIMER:
        TIMEZONE: Asia/Tokyo（datetime.timezoneとPhateTimerに利用するタイムゾーン）
        APPLICATION_RESET_TIME: 00:00:00（ログインボーナスなどのリセット時間）
      REDIS:
        load_yaml_file: test_redis.yml（redisサーバに関する設定ファイル名）
      MBGA:
        load_yaml_file: test_mbga.yml(mbgaに関するパラメータ設定)
      TEMPLATE:
        cache_dir: (templateエンジンのキャッシュ指定ディレクトリ)


## Logger設定ファイル

```ファイル名：主設定ファイルで指定したファイル名```


    all:
      # DEBUG:1 | INFO:2 | WARNING:4 | ERROR:8 | CRITICAL:16
      debug_logging_level: 31(debugモード時に取得するログレベルをビット演算してください)
      normal_logging_level: 28(非debugモード時に取得するログレベルをビット演算してください)
    
      DEBUG:(debugレベルのログ出力先)
        log_file_path: (ログファイルを記述するパス、Apacheユーザが書き込める必要があります)
        log_file_name: (ログファイル名)
      INFO:(infoレベルのログ出力先)
        log_file_path: (ログファイルを記述するパス、Apacheユーザが書き込める必要があります)
        log_file_name: (ログファイル名)
      WARNING:(warningレベルのログ出力先)
        log_file_path: (ログファイルを記述するパス、Apacheユーザが書き込める必要があります)
        log_file_name: (ログファイル名)
      ERROR:(errorレベルのログ出力先)
        log_file_path: (ログファイルを記述するパス、Apacheユーザが書き込める必要があります)
        log_file_name: (ログファイル名)
      CRITICAL:(criticalレベルのログ出力先)
        log_file_path: (ログファイルを記述するパス、Apacheユーザが書き込める必要があります)
        log_file_name: (ログファイル名)
      FATAL:(PHPエラーのログ出力先)
        log_file_path: (ログファイルを記述するパス、Apacheユーザが書き込める必要があります)
        log_file_name: (ログファイル名)
      XXXX:(カスタムログの設定、適当な文字列)
        log_file_path: (ログファイルを記述するパス、Apacheユーザが書き込める必要があります)
        log_file_name: (ログファイル名)
      FLUENTD:(fluentロガーにログを送ります)
        SOCKET: (ex. unix:///var/run/td-agent/td-agent.sock)
        HOST: (ex. localhost)
        PORT: (ex. 24224)


## Database設定ファイル

```ファイル名：主設定ファイルで指定したファイル名```


    all:
      common_master:(←namespace)
        sharding: false(シャーディングしていない場合)
        host: commonDb(ホスト名)
        port: 3306（ポート名）
        dbname: commonData(データベース名)
        user: home(ユーザ名)
        password: page(パスワード)
        read_only: false(読み込みのみか)
        persistent: true(コネクションプーリングするか)
      shard_user_master:(namespace:shardingしてある場合)
        sharding: true(shardingしている場合)
        servers:
          shard1_master:(←サブのnamespace)
            host: shardDb1(ホスト名)
            port: 3306（ポート名）
            dbname: shardUserData(データベース名)
            user: hoge(ユーザ名)
            password: huga(パスワード)
            read_only: false(読み込みのみか)
            persistent: true(コネクションプーリングするか)
          shard2_master:(←サブのnamespace)
            host: shardDb2(ホスト名)
            port: 3306（ポート名）
            dbname: shardUserData(データベース名)
            user: haga(ユーザ名)
            password: huga(パスワード)
            read_only: false(読み込みのみか)
            persistent: true(コネクションプーリングするか)


## memcache設定ファイル

```ファイル名：主設定ファイルで指定したファイル名```


    all:
      common:(←namespace)
        default_prefix: (memcacheにキーを登録する際にprefixが付与されます)
        default_expire: (expireを指定しない場合、この値が設定されます)
        server:
          - 
            host: mc1(ホスト名)
            port: 11211(ポート)
          - 
            host: mc2(第二候補のホスト名)
            port: 11211(ポート)


## redis設定ファイル

```ファイル名：主設定ファイルで指定したファイル名```


    all:
      default_server: (namespace)
        host: redis1(ホスト名)
        port: 6379(ポート名)


## o/r-mapper scaffold用設定ファイル

```ファイル名：任意```


    project_name: (プロジェクト名)
    common_master: (←データベースのnamespace)
      slave_name: common_slave(slaveデータベースのnamespace)
      sharding: false
      tables: 
        - （対象テーブルを配列に記述）
          table_name: userData(テーブル名)
          read_only: false(更新対象にないテーブルはslave/memcacheを参照しに行くようにクラスが生成されます)

## mbga設定ファイル

```ファイル名：主設定ファイルで指定したファイル名```


    all:
      application_id: (アプリケーションID)
      consumer_key: (mbgaのアプリケーション画面より)
      consumer_secret: (mbgaのアプリケーション画面より)
      sp_api_baseurl: http://sb.sp.app.mbga.jp/api/restful/v1 (スマホweb用RestfulAPIのbaseUrl)
      sp_social_baseurl: http://sb.sp.mbga-platform.jp/social/api/restful/v2 (スマホweb用SocialRestfulAPIのbaseUrl)
      sp_url_baseurl: http://g12016849.sb.sp.pf.mbga.jp/ (スマホweb用アンカーリンク作成用のbaseUrl)
      fp_api_baseurl: http://sb.app.mbga.jp/api/restful/v1 (ガラケーweb用RestfulAPIのbaseUrl)
      fp_social_baseurl: http://sb.app.mbga.jp/social/api/restful/v2 (ガラケーweb用SocialRestfulAPIのbaseUrl)
      fp_url_baseurl: http://sb.pf.mbga.jp/12016849 (ガラケーweb用アンカーリンク作成用のbaseUrl)
      pc_api_baseurl: http://app.sb.mbga-platform.jp/social/api/restful/v2 (PC-web用RestfulAPIのbaseUrl)
      pc_social_baseurl: http://app.sb.mbga-platform.jp/social/api/restful/v2 (PC-web用SocialRestfulAPIのbaseUrl)
      pc_url_baseurl: http://sb.yahoo-mbga.jp/12016849 (PC-web用アンカーリンク作成用のbaseUrl)


## Apple設定ファイル

```ファイル名：主設定ファイルで指定したファイル名```


    all:
      host: (appleAPIのURL)
      ca_path: (ca証明書のパス)
      ca_info: (ca証明書ファイル)
      ssl_cert: (ssl証明書の場所)
      ssl_cert_password: (ssl証明書のパスフレーズ)



