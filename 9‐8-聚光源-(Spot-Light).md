# 9. 光照

## 9-8. 聚光源 (Spot Light)

聚光源不考虑光源的体积。光源会以特定的圆锥角在固定方向上照射物体。
锥体边缘的亮度会逐渐变淡，可以通过“angle +/-”变形来控制锥体的角度。

根据分配的fx文件，可以使用以下效果：

| 光源 | 阴影<br>有 | 阴影<br>无 | 高光<br>有 | 高光<br>无 | GIF | LED | IBL | 雾效 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| SpotLight | ✔ | ✔ | ✔ | ✔ | ― | ― | ― | ✔ |

- 示例图片

    [![9_8_SpotLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_8_SpotLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_8_SpotLight_v152.png)

### 聚光源文件列表

-   Lighting 文件夹

    | 文件名 | |
    | :--- | :--- |
    | SpotLight.pmx | 聚光源的模型兼控制器。 |

-   SpotLight 文件夹

    这些文件通常不需要用户手动操作。
    
    | 文件名 | 设置标签页 | 说明 |
    | :--- | :---: | :--- |
    | spot_fog.fxsub | ―― | 从用于 spot_fog~ 的fx中读取的fx。 |
    | spot_fog_shadow.fx | VolumetricMap | 当将带有阴影的 `spot_fog_with_shadow_*.fx` 分配到 `SpotLight.pmx` 的 `FogMap` 标签页时，会为 `VolumetricMap` 标签页添加此文件，其中包含由 SpotLight 生成的体积雾阴影所需的参数。<br>SpotLight 的 `VolumetricMap` 标签页描述为“Volumetric fog Rendering for SpotLight”。<br>此fx会自动分配给模型或舞台等。|
    | spot_fog_shadow.fxsub | ―― | 从 spot_fog_shadow.fx 读取的fx。 |
    | spot_lighting.fxsub | ―― | 从用于 spot_lighting~ 的fx中读取的fx。 |
    | spot_shadow.fx | ShadowMap | 当将带有阴影的 `spot_lighting_with_shadow_*.fx` 分配到 `SpotLight.pmx` 的 `LightMap` 标签页时，会为 `ShadowMap` 标签页添加此文件，其中包含由 SpotLight 生成的阴影所需的参数。<br>SpotLight 的 `ShadowMap` 标签页描述为“Shadow Rendering for SpotLight”。<br>此fx会自动分配给模型或舞台等。 |
    | spot_shadow.fxsub | ―― | 从 spot_shadow.fx 读取的fx。 |

-   Default 文件夹

    | 文件名 | 设置标签页 | 说明 |
    | :--- | :---: | :--- |
    | spot_fog.fx | FogMap | 无阴影。 |
    | spot_fog_with_shadow_low.fx | FogMap | 有阴影·精度低。 |
    | spot_fog_with_shadow_medium.fx | FogMap | 有阴影·精度中。 |
    | spot_fog_with_shadow_high.fx | FogMap | 有阴影·精度高。 |
    | spot_fog_with_shadow_very_high.fx | FogMap | 有阴影·精度最高。 |
    | spot_lighting.fx | LightMap | 无阴影。（默认） |
    | spot_lighting_with_shadow_low.fx | LightMap | 有阴影·精度低。 |
    | spot_lighting_with_shadow_medium.fx | LightMap | 有阴影·精度中。 |
    | spot_lighting_with_shadow_high.fx | LightMap | 有阴影·精度高。 |
    | spot_lighting_with_shadow_very_high.fx | LightMap | 有阴影·精度最高。 |

-   Default Ambient 文件夹

    | 文件名 | 设置标签页 | 说明 |
    | :--- | :---: | :--- |
    | spot_fog.fx | FogMap | 无阴影。 |
    | spot_fog_with_shadow_low.fx | FogMap | 有阴影·精度低。 |
    | spot_fog_with_shadow_medium.fx | FogMap | 有阴影·精度中。 |
    | spot_fog_with_shadow_high.fx | FogMap | 有阴影·精度高。 |
    | spot_fog_with_shadow_very_high.fx | FogMap | 有阴影·精度最高。 |
    | spot_lighting.fx | LightMap | 无阴影。 |
    | spot_lighting_with_shadow_low.fx | LightMap | 有阴影·精度低。 |
    | spot_lighting_with_shadow_medium.fx | LightMap | 有阴影·精度中。 |
    | spot_lighting_with_shadow_high.fx | LightMap | 有阴影·精度高。 |
    | spot_lighting_with_shadow_very_high.fx | LightMap | 有阴影·精度最高。 |

### 聚光源使用方法

1. 添加光源模型

    将 `SpotLight.pmx` 添加到 MMD 中。
    
    通过“光源位置”骨骼调整灯光的位置，通过旋转调整方向。光源的方向也可以通过“光源方向”IK骨骼进行调整。
    
    ※ “Direction” 骨骼是不可操作的骨骼。

2. 分配灯光用fx文件

    有带高光和不带高光的fx文件。请根据用途选择。
    
    将 `Default` 或 `Default Ambient` 文件夹中用于 `LightMap` 的fx文件分配到 `SpotLight.pmx` 的 `LightMap` 标签页。

3. 分配雾效用fx文件（可选）

    有带高光和不带高光的fx文件。请根据用途选择。
    
    将 `Default` 或 `Default Ambient` 文件夹中用于 `FogMap` 的fx文件分配到 `SpotLight.pmx` 的 `FogMap` 标签页。

4. 设置变形（表情）

    根据需要设置 `SpotLight.pmx` 的变形（表情）。
    至少需要调整 R+、G+、B+ 才能确认效果。
    
    ※ 如果不想显示 `SpotLight.pmx` 本身，请在 `LightMap` 和 `FogMap` 以外的标签页中取消勾选 `SpotLight.pmx`。

### 聚光源控制器说明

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
    | Range+ / Range- | 调整从“光源位置”开始的光的传播范围。 |
    | Intensity+ / Intensity- | 调整灯光的强度。 |
    | AttenuationBulb+ / AttenuationBulb- | 调整光的衰减量。 |
    | Angle+ / Angle- | 调整控制照射范围的角度。 |
    | MiePhase+ / MiePhase- | 调整米氏散射的相位。<br>如果未分配雾效用的fx，则无效。 |
    | MieDensity+ / MieDensity+ | 调整米氏散射的密度。<br>如果未分配雾效用的fx，则无效。 |
    | Blink | 调整灯光的闪烁。0为不闪烁，数值越大闪烁越快。 |
    | Hardness | 调整光照区域与未光照区域边界部分的模糊程度。数值越大，边界越清晰。<br>当在 `LightMap` 标签页中设置了带阴影的fx时有效。 |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / pose : 初音ミクホームポジション by Rick </small>
