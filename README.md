# Jimmy 股票助手

独立手机网页：A股短线候选、港股动量候选、Markdown 报告导出。

## 架构
- 前端：GitHub Pages（静态网页）
- 行情后端：Supabase Edge Function `stock-assistant`
- 行情源：Tushare Pro
- Tushare Token 仅保存在 Supabase Edge Function Secrets，绝不写入浏览器文件。

## 部署
仓库启用 GitHub Pages，Source 选择 GitHub Actions。工作流会发布仓库根目录。

## 当前筛选口径
A股：当日涨幅、换手率、量比、大单净流入、涨停状态综合排序。
港股：当日涨幅与成交额排序。当前接口没有可靠的主题分类/资金流字段，因此不推断概念题材。
参考价位按收盘价计算：观察区间约 -1.5% 至 +1%，风控参考 -5%，目标参考 +8%。仅用于研究，不是交易指令。

## 安全
- 前端不包含 Tushare Token 或 STOCK_API_KEY。
- Edge Function 限制来源 Origin，并做进程内简单频率限制；这不是强认证系统，不应视为防御恶意流量的完整方案。
- 不提供自动下单。
