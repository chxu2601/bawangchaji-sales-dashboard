# 霸王茶姬销量数据分析可视化平台

基于 **Python Flask + SQLite + ECharts** 的销量数据分析可视化平台，分析 15 座城市、8 款产品 2025 全年的销售数据。

## 功能

- KPI 总览：总销量、总营收、记录条数、平均会员占比
- 月度销量与营收趋势（折线 + 柱状双轴）
- 产品销量排名 / 品类占比环形图
- 城市营收排名 / 季节对比 / 天气影响 / 营销活动效果
- 城市 × 产品热力图
- 节假日对比 / 折扣分析

## 技术栈

| 技术 | 用途 |
| --- | --- |
| Python 3 | 运行环境 |
| Flask | 后端 API + 静态托管 |
| SQLite | 轻量数据库（首次启动自动由 CSV 初始化） |
| ECharts 5 | 前端图表（CDN 引入） |
| HTML / CSS / JS | 页面与交互 |

## 项目结构

```
bawangchaji-sales-dashboard/
├── backend/
│   └── app.py                # Flask 后端 + API
├── data/
│   └── bawangchaji_sales.csv # 原始销售数据
├── frontend/
│   ├── index.html
│   ├── css/style.css
│   └── js/charts.js
├── requirements.txt
└── README.md
```

## 快速开始

```bash
pip install -r requirements.txt
python backend/app.py
```

首次启动时会自动读取 CSV 创建 `backend/bawangchaji.db`。
浏览器访问 <http://127.0.0.1:8080>。

## API 接口

| 接口 | 说明 |
| --- | --- |
| `GET /` | 看板页面 |
| `GET /api/summary` | KPI 总览 |
| `GET /api/monthly` | 月度趋势 |
| `GET /api/product_rank` | 产品排名 |
| `GET /api/category_pie` | 品类占比 |
| `GET /api/city_rank` | 城市排名 |
| `GET /api/season` | 季节对比 |
| `GET /api/weather` | 天气影响 |
| `GET /api/campaign` | 营销活动 |
| `GET /api/holiday` | 节假日对比 |
| `GET /api/discount` | 折扣分析 |
| `GET /api/city_product` | 城市×产品热力图 |

## 数据说明

`data/bawangchaji_sales.csv` 为模拟销售数据，覆盖 2025 全年、15 个城市、8 款产品。
