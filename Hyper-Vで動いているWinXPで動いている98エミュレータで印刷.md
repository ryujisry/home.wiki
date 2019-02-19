ほぼ使う環境がないであろうメモ

PC98-NEXTで印刷するために
USBで接続したラインプリンタにLPT1からリダイレクトする方法(xp以前のみ)

1.プリンタードライバーをポートUSB001で設定してインストールし、
2.プリンタを共有し
3.それをNET USE LPT1: \\PC名\共有プリンタ名

貼り付け元  <https://blogs.yahoo.co.jp/koga2020/53075481.html> 

net use lpt1: \\T208\vp1200 /persistent:yes

設定を削除する際は
net use lpt1 /delete

貼り付け元  <https://blogs.yahoo.co.jp/koga2020/52620143.html> 

以上のことはhyper-V上のホストosと(リモートデスクトップの機能によって)共有したプリンタにゲストosのネットワーク共有(普通のプリンタ共有ゲストos上から共有にする)設定を行い、net useをすることでホストos(win10)につないだラインプリンタに、ゲストos(winXP)上で起動したPC98-NEXTより印刷の命令が掛けれるようになる。

上記の場合ゲストOSがXPでホストOSが10の場合プリンタの共有ができないことがある。

プリンタを直接LANで繋いで、NET USEしたほうがよいと思われる。
