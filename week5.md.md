



### 來源

# [C6](https://github.com/ccc-c/c6/wiki)

C4 編譯完成後，會產生一種《堆疊機機器碼》放在記憶體內，然後 [虛擬機](https://github.com/ccc-c/c4/wiki/vm) 會立刻執行該機器碼。

## 自我編譯
```
gcc -o c4 c4.c  (you may need the -m32 option on 64bit machines)
./c4 hello.c
./c4 -s hello.c

./c4 c4.c hello.c
./c4 c4.c c4.c hello.c
```