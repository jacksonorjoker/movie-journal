# Film Orbit · 个人观影记录网站

**线上 Demo（GitHub Pages）：** https://jacksonorjoker.github.io/movie-journal/  
**源码仓库：** https://github.com/jacksonorjoker/movie-journal

Film Orbit 是一个纯前端、零依赖的个人观影记录网站：把看过的电影排成一颗可以拖动旋转的「海报星球」，点开任意一张海报，就能看到那一场电影的海报、日期、影院、简介、观后感与电影票。不需要注册账号，所有数据只保存在你自己的浏览器里。

A zero-dependency, pure front-end personal cinema journal. Your watched films are arranged as a draggable 3D poster sphere; click a poster to open its full viewing record.

## 功能

- **可拖动的海报球**：首页把每条记录的海报均匀排布在球面上（没有海报时显示片名色块），支持鼠标拖拽与触摸旋转、缓慢自转；点击海报进入详情。
- **完整的观影记录**：新增 / 编辑 / 删除记录，可填写电影名称、英文名（选填）、时长（分钟）、导演 / 年份、观影日期、影院、一句话简介、我的观后感。
- **海报与电影票**：上传一张海报和多张「电影票 / 观影瞬间」照片，图片在详情页与表单里都可以点击放大查看。
- **观影统计**：年度观影数量、年度观影时长（分钟并换算为小时）、累计观影时长。
- **最近观看**：按时间倒序展示最近 6 条记录。
- **中英双语**：右上角 `EN / 中文` 一键切换界面语言。
- **个性化**：「设置名字」让首页抬头显示你的称呼。
- **本地隐私**：没有账号、没有服务器请求；记录与图片都保存在当前浏览器。首次打开自带 4 条示例记录，可编辑或删除。

## 如何运行

不需要安装依赖，也没有构建步骤。建议使用较新版本的 Chrome 或 Edge。

**方式 A：直接打开（最快）**

1. 克隆本仓库（或从 GitHub 页面下载 ZIP 并解压）。
2. 双击 `index.html`，在浏览器中打开即可使用全部功能。

**方式 B：本地静态服务器（可选）**

```bash
git clone https://github.com/jacksonorjoker/movie-journal.git
cd movie-journal
python -m http.server 8000
```

然后打开 http://localhost:8000/ 。没有 Python 也可以用 VS Code 的 Live Server 插件或 `npx serve`。

**在线直接使用：** https://jacksonorjoker.github.io/movie-journal/

## 项目结构

| 文件 | 作用 |
| --- | --- |
| `index.html` | 页面结构：顶栏、首页海报球、观影统计、最近观看、详情页、使用说明、新增/编辑表单、图片灯箱 |
| `app.js` | 全部交互逻辑：记录读写（IndexedDB）、海报球渲染与拖拽旋转、新增/编辑/删除、双语切换 |
| `styles.css` | 基础视觉样式、弹窗与响应式布局 |
| `space.css` | 深空背景（纯 CSS 渐变）、闪烁星空、海报球几何与统计区样式 |
| `zoom.css` | 图片点击放大（灯箱）样式 |

## 数据存在哪里

- **观影记录、海报与电影票图片**：保存在浏览器的 IndexedDB 数据库 `film-orbit-db` 中（图片以 Data URL 形式存储）。
- **界面语言与名字**：保存在 localStorage（键名 `film-orbit-language`、`film-orbit-profile-name`）。
- 数据不会上传到任何服务器。也正因为如此，换浏览器、换设备或清除站点数据后记录不会同步——这是纯本地设计的结果。

## 测试与已知限制

- 已在 GitHub Pages 线上地址实测：打开首页 → 点击海报进入详情 → 新增一条记录并保存 → 刷新页面确认记录仍在 → 删除该记录 → 恢复为 4 条示例记录。
- 记录只保存在当前浏览器；清除站点数据或换设备会丢失。
- 示例记录是虚构的文案，保存自己的记录后可以在详情页逐条删除。
- 字体从 Google Fonts 加载（Manrope、DM Mono），网络受限时会回退到系统字体，不影响使用。

## 后续可以改进

- 增加记录导出 / 导入（JSON 备份）与「清空示例数据」。
- 记录数量很多时优化海报球性能（目前每条记录对应一个 DOM 节点）。
- 观影统计增加按年份筛选、个人评分维度。

## 素材与 AI 使用说明

- **背景**：纯 CSS 多层径向渐变模拟深空底色，加上 `app.js` 动态生成的闪烁星点，未使用第三方图片。（早期版本曾用一张来源为小红书的《星际穿越》壁纸作为背景；因无法确认发布许可，已从仓库移除并改为自绘 CSS 星空。）
- **字体**：Manrope 与 DM Mono，通过 Google Fonts 加载，遵循 SIL Open Font License。
- **AI 协助**：本次发布准备（README 修订、背景替换、发布检查）由 AI 助手协助完成，提交前经作者确认。