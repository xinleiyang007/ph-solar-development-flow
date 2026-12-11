# PH Solar / EPC — V0.2.0
菲律宾地面光伏、储能、升压站与外送线路开发流程工作台（通用演示）。

## 本地打开
直接使用浏览器打开 `index.html`；不需要 npm、服务器、数据库或外部 CDN。

## GitHub Pages 部署
1. 新建独立的仓库（建议 `ph-solar-development-flow`）。免费公开仓库只用于通用、经授权的非敏感演示；切勿将内部项目资料上传。即使源码仓库为私有，Pages 网站也不一定是私有的。
2. 解压本包，将 `index.html`、`README.md`、`.nojekyll` 上传到 `main` 分支根目录。
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → main → / (root) → Save。
4. 部署成功后，在 Pages 的 Visit site 入口获取实际链接。示例格式 `https://<username>.github.io/ph-solar-development-flow/`（不是已上线链接）。
5. 后续修改 `index.html` 后提交，Pages 会自动重新部署。

官方说明：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## V0.2 功能
- 四个业务决策点、三道核验关口、12 模块工作路线。
- 18 类风险的识别要点、关闭条件、责任方和最迟节点；搜索及阶段、优先关注、状态过滤。
- 逐项记录待提交/已收到待核验/已核验、非敏感证据编号和计划关闭日期。仅已核验且填写编号才计入进度。关口清单齐备只表示记录齐备，不是正式放行。
- 浏览器本地存储、CSV 导出、当前视图打印。无后端，无账号，无跨设备同步，无自动审批。不要输入敏感数据。

## 维护
全部 HTML、CSS、JavaScript 与通用知识数据位于 `index.html`。`const DATA` 为知识库对象；可在未来迁移到独立 JSON/API。初始状态无任何已关闭记录。不要将内部项目数据、原始附件、合同、报价、客户名称、坐标或秘密密钥提交到仓库。资料来源清单如需内部维护，必须与公开包隔离。

## 依据与边界
使用提供的生命周期风险框架与开发/EPC售前资料的通用方法，不发布真实项目案例资料、内部文件或图片。12模块路线和交互为产品组织方式。菲律宾许可、电网接入及审批要求须按具体项目、合同、适用法规和书面文件核实。

## V0.2 视觉升级
首页采用宽幅光储电站概念插图、三阶段入口；各阶段独立视图，风险列表每页四类，详情抽屉、工作路线分页、决策关口/业务决策点分开显示。保留 V0.1 全部知识数据及本地存储键（同一浏览器和同一站点地址可沿用旧记录）。概念插图为内置矢量绘制，不是实际项目图纸或照片。无新增外部依赖。
