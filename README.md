# 芯学开源导航

**从第一行 Python 到第一张芯片布局图**

面向微电子科学与工程学生的中文学习导航。首页汇集 9 个分区、18 张核心资源卡，按零基础导学、课程复习和专业交叉学习安排阅读顺序。站点由 MeNav 生成静态页面，通过 GitHub Pages 发布。访问和维护都无需 ChatGPT 会员、模型 API 或后端服务。

| 模块 | 从哪里开始 |
| --- | --- |
| **AI 入门** | 从微软简体中文第一课起步，也可看上海交大的中文导学。准备动手时进入 Python 教程，已有编程基础可选大模型实践。 |
| **工科数学** | 高数分基础期末、考研、竞赛三个入口。期末练习配中文逐题讲解。线代先读 MIT 18.06 中文笔记，概率统计按需选逐题视频或浙大专题习题课。 |
| **AI × 微电子** | 从中文布局图解或器件建模解读进入，再看开源案例里的布局图和 MOSFET 电流曲线。 |

## 第一次发布到 GitHub Pages

1. 登录 GitHub，打开 [MeNav 模板仓库](https://github.com/shuaking/simon)，点击 **Fork** 创建自己的公开仓库。下文所有设置都在你自己的仓库操作。
2. 在仓库的 **Code** 页创建或更新以下文件。创建文件时可以在文件名输入框直接填完整路径。数据和导航配置已保存的话，把它们放到表中的路径即可。

   | 路径 | 内容 |
   | --- | --- |
   | `config/user/pages/home.yml` | 已整理好的完整资源数据。 |
   | `config/user/navigation.yml` | 已整理好的导航配置，确认首页条目的 `id: home` 和 `active: true`。 |
   | `config/user/site.yml` | 站名、副标题和首页引导。按下方示例填写，或保留已有的站点配置。 |
   | `README.md`、`MAINTENANCE.md` | 将这两份文档放在仓库根目录。 |

   如果只有 `home.yml`，MeNav 可能读到数据却不显示卡片。一旦存在 `config/user/`，模板就从这里读取导航和站点配置。最简首页导航可使用 `[{name: '首页', icon: 'fas fa-home', id: 'home', active: true}]`，填入 `navigation.yml`。

   `site.yml` 示例

   ```yaml
   title: '芯学开源导航'
   logo_text: '芯学开源导航'
   description: '面向微电子专业的 AI、工科数学和芯片交叉学习导航'
   profile:
     title: '芯学开源导航'
     subtitle: '从第一行 Python 到第一张芯片布局图'
     description: '零基础先读中文第一课，期末按题找讲解，专业拓展从布局图和器件曲线开始。'
   ```

3. 打开仓库的 **Actions**，如果提示工作流被禁用，按页面提示启用。到 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。MeNav 自带 `.github/workflows/deploy.yml`，用现有工作流即可。[GitHub Pages 官方设置指南](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
4. 在 **Actions → Build and Deploy Site → Run workflow** 选择 `main` 并运行，或向 `main` 提交一次修改触发构建。等部署成功后，从 **Settings → Pages** 打开实际站点地址。项目站点一般是 `https://<用户名>.github.io/<仓库名>/`。
5. 用手机和电脑各打开一次首页，确认分类可见，并试点微软中文第一课、宋浩期末讲解、量子位布局图解。以后更新只需修改资源文件并提交到 `main`。

仓库自带的工作流使用已停止维护的 Node.js 16。本地预览使用 Node.js 24 LTS。若希望部署环境也一致，可在 `.github/workflows/deploy.yml` 将 `node-version: '16'` 改为 `node-version: '24'`，然后从 Actions 重跑构建。[Node.js 已结束维护的版本](https://nodejs.org/en/about/eol) · [Node.js 下载](https://nodejs.org/en/download)

### 发布失败时检查什么

| 现象 | 检查与处理 |
| --- | --- |
| **Actions 没有新任务** | 确认 Fork 的工作流已启用，提交落在 `main`，或手动运行一次。 |
| **任务显示失败** | 打开失败的运行，展开第一个标红的步骤。生成失败时查 YAML 缩进、引号和路径。发布失败时查 Pages 的发布来源和仓库的 Actions 设置。改好后重新运行。 |
| **部署成功，首页空白或内容没更新** | 确认 `config/user/navigation.yml` 启用了 `home`，生成日志无 YAML 读取错误。用 Pages 设置页给出的地址在无痕窗口打开，再确认部署对应的是最新提交。 |

## 本地预览

在自己的仓库点击 **Code → Download ZIP**，解压后进入有 `package.json` 的目录。安装 Node.js 24 LTS 后，在该目录打开终端并运行以下命令。

```bash
npm ci
npm run dev
```

打开终端显示的本地地址，通常是 `http://localhost:3000`。改完 YAML 后按 `Ctrl+C` 停止，再运行 `npm run dev` 生成新页面。只需生成静态文件时运行 `npm run generate`，输出在 `dist/`。如果本机的预览服务启动失败，先运行 `npm run generate`。已装 Python 3 的电脑可运行 `python -m http.server 3000 --bind 127.0.0.1 --directory dist` 打开同一个本地地址。

## 如何新增或修改资源

编辑 `config/user/pages/home.yml`，找到对应分类的 `sites`，复制一张卡并替换内容。YAML 用空格缩进，保持同级条目对齐。下面是现有卡片的格式示例。

```yaml
      - name: '微软 AI 中文第一课'
        url: 'https://github.com/microsoft/AI-For-Beginners/blob/main/translations/zh-CN/lessons/1-Intro/README.md'
        icon: 'fab fa-github'
        description: '读中文导学，用日常例子分清规则方法和机器学习。'
```

- `name` 写资源标题。把「付费」「需登录」「学习权限待核实」等影响选择的信息写在标题旁。
- `url` 填作者、学校、机构或平台原始发布的完整链接。视频合集优先填目标章节或题目的直达页。
- `icon` 可沿用同类卡片的图标。原生卡片显示标题与描述，分类来自外层 `categories`。
- `description` 用 15–30 字写清从哪里开始、能练什么。每区保留 2–5 张核心卡。高数期末练习必须有详细讲解，概率统计练习须能定位到习题课或逐题视频。
- 提交后检查 Actions 和线上卡片。网页编辑可以直接提交到自己的 `main`，也可以先开分支后合并。

## 如何检查失效链接

从线上首页点开卡片。换无痕窗口复查，并确认到达的是正确课程、视频或项目。视频试播一分钟并拖到中段。MOOC 进入实际讲次，核对是否需报名、登录或付费。可先查全部「待核实」卡片，再轮查其他分区。

| 检查结果 | 处理 |
| --- | --- |
| 原作者搬迁，或链接跳到错误页面 | 找到原发布方的新链接，确认内容对应后更新 `url`。 |
| 新增登录或收费条件 | 更新卡片标题，并记录检查日期。保留同分区可先学的入口。 |
| 超时、请求被拦截、提示地区限制 | 换设备或网络复查。暂时无法判断时标「访问待核实」。 |
| 确认资源下架、失效或来源不明 | 从首页移除，或换成同场景的官方公开资源。把旧链接和原因记在 Issue 或提交说明。 |

## 如何备份和恢复

1. 完成一次内容更新后，在仓库的 `main` 分支点击 **Code → Download ZIP**。用日期命名压缩包，解压确认包含 `config/user/`、`.github/workflows/deploy.yml`、`package-lock.json` 和两份维护文档。ZIP 保存的是该分支的文件快照。需要保留提交历史时，再用 Git 克隆仓库并备份整个目录。
2. 运行 `npm run generate` 后可另存完整的 `dist/`。它可以交给其他静态托管服务使用。站外课程、图标和字体仍取决于各自的网络访问条件。
3. 恢复时将备份中的仓库文件放回自己的 GitHub 仓库，并按首次发布步骤启用 Pages 和 Actions。优先恢复资源、导航和站点三个 YAML 文件，再用预览确认首页。

## 贡献指南

- 报错用仓库 **Issues**，附卡片名、网址、发现日期、设备和访问现象。涉及字幕、登录或付费时，请说明实际进入了哪一讲。
- 推荐资源可发 Issue，也可 Fork 后提交到本站的 Pull Request。附原发布页、适合场景、公开访问条件和 15–30 字描述。题库或习题课请附一个确实有讲解的题号或章节。
- 资源变动优先集中在 `home.yml`。如果替换了原卡片，在提交里简述原因，方便回溯。

## 免责声明与许可

本站由微电子专业学生维护，整理课程、习题讲解与开源项目的公开入口。课程、视频、试题及代码的权利归原作者或相应权利人所有，使用时请遵守原站说明与项目许可证。课程价格、登录要求及开放时间以发布方为准。发现失效链接、署名错误或版权问题，欢迎通过本站 GitHub 仓库的 Issues 反馈。

首次设置站点时，可将上段放进 `templates/index.html` 的 `class="copyright"` 区域，并将反馈链接指向自己仓库的 Issues。保留原模板署名和 [LICENSE](LICENSE)。模板基于 [MeNav](https://github.com/shuaking/simon)，许可证为 AGPL-3.0。

每周检查时打开 [维护 SOP](MAINTENANCE.md)。
