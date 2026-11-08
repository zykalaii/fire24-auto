# fire24-auto

Windows 桌面视觉识别与自动化示例：**DXGI 屏幕采集 → OpenCV 模板匹配 → 24 点求解 → 鼠标事件回放**。

单文件 C++17 实现，用于练习低延迟屏幕采集、轻量图像匹配、实时求解与桌面 UI 自动化的工程落地。

## 背景

24 点是一个经典算法题：给定 4 张牌，用 `+ - × ÷` 和括号算出 24。本项目把「看图 → 识牌 → 求解 → 执行」整条链路串起来，重点不在算法本身，而在于工程实现——把采集、识别、决策、执行的端到端延迟压到毫秒级。

## 流水线

1. **采集**：DXGI Desktop Duplication，只把 4 张牌的包围盒 `CopySubresourceRegion` 到 staging 纹理，CPU 回读的不是整屏。
2. **识别**：二值化 → 紧框 → 等比居中到固定 40×56 画布 → 零均值 / L2 归一化 → 与预归一化模板做点积。数学上等价于 `TM_CCOEFF_NORMED`，实测分数偏差 `4.17e-7`。
3. **求解**：预计算解表覆盖 22615 种有序牌型，`vector` 直接寻址 O(1)；同时保留一份暴力求解器作为参考实现。
4. **执行**：按解生成点击序列，`QPC` 高精度等待 + 鼠标事件注入，移动等待 / 按下保持 / 识别延迟三个参数独立可调。
5. **推进**：一轮结束后按配置追加一次固定位置点击，用于连续运行。

## 技术栈

| 层 | 选型 |
|---|---|
| 语言 | C++17 |
| 采集 | Win32 + D3D11 + DXGI Desktop Duplication |
| 视觉 | OpenCV 4.8.1（灰度、二值化、中值滤波、缩放、矩阵运算） |
| 输入 | Win32 `mouse_event` |
| 构建 | MSVC `/O2 /GL /LTCG` |

## 环境要求

| 项目 | 要求 |
|---|---|
| 系统 | Windows 10 / 11 x64 |
| 编译器 | Visual Studio 2022 及以上（`vcvars64.bat`） |
| OpenCV | 4.8.1，默认路径 `C:\opencv\opencv\build` |
| 目标窗口 | 窗口化或无边框窗口（全屏独占时桌面复制不可用） |

## 构建

直接运行：

```bat
compile_cpp.bat
```

或手动执行：

```bat
cl /O2 /GL /std:c++17 /EHsc /utf-8 ^
   /I"C:\opencv\opencv\build\include" ^
   auto_24point.cpp /Fe:auto_24point.exe ^
   /link /LTCG /LIBPATH:"C:\opencv\opencv\build\x64\vc16\lib" ^
   opencv_world481.lib gdi32.lib user32.lib d3d11.lib dxgi.lib winmm.lib
```

编译后把 `opencv_world481.dll` 复制到 exe 同目录（仓库里不包含该 DLL）。

## 运行

1. 从项目根目录启动 `auto_24point.exe`（配置文件与 `templates/` 按**当前工作目录**查找）。
2. 首次使用选择菜单 `3` 进入可视化校准：拖动 4 个红框对准牌位、4 个绿框对准运算符按钮，滚轮调整裁剪尺寸，`Enter` 保存。
3. 菜单 `1` 进入执行模式：按 `C` 开始，`V` 暂停，`Esc` 返回菜单。
4. 菜单 `4` 调整时序参数（识别→执行、移动后等待、按下保持）。
5. 菜单 `5` 配置连续运行：开关，或进入全屏覆盖层拖动 5 个落点。

## 目录结构

```
auto_24point.cpp            主程序（采集 / 识别 / 求解 / 执行 / 校准 / 菜单）
24point_config.json         4 套校准方案 + 时序参数 + 连续运行落点
24point_permutations.json   预计算解表，22615 条有序牌型
templates/                  牌面模板（50 张，标签 A/2-10/J/Q/K）
tests/                      离线验证与基准工具
docs/                       GitHub Pages 项目主页
compile_cpp.bat             构建脚本
```

## 配置说明

`24point_config.json`：

```jsonc
{
  "current_profile": 0,              // 当前方案索引 0-3
  "profiles": [
    {
      "initialized": true,
      "card_centers": [[x,y], ...],  // 4 张牌中心点（屏幕像素）
      "op_buttons": {"+":[x,y], "-":[x,y], "*":[x,y], "/":[x,y]},
      "card_crop": [w, h]            // 单张牌的裁剪尺寸
    }
  ],
  "recognize_delay_ms": 0,           // 识别成功 → 开始执行 的延迟
  "move_delay_ms": 0,                // 鼠标移动 → 按下 的等待
  "mouse_down_ms": 40,               // 按下保持时长（每次点击都生效）
  "auto_advance": {
    "enabled": true,
    "points": [[x,y], ...]           // 5 个落点，按轮次循环
  }
}
```

## 测试

`tests/` 下的工具都通过 `#define main disabled_24point_main` + `#include "../auto_24point.cpp"` 复用主程序实现，不复制代码：

| 工具 | 用途 |
|---|---|
| `test_verify` | 模板留一法识别率、`preciseSleepMs` 精度、手写 NCC 与 `matchTemplate` 等价性 |
| `bench_ncc` | NCC 匹配方案性能对比 |
| `bench_threads` | 串行 / 线程池 / 自旋 / 每轮建线程 四种并行方案基准 |
| `test_poll` | DXGI 帧间隔分布统计（结果追加写入 `poll_result.txt`） |
| `test_capture` | 截屏链路验证 |
| `test_config` | 配置读写与旧格式兼容、落点可视化交互 |
| `test_pool` | 识别线程池正确性 |

## 性能实测

本机数据（见 `tests/poll_result.txt` 与各工具输出）：

- 模板匹配 `0.317 µs/模板`，4 张牌一轮 `0.063 ms`
- 4 张牌并行识别一轮 `0.17 ms`
- 与 `matchTemplate(TM_CCOEFF_NORMED)` 最大偏差 `4.17e-7`
- `preciseSleepMs` 在 1/16/32/60 ms 档位最大正误差 `0.055 ms`
- DXGI 帧间隔 p50 `5.96 ms`（≈167 fps），p95 `10.75 ms`
- 解表加载约 `120 ms`

## 说明

本项目用于桌面自动化与计算机视觉的学习研究。屏幕采集与鼠标注入都会影响当前桌面会话，请仅在你有权操作的环境中使用。
