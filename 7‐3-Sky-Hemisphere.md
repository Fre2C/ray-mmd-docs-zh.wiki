# 7. 天空盒

## 7-3. Sky Hemisphere

这是一个Skybox模型，其颜色可以根据高度（高、中、低）进行调整。  
由于是Skybox，光照将根据设定的颜色进行渲染。它也可以作为纯色或渐变背景的天空盒。  
默认设置下为白色。  

![7_2_SkyHemisphere](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_SkyHemisphere.png)

※ 图示为视野角 45°，通过 EnvRotateZ 旋转，且主光源已关闭。

### Sky Hemisphere文件夹 文件列表

「Main」标签页用于显示，「EnvLightMap」标签页用于光照。

| 文件名           | 设置标签页  | 说明 |
| :------------------- | :---------: | :--- |
| Sky with box.conf    | ――        | Sky Hemisphere 初始设置文件。<br>被 Sky with box.fx 调用。<br>默认设置为使用控制器。 |
| Sky with box.fx      | Main        | 载入 pmx 时默认设置。 |
| Sky with box.pmx     | ――        | Skybox模型兼控制器。 |
| Sky with lighting.fx | EnvLightMap | 用于光照。 |

### 用法

1. `Sky with box.pmx`添加到 MMD 中。
「Main」标签页将分配给 `Sky with box.fx`、「MaterialMap」将分配给`Materials\material_skybox.fx`。
2. 置于MMD的「模型绘制顺序」最上方。 这是所有Skybox的通用操作。
3. 将`Sky with lighting.fx`分配给「EnvLightMap」。
4. 通过控制器调整颜色等参数。  

要给天空盒添加颜色时，建议先调整饱和度（Saturation）的变形（Morph）。

### 控制器说明

#### 表情操作面板 左上

顶部颜色调整。

| 显示名称         | 功能 |
| :----------- | :--- |
| TopH+<br>TopS+<br>TopV+<br>TopV- | 调整顶部的 H（色相）、S（饱和度）、V（明度）。 |
| TopExponent+<br>TopExponent-     | 调整从顶部到中部的颜色渐变幅度。 |

-   示例图像

    | 默认设置 | 仅顶部显示为红色 |
    | :----------- | :--- |
    | ![7_2_default_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_default_v152.png) | ![7_2_Top_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_Top_v152.png) |
    
    | 默认设置<br>顶部：红色 中部：绿色 底部：蓝色 | TopExponent+ | TopExponent- |
    | :----------- | :----------- | :----------- |
    | ![7_2_ExponentDef_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_ExponentDef_v152.png) | ![7_2_TopExponent_P_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_TopExponent_P_v152.png) | ![7_2_TopExponent_M_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_TopExponent_M_v152.png) |

#### 表情操作面板 右上

中部颜色调整。

| 显示名称         | 功能 |
| :----------- | :--- |
| MediumH+<br>MediumS+<br>MediumV+<br>MediumV-| 调整中部的 H（色相）、S（饱和度）、V（明度） |

-   示例图像

    | 默认设置 | 仅中部显示为绿色 |
    | :----------- | :--- |
    | ![7_2_default_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_default_v152.png) | ![7_2_Medium_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_Medium_v152.png) |

#### 表情操作面板 左下

底部颜色调整。

| 显示名称         | 功能 |
| :----------- | :--- |
| BottomH+<br>BottomS+<br>BottomV+<br>BottomV- | 调整低部的 H（色相）、S（饱和度）、V（明度） |
| BottomExponent+<br>BottomExponent-           | 调整从底部到中部的颜色渐变幅度 |

-   示例图像

    | 默认设置 | 仅底部显示为蓝色 |
    | :----------- | :--- |
    | ![7_2_default_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_default_v152.png) | ![7_2_Bottom_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_Bottom_v152.png) |
    
    | 默认设置<br>顶部：红色 中部：绿色 底部：蓝色 | BottomExponent+ | BottomExponent- |
    | :----------- | :----------- | :----------- |
    | ![7_2_ExponentDef_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_ExponentDef_v152.png) | ![7_2_BottomExponent_P_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_BottomExponent_P_v152.png) | ![7_2_BottomExponent_M_v152](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_2_BottomExponent_M_v152.png) |

#### 表情操作面板 右下

环境光。

| 显示名称         | 功能 |
| :----------- | :--- |
| EnvDiffLight+<br>EnvDiffLight- | 对基础色产生影响的光的强度       |
| EnvSpecLight+<br>EnvSpecLight- | 对高光产生影响的光的强度     |
| EnvSSSLight+<br>EnvSSSLight-   | 对次表面散射产生影响的光的强度 |
| EnvRotateX<br>EnvRotateY<br>EnvRotateZ | Skybox的旋转。 |

※ 效果请参照 [7-2 Helipad GoldenHour](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/7%E2%80%902-Helipad-GoldenHour#%E8%A1%A8%E6%83%85%E6%93%8D%E4%BD%9C%E9%9D%A2%E6%9D%BF-%E5%8F%B3%E4%B8%8A) 的同名变形。

### Sky with box.conf 的说明

通过编辑 Sky with box.conf，可以使用自定义设置来启用 Sky Hemisphere。  
常用的设置可以通过将`Sky with box.fx`和`Sky with box.conf`另存为别名，或者复制整个文件夹并修改设置，以此作为预设使用。

| 默认设置                                      | 说明                                                             |
| :------------------------------------------------- | :--------------------------------------------------------------- |
| \#define USE_CUSTOM_PARAMS 0                        | 是否使用自定义参数设置。<br>`0` ：不使用（使用控制器的设置）<br>`1` ：使用（忽略控制器的设置）             |
| \#define USE_RGB_COLORSPACE 0                       | 颜色空间是 RGB 还是 HSV。<br>`0` ：否（指定 HSV）<br>`1` ：是（指定 RGB） |
| static const float3 TopColor = float3(1, 0, 1);    | 顶部颜色指定。<br> 根据 USE_RGB_COLORSPACE 的设置来配置 HSV 或 RGB。  |
| static const float3 BottomColor = float3(1, 0, 1); | 中部颜色指定。<br> 根据 USE_RGB_COLORSPACE 的设置来配置 HSV 或 RGB。  |
| static const float3 MediumColor = float3(1, 0, 1); | 底部颜色指定。<br> 根据 USE_RGB_COLORSPACE 的设置来配置 HSV 或 RGB。  |
| static const float TopExponent = 4.0;              | 调整从顶部到中部的颜色渐变幅度                   |
| static const float BottomExponent = 0.5;           | 调整从底部到中部的颜色渐变宽度                   |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx </small>
