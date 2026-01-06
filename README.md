# 讯飞转写稿说话人修正工具

纯前端、本地运行的 HTML 工具，用于修正讯飞办公本导出的 docx 转写稿中的说话人名称。

## 功能

- 上传讯飞导出的 .docx 文件
- 自动识别"说话人"列表（格式如：`马红叶52:08`、`说话人252:54`）
- 逐个改名映射（如"马红叶 → 杨新新"）
- 导出修正后的新 .txt 文件

## 目录结构

```
xunfei-tool/
  index.html          # 主页面
  libs/               # 第三方库目录
    mammoth.browser.min.js
  README.md           # 说明文档
```

## 使用前准备

### 方式一：使用本地库文件（推荐，完全离线）

1. 下载 `mammoth.browser.min.js`：
   - 访问：https://github.com/mwilliamson/mammoth.js/releases
   - 下载最新版本的 `mammoth.browser.min.js`
   - 或从 CDN 下载：https://cdn.jsdelivr.net/npm/mammoth@1.6.0/mammoth.browser.min.js

2. 将文件放入 `libs/` 目录

### 方式二：使用 CDN（需要联网）

如果不想下载本地文件，可以修改 `index.html` 中的脚本引用：

```html
<!-- 替换这一行 -->
<script src="https://cdn.jsdelivr.net/npm/mammoth@1.6.0/mammoth.browser.min.js"></script>
```

## 使用方法

1. 双击打开 `index.html`（或使用本地静态服务器）
2. 点击"选择文件"，上传讯飞导出的 .docx 文件
3. 点击"1) 解析并识别说话人"
4. 在表格右侧输入正确的名字（如把"马红叶"改成"杨新新"）
5. 点击"3) 预览替换结果"查看效果
6. 点击"4) 导出修改后的 TXT"下载新文件

## 识别规则

工具会自动识别符合以下格式的行：
- `马红叶52:08`（名字 + 时间戳，紧贴）
- `说话人252:54`
- `hanxu01:08:58`（支持 hh:mm:ss 格式）

## 注意事项

- 导出格式为纯文本 .txt 文件，保留所有换行和文本内容
- 对于"转写稿"类文档（结构是说话人行 + 内容行）完全够用
- 所有处理都在本地浏览器完成，数据不出本机，保证隐私安全
- 只需要 mammoth 库用于读取 docx，导出 txt 无需额外库

