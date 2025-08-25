# 表达式解析

## 系统概述

本表达式解析系统是一个基于抽象语法树（AST）的数学表达式求值工具，支持变量、基本运算符和数学函数。系统通过将表达式编译为AST结构，实现了高效的重复求值能力，特别适合需要频繁计算相同表达式但变量值不同的场景。

## 使用方法

### 基本用法

```java
// 创建解析器实例
ExpressionParser parser = new ExpressionParser();

// 设置变量值
parser.setVariable("x", 2.5);
parser.setVariable("y", 1.8);

// 解析并求值表达式
double result = parser.parse("x * y + sin(x)");
System.out.println("结果: " + result);

// 编译表达式为AST并重复使用
ExprNode ast = parser.compile("x^2 + y^2");
double result1 = ast.evaluate(variables); // 使用变量映射
double result2 = parser.evaluate(ast, variables); // 等效方法
```

### 支持的运算符和函数

- 算术运算符: `+`, `-`, `*`, `/`, `^` (指数)
- 数学函数: `sin`, `cos`
- 括号: `(`和`)`用于改变运算优先级
- 变量: 由字母、数字和下划线组成，首字符不能是数字

## 性能测试

<details>
<summary>测试代码</summary>

```java
public static void main(String[] args) {
    ExpressionParser parser = new ExpressionParser();

    String[] expressions = {
            "2 + 3 * 4",
            "sin(0.5) + cos(0.5)",
            "A * t + B",
            "sin(t) * cos(t)",
            "(A + B) * (C - D) / E",
            "2^3 + 4^2"
    };

    Map<String, Double> vars = new HashMap<>();
    vars.put("A", 2.5);
    vars.put("B", 1.5);
    vars.put("C", 5.0);
    vars.put("D", 2.0);
    vars.put("E", 3.0);
    vars.put("t", 1.0);

    for (Map.Entry<String, Double> entry : vars.entrySet()) {
        parser.setVariable(entry.getKey(), entry.getValue());
    }

    for (String expr : expressions) {
        System.out.println("测试表达式: " + expr);

        long startTime = System.nanoTime();
        double originalResult = parser.parse(expr);
        long originalTime = System.nanoTime() - startTime;

        startTime = System.nanoTime();
        ExprNode ast = parser.compile(expr);
        double astResult = ast.evaluate(vars);
        long astTime = System.nanoTime() - startTime;

        startTime = System.nanoTime();
        double javaResult = javaDirectCalculation(expr, vars);
        long javaTime = System.nanoTime() - startTime;

        System.out.printf("原方法结果: %.6f, 耗时: %d ns%n", originalResult, originalTime);
        System.out.printf("AST方法结果: %.6f, 耗时: %d ns%n", astResult, astTime);
        System.out.printf("Java直接计算结果: %.6f, 耗时: %d ns%n", javaResult, javaTime);
        System.out.printf("原方法与AST方法差异: %.6f%n", Math.abs(originalResult - astResult));
        System.out.printf("原方法与Java方法差异: %.6f%n", Math.abs(originalResult - javaResult));
        System.out.println("----------------------------------------");
    }

    String perfExpr = "sin(t) * cos(t) + A * t^2 - B / t";
    int iterations = 10000;

    System.out.println("性能测试 - 表达式: " + perfExpr);
    System.out.println("迭代次数: " + iterations);

    long startTime = System.nanoTime();
    for (int i = 0; i < iterations; i++) {
        parser.parse(perfExpr);
    }
    long originalPerfTime = System.nanoTime() - startTime;

    startTime = System.nanoTime();
    ExprNode perfAst = parser.compile(perfExpr);
    for (int i = 0; i < iterations; i++) {
        perfAst.evaluate(vars);
    }
    long astPerfTime = System.nanoTime() - startTime;

    startTime = System.nanoTime();
    for (int i = 0; i < iterations; i++) {
        javaDirectCalculation(perfExpr, vars);
    }
    long javaPerfTime = System.nanoTime() - startTime;

    System.out.printf("原方法总耗时: %d ns, 平均: %.2f ns/次%n",
            originalPerfTime, (double)originalPerfTime / iterations);
    System.out.printf("AST方法总耗时: %d ns, 平均: %.2f ns/次%n",
            astPerfTime, (double)astPerfTime / iterations);
    System.out.printf("Java方法总耗时: %d ns, 平均: %.2f ns/次%n",
            javaPerfTime, (double)javaPerfTime / iterations);

    System.out.println("\n更公平的性能测试:");
    ExprNode perfAst1 = parser.compile(perfExpr);

    double A_val = vars.get("A");
    double B_val = vars.get("B");
    double t_val = vars.get("t");

    iterations = 1000000;

    startTime = System.nanoTime();
    for (int i = 0; i < iterations; i++) {
        perfAst1.evaluate(vars);
    }
    long astPerfTime2 = System.nanoTime() - startTime;

    startTime = System.nanoTime();
    for (int i = 0; i < iterations; i++) {
        double result = Math.sin(t_val) * Math.cos(t_val) + A_val * Math.pow(t_val, 2) - B_val / t_val;
    }
    long javaDirectPerfTime = System.nanoTime() - startTime;

    System.out.printf("AST方法总耗时: %d ns, 平均: %.3f ns/次%n",
            astPerfTime2, (double)astPerfTime2 / iterations);
    System.out.printf("Java直接计算总耗时: %d ns, 平均: %.3f ns/次%n",
            javaDirectPerfTime, (double)javaDirectPerfTime / iterations);
}

private static double javaDirectCalculation(String expr, Map<String, Double> vars) {
    double A = vars.getOrDefault("A", 0.0);
    double B = vars.getOrDefault("B", 0.0);
    double C = vars.getOrDefault("C", 0.0);
    double D = vars.getOrDefault("D", 0.0);
    double E = vars.getOrDefault("E", 0.0);
    double t = vars.getOrDefault("t", 0.0);

    switch (expr) {
        case "2 + 3 * 4":
            return 2 + 3 * 4;
        case "sin(0.5) + cos(0.5)":
            return Math.sin(0.5) + Math.cos(0.5);
        case "A * t + B":
            return A * t + B;
        case "sin(t) * cos(t)":
            return Math.sin(t) * Math.cos(t);
        case "(A + B) * (C - D) / E":
            return (A + B) * (C - D) / E;
        case "2^3 + 4^2":
            return Math.pow(2, 3) + Math.pow(4, 2);
        case "sin(t) * cos(t) + A * t^2 - B / t":
            return Math.sin(t) * Math.cos(t) + A * Math.pow(t, 2) - B / t;
        default:
            return 0;
    }
}
```
</details>

### 性能测试结果

#### 表1：单次表达式求值性能对比（i7-13700H + 16GB）

| 表达式                   | 原方法耗时(ns) | AST方法耗时(ns) | Java直接计算(ns) |
|-----------------------|-----------|-------------|--------------|
| 2 + 3 * 4             | 2,076,100 | 72,600      | 6,600        |
| sin(0.5) + cos(0.5)   | 1,032,000 | 114,200     | 3,700        |
| A * t + B             | 673,500   | 51,600      | 1,200        |
| sin(t) * cos(t)       | 110,900   | 163,100     | 1,700        |
| (A + B) * (C - D) / E | 151,900   | 79,200      | 1,300        |
| 2^3 + 4^2             | 82,400    | 54,500      | 2,700        |

#### 表2：重复求值性能对比（表达式: sin(t) * cos(t) + A * t^2 - B / t）

| 测试配置             | 迭代次数          | 原方法平均耗时(ns/次) | AST方法平均耗时(ns/次) | Java直接计算平均耗时(ns/次) |
|------------------|---------------|---------------|-----------------|--------------------|
| i7-13700H + 16GB | 10,000        | 6,754.73      | 337.12          | 424.17             |
| i5-3210M + 4GB   | 10,000        | 40,571.44     | 555.87          | 1,050.40           |
| i7-13700H + 16GB | 1,000,000(修正) | -             | 315.165         | 194.552            |
| i5-3210M + 4GB   | 1,000,000(修正) | -             | 459.402         | 225.510            |

**性能差异解释**：在10,000次迭代测试中，AST方法表现优于Java直接计算，这是因为测试方法存在不严谨性。Java直接计算测试中使用了字符串匹配（switch语句），每次调用都需要进行字符串比较，这引入了额外开销。而在更公平的1,000,000次迭代测试中（避免了字符串匹配开销），Java直接计算的平均耗时(194.552 ns/次)明显低于AST方法(315.165 ns/次)，这表明在去除测试方法偏差后，Java直接计算实际上比AST方法更快。AST方法的主要优势在于其灵活性和可重用性，而不是绝对性能。