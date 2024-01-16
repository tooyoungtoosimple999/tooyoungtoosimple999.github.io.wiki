# 检查Pod事件

执行 kubectl describe pod -n <命名空间> <pod名> 命令，查看结果中最下面的Events事件内容。

常见的Pod异常状态：

Pending、CrashLoopBackOff、ContainerCreating、Terminating、Evicted、ContainerStatusUnknown.

# 1. Pending

Pod处于 Pending 状态标识当前集群中无满足其资源需求的节点，导致Pod无法被调度。

Pod Pending在K8s中表示该Pod已经被K8s接受，但尚未被调度到具体的节点上运行。K8s调度器会根据集群的资源和调度策略来选择合适的节点来运行该Pod。

始终处于Pending状态可能是由于集群资源不足或调度器的调度策略异常。

## 1.1 检查CPU、内存、大页等基础资源是否充足

### 1.1.1 检查pod资源需求

Pod的资源需求可以在VNFD、TOSCA模板中找到，也可以在后台执行 describe | grep -i -A 10 requests 命令查询到。

常见的pod基础资源一般包括cpu、memory、hugepages等。

### 1.1.2 获取节点选择算符

执行 kubectl describe pod -n ${NAMESPACE} ${POD_NAME} | grep -i -A 5 node-selectors：

### 1.1.3 根据1.1.2中得到的节点选择算符查找备选调度节点

执行 kubectl get node -l ${KEY_0}=${VALUE_0},${KEY_1}=${VALUE_1}, 命令的输出结果就是pod的备选调度节点。

### 1.1.4 分析备选节点的可分配资源

执行 kubectl describe node ${NODE_NAME} | grep -iE -A 20 "allocatable: | allocated"

结果中包含了总可分配资源Allocatable和当前已分配资源 Allocated，allocatable-allocated 即为当前可分配的资源。即可计算出当前可分配资源是否充足。

## 1.2 检查节点是否为Unreachable/NotReady状态。

1.2.1 Unreachable 和 NotReady

节点网络不可达时，k8s会给节点打上 node.kubernetes.io/unreachable 污点。若节点长时间不上报状态，k8s还将给节点打上 node.kubernetes.io/notready 污点。k8s调度pod时会排除带有这两个污点的节点。