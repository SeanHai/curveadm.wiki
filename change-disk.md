集群换盘
===

* [第 1 步：提交新增磁盘列表](#第-1-步提交新增磁盘列表)
* [第 2 步：格式化磁盘（CurveBS）](#第-2-步格式化磁盘)
* [第 3 步：拉起服务](#第-3-步拉起服务)

第 1 步：提交新增磁盘列表
---

```shell
$ vim format.yaml
```

```yaml
host:
  - server-host4
  - server-host5
  - server-host6
disk:
  - /dev/sda:/data/chunkserver0:90  # 替换上来的磁盘
  - /dev/sdb:/data/chunkserver1:90  # 替换上来的磁盘
  - /dev/sdc:/data/chunkserver2:90  # 替换上来的磁盘
```

> :warning: **警告：**
>
> `format.yaml` 文件中只需填写新增机器上的磁盘列表即可，**切勿**将已在集群中服务的磁盘列表填入其中，避免造成无法挽回的损失。


第 2 步：格式化磁盘
---

> 此步骤只针对扩容 CurveBS 集群，若扩容的是 CurveFS 集群，请直接跳过此步骤。

```shell
$ curveadm format -f format.yaml
```

第 3 步：拉起服务
---
```shell
$ curveadm start --id serviceId
```
