# 基于自适应多重重要性采样 (AMIS) 的引导路径追踪 (代码复现)

本仓库包含了对论文 **"Multiple Importance Sampling Reweighting" (SIGGRAPH 2025)** （或相关的路径追踪 AMIS 引导研究）中渲染器算法的实现与复现。

该实现作为自定义积分器插件 (guided_path_amisps) 构建于 **Mitsuba 0.6.0** 渲染框架之上。我们在此基础上优化了原版代码在多核渲染下的数据竞争 (Data Race) 异常和数组越界崩溃等问题。

📄 **原论文参考：** [paper_sig25_mi_reweight.pdf](./paper_sig25_mi_reweight.pdf) (已包含在仓库中)

## 📸 渲染结果 (Gallery)

下面是使用本论文算法对经典 Cornell Box (康奈尔盒子) 场景渲染出的复现结果：

![Cornell Box 渲染结果](./ImageToStl.com_cbox_SPPM.png)

## 🌟 核心特性

*   **路径空间的自适应多重重要性采样 (AMIS)**：动态优化采样分布，并在不同追踪轨迹长度之间平衡 MIS 权重。
*   **SD-Tree 引导机制**：采用空间-方向树 (Spatial-Directional Tree) 结构来缓存光子分布并智能的重要度重新采样。
*   **线程安全的样本合并 (Thread-Safe Sample Splatting)**：引入了完全多线程、受锁保护的方差控制和样本合并 (Splatting) 机制，完美兼容 Mitsuba 的原生 ImageBlock 和多核框架。
*   **完全集成至 Mitsuba 0.6.0**：作为原生的 MonteCarloIntegrator 插件直接融合进 C++ SCons 编译工作流。

## ⚙️ 编译指南 (Windows)

本项目环境依赖标准的 Mitsuba 0.6.0 构建系统（例如 MSVC 2017+ 及 SCons）。

1. 克隆或下载本仓库。
2. 确保在根目录下存在用于 Mitsuba 0.6.0 编译的完整 dependencies/ 文件夹。
3. 打开 Visual Studio Developer Command Prompt (或者 PowerShell)。
4. 执行编译命令：
   `ash
   scons -j 8
   `
5. 编译产生的二进制文件及算法插件 (guided_path_amisps.dll) 将生成在 dist/ 与 dist/plugins/ 目录中。

 *(注：为了保持代码仓库整洁轻量，Scene/ 生成场景和 dependencies/ 完整依赖库已被加入 .gitignore 忽略列表中)。*

## 🚀 运行方式

要使用本论文的算法进行渲染，只需修改 Mitsuba XML 场景配置文件，将积分器 (integrator) 设置为 guided_path_amisps 即可。

### XML 配置示例：

`xml
<?xml version="1.0" encoding="utf-8"?>
<scene version="0.6.0">
    <!-- 引入 AMIS 引导路径追踪渲染器 -->
    <integrator type="guided_path_amisps">
        <integer name="maxDepth" value="-1"/>
        <string name="nee" value="always"/>
    </integrator>

    <!-- 摄像机、材质、几何体、光源配置等... -->
    <sensor type="perspective">
        <sampler type="ldsampler">
            <integer name="sampleCount" value="256"/>
        </sampler>
        <film type="hdrfilm">
            <integer name="width" value="800"/>
            <integer name="height" value="600"/>
        </film>
    </sensor>
</scene>
`

### 执行命令：
在项目根目录，使用编译好的 Mitsuba 二进制文件渲染你的场景：
`ash
dist\mitsuba.exe Scene\your_scene\your_scene.xml
`
渲染生成的图片（如 EXR 或 PNG 格式）将自动保存在你所在的场景目录内。

## 🛠️ 代码结构

- src/integrators/path/guided_path_amisps.cpp: 算法的核心 C++ 代码实现，包含蒙特卡洛路径生成、SD-Tree 构建查询及多线程样本安全融合。
- paper_sig25_mi_reweight.pdf: SIGGRAPH 原始研究论文 PDF。

## 📝 开源协议
本复现项目环境基于 Mitsuba 0.6.0 ，遵循 GNU General Public License Version 3 (GPLv3) 协议发布。
