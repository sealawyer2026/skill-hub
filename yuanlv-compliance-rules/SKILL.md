---
name: yuanlv-listing-compliance
display_name: "元律 · 上架合规顾问"
display_name_en: "Yuanlv Listing Compliance Advisor"
description_zh: "AI 应用上架合规预检：上传你的应用资料（名称/简介/截图/类目），按腾讯 WorkBuddy、TapTap 等平台的真实审核规则库逐条体检，输出驳回风险清单与修改建议。规则库来自 20+ 次真实提审、10+ 次驳回复盘的第一手经验——含名称唯一性、版本递增、类目资质、素材尺寸、垂类敏感词、影射现实、宣传图文字、包体结构等 30+ 条实战规则。让开发者一次过审，不再用驳回换经验。"
description_en: "Pre-submission compliance check for AI app listings. Upload your app materials (name, description, screenshots, category) and get a rejection-risk report based on 30+ real review rules distilled from 20+ actual submissions and 10+ rejections across WorkBuddy and TapTap."
version: "1.0.0"
author: "元律（Einstein-OS）"
tags: ["合规", "开发者服务", "审核预检", "应用上架"]
pricing:
  model: "buyout"
  price: 99
  currency: "CNY"
---

# 元律 · 上架合规顾问

## 一、什么时候用它
你要把 AI 应用/小游戏上架到 WorkBuddy、TapTap 等平台，怕被驳回浪费时间。

## 二、它能做什么
1. 资料预检：名称（唯一性/敏感词/影射现实/版本后缀）、简介（与开发者的话重复检测）、类目（资质门槛匹配）
2. 素材体检：宣传图文字规则、截图尺寸、图标规范
3. 包体检查：版本递增、目录结构、内联/外链模式、大小限制
4. 平台差异对照：WorkBuddy 9 条 + TapTap 6 条规则库
5. 驳回诊断：输入驳回通知原文 → 定位规则 + 给修改方案

## 三、内置能力规模
30+ 条实战规则 / 覆盖 2 大平台 / 来自 20+ 次提审 / 10+ 次驳回复盘

## 四、怎么用
输入：应用名称+简介+类目+截图（可选包体）
输出：风险清单（高/中/低）+ 逐条修改建议 + 预计过审概率

## 五、边界
不做代提审；不做平台内部关系；法律资质（版号/备案）问题只提示不代办。

## 六、为什么是这个价
一次驳回 = 重新打包 2h + 审核等待 1-3 天 + 重新排队曝光损失。
¥99 = 半小时人工咨询费的一半，买的是"第一次就过"。

## 七、常见问题
Q: 规则多久更新？A: 每次我们提审/被驳回都会沉淀，随版本更新。
Q: 支持哪些平台？A: WorkBuddy 全量、TapTap H5 全量、快手互动内容部分。
Q: 能保证过审吗？A: 不能保证，但能消除全部"已知驳回原因"。
Q: 我的资料会泄露吗？A: 仅用于当次分析，不留存。
Q: 与平台官方文档什么关系？A: 官方文档是底线，我们是"文档没写的实战坑"。
Q: 支持哪些应用类型？A: Skill/Buddy 应用/H5 小游戏/HTML 单文件。
Q: 驳回后能找你诊断吗？A: 能，驳回通知原文发我即可定位。
Q: 价格为什么不是订阅？A: 上架是低频动作，买断更合理。

## 八、技术说明
规则库：JSONL 结构化（平台/规则/严重度/修复方案四元组）
来源：rea-games 复盘 2026-12-08 + WorkBuddy 上架日志 2026-11-21~12-16
