# 7. 天空盒

## 7-6. Time of night

用于夜空的天空盒。准备了有无银河的版本。

| Time of night | 无银河的Time of night |
| :- | :- |
| ![7_5_TimeOfNight](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png) | ![7_5_TimeOfNight_without_milkway](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight_without_milkway.png) |

### 文件列表  

「Main」标签页用于显示，「EnvLightMap」标签页用于光照，「FogMap」标签页用于雾效。

| 文件名                       | 设置标签页  | 说明                                            |
| :------------------------------- | :---------: | :---------------------------------------------- |
| LICENSE.txt                      | ――        | 记录许可证的文件（CC BY-NC-SA 3.0）。 |
| README.png                       | ――        | 记载fx文件设置位置的图像。          |
| Time of fog.fx                   | FogMap      | 用于雾效。                                        |
| Time of lighting.fx              | EnvLightMap | 用于光照。                                  |
| Time of night without milkway.fx | Main        | 用于背景显示（无银河版）。                          |
| Time of night.conf               | ――        | 配置文件。                                    |
| Time of night.fx                 | Main        | 用于背景显示。                                          |
| Time of night.pmx                | ――        | 天空盒的模型兼控制器。          |

### 使用方法

1. 将 `Time of night.pmx` 添加到MMD中。
「Main」标签页分配 `Time of night.fx`，「MaterialMap」分配 `Materials\material_2.0.fx`。  
使用无银河版时，将 `Time of night without milkway.fx` 分配给「Main」标签。
2. 将 `Materials\material_skybox.fx` 分配给「MaterialMap」。
3. 在MMD的「模型绘制顺序」中置于最上层。这是天空盒的通用操作。
4. 将 `Time of lighting.fx` 分配给「EnvLightMap」。
5. 如有需要，可将用于雾效的fx文件分配给「FogMap」标签。（如不需要则无需分配）  
6. 使用控制器进行各种调整。  

### 控制器说明

#### 表情操作面板 左上

月亮与大气的设置。

-   **SunRadius+ / SunRadius-**  
  
    调整月亮的半径。
    
    | SunRadius+ | SunRadius ±0 | SunRadius- |
    | :- | :- | :- |
    | [![7_5_SunRadius_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_SunRadius_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_SunRadius_1.png) | [![7_5_TimeOfNight](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png) | [![7_5_SunRadius_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_SunRadius_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_SunRadius_2.png) |

-   **SunRadiance+ / SunRadiance-**  
  
    调整月亮的亮度。
    
    | SunRadiance+ | SunRadiance ±0 | SunRadiance- |
    | :- | :- | :- |
    | [![7_5_SunRadiance_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_SunRadiance_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_SunRadiance_1.png) | [![7_5_TimeOfNight](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png) | [![7_5_SunRadiance_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_SunRadiance_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_SunRadiance_2.png) |

-   **MiePhase+ / MiePhase-**

    调整光照在雾中的米氏散射方向分布(各向异性)。数值低时远离光源的地方更亮；数值高时接近光源的地方更亮。
    
    | MiePhase+ | MiePhase ±0 | MiePhase- |
    | :- | :- | :- |
    | [![7_5_MiePhase_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_MiePhase_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_MiePhase_1.png) | [![7_5_TimeOfNight](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png) | [![7_5_MiePhase_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_MiePhase_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_MiePhase_2.png) |

-   **MieTurbidity+ / MieTurbidity-**

    调整米氏散射的强度。
    
    | MieTurbidity+ | MieTurbidity ±0 | MieTurbidity- |
    | :- | :- | :- |
    | [![7_5_MieTurbidity_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_MieTurbidity_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_MieTurbidity_1.png) | [![7_5_TimeOfNight](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png) | [![7_5_MieTurbidity_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_MieTurbidity_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_MieTurbidity_2.png) |

-   **RayleighHeight+ / RayleighHeight-**  

    调整瑞利散射发生的大气高度。
	默认为3km，最大12km，最小0.00001km (= 1cm)。
    
    | RayleighHeight+ | RayleighHeight ±0 | RayleighHeight- |
    | :- | :- | :- |
    | [![7_5_RayleighHeight_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_RayleighHeight_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_RayleighHeight_1.png) | [![7_5_TimeOfNight](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png) | [![7_5_RayleighHeight_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_RayleighHeight_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_RayleighHeight_2.png) |

-   **RayleighColorH+ / RayleighColorS+ / RayleighColorV+ / RayleighColorV-**  
  
    调整瑞利散射的颜色，也就是天空的颜色。
    
    | RayleighColorS ±0 | RayleighColorS+ |
    | :- | :- |
    | [![7_5_TimeOfNight](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight.png) | [![7_5_RayleighColorS_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_RayleighColorS_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_RayleighColorS_1.png) |

#### 表情操作面板 右上

环境光的设置

| 名称                           | 功能                               |
| :----------------------------- | :----------------------------------------- |
| EnvDiffLight+<br>EnvDiffLight- | 对基础色产生影响的光的强度       |
| EnvSpecLight+<br>EnvSpecLight- | 对高光产生影响的光的强度     |
| EnvSSSLight+<br>EnvSSSLight-   | 对次表面散射产生影响的光的强度 |

※ 效果请参照 [7-2 Helipad GoldenHour](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/7%E2%80%902-Helipad-GoldenHour#%E8%A1%A8%E6%83%85%E6%93%8D%E4%BD%9C%E9%9D%A2%E6%9D%BF-%E5%8F%B3%E4%B8%8A) 的同名变形。

#### 表情操作面板 左下

雾效相关设置（若未分配用于雾效的fx文件则无效）。天空盒上不会绘制雾。  
※ 图像已将 `Time of fog.fx` 分配至「FogMap」标签。

-   **FogRange+ / FogRange-**  
  
    调整雾的范围。
    
    | FogRange+ | FogRange ±0 | FogRange- |
    | :- | :- | :- |
    | [![7_5_FogRange_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_FogRange_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_RayleighHeight_1.png) | [![7_5_TimeOfNight_with_fog](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight_with_fog.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight_with_fog.png) | [![7_5_FogRange_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_FogRange_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_FogRange_2.png) |

-   **FogDensity+ / FogDensity-**  
  
    调整雾密度。
    
    | FogDensity+ | FogDensity ±0 | FogDensity- |
    | :- | :- | :- |
    | [![7_5_FogDensity_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_FogDensity_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_FogDensity_1.png) | [![7_5_TimeOfNight_with_fog](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight_with_fog.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight_with_fog.png) | [![7_5_FogDensity_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_FogDensity_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_FogDensity_2.png) |

#### 表情操作面板 右下  

星星与流星的设置。

-   **StarSaturation+ / StarSaturation-**  

    调整星星的饱和度。
    
    | StarSaturation+ | StarSaturation ±0 | StarSaturation- |
    | :- | :- | :- |
    | [![7_5_StarSaturation_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_StarSaturation_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_StarSaturation_1.png) | [![7_5_TimeOfNight_without_milkway](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight_without_milkway.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight_without_milkway.png) | [![7_5_StarSaturation_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_StarSaturation_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_StarSaturation_2.png) |

-   **StarBrightness+ / StarBrightness-**  

    调整星星的亮度。
    
    | StarBrightness+ | StarBrightness ±0 | StarBrightness- |
    | :- | :- | :- |
    | [![7_5_StarBrightness_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_StarBrightness_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_StarBrightness_1.png) | [![7_5_TimeOfNight_without_milkway](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight_without_milkway.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight_without_milkway.png) | [![7_5_StarBrightness_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_StarBrightness_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_StarBrightness_2.png) |

-   **Meteor+ / Meteor-**  

    调整流星的亮度。
    
    | Meteor+ | Meteor ±0 | Meteor- |
    | :- | :- | :- |
    | [![7_5_Meteor_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_Meteor_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_Meteor_1.png) | [![7_5_TimeOfNight_without_milkway](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight_without_milkway.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_TimeOfNight_without_milkway.png) | [![7_5_Meteor_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_Meteor_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_5_Meteor_2.png) |

### Time of night.conf 的说明  

控制器调整的大部分参数都在此文件中设置。

R = 默认值，G = 滑动条最小值，B = 滑动条最大值

| 设置                                                                    | 对应变形                         | 说明 |
| :---------------------------------------------------------------------- | :--------------------------------- | :--- |
| static const float3 mSunRadiusParams = float3(1, 0.0, 10);              | SunRadius+<br>SunRadius-           | 太阳半径。
| static const float3 mSunRadianceParams = float3(5, 1.0, 10.0);          | SunRadiance+<br>SunRadiance-       | 太阳光强度，10.0为正常值。
| static const float3 mMiePhaseParams = float3(0.76, 0.65, 1.0);          | MiePhase+<br>MiePhase-             | 定义太阳光的集中度。
| static const float3 mMieTurbidityParams = float3(200, 1e-5, 500);       | MieTurbidity+<br>MieTurbidity-     | 定义太阳光的混浊度。
| static const float3 mMieHeightTopParams = float3(1.2, 1e-5, 2.4);       | (MieHeight+<br>MieHeight-)         | 米氏散射及其水粒子最高达1.2km，1.2km为标准。
| static const float3 mRayleighHeightTopParams = float3(3.0, 1e-5, 12.0); | RayleighHeight+<br>RayleighHeight- | 瑞利散射及其大气最高达8.0km，8.0km为标准。
| static const float3 mFogRangeParams = float3(2, 1e-5, 10.0);            | FogRange+<br>FogRange-             | 雾的范围。
| static const float3 mFogDensityParams = float3(100, 0.1, 5000.0);       | FogDensity+<br>FogDensity-         | 雾的密度。
| static const float3 mStarSaturationParams = float3(0.3, 0.0, 1.0);      | StarSaturation+<br>StarSaturation- | 星星饱和度。
| static const float3 mStarBrightnessParams = float3(2, 0, 5.0);          | StarBrightness+<br>StarBrightness- | 星星亮度。
| static const float3 mMeteorParams = float3(1, 0, 2.0);                  | Meteor+<br>Meteor-                 | 流星。
| static float3 mWaveLength = float3(690e-9,650e-9,575e-9);               | ――                               | 地球波长。

### 用于雾效的fx文件

与 Time of day 不同，没有参数设置。

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / モブ港ステージセット by Tansoku102cm </small>
