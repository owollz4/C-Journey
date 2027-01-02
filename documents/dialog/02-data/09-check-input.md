---
title: "输入不对就停下"
description: "检查 scanf 的返回值，输入不对就让程序带着提示和退出码停下，分清 0、EOF 和残留的换行。"
chapter: 9
order: 9
tags: [io]
difficulty: beginner
platform: host
c_standard: 17
---

# 输入不对就停下

读者：作者大大！要是程序张着嘴等整数，有坏人故意敲了个 `abc` 进去，上一章的 `howmany` 虽然报了数，却还是硬着头皮往下算了一堆假结果！能直接拦住它吗？QAQ

作者：必须能！今天咱就给程序装上一道检查：要是没读到合法的数字，程序就立刻打个招呼停下来，绝不拿着错数继续往下算！

## 收不上数就自己停

作者：先建目录：`cd ~/c-journey`，然后 `mkdir input-check`，再 `cd input-check`。建份 `check_input.c` 敲进去：

```c
#include <stdio.h>

int main(void) {
    int score = 0;
    int got = 0;
    printf("请输入一个整数：");
    got = scanf("%d", &score);
    if (got != 1) {
        printf("没读到要的数，程序停下。\n");
        return 1;
    }
    printf("收到了 %d，程序接着往下走。\n", score);
    return 0;
}
```

读者：里面冒出个新词 `if` 和符号 `!=`，还有个 `return 1;`！快科普一下 O.o

作者：`if` 翻译过来就是“如果”：括号里条件成立，就执行花括号里的句子，不成立就跳过（分支的完整玩法在[下一章](../../03-control/10-if-else.md)细讲）。

作者：`!=` 念作“不等于”，所以 `got != 1` 就是“没读够 1 个数”。要是读到了整数，`got` 就是 `1`，`if` 条件不成立，程序继续往下走；要是敲了字母，`got` 是 `0`；要是输入直接到头了，`got` 是 `EOF`（end of file，文件或输入结尾，值是 `-1`）。后两种情况的 `got` 都不等于 `1`，都会被 `if` 拦下来，印完提示后程序直接执行 `return 1;` 结束运行！

作者：来跑一遍故意敲 `abc` 看看：

```terminal 字母输入的收场
$ gcc -std=c17 -Wall -Wextra check_input.c -o check_input
$ ./check_input
请输入一个整数：abc
没读到要的数，程序停下。
$ echo $?
1
```

读者：等等！下面那句 `echo $?` 是啥魔法命令？为啥印了个 `1`？

作者：`echo` 是打印命令，`$?` 装着**上一条刚跑完的程序的退出码**。程序退场时用 `return` 交回一个数给系统汇报情况：`0` 代表一切顺利，非 `0`（比如这里的 `1`）代表出岔子了！这下彻底明白前几章结尾干嘛老写 `return 0;` 了吧 (=^･ω･^=)

作者：不信喂个合法的 `7` 对照一下：

```terminal 数对的时候退出码是 0
$ ./check_input
请输入一个整数：7
收到了 7，程序接着往下走。
$ echo $?
0
```

读者：输入对了退出码是 `0`，输错了退出码是 `1`，清清楚楚！

## 输入到头了：Ctrl+D 和 EOF

作者：再把返回值 `0` 和 `-1` 的区别看清楚！建个 `eof.c` 把 `scanf` 的返回值原样印出来。咱们测两回：第一回故意敲字母 `abc` 回车，第二回什么都不敲、直接按 ++ctrl+d++ 结束输入，看看两回交回来的数字有啥不同：

```c
#include <stdio.h>

int main(void) {
    int score = 0;
    int got = 0;
    printf("请输入一个整数：");
    got = scanf("%d", &score);
    printf("scanf 交回来的是 %d\n", got);
    return 0;
}
```

```terminal 0 和 -1 的对照
$ gcc -std=c17 -Wall -Wextra eof.c -o eof
$ ./eof
请输入一个整数：abc
scanf 交回来的是 0
$ ./eof
请输入一个整数：scanf 交回来的是 -1
```

读者：第二回我啥都没敲，直接按 ++ctrl+d++，怎么那句 `scanf 交回来的是 -1` 紧贴在提示后面了？

作者：因为按 ++ctrl+d++ 不回显也不换行，它会直接告诉标准输入（学名 `stdin`）“没数据了，到头啦”，于是 `scanf` 交回 `EOF`（`-1`）。

```terminal check_input 遇到输入到头
$ ./check_input
请输入一个整数：没读到要的数，程序停下。
$ echo $?
1
```

作者：在 `check_input` 里，`0`（敲的不是数）和 `-1`（输入到头了）都不等于 `1`，所以都会被 `if (got != 1)` 稳稳拦住并交回退出码 `1`。

## 残留的换行符怎么搅局

读者：上一章你说，敲回车剩下的换行符（ASCII 编码是 `10`）很爱捣乱，它到底怎么捣乱呀？

作者：写个 `mixread.c` 亲眼见识一下！先读一个整数，再读一个字母：

```c
#include <stdio.h>

int main(void) {
    int age = 0;
    char letter = 0;
    printf("请输入一个整数：");
    scanf("%d", &age);
    printf("请输入一个字母：");
    scanf("%c", &letter);
    printf("读到的是 %c，编号是 %d\n", letter, letter);
    return 0;
}
```

```terminal 残留的换行把读取搅了
$ gcc -std=c17 -Wall -Wextra mixread.c -o mixread
$ ./mixread
请输入一个整数：18
请输入一个字母：读到的是 
，编号是 10
```

读者：欸？！我还没来得及敲字母，它怎么自己跑完了，还把句子折成了两行？！(っ °Д °;)っ

作者：原因出在 `%c` 和 `%d` 的读取规则不一样：`%d` 会自动跳过空格和回车，但 `%c` 不会跳过空白，见着什么字符就收什么！轮到它读字符时，它正好把你敲完 `18` 后留在 `stdin` 里的换行符（ASCII 编码是 `10`）当成字母收走了！

读者：那咋治它呀？

作者：在两次 `scanf` 中间垫一句 `getchar();`，把那个捣乱的换行符先吃掉！`mixread.c` 留着做纪念，另存一份 `cleanup.c`：

```c
#include <stdio.h>

int main(void) {
    int age = 0;
    char letter = 0;
    printf("请输入一个整数：");
    scanf("%d", &age);
    getchar();
    printf("请输入一个字母：");
    scanf("%c", &letter);
    printf("读到的是 %c，编号是 %d\n", letter, letter);
    return 0;
}
```

```terminal 清掉换行以后字母读到了
$ gcc -std=c17 -Wall -Wextra cleanup.c -o cleanup
$ ./cleanup
请输入一个整数：18
请输入一个字母：x
读到的是 x，编号是 120
```

读者：这回老老实实等我敲 `x` 了！不过万一我在 `18` 后面多敲了一串别的字呢？

作者：问得好！一句 `getchar()` 只能读走**一个**字符，想把整行残留字符一路清到行尾得靠循环，到[第 13 章](../../03-control/13-for.md)咱们再回来用循环彻底解决它。今天记住垫一句 `getchar()` 就能清掉那个换行符。

## 随堂小测：三种输入喂给 check_input

作者：拿 `check_input` 实测三回：一回喂合法整数，一回喂字母，一回直接 ++ctrl+d++，把每回的输出和 `echo $?` 退出码记下来，对一对答案！

::: details 参考答案

| 喂进去的输入 | 程序印出来的 | 退出码 |
| --- | --- | --- |
| 7 | 收到了 7，程序接着往下走。 | 0 |
| abc | 没读到要的数，程序停下。 | 1 |
| ++ctrl+d++ | 没读到要的数，程序停下。 | 1 |

`0` 和 `EOF`（`-1`）在 `check_input` 里走的是同一条拦截路线，想分清两者的返回值跑一遍 `eof.c` 就一目了然。

:::

## 单元二自查

作者：恭喜走完单元二！变量、类型、表达式、`scanf` 和输入检查全练到手了。来五道自查题盘一遍家底，做完再展开答案对哦！(｀・ω・´)

### 题 1：读两个整数并交换

作者：建 `ex1_swap_two.c`，读入两个整数 `a` 和 `b`，用第三个变量互换后印出交换前后。输入 `3 7`，预期输出：

```text
交换前：a 是 3，b 是 7
交换后：a 是 7，b 是 3
```

::: details 参考答案

示例见 [ex1_swap_two.c](../../../examples/02-data/09-check-input/ex1_swap_two.c)，套路还是[第 5 章](05-variables.md)的三杯水交换：

```c
#include <stdio.h>

int main(void) {
    int a = 0;
    int b = 0;
    int t = 0;
    printf("请输入两个整数：");
    scanf("%d %d", &a, &b);
    printf("交换前：a 是 %d，b 是 %d\n", a, b);
    t = a;
    a = b;
    b = t;
    printf("交换后：a 是 %d，b 是 %d\n", a, b);
    return 0;
}
```

```terminal 编译运行 ex1_swap_two.c
$ gcc -std=c17 -Wall -Wextra ex1_swap_two.c -o ex1_swap_two
$ ./ex1_swap_two
请输入两个整数：3 7
交换前：a 是 3，b 是 7
交换后：a 是 7，b 是 3
```

:::

### 题 2：算两个整数的商和余数

作者：建 `ex2_quotient.c`，读两个整数，分别印商和余数。输入 `17 5`，预期输出：

```text
17 / 5 = 3
17 % 5 = 2
```

::: details 参考答案

示例见 [ex2_quotient.c](../../../examples/02-data/09-check-input/ex2_quotient.c)，别忘印 `%` 要写 `%%`：

```c
#include <stdio.h>

int main(void) {
    int a = 0;
    int b = 0;
    printf("请输入两个整数：");
    scanf("%d %d", &a, &b);
    printf("%d / %d = %d\n", a, b, a / b);
    printf("%d %% %d = %d\n", a, b, a % b);
    return 0;
}
```

```terminal 编译运行 ex2_quotient.c
$ gcc -std=c17 -Wall -Wextra ex2_quotient.c -o ex2_quotient
$ ./ex2_quotient
请输入两个整数：17 5
17 / 5 = 3
17 % 5 = 2
```

:::

### 题 3：带括号和不带括号的运算顺序

作者：建 `ex3_order.c`，读三个整数，分别印 `(a + b) * c` 和 `a + b * c`。输入 `2 3 4`，预期输出：

```text
(2 + 3) * 4 = 20
2 + 3 * 4 = 14
```

::: details 参考答案

示例见 [ex3_order.c](../../../examples/02-data/09-check-input/ex3_order.c)：

```c
#include <stdio.h>

int main(void) {
    int a = 0;
    int b = 0;
    int c = 0;
    printf("请输入三个整数：");
    scanf("%d %d %d", &a, &b, &c);
    printf("(%d + %d) * %d = %d\n", a, b, c, (a + b) * c);
    printf("%d + %d * %d = %d\n", a, b, c, a + b * c);
    return 0;
}
```

```terminal 编译运行 ex3_order.c
$ gcc -std=c17 -Wall -Wextra ex3_order.c -o ex3_order
$ ./ex3_order
请输入三个整数：2 3 4
(2 + 3) * 4 = 20
2 + 3 * 4 = 14
```

:::

### 题 4：读数量和单价，输入不对就退场

作者：建 `ex4_total.c`，用 `int` 收数量、`double` 收单价，返回值不是 `2` 就印提示并 `return 1`。输入 `3 2.5`，预期输出 `总价是 7.50`（退出码 `0`）；把单价换成 `x` 则印提示且退出码 `1`。

::: details 参考答案

示例见 [ex4_total.c](../../../examples/02-data/09-check-input/ex4_total.c)：

```c
#include <stdio.h>

int main(void) {
    int count = 0;
    double price = 0.0;
    int got = 0;
    printf("请输入数量和单价：");
    got = scanf("%d %lf", &count, &price);
    if (got != 2) {
        printf("数量和单价没读全，程序停下。\n");
        return 1;
    }
    printf("总价是 %.2f\n", count * price);
    return 0;
}
```

```terminal 合法输入的退出码
$ gcc -std=c17 -Wall -Wextra ex4_total.c -o ex4_total
$ ./ex4_total
请输入数量和单价：3 2.5
总价是 7.50
$ echo $?
0
```

```terminal 数没读全的退出码
$ ./ex4_total
请输入数量和单价：3 x
数量和单价没读全，程序停下。
$ echo $?
1
```

:::

### 题 5：读一个字符并印出它的编号

作者：建 `ex5_char_code.c`，读一个字符，印出字符和它的编号。输入 `A`，预期输出：

```text
收到的是 A，编号是 65
```

::: details 参考答案

示例见 [ex5_char_code.c](../../../examples/02-data/09-check-input/ex5_char_code.c)：

```c
#include <stdio.h>

int main(void) {
    char letter = 0;
    printf("请输入一个字符：");
    scanf("%c", &letter);
    printf("收到的是 %c，编号是 %d\n", letter, letter);
    return 0;
}
```

```terminal 编译运行 ex5_char_code.c
$ gcc -std=c17 -Wall -Wextra ex5_char_code.c -o ex5_char_code
$ ./ex5_char_code
请输入一个字符：A
收到的是 A，编号是 65
```

:::

读者：五道自查全拿下啦！ヾ(≧▽≦*)o 不过作者大大，刚才 `check_input` 虽然能拦住 `abc`，可要是有人考百分制却输入个 `120` 分，它居然照单全收了！

作者：好敏锐！想让程序学会“看分数走不同的路”，就轮到单元三的分支和循环登场啦，咱们[下一章](../../03-control/10-if-else.md)见！(｡･ω･｡)ﾉ♡
