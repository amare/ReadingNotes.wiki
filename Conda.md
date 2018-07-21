
## conda intall
通过dockerfile使用conda安装软件时，需要在当前层就执行以下命令进行清理，以减少镜像体积
```bash
conda clean -tipsy
```
