# 11.Main

## 11-1.概要

Main文件夹中包含用于MME「Main」标签页的fx文件。  
此fx的功能是通过Alpha测试来决定是否绘制像素。（不是Alpha混合（半透明绘制）。）  
此外，作为附加功能还有「MATCAP」。  

下表为fx的内容，Normal Map（法线贴图）、Sub normal map（次法线贴图）的设置仅在使用Matcap时有效。（通常仅使用Alpha map的设置。）

|                                   | main.fx      | main_ex_alpha.fx | main_ex_mask.fx | main_ex_noalpha.fx | main_ex_with_sphmap.fx |
| :-------------------------------- | :----------: | :--------------: | :-------------: | :----------------: | :--------------------: |
| **Alpha map**                     | ――         | ――             | ――            | ――               | ――                   |
| \#define ALPHA_MAP_FROM            | 3            | 3               | 3              | 0                 | 3                     |
| \#define ALPHA_MAP_UV_FLIP         | 0            | ←               | ←              | ←                 | ←                     |
| \#define ALPHA_MAP_SWIZZLE         | 3            | ←               | ←              | ←                 | ←                     |
| \#define ALPHA_MAP_FILE            | "alpha.png"  | ←               | ←              | ←                 | ←                     |
| const float alpha =               | 1.0;         | 1.0             | 1.0            | 65535.0           | 1.0                   |
| const float alphaThreshold =      | 0.999;       | 1.1             | 0.01           | 0.01              | 0.999                 |
| const float alphaMapLoopNum =     | 1.0;         | ←               | ←              | ←                 | ←                     |
| **Normal map**                    | ――         | ――             | ――            | ――               | ――                   |
| \#define NORMAL_MAP_FROM           | 0            | ←               | ←              | ←                 | ←                     |
| \#define NORMAL_MAP_TYPE           | 0            | ←               | ←              | ←                 | ←                     |
| \#define NORMAL_MAP_UV_FLIP        | 0            | ←               | ←              | ←                 | ←                     |
| \#define NORMAL_MAP_FILE           | "normal.png" | ←               | ←              | ←                 | ←                     |
| const float normalMapScale =      | 1.0;         | ←               | ←              | ←                 | ←                     |
| const float normalMapLoopNum =    | 1.0;         | ←               | ←              | ←                 | ←                     |
| **Sub normap map**                | ――         | ――             | ――            | ――               | ――                   |
| \#define NORMAL_SUB_MAP_FROM       | 0            | ←               | ←              | ←                 | ←                     |
| \#define NORMAL_SUB_MAP_TYPE       | 0            | ←               | ←              | ←                 | ←                     |
| \#define NORMAL_SUB_MAP_UV_FLIP    | 0            | ←               | ←              | ←                 | ←                     |
| \#define NORMAL_SUB_MAP_FILE       | "normal.png" | ←               | ←              | ←                 | ←                     |
| const float normalSubMapScale =   | 1.0;         | ←               | ←              | ←                 | ←                     |
| const float normalSubMapLoopNum = | 1.0;         | ←               | ←              | ←                 | ←                     |
| **MATCAP**                        | ――         | ――             | ――            | ――               | ――                   |
| \#define MATCAP_MAP_FROM           | 0            | ←               | ←              | ←                 | 4                      |
| \#define MATCAP_MAP_UV_FLIP        | 2            | ←               | ←              | ←                 | ←                     |
| \#define MATCAP_MAP_FILE           | "matcap.jpg" | ←               | ←              | ←                 | ←                     |
| const float matCapScale =         | 1.0;         | ←               | ←              | ←                 | ←                     |
| const float matCapMapLoopNum =    | 1.0;         | ←               | ←              | ←                 | ←                     |

## 11-2.Alpha map

以alphaThreshold为阈值，通过Alpha测试来决定是否绘制像素。  
※ 各参数的设定值与[8-2 材质参数](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/8%E2%80%902-%E6%9D%90%E8%B4%A8%E5%8F%82%E6%95%B0)相同，请参照该处。

| 参数 | 概要 |
| :- | :- |
| ALPHA_MAP_FROM    | 指定Alpha贴图的参照源。|
| ALPHA_MAP_UV_FLIP | Alpha贴图的反转。|
| ALPHA_MAP_SWIZZLE | Alpha贴图的参照通道。|
| ALPHA_MAP_FILE    | 直接指定Alpha贴图时的文件路径。|
| alpha             | Alpha值。|
| alphaThreshold    | Alpha的阈值。|
| alphaMapLoopNum   | Alpha贴图的重复次数。|

## 11-3.MATCAP（MatCap：Material Capture）

通常是指使用预先渲染的图像，使物体看起来像是进行了光照处理的材质。由于不受光照影响，且凹凸感易于把握，因此常用于建模用途。  
在技术上，与MMD的Sphere Map相同，与MMD不同之处在于仅进行加法混合。  
当MATCAP有效时，可以对MATCAP启用法线贴图。  

要启用MATCAP，需将`MATCAP_MAP_FROM`设置为`1`以上。  
※各参数的设定值与[8-2 材质参数](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/8%E2%80%902-%E6%9D%90%E8%B4%A8%E5%8F%82%E6%95%B0)相同，请参照该处。

| 参数                | 概要 |
| :------------------------ | :- |
| **MATCAP**                | ―― |
| MATCAP_MAP_FROM           | 指定MatCap的参照源。|
| MATCAP_MAP_UV_FLIP        | MatCap的反转。|
| MATCAP_MAP_FILE           | 直接指定MatCap时的文件路径。|
| matCapScale               | MatCap的倍率。|
| matCapMapLoopNum          | MatCap的重复次数。|
| **Normal map**            | ―― |
| NORMAL_MAP_FROM           | 指定法线贴图的参照源。|
| NORMAL_MAP_TYPE           | 法线贴图的类型。|
| NORMAL_MAP_UV_FLIP        | 法线贴图的反转。|
| NORMAL_MAP_FILE           | 直接指定法线贴图时的文件路径。|
| normalMapScale            | 法线贴图的倍率。|
| normalMapLoopNum          | 法线贴图的重复次数。|
| **Sub normap map**        | ―― |
| NORMAL_SUB_MAP_FROM       | 指定次法线贴图的参照源。|
| NORMAL_SUB_MAP_TYPE       | 次法线贴图的类型。|
| NORMAL_SUB_MAP_UV_FLIP    | 次法线贴图的反转。|
| NORMAL_SUB_MAP_FILE       | 直接指定次法线贴图时的文件路径。|
| normalSubMapScale         | 次法线贴图的倍率。|
| normalSubMapLoopNum       | 次法线贴图的重复次数。|

- 示例图像

| 无MATCAP | 有MATCAP（左上图像） |
| :----------- | :--- |
| [![11_MATCAP_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/11_MATCAP_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/11_MATCAP_0.png) | [![11_MATCAP_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/11_MATCAP_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/11_MATCAP_1.png) |
| **MATCAP + 法线贴图（左下）** | **材质也添加了法线贴图<br>高光的表现有所不同** |
| [![11_MATCAP_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/11_MATCAP_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/11_MATCAP_2.png) | [![11_MATCAP_3](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/11_MATCAP_3.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/11_MATCAP_3.png) |
