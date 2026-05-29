# AI Agent 架构设计指南 - PWA 部署指南

## 文件结构

```
tstt/
├── agent-architectures-guide.html  # 主 HTML 文件
├── manifest.json                    # PWA 配置
├── sw.js                            # Service Worker (离线支持)
└── icons/
    └── icon.svg                     # APP 图标
```

## 部署方式

### 方式一：GitHub Pages（推荐，免费）

1. **创建 GitHub 仓库**
   ```bash
   git init
   git add .
   git commit -m "Add PWA files"
   git remote add origin https://github.com/你的用户名/agent-guide.git
   git push -u origin main
   ```

2. **启用 GitHub Pages**
   - 进入仓库 Settings → Pages
   - Source 选择 `main` 分支
   - 点击 Save

3. **访问地址**
   ```
   https://你的用户名.github.io/agent-guide/agent-architectures-guide.html
   ```

### 方式二：本地测试

由于 Service Worker 需要 HTTPS 或 localhost，直接打开 HTML 文件无法注册 SW。

**使用 Python 启动本地服务器：**
```bash
cd C:\Users\Admin\Desktop\tstt
python -m http.server 8080
```
然后访问：`http://localhost:8080/agent-architectures-guide.html`

**或使用 Node.js：**
```bash
npx serve .
```

### 方式三：Netlify/Vercel（免费托管）

1. 访问 [netlify.com](https://netlify.com) 或 [vercel.com](https://vercel.com)
2. 拖拽 `tstt` 文件夹到页面
3. 获得免费 HTTPS 域名

---

## 手机安装 PWA

### iOS (Safari)
1. 用 Safari 打开网址
2. 点击底部分享按钮 (方框向上箭头)
3. 选择 "添加到主屏幕"
4. 点击 "添加"

### Android (Chrome)
1. 用 Chrome 打开网址
2. 等待底部弹出 "添加到主屏幕" 提示
3. 或点击菜单 (三个点) → "添加到主屏幕"
4. 点击 "安装"

---

## PWA 特性

- ✅ **离线可用**：首次访问后缓存，断网也能查看
- ✅ **添加到主屏幕**：像原生 APP 一样启动
- ✅ **全屏运行**：无浏览器地址栏
- ✅ **自动更新**：修改文件后自动缓存更新

---

## 注意事项

1. **必须 HTTPS**：Service Worker 只能在 HTTPS 或 localhost 下工作
2. **路径问题**：确保 `manifest.json` 和 `sw.js` 路径正确
3. **缓存更新**：修改内容后需更新 `sw.js` 中的 `CACHE_NAME`

---

## 更新缓存版本

修改 `sw.js` 第一行：
```javascript
const CACHE_NAME = 'agent-guide-v2';  // 改为 v2, v3...
```
