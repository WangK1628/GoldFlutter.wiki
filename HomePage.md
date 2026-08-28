<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Gold Monitor</h1><h2>GoldFlutter</h2><p><strong>Gold Monitor</strong> 是一款基于 Flutter 构建的 Windows 桌面行情监控工具。</p><p>项目主要用于实时查看黄金行情、自选股票行情以及相关价格变化，并针对 Windows 桌面环境提供系统托盘、迷你浮窗、价格预警、开机启动等能力。</p><h2>核心功能</h2><ul><li><p>黄金实时行情</p></li><li><p>国内 / 国际黄金价格</p></li><li><p>品牌黄金价格</p></li><li><p>银行黄金价格</p></li><li><p>1H / 6H / 24H 黄金走势</p></li><li><p>黄金一句话行情</p></li><li><p>自选股票</p></li><li><p>股票详情</p></li><li><p>股票分时行情</p></li><li><p>行情数据表格</p></li><li><p>系统托盘</p></li><li><p>迷你浮窗</p></li><li><p>开机启动</p></li><li><p>窗口模式切换</p></li><li><p>价格突破 / 跌破提醒</p></li><li><p>声音 / 通知 / 弹窗提醒</p></li><li><p>本地配置持久化</p></li><li><p>Windows Release 发布</p></li></ul><h2>技术栈</h2>
类型 | 技术
-- | --
Framework | Flutter
Platform | Windows
UI | Fluent UI
State Management | Riverpod
Network | Dio
Chart | fl_chart
Window | window_manager
Tray | tray_manager
Startup | launch_at_startup
Windows API | win32
FFI | ffi

<h2>当前版本</h2><pre><code class="language-text">3.1.0+1
</code></pre><h2>项目结构</h2><pre><code class="language-text">lib/
├── app/
├── core/
├── data/
├── models/
├── providers/
├── services/
├── ui/
├── utils/
└── main.dart
</code></pre><h2>快速运行</h2><pre><code class="language-bash">flutter pub get
flutter run -d windows
</code></pre><h2>Release</h2><pre><code class="language-powershell">flutter clean
powershell -ExecutionPolicy Bypass -File scripts\build_release.ps1
</code></pre><h2>项目地址</h2><p><a href="https://github.com/WangK1628/GoldFlutter">https://github.com/WangK1628/GoldFlutter</a></p><hr><blockquote><p>Gold Monitor 的目标是打造一个轻量、稳定、常驻桌面的行情监控工具。</p></blockquote></body></html><!--EndFragment-->
</body>
</html>