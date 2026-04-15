# Ray-MMD中文文档

本文档基于gaj_cg的 [ray-mmd-docs-ja](https://github.com/gaj-cg/ray-mmd-docs-ja/wiki) 日文文档翻译为中文版本，有部分内容调整。

## 目录

1. [前言](1-1%20前言.md)  
2. [下载](2-1%20下载.md)
3. [文件夹说明](3-1%20文件夹说明.md)  
4. [快速入门](4-1%20快速入门.md)  
5. 全局设置与标签页  
   5-1. [全局设置](5-1%20全局设置.md)  
   5-2. [MME的「特效分配」标签页](5-2%20MME的「特效分配」标签页.md)

6. [ray_controller](6-1%20ray%20controller.md)  
7. Skybox  
   7-1. [Skybox概要](7-1%20天空盒%20(Skybox).md)  
   7-2. [Helipad GoldenHour](7-2%20Helipad%20GoldenHour.md)  
   7-3. [Sky Hemisphere](7-3%20Sky%20Hemisphere.md)  
   7-4. [Sky Night](7-4%20Sky%20Night.md)  
   7-5. [Time of day](7-5%20Time%20of%20day.md)  
   7-6. [Time of night](7-6%20Time%20of%20night.md)

8. 材质  
   8-1. [材质 (Materials)](8-1%20材质%20(Materials).md)  
   8-2. [材质参数](8-2%20材质参数.md)  

9. 光源  
   9-1. [光源概要](9-1%20光源%20(Lighting).md)  
   9-2. [平行光 (Directional Light)](9-2%20平行光%20(Directional%20Light).md)  
   9-3. [圆盘区域光 (Disk Light)](9-3%20圆盘区域光%20(Disk%20Light).md)  
   9-4. [点光源 (Point Light)](9-4%20点光源%20(Point%20Light).md)  
   9-5. [点光源IES (Point Light IES)](9-5%20点光源IES%20(Point%20Light%20IES).md)  
   9-6. [方形区域光 (Rectangle Light)](9-6%20方形区域光%20(Rectangle%20Light).md)  
   9-7. [球形区域光 (Sphere Light)](9-7%20球形区域光%20(Sphere%20Light).md)  
   9-8. [聚光源 (Spot Light)](9-8%20聚光源%20(Spot%20Light).md)  
   9-9. [聚光源IES (Spot Light IES)](9-9%20聚光源IES%20(Spot%20Light%20IES).md)  
   9-10. [管状区域光 (Tube Light)](9-10%20管状区域光%20(Tube%20Light).md)  

10. [雾效 (Fog)](10-1%20雾效%20(Fog).md)  
11. [Main](11-1%20Main.md)  
12. [阴影 (Shadow)](12-1%20阴影%20(Shadow).md)  
13. [轮廓线 (Outline)](13-1%20轮廓线%20(Outline).md)  
14. [扩展 (Extension)](14-1%20扩展%20(Extension).md)  
15. [工具 (Tools)](15-1%20工具%20(Tools).md)  

<!--
## 原作者的许可协议

本文档根据以下许可协议提供。

[License (MIT)](https://opensource.org/licenses/mit-license.php)  

Copyright (C) 2018 GAJ.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:  

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

参考：许可协议的日文版本

[ライセンス (MIT)(链接已失效)](https://ja.osdn.net/projects/opensource/wiki/licenses%2FMIT_license)

Copyright (C) 2018 GAJ.

以下に定める条件に従い、本ソフトウェアおよび関連文書のファイル（以下「ソフトウェア」）の複製を取得するすべての人に対し、ソフトウェアを無制限に扱うことを無償で許可します。これには、ソフトウェアの複製を使用、複写、変更、結合、掲載、頒布、サブライセンス、および/または販売する権利、およびソフトウェアを提供する相手に同じことを許可する権利も無制限に含まれます。

上記の著作権表示および本許諾表示を、ソフトウェアのすべての複製または重要な部分に記載するものとします。

ソフトウェアは「現状のまま」で、明示であるか暗黙であるかを問わず、何らの保証もなく提供されます。ここでいう保証とは、商品性、特定の目的への適合性、および権利非侵害についての保証も含みますが、それに限定されるものではありません。 作者または著作権者は、契約行為、不法行為、またはそれ以外であろうと、ソフトウェアに起因または関連し、あるいはソフトウェアの使用またはその他の扱いによって生じる一切の請求、損害、その他の義務について何らの責任も負わないものとします。
---!>