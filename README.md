# Jiaolong DSMS datasets

<div align="center">
    <img src="https://github.com/songqiaohu/pictureandgif/blob/main/jiaolong-1.png?raw=true" width="50%">
</div>

The National Deep Sea Center in Qingdao, Shandong, China, collected these measurements during a dive of the Jiaolong deep-sea manned submersible (DSMS) on March 19, 2017. The dataset supports research on real-time safety assessment (RTSA) of dynamic systems. Measurement units are withheld.

## Choosing a V2 file

Use **V2-Original** for online evaluation in the original stream order. This is the former `Jiaolong_DSMS_V2.csv` with a new filename and unchanged contents. **V2-Init51** and **V2-Init67** offer two alternative sample orders for experiments with a preselected initial labeled set.

All three files contain the same 30,000 observations. Each row has 24 monitored variables and a `Label` value. The full dataset contains 10,512 observations with label 0, 10,974 with label 1, and 8,514 with label 2. Only the row order differs.

### Class counts in the first 200 samples

| CSV file | Label 0 | Label 1 | Label 2 |
| --- | ---: | ---: | ---: |
| [Jiaolong_DSMS_V2-Original.csv](./Jiaolong_DSMS_V2-Original.csv) | 97 | 1 | 102 |
| [Jiaolong_DSMS_V2-Init51.csv](./Jiaolong_DSMS_V2-Init51.csv) | 55 | 43 | 102 |
| [Jiaolong_DSMS_V2-Init67.csv](./Jiaolong_DSMS_V2-Init67.csv) | 30 | 68 | 102 |

### Initialization and online evaluation

Only one of the first 200 observations in V2-Original has label 1. To reduce this initial class imbalance and improve coverage across safety levels, V2-Init51 and V2-Init67 bring selected observations from later in the stream into the initial labeled set. Under this protocol, the model uses the first 200 samples for initialization and the remaining 29,800 for online evaluation in their original relative order.

**初始化与在线评估**　原始数据流的前 200 条样本中，只有 1 条的标签为 1，类别分布严重不均衡。为使各安全等级在模型初始化阶段都有足够的样本，V2-Init51 和 V2-Init67 分别从数据流后段预先选取 51 条和 67 条样本，与早期样本共同构成包含 200 条样本的初始标注集。其余 29,800 条样本保持原有相对时序，用于在线评估。

Each variant moves one contiguous block of rows from V2-Original. Row numbers start at 1 and exclude the header. The order within each block stays the same.

| Variant | Rows in V2-Original | Rows after the move | Labels in the moved block |
| --- | ---: | ---: | --- |
| V2-Init51 | 18,899–18,949 | 139–189 | 9 with label 0 and 42 with label 1 |
| V2-Init67 | 21,099–21,165 | 100–166 | 67 with label 1 |

The choice of file changes which observations enter both initialization and evaluation. Report the filename and initialization size when sharing results. For strictly chronological evaluation, use V2-Original.

## V2 monitored variables

| Monitored Variable                             | Chinese description            |
| --- | --- |
| Roll Angle of Motion Sensor      | 运动传感器横倾角          |
| Pitch Angle of Motion Sensor     | 运动传感器纵倾角          |
| Yaw Angle of Motion Sensor       | 运动传感器航向角          |
| Velocity in Bow Direction of Motion Sensor | 运动传感器艏向速度        |
| Roll Velocity of Motion Sensor   | 运动传感器横摇速度        |
| Pitch Velocity of Motion Sensor  | 运动传感器纵倾速度        |
| Salinity                         | 盐度                       |
| Temperature                      | 温度                       |
| Depth                            | 深度                       |
| Velocity                         | 速度                       |
| Thrust in X-axis                 | x轴向推力                 |
| Thrust in Y-axis                 | y轴向推力                 |
| Thrust in Z-axis                 | z轴向推力                 |
| Moment about X-axis              | 绕X轴力矩                 |
| Moment about Y-axis              | 绕Y轴力矩                 |
| Moment about Z-axis              | 绕Z轴力矩                 |
| Oxygen Concentration             | 氧气浓度                   |
| Carbon Dioxide Concentration     | 二氧化碳浓度               |
| Cabin Pressure                   | 舱内压力                   |
| Cabin Temperature                | 舱内温度                   |
| Cabin Humidity                   | 舱内湿度                   |
| Emergency Hydraulic Source Pressure | 应急液压源压力           |
| Backup 2                         | 备份2                     |
| Backup 3                         | 备份3                     |

## Safety levels

| Safety level | Description |
| --- | --- |
| **Level I** | The submersible is operating safely. The internal system is healthy and the external environment poses no safety risks. |
| **Level II** | The submersible is in a mildly unsafe state. External risks or controllable internal abnormalities may be present. |
| **Level III** | The submersible is in an unsafe state. External risks or internal abnormalities may endanger the system. |

## Visualization

<div align="center">
    <img src="https://github.com/songqiaohu/pictureandgif/blob/main/variable-1.png?raw=true" width="50%">
</div>

<div align="center">
    <img src="https://github.com/songqiaohu/pictureandgif/blob/main/Jiaolong_dataset-1.png?raw=true" width="50%">
</div>

## Citation

```
@article{liu2022OABL,
  title={An Online Active Broad Learning Approach for Real-Time Safety Assessment of Dynamic Systems in Nonstationary Environments},
  author={Liu, Zeyi and Zhang, Yi and Ding, Zhongjun and He, Xiao},
  journal={IEEE Transactions on Neural Networks and Learning Systems},
  year={2022},
  doi={10.1109/TNNLS.2022.3222265},
  publisher={IEEE}
}
@INPROCEEDINGS{10295743,
  author={Liu, Zeyi and Hu, Songqiao and He, Xiao},
  booktitle={2023 CAA Symposium on Fault Detection, Supervision and Safety for Technical Processes (SAFEPROCESS)},
  title={Real-time Safety Assessment of Dynamic Systems in Non-stationary Environments: A Review of Methods and Techniques},
  year={2023},
  volume={},
  number={},
  pages={1-6},
  doi={10.1109/SAFEPROCESS58597.2023.10295743}}
```

## Notes

- V2 was released on October 27, 2023. It includes more monitored variables and more detailed descriptions than [V1](./Jiaolong_DSMS_V1.csv).
- For questions, contact the THU-FDD research group, Department of Automation, Tsinghua University, at liuzy21@mails.tsinghua.edu.cn or hsq23@mails.tsinghua.edu.cn.
