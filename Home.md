### 译者的话

本文档是对gaj_cg的[ray-mmd-docs-ja](https://github.com/gaj-cg/ray-mmd-docs-ja/wiki)中文翻译，所以文档应基于日语文档的原作者的视角阅读。
有翻译错误或不准确的地方以原日语文档为准。


# ray-mmd 日语文档

[ray-mmd](https://github.com/ray-cast/ray-mmd)的(非官方)日语文档。  
文档主体为wiki。  
坦白说这是自用文档。

## 目次

1. [前言](1_1_前言)  
2. [下载](2_1_下载)
3. [文件夹说明](3_1_文件夹说明)  
4. [快速入门](4_1_快速入门)  
5. 全局设置与标签页  
   5-1. [全局设置](5_1_全局设置)  
   5-2. [MME的「特效分配」标签页](5_2_MME的「特效分配」标签页)
6. [ray_controller](6_1_ray_controller)  
7. Skybox  
   7-1. [Skybox概要](7_1_Skybox)  
   7-2. [Helipad GoldenHour](7_2_Helipad_GoldenHour)  
   7-3. [Sky Hemisphere](7_3_Sky_Hemisphere)  
   7-4. [Sky Night](7_4_Sky_Night)  
   7-5. [Time of day](7_5_TimeOfDay)  
   7-6. [Time of night](7_6_TimeOfNight)
8. 材质  
   8-1. [材质](8_1_材质)  
   8-2. [材质参数](8_2_材质参数)  
9. 光源  
   9-1. [光源概要](9_1_光源)  
   9-2. [Directional Light](9_2_Directional_Light)  
   9-3. [Disk Light](9_3_Disk_Light)  
   9-4. [Point Light](9_4_Point_Light)  
   9-5. [Point Light IES](9_5_Point_Light_IES)  
   9-6. [Rectangle Light](9_6_Rectangle_Light)  
   9-7. [Sphere Light](9_7_Sphere_Light)  
   9-8. [Spot Light](9_8_Spot_Light)  
   9-9. [Spot Light IES](9_9_Spot_Light_IES)  
   9-10. [Tube Light](9_10_Tube_Light)  
10. [雾效](10_1_雾效)  
11. [Main](11_1_main)  
12. [阴影](12_1_阴影)  
13. [轮廓线](13_1_轮廓线)  
14. [扩展](14_1_扩展)  
15. [Tools](15_1_Tools)  

<!---
16. Appendix  
--!>
<!---
* ## ライセンス
    本ドキュメントは下記ライセンスで提供されます。

    [License (MIT)](https://opensource.org/licenses/mit-license.php)  

    Copyright (C) 2018 GAJ.

    Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:  

    The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

* 参考：ライセンスの日本語約

    [ライセンス (MIT)](https://ja.osdn.net/projects/opensource/wiki/licenses%2FMIT_license)

    Copyright (C) 2018 GAJ.

    以下に定める条件に従い、本ソフトウェアおよび関連文書のファイル（以下「ソフトウェア」）の複製を取得するすべての人に対し、ソフトウェアを無制限に扱うことを無償で許可します。これには、ソフトウェアの複製を使用、複写、変更、結合、掲載、頒布、サブライセンス、および/または販売する権利、およびソフトウェアを提供する相手に同じことを許可する権利も無制限に含まれます。

    上記の著作権表示および本許諾表示を、ソフトウェアのすべての複製または重要な部分に記載するものとします。

    ソフトウェアは「現状のまま」で、明示であるか暗黙であるかを問わず、何らの保証もなく提供されます。ここでいう保証とは、商品性、特定の目的への適合性、および権利非侵害についての保証も含みますが、それに限定されるものではありません。 作者または著作権者は、契約行為、不法行為、またはそれ以外であろうと、ソフトウェアに起因または関連し、あるいはソフトウェアの使用またはその他の扱いによって生じる一切の請求、損害、その他の義務について何らの責任も負わないものとします。
--!>
