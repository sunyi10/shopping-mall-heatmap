# 购物中心客流热力分析系统 - SPEC.md

## 1. Concept & Vision

一个专业的数据可视化大屏，展示购物中心的客流分布与人群特征。整体风格偏向深色科技感，强调数据的清晰呈现与交互的流畅性。系统模拟真实商场环境下的客流热力分布，为运营决策提供直观的数据支撑。

## 2. Design Language

### Aesthetic Direction
深色科技风大屏，参考商业智能Dashboard设计，强调数据层次与视觉焦点。

### Color Palette
- **Primary**: `#00D4FF` (科技蓝)
- **Secondary**: `#7B61FF` (紫色)
- **Accent**: `#00FF88` (绿色高亮)
- **Warning**: `#FFB800` (橙色)
- **Danger**: `#FF4757` (红色)
- **Background Dark**: `#0A0E17`
- **Background Card**: `#141B2D`
- **Background Lighter**: `#1E2942`
- **Text Primary**: `#FFFFFF`
- **Text Secondary**: `#8892B0`
- **Border**: `#2A3654`

### Typography
- **Headings**: "Noto Sans SC", sans-serif (中文优化)
- **Data/Numbers**: "DIN Alternate", "Orbitron", monospace
- **Body**: "Inter", sans-serif

### Motion Philosophy
- 数据更新使用淡入效果 (300ms ease-out)
- 卡片悬停微上浮 (translateY -2px)
- 热力图数据点脉动动画
- 数字计数滚动动画

## 3. Layout & Structure

```
+--------------------------------------------------+
|  HEADER: Logo + 系统标题 + API KEY配置入口        |
+--------------------------------------------------+
|  +----------------+  +-------------------------+ |
|  |   客流统计卡片   |  |                         | |
|  |   今日/实时     |  |      腾讯地图热力图      | |
|  +----------------+  |      (占据主要区域)      | |
|  +----------------+  |                         | |
|  |   人群画像卡片   |  +-------------------------+ |
|  |   年龄/性别分布  |                             |
|  +----------------+  +-------------------------+ |
|  +----------------+  |      客流明细表格        | |
|  |   楼层分布卡片   |  |      实时模拟数据       | |
|  +----------------+  +-------------------------+ |
+--------------------------------------------------+
```

## 4. Features & Interactions

### 4.1 API KEY配置
- 右上角设置图标点击弹出配置弹窗
- 输入框用于填写腾讯地图API KEY
- 保存后自动刷新地图
- KEY本地localStorage持久化
- 错误提示：KEY格式校验

### 4.2 热力图展示
- 基于腾讯地图JavaScript API GL
- 使用可视化库 `TMap.visualization.Heat`
- 支持2D/3D热力切换
- 鼠标悬停显示区域客流数据
- 楼层选择器切换不同楼层热力

### 4.3 人群画像
- **年龄分布**: 饼图展示 (18-25, 26-35, 36-45, 46-55, 55+)
- **性别比例**: 环形进度条
- **消费层次**: 高/中/低 占比条形图
- **到访频次**: 月均到访次数分布

### 4.4 客流明细模拟数据
- 实时更新的模拟客流数据表
- 列：时间戳、设备ID、区域、热力值、状态
- 每3秒刷新一条新数据
- 状态：正常/拥挤/稀疏

### 4.5 楼层选择器
- B1, F1, F2, F3, F4 共5个楼层
- 切换楼层刷新热力图数据

## 5. Component Inventory

### 5.1 Header
- 左侧Logo + 系统标题
- 右侧API KEY设置按钮（齿轮图标）

### 5.2 Stat Card
- 图标 + 数值 + 标签 + 趋势指示
- States: default, loading (skeleton), hover (glow effect)

### 5.3 Heatmap Container
- 腾讯地图全屏容器
- 楼层切换标签栏
- 2D/3D视图切换按钮

### 5.4 Profile Panel
- 年龄分布饼图 (Canvas)
- 性别环形进度
- 消费层次条形图

### 5.5 Data Table
- 表头固定
- 滚动显示最新数据
- 行hover高亮

### 5.6 Config Modal
- 半透明遮罩
- 居中卡片
- 输入框 + 保存/取消按钮

## 6. Technical Approach

### Framework
- 纯HTML + CSS + JavaScript (无框架依赖)
- 腾讯地图JavaScript API GL
- Canvas API 用于图表绘制

### External Resources
```
API:
- https://map.qq.com/api/gljs?v=1.exp&key={KEY}&libraries=visualization

Fonts:
- Google Fonts: Noto Sans SC, Inter
```

### Data Simulation
- 模拟购物中心中心点坐标 (如北京朝阳大悦城附近)
- 热力点数量: 50-100个/楼层
- 客流数据每3秒生成一条

### Storage
- localStorage: API KEY持久化
