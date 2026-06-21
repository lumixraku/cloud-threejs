# Cloud in Three.js

把一朵 3D 风格化云朵导入网页，用自定义着色器实时渲染成卡通/手绘风格的效果。

> ⚠️ **关于云朵模型的特别说明**
>
> 本项目里的云朵 **`cloud.glb` 不是手工建模的**，而是用 **Blender 的「Cloud Paint - Stylized Cloud Generator」插件**生成的。
> - 插件主页：https://superhivemarket.com/products/cloud-paint （Superhive / 原 Blender Market，付费插件）
> - 该插件原本是为 **Blender + EEVEE** 设计的，它漂亮的体积感**主要来自一套 EEVEE 专用着色器**，这套着色器**无法随 glTF 导出**（glTF 只能带「网格 + PBR 材质」）。
> - 因此本项目里 Three.js 的云朵外观，是**用自定义 ShaderMaterial 在网页里重新实现**的近似效果，并非插件原始着色器。

---

## 效果预览

| 默认顶光 | 低角度侧光 | 高位逆侧光 |
|---|---|---|
| ![hero](screenshots/01-hero.png) | ![sidelight](screenshots/02-sidelight.png) | ![backlight](screenshots/03-backlight.png) |

三张图是同一朵云、**只改了太阳角度**（右上角控制面板），明暗为实时计算。

---

## 运行

需要本地 HTTP 服务（glTF 不能用 `file://` 直接打开）：

```bash
cd cloud-threejs
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

操作：
- **拖动** = 相机绕云旋转
- **滚轮** = 缩放
- **右键拖动** = 平移
- **右上角面板** = 调太阳角度与风格

---

## 它是怎么做出来的

### 1. 模型导出（Blender 端）

Cloud Paint 生成的几何体是**大量乱朝向的散布卡片**，直接导出到 Three.js 会变成一堆碎三角片（因为撑起体积感的是着色器，不是几何体本身）。

解决办法：在 Blender 里给云加 **Voxel Remesh 修改器**，把这堆碎片重建成一层**干净、均匀、封闭的光滑外壳**（约 2 万面），再导出为 `cloud.glb`（约 0.69MB）。

> 经验教训：**不要用激进的 Decimate（如 Ratio 0.1）减面**，它会把圆润的云团塌缩成尖锐碎片。Voxel Remesh 才是这类有机体的正解。

### 2. 网页渲染（Three.js 端）

`index.html` 里的自定义 `ShaderMaterial`：

- **真实几何法线** + `dot(N, 太阳方向)` 做漫反射 —— 实时计算，跟着太阳走（与相机视角无关，这是物理正确的）
- **卡通分层（toon banding）** —— 模拟手绘色阶
- **亮部色 / 暗部色** 双色混合 —— 顶白、底蓝
- **边缘光（rim）** —— 轮廓提亮

`cloud.glb` 经检查只含 `POSITION` + `NORMAL`，**不带任何顶点颜色或贴图**，所有明暗都是着色器实时算出来的。

---

## 控制面板参数

| 参数 | 说明 |
|---|---|
| 太阳 · 方位角 / 高度角 | 太阳方向，决定亮面/暗面位置 |
| 卡通分层 | 色阶层数，越大越平滑 |
| 边缘光 | 轮廓提亮强度 |
| 环境光底 | 背光面的最低亮度，避免纯黑 |
| 亮部色 / 暗部色 | 云的受光色与阴影色 |
| 云自转 | 让云缓慢自转（便于观察实时光照） |

---

## 已知限制 / 可继续做的

- **没有真正的自投影阴影**（团块之间互相遮挡的影子）。当前暗部只是「背光面 = 暗」，要做需上 shadow map 或烘焙 AO。
- Voxel Remesh 后会丢失精细小起伏（对卡通云通常是好事）。
- 如需更小体积，glTF 导出时可勾选 **Draco 压缩**。

---

## 技术栈

- [Three.js](https://threejs.org/) `r161`（通过 CDN importmap 引入，无需构建）
- `GLTFLoader` · `OrbitControls` · `lil-gui`
- 云模型由 **Blender + Cloud Paint 插件** 生成
