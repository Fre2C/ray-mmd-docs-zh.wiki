# Ray-MMD中文文档

本文档基于gaj_cg的 [ray-mmd-docs-ja](https://github.com/gaj-cg/ray-mmd-docs-ja/wiki) 日文文档翻译为中文版本，有部分内容调整。

## 目录

1. [前言](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/1%E2%80%901-%E5%89%8D%E8%A8%80)  
2. [下载](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/2%E2%80%901-%E4%B8%8B%E8%BD%BD)
3. [文件夹说明](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/3%E2%80%901-%E6%96%87%E4%BB%B6%E5%A4%B9%E8%AF%B4%E6%98%8E)  
4. [快速入门](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/4%E2%80%901-%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)  
5. 全局设置与标签页  
   5-1. [全局设置](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/5%E2%80%901-%E5%85%A8%E5%B1%80%E8%AE%BE%E7%BD%AE)  
   5-2. [MME的「特效分配」标签页](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/5%E2%80%902-MME%E7%9A%84%E3%80%8C%E7%89%B9%E6%95%88%E5%88%86%E9%85%8D%E3%80%8D%E6%A0%87%E7%AD%BE%E9%A1%B5)

6. [ray_controller](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/6%E2%80%901-ray-controller)  
7. Skybox  
   7-1. [Skybox概要](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/7%E2%80%901-%E5%A4%A9%E7%A9%BA%E7%9B%92-(Skybox))  
   7-2. [Helipad GoldenHour](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/7%E2%80%902-Helipad-GoldenHour)  
   7-3. [Sky Hemisphere](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/7%E2%80%903-Sky-Hemisphere)  
   7-4. [Sky Night](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/7%E2%80%904-Sky-Night)  
   7-5. [Time of day](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/7%E2%80%905-Time-of-day)  
   7-6. [Time of night](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/7%E2%80%906-Time-of-night)

8. 材质  
   8-1. [材质 (Materials)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/8%E2%80%901-%E6%9D%90%E8%B4%A8-(Materials))  
   8-2. [材质参数](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/8%E2%80%902-%E6%9D%90%E8%B4%A8%E5%8F%82%E6%95%B0)  

9. 光源  
   9-1. [光源概要](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/9%E2%80%901-%E5%85%89%E6%BA%90-(Lighting))  
   9-2. [平行光 (Directional Light)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/9%E2%80%902-%E5%B9%B3%E8%A1%8C%E5%85%89-(Directional-Light))  
   9-3. [圆盘区域光 (Disk Light)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/9%E2%80%903-%E5%9C%86%E7%9B%98%E5%8C%BA%E5%9F%9F%E5%85%89-(Disk-Light))  
   9-4. [点光源 (Point Light)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/9%E2%80%904-%E7%82%B9%E5%85%89%E6%BA%90-(Point-Light))  
   9-5. [点光源IES (Point Light IES)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/9%E2%80%905-%E7%82%B9%E5%85%89%E6%BA%90IES-(Point-Light-IES))  
   9-6. [方形区域光 (Rectangle Light)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/9%E2%80%906-%E6%96%B9%E5%BD%A2%E5%8C%BA%E5%9F%9F%E5%85%89-(Rectangle-Light))  
   9-7. [球形区域光 (Sphere Light)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/9%E2%80%907-%E7%90%83%E5%BD%A2%E5%8C%BA%E5%9F%9F%E5%85%89-(Sphere-Light))  
   9-8. [聚光源 (Spot Light)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/9%E2%80%908-%E8%81%9A%E5%85%89%E6%BA%90-(Spot-Light))  
   9-9. [聚光源IES (Spot Light IES)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/9%E2%80%909-%E8%81%9A%E5%85%89%E6%BA%90IES-(Spot-Light-IES))  
   9-10. [管状区域光 (Tube Light)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/9%E2%80%9010-%E7%AE%A1%E7%8A%B6%E5%8C%BA%E5%9F%9F%E5%85%89-(Tube-Light))  

10. [雾效 (Fog)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/10%E2%80%901-%E9%9B%BE%E6%95%88-(Fog))  
11. [Main](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/11%E2%80%901-Main)  
12. [阴影 (Shadow)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/12%E2%80%901-%E9%98%B4%E5%BD%B1-(Shadow))  
13. [轮廓线 (Outline)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/13%E2%80%901-%E8%BD%AE%E5%BB%93%E7%BA%BF-(Outline))  
14. [扩展 (Extension)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/14%E2%80%901-%E6%89%A9%E5%B1%95-(Extension))  
15. [工具 (Tools)](https://github.com/Fre2C/ray-mmd-docs-zh/wiki/15%E2%80%901-%E5%B7%A5%E5%85%B7-(Tools))  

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