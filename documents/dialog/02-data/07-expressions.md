---
title: "表达式与运算顺序"
description: "写带括号的算式并预测结果，说清运算顺序、结合性和类型转换在算式里各管什么。"
chapter: 7
order: 7
tags: [operators]
difficulty: beginner
platform: host
c_standard: 17
---

# 表达式与运算顺序

读者：作者大大！三科考了 82、90、76，平均分怎么也是 82 分多吧，怎么可能算出 197？！难道考卷满分 200 吗？O.o

作者：哈哈哈，想想你小学学的运算顺序！

读者：(一拍脑门) 啊！先乘除后加减！！它先把 `76 / 3` 算成 `25`，再拿 `82 + 90 + 25` 凑出 `197` 的！

作者：答对了！程序可不会傻傻从左往右算，乘除本来就排在加减前头。

## 程序算出的平均分是 197

作者：先切目录：`cd ~/c-journey`，再 `mkdir expressions`，再 `cd expressions`。建份 `average.c` 亲眼看看：

```c
#include <stdio.h>

int main(void) {
    int avg = 82 + 90 + 76 / 3;
    printf("算出来的平均分是 %d\n", avg);
    return 0;
}
```

```terminal 编译运行 average.c
$ gcc -std=c17 -Wall -Wextra average.c -o average
$ ./average
算出来的平均分是 197
```

读者：果然印出了 `197`！刚才敲代码我也发现了，除号用的是 `/`，那乘号是不是也有专门的键盘符号呀？

作者：对！键盘找不着 `×` 和 `÷`，代码里乘号用 `*`，除号用 `/`。像 `82 + 90 + 76 / 3` 这种由数字、变量和运算符号拼成的算式叫**表达式**，`+ - * /` 叫**运算符**。

作者：C 语言给运算符排了座次（正式叫**优先级**），乘除比加减高一档，所以它实际算的是 `82 + 90 + (76 / 3)`。想把 82.67 救回来，咱们一关一关闯！

## 括号改顺序，同级从左往右

作者：想改顺序？请出**括号 `()`**！下面 `order.c` 摆了五道最容易看岔的算式，敲之前先拿纸把五个答案猜一遍，再跑起来对答案：

```c
#include <stdio.h>

int main(void) {
    printf("82 + 90 + 76 / 3 = %d\n", 82 + 90 + 76 / 3);
    printf("(82 + 90 + 76) / 3 = %d\n", (82 + 90 + 76) / 3);
    printf("2 + 3 * 4 = %d\n", 2 + 3 * 4);
    printf("(2 + 3) * 4 = %d\n", (2 + 3) * 4);
    printf("20 / 4 * 2 = %d\n", 20 / 4 * 2);
    return 0;
}
```

```terminal 编译运行 order.c
$ gcc -std=c17 -Wall -Wextra order.c -o order
$ ./order
82 + 90 + 76 / 3 = 197
(82 + 90 + 76) / 3 = 82
2 + 3 * 4 = 14
(2 + 3) * 4 = 20
20 / 4 * 2 = 10
```

读者：五道全猜中！(｀・ω・´) 第二行加了括号变成 `82`，小数还是被整数除法砍掉了。

作者：不错嘛！顺便说下第五行 `20 / 4 * 2`：`/` 和 `*` 优先级相同，你按小学直觉从左往右算对了 `10`。在 C 语言里，同优先级按什么方向算有个正式名字叫**结合性**，算术运算符的结合性全是从左往右（要是反着从右往左算，就会变成 `20 / 8 = 2` 了）。

作者：记不住座次也没事，最省心的绝招就是**多套括号**！想让谁先算就给谁套上 `()`，半年后你自己回来读也不用猜。

## 商归除号，余数归 %

读者：整数除法 `/` 只留商、余数直接就截掉了。那如果我真想拿到除完剩下的余数怎么办呀？

作者：单独用 **`%`（取余运算符）** 来算就行！比如 `17 % 5` 的结果是 `2`，因为 `17` 除以 `5` 商 `3` 余 `2`。`/` 负责算商，`%` 负责算余数，各司其职！

作者：写个 `seconds.c`，把 367 秒拆成几分几秒：

```c
#include <stdio.h>

int main(void) {
    int total = 367;
    int minutes = total / 60;
    int seconds = total % 60;
    printf("%d 秒是 %d 分 %d 秒\n", total, minutes, seconds);
    return 0;
}
```

```terminal 编译运行 seconds.c
$ gcc -std=c17 -Wall -Wextra seconds.c -o seconds
$ ./seconds
367 秒是 6 分 7 秒
```

读者：好方便！那我能拿小数取余吗，比如 `7.5 % 2`？

作者：绝对不行！`%` 有条死规矩：两边必须都是整数。不信敲个临时文件 `bad_mod.c` 试试（编完就删）：

```c
#include <stdio.h>

int main(void) {
    printf("%f\n", 7.5 % 2);
    return 0;
}
```

```bash
gcc -std=c17 -Wall -Wextra bad_mod.c -o bad_mod
```

```text
bad_mod.c: In function ‘main’:
bad_mod.c:4:24: error: invalid operands to binary % (have ‘double’ and ‘int’)
    4 |     printf("%f\n", 7.5 % 2);
      |                        ^
```

作者：看，直接报 `error` 了。报错大意是 `%` 不能拿 `double` 和 `int` 来算，按照[第 3 章](../01-first-program/03-read-the-error.md)学的方法，看第一条报错就能明白原因。

## 类型决定除法怎么算

作者：好，咱们回到开头算三科平均分的那道题。刚才在 `order.c` 里虽然加上了括号，可 `(82 + 90 + 76) / 3` 算出来还是 `82`，没有小数。

作者：这是因为括号只能改运算顺序，改不了类型：括号里加出来的 `248` 是 `int`，除数 `3` 也是 `int`，两边都是整数，小数照样被砍掉了。

作者：来建个 `kind.c`，看两种写法差在哪：

```c
#include <stdio.h>

int main(void) {
    int total = 248;
    int count = 3;
    double stored = total / count;
    double exact = (double)total / count;
    printf("total / count 存进 double 的是 %.2f\n", stored);
    printf("(double)total / count 是 %.2f\n", exact);
    return 0;
}
```

```terminal 编译运行 kind.c
$ gcc -std=c17 -Wall -Wextra kind.c -o kind
$ ./kind
total / count 存进 double 的是 82.00
(double)total / count 是 82.67
```

读者：哇！哪怕存进 `double stored`，算完 `total / count` 已经砍成 `82` 了，存进去也救不回来！下面那个 `(double)total` 怎么就救回来了？

作者：在变量前面套个 `(double)` 叫**强制转换**，明确告诉编译器“拿 `total` 当 `double` 来算”。只要一边成了 `double`，另一边的 `count` 会由 C 语言自动转成 `double`，这叫**隐式转换**（[上一章](06-types.md)的 `5.0 / 2` 靠的就是它）。

作者：现在把 `average.c` 修好：把 `avg` 改成 `double`，除数写成 `3.0`（字面量能直接加 `.0`，变量才需要 `(double)`）：

```c
#include <stdio.h>

int main(void) {
    double avg = (82 + 90 + 76) / 3.0;
    printf("平均分是 %.2f\n", avg);
    return 0;
}
```

```terminal 重新编译运行 average.c
$ gcc -std=c17 -Wall -Wextra average.c -o average
$ ./average
平均分是 82.67
```

读者：82.67 回来啦！197 是顺序错，82 是类型错，两个全修完就对了！(ﾉ>ω<)ﾉ

## ++ 在前在后，交出来的值不一样

作者：以后写循环（比如[第 12 章](../../03-control/12-while.md)数数）天天要给变量加 1，C 语言专门给了两个简写：`++` 叫**自增**（加 1），`--` 叫**自减**（减 1）。

作者：不过坑藏在位置里：`++` 写前面还是写后面，交出来的值不一样！建个 `increment.c`，先猜猜 `a`、`b`、`i`、`j` 各是几再跑：

```c
#include <stdio.h>

int main(void) {
    int i = 5;
    int a = i++;
    printf("i++ 交出的是 %d，i 变成 %d\n", a, i);
    int j = 5;
    int b = ++j;
    printf("++j 交出的是 %d，j 变成 %d\n", b, j);
    return 0;
}
```

```terminal 编译运行 increment.c
$ gcc -std=c17 -Wall -Wextra increment.c -o increment
$ ./increment
i++ 交出的是 5，i 变成 6
++j 交出的是 6，j 变成 6
```

读者：哦！`i` 和 `j` 自己都变成了 `6`，但 `i++` 先交出旧值 `5` 再加 1，`++j` 先加 1 再交出新值 `6`！

作者：总结得超准！单独写一行 `i++;` 或 `++i;` 效果一样（我习惯写 `i++;`）。要是塞进别的算式里，可得想清交的是旧值还是新值。

## 又改又读的算式没有答案

作者：而且千万别把 `++` 乱塞进大表达式里！你看这句：

```c
i = i++ + 1;
```

读者：右边 `i++` 既读 `i` 又改 `i`，左边 `=` 又要往 `i` 里存，这到底先算哪个呀？O.o

作者：C 语言压根没规定！敲进临时文件 `bad_seq.c` 看看 gcc 怎么骂它（看完就删）：

```c
#include <stdio.h>

int main(void) {
    int i = 5;
    i = i++ + 1;
    printf("i 是 %d\n", i);
    return 0;
}
```

```bash
gcc -std=c17 -Wall -Wextra bad_seq.c -o bad_seq
```

```text
bad_seq.c: In function ‘main’:
bad_seq.c:5:7: warning: operation on ‘i’ may be undefined [-Wsequence-point]
    5 |     i = i++ + 1;
      |     ~~^~~~~~~~~
```

作者：`-Wsequence-point`（次序点警告）就是在喊：同一个变量在一句里又读又改，顺序没凭据！虽然 gcc 13.3.0 还是编出来、连跑三次都印 `6`：

```text
i 是 6
i 是 6
i 是 6
```

作者：但这是正儿八经的**未定义行为**（[上一章](06-types.md)刚见过），换个编译器结果可能全变！记住规矩：**`i++;` 单独写一行，绝不在同一句里又改又读同一个变量**。

作者：顺便提醒另一个未定义行为：**整数除以 0**！除数是变量时编译器看不出来，跑起来多半直接崩；要是写死 `5 / 0`（比如临时文件 `d0.c`），gcc 当场发警告：

```text
d0.c: In function ‘main’:
d0.c:1:27: warning: division by zero [-Wdiv-by-zero]
    1 | int main(void) { return 5 / 0; }
      |                           ^
```

读者：记住了！写除法前先留神除数会不会变成 0！

## 复合赋值：算完存回自己

作者：像 `score = score + 15;` 这种拿自己算完存回自己的写法太常见，C 语言给了五个偷懒简写：`+=`、`-=`、`*=`、`/=`、`%=`，叫**复合赋值**。

作者：`score += 15;` 就等价于 `score = score + 15;`。建个 `compound.c` 一次试完五个，先猜猜结果再跑：

```c
#include <stdio.h>

int main(void) {
    int score = 60;
    score += 15;
    printf("加上 15 分，score 是 %d\n", score);
    score -= 25;
    printf("扣掉 25 分，score 是 %d\n", score);
    score *= 2;
    printf("乘上 2，score 是 %d\n", score);
    score /= 4;
    printf("除以 4，score 是 %d\n", score);
    score %= 7;
    printf("对 7 取余，score 是 %d\n", score);
    return 0;
}
```

```terminal 编译运行 compound.c
$ gcc -std=c17 -Wall -Wextra compound.c -o compound
$ ./compound
加上 15 分，score 是 75
扣掉 25 分，score 是 50
乘上 2，score 是 100
除以 4，score 是 25
对 7 取余，score 是 4
```

读者：60 → 75 → 50 → 100 → 25 → 4，好利落！有啥需要注意的坑吗？

作者：俩小坑：一是 `/=` 照样走整数除法（101 `/=` 4 会变 25，丢小数）；二是右边整条式子全按旧值算完才存回左边，比如 `n += n * 2` 里两个 `n` 读的都是旧值！

## 运算符顺序速查表

作者：今天碰过的运算符按优先级排好放这儿，忘了就来查，平时拿不准直接加括号最稳：

| 优先级 | 运算符 | 干什么 | 同档的顺序 |
| --- | --- | --- | --- |
| 高 | () | 括号，里头的算完才轮到外头 | 整个表达式里它算在最前 |
| 高 | ++ -- | 自增自减 | 单独一句里用，不用操心顺序 |
| 中 | * / % | 乘、除、取余 | 从左往右 |
| 低 | + - | 加、减 | 从左往右 |
| 最低 | = += -= *= /= %= | 赋值，含复合赋值 | 整个算式算完了才赋值 |

## 随堂挑战：五道算式，先猜再跑

作者：来五道综合题验收一下！新建 `check.c`，把下面五道的结果各印一行。**动键盘前先拿纸把五个答案猜出来**，再编译运行对账！顺便提示：想在 `printf` 引号里印出一个真正的 `%`，得写成 `%%` 才行哦。

1. `7 + 3 * 4 % 5 - 2` 是多少
2. `20 / 4 * 2` 是多少
3. `10 % 3 + 1.5` 是多少（想想该用啥占位符）
4. `int n = 5;` 后执行 `n += n * 2;`，`n` 变成几
5. `int m = 3;` 后执行 `int k = m++;`，`k` 和 `m` 各是几

读者：(拿笔在纸上疯狂心算) 猜完啦！我这就敲进 `check.c` 跑一遍，对完再点答案！(｀・ω・´)

::: details 参考答案

答案见示例目录 [ex1_predictions.c](../../../examples/02-data/07-expressions/ex1_predictions.c)：

```c
#include <stdio.h>

int main(void) {
    int n = 5;
    int m = 3;
    int k = m++;
    n += n * 2;
    printf("7 + 3 * 4 %% 5 - 2 = %d\n", 7 + 3 * 4 % 5 - 2);
    printf("20 / 4 * 2 = %d\n", 20 / 4 * 2);
    printf("10 %% 3 + 1.5 = %.1f\n", 10 % 3 + 1.5);
    printf("n += n * 2 以后，n 是 %d\n", n);
    printf("m++ 交给 k 的是 %d，m 变成 %d\n", k, m);
    return 0;
}
```

```terminal 编译运行 ex1_predictions.c
$ gcc -std=c17 -Wall -Wextra ex1_predictions.c -o ex1_predictions
$ ./ex1_predictions
7 + 3 * 4 % 5 - 2 = 7
20 / 4 * 2 = 10
10 % 3 + 1.5 = 2.5
n += n * 2 以后，n 是 15
m++ 交给 k 的是 3，m 变成 4
```

逐行复盘：
1. `*` 和 `%` 同档从左往右：`3 * 4` 得 `12`，`12 % 5` 得 `2`，`7 + 2 - 2 = 7`。
2. 同档从左往右：`20 / 4` 得 `5`，`5 * 2 = 10`。
3. `10 % 3` 得 `1`，遇到 `1.5` 隐式转成 `double`，算得 `2.5`，用 `%.1f` 印。
4. 右边 `n * 2` 按旧值 `5` 算得 `10`，`5 + 10 = 15` 存回 `n`。
5. `m++` 先把旧值 `3` 给 `k`，`m` 自己涨到 `4`。

:::

读者：五道全中！！不过作者大大，现在成绩还是写死在代码里的，要是同桌想算他自己的平均分，难道每次都得改代码重编吗？

作者：当然不用！[下一章](08-scanf.md)咱就教程序怎么直接从键盘把数据读进来！(｡･ω･｡)ﾉ♡
