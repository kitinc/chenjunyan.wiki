						新規アカウント userinsert.php
目的：新規アカウントの作成
構成：
アカウント：user_name (input type=text、６－５０バイト、not null、英数字だけ)
パスワード：user_password (input type=password、６－１２バイト、not null、最初の一文字は大字英語、次は英数字だけ)
確認パスワード：password_certification (input type=password、６－１２バイト、not null、最初の一文字は大字英語、次は英数字だけ)
メールアドレス：user_email (input type=mail、max:100バイト、not null、最初の一文字は英数字、二番目から英数字と"_"できる)
携帯番号：user_telphone (input type=text、必ず11位、数字だけ)
性別：user_gender (input type=radio、value="男","女")
誕生日：user_birthday (input type=date XX,XX,XXの形式、数字だけ)
提出ボタン：(input type=submit value=提出)

						
						お客さん登録画面 userlogin.php
目的：既に存在した客さんのアカウントを登録する
構成：us
アカウント：user_name (input type=text、６－５０バイト、not null、英数字だけ)
パスワード：user_password (input type=password、６－１２バイト、not null、最初の一文字は大字英語、次は英数字だけ)
登録ボタン：(input type=submit value=登録)
新規ボタン：(input type=submit value=新規 action="")
パスワード修正:(input type=submit value=repassword)


						管理員登録画面 adminlogin.php
目的：既に存在した管理員アカウントを登録する
構成：
アカウント：admin_name (input type=text、６－５０バイト、not null、英数字だけ)
パスワード：admin_password (input type=password、６－１２バイト、not null、最初の一文字は大字英語、次は英数字だけ)
登録ボタン：(input type=submit value=登録)


						管理員登録した画面 admincontrol.php
目的：管理員ユーザーを登録する
構成：
右上に管理員アカウント名前を出します（XXXさん、）
ログアウトボタン：admin_loginout (input type=submit )
検索ボックス：search_box (input type=text 英数字と漢字だけ)
検索ボタン：search_button (input type=submit value=検索)
データーを表すボックス：<ul><li>すべてのデータを表示する</li></ul>、一ページで２０個データーを出す、すべてにデータの数と２０を割り算して、
当前ページと全部ページ数を表す。
修正ボタン：credit_button(一つのデータの右に表示するinput type=submit value=修正 action="credit.php")
削除ボタン：delect_button(input type=submit value=削除 action="delect.php")
増加ボタン:insert_button(inout type=submit value=増加 action="insert.php")


						ユーザーアカウント修正画面 admincredit.php
目的：ユーザーアカウントを修正
構成：
右上に管理員アカウント名前を出します（XXXさん、）
ログアウトボタン：admin_loginout (input type=submit )
アカウント：user_name (input type=text、６－５０バイト、not null、英数字だけ)
パスワード：user_password (input type=password、６－１２バイト、not null、最初の一文字は大字英語、次は英数字だけ)
確認パスワード：password_certification (input type=password、６－１２バイト、not null、最初の一文字は大字英語、次は英数字だけ)
メールアドレス：user_email (input type=mail、max:100バイト、not null、最初の一文字は英数字、二番目から英数字と"_"できる)
携帯番号：user_telphone (input type=text、必ず11位、数字だけ)
性別：user_gender (input type=radio、value="男","女")
誕生日：user_birthday (input type=date XX,XX,XXの形式、数字だけ)
修正ボタン：(input type=submit value=修正)
キャンセルボタン：return_button(input type=submit action="admincontrol.php")


						ユーザーアカウント増加画面 admininsert.php
目的：ユーザーアカウントを増加
構成：
右上に管理員アカウント名前を出します（XXXさん、）
ログアウトボタン：admin_loginout (input type=submit )
アカウント：user_name (input type=text、６－５０バイト、not null、英数字だけ)
パスワード：user_password (input type=password、６－１２バイト、not null、最初の一文字は大字英語、次は英数字だけ)
確認パスワード：password_certification (input type=password、６－１２バイト、not null、最初の一文字は大字英語、次は英数字だけ)
メールアドレス：user_email (input type=mail、max:100バイト、not null、最初の一文字は英数字、二番目から英数字と"_"できる)
携帯番号：user_telphone (input type=text、必ず11位、数字だけ)
性別：user_gender (input type=radio、value="男","女")
誕生日：user_birthday (input type=date XX,XX,XXの形式、数字だけ)
増加ボタン：(input type=submit value=増加)
キャンセルボタン：return_button(input type=submit action="admincontrol.php")


						ユーザーアカウント削除画面 admindelect.php
目的：ユーザーアカウントを削除
構成：
右上に管理員アカウント名前を出します（XXXさん、）
ログアウトボタン：admin_loginout (input type=submit )
データーを表すボックス：<ul><li>選んだデータを表示する</li></ul>、
削除ボタン：delect_button <input type=submit >
キャンセルボタン：return_button(input type=submit action="admincontrol.php")
