# コマンドラインで入力したファイルの内容を表示する

L-os Angeles/S-OS "SWORD"で動作します。

基本的にすべて読み込むことになります。特にS-OSの場合は分割して読み込もうとすると難易度がはね上がります。  
1. _FILEでファイルを指定
2. _ROPENで読み込みオープン
3. _DTADRに読み込み先を入れる（Binファイルで読み込み先が決まっている場合は省略できます）
4. _RDDで読み込み

という手順になります。**_FILEの際にAレジスタに正しいアトリビュートを指定しておかないとBad File Modeエラーが出ます。**

コマンドの実行方法:L-os Angeles (スペースでも:でも区切れます)
```
CAT CAT.ASM
```

コマンドの実行方法:S-OS "SWORD" (コマンドの先頭にスペースを入れて:で区切ります)
```
# CAT:CAT.ASM
```
```ASM
;	CAT

_PRINT	EQU	$1FF4
_RDD	EQU	$1FA6
_FILE	EQU	$1FA3
_PAUSE	EQU	$1FC7
_ROPEN	EQU	$2009
_NL	EQU	$1FEB

_SIZE	EQU	$1F72
_DTADR	EQU	$1F70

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
	CALL	_FILE
	CALL	_ROPEN
	RET	C		;エラー
	LD	HL,DATA
	LD	(_DTADR),HL	;読み込むアドレスを変更する
	CALL	_RDD		;ファイルを全部読み込む
	RET	C		;エラー

	LD	DE,DATA
	LD	HL,(_SIZE)
LOOP1:
	LD	A,H		;HLに読み込んだサイズ
	OR	L
	JR	Z,EXIT1

	LD	A,(DE)
	CP	$20
	JR	NC,SKIP1
	CP	$0A
	JR	Z,SKIP2
	CP	$1A
	JR	Z,EXIT1
	CALL	_PAUSE		;スペースで待ち、SHIFT+BREAKかESCで終了
	DW	EXIT1		;SHIFT+BREAKかESCが押されるとこのアドレスにジャンプする
	LD	A,(DE)
SKIP1:
	CALL	_PRINT
SKIP2:
	INC	DE
	DEC	HL
	JR	LOOP1
EXIT1:
	CALL	_NL
	RET
DATA:
FINISH:
```
S-OS "SWORD"では先頭の7バイトのヘッダは不要です。
