# 7. 天空盒

## 7-5. Time of day

用于白天的天空盒。  
这是一个**基于物理的大气散射模型**，用于模拟真实的户外天空。通过控制主光源的位置来控制太阳的位置，可以实现从日出到日落的过程。  
有两种模型，标准版（Time of day）有流动的云，轻量版（Time of day fast）没有云。

| Time of day | Time of day fast |
| :- | :- |
| ![7_4_TimeOfDay](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay.png) | ![7_4_TimeOfDayFast](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDayFast.png) |

### 文件列表

“Main” 标签页用于显示，“EnvLightMap” 标签页用于光照，“FogMap” 标签页用于雾。

| 文件名                                        | 设置标签页   | 说明                                    |
|:-------------------------------------------- |:-----------:|:--------------------------------------- |
| LICENSE.txt                                  |     ――      | 写有许可协议的文件（CC BY-NC-SA 3.0）。 |
| README.png                                   |     ――      | 标注了 fx 文件设置位置的图片。          |
| Time of day fast.fx                          |    Main     | 轻量版用。                              |
| Time of day fast.pmx                         |     ――      | 轻量版Skybox模型兼控制器。              |
| Time of day.conf                             |     ――      | 配置文件。                              |
| Time of day.fx                               |    Main     | 标准版用。                              |
| Time of day.pmx                              |     ――      | 标准版Skybox模型兼控制器。              |
| Time of fog with godray with cloud caster.fx |   FogMap    | 用于雾，体积光，云。                    |
| Time of fog with godray.fx                   |   FogMap    | 用于雾，体积光。                        |
| Time of fog.fx                               |   FogMap    | 用于雾。                                |
| Time of lighting.fx                          | EnvLightMap | 用于光照。                              |

## 使用方法

- 标准版

    1. 将 `Time of day.pmx` 添加到 MMD 中。  
     “Main” 标签页分配 `Time of day.fx`，“MaterialMap” 分配 `Materials\material_2.0.fx`。  
    2. 在 “MaterialMap” 中分配 `Materials\material_skybox.fx`。
    3. 在 MMD 的“模型绘制顺序”中置于最顶层。这是天空盒的通用操作。
    4. 将 `Time of lighting.fx` 分配到 “EnvLightMap”。
    5. 如有需要，可将用于雾的 fx 文件分配到 “FogMap” 标签。（如不需要则无需分配）  
    6. 使用控制器进行各种调整。  

- 轻量版
    1. 将 `Time of day fast.pmx` 添加到 MMD 中。
	“Main” 标签页分配 `Time of day fast.fx`，“MaterialMap” 分配 `Materials\material_2.0.fx.fx`。  
    2. 在 “MaterialMap” 中分配 `Materials\material_skybox.fx`。
    3. 在 MMD 的“模型绘制顺序”中置于最顶层。这是天空盒的通用操作。
    4. 将 `Time of lighting.fx` 分配到 “EnvLightMap”。
    5. 如有需要，可将用于雾的 fx 文件分配到 “FogMap” 标签。（如不需要则无需分配）  
    6. 使用控制器进行各种调整。

### 控制器说明

  ※ 米氏散射与瑞利散射：  
  Time of day 和 Time of night 是基于物理的大气散射模型，会进行米氏散射和瑞利散射的计算，控制器设置中也会出现。  

  > 米氏散射是指光波波长程度以上的球形粒子引起的光散射现象。当粒子尺寸变得非常大时，米氏散射和几何光学两种方法的计算结果会变得相似。此外，当粒子（散射体）相对于波长较大时会发生衍射散射，当小于光波长的 1/10 时则适用瑞利散射。（引用自 [维基百科](https://zh.wikipedia.org/wiki/%E7%B1%B3%E6%B0%8F%E6%95%A3%E5%B0%84)）

  另外，被称为耶稣光或云隙光的现象，即可见光束的现象，是[丁达尔效应](https://zh.wikipedia.org/wiki/%E5%BB%B7%E5%BE%97%E8%80%B3%E6%95%88%E6%87%89)的一种，主要由米氏散射产生。

#### 表情操作面板 左上

  太阳和受阳光影响的大气的设置。最终会影响天空的颜色和来自天空的环境光。

-   **SunRadius+ / SunRadius-**  

    调整太阳的半径（不影响光照强度）。
    
    | SunRadius+ | SunRadius ±0 | SunRadius- |
    | :- | :- | :- |
    | [![7_4_SunRadius_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_1.png) | [![7_4_SunRadius_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png) | [![7_4_SunRadius_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_2.png) |

-   **SunRadiance+ / SunRadiance-**  
  
    调整太阳的光照强度。
    
    | SunRadiance+ | SunRadiance ±0 | SunRadiance- |
    | :- | :- | :- |
    | [![7_4_SunRadiance_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadiance_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadiance_1.png) | [![7_4_SunRadius_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png) | [![7_4_SunRadiance_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadiance_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadiance_2.png) |

-   **SunPhase+ / SunPhase-**

    调整日光的米氏散射方向分布(各向异性)。数值低时更远离光源；数值高时更接近太阳，形成类似光晕的效果。
    
    | SunPhase+ | SunPhase ±0 | SunPhase- |
    | :- | :- | :- |
    | [![7_4_SunPhase_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunPhase_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunPhase_1.png) | [![7_4_SunRadius_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png) | [![7_4_SunPhase_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunPhase_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunPhase_2.png) |

-   **SunTurbidity+ / SunTurbidity-**
    
    调整米氏散射的强度。数值低时天空盒不会产生云。
    
    | SunTurbidity+ | SunTurbidity ±0 | SunTurbidity- |
    | :- | :- | :- |
    | [![7_4_SunTurbidity_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunTurbidity_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunTurbidity_1.png) | [![7_4_SunRadius_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png) | [![7_4_SunTurbidity_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunTurbidity_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunTurbidity_2.png) |

-   **OzoneMass+ / OzoneMass-**  
    
    调整臭氧层密度。数值低时光照轻微偏绿；数值高时轻微偏红。
    
    | OzoneMass+ | OzoneMass ±0 | OzoneMass- |
    | :- | :- | :- |
    | [![7_4_OzoneMass_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_OzoneMass_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunTurbidity_1.png) | [![7_4_SunRadius_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png) | [![7_4_OzoneMass_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_OzoneMass_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_OzoneMass_2.png) |

-   **RayleighColorH+ / RayleighColorS+ / RayleighColorV+ / RayleighColorV-**  
    
    调整日光瑞利散射的颜色。可以理解为调整空气的颜色，但是会使SkyBox颜色不符合物理特性。
    
    | RayleighColorS ±0 | RayleighColorS+ |
    | :- | :- |
    | [![7_4_SunRadius_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png) | [![7_4_RayleighColorS_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_RayleighColorS_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_RayleighColorS_1.png) |

-   **RayleighHeight+ / RayleighHeight-**  

    调整发生瑞利散射的高度。数值低时模拟正午的晴空(不要太低)；数值高时模拟傍晚的晚霞。
    
    | RayleighHeight+ | RayleighHeight ±0 | RayleighHeight- |
    | :- | :- | :- |
    | [![7_4_RayleighHeight_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_RayleighHeight_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_RayleighHeight_1.png) | [![7_4_SunRadius_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png) | [![7_4_RayleighHeight_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_RayleighHeight_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_RayleighHeight_2.png) |

#### 表情操作面板 右上

环境光相关设置。

| 名称                           | 功能                               |
| :----------------------------- | :----------------------------------------- |
| EnvDiffLight+<br>EnvDiffLight- | 对基础色产生影响的光的强度       |
| EnvSpecLight+<br>EnvSpecLight- | 对高光产生影响的光的强度     |
| EnvSSSLight+<br>EnvSSSLight-   | 对次表面散射产生影响的光的强度 |

※ 效果请参照 [7-2 Helipad GoldenHour](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/7%E2%80%902-Helipad-GoldenHour#%E8%A1%A8%E6%83%85%E6%93%8D%E4%BD%9C%E9%9D%A2%E6%9D%BF-%E5%8F%B3%E4%B8%8A) 的同名变形。

#### 表情操作面板 左下

雾相关设置（如果未分配雾用的 fx 则无效）  。
※ 图示已将 `Time of fog with godray.fx` 分配到 “FogMap” 标签页。

-   **MiePhase+ / MiePhase-**

    调整光照在雾中的米氏散射方向分布(各向异性)。数值低时远离光源的地方更亮；数值高时接近光源的地方更亮。
    加载godray.fx时增加数值能使丁达尔效应更明显。
    
    | MiePhase+ | MiePhase ±0 | MiePhase- |
    | :- | :- | :- |
    | [![7_4_MiePhase_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_MiePhase_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_MiePhase_1.png) | [![7_4_TimeOfDay_withFog](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay_withFog.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay_withFog.png) | [![7_4_MiePhase_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_MiePhase_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_MiePhase_2.png) |

-   **MieTurbidity+ / MieTurbidity-**

    调整米氏散射的强度。
    
    | MieTurbidity+ | MieTurbidity ±0 | MieTurbidity- |
    | :- | :- | :- |
    | [![7_4_MieTurbidity_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_MieTurbidity_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_MieTurbidity_1.png) | [![7_4_TimeOfDay_withFog](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay_withFog.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay_withFog.png) | [![7_4_MieTurbidity_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_MieTurbidity_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_MieTurbidity_2.png) |

-   **FogRange+ / FogRange-**  

    调整雾的范围。
    
    | FogRange+ | FogRange ±0 | FogRange- |
    | :- | :- | :- |
    | [![7_4_FogRange_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogRange_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogRange_1.png) | [![7_4_TimeOfDay_withFog](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay_withFog.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay_withFog.png) | [![7_4_FogRange_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogRange_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogRange_2.png) |

-   **FogIntensity+ / FogIntensity-**  

    调整雾的强度。
    
    | FogIntensity+ | FogIntensity ±0 | FogIntensity- |
    | :- | :- | :- |
    | [![7_4_FogIntensity_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogIntensity_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogIntensity_1.png) | [![7_4_TimeOfDay_withFog](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay_withFog.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay_withFog.png) | [![7_4_FogIntensity_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogIntensity_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogIntensity_2.png) |

-   **FogDensity+ / FogDensity-**  
  
    调整雾的密度。
    
    | FogDensity+ | FogDensity ±0 | FogDensity- |
    | :- | :- | :- |
    | [![7_4_FogDensity_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogDensity_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogDensity_1.png) | [![7_4_TimeOfDay_withFog](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay_withFog.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay_withFog.png) | [![7_4_FogDensity_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogDensity_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogDensity_2.png) |

-   **FogDensityFar+ / FogDensityFar-**  
  
    调整远处的雾密度。
    
    | FogDensityFar+ | FogDensityFar ±0 | FogDensityFar- |
    | :- | :- | :- |
    | [![7_4_FogDensityFar_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogDensityFar_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogDensityFar_1.png) | [![7_4_TimeOfDay_withFog](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay_withFog.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_TimeOfDay_withFog.png) | [![7_4_FogDensityFar_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogDensityFar_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_FogDensityFar_2.png) |

#### 表情操作面板 右下

  云的设置（Time of day fast 中没有）。

-   **Cloud+ / Cloud-**  
  
    调整云的数量。
    
    | Cloud+ | Cloud ±0 | Cloud- |
    | :- | :- | :- |
    | [![7_4_Cloud_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_Cloud_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_Cloud_1.png) | [![7_4_SunRadius_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png) | [![7_4_Cloud_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_Cloud_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_Cloud_2.png) |

-   **CloudTurbidity+ / CloudTurbidity-**  

    调整云的浓度。
    
    | CloudTurbidity+ | CloudTurbidity ±0 | CloudTurbidity- |
    | :- | :- | :- |
    | [![7_4_CloudTurbidity_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_CloudTurbidity_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_CloudTurbidity_1.png) | [![7_4_SunRadius_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_SunRadius_0.png) | [![7_4_CloudTurbidity_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_CloudTurbidity_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_4_CloudTurbidity_2.png) |

- **CloudSpeed+ / CloudSpeed-**  

    调整云流动的速度。

### Time of day.conf 说明

控制器中调整的大部分参数都在此文件中设置。  

- 相关资料  
[A Practical Analytic Model for Daylight (PDF)](https://papers.cumincad.org/data/works/att/74bb.content.pdf)

R = 默认值, G = 滑动条最小值, B = 滑动条最大值

| 设置                                                                    | 对应变形（Morph）                         | 说明 |
| :---------------------------------------------------------------------- | :--------------------------------- | :--- |
| static const float3 mSunRadiusParams = float3(5000, 100000, 100);       | SunRadius+<br>SunRadius-           | 太阳半径 |
| static const float3 mSunRadianceParams = float3(10, 1.0, 20.0);         | SunRadiance+<br>SunRadiance-       | 太阳光强度，10.0为正常值 |
| static const float3 mSunPhaseParams = float3(0.76, 0.65, 1.0);          | SunPhase+<br>SunPhase-             | 太阳相位函数的聚光度，最高0.76，0.76为标准值 |
| static const float3 mSunTurbidityParams = float3(100, 1e-5, 500);       | SunTurbidity+<br>SunTurbidity-     | 太阳混浊度 |
| static const float3 mMiePhaseParams = float3(0.76, 0.65, 1.0);          | MiePhase+<br>MiePhase-             | 米氏散射相位函数聚光度，最高0.76，0.76为标准值 |
| static const float3 mMieHeightTopParams = float3(1.2, 1e-5, 2.4);       | MieHeight+<br>MieHeight-           | 米氏散射水粒子高度，最高1.2km，1.2km为标准值 |
| static const float3 mMieTurbidityParams = float3(200, 1e-5, 500);       | MieTurbidity+<br>MieTurbidity-     | 米氏散射波长参数 |
| static const float3 mRayleighHeightParams = float3(8.0, 1e-5, 24.0);    | RayleighHeight+<br>RayleighHeight- | 瑞利散射大气高度，最高8.0km，8.0km为标准值 |
| static const float3 mRayleighScatteringCoeff = float3(5.8e-6, 13.6e-6, 33.1e-6); | ――                      | 波长 lambda 的预计算瑞利散射系数 |
| static const float3 mOzoneMassParams = float3(0.6e-6, 0.0, 0.9e-6) * 2.504; | OzoneMass+<br>OzoneMass-       |  |
| static const float3 mOzoneScatteringCoeff = float3(1.36820899679147, 3.31405330400124, 0.13601728252538); | ――        |  |
| static const float3 mFogRangeParams = float3(1, 1e-5, 10.0);            | FogRange+<br>FogRange-             | 雾范围 |
| static const float3 mFogIntensityParams = float3(1, 0.0, 200.0);        | FogIntensity+<br>FogIntensity-     | 雾强度 |
| static const float3 mFogDensityParams = float3(100, 0.1, 5000.0);       | FogDensity+<br>FogDensity-         | 雾密度 |
| static const float3 mFogDensityFarParams = float3(1e-2, 1e-5, 1e-1);    | FogDensityFar+<br>FogDensityFar-   | 远处雾密度 |
| static const float3 mCloudSpeedParams = float3(0.05, 0.0, 1.0);         | CloudSpeed+<br>CloudSpeed-         | 云速度 |
| static const float3 mCloudTurbidityParams = float3(80, 1e-5, 200.0);    | CloudTurbidity+<br>CloudTurbidity- | 云混浊度 |
| static const float3 mCloudDensityParams = float3(400, 0.0, 1600.0);     | Cloud+<br>Cloud-                   | 云密度 |
| static const float mUnitDistance = 1000;                                | ――        | 定义世界的单位距离为1000，1000等于1km |
| static const float mEarthRadius = 6360;                                 | ――        | 地球半径为6360km |
| static const float mEarthAtmoRadius = 6420;                             | ――        | 包含大气层的地球半径为6420km |
| static const float mEarthPeopleHeight = 1;                              | ――        | 人类触及地球的高度为1km |
| static const float3 mWaveLength = float3(680e-9, 550e-9, 450e-9);       | ――        | 标准地球波长 680nm, 550nm, 450nm

### 雾用fx文件  

包含雾相关的参数。也可以通过重写来自定义。

| 设置项目                 | Time of fog.fx | Time of fog with godray.fx | Time of fog with godray with cloud caster.fx | 说明 |
| :----------------------- | :-: | :-: | :-: | :- |
| FOG_DISCARD_SKY          | 1   | ←  | ←  | 不在天空盒中绘制雾。<br>`0`: 绘制<br>`1`: 不绘制（默认）<br>※ 如果绘制，由于天空盒位于最远处，默认设置下会显示为白色。
| FOG_WITH_GODRAY          | 0   | 1   | ←  | 绘制体积光。<br>`0`: 不绘制<br>`1`: 绘制 |
| FOG_WITH_GODRAY_SAMPLES  | 48  | ←  | ←  | 体积光的采样数。<br>数值越高体积光绘制越精细，越低越粗糙。 |
| ATM_SAMPLES_NUMS         | 4   | ←  | ←  | 大气采样数。<br>提高会使雾变浓。 |
| ATM_CLOUD_ENABLE         | 0   | ←  | 1   | 云层效果。 |
| ATM_FOG_ENABLE           | 1   | ←  | ←  | 绘制雾。<br>`1`: 绘制（因为是雾专用设置，必须为 `1`） |
| ATM_LIMADARKENING_ENABLE | 0   | ←  | ←  | 太阳临边昏暗。 |
| FogSampleLength          | 0.9 | ←  | ←  | 影响体积光的长度。 |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / 唄川町(うたがわまち) by シロ </small>
