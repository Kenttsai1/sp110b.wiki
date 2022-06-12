# 開始
```

GCC 編譯 C 程式使用 gcc 指令

在命令列輸入 gcc 後面空一格接檔案名稱

範例如下
gcc hello.c

a.out
Hello C!

* 在 Mac 及 Linux 中有可能要在檔案名稱前加上 ./ 表示當前目錄，才能有效執行。

gcc -S hello.c -o hello.s   # 會編譯成組合語言檔


```


## 指令
```
01-basic
 gcc hello.c -o hello.o	將 hello.c 編譯成 hello.o
 gcc main.s sum.s -o sum 會展生一個exe檔案

03-toolchain
 gcc -c sum.c -o sum.o
 objdump -d sum.o

06-gdb
可以讓程式一步一步顯示

```
## 筆記
```
Hexdump 可顯示16進位制(VScode中下載)
```


資料
```
https://gcc.gnu.org/onlinedocs/gcc-11.2.0/gcc/Option-Summary.html#Option-Summary
```

