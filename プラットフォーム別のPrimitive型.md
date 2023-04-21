### 参考
+ https://learn.microsoft.com/ja-jp/cpp/cpp/data-type-ranges?view=msvc-170
+ https://ja.wikipedia.org/wiki/%E5%8D%8A%E7%B2%BE%E5%BA%A6%E6%B5%AE%E5%8B%95%E5%B0%8F%E6%95%B0%E7%82%B9%E6%95%B0
+ https://cpprefjp.github.io/reference/cmath/signbit.html
+ https://ja.wikipedia.org/wiki/%E9%9D%9E%E6%AD%A3%E8%A6%8F%E5%8C%96%E6%95%B0

### 整数
| 組み込み型 | 値の範囲 | バイト数 | ビット数 | 主なエイリアス |
| :--: | :--: | :-- | :-- | :-- |
| bool | 0 or 0以外 | 1 | 8 | BOOL(Windows), boolean |
| char | -128 ~ 127 | 1 | 8 | char_t, schar, byte, sbyte, __int8 |
| unsigned char | 0 ~ 255 | 1 | 8 | uchar, byte, uint8, uint8_t, unsigned __int8 |
| wchar | -32,768 ~ 32,767 | 2 | 16 | WCHAR(Windows), wchar_t, __wchar, int16, int16_t, __int16 |
| short | -32,768 ~ 32,767 | 2 | 16 | WORD(Windows), int16, int16_t, __int16 |
| unsigned short | 0 ~ 65,535 | 2 | 16 | ushort, uint16, uint16_t, unsigned __int16 |
| int | -2,147,483,648 ~ 2,147,483,647 | 4 | 32 | long(Windows 32bit), int32, int32_t, __int32, signed |
| unsigned int | 0 ~ 4,294,967,295 | 4 | 32 | DWORD(Windows), unsigned long(Windows 32bit), uint32, uint32_t, unsigned __int32, unsigned |
| long | -9,223,372,036,854,775,808 ~ 9,223,372,036,854,775,807 | 8 (4:Windows 32bit) | 64(32:Windows 32bit) | long long(Unix), int(Windows 32bit), int64, int64_t, __int64 |
| unsigned long | 0 ~ 18,446,744,073,709,551,615 | 8 (4:Windows 32bit) | 64(32:Windows 32bit) | ulong, uint64, uint64_t, unsigned __int64 |
| long long | -9,223,372,036,854,775,808 ~ 9,223,372,036,854,775,807 | 8 | 64 | longlong, int64, int64_t, __int64 |
| unsigned long long | 0 ~ 18,446,744,073,709,551,615 | 8 | 64 | ulonglong, uint64, uint64_t, unsigned __int64 |

### 浮動小数点数
| 組み込み型 | 値の範囲 | バイト数 | ビット数 | 主なエイリアス |
| :--: | :--: | :-- | :-- | :-- |
| float | 3.4E +/- 38 (7 桁) | 4 | 32 | なし |
| double | 1.7E +/- 308 (15 桁) | 8 | 64 | long double |

### 浮動小数点数の中身(ビット列パターン)
+ 作成中

### 浮動小数点数の解釈
+ 作成中

### 正規化数
+ 0.00123 を $1.23 \times 10^{3}$ というふうに仮数部の先頭に`0`を出現させないようにする表現数

### 非正規化数
+ 作成中
+ 0に限りなく近すぎて, 正規化された浮動小数点数方式で表すことのできない特別な数値(極端に0に近しい数値)
+ e.g C言語のdoubleについて, <float.h>で`DBL_MIN`と定義された正規化数の最小値より小さい数

### 半精度浮動小数点数
+ IEEE754-2008でbinary16として公式化された
+ 型式はharf, float16など
+ DeepLearningで活用が活発化
+ 画像ファイルフォーマットに対応している主要なもの : OpenXER, DDS
+ モバイル向けGPUでは, 32bitより16bitの半浮動小数点の利用が多い

### ビットフォーマット(IEEE754-2008)
| 符号 | 指数(1) | 指数(2) | 指数(3) | 指数(4) | 指数(5) | 仮数(1) | 仮数(2) | 仮数(3) | 仮数(4) | 仮数(5) | 仮数(6) | 仮数(7) | 仮数(8) | 仮数(9) | 仮数(10) |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
指数部のエンコーディング  
+ Emin = 0x01−0x0f = −14
+ Emax = 0x1e−0x0f = 15
+ 指数部バイアス = 0x0f = 15
+ 記録された指数の0x00と0x1fは特別に扱われる
真の指数を得るためには, 記録された指数から15を引く.  

| 指数 | 仮数 == 0 | 仮数 != 0 | 式 |
| :--: | :--: | :--: | :--: |
| 0X00 | 0, -0 | 非正規化数 |  $(-1)^{signbit} 2^{-14} 0.significandbits_{2}$  |
| 0X01 ~ 0X1E | 正規化数 | 正規化数 |  $(-1)^{signbit} 2^{exponentbit_{2}-15} 1.significandbits_{2}$  |
| 0X1F | ±無限大 | Nan(quiet, signaling) | - |


+ 最小の正の非正規化数 : 2−24 ≈ 5.96 × 10−8
+ 最小の正の正規化数 : 2−14 ≈ 6.10 × 10−5
+ 表現可能な最大数 : 65504

+ STLの<cmath>に bool signbit(float,double,long double)の関数がある. 浮動小数点数が負数の場合True, 正数の場合Falseを返す.

```
3c00   = 1
3c01   = 1.0009765625、1より大きい最小の数
3c02   = 1.001953125
3fff   = 1.9990234375、2より小さい最大の数
4000   = 2
c000   = -2

7bfe   = 65472
7bff   = 65504  （半精度数の正の最大値。符号なし16ビット整数の最大数(65535)と大差ない）
fbff   = -65504  （半精度数の負の最大値）

0400   = 2-14 ≈ 6.10352 × 10-5 （最小の正の正規化数）

0001   = 2-24 ≈ 5.96046 × 10-8 （最小の正の非正規化数）

0000   = 0
8000   = -0

7c00   = 正の無限大
fc00   = 負の無限大

3555   ≈ 0.33325... ≈ 1/3
```


