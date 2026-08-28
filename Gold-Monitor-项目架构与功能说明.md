<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Gold Monitor 项目架构与功能说明</h1><h2>1. 项目简介</h2><p><strong>Gold Monitor</strong> 是一款基于 Flutter 开发的 Windows 桌面行情监控工具，主要用于实时查看黄金价格、国际金价、品牌/银行金价以及自选股票行情。</p><p>项目最初基于 PyQt6 版本进行重构，目前采用 Flutter + Fluent UI 构建 Windows 桌面端界面，并针对 Windows 桌面环境进行了窗口、系统托盘、迷你浮窗、开机启动等功能适配。</p><p>项目目标是提供一个：</p><ul><li><p>轻量</p></li><li><p>实时</p></li><li><p>桌面化</p></li><li><p>可长期运行</p></li><li><p>支持托盘驻留</p></li><li><p>支持迷你浮窗</p></li><li><p>支持价格预警</p></li></ul><p>的行情监控工具。</p><hr><h2>2. 项目定位</h2><p>Gold Monitor 并不是传统的移动端 Flutter 应用，而是一个面向 <strong>Windows 桌面环境</strong>设计的行情监控程序。</p><p>核心使用场景包括：</p><ol><li><p>实时查看黄金价格</p></li><li><p>查看国内及国际黄金行情</p></li><li><p>查看品牌黄金及银行金价</p></li><li><p>查看黄金历史走势</p></li><li><p>查看自选股票行情</p></li><li><p>查看股票分时数据</p></li><li><p>设置价格突破/跌破提醒</p></li><li><p>将程序隐藏到系统托盘后台运行</p></li><li><p>使用迷你浮窗持续显示重要行情</p></li><li><p>设置开机自动启动</p></li></ol><hr><h1>3. 技术栈</h1>
模块 | 技术方案
-- | --
开发框架 | Flutter
目标平台 | Windows
UI | Fluent UI
状态管理 | Riverpod
网络请求 | Dio
图表 | fl_chart
系统托盘 | tray_manager
窗口管理 | window_manager
开机启动 | launch_at_startup
Windows API | win32 / FFI
本地路径 | path_provider
国际化/格式化 | intl
字符编码 | charset

<p>当前项目 Flutter 依赖配置以 <code inline="">pubspec.yaml</code> 为准。</p><hr><h1>4. 项目目录结构</h1><p>项目主要代码位于 <code inline="">lib/</code> 目录下：</p><pre><code class="language-text">lib/
├── app/
├── core/
├── data/
├── models/
├── providers/
├── services/
├── ui/
├── utils/
└── main.dart
</code></pre><h2>4.1 app</h2><p>用于应用级配置和应用生命周期相关逻辑。</p><p>主要负责：</p><ul><li><p>App 初始化</p></li><li><p>全局应用配置</p></li><li><p>应用级状态</p></li><li><p>窗口及桌面环境初始化</p></li></ul><hr><h2>4.2 core</h2><p>核心基础模块。</p><p>用于放置项目中多个模块共同使用的基础能力，例如：</p><ul><li><p>全局常量</p></li><li><p>公共配置</p></li><li><p>基础工具</p></li><li><p>核心逻辑</p></li><li><p>通用异常处理</p></li></ul><p>将公共逻辑从具体 UI 中抽离，可以减少页面之间的耦合。</p><hr><h2>4.3 data</h2><p>数据层。</p><p>主要负责行情数据的获取、解析以及数据源相关逻辑。</p><p>可以理解为：</p><pre><code class="language-text">数据源
   ↓
data
   ↓
models
   ↓
providers
   ↓
UI
</code></pre><p>这样可以将网络数据与界面展示进行解耦。</p><hr><h2>4.4 models</h2><p>数据模型层。</p><p>负责定义黄金、股票、行情、历史数据等业务对象。</p><p>典型数据流：</p><pre><code class="language-text">API 数据
   ↓
JSON
   ↓
Model
   ↓
Provider
   ↓
Widget
</code></pre><p>Model 层不直接负责 UI 展示。</p><hr><h2>4.5 providers</h2><p>状态管理层。</p><p>项目使用 <strong>Riverpod</strong> 进行状态管理。</p><p>主要用于：</p><ul><li><p>黄金行情状态</p></li><li><p>股票行情状态</p></li><li><p>自选列表状态</p></li><li><p>设置状态</p></li><li><p>刷新状态</p></li><li><p>预警状态</p></li></ul><p>通过 Provider 将数据层与 UI 层连接起来。</p><p>基本结构：</p><pre><code class="language-text">Service / Data
      ↓
   Provider
      ↓
     UI
</code></pre><hr><h2>4.6 services</h2><p>业务服务层。</p><p>负责与外部数据源及系统功能进行交互。</p><p>主要包括：</p><ul><li><p>黄金行情获取</p></li><li><p>股票行情获取</p></li><li><p>历史行情获取</p></li><li><p>数据刷新</p></li><li><p>系统托盘</p></li><li><p>Windows 窗口</p></li><li><p>开机启动</p></li><li><p>通知及提醒</p></li></ul><p>Service 层尽量不直接处理复杂 UI。</p><hr><h2>4.7 ui</h2><p>用户界面层。</p><p>Gold Monitor 的主要页面和组件均在此目录中。</p><p>主要包含：</p><ul><li><p>黄金行情页面</p></li><li><p>自选股票页面</p></li><li><p>设置页面</p></li><li><p>迷你浮窗</p></li><li><p>行情卡片</p></li><li><p>图表</p></li><li><p>表格</p></li><li><p>提醒界面</p></li></ul><p>UI 层主要负责：</p><pre><code class="language-text">展示数据
↓
用户操作
↓
调用 Provider
↓
更新业务状态
</code></pre><hr><h2>4.8 utils</h2><p>通用工具类。</p><p>用于存放项目中的辅助方法，例如：</p><ul><li><p>数据格式化</p></li><li><p>数值处理</p></li><li><p>时间处理</p></li><li><p>Windows 相关辅助方法</p></li><li><p>通用工具函数</p></li></ul><hr><h1>5. 核心功能</h1><h2>5.1 黄金行情</h2><p>黄金页面是 Gold Monitor 的核心功能之一。</p><p>主要支持：</p><ul><li><p>国内黄金价格</p></li><li><p>国际黄金价格</p></li><li><p>黄金涨跌幅</p></li><li><p>黄金涨跌额</p></li><li><p>实时行情</p></li><li><p>1 小时走势</p></li><li><p>6 小时走势</p></li><li><p>24 小时走势</p></li><li><p>品牌黄金价格</p></li><li><p>银行黄金价格</p></li><li><p>一句话行情</p></li></ul><hr><h2>5.2 黄金历史走势图</h2><p>项目使用 <code inline="">fl_chart</code> 绘制行情图表。</p><p>支持通过不同时间范围查看黄金价格变化：</p><pre><code class="language-text">1H
6H
24H
</code></pre><p>图表用于快速观察黄金价格短期变化趋势。</p><hr><h2>5.3 品牌 / 银行金价</h2><p>除了实时行情之外，项目还支持展示不同品牌以及银行的黄金价格。</p><p>用于快速对比：</p><ul><li><p>品牌黄金价格</p></li><li><p>银行黄金价格</p></li><li><p>不同渠道价格差异</p></li></ul><hr><h1>6. 自选股票</h1><p>Gold Monitor 同时提供自选股票功能。</p><p>自选页面采用左右结构：</p><pre><code class="language-text">┌──────────────┬─────────────────────────────┐
│              │                             │
│   自选摘要   │        股票详细行情          │
│              │                             │
│   股票列表   │        分时走势图            │
│              │                             │
│              │        行情数据表            │
└──────────────┴─────────────────────────────┘
</code></pre><p>主要功能包括：</p><ul><li><p>添加自选股票</p></li><li><p>删除自选股票</p></li><li><p>查看股票摘要</p></li><li><p>查看个股详情</p></li><li><p>查看分时行情</p></li><li><p>查看股票行情表格</p></li><li><p>表格横向滚动</p></li><li><p>表格纵向滚动</p></li></ul><hr><h1>7. 系统托盘</h1><p>Gold Monitor 针对 Windows 桌面环境提供系统托盘功能。</p><p>托盘主要提供：</p><ul><li><p>显示主窗口</p></li><li><p>隐藏主窗口</p></li><li><p>进入迷你模式</p></li><li><p>刷新行情</p></li><li><p>打开设置</p></li><li><p>开机启动</p></li><li><p>退出程序</p></li></ul><p>程序关闭窗口时，可以选择继续驻留在系统托盘中，而不是直接退出。</p><hr><h1>8. 迷你浮窗</h1><p>迷你浮窗用于在桌面上长期显示重要行情。</p><h2>黄金模式</h2><p>显示黄金当前价格。</p><p>例如：</p><pre><code class="language-text">黄金
¥XXX.XX
</code></pre><h2>自选模式</h2><p>最多显示 5 条自选行情。</p><p>用户无需打开完整主窗口，即可在桌面上查看行情变化。</p><p>双击迷你浮窗可以恢复完整窗口。</p><hr><h1>9. 窗口模式</h1><p>项目目前支持三种主要窗口状态：</p><pre><code class="language-text">NORMAL
MINI
HIDDEN
</code></pre><h3>NORMAL</h3><p>正常主窗口。</p><p>显示完整功能界面。</p><h3>MINI</h3><p>迷你浮窗模式。</p><p>只显示核心行情。</p><h3>HIDDEN</h3><p>隐藏到系统托盘。</p><p>程序继续后台运行，但不显示主窗口。</p><hr><h1>10. 价格预警</h1><p>项目支持行情价格预警。</p><p>预警类型包括：</p><ul><li><p>突破价格</p></li><li><p>跌破价格</p></li></ul><p>提醒方式包括：</p><ul><li><p>声音提醒</p></li><li><p>Windows 通知</p></li><li><p>弹窗提醒</p></li></ul><p>例如：</p><pre><code class="language-text">黄金价格 ≥ 600 元
→ 触发突破提醒
</code></pre><p>或者：</p><pre><code class="language-text">黄金价格 ≤ 580 元
→ 触发跌破提醒
</code></pre><hr><h1>11. 设置中心</h1><p>项目提供完整的设置中心，目前划分为 7 个页面：</p><ol><li><p>常规</p></li><li><p>插件</p></li><li><p>显示</p></li><li><p>数据</p></li><li><p>自选</p></li><li><p>提醒</p></li><li><p>高级</p></li></ol><p>设置中心用于统一管理程序行为。</p><hr><h1>12. 配置文件</h1><p>项目配置文件位于：</p><pre><code class="language-text">%APPDATA%/GoldMonitor/gold_config.json
</code></pre><p>配置文件用于保存程序运行所需的用户配置。</p><p>同时保留了与旧版 Gold Monitor 的配置兼容能力。</p><p>因此，在从旧版程序迁移到 Flutter 版本时，可以尽量减少重新配置的工作。</p><hr><h1>13. 应用生命周期</h1><p>Gold Monitor 的典型运行流程：</p><pre><code class="language-text">启动程序
   ↓
Flutter 初始化
   ↓
Windows 窗口初始化
   ↓
读取本地配置
   ↓
初始化数据服务
   ↓
初始化 Provider
   ↓
加载黄金行情
   ↓
加载自选股票
   ↓
显示主界面
   ↓
持续刷新行情
</code></pre><p>当用户关闭主窗口时：</p><pre><code class="language-text">关闭窗口
   ↓
是否驻留托盘
   ├── 是 → 隐藏窗口 → 后台运行
   │
   └── 否 → 退出程序
</code></pre><hr><h1>14. 数据架构</h1><p>项目采用分层架构：</p><pre><code class="language-text">┌──────────────────────────────┐
│             UI               │
│       Fluent UI Widgets      │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│          Providers           │
│           Riverpod           │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│           Services           │
│       API / System API       │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│             Data             │
│       数据获取与解析          │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│            Models            │
│           数据模型            │
└──────────────────────────────┘
</code></pre><p>这种结构可以降低 UI、业务逻辑和数据接口之间的耦合。</p><hr><h1>15. Windows 桌面能力</h1><p>Gold Monitor 使用 Flutter Windows Desktop 能力，并结合 Windows 相关插件实现桌面功能。</p><p>主要涉及：</p><ul><li><p>Windows 窗口管理</p></li><li><p>无边框窗口</p></li><li><p>迷你窗口</p></li><li><p>系统托盘</p></li><li><p>开机启动</p></li><li><p>Windows 通知</p></li><li><p>Windows API</p></li><li><p>FFI</p></li></ul><p>相关依赖包括：</p><pre><code class="language-yaml">window_manager
tray_manager
launch_at_startup
win32
ffi
</code></pre><hr><h1>16. 本地运行</h1><p>首先确保已经安装：</p><ul><li><p>Flutter SDK</p></li><li><p>Dart SDK</p></li><li><p>Visual Studio</p></li><li><p>Windows Desktop 开发环境</p></li></ul><p>进入项目目录：</p><pre><code class="language-bash">cd GoldFlutter
</code></pre><p>安装依赖：</p><pre><code class="language-bash">flutter pub get
</code></pre><p>运行 Windows：</p><pre><code class="language-bash">flutter run -d windows
</code></pre><hr><h1>17. Release 构建</h1><p>项目提供 PowerShell 发布脚本。</p><p>执行：</p><pre><code class="language-powershell">flutter clean
powershell -ExecutionPolicy Bypass -File scripts\build_release.ps1
</code></pre><p>构建完成后，会生成：</p><pre><code class="language-text">dist/
└── GoldMonitor/
    ├── gold_monitor.exe
    ├── Flutter/相关运行文件
    ├── data/
    └── ...
</code></pre><p>同时生成：</p><pre><code class="language-text">dist/GoldMonitor.zip
</code></pre><hr><h1>18. 发布包</h1><p>Release 包采用精简发布结构。</p><p>核心内容包括：</p><pre><code class="language-text">gold_monitor.exe
Flutter / 插件 DLL
data/
app_icon.ico
</code></pre><p>不会将开发环境中的无关第三方文件一同打包。</p><p>项目同时提供：</p><pre><code class="language-text">install_runtime_and_run.bat
</code></pre><p>用于目标 Windows 电脑首次运行时自动处理 VC++ 运行库并启动程序。</p><hr><h1>19. 版本信息</h1><p>当前项目版本：</p><pre><code class="language-text">3.1.0+1
</code></pre><p>版本信息定义于：</p><pre><code class="language-text">pubspec.yaml
</code></pre><p>格式：</p><pre><code class="language-text">版本号 + 构建号
</code></pre><p>例如：</p><pre><code class="language-text">3.1.0+1
</code></pre><hr><h1>20. 项目特点</h1><p>Gold Monitor 的主要特点：</p><h3>Windows 原生桌面体验</h3><p>采用 Fluent UI，整体视觉风格贴近 Windows 11。</p><h3>轻量运行</h3><p>程序定位为桌面常驻行情监控工具，不需要频繁打开网页查看行情。</p><h3>托盘驻留</h3><p>支持隐藏主窗口并在系统托盘后台运行。</p><h3>迷你浮窗</h3><p>可以将重要行情固定在桌面上。</p><h3>多行情支持</h3><p>同时支持黄金和自选股票。</p><h3>行情预警</h3><p>支持突破/跌破价格提醒。</p><h3>配置持久化</h3><p>用户配置保存在本地 AppData 目录。</p><hr><h1>21. 后续规划</h1><p>后续可以围绕以下方向继续完善：</p><ul><li><p>更多黄金数据源</p></li><li><p>更多股票市场</p></li><li><p>更多行情指标</p></li><li><p>自定义刷新频率</p></li><li><p>更丰富的价格预警条件</p></li><li><p>多种桌面浮窗样式</p></li><li><p>历史行情查询</p></li><li><p>行情数据缓存</p></li><li><p>更多 Windows 桌面交互</p></li><li><p>软件自动更新</p></li><li><p>多语言支持</p></li><li><p>深色 / 浅色主题优化</p></li></ul><hr><h1>22. 开源项目</h1><p>项目地址：</p><p><strong>GoldFlutter</strong></p><pre><code class="language-text">https://github.com/WangK1628/GoldFlutter
</code></pre><p>欢迎提交 Issue、Pull Request 或功能建议。</p><hr><h2>License</h2><p>本项目的具体许可证信息以仓库中的 License 文件为准。</p></body></html><!--EndFragment-->
</body>
</html>