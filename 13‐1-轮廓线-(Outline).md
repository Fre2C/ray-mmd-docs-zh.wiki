# 13. 轮廓线

在 Ray-MMD 中绘制轮廓线（边缘）。
其原理与 MMD 自带的边缘线相同，都是将多边形进行反向并轻微放大，然后以指定颜色进行绘制。
可以通过 MMD 的「显示」-「边缘线粗细」菜单来调整粗细。

* 使用方法

1. 在 ray.conf 中，将 `OUTLINE_QUALITY` 设置为默认值 `0` 以外的数值。
    如果在已安装 ray-mmd 的情况下修改了 ray.conf，设置不会自动生效，请从 MME 菜单中选择「全部更新」以应用设置。
    
    - `OUTLINE_QUALITY` 设置：
        决定是否在 MME 的「特效分配」显示的标签页中添加「OutlineMap」标签页。
    
        `0` ：不添加（默认）  
        `1` ：添加  
        `2` ：添加 + SMAA  
        `3` ：添加 + SSAA  

2. 在「特效分配」显示的「OutlineMap」标签页中，分配 `Outline` 文件夹中的 fx 文件。

## Outline 文件夹与设置

Outline 文件夹中包含用于绘制轮廓线（边缘）的预设。通过修改设置，可以创建原创的绘制预设。

| 设置                                     | Fixed Color | Fixed Color x1 | Fixed Color x2 | Fixed Color x3 | 说明 |
| :--------------------------------------- | :---------: | :------------: | :------------: | :------------: | :--- |
| static float edgeLinePadding             | 0           | 1              | 2              | 3              | 轮廓线的粗细 |
| static float edgeLineDepthBias           | 0           | 0              | 0              | 0              | 深度偏移 <br> 通过给 Z 方向施加偏移，可以使轮廓线描绘得更清晰。但是，厚度较薄的物体可能会导致整个面都以边缘线描绘。 |
| static float edgeLineDepthSlopeScaleBias | 1           | 1              | 1              | 1              | 深度倾斜偏移 <br> 根据深度的倾斜施加偏移。对从摄像机看去呈横向的面有效。
| static float3 edgeLineColor              |             |                |                |                | 轮廓线的颜色 |

| edgeLinePadding 0 | edgeLinePadding 1 | edgeLinePadding 2 | edgeLinePadding 3 |
| :- | :- | :- | :- |
| [![13_edgeLinePadding_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLinePadding_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLinePadding_0.png) | [![13_edgeLinePadding_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLinePadding_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLinePadding_1.png) | [![13_edgeLinePadding_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLinePadding_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLinePadding_2.png) | [![13_edgeLinePadding_3](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLinePadding_3.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLinePadding_3.png) |

※ 其他设置为 `OUTLINE_QUALITY 1`、`edgeLineDepthBias = 0`、`edgeLineDepthSlopeScaleBias = 1`。

| edgeLineDepthBias 0.0 | edgeLineDepthBias 0.0002 | edgeLineDepthBias 0.0004 | edgeLineDepthBias 0.0006 |
| :- | :- | :- | :- |
| [![13_edgeLineDepthBias_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthBias_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthBias_0.png) | [![13_edgeLineDepthBias_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthBias_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthBias_2.png) | [![13_edgeLineDepthBias_4](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthBias_4.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthBias_4.png) | [![13_edgeLineDepthBias_6](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthBias_6.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthBias_6.png) |

※ 其他设置为 `OUTLINE_QUALITY 1`、`edgeLinePadding = 0`、`edgeLineDepthSlopeScaleBias = 0`。

| edgeLineDepthSlopeScaleBias 0.0 | edgeLineDepthSlopeScaleBias 1.0 | edgeLineDepthSlopeScaleBias 2.0 | edgeLineDepthSlopeScaleBias 3.0 |
| :- | :- | :- | :- |
| [![13_edgeLineDepthSlopeScaleBias_0](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthSlopeScaleBias_0.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthSlopeScaleBias_0.png) | [![13_edgeLineDepthSlopeScaleBias_1](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthSlopeScaleBias_1.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthSlopeScaleBias_1.png) | [![13_edgeLineDepthSlopeScaleBias_2](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthSlopeScaleBias_2.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthSlopeScaleBias_2.png) | [![13_edgeLineDepthSlopeScaleBias_3](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthSlopeScaleBias_3.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/13_edgeLineDepthSlopeScaleBias_3.png) |

※ 其他设置为 `OUTLINE_QUALITY 1`、`edgeLinePadding = 0`、`edgeLineDepthBias = 0`。

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx </small>
