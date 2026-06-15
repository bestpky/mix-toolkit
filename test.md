---
title: "下发失败缺货原因离线诊断"
subtitle: "SC侧供给占用成功但下发至WMS实际可用库存不足时，通过离线数据匹配进行缺货原因归因诊断的全链路体系"
doc_owner: "Danny Cheng"
doc_date: "2026-05-28"
requirement_id: ""
related_requirements: ""
source_documents:
  - name: "下发失败缺货原因离线诊断（SDoc原始文档 V2.1）"
    url: "https://arc.sheincorp.cn/docs/3280144069680633856?diu=lalgoorkrruzfhpmholva&scode=UDepD30oj30nDmS01o81dm00"
    type: "sdoc"

summary:
  priority: "P2"
  type: "技术"
  push_type: "敏捷响应"
  need_frontend: "是"
  value_tags:
    - "业务指标改善"
    - "效率提升"
  systems:
    - "供给库存（BIC）"
    - "BOMS（订单履行）"
    - "WMS（仓储管理）"
    - "SC（库存分配决策系统）"

change_scope:
  - "后端逻辑"
  - "数据记录"
  - "交互体验"

maintainers:
  - name: "Danny Cheng"
    role: "PRD 负责人"

version_history:
  - version: "V1.0"
    type: "新建"
    position: ""
    description: "下发失败缺货数据离线匹配识别归因"
    author: "Danny Cheng"
    date: "2025-08-08"
    mark: ""
  - version: "V2.0"
    type: "修改"
    position: ""
    description: "重新核对问题场景（部分不适用）；按场景区分问题大类和归属域；增加报表展示"
    author: "Danny Cheng"
    date: "2026-03-11"
    mark: ""
  - version: "V2.1"
    type: "修改"
    position: ""
    description: "新增SC下发失败埋点数据源、双数据源合并归因"
    author: "Danny Cheng"
    date: "2026-05-18"
    mark: ""

milestones:
  flow_type: "sequential"
  iterations:
    - name: "V2.1 敏捷迭代"
      stages:
        - phase: "MRD"
          start: "2026-05-04"
          end: "2026-05-06"
          owner: "Danny Cheng"
          effort: ""
        - phase: "PRD"
          start: "2026-05-07"
          end: "2026-05-11"
          owner: "Danny Cheng"
          effort: "1人日"
        - phase: "方案评审"
          start: "2026-05-12"
          end: "2026-05-13"
          owner: "Danny Cheng"
          effort: ""
        - phase: "开发"
          start: "2026-05-14"
          end: "2026-05-27"
          owner: ""
          effort: "10人日"
        - phase: "联调"
          start: "2026-05-28"
          end: "2026-06-01"
          owner: ""
          effort: "3人日"
        - phase: "测试"
          start: "2026-06-02"
          end: "2026-06-08"
          owner: ""
          effort: "5人日"
        - phase: "灰度"
          start: "2026-06-09"
          end: "2026-06-09"
          owner: ""
          effort: ""
        - phase: "发布"
          start: "2026-06-10"
          end: "2026-06-11"
          owner: ""
          effort: ""

data_models:
  - table: "ads_bic_oos_reason_analysis_df"
    comment: "下发失败缺货原因分析明细表（日分区，产出层）"
    fields:
      - name: "dt"
        type: "string"
        comment: "数据日期分区，格式 yyyyMMdd"
        nullable: false
        index: true
      - name: "oos_date"
        type: "string"
        comment: "缺货日期，格式 yyyyMMdd"
        nullable: false
      - name: "oos_time"
        type: "timestamp"
        comment: "缺货时间"
        nullable: false
      - name: "data_source"
        type: "string"
        comment: "【V2.1】数据来源：boms缺货 / sc下发失败埋点"
        nullable: false
      - name: "trade_order_no"
        type: "string"
        comment: "主订单号"
        nullable: true
      - name: "trade_fulfillment_order_no"
        type: "string"
        comment: "履行子单号"
        nullable: true
      - name: "sku_code"
        type: "string"
        comment: "SKU编码"
        nullable: false
        index: true
      - name: "goods_sn"
        type: "string"
        comment: "SKC编码"
        nullable: true
      - name: "warehouse_group_code"
        type: "string"
        comment: "仓库分组编码"
        nullable: false
        index: true
      - name: "backorder_reason_level"
        type: "string"
        comment: "一级缺货原因：下发失败 / WMS拣货失败"
        nullable: true
      - name: "reason_classify"
        type: "string"
        comment: "归因场景（核心字段）：待返仓/应冻未冻/WMS超占-其他 等12种"
        nullable: false
      - name: "problem_type"
        type: "string"
        comment: "问题大类：产技问题 / 外域问题 / 业务问题"
        nullable: false
      - name: "owner_domain"
        type: "string"
        comment: "归属域：库存产技 / WMS / 业务"
        nullable: false
      - name: "dms_order_type"
        type: "string"
        comment: "是否有急采单"
        nullable: true
      - name: "usable_diff_qty"
        type: "bigint"
        comment: "SC-WMS可用差异量"
        nullable: true
      - name: "exist_oversold"
        type: "string"
        comment: "是否超卖风险（Y/N）"
        nullable: true
      - name: "reason_tag"
        type: "string"
        comment: "命中标签详情（JSON格式，便于问题复现）"
        nullable: true

api_models: []
---
