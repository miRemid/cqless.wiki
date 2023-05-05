# CQLESS网关
网关是cqless关于函数操作的核心枢纽，也是和CQHTTP对应接口对接的中心

## 生成配置文件

首先需要生成cqless所需的配置文件
```shell
cqless gateway init
```
该命令会在路径`$HOME/.local/share`中创建cqless所需的配置文件项目，完整的配置文件路径为`$HOME/.local/share/cqless/cqless.yaml`

请更改配置文件中对应的CNI配置选项，设置好CNI的可执行文件路径已经后续需要保存的文件路径，默认配置为`$HOME/.local/share/cqless/cni`

## 启动
配置完全后，启动cqless
```shell
cqless gateway up
```
# 使用
关于如何创建以及调用函数，请[参考](https://github.com/miRemid/cqless/wiki/%E5%87%BD%E6%95%B0%E6%93%8D%E4%BD%9C)

关于如何接入CQHTTP，请[参考](https://github.com/miRemid/cqless/wiki/%E5%AF%B9%E6%8E%A5CQHTTP)