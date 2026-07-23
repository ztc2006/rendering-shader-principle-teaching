# 渲染原理参考手册

## 1. PBR (Physically Based Rendering) 基础

### 1.1 渲染方程 (The Rendering Equation)

$$L_o(p, \omega_o) = \int_{\Omega} f_r(p, \omega_i, \omega_o) L_i(p, \omega_i) (\omega_i \cdot n) d\omega_i$$

- $L_o$: 出射辐射度 (outgoing radiance)
- $L_i$: 入射辐射度 (incoming radiance)
- $f_r$: BRDF (Bidirectional Reflectance Distribution Function)
- $\omega_i \cdot n$: 入射角余弦 (Lambert's cosine law)
- $\Omega$: 半球积分域

### 1.2 Cook-Torrance BRDF

$$f_r = k_d \cdot f_{lambert} + k_s \cdot f_{cook-torrance}$$

其中：
- $k_d$: 漫反射系数 ($k_d = 1 - k_s$)
- $f_{lambert} = \frac{c}{\pi}$ (Lambertian diffuse)
- $c$: 表面颜色 (albedo/baseColor)

镜面反射项：

$$f_{cook-torrance} = \frac{D \cdot F \cdot G}{4(\omega_o \cdot n)(\omega_i \cdot n)}$$

- $D$: 法线分布函数 (Normal Distribution Function)
- $F$: 菲涅尔方程 (Fresnel equation)
- $G$: 几何函数 (Geometry function)

---

## 2. 法线分布函数 (Normal Distribution Function)

### 2.1 Trowbridge-Reitz GGX

$$D_{GGX}(n, h, \alpha) = \frac{\alpha^2}{\pi((n \cdot h)^2(\alpha^2 - 1) + 1)^2}$$

- $n$: 表面法线
- $h$: 半程向量 (halfway vector)，$h = \frac{\omega_i + \omega_o}{|\omega_i + \omega_o|}$
- $\alpha$: 粗糙度平方 ($\alpha = roughness^2$)
- 特点：GGX 在高光尾部(long tail)表现优秀，适合金属和大多数材质

### 2.2 Beckmann Distribution (备选)

$$D_{Beckmann} = \frac{e^{-\frac{\tan^2\theta_h}{\alpha^2}}}{\pi \alpha^2 \cos^4\theta_h}$$

- 高光更快衰减，适合某些特殊材质

---

## 3. 几何函数 (Geometry Function)

### 3.1 Smith GGX

$$G_{Smith}(n, v, k) = \frac{n \cdot v}{(n \cdot v)(1 - k) + k}$$

其中 $k$ 的两种定义：
- 直接光照：$k = \frac{(roughness + 1)^2}{8}$
- IBL（基于图像的光照）：$k = \frac{roughness^2}{2}$

完整 Smith 几何函数：

$$G(n, v, l, k) = G_{sub}(n, v, k) \cdot G_{sub}(n, l, k)$$

### 3.2 几何函数的作用

几何函数模拟微表面自遮挡(self-shadowing)和自遮蔽(self-occlusion)：
- 视角掠射角(grazing angle)时，微表面互相遮挡 → 反射减弱
- 粗糙表面比光滑表面更容易发生微表面遮挡

---

## 4. 菲涅尔方程 (Fresnel Equation)

### 4.1 Schlick 近似

$$F_{Schlick}(h, v, F_0) = F_0 + (1 - F_0)(1 - (h \cdot v))^5$$

- $F_0$: 基础反射率 (base reflectivity at normal incidence)
- $h \cdot v$: 半程向量与视线方向的点积
- 特点：计算简单，实时渲染通用

### 4.2 F0 参考值

| 材质 | F0 (sRGB) | F0 (Linear) |
|------|-----------|-------------|
| 水 | (0.02, 0.02, 0.02) | ≈0.02 |
| 塑料 | (0.04, 0.04, 0.04) | ≈0.04 |
| 玻璃 | (0.04, 0.04, 0.04) | ≈0.04 |
| 金 | (1.00, 0.71, 0.29) | 需转换 |
| 铜 | (0.95, 0.64, 0.54) | 需转换 |
| 铁 | (0.56, 0.57, 0.58) | 需转换 |
| 铝 | (0.91, 0.92, 0.92) | 需转换 |
| 银 | (0.95, 0.93, 0.88) | 需转换 |

金属的 F0 是有色(tinted)的，非金属的 F0 是灰度(scalar/grayscale)。

---

## 5. 完整 PBR 金属/粗糙度工作流

### 5.1 输入参数

| 参数 | 说明 | 范围 |
|------|------|------|
| baseColor/albedo | 基础颜色 | RGB |
| metallic | 金属度 | 0.0 (非金属) ~ 1.0 (金属) |
| roughness | 粗糙度 | 0.0 (光滑) ~ 1.0 (粗糙) |
| ao | 环境光遮蔽 | 0.0 ~ 1.0 |

### 5.2 金属工作流关键规则

- 金属材质：$F_0 = baseColor$，$k_d = 0$（金属没有漫反射）
- 非金属材质：$F_0 = 0.04$，$k_d = baseColor \cdot (1 - metallic)$
- 插值：$F_0 = mix(vec3(0.04), baseColor, metallic)$

### 5.3 能量守恒

$$k_d = (1 - metallic) \cdot (1 - F)$$

漫反射和镜面反射的总能量不能超过入射能量。

### 5.4 IBL（基于图像的光照）

现代 PBR 不可或缺的部分。环境光照来自 Cubemap，分两部分计算：

#### 5.4.1 漫反射辐照度 (Diffuse Irradiance)

在半球上对 Cubemap 做卷积（预计算并存为辐照度贴图）：

$$L_{irradiance}(n) = \frac{1}{\pi} \int_{\Omega} L_i(\omega_i) (\omega_i \cdot n) d\omega_i$$

实时近似（取 mip 最低层的 Cubemap 采样）：

```hlsl
// 漫反射 IBL：用法线方向采样辐照度贴图
vec3 irradiance = texture(irradianceMap, N).rgb;
vec3 diffuseIBL = irradiance * albedo;
```

#### 5.4.2 镜面反射预过滤环境贴图 (Pre-filtered Environment Map)

对不同粗糙度级别的 Cubemap 做预过滤（生成 mip chain）。采样时用 roughness 选 mip level：

```hlsl
// 镜面反射 IBL：用反射方向采样预过滤环境贴图
// mip level 由粗糙度决定
float MAX_REFLECTION_LOD = 4.0;
vec3 R = reflect(-V, N);
vec3 prefilteredColor = textureLod(prefilterMap, R, roughness * MAX_REFLECTION_LOD).rgb;
```

#### 5.4.3 BRDF 积分 LUT（查找表）

将镜面反射的 BRDF 积分拆分为两部分，预计算存为 2D LUT（横轴 NdotV，纵轴 roughness）：

$$F_0 \cdot scale + bias$$

```hlsl
// 采样 BRDF LUT
vec2 envBRDF = texture(brdfLUT, vec2(max(dot(N, V), 0.0), roughness)).rg;
vec3 specularIBL = prefilteredColor * (F0 * envBRDF.x + envBRDF.y);
```

#### 5.4.4 完整 IBL 组合

```hlsl
// 菲涅尔项（用于能量守恒 — 漫反射在掠射角应减弱）
vec3 F = FresnelSchlickRoughness(max(dot(N, V), 0.0), F0, roughness);
vec3 kD = (1.0 - F) * (1.0 - metallic);

vec3 ambient = (kD * diffuseIBL + specularIBL) * ao;
```

> 关键理解：IBL 替代了传统 Phong 模型的 `ambient` 项。没有 IBL 的 PBR 在暗处看不出金属质感——这就是为什么新手常反馈"为什么我的金属看起来像塑料"。

---

## 6. 常用坐标空间与向量

| 向量 | 符号 | 计算方式 |
|------|------|----------|
| 法线 | N (n) | 顶点法线或法线贴图采样 |
| 视线方向 | V (v) | normalize(cameraPos - worldPos) |
| 光照方向 | L (l) | normalize(lightPos - worldPos) |
| 半程向量 | H (h) | normalize(V + L) |
| 反射方向 | R | reflect(-V, N) |

---

## 7. HDR 与色调映射

### 7.1 Reinhard Tone Mapping

$$L_{mapped} = \frac{L}{1 + L}$$

### 7.2 ACES Filmic Tone Mapping

更接近电影质感的色调映射，适用于 PBR 渲染管线。

### 7.3 Gamma 校正

$$L_{srgb} = L_{linear}^{1/2.2}$$

输出到屏幕前必须进行 Gamma 校正。

---

## 8. 常见渲染效果原理速查

### 8.1 延迟渲染 (Deferred Rendering)

**原理：**
将几何信息先渲染到 G-Buffer（多张纹理），光照计算在屏幕空间进行，与场景几何复杂度解耦。

**G-Buffer 典型布局：**

| RT | 通道 | 内容 |
|----|------|------|
| RT0 | RGB | Albedo (baseColor) |
| RT1 | RGB | World-space Normal |
| RT2 | R | Metallic |
| RT2 | G | Roughness |
| RT2 | B | AO |
| RT3 | RGB | World-space Position（或从深度重建） |

**从深度重建世界坐标：**

```hlsl
float depth = texture(gDepth, texCoord).r;
float4 clipPos = float4(texCoord * 2.0 - 1.0, depth, 1.0);
float4 worldPos = mul(invViewProj, clipPos);
worldPos.xyz /= worldPos.w;
```

**光照阶段关键公式（对每个光源执行 PBR）：**

```hlsl
vec3 albedo = texture(gAlbedo, texCoord).rgb;
vec3 N = texture(gNormal, texCoord).rgb;
float metallic = texture(gMetallicRoughnessAO, texCoord).r;
float roughness = texture(gMetallicRoughnessAO, texCoord).g;
float ao = texture(gMetallicRoughnessAO, texCoord).b;

vec3 Lo = vec3(0.0);
for (int i = 0; i < numLights; i++) { /* 标准 Cook-Torrance PBR */ }
vec3 color = Lo + ambient;
```

- 优点：支持大量动态光源，几何和光照解耦
- 缺点：不支持 MSAA（需额外处理），透明物体需额外 forward pass

---

### 8.2 屏幕空间反射 (SSR)

**原理：**
在屏幕空间沿反射方向做 Ray Marching，采样深度缓冲判断交点。找到交点后取该点的颜色作为反射色。找不到交点则 fallback 到 Cubemap。

**核心算法 — DDA 线性步进：**

```hlsl
vec3 RayMarchSSR(vec3 rayOrigin, vec3 rayDir, float maxDistance)
{
    float stepSize = 0.05;
    vec3 rayPos = rayOrigin;

    for (int i = 0; i < MAX_STEPS; i++)
    {
        rayPos += rayDir * stepSize;
        vec4 clipPos = mul(proj, vec4(rayPos, 1.0));
        clipPos.xyz /= clipPos.w;
        vec2 uv = clipPos.xy * 0.5 + 0.5;
        if (uv.x < 0.0 || uv.x > 1.0 || uv.y < 0.0 || uv.y > 1.0)
            break;

        float sceneDepth = texture(depthTex, uv).r;
        vec4 worldPos4 = mul(invViewProj, vec4(uv * 2.0 - 1.0, sceneDepth, 1.0));
        vec3 worldPos = worldPos4.xyz / worldPos4.w;

        if (rayPos.z > worldPos.z)
            return texture(sceneColor, uv).rgb;
    }

    return texture(fallbackCubemap, reflectDir).rgb;
}
```

**优化：** 分层步进（Hi-Z 用深度 mipmap 加速）、限制最大步数、边界渐变淡出。

**局限：** 只能反射屏幕内可见物体，屏幕边缘会出现"断裂"。

---

### 8.3 体积光 (Volumetric Light)

**原理：**
光穿过参与介质（雾、烟、灰尘）时，部分光被散射到视线方向，形成可见的"光柱"。沿视线方向积分散射光照。

**体积光渲染方程：**

$$L(s) = \int_{0}^{s} T(s') \cdot \sigma_s \cdot p(\theta) \cdot L_{light}(s') ds'$$

- $T(s') = e^{-\sigma_t \cdot s'}$（透射率，光还剩多少）
- $\sigma_t = \sigma_s + \sigma_a$（消光系数 = 散射 + 吸收）

**Henyey-Greenstein 相位函数：**

$$p_{HG}(\theta, g) = \frac{1 - g^2}{4\pi(1 + g^2 - 2g\cos\theta)^{3/2}}$$

- $g > 0$：前向散射（雾/云），$g < 0$：后向散射，$g = 0$：各向同性

**Ray Marching 实现骨架：**

```hlsl
float3 VolumetricLight(float3 rayOrigin, float3 rayDir, float maxDist, int numSteps)
{
    float stepSize = maxDist / float(numSteps);
    float3 rayPos = rayOrigin;
    float3 accumulatedLight = float3(0.0);
    float transmittance = 1.0;

    for (int i = 0; i < numSteps; i++)
    {
        rayPos += rayDir * stepSize;

        float3 lightDir = normalize(lightPos - rayPos);
        float shadow = CalculateShadow(rayPos);
        float3 lightAtPoint = lightColor * lightIntensity * shadow;

        float cosTheta = dot(rayDir, lightDir);
        float phase = HenyeyGreenstein(cosTheta, g);

        float3 scattering = phase * sigma_s * lightAtPoint * stepSize * transmittance;
        accumulatedLight += scattering;
        transmittance *= exp(-sigma_t * stepSize);
    }

    return accumulatedLight;
}
```

**优化：** 降低步数（16-32 步 + dithering）、半分辨率渲染 + 双边滤波上采样。

---

### 8.4 卡通渲染 (Cel Shading / Toon Shading)

**原理：**
将连续光照量化为离散层级，模拟动画/漫画的扁平着色。三部分：离散化漫反射 + 硬边高光 + 描边。

#### 离散化漫反射

```hlsl
float NdotL = dot(N, L);
// 方法一：step 函数（二值化）
float diffuse = smoothstep(0.4, 0.41, NdotL);
// 方法二：Ramp 纹理（多层级）
float diffuse = texture(rampTex, vec2(NdotL * 0.5 + 0.5, 0.5)).r;
```

#### 硬边高光

```hlsl
float spec = dot(N, H);
spec = step(1.0 - roughness * 0.5, spec);
float3 specColor = spec * lightColor * specularIntensity;
```

#### 描边（三种方法）

1. **背面膨胀法（最可靠）**：顶点着色器沿法线膨胀 → 膨胀的顶点渲染为黑色 → 原模型在上面正常渲染
2. **边缘检测后处理**：对 depth + normal buffer 做 Sobel 边缘检测
3. **菲涅尔描边（最简单）**：`float fresnel = pow(1.0 - abs(dot(N, V)), outlinePower);`

---

### 8.5 大气散射 (Atmospheric Scattering)

**原理：**
模拟阳光穿过大气层时的散射。Rayleigh 散射（短波长更强 → 天空是蓝的）+ Mie 散射（与波长无关 → 云是白的）。

**Rayleigh 散射截面（与波长关系）：**

$$\beta_R(\lambda, h) = \frac{8\pi^3 (n^2 - 1)^2}{3N \lambda^4} \cdot e^{-h / H_R}$$

- $H_R$：Rayleigh 标高（约 8km），$H_M$：Mie 标高（约 1.2km）
- Rayleigh 相位函数：$p_R(\theta) = \frac{3}{16\pi}(1 + \cos^2\theta)$

**波长系数（常用值）：**

```hlsl
const float3 betaR = float3(5.8e-6, 13.5e-6, 33.1e-6); // R, G, B
const float3 betaM = float3(2.0e-5, 2.0e-5, 2.0e-5);   // Mie（与波长无关）
```

**Ray Marching 骨架：**

```hlsl
float3 ComputeAtmosphericScattering(float3 rayOrigin, float3 rayDir,
                                     float3 sunDir, float3 sunColor)
{
    float tMin, tMax;
    if (!IntersectAtmosphere(rayOrigin, rayDir, planetRadius, atmosphereRadius, tMin, tMax))
        return float3(0.0, 0.0, 0.0);

    float stepSize = (tMax - tMin) / float(NUM_STEPS);
    float t = tMin;
    float3 scattering = float3(0.0, 0.0, 0.0);
    float3 transmittance = float3(1.0, 1.0, 1.0);

    for (int i = 0; i < NUM_STEPS; i++)
    {
        float3 pos = rayOrigin + rayDir * t;
        float height = length(pos) - planetRadius;

        float rayleighDensity = exp(-height / HR);
        float mieDensity = exp(-height / HM);
        float3 sunTransmittance = ComputeSunTransmittance(pos, sunDir);

        scattering += (betaR * rayleighDensity * pR +
                       betaM * mieDensity * pM) *
                      sunColor * sunTransmittance * transmittance * stepSize;

        float3 extinction = betaR * rayleighDensity + betaM * mieDensity;
        transmittance *= exp(-extinction * stepSize);
        t += stepSize;
    }
    return scattering;
}
```

**简化方案（适合游戏，无需 Ray Marching）：**

```hlsl
float3 skyColor = lerp(horizonColor, zenithColor, sqrt(N.y * 0.5 + 0.5));
float sunGlow = pow(max(dot(viewDir, sunDir), 0.0), sunGlowPower);
skyColor += sunColor * sunGlow * sunIntensity;
```
