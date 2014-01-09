# 非同期Http通信サーバサイド PHPフレームワーク "Phate"

---

## レンダラ

以下のレンダラが基本のものとして用意されています。


    PhatePureRenderer ... (標準出力する)  
    PhateMsgPackRenderer ... (データをmsgpackでシリアライズしバイナリ出力する)  
    PhateTwigRenderer ... (twigテンプレートエンジンを使い出力する)  

---


## PhatePureRenderer


第一引数の内容をそのまま出力します。  
PHPなのでbinaryを出力することもできます。  

例


        $content = file_get_contents('http://xxxxxxxxx/img/xxx/xxx.gif');
        PhateHttpResponseHeader::setContentType('image/gif');
        $renderer = new PhatePureRenderer();
        $renderer->render($content);


## PhateMsgPackRenderer

配列・クラス等をMsgpackでシリアライズして、バイナリとして出力します。  
例  


        $rtn = array('userId' => 1);
        $renderer = new PhateMsgPackRenderer();
        $renderer->render($rtn);


## PhateTwigRenderer

Twigを用いてレンダリングし、出力します。  
( http://twig.sensiolabs.org/ )  

メソッド  


    addFunction(DataTag $obj)  ... Htmltemplateにカスタム関数を追加する
    setHeader($templateFile, $params) ...ページの上部にこのtemplateを追加するようになります。
    setFooter($templateFile, $params) ...ページの下部にこのtemplateを追加するようになります。
    renderer($templateFile, $param) ...ページの内容としてこのtemplateを使用し、出力します。

例


        $headerTplFile = CHITOSE_PROJECT_VIEWS_DIR . '/templates/common/header.tpl';
        $footerTplFile = CHITOSE_PROJECT_VIEWS_DIR . '/templates/common/footer.tpl';
        $tplFile = CHITOSE_PROJECT_VIEWS_DIR . '/templates/test/twigTemplate.tpl';

        $users = array('Taro','Jiro','Hanako','George');
        $param = array('userId' => 99999 ,'aaa' => '?&!_|', 'users' => $users);
        $renderer = new PhateTwigRenderer();
        $renderer->setHeader($headerTplFile, array());
        $renderer->setFooter($footerTplFile, array());
        $renderer->render($tplFile, $param);


