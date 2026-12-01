---
title: 【Java 25 入门指南】 01.Hello World
sidebar: 01.Hello World
date: 2026-01-22
tags: [ Java 25, 开发指南 ]
---

# Hello World

刚学 Java 时，大家印象最深的往往是那句被吐槽了很多年的 `public static void main(String[] args)`——明明只想在屏幕上打印一句话，非得先套一层 `class`，再写一串当时根本看不懂的修饰符。

在 **Java 25** 里，这一步终于彻底简化了。下面对比一下 Java 25 和传统 Java 21 的写法：

:::magic-code-group

```java [Java 25]
void main() {
    IO.println("Hello, World!");
}
```

```java [Java 21]
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

:::

### 到底省掉了什么？

在 Java 25（JEP 512 正式转正的“紧凑源文件与实例 main 方法”）中，写一个独立运行的小文件不再需要强行包一层类：

1. **省掉 `public class ...` 壳子**：只写一个 `void main()` 作为入口即可。
2. **省掉 `public static` 和 `String[] args`**：新手在还没学到“类”、“静态方法”和“字符串数组”之前，不用硬背这些关键字。
3. **提供内置的 `IO` 类**：`IO.println(...)` 默认自带，不用再写长长的 `System.out.println(...)`；以后需要从控制台读输入时，也有对应的 `IO.readln()`。

### 怎么运行它？

把左边这段代码保存为 `HelloWorld.java`，在文件所在目录打开终端，直接运行：

```bash
java HelloWorld.java
```

Java 现在支持直接运行单个 `.java` 源文件，不用先手动敲一遍 `javac HelloWorld.java` 编译成 `.class` 再执行。

> **说明**：这种紧凑写法非常适合刚入门做练习，或者平时写几十行的小脚本。等后面开始写多文件项目、需要自己定义多个类来组织代码时，我们还是会回到标准的 `class` 结构里。
