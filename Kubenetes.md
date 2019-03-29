# Quick Navigator
* [API](#API)
* [Concept](#Concept)
* [认证机制](https://github.com/amare/ReadingNotes/wiki/%E8%AE%A4%E8%AF%81%E6%9C%BA%E5%88%B6)

## API

## Concept
### Taints-and-Tolerations

## 运维相关

```bash
# 获取所有node，其包含的某个taint值为face(node.bcc.jd.com/dedicated=face)
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.taints[?(@.value=="face")]}{"\n"}{end}' | grep face  
```