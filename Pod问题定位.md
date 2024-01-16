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

节点网络不可达时，k8s会给节点打上 node.kubernetes.io/unreachable 污点。若节点长时间不上报状态，k8s还将给节点打上 node.kubernetes.io/notready 污点。k8s调度pod时会排除带有这两个污点的节点。

定位时可以登录PaaS后台，执行 kubectl get node -o wide | grep NotReady 命令查看是否有节点NotReady状态。

也可以通过执行ping命令检查网络是否连通。

## 1.3 节点亲和性/节点选择运算符

在模板中定义 nodeSelector 或者 nodeAffinity 属性来实现精准调度Pod到期望的主机池，其形式为 key=value，若一个节点对于Pod是可调度的，则其需要同时拥有所有 nodeSelector 及 nodeAffinity 中定义的标签。可通过 kubectl describe 查看Pod调度失败的描述，若包含 X nodes didn't match Pod's node affinity/selector 描述，则表示当前集群中存在X个不满足Pod模板中定义的NodeAffinity(节点亲和性)、NodeSelector(节点选择算符)的节点。

### 1.3.1 X nodes didn't match Pod's node selector

K8s在调度过程中将主机划分成做个主机组，每个主机组负责相对独立的业务，因此同一业务的Pod应该被调度到同一主机组中。K8s通过节点选择运算符来支持将主机划分成多个主机组，节点选择算符中定义的实际上就是节点的标签，给节点打上不同的标签，实际上就是将其划分到不同的主机组当中。

X nodes didn't match Pod's node selector 报错，一般是因为节点数量不够导致的。即Pod过多或者节点数量过少。

定位中，首先用kubectl describe pod查看Pod定义的NodeSelector，然后用kubectl get pod查看满足NodeSelector的节点，判断调度失败到底是因为Pod过多还是节点数量过少。

若节点数量少于Pod的实例数量，则可能是部署模板(VNFD、TOSCA)中的节点标签配置问题或虚拟机纳管失败导致的，或存在NotReady节点导致实际可用节点数量小于Pod实例数量。

### 1.3.2 X nodes didn't match Pod's node affinity

X nodes didn't match Pod's node affinity 报错，一般是因为pod的调度策略与节点亲和性不匹配导致的。

即Node Affinity是一种调度策略，用于将Pod调度到与其标签匹配的节点上。如果Pod的标签与节点的标签不匹配，则Pod将无法调度到该节点上，从而导致此错误。

定位中可通过查看Pod的节点调度策略和节点网络是否存在异常。

## 1.4 Pod Pending 总结

Pod被创建后，需要调度到某一节点上才能运行，对于1个Pod，一个节点是可调度的，需要同时满足以下条件：

1.满足Pod的资源需求

2.无Pod污点，常见的Pod污点包括节点状态异常not ready，以及网络不可通unreachable等。

3.节点上不存在与当前Pod反亲和性的Pod。

4.节点满足Pod模板中定义的、强制性的节点亲和性。

在定位时，执行 kubectl describe pod -n ${NAMESPACE} ${POD_NAME} | grep FailedScheduling 命令，检查返回结果中的失败提示信息。对照1.1-1.3中的相关描述进行定位。