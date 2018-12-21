![Black Hat Arsenal](https://raw.githubusercontent.com/toolswatch/badges/master/arsenal/asia/2018.svg?sanitize=true)  

![gyoithon's logo](https://github.com/gyoisamurai/GyoiThon/raw/master/img/gyoi_logo.png)  

# **GyoiThon (ギョイソン)**  
**Next generation penetration test tool**  

## 過去の発表
* 2018年01月25日:[JANOG41](https://www.janog.gr.jp/meeting/janog41/program/sp5sts)
* 2018年03月23日:[Black Hat ASIA 2018 Arsenal](https://www.blackhat.com/asia-18/arsenal/schedule/index.html#gyoithon-9651)
  * [handout](https://github.com/gyoisamurai/GyoiThon/blob/master/handout/BHA2018_handout.pdf)
* 2018年08月12日:[DEFCON26 DemoLabs](https://www.defcon.org/html/defcon-26/dc-26-demolabs.html#GyoiThon)
  * [slide](https://github.com/gyoisamurai/GyoiThon/blob/master/handout/DEFCON26_slide.pdf)
  * [handout](https://github.com/gyoisamurai/GyoiThon/blob/master/handout/BHUSA2018_handout.pdf)
* 2018年10月24日:[OWS in CSS2018](https://www.iwsec.org/ows/2018/)
  * [slide](https://www.slideshare.net/babaroa/oss-120683489)
* 2018年11月03日:[AV TOKYO 2018 HIVE](http://ja.avtokyo.org/avtokyo2018/event)
* 2018年12月22日-23日:[SECCON 2018](https://2018.seccon.jp/seccon/yorozu2018.html)  

## ドキュメント
* [Installation](https://github.com/gyoisamurai/GyoiThon/wiki/Installation/)
* [Usage](https://github.com/gyoisamurai/GyoiThon/wiki/Usage/)
* [Demonstration](https://www.youtube.com/watch?v=cFgyBJuYQQ4)

## Slack
 * [https://gyoithon.slack.com](https://gyoithon.slack.com)  
 [GyoiThon Slackへの参加!!](https://docs.google.com/forms/d/e/1FAIpQLSeuT-HNF-geek1IM3qBWViTVJbLUr3GZR2Hzuow30734X70gw/viewform)  

## 概要
GyoiThonはWebサーバのIntelligence Gatheringに特化したツールである。  

GyoiThonは**リモート**から対象のWebサーバにアクセスし、サーバ上で稼働している**製品（CMS, Webサーバソフトウエア, Framework, Language等）を特定**する。そして、製品に関連するCVE番号を列挙する。また、**Metasploit連携で特定した製品に関するExploitを実行**することも可能である。これらの行為を**全自動で実行**する。GyoiThonの主な特徴は以下のとおり。  

 * リモートアクセス/全自動  
   GyoiThonは**リモートアクセスのみ**で対象Webサーバの情報を**全自動**で収集可能である。  
   あなたがすべきことは、対象FQDN（またはIPアドレス）の用意と、GyoiThonを1回実行するだけである。  

 * 非破壊  
   GyoiThonは**正常アクセスの範囲内**で情報を収集可能である。  
   よって、対象サーバに対する影響を最小限に抑える事ができる。  
   ※一部のオプション（Metasploit連携, コンテンツ探索等）は対象サーバに影響を与えるため注意が必要。  

 * 様々な情報を収集  
   GyoiThonには、個性豊かな情報収集エンジンが備わっている。  
   例えば、Web Crawler, Google Custom Search API, Censys, デフォルトコンテンツ探索, クラウドサービス調査等である。  
   収集した情報を**シグネチャと機械学習で分析**することで、Webサーバで稼働している**製品/バージョン/CVE番号**, **不要なコメント/デバッグメッセージ**, **ログイン画面の有無**, **利用しているクラウドサービス**等を高速に調査することが可能である。  

 * リアルな脆弱性の調査  
   GyoiThonはMetasploitと連携することで、特定した製品に対するExploitを実行することが可能である。  
   これにより、**実際に対象Webサーバが脆弱性の影響を受けるか否か**を調査することができる。  

![overview](https://github.com/gyoisamurai/GyoiThon/raw/master/img/overview.png)  

| Note |
|:-----|
| ご興味を持った方は、**あなたの管理下にあるサーバ**に対し、**あなた自身の責任の下**でお使いください。 |

## 動作確認環境
 * Kali Linux 2018.2
   * CPU: Intel(R) Core(TM) i5-5200U 2.20GHz
   * Memory: 8.0GB
   * Metasploit Framework 4.16.48-dev
   * Python 3.6.1（Anaconda3）
 * 依存ライブラリ
   * censys==0.0.8
   * docopt==0.6.2
   * google-api-python-client==1.7.4
   * jinja2==2.10
   * msgpack-python==0.5.6
   * pandas==0.23.4
   * urllib3==1.23
   * Scrapy==1.5.1

## ライセンス
[Apache License 2.0](https://github.com/gyoisamurai/GyoiThon/blob/master/LICENSE)

## 連絡先
 gyoiler3@gmail.com  

 * [Masafumi Masuya](https://www.blackhat.com/asia-18/arsenal/schedule/presenters.html#masafumi-masuya-36855)  
 [https://twitter.com/gyoizamurai](https://twitter.com/gyoizamurai)
 * [Toshitsugu Yoneyama](https://www.blackhat.com/asia-18/arsenal/schedule/presenters.html#toshitsugu-yoneyama-36864)  
 [https://twitter.com/yoneyoneyo](https://twitter.com/yoneyoneyo)
 * [Isao Takaesu](https://www.blackhat.com/asia-18/arsenal/schedule/presenters.html#isao-takaesu-33544)  
 [https://twitter.com/bbr_bbq](https://twitter.com/bbr_bbq)