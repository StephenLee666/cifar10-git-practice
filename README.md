# CIFAR-10 图像分类实验

班级：机器241（科创）

姓名：李俊彦

学号：32407700127

用 PyTorch 在 CPU 上训练一个两层卷积网络。实验入口是 `cifar10_tutorial.ipynb`，模型权重保存在 `cifar_net.pt`。

## 运行

使用 Python 3.12、PyTorch 2.7.1 CPU 版、torchvision 0.22.1、Matplotlib 和 Jupyter。在项目目录打开笔记本并从头运行全部单元。首次运行会下载 CIFAR-10 到 `data/`。

每批 4 张，学习率 0.001，SGD 动量 0.9，共 2 轮。随机种子设为 42。

## 来源

笔记本改编自 [PyTorch Tutorials 的 Training a Classifier](https://github.com/pytorch/tutorials/blob/985b9614dfbd81bfbe188b9f40a47805387bc1aa/_downloads/4e865243430a47a00d551ca0579a6f6c/cifar10_tutorial.ipynb)，许可证见 `LICENSE`。数据来自 [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html)。
