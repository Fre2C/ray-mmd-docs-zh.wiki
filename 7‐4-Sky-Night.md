# 7. 天空盒

## 7-4. Sky Night

这是在Sky Hemisphere上添加了星空的版本。
与默认设置的Sky Hemisphere不同，它会显示为黑色。

[![7_3_SkyNight](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_3_SkyNight.png)](https://raw.githubusercontent.com/Fre2C/ray-mmd-docs-zh/master/images/7_3_SkyNight.png)

※ 图示为视野角 45°，主光源已关闭。

### Sky Night文件夹 文件列表

「Main」标签页用于显示，「EnvLightMap」标签页用于光照。

| 文件名               | 设置标签页      | 说明 |
| :------------------- | :---------: | :- |
| README.jpg           | ――        | 使用示例图片 |
| Sky with box.conf    | ――        | Sky Night的初始配置文件<br>会被导入到 Sky with box.fx 中<br>默认设置为使用控制器<br>内容与Sky Hemisphere相同 |
| Sky with box.fx      | Main        | 放入 PMX 时默认设置 |
| Sky with box.pmx     | ――        | 天空盒模型兼控制器 |
| Sky with lighting.fx | EnvLightMap | 用于光照 |

### 使用方法

1. 将 `Sky with box.pmx` 添加到 MMD 中。
「Main」标签会分配 `Sky with box.fx`，「MaterialMap」会分配 `Materials\material_skybox.fx`。
2. 在 MMD 的「模型绘制顺序」中置于最上层。这是天空盒通用的操作。
3. 将 `Sky with lighting.fx` 分配给「EnvLightMap」。
4. 使用控制器调整颜色等。

### 控制器说明

#### 表情操作面板 左上

顶部颜色调整。

| 显示名称         | 功能 |
| :----------- | :--- |
| TopH+<br>TopS+<br>TopV+ | 调整顶部的 H（色相）S（饱和度）V（明度） |
| TopExponent+<br>TopExponent-     | 调整从顶部到中部的颜色渐变幅度 |

#### 表情操作面板 右上

中部颜色调整。

| 名称         | 功能 |
| :----------- | :--- |
| MediumH+<br>MediumS+<br>MediumV+ | 调整中部的 H（色相）S（饱和度）V（明度） |

#### 表情操作面板 左下  

底部颜色调整。

| 名称         | 功能 |
| :----------- | :--- |
| BottomH+<br>BottomS+<br>BottomV+ | 调整底部的 H（色相）S（饱和度）V（明度） |
| BottomExponent+<br>BottomExponent-           | 调整从底部到中部的颜色渐变幅度 |

#### 表情操作面板 右下  

环境光。

| 名称         | 功能 |
| :----------- | :--- |
| EnvDiffLight+<br>EnvDiffLight- | 对基础色产生影响的光的强度       |
| EnvSpecLight+<br>EnvSpecLight- | 对高光产生影响的光的强度     |
| EnvSSSLight+<br>EnvSSSLight-   | 对次表面散射产生影响的光的强度 |
| EnvRotateX<br>EnvRotateY<br>EnvRotateZ | 天空盒的旋转。 |

※ 效果请参照 [7-2 Helipad GoldenHour](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/7%E2%80%902-Helipad-GoldenHour#%E8%A1%A8%E6%83%85%E6%93%8D%E4%BD%9C%E9%9D%A2%E6%9D%BF-%E5%8F%B3%E4%B8%8A) 的同名变形（表情）。

### Sky with box.conf 的说明

与 [Sky Hemisphere.conf](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/7%E2%80%903-Sky-Hemisphere#Sky-with-box.conf-%E7%9A%84%E8%AF%B4%E6%98%8E) 内容相同，请参照该部分。

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / 唄川町(うたがわまち) by シロ / モブ港ステージセット by Tansoku102cm </small>
