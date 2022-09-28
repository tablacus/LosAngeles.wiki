# 画面に「hello, world」と表示する

L-os Angeles/S-OS "SWORD"で動作します。

L-os Angeles/S-OS "SWORD"では開始番地からファイルが読み込まれ、実行番地を実行します。  
L-os Angelesの場合は**MSX BSAVE形式**のバイナリヘッダでこの開始番地や実行番地を指定することもできます。
アセンブルの際に付加できます。これはMS-DOSフォーマットのディレクトリに開始番地や実行番地を入れる場所がないのでファイルの先頭にヘッダとして格納しています。
[THE SENTINEL](http://www.retropc.net/ohishi/s-os/)のobjファイルの先頭に18バイトのヘッダやMZTファイルの128バイトのヘッダも開始番地や実行番地を格納するために存在するのだと思われます。

S-OS "SWORD"で実行する場合はこの先頭の7バイトのヘッダは削ってください。

文字列を表示するサブルーチンはこの **_MPRNT** 以外にも、DEレジスタで先頭を指定し0になるまで表示する **_MSX** や同様に$0Dになるまで表示する **_MSG** もあります。 
**#PRNT** の様に **#** で始まるラベルがもともとですが、アセンブラによってエラーになるので代わりに **_** を使っています。

[LAのサブルーチン一覧表](https://github.com/tablacus/LosAngeles/blob/main/LADOC/LASUB.TXT)

```ASM
;	HELLO

_MPRNT	EQU	$1FE2

START	EQU	$3000

	ORG	START-7
;	MSX BINARY HEADER
	DB	$FE
;	MSX BINARY START ADDRESS
	DW	START
;	MSX BINARY END ADDRESS
	DW	FINISH-1
;	MSX BINARY EXEC ADDRESS
	DW	START

	ORG	START
	CALL	_MPRNT
	DB	"hello, world", $0D, 0
	RET
FINISH:

```