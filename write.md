# ファイルに書き込む

L-os Angeles/S-OS "SWORD"で動作します。

書き込みの際も一度に書き込むことになります。特にS-OSの場合は追加して書き込もうとすると難易度がはね上がります。  
1. _FILEでファイルを指定（Aレジスタにアトリビュートを入れておく）
2. 保存サイズを_SIZEに入れる。開始番地や実行番地がある場合は_DTADRや_EXADRに値をセットする
3. _WOPENで読み込みオープン
4. 開始番地と実際の書き込みしたいデータのアドレスが異なる場合は_DTADRに書き込みしたいアドレスの先頭番地を入れる
5. _WRDで読み込み

_WOPENの前はディレクトリ一覧で表示する値、後は本当に格納されている値になるのがポイントです。

```ASM
;	WRITE

_FILE	EQU	$1FA3
_WOPEN	EQU	$1FAF
_WRD	EQU	$1FAC

_SIZE	EQU	$1F72
_DTADR	EQU	$1F70
_EXADR	EQU	$1F6E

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
	LD	A,4		;1:Bin 2:Bas 4:Asc
	LD	DE,FILENAME
	CALL	_FILE
	RET	C
	LD	HL,MESEND-MESSAGE	;データを書き込むサイズ（バイト単位）
	LD	(_SIZE),HL
	CALL	_WOPEN
	RET	C		;エラー
	LD	HL,MESSAGE
	LD	(_DTADR),HL	;読み込むアドレスを変更する
	CALL	_WRD		;ファイルを書き込む
	RET	C		;エラー
	RET
FILENAME:
	DB	"HELLO.TXT",0
MESSAGE:
	DB	"hello, world", $0D, $0A
MESEND:
FINISH:

```
S-OS "SWORD"では先頭の7バイトのヘッダは不要です。