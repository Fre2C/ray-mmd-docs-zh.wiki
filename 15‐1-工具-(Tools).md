# 15. 工具

Tools文件夹中有两个用于 Ray-MMD 的工具。
一个是用于制作基于图像的天空盒的工具（cmft_rgbt_x1024），另一个是将点光源或聚光灯使用的IES（配光数据）文件转换为HDR的工具（IES2HDR）。
它们都以zip格式压缩，使用前请先解压。

## cmft_rgbt_x1024

这是一个从Radiance格式（扩展名.hdr）的高动态范围图像（HDRI）中，为基于图像的天空盒创建所需图像数据的工具。

此外，它也可用于Sphere Light IBL。

在 Ray-MMD 的readme.md的[Resources](https://github.com/ray-cast/ray-mmd#resources-)中有一些Radiance格式（扩展名.hdr）图像（HDRI）的链接，此外还有其他免费可用的HDRI。

- 参考：[ハイダイナミックレンジイメージ](https://ja.wikipedia.org/wiki/%E3%83%8F%E3%82%A4%E3%83%80%E3%82%A4%E3%83%8A%E3%83%9F%E3%83%83%E3%82%AF%E3%83%AC%E3%83%B3%E3%82%B8%E3%82%A4%E3%83%A1%E3%83%BC%E3%82%B8)

### cmft_rgbt_x1024 文件列表

| 文件名 | 说明 |
| :----------------------- | :- |
| Template 文件夹 | 模板。放入制作的图像数据，另存为副本后使用。 |
| cmft_x64_fast_rgbt.exe | 低精度：64位操作系统用转换工具 |
| cmft_x64_high_rgbt.exe | 高精度：64位操作系统用转换工具 |
| cmft_x64_medium_rgbt.exe | 中精度：64位操作系统用转换工具 |
| cmft_x86_fast_rgbt.exe | 低精度：32位操作系统用转换工具 |
| cmft_x86_high_rgbt.exe | 高精度：32位操作系统用转换工具 |
| cmft_x86_medium_rgbt.exe | 中精度：32位操作系统用转换工具 |
| LICENSE.txt | 许可证文本文件 |
| README.png               | 使用说明图片

### cmft_rgbt_x1024 使用方法

1. 准备 Radiance 格式（扩展名 .hdr）的图像（HDRI）。

2. 将准备好的 HDRI 复制到工具文件夹（cmft_rgbt_x1024）中，并重命名为 `skybox.hdr`。

3. 将 `skybox.hdr` 拖放到任意 exe 文件上。
    转换开始，将创建 `skybox.dds`、`skydiff_hdr.dds`、`skyspec_hdr.dds` 这三个文件。
    （转换后的文件将创建在与转换源文件相同的位置。转换可能需要相当长的时间。）

4. 将创建的三个文件（`skybox.dds`、`skydiff_hdr.dds`、`skyspec_hdr.dds`）移动到 `Template\texture` 文件夹中。
        创建时使用的 `skybox.hdr` 不再需要，可以删除。

5. 将 `Template` 文件夹复制到 ray-mmd 的 `Skybox` 文件夹中，并为方便理解重命名文件夹。
    （使用原始文件名可能是个不错的选择）

## IES2HDR

这是一个将 IES（配光数据）文件（扩展名为 .IES）转换为 HDRI（扩展名为 .hdr）的工具。转换后的文件可用于 Point Light IES 和 Spot Light IES。
（IES 是 [Illuminating Engineering Society](https://www.ies.org/) 的缩写）

### IES2HDR 文件列表

| 文件名           | 说明 |
| :------------------- | :- |
| Source code 文件夹 | 源代码文件夹 |
| IES2HDR.exe          | 转换工具 |
| README.jpg           | 说明使用方法的图片 |

### IES2HDR 使用方法

1. 准备 IES（配光数据）文件（扩展名为 .IES）。

2. 将 IES（配光数据）文件（扩展名为 .IES）拖放到 `IES2HDR.exe` 上。
   （转换后的文件将与原始文件保存在同一位置。）

3. 如果要将生成的 HDR 文件用于聚光灯，请将 `ray-mmd\Lighting\SpotLightIES` 另存为副本。
   如果要用于点光源，请将 `ray-mmd\Lighting\PointLightIES` 另存为副本。

4. 将生成的 HDR 文件重命名为 `IES.HDR`，并替换复制文件夹中 `Default` 里的 `IES.HDR`。