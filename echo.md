# コマンドラインのパラメータをそのまま表示する

L-os Angeles/S-OS "SWORD"で動作します。

コマンドラインのパラメータは起動時に**DEレジスタ**に格納されています。

コマンドの実行方法:L-os Angeles (スペースでも:でも区切れます)
```
ECHO Hello!
```

コマンドの実行方法:S-OS "SWORD" (コマンドの先頭にスペースを入れて:で区切ります)
```
# ECHO:Hello!
```

```ASM
;	ECHO

_MSX	EQU	$1FE5
_LTNL	EQU	$1FEE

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
	CALL	_MSX
	CALL	_LTNL
	RET
FINISH:
```
S-OS "SWORD"では先頭の7バイトのヘッダは不要です。