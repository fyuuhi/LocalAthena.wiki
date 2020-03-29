Welcome to the LocalAthena wiki!

https://docs.google.com/document/d/1ctWRa_-g_or445bnJdGm1ZJoyUt3W0gHi2rpELAhOEk/edit?usp=sharing

ATLAS

福原
追記　山口
Inside-outで修正、追加、確認しなければならないもの
FTF extrapolationが失敗したものもoutputSAsに詰めている。=> プロパティの変数を用意して、デバッグするモード(outputSAsに全部詰める)と本番モード(outputSAsに成功したものだけを入れる)も用意しておく。
IOmodeでfor IDのL2MuonSAはいらないけど、makeHandleしないといけないかも。
roadWidthの調整、スーパーポイントの数の確認
Run3環境(MC,Data)での時間測定、レート測定。
FTF track pt 閾値の決定。閾値を超えているものだけをextrapolationする。トリガーチェインのpt閾値に対して調整してもいいかも。
nominal L2SAのIP eta/phi周り(dR<0.2?)でのみ、FTF trackをextrapolationするかを時間測定、レート測定と共に検討。
endcapの場合、TGC hitを使うm_use_new_segmentfitはfalseでいいのでは？もしくはinside-out modeでもTGC hitを取ってくる？
役に立つかもしれないもの
L2StandAloneMuon コンテナの変数が書かれてある。acode-browser1だとgitlabよりも、変数関数ジャンプ、変数関数検索があるので使いやすい。ただ、gitlabだとcommitのdiff, blameが見れたりするので、どっちもどっち。
https://acode-browser1.usatlas.bnl.gov/lxr/source/athena/Event/xAOD/xAODTrigMuon/xAODTrigMuon/versions/L2StandAloneMuon_v2.h
athena nightlyのreleaseの探し方。
release 22.0.10などは最新のバージョンというよりも、ある時点でのまとめみたいなバージョンである。最新付近のathena上での動作確認をしたい場合は、nightly のathena(=日々、更新されているathenaの最新付近のバージョン)を使う必要がある。ただし、login.iceppでは、nightlyの日付が一ヶ月程度しか保存されていないので、一ヶ月程度分の中から安定なバージョンを探す必要がある。この日付のバージョンだと正常に動くが、別の日付のバージョンだと動かない、といったことが多々見られるので、どの日付が安定かを探さないといけない。探す方法としては、以下のtrigger validationのサイトで、なるべくerrorが無く、warningが少ないバージョンを見つけて、そのバージョンでasetupを行い、コンパイルが通るか、AODまで作れるかを見てみる。

trigger validation
http://test-atrvshft.web.cern.ch/test-atrvshft/ART_monitor/
露骨にERRORの出ているreleaseでなければ、コンパイルは成功し、RDO=>AODとかも成功することがある。WARNINGだけのreleaseなら、結構成功する。
http://test-atrvshft.web.cern.ch/test-atrvshft/ART_monitor/Monitor/Build/2020-03-04T2134/master_Athena_x86_64-centos7-gcc8-opt?package=TrigUpgradeTest&comparisonTo=0
Compilation statusがerrorではなければ、とりあえずathenaをローカルでコンパイルすることができる可能性がある。testUpgr_*で赤いerrorが出ている箇所もあるが、Reco_tf.py, athena.pyのオプションによっては、errorが出ずに、走ることもある。

また、同じ日付でも、少しバージョンが異なるものもある。以下の二つの画像は、2020-03-04ではあるが、T2134と、T2143とラベルが異なる。これらは、2020-03-04T2134/Athena/22.0.11/InstallArea/x86_64-centos7-gcc8-opt/ と2020-03-04T2143/Athena/22.0.11/InstallArea/x86_64-centos7-gcc8-dbg/ のように、InstallArea/以下にoptとdbgの違いがある。経験則として、InstallArea/以下にx86_*optがある方が使うべきで、InstallArea以下にx86_*_dbgは使わないべきである。つまり、この場合では、2020-03-04T2134だとコンパイルを成功すると思われ、2020-03-04T2143だとコンパイルが失敗する。とりあえずは、triggervalidationで良いリリースを見つけるか、適当に/cvmfs/atlas-nightlies.cern.ch/repo/sw/master/に入って日付のディレクトリのInstallArea/以下がoptであるリリースを見つけるかで、nightlyのバージョンを決めるのが良いと思われる。


様々なものの検索
ソフトウェアのエラーメッセージ、過去の先輩のスライド、関数名などを検索したい場合、googleだとヒットしなくても、以下のサイトで検索すると出てくることが多い。
CERN全体での検索。キーワード一致検索(“”を用いる)を使えば、知りたい情報がどこにあるかがすぐにわかることがある。  https://search.cern.ch/Pages/default.aspx
indico内の検索。indico上にあるスライドに書かれてあるキーワードなどを検索することができる。上のCERN全体での検索でもindico内は検索されるが、なぜか上ではヒットせず、この検索だとヒットした場合もある。基本的には上のCERN全体での検索を使えばいいが、それでもヒットしない場合はこっちも一応使うといいかもしれない。https://indico.cern.ch/search?search-phrase=&search-field=&search-start_date=&search-end_date=
TrigL2MuonSAなどのコードでは、TrigL2MuonSA外のパッケージで定義された関数やクラスを使っている箇所が多くあるが、その関数やクラスがどこで定義されて、他にどこで使われているかを調べるのは以下で検索すると良い。
https://acode-browser1.usatlas.bnl.gov/lxr/ident?
ただ、上のacode-browserだと、定義元などを調べられる一方で、gitlabの検索だと、commitなども調べられる。
https://gitlab.cern.ch/search?utf8=%E2%9C%93&search=&group_id=&project_id=53790&search_code=true&repository_ref=master&nav_source=navbar
amitag
amiTagの中身を知りたいとき、$ GetTfCommand.py --AMI q221 をすると、amitag q221がどのような意味を持つかを調べることができる。ブラウザでも調べられる。
便利なスクリプト
makelist.sh
run.sh

DEBUGモードの使用。
TrigL2MuonSAの中にあるATH_MSG_INFO() だけでなくATH_MSG_DEBUG()を出力するには、Reco_tf.py でoutputLevelConfig.py (https://gitlab.cern.ch/yfukuhar/localathena/-/blob/master/run/outputLevelConfig.py)をpostIncludeする。
例: Reco_tf.py --maxEvents ${MAXEVENTS} --outputAODFile ${OUTPUT_AOD} --inputRDOFile ${INPUT    _FILE}' --postInclude ./outputLevelConfig.py"
athena.pyでDEBUGモードにしたいなら、athena.py --imf -b -c 'enableCostMonitoring=True;  RunningRTT=True;  menu="Physics_pp_v7_primaries";  sliceName="muon";  jp.AthenaCommonFlags.FilesInput=["/cvmfs/atlas-nightlies.cern.ch/repo/data/data-art/TriggerTest/valid1.410000.PowhegPythiaEvtGen_P2012_ttbar_hdamp172p5_nonallhad.merge.RDO.e4993_s3214_r11315/RDO.17533168._000001.pool.root.1"];  jp.AthenaCommonFlags.EvtMax.set_Value_and_Lock(5);  jp.Rec.OutputLevel=WARNING;  extraPython=False;  LVL1OutputLevel=WARNING;  HLTOutputLevel=WARNING; jp.AthenaCommonFlags.SkipEvents.set_Value_and_Lock(35); include("./outputLevelConfig.py")' TriggerTest/testCommonSliceAthenaTrigRDO.py   
のように使う。
GridでHITS=>RDO,RDO=>AOD,HITS=>AODを行うスクリプト。
https://gitlab.cern.ch/yfukuhar/localathena/-/blob/master/run/digisubmitftk.py $ ./digisubmit.py でグリッドにジョブをサブミットできるはず。ただし、https://gitlab.cern.ch/yfukuhar/localathena/-/blob/master/run/digiconfigftk.py のオプションを読み込んでいるので、user名や、インプットファイルなどを適切に設定する必要がある。また、オプションの中でもnEventsPerFile, nEventsPerJob等の数字を適切に設定しないとジョブがサブミットされても、グリッド上でうまく走らずに、エラーになることがある。グリッド上のメモリーを使いすぎるようなジョブだったら、それらの数字をいじって、ジョブを分割しないといけない。digisubmitftk.py, digiconfigftk.pyは野口作成のスクリプトを多いに参考にしている。
できた方が良いこと
(a) atlas/athenaをgitlabからcloneして、(b) ローカル(login.icepp.jp)でコードを書き換えてコンパイルして、(c) RDOからAODを作って、(d) 自分のコード(or CalcEffTool)でそのAODのミューオン情報、トリガー情報などを調べる。  
使えたインプットファイルのRDOは、以下の二つ。
オフィシャルのttbar: /cvmfs/atlas-nightlies.cern.ch/repo/data/data-art/TriggerTest/valid1.410000.PowhegPythiaEvtGen_P2012_ttbar_hdamp172p5_nonallhad.merge.RDO.e4993_s3214_r11315/RDO.17533168._000001.pool.root.1  
login.iceppのjpsi particle gun: https://gitlab.cern.ch/yfukuhar/localathena/-/blob/master/run/Jpsi_PGE_d1534.list
https://its.cern.ch/jira/browse/ATLMCPROD-7715
(a) これのp4までに書いてある(p5以降は(b)の内容と被る):http://epp.phys.kyushu-u.ac.jp/~oda/pukiwiki/index.php?Git%20Migration#xea53c8e
(b) L2MuonSAのtwiki (https://twiki.cern.ch/twiki/bin/viewauth/Atlas/L2MuonSA#How_to_compile_modify_and_run_L2) か、このレポジトリ(https://gitlab.cern.ch/yfukuhar/localathena 谷口君はこれを使っている)を使う。
localathenaを使うなら、適当なディレクトリで、以下をやってみる。
ただし、
http://epp.phys.kyushu-u.ac.jp/~oda/pukiwiki/index.php?Athena%A5%BD%A5%D5%A5%C8%A5%A6%A5%A7%A5%A2%A5%C1%A5%A7%A1%BC%A5%F32016#c03e5b32　に書いてあるデータ形式の流れをざっくり頭に入れておく。
全てのオプション(--AMI,--ifm)とかを知る必要はないが、オプションを変えたら、イベント数、インプットデータ、アウトプットデータとか色々なものを帰れるので、http://epp.phys.kyushu-u.ac.jp/~oda/pukiwiki/index.php?Athena%A5%BD%A5%D5%A5%C8%A5%A6%A5%A7%A5%A2%A5%C1%A5%A7%A1%BC%A5%F32016#c03e5b32 とかのオプションの説明とかをざっくり見ていた方がいいときもある。

$ git clone https://gitlab.cern.ch/yfukuhar/localathena.git
$ cd localathena
$ vim README.md
# その後は、README.mdに書いてあることをやる。
$ ls 
>> run/ source/
$ cd source/local
$ source setup.sh
$ lsetup git
$ ./checkout.sh your_branch_name
# your_branch_nameはトピックを表す名前がいいが、ここではtmpとか適当な名前で良い。
$ ./compile.sh cmake
>> compiling athena with cmake
>> After compile, run athena in run directory
$ cd ../run/
$ echo $TestArea 
# これをやると$TestAreaがどこにあるかわかる。一応チェックのため、やってどこに$TestAreaがあるかを確認。おそらく、source/が$TestAreaである。
$ source $TestArea/../build/x86_64-centos7-gcc8-opt/setup.sh
# これをやるとオフィシャルのathenaではなく、自分のbuildの中にあるathenaを使用することができる(buildの中にpathが通る)。ログイン時とコンパイル後にこのコマンドをやった方が良い。
$ Reco_tf.py --AMI=q221 --imf=True --athenaopts=--threads=1 --maxEvents=20 --inputRDOFile=/cvmfs/atlas-nightlies.cern.ch/repo/data/data-art/TriggerTest/valid1.410000.PowhegPythiaEvtGen_P2012_ttbar_hdamp172p5_nonallhad.merge.RDO.e4993_s3214_r11315/RDO.17533168._000001.pool.root.1  --outputAODFile=AOD.pool.root --steering=doRDO_TRIG 2>&1 | tee log
# このコマンドがうまくいけば、AOD.pool.rootというファイルが生成されているはず。そのAODファイルに対して、自前のathenaで書かれたコード(CalcEffTool)を走らせれば、Tag&Probeを行ったり、ミューオントリガーのEfficiencyなどが見れる。
# ちなみに、上のReco_tf.pyコマンドの最後にある”2>&1 | tee log” というのは、Reco_tf.pyに関係のないコマンドで、コマンド実行結果をlogというのに吐き出しつつ、結果を標準出力するコマンドである。logをとるだけなら”> log”でも良い。
$ root AOD.pool.root
[1] TBrowser a
# TBrowserが開いたら、CollectionTreeを見て、色んな粒子の情報とかを確認してみる。


# 以下は蛇足。
# lxplus or login.iceppにloginし直したら、以下を行う必要がある
$ source setup.sh
$ lsetup git

# athenaのコードを編集したら、以下を行う必要がある
$ ./compile.sh cmake
# ただし、コンパイル二回目以降は以下だけでよい。
$ ./compile.sh 

# ログイン時とコンパイル後に以下のコマンドをやった方が良い。これをやるとオフィシャルのathenaではなく、自分のbuildの中にあるathenaを使用することができる(buildの中にpathが通る)。
$ source $TestArea/../build/x86_64-centos7-gcc8-opt/setup.sh

# checkout.shは一回行って、リモートのathenaをローカルにクローンしたら、再び行う必要はない。

# Reco_tf.pyとかを走らせるときは、run/で直接やるのではなくて、runの中に”mkdir tmp1”とかでディレクトリを作って、その中に”cd tmp1”してReco_tf.pyを走らせた方がrun/の中が汚れない。以下のコマンドを使えば、1secごとに、ls -ltの結果を表示してくれる。Reco_tf.pyがちゃんと走っているかを監視することができる。
$ watch -n 1 -d ls -lt


(c) 使うサンプルが実データかMCか、走っているトリガーは何かなどを調べて、rucio を使って、グリッドからローカルにRDOを持ってきて、ローカルでReco_tf.pyコマンドを用いてRDOをAODに変換する(またはグリッドで走らせる)。後で書き足す。以下のReco_tf.pyコマンドは、試験的な物。ミューオントリガーを調べたいときは、異なるサンプルを使った方が良い。
$ Reco_tf.py --AMI=q221 --imf=True --athenaopts=--threads=1 --maxEvents=20 --inputRDOFile=/cvmfs/atlas-nightlies.cern.ch/repo/data/data-art/TriggerTest/valid1.410000.PowhegPythiaEvtGen_P2012_ttbar_hdamp172p5_nonallhad.merge.RDO.e4993_s3214_r11315/RDO.17533168._000001.pool.root.1  --outputAODFile=AOD.pool.root --steering=doRDO_TRIG | tee log.out
RDOtoAODをrelease22で走らせるときは、https://gitlab.cern.ch/yfukuhar/localathena/-/blob/master/run/run_reco_rdo_to_aod_22.sh
を使うと良い。
$ mkdir tmp_run_dir &&  cd tmp_run_dir 
$ ../run_reco_rdo_to_aod_22.sh
をすれば、https://gitlab.cern.ch/yfukuhar/localathena/-/blob/master/run/tmp_run_reco_rdo_to_aod_22.sh
が走る。
(d) athenaを自分で書くか、CalcEffToolを使って、AODを解析して、そのままプロットを作る(またはTTreeに保存したrootファイルを作る)。後で書き足す。release22を使うかrelsease21を使うか。Run3向けにはrelease22(=現在のmasterブランチ)を使う方が良い。
asetup 21.2.77 AthAnalysisを使って、AOD解析しているチュートリアル(“ATLAS AOD解析”とググれば結構古いのも出てくる)
https://wiki.kek.jp/pages/viewpage.action?pageId=104204602
https://wiki.kek.jp/pages/viewpage.action?pageId=104204596　<-これをちょっと見れば、ATLASソフトウェアがざっくりわかるかも。
release22はTrigDecToolの仕様が変わったりで、結構面倒。以下を見てやれば、できるかもしれない。
https://twiki.cern.ch/twiki/bin/viewauth/Atlas/TrigDecisionToolMTFeatureAccess
https://twiki.cern.ch/twiki/bin/viewauth/Atlas/DQRun3FrameworkTutorial
https://twiki.cern.ch/twiki/bin/view/Main/KHAthenaMT
一応、release22用のCalcEffTool。オプションが異なったり、pt cut, trigger chain等が書き途中or試験的に中途半端に変更している箇所があるため、用途によって書き換えが必要。また、このCalcEffToolではtrigDecToolを使用していないので、trigger chainを一つのみしか走らせないでRDOtoAODを走らせたAODファイルのみ適用可能。
https://gitlab.cern.ch/yfukuhar/NewCalcEffTool
リアルタイムのメモ
gridの方はすぐには使わないので、後で見ておく。
gitの方はすぐ使うのですぐ見ておく
gitの概念がわかったら、Git_L2MuonSA_v2.pdfを見て、GitLabの登録などを済ませる
https://drive.google.com/file/d/1wVUxbU8IZ295ZmYUWJlW5aEXDp82bfNt/view?usp=sharing
https://drive.google.com/file/d/1HKNz7v1ePBErOeBjsdYa9Yi6REIo9BGx/view?usp=sharing
http://epp.phys.kyushu-u.ac.jp/~oda/pukiwiki/index.php?Git%20Migration#xea53c8e
https://indico.cern.ch/event/626640/contributions/2536543/attachments/1436539/2209277/Git_L2MuonSA_v2.pdf
athenaのリンク: https://gitlab.cern.ch/atlas/athena
そうしたら、上に書いた(a),(b)をやってみる
(b)をやったら、http://epp.phys.kyushu-u.ac.jp/~oda/pukiwiki/index.php?Athena%A5%BD%A5%D5%A5%C8%A5%A6%A5%A7%A5%A2%A5%C1%A5%A7%A1%BC%A5%F32016#c03e5b32　に書いてあるデータ形式の流れをざっくり頭に入れておく。
その後、runディレクトリを適当に作って、以下のコマンドをやってみる。
Reco_tf.py --AMI=q221 --imf=True --athenaopts=--threads=1 --maxEvents=20 --inputRDOFile=/cvmfs/atlas-nightlies.cern.ch/repo/data/data-art/TriggerTest/valid1.410000.PowhegPythiaEvtGen_P2012_ttbar_hdamp172p5_nonallhad.merge.RDO.e4993_s3214_r11315/RDO.17533168._000001.pool.root.1  --outputAODFile=AOD.pool.root --steering=doRDO_TRIG | tee log.out
全てのオプション(--AMI,--ifm)とかを知る必要はないが、オプションを変えたら、イベント数、インプットデータ、アウトプットデータとか色々なものを帰れるので、http://epp.phys.kyushu-u.ac.jp/~oda/pukiwiki/index.php?Athena%A5%BD%A5%D5%A5%C8%A5%A6%A5%A7%A5%A2%A5%C1%A5%A7%A1%BC%A5%F32016#c03e5b32 とかのオプションの説明とかをざっくり見ていた方がいいときもある。
https://gitlab.cern.ch/yfukuhar/localathena をFork。
Forkしたら、https://gitlab.cern.ch/skanayam/localathenaが作成される。もし、localathenaのsetup.sh, compile.sh, checkout.shを変更したら、それをgit add, git commit して、commitを作る。そのcommitをリモートに反映させたかったらhttps://gitlab.cern.ch/yfukuhar/localathenaではなく、https://gitlab.cern.ch/skanayam/localathenaにpushをする。以下では、checkout.shをaddして、それをcommitして、pushしている。


$ pwd
> /hoge/LocalAthena/source/
$ git status
$ git add checkout.sh
$ git commit
# 多分、nanoかemacsかvimが開いて、コミットメッセージを書くことを要求される。ここでは、適当にUpdate checkout.shを入力して、その開いたeditを閉じればよい。
# git add やgit commitが成功しているかは、そのコマンドの後にgit statusをすれば確認できる。
$ git log
# これでcommitが作成されたかを確認することができる。閉じるにはqをタイプする。
$ git push https://:@gitlab.cern.ch:8443/skanayam/localathena.git HEAD
# これでローカルにあるlocalathenaをリモートのlocalathenaに反映(push)することができる。
# もしlocalathenaのmasterブランチを汚したくなかったら、新しいbranchを作成すればよい。



localathenaとathenaのディレクトリ構造に注意。
localathenaは福原が作成した、athenaを操作するレポジトリ。
athenaはATLASが作ったTriggerのコードなどを含むレポジトリ。
2つのレポジトリは入れ子になっているので、どっちのレポジトリに対して、add, commit, ブランチ切り替えをしているかを常にチェックした方が良い。source/athena/の中に入った場合のみ、athenaのgit情報に触ることができる。
localathena (これが福原が作ったレポジトリ。source,run,buildディレクトリから構成される。)
source
athena (checkout.shを行うとこのathenaディレクトリが作成される。この中に、Triggerなどのコードが入っている。git atlas addpkg TrigL2MuonSAはこの中で行う必要がある。)
run
この中にtmp1,tmp2とかディレクトリをここに作って、その中でReco_tf.pyを走らせた方がディレクトリが汚れない。
build
とりあえずrelease21でAOD解析をした方がよいかも。下のチュートリアルとかを呼んで自分でやってみるか。
https://wiki.kek.jp/pages/viewpage.action?pageId=104204602
