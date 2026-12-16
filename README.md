# FGCN


FEM-Graph Convolutional Network for Deformation Field Estimation of Slope with Limited Monitoring Data

## 数据说明与勘误（Data Clarification and Correction）

由于该边坡的现场变形监测工作持续时间长达三年，监测期间部分监测仪器出现失效、更换及观测设施重建等情况，导致个别测点的位移监测序列存在不连续性。

由于作者在整理数据及编制论文表格时的疏忽，论文表2（Table 2）中TP-06和TPXZ-04两个测点的实测位移与公开数据集中的数值存在差异，涉及监测仪器更换及观测设施重建前后的累计位移基准衔接问题。


上述数据的具体更正如下：

| Monitoring Point | Data Type | Table 2 (mm) | Original Public Dataset (mm) |
|------------------|-----------|--------------|------------------------------|
| TP-06 | Measured displacement | 125.3 | 138.3 |
| TPXZ-04 | Measured displacement | 70.9 | 130.9 |

----
训练集的最大单点实际变形误差达到123.4mm，测试集单点实际与模拟的变形误差达到95.6mm。
文件展示了从数据匹配到运行结果的完整过程，具体的参数如何设置的请参考代码文件。
