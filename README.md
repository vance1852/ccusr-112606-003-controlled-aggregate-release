# 抽检汇总的主体保护与跨查询披露核准

合成清册列出启动前的关系及设备事实。两份事件使用同一清册，分别从头开始。出现于记录中的请求不保证已经受理，结果记录可能比申请更晚到达。

## 资料约定

`examples/inventory.json` 是清册。事件文件每行一个 JSON 对象，`at` 为到达记录端的演练时钟，同一时刻按文件顺序。业务发生顺序另由实际的事务位置、版本或设备观察给出。字段解释如下。

rows 每行是 [shop,region,category,flag]，flag 为人工认定的 0/1。按规定范围给出的计数是至少一条 flag=1 的不同门店数，参与主体数也按不同门店计算，分类可重叠。min_subjects 是直接交付的最小参与主体数。公开分组由各自 region/category 可用值构成；被保护量是参与门店数小于该阈值的非空交叉分组的 flag 主体数。核准以已知分组成员和主体在组内标记取值 0/1 为先验，不同组可有各自标记，但同一统计断面原始分组成员与这些标记决定粗粒度去重计数。revision_scope 只列明两个断面之间被更改记录可能影响的范围，据此承认其余部分仍能对照。各研究员共享同一 audience 的披露记录。

examples/shift.jsonl 是值班记录，examples/comparison.jsonl 是独立对照。

## 本地运行

在项目根目录使用 Python 3.11 和标准库中的 SQLite。

```sh
python3 sources.py examples
python3 -m unittest discover -s tests -v
```

浏览程序将原样资料导入内存库，显示各来源记录数和 SQLite 完整性结果。使用 `--database` 可选定一个新文件持有同样的原始资料。
