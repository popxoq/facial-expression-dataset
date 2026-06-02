# 人脸表情七种表情数据集分享

> 链接: https://pan.baidu.com/s/1M6L1aCvUy5VRVdHd1OnQ0w?pwd=m396 提取码: m396

![效果图](https://i-blog.csdnimg.cn/img_convert/da6dd47d9efeef1097507622cf460620.png)

## 数据集概述

本数据集包含 **15500张人脸图像**，覆盖 **七种典型表情类别**，已按训练集/测试集划分，附带 YOLO 格式标注文件，可直接用于模型训练与评估。

### 类别信息

```yaml
nc: 7
names: ["Surprise", "Fear", "Disgust", "Happiness", "Sadness", "Anger", "Neutral"]
```

| 表情类别 | 中文含义 |
|---------|---------|
| Surprise | 惊讶 |
| Fear | 恐惧 |
| Disgust | 厌恶 |
| Happiness | 高兴 |
| Sadness | 悲伤 |
| Anger | 愤怒 |
| Neutral | 中性 |

### 数据划分

- **训练集（Train）**：12000 张（约 77.4%）
- **测试集（Test）**：3500 张（约 22.6%）

### 数据集结构

```
dataset/
├── train/
│   ├── images/
│   └── labels/
├── test/
│   ├── images/
│   └── labels/
└── data.yaml
```

### 适用场景

1. **人机交互**：智能设备表情识别与响应
2. **智能监控**：异常情绪检测与预警
3. **心理健康**：情绪状态分析与辅助诊断
4. **驾驶员状态监测**：疲劳与情绪检测
5. **表情识别算法研究**：YOLO/ResNet/ViT 等模型训练与对比
