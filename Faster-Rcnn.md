# 区别
1. RPN+Fast Rcnn,只是把ss生成预选框算法替换成了RPN
1. RPN优势：让候选框生成这一步也变成可学习的深度网络部分，能通过梯度优化，提高准确率，并实现端到端高速的检测流程。
1. 将RPN得到的候选框（anchor经过边框回归参数调整后就是候选框），投影到backbone的输出特征图上，然后ROI pooling，后面就跟Fast Rcnn一样了。

# RPN
1. 用3*3的卷积核对backbone的输出特征图进行卷积，在特征图的每个位置得到1*256的一维向量（256是通道数）。这个卷积不是为了压缩空间，而是为了调整通道数量。
1. 用1*256的一维向量，并联两个1*1卷积，一个输出2k个logits（k是特征图每个位置的anchor个数，每个分类都输出这个anchor为前景和背景的概率，所以*2），一个输出4k个边框回归参数（k是这个位置的anchor个数，*4是xywh）

1. 用3*3 卷积核在特征图的中心点XY位置，和backbone下采样比例，计算出实际对应原图上的位置，即为锚点。
1. 用锚点和设置好锚框数量、长宽比例，生成k个anchor。
1. 对于1000*600*3的图像，经过backbone大概有60*40的大小，以每个位置9个anchor计算，就是60*40*9个anchor。
1. 舍弃跨越边界的anchor，剩余6000个anchor，候选框重叠很多（anchor经过边框回归参数调整后就是候选框），基于候选框的logits，进行NMS，IOU设置为0.7，最后剩下2K个候选框。

# 训练
1. 训练时从60*40*9个anchor中采样256个anchor进行训练，正负样本尽量1:1。
1. 正样本：anchor与groundtruth拥有最大IOU，或者anchor与groundtruth的IOU大于0.7，都视为正样本。
1. 负样本：anchor与所有的groundtruth的IOU小于0.3，视为负样本。
## 联合训练
1. RPN 的输出是 Fast R-CNN 的输入，但 Fast R-CNN 的前向和反向传播也会改变 backbone 的特征图，进而影响 RPN。
1. 于是产生一个关键问题：要训练 RPN，就需要一个稳定的 backbone；要训练 Fast R-CNN，又需要 RPN 生成 proposal；两个互相依赖。
### 步骤 1：训练 RPN（用 ImageNet 预训练的 backbone）

1. backbone 固定为预训练模型

1. 训练 RPN，得到初步 proposal

### 步骤 2：训练 Fast R-CNN（使用步骤 1 的 proposal）

1. backbone 和 RPN 均冻结

1. 用 RPN 产生的 proposal 训练 Fast R-CNN的ROI Pooling之后的全连接部分

### 步骤 3：固定 Fast R-CNN，微调 RPN

1. 使用新的 Fast R-CNN 微调后的 backbone

1. 重新训练 RPN 使其更适配 backbone

### 步骤 4：固定 RPN，再训练 Fast R-CNN

1. 再用更新后的 RPN proposal 训练 Fast R-CNN

#  损失函数
1. 也是分类损失函数+边框回归损失函数
# 预测
1. RPN 在预测阶段生成候选框时，通常会经过 前景概率筛选 + NMS。