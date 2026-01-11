# 8. 材质

## 8-1. 材质概述

材质（Material）是决定模型外观的设置。在MMD模型中被称为“材質”的设置，在 ray-mmd 中则与传统 MMD 模型的设置不同，需要进行 PBR（Physically Based Rendering - 基于物理的渲染）材质设置。

因此，如果在 MMD 模型上设置 ray-mmd 的默认材质（`material_2.0.fx`），大多数情况下会感觉偏白，与 MMD 标准的渲染结果会有差异。这是因为 ray-mmd 并非针对 MMD 的材质设置进行渲染，而是针对 PBR 材质设置进行渲染的。

PBR材质设置，特别是Albedo（反照率）所引用的纹理贴图的颜色设置方法与传统方法有很大不同，就亮度而言，非金属的情况通常在sRGB的30～240范围内，不会使用完全的白（255）或黑（0）。

ray-mmd的材质在参考模型材质设置的一部分的同时，对于不足的参数，采用在材质设置的fx文件中进行补充的形式。

通过复制默认材质的 `material_2.0.fx` 并进行编辑，可以创建自定义的材质文件。

关于PBR材质的详细信息，请参考以下资料。

* 参考资料
  * [物理ベースレンダリング -基礎編-](http://tech.cygames.co.jp/archives/2339/)  
  * [『THE COMPREHENSIVE PBR GUIDE Volume 1: The Theory of PBR by Allegorithmic』 私家訳版](https://www.slideshare.net/nyaakobayashi/pbr-guide-vol1jp)  
  * [『THE COMPREHENSIVE PBR GUIDE – Vol. 2: Practical guidelines for creating PBR textures 』 私家訳版](https://www.slideshare.net/nyaakobayashi/70100srgb180255)  
  * [Remember Me の物理ベースレンダリング (GDC Europe 2013)の説明](http://d.hatena.ne.jp/hanecci/20130913/p1) 的后半部分

* MMD模型的材质与ray-mmd材质的比较  
    如下表所示，MMD模型的材质与ray-mmd材质有许多不同之处。

    * MMD模型(PMX)的材质（Material）设置  

        | 设定             | 作用 |
        | :--------------- |:---- |
        | 扩散色           | 模型的颜色                                                                           |
        | 不透明度         | 透明程度                                                                             |
        | 反射色           | 高光（Specular）的颜色                                                       |
        | 反射强度         | 高光的强度                                                                     |
        | 环境色           | 无方向性的均匀环境光的颜色。加算到扩散色上                                     |
        | 纹理贴图         | 扩散色＋环境色的结果上乘算的图像文件                                         |
        | Spa贴图         | 根据模型的法线进行加算或乘算的图像文件<br>模拟光线的映射等                           |
        | Toon贴图         | 对被光照亮的部分和阴影部分的颜色进行乘算的图像文件                           |

    * ray-mmd的材质设置  
        通过各种贴图决定材质的外观。所有设置都可以指定贴图（图像数据）。也可以指定数值。  

        | 设置                               | 作用 |
        | :--------------------------------- |:---- |
        | ALBEDO(反照率)                     | 模型的颜色 |
        | Alpha(透明度)                      | 透明程度
        | Normal（法线）                     | 通过法线贴图可以表现出模型形状以外的凹凸
        | Smoothness(平滑度)                 | 材质本身的平滑度
        | Metalness(金属度)                  | 指定是金属还是非金属
        | Specular(高光)                     | 高光的强度
        | Occlusion(遮蔽)                    | 用于表现环境光遮蔽
        | Parallax(视差)                     | 视差贴图。与法线贴图、高度贴图并用，通过错位绘制的像素，表现出更强的立体感。不是置换贴图。  
        | Emissive(自发光)                   | 发光表现。不是光源本身，只是看起来像在发光

        作为追加设置，可以通过 `Shading Model ID` 选择着色方法。

## 材质文件的使用方法

  在「MaterialMap」标签页中将材质文件（ `material_2.0.fx` 等）分配给材质，以此来设置质感。  
  ※ 在设置材质之前，正如「4_1_快速入门」中所述，需要在模型的「Main」标签页分配 `main.fx`，所有模型都必须在「Main」标签页分配 `main.fx`。  

  1. 在模型的「Main」标签页分配 `main.fx`。  
  2. 选择「MaterialMap」标签页，选择模型并右键点击选择「展开子集」。  
  3. 将想要的材质文件拖放，或者通过双击显示的文件对话框进行选择并设置。  
    * 提示：  
    此时，如果在「MaterialMap」标签页中取消材质的勾选，MMD中的显示会消失，这样可能更容易找到想要的材质。  
  4. 点击「OK」按钮结束分配。

## 材质（Materials）文件夹列表  

  ray-mmd中有许多预设（或者说是示例）材质。这里我们按文件夹查看有哪些材质文件。

### 根文件夹

  有默认的材质文件和readme。

  | 文件名                | 说明             |
  | :------------------------ | :--------------- |
  | material_2.0.fx           | 默认的材质设置文件。<br>当添加了ray.x时，添加模型会自动分配到「MaterialMap」标签页。  
  | material_common_2.0.fxsub | 材质的程序代码。<br>从各材质设置文件中读取并执行。  
  | material_skybox.fx        | Skybox用的材质设置文件。  
  | `README.md`               | 记录了材质各参数的文件。（英语）<br>日语意译版请参考 `8_2_材质参数`。<br><small>(中文版译者注：可以直接看`README_chs.md`，但是本文档更详细)</small>
  | `README_chs.md`           | 记录了材质各参数的文件。（中文）  

* 分配了 `material_2.0.fx` 的着色球

    [![8_1_material_def](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_material_def.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_material_def.png)

### _MaterialMap 文件夹

  预设材质中使用的各种贴图。

### ClearCoat 文件夹

  模拟具有透明层的材质，无论金属还是非金属材质。例如，汽车车身等。  
  使用了着色模型ID Clear Coat(=6)的示例材质。  

  | material_albedo.fx | material_black.fx |
  | :-----------------: | :---------------: |
  | [![8_1_ClearCoat_albedo](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_ClearCoat_albedo.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_ClearCoat_albedo.png) | [![8_1_ClearCoat_black](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_ClearCoat_black.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_ClearCoat_black.png) |

  | material_metal_clearcoat.fx | material_white.fx |
  | :-----------------: | :---------------: |
  | [![8_1_ClearCoat_metal](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_ClearCoat_metal.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_ClearCoat_metal.png) | [![8_1_ClearCoat_white](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_ClearCoat_white.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_ClearCoat_white.png) |

### Cloth文件夹

  模拟布料的材质。再现了微表面造成的表面细微凹凸带来的粗糙感。详细请参考[论文](http://blog.selfshadow.com/publications/s2017-shading-course/imageworks/s2017_pbs_imageworks_sheen.pdf)(PDF)。  
  使用了着色模型ID Cloth(=5)的示例材质。  

  | material_black_coat.fx | material_cloth.fx | material_white.fx |
  | :---------------------: | :----------------: | :----------------: |
  | [![8_1_Cloth_black_coat](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Cloth_black_coat.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Cloth_black_coat.png) | [![8_1_Cloth_albedo](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Cloth_albedo.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Cloth_albedo.png) | [![8_1_Cloth_white](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Cloth_white.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Cloth_white.png) |

### Editor文件夹  

  可以使用控制器来更改材质的值。

#### 使用方法

  1. 将`Editor`文件夹内的任意fx分配给模型。  
  2. 将同一文件夹中相同编号的`PMX`添加到MMD中。（这就是对应的控制器。）  
  3. 操作控制器的变形（Morph）来设置材质。

* 提示：  
  调整控制器时，在「显示」菜单中开启「模型编辑时跟随相机·照明」，并将骨骼操作面板的「选择」按钮关闭（快捷键：C键），这样调整起来会比较方便。  

#### 控制器说明

##### 表情操作面板 左上  

  设置Albedo,Specular,Emissive的颜色以及贴图的重复次数等。对于使用HSV设置的项目，如果不提高S（饱和度）的设置，变化可能不明显。  

  | 变形名          | 功能    |
  | :---              | :---    |
  | AlbedoH<br>AlbedoS<br>AlbedoV | 调整Albedo的H(色相)S(饱和度)V(明度)。 |
  | AlbedoLoops       | 设置Albedo所设贴图的重复次数。 |
  | SpecularH<br>SpecularS<br>SpecularV+<br>SpecularV- | 调整Specular的H(色相)S(饱和度)V(明度)。 |
  | SpecularLoops     | 设置Specular所设贴图的重复次数。 |
  | EmissiveR         | 用RGB调整Emissive的颜色。 |
  | EmissiveBlink     | 调整Emissive的闪烁速度。<BR>如果分配的fx文件中`EMISSIVE_MAP_APPLY_BLINK`没有设置为`1`，则不起作用。 |
  | EmissiveIntensity | 调整Emissive的亮度。 |
  | EmissiveLoops     | 设置Emissive所设贴图的重复次数。 |

##### 表情操作面板 右上

  设置法线贴图。如果不设置法线贴图，则无法正常工作。  

  | 变形名称          | 功能    |
  | :---              | :---    |
  | NormalScale+<br>NormalScale- | 调整Normal的凹凸感。 |
  | NormalLoops       | 设置Normal所用贴图的重复次数。 |
  | NormalSubScale+<br>NormalSubScale- | 调整NormalSub的凹凸感。 |
  | NormalSubLoops    | 设置NormalSub所用贴图的重复次数。 |

##### 表情操作面板 右下

  设置Smoothness、Metalness、Melanin。  

  | 变形名称          | 功能    |
  | :---              | :---    |
  | Smoothness        | 调整Smoothness。 |
  | SmoothnessLoops   | 设置Smoothness所用贴图的重复次数。 |
  | Metalness         | 调整Metalness。 |
  | MetalnessLoops    | 设置Metalness所用贴图的重复次数。 |
  | Melanin           | 调整Melanin。 |
  | MelaninLoops      | 设置Melanin所用贴图的重复次数。 |

##### 表情操作面板 左下

  用于Shading Model ID的设置。若Shading Model ID小于1则无法生效。  
  此外，根据Shading Model ID的不同，CustomA、CustomB参数的含义也会发生变化。详情请参照「8_2_材质参数」。  

  | 变形名称          | 功能    |
  | :---              | :---    |
  | CustomA           |        |
  | CustomALoops      | 设置CustomA所用贴图的重复次数。 |
  | Custom2R<br>Custom2G<br>Custom2B |        |
  | CustomBLoops      | 设置CustomB所用贴图的重复次数。 |

### Emissive 文件夹

  用于表现发光体的材质。由于并非真正的光源，因此不会照亮其他模型或产生阴影。（类似于AutoLuminance？）

  | 文件夹名 | 说明 |
  | :--------- | :--- |
  | material_lighting.fx | 追加光源时，会自动分配到该光源的「MaterialMap」标签中。（用于光源）|
  | Fixed Color x1～x4 | 基于Albedo或固定色呈现发光效果的材质。x1、x2、x4是通过 `emissiveIntensity` 改变亮度的版本。 |
  | Fixed Color Blink x1～x4 | 在Fixed Color x1～x4的基础上追加了闪烁设定。 |
  | Rainbow | 在Emissive设置中使用动画GIF，使颜色发生变化的材质。需按下MMD的播放按钮才能确认效果。 |
  | BodyLine | 与Rainbow相同，使用动画GIF来控制发光部分的材质。 |

  | material_albedo_x2.fx | material_blue_x2.fx | material_green_x2.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Emissive_x2_albedo](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_albedo.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_albedo.png) | [![8_1_Emissive_x2_blue](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_blue.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_blue.png) | [![8_1_Emissive_x2_green](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_green.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_green.png) |

  | material_orange_x2.fx | material_purple_x2.fx | material_red_x2.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Emissive_x2_orange](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_orange.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_orange.png) | [![8_1_Emissive_x2_purple](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_purple.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_purple.png) | [![8_1_Emissive_x2_red](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_red.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_red.png) |

  | material_white_blue_x2.fx | material_white_pink_x2.fx | material_white_x2.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Emissive_x2_white_blue](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_white_blue.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_white_blue.png) | [![8_1_Emissive_x2_white_pink](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_white_pink.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_white_pink.png) | [![8_1_Emissive_x2_white](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_white.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_white.png) |

  | material_yellow_green_x2.fx | material_yellow_x2.fx |
  | :-------------------: | :-----------------: |
  | [![8_1_Emissive_x2_yellow_green](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_yellow_green.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_yellow_green.png) | [![8_1_Emissive_x2_yellow](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_yellow.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Emissive_x2_yellow.png) |

### Hair 文件夹

  针对头发的材质。  
  主要区别在于高光的表现。  
  `*_anisotropy.fx` 是使用Shading Model ID的Anisotropy(=3)的示例材质。

  | material_2.0.fx<br>使用黑色模型 | material_hair.fx | material_hair_sss.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_material_def_black](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_material_def_black.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_material_def_black.png) | [![8_1_hair](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_hair.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_hair.png) | [![8_1_hair_sss](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_hair_sss.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_hair_sss.png) |

  | material_hair_with_anisotropy.fx | material_hair_with_anisotropy2.fx |
  | :-------------------: | :-----------------: |
  | [![8_1_hair_with_anisotropy](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_hair_with_anisotropy.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_hair_with_anisotropy.png) | [![8_1_hair_with_anisotropy2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_hair_with_anisotropy2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_hair_with_anisotropy2.png) |

### Metallic 文件夹

  金属材质。  
  金属材质的设定中，Albedo会根据金属种类设置F0（光线垂直入射时的菲涅尔反射率 F(0°)）。该数值基于现实世界的测量值。

#### Flat ingot rough 文件夹

  表面粗糙的金属（ `Smoothness` 值较低）  
  
  ※ `*_meatal.fx` 在 `Albedo` 中使用模型的贴图，其他则不使用贴图，而是在 `const float3 albedo` 中设置F0（光线垂直入射时的菲涅尔反射率 F(0°)）。  

  | material_rough_brass.fx | material_rough_copper.fx | material_rough_gold.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Metallic_rough_brass](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_rough_brass.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_rough_brass.png) | [![8_1_Metallic_rough_copper](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_rough_copper.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_rough_copper.png) | [![8_1_Metallic_rough_gold](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_rough_gold.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_rough_gold.png) |

  | material_rough_iron.fx | material_rough_metal.fx | material_rough_silver.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Metallic_rough_iron](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_rough_iron.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_rough_iron.png) | [![8_1_Metallic_rough_metal](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_rough_metal.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_rough_metal.png) | [![8_1_Metallic_rough_silver](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_rough_silver.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_rough_silver.png) |

#### Flat ingot smooth 文件夹

  表面光滑的金属（ `Smoothness` 值较高）  
  ※ `*_meatal.fx` 在 `Albedo` 中使用模型的贴图，其他则不使用贴图，而是在 `const float3 albedo` 中设置F0（光线垂直入射时的菲涅尔反射率 F(0°)）。  

  | material_smooth_brass.fx | material_smooth_copper.fx | material_smooth_gold.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Metallic_smooth_brass](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_smooth_brass.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_smooth_brass.png) | [![8_1_Metallic_smooth_copper](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_smooth_copper.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_smooth_copper.png) | [![8_1_Metallic_smooth_gold](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_smooth_gold.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_smooth_gold.png) |

  | material_smooth_iron.fx | material_smooth_metal.fx | material_smooth_silver.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Metallic_smooth_iron](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_smooth_iron.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_smooth_iron.png) | [![8_1_Metallic_smooth_metal](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_smooth_metal.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_smooth_metal.png) | [![8_1_Metallic_smooth_silver](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_smooth_silver.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_smooth_silver.png) |

#### Flat ingot worn 文件夹

  磨损的金属（使用贴图的 `Smoothness` 示例）  
  ※ `*_meatal.fx` 在 `Albedo` 中使用模型的贴图，其他则不使用贴图，而是在 `const float3 albedo` 中设置F0（光线垂直入射时的菲涅尔反射率 F(0°)）。  

  | material_worn_brass.fx | material_worn_copper.fx | material_worn_gold.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Metallic_worn_brass](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_worn_brass.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_worn_brass.png) | [![8_1_Metallic_worn_copper](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_worn_copper.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_worn_copper.png) | [![8_1_Metallic_worn_gold](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_worn_gold.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_worn_gold.png) |

  | material_worn_iron.fx | material_worn_metal.fx | material_worn_silver.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Metallic_worn_iron](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_worn_iron.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_worn_iron.png) | [![8_1_Metallic_worn_metal](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_worn_metal.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_worn_metal.png) | [![8_1_Metallic_worn_silver](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_worn_silver.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_worn_silver.png) |

#### Ingot Bricks 文件夹

  砖块状的金属（使用 `NORMAL_MAP_FILE`、`OCCLUSION_MAP_FILE` 的示例）  
  ※ `*_meatal.fx` 在 `Albedo` 中使用模型的贴图，其他则不使用贴图，而是在 `const float3 albedo` 中设置F0（光线垂直入射时的菲涅尔反射率 F(0°)）。  

  | material_rough_brass.fx | material_rough_copper.fx | material_rough_gold.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Metallic_Bricks_brass](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_Bricks_brass.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_Bricks_brass.png) | [![8_1_Metallic_Bricks_copper](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_Bricks_copper.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_Bricks_copper.png) | [![8_1_Metallic_Bricks_gold](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_Bricks_gold.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_Bricks_gold.png) |

  | material_rough_iron.fx | material_rough_metal.fx | material_rough_silver.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Metallic_Bricks_iron](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_Bricks_iron.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_Bricks_iron.png) | [![8_1_Metallic_Bricks_metal](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_Bricks_metal.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_Bricks_metal.png) | [![8_1_Metallic_Bricks_silver](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_Bricks_silver.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Metallic_Bricks_silver.png) |

#### Programmable 文件夹

  使用专用程序代码（`.fxsub`）制作的材质。因此，配置文件也是专用的。  
  water是追加了 `water.pmx` 并分配了 `material_water.fx`。  
  | material_water.fx | material_wetness.fx | water+wetness |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Programmable_Water](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Programmable_Water.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Programmable_Water.png) | [![8_1_Programmable_Wetness](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Programmable_Wetness.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Programmable_Wetness.png) | [![8_1_Programmable_Water_wetness](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Programmable_Water_wetness.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Programmable_Water_wetness.png) |

#### Skin 文件夹

  面向肌肤的材质。
  使用了 Shading Model ID 的 PreIntegrated Skin (=1) 的示例材质。
  
  示例图片中的 Shader Ball 因为 Albedo 使用的纹理是白色的，所以看起来不像肤色，但您可以观察到在与阴影的交界处附近出现了 SSS（次表面散射）的效果。
  
  beige（米色）的示例将 `ALBEDO_MAP_APPLY_SCALE` 设置为 `1`，并使用 `const float3 albedo` 中设定的颜色进行乘算。使用此方法可以调整过亮的 Albedo。（根据设定值，也可以使其变亮）

  | material_body.fx | material_body_beige.fx | material_body_beige_dark.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Skin_body](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_body.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_body.png) | [![8_1_Skin_body_beige](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_body_beige.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_body_beige.png) | [![8_1_Skin_body_beige_dark](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_body_beige_dark.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_body_beige_dark.png) |

  | material_skin.fx | material_skin_beige.fx | material_skin_beige_dark.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Skin_skin](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_skin.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_skin.png) | [![8_1_Skin_skin_beige](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_skin_beige.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_skin_beige.png) | [![8_1_Skin_skin_beige_dark](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_skin_beige_dark.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_skin_beige_dark.png) |

  | material_skin_melanoderm.fx | Human<br>material_body.fx | Human<br>material_body_melanoderm.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Skin_skin_melanoderm](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_skin_melanoderm.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_skin_melanoderm.png) | [![8_1_Skin_Human_body](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_Human_body.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_Human_body.png) | [![8_1_Skin_Human_body_melanoderm](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_Human_body_melanoderm.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_Human_body_melanoderm.png) |

##### TDA 文件夹

  为「Tda式初音ミク・アペンド　Ver1.00」制作的、使用了 curvature map 和 thickness map 的示例。
  通过制作并使用这些 map，可以控制 SSS 的效果。

  | material_2.0.fx | material_TDA_face.fx<br>material_TDA_body.fx<br>肌肤以外使用 material_2.0.fx | material_TDA_face_red.fx<br>material_TDA_body_red.fx<br>肌肤以外使用 material_2.0.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Skin_TDA_WS_def](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_TDA_WS_def.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_TDA_WS_def.png) | [![8_1_Skin_TDA_WS_face_body](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_TDA_WS_face_body.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_TDA_WS_face_body.png) | [![8_1_Skin_TDA_WS_faceRed_bodyRed](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_TDA_WS_faceRed_bodyRed.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Skin_TDA_WS_faceRed_bodyRed.png) |

#### Subsurface 文件夹

  使用了次表面散射 (Subsurface Scattering : SSS) 的材质。
  使用了 Shading Model ID 的 Subsurface (=7) 的示例材质。
  
  次表面散射是指半透明物体的表面发生透射，光线在物体内部散射后从表面射出的现象，在现实世界中随处可见。（例如：肌肤、冰、牛奶、大理石等）

  | material_jade_white.fx | material_lampshade.fx | material_marble.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Subsurface_jade_white](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Subsurface_jade_white.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Subsurface_jade_white.png) | [![8_1_Subsurface_lampshade](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Subsurface_lampshade.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Subsurface_lampshade.png) | [![8_1_Subsurface_marble](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Subsurface_marble.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Subsurface_marble.png) |

#### Transparent 文件夹

  透明质感的材质。
  使用了 Shading Model ID 的 Glass (=4) 的示例材质。透明度本身通过 `alpha` 进行设置。
  
  通过 CUSTOM_A 的设置设定曲率，通过 CUSTOM_B 的设置设定光线穿过玻璃时的颜色（出现在光线反侧、阴影部分的颜色）。

  | material_glass.fx | material_glass_metal.fx | material_glass.fx 的修改版 |
  | :-------------------: | :-----------------: |:-----------------: |
  | [![8_1_Transparent_glass](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Transparent_glass.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Transparent_glass.png) | [![8_1_Transparent_glass_metal](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Transparent_glass_metal.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Transparent_glass_metal.png) | [![8_1_Transparent_glass_mod](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Transparent_glass_mod.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Transparent_glass_mod.png) |

#### Video 文件夹

  用于 MMD 的屏幕和背景 AVI 显示的材质。
  
  使用此材质时，需要将 `Extension\DummyScreen\DummyScreen.x` 添加到 MMD 中，并在 MMD 的「背景」菜单中选择「ON・模式～」。

  | material_screen.fx | material_screen_emissive.fx | material_screen_led.fx |
  | :-------------------: | :-----------------: | :------------------: |
  | [![8_1_Video_screen](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Video_screen.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Video_screen.png) | [![8_1_Video_screen_emissive](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Video_screen_emissive.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Video_screen_emissive.png) | [![8_1_Video_screen_led](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Video_screen_led.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/8_1_Video_screen_led.png) |

  ※ 示例图片将材质设置在了地板上。

* ## TIPS

  将模型展开为子集后按材质分配的「MaterialMap」标签页的设置可以被保存和读取。
    保存设置后，在其他场景使用相同模型时，可以缩短材质分配的时间。

* 设置的保存方法

  1. 打开 MME 的「Effect 分配」对话框。
  2. 在「Effect 分配」对话框中选择「MaterialMap」标签页。
  3. 选择要保存设置的模型。
  4. 从「Effect 分配」对话框的文件菜单中，选择「按模型单位保存设置」，设定文件名后保存。（扩展名为 `.emd`，内容可以使用文本编辑器查看。）

* 设置的读取方法
  1. 打开 MME 的「Effect 分配」对话框。
  2. 在「Effect 分配」对话框中选择「MaterialMap」标签页。（**设置会读取到当前选中的标签页，请注意不要选错！**）
  3. 选择要读取设置的模型。
  4. 从「Effect 分配」对话框的文件菜单中，选择「按模型单位读取设置」，指定文件名后读取。

-----

<small> Model : ShaderBall_MMD by カユテガ / Tda式初音ミク・アペンド　Ver1.00 by Tda  
 Pose : 女の子の撮影ポーズ集 by KEITEL</small>
