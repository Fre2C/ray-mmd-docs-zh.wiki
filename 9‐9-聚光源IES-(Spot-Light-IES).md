# 9. 光照

## 9-9. 聚光源IES

这是一款利用 IES 标准文件格式（照明器具的配光数据）的聚光灯。
通过使用配光数据，可以再现照明器具的特性，例如光量不均等现象。

此外，通过使用 ray-mmd 附带的工具转换 IES 文件，可以自制灯光。（请参照 「[15-1 工具 (Tools)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/15%E2%80%901-%E5%B7%A5%E5%85%B7-(Tools)#IES2HDR)」）。

根据所分配的 fx 文件，可以使用以下效果：

| 灯光 | 阴影<br>有 | 阴影<br>无 | 高光<br>有 | 高光<br>无 | GIF | LED | IBL | 雾 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SpotLightIES | ✔ | ✔ | ✔ | ― | ― | ― | ― | ✔ |

- 示例图片

    [![9_9_SpotLightIES_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_9_SpotLightIES_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_9_SpotLightIES_v152.png)

### 文件列表

-   Lighting 文件夹

    | 文件名 | |
    | :--- | :-- |
    | SpotLightIES.pmx | 聚光源IES 的模型兼控制器。 |

-   SpotLightIES 文件夹

    这些文件通常不需要用户进行操作。
    
    | 文件名 | 设置标签页 | 说明 |
    | :--- | :---: | :--- |
    | IES_fog.fxsub | ―― | 从 IES_fog～用的 fx 中读取的 fx。 |
    | IES_fog_shadow.fx | VolumetricMap | 当将带有阴影的 `IES_fog_with_shadow_*.fx` 分配到 `SpotLightIES.pmx` 的 `FogMap` 标签页时，用于 `VolumetricMap` 标签页，其中记载了由 SpotLightIES 生成的体积雾阴影的参数。<br>SpotLightIES 用的 `VolumetricMap` 标签页的描述为「Volumetric fog Rendering for SpotLightIES」。<br>此 fx 会自动分配给模型或舞台等。|
    | IES_fog_shadow.fxsub | ―― | 从 IES_fog_shadow.fx 中读取的 fx。 |
    | IES_lighting.fxsub | ―― | 从 IES_lighting～用的 fx 中读取的 fx。 |
    | IES_shadow.fx | ShadowMap | 当将带有阴影的 `IES_lighting_with_shadow_*.fx` 分配到 `SpotLightIES.pmx` 的 `LightMap` 标签页时，用于 `ShadowMap` 标签页，其中记载了由 SpotLightIES 生成的阴影的参数。<br>SpotLightIES 用的 `ShadowMap` 标签页的描述为「Shadow Rendering for SpotLightIES」。<br>此 fx 会自动分配给模型或舞台等。 |
    | IES_shadow.fxsub | ―― | 从 IES_shadow.fx 中读取的 fx。 |

-   Default 文件夹

    | 文件名 | 设置标签页 | 说明 |
    | :--- | :---: | :--- |
    | IES.HDR | ―― | 转换后的 IES 数据。 |
    | IES_fog.fx | FogMap | 无阴影。 |
    | IES_fog_with_shadow_low.fx | FogMap | 有阴影・精度低。 |
    | IES_fog_with_shadow_medium.fx | FogMap | 有阴影・精度中。 |
    | IES_fog_with_shadow_high.fx | FogMap | 有阴影・精度高。 |
    | IES_fog_with_shadow_very_high.fx | FogMap | 有阴影・精度最高。 |
    | IES_lighting.fx | LightMap | 无阴影。（默认） |
    | IES_lighting_with_shadow_low.fx | LightMap | 有阴影・精度低。 |
    | IES_lighting_with_shadow_medium.fx | LightMap | 有阴影・精度中。 |
    | IES_lighting_with_shadow_high.fx | LightMap | 有阴影・精度高。 |
    | IES_lighting_with_shadow_very_high.fx | LightMap | 有阴影・精度最高。 |

### 聚光源IES 使用方法

1. 添加灯光模型

    将 `SpotLightIES.pmx` 添加到 MMD 中。
    
    通过「光源位置」骨骼调整灯光的位置，通过旋转调整方向。光源的方向也可以通过「光源方向」IK 骨骼进行调整。
    
    ※ 「Direction」骨骼是不可操作的骨骼。

2. 分配灯光用 fx 文件

    将 `Default` 文件夹中用于 `LightMap` 的 fx 文件分配给 `SpotLightIES.pmx` 的 `LightMap` 标签页。

3. 分配雾用 fx 文件（可选）

    将 `Default` 中用于 `FogMap` 的 fx 文件分配给 `SpotLightIES.pmx` 的 `FogMap` 标签页。

4. 设置变形（表情）

    根据需要设置 `SpotLightIES.pmx` 的变形（表情）。
    至少需要调整 R+、G+、B+，否则可能无法确认效果。
    
    ※ 如果不想显示 `SpotLightIES.pmx` 本身，可以在 `LightMap`、`FogMap` 以外的标签页中取消勾选 `SpotLightIES.pmx`。

### 聚光源IES 控制器说明

-   表情操作面板 左上

    | 显示名称 | 功能 |
    | :--- | :--- |
    | R+ | 调整灯光的亮度（红色）。 |

-   表情操作面板 右上

    | 显示名称 | 功能 |
    | :--- | :--- |
    | G+ | 调整灯光的亮度（绿色）。 |

-   表情操作面板 左下

    | 显示名称 | 功能 |
    | :--- | :--- |
    | B+ | 调整灯光的亮度（蓝色）。 |

-   表情操作面板 右下

    | 显示名称 | 功能 |
    | :--- | :--- |
    | Range+ / Range- | 调整从「光源位置」开始的光的传播范围。 |
    | Intensity+ / Intensity- | 调整灯光的强度。 |
    | AttenuationBulb+ / AttenuationBulb- | 调整光的衰减量。 |
    | Angle+ / Angle- | 调整控制照射范围的角度。 |
    | MiePhase+ / MiePhase- | 调整米氏散射的相位。<br>如果未分配雾用的 fx，则不会有效果。 |
    | MieDensity+ / MieDensity- | 调整米氏散射的密度。<br>如果未分配雾用的 fx，则不会有效果。 |
    | Blink | 调整灯光的闪烁。0 为不闪烁，数值越大闪烁越快。 |
    | Hardness | 调整光照射到的部分与未照射到的部分之间边界的模糊程度。数值越大，边界越清晰。<br>当在 `LightMap` 标签页中设置了带有阴影的 fx 时有效。 |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / pose : 初音ミクホームポジション by Rick </small>
