---
title: "把数据读进来"
description: "用 scanf 读整数和小数去计算，说清 & 在这里要的是什么，知道返回值是读到了几个。"
chapter: 8
order: 8
tags: [io]
difficulty: beginner
platform: host
c_standard: 17
---

# 把数据读进来

读者：作者大大！前面写程序全靠把数字写死在代码里，同桌想算 `25 + 75` 还得帮他改源码重编，也太傻了吧 QAQ

作者：哈哈，今天就教程序长出“耳朵”，直接从键盘听你的数字！干这活的 C 语言老伙计叫 `scanf`（scan formatted，格式化扫描输入）。

## 程序开口要数了

作者：老规矩先建本章子目录：`cd ~/c-journey`，然后 `mkdir scanf`，再 `cd scanf`。建份 `add_two.c` 敲进去：

```c
#include <stdio.h>

int main(void) {
    int a = 0;
    int b = 0;
    printf("请输入两个整数，用空格隔开：");
    scanf("%d %d", &a, &b);
    printf("%d + %d = %d\n", a, b, a + b);
    return 0;
}
```

读者：等等！`scanf("%d %d", &a, &b);` 里怎么多了两个 `&` 符号呀？`printf` 都不写 `&` 的！O.o

作者：好眼力！`printf` 和 `scanf` 是一对反着干活的搭档：一个往屏幕送数，一个从键盘收数。引号里那串东西统称**格式串**，`"%d %d"` 意思是收两个整数。

作者：至于 `&a`，如果你只写 `a`，传给 `scanf` 的只是格子里现在的数字 `0`，`scanf` 拿着一个 `0` 根本不知道格子在哪儿！

作者：写成 `&a`，传给 `scanf` 的就是 **`a` 的内存地址**。内存地址就是变量在内存里对应的具体位置编号，就好比你网购时填的快递门牌号，快递员只有拿到门牌号，才能把包裹准确送到你家门口。`scanf` 拿到 `a` 的内存地址，才能把从键盘读到的数准确放进 `a` 这个格子里！

作者：关于内存地址的完整内容到[第 24 章](../../06-pointers/24-addresses.md)再展开，今天先记住用 `scanf` 往变量里读数时，变量前面要加上 `&` 就行。

作者：来编译跑跑看：

```terminal 编译运行 add_two.c
$ gcc -std=c17 -Wall -Wextra add_two.c -o add_two
$ ./add_two
请输入两个整数，用空格隔开：3 4
3 + 4 = 7
```

读者：敲完 `3 4` 回车，真的算出来 `3 + 4 = 7` 了！(ﾉ>ω<)ﾉ 要是我把 `3` 和 `4` 分两行敲呢？

```terminal 数各占一行也能读
$ ./add_two
请输入两个整数，用空格隔开：3
4
3 + 4 = 7
```

作者：一样行！`%d` 读数时会自动跳过空格、回车这些空白，撞见数字才收；格式串里那个空格也是同样意思，表示这里不管隔几个空白都行。

## 格式串里写了什么就得给什么

作者：刚才咱们用空格隔开两个数字，其实格式串里除了占位符，还能写普通字符。不过一旦写了，你输入时就得老老实实原样配对！

作者：咱们建份 `comma.c`，把格式串里的空格换成英文逗号 `,` 试试：

```c
#include <stdio.h>

int main(void) {
    int a = 0;
    int b = 0;
    printf("请输入两个整数，用逗号隔开：");
    scanf("%d,%d", &a, &b);
    printf("%d + %d = %d\n", a, b, a + b);
    return 0;
}
```

读者：等等！这两段代码看着几乎一模一样啊，不就只有第 7 行 `scanf` 里把空格换成了逗号吗？O.o

作者：眼真尖！别小看这一个字符的差别：前面 `add_two.c` 写的是 `"%d %d"`，空格表示可以隔任意空白；现在 `comma.c` 写的是 `"%d,%d"`，这个英文逗号是普通字符，输入时必须原样敲出来才行！来，先按要求输入 `3,4` 跑一遍：

```terminal 逗号格式串配逗号输入
$ gcc -std=c17 -Wall -Wextra comma.c -o comma
$ ./comma
请输入两个整数，用逗号隔开：3,4
3 + 4 = 7
```

读者：输入 `3,4` 正常算出 `7` 了！那要是我忘了敲逗号，顺手输成空格 `3 4` 会怎样呀？

作者：来，敲一遍空格 `3 4` 亲眼看看结果：

```terminal 空格输入喂给逗号格式串
$ ./comma
请输入两个整数，用逗号隔开：3 4
3 + 0 = 3
```

读者：哈？！程序既不报错也不提醒，直接拿 `b` 里的旧值 `0` 算出了 `3 + 0 = 3`？！(っ °Д °;)っ

作者：因为 `scanf` 读完 `3` 之后接着去找逗号，发现后面是空格不是逗号，就直接停止读取了，第二个 `%d` 压根没执行！其实 `scanf` 心里清楚自己成功读到了几个数，你一问它就说。

## 读到了几个，返回值说的就是几

作者：`scanf` 干完活会交回来一个整数，叫**返回值**，表示这趟成功读到了几个数。写个 `howmany.c` 接住它看看：

```c
#include <stdio.h>

int main(void) {
    int a = 0;
    int b = 0;
    int got = 0;
    printf("请输入两个整数：");
    got = scanf("%d %d", &a, &b);
    printf("读到了 %d 个\n", got);
    printf("a 是 %d，b 是 %d\n", a, b);
    return 0;
}
```

```terminal 返回值是读到的个数
$ gcc -std=c17 -Wall -Wextra howmany.c -o howmany
$ ./howmany
请输入两个整数：3 4
读到了 2 个
a 是 3，b 是 4
$ ./howmany
请输入两个整数：3
读到了 1 个
a 是 3，b 是 0
```

读者：等等！我试着只敲一个 `3` 回车，程序怎么僵在原地不动了？坏了吗 O.o

作者：没坏！它在傻等第二个数呢！我头一回也干等了半天，按下 ++ctrl+d++ 告诉它“输入到头了”，它就会松手并返回 `1`！只要返回值跟你要读的个数对不上，就说明输入出了岔子。具体怎么在程序里拦截这种错误输入，咱们[下一章](09-check-input.md)马上讲。

## 读小数得用 %lf

读者：那读 `double` 小数也是用 `%f` 吗？

作者：注意啦，这是新手高频踩坑点！`printf` 印 `double` 用 `%f`，但 `scanf` 读 `double` 必须用 **`%lf`**（`l` 是 long，对应双精度 `double`；`%f` 只配给 `float`）。建份 `price.c` 跑一遍：

```c
#include <stdio.h>

int main(void) {
    double price = 0.0;
    printf("请输入一件商品的价钱：");
    scanf("%lf", &price);
    printf("价钱是 %.2f\n", price);
    return 0;
}
```

```terminal 编译运行 price.c
$ gcc -std=c17 -Wall -Wextra price.c -o price
$ ./price
请输入一件商品的价钱：3.5
价钱是 3.50
```

读者：要是我手滑把 `%lf` 写成了 `%f` 会怎样？

作者：咱敲个临时反面教材 `bad_fmt.c` 看看 gcc 的反应：

```c
#include <stdio.h>

int main(void) {
    double price = 0.0;
    printf("请输入一件商品的价钱：");
    scanf("%f", &price);
    printf("价钱是 %.2f\n", price);
    return 0;
}
```

```bash
gcc -std=c17 -Wall -Wextra bad_fmt.c -o bad_fmt
```

```text
bad_fmt.c: In function ‘main’:
bad_fmt.c:6:13: warning: format ‘%f’ expects argument of type ‘float *’, but argument 2 has type ‘double *’ [-Wformat=]
    6 |     scanf("%f", &price);
      |            ~^   ~~~~~~
      |             |   |
      |             |   double *
      |             float *
      |            %lf
```

作者：gcc 直接发 `warning` 甚至把 `%lf` 标出来了。要是无视警告强行运行，`scanf` 会按 4 字节的 `float` 格式往 8 字节的 `double` 格子里硬塞数据，这属于**未定义行为**！我实测喂 `3.5`，印出来的直接成了 `0.00`，数据整个错掉了！记死：**`scanf` 里 `%lf` 配 `double`，`%f` 配 `float`**。

## 输入是一串排队的字符

作者：再教你一个超重要的幕后真相：你敲进去的 `3 4` 加回车，在程序眼里其实是一串排着队的字符：

| 输进来的字符 | scanf 怎么对它 | 它的下场 |
| --- | --- | --- |
| 3 | 装进 a | 取走了 |
| 空格 | 跳过，找下一个数 | 取走了 |
| 4 | 装进 b | 取走了 |
| 换行符（回车） | 没人碰它 | 留在原地 |

读者：那个回车变成的换行符，还留在队伍里没走？！

作者：不信咱们拿 `getchar()`（get char，从输入里抓一个字符，同样住在 `<stdio.h>` 里，详解见[第 13 章](../../03-control/13-for.md)）验证一下！写份 `leftover.c`：

```c
#include <stdio.h>

int main(void) {
    int a = 0;
    int b = 0;
    int left = 0;
    printf("请输入两个整数：");
    scanf("%d %d", &a, &b);
    left = getchar();
    printf("留在输入里的字符，编号是 %d\n", left);
    return 0;
}
```

```terminal getchar 读到的是留下的换行符
$ gcc -std=c17 -Wall -Wextra leftover.c -o leftover
$ ./leftover
请输入两个整数：3 4
留在输入里的字符，编号是 10
```

读者：`10`？！这是啥字符的编号呀？

作者：跟[第 6 章](06-types.md)里 `'A'` 的 ASCII 编码是 `65` 一样，`10` 就是**换行符** `\n` 的 ASCII 编码！留在输入队列里的字符不会凭空消失，[下一章](09-check-input.md)你就知道它有多爱捣乱了。

## 随堂挑战：读三个数算平均分

作者：轮到你出手！新建 `average3.c`，用 `scanf` 读三个整数，算出平均分并用 `%.2f` 保留两位小数。输入 `82 90 76`，印出下面这行就算过关：

```text
平均分是 82.67
```

读者：三个 `%d` 配三个 `&`，再除以 `3.0`！作者大大别剧透，我这就去敲！(｀・ω・´)

::: details 参考答案

答案见示例目录 [ex1_average3.c](../../../examples/02-data/08-scanf/ex1_average3.c)：

```c
#include <stdio.h>

int main(void) {
    int a = 0;
    int b = 0;
    int c = 0;
    printf("请输入三个整数，用空格隔开：");
    scanf("%d %d %d", &a, &b, &c);
    printf("平均分是 %.2f\n", (a + b + c) / 3.0);
    return 0;
}
```

```terminal 编译运行 ex1_average3.c
$ gcc -std=c17 -Wall -Wextra ex1_average3.c -o ex1_average3
$ ./ex1_average3
请输入三个整数，用空格隔开：82 90 76
平均分是 82.67
```

`3.0` 保证走浮点除法，稳稳印出 `82.67`！

:::

读者：过关！同桌终于也能算自己的平均分啦！(ﾉ>ω<)ﾉ

作者：临走留个小实验：再去跑一遍 `add_two`，这回故意用逗号喂它 `3,4`，看看 `b` 里装的是几。顺便想想，要是有人故意敲 `abc` 捣乱怎么办，咱们[下一章](09-check-input.md)见！
