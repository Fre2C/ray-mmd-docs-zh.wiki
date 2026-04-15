# 12. 阴影 (Shadow)

Shadow 文件夹中有两种 fx 文件：一种用于 PSSM，另一种用于 SSAO。

## PSSM1～4.fx

Ray-MMD 的 PSSM 用于产生太阳光的阴影。
虽然存在 PSSM1～4.fx 这些 fx 文件，但用户通常无需进行特别更改。

- PSSM (Parallel-Split Shadow Maps)
PSSM 是一种使用阴影贴图的技术，通过根据与摄像机的距离分割使用多个阴影贴图，可以抑制因阴影贴图分辨率不足而产生的锯齿。
[参考：NVIDIA GPU Gems 3](https://developer.nvidia.com/gpugems/GPUGems3/gpugems3_ch10.html)

## SSAO visibility 0.0～1.0.fx

存在 SSAO visibility 0.0～1.0.fx 这些 fx 文件。

这些文件用于调整 SSAO 的浓度，默认情况下 `SSAOMap` 标签页会分配 `SSAO visibility 1.0.fx`，但可以通过更改为其他文件，来按 SSAO 浓度模型或材质进行调整。
此外，通过调整 fx 文件内的 `static const float visibility` 值，可以创建原始设置。

- SSAO (Screen Space Ambient Occlusion) 是再现环境光遮蔽 (Ambient Occlusion) 的技术之一。
环境光遮蔽是指凹陷处或折痕等光线难以到达的部位保持昏暗的现象。

| SSAO visibility 1.0 | SSAO visibility 0.5 | SSAO visibility 0.0 |
| :- | :- | :- |
| [![12_1_SSAOvisibility_10](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/12_1_SSAOvisibility_10.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/12_1_SSAOvisibility_10.png) | [![12_1_SSAOvisibility_05](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/12_1_SSAOvisibility_05.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/12_1_SSAOvisibility_05.png) | [![12_1_SSAOvisibility_00](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/12_1_SSAOvisibility_00.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/12_1_SSAOvisibility_00.png) |

- 参考
在 MMD 的角色模型中，眼白部分呈凹陷状的模型比较常见。如果使用 MMD 标准渲染，会直接以白色绘制，因此没有问题，但在使用 SSAO 或进行写实风格的着色时，会变成黑色。
这种情况下，也可以仅对眼白材质分配 `SSAO visibility 0.0.fx`，使其不绘制 SSAO。
此外，也可以将眼白材质设为 `Emissive` (自发光)，使其微微发光。

| 眼白无调整 | 眼白分配 Emissive 材质 | 眼白分配 Emissive 材质 + SSAO visibility 0.0 |
| :- | :- | :- |
| [![12_2_SSAOvisibility_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/12_2_SSAOvisibility_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/12_2_SSAOvisibility_0.png) | [![12_2_SSAOvisibility_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/12_2_SSAOvisibility_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/12_2_SSAOvisibility_1.png) | [![12_2_SSAOvisibility_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/12_2_SSAOvisibility_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/12_2_SSAOvisibility_2.png) |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx </small>
