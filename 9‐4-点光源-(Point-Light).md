# 9. 光照

## 9-4. 点光源 (Point Light)

点光源会从一个点向全方向照射。  
因此，它需要计算范围内所有物体的阴影，阴影计算的开销很大。此外，阴影的质量并不适合角色的光照。  

根据分配的 fx 文件，可以使用以下效果：

| 光源 | 阴影<br>有 | 阴影<br>无 | 高光<br>有 | 高光<br>无 | GIF | LED | IBL | 雾 |
| :------------------- | :- | :- | :- | :- | :- | :- | :- | :- |
| PointLight            | ✔ | ✔ | ✔ | ✔ | ― | ― | ― | ✔ |

- 示例图片

    [![9_4_PointLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_4_PointLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_4_PointLight_v152.png)

### Point Light 文件列表

-   Lighting 文件夹

    | 文件名     |     |
    | :------------- | :-- |
    | PointLight.pmx | Point Light 的模型兼控制器。 |

-   Lighting/PointLight 文件夹

    这些文件通常不需要用户手动操作。  
    
    | 文件名             | 设置标签页 | 说明 |
    | :--------------------- | :--------: | :--- |
    | point_fog.fxsub        | ――       | 从 point_fog 用的 fx 中读取的 fx。 |
    | point_fog_shadow.fx    | VolumetricMap | 当将带有阴影的 `point_fog_with_shadow_*.fx` 分配给 `PointLight.pmx` 的 `FogMap` 标签页时，会为新增的 `VolumetricMap` 标签页添加参数，这些参数用于生成 PointLight 产生的体积雾的阴影。<br>PointLight 用的 `VolumetricMap` 标签页的描述是 "Volumetric fog Rendering for PointLight"。<br>此 fx 会自动分配给模型或舞台等，用户通常无需手动分配。|
    | point_fog_shadow.fxsub | ――       | 从 point_fog_shadow.fx 中读取的 fx。 |
    | point_lighting.fxsub   | ――       | 从 point_lighting 用的 fx 中读取的 fx。 |
    | point_shadow.fx        | ShadowMap | 当将带有阴影的 `point_lighting_with_shadow_*.fx` 分配给 `PointLight.pmx` 的 `LightMap` 标签页时，会为新增的 `ShadowMap` 标签页添加参数，这些参数用于生成 PointLight 产生的阴影。<br>PointLight 用的 `ShadowMap` 标签页的描述是 "Shadow Rendering for PointLight"。<br>此 fx 会自动分配给模型或舞台等，用户通常无需手动分配。 |
    | point_shadow.fxsub     | ――       | 从 point_shadow.fx 中读取的 fx。 |

-   Lighting/PointLight/Default 文件夹

    用于设置在 `PointLight.pmx` 的 `FogMap` 或 `LightMap` 中的 fx 文件。
    
    | 文件名                              | 设置标签页 | 说明 |
    | :-------------------------------------- | :--------: | :--- |
    | point_fog.fx                            | FogMap    | 无阴影。 |
    | point_fog_with_shadow_low.fx            | FogMap    | 有阴影・精度低。 |
    | point_fog_with_shadow_medium.fx         | FogMap    | 有阴影・精度中。 |
    | point_fog_with_shadow_high.fx           | FogMap    | 有阴影・精度高。 |
    | point_fog_with_shadow_very_high.fx      | FogMap    | 有阴影・精度最高。 |
    | point_lighting.fx                       | LightMap  | 无阴影。（默认） |
    | point_lighting_with_shadow_low.fx       | LightMap  | 有阴影・精度低。 |
    | point_lighting_with_shadow_medium.fx    | LightMap  | 有阴影・精度中。 |
    | point_lighting_with_shadow_high.fx      | LightMap  | 有阴影・精度高。 |
    | point_lighting_with_shadow_very_high.fx | LightMap  | 有阴影・精度最高。 |

-   Lighting/PointLight/Default Ambient 文件夹

    用于无高光的 Point Light。
    用于设置在 `DiskLight.pmx` 的 `FogMap` 或 `LightMap` 中的 fx 文件。
    
    | 文件名                              | 设置标签页 | 说明 |
    | :-------------------------------------- | :--------: | :--- |
    | point_fog.fx                            | FogMap    | 无阴影。 |
    | point_fog_with_shadow_low.fx            | FogMap    | 有阴影・精度低。 |
    | point_fog_with_shadow_medium.fx         | FogMap    | 有阴影・精度中。 |
    | point_fog_with_shadow_high.fx           | FogMap    | 有阴影・精度高。 |
    | point_fog_with_shadow_very_high.fx      | FogMap    | 有阴影・精度最高。 |
    | point_lighting.fx                       | LightMap  | 无阴影。 |
    | point_lighting_with_shadow_low.fx       | LightMap  | 有阴影・精度低。 |
    | point_lighting_with_shadow_medium.fx    | LightMap  | 有阴影・精度中。 |
    | point_lighting_with_shadow_high.fx      | LightMap  | 有阴影・精度高。 |
    | point_lighting_with_shadow_very_high.fx | LightMap  | 有阴影・精度最高。 |

### Point Light 使用方法

1. 添加光源模型  

    将 `PointLight.pmx` 添加到 MMD 中。  
    使用 "Position" 骨骼调整光源位置。旋转没有意义。

2. 分配光源用 fx 文件  

    有带高光和不带高光的 fx 文件。请根据用途选择。
    
    - 带高光的情况  
    将 `Lighting\PointLight\Default` 文件夹中用于 `LightMap` 的 fx 文件分配给 `PointLight.pmx` 的 `LightMap` 标签页。  
    
    - 无高光的情况
    将 `Lighting\PointLight\Default Ambient` 文件夹中用于 `LightMap` 的 fx 文件分配给 `PointLight.pmx` 的 `LightMap` 标签页。  

3. 分配雾用 fx 文件（可选）  

    有带高光和不带高光的 fx 文件。请根据用途选择。
    
    - 带高光的情况  
    将 `Lighting\PointLight\Default` 文件夹中用于 `FogMap` 的 fx 文件分配给 `PointLight.pmx` 的 `FogMap` 标签页。  
    
    - 无高光的情况
    将 `Lighting\PointLight\Default Ambient` 文件夹中用于 `FogMap` 的 fx 文件分配给 `PointLight.pmx` 的 `FogMap` 标签页。  

4. 设置变形（表情）  

    根据需要设置 `PointLight.pmx` 的变形（表情）。  
    至少需要调整 R+、G+、B+，否则无法确认效果。
    
    ※ 如果不想显示 `PointLight.pmx` 本身，请在 `LightMap`、`FogMap` 以外的标签页中取消勾选 `PointLight.pmx`。  

### 控制器说明

-   表情操作面板 左上

    | 显示名称 | 功能 |
    | :- | :- |
    | R+ | 调整光源的亮度（红色）。 |

-   表情操作面板 右上

    | 显示名称 | 功能 |
    | :- | :- |
    | G+ | 调整光源的亮度（绿色）。 |

-   表情操作面板 左下

    | 显示名称 | 功能 |
    | :- | :- |
    | B+ | 调整光源的亮度（蓝色）。 |

-   表情操作面板 右下

    | 显示名称 | 功能 |
    | :- | :- |
    | Range+ / Range- | 从 "光源位置" 开始的光照范围。 |
    | Intensity+ /Intensity- | 调整光源的强度。 |
    | AttenuationBulb+ / AttenuationBulb- | 调整光的衰减量。 |
    | MiePhase+ / MiePhase- | 调整米氏散射的相位。<br>如果未分配雾用的 fx，则无效。 |
    | MieDensity+ / MieDensity+ | 调整米氏散射的密度。<br>如果未分配雾用的 fx，则无效。 |
    | Blink | 调整光源的闪烁。0 为不闪烁，数值越大闪烁越快。 |
    | Hardness | 调整光照区域与非光照区域边界部分的模糊程度。数值越大，边界越清晰。<br>仅在 `LightMap` 标签页中设置了带阴影的 fx 时有效。 |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / pose : 初音ミクホームポジション by Rick </small>
