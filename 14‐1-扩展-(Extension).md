# 14. 扩展

## 14-1 概述

文件夹中包含额外的特效等。非 Ray-MMD 专用的可以单独使用。

※ 从 v1.5.0 开始，非 Ray-MMD 专用的特效文件不再包含在 Ray-MMD 中。需要时请另行下载。下载方法请参考「[2-1下载](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/2%E2%80%901-%E4%B8%8B%E8%BD%BD)」。

### 文件夹列表

`ray-mmd\Extension` 文件夹包含以下特效的文件夹。

| 文件夹名          | 说明                  | Ray-MMD 专用？ |
| :------------ | :------------------ | :---------- |
| ColorGrading  | 颜色调整                | No          |
| Debug         | 调试用                 | Yes         |
| DummyScreen   | 用于获取MMD的屏幕内容        | Yes         |
| FilmGrain     | 胶片颗粒、暗角、色差等效果       | No          |
| FXAA          | 抗锯齿                 | No          |
| LightBloom    | 模拟明亮部分向周围溢出，形成光晕的特效 | No          |
| OpticalFlares | 模拟镜头光晕的特效           | No          |
| SMAA          | 抗锯齿                 | No          |
| Spectrum      | 基于声音频率的视觉特效         | No          |
| StereoImage   | 立体视觉特效              | No          |

## 14-2 ColorGrading (v1.0.0)

用于 MikuMikuDance 的色调校正后处理特效。  
将颜色根据亮度分为高、中、低三个频段，并对每个频段进行色调校正。

-   示例图像

    | 原图 | 仅显示 Low 部分 |
    | :- | :- |
    | [![14_2_ColorGrading_0_def](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_0_def.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_0_def.png) | [![14_2_ColorGrading_0_low](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_0_low.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_0_low.png) |
    | **仅显示 Mid 部分** | **仅显示 High 部分** |
    | [![14_2_ColorGrading_0_mid](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_0_mid.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_0_mid.png) | [![14_2_ColorGrading_0_high](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_0_high.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_0_high.png) |
	
	  ※ 彩色图案图像引用自 [EIZO株式会社のWebサイト](https://www.eizo.co.jp/eizolibrary/color_management/matching/result/step5_cn.html)。

### ColorGrading 文件列表

-   ColorGrading 文件夹

    | 文件名 | 说明 |
    | :- | :- |
    | ColorGrading.fx | 包含设置的 fx 文件。 |
    | ColorGrading.fxsub | 从 fx 文件加载的程序主体。 |
    | ColorGrading.x | 用于加载 fx 的 x 文件。 |
    | ColorGradingControllerMinus.pmx | 减法用控制器。 |
    | ColorGradingControllerPlus.pmx | 加法用控制器。 |
    | README.jpg | 显示高、中、低频段与控制器关系的图像。 |

### ColorGrading 使用方法

1. 将 `ColorGrading.x`、`ColorGradingControllerMinus.pmx`、`ColorGradingControllerPlus.pmx` 添加到 MMD 中。

2. 使用 `ColorGradingControllerMinus.pmx` 和 `ColorGradingControllerPlus.pmx` 调整各个参数。

### ColorGrading 控制器说明

- `ColorGradingControllerMinus.pmx`

    用于减去值的控制器

-   表情操作面板 左上（低频段调整）

    | 显示名称 | 功能 |
    | :- | :- |
    | ContrastLowR-<br>ContrastLowG-<br>ContrastLowB- | 降低 R、G、B 的对比度。 |
    | SaturationLowR-<br>SaturationLowG-<br>SaturationLowB- | 降低 R、G、B 的饱和度。 |
    | GammaLowR-<br>GammaLowG-<br>GammaLowB- | 降低 R、G、B 的伽马值。 |
    | ColorLowR-<br>ColorLowG-<br>ColorLowB- | 降低 R、G、B 的增益。 |
    | ColorOffsetLowR-<br>ColorOffsetLowG-<br>ColorOffsetLowB-<br> | 降低 R、G、B 的偏移量。 |

-   表情操作面板 右上（中频段调整）

    | 显示名称 | 功能 |
    | :- | :- |
    | ContrastMidR-<br>ContrastMidG-<br>ContrastMidB-<br> | 降低 R、G、B 的对比度。 |
    | SaturationMidR-<br>SaturationMidG-<br>SaturationMidB- | 降低 R、G、B 的饱和度。 |
    | GammaMidR-<br>GammaMidG-<br>GammaMidB- | 降低 R、G、B 的伽马值。 |
    | ColorMidR-<br>ColorMidG-<br>ColorMidB- | 降低 R、G、B 的增益。 |
    | ColorOffsetMidR-<br>ColorOffsetMidG-<br>ColorOffsetMidB- | 降低 R、G、B 的偏移量。 |

-   表情操作面板 左下（高频段调整）

    | 显示名称 | 功能 |
    | :- | :- |
    | ContrastHighR-<br>ContrastHighG-<br>ContrastHighB- | 降低 R、G、B 的对比度。 |
    | SaturationHighR-<br>SaturationHighG-<br>SaturationHighB- | 降低 R、G、B 的饱和度。 |
    | GammaHighR-<br>GammaHighG-<br>GammaHighB- | 降低 R、G、B 的伽马值。 |
    | ColorHighR-<br>ColorHighG-<br>ColorHighB- | 降低 R、G、B 的增益。 |
    | ColorOffsetHighR-<br>ColorOffsetHighG-<br>ColorOffsetHighB- | 降低 R、G、B 的偏移量。 |

-   表情操作面板 右下（全频段调整）

    | 显示名称 | 功能 |
    | :- | :- |
    | ContrastAllR-<br>ContrastAllG-<br>ContrastAllB- | 降低 R、G、B 的对比度。 |
    | SaturationAllR-<br>SaturationAllG-<br>SaturationAllB- | 降低 R、G、B 的饱和度。 |
    | GammaAllR-<br>GammaAllG-<br>GammaAllB- | 降低 R、G、B 的伽马值。 |
    | ColorAllR-<br>ColorAllG-<br>ColorAllB- | 降低 R、G、B 的增益。 |
    | ColorOffsetAllR-<br>ColorOffsetAllG-<br>ColorOffsetAllB- | 降低 R、G、B 的偏移量。 |

- `ColorGradingControllerPlus.pmx`

    用于加上值的控制器

-   表情操作面板 左上（低频段调整）

    | 显示名称 | 功能 |
    | :- | :- |
    | ContrastLowR+<br>ContrastLowG+<br>ContrastLowB+ | 提高 R、G、B 的对比度。 |
    | SaturationLowR+<br>SaturationLowG+<br>SaturationLowB+ | 提高 R、G、B 的饱和度。 |
    | GammaLowR+<br>GammaLowG+<br>GammaLowB+ | 提高 R、G、B 的伽马值。 |
    | ColorLowR+<br>ColorLowG+<br>ColorLowB+ | 提高 R、G、B 的增益。 |
    | ColorOffsetLowR+<br>ColorOffsetLowG+<br>ColorOffsetLowB+<br> | 提高 R、G、B 的偏移量。 |

-   表情操作面板 右上（中频段调整）

    | 显示名称 | 功能 |
    | :- | :- |
    | ContrastMidR+<br>ContrastMidG+<br>ContrastMidB+<br> | 提高 R、G、B 的对比度。 |
    | SaturationMidR+<br>SaturationMidG+<br>SaturationMidB+ | 提高 R、G、B 的饱和度。 |
    | GammaMidR+<br>GammaMidG+<br>GammaMidB+ | 提高 R、G、B 的伽马值。 |
    | ColorMidR+<br>ColorMidG+<br>ColorMidB+ | 提高 R、G、B 的增益。 |
    | ColorOffsetMidR+<br>ColorOffsetMidG+<br>ColorOffsetMidB+ | 提高 R、G、B 的偏移量。 |

-   表情操作面板 左下（高频段调整）

    | 显示名称 | 功能 |
    | :- | :- |
    | ContrastHighR+<br>ContrastHighG+<br>ContrastHighB+ | 提高 R、G、B 的对比度。 |
    | SaturationHighR+<br>SaturationHighG+<br>SaturationHighB+ | 提高 R、G、B 的饱和度。 |
    | GammaHighR+<br>GammaHighG+<br>GammaHighB+ | 提高 R、G、B 的伽马值。 |
    | ColorHighR+<br>ColorHighG+<br>ColorHighB+ | 提高 R、G、B 的增益。 |
    | ColorOffsetHighR+<br>ColorOffsetHighG+<br>ColorOffsetHighB+ | 提高 R、G、B 的偏移量。 |

-   表情操作面板 右下（全频段调整）

    | 显示名称 | 功能 |
    | :- | :- |
    | VisualizationLUT | 在画面底部显示 LUT。 |
    | WeightLow+ / WeightLow- | 调整 Low 范围的增减。 |
    | WeightHigh+ / WeightHigh- | 调整 High 范围的增减。 |
    | ContrastAllR+<br>ContrastAllG+<br>ContrastAllB+ | 提高 R、G、B 的对比度。 |
    | SaturationAllR+<br>SaturationAllG+<br>SaturationAllB+ | 提高 R、G、B 的饱和度。 |
    | GammaAllR+<br>GammaAllG+<br>GammaAllB+ | 提高 R、G、B 的伽马值。 |
    | ColorAllR+<br>ColorAllG+<br>ColorAllB+ | 提高 R、G、B 的增益。 |
    | ColorOffsetAllR+<br>ColorOffsetAllG+<br>ColorOffsetAllB- | 提高 R、G、B 的偏移量。 |

-   示例图像

    | WeightLow+ 0.0 | WeightLow+ 1.0 |
    | :- | :- |
    | [![14_2_ColorGrading_0_low](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_0_low.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_0_low.png) | [![14_2_ColorGrading_C8_LowPlus](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_C8_LowPlus.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_C8_LowPlus.png) |
    | **WeightHigh+ 0.0** | **WeightHigh+ 1.0** |
    | [![14_2_ColorGrading_0_high](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_0_high.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_0_high.png) | [![14_2_ColorGrading_C8_HighPlus](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_C8_HighPlus.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_2_ColorGrading_C8_HighPlus.png) |

### ColorGrading 配置文件

复制 ColorGrading.fx 并修改初始值，将 `USE_CUTSOM_PARAMS` 设为 `1`，即可创建色调分级的预设文件。

```HLSL
#define USE_CUTSOM_PARAMS 0

const float3 colorContrastAll   = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorSaturationAll = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorGammaAll      = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorGainAll       = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorOffsetAll     = float3(0.0, 0.0, 0.0); // 0.0 ~ inf

const float3 colorContrastLow   = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorSaturationLow = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorGammaLow      = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorGainLow       = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorOffsetLow     = float3(0.0, 0.0, 0.0); // 0.0 ~ inf

const float3 colorContrastMid   = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorSaturationMid = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorGammaMid      = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorGainMid       = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorOffsetMid     = float3(0.0, 0.0, 0.0); // 0.0 ~ inf

const float3 colorContrastHigh   = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorSaturationHigh = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorGammaHigh      = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorGainHigh       = float3(1.0, 1.0, 1.0); // 0.0 ~ inf
const float3 colorOffsetHigh     = float3(0.0, 0.0, 0.0); // 0.0 ~ inf

const float colorVisualizationLUT = 0.0;        // 0.0 ~ 1.0
const float colorCorrectionLowThreshold  = 0.5; // 0.0 ~ 1.0
const float colorCorrectionHighThreshold = 0.5; // 0.0 ~ 1.0

#include "ColorGrading.fxsub"
```

## 14-3 Debug

仅适用于 Ray-MMD。  
这是一个用于调试的控制器，可以将 Ray-MMD 渲染所需的 GBuffer 各种值以颜色或灰度的形式进行可视化。  
请注意，在可操作的变形中，有些需要在 `ray.conf` 中启用才会显示。

### Debug文件列表

-   Debug 文件夹

    | 文件名 | 说明 |
    | :- | :- |
    | DebugController.fx |  |
    | DebugController.pmx | 调试控制器 |

### Debug使用方法  

1. 将 `DebugController.pmx` 添加到 MMD 中。
2. 将要显示的参数设为 1。

### Debug控制器说明

-   表情操作面板 左上

    | 显示名称 | 功能 |
    | :- | :- |
    | Albedo | 显示反照率。 |
    | Normal | 显示法线。 |
    | Smoothness | 显示平滑度。 |
    | Specular | 显示高光。 |
    | Visibility | 显示可见性。 |
    | CustomID | 显示自定义ID。 |
    | CustomDataA | 显示自定义数据A。 |
    | CustomDataB | 显示自定义数据B。 |
    | Emissive | 显示自发光。 |
    | Depth | 显示深度。 |

-   表情操作面板 右上

    | 显示名称 | 功能 |
    | :- | :- |
    | AlbedoAlpha | 显示 Alpha 部分的反照率。 |
    | Alpha | 显示 Alpha。 |
    | NormalAlpha | 显示 Alpha 部分的法线。 |
    | SmoothnessAlpha | 显示 Alpha 部分的平滑度。 |
    | SpecularAlpha | 显示 Alpha 部分的高光。 |
    | VisibilityAlpha | 显示 Alpha 部分的可见性。 |
    | CustomIDAlpha | 显示 Alpha 部分的自定义ID。 |
    | CustomDataAlphaA | 显示 Alpha 部分的自定义数据A。 |
    | CustomDataAlphaB | 显示 Alpha 部分的自定义数据B。 |
    | EmissiveAlpha | 显示 Alpha 部分的自发光。 |
    | DepthAlpha | 显示 Alpha 部分的深度。 |

-   表情操作面板 左下

    | 显示名称 | 功能 |
    | :- | :- |
    | SSAO | 显示 SSAO。 |
    | SSDO | 显示 SSDO。 |
    | SSR | 显示 SSR。 |
    | PSSM | 显示 PSSM。 |
    | Outline | 显示描边。 |

- 表情操作面板 右下

    没有可操作的控制项。

## 14-4 DummyScreen

仅适用于 Ray-MMD。  
在屏幕内容或 AVI 显示的材质设置中将 `*_MAP_FROM` 设为 `6` 时，需要此特效。

### DummyScreen 文件列表

-   DummyScreen 文件夹

    | 文件名 | 说明 |
    | :- | :- |
    | DummyScreen.fx | DummyScreen的 fx 文件。 |
    | DummyScreen.x | 用于读取 fx 的 x 文件。 |

### DummyScreen 使用方法  

请参考「[9-6 方形区域光 (Rectangle Light)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/9%E2%80%906-%E6%96%B9%E5%BD%A2%E5%8C%BA%E5%9F%9F%E5%85%89-(Rectangle-Light))」-「[方形区域光使用方法](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/9%E2%80%906-%E6%96%B9%E5%BD%A2%E5%8C%BA%E5%9F%9F%E5%85%89-(Rectangle-Light)#%E6%96%B9%E5%BD%A2%E5%8C%BA%E5%9F%9F%E5%85%89%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)」-「LED光照」这一项。

## 14-5 FilmGrain (v1.0.0)

胶片颗粒(FilmGrain)是指由胶片引起的颗粒状噪点。这是一种模拟胶片质感的特效。  
通过使用 3D 噪点纹理来创建胶片颗粒，还可以解决色带问题。  
此外，还有扫描线、宽银幕、暗角、色差、重复绘制等特效。

-   示例图像

    | 无 FilmGrain | 有 FilmGrain |
    | :- | :- |
    | [![14_5_FilmGrain_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_0.png) | [![14_5_FilmGrain_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_1.png) |
    
    | FilmLineY(扫描线) | FilmBordersY(宽银幕) |
    | :- | :- |
    | [![14_5_FilmGrain_LineY_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_LineY_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_LineY_1.png) | [![14_5_FilmGrain_BordersY_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_BordersY_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_BordersY_1.png) |
    
    | Vignette(暗角) | Dispersion(色差) | FilmLoop |
    | :- | :- | :- |
    | [![14_5_FilmGrain_Vignette_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_Vignette_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_Vignette_1.png) | [![14_5_FilmGrain_Dispersion_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_Dispersion_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_Dispersion_1.png) | [![14_5_FilmGrain_FilmLoop_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_FilmLoop_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_5_FilmGrain_FilmLoop_1.png) |

### FilmGrain 文件列表

-   FilmGrain 文件夹

    | 文件名 | 说明 |
    | :- | :- |
    | FilmGrain.fx | 特效文件。 |
    | FilmGrain.x | 用于读取 fx 的 x 文件。 |
    | FilmGrainController.pmx | 控制器。 |
    | LICENSE.txt | FilmGrain 特效的许可证。（MIT License） |
    | `README.md` | 用 markdown 编写的自述文件。文本文件。 |

-   Textures 文件夹

    | 文件名 | 说明 |
    | :- | :- |
    | LICENSE.txt | 许可证文件。 |
    | noise.dds | 3D 纹理。 |

### FilmGrain 使用方法

1. 将 `FilmGrain.x`、`FilmGrainController.pmx` 添加到 MMD 中。
2. 在 `FilmGrainController.pmx` 中调整各个参数。

### FilmGrain 控制器说明

-   表情操作面板 左上

    | 显示名称 | 功能 |
    | :- | :- |
    | FilmGrain | 调节噪点的覆盖量。 |

-   表情操作面板 右上

    | 显示名称 | 功能 |
    | :- | :- |
    | FilmLineX | 调节竖线的粗细。 |
    | FilmLineFadeX | 调节竖线的浓度。 |
    | FilmLineY | 调节横线的粗细。 |
    | FilmLineFadeY | 调节横线的浓度。 |

-   表情操作面板 左下

    | 显示名称 | 功能 |
    | :- | :- |
    | FilmBordersX | 添加柱状遮幅（图像左右的黑框）。 |
    | FilmBordersY | 添加银幕式遮幅（图像上下的黑框）。 |
    | Vignette | 调节周边暗角的效果。 |
    | Dispersion | 调节色差效果。 |
    | DispersionRadius | 调节色差效果的半径。 |

-   表情操作面板 右下

    | 显示名称 | 功能 |
    | :- | :- |
    | FilmLoop | 纵向和横向重复显示图像。 |
    | FilmLoopX | 横向重复显示图像。 |
    | FilmLoopY | 纵向重复显示图像。 |

### FilmGrain 配置文件

没有配置文件。

## 14-6 FXAA (v1.0.0)

适用于 MikuMikuDance 的抗锯齿后处理特效。  
该方法在 GPU 上以极快的速度实现，能够解决大部分低频锯齿问题，但无法完全避免瞬态锯齿。  
(FXAA 和 SMAA 的区别简单来说就是，FXAA：轻量但精度稍差，SMAA：比 FXAA 重但精度更高。请同时参考「[AA_QUALITY](5-1%20全局设置#AA_QUALITY)」。)

### FXAA 文件列表

-   FXAA 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | FXAA.fx | fx 文件。 |
    | FXAA.x | 用于读取 fx 的 x 文件。 |
    | LICENSE.txt | FXAA 的许可证。（MIT License） |
    | `README.md` | 用 markdown 编写的自述文件。文本文件。 |

### FXAA 使用方法  

将 `FXAA.x` 添加到 MikuMikuDance 中。  
没有控制器。也没有设置参数。

- 参考资料

    [FXAA Whitepaper (PDF)](http://developer.download.nvidia.com/assets/gamedev/files/sdk/11/FXAA_WhitePaper.pdf)

## 14-7 LightBloom (v1.1.1)

适用于 MikuMikuDance 的泛光后处理特效。  
也称为 Bloom 或 Glow，是一种强烈的光线向邻近的黑暗部分渗透的效果。

这个光晕特效有五个模糊范围不同的图层，可以在各图层中调整 HSV。此外，也可以对所有图层进行批量 HSV 调整。  
另外，通过使用 DirtMap(污渍贴图)，可以表现镜头的污渍等。(DirtMap 可以自制)

-   示例图像

    | 无 LightBloom | 有 LightBloom | 有 LightBloom DirtMap |
    | :- | :- | :- |
    | [![14_7_LightBloom_DirtMap_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_DirtMap_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_DirtMap_2.png) | [![14_7_LightBloom_DirtMap_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_DirtMap_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_DirtMap_0.png) | [![14_7_LightBloom_DirtMap_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_DirtMap_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_DirtMap_1.png) |

### LightBloom 文件列表

-   LightBloom 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | LICENSE.txt | LightBloom 特效的许可证。（MIT License） |
    | LightBloom with DirtMap.fx | 使用 DirtMap 的 LightBloom 的 fx 文件。其中写有设置。 |
    | LightBloom with DirtMap.x | 使用 DirtMap 的 LightBloom。 |
    | LightBloom.fx | 普通 LightBloom 的 fx 文件。其中写有设置。 |
    | LightBloom.fxsub | 从 fx 文件读取的程序主体。 |
    | LightBloom.x | 普通的 LightBloom。 |
    | LightBloomController.pmx | 控制器。 |
    | `README.md` | 用 markdown 编写的自述文件。文本文件。 |

-   LightBloom\Textures 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | DirtMaskTextureExample.png | 在 LightBloom with DirtMap 中使用的 DirtMap。 |
    | LICENSE.txt | DirtMaskTextureExample.png 的许可证。 |

### LightBloom 使用方法

1. 将 `LightBloom.x` 或 `LightBloom with DirtMap.x` 添加到 MMD 中。
2. 将 `LightBloomController.pmx` 添加到 MMD 中。
3. 调整 `LightBloomController.pmx` 的各项设置。

### LightBloom 控制器说明

-   表情操作面板 左上

    | 显示名称 | 功能 |
    | :- | :- |
    | BloomThreshold | 调节产生光晕的亮度阈值。 |
    | BloomRadius+<br>BloomRadius- | 调节光晕的半径。 |
    | BloomColorAllH+<br>BloomColorAllS+<br>BloomColorAllV+<br>BloomColorAllV- | 调节所有图层的 HSV。 |

-   表情操作面板 右上

    | 显示名称 | 功能 |
    | :- | :- |
    | BloomColor1stH+<br>BloomColor1stS+<br>BloomColor1stV+<br>BloomColor1stV- | 调节图层 1 的 HSV |
    | BloomColor2ndH+<br>BloomColor2ndS+<br>BloomColor2ndV+<br>BloomColor2ndV- | 调节图层 2 的 HSV |
    | BloomColor3rdH+<br>BloomColor3rdS+<br>BloomColor3rdV+<br>BloomColor3rdV- | 调节图层 3 的 HSV |
    | BloomColor4thH+<br>BloomColor4thS+<br>BloomColor4thV+<br>BloomColor4thV- | 图层4的HSV调整 |
    | BloomColor5thH+<br>BloomColor5thS+<br>BloomColor5thV+<br>BloomColor5thV- | 第5层的HSV调整 |

-   示例图像

    BloomColorAll（各层合成后）与仅显示各层。

    | BloomColorAll | BloomColor1st | BloomColor2nd |
    | :- | :- | :- |
    | [![14_7_LightBloom_BloomColor_All](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_BloomColor_All.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_BloomColor_All.png) | [![14_7_LightBloom_BloomColor_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_BloomColor_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_BloomColor_1.png) | [![14_7_LightBloom_BloomColor_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_BloomColor_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_BloomColor_2.png) |
    | **BloomColor3rd** | **BloomColor4th** | **BloomColor5th** |
    | [![14_7_LightBloom_BloomColor_3](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_BloomColor_3.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_BloomColor_3.png) | [![14_7_LightBloom_BloomColor_4](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_BloomColor_4.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_BloomColor_4.png) | [![14_7_LightBloom_BloomColor_5](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_BloomColor_5.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_7_LightBloom_BloomColor_5.png) |

-   表情操作面板 左下

    | 显示名称 | 功能 |
    | :- | :- |
    | DirtColorH+<br>DirtColorS+<br>DirtColorV+<br>DirtColorV- | 调整DirtMap部分的HSV。使用DirtMap时有效。 |

- 表情操作面板 右下

    没有可操作的控件。

### LightBloom 配置文件

`LightBloom.fx` 和 `LightBloom with DirtMap.fx` 是配置文件。  
当 `DIRT_MASK_MAP_ENABLE` 为 `1` 时，将使用 `DIRT_MASK_MAP_FILE` 中指定的纹理。

```HLSL
#define DIRT_MASK_MAP_ENABLE 0
#define DIRT_MASK_MAP_FILE "Textures/DirtMaskTextureExample.png"

// R = default
// G = min
// B = max
const float3 dirtIntensityParams = float3(10.0, 0.0, 100.0);

#include "LightBloom.fxsub"
```

## 14-8 OpticalFlares

用于 MikuMikuDance 的镜头光晕后期特效。  
由于未在[下载](https://github.com/ray-cast/ray-mmd?tab=readme-ov-file#download)中指定位置，且也未发布正式版本，因此说明暂缺。
<!---
###  文件列表

###  使用方法

###  控制器说明

###  配置文件
-->

## 14-9 SMAA (v1.0.0)

用于 MikuMikuDance 的抗锯齿后期特效。  
为了保持图像清晰，使用特定模式解决大部分低频锯齿问题，这在 GPU 上是非常高效的实现，但速度比 FXAA 慢。  
(FXAA 和 SMAA 的区别简单来说就是，FXAA：轻量但精度稍差，SMAA：比 FXAA 重但精度更高。请同时参考「[AA_QUALITY](5-1%20全局设置#AA_QUALITY)」。)

### SMAA 文件列表

-   SMAA 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | LICENSE.txt | SMAA 的许可证。(MIT License) |
    | `README.md` | markdown 格式的 readme。文本文件。 |
    | SMAA.fx | fx 文件。 |
    | SMAA.x | 用于加载 fx 的 x 文件。 |

-   SMAA\Textures 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | smaa_area.dds | SMAA.fx 中使用的贴图文件。 |
    | smaa_search.dds | SMAA.fx 中使用的贴图文件。 |

### SMAA 使用方法  

  将 `SMAA.x` 添加到 MikuMikuDance。  
  没有控制器。也没有设置参数。

- 参考资料  

    [SMAA: Subpixel Morphological Antialiasing (GitHub)](https://github.com/iryoku/smaa)

## 14-10 Spectrum (v1.4.0)

用于 MikuMikuDance 的后期特效（2D）和着色器特效（3D 中的 2D）。  
Spectrum 是利用 FFT 纹理的音频可视化特效。  

2D 文件夹中的特效（6种）显示在摄像机平面上。  

-   示例图像

    | 2D WaveCircle | 2D WaveCircleDots | 2D WaveCircleLine |
    | :- | :- | :- |
    | [![14_10_Spectrum_WaveCircle_2D](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveCircle_2D.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveCircle_2D.png) | [![14_10_Spectrum_WaveCircleDots_2D](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveCircleDots_2D.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveCircleDots_2D.png) | [![14_10_Spectrum_WaveCircleLine_2D](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveCircleLine_2D.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveCircleLine_2D.png) |
    
    | 2D WaveLinesFighting | 2D WaveTileLine | 2D WaveTiles |
    | :- | :- | :- |
    | [![14_10_Spectrum_WaveLinesFighting_2D](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveLinesFighting_2D.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveLinesFighting_2D.png) | [![14_10_Spectrum_WaveTileLine_2D](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveTileLine_2D.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveTileLine_2D.png) | [![14_10_Spectrum_WaveTiles_2D](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveTiles_2D.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveTiles_2D.png) |

2D in 3D 文件夹中的特效（5种）绘制在平面对象上，并像普通模型一样在 3D 空间中渲染。

-   示例图像

    | 3D WaveCircleDots | 3D WaveCircleLine | 3D WaveEclipse |
    | :- | :- | :- |
    | [![14_10_Spectrum_WaveCircleDots_3D](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveCircleDots_3D.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveCircleDots_3D.png) | [![14_10_Spectrum_WaveCircleLine_3D](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveCircleLine_3D.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveCircleLine_3D.png) | [![14_10_Spectrum_WaveEclipse_3D](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveEclipse_3D.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveEclipse_3D.png) |
    
    | 3D WaveTileLine | 3D WaveTiles |
    | :- | :- |
    | [![14_10_Spectrum_WaveTileLine_3D](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveTileLine_3D.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveTileLine_3D.png) | [![14_10_Spectrum_WaveTiles_3D](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveTiles_3D.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/14_10_Spectrum_WaveTiles_3D.png) |

FFT 纹理可以使用 Tools\run.exe 创建。

### Spectrum 文件列表

-   Spectrum 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | LICENSE.txt | FilmGrain 特效的许可证。(MIT License) |
    | `README.md` | markdown 格式的 readme。文本文件。 |
    | `README_chs.md` | markdown 格式的中文 readme。文本文件。 |

- 2D 文件夹

  - 2D\WaveCircle 文件夹
    
    | 文件 | 说明 |
    | :- | :- |
    | WaveCircle.fx | 包含设置的 fx 文件。 |
    | WaveCircle.fxsub | 从 fx 文件加载的程序主体。 |
    | WaveCircle.x | 用于加载 fx 的 x 文件。 |
    | WaveCircleController.pmx | 控制器。 |
    | Texture\fft.png | Spectrum 用贴图文件。|

  - 2D\WaveCircleDots 文件夹
    
    | 文件 | 说明 |
    | :- | :- |
    | WaveCircleDots.fx | 包含设置的 fx 文件。 |
    | WaveCircleDots.fxsub | 从 fx 文件加载的程序主体。 |
    | WaveCircleDots.x | 用于加载 fx 的 x 文件。 |
    | WaveCircleDotsController.pmx | 控制器。 |
    | Texture\fft.png | Spectrum 用贴图文件。 |

  - 2D\WaveCircleLine 文件夹
    
    | 文件 | 说明 |
    | :- | :- |
    | WaveCircleLine.fx | 包含设置的 fx 文件。 |
    | WaveCircleLine.fxsub | 从 fx 文件加载的程序主体。 |
    | WaveCircleLine.x | 用于加载 fx 的 x 文件。 |
    | WaveCircleLineController.pmx | 控制器。 |
    | Texture\fft.png | Spectrum 用贴图文件。 |

  - 2D\WaveLinesFighting 文件夹
    
    | 文件 | 说明 |
    | :- | :- |
    | WaveLinesFighting.fx | 包含设置的 fx 文件。 |
    | WaveLinesFighting.fxsub | 从 fx 文件加载的程序主体。 |
    | WaveLinesFighting.x | 用于加载 fx 的 x 文件。 |
    | WaveLinesFightingController.pmx | 控制器。 |
    | Texture\fft.png | Spectrum 用贴图文件。 |

  - 2D\WaveTileLine 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | WaveTileLine.fx | 包含设置的 fx 文件。 |
    | WaveTileLine.fxsub | 从 fx 文件加载的程序主体。 |
    | WaveTileLine.x | 用于加载 fx 的 x 文件。 |
    | WaveTileLineController.pmx | 控制器。 |
    | Texture\fft.png | Spectrum 用贴图文件。 |

  - 2D\WaveTiles 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | WaveTiles.fx | 包含设置的 fx 文件。 |
    | WaveTiles.fxsub | 从 fx 文件加载的程序主体。 |
    | WaveTiles.x | 用于加载 fx 的 x 文件。 |
    | WaveTilesController.pmx | 控制器。 |
    | Texture\fft.png | Spectrum 用贴图文件。 |

- 2D in 3D 文件夹

  - 2D in 3D\WaveCircleDots 3D 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | WaveCircleDots.fxsub | 从 fx 文件加载的程序主体。 |
    | WaveCircleLineController.fx<br><span style="color: red; ">文件名错误。正确应为 WaveCircleDotsController.fx</span> | 包含设置的 fx 文件。 |
    | WaveCircleLineController.pmx<br><span style="color: red; ">文件名错误。正确应为 WaveCircleDotsController.pmx</span> | 控制器。 |
    | Texture\fft.png | Spectrum 用贴图文件。 |

  - 2D in 3D\WaveCircleLine 3D 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | WaveCircleLine.fxsub | 从 fx 文件加载的程序主体。 |
    | WaveCircleLineController.fx | 包含设置的 fx 文件。 |
    | WaveCircleLineController.pmx | 控制器。 |
    | Texture\fft.png | Spectrum 用贴图文件。 |

  - 2D in 3D\WaveEclipse 3D 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | WaveEclipse.fxsub | 从 fx 文件加载的程序主体。 |
    | WaveEclipseController.fx | 包含设置的 fx 文件。 |
    | WaveEclipseController.pmx | 控制器。 |
    | Texture\fft.png | Spectrum 用贴图文件。 |

  - 2D in 3D\WaveTileLine 3D 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | WaveTileLine.fxsub | 从 fx 文件加载的程序主体。 |
    | WaveTileLineController.fx | 包含设置的 fx 文件。 |
    | WaveTileLineController.pmx | 控制器。 |
    | Texture\fft.png | Spectrum 用贴图文件。 |

  - 2D in 3D\WaveTiles 3D 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | WaveTiles.fxsub | 从 fx 文件加载的程序主体。 |
    | WaveTilesController.fx | 包含设置的 fx 文件。 |
    | WaveTilesController.pmx | 控制器。 |
    | Texture\fft.png | Spectrum 用贴图文件。 |

-   Media 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | Experiment by IQ.wav | 样本音源(fft.png 即基于此制作)。 |
    | LICENSE.txt | 音源文件的许可证。 |

-   Tools 文件夹

    | 文件 | 说明 |
    | :- | :- |
    | run.exe | 用于创建 fft.png 的可执行文件。 |
    | `run.py` | Python 编写的源代码。 |

### Spectrum 使用方法

- 2D 文件夹中的特效

  1. 将 `.x` 文件和 `.pmd` 文件添加到 MMD 中。
  2. 调整控制器的各项设置。

- 2D in 3D 文件夹中的特效

  1. 将 `.pmd` 文件添加到 MMD 中。
  2. 调整控制器的各项设置。

### Spectrum 控制器说明

-   WaveCircle

    | 表情操作面板 | 显示名称 | 功能 |
    | :- | :- | :- |
    | 左上 | PosX+ / PosX- | 调整显示位置的 x 坐标。 |
    |      | PosY+ / PosY- | 调整显示位置的 y 坐标。 |
    |      | Radius+ / Radius-| 调整半径。 |
    | 右上 | ColorAllH+ | 调整色相 (Hue)。 |
    |      | ColorAllS+ | 调整饱和度 (Saturation・Chroma)。 |
    |      | ColorAllV+ | 调整明度 (Value・Brightness)。 |
    | 左下 | SpinCos+ / SpinCos- | 圆形显示点的位置参数。 |
    |      | SpinSin+ / SpinSin- | 圆形显示点的位置参数。 |
    | 右下 | Jitter | 位置的随机度。 |
    |      | Intensity+ / Intensity- | 亮度的增减。 |

-   WaveCircleDots

    | 表情操作面板 | 显示名称 | 功能 |
    | :- | :- | :- |
    | 左上 | PosX+ / PosX- | 调整显示位置的 x 坐标。 |
    |      | PosY+ / PosY- | 调整显示位置的 y 坐标。 |
    |      | Radius+ / Radius-| 调整半径。 |
    | 右上 | ColorAllH+ | 调整色相 (Hue)。 |
    |      | ColorAllS+ | 调整饱和度 (Saturation・Chroma)。 |
    |      | ColorAllV- | 调整明度 (Value・Brightness)。 |
    |      | ColorTileH+ | 调整图块的颜色数量。 |
    |      | ColorTimeH+ | 提高 ColorTileH+ 时，颜色变化的时间。 |
    | 左下 | Speed+ / Speed- | 调整旋转速度。 |
    | 右下 | Alpha | 调整透明度。 |
    |      | Width+ / Width- | 调整宽度。 |
    |      | Intensity+ / Intensity- | 调整频谱效果的应用量。 |

-   WaveCircleLine

    | 表情操作面板 | 显示名称 | 功能 |
    | :- | :- | :- |
    | 左上 | PosX+ / PosX- | 调整显示位置的 x 坐标。 |
    |      | PosY+ / PosY- | 调整显示位置的 y 坐标。 |
    |      | Radius+ / Radius-| 调整半径 |
    | 右上 | ColorAllH+ | 调整色相 (Hue)。 |
    |      | ColorAllS+ | 调整饱和度 (Saturation・Chroma)。 |
    |      | ColorAllV- | 调整明度 (Value・Brightness)。 |
    |      | ColorTileH+ | 调整图块的颜色数量。 |
    |      | ColorTimeH+ | 提高 ColorTileH+ 时，颜色变化的时间。 |
    | 左下 | Speed+ / Speed- | 调整旋转速度。 |
    | 右下 | Alpha | 调整透明度。 |
    |      | Width+ / Width- | 调整宽度。 |
    |      | HeightOuter+ / HeightOuter- | 圆的外侧高度。 |
    |      | HeightInner+ / HeightInner- | 圆的内侧高度。 |

-   WaveLinesFighting

    | 表情操作面板 | 显示名称 | 功能 |
    | :- | :- | :- |
    | 左上 | PosX+ / PosX- | 调整显示位置的 x 坐标。 |
    |      | PosY+ / PosY- | 调整显示位置的 y 坐标。 |
    |      | SizeW- | 宽度缩小。 |
    |      | SizeH- | 高度缩小。|
    | 右上 | ColorLowH+ | 调整低频侧的色相 (Hue)。 |
    |      | ColorLowS+ | 调整低频侧的饱和度 (Saturation・Chroma)。 |
    |      | ColorLowV+ / ColorLowV- | 调整低频侧的明度 (Value・Brightness)。 |
    |      | ColorHighH+ | 调整高频侧的色相 (Hue)。 |
    |      | ColorHighS+ | 调整高频侧的饱和度 (Saturation・Chroma)。 |
    |      | ColorHighV+ / ColorHighV- | 调整高频侧的明度 (Value・Brightness)。 |
    | 左下 | WaveHeight+ / WaveHeight- | 波形显示的高度。 |
    |      | WaveBloom+ / WaveBloom- | 波形显示的光晕。 |
    |      | WaveFade+ / WaveFade- | 波形显示的衰减。 |
    | 右下 | BlockSize+ / BlockSize- | 背景块的大小。 |
    |      | BlockColorH+ | 调整背景块的色相 (Hue)。 |
    |      | BlockColorS+ | 调整背景块的饱和度 (Saturation・Chroma)。 |
    |      | BlockColorV+ / BlockColorV- | 调整背景块的明度 (Value・Brightness)。 |

-   WaveTileLine

    | 表情操作面板 | 显示名称 | 功能 |
    | :- | :- | :- |
    | 左上 | PosX+ / PosX- | 调整显示位置的 x 坐标。 |
    |      | PosY+ / PosY- | 调整显示位置的 y 坐标。 |
    |      | SizeW+ / SizeW- | 调整宽度。 |
    |      | SizeH+ / SizeH- | 调整高度。 |
    |      | Rotation | 旋转。 |
    | 右上 | BlockNumX+ / BlockNumX- | 调整块的数量。 |
    |      | BlockColorLowH+ | 调整低频侧的色相 (Hue)。 |
    |      | BlockColorLowS+ | 调整低频侧的饱和度 (Saturation・Chroma)。 |
    |      | BlockColorLowV- | 调整低频侧的明度 (Value・Brightness)。 |
    |      | BlockColorHighH+ | 调整高频侧的色相 (Hue)。 |
    |      | BlockColorHighS+ | 调整高频侧的饱和度 (Saturation・Chroma)。 |
    |      | BlockColorHighV- | 调整高频侧的明度 (Value・Brightness)。 |
    | 左下 | WaveHeight+ / WaveHeight- | 调整波形的高度。 |
    |      | WaveFade+ | 波形的显示衰减。 |
    | 右下 | BrightnessLow+ / BrightnessLow- | 调整波形下侧的亮度。 |
    |      | BrightnessHigh+ / BrightnessHigh- | 调整波形上侧的亮度。 |

-   WaveTiles

    | 表情操作面板 | 显示名称 | 功能 |
    | :- | :- | :- |
    | 左上 | PosX+ / PosX- | 调整显示位置的 x 坐标。 |
    |      | PosY+ / PosY- | 调整显示位置的 y 坐标。 |
    |      | SizeW+ / SizeW- | 调整宽度。 |
    |      | SizeH+ / SizeH- | 调整高度。 |
    |      | Rotation | 旋转。 |
    | 右上 | BlockNumX+ / BlockNumX- | 调整块的横向数量。 |
    |      | BlockNumY+ / BlockNumY- | 调整块的纵向数量。 |
    |      | BlockColorLowH+ | 调整低频侧的色相 (Hue)。 |
    |      | BlockColorLowS+ | 调整低频侧的饱和度 (Saturation・Chroma)。 |
    |      | BlockColorLowV- | 调整低频侧的明度 (Value・Brightness)。 |
    |      | BlockColorHighH+ | 调整高频侧的色相 (Hue)。 |
    |      | BlockColorHighS+ | 调整高频侧的饱和度 (Saturation・Chroma)。 |
    |      | BlockColorHighV- | 调整高频侧的明度 (Value・Brightness)。 |
    | 左下 | WaveHeight+ / WaveHeight- | 调整波形的高度。 |
    |      | WaveFade+ | 波形的显示衰减。 |
    | 右下 | BrightnessLow+ / BrightnessLow- | 调整波形下侧的亮度。 |
    |      | BrightnessHigh+ / BrightnessHigh- | 调整波形上侧的亮度。 |

-   WaveCircleDots 3D

    (由于有其他控制器，因此从源代码获取参数)
    
    | 表情操作面板 | 显示名称 | 功能 |
    | :- | :- | :- |
    |  | PosX+ / PosX- |  |
    |  | PosY+ / PosY- |  |
    |  | Width+ / Width- |  |
    |  | Radius+ / Radius- |  |
    |  | Intensity+ / Intensity- |  |
    |  | Speed+ / Speed- |  |
    |  | Alpha |  |
    |  | ColorAllH+ |  |
    |  | ColorAllS+ |  |
    |  | ColorAllV- |  |
    |  | ColorTileH+ |  |
    |  | ColorTimeH+ |  |

-   WaveCircleLine 3D

    | 表情操作面板 | 显示名称 | 功能 |
    | :- | :- | :- |
    | 左上 | Width+ | 圆的宽度。 |
    |      | Height+ | 圆的高度。 |
    | 右上 | ColorAllH+ | 调整色相 (Hue)。 |
    |      | ColorAllS+ | 调整饱和度 (Saturation・Chroma)。 |
    |      | ColorAllV- | 调整明度 (Value・Brightness)。 |
    |      | ColorTileH+ | 调整图块的颜色数量。 |
    |      | ColorTimeH+ | 提高 ColorTileH+ 时，颜色变化的时间。 |
    | 右下 | Alpha | 调整透明度。 |
    |      | Wide+ / Wide- | 调整宽度。 |
    |      | HeightOuter+ / HeightOuter- | 圆的外侧高度。 |
    |      | HeightInner+ /HeightInner- | 圆内侧的高度。 |

-   WaveEclipse 3D

    | 表情操作面板 | 显示名称 | 功能 |
    | :- | :- | :- |
    | 左上 | Width+ | 圆的宽度。 |
    |      | Height+ | 圆的高度。 |
    | 右上 | ColorAllH+ | 调整色相 (Hue)。 |
    |      | ColorAllS+ | 调整饱和度 (Saturation・Chroma)。 |
    |      | ColorAllV- | 调整明度 (Value・Brightness)。 |
    |      | ColorTileH+ | 调整图块的颜色数量。 |
    |      | ColorTimeH+ | 提高 ColorTileH+ 时，颜色变化的时间。 |
    | 左下 | Speed+ / Speed- | 调整旋转速度。 |
    | 右下 | Alpha | 调整透明度。 |
    |      | Width+ / Width- | 调整宽度。 |
    |      | Intensity+ / Intensity- | 调整频谱效果的应用量。 |

-   WaveTileLine 3D

    | 表情操作面板 | 显示名称 | 功能 |
    | :- | :- | :- |
    | 左上 | Width+ | 圆的宽度。 |
    |      | Height+ | 圆的高度。 |
    | 右上 | BlockNumX+ / BlockNumX- | 调整块的数量。 |
    |      | BlockColorLowH+ | 调整低频侧的色相 (Hue)。 |
    |      | BlockColorLowS+ | 调整低频侧的饱和度 (Saturation・Chroma)。 |
    |      | BlockColorLowV- | 调整低频侧的明度 (Value・Brightness)。 |
    |      | BlockColorHighH+ | 调整高频侧的色相 (Hue)。 |
    |      | BlockColorHighS+ | 调整高频侧的饱和度 (Saturation・Chroma)。 |
    |      | BlockColorHighV- | 调整高频侧的明度 (Value・Brightness)。 |
    | 左下 | WaveHeight+ / WaveHeight- | 调整波形的高度。 |
    |      | WaveFade+ | 波形的显示衰减。 |
    | 右下 | BrightnessLow+ / BrightnessLow- | 调整波形下侧的亮度。 |
    |      | BrightnessHigh+ / BrightnessHigh- | 调整波形上侧的亮度。 |

-   WaveTiles 3D

    | 表情操作面板 | 显示名称 | 功能 |
    | :- | :- | :- |
    | 左上 | Width+ | 整体的宽度。 |
    |      | Height+ | 整体的高度。 |
    | 右上 | BlockNumX+ / BlockNumX- | 调整块的横向数量。 |
    |      | BlockNumY+ / BlockNumY- | 调整块的纵向数量。 |
    |      | BlockColorLowH+ | 调整低频侧的色相 (Hue)。 |
    |      | BlockColorLowS+ | 调整低频侧的饱和度 (Saturation・Chroma)。 |
    |      | BlockColorLowV- | 调整低频侧的明度 (Value・Brightness)。 |
    |      | BlockColorHighH+ | 调整高频侧的色相 (Hue)。 |
    |      | BlockColorHighS+ | 调整高频侧的饱和度 (Saturation・Chroma)。 |
    |      | BlockColorHighV- | 调整高频侧的明度 (Value・Brightness)。 |
    | 左下 | WaveHeight+ / WaveHeight- | 调整波形的高度。 |
    |      | WaveFade+ | 波形的显示衰减。 |
    | 右下 | BrightnessLow+ / BrightnessLow- | 波形下侧的亮度调节。 |
    |      | BrightnessHigh+ / BrightnessHigh- | 波形上侧的亮度调节。 |

### Spectrum 配置文件

各文件夹中的 fx 文件即为配置文件。

将 `USE_CUSTOM_PARAMS` 设置为 `1` 时，将使用 fx 文件中写入的值来代替控制器设置。

`NUM_SAMPLES` 是点的数量。

`FFT_MAP_FILE` 是 FFT 映射文件的路径。

`USE_RGB_SPACE` 表示颜色值将使用 RGB 而非 HSV 处理。

## 14-11 StereoImage (v1.0.0)

虽然出现错误无法确认，但是能产生效果(不清楚能否导出视频)。而且在没有使用Ray-MMD的情况下载入不会报错。

<!--- 
### StereoImage 文件列表

### StereoImage 使用方法

### StereoImage 控制器说明

### StereoImage 配置文件
-->

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / チアガールっぽいポーズ by Siva</small>
