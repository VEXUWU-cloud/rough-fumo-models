# 粗糙 fumo 模型 · Rough fumo 3D models（hero_cirno / hero_reimu / hero_remilia）

东方 Project 同人 3D 模型：琪露诺、博丽灵梦、蕾米莉亚·斯卡蕾特的 fumo 风格玩偶。
模型为 AI 3D 生成（Tripo）后人工修整、统一规范化导出，免费公开分享。

- 仓库：https://github.com/VEXUWU-cloud/rough-fumo-models
- 许可：CC BY 4.0（见下）

![三只 fumo 合影](preview.jpg)

四视图（前 / 右 / 后 / 左）：[preview_turnaround.jpg](preview_turnaround.jpg)

## 文件

| 文件 | 角色 | 三角面 | 尺寸 宽×深×高 (cm) | 贴图 | 大小 |
| --- | --- | ---: | --- | --- | ---: |
| `hero_cirno.glb` | 琪露诺 | 9,550 | 16.1 × 11.4 × 20.0 | 4096×4096 JPEG（内嵌） | 1.0 MB |
| `hero_reimu.glb` | 博丽灵梦 | 9,585 | 20.0 × 14.0 × 16.0 | 4096×4096 JPEG（内嵌） | 1.3 MB |
| `hero_remilia.glb` | 蕾米莉亚 | 9,095 | 16.7 × 14.0 × 19.5 | 2048×2048 JPEG（内嵌） | 0.8 MB |

- 格式：glTF 2.0 二进制（`.glb`），几何体 + 法线 + UV + 贴图全部内嵌，单文件可用。
- 预览：`preview.jpg`（三只合影）、`preview_turnaround.jpg`（每只 前 / 右 / 后 / 左 四视图）。

## 坐标与朝向（已统一）

- **Y 轴向上**，**正面朝 +Z**（glTF / Three.js / Babylon.js 默认约定）。
- 在 Blender 中导入后：Z 轴向上，**正面朝 -Y**（相机放在 -Y 看向 +Y 即看到正脸）。
- 单位：**米**，按实物比例缩放（琪露诺约 20 cm 高）；原点在脚底中心（脚底 z=0 / y=0，XY 居中）。
- 所有变换已应用烘焙进网格，节点无旋转/缩放/位移偏差，可直接实例化摆放。
- 原始 OBJ 朝向不一致：`hero_cirno` 原脸朝 -X，已绕竖轴 +90° 修正；`hero_reimu`、`hero_remilia` 原本即朝 +Z。

## 在常见软件里用

- **Blender**：文件 → 导入 → glTF 2.0。默认导入后正脸朝 -Y，想让它朝 +Y 可整体绕 Z 转 180°。
- **Three.js**：`GLTFLoader` 直接加载，模型正面即 +Z；`lookAt()`/`rotation.y += ...` 按常规使用。
- **Unity / Unreal**：Unity 导入后为 Y-up 右手系，正面 +Z；Unreal 导入时勾选转换坐标系即可。
- **Sketchfab / 模之屋**：直接上传 `.glb`，封面用 `preview.jpg`；Sketchfab 会自动识别 +Z 正面。

## 来源、授权与署名

- 这是**东方 Project 二次创作同人作品**，非官方制品。
  - 东方 Project 角色与世界观版权归 © 上海爱丽丝幻乐团（Team Shanghai Alice / ZUN）所有；按 ZUN 的二次创作规约，请在作品说明中注明“东方 Project 同人作品”。
  - fumo 玩偶造型版权归 © Gift 所有；本模型是粉丝制作的同人还原，与 Gift / 官方无关。
- 模型由 Tripo AI 生成后人工处理。**发布前请确认你生成它们时所用的 Tripo 套餐**：付费套餐用户拥有输出内容的使用、修改、分发权；免费套餐按 Tripo 条款输出权利归属 Tripo 且不含商用，公开分享前请先核对 https://www.tripo3d.ai/terms 。
- 分享许可：**CC BY 4.0**（署名 4.0 国际），全文见 [LICENSE](LICENSE)。可自由下载、修改、再分发（包括商业用途），但必须保留署名并注明是否修改。
- 注意：CC BY 4.0 只覆盖本仓库作者对模型文件享有的权利；东方 Project 角色设定（© 上海爱丽丝幻乐团）和 fumo 玩偶造型（© Gift）的知识产权仍归各自权利人所有，若要商用请自行取得相应授权。请不要将模型冒充官方制品，也不要在未获授权时以官方名义销售。

署名示例：

```
主角三只 fumo 3D 模型（hero_cirno / hero_reimu / hero_remilia）
作者：VEXUWU-cloud（https://github.com/VEXUWU-cloud）
来源：https://github.com/VEXUWU-cloud/rough-fumo-models
许可：CC BY 4.0（https://creativecommons.org/licenses/by/4.0/）
说明：东方 Project 同人作品；AI 辅助生成的 fumo 风格 3D 模型，非官方制品。
```

## 已知说明

- 模型为 AI 生成（约 9k 三角面、单张 base color 贴图，无 PBR 法线/粗糙度贴图），面部与服装细节以预览图为准，近景特写可能偏软。
- 原始 OBJ 引用的 `.mtl` 未随文件提供；本 `.glb` 已内嵌材质与贴图，无需额外文件。
- 可自由二创（改表情、换色、烘焙动画、打印摆件等），请保留署名与许可声明。
