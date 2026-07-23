# 框架适配对照指南

本文档说明如何将 Skill 生成的裸 HLSL/GLSL Shader 代码接入四种常见渲染框架。

---

## 1. 裸 OpenGL（GLSL）

### 1.1 最小 Vertex Shader 模板

```glsl
#version 450 core

layout (location = 0) in vec3 aPos;       // 顶点位置
layout (location = 1) in vec3 aNormal;     // 顶点法线
layout (location = 2) in vec2 aTexCoord;   // UV 坐标

out vec3 vWorldPos;   // 传给 Fragment Shader 的世界坐标
out vec3 vNormal;     // 传给 Fragment Shader 的 world-space 法线
out vec2 vTexCoord;

uniform mat4 uModel;
uniform mat4 uView;
uniform mat4 uProjection;

void main()
{
    vec4 worldPos = uModel * vec4(aPos, 1.0);
    vWorldPos = worldPos.xyz;
    vNormal = mat3(transpose(inverse(uModel))) * aNormal; // 法线变换（非等比缩放）
    vTexCoord = aTexCoord;
    gl_Position = uProjection * uView * worldPos;
}
```

### 1.2 最小 Fragment Shader 模板

```glsl
#version 450 core

in vec3 vWorldPos;
in vec3 vNormal;
in vec2 vTexCoord;

out vec4 FragColor;

// Uniforms — 从这里开始粘贴 Skill 生成的数学工具函数和主循环
uniform vec3 uCameraPos;
uniform vec3 uLightPos;
uniform vec3 uLightColor;
uniform float uLightIntensity;

// [粘贴 Skill 生成的函数：DistributionGGX, GeometrySmith, FresnelSchlick 等]

void main()
{
    vec3 N = normalize(vNormal);
    vec3 V = normalize(uCameraPos - vWorldPos);

    // [粘贴 Skill 生成的主光照循环]
    // ...

    FragColor = vec4(finalColor, 1.0);
}
```

### 1.3 编译与加载

```cpp
// C++ 端
GLuint vertexShader = glCreateShader(GL_VERTEX_SHADER);
glShaderSource(vertexShader, 1, &vertexSource, nullptr);
glCompileShader(vertexShader);
// 检查编译错误...

GLuint fragmentShader = glCreateShader(GL_FRAGMENT_SHADER);
glShaderSource(fragmentShader, 1, &fragmentSource, nullptr);
glCompileShader(fragmentShader);

GLuint program = glCreateProgram();
glAttachShader(program, vertexShader);
glAttachShader(program, fragmentShader);
glLinkProgram(program);

// 设置 uniform
glUseProgram(program);
glUniform3f(glGetUniformLocation(program, "uCameraPos"), camX, camY, camZ);
glUniform3f(glGetUniformLocation(program, "uLightPos"), lightX, lightY, lightZ);
```

---

## 2. 裸 Vulkan（GLSL → SPIR-V）

### 2.1 GLSL 编译为 SPIR-V

```bash
glslc -fshader-stage=vert shader.vert -o vert.spv
glslc -fshader-stage=frag shader.frag -o frag.spv
```

### 2.2 Vulkan GLSL 模板（关键差异）

```glsl
#version 450

// 使用 push constant 或 UBO 替代 uniform
layout(push_constant) uniform PushConstants {
    vec3 cameraPos;
    vec3 lightPos;
    vec3 lightColor;
    float lightIntensity;
    float metallic;
    float roughness;
} pc;

layout(location = 0) in vec3 inPosition;
layout(location = 1) in vec3 inNormal;
layout(location = 2) in vec2 inTexCoord;

layout(location = 0) out vec3 outWorldPos;
layout(location = 1) out vec3 outNormal;
layout(location = 2) out vec2 outTexCoord;

// 注意：Vulkan 的 clip space Y 轴与 OpenGL 相反
// 解决方法：在 projection matrix 中翻 Y，或用 gl_Position.y = -gl_Position.y
```

### 2.3 Vulkan 端的 Descriptor Set 布局

```cpp
// C++ 端 — 如果用 UBO 而非 push constant
VkDescriptorSetLayoutBinding uboBinding = {};
uboBinding.binding = 0;
uboBinding.descriptorType = VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER;
uboBinding.descriptorCount = 1;
uboBinding.stageFlags = VK_SHADER_STAGE_FRAGMENT_BIT;

// 用 VMA 或手动管理 uniform buffer
struct UniformBufferObject {
    glm::vec3 cameraPos;
    float padding1;
    glm::vec3 lightPos;
    float padding2;
    glm::vec3 lightColor;
    float lightIntensity;
    float metallic;
    float roughness;
    float padding3[2]; // 对齐到 16 字节边界
};
```

---

## 3. Unity（HLSL / ShaderLab）

### 3.1 完整 ShaderLab 包裹

```hlsl
Shader "Custom/PBRMetal"
{
    Properties
    {
        _BaseColor ("Base Color", Color) = (1, 1, 1, 1)
        _Metallic ("Metallic", Range(0, 1)) = 1.0
        _Roughness ("Roughness", Range(0, 1)) = 0.5
        [NoScaleOffset] _MainTex ("Albedo", 2D) = "white" {}
        [NoScaleOffset] _MetallicRoughnessMap ("Metallic(R) Roughness(G)", 2D) = "white" {}
    }

    SubShader
    {
        Tags { "RenderType"="Opaque" "RenderPipeline"="UniversalPipeline" }

        Pass
        {
            HLSLPROGRAM
            #pragma vertex vert
            #pragma fragment frag

            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"

            struct Attributes
            {
                float4 positionOS : POSITION;
                float3 normalOS : NORMAL;
                float2 uv : TEXCOORD0;
            };

            struct Varyings
            {
                float4 positionCS : SV_POSITION;
                float3 positionWS : TEXCOORD0;
                float3 normalWS : TEXCOORD1;
                float2 uv : TEXCOORD2;
            };

            TEXTURE2D(_MainTex);
            SAMPLER(sampler_MainTex);

            // [在这里粘贴 Skill 生成的函数]

            Varyings vert(Attributes IN)
            {
                Varyings OUT;
                OUT.positionCS = TransformObjectToHClip(IN.positionOS.xyz);
                OUT.positionWS = TransformObjectToWorld(IN.positionOS.xyz);
                OUT.normalWS = TransformObjectToWorldNormal(IN.normalOS);
                OUT.uv = IN.uv;
                return OUT;
            }

            float4 frag(Varyings IN) : SV_Target
            {
                // [在这里粘贴 Skill 生成的主循环]
                // 注意：Unity 的主光源方向 = GetMainLight().direction
                // Unity 的主光源颜色 = GetMainLight().color
                // Unity 摄像机位置 = GetCameraPositionWS()
                // ...
                return float4(finalColor, 1.0);
            }
            ENDHLSL
        }
    }
}
```

### 3.2 Unity 常用内置函数速查

| 裸 Shader 写法 | Unity 等价 |
|----------------|-----------|
| `cameraPos` | `GetCameraPositionWS()` |
| `lightPos - worldPos` | `GetMainLight().direction` |
| `lightColor * intensity` | `GetMainLight().color` |
| `vec3` | `float3` |
| `mix(a, b, t)` | `lerp(a, b, t)` |
| `fract(x)` | `frac(x)` |
| `inverse(mat)` | `inverse(mat)`（相同） |
| `texture(tex, uv)` | `SAMPLE_TEXTURE2D(tex, sampler, uv)` |
| `gl_Position` | `TransformObjectToHClip(posOS)` |

### 3.3 URP vs Built-in RP 注意

- **URP**：使用上面的 `Core.hlsl` 和 `Lighting.hlsl`，光是一个 `Light` 结构体
- **Built-in RP**：用 `UnityCG.cginc`，光照函数是 `UnityLight` 相关的旧 API，不推荐新项目

---

## 4. Unreal Engine（HLSL / Custom Node）

### 4.1 Material Custom Node 接入

在 Material Editor 中右键 → 添加 Custom Node → 在 Details 面板设置：

- **Code**：粘贴函数代码
- **Output Type**：`CMOT Float3`（颜色输出）或 `CMOT Float1`（标量输出）
- **Inputs**：手动添加输入引脚

### 4.2 Unreal Custom Node 示例

```hlsl
// Custom Node: DistributionGGX
// Inputs:  N (float3),  H (float3),  Roughness (float1)
// Output:  float1

float a = Roughness * Roughness;
float a2 = a * a;
float NdotH = max(dot(N, H), 0.0);
float NdotH2 = NdotH * NdotH;

float nom = a2;
float denom = (NdotH2 * (a2 - 1.0) + 1.0);
denom = PI * denom * denom;

return nom / denom;
```

### 4.3 Unreal 与裸 Shader 的关键差异

| 概念 | 裸 Shader | Unreal Material |
|------|-----------|-----------------|
| 法线 | `normalize(N)` | `PixelNormalWS` 节点（已归一化） |
| 视线方向 | `normalize(camPos - worldPos)` | `CameraVector` 节点 |
| 世界坐标 | `worldPos` | `Absolute World Position` 节点 |
| 主光源方向 | 手动传 uniform | `Skylight` + `Reflection Capture` + `Directional Light` 自动处理 |
| 环境光/IBL | 手动采样 Cubemap | Unreal 自动处理 SkyLight + Reflection Capture，直接连 `BaseColor/Roughness/Metallic` 即可 |
| PI 常量 | `#define PI 3.14159265` | Unreal 内置 `PI` 宏 |

### 4.4 Unreal PBR 的特殊性

Unreal 自带完整的 PBR 光照模型（默认就是 Cook-Torrance + GGX + IBL）。在 Unreal 中实现 PBR 通常不需要从头写 Shader——而是：

- 在 Material Editor 中将 metallic/roughness/baseColor 连到对应输出引脚
- 用 Custom Node 只在需要自定义效果时介入（如自定义 NDF 替换默认 GGX）

**警告**：如果用户选 Unreal，Skill 应默认告知"Unreal 自带完整 PBR，只需要连材质节点"，除非用户明确要求自定义 Shader 逻辑。

---

## 5. 通用 Shader 调试技巧

### 5.1 可视化法线

```hlsl
// 将法线从 [-1, 1] 映射到 [0, 1] 作为颜色输出
FragColor = vec4(N * 0.5 + 0.5, 1.0);
```

### 5.2 可视化 NdotL（诊断光照）

```hlsl
float NdotL = max(dot(N, L), 0.0);
FragColor = vec4(vec3(NdotL), 1.0); // 亮=正对光源，暗=背光
```

### 5.3 可视化单个 PBR 分量（隔离诊断）

```hlsl
// 只看漫反射
FragColor = vec4(kD * albedo / PI * NdotL * lightColor, 1.0);
// 只看镜面反射
FragColor = vec4(specular, 1.0);
// 只看菲涅尔
FragColor = vec4(F, 1.0);
```

### 5.4 常见"看起来不对"的排查

| 现象 | 可能原因 | 排查方向 |
|------|---------|---------|
| 整体偏暗 | 缺少 Gamma 校正 / 没除 PI | 检查 `FragColor = pow(color, 1.0/2.2)` |
| 金属像塑料 | 缺少 IBL 环境光 / metallic 未正确传递 | 检查 metallic 是否设为了 1.0，IBL 是否接入 |
| 高光太散 | roughness 值偏大 | 检查 `α = roughness²` 是否正确 |
| 高光太锐利 | roughness 值太小 | 同上 |
| 边缘太亮 | 缺少几何遮蔽函数 | 检查 G 函数是否被调用 |
| 颜色溢出（>1.0） | 能量不守恒 / 缺少色调映射 | 检查 `kD + kS ≤ 1.0` |
| 法线方向反了 | 法线贴图坐标空间错误 | 可视化法线（5.1）确认方向 |
