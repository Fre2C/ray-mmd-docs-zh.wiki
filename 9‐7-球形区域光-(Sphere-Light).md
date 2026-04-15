# 9. 光照

## 9-7. 球形区域光 (Sphere Light)

球形区域光是一种像点光源一样向全方向照射的球形光源。与点光源不同，它本身具有大小。

根据所分配的fx文件，可以使用以下效果。

| 光源 | 阴影<br>有 | 阴影<br>无 | 高光<br>有 | 高光<br>无 | GIF | LED | IBL | 雾 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SphereLight | ✔ | ✔ | ✔ | ✔ | ― | ― | ✔ | ✔ |

-   示例图片

    | 默认 | 默认IBL | 修改后的默认IBL |
    | :--- | :--- | :--- |
    | [![9_7_SphereLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_7_SphereLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_7_SphereLight_v152.png) | [![9_7_SphereLight_IBL_0_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_7_SphereLight_IBL_0_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_7_SphereLight_IBL_0_v152.png) | [![9_7_SphereLight_IBL_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_7_SphereLight_IBL_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_7_SphereLight_IBL_v152.png) |
    |  | 使用单个光源可以将地板和墙壁照亮成不同的颜色。<br>应用实例有天文馆、迪斯科灯光、光照探头等。 | 使用Ray-MMD附带的工具转换的文件。<br>也可以在墙壁上投影图像。 |

### 球形区域光文件列表

-   Lighting 文件夹

    | 文件名 | |
    | :--- | :--- |
    | SphereLight.pmx | 球形区域光的模型兼控制器 |

-   Lighting/SphereLight 文件夹

    这些文件通常不需要用户操作。
    
    | 文件名 | 设置标签页 | 说明 |
    | :--- | :---: | :--- |
    | sphere_fog.fxsub | ―― | 被sphere_fog用的fx文件读取的fx文件。 |
    | sphere_fog_shadow.fx | VolumetricMap | 当将带有阴影的`sphere_fog_with_shadow_*.fx`分配给`SphereLight.pmx`的`FogMap`标签页时，为追加的`VolumetricMap`标签页准备的文件，其中记载了由SphereLight生成的体积雾阴影的参数。<br>SphereLight用的`VolumetricMap`标签页的描述是“Volumetric fog Rendering for SphereLight”。<br>此fx会自动分配给模型或舞台等。|
    | sphere_fog_shadow.fxsub | ―― | 被sphere_fog_shadow.fx读取的fx文件。 |
    | sphere_lighting.fxsub | ―― | 被sphere_lighting用的fx文件读取的fx文件。 |
    | sphere_shadow.fx | ShadowMap | 当将带有阴影的`sphere_lighting_with_shadow_*.fx`分配给`SphereLight.pmx`的`LightMap`标签页时，为追加的`ShadowMap`标签页准备的文件，其中记载了由SphereLight生成的阴影的参数。<br>SphereLight用的`ShadowMap`标签页的描述是“Shadow Rendering for SphereLight”。<br>此fx会自动分配给模型或舞台等。 |
    | sphere_shadow.fxsub | ―― | 被sphere_shadow.fx读取的fx文件。 |

-   Lighting/SphereLight/Default 文件夹

    用于带高光的球形区域光。
	设置在`SphereLight.pmx`的`FogMap`或`LightMap`的fx文件。
    
    | 文件名 | 设置标签页 | 说明 |
    | :--- | :---: | :--- |
    | sphere_fog.fx | FogMap | 无阴影。 |
    | sphere_fog_with_shadow_low.fx | FogMap | 有阴影・精度低。 |
    | sphere_fog_with_shadow_medium.fx | FogMap | 有阴影・精度中。 |
    | sphere_fog_with_shadow_high.fx | FogMap | 有阴影・精度高。 |
    | sphere_fog_with_shadow_very_high.fx | FogMap | 有阴影・精度最高。 |
    | sphere_lighting.fx | LightMap | 无阴影。（默认） |
    | sphere_lighting_with_shadow_low.fx | LightMap | 有阴影・精度低。 |
    | sphere_lighting_with_shadow_medium.fx | LightMap | 有阴影・精度中。 |
    | sphere_lighting_with_shadow_high.fx | LightMap | 有阴影・精度高。 |
    | sphere_lighting_with_shadow_very_high.fx | LightMap | 有阴影・精度最高。 |

-   Lighting/SphereLight/Default Ambient 文件夹

    用于无高光的球形区域光。
	设置在`SphereLight.pmx`的`FogMap`或`LightMap`的fx文件。
    
    | 文件名 | 设置标签页 | 说明 |
    | :--- | :---: | :--- |
    | sphere_fog.fx | FogMap | 无阴影。 |
    | sphere_fog_with_shadow_low.fx | FogMap | 有阴影・精度低。 |
    | sphere_fog_with_shadow_medium.fx | FogMap | 有阴影・精度中。 |
    | sphere_fog_with_shadow_high.fx | FogMap | 有阴影・精度高。 |
    | sphere_fog_with_shadow_very_high.fx | FogMap | 有阴影・精度最高。 |
    | sphere_lighting.fx | LightMap | 无阴影。 |
    | sphere_lighting_with_shadow_low.fx | LightMap | 有阴影・精度低。 |
    | sphere_lighting_with_shadow_medium.fx | LightMap | 有阴影・精度中。 |
    | sphere_lighting_with_shadow_high.fx | LightMap | 有阴影・精度高。 |
    | sphere_lighting_with_shadow_very_high.fx | LightMap | 有阴影・精度最高。 |

-   Lighting/SphereLight/Default IBL 文件夹

    使用IBL纹理投射基于图像的光线的光源。
	设置在`SphereLight.pmx`的`FogMap`或`LightMap`的fx文件。
    
    使用创建天空盒的工具制作`skydiff_hdr.dds`和`skyspec_hdr.dds`，即可自定义光源的图像。
    
    | 文件名 | 设置标签页 | 说明 |
    | :--- | :---: | :--- |
    | sphere_fog.fx | FogMap | 无阴影。 |
    | sphere_fog_with_shadow_low.fx | FogMap | 有阴影・精度低。 |
    | sphere_fog_with_shadow_medium.fx | FogMap | 有阴影・精度中。 |
    | sphere_fog_with_shadow_high.fx | FogMap | 有阴影・精度高。 |
    | sphere_fog_with_shadow_very_high.fx | FogMap | 有阴影・精度最高。 |
    | sphere_lighting.fx | LightMap | 无阴影。 |
    | sphere_lighting_with_shadow_low.fx | LightMap | 有阴影・精度低。 |
    | sphere_lighting_with_shadow_medium.fx | LightMap | 有阴影・精度中。 |
    | sphere_lighting_with_shadow_high.fx | LightMap | 有阴影・精度高。 |
    | sphere_lighting_with_shadow_very_high.fx | LightMap | 有阴影・精度最高。 |

-   Lighting/SphereLight/Default IBL\texture 文件夹

    | 文件名 | 设置标签页 | 说明 |
    | :--- | :---: | :--- |
    | skydiff_hdr.dds | ―― | 在Default IBL文件夹的sphere_lighting～.fx中使用。 |
    | skyspec_hdr.dds | ―― | 在Default IBL文件夹的sphere_lighting～.fx中使用。 |

### 球形区域光使用方法

1. 添加光源模型

    将`SphereLight.pmx`添加到MMD中。
    
    使用「Position」骨骼调整光源位置。旋转没有意义。

2. 分配光源用fx文件

    有带高光、不带高光、IBL的fx文件。请根据用途选择。
    
    将`Default`、`Default Ambient`、`Default IBL`文件夹中任一的 `LightMap` 用fx文件分配给`SphereLight.pmx`的 `LightMap` 标签页。

3. 分配雾用fx文件（可选）

    有带高光、不带高光、IBL的fx文件。请根据用途选择。
    
    将`Default`、`Default Ambient`、`Default IBL`文件夹中任一的 `FogMap` 用fx文件分配给`SphereLight.pmx`的 `FogMap` 标签页。

4. 设置变形（表情）

    根据需要设置`SphereLight.pmx`的变形（表情）。<br>至少需要调整R+、G+、B+，否则可能无法确认效果。
    
    ※ 如果不想显示`SphereLight.pmx`本身，可以在`LightMap`、`FogMap`以外的标签页中取消勾选`SphereLight.pmx`。

### 球形区域光控制器说明

-   表情操作面板 左上

    | 显示名称 | 功能 |
    | :--- | :--- |
    | R+ | 调整光源的亮度（红色）。 |

-   表情操作面板 右上

    | 显示名称 | 功能 |
    | :--- | :--- |
    | G+ | 调整光源的亮度（绿色）。 |

-   表情操作面板 左下

    | 显示名称 | 功能 |
    | :--- | :--- |
    | B+ | 调整光源的亮度（蓝色）。 |

-   表情操作面板 右下

    | 显示名称 | 功能 |
    | :--- | :--- |
    | Size+ | 更改球形区域光的大小。 |
    | Range+ / Range- | 调整从「光源位置」开始的光的到达范围。 |
    | Intensity+ /Intensity- | 调整光源的强度。 |
    | AttenuationBulb+ / AttenuationBulb- | 调整光的衰减量。 |
    | MiePhase+ / MiePhase- | 调整米氏散射的相位。<br>如果未分配雾用fx，则无效。 |
    | MieDensity+ / MieDensity+ | 调整米氏散射的密度。<br>如果未分配雾用fx，则无效。 |
    | Blink | 调整光源的闪烁。0为不闪烁，数值越大闪烁越快。 |
    | Hardness | 调整光照区域和非光照区域边界部分的模糊程度。数值越大，边界越清晰。<br>当在`LightMap`标签页中设置了带阴影的fx时有效。 |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / pose : 初音ミクホームポジション by Rick / 廃レンガ倉庫ステージ by オータムフォックス</small>
