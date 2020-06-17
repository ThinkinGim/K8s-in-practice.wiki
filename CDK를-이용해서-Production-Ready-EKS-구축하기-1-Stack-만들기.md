## Stack 구성
### Subnets
- Subnet: EKS 에서 node가 deploy될 subnet 환경을 신규로 생성. private layer 로써 communication이 필요한 외부 요소와는 VPC endpoint를 통하여 동작할 수 있도록 해당 stack에는 신규 VPC endpoint 로 포함되어 있음. (ec2, ecr, drk(ecr_docker), s3)
- InterfaceVpcEndpoint 에 mapping 되는 Security Group 도 생성 됨
- kip_net.Subnets 클래스로 정의되어 있음
#### 생성자의 주요 parameters
- id="Stack_ID" # 생성될 stack의 ID
- vpc_id="vpc-id" # subnet 이 위치할 VPC의 ID, 기존 VPC를 import 함
- az_cidr=dict({"region-name": ["cidr/0"], "region-name": ["cidr/0"]}) # subnet 의 AZ와 할당될 주소 범위CIDR
```python
#!/usr/bin/env python3

from aws_cdk import core
from kip_eks import (
    EksStack,
    Stack_Parameter_Group
)
from kip_net import (
    Subnets
)

app = core.App()

kip_env=core.Environment(account="12345678", region="region-name")

subnet_for_ops = Subnets(app, id="kip-net-ops", vpc_id="vpc-id", az_cidr=dict({"region-name": ["10.0.10.0/24"], "region-name": ["10.0.20.0/24"]}), env=kip_env)

app.synth()
```
#### cdk cli: synth & deploy
```bash
cdk --app "python3 app-test.py" synth kip-net-ops
cdk --app "python3 app-test.py" deploy kip-net-ops
```

### EKS(Kubernetes Cluster)
- kip_eks.EksStack 클래스로 정의되어 있음
- EKS Cluster 을 생성함
- 생성된 Cluster 는 API server endpoint access = public 으로 설정되어 있음. private only 설정으로 변경 필요
#### 생성자의 주요 parameters
- id="Stack_ID" # 생성될 stack의 ID
- params=Stack_Parameter_Group # cluster_id, vpc_id 그리고 상위 단계에서 생성한 subnets 리스트를 파라미터로 넘겨줌
```python
kip_cluster = EksStack(app, id="kip-cluster", params=Stack_Parameter_Group(cluster_id="kip-cluster", vpc_id="vpc-id", subnets=subnet_for_ops.subnets), env=kip_env)
```
#### cdk cli: bootstrap, synth & deploy
```bash
# CdkToolkit을 먼저 생성, s3 bucket 을 생성하여 EksStack 에서 필요한 asset 을 저장
cdk --app "python3 app-test.py" bootstrap aws://[account]/[region-name]
cdk --app "python3 app-test.py" synth "*"
cdk --app "python3 app-test.py" deploy kip-cluster
```

### Nodegroup
- kip_eks.Nodegroup 클래스로 정의되어 있음
- 생성된 EKS Cluster 에 Nodegroup 을 추가
#### 생성자의 주요 parameters
- id="Stack_ID" # 생성될 stack의 ID
- target_cluster=kip_cluster.cluster # 이전 단계에서 생성된 cluster 를 넘겨줌
- vpc_id # vpc id
- vpc_subnets=subnet_for_ops.subnets # 생성된 subnets 을 넘겨줌
```python
NodegroupStack(app, id="kip-ng-ops", target_cluster=kip_cluster.cluster, vpc_id="vpc-id", vpc_subnets=subnet_for_ops.subnets, env=kip_env)
```
#### cdk cli: synth & deploy
```bash
cdk --app "python3 app-test.py" synth "*"
cdk --app "python3 app-test.py" deploy kip-ng-ops
```

## 전체 코드: app-test.py
```python
#!/usr/bin/env python3

from aws_cdk import core
from kip_eks import (
    EksStack,
    Stack_Parameter_Group
)
from kip_net import (
    Subnets
)

app = core.App()

kip_env=core.Environment(account="12345678", region="region-name")

subnet_for_ops = Subnets(app, id="kip-net-ops", vpc_id="vpc-id", az_cidr=dict({"region-name": ["10.0.10.0/24"], "region-name": ["10.0.20.0/24"]}), env=kip_env)

kip_cluster = EksStack(app, id="kip-cluster", params=Stack_Parameter_Group(cluster_id="kip-cluster", vpc_id="vpc-id", subnets=subnet_for_ops.subnets), env=kip_env)

NodegroupStack(app, id="kip-ng-ops", target_cluster=kip_cluster.cluster, vpc_id="vpc-id", vpc_subnets=subnet_for_ops.subnets, env=kip_env)

app.synth()
```