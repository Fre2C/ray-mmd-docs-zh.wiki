# 9. 光照

## 9-6. 方形区域光 (Rectangle Light)

方形区域光 (Rectangle Light) 是一种从平面朝向一定范围进行照射的光照，用于模拟显示器、屏幕、手机等。

根据分配的fx文件，方形区域光可分为：普通平面光照、使用APMG或GIF文件显示动画的光照、以及显示屏幕截图的光照 (LED)。

| 光照类型 | 阴影<br>有 | 阴影<br>无 | 高光<br>有 | 高光<br>无 | GIF | LED | IBL | 雾 |
| :------------------- | :- | :- | :- | :- | :- | :- | :- | :- |
| RectangleLight / LED | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ― | ― |

-   示例图片

    | 方形区域光 | LED光照 (以屏幕内容为光源) | 以动画Gif为光源 |
    | :- | :- | :- |
    | [![9_6_RectangleLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_6_RectangleLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_6_RectangleLight_v152.png) | [![9_6_LEDLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_6_LEDLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_6_LEDLight_v152.png) | [![9_6_GifLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_6_GifLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_6_GifLight_v152.png) |
    
    ※ 点击图片可放大显示。

### 方形区域光文件列表

-   Lighting 文件夹
    准备了两种名称不同的pmx文件。（Morph内容相同）  
    名称不同是因为默认分配给 `LightMap` 标签的特效文件不同。  
    LED版本通过 `Extension` 文件夹中的 `DummyScreen` 分配了使用屏幕截图图像的fx。
    
    | 文件名 | |
    | :------------- | :-- |
    | RectangleLight.pmx | 方形区域光的模型兼控制器。 |
    | LED.pmx | 方形区域光的模型兼控制器。 |

-   Lighting/RectangleLight 文件夹

    | 文件名 | 设置标签页 | 说明 |
    | :------------------------ | :--------: | :--- |
    | rectangle_lighting.fxsub | ―― | 从 rectangle_lighting 用的fx加载的fx。 |
    | rectangle_shadow.fx | ShadowMap | 当将带有阴影的 `rectangle_lighting_with_shadow_*.fx` 分配给 `RectangleLight.pmx / LED.pmx` 的 `LightMap` 标签时，会添加到 `ShadowMap` 标签。其中记载了由RectangleLight生成阴影所需的参数。<br>RectangleLight专用的 `ShadowMap` 标签描述为“Shadow Rendering for RectangleLight”。<br>此fx会自动分配给模型或舞台等，用户通常无需手动分配。 |
    | rectangle_shadow.fxsub | ―― | 从 rectangle_shadow.fx 加载的fx。 |

-   Lighting/RectangleLight/Default 文件夹

    ※ 方形区域光没有专用的雾特效fx文件。
    
    | 文件名 | 设置标签页 | 说明 |
    | :------------------------------------------ | :--------: | :--- |
    | rectangle_lighting.fx | LightMap | 无阴影。（默认） |
    | rectangle_lighting_with_shadow_low.fx | LightMap | 有阴影·精度低。 |
    | rectangle_lighting_with_shadow_medium.fx | LightMap | 有阴影·精度中。 |
    | rectangle_lighting_with_shadow_high.fx | LightMap | 有阴影·精度高。 |
    | rectangle_lighting_with_shadow_very_high.fx | LightMap | 有阴影·精度最高。 |

-   Lighting/RectangleLight/Default Ambient 文件夹

    无高光的fx文件。
    
    | 文件名 | 设置标签页 | 说明 |
    | :------------------------------------------ | :--------: | :--- |
    | rectangle_lighting.fx | LightMap | 无阴影。 |
    | rectangle_lighting_with_shadow_low.fx | LightMap | 有阴影·精度低。 |
    | rectangle_lighting_with_shadow_medium.fx | LightMap | 有阴影·精度中。 |
    | rectangle_lighting_with_shadow_high.fx | LightMap | 有阴影·精度高。 |
    | rectangle_lighting_with_shadow_very_high.fx | LightMap | 有阴影·精度最高。 |

-   Lighting/RectangleLight/Default GIF 文件夹

    动画Gif专用的fx文件。  
    默认设置了 `texture\rance.gif`。
    
    | 文件名 | 设置标签页 | 说明 |
    | :------------------------------------------ | :--------: | :--- |
    | rectangle_lighting.fx | LightMap | 无阴影。 |
    | rectangle_lighting_with_shadow_low.fx | LightMap | 有阴影·精度低。 |
    | rectangle_lighting_with_shadow_medium.fx | LightMap | 有阴影·精度中。 |
    | rectangle_lighting_with_shadow_high.fx | LightMap | 有阴影·精度高。 |
    | rectangle_lighting_with_shadow_very_high.fx | LightMap | 有阴影·精度最高。 |

-   Lighting/RectangleLight/Default GIF/texture 文件夹

    | 文件名 | 设置标签页 | 说明 |
    | :------------------------------------------ | :--------: | :--- |
    | rance.gif | ―― | 动画Gif文件。 |

-   Lighting/RectangleLight/Default LED 文件夹

    读取 `LED.pmx` 时默认使用的fx文件。
    
    | 文件名 | 设置标签页 | 说明 |
    | :------------------------------------------ | :--------: | :--- |
    | rectangle_lighting.fx | LightMap | 无阴影。（默认） |
    | rectangle_lighting_with_shadow_low.fx | LightMap | 有阴影·精度低。 |
    | rectangle_lighting_with_shadow_medium.fx | LightMap | 有阴影·精度中。 |
    | rectangle_lighting_with_shadow_high.fx | LightMap | 有阴影·精度高。 |
    | rectangle_lighting_with_shadow_very_high.fx | LightMap | 有阴影·精度最高。 |

### 方形区域光使用方法

方形区域光 / LED光照 / 动画Gif光照 的使用方法如下所示。

-   方形区域光

    长方形的平面光照。
    
    1. 添加光照模型  
    将 `RectangleLight.pmx` 添加到MMD中。  
    通过“位置”骨骼、“位置2”骨骼调整光照的位置，通过旋转调整方向。  
    “位置”骨骼会影响“DirectionIK”骨骼的位置，但“位置2”骨骼不会影响。  
    “DirectionIK” IK骨骼是用于决定光照方向的IK骨骼。
    
    2. 分配光照用fx文件  
    有带高光和不带高光的fx文件。请根据用途选择。
    
    * 带高光的情况  
    将 `Lighting/RectangleLight/Default` 文件夹内的fx文件分配给 `LightMap` 标签的 `RectangleLight.pmx`。  
    
    * 不带高光的情况
    将 `Lighting/RectangleLight/Default Ambient` 文件夹内的fx文件分配给 `LightMap` 标签的 `RectangleLight.pmx`。  
    
    3. 设置变形（表情）  
    根据需要设置 `RectangleLight.pmx` 的变形（表情）。  
    至少需要调整R+、G+、B+才能确认效果。
    
    ※ 如果不想显示 `RectangleLight.pmx` 本身，请在 `LightMap` 以外的标签中取消勾选 `RectangleLight.pmx`。  

-   LED光照

    以MMD的屏幕截图或AVI为光源的光照。
    
    1. 添加虚拟屏幕  
    将 `Extension\DummyScreen\DummyScreen.x` 添加到MMD中。
    
    2. 添加光照模型  
    将 `LED.pmx` 添加到MMD中。  
    通过“位置”骨骼、“位置2”骨骼调整光照的位置，通过旋转调整方向。  
    “位置”骨骼会影响“DirectionIK”骨骼的位置，但“位置2”骨骼不会影响。  
    “DirectionIK” IK骨骼是用于决定光照方向的IK骨骼。
    
    3. 分配光照用fx文件  
    将 `Lighting/RectangleLight/Default LED` 文件夹内的fx文件分配给 `LightMap` 标签的 `LED.pmx`。  
    
    4. MMD的背景设置  
    在MMD的“背景”菜单中选择“屏幕截图ON”的模式1～模式3中的任意一个。  
    模式1、2是屏幕截图。模式3是AVI显示。  
    如果选择模式3，则需要“读取背景AVI文件”。  
    
    5. 分配main.fx
    在 `main` 标签中将 `main\main.fx` 分配给 `LED.pmx`。
    
    6. 设置变形（表情）  
    根据需要设置 `LED.pmx` 的变形（表情）。  
    至少需要调整R+、G+、B+才能确认效果。
    
    ※ 如果不想显示 `LED.pmx` 本身，请在 `LightMap` 以外的标签中取消勾选 `LED.pmx`。  

-   动画Gif光照

    以动画GIF或APNG文件为光源的光照。
    
    1. 添加光照模型  
    将 `RectangleLight.pmx` 添加到MMD中。  
    通过“位置”骨骼、“位置2”骨骼调整光照的位置，通过旋转调整方向。  
    “位置”骨骼会影响“DirectionIK”骨骼的位置，但“位置2”骨骼不会影响。  
    “DirectionIK” IK骨骼是用于决定光照方向的IK骨骼。
    
    2. 分配光照用fx文件  
    将 `Lighting/RectangleLight/Default GIF` 文件夹内的fx文件分配给 `LightMap` 标签的 `RectangleLight.pmx`。  
    
    3. 设置变形（表情）  
    根据需要设置 `RectangleLight.pmx` 的变形（表情）。  
    至少需要调整R+、G+、B+才能确认效果。
    
    ※ 如果不想显示 `RectangleLight.pmx` 本身，请在 `LightMap` 以外的标签中取消勾选 `RectangleLight.pmx`。  
    
    4. 光照的材质设置  
    光照本身并未显示动画Gif，因此需要创建分配给光照的材质。  
    使用的动画Gif是 `Lighting/RectangleLight/Default GIF/texture/rance.gif`，如果指定路径很麻烦，最好将其复制到与材质文件相同的文件夹中。
    
        1. 复制 `Materials\Emissive\material_lighting.fx` 并重命名。  
        
        2. 在EMISSIVE设置中重写以下部分。  
        
            ```HLSL
                #define EMISSIVE_MAP_FROM 2
                #define EMISSIVE_MAP_FILE "rance.gif"
            ```
        
        3. 将创建的材质分配给 `Material` 标签的 `RectangleLight.pmx`。
    
    5. 分配main.fx
    在`main`标签页中，将`main\main.fx`分配给`RectangleLight.pmx`。
    
    6. 设置变形（表情）  
    根据需要设置`RectangleLight.pmx`的变形（表情）。  
    至少需要调整R+、G+、B+，否则可能无法确认效果。
    
    ※ 如果不想显示`RectangleLight.pmx`本身，请在`LightMap`以外的标签页中取消勾选`RectangleLight.pmx`。  

### 矩形光控制器说明  

-   表情操作面板 左上

    | 显示名称 | 功能 |
    | :- | :- |
    | R+ | 调整灯光亮度（红色）。 |

-   表情操作面板 右上

    | 显示名称 | 功能 |
    | :- | :- |
    | G+ | 调整灯光亮度（绿色）。 |

-   表情操作面板 左下

    | 显示名称 | 功能 |
    | :- | :- |
    | B+ | 调整灯光亮度（蓝色）。 |

-   表情操作面板 右下

    | 显示名称 | 功能 |
    | :- | :- |
    | Width+ / Height+ | 光源的大小。 |
    | Range+ / Range- | 从“光源位置”开始的光传播范围。 |
    | Intensity+ /Intensity- | 调整灯光强度。 |
    | AttenuationBulb+ / AttenuationBulb- | 调整光的衰减量。 |
    | Blink | 调整灯光闪烁。0为不闪烁，数值越大闪烁越快。 |
    | Hardness | 调整光照到和未照到部分的边界模糊程度。数值越大边界越清晰。<br>在`LightMap`标签页设置了带阴影的fx时有效。 |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / pose : 初音ミクホームポジション by Rick </small>
