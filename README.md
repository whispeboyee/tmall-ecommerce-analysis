# 天猫订单数据分析

使用 Python 和 Jupyter 分析天猫订单从创建、付款到实际成交的过程。项目包含按日销售和订单走势、订单转化漏斗、金额流失拆解，以及按价格带和地区的付款、退款分析。 [查看分析 Notebook](电商数据分析.ipynb)

## 数据来源

样本包含 28,010 条订单、7 个字段。订单创建日期为 2020 年 2 月 1 日至 29 日，付款日期为 2020 年 2 月 1 日至 3 月 1 日。原始 CSV 含订单明细，发布时仅提供字段说明和数据来源。 [字段说明](天猫订单成交【真实】数据_readme.md) · [和鲸数据来源](https://www.heywhale.com/mw/dataset/5eb60cab366f4d002d779163/file)

如已从数据来源合法取得 CSV，请将其保存到项目根目录，并命名为 `tmall_order_report.csv`。

## 本地运行

使用 Python 3.13.5。在项目根目录打开 PowerShell，执行以下命令。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

打开 `电商数据分析.ipynb`，选择 Python 3 内核，重启内核后运行全部单元格。运行时会创建 `picture/` 并保存 JPG 图表。若中文显示为方框，将 Notebook 中的 `SimHei` 改为系统已安装的中文字体。

GitHub 可静态预览 Notebook。Pyecharts 的交互图可在本地 Jupyter 中查看。 [GitHub Notebook 预览说明](https://docs.github.com/en/repositories/working-with-files/using-files/working-with-non-code-files#working-with-jupyter-notebook-files-on-github)

## 指标口径

| 指标 | 计算口径 |
| --- | --- |
| 付款转化率 | 付款时间非空的订单数 ÷ 样本订单数。 |
| 全额退款率 | 有付款时间且实际支付金额为零的订单数 ÷ 已付款订单数。付款时间缺失的订单归为未付款。 |
| 每日销售额 | 按付款日期汇总买家实际支付金额。 |
| 每日订单数 | 按付款日期分组，统计各日已付款订单数。Notebook 保留了原图名「每日订单创建数走势」。 |
| 价格结构 | 数据没有商品品类字段，现有分析使用订单总金额的价格点和价格带近似描述品类结构。 |
