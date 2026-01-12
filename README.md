# Polymarket 刷交互门户

Vue 3 + TypeScript 的前端工程骨架，用于批量管理账户、双数对刷、批量 redeem 等工作流。

## 运行

```bash
npm install
npm run dev
```

## 功能概览（Mock）

- 批量管理多个账户（导入私钥、查看余额/vol）
- 支持双数账户对刷（mock）
- 查询账户交易量（mock）
- 支持 redeem 提取（mock）
- 支持多账户同时 buy/sell（mock）
- 支持 slug/market 信息展示（mock）
- 显示 CLOB 订单簿（mock）

## 接入建议

- 接入 Gamma API 获取 slug/market 与结算时间
- 接入 CLOB API 获取订单簿与下单执行
- 私钥与批量操作建议转移到后端/本地加密
