**U N I T Y  2 0 2 2  L T S  E D I T I O N  ⟶ E - B O O K**
**UNITY 2022 LTS 版本 ⟶ 电子书**


![](images/page001_img01_2555x1494.jpeg)


**I N T R O D U C T I O N  T O  T H E**
**入门指南**


# Universal Render Pipeline for advanced Unity creators
# 面向高级Unity创作者的通用渲染管线


## Contents
## 目录


- [Introduction](#introduction) ···· 6


- [Author and contributors](#author-and-contributors) ···· 7


- [Evolution of rendering: From Built-in Render Pipeline to SRP](#evolution-of-rendering-from-built-in-render-pipeline-to-srp) ···· 9


- [Why choose URP](#why-choose-urp) ···· 10


- [The conversion process](#the-conversion-process) ···· 12


- [How to open a new URP project](#how-to-open-a-new-urp-project) ···· 12


- [How to add URP to an existing Built-in Render Pipeline project](#how-to-add-urp-to-an-existing-built-in-render-pipeline-project) ···· 14


- [Converting the scenes of an existing project](#converting-the-scenes-of-an-existing-project) ···· 18


- [Converting custom shaders](#converting-custom-shaders) ···· 19


- [Comparing Quality options between the Built-in Render Pipeline and URP](#comparing-quality-options-between-the-built-in-render-pipeline-and-urp) ···· 21


- [Built-in Render Pipeline to URP: Low settings](#built-in-render-pipeline-to-urp-low-settings) ···· 21


- [Built-in Render Pipeline to URP: High settings](#built-in-render-pipeline-to-urp-high-settings) ···· 23


- [How to work with Quality settings](#how-to-work-with-quality-settings) ···· 25


- [Quality settings when using URP](#quality-settings-when-using-urp) ···· 25


- [Modifying a URP Asset](#modifying-a-urp-asset) ···· 27


- [Converting an example project from the Built-in Render Pipeline to URP](#converting-an-example-project-from-the-built-in-render-pipeline-to-urp) ···· 28


- [Lighting in URP](#lighting-in-urp) ···· 32


- [URP shaders for lit scenes](#urp-shaders-for-lit-scenes) ···· 33


- [Built-in Render Pipeline vs URP lighting falloff and attenuation](#built-in-render-pipeline-vs-urp-lighting-falloff-and-attenuation) ···· 34


- [Lighting overview](#lighting-overview) ···· 34


- [Camera light limits when using the URP Forward Renderer](#camera-light-limits-when-using-the-urp-forward-renderer) ···· 35


- [Rendering path comparison](#rendering-path-comparison) ···· 37


- [Light Inspector](#light-inspector) ···· 38


- [Lighting a new scene](#lighting-a-new-scene) ···· 39


- [Ambient or Environment lighting](#ambient-or-environment-lighting) ···· 39


- [Shadows](#shadows) ···· 41


- [Main Light: Shadow Resolution](#main-light-shadow-resolution) ···· 41


- [Main Light: Shadow Max Distance](#main-light-shadow-max-distance) ···· 42


- [Shadow Cascades](#shadow-cascades) ···· 43


- [Additional Light Shadows](#additional-light-shadows) ···· 44


- [Light Modes](#light-modes) ···· 47


- [Rendering Layers](#rendering-layers) ···· 52


- [Light Probes](#light-probes) ···· 54


- [Reflection Probes](#reflection-probes) ···· 56


- [Reflection Probe blending](#reflection-probe-blending) ···· 58


- [Box Projection](#box-projection) ···· 58


- [Lens Flare](#lens-flare) ···· 58


- [Light Halos](#light-halos) ···· 61


- [Screen Space Ambient Occlusion](#screen-space-ambient-occlusion) ···· 62


- [Decals](#decals) ···· 65


- [Shaders](#shaders) ···· 69


- [Comparing URP and Built-in Render Pipeline shaders](#comparing-urp-and-built-in-render-pipeline-shaders) ···· 69


- [Custom shaders](#custom-shaders) ···· 70


- [Includes](#includes) ···· 71


- [Other useful HLSL includes](#other-useful-hlsl-includes) ···· 71


- [Preprocessor macros](#preprocessor-macros) ···· 73


- [Light Mode tags](#light-mode-tags) ···· 74


- [Pipeline callbacks](#pipeline-callbacks) ···· 77


- [Render Objects](#render-objects) ···· 78


- [Renderer Feature](#renderer-feature) ···· 81


- [Post-processing](#post-processing) ···· 89


- [Using the URP post-processing framework](#using-the-urp-post-processing-framework) ···· 90


- [Adding a Local Volume](#adding-a-local-volume) ···· 92


- [Controlling post-processing with code](#controlling-post-processing-with-code) ···· 95


- [Camera Stacking](#camera-stacking) ···· 96


- [Controlling a stack with code](#controlling-a-stack-with-code) ···· 98


- [The SubmitRenderRequest API](#the-submitrenderrequest-api) ···· 99


- [Coding a screengrab](#coding-a-screengrab) ···· 99


- [Additional tools compatible with URP](#additional-tools-compatible-with-urp) ···· 102


- [Shader Graph](#shader-graph) ···· 102


- [Fullscreen Shader Graph](#fullscreen-shader-graph) ···· 108


- [VFX Graph](#vfx-graph) ···· 110


- [2D Renderer and 2D lights](#2d-renderer-and-2d-lights) ···· 115


- [Performance](#performance) ···· 120


- [Optimizing lighting and rendering in URP](#optimizing-lighting-and-rendering-in-urp) ···· 121


- [Light Probes](#light-probes) ···· 122


- [Reflection Probes](#reflection-probes) ···· 122


- [Camera settings](#camera-settings) ···· 123


- [Occlusion culling](#occlusion-culling) ···· 123


- [Pipeline settings](#pipeline-settings) ···· 125


- [Frame Debugger](#frame-debugger) ···· 126


- [Unity Profiler](#unity-profiler) ···· 127


- [URP 3D Sample](#urp-3d-sample) ···· 129


- [The garden](#the-garden) ···· 130


- [The oasis](#the-oasis) ···· 130


- [The cockpit](#the-cockpit) ···· 131


- [The terminal](#the-terminal) ···· 131


- [Moving between the environments](#moving-between-the-environments) ···· 132


- [Scalability](#scalability) ···· 135


- [Running the sample project on a mobile device](#running-the-sample-project-on-a-mobile-device) ···· 136


- [Conclusion](#conclusion) ···· 165


![](images/page006_img01_902x497.jpeg)


# Introduction
# 介绍


This guide is intended to help experienced Unity developers and technical artists migrate their projects from the Built-in Render Pipeline to the Universal Render Pipeline (URP). Topics covered include how to:

> 本指南旨在帮助有经验的 Unity 开发者和技术美术将他们的项目从内置渲染管线迁移到通用渲染管线（URP）。涵盖的主题包括如何：


- Set up URP for a new project, or convert an existing Built-in Render
  > 为新项目设置 URP，或转换现有的内置渲染器

Pipeline-based project to URP

> 基于管线的项目转向URP

- Update Built-in Render Pipeline-based lights, shaders, and special effects
  > 更新基于内置渲染管线的灯光、着色器和特效

for URP

> 用于 URP

- Understand callback differences between the two rendering pipelines,
  > 了解两个渲染管线之间的回调差异，

performance optimization in URP, and more

> URP中的性能优化，以及更多


The limitations of the Built-in Render Pipeline have become apparent as the number of platforms supported by Unity continues to grow.  Each additional platform and API adds complexity to modifying and maintaining Built-in Render Pipeline architecture.

> 随着 Unity 支持的平台数量不断增加，内置渲染管线的局限性变得显而易见。每增加一个平台和 API，都增加了修改和维护内置渲染管线架构的复杂性。


In 2018, Unity released two new Scriptable Render Pipelines (SRPs): the High Definition Render Pipeline (HDRP) and URP. These SRPs enable you to customize the culling of objects, their drawing, and the post-processing of the frame without having to use low-level programming languages like C++. You can also create your own fully customized SRP.

> 在2018年，Unity发布了两种新的可编程渲染管线（SRP）：高清渲染管线（HDRP）和通用渲染管线（URP）。这些SRP使您能够自定义对象的裁剪、绘制以及帧的后处理，而无需使用像C++这样的低级编程语言。您还可以创建自己的完全自定义SRP。


![](images/page007_img01_2555x1255.jpeg)


*URP 3D Sample available in the Unity Hub*
*Unity Hub 中可用的 URP 3D 示例*


The aim of SRP architecture is to provide deep flexibility and customization, enhanced performance across the gamut of supported and future platforms, and quick iteration to unleash your creativity.

> SRP 架构的目标是提供深度的灵活性和定制化，在所有支持的以及未来的平台上增强性能，并快速迭代以释放你的创造力。


Multiplatform deployment is a key factor in the success of many games. Players often play the same game on different devices, such as console and mobile, meaning Unity developers require rendering options that scale up and down for numerous devices, with as few steps and little complexity as possible.

> 多平台部署是许多游戏成功的关键因素。玩家经常在不同的设备上玩同一款游戏，例如游戏主机和移动设备，这意味着 Unity 开发者需要能够为多种设备进行伸缩的渲染选项，同时操作步骤尽可能少且复杂度尽量低。


After several years of dedicated development, URP technology is now solid and production-ready.  This guide will help you leverage its benefits for the successful development of your game.

> 经过多年的专注开发，URP 技术现在已稳定并可投入生产使用。本指南将帮助您利用其优势，成功开发您的游戏。


## Author and contributors
## 作者与贡献者


Nik Lever, the author of this e-book, has been creating real-time 3D content since the mid-nineties and using Unity since 2006.  For over 30 years he’s led the small development company, Catalyst Pictures, and has provided courses since 2018 with the aim of helping game developers expand their knowledge in a rapidly evolving industry.

> 本电子书的作者尼克·莱弗（Nik Lever）自九十年代中期起就开始制作实时3D内容，并自2006年起使用Unity。30多年来，他一直领导着小型开发公司Catalyst Pictures，并自2018年起提供课程，旨在帮助游戏开发者在快速发展的行业中扩展知识。


Unity contributors

> Unity 贡献者


Felipe Lira is a senior manager of graphics and the URP. With over 13 years of experience as a software engineer in the games industry, he specializes in graphics programming and multiplatform game development.

> 费利佩·利拉是图形和统一渲染管线的高级经理。他在游戏行业有超过13年的软件工程师经验，专注于图形编程和多平台游戏开发。


Ali Mohebali is the graphics product management lead for Unity Runtime and Editor.  Ali has 20 years of experience working in the games industry, and has contributed to hit titles such as Fruit Ninja and Jetpack Joyride, both by Halfbrick Studios.

> Ali Mohebali 是 Unity Runtime 和 Editor 的图形产品管理主管。Ali 在游戏行业有 20 年的工作经验，并参与了热门游戏作品，如 Halfbrick Studios 的《水果忍者》和《喷气背包大冒险》。


Steven Cannavan is a senior development consultant on the Accelerate Solutions Games team, specializing in the Scriptable Rendering Pipelines. He has over 15 years of experience in the game development industry.

> Steven Cannavan 是 Accelerate Solutions 游戏团队的高级开发顾问，专门研究可编程渲染管线。他在游戏开发行业有超过15年的经验。


Important contributions were also made by Unity URP engineering and sample project teams.

> Unity URP 工程和示例项目团队也做出了重要贡献。


![](images/page008_img01_2560x1187.jpeg)


*A scene made with URP*
*使用 URP 制作的场景*


![](images/page009_img01_213x100.png)


# Evolution of rendering: From Built-in Render Pipeline to SRP
# 渲染的演变：从内置渲染管线到 SRP


One of Unity’s biggest strengths is its platform reach.  The ideal for all game studios is to create once and efficiently deploy their game to their desired range of platforms, from high-end PCs to low-end mobile.

> Unity的一个最大优势是其平台覆盖范围。所有游戏工作室的理想是一次创建，然后高效地将游戏部署到他们想要的各种平台上，从高端PC到低端移动设备。


The Built-in Render Pipeline was developed to be a turnkey solution for all platforms supported by Unity. It supports a mix of graphics features and is convenient to use with Forward and Deferred pipelines.

> 内置渲染管线是为了成为 Unity 支持的所有平台的一站式解决方案而开发的。它支持多种图形功能，并且在前向和延迟管线中使用起来都很方便。


However, as Unity continues to add support for more platforms, we have perceived the following shortcomings surrounding the Built-in Render Pipeline:

> 然而，随着 Unity 不断增加对更多平台的支持，我们已经注意到内置渲染管线存在以下不足之处：


- The bulk of the code is written in C++ and can’t be modified by
  > 大部分代码是用C++编写的，无法被修改

developers, making it a blackbox system

> 开发者，使其成为一个黑箱系统

- The render flow and render passes are prestructured
  > 渲染流程和渲染通道是预先结构化的
- The rendering algorithm is hardcoded
  > 渲染算法是硬编码的
- Unconstrained customization makes achieving good performance on all
  > 不受约束的定制使在所有方面实现良好性能变得可能

platforms difficult

> 平台难

- It exposes callbacks in the rendering code that trigger sync points in the
  > 它在渲染代码中暴露了回调，这些回调会触发同步点

pipeline.  Those callbacks prevent multithreaded rendering optimizations,
enabling changes for injection of state at any point in the frame
dynamically by calling to C#

> 管线。这些回调会阻止多线程渲染优化，通过调用 C# 可以在帧的任何时刻动态注入状态进行更改。

- Caching data to manage the persistence state for user injection is difficult
  > 缓存数据以管理用户注入的持久性状态是困难的


The solution: Scriptable Render Pipelines

> 解决方案：可脚本化渲染管线


The SRPs were developed to support an efficient multiplatform workflow by providing:

> SRP 的开发旨在通过提供以下内容来支持高效的多平台工作流程：


- Intelligent and reliable scaling for the maximum number of hardware
  > 针对最大硬件数量的智能且可靠的扩展

platforms, from high- to low-end devices

> 从高端到低端设备的平台

- The ability to customize rendering processes using C#, not C++.
  > 使用 C# 而不是 C++ 自定义渲染过程的能力。

Using C# means a new executable does not need to be compiled
for every change

> 使用 C# 意味着每次更改时不需要重新编译新的可执行文件

- Flexibility to support architecture evolution
  > 支持架构演进的灵活性
- Flexibility to create sharp graphics that are performant
  > 灵活创建高性能的清晰图形

across many platforms

> 跨多个平台


The image below illustrates how SRPs work.  Use C# to control and customize render passes and rendering control, as well as HLSL Shaders that can be created using artist-friendly tools such as Shader Graph.  Shaders give you access to even the lower-level API and engine-layer abstractions.

> 下图说明了 SRP 的工作原理。使用 C# 控制和自定义渲染通道和渲染控制，以及可使用面向艺术家的工具（如 Shader Graph）创建的 HLSL 着色器。着色器使您可以访问更低级别的 API 和引擎层抽象。


![](images/page010_img01_1436x867.jpeg)


*The new graphics programmable model for the Scriptable Render Pipelines*
*用于可脚本渲染管线的新图形可编程模型*


An advanced user can create a new SRP from scratch or modify the HDRP or URP.  The graphics stack is open source and available for use on GitHub.

> 高级用户可以从头创建一个新的SRP，或修改HDRP或URP。图形堆栈是开源的，可在GitHub上使用。


## Why choose URP
## 为什么选择URP


- Accessible to a wide range of users: URP is configurable by artists
  > 适用于广泛的用户：URP 可由艺术家进行配置

and technical artists alike, providing more flexibility for prototyping and
refining rendering techniques for full game production.

> 以及技术美术师，为原型设计和完善用于完整游戏制作的渲染技术提供更多灵活性。

- Extendable and customizable: URP allows users to modify existing
  > 可扩展且可定制：URP 允许用户修改现有的

capabilities and extend the pipeline with new ones, making it a solid
choice for advanced users, including Asset Store and third-party
package creators, experienced studios, and advanced teams.
While the low-level rendering API is written in C++ for performance
purposes, a URP developer can write a simple C# script to be called

> 功能并通过添加新的功能扩展管线，使其成为高级用户的稳妥选择，包括资源商店和第三方包的创建者、有经验的工作室以及高级团队。虽然低级渲染 API 为了性能目的使用 C++ 编写，但 URP 开发者可以编写一个简单的 C# 脚本来调用


during the render pipeline, enabling high-level customization without sacrificing performance.

> 在渲染管线期间，实现高水平的自定义，而不牺牲性能。


- Multiple rendering options: URP provides a Universal Renderer that
  > 多种渲染选项：URP 提供了一个通用渲染器，可以

supports Forward, Forward+ and Deferred rendering paths, as well as a 2D
Renderer.
These renderers can be extended with additional features and Scriptable
Render Passes.  The Render Objects feature can be used to render objects
from a given Layer Mask at different events in the rendering pipeline. It also
allows you to override material and other render states when rendering
those objects, making it possible to customize the rendering without code.
URP can be extended with custom renderers to suit specific needs.

> 支持前向、前向+和延迟渲染路径，以及2D渲染器。这些渲染器可以通过附加功能和可脚本化渲染通道进行扩展。渲染对象功能可以用于在渲染管线的不同事件中渲染给定图层蒙版的对象。它还允许在渲染这些对象时覆盖材质和其他渲染状态，从而无需编写代码即可自定义渲染。URP 可以通过自定义渲染器进行扩展，以满足特定需求。

- Better performance: URP provides equal, if not better performance than
  > 更好的性能：URP 提供与……相同甚至更好的性能

the Built-in Render Pipeline for comparable Quality settings in the majority
of cases. In particular:

> 在大多数情况下，对于可比的质量设置，内置渲染管线。特别是：

- URP evaluates real-time lighting more efficiently. In Forward
  > URP 更高效地评估实时照明。在前向渲染中

rendering it evaluates all lighting in a single pass.  Forward+ improves
upon standard Forward rendering by culling lights spatially rather
than per object.  This increases the overall number of lights that can
be utilized in rendering a frame. In Deferred rendering it supports the
Native RenderPass API, allowing G-buffer and lighting passes to be
combined into a single render pass.

> 渲染时它在单次渲染中评估所有光照。Forward+ 相比标准的 Forward 渲染改进在于按空间裁剪光照而不是按对象裁剪。这增加了在渲染一帧时可使用的光源总数量。在 Deferred 渲染中，它支持原生 RenderPass API，使 G-buffer 和光照通道可以合并为单个渲染通道。

- There are CPU and GPU improvements when drawing meshes.
  > 在绘制网格时，CPU 和 GPU 都有所改进。

This is due to SRP Batcher, which ensures fewer draw calls and
improvements on how depth is handled.

> 这是由于 SRP 批处理器，它确保了更少的绘制调用并改进了深度处理方式。

- URP makes more efficient use of tile memory on mobile devices,
  > URP 在移动设备上更高效地使用瓦片内存，

leading to less power consumption, a longer battery life, and
therefore, the possibility of longer play sessions.

> 从而减少能耗，延长电池使用寿命，因此有可能进行更长时间的游戏。

- URP comes with an integrated post-processing stack that allows for
  > URP 配备了集成的后处理堆栈，允许

better performance compared to the Built-in Render Pipeline.  Using
the Volume framework, you can create post-processing effects that
are dependent on the Camera position without writing any code.

> 与内置渲染管线相比性能更好。使用体积框架，您可以创建基于相机位置的后处理效果，而无需编写任何代码。

- Compatible with the latest tools: URP supports the latest artist-friendly
  > 与最新工具兼容：URP 支持最新的艺术家友好型工具

tools, such as Shader Graph, VFX Graph, and the Rendering Debugger

> 工具，如 Shader Graph、VFX Graph 和渲染调试器


Most Unity projects are now being built on URP or HDRP, however the Built-in Render Pipeline will remain an available option in Unity 2022 LTS and Unity 6.

> 大多数 Unity 项目现在都在 URP 或 HDRP 上构建，但内置渲染管线将在 Unity 2022 LTS 和 Unity 6 中继续作为可用选项。


Follow this link for a comprehensive comparison of the Built-in Render Pipeline and URP capabilities.

> 点击此链接以查看内置渲染管线和 URP 功能的全面比较。


![](images/page012_img01_1178x648.jpeg)


# The conversion process
# 转换过程


This section covers the steps for starting a new project with URP or converting an existing project to URP.

> 本节涵盖了使用 URP 启动新项目或将现有项目转换为 URP 的步骤。


## How to open a new URP project
## 如何创建一个新的URP项目


Open a new project using URP via the Unity Hub.  Click on New and verify that the Unity version selected at the top of the window is 2022. 2 or newer.  Choose a name and location for the project, select the 3D (URP) template or 3D Sample Scene (URP), and click Create.

> 通过 Unity Hub 使用 URP 打开一个新项目。点击“新建”，并确认窗口顶部选择的 Unity 版本为 2022.2 或更高。为项目选择一个名称和位置，选择 3D（URP）模板或 3D 示例场景（URP），然后点击“创建”。


![](images/page012_img02_1428x772.jpeg)


*Creating a new project with the URP template, which might require you to download the template for the first time*
*使用 URP 模板创建新项目，这可能需要你首次下载该模板*


Note: The template ensures that your project is set to use a linear color space, which is required for calculating lighting correctly.

> 注意：该模板确保您的项目设置为使用线性色彩空间，这是正确计算光照所必需的。


![](images/page013_img01_1583x808.jpeg)


*One of the four environments included in the URP 3D Sample, available in the Unity Hub*
*Unity Hub 中可用的 URP 3D 示例中包含的四个环境之一*


You can create new scenes via File > New Scene, with essential GameObjects such as Camera and Directional light, and even create your own scene template with prepopulated objects.  Read more in the URP Scene Templates documentation.

> 你可以通过 文件 > 新建场景 创建新场景，其中包含基本的游戏对象，如相机和方向光，甚至可以创建包含预先填充对象的自定义场景模板。更多内容请参阅 URP 场景模板文档。


![](images/page013_img02_1428x859.jpeg)


*The New Scene dialog displaying Scene Templates*
*显示场景模板的新场景对话框*


Go to Edit > Project Settings and open the Graphics panel.  To use URP in- Editor, you must select a URP Asset from the Scriptable Render Pipeline Settings.  The URP Asset controls the global rendering and Quality settings of a project and creates the rendering pipeline instance.  Meanwhile, the rendering pipeline instance contains intermediate resources and the render pipeline implementation.

> 转到 编辑 > 项目设置 并打开 图形 面板。要在编辑器中使用 URP，您必须从 可编程渲染管线设置 中选择一个 URP 资源。URP 资源控制项目的全局渲染和质量设置，并创建渲染管线实例。与此同时，渲染管线实例包含中间资源和渲染管线实现。


UniversalRP-HighFidelity is the default URP Asset selected, but you can switch to UniversalRP-Balanced or UniversalRP-Performant.

> UniversalRP-HighFidelity 是默认选择的 URP 资源，但您可以切换到 UniversalRP-Balanced 或 UniversalRP-Performant。


![](images/page014_img01_1428x923.jpeg)


*The Graphics panel in Project Settings*
*项目设置中的图形面板*


A later section of this guide details how to adjust the settings of a URP Asset.

> 本指南的后续部分详细说明了如何调整 URP 资源的设置。


## How to add URP to an existing Built-in Render Pipeline project
## 如何将 URP 添加到现有的内置渲染管线项目


Important: Be sure to backup your project using source control before following the steps in this section.  This process will convert assets, and Unity does not provide an undo option. If you use source control, you will be able to revert to previous versions of the assets if necessary.

> 重要提示：在按照本节中的步骤操作之前，请务必使用版本控制备份您的项目。此过程将转换资产，Unity 不提供撤销选项。如果您使用版本控制，必要时可以恢复到资产的先前版本。


If you upgrade an existing Built-in Render Pipeline project, you’ll need to add the URP package to your project as it’s not included in Unity 2022.2 or 2022 LTS.

> 如果您升级一个现有的内置渲染管线项目，您需要将 URP 包添加到您的项目中，因为它不包含在 Unity 2022.2 或 2022 LTS 中。


![](images/page014_img02_1428x624.jpeg)


The Package Manager displaying the Unity Registry packages Go to Window > Package Manager and click the Packages drop-down to add URP to your project.  Make sure to select the Unity Registry, followed by Universal RP.  Click Download in the lower-right corner of the window if the URP package is not yet installed on your development computer.  Then click Install once it’s downloaded.

> 在软件包管理器中显示 Unity 注册表包
转到 窗口 > 软件包管理器，然后点击“软件包”下拉菜单将 URP 添加到您的项目中。确保选择 Unity 注册表，然后选择 Universal RP。如果您的开发计算机尚未安装 URP 包，请点击窗口右下角的“下载”。下载完成后，点击“安装”。


![](images/page015_img01_1436x1084.jpeg)


*Installing URP via the Package Manager*
*通过包管理器安装 URP*


To create a URP Asset, right-click in the Project window and choose Create > Rendering > URP Asset (with Universal Renderer).  Name the asset.

> 要创建 URP 资源，在项目窗口中右键单击并选择 创建 > 渲染 > URP 资源（带通用渲染器）。为该资源命名。


![](images/page015_img02_1437x582.jpeg)


*Creating a URP Asset*
*创建 URP 资源*


Remember : If you create a new project using the Universal Render Pipeline or 3D (URP) templates, these URP Assets and the URP package are already available in the project.

> 请记住：如果你使用通用渲染管线（URP）或 3D（URP）模板创建新项目，这些 URP 资源和 URP 包已经在项目中可用。


Rather than creating a single URP Asset, URP uses two files, each with an Asset extension.

> URP不是创建单个URP资产，而是使用两个文件，每个文件都有一个资产扩展名。


![](images/page015_img03_624x147.png)


*Two Assets in URP, one for URP settings and the other for Renderer Data*
*URP 中的两个资源，一个用于 URP 设置，另一个用于渲染器数据*


One is called UniversalRP_Renderer, a Renderer Data Asset that you can use to filter the layers the renderer works on, and intercept the rendering pipeline to customize how the scene is rendered.  This way, you can facilitate the creation of high-quality effects.  See the section on Pipeline callbacks for more information.

> 有一个叫做 UniversalRP_Renderer 的 Renderer 数据资产，你可以使用它来过滤渲染器处理的层，并拦截渲染管线以自定义场景的渲染方式。通过这种方式，你可以更方便地创建高质量的效果。有关更多信息，请参阅管线回调部分。


Additionally, the UniversalRP_Renderer controls high-level rendering logic and passes for URP. It supports Forward and Deferred paths, and a 2D Renderer that enables features such as 2D lights, 2D shadows, and Light Blend Styles. You can even extend URP to create your own renderers.

> 此外，UniversalRP_Renderer 控制 URP 的高级渲染逻辑和流程。它支持前向和延迟渲染路径，以及一个 2D 渲染器，该渲染器支持 2D 灯光、2D 阴影和光照混合样式等功能。您甚至可以扩展 URP 来创建自己的渲染器。


![](images/page016_img01_332x519.jpeg)


*The Inspector for UniversalRP_Renderer Data Asset*
*UniversalRP_Renderer 数据资产的检查器*


The other URP Asset serves to control settings for Quality, Lighting, Shadows, and Post-processing.  You can use different URP Assets to control the Quality settings, a process outlined further down in this section.  This Settings Asset is linked to the Renderer Data Asset via the Renderer List. When you create a new URP Asset, the Settings Asset will have a Renderer List containing a single item – the Renderer Data Asset created at the same time, set as the default. You can add alternative Renderer Data Assets to this list.

> 另一个 URP 资源用于控制质量、照明、阴影和后期处理的设置。你可以使用不同的 URP 资源来控制质量设置，这一过程将在本节稍后详细说明。该设置资源通过渲染器列表链接到渲染器数据资源。当你创建一个新的 URP 资源时，该设置资源的渲染器列表将包含一个项目——同时创建的渲染器数据资源，并设置为默认值。你可以向此列表添加其他渲染器数据资源。


The default renderer is used for all Cameras, including the Scene view. A Camera can override the default renderer by selecting another one from the Renderer List. This can be done through the use of a script, as needed.

> 默认渲染器用于所有摄像机，包括场景视图。摄像机可以通过从渲染器列表中选择另一个渲染器来覆盖默认渲染器。这可以根据需要通过脚本来实现。


![](images/page017_img01_326x305.jpeg)


*A URP Asset in the Inspector*
*检查器中的 URP 资源*


Despite following these steps to create a URP Asset, an open scene in the Scene or Game view will still use the Built-in Render Pipeline. You must complete one last step to make the switch to URP: Go to Edit > Project Settings and open the Graphics panel.  Click the small dot next to None (Render Pipeline Asset). In the open panel, select UniversalRP.

> 尽管按照这些步骤创建了 URP 资产，但在 Scene 或 Game 视图中打开的场景仍将使用内置渲染管线。你必须完成最后一步才能切换到 URP：转到 Edit > Project Settings 并打开 Graphics 面板。点击 None（Render Pipeline Asset）旁的小点。在打开的面板中，选择 UniversalRP。


![](images/page018_img01_936x605.jpeg)


*Selecting a Scriptable Render Pipeline Asset*
*选择可脚本化渲染管线资产*


A warning message will pop up regarding the switch, but just press Continue.

> 关于该开关会弹出警告信息，但只需按继续即可。


As there is no content in your project yet, changing the render pipeline will be almost instantaneous.  You’re now ready to use URP.

> 由于您的项目中尚无内容，更改渲染管线几乎是瞬间完成的。您现在可以使用 URP 了。


## Converting the scenes of an existing project
## 转换现有项目的场景


After you complete the above steps, you’ll find that your beautiful scenes are suddenly colored magenta.  This is because the shaders used by the materials in a Built-in Render Pipeline project are not supported in URP.  Fortunately, there is a method for restoring your scenes to their original quality.

> 在完成上述步骤后，你会发现你美丽的场景突然变成了品红色。这是因为在内置渲染管线项目中使用的材质着色器在 URP 中不受支持。幸运的是，有一种方法可以将你的场景恢复到原来的质量。


![](images/page018_img02_1381x732.jpeg)


*Materials in a scene appear in magenta because their Built-in Render Pipeline-based shaders must be converted for use
in URP.*

> *场景中的材质显示为品红色，因为它们基于内置渲染管线的着色器必须转换为可在 URP 中使用。*


Go to Window > Rendering > Render Pipeline Converter.  Choose Convert Built- In to 2D (URP) for a 2D project, or Built-In to URP for a 3D project. Assuming that your project is 3D, you’ll need to select the appropriate converters:

> 转到 窗口 > 渲染 > 渲染管线转换器。对于2D项目，选择将内置转换为2D（URP）；对于3D项目，选择将内置转换为URP。假设你的项目是3D，你需要选择合适的转换器：


- Rendering Settings: Select this to create multiple Render Pipeline setting
  > 渲染设置：选择此项以创建多个渲染管线设置

assets that will match Built-in Render Pipeline Quality settings as closely
as possible. This lets you test different Quality Levels more efficiently.
See the section on comparing Built-in Render Pipeline and URP Quality
options for more details.

> 与内置渲染管线质量设置尽可能匹配的资源。这使您能够更高效地测试不同的质量等级。有关更多详细信息，请参阅关于比较内置渲染管线和 URP 质量选项的部分。

- Material Upgrade: Use this to convert materials from the Built-in Render
  > 材料升级：使用此将材质从内置渲染器转换

Pipeline to URP.

> 管线到 URP。

- Animation Clip Converter: This converts animation clips. It runs once the
  > 动画片段转换器：此工具用于转换动画片段。它在一次运行时

Material Upgrade converter finishes.

> 材料升级转换器完成。

- Read-only Material Converter: This converts the prebuilt, read-only
  > 只读材料转换器：此工具将预制的只读

Materials included in a Unity project. It indexes the project and creates
the temporary . index file.  Note that it can take significant time.

> 包含在 Unity 项目中的材料。它会为项目建立索引并创建临时的 .index 文件。请注意，这可能需要相当长的时间。


## Converting custom shaders
## 转换自定义着色器


Custom shaders are not converted using the Material Upgrade converter. The Shaders and New tools sections outline the steps for converting custom Built-in Render Pipeline shaders to URP.  Using Shader Graph is often the quickest way to update a custom shader to URP.

> 自定义着色器不会通过材质升级转换器进行转换。着色器和新工具部分概述了将自定义内置渲染管线着色器转换为 URP 的步骤。使用 Shader Graph 通常是将自定义着色器更新到 URP 的最快方法。


There are several different URP shaders including:

> 有几种不同的 URP 着色器，包括：


- Universal Render Pipeline/Lit: This physically based render (PBR) shader,
  > 通用渲染管线/有光泽：这个基于物理的渲染（PBR）着色器，

similar to the built-in Standard Shader, can be used to represent most
real-life materials. It supports all the Standard Shader features with both
metallic and specular workflows.

> 类似于内置的标准着色器，可用于表示大多数现实生活中的材料。它支持所有标准着色器的功能，包括金属和镜面反射工作流程。

- Universal Render Pipeline/Simple Lit: This uses a Blinn-Phong model, and is
  > 通用渲染管线/简单光照：这使用了布林-冯模型，并且是

suitable for low-end mobile devices or games that don’t use PBR workflows.

> 适用于低端移动设备或不使用 PBR 工作流程的游戏。

- Universal Render Pipeline/Unlit: This is a GPU performant shader that
  > 通用渲染管线/非光照：这是一个 GPU 高性能的着色器，能够

doesn’t use lighting equations.

> 不使用光照方程。

- Universal Render Pipeline/Terrain/Lit: This is suitable to use with the
  > 通用渲染管线/地形/已点亮：这适合用于

Terrain Tools package.

> 地形工具包。

- Universal Render Pipeline/Particles/Lit: This particle shader uses a PBR
  > 通用渲染管线/粒子/高亮：此粒子着色器使用 PBR

lighting model.

> 光照模型。

- Universal Render Pipeline/Particles/Unlit: This unlit particle shader is
  > 通用渲染管线/粒子/无光照：这个无光照粒子着色器是

light on the GPU.

> 对 GPU 负担小。


Although Simple Lit replaces many legacy/mobile shaders, the performance is not the same. Legacy/mobile shaders only partially evaluate lighting, whereas

> 虽然 Simple Lit 取代了许多旧版/移动着色器，但性能并不相同。旧版/移动着色器只部分评估光照，而


Simple Lit considers all lights as defined by the URP Asset.

> Simple Lit 将所有灯光视为由 URP 资源定义的灯光。


Refer to this table in our URP documentation to see how each URP shader maps to its Built-in Render Pipeline equivalent.

> 请参阅我们 URP 文档中的此表，以查看每个 URP 着色器如何映射到其内置渲染管线的等效项。


Once you select one or more of the above converters, either click Initialize Converters or Initialize And Convert.  Whichever option you choose, the project will be scanned and those assets that need converting will be added to each of the converter panels. If you choose Initialize Converters you can limit the conversions by deselecting the items using the checkbox provided for each one. At this stage, click Convert Assets to start the conversion process. If you choose Initialize And Convert, the conversion starts automatically after the converters are initialized.  Once it’s complete you might be asked to reopen the scene that is active in the Editor.

> 一旦你选择了上面一个或多个转换器，请点击“初始化转换器”或“初始化并转换”。 无论你选择哪个选项，项目都会被扫描，需要转换的资源将被添加到每个转换器面板中。如果你选择“初始化转换器”，你可以通过取消选择每个项目旁边的复选框来限制转换。在此阶段，点击“转换资源”以开始转换过程。如果你选择“初始化并转换”，转换将在转换器初始化后自动开始。完成后，你可能会被要求重新打开在编辑器中处于活动状态的场景。


![](images/page020_img01_654x598.jpeg)


*The Render Pipeline Converter*
*渲染管线转换器*


Comparing Quality options between the Built-in Render Pipeline and URP There are several default Quality options available in the Built-in Render Pipeline, from Very low to Ultra. The Quality settings impact the fidelity of the scene, including Texture resolution, lighting, shadow rendering, and so on.

> 比较内置渲染管线和URP的质量选项 内置渲染管线有多个默认质量选项，从非常低到超高不等。质量设置会影响场景的保真度，包括纹理分辨率、灯光、阴影渲染等。


Go to Edit > Project Settings and select the Quality panel.  Here, you can switch between these Quality options by picking the current quality.  This will change the render settings used by the Scene and Game views.  You can also edit each of the Quality options from this panel.

> 转到 编辑 > 项目设置，然后选择 质量 面板。在这里，你可以通过选择当前质量在这些质量选项之间切换。这将更改场景和游戏视图使用的渲染设置。你还可以从此面板编辑每个质量选项。


If you select the Rendering Settings option while using the Render Pipeline Converter and switching from the Built-in Render Pipeline to URP, a set of URP Assets that attempt to match the Built-in Render Pipeline Quality options will be created.  The first table below shows how the Built-in Render Pipeline maps to URP for Low settings, while the second table displays a comparison for High settings. In both the Built-in Render Pipeline and URP, settings are chosen via the Quality panel. The URP Asset settings are available via the Inspector when selecting a URP Asset.  Refer to the URP documentation for more details.

> 如果在使用渲染管线转换器并从内置渲染管线切换到URP时选择“渲染设置”选项，将会创建一组URP资产，这些资产尝试匹配内置渲染管线的质量选项。下面的第一张表显示了内置渲染管线在低设置下如何映射到URP，而第二张表显示了高设置的比较。在内置渲染管线和URP中，设置都是通过“质量”面板选择的。选择URP资产时，其设置可以通过检视器进行访问。有关更多详细信息，请参阅URP文档。


## Built-in Render Pipeline to URP: Low settings
## 从内置渲染管线到URP：低设置


| Setting | Built-in Render Pipeline | URP | URP Asset settings |
| --- | --- | --- | --- |
| Rendering |  |  |  |
| Pixel Light Count | 0 | Not applicable (NA) * | NA |
| Anti-aliasing | Disabled | NA | Disabled |
| Render Scale | NA | NA | 1 |
| Real-time Reflection Probes | No | No |  |
| Resolution Scaling Fixed DPI Factor | 1 | 1 | NA |
| VSync Count | Don’t sync | Don’t sync |  |
| Depth Texture | NA | NA | No |
| Opaque Texture | NA | NA | No |
| Opaque Downsampling | NA | NA | NA |
| Terrain Holes | NA | NA | Yes |
| HDR | NA | NA | Yes |
| Textures |  |  |  |
| Texture Quality | Half res | Half res | NA |
| Anisotropic Textures | Disabled | Disabled | NA |
| Texture Streaming | No | No | NA |
| Particles |  |  |  |
| Soft Particles | No | NA | NA |
| Particle Raycast Budget | 16 | 16 | NA |
| Terrain |  |  |  |
| Billboards Face Camera Position | No | No | NA |


Setting Built-in Render Pipeline URP URP Asset settings

> 设置内置渲染管线 URP URP 资源设置


Rendering

> 渲染


Pixel Light Count 0 Not applicable

> 像素光计数 0 不适用


NA


(NA) *


Anti-aliasing Disabled NA Disabled

> 抗锯齿 已禁用 NA 已禁用


Render Scale NA NA 1

> 渲染缩放 NA NA 1


Real-time Reflection ProbesNo No

> 实时反射探针不 不


Resolution Scaling Fixed

> 分辨率缩放已修复


1 1 NA


DPI Factor

> DPI因子


VSync Count Don’t sync Don’t sync

> 垂直同步计数 不同步 不同步


Depth Texture NA NA No

> 深度纹理 NA NA 否


Opaque Texture NA NA No

> 不透明 质地 不适用 不适用 否


Opaque Downsampling NA NA NA

> 不透明下采样 NA NA NA


Terrain Holes NA NA Yes

> 地形孔 NA NA 是


HDR NA NA Yes

> HDR 不适用 不适用 是


Textures

> 纹理


Texture Quality Half res Half res NA

> 纹理质量 半分辨率 半分辨率 不适用


Anisotropic Textures Disabled Disabled NA

> 各向异性纹理 已禁用 已禁用 不适用


Texture Streaming No No NA

> 纹理流式传输 否 否 不适用


Particles

> 粒子


Soft Particles No NA NA

> 软粒子 无 NA NA


Particle Raycast Budget 16 16 NA

> 粒子射线预算 16 16 不适用


Terrain

> 地形


Billboards Face Camera Position No No NA

> 广告牌 面向 摄像机 位置 否 否 不适用


| Setting | Built-in Render Pipeline | URP | URP Asset settings |
| --- | --- | --- | --- |
| Shadows |  |  |  |
| Shadowmask Mode | Shadowmask | Shadowmask | NA |
| Shadows | Disabled | NA | NA |
| Shadow Resolution | Low resolution | NA | NA |
| Shadow Projection | Stable fit | NA | NA |
| Shadow Distance | 20 | NA | NA |
| Shadow Near Plane Offset | 3 | NA | NA |
| Shadow Cascades | No Cascades | NA | NA |
| Cascade splits | NA | NA | NA |
| Working unit | NA | NA | NA |
| Depth Bias | NA | NA | NA |
| Normal Bias | NA | NA | NA |
| Soft Shadows | NA | NA | NA |
| Async Asset Upload |  |  |  |
| Time Slice | 2 | 2 | NA |
| Buffer Size | 16 | 16 | NA |
| Persistent Buffer | Yes | Yes | NA |
| Level of Detail |  |  |  |
| LOD Bias | 0 .4 | 0 .4 | NA |
| Maximum LOD level | 0 | 0 | NA |
| Meshes |  |  |  |
| Skin Weights | 4 bones | 4 bones | NA |
| Lighting |  |  |  |
| Main Light: | NA | NA | Per pixel |
| • Cast Shadows | NA | NA | No |
| • Shadow Resolution | NA | NA | NA |
| Additional Lights: | NA | NA | Disabled |
| • Per Object Limit | NA | NA | NA |
| • Cast Shadows | NA | NA | NA |
| • Shadow Atlas Resolution | NA | NA | NA |
| • Shadow Resolution tiers | NA | NA | NA |
| • Cookie Atlas Resolution | NA | NA | NA |
| • Cookie Atlas Format | NA | NA | NA |
| Reflection Probes: | NA | NA | NA |
| • Probe Blending | NA | NA | No |
| • Box Projection | NA | NA | No |
| Post-processing |  |  |  |
| Grading Mode | NA | NA | Low Dynamic Range |
| LUT size | NA | NA | 16 |
| Fast sRGB/Linear conversion | NA | NA | No |


Setting Built-in Render Pipeline URP URP Asset settings

> 设置内置渲染管线 URP URP 资源设置


Shadows

> 阴影


Shadowmask Mode Shadowmask Shadowmask NA

> 阴影遮罩模式 阴影遮罩 阴影遮罩 NA


Shadows Disabled NA NA

> 阴影 已禁用 NA NA


Shadow Resolution Low resolution NA NA

> 阴影分辨率 低分辨率 不适用 不适用


Shadow Projection Stable fit NA NA

> 阴影投影 稳定 适合 NA NA


Shadow Distance 20 NA NA

> 阴影距离 20 不适用 不适用


Shadow Near Plane Offset 3 NA NA

> 阴影近裁剪面偏移 3 不适用 不适用


Shadow Cascades No Cascades NA NA

> 影子飞瀑 无飞瀑 NA NA


Cascade splits NA NA NA

> Cascade 拆分 NA NA NA


Working unit NA NA NA

> 工作单位 NA NA NA


Depth Bias NA NA NA

> 深度偏差 NA NA NA


Normal Bias NA NA NA

> 正常偏置 NA NA NA


Soft Shadows NA NA NA

> 柔和阴影 NA NA NA


Async Asset Upload

> 异步资产上传


Time Slice 2 2 NA

> 时间片 2 2 NA


Buffer Size 16 16 NA

> 缓冲区大小 16 16 不适用


Persistent Buffer Yes Yes NA

> 持久缓冲区 是 是 不适用


Level of Detail

> 细节程度


LOD Bias 0. 4 0. 4 NA

> LOD 偏差 0.4 0.4 不适用


Maximum LOD level 0 0 NA

> 最大LOD等级 0 0 不适用


Meshes

> 网格


Skin Weights 4 bones 4 bones NA

> 蒙皮权重 4 骨骼 4 骨骼 无


Lighting

> 照明


Main Light: NA NA Per pixel

> 主光：每像素 NA NA


• Cast Shadows NA NA No

> • 投射阴影 NA NA 否


• Shadow Resolution NA NA NA

> • 阴影分辨率 NA NA NA


Additional Lights: NA NA Disabled

> 附加灯光：不适用 不适用 已禁用


• Per Object Limit NA NA NA

> • 每个对象限制 不适用 不适用 不适用


• Cast Shadows NA NA NA

> • 投射阴影 NA NA NA


• Shadow Atlas ResolutionNA NA NA

> • 影子地图分辨率NA NA NA


• Shadow Resolution tiers NA NA NA

> • 阴影分辨率等级 不适用 不适用 不适用


• Cookie Atlas Resolution NA NA NA

> • Cookie Atlas 分辨率 NA NA NA


• Cookie Atlas Format NA NA NA

> • Cookie Atlas 格式 NA NA NA


Reflection Probes: NA NA NA

> 反射探针：不适用 不适用 不适用


• Probe Blending NA NA No

> • 探针混合 NA NA 否


• Box Projection NA NA No

> • 盒式投影 NA NA 无


Post-processing

> 后处理


Grading Mode NA NA Low Dynamic Range

> 分级模式 NA NA 低动态范围


LUT size NA NA 16

> 查找表大小 NA NA 16


Fast sRGB/Linear conversion NA NA No

> 快速 sRGB/线性 转换 NA NA 否


* In URP, Pixel Light Count is handled using Additional Lights > (Per pixel ) > Per Object Limit.

> * 在 URP 中，像素光数量是通过“附加光源 > （每像素） > 每个对象限制”来处理的。


## Built-in Render Pipeline to URP: High settings
## 从内置渲染管线到URP：高设置


| Setting | Built-in Render Pipeline | URP | URP Asset settings |
| --- | --- | --- | --- |
| Rendering |  |  |  |
| Pixel Light Count | 2 | Not applicable (NA) | NA |
| Anti-aliasing | Disabled | NA | 2x |
| Render Scale | NA | NA | 1 |
| Real-time Reflection Probes | Yes | Yes | NA |
| Resolution Scaling Fixed DPI Factor | 1 | 1 | NA |
| VSync Count | Every V Blank | Every V Blank | NA |
| Depth Texture | NA | NA | No |
| Opaque Texture | NA | NA | No |
| Opaque Downsampling | NA | NA | NA |
| Terrain Holes | NA | NA | Yes |
| HDR | NA | NA | Yes |
| Textures |  |  |  |
| Texture Quality | Full res | Full res | NA |
| Anisotropic Textures | Disabled | Disabled | NA |
| Texture Streaming | No | No | NA |
| Particles |  |  |  |
| Soft Particles | No | NA | NA |
| Particle Raycast Budget | 256 | 256 | NA |
| Terrain |  |  |  |
| Billboards Face Camera Position | Yes | Yes | NA |
| Shadows |  |  |  |
| Shadowmask Mode | Distance Shadowmask | Distance Shadowmask | NA |
| Shadows | Hard and Soft Shadows | NA | NA |
| Shadow Resolution | Medium resolution | NA | 2048 |
| Shadow Projection | Stable fit | NA | NA |
| Shadow Distance | 40 | NA | 50 |
| Shadow Near Plane Offset | 3 | NA | NA |
| Shadow Cascades | 2 Cascades | NA | 2 |
| Cascade splits | 33/67 | NA | 12.5/33.8/3.8 |
| Working unit | Percent | Percent | Metric |


Setting Built-in Render Pipeline URP URP Asset settings

> 设置内置渲染管线 URP URP 资源设置


Rendering

> 渲染


Pixel Light Count 2 Not applicable (NA) NA

> 像素光计数 2 不适用 (NA) NA


Anti-aliasing Disabled NA 2x

> 抗锯齿 已禁用 NA 2x


Render Scale NA NA 1

> 渲染缩放 NA NA 1


Real-time Reflection Probes Yes Yes NA

> 实时反射探针 是 是 不适用


Resolution Scaling Fixed DPI Factor 1 1 NA

> 分辨率缩放 固定 DPI 因子 1 1 不适用


VSync Count Every V Blank Every V Blank NA

> 垂直同步 每次垂直空白 每次垂直空白 不适用


Depth Texture NA NA No

> 深度纹理 不适用 不适用 否


Opaque Texture NA NA No

> 不透明 质地 不适用 不适用 否


Opaque Downsampling NA NA NA

> 不透明下采样 NA NA NA


Terrain Holes NA NA Yes

> 地形孔 NA NA 是


HDR NA NA Yes

> HDR 不适用 不适用 是


Textures

> 纹理


Texture Quality Full res Full res NA

> 纹理质量 全分辨率 全分辨率 不适用


Anisotropic Textures Disabled Disabled NA

> 各向异性纹理 已禁用 已禁用 不适用


Texture Streaming No No NA

> 纹理流 不 不 不适用


Particles

> 粒子


Soft Particles No NA NA

> 软粒子 无 NA NA


Particle Raycast Budget 256 256 NA

> 粒子射线预算 256 256 不适用


Terrain

> 地形


Billboards Face Camera Position Yes Yes NA

> 广告牌 面向摄像机位置 是 是 不适用


Shadows

> 阴影


Shadowmask Mode Distance Shadowmask Distance Shadowmask NA

> 阴影遮罩模式距离 阴影遮罩距离 阴影遮罩不适用


Shadows Hard and Soft Shadows NA NA

> 阴影 硬阴影和软阴影 不适用 不适用


Shadow Resolution Medium resolution NA 2048

> 阴影分辨率 中等分辨率 NA 2048


Shadow Projection Stable fit NA NA

> 阴影投影 稳定 适合 NA NA


Shadow Distance 40 NA 50

> 阴影距离 40 NA 50


Shadow Near Plane Offset 3 NA NA

> 阴影近裁剪面偏移 3 不适用 不适用


Shadow Cascades 2 Cascades NA 2

> 影子瀑布 2 瀑布 NA 2


Cascade splits 33/67 NA 12.5/33.8/3.8

> 级联分裂 33/67 NA 12.5/33.8/3.8


Working unit Percent Percent Metric

> 工作单位 百分比 百分比 公制


| Setting | Built-in Render Pipeline | URP | URP Asset settings |
| --- | --- | --- | --- |
| Depth Bias | NA | NA | 1 |
| Normal Bias | NA | NA | 1 |
| Soft Shadows | NA | NA | Yes |
| Async Asset Upload |  |  |  |
| Time Slice | 2 | 2 | NA |
| Buffer Size | 16 | 16 | NA |
| Persistent Buffer | Yes | Yes | NA |
| Level of Detail |  |  |  |
| LOD Bias | 1 | 1 | NA |
| Maximum LOD level | 0 | 0 | NA |
| Meshes |  |  |  |
| Skin Weights | Unlimited | Unlimited | NA |
| Lighting |  |  |  |
| Main Light: | NA | NA | Per pixel |
| • Cast Shadows | NA | NA | Yes |
| • Shadow Resolution | NA | NA |  |
| Additional Lights: | NA | NA | Per pixel |
| • Per Object Limit | NA | NA | 4 |
| • Cast Shadows | NA | NA | Yes |
| • Shadow Atlas Resolution | NA | NA | 2048 |
| • Shadow Resolution tiers | NA | NA | 512/1024/2048 |
| • Cookie Atlas Resolution | NA | NA | 2048 |
| • Cookie Atlas Format | NA | NA | Color high |
| Reflection Probes: | NA | NA |  |
| • Probe Blending | NA | NA | Yes |
| • Box Projection | NA | NA | No |
| Post-processing |  |  |  |
| Grading Mode | NA | NA | Low Dynamic Range |
| LUT size | NA | NA | 32 |
| Fast sRGB/Linear conversion | NA | NA | No |


Setting Built-in Render Pipeline URP URP Asset settings

> 设置内置渲染管线 URP URP 资源设置


Depth Bias NA NA 1

> 深度偏差 NA NA 1


Normal Bias NA NA 1

> 法线偏差 NA NA 1


Soft Shadows NA NA Yes

> 软阴影 NA NA 是


Async Asset Upload

> 异步资产上传


Time Slice 2 2 NA

> 时间片 2 2 NA


Buffer Size 16 16 NA

> 缓冲区大小 16 16 不适用


Persistent Buffer Yes Yes NA

> 持久缓冲区 是 是 不适用


Level of Detail

> 细节程度


LOD Bias 1 1 NA

> LOD 偏差 1 1 NA


Maximum LOD level 0 0 NA

> 最大LOD等级 0 0 不适用


Meshes

> 网格


Skin Weights Unlimited Unlimited NA

> 皮肤权重 无限 无限 NA


Lighting

> 照明


Main Light: NA NA Per pixel

> 主光：每像素 NA NA


• Cast Shadows NA NA Yes

> • 投射阴影 不适用 不适用 是


• Shadow Resolution NA NA

> • 阴影分辨率 NA NA


Additional Lights: NA NA Per pixel

> 附加灯光：NA NA 每像素


• Per Object Limit NA NA 4

> • 每对象限制 NA NA 4


• Cast Shadows NA NA Yes

> • 投射阴影 NA NA 是


• Shadow Atlas Resolution NA NA 2048

> • 阴影图集分辨率 NA NA 2048


• Shadow Resolution tiers NA NA 512/1024/2048

> • 阴影分辨率等级 NA NA 512/1024/2048


• Cookie Atlas Resolution NA NA 2048

> • Cookie Atlas 分辨率 NA NA 2048


• Cookie Atlas Format NA NA Color high

> • Cookie Atlas 格式 NA NA 高色彩


Reflection Probes: NA NA

> 反射探针：不适用 不适用


• Probe Blending NA NA Yes

> • 探针混合 NA NA 是


• Box Projection NA NA No

> • 盒子投影 NA NA 无


Post-processing

> 后处理


Grading Mode NA NA Low Dynamic Range

> 分级模式 NA NA 低动态范围


LUT size NA NA 32

> 查找表大小 NA NA 32


Fast sRGB/Linear conversion NA NA No

> 快速 sRGB/线性 转换 NA NA 否


An option available in URP in Unity 2022 LTS is selecting Temporal Anti-aliasing (TAA) as an anti-aliasing option for the Camera, via Camera > Rendering > Anti- aliasing.

> 在 Unity 2022 LTS 的 URP 中可用的一个选项是通过 Camera > Rendering > Anti-aliasing 为相机选择时间抗锯齿 (TAA) 作为抗锯齿选项。


![](images/page025_img01_766x250.jpeg)


*TAA selected*
*TAA 已选择*


## How to work with Quality settings
## 如何使用质量设置


Quality settings were previously handled in the Quality panel of the Project Settings dialog box.  When using URP, settings are divided between the Quality panel and those for each URP Asset.  The following table shows where each setting can be found.

> 质量设置以前在项目设置对话框的质量面板中进行处理。使用 URP 时，设置分为质量面板和每个 URP 资源的设置。下表显示了每个设置的位置。


## Quality settings when using URP
## 使用 URP 时的质量设置


| Setting | Quality panel | URP Asset |
| --- | --- | --- |
| Rendering |  |  |
| Anti-aliasing |  | √ |
| Render Scale |  | √ |
| Resolution Scaling Fixed DPI Factor | √ |  |
| VSync Count | √ |  |
| Depth Texture |  | √ |
| Opaque Texture |  | √ |
| Opaque Downsampling |  | √ |
| Terrain Holes |  | √ |
| HDR |  | √ |
| Textures |  |  |
| Texture Quality | √ |  |
| Anisotropic Textures | √ |  |
| Texture Streaming | √ |  |
| Particles |  |  |
| Particle Raycast Budget | √ |  |


Setting Quality panel URP Asset

> 设置质量面板 URP 资产


Rendering

> 渲染


Anti-aliasing √

> 抗锯齿 √


Render Scale √

> 渲染缩放 √


Resolution Scaling Fixed DPI Factor √

> 分辨率缩放 固定 DPI 因子 √


VSync Count √

> 垂直同步计数 √


Depth Texture √

> 深度纹理 √


Opaque Texture √

> 不透明纹理 √


Opaque Downsampling √

> 不透明下采样 √


Terrain Holes √

> 地形洞穴 √


HDR √


Textures

> 纹理


Texture Quality √

> 纹理质量 √


Anisotropic Textures √

> 各向异性纹理 √


Texture Streaming √

> 纹理流式传输 √


Particles

> 粒子


Particle Raycast Budget √

> 粒子射线检测预算 √


| Terrain |  |  |
| --- | --- | --- |
| Billboards Face Camera Position | √ |  |
| Shadows |  |  |
| Shadowmask Mode | √ |  |
| Shadow Resolution |  | √ |
| Shadow Distance |  | √ |
| Shadow Cascades |  | √ |
| Cascade splits |  | √ |
| Working unit |  | √ |
| Depth Bias |  | √ |
| Setting | Quality panel | URP Asset |
| Normal Bias |  | √ |
| Soft Shadows |  | √ |
| Async Asset Upload |  |  |
| Time Slice | √ |  |
| Buffer Size | √ |  |
| Persistent Buffer | √ |  |
| Level of Detail |  |  |
| LOD Bias | √ |  |
| Maximum LOD level | √ |  |
| Meshes |  |  |
| Skin Weights | √ |  |
| Lighting |  |  |
| Main Light: |  | √ |
| • Cast Shadows |  | √ |
| • Shadow Resolution |  | √ |
| Additional Lights: |  | √ |
| • Per Object Limit |  | √ |
| • Cast Shadows |  | √ |
| • Shadow Atlas Resolution |  | √ |
| • Shadow Resolution tiers |  | √ |
| • Cookie Atlas Resolution |  | √ |
| • Cookie Atlas Format |  | √ |
| Reflection Probes: | √ |  |
| • Probe Blending |  | √ |
| • Box Projection |  | √ |


Terrain

> 地形


Billboards Face Camera Position √

> 广告牌面向相机位置 √


Shadows

> 阴影


Shadowmask Mode √

> 阴影面具模式 √


Shadow Resolution √

> 阴影分辨率 √


Shadow Distance √

> 阴影距离 √


Shadow Cascades √

> 暗影瀑布 √


Cascade splits √

> 级联拆分 √


Working unit √

> 工作单位 √


Depth Bias √

> 深度偏差 √


Setting Quality panel URP Asset

> 设置质量面板 URP 资产


Normal Bias √

> 正常偏差 √


Soft Shadows √

> 柔和阴影 √


Async Asset Upload

> 异步资产上传


Time Slice √

> 时间片 √


Buffer Size √

> 缓冲区大小 √


Persistent Buffer √

> 持久缓冲 √


Level of Detail

> 细节程度


LOD Bias √

> LOD 偏差 √


Maximum LOD level √

> 最大LOD级别 √


Meshes

> 网格


Skin Weights √

> 蒙皮权重 √


Lighting

> 照明


Main Light: √

> 主光：√


• Cast Shadows √

> • 投射阴影 √


• Shadow Resolution √

> • 阴影分辨率 √


Additional Lights: √

> 附加灯光：√


• Per Object Limit √

> • 每个对象限制 √


• Cast Shadows √

> • 投射阴影 √


• Shadow Atlas Resolution √

> • 阴影地图分辨率 √


• Shadow Resolution tiers √

> • 阴影分辨率等级 √


• Cookie Atlas Resolution √

> • 饼干地图分辨率 √


• Cookie Atlas Format √

> • Cookie Atlas 格式 √


Reflection Probes: √

> 反射探针：√


• Probe Blending √

> • 探针混合 √


• Box Projection √

> • 盒状投影 √


| Post-processing |  |  |
| --- | --- | --- |
| Grading Mode |  | √ |
| LUT size |  | √ |
| Fast sRGB/Linear conversion |  | √ |


Post-processing

> 后处理


Grading Mode √

> 评分模式 √


LUT size √

> 查找表大小 √


Fast sRGB/Linear

> 快速 sRGB/线性


conversion √

> 转换 √


If you switch between Quality options, choose a Quality Level for the Render Pipeline Asset in the Quality panel via Project Settings.  Note that if the Quality Level is not set, the Render Pipeline Asset will default to the one set as the Scriptable Render Pipeline Asset in the Graphics panel.  This can cause some confusion as you attempt to adjust the Quality settings of a URP Asset. For instance, you might accidentally assume that the Quality Level set in the URP Asset is the one currently used by the Scene and Game views.

> 如果你在不同的质量选项之间切换，请通过“项目设置”中的“质量”面板为渲染管线资源选择一个质量级别。请注意，如果未设置质量级别，渲染管线资源将默认为“图形”面板中设置的可编程渲染管线资源。这在你尝试调整 URP 资源的质量设置时可能会引起一些混淆。例如，你可能会误以为在 URP 资源中设置的质量级别就是场景和游戏视图当前使用的质量级别。


![](images/page027_img01_1374x392.jpeg)


*Setting the Quality Level for the Render Pipeline Asset*
*为渲染管线资源设置质量等级*


## Modifying a URP Asset
## 修改 URP 资源


![](images/page027_img02_569x1273.jpeg)


Note: If you have the URP 2D Renderer enabled, some of the options related to 3D rendering in the URP Asset will not impact your final app or game.  The 2D Renderer Asset is available under Scriptable Render Pipeline Settings via Edit > Project Settings > Graphics.

> 注意：如果您启用了 URP 2D Renderer，URP 资源中与 3D 渲染相关的某些选项将不会影响您的最终应用或游戏。2D Renderer 资源可通过 编辑 > 项目设置 > 图形 中的可脚本渲染管线设置获得。


*A URP Asset in the Inspector*
*检查器中的 URP 资源*


This image shows a URP Asset in the Inspector with all of its available settings. See the URP documentation to learn more about each setting.

> 此图像显示了检查器中的 URP 资源及其所有可用设置。有关每个设置的详细信息，请参阅 URP 文档。


The Quality panel for a URP Asset allows you to set the HDR format to 64-bit for better fidelity.  However, be aware that this results in a performance hit and requires additional memory, so avoid this setting on low-end hardware.

> URP 资产的质量面板允许您将 HDR 格式设置为 64 位以获得更好的保真度。但是，请注意，这会导致性能下降并需要额外的内存，因此在低端硬件上应避免使用此设置。


Another feature of the Quality panel is the option to enable LOD Cross Fade. LOD is a technique to reduce the GPU cost needed to render distant meshes. As the Camera moves, different LODs will be swapped to provide the right level of quality. LOD Cross Fade allows for smoother transitions of different LOD geometries and avoids the harsh snapping and popping that occurs during a swap.

> 质量面板的另一个功能是启用 LOD 交叉渐变的选项。LOD 是一种用于降低渲染远处网格所需 GPU 成本的技术。随着摄像机的移动，不同的 LOD 将被交换以提供适当的质量水平。LOD 交叉渐变允许不同 LOD 几何体之间更平滑的过渡，避免在交换过程中出现突兀的跳变和弹出现象。


## Converting an example project from the Built-in Render Pipeline to URP
## 将示例项目从内置渲染管线转换为URP


The Unity demo project Viking Village URP shows off URP capabilities with Light Probes, Reflection Probes, water special effects that use a custom ScriptableRenderPass, shaders converted via Shader Graph, and URP post-processing.  The project is available for free on the Unity Asset Store

> Unity 演示项目 Viking Village URP 展示了 URP 功能，包括光照探针、反射探针、使用自定义 ScriptableRenderPass 的水效果、通过 Shader Graph 转换的着色器，以及 URP 后期处理。该项目可在 Unity 资产商店免费下载。


Open Viking Village URP in the Editor to follow along with the steps in this section.  Start by clicking Add to My Assets to add this demo to the Packages list available in-Editor.

> 在编辑器中打开 Viking Village URP，以便跟随本节中的步骤操作。首先点击“添加到我的资源”，将此演示添加到编辑器中可用的软件包列表中。


![](images/page028_img01_1427x713.jpeg)


*Viking Village URP on the Unity Asset Store*
*Unity 资源商店上的维京村 URP*


Then create a new 3D project from the Unity Hub (you don’t need to use the URP template).  Go to Window > Package Manager, select My Assets > Viking Village URP from the Packages drop-down, and click Import.

> 然后从 Unity Hub 创建一个新的 3D 项目（你不需要使用 URP 模板）。转到窗口 > 包管理器，从包下拉菜单中选择我的资源 > Viking Village URP，然后点击导入。


![](images/page029_img01_1428x872.jpeg)


*Viking Village URP in Package Manager*
*包管理器中的 Viking Village URP*


A couple of warning messages will appear (see below).  The first one warns you that importing a complete project will affect your current Project Settings, but since you’ve created an empty project it’s safe to proceed.  The second warning alerts you about installing or upgrading certain packages.  Click on the default blue button.  This is required to avoid an incorrect lighting setup as the URP default is a linear color space, opposite the Built-in Render Pipeline which defaults to a gamma color space.

> 会出现几个警告信息（见下文）。第一个警告会提示你导入完整项目会影响当前的项目设置，但由于你创建的是空项目，因此可以安全继续。第二个警告提醒你关于安装或升级某些包。点击默认的蓝色按钮。这是必须的，以避免错误的光照设置，因为URP默认使用线性色彩空间，而内置渲染管线默认使用伽马色彩空间。


![](images/page029_img02_520x665.jpeg)


![](images/page029_img03_500x423.jpeg)


*Warning messages that appear while importing
Viking Village URP*

> *导入维京村 URP 时出现的警告信息*


Once the download is complete, the panel shown below will open. Make sure to leave everything selected and click Import.

> 下载完成后，下方显示的面板将会打开。确保保持所有选项被选中，然后点击导入。


![](images/page030_img01_704x1159.jpeg)


*Importing the demo project*
*导入演示项目*


Wait for all the assets to finish importing, then go to the demo located in Viking Village > Scenes > The_Viking_Village.  Click Window > Package Manager, and in the drop-down select Unity Registry, followed by Universal RP.  Update the URP package to 14. x.

> 等待所有资源导入完成，然后前往位于 Viking Village > Scenes > The_Viking_Village 的演示。点击窗口 > 包管理器，在下拉菜单中选择 Unity 注册表，然后选择 Universal RP。将 URP 包更新到 14.x。


![](images/page031_img01_1428x759.jpeg)


*Viking Village in Game view*
*游戏视图中的维京村*


The URP Asset set in the Graphics panel, via the Scriptable Render Pipeline Asset, is named Viking Village > Rendering > VikingVillageUniversal. It is configured for high-end hardware, and therefore, might play at a low frame rate on older hardware.

> 在图形面板中通过可编程渲染管线资产设置的 URP 资产名为 Viking Village > Rendering > VikingVillageUniversal。它为高端硬件配置，因此在旧硬件上可能会以较低的帧率运行。


Follow these steps to test different Quality Levels:

> 按照以下步骤测试不同的质量等级：


1. Generate a set of assets via Window > Rendering > Render Pipeline Converter.

> 1. 通过窗口 > 渲染 > 渲染管线转换器生成一组资源。


2. Choose the Built-in Render Pipeline to URP option, then select Rendering Settings.

> 2. 选择“内置渲染管线到 URP”选项，然后选择“渲染设置”。


3. Click Initialize Converters.

> 3. 点击初始化转换器。


4. A number of Settings options will appear in the panel; Click Convert Assets to create the URP Assets.

> 4. 面板中会出现多个设置选项；点击“转换资源”以创建 URP 资源。


5. The URP Assets will be assigned to the available Quality levels via the Project Settings > Quality panel.

> 5. URP 资源将通过“项目设置 > 质量”面板分配到可用的质量级别。


6. The highest quality asset will replace VikingVillageUniversal in the Graphics panel.  The Viking Village > Rendering > VikingVillageUniversal_ Renderer makes use of Renderer Features and water effects.

> 6. 最高质量的资产将替换图形面板中的 VikingVillageUniversal。Viking Village > 渲染 > VikingVillageUniversal_Renderer 使用了渲染器功能和水效果。


7. To restore these, add the above renderer to the Renderer List and set it as the default for each URP Asset used in Quality Levels. Now you can quickly switch Quality Levels in the Quality panel.

> 7. 要恢复这些，请将上述渲染器添加到渲染器列表中，并将其设置为每个用于质量等级的 URP 资源的默认值。现在，您可以在质量面板中快速切换质量等级。


![](images/page031_img02_1428x480.jpeg)


*Viking Village in Scene view*
*场景视图中的维京村*


![](images/page032_img01_1123x723.jpeg)


# Lighting in URP
# URP中的照明


This section shows how lighting in URP works and describes the differences between the workflows of the two rendering pipelines.

> 本节展示了 URP 中的照明工作原理，并描述了两种渲染管线工作流程的差异。


Start with these resources if you are new to lighting in Unity:

> 如果你是 Unity 照明的新手，可以从这些资源开始：


- Lighting documentation
  > 照明文档
- Introduction to lighting and rendering
  > 照明与渲染入门
- The art of lighting game environments
  > 游戏环境照明的艺术
- Real-time lighting in Unity
  > Unity中的实时光照
- Harnessing light with the URP and the GPU Lightmapper
  > 使用 URP 和 GPU 光照烘焙器来利用光


If you convert a project from the Built-in Render Pipeline to URP, you might notice differences in the lighting.  This is because the Built-in Render Pipeline uses a gamma lighting model by default and URP uses a linear model.  As such, any light with an intensity value differing from 1. 0 will need to be adjusted.

> 如果你将一个项目从内置渲染管线转换到URP，你可能会注意到照明的差异。这是因为内置渲染管线默认使用伽马照明模型，而URP使用线性模型。因此，任何光照强度值不为1.0的光源都需要进行调整。


There are also differences in where to find the Settings controls in-Editor, as well as how to handle the challenge of widely differing hardware specs. The rest of this section covers some tricks you can use to achieve balance between graphic fidelity and performance.

> 在编辑器中，设置控制的位置也存在差异，以及如何应对硬件规格差异很大的挑战。本节的其余部分将介绍一些技巧，帮助你在图形保真度和性能之间取得平衡。


As before, you’ll set properties in the three places listed here.  A and B are essentially the same for both render pipelines, while C applies to URP only:

> 和以前一样，你将在这里列出的三个地方设置属性。A 和 B 对两种渲染管线基本相同，而 C 仅适用于 URP：


A. Window > Rendering > Lighting: This panel allows you to set lightmapping and environment settings, and view real-time and baked lightmaps. It is unchanged from the Built-in Render Pipeline to URP.

> A. 窗口 > 渲染 > 灯光：此面板允许您设置光照贴图和环境设置，以及查看实时和烘焙的光照贴图。从内置渲染管线到 URP，该面板没有变化。


B. Light Inspector: There are significant differences between the Built-in Render Pipeline and URP Inspectors. See the Light Inspector section for details.

> B. 光照检查器：内置渲染管线和URP检查器之间存在显著差异。有关详细信息，请参阅光照检查器部分。


C. URP Asset Inspector: This is the principal place where you will set shadows. Lighting in URP relies heavily on the settings chosen in this panel.

> C. URP 资源检查器：这是设置阴影的主要位置。URP 中的照明在很大程度上依赖于在此面板中选择的设置。


Quality settings are handled via Edit > Project Settings > Quality in the Built-in Render Pipeline. In URP, this depends on the URP Asset settings which can be swapped using the Quality panel (see the Quality settings section).

> 质量设置通过内置渲染管线中的 编辑 > 项目设置 > 质量 来处理。在 URP 中，这取决于 URP 资源设置，可以通过质量面板进行切换（参见质量设置部分）。


As the focus here is on lighting, the methods apply to materials that use the shaders in the following table.

> 由于这里的重点是照明，这些方法适用于使用下表中着色器的材质。


## URP shaders for lit scenes
## 用于光照场景的URP着色器


| Shader | Description |
| --- | --- |
| Complex Lit | This shader has all the features of the Lit Shader. Select it when using the Clear Coat option to give a metallic sheen to a car, for example . The specular reflection is calculated twice – once for the base layer, and again to simulate a transparent thin layer on top of the base layer . |
| Lit | The Lit Shader lets you render real-world surfaces, such as stone, wood, glass, plastic, and metals with photorealistic quality . The light levels and reflections look lifelike and react across various lighting conditions, from bright sunlight to a dark cave . This is the default choice for most materials that use lighting . It supports baked, mixed, and real-time lighting, and works with Forward or Deferred rendering. It is a physically based shading (PBS) model. Due to the complexity of the shading calculations, it’s best to avoid using this shader on low-end mobile hardware . |
| Simple Lit | This shader is not physically based. It uses a non-energy conserving Blinn-Phong shading model and gives a less photorealistic result . Nonetheless, it can provide an excellent visual appearance. It is more suited to use on non-physically based projects when targeting low-end mobile devices . |
| Baked Lit | This shader provides a performance boost for objects that don’t need to support real-time lighting, including distant static objects that will never be affected by dynamic objects, real-time lights, or dynamic shadows . |


Shader Description

> 着色器描述


Complex Lit This shader has all the features of the Lit Shader. Select it when using the Clear Coat option to give a metallic sheen to a car, for example.  The specular reflection is calculated twice – once for the base layer, and again to simulate a transparent thin layer on top of the base layer.

> 复杂光照 此着色器具有光照着色器的所有功能。在使用清漆选项时选择它，例如可以为汽车提供金属光泽。镜面反射会被计算两次——一次针对基础层，另一次用于模拟基础层上方的透明薄层。


Lit The Lit Shader lets you render real-world surfaces, such as stone, wood, glass, plastic, and metals with photorealistic quality.  The light levels and reflections look lifelike and react across various lighting conditions, from bright sunlight to a dark cave.

> Lit Shader 让你能够渲染现实世界的表面，例如石头、木材、玻璃、塑料和金属，达到逼真的效果。光照强度和反射效果看起来自然，并能在各种光照条件下做出反应，从明亮的阳光到黑暗的洞穴。


This is the default choice for most materials that use lighting. It supports baked, mixed, and real-time lighting, and works with Forward or Deferred rendering.

> 这是大多数使用光照的材质的默认选择。它支持烘焙、混合和实时光照，并且适用于前向或延迟渲染。


It is a physically based shading (PBS) model. Due to the complexity of the shading calculations, it’s best to avoid using this shader on low-end mobile hardware.

> 它是一个基于物理的着色（PBS）模型。由于着色计算的复杂性，最好避免在低端移动硬件上使用这个着色器。


Simple Lit This shader is not physically based. It uses a non-energy conserving Blinn-Phong shading model and gives a less photorealistic result.  Nonetheless, it can provide an excellent visual appearance. It is more suited to use on non-physically based projects when targeting low-end mobile devices.

> 简单光照 这个着色器不是基于物理的。它使用非能量守恒的Blinn-Phong着色模型，并且效果不那么逼真。不过，它仍然可以提供出色的视觉效果。它更适合在针对低端移动设备的非物理基础项目中使用。


Baked Lit This shader provides a performance boost for objects that don’t need to support real-time lighting, including distant static objects that will never be affected by dynamic objects, real-time lights, or dynamic shadows.

> 焙烤光照 这个着色器为不需要支持实时光照的对象提供性能提升，包括那些永远不会受到动态对象、实时光源或动态阴影影响的远处静态对象。


## Built-in Render Pipeline vs URP lighting falloff and attenuation
## 内置渲染管线与 URP 光照衰减和衰弱


Another difference between the Built-in Render Pipeline and URP is how they compute light falloff/attenuation that applies to Spot and Point lights.

> 内置渲染管线和URP之间的另一个区别是它们如何计算应用于聚光灯和点光源的光衰减/减弱。


URP uses the physically based InverseSquared falloff, described here. The Built-in Render Pipeline uses the Legacy falloff, which is not physically based, as described on the same page.  The light radius affects the falloff, which can result in lights with a big radius, and thereby impact culling performance as the light will touch more objects than necessary.

> URP 使用物理基础的平方反比衰减，如此处所述。内置渲染管线使用的是非物理基础的传统衰减，如同一页面所述。光源半径会影响衰减，这可能导致半径较大的光源，从而影响剔除性能，因为光会影响比必要更多的对象。


Lit or Simple Lit?

> 酷还是简单酷？


The choice between a Lit Shader and Simple Lit Shader is largely an artistic decision. It is easier for artists to get a realistic render using the Lit Shader, but if a more stylized render is desired, Simple Lit provides stellar results.

> 在 Lit Shader 和 Simple Lit Shader 之间的选择很大程度上是一个艺术决策。使用 Lit Shader，艺术家更容易获得逼真的渲染效果，但如果想要更具风格化的渲染效果，Simple Lit 则可以提供出色的结果。


![](images/page034_img01_1440x820.jpeg)


*Comparing scenes rendered using different shaders: The top-left image uses the Lit Shader, the top-right, the Simple Lit
Shader, and the bottom image, the Baked Lit Shader.*

> *比较使用不同着色器渲染的场景：左上角的图像使用了光照着色器，右上角的图像使用了简单光照着色器，下方的图像使用了烘焙光照着色器。*


It’s possible to implement your own custom lighting model by writing a custom shader or using Shader Graph (see the Additional tools chapter).

> 可以通过编写自定义着色器或使用 Shader Graph（参见“附加工具”一章）来实现你自己的自定义光照模型。


## Lighting overview
## 照明概述


Lights are divided into Main Light and Additional Lights in URP. The Main Light is the most significant Directional light. This is either the brightest light or the one set via Window > Rendering > Lighting > Environment > Sun Source.

> 在 URP 中，灯光分为主光源和附加灯光。主光源是最重要的方向光。它要么是最亮的灯光，要么是通过窗口 > 渲染 > 灯光 > 环境 > 太阳源设置的灯光。


![](images/page035_img01_838x448.jpeg)


*Setting the Sun Source*
*落日之源*


Later in the guide, you’ll learn how to use the URP Asset settings to set the number of dynamic lights that affect an object via the Object Per Light limit, which is capped at eight for the URP Forward Renderer.  However, the number of dynamic lights that can be used per Camera is also limited by different hardware, as shown in the following table.

> 在本指南的后面，你将学习如何使用 URP 资源设置，通过“每光源对象限制”来设置影响对象的动态光数量，该限制在 URP 前向渲染器中最多为八个。然而，每个摄像机可使用的动态光数量也受到不同硬件的限制，如下表所示。


## Camera light limits when using the URP Forward Renderer
## 使用 URP 前向渲染器时的相机光源限制


| Light type | Category | Maximum possible lights rendered (non-mobile) | Maximum possible lights rendered (mobile) | Maximum possible lights rendered (OpenGLES 2 .0) | Supports shadows |
| --- | --- | --- | --- | --- | --- |
| Directional | Main | 1 | 1 | 1 | True |
| Spot | Additional | 256* | 32* | 16* | True |
| Point | Additional | 256* | 32* | 16* | True |
| Directional | Additional | 256* | 32* | 16* | False |


Supports shadows

> 支持阴影


Maximum possible lights rendered (OpenGLES 2. 0)

> 最大可渲染灯光数（OpenGLES 2.0）


Maximum possible lights rendered (mobile)

> 最大可渲染灯光（移动设备）


Light type Category Maximum possible lights rendered (non-mobile)

> 光类型 分类 最大可渲染灯光数（非移动端）


Directional Main 1 1 1 True

> 方向主 1 1 1 真


Spot Additional 256* 32* 16* True

> 现货 额外 256* 32* 16* 真


Point Additional 256* 32* 16* True

> 点 额外 256* 32* 16* 真


Directional Additional 256* 32* 16* False

> 方向附加 256* 32* 16* 假


** All Additional Lights share the same budget.*

> ** 所有附加灯光共用相同的预算。*


When you cull a scene, choose up to the maximum number of supported dynamic lights for that frame.  Meanwhile, when rendering an object, choose only the most significant of these lights to light each object dynamically.

> 当你筛选一个场景时，为该帧选择最多支持的动态光源数量。与此同时，在渲染一个物体时，只选择这些光源中最重要的光源来动态照亮每个物体。


Projects with a small number of dynamic lights might not encounter any issues, however, as you add more lights, you might experience light popping as different lights are dynamically culled.  Of course, there is a performance cost to having more dynamic lights in a scene.  Each dynamic light will need to be culled against the Camera and then sorted by priority.  There is also the cost of rendering each light per object.  As always, try to maintain a balance between fidelity and performance.

> 具有少量动态灯光的项目可能不会遇到任何问题，然而，随着你添加更多的灯光，当不同的灯光被动态裁剪时，你可能会遇到灯光闪烁的情况。当然，在场景中拥有更多动态灯光会带来性能成本。每个动态灯光都需要相对于摄像机进行裁剪，然后按优先级排序。每个对象渲染每个灯光也会有成本。像往常一样，尝试在真实性和性能之间保持平衡。


Real-time and Mixed Mode lights

> 实时和混合模式灯光


Real-time and Mixed Mode lights are first culled against the Camera

> 实时和混合模式的灯光首先会根据摄像机进行剔除


frustum. If occlusion culling is enabled, lights hidden by other objects in

> 截锥。如果启用了遮挡剔除，被其他物体遮挡的光源在


the scene are also culled.

> 这些场景也被删减了。


The visible list of lights that survive the culling process is then sorted

> 经过剔除过程后存活下来的可见光列表随后会被排序


by each light’s distance from the Camera. If there are visible lights, the

> 按每个灯光与摄像机的距离。如果有可见的灯光，


limits in the table above come into play.  For example, if you have 1,000

> 上表中的限制就会发挥作用。例如，如果你有1,000


lights in the scene but only 200 are visible to the Camera, all those

> 场景中的灯光，但摄像机只能看到200个，所有那些


would fit the limit for non-mobile platforms.

> 适合非移动平台的限制。


Now the list of visible lights is culled per object. Lights are sorted

> 现在每个对象的可见光列表都会被筛选。光源已排序


by intensity at the pivot of the object – this way, brighter lights are

> 通过物体的枢轴处的强度——这样，更亮的光线会


prioritized first. If an object is affected by more than the maximum

> 优先处理。如果一个对象受到的影响超过最大值


number of lights allowed per object, the excessive lights are discarded.

> 每个物体允许的灯光数量，超过的灯光将被丢弃。


Consider the following options if you are hitting light limits:

> 如果您达到了光线限制，请考虑以下选项：


- If the light’s position and intensity are static, bake it and use Light Probes
  > 如果光源的位置和强度是静态的，就烘焙它并使用光照探针

to add the light to the rendering of dynamic geometry.  See the section on
Light Probes for more information.

> 将光添加到动态几何体的渲染中。有关更多信息，请参见光探针部分。

- Use Light Layers to limit which geometry is affected by which light.
  > 使用光照层来限制哪部分几何体受到哪种光照的影响。
- Limit the range of the light. This option does not apply to Directional lights,
  > 限制光的范围。此选项不适用于方向光。

as they’re global.

> 因为它们是全球性的。

- Fake the lighting using emissive materials.
  > 使用自发光材料模拟照明。


The light limits discussed here are those that apply with the Forward Renderer – the default renderer when using URP.

> 这里讨论的光照限制是适用于前向渲染器的——在使用URP时的默认渲染器。


The Forward Renderer uses a single-pass approach to calculate the lighting of an object in a single draw call.  This is a performant option, however, as GPU limitations restrict the number of lights that an object can consider when setting the color for a pixel. If you’re targeting high-end hardware, you can avoid these limitations by using the Deferred Rendering Path in URP

> 前向渲染器使用单次传递的方法在一次绘制调用中计算对象的光照。这是一种高性能的选项，但由于 GPU 的限制，在为像素设置颜色时，一个对象可以考虑的光源数量是有限的。如果你针对高端硬件，可以通过在 URP 中使用延迟渲染路径来避免这些限制。


## Rendering path comparison
## 渲染路径比较


Unity 2022 LTS provides three options for rendering: Forward, Forward+, and Deferred.

> Unity 2022 LTS 提供三种渲染选项：前向渲染、前向+渲染和延迟渲染。


| Feature | Forward | Forward+ | Deferred |
| --- | --- | --- | --- |
| Maximum number of real-time lights per object | 9 | Unlimited; per-Camera limit applies | Unlimited |
| Per pixel normal encoding | No encoding (accurate normal values) | No encoding (accurate normal values) | Two options: • Quantization of normals in G-buffer (loss of accuracy, better performance) • Octahedron encoding (accurate normals, might have significant performance impact on mobile GPUs) For more information, see Encoding of normals in G-buffer . |
| MSAA | Yes | Yes | No |
| Vertex lighting | Yes | No | No |
| Camera stacking | Yes | Yes | Supported with a limitation: Unity renders only the base Camera using the Deferred path; Unity renders all overlay Cameras using the Forward Rendering path |


Feature Forward Forward+ Deferred

> 功能 Forward Forward+ 延期


Maximum number of real-time lights per object

> 每个对象的实时光源最大数量


9 Unlimited; per-Camera limit applies

> 9 无限；每台相机有限制


Unlimited

> 无限


Per pixel normal encoding No encoding (accurate normal values)

> 每像素法线编码 无编码（准确的法线值）


No encoding (accurate normal values)

> 无编码（准确的正常值）


Two options:

> 两个选项：


• Quantization of normals in G-buffer (loss of accuracy, better performance)

> • G 缓冲区法线量化（精度损失，性能更好）


• Octahedron encoding (accurate normals, might have significant performance impact on mobile GPUs)

> • 八面体编码（精确法线，可能对移动GPU有显著性能影响）


For more information, see Encoding of normals in G-buffer

> 有关更多信息，请参见 G 缓冲区中法线的编码


MSAA Yes Yes No

> MSAA 是 是 否


Vertex lighting Yes No No

> 顶点光照 是 否 否


Camera stacking Yes Yes Supported with a limitation: Unity renders only the base Camera using the Deferred path; Unity renders all overlay Cameras using the Forward Rendering path

> 摄像机堆叠 是 的 支持，但有限制：Unity 仅使用延迟渲染路径渲染基础摄像机；Unity 使用前向渲染路径渲染所有叠加摄像机


Use the Universal Renderer Data asset to switch between the rendering paths.

> 使用通用渲染器数据资产在渲染路径之间切换。


![](images/page037_img01_1038x503.jpeg)


*Choosing a rendering path*
*选择渲染路径*


When using Forward+, a number of URP Asset Lighting settings are overridden:

> 使用 Forward+ 时，一些 URP 资源的照明设置会被覆盖：


- Main Light: The value of this property is Per Pixel, regardless of the value
  > 主光：此属性的值为每像素，无论数值是多少

you select.

> 你选择。

- Additional Lights: The value of this property is Per Pixel, regardless of the
  > 附加灯光：此属性的值为每像素，无论

value you select.

> 你选择的值。

- Additional Lights > Per Object Limit: Unity ignores this property.
  > 附加灯光 > 每个对象限制：Unity 会忽略此属性。
- Reflection Probes > Probe Blending: Reflection Probe blending is always on.
  > 反射探针 > 探针混合：反射探针混合始终开启。


## Light Inspector
## 光线检查器


The Light Inspector is one of three places where you can set up lighting.

> 光线检查器是你可以设置照明的三个地方之一。


Just as with the Built-in Render Pipeline, URP supports Directional, Spot, Point, and Area lights, though Area lights only work in Baked Indirect Mode. See the Light Mode section for more details.

> 正如内置渲染管线一样，URP 支持定向光、聚光灯、点光源和面光源，尽管面光源仅在烘焙间接模式下工作。更多详细信息请参阅光照模式部分。


![](images/page038_img01_1428x647.jpeg)


*A side-by-side comparison of the Light Inspector panel in URP (left) and the Built-in Render Pipeline (right)*
*URP（左）和内置渲染管线（右）中光照检查器面板的并排比较*


The image above shows how light properties are presented in the two versions of the Light Inspector. The URP version has five groupings of controls, based on whether the light is Directional or Point, and an additional Shape grouping for Spot and Area lights.

> 上图显示了在两种版本的光源检查器中光属性的呈现方式。URP 版本根据光源是方向光还是点光分为五组控制，并为聚光灯和区域光增加了一个形状分组。


This table lists the differences between the URP and Built-in Render Pipeline Inspector

> 此表列出了 URP 与内置渲染管线检查器之间的差异


| URP Light Inspector properties | Description | Built-in Render Pipeline Light Inspector properties |
| --- | --- | --- |
| Light Appearance | Choose between Color or Filter and Temperature . Color sets the emitted light color . Filter and Temperature use both a color (filter) and a temperature to switch between cool and warm lighting . | NA |


URP Light Inspector properties Description Built-in Render Pipeline Light Inspector properties

> URP 光照检查器属性 描述 内置渲染管线光照检查器属性


NA


Light Appearance Choose between Color or Filter and Temperature.  Color sets the emitted light color.  Filter and Temperature use both a color (filter) and a temperature to switch between cool and warm lighting.

> 光外观 在颜色或滤镜与温度之间进行选择。颜色设置发出的光的颜色。滤镜和温度同时使用颜色（滤镜）和温度，在冷光和暖光之间切换。


| Bias | Bias controls shadow acne . The default is to use the URP Asset . Alternatively, you can set custom values using this Inspector. | Bias/Normal Bias |
| --- | --- | --- |
| Light Cookie | If a texture is set to use a light cookie and the light type is Directional, then a new panel will allow you to control the x and y size of the cookie, as well as its offset . A cookie for a Point light must be a cubemap . URP supports colored cookies, whereas the Built-in Render Pipeline is greyscale only . | Cookie |
| Shape: Spot | You can now control both the inner and outer cone angles for Spot lights . | Spot Angle, Range |
| Shape: Area | This is used to control the shape of an Area light . | Shape, Width, Height, Radius |
| NA | This is easily reproduced using a billboard or a Fresnel shader controlling the alpha value of a sphere that sits at the center of the light . See the section on Halo light for more information . | Draw Halo |
| NA | Check out the Lens Flare section to see how to implement a Lens Flare in URP. | Flare |


Bias/Normal Bias

> 偏差/正常偏差


Bias Bias controls shadow acne.  The default is to use the URP Asset.  Alternatively, you can set custom values using this Inspector.

> 偏差偏差控制阴影痘痘。默认是使用 URP 资源。或者，你可以使用此检查器设置自定义值。


Cookie

> 饼干


Light Cookie If a texture is set to use a light cookie and the light type is Directional, then a new panel will allow you to control the x and y size of the cookie, as well as its offset.  A cookie for a Point light must be a cubemap.  URP supports colored cookies, whereas the Built-in Render Pipeline is greyscale only.

> 光照贴图（Cookie） 如果纹理设置为使用光照贴图且光类型为方向光，则会出现一个新面板，允许你控制贴图的 x 和 y 尺寸，以及其偏移。 点光源的贴图必须为立方体贴图。 URP 支持彩色贴图，而内置渲染管线仅支持灰度贴图。


Shape: Spot You can now control both the inner and outer cone angles for Spot lights.

> 形状：聚光灯 现在您可以控制聚光灯的内锥角和外锥角。


Spot Angle, Range

> 光斑角度，范围


Shape: Area This is used to control the shape of an Area light.

> 形状：区域 这用于控制区域光的形状。


Shape, Width, Height, Radius

> 形状，宽度，高度，半径


Draw Halo

> 画光环


NA This is easily reproduced using a billboard or a Fresnel shader controlling the alpha value of a sphere that sits at the center of the light.  See the section on Halo light for more information.

> NA 这可以很容易地通过使用广告牌或控制位于光中心的球体 alpha 值的菲涅耳着色器来重现。更多信息请参见光晕光部分。


NA Check out the Lens Flare section to see how to implement a Lens Flare in URP. Flare

> 请查看镜头光晕部分，了解如何在URP中实现镜头光晕。光晕


## Lighting a new scene
## 为新场景布光


![](images/page039_img01_868x234.jpeg)


*Creating a Lighting Settings Asset*
*创建灯光设置资源*


The first step to lighting a new scene for URP is to create a new Lighting Settings Asset (see image above).  Open Window > Rendering > Lighting, and once you’re on the Scene tab, click New Lighting Settings, and give the new asset a name. The settings that you apply in Lighting panels are now saved to it. Switch between settings by switching the Lighting Settings Asset.

> 为 URP 照亮新场景的第一步是创建一个新的 Lighting Settings 资源（见上图）。打开窗口 > 渲染 > 照明，一旦你进入场景选项卡，点击“新建 Lighting Settings”，并为新资源命名。你在照明面板中应用的设置现在会保存到该资源中。通过切换 Lighting Settings 资源来切换设置。


## Ambient or Environment lighting
## 环境光


There is no change in the way that Ambient/Environment lighting is defined from the Built-in Render Pipeline to URP.  The main ambient light is calculated from the panel accessible via Window > Rendering > Lighting > Environment.

> 从内置渲染管线到通用渲染管线（URP），环境/环境光的定义方式没有变化。主要的环境光是通过窗口 > 渲染 > 光照 > 环境 可访问的面板计算得出的。


![](images/page040_img01_1040x1016.jpeg)


*The available settings for lighting in the Environment panel*
*环境面板中可用的照明设置*


You can set Environment Lighting to use the scene’s Skybox, with an option to adjust the Intensity, Gradient, or Color.

> 你可以将环境光设置为使用场景的天空盒，并可以选择调整强度、渐变或颜色。


![](images/page040_img02_847x505.jpeg)


*Environment Lighting options*
*环境光选项*


## Shadows
## 阴影


The biggest change from working with the Built-in Render Pipeline to URP lies in how you set up shadows.

> 从使用内置渲染管线到URP，最大的变化在于你设置阴影的方式。


Shadow settings are no longer available via Project Settings > Quality. As discussed earlier, you need a Renderer Data object and a Render Pipeline Asset when using URP.  The section on setting up a project for URP covers how to view your scene via Render Pipeline Asset, which you can use to define the fidelity of your shadows.

> 在“项目设置 > 质量”中不再提供阴影设置。如前所述，使用 URP 时需要一个渲染器数据对象和一个渲染管线资源。在为 URP 设置项目的部分中，介绍了如何通过渲染管线资源查看你的场景，你可以使用它来定义阴影的精细度。


![](images/page041_img01_1042x532.jpeg)


*The URP Asset*
*URP 资源*


## Main Light Shadow Resolution
## 主光阴影分辨率


The Lighting and Shadow groups in the URP Asset are key to setting up shadows in your scene.  First, set the Main Light Shadow to Disabled or Per Pixel, then go to the checkbox to enable Cast Shadows.  The last setting is the resolution of the shadow map.

> URP 资源中的灯光和阴影组是设置场景阴影的关键。首先，将主光阴影设置为禁用或每像素，然后勾选复选框以启用投射阴影。最后一个设置是阴影贴图的分辨率。


If you’ve worked with shadows in Unity before, you know that real-time shadows require rendering a shadow map that contains the depth of objects from the perspective of the light.  The higher the resolution of this shadow map, the higher the visual fidelity – though both more processing power and increased memory are required. Factors that increase shadow processing include:

> 如果你以前在 Unity 中使用过阴影，你就会知道实时阴影需要渲染一个阴影贴图，该贴图包含从光源视角下物体的深度。阴影贴图的分辨率越高，视觉效果就越逼真——不过这也需要更多的处理能力和增加的内存。增加阴影处理的因素包括：


- The number of Shadow Casters rendered in the shadow map –
  > 在阴影贴图中渲染的投影者数量 –

this number for the Main Light depends on the Shadow Distance
(far plane of shadow frustum)

> 主光的这个数值取决于阴影距离（阴影视锥的远平面）

- Shadow Receivers that are visible (you have to encompass them all)
  > 可见的阴影接收器（你必须涵盖它们全部）
- Shadow Cascades splits
  > 暗影瀑布分裂
- Shadow filtering (Soft Shadows)
  > 阴影过滤（柔和阴影）


The highest resolution isn’t always ideal.  For example, the Soft Shadows option has the effect of blurring the map. In the following image of a cartoon-like haunted room, you can see that the chair in the foreground casts a shadow on the desk drawers, which appears too crisp when the resolution is greater than 1024.

> 最高分辨率并不总是理想的。例如，柔和阴影选项会使地图变得模糊。在下面这张卡通风格的鬼屋房间图片中，你可以看到前景的椅子在书桌抽屉上投下了阴影，当分辨率超过1024时，这个阴影显得过于清晰。


![](images/page042_img01_1428x1064.jpeg)


Setting the Shadow Resolution for the Main Light: The resolution is set to 256 in the top-left image, 512 in the top-right image, 1024 in the middle-left image, 2048 in the middle-right image, and 4096 in the bottom image.

> 设置主光源的阴影分辨率：左上图的分辨率设置为256，右上图为512，中左图为1024，中右图为2048，底部图为4096。


## Main Light: Shadow Max Distance
## 主光源：阴影最大距离


![](images/page042_img02_1436x1147.jpeg)


*Varying Max Distance for the Main Light Shadow: Top-left image – 10, top-right image – 30, bottom-left image – 60,
bottom-right image – 400*

> *主光影的最大距离变化：左上图 – 10，右上图 – 30，左下图 – 60，右下图 – 400*


Another important setting for the Main Light Shadow is Max Distance. This is set in scene units. In the image above, the poles are 10 units apart. The Max Distance varies from 10 to 400 units.  Notice that only the first pole casts a shadow, and this is cut short at 10 units from the Camera location.  At 60 units (bottom-left image), all shadows are in view – the shadow fidelity is adequate. When the Max Distance is much greater than the visible assets, the shadow map is being spread over too large an area.  This means that the region in-shot has a much lower resolution than required.

> 主光源阴影的另一个重要设置是最大距离（Max Distance）。该值以场景单位设置。在上图中，电线杆相隔 10 个单位。最大距离的范围是 10 到 400 个单位。注意，只有第一个电线杆投射阴影，并且阴影在离摄像机位置 10 个单位时被截断。在 60 个单位（左下图）处，所有阴影都在视野中——阴影细节足够。当最大距离远大于可见资产时，阴影贴图会被铺展到过大的区域。这意味着镜头中的区域分辨率远低于所需。


The Max Distance property needs to relate directly to what the user can see, as well as the units used in the scene.  Aim for the minimum distance that gives acceptable shadows (see note below). If the player only sees shadows from dynamic objects 60 units from the Camera, then set Max Distance to 60. When the Lighting Mode for Mixed Lights is set to Shadowmask, the shadows of objects beyond Shadow Distance are baked. If this was a static scene then you would see shadows on all objects, but only dynamic shadows would be drawn up to the Shadow Distance.

> 最大距离属性需要直接与用户可见的内容以及场景中使用的单位相关。目标是设定能够产生可接受阴影的最小距离（见下方注释）。如果玩家只能看到相机 60 单位范围内的动态物体阴影，则将最大距离设置为 60。当混合光照的照明模式设置为 Shadowmask 时，超出阴影距离的物体阴影会被烘焙。如果这是一个静态场景，那么你会在所有物体上看到阴影，但只有在阴影距离范围内才会绘制动态阴影。


Note: URP only supports Stable Fit Shadow Projection, which relies on the user to set up the Max Distance. The Built-in Render Pipeline supports both Stable Fit and Close Fit for the Shadow Projection property. In the latter mode, the bottom-left and -right images would have the same quality, as Close Fit reduces the shadow distance plane to fit the last caster.  The disadvantage is that, since Close Fit changes the shadow frustum “dynamically,” it can cause a shimmer/dancing effect in the shadows.

> 注意：URP 仅支持稳定适配阴影投射（Stable Fit Shadow Projection），这需要用户设置最大距离。内置渲染管线（Built-in Render Pipeline）支持阴影投射属性中的稳定适配（Stable Fit）和紧密适配（Close Fit）。在后一种模式下，左下角和右下角的图像将具有相同的质量，因为紧密适配会将阴影距离平面缩小以适应最后一个投影体。缺点是，由于紧密适配会“动态”更改阴影视锥（shadow frustum），可能会导致阴影产生闪烁/跳动效果。


## Shadow Cascades
## 影瀑


As assets disappear into the distance due to perspective, it is convenient to decrease Shadow Resolution, thereby devoting more of the shadow map to shadows closer to the Camera.  Shadow Cascades can help with this.

> 由于透视作用，随着物体向远处消失，降低阴影分辨率是很方便的，这样可以将更多的阴影图分配给靠近摄像机的阴影。阴影级联可以对此有所帮助。


The images below show the shadow map of the scene with the chair and desk in the haunted room.  The cascade count is 1 in the image to the left.  The map takes up the whole area. In the image to the right, the cascade count is 4. Notice that the map includes four different maps, with each area receiving a lower resolution map.

> 下列图像显示了鬼屋房间中带椅子和书桌场景的阴影贴图。左侧图像的级联数量为1。贴图占据了整个区域。在右侧图像中，级联数量为4。注意，该贴图包含四个不同的贴图，每个区域得到的贴图分辨率更低。


A cascade count of 1 is likely to give the best result for small scenes like this. But if your Max Distance is a large value, then a cascade count of 2 or 3 will give better shadows for foreground objects, as these receive a larger proportion of the shadow map.  Notice that the chair in the left image is much bigger, resulting in a sharper shadow.

> 级联数量为 1 在像这样的较小场景中可能会产生最佳效果。但如果您的最大距离值很大，那么级联数量为 2 或 3 将为前景物体提供更好的阴影，因为它们接收到的阴影图比例更大。注意左图中的椅子要大得多，因此阴影更清晰。


![](images/page044_img01_1119x518.png)


*Shadow map when cascade count is set to 1 (left image) and 4 (right image)*
*当级联数量设置为1（左图）和4（右图）时的阴影贴图*


You can adjust the start and end ranges for each section of the cascade using the draggable pointers, or by setting the units in the relevant fields (see following image). Always adjust Max Distance to a value that is a close fit for your scene and choose the slider positions carefully. If you use metric as the working unit, always choose the last cascade to be, at most, the distance of the last Shadow Caster.

> 您可以使用可拖动的指针调整每个级联部分的起始和结束范围，或者通过在相关字段中设置单位来调整（见下图）。始终将最大距离调整为与您的场景接近的值，并仔细选择滑块位置。如果您使用公制作为工作单位，请始终选择最后一个级联的距离最多为最后一个投影物体的距离。


![](images/page044_img02_872x446.jpeg)


## Additional Light Shadows
## 附加光影


![](images/page044_img03_870x390.jpeg)


*Settings available for Additional Lights in URP Asset*
*URP 资源中可用的附加灯光设置*


Note: URP does not support shadows for additional Directional lights. Remember, the Main light is always the brightest Directional light. For Additional lights with shadows, use a Point or Spot light.

> 注意：URP 不支持额外方向光的阴影。请记住，主光源始终是最亮的方向光。对于带阴影的额外光源，请使用点光源或聚光灯。


Having sorted the shadows for the Main Light, it’s time to move on to Additional Lights Mode.  Enable additional lights to cast shadows by setting the Additional Lights Mode for the URP Asset to Per Pixel. While the mode can be set to Disabled, Per Vertex, or Per Pixel (see above image), only the latter works with shadows.

> 在为主光源整理好阴影之后，现在是时候进入附加光源模式了。通过将 URP 资源的附加光源模式设置为每像素来启用附加光源投射阴影。虽然该模式可以设置为禁用、每顶点或每像素（见上图），但只有每像素模式可以与阴影一起使用。


Check the Cast Shadows box.  Then, select the resolution of the Shadow Atlas. This is the map that will be used to combine all the maps for every light casting shadows.  Bear in mind that a Point light casts six shadow maps, creating a cubemap, since it casts light in all directions.  This makes a Point light the most demanding performance-wise.  The individual resolution of an additional light shadow map is set using a combination of the three Shadow Resolution tiers, plus the resolution chosen via the Light Inspector when selecting the light in the Hierarchy window.

> 勾选“投射阴影”框。然后，选择阴影图集的分辨率。这张图将用于合并所有投射阴影的光源的地图。请记住，点光源会投射六张阴影图，形成一个立方体贴图，因为它在所有方向投射光线。这使得点光源在性能上需求最大。额外光源阴影图的单独分辨率是通过三种阴影分辨率等级的组合，以及在层次窗口中选择光源时，通过光源检查器选择的分辨率来设置的。


![](images/page045_img01_852x290.png)


*Shadows group in the Light Inspector*
*光照检查器中的阴影组*


In the haunted room, there is a Spot light over the mirror and a Point light over the desk.  There are also seven maps.  To fit these seven maps onto a 1024px square map, the size of each map needs to be 256px or smaller. If you exceed this size, the resolution of shadow maps will shrink to fit the atlas, resulting in a warning message in the console.

> 在鬼屋房间里，镜子上方有一个聚光灯，书桌上方有一个点光源。还有七张地图。要将这七张地图放入一个1024像素的方形地图中，每张地图的大小需要为256像素或更小。如果超过此大小，阴影地图的分辨率将会缩小以适应图集，导致控制台中出现警告信息。


| Number of maps | Atlas tiling | Atlas size (multiply shadow tier size by) |
| --- | --- | --- |
| 1 | 1x1 | 1 |
| 2–4 | 2x2 | 2 |
| 5–16 | 4x4 | 4 |


Number of maps Atlas tiling Atlas size (multiply shadow tier size by)

> 地图数量 地图集平铺 地图集大小（乘以阴影层级大小）


1 1x1 1


2–4 2x2 2


5–16 4x4 4


*Setting the Shadow Atlas size based on the number of Additional Lights shadow maps and the tier size chosen per map*
*根据每张阴影图选择的等级大小以及附加光源阴影图的数量来设置阴影图集的大小*


![](images/page046_img01_1020x936.png)


*Shadow Atlas for Additional Lights*
*附加光源的阴影图集*


The image above shows the six maps used by the Point light where the resolution is set to medium and the tier value to 256px.  The Spot light has a resolution set to high, with a tier value of 512px.

> 上图显示了点光源使用的六张地图，其中分辨率设置为中等，层级值为256像素。聚光灯的分辨率设置为高，层级值为512像素。


![](images/page046_img02_1428x867.jpeg)


*This is a low-polygon version of the haunted room, lit with a Main Directional light, a Point light over the desk, and a Spot
light over the mirror.  All lights are real-time and casting shadows.*

> *这是一个鬼屋房间的低多边形版本，使用主方向光照明，桌子上方有一个点光源，镜子上方有一个聚光灯。所有灯光都是实时的并投射阴影。*


## Light Modes
## 光模式


Environments have predominantly static geometry, so that if a light is static, you don’t need to calculate the lighting and shadows for it repeatedly.  You can calculate this once at design time, and then use that data when rendering the geometry.  This is called lightmapping or baking.

> 环境主要具有静态几何形状，因此如果光源是静态的，就不需要反复计算其光照和阴影。你可以在设计时计算一次，然后在渲染几何体时使用这些数据。这称为光照贴图或烘焙。


The workflow for lightmapping is unchanged between the Built-in Render Pipeline and URP. Let’s go through the steps using an FPS Sample project by Unity.

> 光照贴图的工作流程在内置渲染管线和URP之间没有变化。让我们使用Unity的FPS示例项目来逐步讲解这些步骤。


Note: Low frequency refers to the fact that lightmaps are updated at a much lower rate than screen updates. Specular Lobes can only be computed by real-time lights. You can apply Global Illumination (GI) to dynamic objects by using Light Probes, but those also only capture low frequency diffuse light. The Built-in Render Pipeline supports Light Probe Proxy Volume (LPPV), which provides the same level of quality for Light Probes as lightmaps do for dynamic objects. However, in URP, LPPV is not supported due to it being a relatively slow system that doesn’t scale. Instead, URP plans to support Adaptive Probe Volumes, which could replace lightmaps and work for both static and dynamic objects.

> 注意：低频是指光照贴图的更新频率远低于屏幕更新频率。高光瓣只能由实时光源计算。你可以通过使用光探针将全局光照（GI）应用于动态对象，但光探针也只能捕捉低频漫反射光。内置渲染管线支持光探针代理体积（LPPV），它为光探针提供的品质与光照贴图对动态对象的效果相同。然而，在URP中，LPPV不被支持，因为它是一个相对较慢且不可扩展的系统。相反，URP计划支持自适应探针体积，这可以替代光照贴图，并适用于静态和动态对象。


The following screenshots are from the Unity project FPS Sample: The Inspection, which you can download here.  The scene demonstrates how to use real-time and baked lighting in URP.

> 以下截图来自 Unity 项目 FPS Sample: The Inspection，你可以在这里下载。该场景演示了如何在 URP 中使用实时和烘焙光照。


![](images/page047_img01_1438x806.jpeg)


*The scene from FPS Sample: The Inspection by Unity*
*来自 Unity 的 FPS 示例：《检查》的场景*


1. The scene from the FPS sample project contains largely static geometry.  To include the geometry in lightmapping, click the Static box to the right side of the Inspector.

> 1. FPS 示例项目中的场景主要包含静态几何体。要将几何体包括在光照贴图中，请点击检查器右侧的静态框。


![](images/page047_img02_1038x198.jpeg)


2. Choose the lightmapping settings via Window > Rendering > Lighting > Scene. Keep the Lightmap Resolution low while adjusting the settings. Once you have your desired settings, increase the value when generating the final lightmaps.  Choose Progressive GPU (Preview) to speed up the lightmap generation, if your GPU supports it.

> 2. 通过 窗口 > 渲染 > 光照 > 场景 选择光照贴图设置。在调整设置时保持光照贴图分辨率低。设置好所需的参数后，在生成最终光照贴图时增加该数值。如果你的 GPU 支持，可以选择渐进式 GPU（预览）来加快光照贴图的生成速度。


![](images/page048_img01_818x1370.png)


3. Filtering blurs the map to minimize noise.  This can result in gaps in a shadow where one object meets another.  Use A-Trous filtering to minimize this artifact.  See Progressive Lightmapping documentation for more details on the settings available for lightmapping.

> 3. 过滤会使地图模糊以减少噪点。这可能导致阴影在一个物体与另一个物体接触处出现间隙。使用 A-Trous 过滤可以将这种伪影降到最低。有关光照贴图可用设置的更多详细信息，请参见渐进光照贴图文档。


![](images/page049_img01_1428x812.jpeg)


*How filtering affects the shadow between objects*
*过滤如何影响物体之间的阴影*


4. Make sure all static geometry has no overlapping UV values, or is generating lighting UVs on import.

> 4. 确保所有静态几何体没有重叠的 UV 值，或者在导入时生成光照 UV。


![](images/page049_img02_870x341.png)


5. Set Light Mode to Baked or Mixed.  Select the light in the Hierarchy window and use the Inspector. Mixed Lights will illuminate dynamic objects as well as static ones.

> 5. 将光模式设置为烘焙或混合。在层级窗口中选择光源，并使用检查器。混合光将照亮动态对象以及静态对象。


![](images/page049_img03_870x328.jpeg)


6. When using Mixed Lights, set the Light Mode to Baked Indirect, Subtractive, or Shadowmask via Window > Rendering > Lighting > Scene.

> 6. 使用混合光时，通过窗口 > 渲染 > 灯光 > 场景，将光照模式设置为烘焙间接、减法或阴影遮罩。


a. Baked Indirect: Only the indirect light contribution will be baked into the lightmaps and Light Probes (the bounces of the lights only). Direct lighting and shadows will be real-time.  This is an expensive option and not ideal for mobile platforms.  However, it does mean that you get correct shadows and direct light for both static and dynamic geometry.

> a. 烘焙间接光：只有间接光的贡献会被烘焙到光照贴图和光照探针中（仅灯光的反弹）。直接光照和阴影将为实时。这是一个开销较大的选项，并不适合移动平台。然而，这确实意味着你可以为静态和动态几何体获得正确的阴影和直接光照。


b. Subtractive: Here, you bake the direct lighting from a Directional light set to Mixed into the static geometry, and subtract the lighting from shadows cast by dynamic geometry.  This results in the static geometry unable to cast a shadow on dynamic objects, unless Light Probes are used, which can cause unpleasant visual discontinuities. URP calculates an estimate of the contribution of the light from the Directional Light and subtracts that from the baked Global Illumination. The estimate is clamped by the Real-time Shadow Color setting in the Environment section of the Lighting window, so the color subtracted is never darker than this color.  Then choose the minimum color of your subtracted value and the original baked color.  This is the most suitable option for low-end hardware.

> b. 减法：在这里，您将设置为混合模式的方向光的直接光照烘焙到静态几何体中，并从动态几何体投射的阴影中减去光照。这导致静态几何体无法在动态对象上投射阴影，除非使用光照探针，这可能会造成不愉快的视觉不连续。URP 计算方向光对烘焙全局光照的贡献估算值，并将其从烘焙的全局光照中减去。估算值会受到灯光窗口环境部分中“实时阴影颜色”设置的限制，因此减去的颜色不会比该颜色更暗。然后选择减去值与原始烘焙颜色中的最小颜色。对于低端硬件来说，这是最适合的选项。


c. Shadowmask: Though similar to Baked Indirect Mode, Shadowmask combines both dynamic and baked shadows, rendering shadows at a distance. It does this by using an additional Shadowmask texture and storing additional information in the Light Probes. This provides the highest fidelity shadows, but is also the most expensive option in terms of memory use and performance. Visually, it’s identical to Baked Indirect for shots up close. The difference is apparent when looking in the far distance, making it well-suited for open-world scenes. Due to the processing cost, it’s recommended for mid- to high-end hardware only.

> c. 阴影遮罩（Shadowmask）：虽然类似于烘焙间接模式，但阴影遮罩结合了动态阴影和烘焙阴影，可在远处渲染阴影。它通过使用额外的阴影遮罩纹理并在光照探针中存储额外信息来实现。这提供了最高保真度的阴影，但在内存使用和性能方面也是最昂贵的选项。从视觉上看，对于近距离镜头，它与烘焙间接模式相同。区别在远距离观察时显现，使其非常适合开放世界场景。由于处理成本较高，建议仅用于中高端硬件。


![](images/page050_img01_872x270.jpeg)


7. Adjust the Lightmap Scale via Asset > Inspector > Mesh Renderer > Lightmapping > Scale In Lightmap, so that distant objects take up less space on the lightmap.  The following image shows the texel size of the background rock lightmap with a setting varying from 0. 05 to 0. 5.

> 7. 通过访问 Asset > Inspector > Mesh Renderer > Lightmapping > Scale In Lightmap 调整光照贴图缩放比例，以便远处的物体在光照贴图上占据更少的空间。下图显示了背景岩石光照贴图在设置从 0.05 到 0.5 变化时的像素大小。


![](images/page051_img01_1437x1192.jpeg)


8. Click Generate Lighting to bake.  The baking time depends on the number of static objects, lights set to Mixed or Baked mode, and the settings chosen for lightmapping, particularly the Max Lightmap Size and the Lightmap Resolution.

> 8. 点击生成光照进行烘焙。烘焙时间取决于静态物体的数量、设置为混合或烘焙模式的灯光，以及为光照贴图选择的设置，特别是最大光照贴图尺寸和光照贴图分辨率。


![](images/page051_img02_602x98.png)


*Highlighting an object using Light Layers*
*使用光层突出显示对象*


More resources:

> 更多资源：


- Lightmapping documentation
  > 光照贴图文档
- Lighting Settings Asset documentation
  > 灯光设置资产文档
- Lighting Explorer documentation
  > Lighting Explorer 文档
- 5 common lightmapping problems and tips to help you fix them
  > 5 个常见的光照贴图问题及其解决技巧


## Rendering Layers
## 渲染层


The Rendering Layers feature lets you configure certain lights to affect only specific GameObjects so you can emphasize and draw attention to them in a scene. In the image below, the syringe, a key collectable, appears in a shaded part of the scene. With a Rendering Layer, it becomes visible and helps ensure that the player doesn’t miss picking it up.

> 渲染层功能允许您配置某些光源仅影响特定的游戏对象，从而在场景中强调并吸引注意。在下图中，注射器作为一个关键的可收集物品，出现在场景的阴影部分。通过使用渲染层，它变得可见，并有助于确保玩家不会错过拾取它。


![](images/page052_img01_1433x601.jpeg)


*Highlighting an object using Rendering Layers*
*使用渲染层突出显示对象*


Here are the steps for setting up Rendering Layers.

> 以下是设置渲染层的步骤。


1. Select the URP Asset. In the Lighting section, click the vertical ellipsis icon (  ) and select Show Additional Properties.

> 1. 选择 URP 资源。在“Lighting”（照明）部分，点击垂直省略号图标（ ）并选择“显示附加属性”。


![](images/page052_img02_1124x158.jpeg)


2. A new setting, Use Rendering Layers, will appear under the Lighting section.

> 2. 在“照明”部分下将出现一个新的设置“使用渲染层”。


![](images/page052_img03_600x82.png)


3. Rename a Rendering Layer via Project Settings > Graphics > URP Global Settings.

> 3. 通过 项目设置 > 图形 > URP 全局设置 重命名渲染层。


![](images/page052_img04_1252x460.jpeg)


4. Now that Rendering Layers are enabled, the Light Inspector will include a Rendering Layer drop-down.  A light can contribute to more than one layer.

> 4. 现在启用了渲染层，光照检查器将包括一个渲染层下拉菜单。一个光源可以对多个层产生贡献。


![](images/page053_img01_874x511.jpeg)


5. With Rendering Layers enabled, you need to set up a custom shadow layer. The new light can cast shadows from the scene’s Main Light or from its own frustum.

> 5. 启用渲染层后，您需要设置一个自定义阴影层。新的光源可以从场景的主光或其自身的视锥体投射阴影。


![](images/page053_img02_872x608.jpeg)


6. Lastly, select the object this applies to in the Hierarchy window and then set the Rendering Layer Mask.

> 6. 最后，在层级窗口中选择此操作适用的对象，然后设置渲染层掩码。


![](images/page053_img03_870x140.jpeg)


This can also be dynamically set in code.

> 这也可以在代码中动态设置。


```hlsl
Renderer renderer = GetComponent<Renderer>();
int layerID = 1;
int mask = 1 << layerID;
renderer.renderingLayerMask = (uint)mask;
```


## Light Probes
## 光探针


As covered in an earlier section, you can combine baked and dynamic objects in the Light Mode section using Mixed Lighting Mode. It’s recommended to also add Light Probes to your scene when using this mode. Light Probes save the light data at a particular position within an environment when you bake the lighting by clicking Generate Lighting via Window > Rendering > Lighting panel.  This ensures that the illumination of a dynamic object moving through an environment reflects the lighting levels used by the baked objects. In a dark area it will be dark, and in a lighter area it will be brighter.  Below, you can see the robot character inside and outside of the hangar in the FPS Sample: The Inspection.

> 如前面部分所述，您可以在光照模式部分使用混合光照模式将烘焙对象和动态对象结合起来。建议在使用此模式时 also 在场景中添加光照探针。光照探针在烘焙光照时（通过窗口 > 渲染 > 光照面板点击生成光照）会保存环境中某个位置的光照数据。这确保了动态对象在环境中移动时，其照明会反映烘焙对象使用的光照水平。在黑暗区域会比较暗，而在光亮区域会更明亮。下面，您可以在 FPS 示例：“检查”中看到机器人角色在机库内外的情况。


*The robot inside and outside of the cave, with lighting level affected by Light Probes*
*洞穴内外的机器人，其光照水平受光照探针影响*


![](images/page054_img01_1643x1194.jpeg)


![](images/page054_img02_161x227.jpeg)


To create Light Probes, right-click in the Hierarchy window and choose Light > Light Probe Group.

> 要创建光探针，在层级窗口中右键点击并选择 光照 > 光探针组。


![](images/page055_img01_796x320.jpeg)


*Creating a new GameObject for the Light Probe Group*
*为光探针组创建一个新的游戏对象*


Initially, there will be a cube of Light Probes, eight in total. To view and edit the positioning of the Light Probes and add additional ones, select the Light Probe Group in the Hierarchy window, and in the Inspector click Light Probe Group > Edit Light Probes.

> 最初，将有一个由光照探针组成的立方体，总共八个。要查看和编辑光照探针的位置并添加更多探针，请在层级窗口中选择光照探针组，然后在检查器中点击光照探针组 > 编辑光照探针。


![](images/page055_img02_796x320.jpeg)


*Add or remove Light Probes and modify their position from the Inspector.*
*在检查器中添加或移除光照探针，并修改它们的位置。*


The Scene view will now be in an editing mode where only Light Probes can be selected.  Use the Move tool to move them around.

> 场景视图现在将处于编辑模式，在该模式下只能选择光探针。使用移动工具将它们移动。


![](images/page055_img03_1428x876.jpeg)


*Moving a Light Probe*
*移动光探针*


Light Probes should be positioned, first, in an area where a dynamic object might move to, and second, where there is a significant change in lighting level. When calculating the lighting level for an object, the engine finds a pyramid of the nearest Light Probes and uses those to determine an interpolated value for the illumination level.

> 光探针应首先放置在动态对象可能移动到的区域，其次放置在光照水平变化显著的地方。在计算对象的光照水平时，引擎会找到最近光探针组成的金字塔，并使用这些光探针来确定光照水平的插值值。


![](images/page056_img01_1428x976.jpeg)


*The nearest Light Probes for the selected crate*
*所选箱子最近的光探针*


Positioning Light Probes can be time-consuming, but a code-based approach such as this one can speed up your editing, especially for a large scene.

> 放置光探针可能很耗时，但像这种基于代码的方法可以加快你的编辑速度，尤其是对于大型场景。


Further details on how a Mesh Renderer works with Light Probes and how to adjust the configuration can be found in this documentation

> 有关网格渲染器如何与光照探针协同工作以及如何调整配置的更多详细信息，请参阅此文档


## Reflection Probes
## 反射探针


A ray-tracing tool, such as Maya or Blender, can take the time to accurately calculate the values for each frame pixel of a reflective surface.  This process takes far too long for a real-time renderer, which is why shortcuts are often used.

> 像 Maya 或 Blender 这样的光线追踪工具，可以花时间准确计算反射表面每一帧像素的数值。这个过程对于实时渲染器来说耗时太长，这就是为什么经常使用简化方法的原因。


Reflections in a real-time renderer use environment maps (pre-rendered cubemaps).  Unity supplies a default map using the SkyManager.  Having a single map as the source of reflections from all locations in a scene can lead to unconvincing reflections.  Take the example of the robot shown in this section. If the metal parts of this character always reflect the sky, then it will look very strange when inside the hangar where the sky is not visible.  This is where Reflection Probes are helpful.

> 实时渲染器中的反射使用环境贴图（预渲染立方体贴图）。Unity 使用 SkyManager 提供默认贴图。场景中所有位置都使用同一个贴图作为反射源可能会导致不真实的反射效果。以本节中显示的机器人为例。如果这个角色的金属部分总是反射天空，那么当它在看不到天空的机库内时就会显得非常奇怪。这时，反射探针就非常有用。


A Reflection Probe is simply a pre-rendered cubemap placed at a key position in the scene.  You can use several Reflection Probes in a single scene.  As a dynamic object

> 反射探针只是放置在场景关键位置的预渲染立方体贴图。你可以在单个场景中使用多个反射探针。作为一个动态对象


moves through the scene, it can select the nearest Reflection Probe and use that as the basis of its reflections.  You can also set up the scene to blend between probes.

> 当它在场景中移动时，它可以选择最近的反射探针并将其作为反射的基础。你也可以设置场景在探针之间进行混合。


To create a Reflection Probe, right-click the Hierarchy window and select Light > Reflection Probe.

> 要创建反射探针，请右键点击层级窗口并选择 光照 > 反射探针。


![](images/page057_img01_796x316.jpeg)


*Creating a Reflection Probe*
*创建反射探针*


Then position the probe and adjust its settings.  Once the probe is placed correctly and the settings are adjusted, click Bake to generate a cubemap.

> 然后定位探针并调整其设置。一旦探针放置正确并调整好设置，点击烘焙以生成立方体贴图。


![](images/page057_img02_876x469.png)


*Reflection Probe settings*
*反射探针设置*


The following image shows the two Reflection Probes used in FPS Sample: The Inspection, one inside the hangar and one outside.

> 下图显示了 FPS 示例：检查中使用的两个反射探针，一个在机库内，一个在外面。


![](images/page058_img01_1428x492.jpeg)


*Each Reflection Probe captures an image of its surroundings in a cubemap texture.*
*每个反射探针都会在立方体贴图纹理中捕捉其周围环境的图像。*


## Reflection Probe blending
## 反射探针混合


Blending is a great feature of Reflection Probes.  You can enable blending via the Renderer Asset Settings panel.  Blending is always on when the Forward+ path is chosen, regardless of the Renderer Asset setting.

> 混合是反射探针的一个很棒的功能。您可以通过渲染器资产设置面板启用混合。使用 Forward+ 路径时，无论渲染器资产的设置如何，混合总是开启的。


Blending gradually fades out one probe’s cubemap, while fading in the other as the reflective object passes from one zone to the other.  This gradual transition avoids the situation where a distinctive object suddenly “pops” into the reflection as an object crosses the zone boundary.

> 混合会逐渐淡出一个探针的立方体贴图，同时在反射物体从一个区域进入另一个区域时淡入另一个探针的立方体贴图。这种逐渐过渡避免了当物体越过区域边界时明显的物体突然“弹出”在反射中的情况。


## Box Projection
## 盒状投影


Normally, the reflection cubemap is assumed to be at an infinite distance from any given object. Different angles of the cubemap will be visible as the object turns, but it’s not possible for the object to move closer or further away from the reflected surroundings.  While this works well for outdoor scenes, its limitations show in an indoor scene.  The interior walls of a room are clearly not an infinite distance away, and the reflection of a wall should get larger as the object nears it.

> 通常，反射立方体贴图被假设为处于任意给定物体的无限远处。随着物体旋转，立方体贴图的不同角度将被看到，但物体无法靠近或远离反射的周围环境。虽然这在户外场景中效果很好，但在室内场景中其局限性显现出来。房间的内墙显然不是无限远的，当物体靠近时，墙的反射应该会变大。


The Box Projection option enables you to create a reflection cubemap at a finite distance from the probe, allowing objects to show reflections of different sizes according to their distance from the cubemap’s walls.  The size of the surrounding cubemap is determined by the probe’s zone of effect, depending on its Box Size property.  For example, with a probe that reflects the interior of a room, you should set the size to match the dimensions of the room.

> 盒状投影选项使您能够在探针的有限距离处创建反射立方体贴图，从而允许物体根据它们与立方体贴图墙面的距离显示不同大小的反射。周围立方体贴图的大小由探针的作用区域决定，这取决于其盒子大小属性。例如，对于反射房间内部的探针，您应将大小设置为与房间的尺寸相匹配。


## Lens Flare
## 镜头光斑


The workflow for creating a Lens Flare has been updated for URP.  The first step in configuring it is to create a Lens Flare (SRP) Data asset. Right-click in the Project window, in a suitable Assets folder, and select Create > Lens Flare (SRP).

> 用于创建镜头光晕的工作流程已针对 URP 进行了更新。配置它的第一步是创建一个镜头光晕（SRP）数据资产。在项目窗口中的合适的资产文件夹中右键单击，然后选择 创建 > 镜头光晕（SRP）。


![](images/page059_img01_1042x312.jpeg)


*Creating a Lens Flare (SRP) Data asset*
*创建镜头光晕（SRP）数据资产*


Use this asset to configure the shape of your flare by setting Type as Circle, Polygon, or Image assets and adjusting their Tint and Intensity.

> 使用此资源来配置光晕的形状，通过将类型设置为圆形、多边形或图像资源，并调整它们的色调和强度。


![](images/page059_img02_836x852.jpeg)


*Adding and configuring Lens Flare elements*
*添加和配置镜头光晕元素*


To render a Lens Flare, choose the light source that will cause the flare and then select Add Component > Rendering > Lens Flare (SRP).

> 要渲染镜头光晕，选择会引起光晕的光源，然后选择 添加组件 > 渲染 > 镜头光晕（SRP）。


![](images/page060_img01_514x442.jpeg)


*Setting up rendering for a Lens Flare*
*为镜头光晕设置渲染*


In the Settings panel for this component (see following image), assign the Lens Flare Data asset you created to the Lens Flare Data property.

> 在此组件的设置面板中（见下图），将您创建的透镜光晕数据资产分配给透镜光晕数据属性。


![](images/page060_img02_872x578.png)


*Settings for the Lens Flare (SRP) componente*
*镜头光晕 (SRP) 组件的设置*


The system is very flexible.

> 该系统非常灵活。


![](images/page061_img01_1428x763.jpeg)


*An example of a Lens Flare*
*一个镜头光晕的例子*


## Light Halos
## 光晕


The Draw Halo option is not available for lights in URP, but it’s easily mimicked with a billboard.  Another option is to set the alpha transparency of a sphere. The first image below shows the Shader Graph for such a shader, and the second image depicts the result.  For more information on using Shader Graph to create this shader, see the Additional tools chapter.

> 在 URP 中，灯光的“绘制光晕”选项不可用，但可以通过广告牌轻松模拟。另一种方法是设置球体的 alpha 透明度。下面的第一张图片显示了此类着色器的 Shader Graph，第二张图片显示了结果。有关使用 Shader Graph 创建此着色器的更多信息，请参阅“附加工具”章节。


![](images/page061_img02_1428x651.jpeg)


*Fresnel transparency using Shader Graph*
*使用 Shader Graph 的菲涅尔透明*


![](images/page061_img03_1431x635.jpeg)


*Light Halo using a sphere with a material using the Shader Graph shader from above*
*使用一个球体上的材质来创建光晕，该材质使用上面的 Shader Graph 着色器*


## Screen Space Ambient Occlusion
## 屏幕空间环境遮蔽


Since ambient light does not consider geometry by default, high levels of ambient light can lead to unconvincing renders. In the real world, a narrow gap between two objects is likely to be darker than a much wider gap.  Ambient Occlusion can help deal with this issue in your Unity project.  To use it with URP, select the Renderer that the URP Asset is using.  Go to Add Renderer Feature and choose Screen Space Ambient Occlusion (SSAO).

> 由于环境光默认不考虑几何形状，高强度的环境光可能导致不真实的渲染效果。在现实世界中，两个物体之间的狭窄缝隙通常比更宽的缝隙更暗。环境遮蔽可以帮助在您的 Unity 项目中解决这个问题。要在 URP 中使用它，请选择 URP 资源正在使用的渲染器。转到“添加渲染器功能”，然后选择“屏幕空间环境遮蔽（SSAO）”。


![](images/page062_img01_874x468.jpeg)


*Add Renderer Feature*
*添加渲染器功能*


Either use the default SSAO settings or adjust as needed:

> 要么使用默认的 SSAO 设置，要么根据需要进行调整：


![](images/page062_img02_878x432.png)


*The SSAO settings*
*SSAO 设置*


- Method: This property defines the type of noise the SSAO effect uses.
  > 方法：此属性定义 SSAO 效果使用的噪声类型。
- Intensity: This property defines the intensity of the darkening effect.
  > 强度：此属性定义了加深效果的强度。
- Radius: When Unity calculates the Ambient Occlusion value, the SSAO
  > 半径：当 Unity 计算环境遮挡值时，SSAO

effect takes samples of the normal texture within this radius from the
current pixel.  A lower Radius value improves performance because the
SSAO Renderer Feature samples pixels closer to the source pixel.

> 该效果在当前像素的此半径范围内采样法线纹理。较低的半径值可以提高性能，因为SSAO渲染器功能会采样靠近源像素的像素。

- Falloff Distance: SSAO does not apply to objects farther than this distance
  > 衰减距离：SSAO 不适用于距离超过此距离的物体

from the Camera.  A lower value increases performance in scenes that
contain many distant objects.

> 来自相机。在包含许多远处物体的场景中，较低的值会提高性能。

- Direct Lighting Strength: This property defines how visible the effect is in
  > 直接光照强度：此属性定义了效果在...中的可见程度

areas exposed to direct lighting.

> 暴露在直射光下的区域。


![](images/page063_img01_1428x268.jpeg)


*A scene with only an Ambient Occlusion texture demonstrating a varying falloff distance*
*一个仅显示环境遮蔽贴图，展示不同衰减距离的场景*


SSAO adds shading to narrow gaps. Let’s look at the following three images.

> SSAO 为狭窄缝隙添加阴影。让我们看看下面的三张图片。


The top image has no SSAO.  The middle image shows the calculated SSAO, while the bottom image shows the result of SSAO.  Notice that the grinder and scales have a stronger edge where they meet the desk.

> 顶部图片没有 SSAO。中间图片显示了计算出的 SSAO，而底部图片显示了 SSAO 的结果。注意研磨机和称在与桌子接触的边缘更明显。


![](images/page064_img01_1428x2441.jpeg)


*The haunted room screenshot, with no SSAO at the top, with SSAO applied in the middle, and rendered with SSAO at the bottom*
*闹鬼房间的截图，顶部没有应用SSAO，中间应用了SSAO，底部使用SSAO渲染*


SSAO is a post-processing technique the details of which are covered later in this guide.

> SSAO 是一种后期处理技术，其细节将在本指南后面介绍。


![](images/page065_img01_941x517.jpeg)


# Decals
# 贴花


Decal Projectors are a great way of adding detail to a mesh. Use them for elements such as bullet holes, footsteps, signage, cracks, and more.  Because they use a projection framework, they conform to an uneven or curved surface. To use a Decal Projector with URP, you need to locate your Renderer Data asset and add the Decal Renderer Feature.

> 贴花投影器是为网格添加细节的好方法。可用于子弹孔、脚印、标志、裂缝等元素。由于它们使用投影框架，因此可以适应不平或弯曲的表面。要在 URP 中使用贴花投影器，您需要找到您的渲染器数据资产并添加贴花渲染器功能。


![](images/page065_img02_902x756.jpeg)


*Adding the Decal Renderer Feature*
*添加贴花渲染器功能*


![](images/page066_img01_812x426.jpeg)


For most purposes, you can accept the default settings

> 在大多数情况下，你可以接受默认设置


Now your scene is ready for Decals. Create a Decal by right-clicking in the Hierarchy view and selecting Rendering > URP Decal Projector.  By default, the projector uses the material Decal, which will project a white square onto a surface.  Use the usual tools to position and orientate the projector.  Adjust the Width, Height, and Projection Depth in the Inspector.

> 现在你的场景已经准备好使用贴花了。通过在层次视图中右键单击并选择 渲染 > URP 贴花投影器 来创建贴花。默认情况下，投影器使用材料 Decal，这将在表面投影一个白色方块。使用常用工具来定位和调整投影器的方向。在检查器中调整宽度、高度和投影深度。


To customize the Decal, create a material using the Shader Graph > Decal shader. This shader has three inputs: Base Map, Normal Map, and Normal Blend. Once the material is prepared, assign it to the Decal Projector.

> 要自定义贴花，请使用 Shader Graph > Decal 着色器创建材质。该着色器有三个输入：基础贴图（Base Map）、法线贴图（Normal Map）和法线混合（Normal Blend）。材质准备好后，将其分配给贴花投影器（Decal Projector）。


![](images/page066_img02_638x508.jpeg)


*Decal Projector settings*
*贴花投影仪设置*


The Inspector for a Decal Projector includes three Editing Mode buttons: Scale, Crop, and Pivot/UV, which you read about here

> 贴花投影仪的检查器包括三个编辑模式按钮：缩放、裁剪和枢轴/UV，您可以在此处了解相关内容


By default, the projector will affect any surface within its frustum. The Decal Renderer Feature includes the setting Use Rendering Layers.  Enable this to facilitate targeting specific meshes.

> 默认情况下，投影仪会影响其视锥体内的任何表面。贴花渲染器功能包含“使用渲染层”设置。启用此功能可以方便地针对特定网格进行操作。


![](images/page067_img01_812x188.jpeg)


*Decal Renderer Feature settings*
*贴花渲染器功能设置*


Refer back to the Rendering Layers section to learn about setting up and using this rendering option. Here are the steps to set up a Decal:

> 请参考“渲染层”部分，了解如何设置和使用此渲染选项。以下是设置贴花的步骤：


1. Use Edit > Project Settings … > Graphics > URP Global Settings to name a Rendering Layer.

> 1. 使用 编辑 > 项目设置 … > 图形 > URP 全局设置 来命名渲染层。


2. Select the mesh/meshes that you want to receive the projector. In the Inspector, find Mesh Renderer > Additional Settings > Rendering Layer Mask, and add the named Rendering Layer to the mask.

> 2. 选择你希望接收投影器的网格。在检查器中，找到网格渲染器 > 其他设置 > 渲染层掩码，并将命名的渲染层添加到掩码中。


![](images/page067_img02_670x684.jpeg)


*Adding Rendering Layer to the Mesh Renderer Rendering Layer Mask*
*将渲染层添加到网格渲染器渲染层掩码*


3. Select the URP Decal Projector and, in the Inspector, select the named Rendering Layer for the Rendering Layers property.

> 3. 选择 URP Decal Projector，在检查器中，为 Rendering Layers 属性选择指定的 Rendering Layer。


![](images/page068_img01_638x320.jpeg)


The image below shows the scene with and without a Decal, and with a wall projection limited by using Rendering Layers.

> 下图显示了有贴花和没有贴花的场景，以及通过使用渲染层限制的墙面投影。


![](images/page068_img02_2390x834.jpeg)


*From left to right: No decal in the image, the decal hitting all objects, and the decal applied to the wall only using Rendering Layers*
*从左到右：图像中没有贴花、贴花作用于所有物体，以及仅使用渲染层将贴花应用到墙上*


![](images/page069_img01_426x179.jpeg)


# Shaders
# 着色器


This section is for users who want to convert an existing custom shader to work with URP and/or want to write a custom shader in code without using Shader Graph. It provides the information required to port both basic and advanced shaders to URP from the Built-in Render Pipeline.  The tables included show helpful samples of available HLSL shader functions, macros, and so on. In each case, a link is provided to the relevant include containing many other useful functions.

> 本节适用于希望将现有自定义着色器转换为与 URP 配合使用的用户，或希望在不使用 Shader Graph 的情况下用代码编写自定义着色器的用户。它提供了将基本和高级着色器从内置渲染管线移植到 URP 所需的信息。所包含的表格显示了可用的 HLSL 着色器函数、宏等的有用示例。在每种情况下，都提供了一个链接，指向包含许多其他有用函数的相关 include 文件。


For those who already have experience coding shaders, the includes provide you with a clear idea of what’s available in HLSL to write compact and efficient shaders.  After considering the information here, hopefully porting your shaders to URP won’t seem so daunting.

> 对于那些已经有着编写着色器经验的人来说，包含文件能让你清楚地了解在 HLSL 中可以使用什么来编写紧凑高效的着色器。在考虑了这里的信息之后，希望将你的着色器移植到 URP 不会显得那么令人望而生畏。


Another approach is to use Shader Graph to create versions of your custom shaders. An introduction to Shader Graph is provided in the Additional tools section.

> 另一种方法是使用 Shader Graph 创建自定义着色器的版本。关于 Shader Graph 的介绍在“附加工具”部分提供。


## Comparing URP and Built-in Render Pipeline shaders
## 比较 URP 和内置渲染管线着色器


URP shaders use the ShaderLab structure, as seen in the code snippet below.  As such, Property, SubShader, Tags, and Pass will all be familiar to shader coders.

> URP 着色器使用 ShaderLab 结构，如下面的代码片段所示。因此，Property、SubShader、Tags 和 Pass 对着色器编写者来说都很熟悉。


```hlsl
SubShader {
Tags {"RenderPipeline" = "UniversalPipeline" }
Pass {
HLSLPROGRAM
...
ENDHLSL
}
}
```


*The basic structure of a SubShader block*
*SubShader 块的基本结构*


The first thing to notice when comparing a URP shader with a Built-in Render Pipeline shader is the use of the key-value pair "RenderPipeline" = "UniversalPipeline" in the SubShader tag.

> 在比较 URP 着色器与内置渲染管线着色器时，首先要注意的是在 SubShader 标签中使用了键值对 "RenderPipeline" = "UniversalPipeline"。


A SubShader tag with the name RenderPipeline tells Unity which render pipelines to use this SubShader with.  The value of UniversalPipeline indicates that Unity should use this SubShader with URP.

> 带有名称 RenderPipeline 的 SubShader 标签告诉 Unity 应该将此 SubShader 用于哪些渲染管线。值为 UniversalPipeline 表示 Unity 应该使用此 SubShader 与 URP 一起使用。


Looking at the render Pass code, you’ll see the shader code contained between the HLSLPROGRAM / ENDHLSLmacros. This indicates the former CG (C for Graphics) shader programming language has been replaced by HLSL (High Level Shading Language) although the shader syntax and functionality are near-identical. Unity switched to HLSL a long time ago, so this shouldn’t come as a surprise, but now the CGPROGRAM / ENDCG macros are not recommended. Using these macros implies using UnityCG. cginc.  Mixing the SRP and Built-in Render Pipeline shader libraries in this way can cause several problems.

> 查看渲染通道代码，你会看到位于 HLSLPROGRAM / ENDHLSL 宏之间的着色器代码。这表明以前的 CG（C for Graphics）着色器编程语言已经被 HLSL（高级着色语言）取代，尽管着色器语法和功能几乎相同。Unity 很久以前就切换到了 HLSL，所以这不应该让人感到惊讶，但现在不推荐使用 CGPROGRAM / ENDCG 宏。使用这些宏意味着使用 UnityCG.cginc。以这种方式混合 SRP 和内置渲染管线的着色器库可能会导致一些问题。


For URP, the shader code inside those passes is written in HLSL. Although most of the ShaderLab hasn’t changed compared to the Built-in Render Pipeline, shaders written for the Built-in Render Pipeline are automatically disabled by URP. The reason for this is the change in the internal lighting process.  While the Built- in Render Pipeline performs separate shader passes for every light that reaches an object (multipass), the URP Forward Renderer evaluates all lighting in a light loop in a single pass.  This change leads to different data structures that store light data and new shading libraries with new conventions.

> 对于 URP，这些通道中的着色器代码是用 HLSL 编写的。尽管大多数 ShaderLab 与内置渲染管线相比没有变化，但为内置渲染管线编写的着色器会被 URP 自动禁用。其原因在于内部光照流程的变化。内置渲染管线会为每个影响对象的光源执行单独的着色器通道（多通道），而 URP 前向渲染器在单个通道中在光循环中评估所有光照。这一变化导致存储光照数据的数据结构不同，并引入了具有新约定的新着色库。


Unity will use the first SubShader block that is supported on the GPU. If the first SubShader block doesn’t have a “RenderPipeline” =  ”UniversalPipeline” tag, it won’t run in the URP. Instead, Unity will try to run the next SubShader, if any. If none of the SubShaders are supported, Unity will render the well-known magenta error shader.

> Unity 将使用 GPU 支持的第一个 SubShader 块。如果第一个 SubShader 块没有“RenderPipeline” = “UniversalPipeline”标签，它将不会在 URP 中运行。相反，Unity 将尝试运行下一个 SubShader（如果有的话）。如果没有任何 SubShader 被支持，Unity 将渲染众所周知的品红色错误 shader。


A SubShader can contain multiple Pass blocks, but each of them should be tagged with a specific LightMode.  As URP uses a single-pass Forward Renderer, only the first “UniversalForward” Pass supported by the GPU will be used to render objects in Forward rendering.

> 一个 SubShader 可以包含多个 Pass 块，但每个 Pass 都应该被标记为特定的 LightMode。由于 URP 使用单通道 Forward 渲染器，所以只有 GPU 支持的第一个“UniversalForward” Pass 会被用于 Forward 渲染中对象的渲染。


As covered earlier, using Window > Rendering > Render Pipeline Converter converts Built-in Render Pipeline shaders to URP shaders for all materials automatically.  But what about custom shaders?

> 如前所述，使用 Window > Rendering > Render Pipeline Converter 可以自动将所有材质的内置渲染管线着色器转换为 URP 着色器。但自定义着色器怎么办呢？


## Custom shaders
## 自定义着色器


Custom shaders require some work when upgrading to URP. Listed below are the actions needed to perform on legacy shaders as part of the upgrading process.

> 在升级到 URP 时，自定义着色器需要进行一些工作。下面列出了在升级过程中需要对旧版着色器执行的操作。


![](images/page070_img01_693x389.jpeg)


We made this step-by-step video tutorial on how to convert a custom unlit Built-in shader to URP, including a Unity project to follow.

> 我们制作了这个逐步视频教程，讲解如何将自定义的非光照内建着色器转换为URP，并附带一个用于跟随的Unity项目。


## Includes
## 包括


Replace . cginc includes files with the following HLSL equivalents:

> 将 .cginc 包含文件替换为以下 HLSL 等效文件：


| Built-in Render Pipeline | HLSL |
| --- | --- |
| UnityCG .cginc | Github link |
| AutoLight.cginc | Github link Github link |


Built-in Render Pipeline HLSL

> 内置渲染管线 HLSL


UnityCG. cginc Github link

> UnityCG.cginc GitHub 链接


AutoLight.cginc Github link

> AutoLight.cginc Github 链接


Github link

> Github 链接


## Other useful HLSL includes
## 其他有用的 HLSL 包括


Space transform-related functions are found in this include, which is added by default when you use Core. hlsl.

> 与空间变换相关的函数可以在这个包含文件中找到，当你使用 Core.hlsl 时，它会默认添加。


HLSL space transform functions

> HLSL 空间变换函数


| URP helper function | Description |
| --- | --- |
| float4x4 GetObjectToWorldMatrix() | Returns UNITY_MATRIX_M matrix that converts from Object to World Space This is the equivalent of Built-in Render Pipeline unity_ObjectToWorld . |
| float4x4 GetWorldToObjectMatrix() | Returns UNITY_MATRIX_I_M matrix that converts from World to Object Space This matrix is the inverse of UNITY_ MATRIX_M. It is the equivalent of Built-in Render Pipeline unity_WorldToObject . |
| float4x4 GetWorldToHClipMatrix() | Returns UNITY_MATRIX_VP matrix that converts from World to Clip Space |
| float4x4 GetViewToHClipMatrix() | Returns UNITY_MATRIX_P matrix that converts from View to Clip Space |
| float3 TransformObjectToWorld(float3 positionOS) | Given a position in Object Space, returns the position in World Space |
| float3 TransformObjectToWorldDir(float3 dirOS, bool doNormalize = true) | Given a direction in Object Space, returns the direction in World Space |
| float3 TransformWorldToObject(float3 positionWS) | Given a position in World Space, returns the position in Object Space |


URP helper function Description

> URP 帮助函数说明


float4x4 GetObjectToWorldMatrix() Returns UNITY_MATRIX_M matrix that converts from Object to World Space This is the equivalent of Built-in Render Pipeline unity_ObjectToWorld

> float4x4 GetObjectToWorldMatrix() 返回将对象空间转换为世界空间的 UNITY_MATRIX_M 矩阵。这等同于内置渲染管线的 unity_ObjectToWorld


float4x4 GetWorldToObjectMatrix() Returns UNITY_MATRIX_I_M matrix that converts from World to Object Space This matrix is the inverse of UNITY_ MATRIX_M. It is the equivalent of Built-in Render Pipeline unity_WorldToObject

> float4x4 GetWorldToObjectMatrix() 返回将世界空间转换为对象空间的 UNITY_MATRIX_I_M 矩阵。该矩阵是 UNITY_MATRIX_M 的逆矩阵。它相当于内置渲染管线中的 unity_WorldToObject。


float4x4 GetWorldToHClipMatrix() Returns UNITY_MATRIX_VP matrix that converts from World to Clip Space

> float4x4 GetWorldToHClipMatrix() 返回将世界坐标转换为裁剪空间的 UNITY_MATRIX_VP 矩阵


float4x4 GetViewToHClipMatrix() Returns UNITY_MATRIX_P matrix that converts from View to Clip Space

> float4x4 GetViewToHClipMatrix() 返回将视图空间转换为裁剪空间的 UNITY_MATRIX_P 矩阵


float3 TransformObjectToWorld(float3 positionOS) Given a position in Object Space, returns the position in World Space

> float3 TransformObjectToWorld(float3 positionOS) 给定对象空间中的位置，返回世界空间中的位置


Given a direction in Object Space, returns the direction in World Space

> 给定对象空间中的方向，返回世界空间中的方向


```hlsl
float3
TransformObjectToWorldDir(float3
dirOS, bool doNormalize = true)
```


float3 TransformWorldToObject(float3 positionWS) Given a position in World Space, returns the position in Object Space

> float3 TransformWorldToObject(float3 positionWS) 给定世界空间中的位置，返回对象空间中的位置


| float3 TransformWorldToView(float3 positionWS) | Given a position in World Space, returns the position in View Space |
| --- | --- |
| real3x3 CreateTangentToWorld(real3 normal, real3 tangent, real flipSign) | Create a Tangent to World matrix given a normal and a tangent |
| real3 TransformTangentToWorld(real3 normalTS, real3x3 tangentToWorld, bool doNormalize = false) | Given a normal in Tangent Space, returns a normal in World Space |
| real3 TransformWorldToTangent(real3 normalWS, real3x3 tangentToWorld, bool doNormalize = true) | Given a normal in World Space, returns a normal in Tangent Space |


float3 TransformWorldToView(float3 positionWS) Given a position in World Space, returns the position in View Space

> float3 TransformWorldToView(float3 positionWS) 给定世界空间中的位置，返回视图空间中的位置


Create a Tangent to World matrix given a normal and a tangent

> 给定法线和切线，创建一个切线到世界矩阵


```hlsl
real3x3 CreateTangentToWorld(real3
normal, real3 tangent, real
flipSign)
```


Given a normal in Tangent Space, returns a normal in World Space

> 给定切线空间中的法线，返回世界空间中的法线


```hlsl
real3 TransformTangentToWorld(real3
normalTS, real3x3 tangentToWorld,
bool doNormalize = false)
```


Given a normal in World Space, returns a normal in Tangent Space

> 给定世界空间中的法线，返回切线空间中的法线


```hlsl
real3 TransformWorldToTangent(real3
normalWS, real3x3 tangentToWorld,
bool doNormalize = true)
```


Notation for the space type at the end of the variable name:

> 变量名末尾的空格类型表示法：


- WS: World Space
  > WS：世界空间
- TS: Tangent Space
  > 切空间
- VS: View Space
  > 视图空间
- OS: Object Space
  > 操作系统：对象空间


Other shader functions, including fog and UV, can be found in this include, which is added by default when you use Core. hlsl.  The following table lists a few examples.

> 其他着色器函数，包括雾效和 UV，可以在此 include 文件中找到，当你使用 Core.hlsl 时，该文件会默认添加。下表列出了一些示例。


| URP helper function | Description |
| --- | --- |
| VertexPositionInputs GetVertexPositionInputs(float3 positionOS) | Given a position in Object Space, returns a struct containing position in World, View, and Clip Space This function should be used only in vertex shader . |
| VertexNormalInputs GetVertexNormalInputs(float3 normalOS) | Given a normal in Object Space, returns a struct with the World Space normal, tangent, and bitangent vectors These vectors can be used to construct a Tangent to World matrix using CreateTangentToWorld . Returns input . tangentWS, input . bitangentWS, input . normalWS . |
| float3 GetCameraPositionWS() | Returns the Camera position in World Space This is similar to the Built-in Render Pipeline’s _WorldSpaceCameraPos variable . |
| float3 GetViewForwardDir() | Returns the forward (central) direction of the current view in World Space |
| float3 GetWorldSpaceViewDir(float3 positionWS) | Computes the World Space view direction (pointing toward the viewer) |


URP helper function Description

> URP 帮助函数说明


Given a position in Object Space, returns a struct containing position in World, View, and Clip Space This function should be used only in vertex shader.

> 给定对象空间中的一个位置，返回一个包含世界空间、视图空间和裁剪空间位置的结构体。此函数应仅在顶点着色器中使用。


```hlsl
VertexPositionInputs
```


```hlsl
GetVertexPositionInputs(float3
```


```hlsl
positionOS)
```


Given a normal in Object Space, returns a struct with the World Space normal, tangent, and bitangent vectors These vectors can be used to construct a Tangent to World matrix using CreateTangentToWorld.  Returns input. tangentWS, input.  bitangentWS, input. normalWS.

> 给定对象空间中的法线，返回一个结构体，其中包含世界空间的法线、切线和副切线向量。这些向量可以使用 CreateTangentToWorld 构建切线到世界矩阵。返回输入的 tangentWS、输入的 bitangentWS、输入的 normalWS。


```hlsl
VertexNormalInputs
```


```hlsl
GetVertexNormalInputs(float3
```


```hlsl
normalOS)
```


float3 GetCameraPositionWS() Returns the Camera position in World Space This is similar to the Built-in Render Pipeline’s _WorldSpaceCameraPos variable.

> float3 GetCameraPositionWS() 返回世界空间中的相机位置，这类似于内置渲染管线的 _WorldSpaceCameraPos 变量。


float3 GetViewForwardDir() Returns the forward (central) direction of the current view in World Space

> float3 GetViewForwardDir() 返回当前视图在世界空间中的前向（中心）方向


positionWS) Computes the World Space view direction (pointing toward the viewer)

> positionWS) 计算世界空间视图方向（指向观察者）


```hlsl
float3 GetWorldSpaceViewDir(float3
```


Shader helper functions are fundamental for shader coding.  They not only save you time, but are highly optimized implementations of commonly used calculations.  This include contains many helper functions related to:

> 着色器辅助函数是着色器编码的基础。它们不仅能节省你的时间，而且是对常用计算的高度优化实现。这个包含文件包含了许多与以下内容相关的辅助函数：


- Platforms-specific functions
  > 平台特定功能
- Common math functions
  > 常用数学函数
- Texture utilities
  > 纹理工具
- Texture format sampling
  > 纹理格式采样
- Depth encoding/decoding
  > 深度编码/解码
- Space transformations
  > 空间变换
- Terrain/brush heightmap encoding/decoding and miscellaneous utilities
  > 地形/画笔高度图编码/解码及杂项工具


Some of them are listed in the table below.  The type real is set in the file; depending on various flags, it could be a half or a float.

> 其中一些列在下表中。类型 real 在文件中设置；根据不同的标志，它可以是 half 或 float。


| Helper function | Helper function |
| --- | --- |
| real DegToRad(real deg) | real RadToDeg(real rad) |
| bool IsPower2(uint x) | real FastACosPos(real inX) |
| real FastASin(real x) | real FastATan(real x) |
| uint FastLog2(uint x) | real3 Orthonormalize(real3 tangent, real3 normal) |
| real Pow4(real x) | float4x4 Inverse(float4x4 m) |
| float ComputeTextureLOD(float2 uv, float bias = 0.0) | float Linear01Depth(float depth, float4 zBufferParam) |


Helper function Helper function

> 辅助函数 辅助函数


```hlsl
real DegToRad(real deg)
real RadToDeg(real rad)
```


```hlsl
bool IsPower2(uint x)
real FastACosPos(real inX)
```


```hlsl
real FastASin(real x)
real FastATan(real x)
```


```hlsl
uint FastLog2(uint x)
real3 Orthonormalize(real3 tangent,
real3 normal)
```


```hlsl
real Pow4(real x)
float4x4 Inverse(float4x4 m)
```


```hlsl
float ComputeTextureLOD(float2
uv, float bias = 0.0)
float Linear01Depth(float depth,
float4 zBufferParam)
```


## Preprocessor macros
## 预处理器宏


Preprocessor macros are handy and regularly used.  When porting the Built-in Render Pipeline shaders to new URP shaders, you’ll need to replace the Built-in Render Pipeline macros with their URP equivalents.

> 预处理器宏非常方便且经常使用。在将内置渲染管线着色器移植到新的 URP 着色器时，你需要将内置渲染管线宏替换为它们的 URP 等效宏。


This table highlights a few examples.

> 这张表突出显示了一些例子。


| Built-in Render Pipeline | URP |
| --- | --- |
| UNITY_PROJ_COORD(a) | Replace with a.xy/a.w |
| UNITY_INITIALIZE_OUTPUT(type, name) | ZERO_INITIALIZE(type, name) |


Built-in Render Pipeline URP

> 内置渲染管线 URP


```hlsl
UNITY_PROJ_COORD(a)
Replace with a.xy/a.w
```


```hlsl
UNITY_INITIALIZE_OUTPUT(type,
name)
ZERO_INITIALIZE(type, name)
```


| Shadow mapping* |  |
| --- | --- |
| UNITY_DECLARE_SHADOWMAP(tex) | TEXTURE2D_SHADOW_PARAM(textureName, samplerName)** |
| UNITY_SAMPLE_SHADOW(tex, uv) | SAMPLE_TEXTURE2D_ SHADOW(textureName, samplerName, coord3) |
| UNITY_SAMPLE_SHADOW_PROJ(tex, uv) | SAMPLE_TEXTURE2D_ SHADOW(textureName, samplerName, coord4.xyz/coord4.w) |
| Texture/sampler declaration*** |  |
| UNITY_DECLARE_TEX2D(name) | TEXTURE2D(textureName); SAMPLER(samplerName); |
| UNITY_DECLARE_TEX2D_ NOSAMPLER(name) | TEXTURE2D(textureName); |
| UNITY_SAMPLE_TEX2D_SAMPLER( name,samplername,uv) | SAMPLE_TEXTURE2D(textureName, samplerName, coord2) |


Shadow mapping*

> 阴影映射*


```hlsl
UNITY_DECLARE_SHADOWMAP(tex)
TEXTURE2D_SHADOW_PARAM(textureName,
samplerName)**
```


```hlsl
UNITY_SAMPLE_SHADOW(tex, uv)
SAMPLE_TEXTURE2D_
SHADOW(textureName, samplerName,
coord3)
```


```hlsl
UNITY_SAMPLE_SHADOW_PROJ(tex,
uv)
SAMPLE_TEXTURE2D_
SHADOW(textureName, samplerName,
coord4.xyz/coord4.w)
```


Texture/sampler declaration***

> 纹理/采样器声明***


```hlsl
UNITY_DECLARE_TEX2D(name)
TEXTURE2D(textureName);
SAMPLER(samplerName);
```


```hlsl
UNITY_DECLARE_TEX2D_
NOSAMPLER(name)
TEXTURE2D(textureName);
```


```hlsl
UNITY_SAMPLE_TEX2D_SAMPLER(
name,samplername,uv)
SAMPLE_TEXTURE2D(textureName,
samplerName, coord2)
```


Notes for table:

> 表格说明：


* Shadow mapping macros need this shadow include.

> * 阴影映射宏需要这个阴影包含文件。


** The _PARAM are macros that can be used to declare functions with texture and sampler arguments.  Check out this document for more information.

> ** _PARAM 是可以用于声明带有纹理和采样器参数的函数的宏。请查看此文档以获取更多信息。


*** For Built-in Render Pipeline texture/sampler declaration, read this documentation.

> *** 有关内置渲染管线纹理/采样器声明，请阅读此文档。


## LightMode tags
## 浅色模式标签


The LightMode tag defines the role of Pass in the lighting pipeline. In the Built-in Render Pipeline, most shaders that need to interact with lighting are written as Surface Shaders with all the necessary details taken care of.  However, custom shaders in the Built-in Render Pipeline need to use the LightMode tag to specify how the Pass is considered in the lighting pipeline.

> LightMode 标签定义了 Pass 在光照管线中的作用。在内置渲染管线中，大多数需要与光照交互的着色器都是作为 Surface Shaders 编写的，并且所有必要的细节都已处理。然而，在内置渲染管线中的自定义着色器需要使用 LightMode 标签来指定 Pass 在光照管线中的处理方式。


The table below indicates the correspondence between the LightMode tags used in the Built-in Render Pipeline and the tags that URP expects.  Several legacy Built-in Render Pipeline tags are not supported in URP: PrepassBase, PrepassFinal, Vertex, VertexLMRGBM, and VertexLM.  At the same time, there are other tags in URP with no equivalent in the Built-in Render Pipeline.

> 下表显示了内置渲染管线中使用的 LightMode 标签与 URP 所期望的标签之间的对应关系。一些传统的内置渲染管线标签在 URP 中不受支持：PrepassBase、PrepassFinal、Vertex、VertexLMRGBM 和 VertexLM。同时，URP 中还有一些在内置渲染管线中没有对应的标签。


When writing a shader for URP, it’s a good idea to look at the provided shaders and the Passes they use.  The following code example shows some of the code from the Lit Shader. The complete shader is here

> 在为 URP 编写着色器时，查看提供的着色器及其使用的 Pass 是一个好主意。以下代码示例显示了 Lit Shader 的部分代码。完整的着色器在这里


| Built-in Render Pipeline (read more here) | Description | URP (read more here) |
| --- | --- | --- |
| Always | Always rendered; no lighting applied | - |
| ForwardBase | Used in Forward rendering; Ambient, main Directional light, vertex/SH lights, and lightmaps applied | UniversalForward |
| ForwardAdd | Used in Forward rendering; Additive per-pixel lights applied, one Pass per light | UniversalForward |
| Deferred | Used in Deferred Shading; renders G-buffer | UniversalGBuffer |
| ShadowCaster | Renders object depth into the shadow map or a depth texture | ShadowCaster |
| MotionVectors | Used to calculate per-object motion vectors | MotionVectors |
|  | URP uses this tag value in the Forward Rendering Path; the Pass renders object geometry and evaluates all light contributions . | UniversalForwardOnly |
| - | URP uses this tag value in the 2D Renderer; the Pass renders objects and evaluates 2D light contributions. | Universal2D |
| - | The Pass renders only depth information from the perspective of a Camera into a depth texture . | DepthOnly |
| - | This Pass is executed only when baking lightmaps in the Unity Editor; Unity strips this Pass from shaders when building a Player . | Meta |
| - | Use this tag value to draw an extra Pass when rendering objects; it is valid for both the Forward and Deferred Rendering Paths . URP uses this tag value as the default value when a Pass does not have a LightMode tag . | SRPDefaultUnlit |


Description URP (read more here)

> 描述 URP（在此处阅读更多）


Built-in Render Pipeline (read more here)

> 内置渲染管线（在这里了解更多）


Always Always rendered; no lighting applied -

> 始终始终渲染；未应用灯光 -


ForwardBase Used in Forward rendering; Ambient, main Directional light, vertex/SH lights, and lightmaps applied

> ForwardBase 用于前向渲染；应用环境光、主方向光、顶点/SH 光和光照贴图


```hlsl
UniversalForward
```


ForwardAdd Used in Forward rendering; Additive per-pixel lights applied, one Pass per light

> ForwardAdd 用于前向渲染；按像素逐光源叠加，每个光源一个通道


```hlsl
UniversalForward
```


Deferred Used in Deferred Shading; renders G-buffer UniversalGBuffer

> 延迟用于延迟渲染；渲染 G 缓冲区 UniversalGBuffer


ShadowCaster Renders object depth into the shadow map or a depth texture ShadowCaster

> ShadowCaster 将对象深度渲染到阴影贴图或深度纹理 ShadowCaster


MotionVectors Used to calculate per-object motion vectors MotionVectors

> MotionVectors 用于计算每个对象的运动向量 MotionVectors


URP uses this tag value in the Forward Rendering Path; the Pass renders object geometry and evaluates all light contributions.

> URP 在前向渲染路径中使用此标签值；该 Pass 渲染对象几何体并计算所有光照贡献。


```hlsl
UniversalForwardOnly
```


- URP uses this tag value in the 2D Renderer; the Pass renders objects and evaluates 2D light contributions.
  > URP 在 2D 渲染器中使用此标签值；Pass 渲染对象并评估 2D 光源贡献。


```hlsl
Universal2D
```


- The Pass renders only depth information from the perspective of a Camera into a depth texture.
  > 该通道仅从摄像机的视角将深度信息渲染到深度纹理中。


```hlsl
DepthOnly
```


- This Pass is executed only when baking lightmaps in the Unity Editor; Unity strips this Pass from shaders when building a Player.
  > 此通道仅在 Unity 编辑器中烘焙光照贴图时执行；Unity 在构建 Player 时会从着色器中移除此通道。


```hlsl
Meta
```


- Use this tag value to draw an extra Pass when rendering objects; it is valid for both the Forward and Deferred Rendering Paths. URP uses this tag value as the default value when a Pass does not have a LightMode tag.
  > 使用此标签值在渲染对象时绘制额外的通道；它对于前向渲染路径和延迟渲染路径都是有效的。当通道没有 LightMode 标签时，URP 使用此标签值作为默认值。


```hlsl
SRPDefaultUnlit
```


The UniversalForward and ShadowCaster Passes involve many pragmas and two include files.  Examining the code in the include files will help you create the custom version that suits your needs.

> UniversalForward 和 ShadowCaster 渲染通道涉及许多指令和两个包含文件。检查包含文件中的代码将帮助你创建适合你需求的自定义版本。


```hlsl
//  Forward pass. Shades all light in a single pass. GI + emission +
Fog
Pass
{
// Lightmode matches the ShaderPassName set in
// UniversalRenderPipeline.cs. SRPDefaultUnlit and passes with
// no LightMode tag are also rendered by Universal Render Pipeline
Name "ForwardLit"
Tags{"LightMode" = "UniversalForward"}
```


```hlsl
Blend[_SrcBlend][_DstBlend], [_SrcBlendAlpha][_DstBlendAlpha]
ZWrite[_ZWrite]
Cull[_Cull]
AlphaToMask[_AlphaToMask]
```


```hlsl
HLSLPROGRAM
#pragma exclude_renderers gles gles3 glcore
#pragma target 4.5
…
```


```hlsl
#pragma vertex LitPassVertex
#pragma fragment LitPassFragment
```


```hlsl
#include "Packages/com.unity.render-pipelines.universal/Shaders/Lit-
Input.hlsl"
#include "Packages/com.unity.render-pipelines.universal/Shaders/Lit-
ForwardPass.hlsl"
ENDHLSL
}
```


```hlsl
Pass
{
Name "ShadowCaster"
Tags{"LightMode" = "ShadowCaster"}
```


```hlsl
ZWrite On
ZTest LEqual
ColorMask 0
Cull[_Cull]
```


```hlsl
HLSLPROGRAM
#pragma exclude_renderers gles gles3 glcore
…
```


```hlsl
#pragma vertex ShadowPassVertex
#pragma fragment ShadowPassFragment
```


```hlsl
#include "Packages/com.unity.render-pipelines.universal/Shaders/Lit-
Input.hlsl"
#include "Packages/com.unity.render-pipelines.universal/Shaders/
ShadowCasterPass.hlsl"
ENDHLSL
}
```


Note: A great resource for users planning to write shaders for URP is this tutorial by Cyanilux.

> 注意：对于计划为 URP 编写着色器的用户来说，Cyanilux 的这篇教程是一个很好的资源。


![](images/page077_img01_1185x652.jpeg)


# Pipeline callbacks
# 管道回调


A great feature of SRPs is that you can add code at just about any stage of the rendering process using a C# script. Scripts can be injected at stages such as:

> SRP 的一个很棒的特点是，你可以使用 C# 脚本在渲染过程的几乎任何阶段添加代码。脚本可以注入到以下阶段中：


- Rendering shadows
  > 渲染阴影
- Rendering prepasses
  > 渲染预处理
- Rendering G-buffer
  > 渲染 G 缓冲
- Rendering Deferred lights
  > 延迟光照渲染
- Rendering opaques
  > 渲染不透明物
- Rendering Skybox
  > 渲染天空盒
- Rendering transparents
  > 渲染透明
- Rendering post-processing
  > 渲染后处理


You can inject scripts in the rendering process via the Add Renderer Feature option in the Inspector for the Universal Renderer Data Asset.  Remember, when using URP, there is a Universal Renderer Data object and a URP Asset. The URP Asset has a Renderer List with at least one Universal Renderer Data object assigned. It is the asset you assign in Project Settings > Graphics > Scriptable Render Pipeline Settings.

> 您可以通过在通用渲染器数据资产的检查器中使用“添加渲染器功能”选项，在渲染过程中注入脚本。请记住，在使用 URP 时，有一个通用渲染器数据对象和一个 URP 资产。URP 资产具有一个渲染器列表，其中至少分配了一个通用渲染器数据对象。它是您在“项目设置 > 图形 > 可脚本渲染管线设置”中分配的资产。


If you are experimenting with multiple setting assets for different scenes, then attaching the following script to your Main Camera can be useful.  Set the Pipeline Asset in the Inspector. Then it will switch the asset when the new scene is loaded.

> 如果你正在为不同的场景尝试多个设置资源，那么将以下脚本附加到你的主相机可能会很有用。在检查器中设置管线资源。然后当新场景加载时，它将切换资源。


```hlsl
using UnityEngine;
using UnityEngine.Rendering;
using UnityEngine.Rendering.Universal;
[ExecuteAlways]
public class AutoLoadPipelineAsset : MonoBehaviour
{
public UniversalRenderPipelineAsset pipelineAsset;
// Start is called before the first frame update
void OnEnable()
{
if (pipelineAsset)
{
GraphicsSettings.renderPipelineAsset = pipelineAsset;
}
}
}
```


*Script to switch Universal Render Pipeline Asset on scene load*
*在场景加载时切换通用渲染管线资源的脚本*


The next section covers two different types of Renderer Features, one for artists and the other for experienced programmers.

> 下一部分涵盖两种不同类型的渲染器功能，一种面向艺术家，另一种面向有经验的程序员。


## Render Objects
## 渲染对象


A common problem in games is losing sight of the player character as they disappear behind environment objects.  You could attempt to move the Camera so that the character is always in view, or adjust the environment to be as open as possible.  But such options are not always available.  A good trick is to show a silhouette of the character when an environment model appears between the character and the Camera, as shown in the image below.

> 游戏中一个常见的问题是当玩家角色消失在环境物体之后时会失去视线。你可以尝试移动摄像机，使角色始终在视野内，或者将环境调整得尽可能开阔。但这样的选项并不总是可行的。一个不错的技巧是在角色和摄像机之间出现环境模型时显示角色的轮廓，如下图所示。


![](images/page078_img01_1437x547.jpeg)


*Showing a silhouette when an environment model masks the character*
*当环境模型遮挡角色时显示轮廓*


Here’s how you can create this silhouette:

> 这里是你可以创建这个剪影的方法：


1. First, you need a material to use when the character is masked.  Create a material and set the shader to Universal Render Pipeline > Lit or Unlit (the previous image shows the Lit option). Set the Surface Inputs > Base Map color. In this example, the material is called Character.

> 1. 首先，你需要一个在角色被遮罩时使用的材质。创建一个材质，并将着色器设置为通用渲染管线 > Lit 或 Unlit（上一张图片显示的是 Lit 选项）。设置表面输入 > 基础贴图颜色。在这个例子中，材质被称为 Character。


2. To avoid rendering the character more times than necessary, let’s place it on a special layer.  Select the character, add a SeeBehind layer to the Layers list and select it for the character.

> 2. 为了避免不必要地多次渲染角色，让我们将其放在一个特殊的图层上。选择角色，在图层列表中添加一个 SeeBehind 图层，并为角色选择它。


![](images/page079_img01_822x520.png)


3. Select the Renderer Data object used by the URP Asset.  Go to the Opaque Layer Mask and exclude the SeeBehind layer.  The character will then disappear.

> 3. 选择 URP 资源使用的渲染器数据对象。进入不透明层掩码并排除 SeeBehind 层。然后角色将消失。


![](images/page079_img02_784x296.jpeg)


4. Click Add Renderer Feature and select Render Objects (Experimental).

> 4. 点击添加渲染器功能并选择渲染对象（实验性）。


![](images/page079_img03_824x262.jpeg)


5. Fill out the settings for this Render Object’s Pass.  Give it a name and choose when the render should be triggered. In this example, it’s called AfterRenderingOpaques.

> 5. 填写此渲染对象通道的设置。给它命名并选择渲染触发的时间。在此示例中，它被命名为 AfterRenderingOpaques。


Set the Layer Mask to the SeeBehind layer, which was the layer chosen for the character.  Expand the Overrides and set the Override Mode to Material.  Select the material created in step 1. You’ll want to use Depth when rendering, without having to update the depth buffer by writing to it.  Set the Depth Test to Greater so that this Pass only renders when the distance to the rendered pixel is further from the Camera than the distance currently stored in the depth buffer.

> 将图层蒙版设置为 SeeBehind 图层，这是为角色选择的图层。展开覆盖选项并将覆盖模式设置为材质。选择在步骤 1 中创建的材质。渲染时希望使用深度，而无需通过写入来更新深度缓冲区。将深度测试设置为 Greater，以便此通道仅在渲染像素到相机的距离大于当前存储在深度缓冲区中的距离时才渲染。


![](images/page080_img01_868x728.jpeg)


6. At this stage, you only see the silhouette of the character when it’s behind another object.  You don’t see the character at all when it’s in full view.  To fix this, add another Render Objects feature.  This time you don’t need to update the Overrides panel.  This Pass will draw the character when not masked by another object.

> 6. 在这个阶段，当角色在另一个物体后面时，你只能看到角色的轮廓。当角色完全可见时，你根本看不到它。要解决这个问题，添加另一个渲染对象功能。这一次你不需要更新覆盖面板。这个通道将在没有被其他物体遮挡时绘制角色。


![](images/page080_img02_870x366.png)


The silhouette trick is a good example of using the URP workflow to add effects that are difficult to achieve with the Built-in Render Pipeline workflow due to its reliance on coding.

> 轮廓技巧是一个很好的例子，说明如何使用 URP 工作流添加效果，而这些效果由于内置渲染管线工作流依赖编码而难以实现。


## Renderer Feature
## 渲染器功能


A Renderer Feature can be used at any stage in URP to affect the final render. Let’s go through a simple example of adding a post-processing effect. In a project using the Built-in Render Pipeline, you would have to add a Graphics. Blit using the OnRenderImage callback. This example uses the version of the function with a material to process each pixel in the image.

> 渲染器功能可以在 URP 的任何阶段使用，以影响最终渲染。让我们通过一个简单的示例来添加后期处理效果。在使用内置渲染管线的项目中，你需要使用 OnRenderImage 回调添加 Graphics.Blit。本示例使用带有材质的函数版本来处理图像中的每个像素。


1. Start by finding a suitable folder in the project Assets folder.  Right-click and choose Create > Rendering > URP Renderer Feature.  Give it the name TintFeature.

> 1. 首先在项目的 Assets 文件夹中找到一个合适的文件夹。右键点击并选择 Create > Rendering > URP Renderer Feature。将其命名为 TintFeature。


![](images/page081_img01_1437x1140.jpeg)


2. Double-click the default TintFeature file. It is a C# script containing boilerplate for a Renderer Feature.

> 2. 双击默认的 TintFeature 文件。它是一个包含渲染器功能模板的 C# 脚本。


![](images/page081_img02_1428x330.jpeg)


*Default code for a Renderer Feature*
*渲染器特性的默认代码*


3. Rename CustomRenderPass to TintPass and add these properties to the CustomRenderPass class.  The material will contain the shader you apply to the current state of the rendered image.

> 3. 将 CustomRenderPass 重命名为 TintPass，并向 CustomRenderPass 类添加这些属性。材质将包含您应用于当前渲染图像状态的着色器。


```hlsl
Material material;
RTHandle cameraColorTarget;
Color color;
```


4. Add a constructor to the TintPass to initialize the material, and set the position of this pass in the render pipeline.

> 4. 为 TintPass 添加一个构造函数以初始化材质，并在渲染管线中设置此 pass 的位置。


```hlsl
public TintPass(Material mat)
{
material = mat;
renderPassEvent = RenderPassEvent.BeforeRenderingPostProcessing;
}
```


5. Add a SetTarget method to initialize the cameraColorTarget and color properties of the TintPass class.

> 5. 添加一个 SetTarget 方法来初始化 TintPass 类的 cameraColorTarget 和 color 属性。


```hlsl
public void SetTarget(RTHandle colorHandle, Color col)
{
cameraColorTarget = colorHandle;
color = col;
}
```


6. Create a new shader, name it TintBlit, and copy the code below.  Notice the RenderPipeline tag.  ZWrite and Cull are both off.  Core. hlsl is imported from com. unity. render-pipelines. universal and Blit. hlsl from com. unity. render-pipelines. core. If you select the Opaque Texture in the URP Asset Inspector, then the pipeline creates a Render Texture, _CameraOpaqueTexture.

> 6. 创建一个新的着色器，命名为 TintBlit，并复制下面的代码。注意 RenderPipeline 标签。ZWrite 和 Cull 都关闭。Core.hlsl 从 com.unity.render-pipelines.universal 导入，Blit.hlsl 从 com.unity.render-pipelines.core 导入。如果在 URP 资产检查器中选择不透明纹理，则管线会创建一个渲染纹理 _CameraOpaqueTexture。


![](images/page082_img01_826x470.jpeg)


*Selecting Opaque Texture for the URP Asset*
*为 URP 资源选择不透明纹理*


The shader samples this and modulates it using the _Color value.

> 着色器对其进行采样，并使用 _Color 值进行调制。


```hlsl
Shader "Custom/TintBlit"
{
SubShader
{
Tags { "RenderType"="Opaque" "RenderPipeline" = "UniversalPipe-
line"}
LOD 100
ZWrite Off Cull Off
Pass
{
Name "TintBlitPass"
```


```hlsl
HLSLPROGRAM
#include "Packages/com.unity.render-pipelines.universal/Shad-
erLibrary/Core.hlsl"
// The Blit.hlsl file provides the vertex shader (Vert),
// input structure (Attributes) and output structure (Vary-
ings)
#include "Packages/com.unity.render-pipelines.core/Runtime/
Utilities/Blit.hlsl"
```


```hlsl
#pragma vertex Vert
#pragma fragment frag
```


```hlsl
TEXTURE2D(_CameraOpaqueTexture);
SAMPLER(sampler_CameraOpaqueTexture);
```


```hlsl
float4 _Color;
```


```hlsl
half4 frag (Varyings input) : SV_Target
{
float4 color = SAMPLE_TEXTURE2D(_CameraOpaqueTexture,
sampler_CameraOpaqueTexture, input.texcoord);
return color * _Color;
}
ENDHLSL
}
}
}
```


7. Replace CustomRenderPass m_ScriptablePass with the following properties. You can set Shader and Color in the Inspector for the Renderer Data asset.

> 7. 使用以下属性替换 CustomRenderPass m_ScriptablePass。你可以在渲染器数据资产的检视面板中设置 Shader 和 Color。


```hlsl
public Shader shader;
public Color color;
```


```hlsl
Material material;
```


```hlsl
TintPass renderPass = null;
```


8.  	Add the following code to the TintFeature Create method.  This function is called when the TintFeature is created. It will be used to initialize a material from the supplied shader, a new instance of the TintPass class using the custom constructor, and the new Material just created from the TintBlit shader.

> 8. 在 TintFeature 的 Create 方法中添加以下代码。 当创建 TintFeature 时会调用此函数。 它将用于从提供的着色器初始化材质、使用自定义构造函数创建 TintPass 类的新实例，以及从 TintBlit 着色器刚创建的新材质。


```hlsl
material = CoreUtils.CreateEngineMaterial(shader);
renderPass = new TintPass(material);
```


9.  	A SetupRenderPasses override needs to be added to prepare the render pass.  You only want the tinting in the Game view so the code is wrapped in an if statement.  Calling ConfigureInput with the ScriptableRenderPassInput. Color argument ensures that the opaque texture is available to the Render Pass.  Finally, you ensure the renderPass has the necessary cameraColorTarget and color by calling the SetTarget method created earlier.

> 9.  需要添加一个 SetupRenderPasses 覆写来准备渲染通道。你只想在游戏视图中进行着色，因此代码被包裹在一个 if 语句中。使用 ScriptableRenderPassInput.Color 参数调用 ConfigureInput 可以确保不透明纹理可用于该渲染通道。最后，通过调用之前创建的 SetTarget 方法，你可以确保 renderPass 拥有必要的 cameraColorTarget 和 color。


```hlsl
public override void SetupRenderPasses(ScriptableRenderer renderer,
in RenderingData renderingData)
{
if (renderingData.cameraData.cameraType == CameraType.Game)
{
renderPass.ConfigureInput(ScriptableRenderPassInput.Color);
renderPass.SetTarget(renderer.cameraColorTargetHandle,
color);
}
}
```


10.   Now that you have created and initialized an instance of the TintPass, add it to the render queue.  Add the next code snippet in the AddRenderPasses method, and, once again, wrap the code inside an if statement, checking the current camera type is Game.

> 10. 现在你已经创建并初始化了 TintPass 的一个实例，将其添加到渲染队列中。在 AddRenderPasses 方法中添加下一个代码片段，并且再次将代码包装在 if 语句中，检查当前相机类型是否为 Game。


```hlsl
if (renderingData.cameraData.cameraType == CameraType.Game)
```


```hlsl
renderer.EnqueuePass(renderPass);
```


11.   Since a material is created, it should be destroyed by adding a Dispose override.

> 11. 既然创建了一个材质，就应该通过添加 Dispose 重写来销毁它。


```hlsl
protected override void Dispose(bool disposing)
{
CoreUtils.Destroy(material);
}
```


12.  Back to the TintPass.  You need to configure the cameraColorTarget.  Add the next code snippet to OnCameraSetup:

> 12. 回到 TintPass。你需要配置 cameraColorTarget。将下面的代码片段添加到 OnCameraSetup 中：


```hlsl
ConfigureTarget(cameraColorTarget);
```


13.   Now that everything is initialized, you can do the actual work of copying the current Render Texture using a material to process the result.  Add the code below to the Execute method.

> 13. 现在所有内容都已初始化，你可以使用材质处理结果来执行复制当前渲染纹理的实际工作。将以下代码添加到 Execute 方法中。


```hlsl
var cameraData = renderingData.cameraData;
if (cameraData.camera.cameraType != CameraType.Game)
return;
```


```hlsl
if (material == null)
return;
```


```hlsl
CommandBuffer cmd = CommandBufferPool.Get();
material.SetColor("_Color", color);
Blit(cmd, cameraColorTarget, cameraColorTarget, material, 0);
context.ExecuteCommandBuffer(cmd);
cmd.Clear();
```


```hlsl
CommandBufferPool.Release(cmd);
```


14.   To see the effect in action, select the Renderer Data object and click Add Renderer Feature.  TintFeature will appear in the list.

> 14. 要查看效果的实际作用，选择 Renderer Data 对象并点击添加 Renderer 功能。TintFeature 将出现在列表中。


15.   Here is the complete TintFeature code, with the final result shown below.

> 15. 下面是完整的 TintFeature 代码，最终结果如下所示。


```hlsl
using UnityEngine;
using UnityEngine.Rendering;
using UnityEngine.Rendering.Universal;
```


```hlsl
public class TintFeature : ScriptableRendererFeature
{
class TintPass : ScriptableRenderPass
{
Material material;
RTHandle cameraColorTarget;
Color color;
```


```hlsl
public TintPass(Material mat)
{
material = mat;
renderPassEvent = RenderPassEvent.
BeforeRenderingPostProcessing;
}
```


```hlsl
public void SetTarget(RTHandle colorHandle, Color col)
```


```hlsl
{
cameraColorTarget = colorHandle;
color = col;
}
```


```hlsl
public override void OnCameraSetup(CommandBuffer cmd, ref
RenderingData renderingData)
{
ConfigureTarget(cameraColorTarget);
}
```


```hlsl
public override void Execute(ScriptableRenderContext context, ref
RenderingData renderingData)
{
var cameraData = renderingData.cameraData;
if (cameraData.camera.cameraType != CameraType.Game)
return;
```


```hlsl
if (material == null)
return;
```


```hlsl
CommandBuffer cmd = CommandBufferPool.Get();
material.SetColor("_Color", color);
Blit(cmd, cameraColorTarget, cameraColorTarget, material, 0);
context.ExecuteCommandBuffer(cmd);
cmd.Clear();
```


```hlsl
CommandBufferPool.Release(cmd);
}
}
```


```hlsl
public Shader shader;
public Color color;
```


```hlsl
Material material;
```


```hlsl
TintPass renderPass = null;
```


```hlsl
public override void Create()
{
material = CoreUtils.CreateEngineMaterial(shader);
renderPass = new TintPass(material);
}
```


```hlsl
public override void SetupRenderPasses(ScriptableRenderer renderer,
in RenderingData renderingData)
{
if (renderingData.cameraData.cameraType == CameraType.Game)
{
// Calling ConfigureInput with the ScriptableRenderPassInput.
Color argument
// ensures that the opaque texture is available to the Render
Pass.
renderPass.ConfigureInput(ScriptableRenderPassInput.Color);
renderPass.SetTarget(renderer.cameraColorTargetHandle,
color);
}
}
```


```hlsl
public override void AddRenderPasses(ScriptableRenderer renderer,
```


```hlsl
ref RenderingData renderingData)
{
if (renderingData.cameraData.cameraType == CameraType.Game)
renderer.EnqueuePass(renderPass);
}
```


```hlsl
protected override void Dispose(bool disposing)
{
CoreUtils.Destroy(material);
}
}
```


```hlsl
;
```


![](images/page087_img01_1428x656.jpeg)


*Effect of TintFeature: Unprocessed to the left, tinted on the right*
*色彩效果的影响：左边为未处理，右边为着色*


If you want to allow a user to choose where in the render pipeline to use this you could add an additional property, as outlined below.

> 如果你想允许用户选择在渲染管线的哪个位置使用这个，你可以添加一个额外的属性，如下所示。


```hlsl
public RenderPassEvent renderEvent;
…
//Create method
renderPass = new TintPass(material, renderEvent);
…
//TintPass constructor
public TintPass(Material mat, RenderPassEvent renderEvent)
{
material = mat;
renderPassEvent = renderEvent;
}
```


Use the Renderer Data asset to assign the properties in the Inspector.

> 使用渲染器数据资源在检查器中分配属性。


![](images/page088_img01_822x232.jpeg)


![](images/page088_img02_697x393.jpeg)


In this video tutorial, we show you three practical exercises using Renderer Features – namely, how to create a custom post-processing effect, stencil effect, and characters occluded by their environment.

> 在本视频教程中，我们向您展示了三种使用渲染器功能的实用练习——即如何创建自定义后期处理效果、模板效果以及被环境遮挡的角色。


You can find more community-driven examples of Renderer Feature best practices, including this video tutorial on how to control a custom Renderer Feature by Ned Makes Games.

> 您可以找到更多由社区驱动的渲染器功能最佳实践示例，包括由 Ned Makes Games 制作的关于如何控制自定义渲染器功能的视频教程。


![](images/page089_img01_1327x729.jpeg)


# Post-processing
# 后处理


The Built-in Post-Processing Stack v2 package is not compatible with URP. URP does not require an additional package for post-processing effects. Instead, it uses a Volume framework. When you add Volumes to a scene, you can choose which post-processing effects apply to the Volume. A Volume can be Global or Local. If Global, the Volume affects the Camera everywhere in the scene. With the Mode set to Local, Volumes affect the Camera if it’s within the bounds of the Collider.

> 内置后处理堆栈 v2 软件包与 URP 不兼容。URP 不需要额外的软件包来实现后处理效果。相反，它使用 Volume 框架。当你向场景中添加 Volumes 时，可以选择哪些后处理效果应用于该 Volume。Volume 可以是全局的或局部的。如果是全局的，Volume 会在场景中的所有地方影响相机。当模式设置为局部时，Volume 仅在相机位于 Collider 边界内时才会影响相机。


![](images/page089_img02_1432x757.jpeg)


Applying post-processing effects: The top-left image has no effects applied, the top-right image has Bloom applied, the bottom-left has Vignette applied, and the bottom-right has Color Adjustment added.

> 应用后期处理效果：左上角的图片没有应用任何效果，右上角的图片应用了泛光效果，左下角的图片应用了暗角效果，右下角的图片添加了色彩调整。


## Using the URP post-processing framework
## 使用 URP 后期处理框架


1. The first step is to make sure your Main Camera has post-processing enabled. Select the Main Camera in the Hierarchy window, go to the Inspector, and expand the Rendering panel.  Check the Post Processing option.

> 1. 第一步是确保你的主相机已启用后期处理。在层级窗口中选择主相机，转到检查器，并展开渲染面板。勾选后期处理选项。


![](images/page090_img01_848x204.jpeg)


2. Right-click the Hierarchy window and select Create > Volume > Global Volume to create a Global Volume.

> 2. 在层级窗口中右键单击，然后选择 创建 > 体积 > 全局体积 来创建一个全局体积。


![](images/page090_img02_820x214.jpeg)


3. With the Global Volume selected in the Hierarchy window, find the Volume panel in the Inspector and create a new Profile by clicking on New.

> 3. 在层级窗口中选择全局体积(Global Volume)后，在检查器(Inspector)中找到体积(Volume)面板，并点击新建(New)来创建一个新的配置文件(Profile)。


![](images/page090_img03_874x226.jpeg)


4. Start adding post-processing effects.  See the table further down that lists available effects.  Click Add Override and select Post-processing. In this example, the Bloom effect is chosen.

> 4. 开始添加后期处理效果。请参见下方列出可用效果的表格。点击“添加覆盖”，然后选择“后期处理”。在本例中，选择了辉光（Bloom）效果。


![](images/page090_img04_872x258.jpeg)


![](images/page091_img01_524x300.jpeg)


*Selecting the Bloom effect*
*选择辉光效果*


5. Each effect has a dedicated Settings panel.  The image here shows the settings for Bloom.

> 5. 每个效果都有一个专用的设置面板。这里的图像显示的是光晕效果的设置。


![](images/page091_img02_866x556.png)


6. You can easily add multiple effects (such as Vignette in this example) and configure each one using their Settings panel.

> 6. 您可以轻松添加多个效果（例如本例中的晕影），并使用它们的设置面板配置每一个效果。


![](images/page092_img01_526x650.jpeg)


## Adding a Local Volume
## 添加本地卷


With the Volume framework, you can configure the scene so that as a Camera moves around it, different post-processing profiles are triggered.  This is achieved by adding a Local Volume. Let’s go through the steps for setting this up.

> 使用 Volume 框架，您可以配置场景，使得当摄像机在其中移动时，会触发不同的后期处理配置文件。这可以通过添加本地 Volume 来实现。让我们来逐步了解设置的步骤。


1. In the Hierarchy window, right-click and choose Create > Volume > Box Volume.  Alternatively, choose Sphere Volume if this shape is more suited to your purpose, or Convex Mesh Volume for a tighter control over the shape of the Collider that defines the Volume region.

> 1. 在层级窗口中，右键单击并选择 创建 > 体积 > 盒体积。或者，如果球形更适合你的用途，可以选择 球体积，或者选择 凸面网格体积，以便对定义体积区域的碰撞体形状进行更精确的控制。


![](images/page092_img02_824x183.jpeg)


2. From the Volume panel in the Inspector, create a new Profile to store this Volume data. The panel can also be used to set:

> 2. 在检查器中的音量面板中，创建一个新的配置文件来存储此音量数据。该面板还可以用来设置：


a. Blend Distance: This is the furthest distance from the Volume’s Collider that URP starts blending from, and the distance in Collider dimensions where this profile fades in.  At the edge of the Collider, the post- processing effects will fade out and the Blend Distance from the edge of the Collider will fully fade in.

> a. 混合距离：这是 URP 开始从体积的碰撞体进行混合的最远距离，以及该配置文件在碰撞体尺寸内渐显的距离。在碰撞体的边缘处，后处理效果将逐渐消失，而从碰撞体边缘的混合距离将完全渐显。


b. Weight: Weight defines the maximum strength of the post-processing effects. If Weight is set to 1, then the effect will reach full strength. A setting of 0 means there is no effect, while 0. 5 sets the strength of the effect at a maximum of 50%.

> b. 权重：权重定义了后期处理效果的最大强度。如果权重设置为1，则效果将达到最大强度。设置为0意味着没有效果，而0.5则将效果强度设置为最大50%。


c. Priority: Use this value to determine which Volume URP is used when multiple Volumes have an equal amount of influence on the scene. The higher the number, the higher the Priority. If you are merging Global and Local, then keep Global at the default 0 setting and set the Local Volume(s) to 1 or more.

> c. 优先级：使用此数值来确定在多个 Volume 对场景有同等影响时使用哪一个 Volume URP。数值越高，优先级越高。如果您正在合并全局（Global）和本地（Local），请保持全局（Global）为默认的 0 设置，并将本地 Volume 设置为 1 或更高。


![](images/page093_img01_1437x818.jpeg)


*Settings for a Local Volume*
*本地卷设置*


3. Position the Volume and control its dimensions using the Box Collider component, as shown in the image below.

> 3. 使用 Box Collider 组件定位体积并控制其尺寸，如下图所示。


![](images/page093_img02_868x267.jpeg)


*Positioning and sizing a Box Volume using the attached Box Collider component*
*使用附加的盒形碰撞器组件定位和调整盒体体积的大小*


Post-processing can weigh heavily on your processor, so carefully consider the effects on low-end hardware and mobile devices. If your project must use it, then test on the target hardware.  Some filters are less processor intensive than others.  This document outlines the mobile-friendly effects.

> 后期处理可能会对你的处理器产生很大负担，所以要仔细考虑对低端硬件和移动设备的影响。如果你的项目必须使用它，那么请在目标硬件上进行测试。有些滤镜对处理器的要求比其他滤镜低。本文档概述了适合移动设备的效果。


These are the available post-processing effects in URP.

> 这些是 URP 中可用的后期处理效果。


| Effect | Description |
| --- | --- |
| Bloom | Adds a glow around pixels above a defined brightness level . |
| Channel Mixer | Modifies the influence of each input color channel on the overall mix . |
| Chromatic Aberration | Creates fringes of color along boundaries that separate dark and light parts of the image . |
| Color Adjustments | Use this effect to tweak the overall tone, brightness, and contrast of the final rendered image . |
| Color Curves | Grading curves are an advanced way to adjust specific ranges in hue, saturation, or luminosity . |
| Color Lookup | This maps the colors of each pixel to a new value using a Lookup Texture. |
| Depth of Field | This effect simulates the focus properties of a camera lens . |
| Film Grain | This simulates the random optical texture of photographic film . |
| Lens Distortion | Distorts the final rendered picture to simulate the shape of a real-world camera lens . |
| Lift Gamma Gain | Use the different trackballs to affect different ranges within the image . Adjust the slider under the trackball to offset the color lightness of that range . |
| Motion Blur | This simulates the blur that occurs in an image when a real-world camera films objects moving faster than the camera’s exposure time . |
| Panini Projection | This effect helps you render perspective views in scenes with a very large field of view . |
| Shadows Midtones Highlights | This effect separately controls the shadows, midtones, and highlights of the render . |
| Split Toning | Use this to add different color tones to the shadows and highlights in your scene . |
| Tonemapping | Tonemapping is the process of remapping the HDR values of an image to a new range of values. |
| Vignette | This effect comprises darkening toward the edges of an image compared to the center . |
| White Balance | Removes unrealistic color casts, so items that would appear white in real life render as white in your final image . |


Effect Description

> 效果描述


Bloom Adds a glow around pixels above a defined brightness level.

> Bloom 在超过定义亮度水平的像素周围添加光晕。


Channel Mixer Modifies the influence of each input color channel on the overall mix.

> 通道混合器修改每个输入颜色通道对整体混合的影响。


Chromatic Aberration

> 色差


Creates fringes of color along boundaries that separate dark and light parts of the image.

> 在分隔图像明暗部分的边界上产生彩色边缘。


Color Adjustments Use this effect to tweak the overall tone, brightness, and contrast of the final rendered image.

> 颜色调整 使用此效果可以微调最终渲染图像的整体色调、亮度和对比度。


Color Curves Grading curves are an advanced way to adjust specific ranges in hue, saturation, or luminosity.

> 颜色曲线 分级曲线是一种调整色相、饱和度或亮度中特定范围的高级方法。


Color Lookup This maps the colors of each pixel to a new value using a Lookup Texture.

> 颜色查找 这个将每个像素的颜色映射到使用查找纹理的新值。


Depth of Field This effect simulates the focus properties of a camera lens.

> 景深 该效果模拟相机镜头的对焦特性。


Film Grain This simulates the random optical texture of photographic film.

> 胶片颗粒 这模拟了摄影胶片的随机光学纹理。


Lens Distortion Distorts the final rendered picture to simulate the shape of a real-world camera lens.

> 镜头畸变会扭曲最终渲染的图片，以模拟现实世界相机镜头的形状。


Lift Gamma Gain Use the different trackballs to affect different ranges within the image.  Adjust the slider under the trackball to offset the color lightness of that range.

> 提升伽玛增益 使用不同的轨迹球来影响图像中的不同范围。 调整轨迹球下方的滑块以偏移该范围的颜色亮度。


Motion Blur This simulates the blur that occurs in an image when a real-world camera films objects moving faster than the camera’s exposure time.

> 运动模糊 这模拟了当现实世界的相机拍摄的物体移动速度超过相机曝光时间时在图像中产生的模糊。


Panini Projection This effect helps you render perspective views in scenes with a very large field of view.

> 帕尼尼投影 这种效果可以帮助你在视野非常广阔的场景中呈现透视图。


Shadows Midtones Highlights

> 阴影 中间调 高光


This effect separately controls the shadows, midtones, and highlights of the render.

> 此效果可分别控制渲染的阴影、中间调和高光。


Split Toning Use this to add different color tones to the shadows and highlights in your scene.

> 分割色调 使用此功能为场景中的阴影和高光添加不同的色调。


Tonemapping Tonemapping is the process of remapping the HDR values of an image to a new range of values.

> 色调映射 色调映射是将图像的 HDR 值重新映射到一个新的数值范围的过程。


Vignette This effect comprises darkening toward the edges of an image compared to the center.

> 晕影 这种效果包括图像边缘相比中心变暗。


White Balance Removes unrealistic color casts, so items that would appear white in real life render as white in your final image.

> 白平衡可以去除不真实的色彩偏移，使在现实生活中呈现白色的物体在最终图像中也呈现白色。


## Controlling post-processing with code
## 使用代码控制后处理


You can also dynamically adjust your post-processing profile using a C# script. The following code example shows how to adjust the intensity of the Bloom effect. If a Vignette is applied, you can control the vignetting color via code. For example, if the player character takes damage, you can temporarily tint it red.

> 你还可以使用 C# 脚本动态调整你的后期处理配置文件。以下代码示例显示了如何调整 Bloom 效果的强度。如果应用了晕影效果，你可以通过代码控制晕影的颜色。例如，如果玩家角色受到伤害，你可以暂时将其染成红色。


```hlsl
using UnityEngine;
using UnityEngine.Rendering;
using UnityEngine.Rendering.Universal;
public class PPController : MonoBehaviour
{
// Start is called before the first frame update
void Start()
{
Volume volume = GetComponent<Volume>();
Bloom bloom;
if (volume.profile.TryGet<Bloom>(out bloom))
{
bloom.intensity.value = 0;
}
}
}
```


![](images/page096_img01_1348x727.jpeg)


# Camera Stacking
# 相机叠加


A common requirement in games is the ability to combine geometry viewed from different cameras in a single render.  The image above shows a shelf in the foreground acting as an inventory within the game.  Collected items are added to the shelf and can be selected at key points by the player.  Notice that it has a different field of view, as well as different lighting and post-processing. This has been set up using the Camera Stacking feature in URP.

> 在游戏中一个常见的需求是能够在单个渲染中结合来自不同相机的几何体。上图显示了前景中的一个货架，作为游戏中的物品栏。收集到的物品会被添加到货架上，并且玩家可以在关键时刻选择它们。注意它具有不同的视野，以及不同的光照和后期处理。这是使用 URP 中的相机叠加功能设置的。


![](images/page096_img02_2179x980.jpeg)


*An example using Camera Stacking*
*使用相机堆叠的示例*


Let’s look at how to set this feature up.

> 让我们看看如何设置此功能。


1. Create a Camera by right-clicking the Hierarchy view and choosing Create > Camera.  Remove the audio listener component.

> 1. 通过右键点击层级视图并选择 创建 > 相机 来创建一个相机。移除音频监听器组件。


2. Use the Inspector > Camera Settings panel to set this Camera as Render Type Overlay.

> 2. 使用检查器 > 相机设置面板将此相机设置为渲染类型覆盖。


![](images/page097_img01_842x394.png)


3. Create a new Layer for the Camera and the GameObjects it renders.

> 3. 为相机及其渲染的游戏对象创建一个新的图层。


![](images/page097_img02_808x196.png)


4. Update the Rendering > Culling Mask for the Camera using the Inspector.

> 4. 使用检查器更新摄像机的渲染 > 剔除遮罩。


![](images/page097_img03_838x292.png)


5. Move the Camera to a suitable place in the scene, then add and position GameObjects by placing them in Layer Overlay.

> 5. 将相机移动到场景中的合适位置，然后通过将 GameObjects 放置在覆盖层中来添加和定位它们。


![](images/page098_img01_1424x651.jpeg)


6. Make sure the Main Camera does not render Overlay by updating its Rendering > Culling Mask.

> 6. 通过更新主相机的渲染 > 剔除层，确保主相机不渲染叠加层。


7. In the Stack panel, use the “+” button to add the Overlay Camera.

> 7. 在堆叠面板中，使用“+”按钮添加覆盖相机。


![](images/page098_img02_866x202.png)


## Controlling a stack with code
## 用代码控制栈


As with post-processing, you can control the stack from code, and add or remove cameras dynamically during runtime. See this code example:

> 与后期处理一样，你可以从代码中控制堆栈，并在运行时动态添加或移除摄像机。参见此代码示例：


```hlsl
using UnityEngine;
using UnityEngine.Rendering.Universal;
public class StackController : MonoBehaviour
{
public Camera overlayCamera;
// Start is called before the first frame update
void Start()
{
Camera camera = GetComponent<Camera>();
var cameraData = camera.GetUniversalAdditionalCameraData();
cameraData.cameraStack.Remove(overlayCamera);
}
}
```


Post-processing and Camera Stacking, both easily configured using URP, are powerful tools for creating rich, atmospheric effects in your games.

> 后期处理和摄像机堆叠，这两者都可以通过 URP 轻松配置，是在游戏中创建丰富、富有氛围效果的强大工具。


![](images/page099_img01_803x442.jpeg)


# The SubmitRenderRequest API
# SubmitRenderRequest API


Sometimes you might want to render your game to a different destination than the user’s screen. The SubmitRenderRequest API is designed with this purpose in mind. Let’s look at a possible use case.

> 有时你可能希望将游戏呈现到不同于用户屏幕的目标。SubmitRenderRequest API 就是为此目的而设计的。让我们来看一个可能的使用场景。


## Coding a screengrab
## 编写截图代码


The script below will render the game to an off-screen RenderTexture when the user presses the onscreen GUI. The script should be attached to the Main Camera.  A RenderTexture is created in the Start callback. It is 1920 x 1080 pixels with a bit depth of 24.  When the user presses the “Render Request” button, the RenderRequest method is called.

> 下面的脚本将在用户按下屏幕上的 GUI 时将游戏渲染到离屏 RenderTexture。该脚本应附加到主摄像机。在 Start 回调中创建一个 RenderTexture。它的尺寸为 1920 x 1080 像素，位深为 24。当用户按下“Render Request”按钮时，将调用 RenderRequest 方法。


In the RenderRequest method, there’s a reference to the Camera component. Create a RenderPipeline. StandardRequest instance, then check whether the current pipeline supports the RenderRequest framework. If it does, you set the RenderTexture that was initialized in the Start callback as the destination of this request object and initialize the render using RenderPipeline. SubmitRenderRequest.  This method takes a camera instance and a request object. At this point, Texture2D contains a render of the current scene. To save this to a file, you first need to convert the RenderTexture to a Texture2D instance.  The method ToTexture2D shows one possible route.  Once you have a Texture2D you can use the EncodeToPNG method of a Texture2D instance to get a byte array. You can then use the System.IO.File method WriteAllBytes to save the byte array to a file.

> 在 RenderRequest 方法中，有一个对 Camera 组件的引用。创建一个 RenderPipeline.StandardRequest 实例，然后检查当前的渲染管线是否支持 RenderRequest 框架。如果支持，你可以将 Start 回调中初始化的 RenderTexture 设置为该请求对象的目标，并使用 RenderPipeline.SubmitRenderRequest 初始化渲染。该方法需要一个相机实例和一个请求对象。此时，Texture2D 已包含当前场景的渲染内容。要将其保存到文件，你首先需要将 RenderTexture 转换为 Texture2D 实例。ToTexture2D 方法展示了一种可能的方式。一旦得到 Texture2D，你可以使用 Texture2D 实例的 EncodeToPNG 方法获取字节数组。然后可以使用 System.IO.File 的 WriteAllBytes 方法将字节数组保存到文件中。


If you use the script directly, the screengrab will be saved in a newly created folder called RenderOutput in the Assets folder of your game.  The file name is R_ followed by a randomly chosen integer between 0 and 100,000.

> 如果你直接使用脚本，截图将保存在游戏的 Assets 文件夹中新创建的名为 RenderOutput 的文件夹中。文件名是 R_ 后跟一个在 0 到 100,000 之间随机选择的整数。


```hlsl
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Rendering;
```


```hlsl
[RequireComponent(typeof(Camera))]
public class StandardRenderRequest : MonoBehaviour
{
[SerializeField]
RenderTexture texture2D;
```


```hlsl
private void Start()
{
texture2D = new RenderTexture(1920, 1080, 24);
}
```


```hlsl
// When user clicks on GUI button,
// Render Requests are sent with various output textures to render giv-
en frame
private void OnGUI()
{
GUILayout.BeginVertical();
if (GUILayout.Button("Render Request"))
{
RenderRequest();
}
GUILayout.EndVertical();
}
```


```hlsl
void RenderRequest()
{
Camera cam = GetComponent<Camera>();
```


```hlsl
RenderPipeline.StandardRequest request = new RenderPipeline.Stan-
dardRequest();
```


```hlsl
if (RenderPipeline.SupportsRenderRequest(cam, request))
{
// 2D Texture
request.destination = texture2D;
RenderPipeline.SubmitRenderRequest(cam, request);
```


```hlsl
SaveTexture(ToTexture2D(texture2D));
}
}
```


```hlsl
void SaveTexture(Texture2D texture)
{
```


```hlsl
byte[] bytes = texture.EncodeToPNG();
var dirPath = Application.dataPath + "/RenderOutput";
if (!System.IO.Directory.Exists(dirPath))
{
System.IO.Directory.CreateDirectory(dirPath);
}
System.IO.File.WriteAllBytes(dirPath + "/R_" + Random.Range(0,
100000) + ".png", bytes);
Debug.Log(bytes.Length / 1024 + "Kb was saved as: " + dirPath);
#if UNITY_EDITOR
UnityEditor.AssetDatabase.Refresh();
#endif
}
```


```hlsl
Texture2D ToTexture2D(RenderTexture rTex)
{
Texture2D tex = new Texture2D(rTex.width, rTex.height, Tex-
tureFormat.RGB24, false);
RenderTexture.active = rTex;
tex.ReadPixels(new Rect(0, 0, rTex.width, rTex.height), 0, 0);
tex.Apply();
Destroy(tex);//prevents memory leak
return tex;
}
}
```


![](images/page102_img01_794x456.jpeg)


# Additional tools compatible with URP
# 与 URP 兼容的附加工具


Another benefit of using URP is its compatibility with Unity’s latest authoring tools that bring complex creation tasks into the reach of technical artists. This chapter unpacks how to create shaders using Shader Graph, and how to create particle effects using the Visual Effects (VFX) Graph.

> 使用 URP 的另一个好处是它与 Unity 最新的创作工具的兼容性，这些工具使技术艺术家也能完成复杂的创作任务。本章将详细介绍如何使用 Shader Graph 创建着色器，以及如何使用视觉特效 (VFX) Graph 创建粒子效果。


## Shader Graph
## 着色器图


Shader Graph brings custom shaders to an artist’s workflow.  The Shader Graph tool is included when you start a project using the URP template or import the URP package.

> Shader Graph 将自定义着色器引入艺术家的工作流程。当你使用 URP 模板启动项目或导入 URP 包时，Shader Graph 工具会随之包含在内。


Covering Shader Graph warrants a separate guide, but let's go over some basic yet crucial steps by creating the Light Halo shader from the Lighting chapter

> 讲解 Shader Graph 值得单独写一篇指南，但我们先通过创建《照明》章节中的光晕 (Light Halo) 着色器来了解一些基本但关键的步骤


1. Right-click in the Project window, find a suitable folder, and choose Create > Shader Graph > URP > Unlit Shader Graph.  For this example, choose Unlit.  Name the new asset FresnelAlpha.

> 1. 在 Project 窗口中右键单击，找到合适的文件夹，然后选择 创建 > Shader Graph > URP > Unlit Shader Graph。对于此示例，选择 Unlit。将新资源命名为 FresnelAlpha。


![](images/page102_img02_1264x326.jpeg)


2. Double-click the new Shader Graph Asset to launch the Shader Graph editor.

> 2. 双击新的 Shader Graph 资源以启动 Shader Graph 编辑器。


![](images/page103_img01_1428x737.jpeg)


If you’re familiar with shaders, then you’ll recognize the Vertex and Fragment nodes.  By default, this shader will ensure any model with a material using it that it is correctly placed in the Camera view using the Vertex node, and that each pixel is set to a grey color using the Fragment node.

> 如果你熟悉着色器，那么你会认出顶点（Vertex）和片段（Fragment）节点。默认情况下，这个着色器将确保任何使用该材质的模型，通过顶点节点正确放置在摄像机视图中，并且每个像素通过片段节点设置为灰色。


3. This shader is going to set the alpha transparency of the object. It therefore needs to apply to the Transparent queue.  Change the Graph Inspector > Graph Settings > Surface Type to Transparent.  You’ll see that the Fragment node now has an Alpha input as well as Base Color.

> 3. 这个着色器将设置对象的 alpha 透明度。因此，它需要应用于透明队列。将图形检查器 > 图形设置 > 表面类型更改为透明。你会看到片段节点现在有一个 Alpha 输入以及基础颜色。


![](images/page103_img02_622x876.jpeg)


![](images/page103_img03_596x659.jpeg)


4. Add properties to the shader.  For instance, add Color as a Color, and Power and Strength as Float values.

> 4. 向着色器添加属性。例如，将 Color 添加为颜色，将 Power 和 Strength 添加为浮点值。


![](images/page104_img01_648x884.jpeg)


5. Set the default values using Graph Inspector > Node Settings > Default. Set Color to white, Power to 4, and Strength to 1.

> 5. 使用图形检查器 > 节点设置 > 默认值来设置默认值。将颜色设置为白色，功率设置为4，强度设置为1。


![](images/page105_img01_576x572.jpeg)


6. Shader Graph functions by joining nodes together.  A node will have one or more inputs and an output.  To add a node, right-click and choose Create Node in the Search panel at the top, then enter Fre.  The results will show a Fresnel Effect node.

> 6. Shader Graph 通过将节点连接在一起来工作。一个节点会有一个或多个输入和一个输出。要添加一个节点，右键单击并在顶部的搜索面板中选择创建节点，然后输入 Fre。结果将显示一个菲涅尔效果节点。


![](images/page105_img02_610x280.jpeg)


7. A node shows a preview of its effect.  Notice that the Fresnel Effect is bright toward the edge. The value is the difference between the View direction and the Normal direction – and for a sphere, this is greatest at the edge. The alpha value should be lowest at the edge.  You can flip the result using a One Minus node.  To do this, click Create Node and enter One.  Select the One Minus node. Now drag from Out(1) on the Fresnel Effect node to In(1) on the One Minus node.  The 1 means that the value type is a single float. If it was 3, then it would be a vector with three components.

> 7. 一个节点显示其效果的预览。注意菲涅尔效应在边缘处更亮。这个值是视线方向与法线方向之间的差异——对于球体来说，这在边缘处最大。Alpha 值在边缘应最低。你可以使用 One Minus 节点翻转结果。为此，点击创建节点并输入 One。选择 One Minus 节点。现在将 Fresnel Effect 节点的 Out(1) 拖到 One Minus 节点的 In(1)。其中的 1 表示值类型是单个浮点数。如果是 3，那它将是一个具有三个分量的向量。


The nodes should be joined like this:

> 节点应该这样连接：


![](images/page106_img01_788x424.jpeg)


8. Let’s look at how to control the size of gradient and the overall transparency.  Use a Power node for sizing the gradient.  Create a Power node and connect One Minus Out(1) to Power A(1). Drag the Power property to the graph and join it to Power B(1). The graph should now look like this:

> 8. 让我们看看如何控制渐变的大小和整体透明度。使用 Power 节点来调整渐变大小。创建一个 Power 节点，并将 One Minus Out(1) 连接到 Power A(1)。将 Power 属性拖到图表中，并连接到 Power B(1)。图表现在应如下所示：


![](images/page106_img02_1310x551.jpeg)


9. Control the overall transparency using a Multiply node.  Create it and connect Power Out(1) to Multiply A(1). Drag the Strength property to the graph and join it to Multiply B(1). Then join the Multiply Out(1) to Fragment Alpha(1) and drag the Color(4) property to the graph and join it to Fragment Base Color(3). Notice here that the property Color comprises a four-component vector, while Base Color is a three-component vector.  Shader Graph will map the first three components of Color to the Base Color vector.

> 9. 使用 Multiply 节点控制整体透明度。创建该节点并将 Power Out(1) 连接到 Multiply A(1)。将 Strength 属性拖到图表中，并将其连接到 Multiply B(1)。然后将 Multiply Out(1) 连接到 Fragment Alpha(1)，并将 Color(4) 属性拖到图表中，连接到 Fragment Base Color(3)。请注意，这里的 Color 属性包含四个分量的向量，而 Base Color 是三个分量的向量。Shader Graph 会将 Color 的前三个分量映射到 Base Color 向量上。


![](images/page107_img01_1428x577.jpeg)


10.	Save the asset and create a new material.  Assign this shader to the new material, which is located in Shader Graphs/FresnelAlpha.

> 10. 保存资源并创建一个新材质。将此着色器分配给新材质，该着色器位于 Shader Graphs/FresnelAlpha。


![](images/page107_img02_776x426.jpeg)


11. Now you can apply the material to an object, controlling its visibility at the edges.

> 11. 现在你可以将材质应用到一个对象上，并控制其在边缘的可见性。


![](images/page108_img01_1428x717.jpeg)


*A shader is applied to a sphere-shaped Point light to provide a halo effect around it*
*着色器被应用到一个球形点光源上，以在其周围提供光晕效果*


## Fullscreen Shader Graph
## 全屏着色器图


The Fullscreen Shader Graph is new to Unity URP 2022 LTS. It allows you to create custom post-processing passes.  Right-click in the Project pane and select Create > Shader Graph > URP > Fullscreen Shader Graph.

> 全屏着色器图是 Unity URP 2022 LTS 新增的功能。它允许你创建自定义后处理通道。在项目窗格中右键单击，选择 创建 > Shader Graph > URP > 全屏着色器图。


![](images/page108_img02_1322x442.jpeg)


*Creating a Fullscreen Shader Graph*
*创建全屏着色器图*


You can access a pixel’s color for the fragment shader using a URP Sample Buffer node that itself uses the BlitSource option.  The graph below shows a simple tint example.  The URP Sample Buffer also gives access to world normals and motion vectors that are useful for edge detection and motion trails.

> 您可以使用一个 URP 采样缓冲节点来访问片段着色器的像素颜色，该节点本身使用 BlitSource 选项。下面的图展示了一个简单的色调示例。URP 采样缓冲还可以访问世界法线和运动向量，这对于边缘检测和运动尾迹非常有用。


![](images/page108_img03_1428x549.jpeg)


*A simple tinting example*
*一个简单的调色示例*


To use this example, you need a way to Blit the result of the current camera render texture using a material that uses this shader.

> 要使用这个示例，你需要一种方法来使用这个着色器的材质对当前摄像机渲染纹理的结果进行 Blit。


With the active Renderer Data asset selected, use the Inspector to add a Renderer Feature.  Select Full Screen Pass Renderer Feature.

> 在选中活动的 Renderer Data 资源时，使用检查器添加一个 Renderer Feature。选择全屏通道 Renderer Feature。


![](images/page079_img02_784x296.jpeg)


*Adding the Full Screen Pass Renderer Feature*
*添加全屏通行渲染器功能*


It just remains to update the settings for this Renderer Feature. Set the material you created that uses the Fullscreen Shader Graph, then select the position in the render pipeline.

> 只需更新此渲染器功能的设置。设置你创建的使用全屏着色器图的材质，然后选择在渲染管线中的位置。


![](images/page109_img02_760x277.jpeg)


*The Renderer Feature settings*
*渲染器功能设置*


The image below shows the tint effect on the left.  The Fullscreen Shader Graph is a useful way to create custom post-processing effects.

> 下图显示了左侧的色彩效果。全屏着色器图是创建自定义后期处理效果的一种有用方式。


![](images/page109_img03_1432x655.jpeg)


*The tint effect*
*色调效果*


Related links:

> 相关链接：


- This blog post goes through the Shader Graph process with an example
  > 这篇博客文章通过一个示例讲解了 Shader Graph 的过程

project and some advanced suggestions.

> 项目和一些高级建议。

- Check out Shader Graph on the Unity website
  > 在 Unity 网站上查看 Shader Graph


## VFX Graph
## 视觉特效图形


The Visual Effect (VFX) Graph enables you to create myriad particle effects with an artist-friendly, node-based graph. Use a VFX Graph to add fire, smoke, mist, sparks, magic orbs, and many other effects to your project.

> 视觉特效（VFX）图使您能够使用面向艺术家的基于节点的图创建无数的粒子效果。使用 VFX 图可以为您的项目添加火焰、烟雾、雾气、火花、魔法球以及许多其他效果。


The target devices for any games containing effects created with VFX Graph must be compute-capable because VFX Graph uses compute shaders running on the GPU to ensure the best possible performance.  Test your code and include a non-compute fallback, and use VFX Graph sparingly for games targeting low-end mobile devices.

> 任何包含使用 VFX 图创建效果的游戏的目标设备必须具备计算能力，因为 VFX 图使用在 GPU 上运行的计算着色器以确保最佳性能。测试您的代码并包括非计算回退选项，并且对于面向低端移动设备的游戏，应谨慎使用 VFX 图。


To get better acquainted with VFX Graph, let’s go through the steps for creating a smoke effect:

> 为了更好地了解 VFX 图表，让我们来看看创建烟雾效果的步骤：


1. VFX Graph can be downloaded as a package using Package Manager.

> 1. VFX 图表可以通过包管理器作为一个包下载。


![](images/page110_img01_1428x683.jpeg)


2. Once VFX Graph is installed, there will be a new option when you right-click in the Project window > Assets folder.  Choose Create > Visual Effects > Visual Effect Graph, and name the new asset Smoke.

> 2. 一旦安装了 VFX 图表，在项目窗口>资产文件夹中右键点击时会出现一个新选项。选择创建>视觉效果>视觉效果图表，并将新资产命名为 Smoke。


![](images/page110_img02_1496x428.jpeg)


![](images/page111_img01_874x372.jpeg)


3.	Create an empty GameObject and select it in the Hierarchy window. In the Inspector, choose Add Component > Effects > Visual Effect.

> 3. 创建一个空的 GameObject 并在层级窗口中选择它。在检查器中，选择添加组件 > 效果 > 视觉效果。


Alternatively, you can add the Visual Effect Graph Asset to the Hierarchy view in-Editor.  This will add the component with the asset, allowing you to skip steps 3 and 4.

> 或者，你可以将视觉效果图资产添加到编辑器中的层次视图中。这将附加包含该资产的组件，使你可以跳过步骤3和步骤4。


4. Select the Smoke VFX Graph as the Asset Template using the Component Settings panel.

> 4. 使用组件设置面板选择烟雾 VFX 图作为资产模板。


![](images/page111_img02_476x456.jpeg)


5. Now you can edit the VFX Graph. Double-click to launch the Visual Effect Graph window. There you’ll find Spawn, Initialize, Update, and Output Context nodes already prepopulated.

> 5. 现在你可以编辑 VFX 图表。双击以启动视觉特效图窗口。在那里，你会发现 Spawn、Initialize、Update 和 Output Context 节点已经预先填充好了。


You’ll use a Texture in the form of an Atlas that contains an animated smoke sprite. A series of 64 images in an 8x8 grid will act as the source for an individual particle.  At any single frame, a single particle will display just one image from the grid. It will cycle through the images at a predefined rate as each frame is rendered. Here is the Smoke Sprite Atlas:

> 你将使用一种以图集形式存在的纹理，其中包含一个动画烟雾精灵。在一个8x8网格中的64张图片将作为单个粒子的来源。在任何单一帧中，单个粒子只会显示网格中的一张图片。随着每一帧的渲染，它将以预定义的速度循环播放这些图片。这里是烟雾精灵图集：


![](images/page111_img03_1024x533.png)


![](images/page112_img01_382x357.jpeg)


6.	Click the “+” button and add a Color property.  This will allow the user to manipulate the color of the smoke in the Inspector.

> 6. 点击“+”按钮并添加一个颜色属性。这将允许用户在检查器中操作烟雾的颜色。


7. Let’s look at the Spawn block. The default Spawn block comes with a Constant Spawn Rate node.  Set this to 20.

> 7. 让我们看看生成块。默认的生成块带有一个恒定生成速率节点。将其设置为20。


![](images/page112_img02_958x472.jpeg)


8. The next block, Initialize, defines how to handle a particle when it’s first created. Remove the Set Lifetime Random node.  Then add a Set Tex Index, and set it to a random value from 0 to 63, so that each smoke particle has a different look. This is important because the particle displays an image from the Smoke Sprite sheet shown earlier and you’ll want the first index used to be 0. Then add a Set Lifetime node set to 1. 5 seconds.  To add some variation in the speed at which a particle is launched, use the Set Velocity Random node.  Set A to -0.1, 0.4, -0.1 and B to 0. 1, 1, 0. 1.  To set the Color of a particle to brighten or darken the Sprite, add a Set Color node and drag the Color property created to its input.

> 8. 下一个模块“初始化”定义了在粒子首次创建时如何处理它。删除“设置寿命随机值”节点。然后添加一个“设置纹理索引”节点，并将其设置为 0 到 63 的随机值，这样每个烟雾粒子看起来都不同。这一点很重要，因为粒子显示的是之前展示的烟雾精灵图集中的图像，并且你希望首次使用的索引为 0。然后添加一个“设置寿命”节点，设置为 1.5 秒。为了增加粒子发射速度的变化，使用“设置速度随机值”节点。将 A 设置为 -0.1, 0.4, -0.1，将 B 设置为 0.1, 1, 0.1。要设置粒子的颜色以使精灵变亮或变暗，添加一个“设置颜色”节点，并将创建的颜色属性拖到其输入端。


![](images/page112_img03_804x771.jpeg)


9. The next block, Update, defines what happens at each frame update. By default, this appears as an empty block, but it actually contains some implicit hidden blocks that can be disabled in the Inspector when Update is selected.

> 9. 下一个模块，Update，定义了每次帧更新时会发生的事情。默认情况下，这个模块显示为空块，但实际上它包含一些隐含的隐藏模块，可以在选择 Update 时在检查器中禁用。


![](images/page113_img01_1002x450.jpeg)


Recall that you’re using a Sprite sheet for the image of each particle. In VFX Graph, this means you’re using a Flipbook.  Add a Flipbook Player node, set its Mode to Constant, and the Frame Rate to 16. It will cycle through consecutive frames in the Flipbook at 16 frame changes per second.

> 回想一下，你正在使用精灵图来表示每个粒子的图像。在 VFX 图表中，这意味着你正在使用翻页动画。添加一个翻页动画播放器节点，将其模式设置为恒定，并将帧率设置为16。它将以每秒16帧的速度循环播放翻页动画中的连续帧。


![](images/page113_img02_1428x281.jpeg)


10.	Next, set the final output of the Particle.  Set the UV Mode to Flipbook (or Flipbook Blend for a smoother transition between frames) and the Flipbook Layout to Texture 2D.  Using the Sprite sheet, set the Flipbook Size to 8x8, and set the Main Texture to this Texture.  Replace Set Color Over Life with Set Alpha Over Life.  The default curve will blend the particle in and out over its lifetime.

> 10. 接下来，设置粒子的最终输出。将 UV 模式设置为翻帧（或翻帧混合，以获得帧之间更平滑的过渡），并将翻帧布局设置为 2D 纹理。使用精灵表，将翻帧大小设置为 8x8，并将主纹理设置为此纹理。将‘在生命周期内设置颜色’替换为‘在生命周期内设置透明度’。默认曲线将在粒子的生命周期内使其逐渐出现和消失。


![](images/page113_img03_756x876.jpeg)


11.   Select the GameObject with this VFX Graph attached. In the Scene view, a panel should be visible that you can use to demo the effect outside of runtime. If you don’t see it, make sure the toggle for visualizing Particle Systems is on.

> 11. 选择附加了此 VFX 图的 GameObject。在场景视图中，应可看到一个面板，您可以使用它在非运行时演示效果。如果看不到，请确保可视化粒子系统的切换开关已打开。


![](images/page114_img01_1202x777.jpeg)


Here’s an image of the final smoke effect in action:

> 这是最终烟雾效果的演示图片：


![](images/page114_img02_454x246.jpeg)


## 2D Renderer and 2D lights
## 2D 渲染器和 2D 光源


If you are working on a 2D game, you’ll be pleased to know there is a dedicated URP 2D Renderer. The simplest way to get started is to use the 2D URP template from the Unity Hub.  This template ensures that your project has a URP 2D Renderer assigned via Project Settings > Graphics > Scriptable Render Pipeline Settings. All verified and precompiled 2D packages are installed with the 2D URP template and the default settings optimized for 2D projects. This also ensures that the project loads faster than installing all the packages manually.

> 如果你正在开发一款二维游戏，你会很高兴地知道有一个专用的 URP 2D 渲染器。开始的最简单方法是从 Unity Hub 使用 2D URP 模板。这个模板确保你的项目通过“项目设置 > 图形 > 可脚本渲染管线设置”分配了 URP 2D 渲染器。所有经过验证和预编译的 2D 软件包都会随 2D URP 模板一起安装，并且默认设置针对 2D 项目进行了优化。这也保证了项目加载速度比手动安装所有软件包要快。


![](images/page115_img01_759x256.jpeg)


*The 2D URP template in the Unity Hub*
*Unity Hub 中的 2D URP 模板*


If you’re upgrading an existing project, then you need to find a suitable folder in your project’s Assets folder.  Right-click and select Create > Rendering > URP Asset (with 2D Renderer).  Give it a name, and select it using Project Settings > Graphics > Scriptable Render Pipeline Settings. In the Scene view, be sure to select the 2D button when editing.

> 如果您正在升级现有项目，那么您需要在项目的 Assets 文件夹中找到一个合适的文件夹。右键单击并选择创建 > 渲染 > URP 资产（带 2D 渲染器）。为其命名，并在项目设置 > 图形 > 可编程渲染管线设置中选择它。在场景视图中，编辑时请务必选择 2D 按钮。


![](images/page115_img02_1428x778.jpeg)


*Creating a 2D Renderer and Settings Asset*
*创建2D渲染器和设置资源*


If you’re updating an existing project, then you might find switching to the URP 2D Renderer gives a classic magenta render error.

> 如果您正在更新现有项目，那么您可能会发现切换到 URP 2D 渲染器会出现经典的品红色渲染错误。


![](images/page116_img01_1428x709.jpeg)


*Updating an existing project with URP 2D Renderer can result in rendering errors in your scene.*
*使用 URP 2D 渲染器更新现有项目可能会导致场景中的渲染错误。*


Fortunately, the Window > Rendering > Render Pipeline Converter has got you covered.  Select Built-in to 2D (URP) and click the Material and Material Reference Upgrade panel.  Then click Initialize Converters, followed by Convert Assets to be able to deselect some items or Initialize And Convert to handle the process with one click. If you still see magenta-colored sprites, you might need to manually replace the shader in some of your materials.  Choose one of the shaders in the following table.

> 幸运的是，窗口 > 渲染 > 渲染管线转换器可以帮你解决这个问题。选择内置到 2D（URP），然后点击材质和材质引用升级面板。接着点击初始化转换器，然后点击转换资源以便取消选择某些项目，或者点击初始化并转换以一键处理整个过程。如果你仍然看到品红色的精灵，可能需要手动替换一些材质中的着色器。请从下表中选择一个着色器。


| 2D shaders available in URP |  |
| --- | --- |
| Shader | Description |
| Sprite-Lit-Default | Uses 2D lights when rendering |
| Sprite-Mask-Default | Works with the stencil buffer |
| Sprite-Unlit-Default | Uses only the texture colors when rendering |


2D shaders available in URP

> URP 中可用的 2D 着色器


Shader Description

> 着色器描述


Sprite-Lit-Default Uses 2D lights when rendering

> Sprite-Lit-Default 在渲染时使用 2D 光源


Sprite-Mask-Default Works with the stencil buffer

> Sprite-Mask-Default 与模板缓冲区一起工作


Sprite-Unlit-Default Uses only the texture colors when rendering

> Sprite-Unlit-Default 渲染时仅使用纹理颜色


![](images/page116_img02_1127x799.jpeg)


*Converting a Built-in Render Pipeline 2D project to URP 2D*
*将内置渲染管线 2D 项目转换为 URP 2D*


2D lights are available with the URP 2D Renderer. These offer enhanced performance and flexibility.  Using the new tools, you can create a more immersive experience and save time preparing different Sprite variations by using baked lights to create new gameplay possibilities. If you have migrated an existing project, then you will have no URP 2D lights in your scene. If your Sprites use the Sprite-Lit-Default shader, you might be surprised to see a lit render. But with no lights, you get a default Global Light assigned to the scene for an unlit appearance.

> 2D 灯光可通过 URP 2D 渲染器使用。这些灯光提供了更高的性能和灵活性。使用新工具，您可以创建更具沉浸感的体验，并通过使用烘焙灯光创建不同的游戏玩法来节省准备不同精灵变体的时间。如果您迁移了现有项目，那么场景中将没有 URP 2D 灯光。如果您的精灵使用 Sprite-Lit-Default 着色器，您可能会惊讶地看到有光照渲染。但在没有灯光的情况下，场景会分配一个默认的全局光，以呈现无光照的外观。


![](images/page117_img01_838x448.jpeg)


*With no lights in the scene, the render defaults to Unlit.*
*在场景中没有灯光时，渲染默认使用无光照模式。*


Add a light using the Hierarchy window.  Right-click and choose Light > Global Light 2D.

> 在层次窗口中添加一个光源。右键单击并选择 光源 > 全局光 2D。


![](images/page117_img02_844x506.jpeg)


Now you can adjust the Settings, Color, Intensity, as well as the Target Sorting Layers they affect.

> 现在您可以调整设置、颜色、强度，以及它们影响的目标排序层。


![](images/page118_img01_1185x409.jpeg)


*In the Global Light 2D Settings, the character uses an Unlit shader.*
*在全局光照 2D 设置中，角色使用了无光照着色器。*


The 2D URP framework includes four light types:

> 2D URP 框架包括四种光类型：


- Sprite: Uses a Sprite to control the illumination level.
  > 精灵：使用精灵来控制照明水平。
- Freeform: For creating a polygonal-shaped light.
  > 自由造型：用于创建多边形形状的光。
- Spot: Provides great control over the angle and direction of the selected
  > 聚光灯：对所选对象的角度和方向提供极好的控制

light.  Use it as a Point light.  By default, the inner and outer cones span 360
degrees.  You can also adjust the inner and outer radius and decide whether
the light casts shadows, as well as the strength of those shadows.

> 光。将其用作点光源。默认情况下，内锥和外锥覆盖360度。你也可以调整内半径和外半径，并决定光是否投射阴影，以及这些阴影的强度。

- Global: Lights all objects on targeted sorting layers.
  > 全局：点亮目标排序层上的所有对象。


![](images/page118_img02_598x545.jpeg)


*Editing a Spot light 2D*
*编辑 2D 聚光灯*


If a Sprite casts a shadow, then it needs a Shadow Caster 2D component added.

> 如果一个精灵投下阴影，那么需要添加一个2D阴影投射组件。


![](images/page119_img01_1428x804.jpeg)


*Adding a Shadow Caster 2D component*
*添加阴影投射器 2D 组件*


The URP 2D Renderer provides all the tools necessary to create first-class 2D games that will perform well on even low-end hardware.

> URP 2D 渲染器提供了创建一流 2D 游戏所需的所有工具，即使在低端硬件上也能良好运行。


![](images/page119_img02_800x270.jpeg)


*An image from the Unity 2D demo Dragon Crashers; Unity’s 2D development e-book, 2D game art, animation, and
lighting for artists, was authored by the creative director of Dragon Crashers.*

> *来自 Unity 2D 演示《龙之破坏者》的图片；Unity 的 2D 开发电子书《2D 游戏艺术、动画和灯光艺术家指南》由《龙之破坏者》的创意总监撰写。*


Related links:

> 相关链接：


- The Unity 2D demo Dragon Crashers is available on the Unity Asset Store.
  > Unity 2D 演示《Dragon Crashers》可在 Unity 资源商店获取。
- The free e-book 2D game art, animation, and lighting for artists is an
  > 免费的电子书《面向艺术家的2D游戏艺术、动画和光影》是一本

advanced development guide created for Unity developers and artists
planning to make a commercial 2D game.

> 为计划制作商业2D游戏的Unity开发者和艺术家创建的高级开发指南。


![](images/page120_img01_402x221.jpeg)


# Performance
# 性能


Performance is highly dependent on the project you’re working on.  Always profile and test your game throughout the development cycle.  Open the Profiler via Window > Analysis > Profiler, and follow the suggestions in this chapter.

> 性能高度依赖于你所进行的项目。在整个开发周期中，始终对你的游戏进行分析和测试。通过窗口 > 分析 > 分析器打开分析器，并遵循本章的建议。


![](images/page120_img02_1093x372.jpeg)


*The Profiler window*
*分析器窗口*


This section looks at seven ways to improve the performance of your games:

> 本节将探讨七种提升你游戏性能的方法：


- Managing your lighting
  > 管理你的照明
- Light Probes
  > 光探针
- Reflection Probes
  > 反射探针
- Camera settings
  > 相机设置
- Pipeline settings
  > 管道设置
- Frame Debugger
  > 帧调试器
- Profiler
  > 分析器


These optimizations are also covered in this tutorial

> 这些优化也包含在本教程中


## Optimizing lighting and rendering in URP
## 在 URP 中优化照明和渲染


URP is built with optimized real-time lighting in mind.  The URP Forward Renderer supports up to eight real-time lights per object and up to 256 real-time lights per camera for desktop games, plus 32 real-time lights per camera for mobile and other handheld platforms. URP also allows for configurable per-object Light settings inside the Pipeline Asset for refined control over lighting.

> URP 是以优化实时光照为目标构建的。URP 前向渲染器支持每个对象最多八个实时光源，以及桌面游戏中每个摄像机最多 256 个实时光源，移动和其他便携平台中每个摄像机最多 32 个实时光源。URP 还允许在管线资源中配置每个对象的光照设置，以便对光照进行精细控制。


As explained in the Lighting chapter, baked lighting is one of the best ways to improve the performance of your scene.  Real-time lighting can be expensive, whereas baking lights can help you gain back performance, assuming the lights in your scene are static.  The baked lighting textures are batched into a single draw call, without needing to be continuously calculated.  This is especially useful if your scene uses multiple lights.  Another great reason to bake your lighting is that it allows you to render bounced or indirect lighting in your scene and improve the visual quality of the render.

> 如照明章节所解释的，烘焙照明是提升场景性能的最佳方法之一。实时照明可能开销很大，而烘焙光照可以帮助你恢复性能，前提是场景中的光源是静态的。烘焙的光照纹理会被批处理为一次绘制调用，而无需持续计算。如果你的场景使用多个光源，这尤其有用。烘焙照明的另一个重要原因是，它可以让你在场景中渲染反射光或间接光，从而提高渲染的视觉质量。


Global Illumination is similarly covered in the Lighting section. This process simulates rays of light bouncing around the environment and illuminating other nearby objects with the bounced light.  The figure below shows three lighting setups for the same scene: with no baked light data, with baked lighting, and with post-processing applied.

> 全局光照在照明部分有类似的介绍。这个过程模拟光线在环境中反射，并用反射光照亮其他附近的物体。下图显示了同一场景的三种照明设置：没有烘焙光照数据、使用烘焙光照以及应用后期处理。


![](images/page121_img01_1436x393.jpeg)


*From left to right: no lighting data, baked lighting, post-processing added*
*从左到右：无照明数据，烘焙照明，添加后期处理*


When baked, areas of shadow in a scene receive the bounced light and are illuminated. It can be subtle, but this technique spreads the light around a scene more realistically and improves its overall appearance.

> 当烘焙时，场景中的阴影区域会接收到反弹光并被照亮。这种效果可能很微妙，但这种技术可以更真实地将光线分布在场景中，并提升整体的视觉效果。


In the previous image, you can see that the specular highlights on the ground are lost when baking.  Baked lights only contain diffuse lighting.  Whenever possible, compute the direct lighting contribution from real-time, and have Global Illumination come from Image Based Lighting (IBL)/shadow maps/Probes.

> 在前一张图片中，你可以看到地面上的镜面高光在烘焙时消失了。烘焙光照只包含漫反射光照。尽可能地，从实时计算直接光照贡献，并且让全局光照来源于基于图像的光照（IBL）/阴影贴图/探针。


![](images/page121_img02_1428x491.jpeg)


*The effect of light baking on shadows: before baking on the left, and after baking on the right*
*光照烘焙对阴影的影响：左侧为烘焙前，右侧为烘焙后*


Use the lowest possible Lightmap Resolution and Lightmap Size when baking your lights; go to Window > Rendering > Lighting > Scene.  This helps to lower the texture memory requirement.

> 在烘焙灯光时，使用尽可能低的光照贴图分辨率和光照贴图大小；进入窗口 > 渲染 > 光照 > 场景。这有助于降低纹理内存需求。


![](images/page122_img01_1030x128.png)


*Setting the Lightmap Resolution and Max Lightmap Size*
*设置光照贴图分辨率和最大光照贴图尺寸*


## Light Probes
## 光探针


As explained in the Lighting section, Light Probes sample the lighting data in the scene during baking and allow the bounced light information to be used by dynamic objects as they move or change.  This helps them blend into and feel more natural in the baked lighting environment.

> 如照明部分所述，光探针在烘焙过程中采样场景的光照数据，并允许动态对象在移动或变化时使用反射光信息。这有助于它们在烘焙光照环境中更自然地融合和呈现。


Light Probes add naturalism to a render without increasing the processing time for a rendered frame.  This makes them suitable for all hardware, even low-end mobile devices.

> 光探针可以在不增加渲染帧处理时间的情况下，为渲染增加自然感。这使得它们适用于所有硬件，甚至是低端移动设备。


![](images/page122_img02_1436x424.jpeg)


*The effect of using Light Probes when rendering a dynamic object: with Light Probe on the left, and without on the right*
*在渲染动态对象时使用光照探针的效果：左边开启光照探针，右边未开启*


## Reflection Probes
## 反射探针


You can also use Reflection Probes to optimize your scene.  Reflection Probes project parts of the environment onto nearby geometry to create more realistic reflections.  By default, Unity uses the Skybox as the reflection map.  But by using one or more Reflection Probes, the reflections will match their surroundings more closely.

> 你也可以使用反射探针来优化你的场景。反射探针将环境的部分投射到附近的几何体上，以创建更真实的反射。默认情况下，Unity 使用天空盒作为反射贴图。但是，通过使用一个或多个反射探针，反射将更贴近其周围环境。


![](images/page122_img03_1428x330.jpeg)


*The effect of using Reflection Probes on smooth surfaces: with Reflection Probes on the left and without on the right*
*在光滑表面上使用反射探针的效果：左侧有反射探针，右侧没有*


The size of the cubemap generated when baking the Reflection Probes depends on how close the Camera gets to a reflective object.  Always make sure to use the smallest map size that suits your needs to optimize your scene.

> 在烘焙反射探针时生成的立方体贴图大小取决于摄像机接近反射物体的距离。始终确保使用满足需求的最小贴图尺寸以优化场景。


![](images/page123_img01_846x480.jpeg)


*Adjusting the size of the Reflection Probe cubemap*
*调整反射探针立方体贴图的大小*


## Camera settings
## 相机设置


The URP enables you to disable unwanted renderer processes on your cameras for performance optimization.  This is useful if you’re targeting both high- and low-end devices in your project. Disabling expensive processes, such as post- processing, shadow rendering, or depth texture can reduce visual fidelity but improve performance on low-end devices.

> URP 使您能够在摄像机上禁用不需要的渲染器进程，以优化性能。如果您的项目同时面向高端和低端设备，这非常有用。禁用昂贵的进程，如后处理、阴影渲染或深度纹理，可能会降低视觉效果，但能在低端设备上提高性能。


## Occlusion culling
## 遮挡剔除


Another great way to optimize your Camera is with occlusion culling.  By default, the Camera in Unity will always draw everything in the Camera’s frustum, including geometry that might be hidden behind walls or other objects. There’s no point in drawing geometry that the player can’t see, and that takes up precious milliseconds.  This is where occlusion culling comes in.

> 优化你的摄像机的另一种好方法是使用遮挡剔除。默认情况下，Unity 中的摄像机会始终绘制摄像机视锥体内的所有内容，包括可能被墙或其他物体遮挡的几何体。绘制玩家看不到的几何体是没有意义的，而且会占用宝贵的毫秒时间。这就是遮挡剔除的用武之地。


Occlusion culling is best suited to a scene where significant numbers of objects might be masked when another item appears between them and the Camera. A cellular corridor maze-type game is an ideal candidate for using occlusion culling, as seen in the images below.

> 遮挡剔除最适合用于这样一种场景：当另一个物体出现在它们与摄像机之间时，大量对象可能会被遮挡。像下面图片所示的蜂窝走廊迷宫类型游戏是使用遮挡剔除的理想选择。


![](images/page123_img02_1400x424.jpeg)


*Frustum culling in the image on left, and occlusion culling in the image on right*
*左图中的视锥裁剪，右图中的遮挡裁剪*


By baking occlusion data, Unity ignores the parts of your scene that are blocked.  Reducing the geometry being drawn per frame provides a significant performance boost.

> 通过烘焙遮挡数据，Unity 会忽略场景中被遮挡的部分。减少每帧绘制的几何体可以显著提升性能。


To enable occlusion culling in your scene, mark any geometry as either Occluder Static or Occludee Static.  Occluders are medium to large objects that can occlude objects marked as Occludees.  To be an Occulder, an object must be opaque, have a Terrain or Mesh Renderer component, and not move at runtime.  Occludees can be any object with a Renderer component, including small and transparent objects that similarly do not move at runtime.

> 要在场景中启用遮挡剔除，请将任何几何体标记为遮挡器静态（Occluder Static）或被遮挡器静态（Occludee Static）。遮挡器是中到大型的物体，可以遮挡标记为被遮挡器的物体。要成为遮挡器，物体必须是不透明的，具有地形（Terrain）或网格渲染器（Mesh Renderer）组件，并且在运行时不移动。被遮挡器可以是任何具有渲染器（Renderer）组件的物体，包括体积小和透明的物体，这些物体在运行时也不会移动。


You set the static properties using the usual drop-down.

> 你使用常规下拉菜单设置静态属性。


![](images/page124_img01_526x350.jpeg)


*Settings for an object included in occlusion data*
*包含在遮挡数据中的对象的设置*


Open Window > Rendering > Occlusion Culling, and select the Bake tab. In the bottom-right corner of the Inspector, press Bake.  Unity generates occlusion data, saving the data as an asset in your project and linking the asset to the current scene.

> 打开窗口 > 渲染 > 遮挡剔除，然后选择烘焙标签。在检查器的右下角，点击烘焙。Unity 会生成遮挡数据，将数据保存为项目中的资产，并将该资产链接到当前场景。


![](images/page124_img02_840x440.jpeg)


*Occlusion culling Bake tab*
*遮挡剔除烘焙标签*


You can see occlusion culling in action using the Visualization tab.  Select the Camera in the scene and use the Occlusion Culling pop-up window in the Scene view to configure the visualization.  The pop-up might be hidden behind the small Camera view window.  Right-click the double-line icon and choose Collapse if this is the case.  Move the pop-up, then restore the Camera view using right-click expand.

> 您可以使用“可视化”选项卡查看遮挡剔除的实际效果。在场景中选择相机，并使用场景视图中的遮挡剔除弹出窗口来配置可视化。弹出窗口可能被小相机视图窗口遮挡。如果是这种情况，请右键点击双线图标并选择“折叠”。移动弹出窗口，然后使用右键点击展开来恢复相机视图。


![](images/page125_img01_708x317.jpeg)


![](images/page125_img02_420x188.jpeg)


*Visualization tab and Occlusion Culling pop-up*
*可视化标签和遮挡剔除弹出窗口*


As you move the Camera, you should see objects popping on and off.

> 当你移动相机时，你应该会看到物体不断出现和消失。


![](images/page125_img03_1428x763.jpeg)


*The effect of occlusion culling off in the left image, and on in the right image*
*左图中遮挡剔除关闭的效果，右图中开启的效果*


## Pipeline settings
## 管道设置


While the effects of changing the settings for the URP Asset and using different Quality tiers were previously covered, here are some additional tips for experimenting with Quality tiers to get the best results for your project:

> 虽然之前已经介绍了更改 URP 资源设置和使用不同质量等级的效果，但这里有一些额外的提示，用于尝试不同的质量等级，以获得项目的最佳效果：


- Reduce Shadow Resolution and distance for performance gains.
  > 降低阴影分辨率和距离以提高性能。
- Disable features that your project does not require, such as depth texture
  > 禁用您的项目不需要的功能，例如深度纹理

and opaque texture.

> 和不透明的质地。

- Enable the SRP Batcher to use the new batching method.  The SRP Batcher
  > 启用 SRP 批处理器以使用新的批处理方法。SRP 批处理器

will automatically batch together meshes that use the same shader
variant, thereby reducing draw calls. If you have numerous dynamic
objects in your scene, this can be a useful way to gain performance.
If the SRP Batcher checkbox is not visible, then click the three vertical
dots icon (  ) and select Show Additional Properties.

> 将自动将使用相同着色器变体的网格批量组合，从而减少绘制调用。如果你的场景中有大量动态对象，这可能是提高性能的一种有效方式。如果 SRP Batcher 复选框不可见，请点击三个垂直点图标（ ）并选择显示更多属性。


![](images/page126_img01_424x158.jpeg)


*Enabling additional properties for the URP Asset Inspector*
*为 URP 资源检查器启用附加属性*


## Frame Debugger
## 帧调试器


Use the Frame Debugger to gain a better understanding of what’s happening during rendering. To view additional information in the Frame Debugger window, adjust the Debug Level using the URP Asset.  As with the SRP Batcher checkbox, this is only visible in the Inspector with Show Additional Properties enabled.

> 使用帧调试器可以更好地理解渲染过程中发生的情况。要在帧调试器窗口中查看额外信息，请使用 URP 资源调整调试级别。与 SRP 批处理复选框一样，只有在启用显示附加属性时，才能在检查器中看到此选项。


![](images/page126_img02_620x204.jpeg)


*Setting the Debug Level*
*设置调试级别*


Adjusting the Debug Level can affect performance. Always turn it off when the Frame Debugger is not in use.

> 调整调试级别可能会影响性能。当不使用帧调试器时，请始终将其关闭。


The Frame Debugger shows a list of all the draw calls made before rendering the final image and can help you pinpoint why certain frames are taking a long time to render. It can also identify why your scene’s draw call count is so high.

> 帧调试器显示在渲染最终图像之前进行的所有绘制调用的列表，并且可以帮助你找出为什么某些帧渲染时间较长。它还可以识别为什么你的场景绘制调用次数如此之高。


Open the Frame Debugger by going to Window > Analysis > Frame Debugger. When your game is playing, select the Enable button.  This will pause the game and let you examine the draw calls.

> 通过转到窗口 > 分析 > 帧调试器来打开帧调试器。当你的游戏正在运行时，选择启用按钮。这将暂停游戏并让你检查绘图调用。


![](images/page127_img01_1428x867.jpeg)


*Frame Debugger detail*
*帧调试器详情*


Clicking a stage in the render pipeline (left pane) will show a preview of this stage in Game view.

> 点击渲染管线中的某个阶段（左侧窗格）将会在游戏视图中显示该阶段的预览。


![](images/page127_img02_1428x759.jpeg)


*The Frame Debugger shows every step of the rendering process in the Game View – in this case, the SSAO generation step.*
*帧调试器显示游戏视图中渲染过程的每一个步骤——在此情况下，是 SSAO 生成步骤。*


## Unity Profiler
## Unity 性能分析器


Like the Frame Debugger, the Profiler is a great way to determine how long it takes to complete a frame cycle in your project. It provides an overview of rendering, memory, and scripting.  You can identify scripts that take a long time to complete, helping you to pinpoint potential bottlenecks in your code.

> 像帧调试器一样，性能分析器是确定你的项目完成一个帧周期所需时间的绝佳工具。它提供了渲染、内存和脚本的概览。你可以识别执行时间较长的脚本，帮助你定位代码中潜在的瓶颈。


Open the Profiler via Window > Analysis > Profiler.  When in Play Mode, the window provides an overview of the overall performance of your game.  You can also pause the live view and use the Hierarchy Mode to get a breakdown of the time taken to complete a single frame.  The Profiler will show you each call Unity has made during the frame.

> 通过窗口 > 分析 > 性能分析器打开性能分析器。在播放模式下，该窗口提供了游戏整体性能的概览。您还可以暂停实时视图，并使用层次模式获取完成单帧所花时间的详细分解。性能分析器将显示Unity在该帧期间所做的每个调用。


For an even more detailed analysis, use the low-level native plug-in Profiler API. You can use this Profiler API to extend the Profiler, and profile the performance of native plug-in code, or to prepare profiling data to send to third-party profiling tools such as Razor for Sony Playstation, PIX for Microsoft (Windows and Xbox), as well as Chrome Tracing, ETW, ITT, VTune, or Telemetry.

> 为了进行更详细的分析，请使用低级本地插件 Profiler API。您可以使用此 Profiler API 来扩展 Profiler，并对本地插件代码的性能进行分析，或者准备分析数据发送给第三方分析工具，例如适用于索尼 PlayStation 的 Razor、适用于微软（Windows 和 Xbox）的 PIX，以及 Chrome Tracing、ETW、ITT、VTune 或 Telemetry。


![](images/page128_img01_1428x596.jpeg)


*The Profiler window using the low-level native plug-in Profiler API*
*使用低级本地插件 Profiler API 的分析器窗口*


On the left is an example of using the low-level native plug-in Profiler API

> 左边是使用低级本地插件 Profiler API 的示例


```hlsl
#include <IUnityInterface.h>
#include <IUnityProfiler.h>
static IUnityProfiler* s_UnityProfiler = NULL;
static const UnityProfilerMarkerDesc* s_MyPluginMarker = NULL;
static bool s_IsDevelopmentBuild = false;
static void MyPluginWorkMethod()
{
if (s_IsDevelopmentBuild)
s_UnityProfiler->BeginSample(s_MyPluginMarker);
// Code I want to see in Unity Profiler as "MyPluginMethod".
// ...
if (s_IsDevelopmentBuild)
s_UnityProfiler->EndSample(s_MyPluginMarker);
}
extern "C" void UNITY_INTERFACE_EXPORT UNITY_INTERFACE_API UnityPlugin-
Load(IUnityInterfaces* unityInterfaces)
{
s_UnityProfiler = unityInterfaces->Get<IUnityProfiler>();
if (s_UnityProfiler == NULL)
return;
s_IsDevelopmentBuild = s_UnityProfiler->IsAvailable() != 0;
s_UnityProfiler->CreateMarker(&s_MyPluginMarker, "MyPluginMethod",
kUnityProfilerCategoryOther, kUnityProfilerMarkerFlagDefault, 0);
}
extern "C" void UNITY_INTERFACE_EXPORT UNITY_INTERFACE_API UnityPluginUn-
load()
{
s_UnityProfiler  = NULL;
}
```


Additional resources

> 附加资源


If you’re interested in building advanced profiling skills in Unity, start by downloading the free e-book, Ultimate guide to profiling Unity games.  This guide brings together advanced advice and knowledge on how to profile an application in Unity, manage its memory, and optimize its power consumption from start to finish.

> 如果你有兴趣在 Unity 中建立高级分析技能，可以先下载免费的电子书《Unity 游戏分析终极指南》。本指南汇集了关于如何在 Unity 中分析应用程序、管理其内存以及从头到尾优化其功耗的高级建议和知识。


A couple of other useful resources recommended by Nik include Measuring Performance by Catlike Coding, and Unity Draw Call Batching by The Gamedev Guru.

> Nik 推荐的其他一些有用资源包括 Catlike Coding 的《Measuring Performance》和 The Gamedev Guru 的《Unity Draw Call Batching》。


![](images/page129_img01_1862x1024.jpeg)


# URP 3D Sample
# URP 3D 示例


A new URP 3D Sample is available via the Unity Hub.  This sample project replaces the construction scene that will be familiar to many developers who have been using URP for a few years. The URP 3D Sample contains four distinct environments that illustrate the capabilities of URP in Unity 2022 LTS.

> 通过 Unity Hub 可以获取一个新的 URP 3D 示例。这个示例项目取代了许多使用 URP 几年的开发者熟悉的建造场景。URP 3D 示例包含四个不同的环境，展示了 URP 在 Unity 2022 LTS 中的功能。


Let’s go through each environment.

> 让我们逐一查看每个环境。


![](images/page129_img02_1576x1009.jpeg)


*The URP 3D Sample is available in the Unity HUB when you start a new project in Unity 22 LTS, you can see more about
the sample in this website*

> *当你在 Unity 22 LTS 中启动新项目时，Unity HUB 中提供了 URP 3D 示例，你可以在此网站上查看更多关于该示例的内容*


![](images/page130_img01_2555x1023.jpeg)


## The garden
## 花园


This scene illustrates how you can efficiently scale your content with URP to suit multiple platforms, from mobile and console to high-end gaming desktops. It features stylized PBR rendering, customizable vegetation, and rendering numerous lights with the new Forward+ renderer that surpasses previous light count limits.

> 这个场景展示了如何使用 URP 高效地扩展您的内容，以适应从移动设备和主机到高端游戏桌面的多种平台。它具有风格化的 PBR 渲染、可定制的植被，以及使用新的 Forward+ 渲染器渲染大量光源，超越了之前的光源数量限制。


![](images/page130_img02_2555x987.jpeg)


## The oasis
## 绿洲


This is a photorealistic scene with highly detailed textures, VFX Graph effects, SpeedTree, and a custom water solution. It targets devices that support compute shaders.

> 这是一个具有高度细节纹理、VFX 图效果、SpeedTree 和自定义水体解决方案的逼真场景。它面向支持计算着色器的设备。


![](images/page131_img01_27x737.jpeg)


![](images/page131_img02_2555x1059.jpeg)


## The cockpit
## 驾驶舱


This scene uses custom lighting code with Shader Graph. It’s designed for untethered VR devices such as Meta Quest 2.

> 此场景使用了带有 Shader Graph 的自定义光照代码。它是为像 Meta Quest 2 这样的无线 VR 设备设计的。


![](images/page131_img03_2555x1038.jpeg)


## The terminal
## 终端


This scene is the link between the other sample scenes, providing a transition effect to move from one scene to the next, It also features the perfect setting for you to drop in assets for look-dev.

> 这个场景是其他示例场景之间的连接，提供从一个场景过渡到下一个场景的过渡效果。它还提供了一个完美的设置，让你可以放置素材进行外观开发。


![](images/page132_img01_1775x886.jpeg)


## Moving between the environments
## 在环境之间移动


The sample project uses a transition effect to move between scenes.  The transition effect uses an off-screen render target to render the incoming scene before the transition is complete.  The incoming scene is then rendered to large monitors placed in the outgoing scene using a custom shader created with Shader Graph, and the full-screen swap is handled using a stencil via a Render Objects Renderer Feature.

> 示例项目使用过渡效果在场景之间切换。过渡效果使用一个屏幕外渲染目标在过渡完成之前渲染即将进入的场景。然后，使用 Shader Graph 创建的自定义着色器将即将进入的场景渲染到放置在即将退出场景中的大显示器上，并通过 Render Objects 渲染器特性使用模板来处理全屏交换。


![](images/page132_img02_1028x783.jpeg)


*Screen Stencil Renderer FeatureI*
*屏幕模板渲染器功能I*


To see the effect in action, walk toward the pedestal until the Unity logo is displayed, then keep the logo in the center of the screen.  This will trigger the transition.

> 要看到效果的实际作用，走向基座直到显示出 Unity 标志，然后将标志保持在屏幕中央。这将触发过渡。


All scene assets are loaded at load time, but only a single scene is enabled.  The cameras used at runtime, when starting from The Terminal scene, are the same as those found in the FPS_Controller GameObject.  MainCamera renders the active scene, and ScreenCamera the scene displayed on the monitors.

> 所有场景资源在加载时都会被加载，但只有一个场景是启用的。在运行时从终端场景启动时使用的摄像机与 FPS_Controller 游戏对象中找到的摄像机相同。MainCamera 渲染活动场景，ScreenCamera 渲染显示在显示器上的场景。


![](images/page133_img01_672x446.jpeg)


*FPS_Controller for The Terminal Scene*
*终端场景的FPS控制器*


During a transition, the incoming scene camera is rendered to the render target. This creates a potential problem since URP only supports one main directional light.  A script called Scripts > SceneManagement > SceneTransitionManager. cs runs before rendering, enabling the active scene’s main light and disabling the other to keep to this restriction.

> 在过渡期间，进入的场景摄像机会被渲染到渲染目标。这会产生潜在问题，因为 URP 仅支持一个主方向光。一个名为 Scripts > SceneManagement > SceneTransitionManager.cs 的脚本在渲染之前运行，启用活动场景的主光源并禁用其他光源以遵守此限制。


Take a look at the script below. In the OnBeginCameraRendering method, we first check whether we’re rendering the main camera. If isMainCamera is true, then the ToggleMainLight calls activate the main directional light for the currentScene and disable the main directional light for the screenScene, the incoming scene.  However, if isMainCamera is false, then the reverse will be the case.

> 看看下面的脚本。在 OnBeginCameraRendering 方法中，我们首先检查是否正在渲染主摄像机。如果 isMainCamera 为 true，那么 ToggleMainLight 调用将激活 currentScene 的主方向光，并禁用 screenScene（即即将进入的场景）的主方向光。然而，如果 isMainCamera 为 false，则情况正好相反。


The same script handles switching the fog, reflection, and skybox to suit the scene being rendered by adjusting the settings of the RenderSettings object.

> 同一个脚本通过调整 RenderSettings 对象的设置来切换雾、反射和天空盒，以适应正在渲染的场景。


The transition between the incoming and outgoing scenes is handled using a Render Objects Renderer Feature.  By writing a value to the stencil buffer, this can be checked in a subsequent pass. If the pixel being rendered has a certain stencil value, then you keep what is already in the color buffer; otherwise, you can freely overwrite it.  Renderer Features are a highly flexible way to build a final render using combinations of passes.

> 进入场景和退出场景之间的过渡是通过渲染对象渲染器功能来处理的。通过向模板缓冲区写入一个值，可以在随后的渲染通道中进行检查。如果正在渲染的像素具有某个特定的模板值，那么就保留颜色缓冲区中已有的内容；否则，可以自由覆盖它。渲染器功能是一种高度灵活的方式，可以通过组合多个渲染通道来构建最终的渲染效果。


![](images/page134_img01_1056x1118.png)


*Renderer Features for the Mobile Foward+ Renderer*
*移动 Forward+ 渲染器的渲染器功能*


To match camera positions during a transition, the project has a SceneMetaData script for each scene that stores an offset Transform, while a SceneTransitionManager script handles the incoming and outgoing scenes during the transition.  The Update method tracks the progress of the transition.  When ElapsedTimeInTransition is greater than m_TransitionTime, then TriggerTeleport is called, which in turn calls the Teleport method.  This repositions and orientates the player to create a seamless switch from the outgoing scene to the incoming scene.

> 为了在过渡过程中匹配摄像机位置，该项目为每个场景提供了一个 SceneMetaData 脚本，用于存储偏移 Transform，而 SceneTransitionManager 脚本则处理过渡期间的进出场景。Update 方法跟踪过渡的进度。当 ElapsedTimeInTransition 大于 m_TransitionTime 时，将调用 TriggerTeleport，而 TriggerTeleport 会进一步调用 Teleport 方法。该方法重新定位和调整玩家方向，以创建从退出场景到进入场景的无缝切换。


![](images/page134_img02_1052x661.jpeg)


*ScreenTransitionManager. cs Update method*
*ScreenTransitionManager.cs 更新方法*


## Scalability
## 可扩展性


![](images/page135_img01_330x428.png)


URP supports a wide range of hardware, and there are several ways the new sample scenes illustrate how to work with different devices.  You’ll notice the different options in Project Settings > Quality.

> URP 支持广泛的硬件，并且有几种方法可以通过新的示例场景展示如何与不同的设备协作。你会在“项目设置 > 质量”中注意到不同的选项。


*Quality levels*
*质量水平*


Each option uses a different Render Pipeline Asset.  As explained in the Quality section, URP handles Quality using a combination of this panel together with the settings of the Render Pipeline Asset.

> 每个选项使用不同的渲染管线资源。正如在质量部分所解释的，URP 使用此面板与渲染管线资源的设置组合来处理质量。


Standalone VR headsets present a significant challenge when displaying real- time 3D graphics. They have high-resolution screens, and each eye must be handled separately, resulting in each rendered frame requiring twice the work. Additionally, with a minimum target fps of 72, you’ll need a lot of pixels per second.  A workaround for this challenge is to use stylized lighting.  The Cockpit scene below uses a Toon Shaded lighting model.

> 独立的VR头显在显示实时3D图形时面临重大挑战。它们拥有高分辨率屏幕，每只眼睛都必须单独处理，这导致每一帧渲染的工作量增加一倍。此外，最低目标帧率为72fps，你需要每秒处理大量像素。应对这一挑战的一种方法是使用风格化的光照。下面的驾驶舱场景使用了卡通着色的光照模型。


![](images/page135_img02_1428x804.jpeg)


*The Cockpit sample scene*
*驾驶舱示例场景*


The custom lighting is handled using Shader Graph, with no coding necessary.

> 自定义照明是使用 Shader Graph 处理的，不需要任何编码。


![](images/page136_img01_1428x807.jpeg)


As usual for a Toon shader, it combines the normal vector and the Main light direction using a dot product to determine the lighting level. It then uses a ramp to set staged levels of light rather than smoothly changing values.  The lighting model used in The Cockpit scene also uses Baked Global Illumination in the calculation and does some edge detection to add a subtle outline effect. Custom lighting is handled using Shader Graph.

> 像往常的卡通着色器一样，它使用法线向量和主光方向的点积来确定光照强度。然后它使用渐变来设置分级的光照水平，而不是平滑地改变数值。《驾驶舱》场景使用的光照模型还在计算中使用了烘焙全局光照，并进行一些边缘检测以添加细微的轮廓效果。自定义光照则使用着色器图处理。


See The Universal Render Pipeline cookbook for a tutorial about creating Toon Shaders.

> 请参阅《通用渲染管线手册》了解关于创建卡通着色器的教程。


## Running the sample project on a mobile device
## 在移动设备上运行示例项目


A common problem for game developers is getting a game running smoothly on a mobile device.  The new sample project includes a Mobile Forward+ URP Asset in the Settings folder.  Remember that the URP Asset is the principal way you can adjust quality settings.  Forward+ relies on the CPU to do significant culling operations per frame and so is not necessarily the best option for a low- end mobile device. The best option for such devices is the Deferred renderer, which is used by a URP asset in the sample project.

> 游戏开发者常见的问题是让游戏在移动设备上流畅运行。新的示例项目在 Settings 文件夹中包含了一个 Mobile Forward+ URP 资源。请记住，URP 资源是调整质量设置的主要方式。Forward+ 每帧依赖 CPU 进行大量剔除操作，因此不一定是低端移动设备的最佳选择。对于此类设备，最好的选择是延迟渲染器，这在示例项目中的 URP 资源中使用。


The screengrab on the next page shows the settings for the Mobile Forward+ asset.

> 下一页的屏幕截图显示了 Mobile Forward+ 资产的设置。


![](images/page137_img01_915x1999.jpeg)


*The Mobile Forward+ URP Asset*
*移动 Forward+ URP 资源*


The Renderer List has two Universal Renderer Data assets: one for the active scene, Mobile Forward+_Renderer, and the other for rendering the screen scene, Forward+_Screen_Renderer. The Depth Texture is enabled. Note that Additional Lights do not cast shadows. This is a very expensive option and for mobile devices can often be mimicked using light cookies.  The Garden scene in particular has lots of lights, and many use cookies to give a suggestion of shadows.  Notice the lighting on the rocks in the bottom left of the next image with and without cookies.

> 渲染器列表有两个通用渲染器数据资产：一个用于活动场景，Mobile Forward+_Renderer，另一个用于渲染屏幕场景，Forward+_Screen_Renderer。深度纹理已启用。请注意，附加光源不会投射阴影。这是一个非常耗费资源的选项，对于移动设备而言，通常可以使用光照烘焙贴图来模拟。特别是花园场景有许多光源，很多使用烘焙贴图来提示阴影。注意下一张图片左下角岩石在使用和不使用烘焙贴图时的光照效果。


Here are three top tips when targeting mobile platforms.

> 在针对移动平台时，这里有三个顶级建议。


- Reduce the number of pixels rendered.  Most modern mobiles have a high
  > 减少渲染的像素数量。大多数现代手机都有高

DPI or dots-per-inch count. For most games, a DPI of 96 is sufficient. If
Screen.DPI is 300, for example, then a render scale of 96/300 on a 2400
x 1200 screen would mean rendering 768 x 384 pixels, almost a tenth of
the pixels, which is a massive performance boost.  You can set the render
scale in the URP Asset or adjust the value at runtime.

> DPI 或每英寸点数。对于大多数游戏来说，96 的 DPI 就足够了。例如，如果 Screen.DPI 是 300，那么在 2400 x 1200 的屏幕上使用 96/300 的渲染比例意味着渲染 768 x 384 像素，几乎是像素的十分之一，这会大幅提升性能。你可以在 URP 资源中设置渲染比例，也可以在运行时调整该值。

- Notice that the Mobile Forward+_Renderer asset has a Decal renderer
  > 注意，Mobile Forward+_Renderer 资源具有一个贴花渲染器

feature with its Technique option set to Automatic.  This will switch to
Screen Space on GPUs with hidden surface removal.  This provides a
performance boost by avoiding a depth prepass, which is a waste of
resources on these devices.

> 将功能的技术选项设置为自动。这将在具有隐藏表面移除功能的 GPU 上切换到屏幕空间。这通过避免深度预处理来提供性能提升，而在这些设备上深度预处理是资源的浪费。

- Use Deferred rendering on devices where the CPU overhead of Forward+
  > 在 CPU 开销较大的设备上使用延迟渲染，而不是 Forward+

is too expensive.

> 太贵了。


A careful study of these four scenes alongside their URP Asset settings and documentation will help you learn how to use the techniques on display in your own projects.

> 仔细研究这四个场景及其 URP 资源设置和文档，将帮助你学习如何在自己的项目中使用所展示的技术。


*Garden Scene Point Light with and without cookies*
*带和不带 cookies 的花园场景点光*


![](images/page138_img01_758x691.jpeg)


![](images/page138_img02_766x696.jpeg)


![](images/page139_img01_615x795.jpeg)


# Conclusion
# 结论


![](images/page139_img02_1057x444.jpeg)


For developers and artists looking to switch

> 面向希望转换的开发者和艺术家


to URP, be sure to check out the full Unity

> 对于 URP，务必查看完整的 Unity


Documentation, as well as Unity Learn, the

> 文档，以及 Unity Learn，


*Dave the Diver by MINTROCKET*
*MINTROCKET 的潜水员戴夫*


Unity Blog, and the URP Forum.

> Unity 博客，以及 URP 论坛。


![](images/page139_img03_1057x443.jpeg)


The Unity Product Board provides an overview of

> Unity 产品委员会提供了概览


current URP features being developed, in addition

> 正在开发的当前 URP 功能，另外


to what’s coming up next.  You can even add your

> 到接下来的事情。你甚至可以添加你的


own feature requests.

> 自己的功能请求。


To wrap up this e-book, here are just a few of

> 为了总结这本电子书，这里列出了一些


the stunning and original games made with the

> 用…制作的令人惊叹且原创的游戏


*Lost in Random by Thunderful Games, published by Electronic Arts, for console and PC*
*《Lost in Random》由 Thunderful Games 开发，由 Electronic Arts 发行，适用于主机和 PC*


rendering power and flexibility of Unity’s URP.

> Unity URP 的渲染能力和灵活性。


![](images/page139_img04_1052x442.jpeg)


Good luck with your game development.

> 祝你的游戏开发顺利。


*Neon White by Angel Matrix and Ben Esposito, published by Annapurna Interactive*
*《Neon White》，由 Angel Matrix 和 Ben Esposito 制作，由 Annapurna Interactive 发行*


![](images/page139_img05_1057x444.jpeg)


![](images/page139_img06_1057x443.jpeg)


*Pixel Ripped 1978 by ARVORE Immersive Experiences*
*ARVORE 沉浸式体验的 Pixel Ripped 1978*


*Death in the Water 2 by Lighthouse Games Studio*
*灯塔游戏工作室的《水中的死亡2》*


![](images/page139_img07_1056x444.jpeg)


![](images/page139_img08_1057x443.jpeg)


*Can’t Live Without Electricity by MELOVITY*
*无法没有电力 - MELOVITY*


*Bare Butt Boxing by Tuatara*
*Tuatar 的裸臀拳击*


unity. com

> unity.com
