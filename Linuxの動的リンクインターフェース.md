### 参考
+ https://linuxjm.osdn.jp/html/LDP_man-pages/man3/dlopen.3.html

### 必要ヘッダ
+ `#include <dlfcn.h>`

### API
+ `void* dlopen(const char*, int)`
+ `char* dlerror()`
+ `void* dlsym(void*, const char*)`
+ `int dlclose(void*)`

### 特長
+ `dlerror()`は, WinAPIの`GetLastError()`と同じ挙動をする.
+ `dlopen()`は, filenameがNULLの場合, メインプログラムへのハンドルを返す.

### dlopenのフラグ
+ RTLD_LAZY
+ RTLD_NOW
+ RTLD_GLOBAL
+ RTLD_LOCAL (デフォルト)
+ RTLD_NODELETE
+ RTLD_NOLOAD
+ RTLD_DEEPBIND
