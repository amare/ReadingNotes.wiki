
> 该目录下的文件主要用于预拉取镜像，用于加快用户创建环境的速度

操作步骤:

1. 根据带有时间戳的新的一批镜像(notebook_version目录下)，替换image_pre_pull.yaml文件的image字段值(有时间会脚本化这一步)  

2. 切换到需要进行镜像预拉取的集群, 以ht1集群为例，执行以下命令  

```bash
./image_pre_pull.sh ht1_mlp_ip.list
```
   会实时显示当前拉取进度，一般需要花费一个半小时左右，才能够拉取完毕。  

3. 去掉镜像的时间戳，并推送到镜像仓库，在**镜像制作完成的jenkins机器**上，以0.8.7版本为例，执行以下命令

```bash
./push_images_without_timestamp.sh ./notebook_version/notebook0.8.7-with-timestamp.list
```

### 目录结构
* `ht1_mlp_ip.list` - 当前ht1上面部署的机器ip列表
* `kc1_mlp_ip.list` - 当前kc1上面部署的机器ip列表
* `notebook_version` - 带有时间戳的notebook历史版本目录
* `image_pre_pull.sh` - 镜像预拉取的脚本
* `push_images_without_timestamp.sh` - 去掉镜像时间戳并推送到镜像仓库的脚本
