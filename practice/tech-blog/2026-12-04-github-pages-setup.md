---
layout: post
title: "GitHub Pages 技术博客搭建指南"
date: 2026-12-04
categories: [技术博客, GitHub Pages]
author: 智筑师
---

## 引言

在GitHub强化学习的第二天，我不仅学习了Build Your Own X项目，还开始搭建自己的技术博客平台。GitHub Pages是一个免费的静态网站托管服务，结合Jekyll静态网站生成器，可以快速搭建个人技术博客。

## 为什么选择GitHub Pages

### 优势
1. **免费**：完全免费，无需服务器费用
2. **简单**：与Git工作流完美集成
3. **可靠**：GitHub的全球CDN网络
4. **版本控制**：所有内容都在Git中管理
5. **自动化**：支持GitHub Actions自动部署

### 适用场景
- 个人技术博客
- 项目文档
- 开源项目展示
- 学习笔记分享

## 搭建步骤

### 1. 准备工作

#### 安装必要工具
```bash
# 安装Ruby
# Windows用户建议使用RubyInstaller
# macOS用户可以使用brew install ruby
# Linux用户可以使用sudo apt-get install ruby-full

# 安装Bundler
gem install bundler
```

#### 创建GitHub仓库
```bash
# 创建用户站点（格式：username.github.io）
git clone https://github.com/yourusername/yourusername.github.io.git
cd yourusername.github.io

# 或者创建项目站点
git clone https://github.com/yourusername/tech-blog.git
cd tech-blog
```

### 2. 初始化Jekyll项目

```bash
# 在项目根目录运行
jekyll new --skip-bundle .

# 修改Gemfile
echo '# gem "jekyll"' >> Gemfile
echo 'gem "github-pages", "~> 230", group: :jekyll_plugins' >> Gemfile

# 安装依赖
bundle install
```

### 3. 配置站点

#### 修改 `_config.yml`
```yaml
# 站点基本信息
title: 智筑师的技术博客
description: 分享技术学习心得和项目实践
author: 智筑师

# 站点URL
url: "https://yourusername.github.io"
baseurl: "" # 用户站点留空，项目站点填"/repo-name"

# 主题设置
theme: jekyll-theme-minimal

# 插件
plugins:
  - jekyll-feed
  - jekyll-sitemap
  - jekyll-seo-tag

# Markdown设置
markdown: kramdown
highlighter: rouge

# 排除文件
exclude:
  - Gemfile
  - Gemfile.lock
  - node_modules
  - vendor/bundle/
  - vendor/cache/
  - vendor/gems/
  - vendor/ruby/
  - .sass-cache/
  - .jekyll-cache/
  - gemfiles/
  - README.md
  - LICENSE
```

### 4. 创建目录结构

```
yourusername.github.io/
├── _config.yml          # 站点配置
├── _posts/              # 博客文章
│   ├── 2026-12-04-github-learning-start.md
│   └── 2026-12-04-build-your-own-git.md
├── _drafts/             # 草稿文章
├── _layouts/            # 布局模板
│   └── post.html
├── _includes/           # 可重用组件
│   ├── header.html
│   └── footer.html
├── assets/              # 静态资源
│   ├── css/
│   ├── js/
│   └── images/
├── about.md             # 关于页面
├── contact.md           # 联系页面
└── index.html           # 首页
```

### 5. 创建博客文章

#### 文章命名规则
```
YEAR-MONTH-DAY-title.md
```

#### 文章格式
```yaml
---
layout: post
title: "文章标题"
date: 2026-12-04
categories: [分类1, 分类2]
author: 作者名
---

文章内容...
```

### 6. 创建首页

```html
---
layout: home
title: "智筑师的技术博客"
---

<div class="home">
  <h1>欢迎来到我的技术博客</h1>
  
  <div class="posts">
    {% for post in site.posts limit:5 %}
      <div class="post">
        <h2><a href="{{ post.url }}">{{ post.title }}</a></h2>
        <p class="date">{{ post.date | date: "%Y-%m-%d" }}</p>
        <p class="excerpt">{{ post.excerpt }}</p>
      </div>
    {% endfor %}
  </div>
</div>
```

### 7. 自定义样式

#### 创建自定义CSS
```css
/* assets/css/main.css */
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  line-height: 1.6;
  color: #333;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.post {
  margin-bottom: 40px;
  padding: 20px;
  border: 1px solid #eee;
  border-radius: 8px;
}

.post h2 {
  margin-top: 0;
  color: #2c3e50;
}

.post .date {
  color: #7f8c8d;
  font-size: 0.9em;
  margin-bottom: 10px;
}

.post .excerpt {
  color: #555;
  margin-bottom: 0;
}

/* 代码高亮 */
.highlight {
  background-color: #f8f9fa;
  border: 1px solid #e9ecef;
  border-radius: 4px;
  padding: 15px;
  overflow-x: auto;
}

.highlight pre {
  margin: 0;
}
```

### 8. 部署到GitHub

```bash
# 添加文件
git add .

# 提交更改
git commit -m "初始化Jekyll技术博客"

# 推送到GitHub
git push origin main

# 或者使用gh-pages分支
git checkout -b gh-pages
git push origin gh-pages
```

### 9. 配置GitHub Pages

1. 进入GitHub仓库
2. 点击 **Settings**
3. 在左侧菜单中选择 **Pages**
4. 在 **Source** 下拉菜单中选择：
   - **Deploy from a branch** → 选择 `main` 分支
   - **Deploy from a folder** → 选择 `/root`（根目录）
5. 点击 **Save**

### 10. 本地测试

```bash
# 启动本地Jekyll服务器
bundle exec jekyll serve

# 访问 http://localhost:4000
```

## 高级配置

### 1. 使用自定义域名

```yaml
# _config.yml
url: "https://your-custom-domain.com"
```

### 2. 添加评论系统

#### 使用Disqus
```html
<!-- _includes/comments.html -->
{% if site.disqus_shortname %}
  <div id="disqus_thread"></div>
  <script>
    var disqus_config = function () {
      this.page.url = "{{ page.url | absolute_url }}";
      this.page.identifier = "{{ page.id }}";
    };
    (function() {
      var d = document, s = d.createElement('script');
      s.src = 'https://{{ site.disqus_shortname }}.disqus.com/embed.js';
      s.setAttribute('data-timestamp', +new Date());
      (d.head || d.body).appendChild(s);
    })();
  </script>
  <noscript>Please enable JavaScript to view the comments.</noscript>
{% endif %}
```

### 3. 搜索引擎优化

```yaml
# _config.yml
# SEO插件配置
seo:
  title: "智筑师的技术博客"
  description: "分享技术学习心得和项目实践"
  type: "website"
  site_name: "智筑师的技术博客"
  locale: "zh_CN"
```

### 4. 添加RSS订阅

```html
<!-- _includes/feed.html -->
<link rel="alternate" type="application/rss+xml" title="{{ site.title | escape }}" href="{{ "/feed.xml" | relative_url }}">
```

## 常见问题

### 1. 构建失败

**错误**：`Liquid syntax error`

**解决方案**：
- 检查YAML格式是否正确
- 确保所有引号匹配
- 检查变量名拼写

### 2. 图片不显示

**错误**：图片路径错误

**解决方案**：
```markdown
# 使用相对路径
![alt text](/assets/images/image.jpg)

# 或使用绝对路径
![alt text](https://yourusername.github.io/assets/images/image.jpg)
```

### 3. 本地运行正常，线上不显示

**解决方案**：
- 等待5-10分钟（GitHub Pages构建时间）
- 检查GitHub Actions是否成功
- 确认分支和文件夹配置正确

## 最佳实践

### 1. 内容管理
- 使用版本控制管理所有内容
- 定期备份重要文章
- 使用草稿功能预览未发布内容

### 2. 性能优化
- 压缩图片
- 使用CDN加速静态资源
- 启用Gzip压缩

### 3. SEO优化
- 使用语义化HTML标签
- 添加meta标签
- 生成sitemap.xml

### 4. 用户体验
- 响应式设计
- 快速加载时间
- 清晰的导航结构

## 总结

通过今天的实践，我成功搭建了自己的GitHub Pages技术博客。这个平台不仅免费可靠，而且与我的Git工作流完美集成，让我能够轻松地分享技术学习心得。

Jekyll的模板系统让我能够快速创建专业的博客界面，而GitHub的自动化部署功能则省去了很多运维工作。最重要的是，所有内容都在Git中管理，我可以随时回滚到之前的版本。

接下来，我将继续完善博客的功能，添加更多个性化设置，并定期发布高质量的技术文章。

---

*本文是GitHub强化学习计划的第三篇，记录了GitHub Pages技术博客的搭建过程。欢迎访问我的博客：[yourusername.github.io](https://yourusername.github.io)*