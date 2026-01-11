# 9. 光源

## 9-1. 概述

ray-mmd 中准备了如下表所示的附加光源。通过将这些光源作为辅助光源使用，可以营造出更多的氛围。  
所有光源的衰减都遵循物理规律，即与距离的平方成反比。（DirectionalLight 除外）  

| 文件名               | 说明                                  | 对应的fx文件夹    | 图片 |
| :------------------- | :------------------------------------ | :--------------- | :- |
| DirectionalLight.pmx | 平行光                                | DirectionalLight | [![9_2_DirectionalLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_2_DirectionalLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_2_DirectionalLight_v152.png) |
| DiskLight.pmx        | 圆盘区域光                            | DiskLight        |[![9_3_DiskLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_3_DiskLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_3_DiskLight_v152.png) |
| PointLight.pmx       | 点光源                                | PointLight       | [![9_4_PointLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_4_PointLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_4_PointLight_v152.png) |
| PointLightIES.pmx    | 基于 IES（配光数据）的点光源          | PointLightIES    | [![9_5_PointLightIES_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_5_PointLightIES_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_5_PointLightIES_v152.png) |
| RectangleLight.pmx   | 方形区域光                            | RectangleLight   | [![9_6_RectangleLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_6_RectangleLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_6_RectangleLight_v152.png) |
| LED.pmx              | 显示图像或视频的平面光<br>(RectangleLight 的变体)        | RectangleLight   | [![9_6_LEDLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_6_LEDLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_6_LEDLight_v152.png) |
| SphereLight.pmx      | 球形区域光                                | SphereLight      | [![9_7_SphereLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_7_SphereLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_7_SphereLight_v152.png) |
| SpotLight.pmx        | 聚光源                                | SpotLight        | [![9_8_SpotLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_8_SpotLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_8_SpotLight_v152.png) |
| SpotLightIES.pmx     | 基于 IES（配光数据）的聚光源          | SpotLightIES     | [![9_9_SpotLightIES_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_9_SpotLightIES_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_9_SpotLightIES_v152.png) |
| TubeLight.pmx        | 管状区域光                                | TubeLight        |[![9_10_TubeLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_10_TubeLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_10_TubeLight_v152.png) |

### 变体

每种光源都有有无阴影、有无高光等几种变体。这些变体由在「LightMap」标签页中设置的 fx 文件决定。  
此外，有阴影的情况根据精度分为 Low 到 very high 共 4 种。

* 示例图片（使用的光源是聚光灯）
    | 有阴影 | 无阴影 |
    | :- | :- |
    | [![9_1_shadow_0_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_1_shadow_0_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_1_shadow_0_v152.png) | [![9_1_shadow_1_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_1_shadow_1_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_1_shadow_1_v152.png) |

    | 有高光<br>（Default 文件夹） | 无高光<br>（Default Ambient 文件夹） |
    | :- | :- |
    | [![9_1_ambient_0_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_1_ambient_0_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_1_ambient_0_v152.png) | [![9_1_ambient_1_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_1_ambient_1_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_1_ambient_1_v152.png) |

各光源的变体如下表所示。

| 光源               | 有<br>阴影 | 无<br>阴影 | 有<br>高光 | 无<br>高光 | GIF | LED | IBL |
| :------------------- | :- | :- | :- | :- | :- | :- | :- |
| DirectionalLight      | ✔ | ✔ | ✔ | ✔ | ― | ― | ― |
| DiskLight             | ✔ | ✔ | ✔ | ✔ | ― | ― | ― |
| PointLight            | ✔ | ✔ | ✔ | ✔ | ― | ― | ― |
| PointLightIES         | ✔ | ✔ | ✔ | ― | ― | ― | ― |
| RectangleLight / LED  | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ― |
| SphereLight           | ✔ | ✔ | ✔ | ✔ | ― | ― | ✔ |
| SpotLight             | ✔ | ✔ | ✔ | ✔ | ― | ― | ― |
| SpotLightIES          | ✔ | ✔ | ✔ | ― | ― | ― | ― |
| TubeLight             | ✔ | ✔ | ✔ | ✔ | ― | ― | ― |

※ LED 光是 RectangleLight 的变体，因此归在一起。

### 雾效

部分光源除了变体外，还可以使用雾效。  
使用雾效可以将光源的光线可视化。

* 示例图片（使用的光源是聚光源）
    | 有雾效 | 无雾效 |
    | :- | :- |
    | [![9_1_fog_0_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_1_fog_0_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_1_fog_0_v152.png) | [![9_1_fog_1_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_1_fog_1_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_1_fog_1_v152.png) |

各光源的雾效有无如下表所示。

| 光源                 | 有雾效 |
| :-                    | :- |
| DirectionalLight      | ― |
| DiskLight             | ✔ |
| PointLight            | ✔ |
| PointLightIES         | ✔ |
| RectangleLight / LED  | ― |
| SphereLight           | ✔ |
| SpotLight             | ✔ |
| SpotLightIES          | ✔ |
| TubeLight             | ― |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / pose : 初音ミクホームポジション by Rick </small>
