# The Universal Render Pipeline Cookbook: Recipes for Shaders and Visual Effects

> **中文翻译：** 通用渲染管线（URP）烹饪书：着色器与视觉效果配方集


**Unity 2022 LTS Edition**

> **中文翻译：** Unity 2022 LTS 版本


---


![Cover](images/page1_img1.jpeg)


## Contents

> **中文翻译：** 目录


**Introduction 3**

> **中文翻译：** 简介 3


Author and contributors  [4]

> **中文翻译：** 作者与贡献者  [4]


**Getting started with this guide 5**

> **中文翻译：** 本指南入门 5


Starting a new URP project  [5]

> **中文翻译：** 创建新的 URP 项目  [5]


Importing e-book sample scenes  [7]

> **中文翻译：** 导入电子书示例场景  [7]


**Stencils 9**

> **中文翻译：** 模板测试（Stencils）9


**Instancing 15**

> **中文翻译：** 实例化（Instancing）15


SRP Batcher  [17]

> **中文翻译：** SRP 批处理器  [17]


GPU Instancing  [19]

> **中文翻译：** GPU 实例化  [19]


RenderMeshPrimitives  [21]

> **中文翻译：** RenderMeshPrimitives  [21]


**Toon and Outline shading 26**

> **中文翻译：** 卡通与轮廓着色 26


Toon shader  [28]

> **中文翻译：** 卡通着色器  [28]


Outline  [31]

> **中文翻译：** 轮廓  [31]


**Ambient Occlusion 36**

> **中文翻译：** 环境光遮蔽 36


Downsample  [38]

> **中文翻译：** 降采样  [38]


After Opaque  [38]

> **中文翻译：** 不透明之后  [38]


Source  [39]

> **中文翻译：** 源  [39]


Normal Quality  [39]

> **中文翻译：** 法线质量  [39]


Intensity  [40]

> **中文翻译：** 强度  [40]


Radius  [40]

> **中文翻译：** 半径  [40]


Direct Lighting Strength  [40]

> **中文翻译：** 直接光照强度  [40]


Sample Count  [40]

> **中文翻译：** 采样数  [40]


**Decals 41**

> **中文翻译：** 贴花 41


URP Decal Projection properties  [43]

> **中文翻译：** URP 贴花投影属性  [43]


Creating the Material  [43]

> **中文翻译：** 创建材质  [43]


Adding a decal with code  [44]

> **中文翻译：** 通过代码添加贴花  [44]


**Water 46**

> **中文翻译：** 水 46


DepthFade subgraph  [47]

> **中文翻译：** DepthFade 子图  [47]


TextureMovement subgraph  [48]

> **中文翻译：** TextureMovement 子图  [48]


Water shader  [48]

> **中文翻译：** 水着色器  [48]


Color  [50]

> **中文翻译：** 颜色  [50]


Normal maps  [51]

> **中文翻译：** 法线贴图  [51]


Swell  [51]

> **中文翻译：** 波浪  [51]


**LUT for color grading 54**

> **中文翻译：** 用于颜色分级的 LUT 54


**Lighting 61**

> **中文翻译：** 光照 61


Shaders  [61]

> **中文翻译：** 着色器  [61]


Color Space  [63]

> **中文翻译：** 色彩空间  [63]


Real-time Global Illumination and mixed lighting  [65]

> **中文翻译：** 实时全局光照与混合光照  [65]


**Shadows 68**

> **中文翻译：** 阴影 68


Main Light: Shadow Resolution  [69]

> **中文翻译：** 主光源：阴影分辨率  [69]


Main Light: Shadow Max Distance  [70]

> **中文翻译：** 主光源：阴影最大距离  [70]


Shadow Cascades  [71]

> **中文翻译：** 阴影级联  [71]


Additional Light shadows  [73]

> **中文翻译：** 附加光源阴影  [73]


Baked lighting  [75]

> **中文翻译：** 烘焙光照  [75]


**Light Probes 80**

> **中文翻译：** 光照探针 80


Reflection Probes  [83]

> **中文翻译：** 反射探针  [83]


Reflection Probe blending  [84]

> **中文翻译：** 反射探针混合  [84]


Box Projection  [85]

> **中文翻译：** 盒体投影  [85]


**Screen Space Refraction 86**

> **中文翻译：** 屏幕空间折射 86


**Volumetrics 94**

> **中文翻译：** 体积效果 94


**Conclusion 104**

> **中文翻译：** 结论 104


Professional training for Unity creators  [104]

> **中文翻译：** Unity 创作者专业培训  [104]


|  | Water                                                                                                    46 DepthFade subgraph                                                                  47 TextureMovement subgraph                                                      48 Water shader                                                                              48 Color                                                                                            50 Normal maps                                                                                51 Swell                                                                                            51 LUT for color grading                                                                        54 Lighting                                                                                                 61 Shaders                                                                                        61 Color Space                                                                                63 Real-time Global Illumination and mixed lighting                      65 Shadows                                                                                              68 Main Light: Shadow Resolution                                                  69 Main Light: Shadow Max Distance                                            70 Shadow Cascades                                                                      71 Additional Light shadows                                                          73 Baked lighting                                                                              75 Light Probes                                                                                        80 Reflection Probes                                                                        83 Reflection Probe blending                                                    84 Box Projection                                                                        85 Screen Space Refraction                                                                  86 Volumetrics                                                                                        94 Conclusion                                                                                        104 Professional training for Unity creators                                  104 |
| --- | --- |


---

# INTRODUCTION

> **中文翻译：** 简介


A dash of post-processing effects, a cup of decals, a pinch of color grading, and 
some sparkling water: It’s time to cook up some high-quality lighting and visual 
effects in your games using the Universal Render Pipeline (URP).

> **中文翻译：** 一点后处理效果、一杯贴花、一撮颜色分级，再加上一些闪亮的水面效果：是时候用通用渲染管线（URP）为你的游戏烹制高质量的光照和视觉效果了。


In this cookbook, you can choose from 12 recipes for creating popular effects 
using URP.  Additionally, sample scenes based on these recipes are available to 
download from this GitHub repo maintained by the guide’s main author, Nik 
Lever.

> **中文翻译：** 在这本烹饪书中，你可以从 12 个使用 URP 创建流行效果的配方中进行选择。此外，基于这些配方的示例场景可以从本指南主要作者 Nik Lever 维护的 GitHub 仓库下载。


This guide is aimed at intermediate to advanced Unity users.  It assumes a 
foundational knowledge of developing a project in Unity, URP, and using HLSL to 
write shaders.

> **中文翻译：** 本指南面向中级到高级 Unity 用户，假设你具备在 Unity 中开发项目、使用 URP 以及使用 HLSL 编写着色器的基础知识。


You’ll get all the ingredients you need to:

> **中文翻译：** 你将获得所需的所有要素来：


- Create an x-ray-like image effect with stencils

> **中文翻译：** 使用模板测试创建类似 X 光的图像效果

- Build a toon and outline shader with Shader Graph

> **中文翻译：** 使用 Shader Graph 构建卡通和轮廓着色器

- Add an ambient occlusion effect with post-processing

> **中文翻译：** 使用后处理添加环境光遮蔽效果

- Use Photoshop and a LUT image to add color grading to your scenes

> **中文翻译：** 使用 Photoshop 和 LUT 图像为场景添加颜色分级

- Produce reflections and refraction, and much more.

> **中文翻译：** 生成反射和折射等更多效果。


It can be useful to reference this cookbook alongside the Introduction to the 
Universal Render Pipeline for advanced Unity creators guide.  There is also a 
series of URP tutorials on Unity’s YouTube channel, providing both general and 
more specialized tips for creating lighting and effects for your games.

> **中文翻译：** 将本烹饪书与《面向高级 Unity 创作者的通用渲染管线入门》指南配合参考会很有用。Unity 的 YouTube 频道上还有一系列 URP 教程，提供了为游戏创建光照和效果的通用和专业技巧。


We hope you have fun creating beautiful effects for your game.

> **中文翻译：** 希望你在为游戏创建美丽效果的过程中获得乐趣。


![Page 4 Image](images/page4_img1.jpeg)


### Author and contributors

> **中文翻译：** 作者与贡献者


Nik Lever, the main author of this e-book, has been creating real-time 3D 
content since the mid-90s and using Unity since 2006.  For over 30 years, he’s 
led the small development company Catalyst Pictures, and has provided courses 
since 2018 with the aim of helping game developers expand their knowledge in 
a rapidly evolving industry.

> **中文翻译：** Nik Lever 是本电子书的主要作者，自上世纪 90 年代中期以来一直在创建实时 3D 内容，并从 2006 年开始使用 Unity。30 多年来，他领导着小型开发公司 Catalyst Pictures，并从 2018 年开始提供课程，旨在帮助游戏开发者在快速发展的行业中拓展知识。


### Unity contributors

> **中文翻译：** Unity 贡献者


Felipe Lira is a senior manager of graphics and the URP.  With over 13 years of 
experience as a software engineer in the games industry, he specializes in 
graphics programming and multiplatform game development.

> **中文翻译：** Felipe Lira 是图形和 URP 的高级经理。他在游戏行业拥有超过 13 年的软件工程师经验，专注于图形编程和多平台游戏开发。


Ali Mohebali is a senior manager on the graphics product management team.  Ali 
has 18 years of experience working in the games industry, and has contributed 
to hit titles such as Fruit Ninja and Jetpack Joyride, both by Halfbrick Studios.

> **中文翻译：** Ali Mohebali 是图形产品管理团队的高级经理。他在游戏行业拥有 18 年的工作经验，曾为 Halfbrick Studios 的《水果忍者》和《疯狂喷气机》等热门作品做出贡献。


Steven Cannavan is a senior development consultant on the Accelerate 
Solutions Games team, specializing in the Scriptable Rendering Pipelines.  He 
has over 15 years of experience in the game development industry.

> **中文翻译：** Steven Cannavan 是加速解决方案游戏团队的高级开发顾问，专注于可编程渲染管线，在游戏开发行业拥有超过 15 年的经验。


This image and the cover image for the e-book are from PRINCIPLES, a sample of what URP can achieve in the hands of experienced developers.  PRINCIPLES is an adventure game 
from COLOPL Creators, the technology brand of COLOPL Inc, who developed the series of Shironeko Project and Quiz RPG: The World of Mystic Wiz.  Experience a deep underworld 
that makes use of Unity’s latest features, including URP, for stunning graphics and immersive 3D sound.  PRINCIPLES is available in the App Store and Google Play).  You can also watch 
an interview with the studio here

> **中文翻译：** 本图片和电子书封面图片来自 PRINCIPLES，这是一个展示 URP 在经验丰富的开发者手中所能实现效果的示例。PRINCIPLES 是 COLOPL Creators 制作的冒险游戏。体验利用 Unity 最新功能（包括 URP）实现精美图形和沉浸式 3D 声音的深层地下世界。可在 App Store 和 Google Play 上获取。


![Page 5 Image](images/page5_img1.jpeg)


---

# GETTING STARTED WITH THIS GUIDE

> **中文翻译：** 本指南入门


You can follow the steps in each recipe to recreate the lighting and visual effects 
by opening a new URP project.  Additionally, you can access the Github page 
that accompanies this guide, which provides you with downloadable sample 
scenes for each recipe.

> **中文翻译：** 你可以按照每个配方中的步骤，通过打开新的 URP 项目来重现光照和视觉效果。此外，你还可以访问本指南配套的 Github 页面，提供每个配方的可下载示例场景。


### Starting a new URP project

> **中文翻译：** 创建新的 URP 项目


**Open a new project using URP via the Unity Hub.  Click New, and verify that the 
Unity version selected at the top of the window is 2022. 2 or newer.  Choose a 
name and location for the project, select the 3D (URP) template, and click 
Create**

> **中文翻译：** 通过 Unity Hub 使用 URP 打开一个新项目。点击 New，验证窗口顶部选择的 Unity 版本为 2022.2 或更新版本。为项目选择名称和位置，选择 3D (URP) 模板，然后点击 Create。


![Creating a new project with the URP template, which might require you to download the template for the first time](images/page6_img1.jpeg)


*Creating a new project with the URP template, which might require you to download the template for the first time*

> **中文翻译：** 使用 URP 模板创建新项目（可能需要首次下载该模板）


![Page 6 Image](images/page6_img2.jpeg)


![This template is empty but has URP and its assets preconfigured and installed.](images/page7_img1.png)


*This template is empty but has URP and its assets preconfigured and installed.*

> **中文翻译：** 此模板为空，但已预配置并安装了 URP 及其资源。


**Go to Edit > Project Settings, and open the Graphics panel.  You’ll see the URP 
Asset from the Scriptable Render Pipeline Settings as the selected SRP.  The 
URP Asset controls the global rendering and Quality settings of a project and 
creates the rendering pipeline instance.  Meanwhile, the rendering pipeline 
instance contains intermediate resources and the render pipeline 
implementation.**

> **中文翻译：** 前往 Edit > Project Settings，打开 Graphics 面板。你将看到可编程渲染管线设置中选中了 URP Asset 作为 SRP。URP Asset 控制项目的全局渲染和质量设置，并创建渲染管线实例。同时渲染管线实例包含中间资源和渲染管线实现。


**UniversalRP-HighFidelity is the default URP Asset selected, but you can switch 
to UniversalRP-Balanced or UniversalRP-Performant**

> **中文翻译：** UniversalRP-HighFidelity 是默认选中的 URP Asset，但你可以切换到 UniversalRP-Balanced 或 UniversalRP-Performant。


**Note: The template ensures that your project is set to use a linear color 
space, which is required for calculating lighting correctly.**

> **中文翻译：** 注意：模板确保项目设置为使用线性色彩空间，这是正确计算光照所必需的。


![The Graphics panel in Project Settings](images/page7_img2.jpeg)


*The Graphics panel in Project Settings*

> **中文翻译：** Project Settings 中的 Graphics 面板


![Page 7 Image](images/page7_img3.jpeg)


![The Github repository, where you can download the project by clicking the green Code button](images/page8_img1.jpeg)


*The Github repository, where you can download the project by clicking the green Code button*

> **中文翻译：** Github 仓库，点击绿色 Code 按钮即可下载项目


**Once the project is unzipped and downloaded, import it from the Unity Hub via 
Open > Add project from disk.**

> **中文翻译：** 项目解压下载后，通过 Unity Hub 的 Open > Add project from disk 导入。


### Importing e-book sample scenes

> **中文翻译：** 导入电子书示例场景


You can clone the repository from here or download the code in a zip file and 
unzip it.

> **中文翻译：** 你可以从此处克隆仓库，或下载 zip 文件并解压。


It’s important that you are working in the same version of the Editor as that used 
for the sample project.  If the Editor versions don’t match, the Hub will show a 
warning message about a missing Editor version.

> **中文翻译：** 确保你使用的编辑器版本与示例项目使用的版本相同，这一点很重要。如果编辑器版本不匹配，Hub 将显示关于缺少编辑器版本的警告消息。


![How to import the sample project from Unity Hub](images/page8_img2.jpeg)


*How to import the sample project from Unity Hub*

> **中文翻译：** 如何从 Unity Hub 导入示例项目


![Each recipe is contained in a folder along with the steps and files referred to in this book.](images/page9_img1.jpeg)


*Each recipe is contained in a folder along with the steps and files referred to in this book.*

> **中文翻译：** 每个配方都包含在一个文件夹中，以及本书中提到的步骤和文件。


![It’s good practice to install the version of the Unity Editor that matches any tutorial project you’re following and/or 
downloading.  Thankfully, this is easy to do via the Unity HUB.](images/page9_img2.jpeg)

> **中文翻译：** 下载。幸运的是，通过 Unity HUB 可以很容易地完成。


*It’s good practice to install the version of the Unity Editor that matches any tutorial project you’re following and/or 

> **中文翻译：** 安装与你跟随和/或下载的教程项目匹配的 Unity 编辑器版本是一个好习惯。

downloading.  Thankfully, this is easy to do via the Unity HUB.*

> **中文翻译：** 下载。幸运的是，通过 Unity HUB 可以很容易地完成。


Once the correct Editor version is installed, you will be able to open the project 
as normal.

> **中文翻译：** 安装了正确的编辑器版本后，你就可以像往常一样打开项目了。


You can install the missing version from the blue button at the bottom right, as 
seen in this image.

> **中文翻译：** 你可以从右下角的蓝色按钮安装缺少的版本，如图所示。


URP has two assets that control the final render, the Universal Renderer Data 
Asset and the URP Asset.  From the former, you can add Renderer Features to be 
injected into any stage of the rendering pipeline, such as:

> **中文翻译：** URP 有两个控制最终渲染的资源：Universal Renderer Data Asset 和 URP Asset。从前者，你可以添加渲染器特性以注入到渲染管线的任何阶段，例如：


- Rendering shadows

> **中文翻译：** 渲染阴影

- Rendering prepasses

> **中文翻译：** 渲染预处理通道

- Rendering G-buffer

> **中文翻译：** 渲染 G 缓冲区

- Rendering Deferred lights

> **中文翻译：** 渲染延迟光照

- Rendering opaques

> **中文翻译：** 渲染不透明物体

- Rendering Skybox

> **中文翻译：** 渲染天空盒

- Rendering transparents

> **中文翻译：** 渲染透明物体

- Rendering post-processing

> **中文翻译：** 渲染后处理


Renderer features provide you with ample opportunity to experiment with 
lighting and effects.  This section will focus on Stencils, using only the bare 
minimum of required code.

> **中文翻译：** 渲染器特性为你提供了充足的机会来实验光照和效果。本节将重点介绍模板测试，仅使用最少量的必要代码。


**To work along, open the sample scene via Scenes > Renderer Features > 
SmallRoom - Stencil in the Editor.**

> **中文翻译：** 要跟随操作，请在编辑器中通过 Scenes > Renderer Features > SmallRoom - Stencil 打开示例场景。


---

# STENCILS

> **中文翻译：** 模板测试


![Page 10 Image](images/page10_img1.jpeg)


In the Made with Unity game TUNIC (created by Andrew Shouldice, TUNIC Team, 22nd Century Toys LLC, and Isometricorp Games Ltd. , published by Finji), the main character’s 
silhouette is drawn when props are blocking him.  This effect can be achieved with Renderer Features in URP.  It’s also explained in this video tutorial.  Stencils in action: As the magnifying 
glass moves over the desk, it can see through to reveal what is in the drawers.

> **中文翻译：** 在 Unity 制作的游戏 TUNIC 中，当道具遮挡主角时会绘制主角的轮廓。这个效果可以通过 URP 中的渲染器特性来实现。模板测试实战：当放大镜移到桌面上方时，它可以透视揭示抽屉里的内容。


![Stencils in action: As the magnifying glass moves over the desk, it can see through to reveal what is in the drawers.](images/page11_img1.jpeg)


*Stencils in action: As the magnifying glass moves over the desk, it can see through to reveal what is in the drawers.*

> **中文翻译：** 模板测试实战：当放大镜移到桌面上方时，它可以透视揭示抽屉里的内容。


**As the above image shows, the aim in this example is to convert the lens of the 
magnifying glass so it allows you to see through the desk, like an X-ray image.  
The approach uses a combination of Layer Masks, shaders, and Renderer 
Features.  The first step is to change the material used by the lens, in this case a 
material called MaskMat with a shader called Custom/StencilMask**

> **中文翻译：** 如上图所示，本例目标是将放大镜的镜片转换为可以透视桌面的效果，类似 X 光图像。该方法使用了图层遮罩、着色器和渲染器特性的组合。第一步是更改镜片使用的材质，即名为 MaskMat 的材质，使用名为 Custom/StencilMask 的着色器。


![Page 11 Image](images/page11_img2.jpeg)


```hlsl
Shader "Custom/StencilMask"
{
  Properties{}
SubShader{
Tags {
"RenderType" = "Opaque"
}
Pass {
ZWrite Off
HLSLPROGRAM
#pragma vertex vert
            #pragma fragment frag
#include "Packages/com.unity.render-pipelines.
universal/ShaderLibrary/Core.hlsl"
struct Attributes
            {
                float4 positionOS   : POSITION;
            };
struct Varyings
            {
                float4 positionHCS  : SV_POSITION;
            };
Varyings vert(Attributes IN)
            {
                Varyings OUT;
OUT.positionHCS = TransformObjectToHClip(IN.
positionOS.xyz);
return OUT;
            }
half4 frag() : SV_Target
            {
                return (half4)0;
            }
ENDHLSL
}
}
}
```


Notice that Custom/StencilMask has the command ZWrite Off.  In most cases, 
if you set ZWrite Off for an object, it will disappear as the render order of the 
object is changed and is rendered before the scene.  If you change its render 
queue index to a higher value than Geometry, then it will reappear.  For this 
example, it’s been left at 2000, the Geometry value.

> **中文翻译：** 注意 Custom/StencilMask 有 ZWrite Off 命令。在大多数情况下，如果为对象设置 ZWrite Off，它会消失，因为对象的渲染顺序改变了。如果将渲染队列索引更改为高于 Geometry 的值，它就会重新出现。本例中保持在 2000（Geometry 值）。


The only action you want the lens to perform is to write a value to the Stencil 
buffer.  Since you need to consider the stencil writes and not the output of the 
shader to the color buffer, you can disable the color writes, ColorMask 0.  This 
is a slightly optimized approach, especially if you want this to work with the 
Deferred Rendering path as the scene would be rendered before the lens mask.

> **中文翻译：** 你希望镜片执行的唯一操作是向模板缓冲区写入一个值。由于你需要考虑模板写入而不是着色器对颜色缓冲区的输出，可以通过 ColorMask 0 禁用颜色写入。这是一种稍微优化的方法，特别适用于延迟渲染路径。


**This example uses two custom layers, Mask and SeeThrough.  The lens is in the 
Mask layer, while the desk, but not its children, is in the SeeThrough layer.**

> **中文翻译：** 本示例使用两个自定义图层：Mask 和 SeeThrough。镜片在 Mask 图层中，桌子（不包括其子对象）在 SeeThrough 图层中。


**This scene uses the Renderer Data object named See Through Settings_
Renderer, located in the same folder as the scene file, materials, and shader: 
Scenes > Renderer Feature Stencils.  The script attached to the Main Camera, 
Auto Load Pipeline Asset, ensures this is set as the Scriptable Render Pipeline 
Asset in Project Settings > Graphics.  Now let’s check the settings for this asset.**

> **中文翻译：** 此场景使用名为 See Through Settings_Renderer 的 Renderer Data 对象，位于与场景文件、材质和着色器相同的文件夹中。附加到 Main Camera 的 Auto Load Pipeline Asset 脚本确保将其设置为可编程渲染管线资源。


![Pipeline Asset set for the Main Camera > Auto Load Pipeline Asset script](images/page13_img1.jpeg)


*Pipeline Asset set for the Main Camera > Auto Load Pipeline Asset script*

> **中文翻译：** 为 Main Camera > Auto Load Pipeline Asset 脚本设置的管线资源


**Select the SeeThrough Settings_Renderer via Scenes > Renderer Feature 
Stencils.  The first setting changed from the default is the Opaque Layer Mask.  
Note that this excludes Mask and SeeThrough.**

> **中文翻译：** 通过 Scenes > Renderer Feature Stencils 选择 SeeThrough Settings_Renderer。从默认值更改的第一个设置是 Opaque Layer Mask，注意这排除了 Mask 和 SeeThrough。


![Changing the Opaque Layer Mask in the See Through Settings_Renderer](images/page13_img2.jpeg)


*Changing the Opaque Layer Mask in the See Through Settings_Renderer*

> **中文翻译：** 在 See Through Settings_Renderer 中更改 Opaque Layer Mask


**In the Renderer Features list in the Inspector, there are two Render Objects 
features named Mask and SeeThrough.  If you disable the SeeThrough option, 
the desk disappears.  This happens because, as part of a filtered-out layer that’s 
using the Opaque Layer Mask, it’s not a part of the default render – it only gets 
rendered because of the Render Objects feature.**

> **中文翻译：** 在检视面板的渲染器特性列表中，有两个名为 Mask 和 SeeThrough 的 Render Objects 特性。如果禁用 SeeThrough 选项，桌子会消失。这是因为作为被过滤掉的图层，它不属于默认渲染。


![Settings for Mask (Render Objects)](images/page14_img1.png)


*Settings for Mask (Render Objects)*

> **中文翻译：** Mask（Render Objects）的设置


**The image above shows that Mask is set to use the Event 
BeforeRenderingOpaques and be filtered so it only works on rendered pixels in 
the Mask Layer.  In the Overrides panel, the Stencil option is enabled. The value it 
will save to the buffer is 1.  To make sure this write happens, the Compare 
Function is set to Always, and Pass is set to Replace so it always replaces the 
existing value.  Fail and Z Fail are set to Keep.**

> **中文翻译：** 上图显示 Mask 设置为使用 BeforeRenderingOpaques 事件，并过滤仅作用于 Mask 图层中的已渲染像素。在 Overrides 面板中启用了 Stencil 选项，保存到缓冲区的值为 1。Compare Function 设置为 Always，Pass 设置为 Replace。


**URP will attempt to render the Mask Layer.  Since no override material is set, it 
will use the materials defined by the objects in this Mask Layer, which is just the 
lens with the MaskMat material and the StencilMask shader.  Setting Compare 
Function to Always and Pass to Replace ensures that the Stencil buffer is 
wherever the lens is in vision, with the value for each pixel set to 1.**

> **中文翻译：** URP 将尝试渲染 Mask 图层。由于未设置覆盖材质，将使用此图层中对象定义的材质。将 Compare Function 设为 Always、Pass 设为 Replace 确保模板缓冲区在镜片可见的任何位置都被设置为 1。


![The settings for See Through (Render Objects)](images/page15_img1.png)


*The settings for See Through (Render Objects)*

> **中文翻译：** See Through（Render Objects）的设置


**Let’s look at the second Render Objects Renderer Feature (shown above).  This 
is set to use the Event AfterRenderingOpaques, meaning it will apply after the 
Stencil buffer has been set.  Its Layer Mask is set to SeeThrough and Value set 
to 1.  If the Value 1 is found, the pixel shouldn’t be rendered.**

> **中文翻译：** 让我们看第二个 Render Objects 渲染器特性。它设置为使用 AfterRenderingOpaques 事件，意味着在模板缓冲区设置之后应用。Layer Mask 设为 SeeThrough，Value 设为 1。如果找到值 1，则不渲染该像素。


**The Compare Function setting is set to Not Equal, while Pass, Fail, and Z Fail are 
all set to Keep.  This Render Objects pass will only read from the Stencil buffer 
but not write to it.  So this pass will render any pixel in the layer See Through, 
where the Stencil buffer does not contain the value 1.  It leaves the default 
render only where the lens is.  Try changing the Compare Function to Equal to 
flip the result so the desk appears in the lens only.**

> **中文翻译：** Compare Function 设为 Not Equal，Pass、Fail 和 Z Fail 都设为 Keep。此通道仅从模板缓冲区读取但不写入。它将渲染 SeeThrough 图层中模板缓冲区不包含值 1 的像素。尝试将 Compare Function 更改为 Equal 以翻转结果。


![The effect of changing the Compare Function to Equal](images/page15_img2.jpeg)


*The effect of changing the Compare Function to Equal*

> **中文翻译：** 将 Compare Function 更改为 Equal 的效果


Renderer Features are a great way to achieve dramatic custom effects.

> **中文翻译：** 渲染器特性是实现戏剧性自定义效果的绝佳方式。


---

# INSTANCING

> **中文翻译：** 实例化


Exchanging data between the CPU and GPU is a major bottleneck in the 
rendering pipeline.  If you have a model that needs to be rendered many times 
using the same geometry and material, then Unity provides some great tools to 
do so, which are covered in this chapter.

> **中文翻译：** 在 CPU 和 GPU 之间交换数据是渲染管线中的主要瓶颈。如果有需要使用相同几何体和材质多次渲染的模型，Unity 提供了出色的工具，本章将介绍这些工具。


**A field full of grass will be used to illustrate the concept of instancing.  It’s far 
from photorealistic but sufficient to illustrate the techniques involved.  You’ll find 
the example in the Scenes > Instancing folder.**

> **中文翻译：** 将使用一片草地来说明实例化的概念。它远非照片级真实，但足以说明所涉及的技术。你可以在 Scenes > Instancing 文件夹中找到示例。


![A field of grass rendered using an SRP Batcher-compatible material](images/page16_img1.jpeg)


*A field of grass rendered using an SRP Batcher-compatible material*

> **中文翻译：** 使用与 SRP 批处理器兼容材质渲染的草地


**Note: Thanks go to the author of the article, “Making Grass in Unity with 
GPU Instancing,” for the assets.**

> **中文翻译：** 注意：感谢文章《在 Unity 中使用 GPU 实例化制作草》的作者提供的资源。


![Page 16 Image](images/page16_img2.jpeg)


The popular Made with Unity game Genshin Impact, by HoYoverse, features a vast open world with lush vegetation.  It runs on all the major platforms, from mobile devices to the latest 
consoles.  This section offers tips on how to recreate a similar grass effect in a performant way.

> **中文翻译：** 使用 Unity 制作的热门游戏《原神》拥有广阔的开放世界和茂盛的植被，可在所有主要平台上运行。本节提供如何以高性能方式重现类似草地效果的技巧。


**To start, you need a single blade of grass and just two triangles, to keep things 
simple.  The UV is set so the base of each grass blade has a V value of 0 and the 
tip a V value of 1.  You can use this to offset the tip vertex to simulate wind.**

> **中文翻译：** 首先，你需要一片草叶和两个三角形。UV 设置为草叶底部 V 值为 0，顶端 V 值为 1。你可以利用这一点偏移顶端顶点以模拟风。


![Grass blade model and UV](images/page17_img1.jpeg)


*Grass blade model and UV*

> **中文翻译：** 草叶模型和 UV


![Page 17 Image](images/page17_img2.jpeg)


![The Grass Wave subgraph](images/page18_img1.jpeg)


*The Grass Wave subgraph*

> **中文翻译：** Grass Wave 子图


Now that you have a method of deforming each blade, it’s time to turn this into a 
complete shader that you can use as the material shader for each blade of 
grass.

> **中文翻译：** 现在你有了变形每片草叶的方法，是时候将其转变为完整着色器，用作每片草叶的材质着色器了。


**Take a look in the folder Scenes > Instancing > 1 - SRP Batcher > SRP Batcher 
Shader.  This is a simple shader, just the Grass Wave subgraph controlling the 
Vertex > Position and a Sample Texture 2D acting as the base color input for the 
fragment shader.**

> **中文翻译：** 查看 Scenes > Instancing > 1 - SRP Batcher > SRP Batcher Shader 中的着色器。这是一个简单的着色器，有 Grass Wave 子图控制 Vertex > Position 和一个 Sample Texture 2D 作为片元着色器的基础颜色输入。


Now, let’s use the following code to populate a field of grass.

> **中文翻译：** 现在，让我们使用以下代码来填充草地。


### SRP Batcher

> **中文翻译：** SRP 批处理器


**Take a look at the Shader Graph subgraph in the folder Scenes > Instancing > 
Common > Grass Wave.  The aim of this is to perturb the X value of the object’s 
vertex based on WindSpeed, WindShiftStrength, and WindStrength.  To ensure 
that all the grass blades behave slightly differently, a Noise node is used in the 
subgraph Perturb Grass.  The vertex Y and Z positions are passed directly to the 
output, but the offset for the X value is processed using a Lerp node.**

> **中文翻译：** 查看 Scenes > Instancing > Common > Grass Wave 中的 Shader Graph 子图。其目的是根据 WindSpeed、WindShiftStrength 和 WindStrength 扰动对象顶点的 X 值。子图 Perturb Grass 中使用了 Noise 节点确保所有草叶行为略有不同。


The T input, which controls the interpolation, comes from the UV’s V value.  At 
the base of the grass blade, this is 0, meaning the result of lerp will be the A 
input to the lerp, which is the modeled position.  The tip of the blade V is 1, 
ensuring that the result of the lerp is the B input, the processed offset.

> **中文翻译：** T 输入（控制插值）来自 UV 的 V 值。在草叶底部为 0，意味着 lerp 的结果为 A 输入（建模位置）。顶端 V 为 1，确保结果是 B 输入（处理后的偏移）。


```hlsl
_startPosition = -_fieldSize / 2.0f;
_cellSize = new Vector2(_fieldSize.x / GrassDensity, _
fieldSize.y / GrassDensity);
var grassEntities = new Vector2[GrassDensity, GrassDensity];
var halfCellSize = _cellSize / 2.0f;
for (var i = 0; i < grassEntities.GetLength(0); i++) {
for (var j = 0; j < grassEntities.GetLength(1); j++) {
```


Looking more closely at this code example you see:

> **中文翻译：** 更仔细地查看此代码示例，你会看到：


- _fieldSize is (40, 40)

> **中文翻译：** _fieldSize 为 (40, 40)

- _startPosition is (-20, -20)

> **中文翻译：** _startPosition 为 (-20, -20)

- GrassDensity is set to 250 in the Github sample

> **中文翻译：** GrassDensity 在 Github 示例中设为 250

- cellSize is (0. 16, 0. 16).

> **中文翻译：** cellSize 为 (0.16, 0.16)。

- Two loops are iterated through setting each element of the _

> **中文翻译：** 两个循环遍历设置 _grassEntities 二维数组的每个元素

grassEntities 2D array

> **中文翻译：** grassEntities 二维数组

- Base position for each blade is _startPosition plus the current cell; 

> **中文翻译：** 每片草叶的基础位置为 _startPosition 加当前单元格；然后引入小随机因子

then a small random factor is introduced

> **中文翻译：** 然后引入一个小的随机因子

- _abstractGrassDrawer is a base class for two versions of using the 

> **中文翻译：** _abstractGrassDrawer 是两个版本草填充代码的基类

grass-populating code

> **中文翻译：** 草填充代码


**—
For the initial version, ignore GPU Instancing and see how well 
SRP batcher handles the problem by opening and running the 
scene Scenes > Instancing > 1 - SRP Batcher > 1 - SRP**

> **中文翻译：** 对于初始版本，忽略 GPU 实例化，看看 SRP 批处理器如何处理问题


**—
First, you need to populate the scene with the grass blade model 
Prefab, at each position in the grassEntities 2D Array.  The 
code is in the file Scenes > Instancing > Scripts > 
GameObjectGrassDrawer. cs**

> **中文翻译：** 首先，你需要用草叶模型 Prefab 在 grassEntities 数组的每个位置填充场景。代码在文件 GameObjectGrassDrawer.cs 中。


```hlsl
grassEntities[i, j] =
new Vector2(_cellSize.x * i + _
startPosition.x, 
                                _cellSize.y * j + _
startPosition.y) + 
new Vector2( Random.Range(-halfCellSize.x, halfCellSize.x),
Random.Range(-halfCellSize.y, 
halfCellSize.y));
}
}
_abstractGrassDrawer.Init(grassEntities, _fieldSize);
public override void Init(Vector2[,] grassEntities, Vector2 
fieldSize) {
_grassEntities = new GameObject[grassEntities.GetLength(0),
     grassEntities.GetLength(1)];
for (var i = 0; i < grassEntities.GetLength(0); i++) {
for (var j = 0; j < grassEntities.GetLength(1); 
j++) {
_grassEntities[i, j] = 
Instantiate(_grassPrefab,
     new Vector3(
    grassEntities[i, j].x, 
    0.0f,
```


Here, you iterate over the grassEntities Array using Instantiate to create a 
new GameObject from the assigned Prefab.  It works but dramatically impacts 
the frame rate for the scene.  You can see from the image of the grass field on 
page 15 that the frame rate is a sluggish 22 fps for 62,500 blades, running on a 
2020 iMac with the following specs:

> **中文翻译：** 在这里你遍历 grassEntities 数组，使用 Instantiate 从 Prefab 创建新 GameObject。它能工作但严重影响帧率。62,500 片草叶的帧率仅为 22 fps（2020 iMac）：


- Retina 5K, 27-inch, 2020

> **中文翻译：** Retina 5K，27 英寸，2020 款

- Processor: 3. 8 GHz 8-Core Intel Core i7

> **中文翻译：** 处理器：3.8 GHz 8 核 Intel Core i7

- Memory: 32 GB 2667 MHz DDR4

> **中文翻译：** 内存：32 GB 2667 MHz DDR4

- Startup Disk: Macintosh HD

> **中文翻译：** 启动磁盘：Macintosh HD

- Graphics: AMD Radeon Pro 5500 XT 8 GB

> **中文翻译：** 显卡：AMD Radeon Pro 5500 XT 8 GB


How can you optimize the scene?

> **中文翻译：** 如何优化场景？


**Note: For a non-square terrain, you could create a draw tool saving 
each blade position in a list.  For example, this blog post explains how to 
build a tool to streamline placing objects in the scene every time you 
click in it.**

> **中文翻译：** 注意：对于非方形地形，你可以创建绘制工具将每片草叶位置保存在列表中。


### GPU Instancing

> **中文翻译：** GPU 实例化


**One optimization technique is to enable GPU instancing.  Look at Scenes > 
Instancing > 2 - GPU Instancing > 2 - GPU Instancing from the Github samples 
for an example of this technique.**

> **中文翻译：** 一种优化技术是启用 GPU 实例化。查看 Github 示例中的 Scenes > Instancing > 2 - GPU Instancing。


**A material setting called Enable GPU Instancing instructs the renderer to batch 
any models that use the same material, thereby reducing the number of draw 
calls.  The setting is available in the Advanced Options panel.**

> **中文翻译：** 名为 Enable GPU Instancing 的材质设置指示渲染器对使用相同材质的模型进行批处理，从而减少绘制调用次数。


**The SRP Batcher and GPU Instancing are mutually exclusive.  When using URP, if 
a material is compatible with the SRP Batcher, then SRP Batcher will be used, 
even if Enable GPU Instancing is selected.  A shader created with Shader Graph 
is compatible with SRP Batcher by default.  To disable SRP Batcher compatibility, 
select the Shader Graph that will create the HLSL shader, and click on View 
Generated Shader in the Inspector.**

> **中文翻译：** SRP 批处理器和 GPU 实例化是互斥的。使用 URP 时，如果材质与 SRP 批处理器兼容，即使选中了 GPU Instancing 也会使用 SRP 批处理器。Shader Graph 创建的着色器默认兼容 SRP 批处理器。


```hlsl
grassEntities[i, j].y),
     Quaternion.identity);
}
}
}
```


![Generating an HLSL shader from Shader Graph](images/page21_img1.jpeg)


*Generating an HLSL shader from Shader Graph*

> **中文翻译：** 从 Shader Graph 生成 HLSL 着色器


The shader will be created, placed in the Temp folder, and opened in Visual 
Studio or your chosen code editor.  Change the Shader name to:

> **中文翻译：** 着色器将被创建放置在 Temp 文件夹中。将 Shader 名称更改为：


Shader "Custom/GPU Instancing Shader"

> **中文翻译：** Shader "Custom/GPU Instancing Shader"


Then search for CBUFFER, and comment out the CBUFFER macros:

> **中文翻译：** 然后搜索 CBUFFER，并注释掉 CBUFFER 宏：


```hlsl
// Graph Properties
//CBUFFER_START(UnityPerMaterial)
            float4 _MainTexture_TexelSize;
            half _WindShiftStrength;
            half _WindSpeed;
            half _WindStrength;
//CBUFFER_END
```


Save the shader in Assets.

> **中文翻译：** 将着色器保存在 Assets 中。


![Scripts assigned to the Ground GameObject in the GPU Instancing scene](images/page21_img2.jpeg)


*Scripts assigned to the Ground GameObject in the GPU Instancing scene*

> **中文翻译：** 在 GPU Instancing 场景中分配给 Ground GameObject 的脚本


**Notice the GPU Instancing scene uses the same version of Abstract Grass 
Drawer as the SRP Batcher scene.  The only difference is the 
GameObjectGrassDrawer version in GPU Instancing is assigned a different 
Prefab with a material that uses the GPU Instancing shader.**

> **中文翻译：** 注意 GPU Instancing 场景使用与 SRP 批处理器场景相同版本的 Abstract Grass Drawer。唯一区别是 GPU Instancing 的 GameObjectGrassDrawer 使用了不同 Prefab。


![GPU Instancing Shader is not compatible with SRP Batcher](images/page21_img3.png)


*GPU Instancing Shader is not compatible with SRP Batcher*

> **中文翻译：** GPU Instancing Shader 与 SRP 批处理器不兼容


If you check the GPU Instancing shader in the Inspector, you can see it’s not 
compatible with SRP Batcher.

> **中文翻译：** 如果在检视面板中检查 GPU Instancing 着色器，你可以看到它与 SRP 批处理器不兼容。


Any change to the graph that you used to generate the code will necessitate 
repeating the customization steps:

> **中文翻译：** 对你用来生成代码的图形的任何更改都需要重复自定义步骤：


1.	
View Generated Shader or Regenerate

> **中文翻译：** 1. 查看生成的着色器或重新生成


2.	
Edit the Shader name

> **中文翻译：** 2. 编辑着色器名称


3.	
Comment out the CBUFFER macros

> **中文翻译：** 3. 注释掉 CBUFFER 宏


4.	
Save to Assets

> **中文翻译：** 4. 保存到 Assets


However, after all this work, the testing shows only a marginal improvement over 
SRP Batcher, probably due to being CPU bound.  There has to be a better way.

> **中文翻译：** 然而经过所有这些工作，测试显示与 SRP 批处理器相比仅有边际改进，可能是受 CPU 限制。一定有更好的方法。


### RenderMeshPrimitives

> **中文翻译：** RenderMeshPrimitives


The Unity Graphics API has a number of methods for directly rendering a mesh 
by bypassing the need for a GameObject.  The method used here is 
RenderMeshPrimitives, a feature introduced in Unity LTS 2021.  Prior to that, you 
would have needed to use DrawMeshInstancedProcedural, which is now marked 
as obsolete.

> **中文翻译：** Unity 图形 API 有许多方法可以绕过 GameObject 直接渲染网格。这里使用 RenderMeshPrimitives，是 Unity LTS 2021 引入的功能。


**With RenderMeshPrimitives, you should use a material that sources the 
individual mesh position using a ComputeBuffer.  You can see it in action by 
viewing the scene Scenes > Instancing > 3 - RenderMeshPrimitives > 3 - 
RenderMeshPrimitives.**

> **中文翻译：** 使用 RenderMeshPrimitives 时，应使用通过 ComputeBuffer 获取各个网格位置的材质。


![The instancing scenes in the Project View](images/page22_img1.png)


*The instancing scenes in the Project View*

> **中文翻译：** Project View 中的实例化场景


As you can see from the following image of the grass field, the improvement in 
frame rate is nothing short of a remarkable – 377 fps.  The scenes created with 
SRP Batcher and GPU Instancing were running at around 20 fps.

> **中文翻译：** 从草地图像可以看出，帧率提升堪称显著——377 fps。SRP 批处理器和 GPU 实例化的场景约为 20 fps。


The difference in this case is that the grass field is rendered using a single 
draw call.

> **中文翻译：** 区别在于草地是使用单个绘制调用渲染的。


![Frame Debugger stats for the grass field](images/page23_img1.png)


*Frame Debugger stats for the grass field*

> **中文翻译：** Frame Debugger 中草地的统计数据


![The grass field rendered using RenderMeshPrimitives](images/page23_img2.jpeg)


*The grass field rendered using RenderMeshPrimitives*

> **中文翻译：** 使用 RenderMeshPrimitives 渲染的草地


**You achieve this by making the positions of each blade a Material property.  The 
data to render the blades resides on the GPU, which uses its parallelism to 
render the entire field at an optimal speed.**

> **中文翻译：** 你通过将每片草叶的位置设为材质属性来实现这一点。渲染数据驻留在 GPU 上，GPU 利用并行性以最佳速度渲染整个田野。


**Let’s review the code to generate the positions.  You’ll find it in the 
UpdatePositions method in the file Scenes > Instancing > Scripts > 
InstancedGrassDrawer. cs**

> **中文翻译：** 让我们查看生成位置的代码，在 InstancedGrassDrawer.cs 的 UpdatePositions 方法中。


```hlsl
_positionsCount = _positions.Count;
_positionBuffer?.Release();
if (_positionsCount == 0) return;
_positionBuffer = new ComputeBuffer(_positionsCount, 8);
_positionBuffer.SetData(_positions);
_instanceMaterial.SetBuffer(Shader.
PropertyToID("PositionsBuffer"), _positionBuffer);
```


_positions holds a Vector2 List of grass positions.  If _positionsBuffer 
exists, then you release it.  If you’re unfamiliar with a “?” following a variable, it’s a 
null check, meaning it’s shorthand for:

> **中文翻译：** _positions 持有一个 Vector2 列表。如果 _positionsBuffer 存在则释放它。变量后面的 '?' 是空值检查简写。


```hlsl
if (positionsBuffer != null) _positionsBuffer.Release()
```


![Getting the vertex position from a Compute Buffer](images/page24_img1.jpeg)


*Getting the vertex position from a Compute Buffer*

> **中文翻译：** 从 Compute Buffer 获取顶点位置


**Starting at the bottom, you can see the Space parameter for Grass Mesh vertex 
position is set to World.  But there’s an important code block that needs adding 
whenever you use this technique: A #pragma is required by any meshes 
rendered using RenderMeshPrimitive.  This is done using a custom function.  
Instead of sourcing the function from a file, you add a string:**

> **中文翻译：** 从底部可以看到 Grass Mesh 顶点位置的 Space 参数设为 World。但有一个重要代码块需要添加：使用 RenderMeshPrimitive 渲染的网格需要一个 #pragma，通过自定义函数完成。


```hlsl
#pragma instancing_options procedural:ConfigureProcedural
Out = In;
```


The code method now used by this shader to generate positional values will 
come from a function with the name ConfigureProcedural.  Other than that, 
this Custom Function node simply passes its input, In, to its output, Out.

> **中文翻译：** 此着色器使用名为 ConfigureProcedural 的函数生成位置值。此 Custom Function 节点只是将输入 In 传递到输出 Out。


The heavy lifting is done in the Custom Function called ShaderGraphFunction, 
which is found in the file InstancedPosition, in the same folder as the scene file.

> **中文翻译：** 繁重的工作由名为 ShaderGraphFunction 的 Custom Function 完成，位于与场景文件相同文件夹的 InstancedPosition 文件中。


You create a ComputeBuffer that takes a count parameter and the byte size of 
each item.  A Vector2 contains two floats.  A single float is 32 bits or 4 bytes, 
making two floats 8 bytes.  It’s simple to populate a ComputeBuffer by using 
SetData passing the _positions List.  Now you can use the SetBuffer 
method to copy this to the material.  You’ll access this buffer in the material 
using the name positionsBuffer

> **中文翻译：** 你创建一个 ComputeBuffer，接受 count 参数和每项字节大小。Vector2 包含两个 float（共 8 字节）。使用 SetData 传递 _positions 列表填充 ComputeBuffer，然后用 SetBuffer 方法复制到材质。


**Take a look at the graph in Scenes > Instancing > 3 - RenderMeshPrimitives > 
Instanced Grass Shader**

> **中文翻译：** 查看 Scenes > Instancing > 3 - RenderMeshPrimitives > Instanced Grass Shader 中的图形


```hlsl
#if defined(UNITY_PROCEDURAL_INSTANCING_ENABLED)
StructuredBuffer<float2> PositionsBuffer;
#endif
float2 position;
void ConfigureProcedural () {
#if defined(UNITY_PROCEDURAL_INSTANCING_ENABLED)
position = PositionsBuffer[unity_InstanceID];
#endif
}
void ShaderGraphFunction_float (out float2 PositionOut) {
PositionOut = position;
}
```


The position is set using the ConfigureProcedural method and passed to the 
output using the ShaderGraphFunction for which the script has float and half 
versions.

> **中文翻译：** 位置使用 ConfigureProcedural 方法设置，通过 ShaderGraphFunction 传递到输出，有 float 和 half 版本。


**At this point in the graph, the individual blade location is a float2 with the first 
float being the X value and the second the Z.  A Split node is used to convert this 
into the individual floats, and a Combine node to move the second float to the 
third.  The Split and Combine nodes call the individual floats RGBA not XYZW, but 
by moving G to B, you’re effectively moving Y to Z.  The blade and vertex 
positions are now established, and you can combine these to get the actual 
world position of the vertex.**

> **中文翻译：** 在图形的这个位置，各个草叶位置是一个 float2。使用 Split 节点转换为单独的 float，Combine 节点将第二个移到第三个位置。通过将 G 移到 B，实际上将 Y 移到了 Z。


With this shader ready, you now use it with a material that has the inputs 
WindSpeed, WindStrength, WindShiftStrength, and MainTexture, the same as 
those used by the SRP Batcher and GPU Instancing versions.  The only 
difference is in how the position of each vertex is calculated.  Refer back to the 
script InstancedGrassDrawer.cs to see how to render the grass blades.  The 
variables in the script are initialized in the Init method called by the Awake 
method of the GrassField.cs script.

> **中文翻译：** 准备好着色器后，使用具有 WindSpeed、WindStrength、WindShiftStrength 和 MainTexture 输入的材质。唯一区别在于每个顶点位置的计算方式。


```hlsl
public override void Init(Vector2[,] grassEntities, Vector2 
fieldSize) {
_grassEntities = grassEntities;
_grassBounds = new Bounds(transform.position, 
                        new Vector3(fieldSize.x, 0.0f, 
fieldSize.y));
_positions = new List<Vector2>();
_renderParams = new RenderParams(_instanceMaterial);
_renderParams.worldBounds = _grassBounds;
_renderParams.shadowCastingMode = ShadowCastingMode.Off;
}
```


To use Graphics.RenderMeshPrimitives,you need a RenderParams 
instance.  This is created from the assigned Material, _instanceMaterial.  Two 
other properties are additionally assigned.

> **中文翻译：** 要使用 Graphics.RenderMeshPrimitives，需要一个从材质创建的 RenderParams 实例。另外还分配了两个属性。


The actual rendering is done using the Update callback:

> **中文翻译：** 实际的渲染使用 Update 回调完成：


```csharp
private void Update() {
if (_positionsCount == 0) return;
Graphics.RenderMeshPrimitives(_renderParams, _instanceMesh, 0, 
_positionsCount);
}
```


RenderMeshPrimitives takes four parameters, a RenderParams instance, the 
mesh to render, a submesh index, and a count value identifying how many 
copies to render.  When using the shader, each copy will have a unique unity_
InstanceID, which will have the value 0 to count -1.

> **中文翻译：** RenderMeshPrimitives 接受四个参数：RenderParams 实例、网格、子网格索引和 count 值。每个副本有唯一的 unity_InstanceID（值从 0 到 count-1）。


Rendering using a ComputeBuffer is a fast and fairly simple setup.  By 
manipulating the _positionBuffer, you could mow the grass or blow it away.  
To avoid passing data between the CPU and the GPU, this is best handled with 
a ComputeShader

> **中文翻译：** 使用 ComputeBuffer 渲染是一种快速且简单的设置。通过操作 _positionBuffer 可以割草或吹走。为避免 CPU 和 GPU 间传数据，最好用 ComputeShader。


**More resources**

> **中文翻译：** 更多资源


- Assets for this recipe

> **中文翻译：** 本配方的资源

- Example project using DrawMeshInstancedIndirect

> **中文翻译：** 使用 DrawMeshInstancedIndirect 的示例项目

- GPU Instancing documentation

> **中文翻译：** GPU 实例化文档

- GPU Instancing article from CatLikeCoding

> **中文翻译：** CatLikeCoding 的 GPU 实例化文章

- Using ComputeBuffers for instancing

> **中文翻译：** 使用 ComputeBuffers 进行实例化


---

# TOONANDOUTLINE SHADING

> **中文翻译：** 卡通和轮廓着色


This recipe is based on common ways of creating a toon shader and an outline 
shader.

> **中文翻译：** 此配方基于创建卡通着色器和轮廓着色器的常用方法。


![One scene, three different looks: Standard shading (left), with post-processing (center), and per-material shading (right)](images/page27_img1.jpeg)


*One scene, three different looks: Standard shading (left), with post-processing (center), and per-material shading (right)*

> **中文翻译：** 一个场景，三种不同外观：标准着色（左）、带后处理（中）和按材质着色（右）


Often used together, toon and outline shaders present two distinct challenges.  
The toon shader takes the color that would be created using a URP-compatible 
Lit shader, and ramps the output rather than allowing continuous gradients, 
thereby requiring a custom lighting model.  In this example, it will be created 
using Shader Graph.  However, Shader Graph doesn’t support custom lighting, so 
there’s no node available to directly access the Main and Additional lights.  
Instead, you can leverage a custom node to access these.

> **中文翻译：** 卡通和轮廓着色器通常一起使用，呈现两个不同挑战。卡通着色器获取 Lit 着色器创建的颜色并进行分级输出，需要自定义光照模型。在 Shader Graph 中创建时，需利用自定义节点访问光源。


![Page 27 Image](images/page27_img2.jpeg)


The third-person action-shooter and Made with Unity game Rollerdrome, by Roll7, has a distinctive art direction that makes the game look like a comic book, achieved with cel shading 
techniques.  Don’t miss this interview with the creators.

> **中文翻译：** 第三人称动作射击游戏 Rollerdrome（Roll7 制作）拥有独特的艺术方向，通过赛璐珞着色技术使游戏看起来像漫画书。


![The scene with the simple ramped toon shader](images/page28_img1.jpeg)


*The scene with the simple ramped toon shader*

> **中文翻译：** 使用简单分级卡通着色器的场景


**To see what the shader looks like, go to Scenes > Toon Shading > Simple Toon 
Shading.**

> **中文翻译：** 要查看着色器效果，请前往 Scenes > Toon Shading > Simple Toon Shading。


![Page 28 Image](images/page28_img2.jpeg)


```hlsl
void MainLight_float(float3 WorldPos, out float3 Direction, out 
float3 Color, out float DistanceAtten, out float ShadowAtten)
{
#ifdef SHADERGRAPH_PREVIEW
    Direction = float3(0.5, 0.5, 0);
    Color = 1;
    DistanceAtten = 1;
    ShadowAtten = 1;
#else
float4 shadowCoord = 
TransformWorldToShadowCoord(WorldPos);
Light mainLight = GetMainLight(shadowCoord);
    Direction = mainLight.direction;
    Color = mainLight.color;
    DistanceAtten = mainLight.distanceAttenuation;
#if !defined(_MAIN_LIGHT_SHADOWS) || defined(_RECEIVE_
SHADOWS_OFF)
ShadowAtten = 1.0h;
#else
        ShadowSamplingData shadowSamplingData = 
GetMainLightShadowSamplingData();
        float shadowStrength = GetMainLightShadowStrength();
        ShadowAtten = SampleShadowmap(shadowCoord, TEXTURE2D_
ARGS(_MainLightShadowmapTexture,
        sampler_MainLightShadowmapTexture),
        shadowSamplingData, shadowStrength, false);
    #endif
#endif
}
```


### Toon shader

> **中文翻译：** 卡通着色器


This example only supports the Main light and a textured mesh to keep things 
simple.  No outlining, additional lights, global illumination, or lightmapping is 
included.  These features will be covered later in this chapter.

> **中文翻译：** 此示例仅支持主光源和带纹理的网格，保持简单。不包括轮廓、附加光源、全局光照或光照贴图。


**Let’s start by accessing the Main Light using a custom function, which you’ll find 
in the file HLSL > Custom Lighting. hlsl**

> **中文翻译：** 让我们从使用自定义函数访问主光源开始，可在 HLSL > Custom Lighting.hlsl 文件中找到。


It’s good practice to add a block of code inside a #ifdef SHADERGRAPH_
PREVIEW preprocessor directive that defines the behavior while creating the 
Shader Graph Asset.  This specifies the values to default to in the graph preview 
window.

> **中文翻译：** 在 #ifdef SHADERGRAPH_PREVIEW 预处理器指令内添加代码块是好习惯，定义在创建 Shader Graph 资源时的行为。


**The WorldPos is converted into a shadow coordinate using the function 
TransformWorldToShadowCoord.  The functions used in this code come from 
the Universal Render Pipeline package and are available to custom functions in 
Shader Graph.  When the function GetMainLight is used with a float4, the 
ShadowAttenuation property of the returned light is set.  This is needed in the 
graph that uses this custom function.**

> **中文翻译：** WorldPos 使用 TransformWorldToShadowCoord 转换为阴影坐标。当 GetMainLight 与 float4 一起使用时，返回的光的 ShadowAttenuation 属性被设置。


![Main Light subgraph](images/page30_img1.jpeg)


*Main Light subgraph*

> **中文翻译：** 主光源子图


**The Custom Function node takes a Position node set to Absolute World as its 
only input.  The function returns Direction, Color, DistanceAtten (which remains 
unused), and ShadowAtten.  To allow for self shadowing, you’ll need to get the 
dot product of the light direction and the World normal, and clamp this between 
0 and 1.  You don’t want negative values.**

> **中文翻译：** Custom Function 节点以 Absolute World 的 Position 节点作为输入。函数返回 Direction、Color、DistanceAtten 和 ShadowAtten。获取光方向和世界法线的点积并限制在 0 和 1 之间以允许自阴影。


**Now that you have a way of accessing the Main Light, you can use it to create a 
simple toon shader.  Take a look at Shaders > Simple Toon to see the graph 
(also in image below).**

> **中文翻译：** 现在你有了访问主光源的方法，可以用它创建简单卡通着色器。查看 Shaders > Simple Toon 的图形。


**This code is used in the Main Light subgraph (see image below), which you’ll 
find in the folder Shaders > Subgraphs.  Let’s review it.**

> **中文翻译：** 此代码在主光源子图中使用，位于 Shaders > Subgraphs 文件夹。


![Simple Toon graph](images/page30_img2.jpeg)


*Simple Toon graph*

> **中文翻译：** Simple Toon 图形


**The first node is the Main Light subgraph.  The ShadowAttenuation and 
SelfShadowing outputs are multiplied together.  The trick is to pass this output 
into a Sample Gradient node that works with a ramped gradient, so light levels 
are not smooth, but instead jump in stages based on the gradient.**

> **中文翻译：** 第一个节点是主光源子图。ShadowAttenuation 和 SelfShadowing 输出相乘。技巧是将输出传入 Sample Gradient 节点，使用分级渐变让光照级别分阶段跳跃。


Taking a smoothly changing input and processing it with a gradient is a useful 
technique for a number of shading challenges.  The rest of the graph combines 
light color with the ramped level, then combines this with the sampled texture to 
generate the color to use for the base color.

> **中文翻译：** 获取平滑变化的输入并使用渐变处理是解决许多着色挑战的有用技术。图形的其余部分将光颜色与分级级别组合，然后与纹理组合生成基础颜色。


**The limitation of this simple graph is that it does not take into account global 
illumination and additional lights.  The graph Shaders > Toon Shader has all 
these features and adds an outline effect.  Let’s look at how to access the 
additional lights before covering how to add outlines.**

> **中文翻译：** 此简单图形的限制是不考虑全局光照和附加光源。Shaders > Toon Shader 图形具有所有这些功能并添加了轮廓效果。


**Once again, a custom function is required, which is in the same HLSL file as the 
one for the Main Light, HLSL > CustomLighting. hlsl:**

> **中文翻译：** 再次需要自定义函数，与主光源的函数在同一 HLSL 文件中：HLSL > CustomLighting.hlsl


```hlsl
void AdditionalLights_float(float3 SpecColor, float Smoothness, 
float3 WorldPosition, float3 WorldNormal, float3 WorldView, out 
float3 Diffuse, out float3 Specular)
{
    float3 diffuseColor = 0;
    float3 specularColor = 0;
#ifndef SHADERGRAPH_PREVIEW
    Smoothness = exp2(10 * Smoothness + 1);
    WorldNormal = normalize(WorldNormal);
    WorldView = SafeNormalize(WorldView);
    int pixelLightCount = GetAdditionalLightsCount();
    for (int i = 0; i < pixelLightCount; ++i)
    {
        Light light = GetAdditionalLight(i, WorldPosition);
        half3 attenuatedLightColor = light.color * (light.
distanceAttenuation * light.shadowAttenuation);
        diffuseColor += LightingLambert(attenuatedLightColor, 
light.direction, WorldNormal);
        specularColor += LightingSpecular(attenuatedLightColor, 
light.direction, WorldNormal, WorldView, float4(SpecColor, 0), 
Smoothness);
    }
#endif
Diffuse = diffuseColor;
    Specular = specularColor;
}
```


The code requires several inputs: Specular Color, a Smoothness float, the 
WorldPosition, WorldNormal, and WorldView direction.  It outputs a combined 
Diffuse Color and Specular Color.  It does this by iterating over each additional 
light and accumulating the diffuseColor using the LightingLambert function.  
This is the simplest lighting model using only the light direction and the 
WorldNormal.  The specularColor is accumulated using the LightingSpecular 
function.

> **中文翻译：** 代码需要多个输入：Specular Color、Smoothness、WorldPosition、WorldNormal 和 WorldView 方向。它通过遍历每个附加光源，使用 LightingLambert 和 LightingSpecular 函数累积漫射和镜面反射颜色。


![Additional lights contribution to the Toon Shader Graph](images/page32_img1.jpeg)


*Additional lights contribution to the Toon Shader Graph*

> **中文翻译：** 附加光源对卡通 Shader Graph 的贡献


The image above shows how this code is used.  The Diffuse level is adjusted 
using a ramp.  This displays another useful trick.  Converting the colorspace from 
RGB to HSV and scaling the V or B component is similar to adjusting the light 
level, then you convert back to RGB.

> **中文翻译：** 上图显示了此代码的使用方式。漫射级别使用分级调整。从 RGB 转 HSV 并缩放 V 分量类似于调整光照级别，然后转回 RGB。


The complete Toon graph is worth a closer study because it displays many 
useful techniques to use in your own custom shaders.

> **中文翻译：** 完整的 Toon 图形值得深入研究，因为它展示了许多可在自定义着色器中使用的有用技术。


### Outline

> **中文翻译：** 轮廓


**The simplest technique for adding outlines is to add a second pass that only 
renders back-facing polygons and uses a vertex shader that moves the vertex a 
small amount along the vertex normal.  This shader is included in the Github 
samples via Shaders > VertexOutline; its graph is shown here:**

> **中文翻译：** 添加轮廓的最简单技术是添加第二个仅渲染背面多边形的通道，使用沿顶点法线偏移顶点的顶点着色器。此着色器在 Github 的 Shaders > VertexOutline 中。


![An outline shader using a back-facing vertex shift technique](images/page32_img2.jpeg)


*An outline shader using a back-facing vertex shift technique*

> **中文翻译：** 使用背面顶点偏移技术的轮廓着色器


**The Normal Vector node, with Space set to Object, is fed into a Multiply node.  
This is multiplied by Thickness value for the material.  The output from this is 
added to the Object Position, moving the vertex position slightly out from the 
object modeled location.  This is the input to the Vertex Position property.  The 
shader property Universal > Render Face is set to Back using the panel in 
Graph Inspector > Graph Settings.  A shader graph allows a single pass only so 
to add this to the render you need to add a second material using the 
GameObject Inspector.**

> **中文翻译：** Normal Vector 节点（Space 设为 Object）输入到 Multiply 节点，与 Thickness 值相乘。输出添加到 Object Position。着色器属性 Render Face 设为 Back。着色器图形仅允许单个通道，因此需要添加第二个材质。


![Adding a second material](images/page33_img1.jpeg)


*Adding a second material*

> **中文翻译：** 添加第二个材质


**The scene in Scenes > Toon Shading > Simple Toon Shading shows the second 
material being used.  View the material VertexOutline in the same folder, in the 
Inspector, and set Thickness to 0. 01.**

> **中文翻译：** Scenes > Toon Shading > Simple Toon Shading 中的场景显示了第二个材质的使用。将 Thickness 设为 0.01。


A more sophisticated technique uses edge detection, which is illustrated in the 
following two variations that sample either the depth or normal textures, or both, 
in a number of places to look for sharp differences indicating an edge.  The 
depth texture is supplied by using the Inspector for the URP Asset.  Checking 
this means a texture called _CameraDepthTexture is created with depth 
information stored in the red channel.

> **中文翻译：** 更复杂的技术使用边缘检测，采样深度或法线纹理在多个位置查找急剧差异。深度纹理通过 URP Asset 检视面板提供，创建名为 _CameraDepthTexture 的纹理。


![Creating _CameraDepthTexture](images/page33_img2.jpeg)


*Creating _CameraDepthTexture*

> **中文翻译：** 创建 _CameraDepthTexture


**The HLSL script used by the Toon Shader graph for edge detection also scans 
the normals.  How do you get the normal information? You’ll need to use a 
Renderer Feature.  Take a look at Renderer Features > DepthNormalsFeature.
cs, and notice this is set as a Renderer Feature for Toon Shading Settings_
Renderer.  This Renderer Feature saves the normal information to the texture 
named _CameraDepthNormalsTexture.**

> **中文翻译：** Toon Shader 图形的 HLSL 脚本还扫描法线。通过渲染器特性 DepthNormalsFeature.cs 获取法线信息，保存到 _CameraDepthNormalsTexture 纹理。


![The _CameraDepthNormalsTexture created by theDepthNormalsFeature Renderer Feature](images/page33_img3.jpeg)


*The _CameraDepthNormalsTexture created by theDepthNormalsFeature Renderer Feature*

> **中文翻译：** 由 DepthNormalsFeature 渲染器特性创建的 _CameraDepthNormalsTexture


**Now that you have these two textures, generating the outline requires scanning 
both images at left, right, up, and down of the current UV position.  You can see 
the code used in the Toon Shader graph by looking at the file HLSL > Outline.
hlsl:**

> **中文翻译：** 现在有了这两个纹理，生成轮廓需要在当前 UV 位置的左、右、上、下扫描两个图像。代码在 HLSL > Outline.hlsl 中。


```hlsl
void OutlineObject_float(float2 UV, float OutlineThickness, 
float DepthSensitivity, float NormalsSensitivity, out float 
Out)
{
    float halfScaleFloor = floor(OutlineThickness * 0.5);
    float halfScaleCeil = ceil(OutlineThickness * 0.5);
float2 uvSamples[4];
    float depthSamples[4];
    float3 normalSamples[4];
uvSamples[0] = UV - float2(_CameraDepthTexture_TexelSize.x, 
_CameraDepthTexture_TexelSize.y) * halfScaleFloor;
    uvSamples[1] = UV + float2(_CameraDepthTexture_TexelSize.x, 
_CameraDepthTexture_TexelSize.y) * halfScaleCeil;
    uvSamples[2] = UV + float2(_CameraDepthTexture_TexelSize.x 
* halfScaleCeil, -_CameraDepthTexture_TexelSize.y * 
halfScaleFloor);
    uvSamples[3] = UV + float2(-_CameraDepthTexture_
TexelSize.x * halfScaleFloor, _CameraDepthTexture_TexelSize.y * 
halfScaleCeil);
for(int i = 0; i < 4 ; i++)
    {
        depthSamples[i] = SAMPLE_TEXTURE2D(_CameraDepthTexture, 
sampler_CameraDepthTexture, uvSamples[i]).r;
        normalSamples[i] = DecodeNormal(SAMPLE_TEXTURE2D(_
CameraDepthNormalsTexture, sampler_CameraDepthNormalsTexture, 
uvSamples[i]));
    }
// Depth
    float depthFiniteDifference0 = depthSamples[1] - 
depthSamples[0];
    float depthFiniteDifference1 = depthSamples[3] - 
depthSamples[2];
    float edgeDepth = sqrt(pow(depthFiniteDifference0, 2) + 
pow(depthFiniteDifference1, 2)) * 100;
    float depthThreshold = (1/DepthSensitivity) * 
depthSamples[0];
    edgeDepth = edgeDepth > depthThreshold ? 1 : 0;
// Normals
    float3 normalFiniteDifference0 = normalSamples[1] - 
normalSamples[0];
    float3 normalFiniteDifference1 = normalSamples[3] - 
normalSamples[2];
    float edgeNormal = sqrt(dot(normalFiniteDifference0, 
normalFiniteDifference0) + dot(normalFiniteDifference1, 
normalFiniteDifference1));
```


```hlsl
edgeNormal = edgeNormal > (1/NormalsSensitivity) ? 1 : 0;
float edge = max(edgeDepth, edgeNormal);
    Out = edge;
}
```


**Notice how the uvSamples array is created by adding or subtracting a float2 
value from the current UV position, which is one input to the function.  The size 
of the offset from the input UV is based on the OutlineThickness property.**

> **中文翻译：** uvSamples 数组通过在当前 UV 位置上加减 float2 值来创建。偏移大小基于 OutlineThickness 属性。


You build up an array of depthSamples and normalSamples by sampling the 
textures _CameraDepthTexture and _CameraDepthNormalsTexture respectively.  
Then, for both the depth and normal, you get the difference0 by subtracting the 
0th item in each generated samples array from the first (depthSamples[1] 

> **中文翻译：** 通过采样 _CameraDepthTexture 和 _CameraDepthNormalsTexture 构建 depthSamples 和 normalSamples 数组。

- depthSamples[0]) and the difference1 by subtracting the second item from 

> **中文翻译：** depthSamples[0]）和 difference1 通过将第二项从第三项中减去获得。这些是对角线方向的差异。

the third.  These are the differences from bottom-left to top-right and from 
bottom-right to top-left.

> **中文翻译：** 第三个。这些是从左下到右上和从右下到左上的差异。


For depthSamples, which are simple floats, you square the differences, add 
them together, get the square root, then test this against a calculated 
depthThreshold based on the reciprocal of the DepthSensitivity input.  For 
normals which are float3 values, instead of squaring each difference, you get 
the dot product of each difference with itself.  The dot product of a vector with 
itself is the square of its magnitude which is exactly what is required.

> **中文翻译：** 对于 depthSamples，对差异取平方、相加、取平方根，然后测试 depthThreshold。对于法线值，获取每个差异与自身的点积。


Finally, the output of the function is the max of either edgeDepth or 
edgeNormal.  This function returns 0 if you show an outline at this pixel, and 1 if 
not.  It can be added to a graph and used to multiply the calculated color.  If the 
function returns 0, then the calculated color will revert to black.

> **中文翻译：** 函数输出是 edgeDepth 或 edgeNormal 的最大值。在边缘像素返回 0，否则返回 1。用于乘以计算的颜色。


**Another approach to this problem is to add a post-processing effect.  Take a look 
at the scene in Scenes > Toon Shading > SobelFilter Shading.  A post-
processing effect works on the rendered output.  The Renderer Feature named 
BlitMaterialFeature is used (located in the Renderer Features folder).  This script 
processes the rendered image using a Blit function.  Optionally, this can take a 
material to use when copying pixels, so rather than simply copying each pixel 
from source to destination, each pixel can be processed and the final color of 
the pixel adjusted.**

> **中文翻译：** 另一种方法是添加后处理效果。查看 Scenes > Toon Shading > SobelFilter Shading。后处理效果作用于渲染输出，使用 BlitMaterialFeature 渲染器特性。


**The material used in this example is SobelFilter, which uses the shader Shaders 
> SobelFilter. shader.  The main work is done using a Sobel filter:**

> **中文翻译：** 此示例使用 SobelFilter 材质，使用 Shaders > SobelFilter.shader。主要工作使用 Sobel 滤波器完成：


```hlsl
float sobel (float2 uv) 
{
float2 delta = float2(_Delta, _Delta);
float hr = 0;
float vt = 0;
```


```hlsl
hr += SampleDepth(uv + float2(-1.0, -1.0) * delta) *  1.0;
hr += SampleDepth(uv + float2( 1.0, -1.0) * delta) * -1.0;
hr += SampleDepth(uv + float2(-1.0,  0.0) * delta) *  2.0;
hr += SampleDepth(uv + float2( 1.0,  0.0) * delta) * -2.0;
hr += SampleDepth(uv + float2(-1.0,  1.0) * delta) *  1.0;
hr += SampleDepth(uv + float2( 1.0,  1.0) * delta) * -1.0;
vt += SampleDepth(uv + float2(-1.0, -1.0) * delta) *  1.0;
vt += SampleDepth(uv + float2( 0.0, -1.0) * delta) *  2.0;
vt += SampleDepth(uv + float2( 1.0, -1.0) * delta) *  1.0;
vt += SampleDepth(uv + float2(-1.0,  1.0) * delta) * -1.0;
vt += SampleDepth(uv + float2( 0.0,  1.0) * delta) * -2.0;
vt += SampleDepth(uv + float2( 1.0,  1.0) * delta) * -1.0;
return sqrt(hr * hr + vt * vt);
}
```


A Sobel filter is a 3x3 matrix that works to analyze each pixel of a rendered 
image.  It gets its name from the digital image researcher, Irwin Sobel.  You scan 
the image both horizontally and vertically, accumulating a value and return the 
square root of the sum of the squares of both passes.  The final color of each 
fragment/pixel is generated using this code:

> **中文翻译：** Sobel 滤波器是 3x3 矩阵，用于分析渲染图像的每个像素。水平和垂直扫描图像，累积值并返回两个通道的平方和的平方根。


```hlsl
half4 frag(Varyings input) : SV_Target
{
float s = pow(1 - saturate(sobel(input.uv)), 50);
half4 col = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, input.
uv);
return col * s  
}
```


The output of Sobel is clamped to between 0 and 1 using the HLSL function 
saturate; subtract this from 1 to invert the value, and raise this to the 50th 
power.  Invert the value, since the Sobel function returns a larger value at an 
edge.  In this case, you want 0 at an edge and 1 away from the edge.  Then you 
sample the rendered image _MainTex, and return the multiple of these two 
values col * s.

> **中文翻译：** Sobel 的输出用 saturate 限制在 0-1 之间；从 1 中减去以反转，并提升到 50 次方。然后采样 _MainTex 并返回乘积 col * s。


**More resources**

> **中文翻译：** 更多资源


- Unity Open Project Github (most of the code from this chapter is from the 

> **中文翻译：** Unity 开源项目 Github（本章大部分代码来自

Open Project)

> **中文翻译：** 开源项目）

- Unity Open Project on YouTube

> **中文翻译：** YouTube 上的 Unity 开源项目

- YouTube tutorials from Ned Makes Games

> **中文翻译：** Ned Makes Games 的 YouTube 教程

- YouTube tutorial about using Unity’s SobelFilter. shader from AE Tuts

> **中文翻译：** AE Tuts 的关于使用 Unity SobelFilter 着色器的 YouTube 教程

- Edge detection using a Sobel filter by Alexander Ameye

> **中文翻译：** Alexander Ameye 的使用 Sobel 滤波器进行边缘检测


---

# AMBIENT OCCLUSION

> **中文翻译：** 环境光遮蔽


![Ambient Occlusion](images/page37_img1.jpeg)


*Ambient Occlusion*

> **中文翻译：** 环境光遮蔽


Ambient Occlusion is a post-processing technique available in versions Unity 
2020. 2 and URP 10. 0 and newer.  The effect darkens creases, holes, 
intersections, and surfaces that are close to one another.  In the real world, such 
areas tend to block out or occlude ambient light, thereby appearing darker.  In 
the previous image, the left side is rendered without Ambient Occlusion and on 
the right, rendered with it.  Notice how the edges around the steps are darkened.

> **中文翻译：** 环境光遮蔽是 Unity 2020.2 和 URP 10.0+ 的后处理技术。效果使褶皱、孔洞、交叉处变暗。在现实中这些区域往往遮蔽环境光。


![Page 37 Image](images/page37_img2.jpeg)


The racing game, Circuit Superstars by Original Fire Games, is a game made with Unity that includes some of the newer URP features, such as SSAO, to ground the cars and models in 
the environment and add depth to the visuals.

> **中文翻译：** 赛车游戏 Circuit Superstars（Original Fire Games 制作）使用了 SSAO 等 URP 新功能，增添视觉深度。


**Note: The SSAO effect is a Renderer Feature and works independently 
from the post-processing effects in URP.  This effect does not depend 
on or interact with Volumes.**

> **中文翻译：** 注意：SSAO 效果是渲染器特性，独立于后处理效果工作，不依赖于 Volume。


**To see it in action, open Scenes > Ambient Occlusion > Ambient Occlusion.  
This scene is a low polygon city environment available as a free asset on the 
Unity Asset Store.**

> **中文翻译：** 要查看实际效果，打开 Scenes > Ambient Occlusion > Ambient Occlusion，这是一个低多边形城市环境。


**The scene uses the URP Asset named Ambient_Occlusion_URP_Settings.  This 
is loaded automatically when you open the scene via the 
AutoLoadPipelineAsset script attached to Scene > Main Camera.  The URP 
Asset uses the Ambient_Occlusion_URP_Settings_Renderer.**

> **中文翻译：** 场景使用 Ambient_Occlusion_URP_Settings URP Asset，通过 AutoLoadPipelineAsset 脚本自动加载。


**To add SSAO to your scene, view the Universal Renderer Data asset in the 
Inspector, and click on Add Renderer Feature.  In the options drop-down menu, 
select Screen Space Ambient Occlusion.**

> **中文翻译：** 要添加 SSAO，在 Universal Renderer Data 检视面板点击 Add Renderer Feature，选择 Screen Space Ambient Occlusion。


URP implements the real-time Screen Space Ambient Occlusion (SSAO) effect 
as a Renderer Feature.  The pass code it uses can be viewed here

> **中文翻译：** URP 将 SSAO 效果实现为渲染器特性。其通道代码可在此处查看。


![Page 38 Image](images/page38_img1.jpeg)


![Adding a SSAO Renderer Feature](images/page39_img1.jpeg)


*Adding a SSAO Renderer Feature*

> **中文翻译：** 添加 SSAO 渲染器特性


Having added a SSAO Renderer Feature, you can now control the result via the 
Inspector.  Let’s look at the available properties.

> **中文翻译：** 添加 SSAO 后，可通过检视面板控制结果。让我们看看可用属性。


![SSAO options](images/page39_img2.png)


*SSAO options*

> **中文翻译：** SSAO 选项


### Downsample

> **中文翻译：** 降采样


Selecting this halves the resolution of the processing in both the X and Y 
directions.  Since this effectively reduces the number of pixels to process by 
75%, it also reduces GPU load significantly but results in an effect with fewer 
details.

> **中文翻译：** 选择此项将 X 和 Y 方向分辨率减半，有效减少 75% 待处理像素，显著降低 GPU 负载但细节较少。


### After Opaque

> **中文翻译：** 不透明之后


This option affects the look of the final render, but it comes with performance 
implications:

> **中文翻译：** 此选项影响最终渲染外观，但带来性能影响：


**—
If disabled: SSAO has a Depth or Depth Normals prepass (see the Source 
option below).  The SSAO is then calculated after them and applied in the 
DrawOpaques pass when doing the lighting calculations.  It gives a better-
looking Ambient Occlusion, and the user can control the Direct Lighting 
Strength value for SSAO, but it has a negative impact on performance.**

> **中文翻译：** 如果禁用：SSAO 有深度或深度法线预通道。然后在光照计算中应用。用户可控制 Direct Lighting Strength 值但影响性能。


**Note: You want to also be able to render Depth + Normals in the Render 
Opaque pass so you can fully skip any prepass with that option enabled 
to save performance.**

> **中文翻译：** 注意：你还希望能在 Render Opaque 通道中渲染 Depth + Normals 以跳过预通道节省性能。


**—
If enabled: SSAO requires a Depth Normals if After Opaque is selected.  If 
Depth is selected, then it either gets the depth from Depth prepass, if that 
was made, or a CopyDepth pass done after rendering opaques.  The SSAO 
is then added on top of everything after the DrawOpaques pass, instead 
of being part of the lighting calculations.  The benefit here is that a prepass 
can be skipped, which can help performance.**

> **中文翻译：** 如果启用：选择 After Opaque 时 SSAO 需要 Depth Normals。SSAO 在 DrawOpaques 通道之后添加。好处是可跳过预通道。


### Source

> **中文翻译：** 源


This option selects the source of the normal vector values.  The SSAO Renderer 
Feature uses normal vectors for calculating how exposed each point on a 
surface is to ambient lighting.

> **中文翻译：** 此选项选择法向量值的来源。SSAO 使用法向量计算表面上每点对环境光照的暴露程度。


**Available choices for Source:**

> **中文翻译：** Source 的可用选项：


**—
Depth Normals: SSAO uses the normal texture generated by the 
DepthNormals pass.  This option lets Unity make use of a more accurate 
normal texture.**

> **中文翻译：** Depth Normals：使用 DepthNormals 通道生成的法线纹理，更精确。


**—
Depth: SSAO reconstructs the normal vectors using the depth texture 
instead.  Use this option only if you want to avoid using the DepthNormals 
pass block in your custom shaders.  Selecting this option enables the 
Normal Quality property.**

> **中文翻译：** Depth：使用深度纹理重建法向量。仅当希望避免 DepthNormals 通道块时使用。选择此项启用 Normal Quality 属性。


When switching between these two options, there might be a variation in 
performance, which depends on the target platform and the application.  In a 
wide range of applications the difference in performance is small.  In most cases, 
Depth Normals produces a better visual look.

> **中文翻译：** 两选项间切换时性能可能不同，取决于平台和应用。大多数情况下 Depth Normals 视觉效果更好。


### Normal Quality

> **中文翻译：** 法线质量


**This is active when the Source property is set to Depth**

> **中文翻译：** 当 Source 设为 Depth 时此项激活。


The options in this property (Low, Medium, and High) determine the number of 
samples of the depth texture that Unity takes when reconstructing the normal 
vector from the depth texture.  The number of samples per quality level are:

> **中文翻译：** 选项（Low、Medium、High）决定 Unity 从深度纹理重建法向量时获取的样本数：


- Low: 1

> **中文翻译：** Low：1

- Medium: 5

> **中文翻译：** Medium：5

- High: 9

> **中文翻译：** High：9


The performance impact is regarded as medium.

> **中文翻译：** 性能影响被认为是中等的。


![Two variations of Direct Lighting Strength: 0. 2 (left) and 0. 9 (right)](images/page41_img1.jpeg)


*Two variations of Direct Lighting Strength: 0. 2 (left) and 0. 9 (right)*

> **中文翻译：** Direct Lighting Strength 的两种变化：0.2（左）和 0.9（右）


### Sample Count

> **中文翻译：** 采样数


For each pixel, the SSAO Renderer Feature takes the number of samples within 
the specified radius to calculate the Ambient Occlusion value.  Increasing this 
value makes the effect smoother and more detailed, but reduces the 
performance.  Doubling the Sample Count value doubles the computational load 
on the GPU.

> **中文翻译：** 对于每个像素，SSAO 在指定半径内获取样本计算环境光遮蔽值。增加此值使效果更平滑但降低性能。


SSAO is another great example of the flexibility of URP.  The number of problems 
that can be addressed using Renderer Features is limited only by your 
imagination.

> **中文翻译：** SSAO 是 URP 灵活性的出色示例。使用渲染器特性可解决的问题数量仅受想象力限制。


**More resources**

> **中文翻译：** 更多资源


- YouTube tutorial from UGuruz

> **中文翻译：** UGuruz 的 YouTube 教程

- Ambient Occlusion documentation

> **中文翻译：** 环境光遮蔽文档

- Assets used in recipe (thanks to Marcelo Barrio)

> **中文翻译：** 配方中使用的资源（感谢 Marcelo Barrio）


### Intensity

> **中文翻译：** 强度


This controls the strength of the darkening.

> **中文翻译：** 控制变暗的强度。


### Radius

> **中文翻译：** 半径


This property controls how many samples of the normal texture are taken 
around the current pixel.  Larger values have a significant impact on 
performance, so keep them as low as possible.  The radius value is scaled based 
on the distance from the camera to the object that is being rendered at the 
target pixel.

> **中文翻译：** 此属性控制在当前像素周围获取多少法线纹理样本。较大值对性能影响大，半径值根据相机到对象距离缩放。


### Direct Lighting Strength

> **中文翻译：** 直接光照强度


**This property is dependent on the After Opaque option being disabled since it 
relies on being handled when lighting calculations are being done.  It affects the 
strength of Ambient Occlusion where direct light hits.**

> **中文翻译：** 此属性依赖于 After Opaque 被禁用。影响直接光照照射处环境光遮蔽的强度。


---

# DECALS

> **中文翻译：** 贴花


**Decals are a great way to add overlays to a surface.  They are often used to add 
visuals such as bullet holes or tire treads to the game environment as the player 
interacts with the scene.  As you can see from the steps in the following image, 
the decal wraps around a mesh.  You’ll find the scene file and assets for this 
recipe in the folder Scenes > Decals**

> **中文翻译：** 贴花是向表面添加叠加效果的好方法，常用于弹孔或轮胎痕迹等。贴花环绕在网格上。


![Decals added to a simple scene](images/page42_img1.jpeg)


*Decals added to a simple scene*

> **中文翻译：** 添加到简单场景中的贴花


**Decals are rendered in a scene using a Renderer Feature.  If you look at Decals_
URP_Settings_Renderer from the recipe folder you’ll see that the Decals 
Renderer Feature is added.  As usual, the AutoLoadPipelineAsset.cs script 
attached to the Main Camera ensures the correct pipeline asset is used when 
you load the scene.**

> **中文翻译：** 贴花使用渲染器特性渲染。Decals_URP_Settings_Renderer 中添加了 Decals 渲染器特性。


![Page 42 Image](images/page42_img2.jpeg)


![The Decal option in the Add Renderer dropdown](images/page43_img1.jpeg)


*The Decal option in the Add Renderer dropdown*

> **中文翻译：** Add Renderer 下拉菜单中的 Decal 选项


**To add a decal to a scene when working in the Editor, right-click the Hierarchy 
window, and select Create > Rendering > URP Decal Projector**

> **中文翻译：** 在编辑器中向场景添加贴花：右键 Hierarchy 窗口，选择 Create > Rendering > URP Decal Projector。


**To add decals to your custom scene, select the Universal Renderer Data asset 
currently being used by the Player for rendering, and in the Inspector, choose 
Decal from the Add Renderer Feature dropdown.**

> **中文翻译：** 要向自定义场景添加贴花，从 Add Renderer Feature 下拉中选择 Decal。


![Creating a URP Decal Projector](images/page43_img2.jpeg)


*Creating a URP Decal Projector*

> **中文翻译：** 创建 URP Decal Projector


![One of many use cases for decals is to project a blob shadow onto a 3D surface, like the character Milo from the game Tinykin, made with Unity by Splashteam.](images/page43_img3.jpeg)


*One of many use cases for decals is to project a blob shadow onto a 3D surface, like the character Milo from the game Tinykin, made with Unity by Splashteam.*

> **中文翻译：** 贴花的用途之一是投射斑点阴影到 3D 表面上，如游戏 Tinykin 中的角色 Milo。


Position and orient a URP Decal Projector in the Editor as you usually would.  A 
Decal Projector uses orthographic projection, so the size of a decal cast on a 
surface is unaffected by the distance of the projector from the surface.  Initially, 
a new Decal Projector will display as a white block.  In addition to the axis 
arrows, you’ll see a white arrow indicating the direction of projection.

> **中文翻译：** Decal Projector 使用正交投影，贴花大小不受投影仪与表面距离影响。新 Decal Projector 显示为白色块。


![A new Decal Projector](images/page44_img1.jpeg)


*A new Decal Projector*

> **中文翻译：** 新的 Decal Projector


### URP Decal Projection properties

> **中文翻译：** URP Decal Projection 属性


**—
Scale Mode: By default, the URP Decal Projection component has Scale 
Mode set to Scale Invariant.  That means the size of the decal is 
determined solely by the Width and Height properties.  Switching to 
Inherit from Hierarchy will combine the GameObject’s Transform Scale 
with the Width and Height properties.**

> **中文翻译：** Scale Mode：默认为 Scale Invariant，贴花大小仅由 Width 和 Height 决定。切换到 Inherit from Hierarchy 将组合 Transform Scale。


**—
Width and Height: These properties control the size of the decal.**

> **中文翻译：** Width 和 Height：控制贴花大小。


**—
Projection Depth: Sets the depth of the projector bounding box; the 
projector projects decals along the local Z axis.**

> **中文翻译：** Projection Depth：设置投影仪边界框深度，沿局部 Z 轴投影。


**—
Pivot: Sets the offset position of the center of the projector bounding box, 
relative to the origin of the root GameObject.**

> **中文翻译：** Pivot：设置投影仪边界框中心相对于根 GameObject 原点的偏移。


**—
Material: Sets the Material to project; the Material must use the Shader 
Graph/Decal (more details about this shortly).**

> **中文翻译：** Material：设置投影材质，必须使用 Shader Graph/Decal。


**—
Tiling and Offset: The tiling and offset values for the Decal Material along 
its UV axes.**

> **中文翻译：** Tiling 和 Offset：贴花材质沿 UV 轴的平铺和偏移值。


**—
Opacity: Lets you specify the opacity value; a value of 0 makes the decal 
fully transparent, a value of 1 makes the decal as opaque, as defined by 
the Material.**

> **中文翻译：** Opacity：不透明度值。0 完全透明，1 完全不透明。


**—
Draw Distance: The distance from the Camera to the decal at which this 
projector stops projecting the decal and URP no longer renders it.**

> **中文翻译：** Draw Distance：从相机到贴花的停止渲染距离。


**—
Start Fade: Sets the distance (via a slider) from the Camera at which the 
projector begins to fade out the decal; values from 0 to 1 represent a 
fraction of the Draw Distance; with a value of 0. 9, Unity starts fading the 
decal out at 90% of the Draw Distance and finishes fading it out at the 
Draw Distance.**

> **中文翻译：** Start Fade：开始淡出的距离比例。值 0.9 表示在 Draw Distance 的 90% 处开始淡出。


**—
Angle Fade: Use the slider to set the fade out range of the decal based on 
the angle between the decal’s backward direction and the vertex normal of 
the receiving surface.**

> **中文翻译：** Angle Fade：根据贴花反向方向与表面法线角度设置淡出范围。


### Creating the Material

> **中文翻译：** 创建材质


A Decal Projector must use a Material that uses the shader Shader Graph/Decal.  
This example uses the Material DecalMat found in the Scene folder.  There is a 
Base Map assigned but no Normal Map; this is useful if you want the 
appearance of a lumpy surface for the decal.

> **中文翻译：** Decal Projector 必须使用 Shader Graph/Decal 着色器的材质。此示例使用 DecalMat 材质。


The Material is assigned to the projector in the Inspector.

> **中文翻译：** 材质在检视面板中分配给投影仪。


![Assigning the URP Decal Projector Material](images/page45_img1.jpeg)


*Assigning the URP Decal Projector Material*

> **中文翻译：** 分配 URP Decal Projector 材质


### Adding a decal with code

> **中文翻译：** 通过代码添加贴花


Although you can add a URP Decal Projector to your scene while developing in 
the Editor, it’s more common to add them as a result of user interaction at 
runtime.  You can create a Prefab to establish the Material, Width, and Height, 
although you can easily update this at runtime in code.  This code example 
focuses on instantiation, positioning, and orientation only.  The complete code to 
add a decal as a result of a mouse press on a Collider can be found in the 
AddDecal. cs script in the recipe folder.

> **中文翻译：** 虽然可以在编辑器中添加 Decal Projector，但更常见的是在运行时通过用户交互添加。可创建 Prefab 建立材质、宽高属性。


```hlsl
void AddDecalProjector(Vector3 pos, Vector3 normal)
{
    GameObject decalProjectorObject = 
Instantiate(decalProjectorPrefab);
// Creates a new material instance for the DecalProjector 
    //if you want individual Decal control over the material
    //DecalProjector decalProjectorComponent = 
decalProjectorObject.GetComponent<DecalProjector>();
```


**This function is called when there is a RaycastHit after a mouse-down event 
over a Collider.  pos is the hit. point and normal the hit. normal.  The Prefab called 
decalProjectorObject is instantiated.  To get the position, you need to move the 
pos Vector3 away from the surface without exceeding the Projection Depth.  
This is achieved by moving the point along the normal.  To orientate the decal, 
you first create a randomized up vector.  To get the necessary rotation to align 
the decal to the surface and rotate a random amount around the normal, use the 
parameters inverse normal and the randomized up vector.**

> **中文翻译：** 当鼠标按下 Collider 后有 RaycastHit 时调用此函数。实例化 Prefab，沿法线移动位置点，创建随机化上方向向量用于旋转。


Decals have many uses in games, and the URP Decal Projector is a great tool in 
your toolbox.

> **中文翻译：** 贴花在游戏中用途广泛，URP Decal Projector 是你工具箱中的出色工具。


```hlsl
//decalProjectorComponent.material = new 
Material(decalProjectorComponent.material);
//Move away from surface
    pos += normal * 0.5f;
Quaternion up = Quaternion.AngleAxis(Random.Range(0, 360), 
Vector3.left);
    Quaternion rot = Quaternion.LookRotation(-normal, 
up.eulerAngles);
decalProjectorObject.transform.SetPositionAndRotation(pos, 
rot);
}
```


![A decal in the Scene View](images/page46_img1.jpeg)


*A decal in the Scene View*

> **中文翻译：** 场景视图中的贴花


**More resources**

> **中文翻译：** 更多资源


- Decal Renderer documentation

> **中文翻译：** Decal Renderer 文档

- YouTube tutorial by Llam Academy

> **中文翻译：** Llam Academy 的 YouTube 教程


---

# WAT E R

> **中文翻译：** 水


![A still from a video showing a simple water shader in motion.](images/page47_img1.jpeg)


*A still from a video showing a simple water shader in motion.*

> **中文翻译：** 展示简单水着色器运动的视频截图。


**To view the final result, open the Water scene in the folder Scenes > Water.  The 
final shader uses two subgraphs, DepthFade and TextureMovement; it’s a good**

> **中文翻译：** 要查看最终结果，打开 Scenes > Water 中的 Water 场景。最终着色器使用两个子图 DepthFade 和 TextureMovement。


This recipe is for making a simple water shader.  It’s created in Shader Graph to 
make the steps more accessible to artists and designers.

> **中文翻译：** 此配方用于制作简单水着色器，在 Shader Graph 中创建，使步骤对美术师和设计师更易理解。


The shader is built in three stages:

> **中文翻译：** 着色器分三个阶段构建：


- Creating the water color

> **中文翻译：** 创建水的颜色

- Moving tiled normal maps to add wavelets to the surface

> **中文翻译：** 移动平铺法线贴图以向表面添加小波纹

- Adding moving displacement to the vertex positions to create a swell 

> **中文翻译：** 为顶点位置添加移动位移以创建波浪效果

effect

> **中文翻译：** 效果


![Page 47 Image](images/page47_img2.jpeg)


**idea to look at them before you review the water shader.  The Water scene uses 
the WaterURPSettings Asset, with the Depth Texture and Opaque Texture 
options enabled.  Note that the Opaque Texture is only required if you add 
further effects not covered in this recipe, such as refraction.**

> **中文翻译：** Water 场景使用 WaterURPSettings Asset，启用了 Depth Texture 和 Opaque Texture。注意 Opaque Texture 仅在添加折射等效果时需要。


![Depth Texture and Opaque Texture selected in the WaterURPSettings asset](images/page48_img1.jpeg)


*Depth Texture and Opaque Texture selected in the WaterURPSettings asset*

> **中文翻译：** WaterURPSettings 资源中选中的 Depth Texture 和 Opaque Texture


### DepthFade subgraph

> **中文翻译：** DepthFade 子图


Water and aquatic vegetation are two important visual elements for creating beautiful open environments in video games.  This image is from the survival game Len’s island, made with 
Unity by Flowstudio.

> **中文翻译：** 水和水生植被是电子游戏中创建美丽开放环境的重要视觉元素。此图来自生存游戏 Len's Island。


![The DepthFade subgraph](images/page48_img2.jpeg)


*The DepthFade subgraph*

> **中文翻译：** DepthFade 子图


![Page 48 Image](images/page48_img3.jpeg)


**The shallow and deep parts of the water each require their own color.  The final 
color of the water will be a blend of these two colors, based on a Depth 
property.  Depth is the distance between the surface of the water and the 
geometry below it.  Since the water shader is set as transparent, opaque 
geometry will already be rendered, and because Depth Texture is selected for 
the URP Settings Asset, the current depth can be read.**

> **中文翻译：** 水的浅处和深处各需自己的颜色。最终颜色基于 Depth 属性混合。由于水着色器设为透明，不透明几何体已渲染，可读取当前深度。


**A Scene Depth node with Sampling set to Eye mode gives the distance from the 
eye to the opaque geometry at the current pixel.  The Screen Position node, 
with Raw selected as the mode of its output value, holds the information about 
rendering the current pixel of water.  A Split node is used since you want the W 
component, which stores the distance from the eye to the current pixel of water.**

> **中文翻译：** Scene Depth 节点（Eye 模式）给出从眼睛到不透明几何体的距离。Screen Position 节点的 W 分量存储从眼睛到当前水像素的距离。


**Subtracting the water distance from the distance of the existing opaque 
geometry gives a guide to the depth of the water, albeit a ray from the eye 
position, not a ray directly down.  Next, a Divide node controls where the edge 
between shallow and deep appears.  The output from this subgraph should be 
between 0 and 1, so you’ll use a Saturate node which acts as a specialized 
Clamp node by always restricting the output between 0 and 1.**

> **中文翻译：** 减去水距离可得深度指南。Divide 节点控制浅深水边缘位置。使用 Saturate 节点将输出限制在 0-1 之间。


### TextureMovement subgraph

> **中文翻译：** TextureMovement 子图


![TextureMovement subgraph](images/page49_img1.jpeg)


*TextureMovement subgraph*

> **中文翻译：** TextureMovement 子图


**The water shader has a number of moving textures that are handled using the 
TextureMovement subgraph.  In this subgraph, a Time node is used as one input 
to a Multiply node.  The input Speed is divided by 100 and forms the second 
input to the Multiply node.  The output from the Multiply node acts as the Offset 
input to a Tiling and Offset node.  The Scale property forms the Tiling input.  
Over time, this simple subgraph will update the UV used by a Sample Texture 
2D node given a Speed and Scale input.**

> **中文翻译：** 水着色器有许多移动纹理，使用 TextureMovement 子图处理。Time 节点与 Speed/100 相乘作为 Offset 输入。Scale 作为 Tiling 输入。随时间更新 UV。


### Water shader

> **中文翻译：** 水着色器


**Now it’s time to create the water shader, based on a Lit Shader Graph, via URP > 
Lit Shader Graph**

> **中文翻译：** 现在创建水着色器，基于 Lit Shader Graph，通过 URP > Lit Shader Graph 创建。


![Page 49 Image](images/page49_img2.jpeg)


![Create > Shader Graph > URP > Lit Shader Graph](images/page50_img1.jpeg)


*Create > Shader Graph > URP > Lit Shader Graph*

> **中文翻译：** Create > Shader Graph > URP > Lit Shader Graph


**Next, you’ll use the Graph Inspector to set the Surface Type**

> **中文翻译：** 接下来使用 Graph Inspector 设置 Surface Type。


![Setting the Surface Type](images/page50_img2.png)


*Setting the Surface Type*

> **中文翻译：** 设置 Surface Type


Now you’ll edit the graph, starting with Color.

> **中文翻译：** 现在编辑图形，从 Color 开始。


![Color and Alpha](images/page51_img1.jpeg)


*Color and Alpha*

> **中文翻译：** 颜色和 Alpha


**Color is handled by adding a DepthFade subgraph.  The subgraph uses a float 
Depth property for control.  If the output goes directly to the Base Color input of 
the Fragment shader, it results in the following image: shallow water is black and 
deeper water white.  The higher the value of Depth, the more the black spreads.  
Black indicates 0 and white 1.**

> **中文翻译：** 颜色通过 DepthFade 子图处理。输出直接到 Base Color 时：浅水为黑色，深水为白色。Depth 值越高黑色越多。


### Color

> **中文翻译：** 颜色


![Plugging the output from DepthFade directly into Fragment > Base Color](images/page51_img2.jpeg)


*Plugging the output from DepthFade directly into Fragment > Base Color*

> **中文翻译：** 将 DepthFade 输出直接插入 Fragment > Base Color


**Instead of linking the DepthFade directly to the Base Color input, it goes to a 
Lerp node.  ShallowWaterColor is input A, replacing the black color, and 
DeepWaterColor is input B, replacing the white.  When setting the alpha for 
these colors make sure the shallow water is more transparent.  The Lerp output 
goes to Fragment > Base Color.  For the Alpha, you’ll use a Split node, linking the 
A output with Fragment > Alpha.  This produces the result seen in the following 
image.**

> **中文翻译：** 不直接链接到 Base Color，而是连到 Lerp 节点。ShallowWaterColor 为 A 输入，DeepWaterColor 为 B 输入。使用 Split 节点的 A 输出链接 Fragment > Alpha。


![Dense mesh and colored water](images/page52_img1.jpeg)


*Dense mesh and colored water*

> **中文翻译：** 密集网格和彩色水


![Controlling the Fragment > Normal](images/page52_img2.jpeg)


*Controlling the Fragment > Normal*

> **中文翻译：** 控制 Fragment > Normal


**Normal maps add moving wavelets to the surface.  The first input property is 
Wave Speed, which is used as the Speed input to a TextureMovement 
subgraph.  Scale is hard set to 50,50, and, via a second TextureMovement node, 
Speed is preprocessed by a Multiply node to be minus half the Wave Speed 
property.**

> **中文翻译：** 法线贴图添加移动小波纹。Wave Speed 用作 TextureMovement 子图的 Speed 输入。Scale 硬设为 50,50。


The actual water is a plane, but to allow for vertex displacement, the mesh has 
many more vertices as the image shows.

> **中文翻译：** 实际的水是平面，但为允许顶点位移，网格有更多顶点。


This simple flat surface is a start but needs more work, namely, normal maps.

> **中文翻译：** 这个简单平面是开始，但需要法线贴图。


### Normal maps

> **中文翻译：** 法线贴图


![Applying different levels of smoothness to the wavelets, left to right: 0, 0. 5, and 1](images/page53_img1.jpeg)


*Applying different levels of smoothness to the wavelets, left to right: 0, 0. 5, and 1*

> **中文翻译：** 对小波纹应用不同平滑度，从左到右：0、0.5 和 1


The next step is to enable vertex displacement to add motion to the water.

> **中文翻译：** 下一步启用顶点位移以向水添加运动。


### Swell

> **中文翻译：** 波浪


**The next step in calculating the normal is to sample the Normal texture twice 
using the UV processed by the two TextureMovement subgraph nodes.  We add 
the two normals together to get the combined effect of the two moving 
textures.  The shader has a Normal Strength float property, which could be used 
as the Strength input to a Normal Strength node.  But you want the wavelets to 
die back nearer to the edge.  To control this, use the DepthFade subgraph node 
with the shader property Edge Distance controlling the spread.  This is used as 
the T input to a Lerp node blending between 0 and Normal Strength.  The output 
of this stage of the graph goes to Fragment > Normal.**

> **中文翻译：** 计算法线的下一步是用两个 TextureMovement 节点处理的 UV 对法线纹理采样两次。用 DepthFade 子图和 Edge Distance 控制波纹在边缘处的衰减。


**Now you have controllable wavelets whose reflective property can be tweaked 
by controlling the Smoothness of the Fragment using a simple float property.  
The following image shows the effect of changing the Smoothness value.**

> **中文翻译：** 现在你有了可控小波纹，通过 Smoothness 调整反射属性。


![Controlling the swell using Gradient Noise](images/page53_img2.jpeg)


*Controlling the swell using Gradient Noise*

> **中文翻译：** 使用 Gradient Noise 控制波浪


**For this step, you’ll use a TextureMovement subgraph node again.  Speed is set 
using the shader float property Swell Speed, and Scale is hard set to 50,50.  This 
acts as the UV input to a Gradient Noise node with Scale hard set to 1.  You use a 
Multiply node to control this value using the shader float property 
Displacement.  The purpose of these nodes is to set a Y value for vertex in 
object space.  Notice the Space parameter of the Position node is set to Object.  
This links with a Split node and then a Combine node; Combine receives the R 
and B values directly from the Split node, with R being Position X and B being 
Position Z.  The G value for Y comes from the Gradient Noise path.  The RGB(3) 
output links to the Vertex > Position.**

> **中文翻译：** 使用 TextureMovement 子图，Speed 用 Swell Speed 设置。通过 Gradient Noise 和 Displacement 设置顶点 Y 值。RGB(3) 输出链接到 Vertex > Position。


If you view the scene in Play mode you can see the swell moving through the 
water, especially at the edges.

> **中文翻译：** 在播放模式下可以看到波浪在水中移动，尤其在边缘处。


![The final result](images/page54_img1.jpeg)


*The final result*

> **中文翻译：** 最终结果


While this recipe forms the basis of a simple water shader, you can enhance it 
using Caustic Reflections, Refraction, and Foam.  See the links below for 
additional guidance.

> **中文翻译：** 此配方构成简单水着色器基础，可通过焦散反射、折射和泡沫增强。


**More information**

> **中文翻译：** 更多信息


- Unity YouTube tutorial

> **中文翻译：** Unity YouTube 教程

- Caustic reflections tutorial by Alan Zucconi

> **中文翻译：** Alan Zucconi 的焦散反射教程

- Stylized water tutorial by Binary Lunar

> **中文翻译：** Binary Lunar 的风格化水教程


---

# LUTFOR

> **中文翻译：** LUT 用于

COLOR GRADING

> **中文翻译：** 颜色分级


![Using Color Lookup to create grading effects](images/page55_img1.jpeg)


*Using Color Lookup to create grading effects*

> **中文翻译：** 使用 Color Lookup 创建分级效果


**If you’ve yet to use the post-processing filters available with URP, you’re in for 
a treat.  This recipe involves using one filter, but the steps employed apply to all 
them.  By default, a new URP scene has post-processing disabled, so make sure 
to enable it via the Camera > Rendering panel.**

> **中文翻译：** 如果还没用过 URP 的后处理滤镜，你会大吃一惊。此配方涉及一个滤镜，但步骤适用于所有滤镜。默认禁用后处理，需通过 Camera > Rendering 启用。


![Select Post Processing in Camera > Rendering](images/page55_img2.jpeg)


*Select Post Processing in Camera > Rendering*

> **中文翻译：** 在 Camera > Rendering 中选择 Post Processing


![Page 55 Image](images/page55_img3.jpeg)


Additionally, you’ll need to enable post-processing in the Universal Renderer 
Data asset.

> **中文翻译：** 此外需要在 Universal Renderer Data 资源中启用后处理。


![Selecting post-processing in the Universal Renderer Data asset](images/page56_img1.jpeg)


*Selecting post-processing in the Universal Renderer Data asset*

> **中文翻译：** 在 Universal Renderer Data 资源中选择后处理


**To apply the filter where the camera is located, add a Global Volume.  Right-click 
the Hierarchy window, and select Volume > Global Volume.**

> **中文翻译：** 要在相机位置应用滤镜，添加 Global Volume。右键 Hierarchy 选择 Volume > Global Volume。


The mystery adventure FPS game Return of the Obra Dinn, made with Unity by Lucas Pope, achieves a unique look and feel thanks to its lo-fi art style and unique color palette that 
could be achieved following this recipe.

> **中文翻译：** 神秘冒险 FPS 游戏 Return of the Obra Dinn（Lucas Pope 制作）通过低保真艺术风格和独特调色板实现独特外观。


![Creating a Global Volume](images/page56_img2.jpeg)


*Creating a Global Volume*

> **中文翻译：** 创建 Global Volume


![Page 56 Image](images/page56_img3.jpeg)


**Select the new GameObject, and create a new Profile by clicking New**

> **中文翻译：** 选择新 GameObject，点击 New 创建新 Profile。


![Creating a new Profile](images/page57_img1.jpeg)


*Creating a new Profile*

> **中文翻译：** 创建新 Profile


**Now you can add an override.  Press the Add Override button, select post-
processing, then choose Color Lookup**

> **中文翻译：** 按 Add Override 按钮，选择 post-processing，然后选择 Color Lookup。


![Adding a Color Lookup post-processing filter](images/page57_img2.jpeg)


*Adding a Color Lookup post-processing filter*

> **中文翻译：** 添加 Color Lookup 后处理滤镜


**Click the All button.  Now you need a LUT (Lookup Table) image texture.  This is 
a strip image that will be used by the filter to change the default rendered 
colors.  You’ll find the image file in Scenes > LUT > NeutralLUT. png, or download 
it using this link.**

> **中文翻译：** 点击 All 按钮。需要一个 LUT 查找表图像纹理。这是滤镜用来更改渲染颜色的条带图像。在 Scenes > LUT > NeutralLUT.png 中找到。


![NeutralLUT. png](images/page57_img3.jpeg)


*NeutralLUT. png*

> **中文翻译：** NeutralLUT.png


**A LUT image must have sRGB (Color Texture) disabled, which you do by 
selecting the image and viewing the Inspector.**

> **中文翻译：** LUT 图像必须禁用 sRGB (Color Texture)，在检视面板中设置。


![Disable sRGB (color Texture) for all LUT textures](images/page58_img1.jpeg)


*Disable sRGB (color Texture) for all LUT textures*

> **中文翻译：** 为所有 LUT 纹理禁用 sRGB (Color Texture)


**Count the blocks in the NeutralLUT image above, and you’ll find there are 32 of 
them.  Alternatively, you can use 16 blocks; whether you choose 32 or 16 blocks, 
ensure the settings for your URP Asset match your choice.  If you choose 32, 
make sure the post-processing panel has LUT size set to 32.  Feel free to 
experiment with the Grading Mode option.**

> **中文翻译：** NeutralLUT 图像有 32 个块。也可以用 16 块，确保 URP Asset 设置匹配。LUT size 设为 32。


![Setting the LUT size](images/page58_img2.png)


*Setting the LUT size*

> **中文翻译：** 设置 LUT 大小


**If you assign NeutralLUT. png as the Lookup Texture using the Color Lookup 
settings panel, you’ll see no change to the rendered image.  The filter uses the 
texture to set a new color.  The code takes the current pixel color and uses this 
to find a texel on the LUT image.  With a neutral LUT image, the texel color will 
be the same as the current pixel color.**

> **中文翻译：** 将 NeutralLUT.png 分配为 Lookup Texture 后不会看到变化。滤镜用纹理设置新颜色——取当前像素颜色在 LUT 上找纹素。中性 LUT 时纹素颜色与原色相同。


The real magic occurs when you process the image you use as the Lookup 
Texture using a paint program, such as Photoshop or Krita (there’s a link under 
More resources, at the end of this section, to a YouTube video explaining how to 
use Krita for color grading).

> **中文翻译：** 真正的魔力在于用 Photoshop 或 Krita 处理 Lookup Texture 图像时发生。


![Assigning the Lookup Texture](images/page58_img3.jpeg)


*Assigning the Lookup Texture*

> **中文翻译：** 分配 Lookup Texture


**Take a screen grab of your scene, and open it in Photoshop.  At the bottom of 
the Layers panel, find the half black/half white circular button.  Select it, and in 
the panel find Gradient Map.  A new color adjustment layer is added.**

> **中文翻译：** 对场景截图并在 Photoshop 中打开。在图层面板底部找到半黑半白圆形按钮，选择 Gradient Map。


![Creating a color adjustment layer](images/page59_img1.jpeg)


*Creating a color adjustment layer*

> **中文翻译：** 创建颜色调整图层


To create a color adjustment layer that results in a high-contrast black-and-
white image, click the Gradient Map drop-down and select Basics, black and 
white.

> **中文翻译：** 要创建高对比度黑白效果，选择 Basics > 黑白渐变。


![Selecting a black and white gradient](images/page59_img2.jpeg)


*Selecting a black and white gradient*

> **中文翻译：** 选择黑白渐变


![Changing the stops to boost the contrast](images/page60_img1.jpeg)


*Changing the stops to boost the contrast*

> **中文翻译：** 更改色标以增强对比度


The screengrab should now look black and white.

> **中文翻译：** 截图现在应为黑白。


To boost the contrast, click the gradient to open a new window.  Use the stops 
to adjust the contrast.

> **中文翻译：** 点击渐变打开新窗口，使用色标调整对比度。


![The effect of the Gradient Map](images/page60_img2.jpeg)


*The effect of the Gradient Map*

> **中文翻译：** Gradient Map 的效果


**Once you have the grading of your choice, you need to apply this layer to the 
NeutralLUT. png file.  Open the file in Photoshop.  Back in the screen grab, 
right-click the adjustment layer, and select Duplicate Layer.  In the new panel, 
select NeutralLUT. png as the Destination > Document.**

> **中文翻译：** 完成分级后，将此图层应用到 NeutralLUT.png。右键调整图层选择 Duplicate Layer，选择 NeutralLUT.png 作为目标文档。


![Duplicating the adjustment layer](images/page60_img3.jpeg)


*Duplicating the adjustment layer*

> **中文翻译：** 复制调整图层


Now the texture looks like this:

> **中文翻译：** 现在纹理看起来像这样：


![B&WLUT. png](images/page61_img1.png)


*B&WLUT. png*

> **中文翻译：** B&WLUT.png


Save it, and drag it to your project’s Assets folder.  Make sure to disable sRGB 
(Color Texture) using the Inspector panel.  The last step is to assign the new LUT 
texture as the Lookup Texture for the Color Lookup filter.

> **中文翻译：** 保存并拖到 Assets 文件夹。禁用 sRGB。最后将新 LUT 纹理分配为 Color Lookup 滤镜的 Lookup Texture。


![Using various LUT textures](images/page61_img2.jpeg)


*Using various LUT textures*

> **中文翻译：** 使用各种 LUT 纹理


Using LUT Textures is an efficient way to create dramatic color grading, and this 
approach can be useful in many games.

> **中文翻译：** 使用 LUT 纹理是创建戏剧性颜色分级的高效方式，在许多游戏中很有用。


**More resources**

> **中文翻译：** 更多资源


- Documentation for post-processing in URP

> **中文翻译：** URP 后处理文档

- YouTube tutorial by PHLEARN

> **中文翻译：** PHLEARN 的 YouTube 教程

- YouTube tutorial by GDQuest

> **中文翻译：** GDQuest 的 YouTube 教程


---

# LIGHTING

> **中文翻译：** 光照


Lighting with URP is similar to using the Built-In Render Pipeline.  The main 
difference is where to find the settings.

> **中文翻译：** URP 的光照与内置渲染管线类似，主要区别在于设置位置。


This section covers related recipes for real-time lighting and shadows, including 
baked and mixed lighting using the GPU Progressive Lightmapper, Light Probes, 
and Reflection Probes.  You’ll pick up enough instruction for a five-course meal.

> **中文翻译：** 本节涵盖实时光照和阴影的配方，包括烘焙和混合光照、光照探针和反射探针。


Before starting, here are some pointers to keep in mind about shaders and color 
space.

> **中文翻译：** 开始前，关于着色器和色彩空间的要点。


### Shaders

> **中文翻译：** 着色器


When using lighting in URP, you have a choice of shaders.  Generally, you 
wouldn’t mix Lit, which uses a Physically Based Rendering (PBR) model, with 
Simple Lit, which uses a Blinn-Phong model.  The following table provides 
descriptions for URP shaders.

> **中文翻译：** URP 中有多种着色器可选。通常不混合使用 Lit（PBR 模型）和 Simple Lit（Blinn-Phong 模型）。下表提供描述。


The choice between a Lit Shader and Simple Lit Shader is largely an artistic 
decision.  It’s easier for artists to get a realistic render using the Lit Shader, but if 
a more stylized render is desired, Simple Lit provides stellar results.

> **中文翻译：** Lit 和 Simple Lit 着色器的选择很大程度上是艺术决定。Lit 更容易获得逼真效果，Simple Lit 适合风格化渲染。


**Shader
Description**

> **中文翻译：** 着色器 / 描述


Complex Lit
This shader has all the features of the Lit Shader.  Select it 
when using the Clear Coat option to give a metallic sheen to 
a car, for example.  The specular reflection is calculated 
twice – once for the base layer, and again to simulate a 
transparent thin layer on top of the base layer.

> **中文翻译：** Complex Lit：具有 Lit 着色器所有功能。使用 Clear Coat 选项可为汽车等添加金属光泽。镜面反射计算两次。


![Page 62 Image](images/page62_img1.jpeg)


| Shader | Description |
| --- | --- |
| Complex Lit | This shader has all the features of the Lit Shader . Select it when using the Clear Coat option to give a metallic sheen to a car, for example . The specular reflection is calculated twice – once for the base layer, and again to simulate a transparent thin layer on top of the base layer . |


![The Unity and URP-made game LEGO® Bricktales by Clockstone immerses players in the world of LEGO, where great lighting plays a huge role in creating its atmosphere and realism of 
the blocks.](images/page63_img1.jpeg)

> **中文翻译：** 这些方块。


*The Unity and URP-made game LEGO® Bricktales by Clockstone immerses players in the world of LEGO, where great lighting plays a huge role in creating its atmosphere and realism of 

> **中文翻译：** LEGO Bricktales（Clockstone 制作）让玩家沉浸在 LEGO 世界中，优秀光照在营造氛围和真实感方面起巨大作用。

the blocks.*

> **中文翻译：** 这些方块。


Lit
The Lit Shader lets you render real-world surfaces, such as 
stone, wood, glass, plastic, and metals, with photorealistic 
quality.  The light levels and reflections look lifelike and react 
across various lighting conditions, from bright sunlight to a 
dark cave.

> **中文翻译：** Lit：以照片级真实质量渲染真实世界表面，如石头、木材、玻璃、塑料和金属。光照和反射在各种条件下逼真反应。


This is the default choice for most materials that use lighting.  
It supports baked, mixed, and real-time lighting, and works 
with Forward or Deferred rendering.

> **中文翻译：** 这是大多数使用光照的材质的默认选择。支持烘焙、混合和实时光照，与前向或延迟渲染一起工作。


It is a physically based shading (PBS) model.  Due to the 
complexity of the shading calculations, it’s best to avoid 
using this shader on low-end mobile hardware.

> **中文翻译：** 它是 PBS 模型。由于着色计算复杂，最好避免在低端移动硬件上使用。


Simple Lit
This shader is not physically based.  It uses a non-energy-
conserving Blinn-Phong shading model and gives a less 
photorealistic result.  Nonetheless, it can provide an excellent 
visual appearance.  It is more suited to use on non-physically 
based projects when targeting low-end mobile devices.

> **中文翻译：** Simple Lit：非物理based，使用 Blinn-Phong 着色模型，效果不那么逼真但视觉外观出色。更适合低端移动设备。


Baked Lit
This shader provides a performance boost for objects that 
don’t need to support real-time lighting, including distant 
static objects that will never be affected by dynamic objects, 
real-time lights, or dynamic shadows.

> **中文翻译：** Baked Lit：为不需要实时光照的对象提供性能提升，包括远距离静态对象。


| Lit | The Lit Shader lets you render real-world surfaces, such as stone, wood, glass, plastic, and metals, with photorealistic quality   The light levels and reflections look lifelike and react across various lighting conditions, from bright sunlight to a dark cave   This is the default choice for most materials that use lighting   It supports baked, mixed, and real-time lighting, and works with Forward or Deferred rendering   It is a physically based shading (PBS) model   Due to the complexity of the shading calculations, it’s best to avoid using this shader on low-end mobile hardware |
| --- | --- |
| Simple Lit | This shader is not physically based . It uses a non-energy- conserving Blinn-Phong shading model and gives a less photorealistic result . Nonetheless, it can provide an excellent visual appearance . It is more suited to use on non-physically based projects when targeting low-end mobile devices . |
| Baked Lit | This shader provides a performance boost for objects that don’t need to support real-time lighting, including distant static objects that will never be affected by dynamic objects, real-time lights, or dynamic shadows . |


![Comparing scenes rendered using different shaders: The top-left image uses the Lit Shader, the top-right, the Simple Lit 
Shader, and the bottom image, the Baked Lit Shader.](images/page64_img1.jpeg)

> **中文翻译：** 比较使用不同着色器渲染的场景：左上 Lit，右上 Simple Lit


*Comparing scenes rendered using different shaders: The top-left image uses the Lit Shader, the top-right, the Simple Lit 

> **中文翻译：** 比较使用不同着色器渲染的场景

Shader, and the bottom image, the Baked Lit Shader.*

> **中文翻译：** 着色器，底部为 Baked Lit 着色器。


### Color Space

> **中文翻译：** 色彩空间


**When setting up lighting for a URP project, you have a choice to work in linear or 
gamma color space.  The former is the default and strongly recommended.  This 
is set using Edit > Project Settings… > Player > Color Space.  A project created 
with the URP 3D template is set to Linear by default.**

> **中文翻译：** 设置光照时可选线性或伽马色彩空间。线性是默认且强烈推荐。通过 Edit > Project Settings > Player > Color Space 设置。


![Setting the Color Space](images/page64_img2.jpeg)


*Setting the Color Space*

> **中文翻译：** 设置色彩空间


The two different color spaces relate to how the human eye responds to light.  
The human eye is more sensitive to bright light, so it doesn’t respond to light 
intensity linearly.  Gamma space shifts the linear values to better represent what 
the human eye can distinguish, however this is not mathematically accurate, so 
as hardware has improved and PBR lighting models are preferred, there has 
been a shift to using a linear color space.

> **中文翻译：** 两种色彩空间与人眼对光的响应有关。人眼对亮光更敏感。伽马空间移位线性值以更好表示人眼能区分的内容，但数学上不准确。


There are situations where you need to use gamma, such as if the target 
hardware is old and doesn't support sRGB formats, but in most cases it is fully 
supported.  There can be artistic reasons to switch to gamma, such as when the 
project is set up for LDR rather than HDR and uses the Simple Lit lighting model 
or Unlit.  In such a case, switching to a gamma color space could be beneficial 
for achieving the target art style.

> **中文翻译：** 某些情况需用伽马，如目标硬件不支持 sRGB。也可出于艺术原因切换，如使用 LDR 和 Simple Lit 时。


LDR or HDR is set using the URP Settings asset, under the Quality section.

> **中文翻译：** LDR 或 HDR 使用 URP Settings 资源在 Quality 部分设置。


![Setting URP to use HDR](images/page65_img1.png)


*Setting URP to use HDR*

> **中文翻译：** 设置 URP 使用 HDR


![Comparison of linear and gamma space lighting with different intensities](images/page65_img2.jpeg)


*Comparison of linear and gamma space lighting with different intensities*

> **中文翻译：** 线性和伽马空间光照在不同强度下的对比


Further reading on gamma and linear color space and the workflows for using 
gamma and linear textures can be found in the documentation.

> **中文翻译：** 关于伽马和线性色彩空间的更多阅读可在文档中找到。


![The diorama scene](images/page65_img3.jpeg)


*The diorama scene*

> **中文翻译：** 立体模型场景


### Real-time Global Illumination and mixed lighting

> **中文翻译：** 实时全局光照和混合光照


The screenshots used for most of this recipe are from the Unity project FPS 
Sample: The Inspection that you can download here.  This sample was made for 
Unity 2020 LTS, but the lighting principles still apply to Unity 2022 LTS.

> **中文翻译：** 大部分截图来自 Unity 项目 FPS Sample: The Inspection。为 Unity 2020 LTS 制作，但光照原理仍适用于 2022 LTS。


**If you open the scene Scenes > Small_Indirect, you’ll see a diorama featuring a 
cave, mechanical arm, and a robot.**

> **中文翻译：** 打开场景 Scenes > Small_Indirect，你将看到洞穴、机械臂和机器人的立体模型。


![Creating a Lighting Settings Asset](images/page66_img1.jpeg)


*Creating a Lighting Settings Asset*

> **中文翻译：** 创建光照设置资源


**The first step to lighting a new scene for URP is to create a new Lighting 
Settings Asset.  Open Window > Rendering > Lighting, click the Scene tab, then 
New Lighting Settings, and give the new asset a name.  The settings that you 
apply in Lighting panels are now saved to it.  Switch between settings by 
switching the Lighting Settings Asset.**

> **中文翻译：** 第一步是创建 Lighting Settings Asset。打开 Window > Rendering > Lighting，点击 Scene > New Lighting Settings。


**Lights are divided into Main Light and Additional Lights in URP.  The Main Light is 
the most significant directional light.  This is either the brightest light or the one 
set via Window > Rendering > Lighting > Environment > Sun Source**

> **中文翻译：** URP 中光源分为主光源和附加光源。主光源是最重要的方向光。通过 Sun Source 设置。


![Light from weapon on cave wall](images/page66_img2.jpeg)


*Light from weapon on cave wall*

> **中文翻译：** 武器光照在洞穴墙壁上


![Setting the Sun Source](images/page67_img1.jpeg)


*Setting the Sun Source*

> **中文翻译：** 设置太阳光源


The Main Light, named the Sun in the diorama scene, is set as light mode Mixed, 
meaning it contributes to both real-time lighting and baked lighting.  If you have 
dynamic objects in the scene, then you need at least one real-time light 
illuminating them so the shadows they cast are updated as they move.  The 
robot’s weapon also features a light, set as Realtime.  It is most noticeable when 
inside the cave.  Play the scene, use the WASD keys to move the robot, and you’ll 
see how it casts shadows from the props in the cave.

> **中文翻译：** 主光源（Sun）设为混合模式，同时贡献于实时和烘焙光照。动态对象需至少一个实时光源。机器人武器有 Realtime 光源。


With URP, lighting settings are adjusted from three places:

> **中文翻译：** 使用 URP，光照设置从三处调整：


**—
Window > Rendering > Lighting: This panel allows you to set lightmapping 
and environment settings, and view real-time and baked lightmaps.**

> **中文翻译：** Window > Rendering > Lighting：设置光照贴图和环境设置，查看实时和烘焙光照贴图。


**—
Light component in the Inspector view: The Light component attached to 
the GameObject that acts as light.  See the following table for details.**

> **中文翻译：** 检视面板中的 Light 组件：附加到光源 GameObject。详见下表。


**—
URP Asset Inspector: This is the principal place for shadow settings.  
Lighting in URP relies heavily on the settings chosen in this Inspector.**

> **中文翻译：** URP Asset 检视面板：阴影设置的主要位置。URP 光照在很大程度上依赖于此处设置。


This table lists the differences between the URP and Built-In Render Pipeline 
Light Inspectors.

> **中文翻译：** 此表列出 URP 和内置渲染管线 Light 检视面板的差异。


**URP Light Inspector 
properties
Description**

> **中文翻译：** URP Light 检视面板属性 / 描述


General

> **中文翻译：** 常规


Type
Spot, Directional, Point, or Area

> **中文翻译：** Type：聚光灯、方向光、点光源或区域光


Mode
Baked, Mixed, or Realtime

> **中文翻译：** Mode：烘焙、混合或实时


Shape

> **中文翻译：** Shape（形状）


Spot
You can control both the inner and outer cone angles for Spot 
lights.

> **中文翻译：** Spot：控制聚光灯的内外锥角。


Area
This is used to control the shape of an Area light.

> **中文翻译：** Area：控制区域光的形状。


| URP Light Inspector  properties | Description |
| --- | --- |
| General |  |
| Type | Spot, Directional, Point, or Area |
| Mode | Baked, Mixed, or Realtime |
| Shape |  |
| Spot | You can control both the inner and outer cone angles for Spot lights . |
| Area | This is used to control the shape of an Area light . |


Emission

> **中文翻译：** Emission（发射）


Light Appearance
Choose between Color or Filter and Temperature.  Color sets 
the emitted light color.  Filter and Temperature use both a color 
(filter) and a temperature to switch between cool and warm 
lighting.

> **中文翻译：** Light Appearance：在 Color 或 Filter and Temperature 间选择。Color 设置发射光颜色。Filter and Temperature 同时使用颜色和温度。


Color
Use the color picker to set the color of the emitted light.

> **中文翻译：** Color：使用拾色器设置发射光颜色。


Intensity
Set the brightness of the light.  The default value for a 
Directional light is 0. 5.  The default value for a Point, Spot, or 
Area (Rectangle or Disc) light is 1.

> **中文翻译：** Intensity：光照强度。


Indirect Multiplier
Use this value to vary the intensity of indirect light.  If you set 
the Indirect Multiplier to a value lower than 1, the bounced 
light becomes dimmer with every bounce.  A value higher than 
1 makes light brighter with each bounce.  This is useful, for 
example, when a dark surface in shadow (such as the interior 
of a cave) needs to be brighter to make detail visible.

> **中文翻译：** Indirect Multiplier：控制间接光照的强度倍数。


Range
Control how far from the GameObject position the light affects 
the render.

> **中文翻译：** Range：控制光源影响渲染的距离。


Rendering

> **中文翻译：** Rendering（渲染）


Render Mode
Auto – decided at runtime by light proximity to camera 
Important – always per-pixel quality Not important – always 
faster per-vertex quality

> **中文翻译：** Render Mode：控制光照的渲染优先级。


Culling Mask
Used to control which layers are affected by the light

> **中文翻译：** Culling Mask：控制哪些图层受光照影响。


Shadows

> **中文翻译：** Shadows（阴影）


Shadow type
No shadows, Soft shadows, or Hard shadows.

> **中文翻译：** Shadow type：无阴影、软阴影或硬阴影。


Baked Shadow 
Radius
If Type is set to Point or Spot and Shadow Type is set to Soft 
Shadows, this property adds some artificial softening to the 
edges of shadows and gives them a more natural look.

> **中文翻译：** Strength、Bias 等属性控制阴影外观和性能。


Light Cookie

> **中文翻译：** Light Cookie：设置光源投射图案的纹理。


Cookie
If a texture is set to use a light cookie and the light type is 
Directional, then a new panel will allow you to control the x 
and y size of the cookie, as well as its offset.  A cookie for a 
Point light must be a cubemap.  URP supports colored cookies.


| Emission |  |
| --- | --- |
| Light Appearance | Choose between Color or Filter and Temperature . Color sets the emitted light color . Filter and Temperature use both a color (filter) and a temperature to switch between cool and warm lighting . |
| Color | Use the color picker to set the color of the emitted light . |
| Intensity | Set the brightness of the light . The default value for a Directional light is 0 .5 . The default value for a Point, Spot, or Area (Rectangle or Disc) light is 1 . |
| Indirect Multiplier | Use this value to vary the intensity of indirect light . If you set the Indirect Multiplier to a value lower than 1, the bounced light becomes dimmer with every bounce . A value higher than 1 makes light brighter with each bounce . This is useful, for example, when a dark surface in shadow (such as the interior of a cave) needs to be brighter to make detail visible . |
| Range | Control how far from the GameObject position the light affects the render . |
| Rendering |  |
| Render Mode | Auto – decided at runtime by light proximity to camera Important – always per-pixel quality Not important – always faster per-vertex quality |
| Culling Mask | Used to control which layers are affected by the light |
| Shadows |  |
| Shadow type | No shadows, Soft shadows, or Hard shadows . |
| Baked Shadow Radius | If Type is set to Point or Spot and Shadow Type is set to Soft Shadows, this property adds some artificial softening to the edges of shadows and gives them a more natural look . |
| Light Cookie |  |
| Cookie | If a texture is set to use a light cookie and the light type is Directional, then a new panel will allow you to control the x and y size of the cookie, as well as its offset . A cookie for a Point light must be a cubemap . URP supports colored cookies . |


---

# SHADOWS

> **中文翻译：** 阴影


![The URP Asset](images/page69_img1.jpeg)


*The URP Asset*

> **中文翻译：** URP Asset


Shadow settings are set using a Renderer Data object and a URP Asset when 
using URP.  You can use these assets to define the fidelity of your shadows.

> **中文翻译：** 阴影在 URP 中有丰富的设置。了解这些设置如何影响视觉质量和性能非常重要。


![Page 69 Image](images/page69_img2.jpeg)


Syberia: The World Before by Microids is another example of a game made with Unity that makes great use of lights and shadows to recreate beautiful architecture and streets in this 
story-driven console and PC game.

> **中文翻译：** 阴影质量取决于多个因素。


### Main Light: Shadow Resolution

> **中文翻译：** 主光源：阴影分辨率


**The Lighting and Shadow groups in the URP Asset are key to setting up 
shadows in your scene.  First, set the Main Light Shadow to Disabled or Per 
Pixel, then go to the checkbox to enable Cast Shadows.  The last setting is the 
resolution of the shadow map.**

> **中文翻译：** 阴影分辨率越高，阴影边缘越清晰但占用更多内存和 GPU 资源。


If you’ve worked with shadows in Unity before, you know that real-time shadows 
require rendering a shadow map that contains the depth of objects from the 
perspective of the light.  The higher the resolution of this shadow map, the 
greater the visual fidelity – though both more processing power and memory are 
required.  Factors that increase shadow processing include:

> **中文翻译：** 阴影分辨率的选择取决于阴影需要覆盖的区域大小和期望的细节级别。


1.	
The number of Shadow Casters rendered in the shadow map – number 
for the Main Light depends on the Shadow Distance (far plane of shadow 
frustum)

> **中文翻译：** 影响阴影质量的因素包括：1. 阴影分辨率


2.	
Shadow Receivers that are visible (you have to encompass them all)

> **中文翻译：** 2. 可见的阴影接收者（你必须包含它们）


3.	
Shadow Cascades splits

> **中文翻译：** 3. 阴影级联分割


4.	
Shadow filtering (Soft Shadows)

> **中文翻译：** 4. 阴影过滤（软阴影）


![Page 70 Image](images/page70_img1.jpeg)


**The highest resolution isn’t always ideal.  For example, the Soft Shadows option 
has the effect of blurring the map.  In the following image of a cartoon-like 
haunted room, you can see that the chair in the foreground casts a shadow on 
the desk drawers that appears too crisp when the resolution is greater than 
1024.**

> **中文翻译：** 不同阴影分辨率下的效果对比。


Setting the Shadow Resolution for the Main Light: The resolution is set to 256 in the top-left image, 1024 in the bottom-
left image, 2048 in the top-right image, and 4096 in the bottom right image.  Middle image 1024

> **中文翻译：** 增加阴影分辨率可以减少阴影边缘的锯齿。


### Main Light: Shadow Max Distance

> **中文翻译：** 主光源：阴影最大距离


![Varying Max Distance for the Main Light Shadow: Top-left image – 10, top-right image – 30, bottom-left image – 60, 
bottom-right image – 400](images/page71_img1.jpeg)

> **中文翻译：** 右下图为 400


*Varying Max Distance for the Main Light Shadow: Top-left image – 10, top-right image – 30, bottom-left image – 60, 

> **中文翻译：** 阴影最大距离决定了阴影渲染的范围。更大距离意味着阴影覆盖更远但每像素质量下降。

bottom-right image – 400*

> **中文翻译：** 右下图为 400


![Page 71 Image](images/page71_img2.jpeg)


**Another important setting for the Main Light Shadow is Max Distance.  This is 
set in scene units.  In the image above, the poles are 10 units apart.  The Max 
Distance varies from 10 to 400 units.  Notice that only the first pole casts a 
shadow, and this is cut short at 10 units from the Camera location.  At 60 units 
(bottom-left image), all shadows are in view – the shadow fidelity is adequate.  
When the Max Distance is much greater than the visible assets, the shadow 
map is being spread over too large an area.  This means that the region in-shot 
has a much lower resolution than required.**

> **中文翻译：** 使用不同最大距离的对比。减小距离可提高近处阴影质量。


The Max Distance property needs to relate directly to what the user can see, as 
well as the units used in the scene.  Aim for the minimum distance that gives 
acceptable shadows (see note below).  If the player only sees shadows from 
dynamic objects 60 units from the Camera, then set Max Distance to 60.  When 
the Lighting Mode for Mixed Lights is set to Shadowmask, the shadows of 
objects beyond Shadow Distance are baked.  If this was a static scene, then you 
would see shadows on all objects, but only dynamic shadows would be drawn 
up to the Shadow Distance.

> **中文翻译：** 建议根据场景需求平衡距离和质量。


**Note: URP only supports Stable Fit Shadow Projection, which relies on 
the user to set up the Max Distance.  The Built-in Render Pipeline 
supports both Stable Fit and Close Fit for the Shadow Projection 
property.  In the latter mode, the bottom-left and -right images would 
have the same quality, as Close Fit reduces the shadow distance plane 
to fit the last caster.  The disadvantage is that, since Close Fit changes 
the shadow frustum “dynamically,” it can cause a shimmer/dancing 
effect in the shadows.**

> **中文翻译：** 阴影距离设置。


### Shadow Cascades

> **中文翻译：** 阴影级联


As assets disappear into the distance due to perspective, it’s convenient to 
decrease Shadow Resolution, thereby devoting more of the shadow map to 
shadows closer to the Camera.  Shadow Cascades can help with this.

> **中文翻译：** 阴影级联将阴影贴图分成多个区域，近处区域获得更高分辨率。


**The images below show the shadow map of the scene with the chair and desk 
in the haunted room, Scenes > Renderer Features Stencil > SmallRoom-
Stencil, that you saw in the first recipe.  The cascade count is 1 in the image to 
the left.  The map takes up the whole area.  In the image to the right, the cascade 
count is 4.  Notice that the map includes four different maps, with each area 
receiving a lower resolution map.**

> **中文翻译：** 级联数越多，不同距离的阴影质量越好，但性能开销也越大。


A cascade count of 1 is likely to give the best result for small scenes like this.  
But if your Max Distance is a large value, then a cascade count of 2 or 3 will give 
better shadows for foreground objects, as these receive a larger proportion of 
the shadow map.  Notice that the chair in the left image is much bigger, resulting 
in a sharper shadow.

> **中文翻译：** 调整级联数可以在不增加总分辨率的情况下改善近处阴影质量。


![Shadow map when cascade count is set to 1 (left image) and 4 (right image)](images/page73_img1.jpeg)


*Shadow map when cascade count is set to 1 (left image) and 4 (right image)*

> **中文翻译：** 级联数为 1（左）和 4（右）时的阴影贴图


![Adjusting the range of a Shadow Cascade](images/page73_img2.jpeg)


*Adjusting the range of a Shadow Cascade*

> **中文翻译：** 调整阴影级联的范围


You can adjust the start and end ranges for each section of the cascade using 
the draggable pointers, or by setting the units in the relevant fields (see the 
image that follows).  Always adjust Max Distance to a value that is a close fit for 
your scene, and choose the slider positions carefully.  If you use metric as the 
working unit, always choose the last cascade to be the distance of the last 
Shadow Caster, at most.

> **中文翻译：** URP Asset 中附加光源可用的设置。


![Settings available for Additional Lights in URP Asset](images/page74_img1.jpeg)


*Settings available for Additional Lights in URP Asset*

> **中文翻译：** URP Asset 中附加光源的可用设置


**Having sorted the shadows for the Main Light, it’s time to move on to Additional 
Lights Mode.  Enable additional lights to cast shadows by setting the Additional 
Lights Mode for the URP Asset to Per Pixel.  While the mode can be set to 
Disabled, Per Vertex, or Per Pixel (see image above), only the latter works with 
shadows.**

> **中文翻译：** 附加光源的阴影分辨率使用分级系统。


**Check the Cast Shadows box.  Then, select the resolution of the Shadow Atlas.  
This is the map that will be used to combine all the maps for every light casting 
shadows.  Bear in mind that a Point light casts six shadow maps, creating a 
cubemap, since it casts light in all directions.  This makes a Point light the most 
demanding performance-wise.  The individual resolution of an additional light 
shadow map is set using a combination of the three Shadow Resolution tiers, 
plus the resolution chosen via the Light Inspector when selecting the light in the 
Hierarchy window.**

> **中文翻译：** 附加光源阴影可选择不同分辨率等级。


![Shadows group in the Light Inspector](images/page74_img2.png)


*Shadows group in the Light Inspector*

> **中文翻译：** Light 检视面板中的 Shadows 组


In the haunted room, one of the projects explored in the e-book Introduction to 
the Universal Render Pipeline for advanced Unity creators, there is a Spot light 
over the mirror and a Point light over the desk.  There are also seven maps.  To fit 
these seven maps onto a 1024px square map, the size of each map needs to be 
256px or smaller.  If you exceed this size, the resolution of shadow maps will 
shrink to fit the atlas, resulting in a warning message in the console.

> **中文翻译：** 阴影贴图数量、图集平铺和大小之间的关系。


### Additional Light shadows

> **中文翻译：** 附加光源阴影


**Number of maps
Atlas tiling
Atlas size (multiply 
shadow tier size by)**

> **中文翻译：** 贴图数量 / 图集平铺 / 图集大小（乘以阴影等级大小）


1
1x1
1

> **中文翻译：** 1 / 1x1 / 1


2–4
2x2
2

> **中文翻译：** 2-4 / 2x2 / 2


5–16
4x4
4

> **中文翻译：** 5-16 / 4x4 / 4


![Setting the Shadow Atlas size based on the number of Additional Lights shadow maps and the tier size chosen per map](images/page75_img1.png)


*Setting the Shadow Atlas size based on the number of Additional Lights shadow maps and the tier size chosen per map*

> **中文翻译：** 根据附加光源阴影贴图数量和每个贴图选择的等级大小设置 Shadow Atlas 大小


*Shadow Atlas for Additional Lights*

> **中文翻译：** 附加光源的 Shadow Atlas


The image above shows the six maps used by the Point light where the 
resolution is set to medium and the tier value to 256px.  The Spot light has a 
resolution set to high, with a tier value of 512px.

> **中文翻译：** 上图显示了 Point 光源使用的六个贴图以及 Spot 光源的分辨率设置。


| Number of maps | Atlas tiling | Atlas size (multiply  shadow tier size by) |
| --- | --- | --- |
| 1 | 1x1 | 1 |
| 2–4 | 2x2 | 2 |
| 5–16 | 4x4 | 4 |


![The scene from FPS Sample: The Inspection by Unity](images/page76_img1.jpeg)


*The scene from FPS Sample: The Inspection by Unity*

> **中文翻译：** 来自 Unity FPS Sample: The Inspection 的场景


**The scene from the FPS Sample project contains largely static geometry.  To 
include the geometry in lightmapping, click the Static box to the right side of 
the Inspector.**

> **中文翻译：** 此场景展示了多个光源及其阴影效果。


![This is a low-polygon version of the haunted room, lit with a Main Directional light, a Point light over the desk, and a Spot light over the mirror.  All lights are real-time and casting 
shadows.](images/page76_img2.jpeg)

> **中文翻译：** 阴影。


*This is a low-polygon version of the haunted room, lit with a Main Directional light, a Point light over the desk, and a Spot light over the mirror.  All lights are real-time and casting 

> **中文翻译：** 包括不同光源类型的阴影比较。

shadows.*

> **中文翻译：** 阴影。


![Including geometry in lightmapping](images/page76_img3.jpeg)


*Including geometry in lightmapping*

> **中文翻译：** 在光照贴图中包含几何体


### Baked lighting

> **中文翻译：** 烘焙光照


Let’s go through the steps using an FPS Sample project by Unity.  The scene 
demonstrates how to use real-time and baked lighting in URP.

> **中文翻译：** 烘焙光照预计算光照并存储在光照贴图中，提供更好的全局光照效果且不影响运行时性能。


![Lightmapping settings](images/page77_img1.png)


*Lightmapping settings*

> **中文翻译：** 光照贴图设置


**Choose the lightmapping settings via Window > Rendering > Lighting > Scene.  
Keep the Lightmap Resolution low while adjusting the settings.  Once you have 
your desired settings, increase the value when generating the final lightmaps.  
Choose Progressive GPU (Preview) to speed up the lightmap generation, if your 
GPU supports it.**

> **中文翻译：** 正确配置光照贴图对获得高质量烘焙光照至关重要。


**Filtering blurs the map to minimize noise.  This can result in gaps in a shadow 
where one object meets another.  Use A-Trous filtering to minimize this artifact.  
See the Progressive Lightmapping documentation for more details on the 
settings available for lightmapping.**

> **中文翻译：** Lightmap Resolution 控制光照贴图的细节程度。更高值意味着更好质量但更长的烘焙时间。


![How filtering affects the shadow between objects](images/page78_img1.jpeg)


*How filtering affects the shadow between objects*

> **中文翻译：** 过滤如何影响物体间的阴影


**Make sure all static geometry has no overlapping UV values, or is generating 
lighting UVs on import.**

> **中文翻译：** 适当的过滤设置可以减少光照贴图中的伪影。


![Generate Lightmap UVs](images/page78_img2.png)


*Generate Lightmap UVs*

> **中文翻译：** Generate Lightmap UVs


**Set Light Mode to Baked or Mixed.  Select the light in the Hierarchy window, 
and use the Inspector.  Mixed Lights will illuminate dynamic objects as well as 
static ones.**

> **中文翻译：** 确保对象的 Lightmap UV 正确生成。


![Set Light Mode to Baked or Mixed](images/page78_img3.jpeg)


*Set Light Mode to Baked or Mixed*

> **中文翻译：** 将 Light Mode 设为 Baked 或 Mixed


**When using Mixed Lights, set the Light Mode to Baked Indirect, Subtractive, or 
Shadowmask via Window > Rendering > Lighting > Scene**

> **中文翻译：** 烘焙光照的场景需要将光源模式正确设置。


**—
Baked Indirect: Only the indirect light contribution will be baked into the 
lightmaps and Light Probes (the bounces of the lights only).  Direct lighting 
and shadows will be real-time.  This is an expensive option and not ideal 
for mobile platforms.  However, it does mean that you get correct shadows 
and direct light for both static and dynamic geometry.**

> **中文翻译：** Mixed 模式允许同一光源同时产生实时和烘焙效果。


**—
Subtractive: Here, you bake the direct lighting from a Directional light set 
to Mixed into the static geometry, and subtract the lighting from shadows 
cast by dynamic geometry.  This results in the static geometry unable to 
cast a shadow on dynamic objects, unless Light Probes are used, which 
can cause unpleasant visual discontinuities.  

> **中文翻译：** Baked 模式的光源不会对动态对象产生效果。

 
URP calculates an estimate of the contribution of the light from the 
Directional Light and subtracts that from the baked Global Illumination.  
The estimate is clamped by the Real-time Shadow Color setting in the 
Environment section of the Lighting window, so the color subtracted is 
never darker than this color.  Choose the minimum color of your subtracted 
value and the original baked color.  This is the most suitable option for 
low-end hardware.**

> **中文翻译：** 选择合适的光照模式取决于场景需求。


**—
Shadowmask: Though similar to Baked Indirect Mode, Shadowmask 
combines both dynamic and baked shadows, rendering shadows at a 
distance.  It does this by using an additional Shadowmask texture and 
storing additional information in the Light Probes.  This provides the 
highest-fidelity shadows, but is also the most expensive option in terms of 
memory use and performance.  Visually, it’s identical to Baked Indirect for 
shots up close.  The difference is apparent when looking in the far 
distance, making it well-suited for open-world scenes.  Due to the 
processing cost, it’s recommended for mid- to high-end hardware only.**

> **中文翻译：** 烘焙光照可以产生非常高质量的光照效果，包括全局光照。


![Baked Indirect Global Illumination](images/page79_img1.jpeg)


*Baked Indirect Global Illumination*

> **中文翻译：** Baked Indirect 全局光照


**Adjust the Lightmap Scale via Asset > Inspector > Lightmapping > Scale In 
Lightmap so that distant objects take up less space on the lightmap.  The 
following image shows the texel size of the background rock lightmap with a 
setting varying from 0. 05 to 0. 5.**

> **中文翻译：** 间接光照的质量受多个参数影响。


![Texel size by scale setting: In the top-left image, texel size is set to 0. 5; in the top-right image, 0. 2; in the bottom-left 
image, 0. 1, and in the bottom-right image, 0. 05.](images/page80_img1.jpeg)

> **中文翻译：** 图像中展示了不同参数值的效果：0.1 和 0.05。


*Texel size by scale setting: In the top-left image, texel size is set to 0. 5; in the top-right image, 0. 2; in the bottom-left 

> **中文翻译：** 调整参数可以平衡质量和烘焙时间。

image, 0. 1, and in the bottom-right image, 0. 05.*

> **中文翻译：** 图像，0.1，以及右下图，0.05。


**Click Generate Lighting to bake.  The baking time depends on the number of 
static objects, the complexity of the meshes, lights set to Mixed or Baked mode, 
and the settings chosen for lightmapping, particularly the Max Lightmap Size 
and the Lightmap Resolution.**

> **中文翻译：** 使用适当的设置可以获得令人满意的烘焙光照效果。


![Generate Lighting to bake](images/page80_img2.png)


*Generate Lighting to bake*

> **中文翻译：** Generate Lighting 进行烘焙


---

# LIGHT PROBES

> **中文翻译：** 光照探针


**It’s recommended to add Light Probes to your scene when using Mixed mode 
lighting.  Light Probes save the light data at a particular position within an 
environment when you bake the lighting by clicking Generate Lighting via 
Window > Rendering > Lighting panel.  This ensures that the illumination of a 
dynamic object moving through an environment reflects the lighting levels used 
by the baked objects.  In a dark area it will be dark, and in a lighter area it will be 
brighter.  Below, you can see the robot character inside and outside of the 
hangar in the FPS Sample: The Inspection**

> **中文翻译：** 光照探针在场景中存储光照信息，动态对象可以利用这些信息获得近似的间接光照效果。


![The robot inside and outside of the cave, with lighting level affected by Light Probes](images/page81_img1.jpeg)


*The robot inside and outside of the cave, with lighting level affected by Light Probes*

> **中文翻译：** 机器人在洞穴内外，光照级别受光照探针影响


**To create Light Probes, right-click in the Hierarchy window, and choose Light > 
Light Probe Group**

> **中文翻译：** 要创建光照探针，右键 Hierarchy 窗口选择 Light > Light Probe Group。


![Page 81 Image](images/page81_img2.jpeg)


![Page 81 Image](images/page81_img3.jpeg)


Slime Rancher 2 by Monomi Park is a colorful, fast-paced first-person adventure game made with Unity using a customized rendering pipeline.  To achieve beautiful lighting in an action 
game, you can combine different lighting techniques like Light Probes for dynamic objects and baking lights for static objects.

> **中文翻译：** 光照探针组需要手动放置在场景中光照变化较大的区域。


![Creating a new GameObject for the Light Probe Group](images/page82_img1.jpeg)


*Creating a new GameObject for the Light Probe Group*

> **中文翻译：** 创建新的光照探针组 GameObject


**Initially, there will be a cube of Light Probes; eight in total.  To view and edit the 
positioning of the Light Probes and add additional ones, select the Light Probe 
Group in the Hierarchy window, and in the Inspector click Light Probe Group > 
Edit Light Probes**

> **中文翻译：** 合理放置光照探针可以大幅改善动态对象的光照效果。


![Add or remove Light Probes and modify their position from the Inspector](images/page82_img2.jpeg)


*Add or remove Light Probes and modify their position from the Inspector*

> **中文翻译：** 在检视面板中添加或移除光照探针并修改位置


![Page 82 Image](images/page82_img3.jpeg)


The Scene view will now be in an editing mode where only Light Probes can be 
selected.  Use the Move tool to move them around.

> **中文翻译：** 确保探针密度在光照变化大的区域更高。


![Moving a Light Probe](images/page83_img1.jpeg)


*Moving a Light Probe*

> **中文翻译：** 移动光照探针


Light Probes should be positioned, first, in an area where a dynamic object 
might move to, and second, where there is a significant change in lighting level.  
When calculating the lighting level for an object, the engine finds a pyramid of 
the nearest Light Probes and uses those to determine an interpolated value for 
the illumination level.

> **中文翻译：** 动态对象使用最近的光照探针进行光照计算。


![The nearest Light Probes for the selected crate](images/page83_img2.jpeg)


*The nearest Light Probes for the selected crate*

> **中文翻译：** 选中木箱最近的光照探针


Positioning Light Probes can be time consuming, but a code-based approach 
such as this one can speed up your editing, especially for a large scene.

> **中文翻译：** 光照探针是让动态对象融入烘焙光照环境的关键技术。


Further details on how a Mesh Renderer works with Light Probes and how to 
adjust the configuration can be found in the documentation

> **中文翻译：** 正确使用光照探针可以大幅提升场景的视觉一致性。


### Reflection Probes

> **中文翻译：** 反射探针


A ray-tracing tool like Maya or Blender can take the time to accurately calculate 
the values for each frame pixel of a reflective surface.  This process takes far too 
long for a real-time renderer, which is why shortcuts are often used.

> **中文翻译：** 反射探针在场景中特定位置捕获环境图像，用于提供准确的反射效果。


Reflections in a real-time renderer use environment maps (prerendered 
cubemaps).  Unity supplies a default map using the SkyManager.  Having a single 
map as the source of reflections from all locations in a scene can lead to 
unconvincing reflections.  Take the example of the robot shown in this section.  If 
the metal parts of this character always reflect the sky, then it will look very 
strange when inside the hangar where the sky is not visible.  This is where 
Reflection Probes are helpful.

> **中文翻译：** 使用场景天空盒作为所有位置的反射来源可能导致不够真实的反射效果。


A Reflection Probe is simply a prerendered cubemap placed at a key position in 
the scene.  You can use several Reflection Probes in a single scene.  As a 
dynamic object moves through the scene, it can select the nearest Reflection 
Probe and use that as the basis of its reflections.  You can also set up the scene 
to blend between probes.

> **中文翻译：** 反射探针是预渲染的立方体贴图，放置在场景关键位置。多个探针可用于同一场景。


**To create a Reflection Probe, right-click the Hierarchy window, and select Light 
> Reflection Probe.**

> **中文翻译：** 动态对象移动时选择最近的反射探针作为反射基础。


![Creating a Reflection Probe](images/page84_img1.jpeg)


*Creating a Reflection Probe*

> **中文翻译：** 创建反射探针


**Then position the probe and adjust its settings.  Once the probe is placed 
correctly and the settings are adjusted, click Bake to generate a cubemap.**

> **中文翻译：** 要创建反射探针，右键 Hierarchy 选择 Light > Reflection Probe。


![Reflection Probe settings](images/page85_img1.jpeg)


*Reflection Probe settings*

> **中文翻译：** 反射探针设置


*The following image shows the two Reflection Probes used in FPS Sample: The 

> **中文翻译：** 下图显示了 FPS Sample: The Inspection 中使用的两个反射探针。

Inspection, one inside the hangar and one outside.*

> **中文翻译：** 一个在机库内，一个在外面。


### Reflection Probe blending

> **中文翻译：** 反射探针混合


**Blending is a great feature of Reflection Probes.  You can enable blending via the 
Renderer Asset Settings panel.**

> **中文翻译：** 混合是反射探针的重要功能，可通过 Renderer Asset Settings 面板启用。


Blending gradually fades out one probe’s cubemap, while fading in the other as 
the reflective object passes from one zone to the other.  This gradual transition 
avoids the situation where a distinctive object suddenly “pops” into the 
reflection as an object crosses the zone boundary.

> **中文翻译：** 混合可在反射对象穿越区域时实现探针间的平滑过渡。


![Each Reflection Probe captures an image of its surroundings in a cubemap texture.](images/page85_img2.jpeg)


*Each Reflection Probe captures an image of its surroundings in a cubemap texture.*

> **中文翻译：** 每个反射探针在立方体贴图纹理中捕获其周围环境的图像。


### Box Projection

> **中文翻译：** 盒体投影


Normally, the reflection cubemap is assumed to be at an infinite distance from 
any given object.  Different angles of the cubemap will be visible as the object 
turns, but it’s not possible for the object to move closer or further away from the 
reflected surroundings.

> **中文翻译：** 盒体投影是一种用于在封闭空间（如房间）中提供更精确反射的技术。


While this works well for outdoor scenes, its limitations show in an indoor scene.  
The interior walls of a room are clearly not an infinite distance away, and the 
reflection of a wall should get larger as the object nears it.

> **中文翻译：** 启用盒体投影后，反射会根据表面位置进行校正，更符合实际环境。


**The Box Projection option enables you to create a reflection cubemap at a finite 
distance from the probe, allowing objects to show reflections of different sizes 
according to their distance from the cubemap’s walls.  The size of the 
surrounding cubemap is determined by the probe’s zone of effect, depending on 
its Box Size property.  For example, with a probe that reflects the interior of a 
room, you should set the size to match the dimensions of the room.**

> **中文翻译：** 正确配置盒体投影的边界可以显著改善室内场景的反射效果。


**More resources**

> **中文翻译：** 更多资源


- Lighting and Lightmapping documentation

> **中文翻译：** 光照和光照贴图文档

- Introduction to lighting and rendering from Unity Learn

> **中文翻译：** Unity Learn 的光照和渲染入门

- The art of lighting game environments by CGCookie

> **中文翻译：** CGCookie 的游戏环境光照艺术

- Real-time lighting in Unity by Brackeys

> **中文翻译：** Brackeys 的 Unity 实时光照

- Harnessing light with the URP and the GPU Lightmapper from Unite Now

> **中文翻译：** Unite Now 的利用 URP 和 GPU 光照贴图器驾驭光照

- Configuring lightmaps from Unity Learn

> **中文翻译：** Unity Learn 的配置光照贴图

- Lighting Settings Asset documentation

> **中文翻译：** Lighting Settings Asset 文档

- Lighting Explorer documentation

> **中文翻译：** Lighting Explorer 文档


---

# SCREENSPACE REFRACTION

> **中文翻译：** 屏幕空间折射


Screen Space refraction uses the current opaque texture created by the render 
pipeline as the source texture to map pixels to the model being rendered.  It can’t 
show models that are not part of the opaque texture.  The method is about 
deforming the UV used to sample the image.

> **中文翻译：** 屏幕空间折射是一种基于屏幕空间技术的效果，可以模拟光线通过透明或半透明材质时的弯曲。


![An example of Screen Space Refraction](images/page87_img1.jpeg)


*An example of Screen Space Refraction*

> **中文翻译：** 屏幕空间折射示例


![Page 87 Image](images/page87_img2.jpeg)


In the indie game Arctico, by the devs Claudio and Antonio, you have to build your base camp and explore a glacier landscape.  The abundant water in the game reflects the surface, 
an effect that can be achieved with Screen Space Reflection.  Screen Space Reflection is used to fake a reflective surface in real-time, while Screen Space Refraction is used to simulate 
transparency and the bending of light as it passes through a medium.

> **中文翻译：** 此技术利用不透明纹理并通过偏移 UV 坐标来模拟折射效果。


**In this recipe, you’ll learn how to use a normal map to create refraction effects 
as well as tint a refraction effect.  The additional tinting seen in the previous 
image is achieved by lerping the calculated pixel color with a Color property.**

> **中文翻译：** 它适用于玻璃、水晶等半透明材质。


**To see the effect in action, take a look at Scenes > Refraction > Refraction.**

> **中文翻译：** 要查看效果，打开 Scenes > Refraction > Refraction。


**The technique requires the opaque texture to be available to the shader.  Find 
the URP Settings Asset currently assigned in Edit > Project Settings… > 
Graphics > Scriptable Render Pipeline Settings.  In the Inspector, make sure 
Opaque Texture is enabled.  If you also enable Opaque Downsampling, you’ll get 
a small performance boost.  It also introduces a small blur to what you see 
through the refractive object, which can improve the visual appearance.**

> **中文翻译：** 场景使用特定的 URP 设置资源。


![Setting Opaque Texture and Opaque Downsampling](images/page88_img1.jpeg)


*Setting Opaque Texture and Opaque Downsampling*

> **中文翻译：** 设置 Opaque Texture 和 Opaque Downsampling


**The first step to creating the shader is to create a new Shader Graph Asset.  
Right-click in the Project window, and select Create > Shader Graph > URP > Lit 
Shader Graph**

> **中文翻译：** 需要在 URP Asset 中启用 Opaque Texture 以支持折射效果。


![Page 88 Image](images/page88_img2.jpeg)


![Creating a new Lit Shader Graph](images/page89_img1.jpeg)


*Creating a new Lit Shader Graph*

> **中文翻译：** 创建新的 Lit Shader Graph


**Create a Material using this shader by selecting the Shader Graph Asset and 
choosing Create > Material.  Apply this Material to the object you want to be 
refractive.**

> **中文翻译：** 折射着色器基于 Lit Shader Graph 创建。


**Now double-click on the Shader Graph Asset to open it.  Create a Scene Color 
node, and connect this to Fragment > Base Color**

> **中文翻译：** 着色器需要访问场景颜色来实现折射效果。


![Using a Scene Color node](images/page89_img2.jpeg)


*Using a Scene Color node*

> **中文翻译：** 使用 Scene Color 节点


**Scene Color only works with transparent materials since it relies on opaque 
objects having been rendered.  In the render pipeline, transparent objects are 
rendered after opaque objects.  Set Graph Inspector > Graph Settings > 
Surface Type to Transparent.**

> **中文翻译：** Scene Color 节点提供当前渲染的不透明场景图像。


The Scene Color node by default uses normalized screen coordinates for the UV 
and so maps the opaque texture to each pixel with lighting affected by the 
smoothness, resulting in the image below.

> **中文翻译：** 通过偏移 UV 坐标可以创建扭曲效果来模拟折射。


![The result of using Scene Color](images/page89_img3.jpeg)


*The result of using Scene Color*

> **中文翻译：** 使用 Scene Color 的结果


**Since the goal is to manipulate the UV used by the Scene Color node, you need 
to override the default UV behavior.  Create a Screen Position node and an Add 
node.  Drag the output of the Screen Position node to input A of the Add node 
and set the B input as [0. 1, 0. 1, 0, 0].**

> **中文翻译：** 折射强度由折射率 (IOR) 控制。


![Adding nodes to control the UV](images/page90_img1.jpeg)


*Adding nodes to control the UV*

> **中文翻译：** 添加节点以控制 UV


Now you’ll see the Opaque Texture offset.

> **中文翻译：** 现在你将看到不透明纹理偏移。


![Opaque Texture offset](images/page90_img2.jpeg)


*Opaque Texture offset*

> **中文翻译：** 不透明纹理偏移


For each rendered pixel, you want the offset to be controlled by the camera’s 
view direction, the normal for the object at the current screen position, and a 
scaling value.  Shader Graph has a node that will calculate refraction given these 
three inputs; it actually has two scaling values, but you’ll only use one.

> **中文翻译：** 折射量基于视角方向和折射率计算。


**You can add a new float property called IOR, short for Index of Refraction for 
scaling.  Set it as a slider, with min 1 and max 6.  For view direction, add a View 
Direction node and link it to a Normalize node to guarantee it’s of unit length.**

> **中文翻译：** 更高的 IOR 值产生更强的折射效果。


![Basic refraction graph](images/page91_img1.jpeg)


*Basic refraction graph*

> **中文翻译：** 基本折射图形


An IOR of 5. 44 will result in the visual effect seen in the following image.

> **中文翻译：** IOR 为 5.44 将产生以下图像所示的视觉效果。


![Basic Screen Space Refraction](images/page91_img2.jpeg)


*Basic Screen Space Refraction*

> **中文翻译：** 基本屏幕空间折射


Add a Normal node set to World Space, and again link it to a Normalize node.  
Create a Refract node, and link the normalized View Direction to the Incident 
input.  Link the normalized Normal to the Refract node Normal input and link the 
IOR property to the IORMedium input.

> **中文翻译：** 可以添加着色阶段来控制折射后的颜色。


At this point, the Refracted output is in World space, but to offset the Screen 
space UV we need it in Tangent space.  Add a Transform node setting the input 
as World and the output as Tangent.  For the type, choose Direction.  Use this as 
the A input to the Add node with Screen Position as the B input.  You get the 
graph you see below.

> **中文翻译：** 通过与颜色相乘可以创建有色玻璃或宝石的效果。


![Adding a tinting stage to the graph](images/page92_img1.jpeg)


*Adding a tinting stage to the graph*

> **中文翻译：** 向图形添加着色阶段


You should now be able to tint the output.

> **中文翻译：** 现在你应该能够给输出着色。


**You can tint the result by adding a Color property.  Add a Lerp node, and use an 
Opacity property set to slider mode, range 0-1, as the T input.  The output from 
Scene Color is set as input A and Color as input B.**

> **中文翻译：** 添加法线贴图可以创建更复杂的折射表面效果。


![A tinted version](images/page92_img2.jpeg)


*A tinted version*

> **中文翻译：** 着色版本


The normal affects the refraction, so a single plane will just get an offset version 
of the Opaque Texture.

> **中文翻译：** 法线贴图增加了表面细节，使折射效果更加真实。


*A tinted version*

> **中文翻译：** 着色版本


**Now it’s time to add a normal map.  You start by adding a Texture 2D property to 
the shader that you name Normal Map, and a float property as a slider, called 
Normal Strength, with a range of 0-1.  Create a Sample Texture 2D node, and set 
it as Type Normal, Space Tangent.  Set the Texture input to the Normal Map 
property.  Create a Normal Strength node and set input as the RGBA(4) output 
from the Sample Texture 2D node.  Set the Strength input as the Normal 
Strength property.  Create an Add node with input A as the output from the 
Normal Strength node and input B from the Transform World to the Tangent 
node.  Follow these steps, and you should end up with this graph.**

> **中文翻译：** 最终效果结合了折射、着色和法线贴图。


![Adding a normal map](images/page93_img1.jpeg)


*Adding a normal map*

> **中文翻译：** 添加法线贴图


Using a suitable normal map should result in the effect seen in the following 
image, in this case using a single quad instead of the diamond.  Refraction for a 
planar mesh simply shows an offset of the Opaque Texture.  Using a normal map 
with a planar mesh can be a useful way to hide this artifact.

> **中文翻译：** 法线贴图为折射表面添加了凹凸细节。


An alternative to using the Refract node is to add a Custom Function Node with 
a Vector3 viewDir input, a Vector3 normal input, and an IOR input.  If you use this 
option, set your IOR property as a slider with the range -0. 15 to 2, not 1-6.  Set a 
Vector3 as the output.  The code is very simple so just use a String not a file.

> **中文翻译：** 使用法线贴图的折射效果更加丰富和真实。


Out = refract(viewDir, normal, IOR);

> **中文翻译：** Out = refract(viewDir, normal, IOR);


It gives different results and is worth experimenting with.

> **中文翻译：** 它给出不同结果，值得实验。


**More resources**

> **中文翻译：** 更多资源


- Screen space refraction by David Lettier

> **中文翻译：** David Lettier 的屏幕空间折射

- ScreenSpace planar reflection GitHub repo by Steven Cannavan

> **中文翻译：** Steven Cannavan 的屏幕空间平面反射 GitHub 仓库

- Reflection probes vs Screen space reflection by Kyle W.  Powers

> **中文翻译：** Kyle W. Powers 的反射探针 vs 屏幕空间反射

- Shader Graph refraction tutorial by AE Tuts

> **中文翻译：** AE Tuts 的 Shader Graph 折射教程

- Crystal Shader Graph in Unity by Binary Lunar

> **中文翻译：** Binary Lunar 的 Unity 水晶 Shader Graph


![Using a Normal Map](images/page94_img1.jpeg)


*Using a Normal Map*

> **中文翻译：** 使用法线贴图


---

# VO L U M E T R I C S

> **中文翻译：** 体积效果


![Volumetric cloud](images/page95_img1.jpeg)


*Volumetric cloud*

> **中文翻译：** 体积云


This is a recipe for using ray marching to render a 3D texture.  Unity supports 3D 
textures, which are an array of images placed in a grid on a single texture, rather 
like a Texture Atlas.  The difference is that each image is the same size.  Using a 
3D UV value, you can source a texel from the grid of images with UV. Z defining 
the row and column of the individual image to use.

> **中文翻译：** 体积效果使用光线步进技术在 3D 空间中采样并渲染体积数据。


![Page 95 Image](images/page95_img2.jpeg)


The game Lost in Random by Zoink! immerses players into a fantasy kingdom with a very unique art direction where great lighting plays a huge role in creating its atmosphere.  
They recreated volumetric fog in URP, as seen in this article

> **中文翻译：** 此技术需要 3D 纹理作为体积数据的来源。


![Left to right: A 3D texture, its import settings, and a preview of it in the Inspector](images/page96_img1.jpeg)


*Left to right: A 3D texture, its import settings, and a preview of it in the Inspector*

> **中文翻译：** 从左到右：3D 纹理、其导入设置和检视面板中的预览


**As with the previous recipes, this shader will be built with Shader Graph.  To 
view the finished product, go to Scenes > Volumetric Clouds, and open the 
VolumetricClouds scene.  Note that the scene includes a Camera, Directional 
Light, and a cube.  The cube uses the Material RaymarchMat.**

> **中文翻译：** 3D 纹理可以使用 Houdini 或其他工具创建。


**To start the recipe, you’ll need to give the RaymarchMat material the shader 
named Shader Graphs/Raymarchv1SG, created by Nik Lever.  You should now 
see a sphere.  If you adjust the densityScale, you can begin to see transparency 
at the edges.**

> **中文翻译：** 3D 纹理的创建和使用是体积效果的基础。


The image below shows a typical 3D texture, its import settings, and a preview 
in the Inspector.

> **中文翻译：** 下图显示了典型的 3D 纹理、其导入设置和检视面板中的预览。


![Page 96 Image](images/page96_img2.jpeg)


![Using the Shader Graph Raymarchv1SG](images/page97_img1.jpeg)


*Using the Shader Graph Raymarchv1SG*

> **中文翻译：** 使用 Shader Graph Raymarchv1SG


You’re supposed to be rendering a cube, but instead you see a sphere: What’s 
going on? The answer is ray marching.  Ray marching, according to its Wikipedia 
page, “is a class of rendering methods for 3D computer graphics where rays are 
traversed iteratively, effectively dividing each ray into smaller ray segments, 
sampling some function at each step.  This function can encode volumetric data 
for volume ray casting, distance fields for accelerated intersection finding of 
surfaces, among other information. ”

> **中文翻译：** 光线步进着色器的基本原理是从相机向场景发射射线，沿射线方向采样体积数据。


![Ray marching](images/page97_img2.jpeg)


*Ray marching*

> **中文翻译：** 光线步进


With this first version, a sphere is defined using a Vector4.  XYZ defines the 
position of the sphere, relative to the object and W its radius.  For each pixel, a 
direction is calculated for a ray that comes directly from the camera 
(represented by the dotted gray line in the diagram above).  Set a density value 
to 0, then move along this line calculating at each blue dot inside the sphere to 
add a small value to density.  When the ray has traveled through the sphere,

> **中文翻译：** 光线步进的基本算法：从入射点到出射点沿射线步进，在每个采样点读取密度值。


you’ll have a value for how much of the sphere is in a line directly from the 
camera to the pixel you’re rendering.  This density value is used as the Base 
Color in the Shader Graph.  Ignore the Sun and the red dots for now; these will 
be considered later when it’s time to add lighting, in the fourth version of this 
shader.

> **中文翻译：** 累积密度值用于计算最终的透射率和光照。


**This graph uses a Custom Function Node based on the file via Scripts > HLSL > 
Raymarch. hlsl.  For this first version, you’ll use the function raymarchv1.  The 
variable density is initialized to 0.  Then you enter a for loop for numSteps count.  
The rayOrigin is moved by stepSize in the direction defined by rayDirection.**

> **中文翻译：** 步长越小效果越好但性能开销越大。


How far are you from the sphere origin? You can use the HLSL function distance 
to calculate the length of a vector from the sphere origin to the current value for 
rayOrigin.  If this is less than the sphere radius (Sphere. w), then add 0. 1 to the 
density value.  The output value result is the accumulated density value times 
densityScale.

> **中文翻译：** 版本 1 实现了基本的光线步进渲染。


```hlsl
void raymarchv1_float( float3 rayOrigin, float3 rayDirection, 
float numSteps, 
                       float stepSize, float densityScale, 
float4 Sphere, 
                       out float result )
{
float density = 0;
for(int i =0; i< numSteps; i++){
rayOrigin += (rayDirection*stepSize);
//Calculate density
float sphereDist = distance(rayOrigin, Sphere.
xyz);
if(sphereDist < Sphere.w){
density += 0.1;
        }
}
result = density * densityScale;
}
```


**For your calculations, you’ll work in Object Space.  You get the rayOrigin using a 
Position node and to get the rayDirection, you need a Camera node that links 
the position output to a Transform node, with the input set as World and the 
output Object.**

> **中文翻译：** 版本 2 添加了光照计算，使体积看起来更像云。


**You now have the pixel position and Camera Position in Object Space, which 
enables you to get the ray direction using a Subtract node, with Position as**

> **中文翻译：** 版本 3 进一步改进了光照和阴影效果。


![Version 1 of the Ray march shader](images/page99_img1.jpeg)


*Version 1 of the Ray march shader*

> **中文翻译：** 光线步进着色器的版本 1


**Ray marching comes to life when a 3D texture is added to determine the shape.  
You’ll introduce a 3D texture in version 2.  Start by setting RaymarchMat to use 
Shader Graphs > Raymarch2SG.  The Custom Function used is raymarchv2.**

> **中文翻译：** 每个版本都在前一版本基础上增加功能。


```hlsl
void raymarchv2_float( float3 rayOrigin, float3 rayDirection, 
float numSteps, 
                       float stepSize, float densityScale, 
UnityTexture3D volumeTex,
                       UnitySamplerState volumeSampler, float3 
offset, 
                       out float result )
{
float density = 0;
float transmission = 0;
for(int i =0; i< numSteps; i++){
rayOrigin += (rayDirection*stepSize);
//Calculate density
float sampledDensity = SAMPLE_TEXTURE3D(volumeTex, 
volumeSampler, rayOrigin + offset).r;
density += sampledDensity;
}
result = density * densityScale;
}
```


**input A and Camera Position as input B.  This rayDirection is normalized using a 
Normalize Node.  The other inputs to the Custom Function Node are the float 
properties, numSteps, number of blue dots per ray, stepSize, the distance 
between blue dots, densityScale, and the Vector4 sphere discussed earlier.  The 
density output goes directly to Base Color and Alpha.  Note that this shader is 
set to be transparent and unlit, requiring you to calculate the lighting.**

> **中文翻译：** 光照计算使用嵌套循环，从采样点向光源方向步进。


You’ll notice there are three new inputs:

> **中文翻译：** 你会注意到有三个新输入：


**—
A UnityTexture3D volumeTex that comes directly from a Material property.**

> **中文翻译：** 一个 UnityTexture3D volumeTex，直接来自材质属性。


- A MACRO, SAMPLE_TEXTURE3D, necessary when working with 3D 

> **中文翻译：** 一个 MACRO，SAMPLE_TEXTURE3D，处理 3D 纹理时需要

textures, that needs a SamplerState instance.

> **中文翻译：** 一个纹理需要 SamplerState 实例。

- There is a node for SamplerState that allows you to select the 

> **中文翻译：** 有一个 SamplerState 节点可以选择采样模式

wrapping option.  You’ll set that to clamp so that UV values outside 
of the range 0 - 1 are clamped at 0 for values less than 0 and at 1 
for values above 1.

> **中文翻译：** 使用不同的采样模式可以影响纹理的视觉效果。

- Offset, which is a value you can use to move around our 3D texture inside 

> **中文翻译：** Offset 是一个可用来在 Cube 内移动 3D 纹理的值

the Cube.

> **中文翻译：** 在 Cube 内部。


**Now, instead of checking whether you are inside a sphere, you’ll get a 
sampledDensity value using the float3 sample position of rayOrigin plus offset.  
You only need one channel here, the red channel, R.**

> **中文翻译：** 通过调整偏移值可以控制云的位置和形状。


The image below shows a render of version 2.  It’s beginning to look like a cloud.

> **中文翻译：** 下图显示版本 2 的渲染。它开始看起来像云了。


![Version 2 of the shader](images/page100_img1.jpeg)


*Version 2 of the shader*

> **中文翻译：** 着色器的版本 2


**The final version of the shader introduces lighting.  Use the shader named 
Shader Graphs/Raymarchv3SG for the Material RaymarchMat.  This time, you’ll 
use the function raymarch.  The function uses six new parameters: 
numLightSteps, lightStepSize, lightDir, lightAbsorb, and transmittance, and 
returns a float3 vector.**

> **中文翻译：** 版本 2 添加了基本的光照累积。


```hlsl
void raymarch_float( float3 rayOrigin, float3 rayDirection, 
float numSteps, 
                     float stepSize, float densityScale, 
UnityTexture3D volumeTex,
                     UnitySamplerState volumeSampler, float3 
offset, 
                     float numLightSteps, float lightStepSize, 
float3 lightDir,
                     float lightAbsorb, float 
darknessThreshold, float transmittance,
                     out float3 result )
{
float density = 0;
float transmission = 0;
float lightAccumulation = 0;
float finalLight = 0;
    
for(int i =0; i< numSteps; i++){
rayOrigin += (rayDirection*stepSize);
float3 samplePos = rayOrigin+offset;
float sampledDensity = 
                 SAMPLE_TEXTURE3D(volumeTex, volumeSampler, 
samplePos).r;
density += sampledDensity*densityScale;
//light loop
float3 lightRayOrigin = samplePos;
for(int j = 0; j < numLightSteps; j++){
lightRayOrigin += -lightDir*lightStepSize;
float lightDensity = 
             SAMPLE_TEXTURE3D(volumeTex, volumeSampler, 
lightRayOrigin).r;
lightAccumulation += lightDensity;
}
float lightTransmission = exp(-lightAccumulation);
float shadow = darknessThreshold + 
                              lightTransmission * (1.0 - 
darknessThreshold);
finalLight += density*transmittance*shadow;
```


**To build up the final values, initialize three new variables: transmission, 
lightAccumulation and finalLight.  The code is the same as version 2 up to the 
light loop comment.  Look again at the “ray marching” illustration shown earlier: 
For each step along the view direction ray, represented by the blue dots, you 
get a ray towards the main light, which is yellow in the diagram.  The red dots 
represent the step-by-step sampling of the 3D texture.  The more cloud you find, 
the less light that will hit that part of the view direction ray.  This process 
determines how bright each pixel is.**

> **中文翻译：** 光照透射使用指数衰减函数计算。


```hlsl
transmittance *= exp(-density*lightAbsorb);
}
transmission = exp(-density);
result = float3(finalLight, transmission, transmittance);
}
```


**The light loop is easy to understand, repeating the number of times that have 
been specified for the numLightSteps variable.  Bear in mind that this is a 
nested loop, so keep the numLightSteps count as low as possible.  You move 
from samplePos towards the main light by using minus lightDir.  Then, 
lightDensity is added to lightAccumulation.  Some math is required outside the 
light loop:**

> **中文翻译：** lightAccumulation 沿光线方向累积密度。


float lightTransmission = exp(-lightAccumulation);

> **中文翻译：** float lightTransmission = exp(-lightAccumulation);


First, lightTransmission is set as e-lightAccumulation .  The constant e, Euler’s number, is 
about 2. 718.  The graph below shows the result of this function.  The horizontal 
axis is the value of lightAccumulation and the vertical axis exp(-
lightAccumulation).  When the accumulated light density, lightAccumulation, is 0, 
exp(-lightAccumulation) equals 1.  As lightAccumulation increases exp(-
lightAccumulation) quickly drops away nearing 0 if lightAccumulation is 5 or 
more.

> **中文翻译：** 指数衰减确保密度越大光照越弱。


![Graph of e-x for the range 0 to 4](images/page102_img1.jpeg)


*Graph of e-x for the range 0 to 4*

> **中文翻译：** e 的 -x 次方在 0 到 4 范围内的图形


float shadow = darknessThreshold +  
                              lightTransmission * (1. 0 - darknessThreshold);

> **中文翻译：** darknessThreshold 参数控制最暗区域的亮度下限。


**A shadow value is calculated next.  Use the property called darknessThreshold.  
The graph below shows the shadow value in the vertical axis, for a**

> **中文翻译：** shadow 值结合了 darknessThreshold 和 lightTransmission。


![The shadow value](images/page103_img1.jpeg)


*The shadow value*

> **中文翻译：** 阴影值


finalLight += density*transmittance*shadow;

> **中文翻译：** finalLight += density*transmittance*shadow;


Density * transmittance * shadow is added to the finalLight accumulated value.  
If the accumulated light density, lightAccumulation, is high, then shadow will 
tend to 0 and therefore, the accumulated value for finalLight will be less.

> **中文翻译：** 每个采样点的光照贡献考虑了密度、透射率和阴影。


transmittance *= exp(-density*lightAbsorb);

> **中文翻译：** transmittance *= exp(-density*lightAbsorb);


**The initial value of transmittance is a passed-in property, but for each view 
direction step, its value is multiplied by e-density*lightAbsorb.  The property lightAbsorb 
controls how much light gets lost in the cloud by scattering.**

> **中文翻译：** 透射率随密度和光吸收系数指数衰减。


For version 3, the result is a float3 containing the finalLight, transmission, and 
transmittance.

> **中文翻译：** 版本 3 的结果是包含 finalLight、transmission 和 transmittance 的 float3。


**The graph for version 3 is shown below.  Now that the output from the Custom 
Function is a float3, a Split node is added.  Output R goes to a Lerp node T input.  
Version 3 has several new properties, including color and shadowColor, with 
the former the B input and the latter the A input.**

> **中文翻译：** 最终版本结合了所有改进。


If finalLight raymarch node Out. x is 0, then the shadowColor will be passed to 
the Lerp node output.  If finalLight is 1, then color is passed to the output.  In the 
range 0-1 a linear interpolation of shadowColor and color is the output.  The Lerp 
node output goes directly to Fragment > Base Color.

> **中文翻译：** 完整的光线步进实现产生了逼真的云效果。


Alpha uses the raymarch node with transmission value Out. y.  This value is 0 
when Alpha should be 1 and 1 when it should be 0.  A One Minus node is used to 
correct the Split node B value and link this to Fragment > Alpha.

> **中文翻译：** 通过调整参数可以控制云的外观和密度。


darknessThreshold of 0. 15.  If lightAccumulation is 0 then shadow equals 1, 
whereas if lightAccumulation approaches 5, then shadow tends to the 
darknessThreshold constant value.

> **中文翻译：** 光线步进是创建体积效果的强大技术。


![Final version](images/page104_img1.jpeg)


*Final version*

> **中文翻译：** 最终版本


This gives the result you see below.

> **中文翻译：** 这给出了你在下面看到的结果。


![A cloud with ray marching](images/page104_img2.jpeg)


*A cloud with ray marching*

> **中文翻译：** 使用光线步进的云


Houdini is a useful tool when creating the 3D texture.  Alternatives to a 3D 
texture include using multilayered Perlin noise, or pre-baking a tileable noise 
texture using Unity.  Hopefully, this recipe will be a starting point for your journey 
into ray marching.

> **中文翻译：** 体积光线步进为场景增添了戏剧性的大气效果。


**More resources**

> **中文翻译：** 更多资源


- Volumetric ray marching cloud shader by dmeville

> **中文翻译：** dmeville 的体积光线步进云着色器

- Coding adventure: Clouds by Sebastian Lague

> **中文翻译：** Sebastian Lague 的编码冒险：云

- Creating Volumetric Clouds with Houdini by Camelia Slimani

> **中文翻译：** Camelia Slimani 的使用 Houdini 创建体积云

- Altos sky system, by OccaSoftware

> **中文翻译：** OccaSoftware 的 Altos 天空系统


---

# CO N C L U S I O N

> **中文翻译：** 结论


There are many advanced resources available for free from Unity.  As mentioned 
in the introduction to this guide, the e-book Introduction to the Universal Render 
Pipeline for advanced Unity creators is a valuable guide for helping experienced 
Unity developers and technical artists migrate their projects from the Built-in 
Render Pipeline to the URP.  Topics covered in the e-book include how to:

> **中文翻译：** 本烹饪书涵盖了使用 URP 创建着色器和视觉效果的各种配方。


- Set up URP for a new project, or convert an existing Built-in Render 

> **中文翻译：** 为新项目设置 URP，或将现有的内置渲染管线项目转换为 URP

Pipeline-based project to URP

> **中文翻译：** 管线项目转换为 URP

- Update Built-in Render Pipeline-based lights, shaders, and special effects 

> **中文翻译：** 更新内置渲染管线的光源、着色器和特殊效果以适配 URP

for URP

> **中文翻译：** 以适配 URP

- Understand the callback differences between the two rendering pipelines, 

> **中文翻译：** 了解两种渲染管线之间的回调差异、URP 中的性能优化等更多内容

performance optimization in URP, and more

> **中文翻译：** 性能优化等更多内容


All of the advanced technical e-books and articles are available from the Unity 
best practices hub.  E-books can also be found on the advanced best practices 
Documentation page.

> **中文翻译：** 我们希望这些配方能帮助你在 URP 中创建令人惊叹的视觉效果。


### Professional training for Unity creators

> **中文翻译：** Unity 创作者专业培训


Unity Professional Training gives you the skills and knowledge to work more 
productively and collaborate efficiently in Unity.  Find an extensive training 
catalog designed for professionals in any industry, at any skill level, in multiple 
delivery formats.

> **中文翻译：** Unity 提供专业培训课程，帮助开发者和团队提升技能。


All materials are created by experienced Instructional Designers in partnership 
with our engineers and product teams.  This means that you always receive the 
most up-to-date training on the latest Unity tech.

> **中文翻译：** 通过专业培训可以加速学习并获得 Unity 认证。


Learn more about how Unity Professional Training can support you and your 
team.

> **中文翻译：** 了解更多关于 Unity 专业培训如何支持你和你的团队。


![Page 105 Image](images/page105_img1.jpeg)


unity. com

> **中文翻译：** unity.com

