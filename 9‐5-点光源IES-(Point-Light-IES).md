# 9. 光照

## 9-5. 点光源 IES

这是利用 IES 标准文件格式（照明器具的配光数据）的点光源。
通过使用配光数据，可以再现照明器具的特性，例如光量不均等。

点光源原本会照亮所有方向，但由于配光数据的特性，大多数情况下会具有指向性，看起来就像聚光灯一样。

此外，通过使用 Ray-MMD 附带的工具转换 IES 文件，可以自定义灯光。（请参阅「[15-1 工具 (Tools)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/15%E2%80%901-%E5%B7%A5%E5%85%B7-(Tools)#IES2HDR)」）

根据分配的 fx 文件，可以使用以下效果。

| 灯光           | 阴影<br>有 | 阴影<br>无 | 高光<br>有 | 高光<br>无 | GIF | LED | IBL | 雾效 |
| :------------------- | :- | :- | :- | :- | :- | :- | :- | :- |
| PointLightIES         | ✔ | ✔ | ✔ | ― | ― | ― | ― | ✔ |

- 示例图片

    [![9_5_PointLightIES_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_5_PointLightIES_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_5_PointLightIES_v152.png)

### 点光源 IES 文件列表

-   Lighting 文件夹

    | 文件名     |     |
    | :------------- | :-- |
    | PointLightIES.pmx | 点光源 IES 的模型兼控制器。 |

-   Lighting/PointLightIES 文件夹

    这些文件通常不需要用户操作。
    
    | 文件名           | 设置标签页 | 说明 |
    | :------------------- | :--------: | :--- |
    | IES_fog.fxsub        | ――       | 从 IES_fog 的 fx 加载的 fx。 |
    | IES_fog_shadow.fx    | VolumetricMap | 当将带有阴影的 `IES_lighting_with_shadow_*.fx` 分配到 `PointLightIES.pmx` 的 `FogMap` 标签页时，会为 `VolumetricMap` 标签页添加此文件，其中包含为 PointLightIES 生成的体积雾阴影所需的参数。<br>PointLightIES 的 `VolumetricMap` 标签页描述为“PointLightIES 的体积雾渲染”。<br>此 fx 会自动分配给模型或舞台等，用户通常无需手动分配。|
    | IES_fog_shadow.fxsub | ――       | 从 IES_fog_shadow.fx 加载的 fx。 |
    | IES_lighting.fxsub   | ――       | 从 IES_lighting 的 fx 加载的 fx。 |
    | IES_shadow.fx        | ShadowMap | 当将带有阴影的 `IES_lighting_with_shadow_*.fx` 分配到 `PointLightIES.pmx` 的 `LightMap` 标签页时，会为 `ShadowMap` 标签页添加此文件，其中包含为 PointLightIES 生成的阴影所需的参数。<br>PointLightIES 的 `ShadowMap` 标签页描述为“PointLightIES 的阴影渲染”。<br>此 fx 会自动分配给模型或舞台等，用户通常无需手动分配。 |
    | IES_shadow.fxsub     | ――       | 从 IES_shadow.fx 加载的 fx。 |

-   Lighting/PointLightIES/Default 文件夹

    用于设置到 `PointLightIES.pmx` 的 `FogMap` 或 `LightMap` 标签页的 fx 文件。
    
    | 文件名                            | 设置标签页 | 说明 |
    | :------------------------------------ | :--------: | :--- |
    | IES.HDR                               | ――       | 转换后的 IES 数据。 |
    | IES_fog.fx                            | FogMap    | 无阴影。 |
    | IES_fog_with_shadow_low.fx            | FogMap    | 有阴影，精度低。 |
    | IES_fog_with_shadow_medium.fx         | FogMap    | 有阴影，精度中。 |
    | IES_fog_with_shadow_high.fx           | FogMap    | 有阴影，精度高。 |
    | IES_fog_with_shadow_very_high.fx      | FogMap    | 有阴影，精度最高。 |
    | IES_lighting.fx                       | LightMap  | 无阴影。（默认） |
    | IES_lighting_with_shadow_low.fx       | LightMap  | 有阴影，精度低。 |
    | IES_lighting_with_shadow_medium.fx    | LightMap  | 有阴影，精度中。 |
    | IES_lighting_with_shadow_high.fx      | LightMap  | 有阴影，精度高。 |
    | IES_lighting_with_shadow_very_high.fx | LightMap  | 有阴影，精度最高。 |

### 点光源 IES 使用方法

1. 添加灯光模型

    将 `PointLightIES.pmx` 添加到 MMD 中。
    
    通过“光源位置”骨骼调整灯光的位置，通过旋转调整方向。光源的朝向也可以通过“光源方向”IK 骨骼进行调整。
    
    ※ “Direction” 骨骼是不可操作的骨骼。

2. 分配灯光用 fx 文件

    在 `LightMap` 标签页中，将 `Lighting\PointLightIES\Default` 文件夹内的 `LightMap` 用 fx 文件分配给 `PointLightIES.pmx`。

3. 分配雾效用 fx 文件（可选）

    在 `FogMap` 标签页中，将 `Lighting\PointLightIES\Default` 文件夹内的 `FogMap` 用 fx 文件分配给 `PointLightIES.pmx`。

4. 设置变形（表情）

    根据需要设置 `PointLightIES.pmx` 的变形（表情）。
    至少需要调整 R+、G+、B+ 才能确认效果。
    
    ※ 如果不想显示 `PointLightIES.pmx` 本身，可以在 `LightMap`、`FogMap` 以外的标签页中取消勾选 `PointLightIES.pmx`。

### 控制器说明

-   表情操作面板 左上

    | 显示名称 | 功能 |
    | :- | :- |
    | R+ | 调整灯光的亮度（红色）。 |

-   表情操作面板 右上

    | 显示名称 | 功能 |
    | :- | :- |
    | G+ | 调整灯光的亮度（绿色）。 |

-   表情操作面板 左下

    | 显示名称 | 功能 |
    | :- | :- |
    | B+ | 调整灯光的亮度（蓝色）。 |

-   表情操作面板 右下

    | 显示名称 | 功能 |
    | :- | :- |
    | Range+ / Range- | 从“光源位置”算起的光传播范围。 |
    | Intensity+ /Intensity- | 调整灯光的强度。 |
    | AttenuationBulb+ / AttenuationBulb- | 调整光的衰减量。 |
    | MiePhase+ / MiePhase- | 调整米氏散射的相位。<br>如果未分配雾效用的 fx，则不会生效。 |
    | MieDensity+ / MieDensity+ | 调整米氏散射的密度。<br>如果未分配雾效用的 fx，则不会生效。 |
    | Blink | 调整灯光的闪烁。0 为不闪烁，数值越大闪烁越快。 |
    | Hardness | 调整光照区域与非光照区域边界部分的模糊程度。数值越大，边界越清晰。<br>当在 `LightMap` 标签页中设置了带阴影的 fx 时有效。 |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / pose : 初音ミクホームポジション by Rick </small>
