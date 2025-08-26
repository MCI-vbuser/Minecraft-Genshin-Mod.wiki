# 着色器注入器

## 概述

该项目是一个用于 Minecraft 1.12.2 Forge 模组的后处理着色器注入系统，支持多通道着色器渲染、深度纹理处理、动态分辨率适应和帧缓冲管理。它允许开发者加载、管理和应用自定义的 GLSL 着色器，实现对游戏画面的实时后处理效果。

---

## 核心组件

### 1. `RenderEventHandler.java`
负责处理游戏渲染事件，包括窗口尺寸变化检测、着色器应用和资源管理。

#### 主要方法：
- `onClientTick()`：检测窗口尺寸变化。
- `onRenderGameOverlay()`：在渲染时应用着色器。
- `resetFramebuffers()`：重置帧缓冲区。
- `toggleShaders()`：切换着色器开关状态。

---

### 2. `ShaderManager.java`
核心着色器管理类，负责加载、编译、链接和应用着色器，管理帧缓冲区（Ping-Pong FBO）和深度纹理。

#### 主要方法：
- `loadShaders()`：加载顶点和片段着色器对。
- `applyShader()`：应用着色器渲染通道。
- `setupFramebuffers()`：创建或更新帧缓冲区。
- `cleanup()`：清理所有着色器和帧缓冲区资源。

#### 着色器 uniforms 支持：
- `colorTexture`：颜色纹理（绑定到 `GL_TEXTURE0`）
- `depthTexture`：深度纹理（绑定到 `GL_TEXTURE1`）
- `resolution`：屏幕分辨率（vec2）
- `time`：运行时间（float，秒）
- `near`：近平面距离（默认 0.05）
- `far`：远平面距离（默认 1000.0）

---

### 3. `ShaderProgram.java`
封装了 OpenGL 着色器程序的生命周期管理，支持顶点和片段着色器的附加、链接和使用。

#### 主要方法：
- `attachVertexShader()` / `attachFragmentShader()`：附加着色器。
- `link()`：链接程序。
- `use()` / `release()`：启用/禁用着色器。
- `setUniform*()`：设置 uniform 变量。

---

## 着色器示例：`depth.frag`

该片段着色器实现了基于深度信息的边缘检测和颜色映射效果。

<details>
<summary>depth.frag</summary>

```glsl
#version 120

varying vec2 texCoord;

uniform sampler2D colorTexture;
uniform sampler2D depthTexture;
uniform vec2 resolution;
uniform float near;
uniform float far;

float linearizeDepth(float depth) {
    return (2.0 * near) / (far + near - depth * (far - near));
}

void main() {
    vec4 color = texture2D(colorTexture, texCoord);
    float depth = texture2D(depthTexture, texCoord).r;

    float linearDepth = linearizeDepth(depth);

    vec3 depthColor = vec3(linearDepth * 0.5, linearDepth, linearDepth * 2.0);
    depthColor = clamp(depthColor, 0.0, 1.0);

    vec2 texelSize = 1.0 / resolution;
    float edge = 0.0;

    for (int x = -1; x <= 1; x++) {
        for (int y = -1; y <= 1; y++) {
            if (x == 0 && y == 0) continue;
            vec2 offset = vec2(x, y) * texelSize * 2.0;
            float neighborDepth = texture2D(depthTexture, texCoord + offset).r;
            edge += abs(linearizeDepth(depth) - linearizeDepth(neighborDepth));
        }
    }

    edge = clamp(edge * 100.0, 0.0, 1.0);

    vec3 finalColor = mix(color.rgb, depthColor, 0.5);
    finalColor = mix(finalColor, vec3(1.0, 0.0, 0.0), edge * 0.9);

    gl_FragColor = vec4(finalColor, color.a);
}
```
</details>

### 功能：
- 线性化深度值（从 NDC 空间转换到视图空间）
- 基于深度生成颜色（蓝-绿-黄渐变）
- 使用 Sobel 风格边缘检测突出深度不连续区域
- 混合原始颜色和深度颜色

### 效果截图参考：
<div style="width:100%; padding-top:54.74%; position:relative;">
  <div style="position:absolute; top:0; left:0; width:100%; height:100%;">
    <img src="https://github.com/user-attachments/assets/6277cad0-948f-44d4-911d-353abd361924" alt="depth" style="width:100%; height:100%; object-fit: contain;" />
  </div>
</div>
（注：实际效果需在游戏中查看，图中为深度可视化效果）

---

## 使用指南

### 1. 添加着色器文件
将 `.vert` 和 `.frag` 文件放入资源目录：
```
resources/assets/particulate/shaders/post/
```

### 2. 加载默认着色器
取消 `RenderEventHandler.loadDefaultShaders()` 中的注释并指定着色器路径：
```java
ShaderManager.loadShaders(
    baseVert, 
    new ResourceLocation("particulate:shaders/post/depth.frag")
);
```

### 3. 动态切换着色器
```java
RenderEventHandler handler = new RenderEventHandler();
handler.toggleShaders(); // 切换开关
handler.reloadShaders(); // 重新加载
```

---

## 注意事项

- 仅支持 OpenGL 2.1（GLSL 120）
- 依赖 LWJGL 和 Forge 事件系统
- 深度纹理仅在支持 FBO 的硬件上可用
- 多通道着色器会显著影响性能

---

## 扩展建议

- 支持更多 uniform 类型（如矩阵、数组）
- 添加配置文件支持动态着色器加载
- 确保 OptiFine 兼容
- 添加热重载功能（开发时）