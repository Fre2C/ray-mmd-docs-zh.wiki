# 9. 光照

## 9-3. 圆盘区域光 (Disk Light)

圆盘区域光 (Disk Light) 是一种圆形的平面光源。  
通过分配不同的 fx 文件，可以实现以下效果。

| 光源类型           | 有<br>阴影 | 无<br>阴影 | 有<br>高光 | 无<br>高光 | GIF | LED | IBL | 雾效 |
| :------------------- | :- | :- | :- | :- | :- | :- | :- | :- |
| DiskLight             | ✔ | ✔ | ✔ | ✔ | ― | ― | ― | ✔ |

- 示例图片

    [![9_3_DiskLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_3_DiskLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_3_DiskLight_v152.png)
    图片中也应用了 Disk Light 的雾效用 fx 文件。

### Disk Light 文件列表

-   Lighting 文件夹

    | 文件名     |     |
    | :------------- | :-- |
    | DiskLight.pmx  | DiskLight 的模型兼控制器。 |

-   Lighting\DiskLight 文件夹

    这些文件通常不需要用户手动操作。  
    
    | 文件名            | 设置标签页 | 说明 |
    | :-------------------- | :--------: | :--- |
    | disk_fog.fxsub        | ――       | 被 disk_fog 用的 fx 文件加载的 fx。 |
    | disk_fog_shadow.fx    | VolumetricMap | 当将带有阴影的 `disk_fog_with_shadow_*.fx` 分配到 `DiskLight.pmx` 的 `FogMap` 标签页时，会添加 `VolumetricMap` 标签页，此文件包含了为 DiskLight 生成的体积雾创建阴影所需的参数。<br>DiskLight 的 `VolumetricMap` 标签页描述为「Volumetric fog Rendering for DiskLight」。<br>此 fx 会自动分配给模型或舞台等，用户通常无需手动分配。 |
    | disk_fog_shadow.fxsub | ――       | 被 disk_fog_shadow.fx 加载的 fx。 |
    | disk_lighting.fxsub   | ――       | 被 disk_lighting 用的 fx 加载的 fx。 |
    | disk_shadow.fx        | ShadowMap | 当将带有阴影的 `disk_lighting_with_shadow_*.fx` 分配到 `DiskLight.pmx` 的 `LightMap` 标签页时，会添加 `ShadowMap` 标签页，此文件包含了为 DiskLight 生成的阴影所需的参数。<br>DiskLight 的 `ShadowMap` 标签页描述为「Shadow Rendering for DiskLight」。<br>此 fx 会自动分配给模型或舞台等，用户通常无需手动分配。 |
    | disk_shadow.fxsub     | ――       | 被 disk_shadow.fx 加载的 fx |

-   Lighting\DiskLight\Default 文件夹

    用于设置到 `DiskLight.pmx` 的 `FogMap` 或 `LightMap` 的 fx 文件。
    
    | 文件名                             | 设置标签页 | 说明 |
    | :------------------------------------- | :-------: | :--- |
    | disk_fog.fx                            | FogMap    | 无阴影。 |
    | disk_fog_with_shadow_low.fx            | FogMap    | 有阴影·精度低。 |
    | disk_fog_with_shadow_medium.fx         | FogMap    | 有阴影·精度中。 |
    | disk_fog_with_shadow_high.fx           | FogMap    | 有阴影·精度高。 |
    | disk_fog_with_shadow_very_high.fx      | FogMap    | 有阴影·精度最高。 |
    | disk_lighting.fx                       | LightMap  | 无阴影。（默认） |
    | disk_lighting_with_shadow_low.fx       | LightMap  | 有阴影·精度低。 |
    | disk_lighting_with_shadow_medium.fx    | LightMap  | 有阴影·精度中。 |
    | disk_lighting_with_shadow_high.fx      | LightMap  | 有阴影·精度高。 |
    | disk_lighting_with_shadow_very_high.fx | LightMap  | 有阴影·精度最高。 |

-   Lighting\DiskLight\Default Ambient 文件夹

    用于无高光的 Disk Light。
    用于设置到 `DiskLight.pmx` 的 `FogMap` 或 `LightMap` 的 fx 文件。
    
    | 文件名                             | 设置标签页 | 说明 |
    | :------------------------------------- | :--------: | :--- |
    | disk_fog.fx                            | FogMap | 无阴影。 |
    | disk_fog_with_shadow_low.fx            | FogMap | 有阴影·精度低。 |
    | disk_fog_with_shadow_medium.fx         | FogMap | 有阴影·精度中。 |
    | disk_fog_with_shadow_high.fx           | FogMap | 有阴影·精度高。 |
    | disk_fog_with_shadow_very_high.fx      | FogMap | 有阴影·精度最高。 |
    | disk_lighting.fx                       | LightMap | 无阴影。 |
    | disk_lighting_with_shadow_low.fx       | LightMap | 有阴影·精度低。 |
    | disk_lighting_with_shadow_medium.fx    | LightMap | 有阴影·精度中。 |
    | disk_lighting_with_shadow_high.fx      | LightMap | 有阴影·精度高。 |
    | disk_lighting_with_shadow_very_high.fx | LightMap | 有阴影·精度最高。 |

### Disk Light 使用方法

1. 添加光源模型  

    将 `DiskLight.pmx` 添加到 MMD 中。  
    
    通过「光源位置」骨骼调整光源的位置，通过旋转调整方向。光源的方向也可以通过「光源方向」IK 骨骼进行调整。  
    
    ※ 「Direction」骨骼是不可操作的骨骼。

2. 分配光源用 fx 文件  

    有带高光和不带高光的 fx 文件。请根据用途选择。
    
	* 带高光的情况  
    将 `Lighting\DiskLight\Default` 文件夹中用于 `LightMap` 的 fx 文件，通过 `LightMap` 标签页分配给 `DiskLight.pmx`。  
    
	* 无高光的情况
    将 `Lighting\DiskLight\Default Ambient` 文件夹中用于 `LightMap` 的 fx 文件，通过 `LightMap` 标签页分配给 `DiskLight.pmx`。  

3. 分配雾效用 fx 文件（可选）  

    有带高光和不带高光的 fx 文件。请根据用途选择。
    
	* 带高光的情况  
    将 `Lighting\DiskLight\Default` 文件夹中用于 `FogMap` 的 fx 文件，通过 `FogMap` 标签页分配给 `DiskLight.pmx`。  
    
    * 无高光的情况
    将 `Lighting\DiskLight\Default Ambient` 文件夹中用于 `FogMap` 的 fx 文件，通过 `FogMap` 标签页分配给 `DiskLight.pmx`。  

4. 设置变形（表情）  

    根据需要设置 `DiskLight.pmx` 的变形（表情）。
    至少需要调整 R+、G+、B+，否则可能无法确认效果。
    
    ※ 如果不想显示 `DiskLight.pmx` 本身，可以在 `LightMap`、`FogMap` 以外的标签页中取消勾选 `DiskLight.pmx`。  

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
    | Range+ / Range- | 从「光源位置」开始的光照范围。 |
    | Width+ / Height+ | 光源的大小。但光源本身的大小不会改变，改变的是高光的大小。（示例图片地板上的白色圆圈就是它。在 `Default Ambient` 的 fx 中无法获得此效果。） |
    | Angle+ / Angle- | 像聚光灯一样增大或减小照射范围。 |
    | Intensity+ /Intensity- | 调整光源的强度。 |
    | MiePhase+ / MiePhase- | 调整米氏散射的相位。<br>如果不分配雾效用的 fx，则无效。 |
    | MieDensity+ / MieDensity+ | 调整米氏散射的密度。<br>如果不分配雾效用的 fx，则无效。 |
    | Blink | 调整光源的闪烁。0 为不闪烁，数值越大闪烁越快。 |
    | Hardness | 调整光照区域和非光照区域边界部分的模糊程度。数值越大，边界越清晰。<br>仅在 `LightMap` 标签页中设置了有阴影的 fx 时有效。 |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / pose : 初音ミクホームポジション by Rick </small>
