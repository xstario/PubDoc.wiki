## AWS 中安装 K8S 集群

### 准备工作

1. 运维主机一台
2. VPC一个
3. 从 VPC 划分三个子网分别处于不同的可用区用于放置 K8S 节点（K8S 主节点要求为基数，master 高可用应该选择多主结构，最佳实践为每个主节点在不同的可用区，固需要3个可用区）
4. 从 VPC 中划分三个子网用于放置基础设置（裸机直接安装的服务，如 kafka, es 等），子网可用区应该和 3 中的子网保持一致
5. 安装工具集 kubectl, kops, awscli, ssh-keygen
6. 为运维主机配置 AWS 权限和环境


> 目前版本：KOPS: 1.12.1, kubectl: 1.12.9

**安装 KOPS**

```shell
curl -Lo kops https://github.com/kubernetes/kops/releases/download/1.12.1/kops-linux-amd64
chmod +x ./kops
sudo mv ./kops /usr/local/bin/

```

**安装 kubectl**

```shell
curl -Lo kubectl https://storage.googleapis.com/kubernetes-release/release/v1.12.9/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl

```

**安装 awscli **

```shell
pip install awscli

```
> aws cli 安装需要：
>  Python 2.6.5 或更高版本
>  pip 安装


**配置 AWS 环境**

参照文档： https://github.com/kubernetes/kops/blob/master/docs/aws.md

注意: Configure DNS 开始的内容请忽略，按本文档后续步骤操作


**生成 ssh key**

```shell

ssh-keygen -t rsa -C "xxxx@xxx.com"

```

> xxxx@xxx.com 替换可替换为任意邮件地址，改邮件地址仅作为标识，无任何实际作用，可随便填写
> 密钥生成过程中需要输入私钥密码，为方便起见，建议三个回车跳过（空密码）

以上语句生成密钥对：

.ssh/id_rsa  私钥 （该私钥是将来用来 SSH 登录 K8S 节点机器的密钥，请妥善保存）
.ssh/id_rsa.pub 公钥

### 开始安装 K8S 集群

保存如下内容为  kops.sh

```shell

#!/bin/bash

#kops cluster creation
  
export AWS_ACCESS_KEY_ID=$(aws configure get aws_access_key_id)
export AWS_SECRET_ACCESS_KEY=$(aws configure get aws_secret_access_key)
export NODE_SIZE=${NODE_SIZE:-c5.xlarge}  #<<< 这里计算据节点的 EC2 实例类型
export MASTER_SIZE=${MASTER_SIZE:-c5.large} #<<< 这里为主节点的 EC2 计算类型
export ZONES=${ZONES:-"ap-northeast-1a,ap-northeast-1c,ap-northeast-1d"} #<<< K8S 和基础设置子网所在的可用区内
export KOPS_STATE_STORE="s3://eunex-kops" #<<< S3 buket 名称
export IMAGE=${IMAGE:-ami-06bc59f259152b7bb} 
export VPC=${VPC:-vpc-08b85baaead200481} #<<< VPC的 ID
export ACCESS_CDIR=${ACCESS_CDIR:-10.0.0.0/16} #<<< VPC 的网络 CDIR
export SUB_NETS=${SUB_NETS:-"subnet-0411e218ee45ccd60,subnet-0fcbe851a5cad0486,subnet-0ad56896383761bbc"} #<<< K8S 节点所在的三个子网
export UT_SUB_NETS=${UT_SUB_NETS:-"subnet-031a42d035d5a9861,subnet-019cea7225842f217,subnet-0b945ea557371ae09"} #<<< 基础设施所在的三个子网

kops create cluster eunex.k8s.local \
--cloud aws \
--cloud-labels "Environment=Production" \
--associate-public-ip=false \
--api-loadbalancer-type internal \
--node-count 1 \
--image $IMAGE \
--zones $ZONES \
--subnets $SUB_NETS \
--utility-subnets $UT_SUB_NETS \
--node-size $NODE_SIZE \
--master-count 3 \
--master-size $MASTER_SIZE \
--master-zones $ZONES \
--networking calico \
--topology private \
--kubernetes-version 1.12.9 \
--yes


```
注意:

集群名称必须以 k8s.local 结束，否则需要配置 AWS DNS

cloud-labels 可以替换为你想要设置的EC2 实例的 label

--node-count 1 请勿修改，首次创建出集群后还需要滚动更新来修改配置，过多的节点会导致滚动更新集群过慢

#<<< 注释的部分的内容根据实际情况填写

运行 kops.sh

```shell
sudo ./kops.sh
```

上述 shell 执行完成后需要等待集群创建. 如下命令检查集群状态

```shell
export KOPS_STATE_STORE=s3://eunex-kops
kops validate cluster eunex.k8s.local
```

> eunex.k8s.local 为集群名称, s3://eunex-kops 为 s3 存储桶名称
> 当只有一个集群时 kops 命令可以省略集群名称，如上命令可简化为 kops validate cluster

为方便 kops 命令执行建议向系统添加 KOPS_STATE_STORE 环境变量（在 /ect/bashrc 中添加行： export KOPS_STATE_STORE=s3://eunex-kops 后 source /etc/bashrc ）

当 kops validate cluster 返回所有 node status 为 ready 时表示集群安装成功

###  k8s 集群配置

**集群配置**

执行如下命令：

```shell
kops edit cluster eunex.k8s.local
```

在打开的配置文件中添加如下内容 ( **注意配置节位置** )：
1. 禁用 httpbasic 身份认证

```shell
spec:
  kubeAPIServer:
    disableBasicAuth: true
```

2. 启用 coreDNS
```shell
spec:
  kubeDNS:
    provider: CoreDNS
```

3. 配置 docker 私有仓库

如果仓库使用 https (受信证书)：

```shell
spec:
  docker:
    registryMirrors:
    - https://registry.example.com
```

如果仓库使用 http：

```shell
spec:
  docker:
    insecureRegistries:
    - http://registry.example.com
```


4. 配置 node-exporter

```shell

spec:
 fileAssets:
  - name: node-exporter-install
    path: /usr/admin/node-exporter-install.sh
    roles:
      - Node
      - Master
    content: |
      #!/bin/bash
      file_name="node_exporter-0.18.1.linux-amd64"
      dir="/usr/local/prome_node_exporter"
      if [ ! -d "${dir}" ]; then
      mkdir $dir
      curl https://github.com/prometheus/node_exporter/releases/download/v0.18.1/${file_name}.tar.gz -Lo ${dir}/${file_name}.tar.gz --progress
      cd $dir
      tar -zxvf ${file_name}.tar.gz
      chmod +x ./${file_name}/node_exporter
      fi
hooks:
  - name: node-exporter-install.service
    roles:
      - Node
      - Master
    useRawManifest: true
    manifest: |
      [Unit]
      Description=The node exporter install
      After=network.target
      [Service]
      Type=oneshot
      RemainAfterExit=yes
      ExecStart=/bin/bash -x /usr/admin/node-exporter-install.sh
  - name: node-exporter.service
    roles:
      - Node
      - Master
    useRawManifest: true
    manifest: |
      [Unit]
      Description=The node exporter service for prometheus
      After=network.target node-exporter-install.service
      [Service]
      ExecStart=/usr/local/prome_node_exporter/node_exporter-0.18.1.linux-amd64/node_exporter
      ExecStop=/bin/kill -s QUIT $MAINPID
      Restart=on-failure 
      RestartSec=30s
      KillMode=process
      [Install]
      WantedBy=multi-user.targe

```

> 注意缩进（每个段落 2 个空格缩进）

编辑配置后保存，如果退出没有报错表示配置已经存储

**集群扩容**

执行如下命令：

```shell
kops edit ig nodes
```

在打开的配置文件中修改配置，例如集群需要 50 个节点，最大允许 60 个节点来做弹性扩容：

```shell

spec:
  maxSize: 60
  minSize: 50
```

编辑配置后保存，如果退出没有报错表示配置已经存储


### 更新集群配置：

```shell
kops update cluster eunex.k8s.local --yes

```

检查是否需要滚动更新（上述修改均需要滚动更新）

```shell

kops rolling-update cluster eunex.k8s.local

```

当执行结果表格中 Need Update 有超过1 的行时表示有节点需要更新，执行滚动更新（如果都为 0 不需要执行）"

```shell

kops rolling-update cluster eunex.k8s.local --yes

```

**注意：滚动更新耗时较长，为避免执行过程中网络中断终端退出导致更新异常，建议上述命令放到后台进行, 同时为避免后台任务向终端不停输出影响其他操作，应该重定向输出**

```shell

kops rolling-update cluster eunex.k8s.local --yes > ./update.log &

```

滚动更新过程中可观察 AWS 控制台，查看 EC2 状态，同时配合 kops validate cluster 命令检查集群状态。








