# 9. 光照

## 9-10. 管状区域光 (Tube Light)

管状区域光是一种管状的灯光。
※ 区域光的光源需要考虑光源的体积，但实时计算其阴影很困难，因此使用点光源阴影代替。

根据分配的fx文件，可以使用以下效果。

| 灯光 | 有阴影 | 无阴影 | 有高光 | 无高光 | GIF | LED | IBL | 雾 |
| :--- | :- | :- | :- | :- | :- | :- | :- | :- |
| TubeLight | ✔ | ✔ | ✔ | ✔ | ― | ― | ― | ― |

- 示例图片

    [![9_10_TubeLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_10_TubeLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_10_TubeLight_v152.png)

### Tube Light 文件列表

-   Lighting 文件夹

    | 文件名 | |
    | :------------- | :-- |
    | TubeLight.pmx | Tube Light IES 的模型兼控制器。 |

-   TubeLight 文件夹

    | 文件名 | 设置标签页 | 说明 |
    | :-------------------- | :--------: | :--- |
    | tube_lighting.fxsub | ―― | 从 tube_lighting～ 的fx中加载的fx。 |
    | tube_shadow.fx | ShadowMap | 当将有阴影的 `tube_lighting_*.fx` 分配到 `TubeLight.pmx` 的 `LightMap` 标签页时，会添加到 `ShadowMap` 标签页，其中包含用于生成 TubeLight 阴影的参数。<br>TubeLight 用的 `ShadowMap` 标签页描述为「Shadow Rendering for TubeLight」。<br>此fx会自动分配给模型或舞台等。 |
    | tube_shadow.fxsub | ―― | 从 tube_shadow.fx 加载的fx。 |

-   Default 文件夹

    | 文件名 | 设置标签页 | 说明 |
    | :------------------------------------ | :--------: | :--- |
    | tube_lighting.fx | LightMap | 无阴影。（默认） |
    | tube_lighting_with_shadow_low.fx | LightMap | 有阴影·精度低。 |
    | tube_lighting_with_shadow_medium.fx | LightMap | 有阴影·精度中。 |
    | tube_lighting_with_shadow_high.fx | LightMap | 有阴影·精度高。 |
    | tube_lighting_very_hight.fx | LightMap | 有阴影·精度最高。 |

### Tube Light 使用方法

1. 添加灯光模型

    将 `TubeLight.pmx` 添加到 MMD。
    
    通过「Position」骨骼调整灯光的位置，通过旋转调整方向。

2. 分配灯光用fx文件

    将 `Default` 文件夹中用于 `LightMap` 的fx文件分配给 `LightMap` 标签页中的 `TubeLight.pmx`。

3. 设置变形（表情）

    根据需要设置 `TubeLight.pmx` 的变形（表情）。
    至少需要调整 R+、G+、B+，否则可能无法确认效果。
    
    ※ 如果不想显示 `TubeLight.pmx` 本身，请在 `LightMap` 以外的标签页中取消勾选 `TubeLight.pmx`。

### Tube Light 控制器说明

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
    | Width+ | 调整 Tube Light 的长度。 |
    | Radius+ / Radius- | 调整 Tube Light 的半径。 |
    | Range+ / Range- | 调整从「Position」开始的光照范围。 |
    | Intensity+ / Intensity- | 调整灯光的强度。 |
    | AttenuationBulb+ / AttenuationBulb- | 调整光的衰减量。 |
    | Hardness | 调整光照区域与未光照区域边界部分的模糊程度。值越大，边界越清晰。<br>仅在将有阴影的fx设置到 `LightMap` 标签页时有效。 |
    | Blink | 调整灯光的闪烁。0为不闪烁，值越大闪烁越快。 |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / pose : 初音ミクホームポジション by Rick </small>
