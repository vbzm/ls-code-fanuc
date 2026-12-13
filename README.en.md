# LS Code · FANUC LS editor for Windows

**LS Code** is a free Windows editor for FANUC robot programs.

Write, check, and compare LS programs offline. Connect to a FANUC controller or a ROBOGUIDE virtual controller to sync programs, back up files, and monitor registers and I/O alongside your code.

[**Download for Windows**](https://alist.vbzm.cn/LS-Code) · [Website](https://ls.vbzm.cn/) · [User manual](https://ls.vbzm.cn/ls_code/tutorial) · [Release notes](https://ls.vbzm.cn/ls_code/changelog) · [简体中文](README.md)

![The LS Code editor lists matching subprograms and macros as you type a CALL instruction](images/editor.png)

## Write instructions and follow calls

The editor supports syntax highlighting, Chinese comments, and instruction completion. As you type a `CALL` instruction, LS Code suggests matching subprograms and macros. Jump to a called program and open it beside the caller to read both together.

Before changing a register or I/O address, find the programs that reference it. Search local and remote LS files, then preview individual changes before replacing text across files.

## Review both versions before uploading

While you edit a program on your PC, a colleague may change the same program on the teach pendant. Three comparison views show your edits, changes on the controller, and what your upload would overwrite.

For individual program uploads, LS Code checks for conflicting changes and whether the program is in use. It also keeps a local version history.

![Program comparison with the original version on the left and new lines highlighted in green on the right](images/compare.png)

## Monitor the controller alongside your code

Watch the input signal for a wait instruction while reading the program. Two independent panels can display I/O, registers, or custom variables. You can also find the programs that reference a monitored item.

![Two panels below the editor show digital inputs and the current value of a custom variable](images/monitor.png)

## Program checks and AI assistance

LS Code flags common syntax and structural problems as you edit. If the controller rejects a program during compilation, LS Code can parse the error log and take you to the affected line.

The built-in AI assistant can explain program logic, analyze errors, and add comments. Review the proposed changes before applying them. The assistant requires an OpenAI-compatible model service with tool calling.
