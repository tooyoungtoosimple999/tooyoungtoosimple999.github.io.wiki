# 检查Pod事件

执行 kubectl describe pod -n <命名空间> <pod名> 命令，查看结果中最下面的Events事件内容。

常见的Pod异常状态：

Pending、CrashLoopBackOff、ContainerCreating、Terminating、Evicted、ContainerStatusUnknown.

## 1. Pending

Pod处于 Pending 状态标识当前集群中无满足其资源需求的节点，导致Pod无法被调度。

Pod Pending在K8s中表示该Pod已经被K8s接受，但尚未被调度到具体的节点上运行。K8s调度器会根据集群的资源和调度策略来选择合适的节点来运行该Pod。

始终处于Pending状态可能是由于集群资源不足或调度器的调度策略异常。

### 1.1 检查CPU、内存、大页等基础资源是否充足

1.1.1 Pod的资源需求可以在VNFD、TOSCA模板中找到，也可以在后台执行 describe | grep -i -A 10 requests 命令查询到。

1.1.2 执行 
