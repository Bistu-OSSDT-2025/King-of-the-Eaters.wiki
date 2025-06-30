
## 📋 目录导航

- [[🏠 系统概述](https://github.com/Bistu-OSSDT-2025/King-of-the-Eaters/wiki/Home/_edit#-%E7%B3%BB%E7%BB%9F%E6%A6%82%E8%BF%B0)](#-系统概述)
- [[✨ 核心功能](https://github.com/Bistu-OSSDT-2025/King-of-the-Eaters/wiki/Home/_edit#-%E6%A0%B8%E5%BF%83%E5%8A%9F%E8%83%BD)](#-核心功能)
- [[👥 用户端功能](https://github.com/Bistu-OSSDT-2025/King-of-the-Eaters/wiki/Home/_edit#-%E7%94%A8%E6%88%B7%E7%AB%AF%E5%8A%9F%E8%83%BD)](#-用户端功能)
- [[🏪 商家端功能](https://github.com/Bistu-OSSDT-2025/King-of-the-Eaters/wiki/Home/_edit#-%E5%95%86%E5%AE%B6%E7%AB%AF%E5%8A%9F%E8%83%BD)](#-商家端功能)
- [[🔧 技术特性](https://github.com/Bistu-OSSDT-2025/King-of-the-Eaters/wiki/Home/_edit#-%E6%8A%80%E6%9C%AF%E7%89%B9%E6%80%A7)](#-技术特性)
- [[💾 数据存储](https://github.com/Bistu-OSSDT-2025/King-of-the-Eaters/wiki/Home/_edit#-%E6%95%B0%E6%8D%AE%E5%AD%98%E5%82%A8)](#-数据存储)
- [[🎨 界面设计](https://github.com/Bistu-OSSDT-2025/King-of-the-Eaters/wiki/Home/_edit#-%E7%95%8C%E9%9D%A2%E8%AE%BE%E8%AE%A1)](#-界面设计)
- [[📱 响应式支持](https://github.com/Bistu-OSSDT-2025/King-of-the-Eaters/wiki/Home/_edit#-%E5%93%8D%E5%BA%94%E5%BC%8F%E6%94%AF%E6%8C%81)](#-响应式支持)
- [[🚀 快速开始](https://github.com/Bistu-OSSDT-2025/King-of-the-Eaters/wiki/Home/_edit#-%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)](#-快速开始)
- [[❓ 常见问题](https://github.com/Bistu-OSSDT-2025/King-of-the-Eaters/wiki/Home/_edit#-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)](#-常见问题)

---

## 🏠 系统概述

King Of Eaters 是一个专为信科食堂设计的实时用餐统计系统，旨在帮助师生了解各窗口的用餐情况，优化用餐体验，减少排队等待时间。

### 🎯 系统目标

- **实时数据**：每分钟自动更新用餐统计数据
- **智能推荐**：基于用餐人数的窗口推荐系统
- **用户体验**：直观的界面设计和流畅的交互体验
- **商家支持**：为窗口商家提供管理和反馈平台

### 📈 系统优势

✅ **免安装免配置**：纯HTML+JS实现，打开即用  
✅ **实时数据更新**：每分钟自动刷新统计数据  
✅ **本地数据保存**：评论和收藏数据本地存储，刷新不丢失  
✅ **双端管理**：用户端和商家端功能完整分离  
✅ **响应式设计**：完美适配PC、平板、手机等设备  

---

## ✨ 核心功能

### 📊 实时统计面板

系统主页展示三个核心统计指标：

```javascript
// 统计数据结构
{
  totalPeople: "258人",     // 当前用餐总人数
  fiveMinPeople: "92人",    // 五分钟内新增人数
  oneMinPeople: "33人"      // 一分钟内新增人数
}
```

### 🏆 今日推荐窗口

根据用餐总人数自动生成TOP3推荐窗口：

- 🥇 **金牌窗口**：用餐人数最多
- 🥈 **银牌窗口**：用餐人数第二
- 🥉 **铜牌窗口**：用餐人数第三

### 🔍 智能搜索功能

- **实时搜索**：输入窗口名称即时过滤
- **高亮显示**：搜索关键词自动高亮
- **自动打开**：首个匹配结果自动展示详情

### 📱 拥挤度指示器

基于一分钟内刷卡人数的智能拥挤度计算：

| 人数范围 | 拥挤等级 | 显示样式 |
| -------- | -------- | -------- |
| 0-3人    | 🟢 空闲   | 绿色背景 |
| 4-6人    | 🟡 适中   | 橙色背景 |
| 7人以上  | 🔴 拥挤   | 红色背景 |

---

## 👥 用户端功能

### ❤️ 我常吃的

个性化收藏功能，支持收藏最多3个常用窗口：

```html
<!-- 收藏槽位结构 -->
<div class="favorite-slot">
  <div class="favorite-window">
    <div class="favorite-window-name">窗口名称</div>
    <div class="favorite-window-stats">今日总人数: 53人</div>
    <div class="favorite-congestion">拥挤程度</div>
  </div>
</div>
```

**功能特点：**

- 📌 最多收藏3个窗口
- 🔄 一键添加/移除
- 📊 实时显示收藏窗口统计
- 💾 本地存储，永久保存

### 📋 窗口详情页

点击任意窗口卡片查看详细信息：

**统计数据：**

- 五分钟内刷卡人数
- 一分钟内刷卡人数  
- 今日用餐总人数
- 当前拥挤程度

**趋势图表：**

```javascript
// 过去30分钟用餐趋势
const trendData = [
  { time: '25分钟前', count: 8 },
  { time: '20分钟前', count: 12 },
  { time: '15分钟前', count: 6 },
  { time: '10分钟前', count: 15 },
  { time: '5分钟前', count: 9 },
  { time: '当前', count: 7 }
];
```

### 💬 评论互动系统

**发表评论：**

- 输入昵称和评论内容
- 自动记录发表日期
- 支持商家回复功能

**评论管理：**

- 作者可删除自己的评论
- 评论按时间倒序排列
- 商家回复高亮显示

```javascript
// 评论数据结构
const comment = {
  id: 1,
  author: "美食达人",
  content: "非常好吃，强烈推荐！",
  date: "2025-6-30",
  reply: "感谢您的支持，我们会继续努力！" // 商家回复
};
```

### 📢 今日公告

展示所有窗口的商家公告：

- 🏪 窗口名称标识
- 📅 发布日期显示
- 📝 公告内容展示

---

## 🏪 商家端功能

### 🔐 商家登录

点击右上角"商家端"切换到管理界面，选择对应窗口进行管理。

### 📊 数据面板

**统计信息：**

- 今日总服务人次
- 用户评分（4.5-5.0星）
- 实时数据更新

### 📝 公告管理

**发布公告：**

```html
<textarea id="merchantNotice" placeholder="请输入今日特惠、新品推荐等信息..."></textarea>
<button class="btn merchant">发布公告</button>
<button class="btn" style="background: var(--secondary)">删除公告</button>
```

**功能特点：**

- ✏️ 富文本公告编辑
- 📤 一键发布到用户端
- 🗑️ 快速删除过期公告
- 💾 自动保存到本地

### 💬 评论管理

**待处理评论：**

- 显示未回复评论数量
- 点击评论自动填充回复框
- 提交回复后更新到用户端

**回复流程：**

1. 选择待回复评论
2. 输入回复内容
3. 点击"提交回复"
4. 用户端实时显示商家回复

---

## 🔧 技术特性

### 🎭 Magic 模式

独特的拖拽排序功能：

```javascript
// 初始化拖拽功能
this.sortableInstance = new Sortable(this.foodCourt, {
  animation: 350,
  easing: "cubic-bezier(0.175, 0.885, 0.32, 1.275)",
  ghostClass: "sortable-ghost",
  chosenClass: "sortable-chosen"
});
```

**Magic模式特点：**

- 🎨 彩虹边框特效
- 🤏 卡片拖拽排序
- 🎪 果冻质感动画
- 💾 排序结果自动保存

### 🔄 数据更新机制

**自动更新：**

```javascript
// 每分钟更新一次数据
setInterval(() => this.simulateDataUpdate(), 60000);
```

**更新内容：**

- 随机生成新的用餐人数
- 重新计算拥挤程度
- 更新总人数统计
- 刷新界面显示

### 🎨 主题色彩系统

```css
:root {
  --primary: #FF7F00;        /* 橙色唤起食欲 */
  --secondary: #FF6347;      /* 番茄红 */
  --success: #2ecc71;        /* 成功绿 */
  --warning: #f39c12;        /* 警告橙 */
  --merchant: #9b59b6;       /* 商家紫 */
}
```

---

## 💾 数据存储

### 🗄️ LocalStorage 架构

系统使用浏览器本地存储保存用户数据：

```javascript
// 存储键值配置
const storageKeys = {
  windowsData: 'canteen_windows_data',      // 窗口数据
  cardOrder: 'canteen_windows_order',       // 卡片排序
  myFavorites: 'canteen_my_favorites',      // 我常吃的
  authorName: 'comment_author_name'         // 用户昵称
};
```

### 💿 数据结构

**窗口数据结构：**

```javascript
const windowData = {
  id: 1,
  name: "西式简餐",
  fiveMin: "13人",
  oneMin: "5人", 
  total: "53人",
  totalValue: 53,
  image: "linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%)",
  congestion: "medium",
  favorite: false,
  comments: [],
  merchantNotice: "今日特惠信息"
};
```

### 🔒 数据安全

- ✅ 本地存储，无需网络传输
- ✅ 数据备份和恢复机制
- ✅ 异常处理和错误恢复
- ✅ 用户隐私保护

---

## 🎨 界面设计

### 🌈 视觉效果

**背景特效：**

- 渐变色背景
- 浮动模糊元素
- 毛玻璃效果（backdrop-filter）

**动画效果：**

- 卡片悬停动画
- 数据更新脉冲效果
- 模态框淡入淡出
- 按钮交互反馈

### 🎯 用户体验

**交互设计：**

- 直观的图标语言
- 清晰的操作反馈
- 流畅的页面切换
- 智能的错误提示

**可访问性：**

- 语义化HTML结构
- 合理的颜色对比度
- 键盘导航支持
- 屏幕阅读器兼容

---

## 📱 响应式支持

### 💻 桌面端 (≥992px)

- 多列卡片布局
- 完整功能展示
- 悬停效果丰富
- Magic模式拖拽

### 📟 平板端 (768px-991px)

- 双列卡片布局
- 适中的间距设计
- 触摸友好的按钮

### 📱 手机端 (<768px)

```css
@media (max-width: 768px) {
  .food-court {
    grid-template-columns: 1fr;  /* 单列布局 */
  }
  
  .role-switcher {
    position: relative;          /* 角色切换调整 */
    width: 90%;
  }
  
  .bg-blur-element {
    display: none;               /* 隐藏背景特效 */
  }
}
```

**移动端优化：**

- 单列卡片布局
- 更大的触摸目标
- 简化的动画效果
- 优化的导航结构

---

## 🚀 快速开始

### 📥 部署步骤

1. **下载文件**

	```bash
	# 下载HTML文件到本地
	wget demo15.html
	```

2. **打开系统**

	```bash
	# 使用浏览器打开
	open demo15.html
	# 或双击文件直接打开
	```

3. **功能体验**

	- 🔍 尝试搜索窗口名称
	- ❤️ 添加常吃窗口收藏
	- 💬 发表评论互动
	- 🏪 切换到商家端管理

### ⚙️ 配置说明

**默认数据：**
系统内置5个示例窗口：

- 西式简餐
- 武圣羊汤  
- 醉面
- 张亮麻辣烫
- 杂粮煎饼

**自定义数据：**

```javascript
// 修改 getDefaultData() 方法添加新窗口
{
  id: 6,
  name: "新窗口名称",
  fiveMin: "10人",
  oneMin: "3人", 
  total: "45人",
  totalValue: 45,
  image: "linear-gradient(135deg, #颜色1, #颜色2)",
  congestion: "low",
  favorite: false,
  comments: [],
  merchantNotice: ""
}
```

### 🔧 环境要求

**浏览器支持：**

- ✅ Chrome 80+
- ✅ Firefox 75+
- ✅ Safari 13+
- ✅ Edge 80+

**依赖库：**

- Font Awesome 6.4.0 (图标)
- SortableJS 1.15.0 (拖拽排序)

---

## ❓ 常见问题

### ❗ 数据问题

**Q: 刷新页面后数据丢失怎么办？**
A: 系统使用localStorage自动保存，正常情况下数据不会丢失。如果遇到问题，检查浏览器是否禁用了本地存储。

**Q: 如何重置所有数据？**
A: 打开浏览器开发者工具，在Console中输入：

```javascript
localStorage.clear();
location.reload();
```

### 🎨 界面问题

**Q: Magic模式无法拖拽怎么办？**
A: 确保SortableJS库正常加载，检查网络连接和CDN可用性。

**Q: 移动端显示异常怎么办？**
A: 检查浏览器缩放比例，建议使用100%缩放。清除浏览器缓存后重新加载。

### 💬 功能问题

**Q: 商家端无法切换窗口？**
A: 确保至少有一个窗口数据存在，尝试刷新页面重新初始化。

**Q: 评论无法删除？**
A: 只有评论作者本人可以删除评论，系统通过昵称识别用户身份。

### 🔧 技术问题

**Q: 系统兼容性如何？**
A: 支持现代浏览器，不支持IE。建议使用Chrome、Firefox、Safari或Edge最新版本。

**Q: 可以部署到服务器吗？**
A: 可以，系统为纯静态文件，可部署到任何Web服务器或CDN。

---

## 📞 技术支持

如果您在使用过程中遇到问题，可以通过以下方式获取帮助：

- 📧 **邮件支持**：[system@canteen.edu](mailto:system@canteen.edu)
- 💬 **在线客服**：系统内置评论功能
- 📖 **文档更新**：关注本Wiki页面更新

---

**© 2025 King Of Eaters 信科食堂用餐统计系统. 保留所有权利.**

> 🌟 **持续优化中** | 📱 **移动优先** | 🔒 **数据安全** | 🚀 **性能卓越**