# Jiaolong DSMS datasets

<div align="center">
    <img src="https://github.com/songqiaohu/pictureandgif/blob/main/jiaolong-1.png?raw=true" width="50%">
</div>

The National Deep Sea Center in Qingdao, Shandong, China, collected these measurements during a dive of the Jiaolong deep-sea manned submersible (DSMS) on March 19, 2017. The dataset supports research on real-time safety assessment (RTSA) of dynamic systems. Measurement units are withheld.

## Choosing a V2 file

All three versions contain the same 30,000 samples with 24 features each. Labels 0, 1, and 2 occur 10,512, 10,974, and 8,514 times, respectively.

**V2-Original** preserves the original stream order. **V2-Init51** and **V2-Init67** move 51 and 67 samples, respectively, from later in the stream into the first 200 positions.

The original data stream exhibits severe class imbalance in its early stages. To ensure that each safety level was adequately represented during model initialization, we preselected samples from different safety levels to form the initial labeled set of 200 samples in the V2-Init51 and V2-Init67 experiments. We then evaluated the model online using the remaining 29,800 samples in their original relative order.

**Label counts in the first 200 samples**

| CSV file | Rows moved (original → new) | Label 0 | Label 1 | Label 2 |
| --- | --- | ---: | ---: | ---: |
| [V2-Original](./Jiaolong_DSMS_V2-Original.csv) | None | 97 | 1 | 102 |
| [V2-Init51](./Jiaolong_DSMS_V2-Init51.csv) | 18,899–18,949 → 139–189 | 55 | 43 | 102 |
| [V2-Init67](./Jiaolong_DSMS_V2-Init67.csv) | 21,099–21,165 → 100–166 | 30 | 68 | 102 |

Row numbers start at 1 and exclude the header.

## V2 monitored variables

| Columns 1–8 | Columns 9–16 | Columns 17–24 |
| --- | --- | --- |
| Roll Angle of Motion Sensor | Depth | Oxygen Concentration |
| Pitch Angle of Motion Sensor | Velocity | Carbon Dioxide Concentration |
| Yaw Angle of Motion Sensor | Thrust in X-axis | Cabin Pressure |
| Velocity in Bow Direction of Motion Sensor | Thrust in Y-axis | Cabin Temperature |
| Roll Velocity of Motion Sensor | Thrust in Z-axis | Cabin Humidity |
| Pitch Velocity of Motion Sensor | Moment about X-axis | Emergency Hydraulic Source Pressure |
| Salinity | Moment about Y-axis | Backup 2 |
| Temperature | Moment about Z-axis | Backup 3 |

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
