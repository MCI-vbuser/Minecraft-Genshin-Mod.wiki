# Particulate 模组文档

## 概述

Particulate 是一个用于 Minecraft 的视效增强模组，提供了粒子系统、自定义方块渲染和后处理着色器功能。本模组允许开发者通过数学表达式控制粒子行为，实现复杂的视觉效果，并支持自定义方块渲染和全屏后处理效果。

> fuck-u-code评分：37.72/100

## 核心功能

### 1. 粒子系统

#### 1.1 表达式驱动的粒子
模组使用数学表达式控制粒子的位置、颜色和尺寸：

```java
// 示例：创建基于表达式的粒子
new ParticulateSimple(world, x, y, z, 
                     "sin(t)", "0", "cos(t)",  // 位置表达式 (x, y, z)
                     "1", "1", "1", "1",       // 颜色表达式 (r, g, b, a)
                     "0.05", 80);              // 尺寸表达式和生命周期
```

#### 1.2 预设粒子类型
- **普通粒子**：使用原版粒子系统
- **简单表达式粒子**：基于数学表达式的粒子运动
- **树叶粒子**：模拟树叶飘落效果
- **粒子簇**：基于数学公式生成的粒子群

#### 1.3 数学表达式系统
（已有详细文档，此处略述）
- 支持变量、常量、运算符和函数
- 实时编译和计算
- 变量映射表机制

### 2. 自定义方块渲染

#### 2.1 方块渲染器
`BlockRenderer` 类管理自定义方块的渲染：

```java
// 添加自定义方块
BlockRenderer.addBlock(position, blockState);

// 移除自定义方块
BlockRenderer.removeBlock(position);
```

#### 2.2 渲染特性
- 独立于实际世界方块的渲染系统
- 支持方块状态缓存优化性能
- 自动处理摄像机移动和视角变化

#### 2.3 网络同步
通过数据包系统在客户端和服务器之间同步方块状态：

```java
// 发送方块渲染指令
Particulate.renderBlock(player, pos, block, meta);
```

### 3. 命令系统

#### 3.1 粒子命令 (`/cmdp`)
```minecraft
/cmdp <粒子ID> <x> <y> <z>
/cmdp 50 <x> <y> <z>                    # 特殊粒子效果
/cmdp 51 <x> <y> <z>                    # 粒子簇效果
```

#### 3.2 方块命令 (`/cmdb`)
```minecraft
/cmdb <玩家> setblock <x> <y> <z> <方块> <元数据>
/cmdb <玩家> fill <x1> <y1> <z1> <x2> <y2> <z2> <方块> <元数据>
```

### 4. 网络通信

#### 4.1 数据包类型
- `PacketCommon`: 普通粒子同步
- `PacketSimple`: 表达式粒子同步
- `PacketBlock`: 方块渲染指令
- `PacketTCB`: 客户端方块状态同步
- `PacketTSB`: 服务器方块状态请求

#### 4.2 网络通道
```java
// 注册网络通道
networkWrapper = NetworkRegistry.INSTANCE.newSimpleChannel("ParticulateChannel");
```

### 5. 着色器系统
（已有详细文档，此处略述）

- 多通道后处理着色器
- 乒乓缓冲区技术
- 自动分辨率适应
- 深度纹理支持

## API 参考

### 核心类

#### Particulate (主类)
```java
// 发送方块渲染指令
public static void renderBlock(EntityPlayerMP player, BlockPos pos, Block block, int meta)
```

#### ParticleUtil
```java
// 注册自定义粒子类型
public static EnumParticleTypes registerParticleSystem(String enumName, String name, 
                                                     int id, boolean ignoreRange, 
                                                     int argumentCount, IParticleFactory factory)

// 初始化粒子系统
public static void init()
```

#### ExpressionParser
```java
// 编译数学表达式
public ExprNode compile(String expression)

// 支持的运算符: +, -, *, /, ^
// 支持的函数: sin, cos
```

### 扩展指南

#### 添加新粒子类型
1. 继承 `Particle` 类或使用 `ParticulateSimple`
2. 在 `ParticleUtil.init()` 中注册新粒子
3. 创建对应的粒子工厂

#### 添加新着色器效果
1. 在 `shaders/post/` 目录添加着色器文件
2. 在 `RenderEventHandler.loadDefaultShaders()` 中注册
3. 着色器可以使用统一变量: `colorTexture`, `depthTexture`, `resolution`, `time`

#### 自定义方块渲染
1. 使用 `BlockRenderer.addBlock()` 添加自定义方块
2. 实现特定的渲染逻辑（如果需要）
3. 使用网络同步确保客户端一致性

## 示例代码

### 创建表达式粒子
```java
// 创建圆形运动的粒子
ParticulateSimple particle = new ParticulateSimple(
    world, x, y, z,
    "sin(t)", "0", "cos(t)",     // 位置表达式
    "1", "1", "1", "1",          // 颜色表达式 (白色)
    "0.05", 80                   // 尺寸和生命周期
);
```

### 使用命令系统
```java
// 在命令中生成粒子簇
ClusterSpawner.spawn(world, x, y, z, 
                    "x*x+y*y+z*z-1", 0.2,  // 球体公式
                    120, 255, 80, 255);    // 生命周期和颜色
```

### 添加自定义着色器
```java
// 在 RenderEventHandler 中加载自定义着色器
ShaderManager.loadShaders(
    new ResourceLocation("modid:shaders/custom.vert"),
    new ResourceLocation("modid:shaders/custom.frag")
);
```

## 性能优化建议

1. **粒子系统**
    - 合理设置粒子生命周期
    - 使用表达式缓存避免重复编译
    - 限制同时活跃的粒子数量

2. **方块渲染**
    - 使用 `ConcurrentHashMap` 存储方块快照
    - 实现 Quad 数据缓存
    - 定期清理不再需要的方块

3. **着色器**
    - 使用多通道着色器时注意性能开销
    - 合理设置帧缓冲区大小
    - 在不需要时禁用着色器效果