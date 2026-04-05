# 脱钙记录仪 Web App

记录样本脱钙过程，定时提醒检查的 Web 应用。

## 功能特点

- 📋 批次管理：添加、查看、删除脱钙批次
- ⏰ 定时提醒：到达时间自动提醒
- 📝 检查记录：记录每次检查情况
- 💾 数据导出/导入：JSON格式备份
- 📱 PWA支持：可安装到桌面/手机

## 快速开始

### 方法一：本地运行

```bash
# 进入目录
cd decalcification-recorder

# 启动本地服务器
python -m http.server 8000
# 或
npx serve .
```

然后访问 http://localhost:8000

### 方法二：部署到 GitHub Pages

1. 在 GitHub 创建新仓库
2. 上传所有文件到仓库
3. 进入 Settings → Pages
4. Source 选择 `main` 分支和 root
5. 等待部署完成，访问 `https://你的用户名.github.io/仓库名`

### 方法三：部署到 Vercel/Netlify

1. 注册 Vercel 或 Netlify 账号
2. 拖拽整个文件夹上传
3. 自动部署，获得访问地址

## 安装应用

部署后打开网页，可以：
- 电脑浏览器：添加到书签或创建桌面快捷方式
- 手机浏览器：点击"添加到主屏幕"

## 生成图标

1. 在浏览器中打开 `generate-icons.html`
2. 右键每个图标 → 另存为
3. 保存到 `icons` 文件夹
4. 命名格式：`icon-72.png`、`icon-192.png` 等

## 文件结构

```
decalcification-recorder/
├── index.html          # 主页面
├── manifest.json        # PWA配置
├── service-worker.js    # 离线缓存
├── generate-icons.html # 图标生成器
├── README.md           # 说明文档
└── icons/              # 图标文件夹
    ├── icon-72.png
    ├── icon-192.png
    └── ...
```

## 技术栈

- 纯 HTML/CSS/JavaScript
- PWA (Progressive Web App)
- LocalStorage 数据存储
- Notification API 提醒

## 浏览器支持

- Chrome 90+
- Edge 90+
- Safari 14+
- Firefox 88+

## License

MIT
