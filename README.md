# 一木一育

> 传承木工技艺，守护匠心精神

“一木一育”公益项目官网，展示传统木工技艺传承、公益行动、课程体系、项目成果及参与方式。项目希望通过系统的木工课程，让更多孩子感受手作之美，在动手实践中培养专注力、耐心与创造力。

## 项目特色

- 完整的公益项目介绍与品牌展示
- 公益行动、课程体系及成果展示
- 教案、学生记录表等资料下载
- 图片与视频展示
- 适配桌面端和移动端的响应式页面
- 纯静态实现，无需安装前端依赖或执行构建

## 页面说明

| 页面 | 文件 | 主要内容 |
| --- | --- | --- |
| 首页 | [index.html](index.html) | 项目概览、数据、工坊掠影及参与入口 |
| 项目介绍 | [intro.html](intro.html) | 项目愿景、工作室、价值观及运作模式 |
| 公益行动 | [action.html](action.html) | 正在进行与往期活动、行动掠影 |
| 课程体系 | [course.html](course.html) | 入门、基础、进阶课程及课程特色 |
| 资源中心 | [resource.html](resource.html) | 教学资料、项目视频及资源下载 |
| 成果与透明 | [result.html](result.html) | 学生作品、成长故事、财务透明及合作伙伴 |
| 支持我们 | [support.html](support.html) | 志愿参与、捐赠及合作方式 |

## 技术栈

- HTML5
- CSS3
- 原生 JavaScript
- Google Fonts：Noto Sans SC

## 本地运行

### 直接打开

使用浏览器打开 `index.html` 即可浏览网站。

### 使用本地服务器

在项目根目录执行：

```bash
python -m http.server 8000
```

然后访问：

```text
http://127.0.0.1:8000/
```

也可以使用任意其他静态文件服务器。

## 克隆仓库

```bash
git clone https://github.com/Landon298/yimuyiyu-website.git
cd yimuyiyu-website
git lfs pull
```

项目中的 `videos/jieshao.mp4` 使用 **Git LFS** 管理。克隆前请安装 Git LFS，并执行 `git lfs install`；如果克隆后视频不是完整文件，可在项目目录再次执行 `git lfs pull`。

## 目录结构

```text
yimuyiyu-website/
├── index.html          # 首页
├── intro.html          # 项目介绍
├── action.html         # 公益行动
├── course.html         # 课程体系
├── resource.html       # 资源中心
├── result.html         # 成果与透明
├── support.html        # 支持我们
├── css/                # 全站样式
├── images/             # 图片与项目标志
├── videos/             # 项目视频（Git LFS）
├── documents/          # 教案、记录表等资源
└── .gitattributes      # Git LFS 跟踪配置
```

## 部署

本项目为纯静态网站，可将仓库内容直接部署到 GitHub Pages、Netlify、Vercel 或其他静态网站托管服务，入口文件为 `index.html`。

## 参与贡献

欢迎通过 Issue 反馈问题，或提交 Pull Request 改进页面内容、样式和使用体验。
