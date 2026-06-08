# HUGO Portfolio - Code Wiki

## 📋 目录

- [项目概述](#项目概述)
- [技术架构](#技术架构)
- [目录结构](#目录结构)
- [核心模块](#核心模块)
- [页面说明](#页面说明)
- [数据结构](#数据结构)
- [样式系统](#样式系统)
- [JavaScript功能](#javascript功能)
- [依赖关系](#依赖关系)
- [部署方式](#部署方式)
- [开发指南](#开发指南)

---

## 项目概述

### 基本信息

- **项目名称**: HUGO Portfolio
- **项目类型**: 个人作品集网站
- **设计师**: 冯江威 (HUGO)
- **项目描述**: 品牌设计师作品展示网站，展示教育品牌、汽车品牌、电商品牌、AIGC创意等多个领域的设计作品
- **在线地址**: https://20220930fjw-web.github.io/limoo-/

### 核心特性

- ✅ 纯静态网站，无需服务器端渲染
- ✅ 响应式设计，支持桌面、平板、手机三端
- ✅ 动态主题色系统，根据作品图片自动提取主题色
- ✅ 作品分类筛选系统
- ✅ 图片Lightbox查看器（支持缩放、拖拽）
- ✅ 平滑滚动动画和交互效果
- ✅ 移动端菜单适配

---

## 技术架构

### 技术栈

| 类别 | 技术 | 版本/说明 |
|------|------|-----------|
| **前端框架** | 原生JavaScript | 无框架依赖 |
| **样式** | CSS3 | CSS变量、Flexbox、Grid |
| **字体** | Google Fonts | Space Grotesk, Noto Sans SC, Playfair Display |
| **颜色提取** | ColorThief | 用于动态主题色提取 |
| **部署** | GitHub Pages | 静态网站托管 |
| **版本控制** | Git | GitHub仓库管理 |

### 架构图

```
┌─────────────────────────────────────────────────────────┐
│                    用户浏览器                            │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                  HTML页面层                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │ index    │  │ projects │  │ detail   │  ...         │
│  └──────────┘  └──────────┘  └──────────┘              │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                  样式层 (CSS)                            │
│  ┌──────────────────┐  ┌──────────────────┐            │
│  │   common.css     │  │  页面内联样式    │            │
│  │  (全局样式)      │  │  (页面特定)      │            │
│  └──────────────────┘  └──────────────────┘            │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                  脚本层 (JavaScript)                     │
│  ┌──────────────────┐  ┌──────────────────┐            │
│  │   common.js      │  │  页面脚本        │            │
│  │  (公共功能)      │  │  (页面逻辑)      │            │
│  └──────────────────┘  └──────────────────┘            │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                  数据层                                  │
│  ┌──────────────────────────────────────────┐          │
│  │  projectsData (项目数据对象)              │          │
│  │  categoryData (分类数据对象)              │          │
│  └──────────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                  静态资源层                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │  images  │  │  fonts   │  │  icons   │              │
│  └──────────┘  └──────────┘  └──────────┘              │
└─────────────────────────────────────────────────────────┘
```

---

## 目录结构

```
/workspace/
│
├── index.html                    # 首页
├── about.html                    # 关于我页面
├── projects.html                 # 作品集页面
├── project-detail.html           # 项目详情页
├── services.html                 # 服务页面
├── blog.html                     # 博客页面
├── index_backup_orb.html         # 首页备份文件
│
├── assets/                       # 静态资源目录
│   ├── css/
│   │   └── common.css            # 全局样式文件
│   │
│   ├── js/
│   │   └── common.js             # 全局脚本文件
│   │
│   ├── auto/                     # 汽车品牌项目图片
│   │   ├── profilm-*.jpg         # 浦诺菲品牌图片
│   │   └── *.jpg                 # 其他汽车项目图片
│   │
│   ├── edu/                      # 教育品牌项目图片
│   │   ├── youman-ip/            # U仔IP形象图片
│   │   ├── youman-vi/            # 优漫VI手册图片
│   │   └── *.jpg                 # 其他教育项目图片
│   │
│   ├── ecom/                     # 电商项目图片
│   │   └── *.jpg                 # 电商视觉设计图片
│   │
│   ├── other/                    # 其他项目图片
│   │   └── *.jpg                 # 创意概念视觉图片
│   │
│   ├── avatar.jpg                # 设计师头像
│   ├── entry-*.png               # 作品入口封面图
│   ├── logo.mp4                  # Logo动画视频
│   └── showcase-*.jpg            # 展示图片
│
├── .trae/                        # 项目文档目录
│   └── documents/
│       ├── about-page-content-update.md    # 关于页更新计划
│       ├── dynamic-theme-color-plan.md     # 动态主题色方案
│       └── 二级页面开发计划.md              # 页面开发计划
│
├── .gitignore                    # Git忽略配置
├── deploy.bat                    # 一键部署脚本
└── resume_content.txt            # 简历内容备份
```

---

## 核心模块

### 1. 导航系统模块

**文件位置**: 所有HTML页面

**功能描述**:
- 固定顶部导航栏
- 滚动时背景模糊效果
- 移动端汉堡菜单
- 当前页面高亮显示

**关键代码**:
```javascript
// 导航栏滚动效果
const navbar = document.getElementById('navbar');
window.addEventListener('scroll', () => {
    if (window.scrollY > 60) {
        navbar.classList.add('scrolled');
    } else {
        navbar.classList.remove('scrolled');
    }
});
```

**CSS类**:
- `.nav` - 导航栏容器
- `.nav.scrolled` - 滚动状态
- `.nav-links` - 导航链接列表
- `.mobile-menu` - 移动端菜单

---

### 2. 作品展示系统模块

**文件位置**: `projects.html`, `project-detail.html`

**功能描述**:
- 分类筛选功能
- 动态渲染项目卡片
- 项目详情页展示
- 相关项目推荐

**数据结构**:
```javascript
const projectsData = {
    'youman-brand': {
        title: '优漫教育｜教育品牌全案',
        category: 'edu',
        categoryName: '教育品牌',
        client: '优漫教育',
        year: '2024',
        role: '品牌设计师',
        description: '项目描述...',
        images: ['path/to/image1.jpg', 'path/to/image2.jpg'],
        highlights: ['亮点1', '亮点2'],
        galleryType: 'grid' // 或 'longform'
    },
    // ... 更多项目
};
```

**分类系统**:
```javascript
const categoryData = {
    edu: {
        name: '教育品牌全案',
        subCategories: [
            { id: 'edu-brand', name: '品牌升级全案', count: 5 },
            { id: 'edu-ip', name: 'IP形象设计', count: 4 },
            // ...
        ],
        projects: [/* 项目数组 */]
    },
    auto: { /* 汽车品牌 */ },
    ecom: { /* 电商品牌 */ },
    creative: { /* 创意视觉 */ }
};
```

---

### 3. 动态主题色系统模块

**文件位置**: `project-detail.html`

**功能描述**:
- 从项目封面图提取主色调
- 自动生成互补色作为强调色
- 动态应用到页面UI元素
- 提取失败时使用默认颜色

**核心函数**:
```javascript
async function applyDynamicTheme(imageUrl) {
    // 1. 加载图片
    const img = new Image();
    img.crossOrigin = 'Anonymous';
    await new Promise((resolve, reject) => {
        img.onload = resolve;
        img.onerror = reject;
        img.src = imageUrl;
    });
    
    // 2. 使用ColorThief提取颜色
    const colorThief = new ColorThief();
    const dominantColor = colorThief.getColor(img);
    const palette = colorThief.getPalette(img, 5);
    
    // 3. 计算互补色
    const accentRgb = getComplementaryColor(dominantColor);
    
    // 4. 应用到CSS变量
    document.documentElement.style.setProperty('--theme-primary', primaryHex);
    document.documentElement.style.setProperty('--theme-accent', accentHex);
}
```

**CSS变量系统**:
```css
:root {
    --theme-primary: #4DBCCA;           /* 主色调 */
    --theme-primary-rgb: 77, 188, 202;  /* RGB格式 */
    --theme-secondary: #4ECDC4;         /* 辅助色 */
    --theme-accent: #FF9944;            /* 强调色（互补色）*/
    --theme-bg-primary: #0a0a0f;        /* 主背景色 */
    --theme-text-primary: #ffffff;      /* 主文字色 */
}
```

---

### 4. Lightbox图片查看器模块

**文件位置**: `project-detail.html`

**功能描述**:
- 全屏图片查看
- 滚轮缩放（0.5x - 5x）
- 拖拽移动
- ESC键关闭
- 点击背景关闭

**交互实现**:
```javascript
// 滚轮缩放
lightbox.addEventListener('wheel', (e) => {
    e.preventDefault();
    const delta = e.deltaY > 0 ? 0.9 : 1.1;
    const newScale = Math.min(Math.max(currentScale * delta, 0.5), 5);
    // 更新缩放和位置...
});

// 拖拽移动
lightbox.addEventListener('mousedown', (e) => {
    if (currentScale > 1) {
        isDragging = true;
        startX = e.clientX - translateX;
        startY = e.clientY - translateY;
    }
});
```

---

### 5. 动画与交互模块

**文件位置**: `assets/js/common.js`

**功能描述**:
- 滚动显示动画（Reveal Animation）
- 光标跟随光晕效果
- 平滑滚动
- 导航栏滚动效果

**滚动显示动画**:
```javascript
const revealElements = document.querySelectorAll('.reveal');
const revealObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add('visible');
        }
    });
}, {
    threshold: 0.1,
    rootMargin: '0px 0px -50px 0px'
});

revealElements.forEach(el => revealObserver.observe(el));
```

**光标光晕效果**:
```javascript
const cursorGlow = document.getElementById('cursorGlow');
document.addEventListener('mousemove', (e) => {
    cursorGlow.style.left = e.clientX + 'px';
    cursorGlow.style.top = e.clientY + 'px';
});
```

---

## 页面说明

### 1. 首页 (index.html)

**主要功能**:
- Hero封面展示
- 关于我简介
- 项目领域统计
- 作品四大入口
- 联系方式

**特色功能**:
- Hero网格交互背景
- 分类统计卡片
- 作品入口卡片悬停效果

**关键代码段**:
```javascript
// Hero网格交互
const heroGrid = document.getElementById('heroGrid');
const cols = 32, rows = 20;
// 创建网格单元格
for (let i = 0; i < cols * rows; i++) {
    const cell = document.createElement('div');
    cell.className = 'hero-grid-cell';
    heroGrid.appendChild(cell);
}
// 鼠标移动时点亮附近单元格
heroCover.addEventListener('mousemove', handleMouseMove);
```

---

### 2. 作品集页面 (projects.html)

**主要功能**:
- 主分类导航（教育、汽车、电商、创意）
- 子分类筛选
- 项目卡片网格展示
- 项目数量统计

**渲染流程**:
```javascript
function init() {
    // 1. 检查URL参数
    const catParam = urlParams.get('cat');
    
    // 2. 设置当前分类
    currentMainCategory = catParam || 'edu';
    
    // 3. 渲染子分类
    renderSubCategories(currentMainCategory);
    
    // 4. 渲染项目列表
    renderProjects(currentMainCategory);
    
    // 5. 绑定分类切换事件
    mainCategoryNav.querySelectorAll('.main-cat-btn').forEach(btn => {
        btn.addEventListener('click', () => {
            // 切换分类并更新URL
        });
    });
}
```

---

### 3. 项目详情页 (project-detail.html)

**主要功能**:
- 项目信息展示
- 作品画廊（网格/长图）
- 设计亮点列表
- 相关项目推荐
- 上一个/下一个导航

**渲染逻辑**:
```javascript
function renderProject() {
    const id = getUrlParam('id') || 'youman-brand';
    const project = projectsData[id];
    
    // 渲染页面内容
    let contentHTML = renderRegularProjectPage(project, id);
    
    // 添加相关项目
    contentHTML += renderRelatedProjects(id, project.category);
    
    // 添加上下导航
    contentHTML += renderPrevNext(id);
    
    // 应用动态主题色
    applyDynamicTheme(project.images[0]);
}
```

---

### 4. 关于我页面 (about.html)

**主要功能**:
- 个人信息展示
- 工作经历时间线
- 教育背景
- 项目领域统计
- 设计理念
- 技能展示

**特色功能**:
- 浮动标签动画
- 技能进度条动画
- 时间线设计

---

### 5. 服务页面 (services.html)

**主要功能**:
- 服务项目列表
- 工作流程展示
- FAQ问答
- 联系CTA

**服务类型**:
1. 品牌视觉设计
2. IP形象设计
3. 新媒体设计
4. 电商视觉设计
5. AIGC设计应用
6. 品牌策略策划

---

### 6. 博客页面 (blog.html)

**主要功能**:
- 文章分类筛选
- 精选文章展示
- 文章卡片网格
- 邮箱订阅功能

**文章分类**:
- 设计教程
- 行业见解
- AIGC

---

## 数据结构

### 项目数据对象 (projectsData)

```javascript
{
    projectId: {
        title: String,              // 项目标题
        category: String,           // 主分类ID (edu/auto/ecom/other)
        categoryName: String,       // 分类显示名称
        client: String,             // 客户名称
        year: String,               // 完成年份
        role: String,               // 设计师角色
        description: String,        // 项目描述
        images: Array<String>,      // 图片路径数组
        highlights: Array<String>,  // 设计亮点数组
        galleryType: String         // 画廊类型: 'grid' | 'longform'
    }
}
```

### 分类数据对象 (categoryData)

```javascript
{
    categoryId: {
        name: String,               // 分类名称
        subCategories: [            // 子分类数组
            {
                id: String,         // 子分类ID
                name: String,       // 子分类名称
                count: Number       // 项目数量
            }
        ],
        projects: Array             // 项目数组
    }
}
```

### 当前项目统计

| 分类 | 项目数 | 说明 |
|------|--------|------|
| 教育品牌 | 24项 | 品牌VI、IP形象、新媒体设计 |
| 汽车品牌 | 12项 | 产品视觉、营销物料设计 |
| 美妆护肤 | 7项 | 电商视觉、详情页优化 |
| 科技智能 | 8项 | 品牌全案、设计管理 |
| 其他项目 | 15项 | 多行业品牌推广、IP策划 |
| **总计** | **66项** | |

---

## 样式系统

### CSS变量定义

```css
:root {
    /* 背景色系 */
    --bg-primary: #0a0a0f;          /* 主背景 */
    --bg-secondary: #12121a;        /* 次背景 */
    --bg-card: #1a1a28;             /* 卡片背景 */
    --bg-card-hover: #222236;       /* 卡片悬停背景 */
    
    /* 文字色系 */
    --text-primary: #f0f0f5;        /* 主文字 */
    --text-secondary: #9898b0;      /* 次文字 */
    --text-muted: #5a5a78;          /* 弱化文字 */
    
    /* 强调色系 */
    --accent-magenta: #e945a0;      /* 品红 */
    --accent-cyan: #4ecdc4;         /* 青色 */
    --accent-purple: #8b5cf6;       /* 紫色 */
    --accent-orange: #f59e0b;       /* 橙色 */
    
    /* 渐变 */
    --gradient-main: linear-gradient(135deg, #e945a0, #8b5cf6, #4ecdc4);
    --gradient-dark: linear-gradient(180deg, #0a0a0f 0%, #12121a 100%);
    --gradient-card: linear-gradient(145deg, rgba(139,92,246,0.08), rgba(78,205,196,0.05));
    
    /* 字体 */
    --font-display: 'Space Grotesk', 'Noto Sans SC', sans-serif;
    --font-body: 'Noto Sans SC', 'Space Grotesk', sans-serif;
    --font-serif: 'Playfair Display', serif;
    
    /* 圆角 */
    --radius-sm: 8px;
    --radius-md: 16px;
    --radius-lg: 24px;
    
    /* 阴影 */
    --shadow-glow: 0 0 60px rgba(233, 69, 160, 0.15);
    
    /* 过渡 */
    --transition: all 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
```

### 响应式断点

```css
/* 大屏幕 */
@media (min-width: 1025px) { }

/* 平板 */
@media (max-width: 1024px) { }

/* 手机 */
@media (max-width: 768px) { }

/* 小屏手机 */
@media (max-width: 480px) { }
```

### 常用CSS类

| 类名 | 用途 |
|------|------|
| `.reveal` | 滚动显示动画元素 |
| `.reveal.visible` | 已显示状态 |
| `.btn-primary` | 主要按钮 |
| `.btn-secondary` | 次要按钮 |
| `.card` | 通用卡片 |
| `.portfolio-card` | 作品卡片 |
| `.section` | 页面区块 |
| `.noise-overlay` | 噪点纹理层 |
| `.cursor-glow` | 光标光晕 |

---

## JavaScript功能

### 公共函数 (common.js)

#### 1. URL参数获取
```javascript
function getUrlParam(param) {
    const urlParams = new URLSearchParams(window.location.search);
    return urlParams.get(param);
}
```

#### 2. 平滑滚动
```javascript
function smoothScrollTo(selector, offset = 80) {
    const target = document.querySelector(selector);
    if (target) {
        const top = target.getBoundingClientRect().top + window.pageYOffset - offset;
        window.scrollTo({ top, behavior: 'smooth' });
    }
}
```

#### 3. 日期格式化
```javascript
function formatDate(date) {
    const d = new Date(date);
    return `${d.getFullYear()}年${d.getMonth() + 1}月${d.getDate()}日`;
}
```

#### 4. 防抖函数
```javascript
function debounce(func, wait = 100) {
    let timeout;
    return function executedFunction(...args) {
        const later = () => {
            clearTimeout(timeout);
            func(...args);
        };
        clearTimeout(timeout);
        timeout = setTimeout(later, wait);
    };
}
```

#### 5. 作品筛选初始化
```javascript
function initPortfolioFilter() {
    const filterBtns = document.querySelectorAll('.filter-btn');
    const portfolioCards = document.querySelectorAll('.portfolio-card');
    
    filterBtns.forEach(btn => {
        btn.addEventListener('click', () => {
            // 更新激活状态
            // 筛选显示卡片
            // 添加过渡动画
        });
    });
}
```

### 页面特定功能

#### project-detail.html

**动态主题色应用**:
```javascript
async function applyDynamicTheme(imageUrl) {
    // 提取主色调
    // 计算互补色
    // 应用CSS变量
}
```

**Lightbox控制**:
```javascript
function openLightbox(src) { }
function closeLightbox() { }
// 滚轮缩放
// 拖拽移动
// 键盘事件
```

#### projects.html

**分类渲染**:
```javascript
function renderSubCategories(mainCat) { }
function renderProjects(mainCat, subCat) { }
```

#### blog.html

**订阅处理**:
```javascript
function handleSubscribe() {
    // 验证邮箱
    // 显示成功消息
}
```

---

## 依赖关系

### 文件依赖图

```
index.html
├── assets/css/common.css
├── assets/js/common.js
└── assets/*.{jpg,png,mp4}

projects.html
├── assets/css/common.css
├── assets/js/common.js
└── assets/*.{jpg,png}

project-detail.html
├── CDN: colorthief@2.4.0
├── 内联样式
├── 内联脚本
└── assets/*.{jpg,png}

about.html
├── assets/css/common.css
├── assets/js/common.js
└── assets/*.{jpg,png}

services.html
├── assets/css/common.css
├── assets/js/common.js
└── assets/*.{jpg,png}

blog.html
├── assets/css/common.css
├── assets/js/common.js
└── assets/*.{jpg,png}
```

### 外部依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| Space Grotesk | fonts.loli.net | 显示字体 |
| Noto Sans SC | fonts.loli.net | 中文正文字体 |
| Playfair Display | fonts.loli.net | 衬线装饰字体 |
| ColorThief | cdn.jsdelivr.net | 图片颜色提取 |

### 模块依赖关系

```
common.js (公共模块)
    ↓
各页面脚本 (页面模块)
    ├── 导航控制
    ├── 滚动动画
    ├── 筛选功能
    └── 特定功能

common.css (公共样式)
    ↓
各页面内联样式 (页面样式)
    ├── 页面布局
    ├── 组件样式
    └── 响应式适配
```

---

## 部署方式

### GitHub Pages部署

**部署脚本** (`deploy.bat`):
```batch
@echo off
chcp 65001 >nul

cd /d "项目路径"

echo [1/3] 检查文件状态...
git status --short

echo [2/3] 添加并提交所有更改...
git add -A
git commit -m "update: %date% %time:0,8%"

echo [3/3] 推送到 GitHub...
git push origin main --force

if %errorlevel% equ 0 (
    echo 部署成功！
    echo 网站地址: https://20220930fjw-web.github.io/limoo-/
)
```

### 部署流程

```
1. 本地修改代码
       ↓
2. 运行 deploy.bat
       ↓
3. Git提交并推送到GitHub
       ↓
4. GitHub Pages自动构建
       ↓
5. 1-2分钟后网站更新
       ↓
6. 访问 https://20220930fjw-web.github.io/limoo-/
```

### Git配置

**.gitignore**:
```
# Local Netlify folder
.netlify
```

---

## 开发指南

### 本地开发

1. **克隆仓库**
```bash
git clone [仓库地址]
cd [项目目录]
```

2. **本地预览**
   - 使用VS Code Live Server插件
   - 或使用Python简单HTTP服务器:
```bash
python -m http.server 8000
```
   - 访问 `http://localhost:8000`

3. **修改代码**
   - HTML文件: 直接编辑对应HTML文件
   - 样式: 修改`common.css`或页面内联样式
   - 脚本: 修改`common.js`或页面内联脚本
   - 数据: 修改`projectsData`或`categoryData`对象

### 添加新项目

1. **准备图片资源**
   - 将图片放入对应分类文件夹
   - 建议尺寸: 1920x1080 或 1080x1920 (长图)
   - 格式: JPG或PNG

2. **添加项目数据**
```javascript
// 在 projectsData 中添加
'new-project-id': {
    title: '项目标题',
    category: 'edu', // 选择分类
    categoryName: '教育品牌',
    client: '客户名称',
    year: '2024',
    role: '设计师角色',
    description: '项目描述...',
    images: [
        'assets/edu/new-image1.jpg',
        'assets/edu/new-image2.jpg'
    ],
    highlights: [
        '设计亮点1',
        '设计亮点2'
    ],
    galleryType: 'grid' // 或 'longform'
}
```

3. **更新分类统计**
```javascript
// 在 categoryData 中更新对应分类的
subCategories: [
    { id: 'sub-cat-id', name: '子分类名', count: 新数量 }
]
```

### 修改主题色

1. **全局主题色** (common.css)
```css
:root {
    --accent-magenta: #e945a0;  /* 修改品牌主色 */
    --accent-cyan: #4ecdc4;     /* 修改辅助色 */
    --accent-purple: #8b5cf6;   /* 修改强调色 */
}
```

2. **页面特定主题色** (project-detail.html)
   - 修改`:root`中的`--theme-*`变量
   - 或修改`applyDynamicTheme()`函数中的颜色计算逻辑

### 性能优化建议

1. **图片优化**
   - 使用WebP格式替代JPG/PNG
   - 压缩图片文件大小
   - 使用懒加载 (`loading="lazy"`)

2. **CSS优化**
   - 合并重复样式
   - 使用CSS变量减少重复
   - 移除未使用的样式

3. **JavaScript优化**
   - 减少DOM操作
   - 使用事件委托
   - 优化动画性能

4. **加载优化**
   - 预加载关键资源
   - 延迟加载非关键脚本
   - 使用CDN加速

### 常见问题解决

**Q: 图片不显示?**
A: 检查图片路径是否正确，确保图片文件存在

**Q: 动态主题色不生效?**
A: 检查ColorThief库是否正确加载，图片是否支持跨域

**Q: 移动端菜单不工作?**
A: 检查`menuBtn`和`mobileMenu`元素ID是否正确

**Q: 筛选功能失效?**
A: 确保项目数据的`category`和`subCat`字段正确

---

## 更新日志

### 2024年更新
- ✅ 完成项目详情页动态主题色系统
- ✅ 实现Lightbox图片查看器（缩放、拖拽）
- ✅ 优化关于我页面内容
- ✅ 新增项目领域统计展示
- ✅ 更新工作经历和设计理念

### 待开发功能
- [ ] 博客文章详情页
- [ ] 项目搜索功能
- [ ] 暗色/亮色主题切换
- [ ] 多语言支持
- [ ] 项目数据管理后台

---

## 联系方式

- **设计师**: 冯江威 (HUGO)
- **邮箱**: 20220930fjw@gmail.com
- **所在地**: 上海
- **职业**: 品牌设计师 / 新媒体设计师 / AIGC应用设计师

---

*文档生成时间: 2024年*
*项目版本: v1.0*
