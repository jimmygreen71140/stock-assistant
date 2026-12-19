# Jimmy 股票助手

独立手机网页：A股短线候选、港股动量候选、Markdown 报告导出。

## 部署架构
- 页面入口：Supabase Edge Function `stock-assistant-web`
- 行情后端：Supabase Edge Function `stock-assistant`
- 行情源：Tushare Pro
- 源码仓库：GitHub `jimmygreen71140/stock-assistant`
- Tushare Token 仅保存在 Supabase Edge Function Secrets，绝不写入浏览器文件。

页面地址：
`https://zfwksbzcjlcvcrnuyzdz.supabase.co/functions/v1/stock-assistant-web`

## 当前筛选口径
A股：当日涨幅、换手率、量比、大单净流入、涨停状态综合排序。
港股：当日涨幅与成交额排序。当前接口没有可靠的主题分类/资金流字段，因此不推断概念题材。
参考价位按收盘价计算：观察区间约 -1.5% 至 +1%，风控参考 -5%，目标参考 +8%。仅用于研究，不是交易指令。

## 安全
- 前端不包含 Tushare Token 或 STOCK_API_KEY。
- 后端限制网页来源并做进程内简单频率限制；这是个人测试版防滥用措施，不是完整身份认证系统，请勿公开传播页面。
- 不提供自动下单。
