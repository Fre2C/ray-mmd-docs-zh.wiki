# 7. 天空盒

## 7-2. Helipad GoldenHour

基于图像的示例类天空盒。
基于图像的天空盒也可以自行制作。（详情请参阅「[15-1 工具 (Tools)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/15%E2%80%901-%E5%B7%A5%E5%85%B7-(Tools))」。）

| 前面 | 背面 |
| :- | :- |
| ![7_1_HelipadGoldenHour_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_HelipadGoldenHour_1.png) | ![7_1_HelipadGoldenHour_1_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_HelipadGoldenHour_1_2.png) |

顺便一提，从这个 Skybox 可以看到万豪酒店的 Logo，但图像是左右反转的。这是因为 OpenGL 和 DirectX 的坐标系不同，而且很多 HDRI 都是遵循 OpenGL 标准的。

使用这种图像时，可以在支持 HDRI 的图片编辑软件中将左右反转后重新制作 Skybox，或者通过将 `ray.conf` 中的 `IBL_QUALITY` 设为 `2` 来解决。

### Helipad GoldenHour 文件夹 文件列表

「Main」标签页用于显示，「EnvLightMap」标签页用于环境光照。带有「with rotation」的文件可以在 Skybox 的变形（表情）中进行旋转。

| 文件名                         | 设置标签页  | 说明 |
| :--------------------------------- | :---------: | :- |
| Sky with box blur with rotation.fx | Main        | Sky with box blur 的旋转适配版 |
| Sky with box blur.fx               | Main        | 显示为带有模糊效果的 Skybox |
| Sky with box with rotation.fx      | Main        | Sky with box 的旋转适配版 |
| Sky with box.fx                    | Main        | 放入 pmx 时默认设置的文件 |
| Sky with box.pmx                   | ――        | Skybox 的模型兼控制器 |
| Sky with dome with rotation.fx     | Main        | Sky with dome 的旋转适配版 |
| Sky with dome.fx                   | Main        | 显示为半球状的圆顶 |
| Sky with lighting fast.fx          | EnvLightMap | 从 Sky with lighting.fx 中省略了部分控制器处理 <br>控制器适配仅限 EnvDiffLight、EnvSpecLight、EnvSSSLight |
| Sky with lighting with rotation.fx | EnvLightMap | 当使用带有「with rotation」的「Main」标签用文件时，请将其分配到此「EnvLightMap」。 |
| Sky with lighting.fx               | EnvLightMap | 标准的光照用文件 |

- 分配 Main 用 fx 时的显示示例

| Sky with box.fx | Sky with dome.fx | Sky with box blur.fx |
| :- | :- | :- |
| [![7_1_HelipadGoldenHour_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_HelipadGoldenHour_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_HelipadGoldenHour_1.png) | [![7_1_HelipadGoldenHour_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_HelipadGoldenHour_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_HelipadGoldenHour_2.png) | [![7_1_HelipadGoldenHour_3](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_HelipadGoldenHour_3.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_HelipadGoldenHour_3.png) |

※ 视野角90°

-   Main与EnvLightMap对应表

    | Main                               | EnvLightMap                                   |
    | :--------------------------------- |:-------------------------------------------- |
    | Sky with box.fx                    | Sky with lighting.fx / Sky with lighting fast |
    | Sky with box with rotation.fx      | Sky with lighting with rotation.fx            |
    | Sky with dome.fx                   | Sky with lighting.fx / Sky with lighting fast |
    | Sky with dome with rotation.fx     | Sky with lighting with rotation.fx            |
    | Sky with box blur.fx               | Sky with lighting.fx / Sky with lighting fast |
    | Sky with box blur with rotation.fx | Sky with lighting with rotation.fx            |

### 用法

1. 将`Sky with box.pmx`添加到MMD中。
「Main」标签页分配`Sky with box.fx`，「MaterialMap」分配`Materials\material_skybox.fx`。
2. 置于MMD的「模型绘制顺序」最上方。  这是所有Skybox的通用操作。
3. 根据上述表格，将用于「EnvLightMap」的fx分配给「EnvLightMap」。  例如，`Sky with lighting.fx`。 
4. 如有需要，将用于「Main」的fx（如blur或dome等）分配给「Main」标签页。

### 控制器说明

#### 表情操作面板 左上

天空盒在显示上的平衡（调色），不影响环境光的照明。  
※ 图片均为关闭主光源、仅保留环境光的状态。  

-   **BalanceR+ / BalanceG+ / BalanceB+**  

    RGB加法。
	
    | default | BalanceR+ | BalanceG+ | BalanceB+ |
    | :- | :- | :- | :- |
    | [![7_1_Balance_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Balance_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Balance_0.png) | [![7_1_BalanceR_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceR_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceR_1.png) | [![7_1_BalanceG_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceG_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceG_1.png) | [![7_1_BalanceB_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceB_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceB_1.png) |

-   **BalanceR- / BalanceG- / BalanceB-**  

    RGB 减法。
    
    | default | BalanceR- | BalanceG- | BalanceB- |
    | :- | :- | :- | :- |
    | [![7_1_Balance_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Balance_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Balance_0.png) | [![7_1_BalanceR_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceR_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceR_2.png) | [![7_1_BalanceG_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceG_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceG_2.png) | [![7_1_BalanceB_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceB_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceB_2.png) |

-   **BalanceGray+**  

    灰度化（降低饱和度）。
    
    | default | BalanceGray+ |
    | :- | :- |
    | [![7_1_Balance_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Balance_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Balance_0.png) | [![7_1_BalanceGray_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceGray_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_BalanceGray_1.png) |

#### 表情操作面板 右上

环境光的强弱与旋转

-   **EnvDiffLight+ / EnvDiffLight-**  

    影响漫反射的光强度。
    
    | 材质 | EnvDiffLight+ | EnvDiffLight ±0 | EnvDiffLight- |
    | :- | :- | :- | :- |
    | **无SSS** | [![7_1_EnvDiffLight_woSSS_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvDiffLight_woSSS_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvDiffLight_woSSS_1.png) | [![7_1_EnvDiffLight_woSSS_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvDiffLight_woSSS_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvDiffLight_woSSS_0.png) | [![7_1_EnvDiffLight_woSSS_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvDiffLight_woSSS_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvDiffLight_woSSS_2.png) |
    | **有SSS** | [![7_1_EnvDiffLight_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvDiffLight_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvDiffLight_1.png) | [![7_1_Balance_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Balance_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Balance_0.png) | [![7_1_EnvDiffLight_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvDiffLight_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvDiffLight_2.png) |

-   **EnvSpecLight+ / EnvSpecLight-**  

    影响镜面反射的光强度。
    
    | EnvSpecLight+ | EnvSpecLight ±0 | EnvSpecLight- |
    | :- | :- | :- |
    | [![7_1_EnvSpecLight_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvSpecLight_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvSpecLight_1.png) | [![7_1_Balance_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Balance_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Balance_0.png) | [![7_1_EnvSpecLight_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvSpecLight_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvSpecLight_2.png) |

-   **EnvSSSLight+ / EnvSSSLight-**  

    光照强度对 SSS 的影响（仅在 SSS 材质中有效）。
    
    | EnvSSSLight+ | EnvSSSLight ±0 | EnvSSSLight- |
    | :- | :- | :- |
    | [![7_1_EnvSSSLight_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvSSSLight_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvSSSLight_1.png) | [![7_1_Balance_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Balance_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Balance_0.png) | [![7_1_EnvSSSLight_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvSSSLight_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvSSSLight_2.png) |

-   **EnvRotateX / EnvRotateY / EnvRotateZ**  
  
    旋转天空盒（若未分配带有 rotation 的 fx 则无法工作）。
    
    | EnvRotateX | EnvRotateY | EnvRotateZ |
    | :- | :- | :- |
    | [![7_1_EnvRotateX_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvRotateX_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvRotateX_1.png) | [![7_1_EnvRotateY_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvRotateY_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvRotateY_1.png) | [![7_1_EnvRotateZ_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvRotateZ_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_EnvRotateZ_1.png) |
    
    ※ 注意：不仅是显示效果，环境光的方向也发生了变化。

#### 表情操作面板 左下

漫反射（Diffuse）的颜色调整。

-   **DiffuseR+ / DiffuseG+ / DiffuseB+**  
  
    RGB 加法。
    
    | default | DiffuseR+ | DiffuseG+ | DiffuseB+ |
    | :- | :- | :- | :- |
    | [![7_1_Diffuse_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Diffuse_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Diffuse_0.png) | [![7_1_DiffuseR_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseR_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseR_1.png) | [![7_1_DiffuseG_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseG_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseG_1.png) | [![7_1_DiffuseB_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseB_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseB_1.png) |

-   **DiffuseR- / DiffuseG- / DiffuseB-**  
   
    RGB 减算。
    
    | default | DiffuseR- | DiffuseG- | DiffuseB- |
    | :- | :- | :- | :- |
    | [![7_1_Diffuse_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Diffuse_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Diffuse_0.png) | [![7_1_DiffuseR_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseR_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseR_2.png) | [![7_1_DiffuseG_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseG_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseG_2.png) | [![7_1_DiffuseB_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseB_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseB_2.png) |

-   **DiffuseGray+**
   
    灰度化（降低饱和度）。
    
    | default | DiffuseGray+ |
    | :- | :- |
    | [![7_1_Diffuse_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Diffuse_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Diffuse_0.png) | [![7_1_DiffuseGray_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseGray_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_DiffuseGray_1.png) |

#### 表情操作面板 右下

镜面反射（Specular）的色调调整  
※ 图片是通过降低EnvDiffLight，仅显示Specular的。

-   **SpecularR+ / SpecularG+ / SpecularB+**  
   
    RGB加法。
    
    | default | SpecularR+ | SpecularG+ | SpecularB+ |
    | :- | :- | :- | :- |
    | [![7_1_Specular_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Specular_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Specular_0.png) | [![7_1_SpecularR_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularR_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularR_1.png) | [![7_1_SpecularG_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularG_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularG_1.png) | [![7_1_SpecularB_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularB_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularB_1.png) |

-   **SpecularR- / SpecularG- / SpecularB-**  
   
    RGB 减算。
    
    | default | SpecularR- | SpecularG- | SpecularB- |
    | :- | :- | :- | :- |
    | [![7_1_Specular_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Specular_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Specular_0.png) | [![7_1_SpecularR_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularR_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularR_2.png) | [![7_1_SpecularG_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularG_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularG_2.png) | [![7_1_SpecularB_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularB_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularB_2.png) |

-   **SpecularGray+**  
   
    灰度化（降低饱和度）。
    
    | default | DiffuseGray+ |
    | :- | :- |
    | [![7_1_Specular_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Specular_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_Specular_0.png) | [![7_1_SpecularGray_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularGray_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_1_SpecularGray_1.png) |

-----

<small>  Model : Hatsune Miku V4X Model by Digitrevx  </small>