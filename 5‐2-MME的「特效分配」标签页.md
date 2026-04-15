# 5. 全局设置与标签页

## 5-2. MME的「特效分配」标签页

导入Ray-MMD后，MME的「特效分配」中会添加用于Ray-MMD的标签页。标签页的数量会根据`ray.conf`的设置而增减。
此外，如果在光源的fx中选择带有阴影的选项，则会添加用于阴影贴图的标签页。

关于分配给各标签页的fx文件详情，请参照各章节的说明。

| 标签名 | 标签说明 | 说明 |
| :--- | :--- | :--- |
| Main | Main Render Target | 为要绘制的模型分配「Main」文件夹的fx文件。<br>注意，这不是材质的fx。 |
| FogMap | Multi volumetric fog for ray | 分配「Fog」文件夹的fx文件、光源的雾效fx文件、Skybox的雾效fx文件等。<br>可通过ray.conf的`FOG_ENABLE`隐藏。 |
| LightMap | Multi light source for ray | 分配「Lighting」文件夹的fx文件。<br>可通过ray.conf的`MULTI_LIGHT_ENABLE`隐藏。 |
| EnvLightMap | Image-based-lighting map for ray | 分配「Skybox」文件夹的用于光照的fx文件。<br>如果忘记分配，光照照不到的地方会变成纯黑色。 |
| MaterialMap | Material cache map for ray | 分配「Materials」文件夹的材质，或自制材质的fx文件。 |
| OutlineMap | Outline shading for ray | 分配「Outline」文件夹的fx文件。<br>可通过ray.conf的`OUTLINE_QUALITY`启用。 |
| SSAOMap | SSAO visibility for ray | 分配「Shadow」文件夹的SSAO visibility～的fx文件。<br>默认分配`SSAO visibility 1.0.fx`。 |
| PSSM1～4 | cascade shadow map for ray | 分配「Shadow」文件夹的PSSM～的fx文件。<br>通常无需特别设置。 |

## 光源追加的标签页

### ShadowMap标签页

在光源的fx中选择带有阴影的选项后，会添加用于阴影贴图的标签页。
标签名可能与ShadowMap或PSSM1～4相同，但标签说明不同，因此可以区分。

| 光源 | 标签名 | 标签说明 |
| :--- | :--- | :--- |
| DirectionalLight | PSSM1～4  | Shadow Rendering for DirectionalLight |
| DiskLight | ShadowMap | Shadow Rendering for DiskLight |
| LED | ShadowMap | Shadow Rendering for RectangleLight  |
| PointLight | ShadowMap | Shadow Rendering for PointLight |
| PointLightIES | ShadowMap | Shadow Rendering for PointLightIES |
| RectangleLight | ShadowMap | Shadow Rendering for RectangleLight |
| SphereLight | ShadowMap | Shadow Rendering for SphereLight |
| SpotLight | ShadowMap | Shadow Rendering for SpotLight |
| SpotLightIES | ShadowMap | Shadow Rendering for SpotLightIES |
| TubeLight | ShadowMap | Shadow Rendering for TubeLight |

※ 分配给PSSM1～4的fx文件位于Lighting\DirectionalLight中，与标准文件不同。
LED光源是RectangleLight的变体，因此标签说明为RectangleLight。

### VolumetricMap标签页

将光源用的雾效fx分配给「FogMap」标签页后，会添加「VolumetricMap」标签页。

| 光源 | 标签名 | 标签说明 |
| :--- | :--- | :--- |
| DirectionalLight | ― | ― |
| DiskLight        | VolumetricMap | DiskLight 的体积雾渲染 |
| LED              | ― | ― |
| PointLight       | VolumetricMap | PointLight 的体积雾渲染 |
| PointLightIES    | VolumetricMap | PointLightIES 的体积雾渲染 |
| RectangleLight   | ― | ― |
| SphereLight      | VolumetricMap | SphereLight 的体积雾渲染 |
| SpotLight        | VolumetricMap | SpotLight 的体积雾渲染 |
| SpotLightIES     | VolumetricMap | SpotLightIES 的体积雾渲染 |
| TubeLight        | ― | ― |