# Misasi - Creative Director & Growth Strategist Portfolio

一个现代化的个人作品集网站，展示从新媒体内容生产到客资转化的完整营销能力。

## 🎨 设计特点

### 视觉设计
- **配色方案**：深绿 (#1B5E20) + 白色 + 金色点缀，简洁大气
- **排版**：极简现代风格，大面积留白突出内容
- **动效**：平滑滚动、悬停交互、Blob 动画等微交互

### 功能特性
- ✨ **中英双语切换**：一键切换中文/English
- 🎯 **作品集筛选**：按类别（短视频、内容运营、营销策划）快速筛选
- 📱 **完全响应式**：完美适配桌面、平板、手机设备
- ♿ **无障碍设计**：语义化 HTML、ARIA 标签支持
- ⚡ **高性能**：轻量级代码、快速加载

## 📁 文件结构

```
portfolio/
├── index.html          # 主页面（结构 + 标签）
├── styles.css          # 样式表（绿色主题 + 响应式）
├── script.js           # 交互脚本（语言切换、筛选、动效）
└── README.md           # 本文件
```

## 🚀 快速开始

### 本地预览
1. 克隆仓库
```bash
git clone https://github.com/misasi99/portfolio.git
cd portfolio
```

2. 用浏览器打开 `index.html`
```bash
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

或者用 Python 启动本地服务器：
```bash
# Python 3
python -m http.server 8000

# 然后访问 http://localhost:8000
```

### 在线发布（GitHub Pages）
1. 确保仓库是 Public
2. 进入 Settings → Pages
3. 选择 "Deploy from a branch"
4. 选择 main 分支
5. 保存，网站会自动部署到 `https://misasi99.github.io/portfolio`

## 🎯 网站结构

### 1. 导航栏 (Hero Navigation)
- 固定顶部，模糊背景
- 中英双语导航链接
- 语言切换按钮

### 2. Hero 区域 (首屏)
- 品牌标语："创意驱动，增长赋能"
- 岗位定位：新媒体营销创意总监
- 两个行动按钮：浏览作品 / 联系我
- 动画 Blob 形状

### 3. 关于区域 (About)
- 专业背景介绍
- 6 个核心技能标签
- 3 个数据统计（经验年数、项目数、内容触达）

### 4. 作品集区域 (Portfolio)
- 作品分类筛选（全部、短视频、内容运营、营销策划）
- 6 个作品卡片展示
- 悬停动效、渐变色背景

### 5. 案例研究区域 (Case Studies)
- 3 个完整案例分析
- 挑战 → 方案 → 成果的逻辑清晰展现

### 6. 联系区域 (Contact)
- 3 种联系方式（邮箱、电话、社交媒体）
- 联系表单

### 7. 页脚 (Footer)
- 版权信息

## 🎨 配色方案

| 元素 | 颜色值 | 用途 |
|------|--------|------|
| 主色 | #1B5E20 | 品牌色、按钮、链接 |
| 浅绿 | #2E7D32 | 悬停状态、渐变 |
| 金色 | #FFD54F | 强调色、点缀 |
| 背景 | #F5F9F7 | 轻背景区域 |
| 深灰 | #1A1A1A | 主文字 |
| 浅灰 | #666666 | 辅助文字 |

## 📝 如何自定义

### 修改个人信息
编辑 `index.html`，查找并替换以下内容：
- `misasi@126.com` → 你的邮箱
- `18476699797` → 你的电话
- 作品描述、统计数据等

### 修改颜色主题
编辑 `styles.css`，修改 `:root` 中的 CSS 变量：
```css
:root {
    --primary-color: #1B5E20;      /* 改为你喜欢的绿色 */
    --primary-light: #2E7D32;
    --accent-color: #FFD54F;       /* 改为其他点缀色 */
    /* ... 其他颜色 ... */
}
```

### 添加更多作品
在 `index.html` 的 `.portfolio-grid` 中复制一个 `.portfolio-card` 块，修改：
```html
<div class="portfolio-card" data-category="video">  <!-- 改为 video/content/strategy -->
    <div class="card-image" style="background: ...;"></div>  <!-- 改为你的作品背景 -->
    <h3>你的作品标题</h3>
    <p class="card-desc">你的作品描述</p>
</div>
```

### 添加新的多语言词条
编辑 `script.js`，在 `translations` 对象中添加：
```javascript
'your_key': 'Chinese text',  // zh-CN
'your_key': 'English text',  // en-US
```

然后在 HTML 中使用 `data-i18n="your_key"`

## 📱 响应式断点

- **桌面**：1200px+
- **平板**：768px - 1199px
- **手机**：< 768px

## 🔗 社交媒体链接

编辑 `index.html` 中的联系区域，更新以下链接：
```html
<a href="https://xiaohongshu.com/user/你的ID" target="_blank">小红书</a>
<a href="https://douyin.com/user/你的ID" target="_blank">抖音</a>
<a href="微信二维码链接" target="_blank">微信</a>
```

## 🌐 部署建议

### GitHub Pages（推荐，免费）
```bash
git push origin main
# Settings → Pages → Deploy from main branch
```

### 自定义域名
1. 在仓库根目录创建 `CNAME` 文件，内容为你的域名
2. 在域名提供商配置 DNS CNAME 指向 `misasi99.github.io`

### Vercel / Netlify（更多功能）
- 关联 GitHub 仓库
- 自动部署
- 免费 HTTPS

## 🚀 后续优化建议

- [ ] 添加项目详情页面
- [ ] 集成表单提交到邮箱服务（FormSubmit、Netlify Forms）
- [ ] 添加深色模式
- [ ] 优化 SEO（Meta 标签、Schema 结构化数据）
- [ ] 添加统计追踪（Google Analytics）
- [ ] 图片优化与懒加载
- [ ] 添加博客模块
- [ ] 集成评论系统

## 📞 联系信息

- **邮箱**: misasi@126.com
- **电话**: 18476699797
- **岗位**: Creative Director & Growth Strategist

## 📄 许可证

MIT License - 随意使用和修改

---

**最后更新**: 2024年6月
**版本**: 1.0.0
