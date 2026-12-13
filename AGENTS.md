# Repository Guidelines

## 项目结构

- `电商数据分析.ipynb` 是分析入口，包含数据清洗、订单转化、销售趋势及退款和地区分析。
- `tmall_order_report.csv` 是原始订单数据，共 28,010 条记录、7 个字段。字段定义见 `天猫订单成交【真实】数据_readme.md`。
- `picture/` 保存 Notebook 在本地生成的 JPG 图表。修改图表时，同步复核相关结论。

## 本地运行

将 `tmall_order_report.csv` 放在项目根目录，并在该目录使用 Python 3.13.5 执行以下命令。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

打开分析文件并选择 Python 3 内核。Notebook 从根目录读取 CSV，并在 `picture/` 保存图表。图表中文显示异常时，检查 Matplotlib 配置的 `SimHei` 字体是否可用。

## 代码风格与命名

新增 Python 代码使用 4 空格缩进，变量和函数使用有业务含义的 `snake_case`。保留数据列的中文名称，在清洗阶段处理列名尾部空格。用 Markdown 单元格记录指标分母、统计时间范围和业务假设。新增图表沿用描述性中文文件名，例如 `深入_5_全额退款率.jpg`。

## 验证分析改动

修改后重启内核并从头运行全部单元格，确认执行成功、图表正常生成。核对原始数据行列数，并抽查付款率、退款率和销售额的统计口径。付款状态以付款时间是否缺失为准，核对时区分未付款和全额退款。提交前清空 Notebook 输出，确认原始数据及本地图表未进入暂存区。

## 提交与拉取请求

提交信息建议简述具体改动，例如「修正地区未付款率的分母」。拉取请求应说明改动、受影响的指标或图表及验证结果。有对应议题时附链接。图表有变化时，确认可公开后再附上图片。
