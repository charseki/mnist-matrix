# MNIST Matrix

一个用真实手写数字组成的 macOS 屏保：黑色背景上，一列列 MNIST 手写数字像《黑客帝国》的字符雨一样下落，每个"字符"都是一张 28×28 的真实 MNIST 样本，其中一部分会在下落过程中变形、切换成另一个数字。

原生 Swift 实现，不依赖 Xcode 工程文件，一个 `build.sh` 就能编译、自签名并安装到系统。

## 效果预览

![MNIST Matrix 运行效果（循环播放）](docs/preview.gif)

> GIF 为 800×450 / 10 fps / 12 秒（1.6 MB），由项目自身的 `MNISTMatrixSaverView` 离屏逐帧渲染导出（不是录屏，也没有后期合成）；录制时关闭了右上角的调试 FPS 显示，现在默认也是关闭的。

## 特性

- **真实数据**：10,000 张 MNIST 测试集手写数字，不是字体渲染出来的假数字。
- **矩阵雨效果**：每列独立速度（6–12 行/秒）、独立雨滴长度（8–36 行）、白色发光头部 + 绿色磷光拖尾。
- **数字变形**：约 50% 的数字会在下落途中"闪烁"切换成另一个数字，切换动作为两帧交叉叠化。
- **擦除流**：除了下落数字，还有不可见的"橡皮"流反向清除已经落下的数字，形成碎片化的画面层次。
- **零 CG 图形调用**：自己维护一块 RGBA 像素缓冲区，逐像素写入后每帧只做一次 `CGImage` 合成，整屏一次 draw call。
- **FPS 显示默认关闭**：右上角实时帧率只在调试时需要，`showFPSOverlay` 默认 `false`，该绘制分支在编译期就被剔除；需要看帧率时改成 `true` 重编即可。
- **无配置面板**：所有参数编译期写死，安装即用。

## 环境要求

| 用途 | 要求 |
| --- | --- |
| 编译/安装 | macOS 12.0+，Xcode Command Line Tools（提供 `swiftc`） |
| 运行 | macOS 12.0+（macOS 14 Sonoma 实测通过） |
| 重新生成数据集（可选） | Python 3 + `pyarrow` + `Pillow` |

检查编译环境：

```bash
xcode-select -p          # 应输出 /Library/Developer/CommandLineTools 或 Xcode 路径
swiftc --version
```

## 快速开始

```bash
git clone <repo-url> mnist-matrix
cd mnist-matrix

# 编译 + 自签名 + 安装到 ~/Library/Screen Savers
./build.sh

# 打开系统设置里的屏保面板
open "$HOME/Library/Screen Savers/MNISTMatrix.saver"
```

然后：系统设置 → 屏幕保护程序 → 选择 **MNIST Matrix**。`build.sh` 结束时会自动 `killall legacyScreenSaver WallpaperAgent`，让系统重新加载 bundle，无需重启。

### 直接安装预编译包（不编译）

`build/` 下有两个 ad-hoc 签名的成品，均不带右上角 FPS，按机器选一个；两个压缩包解出来的目录都叫 `MNISTMatrix.saver`，装好后的路径和名字完全一样，所以只有解压这一步不同：

| 包 | 架构 | 适用机型 |
| --- | --- | --- |
| `MNISTMatrix-arm64.saver.zip` | arm64 | Apple Silicon（原生） |
| `MNISTMatrix-x86_64.saver.zip` | x86_64 | Intel Mac；Apple Silicon 上走 Rosetta 2 |

```bash
unzip -o build/MNISTMatrix-arm64.saver.zip -d "$HOME/Library/Screen Savers"   # M 系列
unzip -o build/MNISTMatrix-x86_64.saver.zip -d "$HOME/Library/Screen Savers" # Intel
killall legacyScreenSaver WallpaperAgent 2>/dev/null || true
```

两个包 bundle identifier 相同（`com.mnistmatrix.screensaver`），同一台机器只装其中一个；arm64 包是在 Intel 机器上交叉编译的，能通过 `codesign --verify`，但没有在 Apple Silicon 实机跑过，遇到问题可以改用 `./build.sh arm64` 本地重编。

### 指定架构

```bash
./build.sh arm64    # Apple Silicon
./build.sh x86_64   # Intel
```

不传参数时使用 `uname -m`（即当前机器架构）。Apple Silicon 上建议显式写 `./build.sh arm64`，否则装上的可能是 x86_64 版本、走 Rosetta。`build.sh` 自己产出的目录固定叫 `build/MNISTMatrix.saver`（并会直接装进系统）；仓库里按架构命名的 `MNISTMatrix-arm64.saver` / `MNISTMatrix-x86_64.saver` 是为区分两个发布包另存的副本。

### 手动安装

`build.sh` 已经做了这些事，等价于（路径用 `build.sh` 自己产出的 `build/MNISTMatrix.saver` 举例，装的是刚编出来的那份架构）：

```bash
codesign --force --deep -s - build/MNISTMatrix.saver
mkdir -p "$HOME/Library/Screen Savers"
cp -R build/MNISTMatrix.saver "$HOME/Library/Screen Savers/"
```

屏保 bundle 是自包含的：`mnist_atlas.bin` 已复制进 `Contents/Resources/`，装到 `~/Library/Screen Savers` 后即使删掉源码目录也能正常工作。

## 项目结构

```
mnist-matrix/
├── build.sh                          # 编译 + 签名 + 安装脚本
├── src/
│   ├── MNISTAtlas.swift              # 数据集加载、按标签索引、像素缩放缓存
│   ├── MNISTMatrixSaverView.swift    # 屏保主视图、列/雨滴状态机、软件渲染器
│   └── Info.plist                    # bundle 元信息（NSPrincipalClass 等）
├── resources/
│   └── mnist_atlas.bin               # 打包好的数据集（7.5 MB，构建时拷进 bundle）
├── data/
│   └── test-00000-of-00001.parquet   # MNIST 测试集原始 parquet（2.5 MB）
├── scripts/
│   └── munge.py                      # parquet → mnist_atlas.bin 转换脚本
├── docs/
│   └── preview.gif                   # README 内嵌演示（800×450, 10 fps, 12 秒）
└── build/                              # 构建产物（可删除，重跑 build.sh 即重建）
    ├── MNISTMatrix-x86_64.saver/       # x86_64 bundle
    ├── MNISTMatrix-x86_64.saver.zip    # x86_64 预编译包（1.6 MB）
    ├── MNISTMatrix-arm64.saver/        # arm64 bundle
    └── MNISTMatrix-arm64.saver.zip     # arm64 预编译包（1.6 MB）
```

## 工作原理

### 1. 数据加载：`MNISTAtlas`

单例，首次访问时把 `mnist_atlas.bin` 以 `.mappedIfSafe` 方式映射进内存，解析头部后把标签区和像素区切成两个 `Data` 视图（不复制像素）。加载时顺便建立 `label → [图片索引]` 的反向索引，方便按数字取图。

`getScaledPixels(forIndex:targetSize:)` 负责把 28×28 的原始像素按**最近邻**缩放到目标格子尺寸（默认 18×18），结果按 `(index << 16) | targetSize` 缓存在字典里（加 `NSLock` 保护），所以每张图在每个尺寸上只缩放一次。

### 2. 列状态机：`MatrixColumn`

屏幕被划分成若干列，每列是一个独立的状态机，任意时刻处于三种雨滴类型之一：

| 类型 | 行为 | 触发概率 |
| --- | --- | --- |
| `visible` | 真正的数字雨，头部为白色高亮，拖尾按距离衰减透明度 | 35%（`densityRatio = 0.50` 时） |
| `gap` | 不可见的空档，什么都不画，用来制造列与列之间的错落 | 50%（`1 - densityRatio`） |
| `deletion` | 不可见的擦除流，沿路把 `grid` 里的格子置空 | 15%（固定阈值，落在其余 50% 内） |

每滴雨重新生成时会重新随机一个下落速度，所以同一列的速度是逐滴变化的。头部每前进一行就在当前行生成一个新 `MatrixCell`（随机 MNIST 索引），格子的存活时间由 `dropLength` 控制，头部越过 `dropLength + 1` 行后从 `grid` 中移除。

`MatrixCell` 的透明度按距头部的行数线性衰减（1.0 → 0.15）；被子标记为 `canSwap` 的格子在随机倒计时（0.25–1.25 秒）结束后切换一次数字，并在切换的那一帧同时绘制新旧两张图（各 50% 透明度）做交叉叠化。

### 3. 渲染：`DirectScreenRenderer`

不走 Core Graphics 的逐元素绘制，而是：

1. 把整屏 RGBA 缓冲清零为纯黑；
2. 遍历所有列、所有行，把缩放好的灰度像素按 alpha 乘算后写入缓冲——普通格子写磷光绿 `#00FF66`，雨滴头部写纯白；
3. 整个缓冲包成一个 `CGImage`，在 `draw(_:)` 里一次 `context.draw` 贴到屏幕。

这样每帧只有一次图形提交，CPU 侧是纯内存操作，避免了几千次 `NSAttributedString` 或 `CGContext` 调用的开销。格子尺寸固定 18 pt（最小 12 pt），屏幕越大列数越多，雨滴密度不变。

### 4. 动画循环

`ScreenSaverView` 的 `animationTimeInterval` 设为 `1/60`，`animateOneFrame()` 中：

- 用 `CACurrentMediaTime()` 计算真实 `dt`（上限 0.1 s，防止休眠唤醒后跳帧）；
- 按 `speed × dt` 累加每列的 `dropProgress`，跨过整数就前进一行；
- 更新变形倒计时、清理过期格子；
- 置 `needsDisplay = true` 触发重绘。

帧率统计每 0.5 秒刷新一次，仅在 `showFPSOverlay = true` 时才画到右上角（`FPS: xx.x`）。

## 数据格式：`mnist_atlas.bin`

大端序，头部 16 字节 + 标签区 + 像素区，无压缩：

```
偏移      长度                 内容
0         4                    magic "MNST"
4         4                    num_images   (UInt32 BE)
8         4                    width        (UInt32 BE)
12        4                    height       (UInt32 BE)
16        num_images           labels，每张 1 字节（0–9）
16+N      N * width * height   像素，每张 28×28 = 784 字节，灰度 0–255
```

当前文件：`16 + 10000 + 10000 × 784 = 7,850,016` 字节，与磁盘上的 7,850,016 字节一致。灰度 0 为黑、255 为白，加载端按原样当强度用，所以数字笔画越亮屏幕上越亮。

## 参数速查

所有可调参数都在 `src/MNISTMatrixSaverView.swift` 顶部的 `MARK: - Core Screen Saver Ideal Configuration Parameters` 区块：

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `minFallSpeedRowsPerSecond` | 6.0 | 最慢雨滴速度（行/秒） |
| `maxFallSpeedRowsPerSecond` | 12.0 | 最快雨滴速度（行/秒） |
| `minDropLengthRows` | 8 | 最短拖尾（行） |
| `maxDropLengthRows` | 36 | 最长拖尾（行） |
| `densityRatio` | 0.50 | 有雨滴的列占比 |
| `baseDigitSize` | 18.0 | 每个数字格子的边长（pt） |
| `digitSwapProbability` | 0.50 | 格子发生数字变形的概率 |
| `minSwapDelaySeconds` | 0.25 | 变形倒计时下限（秒） |
| `maxSwapDelaySeconds` | 1.25 | 变形倒计时上限（秒） |
| `showFPSOverlay` | `false` | 是否显示右上角 FPS（调试用） |

改完后重新 `./build.sh` 即生效（并会自动重新安装）。

## 重新生成数据集

仓库里已带 `resources/mnist_atlas.bin`，一般不需要重跑。只有想换数据集（例如换成训练集、或换数据源）时才需要：

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install pyarrow pillow

# 读取 data/test-00000-of-00001.parquet，写出 resources/mnist_atlas.bin
python3 scripts/munge.py
./build.sh
```

`munge.py` 的行为：

- 从 parquet 的 `image` 列取出每行内嵌的 PNG（`{"bytes": ..., "path": ...}`），解码后转灰度；
- 尺寸不是 28×28 时用双线性插值缩放；
- 按固定顺序追加标签和像素，最后按上面的格式写出整个文件。

parquet 来自 HuggingFace 的 MNIST 测试集划分，含 10,000 行，列名为 `image` / `label`。

## 注意事项与排障

**屏保里一直显示 "MNIST Matrix Loading..."**
说明 `MNISTAtlas` 没加载成功：bundle 里缺 `mnist_atlas.bin`、magic 不是 `MNST`，或文件长度小于头部声明的预期大小。查看日志：

```bash
log stream --predicate 'process == "legacyScreenSaver"' --level info
```

会看到 `MNISTAtlas: ...` 开头的具体原因。常见情况是把 `.saver` 单独拷到了别处却只拷了二进制。

**系统设置里看不到新屏保**
先退出系统设置再重进；或手动执行 `killall legacyScreenSaver WallpaperAgent`。macOS 14 起屏保由 `legacyScreenSaver` 进程渲染，不重启它不会重新扫描 bundle。

**装完提示"无法打开，因为无法验证开发者"**
`build.sh` 用的是 ad-hoc 签名（`codesign -s -`），首次加载可能需要在系统设置 → 隐私与安全性里放行，或者右键 `.saver` → 打开。要彻底避免就把 `codesign` 换成自己的开发者证书。

**Apple Silicon 上风扇转、帧率低**
多半是跑了 x86_64 产物走 Rosetta。删除 `~/Library/Screen Savers/MNISTMatrix.saver`，在本机执行 `./build.sh arm64` 重新安装。

**双屏 / 分辨率变化**
`setFrameSize` 会重建网格并重新分配缓冲区，切分辨率、插拔显示器都会自动适配，不需要重装。

**想看帧率**
把 `showFPSOverlay` 改成 `true` 重新构建；项目没有配置面板（`hasConfigureSheet` 返回 `false`），所有定制都通过改源码完成。

## 性能说明

- 每帧成本主要是「整屏清零 + 覆盖写入可见格子」，与屏幕像素数和密度线性相关；60 fps 下单帧预算只有 16.7 ms，4K 全屏时清零这一步本身就会明显变重，打开 `showFPSOverlay` 可直接观察帧率。
- 数字只做最近邻放大（`getScaledPixels`），像素放大后不做插值，保持了 MNIST 的硬边风格，也省掉了滤波开销。
- 缩放结果按图片索引缓存，稳态下每帧没有新的数组分配；`CGImage` 由 `pixelBuffer` 拷贝生成，是每帧唯一的堆分配大头，若需进一步优化可改用 `CGContext` 直接绑定缓冲区。

## 许可证

MIT，见 [LICENSE](LICENSE)。Copyright (c) 2026 Charseki.Chen。
