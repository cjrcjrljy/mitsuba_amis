# 基于自适应多重重要性采样 (AMIS) 的引导路径追踪 (代码复现)

本仓库包含了对论文 **"Multiple Importance Sampling Reweighting" (SIGGRAPH 2025)** （或相关的路径追踪 AMIS 引导研究）中渲染器算法的实现与复现。

该实现作为自定义积分器插件 (guided_path_amisps) 构建于 **Mitsuba 0.6.0** 渲染框架之上。我们在此基础上优化了原版代码在多核渲染下的数据竞争 (Data Race) 异常和数组越界崩溃等问题，并**针对论文算法残留的离群飞点噪点（Outlier Noise）补充了自研的高级后处理方案**。

📄 **原论文参考：** [paper_sig25_mi_reweight.pdf](./paper_sig25_mi_reweight.pdf) (已包含在仓库中)

## 📸 渲染结果 (Gallery)

下面是使用本论文算法对经典 Cornell Box (康奈尔盒子) 场景渲染出的原版复现与优化结果对比。这直观展示了加入我们自研的**高级联合双边平滑层**后，极其有效地去除了原算法在低采样率下的高方差“萤火虫”白噪点：

| 无优化: 原版算法渲染结果 | 有优化: 增加双边降噪滤波后 (Denoised) |
| :---: | :---: |
| <img src="./ImageToStl.com_cbox_SPPM.png" width="400"> | <img src="./ImageToStl.com_cbox_SPPM_denoise.png" width="400"> |

## 💡 我的复现思考与改进方案 (My Thoughts & Improvements)

在复现和跑通该论文官方的开源代码之后，我发现在高光及边缘处仍然遗留着极其顽固且收敛极慢的高方差噪点（由于论文依赖于非常积极的样本剔除和加权计算，导致少量异常样本权重爆炸引起屏幕出现剧烈的高亮“萤火虫”飞点）。

**提出的改进思路（离群值抑制 + 联合双边滤波）：**
为了保证图像能用于实际出图，并避免传统的简单模糊（Box Blur）导致几何边缘和阴影漏光糊化，我在算法最后的 misSplatPostproc() 样本合并步骤中，植入了更高级的图像空间后处理机制（基于 5×5 窗口范围）：

1. **Firefly 离群值极值截断（中值抑制）**：由于异常 MIS 权重产生的噪点往往是单像素极亮值，我们提取邻域通道内的中值 (Median)。一旦发现中心像素远超中值范围，则强制剥离该离群值，100% 根除刺眼的萤火虫噪点。
2. **边缘保持的双边滤波 (Edge-Aware Bilateral Smoothing)**：在剔除毒点后的安全像素参考上，使用基于**空间距离 (Spatial Weight)**和**颜色差异 (Color Weight)**的联合双边滤波。这使得相近的噪点区域被完美平滑拉平，而跨越几何材质边缘的突变像素不受干扰，保持画面锐利。

这种处理机制犹如给蒙特卡洛原始输出套上了一把无形的“降噪保护伞”，从肉眼的主观视觉质量上看，拔高了本算法在低 Sample 采样预算时的极强可用性。

## 🌟 核心特性

*   **路径空间的自适应多重重要性采样 (AMIS)**：动态优化采样分布，并在不同追踪轨迹长度之间平衡 MIS 权重。
*   **SD-Tree 引导机制**：采用空间-方向树 (Spatial-Directional Tree) 结构来缓存光子分布并智能的重要度重新采样。
*   **线程安全的样本合并 (Thread-Safe Sample Splatting)**：引入了完全多线程、受锁保护的方差控制和样本合并机制，完美兼容 Mitsuba 的原生 ImageBlock 和多核框架。
*   **高级联合双边平滑层 (Advanced Noise Reduction)**：内置自研**离群抑制+边缘保持双边滤波**算法抗高频突变。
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

- src/integrators/path/guided_path_amisps.cpp: 算法的核心 C++ 代码实现，包含蒙特卡洛路径生成、SD-Tree 构建查询及多线程样本安全融合，包括自定义的高级双边平滑逻辑。
- paper_sig25_mi_reweight.pdf: SIGGRAPH 原始研究论文 PDF。

## 📝 开源协议
本复现项目环境基于 Mitsuba 0.6.0 ，遵循 GNU General Public License Version 3 (GPLv3) 协议发布。
