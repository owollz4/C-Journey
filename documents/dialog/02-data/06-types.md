---
title: "类型决定这个格子装什么"
description: "按数据挑 int、char、double，用 sizeof 量大小，说清整数相除为什么丢掉小数。"
chapter: 6
order: 6
tags: [types]
difficulty: beginner
platform: host
c_standard: 17
---

# 类型决定这个格子装什么

读者：作者大大！我刚才试着把 `1.75` 塞进 `int age`，结果印出来居然只剩个 `1`！我的 `.75` 去哪儿了？！QAQ

作者：哈哈被吃掉啦！因为 `age` 是 `int` 类型，专门只装整数，小数那截它根本不收。要是往里塞字母，它更是两眼一抹黑。

作者：格子的型号本来就分好几种，正式叫法是**类型**。格子能装啥，全由类型说了算！

## double 来救场，身高存进去了

读者：那装小数该用啥类型呀？

作者：请出 **double**！动工前先注意一下终端位置：它现在还停在上一章的 `variables` 里，直接建文件夹会套娃。先敲 `cd ~/c-journey` 回根目录，再 `mkdir types`，再 `cd types` 进去。

作者：建个 `height.c`，把下面敲进去：

```c
#include <stdio.h>

int main(void) {
    double height = 1.78;
    printf("身高 %f 米\n", height);
    printf("身高 %.2f 米\n", height);
    return 0;
}
```

读者：等等，`%f` 和 `%.2f` 是啥？怎么不是 `%d` 了？

作者：带小数点的数在 C 语言里叫**浮点数**（小数点位置可以浮动，眼下当小数理解就行），`f` 就是 float（浮点）的缩写，`%f` 专门用来占小数的位置。中间加个 `.2` 写成 `%.2f`，意思是只保留小数点后 2 位！来编完跑一遍看看两行的差别：

```terminal 编译运行 height.c
$ gcc -std=c17 -Wall -Wextra height.c -o height
$ ./height
身高 1.780000 米
身高 1.78 米
```

读者：哇！`%f` 默认给补了六位小数，`%.2f` 就干干净净只留两位！

作者：对！想要三位就写 `%.3f`，保留几位全听你的。

## 整数相除为什么丢掉小数

作者：小数有了着落，来算道小学除法：`5 ÷ 2` 等于几？

读者：2.5 呀！这还用问？(¬‿¬)

作者：在 C 语言里可不一定哦！建个 `div.c` 跑跑看：

```c
#include <stdio.h>

int main(void) {
    printf("5 / 2 等于 %d\n", 5 / 2);
    printf("5.0 / 2 等于 %f\n", 5.0 / 2);
    return 0;
}
```

```terminal 编译运行 div.c
$ gcc -std=c17 -Wall -Wextra div.c -o div
$ ./div
5 / 2 等于 2
5.0 / 2 等于 2.500000
```

读者：哈？！`5 / 2` 怎么变成 `2` 了，小数呢？！

作者：在 C 语言里，**两个整数相除，结果还是整数**，小数部分直接一刀切掉！第二行把 `5` 写成 `5.0`，只要除号两边至少有一边是浮点数，除法才会按小数算，`2.5` 才保得住。

作者：顺便记个词：像 `5`、`5.0`、`'A'` 这样直接写在代码里的值，统一叫**字面量**。

## 浮点数存不准，0.1 加 0.2 就是证据

作者：不过浮点数也有个小秘密：它存进格子的其实是**近似值**。不信建个 `floatsum.c`，用 `%.20f` 把小数点后 20 位全扒出来看：

```c
#include <stdio.h>

int main(void) {
    printf("%.20f\n", 0.1 + 0.2);
    printf("%.20f\n", 0.3);
    return 0;
}
```

```terminal 编译运行 floatsum.c
$ gcc -std=c17 -Wall -Wextra floatsum.c -o floatsum
$ ./floatsum
0.30000000000000004441
0.29999999999999998890
```

读者：欸？！(っ °Д °;)っ `0.1 + 0.2` 算出来的小数末尾怎么多了一串 `4441`，连单独的 `0.3` 存进去也不是精确的 `0.3`？！电脑算数坏了吗？

作者：没坏！电脑底层用二进制存数，很多十进制小数换成二进制是无限循环写不尽的，格子就那么宽，只能截断存个极近的近似值。平时印 `%.2f` 看不出误差，但以后要拿两个浮点数比相等时，千万记住它带误差这件事！

## 一个字母就是一个 char

读者：整数用 `int`，小数用 `double`，那装字母的格子叫啥？

作者：叫 **char**（character，字符的缩写）！来建个 `letter.c`：

```c
#include <stdio.h>

int main(void) {
    char letter = 'A';
    printf("字母是 %c\n", letter);
    printf("它的编号是 %d\n", letter);
    printf("'A' 自己的编号也是 %d\n", 'A');
    return 0;
}
```

读者：注意到了！`'A'` 外面是**单引号**！

作者：好眼力！单引号包**单个字符**，双引号包一整串话（那是[字符串那章](../../05-arrays-text/22-strings.md)的主角）。印字符用 `%c`，不过咱们故意拿 `%d` 也印了一回，跑跑看：

```terminal 编译运行 letter.c
$ gcc -std=c17 -Wall -Wextra letter.c -o letter
$ ./letter
字母是 A
它的编号是 65
'A' 自己的编号也是 65
```

读者：欸？`'A'` 印成 `%d` 居然是 `65`？！

作者：因为 `char` 格子里底层装的本来就是数字！`65` 是 `'A'` 的 **ASCII 编码**（一套把英文字母、数字和常用符号映射成数字的通用标准）。用 `%c` 印，`printf` 就按 ASCII 编码把它翻成字母；用 `%d` 印，就直接输出这个数字本身。所以 `char` 既是字符也是小整数，以后见到拿字符做加减别惊讶哦 (=^･ω･^=)

## 用 sizeof 量一量每种格子多大

读者：这几种格子在内存里到底各占多大地方呀？

作者：C 语言自带一把尺子叫 `sizeof`（字面意思就是“……的大小”），量出来的单位是**字节**（最小计数单位，一个英文字母正好 1 字节）。来写个 `size.c` 量一遍：

```c
#include <stdio.h>

int main(void) {
    printf("int 占 %zu 个字节\n", sizeof(int));
    printf("char 占 %zu 个字节\n", sizeof(char));
    printf("float 占 %zu 个字节\n", sizeof(float));
    printf("double 占 %zu 个字节\n", sizeof(double));
    return 0;
}
```

```terminal 编译运行 size.c
$ gcc -std=c17 -Wall -Wextra size.c -o size
$ ./size
int 占 4 个字节
char 占 1 个字节
float 占 4 个字节
double 占 8 个字节
```

读者：等等！怎么冒出来个 `%zu`？还有，前面提过 `float`，这里真的出现了 `float` 类型，它跟 `double` 有啥区别呀？O.o

作者：`%zu` 是专门用来打印 `sizeof` 结果的占位符，拆开看：`z` 是长度修饰符，对应 `sizeof` 返回的 `size_t` 类型（专门用来存字节数大小的类型），`u` 是 `unsigned`（无符号十进制整数，因为大小不可能是负数）的缩写。写错了 gcc 会提醒你。

作者：至于 `float` 和 `double`，它俩都是浮点类型。`float` 是单精度浮点，占 4 字节；`double` 是双精度浮点（原意就是双倍精度），占 8 字节，能存的数范围更大、精度更高，只是多花点内存。日常写程序不用抠那几个字节，全书默认用 `double`，真遇到内存极紧的设备再换 `float` 也不迟。

## int 加过了头会怎样

读者：既然 `int` 只有 4 个字节，那它能装的最大数肯定有天花板吧？要是硬往上再加 1 会炸吗？

作者：问得好！天花板数字不用死背，标准库头文件 `limits.h` 里写着呢，`INT_MAX` 就代表 `int` 的最大值。敲个临时反面教材 `overflow.c` 试试看（跑完就删）：

```c
#include <stdio.h>
#include <limits.h>

int main(void) {
    printf("int 能装下的最大的数是 %d\n", INT_MAX);
    printf("再往上加 1，装的是 %d\n", INT_MAX + 1);
    return 0;
}
```

```bash
gcc -std=c17 -Wall -Wextra overflow.c -o overflow
```

```text
overflow.c: In function ‘main’:
overflow.c:6:47: warning: integer overflow in expression of type ‘int’ results in ‘-2147483648’ [-Woverflow]
    6 |     printf("再往上加 1，装的是 %d\n", INT_MAX + 1);
      |                                               ^
```

作者：编译时 gcc 就喊了 `integer overflow`（整数溢出）警告，但还是编出来了，跑出来长这样：

```text
int 能装下的最大的数是 2147483647
再往上加 1，装的是 -2147483648
```

读者：21 亿多加 1 直接绕成负 21 亿多？！这也太魔幻了吧！(っ °Д °;)っ

作者：更要命的是，整数加过头在 C 语言里叫**未定义行为**，意思是 C 标准不给任何承诺，换个编译器或编译选项，结果可能完全变样！所以数据可能很大时，一定记住 `int` 只有 4 字节的天花板。

## 按数据挑格子的速查表

作者：给你画张速查表，忘了就回来瞄一眼：

| 类型 | 装什么 | 占位记号 | 字节数 |
| --- | --- | --- | --- |
| int | 整数 | %d | 4 |
| char | 一个字符，也是小整数 | %c，看编号用 %d | 1 |
| float | 小数，精度低 | %f | 4 |
| double | 小数，精度高 | %f | 8 |

作者：字节数是咱们这类电脑上的常见值，换别的硬件平台可能不同，拿不准就拿 `sizeof` 自己量一回。

## 随堂挑战：把华氏 68 度换算成摄氏

作者：温度换算公式：摄氏度 = 5 ÷ 9 × (华氏温度 - 32)。

作者：在 `types` 里新建 `temp.c`，从 `double f = 68.0;` 出发算出摄氏度，用 `%.1f` 留一位小数，印出下面这句就算过关：

```text
华氏 68.0 度是摄氏 20.0 度
```

读者：小心翼翼盯紧 `5` 和 `9` 的写法，可不能掉进整数除法的坑里！等我跑通了再看答案！(｀・ω・´)

::: details 参考答案

仓库示例目录存了一份 [ex1_temp.c](../../../examples/02-data/06-types/ex1_temp.c)：

```c
#include <stdio.h>

int main(void) {
    double f = 68.0;
    double c = 5.0 / 9.0 * (f - 32);
    printf("华氏 %.1f 度是摄氏 %.1f 度\n", f, c);
    return 0;
}
```

关键就在 `5.0 / 9.0`：要是手滑写成 `5 / 9`，两个整数相除直接得 `0`，结果就全变成 `0.0` 了！写成 `5.0 / 9.0` 走浮点除法，才能稳稳算出 `20.0`。

:::

读者：稳稳印出 `20.0`！没有踩坑！(ﾉ>ω<)ﾉ

作者：厉害！那留个悬念考考你：三科成绩算平均分，`82 + 90 + 76 / 3` 在 C 语言里怎么会算出 `197` 呢？咱们[下一章](07-expressions.md)拆穿它！
