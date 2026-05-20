# 第三级作品展示页动态主题色方案

## Summary
为项目详情页 (project-detail.html) 实现根据作品封面图自动提取主题色并应用到全局UI的功能。

## Current State Analysis

### 技术现状
1. **项目详情页渲染**: 纯前端JavaScript动态渲染，数据来自 `projectsData` 对象
2. **封面图来源**: 项目数据的 `images` 数组第一个元素 `project.images[0]`
3. **当前颜色方案**: 
   - 硬编码颜色值（如 `#0066FF`、`#0a0a0f`）
   - 未使用CSS变量系统
   - 强调色固定为"优漫蓝" `#0066FF`

### 需要修改的文件
- `project-detail.html` - 项目详情页（主要修改目标）

## Proposed Changes

### 1. 添加颜色提取库
**文件**: `project-detail.html` (head部分)
**内容**: 引入 `node-vibrant` 或 `color-thief` 库用于从图片提取主色调
**原因**: 需要算法自动分析图片色彩
**实现**: 
```html
<script src="https://cdn.jsdelivr.net/npm/node-vibrant@3.1.6/dist/vibrant.min.js"></script>
```

### 2. 添加CSS变量系统
**文件**: `project-detail.html` (style部分)
**内容**: 在 `:root` 中定义主题色变量
**实现**:
```css
:root {
    --theme-primary: #0066FF;
    --theme-secondary: #4ecdc4;
    --theme-gradient: linear-gradient(135deg, var(--theme-primary), var(--theme-secondary));
}
```

### 3. 替换硬编码颜色为CSS变量
**文件**: `project-detail.html`
**需要替换的颜色位置**:
- `.highlight-icon` 颜色 → `var(--theme-primary)`
- `.info-card:hover` 边框 → `var(--theme-primary)`
- `.gallery-item:hover` 阴影 → 使用主题色
- `.nav-logo` 渐变 → `var(--theme-gradient)`
- `.section-title::before` 装饰线 → `var(--theme-primary)`
- 按钮hover状态 → 主题色变体

### 4. 添加颜色提取和应用逻辑
**文件**: `project-detail.html` (script部分)
**功能**: 
1. 页面加载时获取项目封面图
2. 使用 Vibrant.js 提取主色调和辅助色
3. 将提取的颜色应用到CSS变量
4. 处理提取失败时的默认回退

**实现代码**:
```javascript
// 在项目渲染完成后调用
async function applyDynamicTheme(imageUrl) {
    try {
        const palette = await Vibrant.from(imageUrl).getPalette();
        const primaryColor = palette.Vibrant.hex;
        const secondaryColor = palette.Muted?.hex || '#4ecdc4';
        
        document.documentElement.style.setProperty('--theme-primary', primaryColor);
        document.documentElement.style.setProperty('--theme-secondary', secondaryColor);
    } catch (e) {
        console.log('Theme extraction failed, using default');
    }
}
```

### 5. 在渲染流程中集成
**文件**: `project-detail.html`
**位置**: `renderProject()` 函数末尾
**实现**:
```javascript
// 渲染完成后应用主题
const project = projectsData[id];
if (project && project.images && project.images.length > 0) {
    applyDynamicTheme(project.images[0]);
}
```

## Assumptions & Decisions

1. **颜色提取库选择**: 使用 `node-vibrant` (轻量、CDN可用、提取效果好)
2. **回退策略**: 提取失败时使用默认"优漫蓝" `#0066FF`
3. **应用范围**: 仅修改装饰性元素（图标、边框、hover效果），不修改背景和文字主色（保持可读性）
4. **性能考虑**: 图片加载完成后再提取颜色，避免阻塞渲染

## Verification Steps

1. 打开任意项目详情页（如 youman-brand）
2. 观察页面加载后，强调色是否从封面图提取
3. 检查以下元素颜色是否变化：
   - 设计亮点列表的图标颜色
   - 卡片hover时的边框/阴影
   - 导航栏logo渐变
   - 标题装饰线
4. 打开不同项目，确认主题色随项目变化
5. 测试网络慢的情况，确认有默认颜色回退
