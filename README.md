# 公共管理学院教师研究导航

[打开教师目录](https://yaowenhu-pm.github.io/uestc-spa-faculty-explorer/) · [查看学院官网](https://spa.uestc.edu.cn/szdw/jsml/xsszm.htm) · [报告资料变化](https://github.com/yaowenhu-pm/uestc-spa-faculty-explorer/issues/new?template=data-correction.yml)

按研究主题查找电子科技大学公共管理学院的教师，再到学院原文核对项目和研究方向。

**覆盖 69 人。** 官网资料采于 2026-09-20，分级规则复核于 2026-09-21。复核没有重新采集官网。分级只说明公开证据的情况，不评价教师能力、教学质量或指导体验。

## 试着查一个方向

1. 搜索“公共政策”，观察人数与研究方向，再用职称或院系缩小范围。
2. 点击一张教师卡片，核对列出的项目年份、本人角色和来源。若搜不到，试着换成更短的关键词，清除筛选。
3. 回到官网读近期成果。发现资料变化，可在纠错入口附上官网链接、原文摘录、年份与要改的字段。请勿提交私人联系方式。

页面可在官网目录、姓名和分级顺序之间切换。默认按分级排序。资料不足时显示“—”，请勿当作低分。完整阈值见[分级方案](RATING_PLAN.md)，版本变化见[重评对照](RATING_REVIEW.md)。

## 资料与规则

本版使用 `spa-research-profile-v3.2`，近期窗口为 2021–2026 年。研究认可、项目、代表成果、学术服务和培养教学分别计分。分档有必要条件，没有人数配额。英文署名补核只用于消除歧义，详见[资料说明](DATA_NOTICE.md)。

## 本地运行

需要 Node.js 22+：

```powershell
npm run check
npm run serve
```

打开 `http://127.0.0.1:4173`。构建仅读取仓库内已脱敏的 `data/faculty.source.json`，不需要私人采集材料、账号、API密钥或在线抓取。

```powershell
npm run data
npm run validate
npm run build
```

分别用于生成公开数据、校验，以及完成检查并打包 `_site/`。同一公开输入与规则版本可复现同一输出。

## 更新与发布

先对照[版本记录](data/data-version.json)核实采集时间、审阅日期与规则版本。换年后检查[构建脚本](scripts/build-public-data.mjs)的日期上限、近期窗口和统计说明。规则变化时同步核对 README、DATA_NOTICE、分级方案、网页方法、测试和版本记录，保留旧快照的可复现性。

[实现方案](IMPLEMENTATION.md) · [设计稿](https://www.figma.com/design/byIMpOiumrSh1zPMdhvCfz?node-id=2-2)


逐人核对官网原文，更新公开输入中的项目、代表作和本人角色，运行检查并进行桌面／手机验证。名录变化时同步修改人数完整性约束。权重或门槛变化须更新规则版本与说明，不根据计算后的分布反推规则。

PR运行校验，`main`通过后由GitHub Actions部署GitHub Pages。Pages来源设为GitHub Actions。发布包由白名单脚本生成，仅包含页面、样式、脚本、数据说明和生成后的公开JSON；原始采集材料与构建输入不进入网站包。具体白名单见 [scripts/stage-site.mjs](./scripts/stage-site.mjs)。

CI不直接访问学院官网。`data-version.json`中的SHA-256只用于验证公开输入的一致性；独立署名补核以逐条`authorVerification`出处为准，不表示所有事实都已向资助方、出版社或颁奖单位核验。部署失败可查看Actions日志，回滚通过恢复已验证的提交并重新部署。

## 许可与数据说明

原创代码采用MIT License；学院官网内容、教师资料和摘录不属于MIT授权范围。公开数据不含邮箱、电话、办公地点、照片、完整履历、原始HTML、运行日志或浏览器状态。详见 [DATA_NOTICE.md](./DATA_NOTICE.md)。
