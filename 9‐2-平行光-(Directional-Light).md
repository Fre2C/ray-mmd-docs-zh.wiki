# 9. 光照

## 9-2. 平行光 (Directional Light)

平行光是来自无限远的照明，可用作太阳光。  
这种光照产生的影子都是平行的，因此场景中光源的位置（坐标）不会影响照明效果。也就是说，无论放在哪里结果都是一样的，只有旋转决定的方向会产生影响。（也不会有因距离导致的光源衰减。）

根据分配的fx文件，可以使用以下效果：

| 光源           | 有阴影 | 无阴影 | 有高光 | 无高光 | GIF | LED | IBL | 雾 |
| :------------------- | :- | :- | :- | :- | :- | :- | :- | :- |
| DirectionalLight      | ✔ | ✔ | ✔ | ✔ | ― | ― | ― | ― |

- 示例图片

    [![9_2_DirectionalLight_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_2_DirectionalLight_v152.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/9_2_DirectionalLight_v152.png)
    将「光源位置」骨骼的x轴旋转135度，使光线从后上方照射的状态。  
    
    ※ MMD的光源通过ray_controller的SunLight-关闭。

平行光需要计算整个场景的阴影，因此计算成本是所有光源中最高的。（MMD自带的照明同样作为平行光处理。）
与MMD标准光源相比，其优点是可以通过骨骼旋转和IK来决定方向。

### 平行光文件列表

-   Lighting 文件夹

    | 文件名           | 说明                                       |
    | :------------------- | :----------------------------------------- |
    | DirectionalLight.pmx | 平行光的模型兼控制器。 |

-   Lighting\DirectionalLight 文件夹

    这些文件通常不需要用户操作。  
     
    | 文件名                 | 设置标签页 | 说明                              |
    | :------------------------- | :--------: | :-------------------------------- |
    | directional_lighting.fxsub | ――       | Default文件夹内fx的通用处理。   |
    | PSSM.fxsub                 | ――       | 同文件夹PSSM1～4.fx的通用处理。 |
    | PSSM1～4.fx                | PSSM1～4   | 平行光的阴影设置。<br>（分配`_with_shadow`的fx时会自动分配） |

-   Lighting\DirectionalLight\Default 文件夹

    根据光照用途（有无阴影、有无高光）在`LightMap`标签中选择设置的fx。
    
    | 文件名                                  | 设置标签页 | 说明 |
    | :------------------------------------------ | :--------: | :--- |
    | directional_lighting.fx                     | LightMap   | 无阴影：添加DirectionalLight.pmx时默认在「LightMap」标签设置。 |
    | directional_lighting_with_shadow.fx         | LightMap   | 有阴影。
    | directional_lighting_ambient.fx             | LightMap   | 无阴影：`_ambient`不叠加高光。
    | directional_lighting_ambient_with_shadow.fx | LightMap   | 有阴影。

-   用于光照的fx文件内容

    LIGHT_PARAMS_TYPE 1 为环境光，SHADOW_MAP_FROM 1 为有阴影。
    
    |  | directional_lighting.fx | directional_lighting_with_shadow.fx | directional_lighting_ambient.fx | directional_lighting_ambient_with_shadow.fx |
    | :- | :- | :- | :- | :- |
    | \#define LIGHT_PARAMS_TYPE | 0 | 0 | 1 | 1 |
    | static const float3 lightBlink | 0.0 | ← | ← | ← |
    | static const float3 lightColor | 1.0 | ← | ← | ← |
    | static const float2 lightIntensityLimits | float2(1.0, 10.0) | ← | ← | ← |
    | \#define SHADOW_MAP_FROM | 0 | 1 | 0 | 1 |
    | static const float2 shadowHardness | float2(0.15, 0.5) | ← | ← | ← |
    | static const float sampleRadius | 2 | ← | ← | ← |
    | static const float sampleKernel[5] | {0.1784, 0.210431, 0.222338, 0.210431, 0.1784} | ← | ← | ← |

### 平行光使用方法

1. 添加光源模型  

    将`DirectionalLight.pmx`添加到MMD。  
    通过「光源位置」骨骼调整光源位置，通过旋转调整方向。光源方向也可以通过「光源方向」IK骨骼调整。  
    无论哪种情况，「光源位置」都只是决定方向的原点，移动到任何位置都不会影响光源方向。
    ※ 「Direction」骨骼是不可操作的骨骼。

2. 分配fx文件

    将`Lighting\DirectionalLight\Default`文件夹内的`fx`通过`LightMap`标签分配给`DirectionalLight.pmx`。  
    添加`DirectionalLight.pmx`时，默认已分配`directional_lighting.fx`。

3. 设置变形（表情）

    根据需要设置`DirectionalLight.pmx`的变形（表情）。  
    至少需要调整R+、G+、B+才能看到效果。
    ※ 如果不想显示`DirectionalLight.pmx`本身，可以在`LightMap`以外的标签中取消勾选`DirectionalLight.pmx`。  

### 平行光控制器说明

-   表情操作面板 左上

    | 显示名称 | 功能 |
    | :- | :- |
    | R+ | 调整光源亮度（红色）。 |

-   表情操作面板 右上

    | 显示名称 | 功能 |
    | :- | :- |
    | G+ | 调整光源亮度（绿色）。 |

-   表情操作面板 左下

    | 显示名称 | 功能 |
    | :- | :- |
    | B+ | 调整光源亮度（蓝色）。 |

-   表情操作面板 右下

    | 显示名称 | 功能 |
    | :- | :- |
    | Range+ / Range- | （原本是增减光照范围，在平行光中无作用。） |
    | Intensity+ / Intensity- | 调整光源强度。 |
    | Blink | 调整光源闪烁。0为无闪烁，数值越大闪烁越快。 |
    |Hardness | 本应是如下功能，但因初始无模糊效果而无法确认。<br>（调整光照区域与未光照区域边界的模糊程度。数值越大边界越清晰。<br>在`LightMap`标签设置了有阴影的fx时有效。） |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / pose : 初音ミクホームポジション by Rick </small>
