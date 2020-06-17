## CDK
CDK(Cloud Development Kit)은 평소 사용하던 프로그래밍 언어를 사용하여 AWS의 자원들의 생명주기를 관리할 수 있도록 해줌

### 설치
- Node.js >= 10.3.0 이 설치되어 있어야 함
```bash
# https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-up-node-on-ec2-instance.html
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
. ~/.nvm/nvm.sh
nvm install node
node -e "console.log('Running Node.js ' + process.version)"
```
- TypeScript, JavaScript, Python, Java, C# 언어를 사용할 수 있음
- https://docs.aws.amazon.com/cdk/latest/guide/getting_started.html
```bash
npm install -g aws-cdk
```

## CDK 프로젝트 for EKS
- https://github.sec.samsung.net/emotive-kim/K8s-in-PRD/tree/master/cdk-src
- 운영환경에서의 보안 및 구조가 고려된 Kubernetes Cluster 구축을 위한 Infrastructure as a Code

## CDK 프로젝트로 EKS 자원 생성하기
- Python 언어로 작성되어 있음(Python >= 3.6)
- Python3 설치
```bash
# on Amazon Linux 2
sudo yum install python3 -y
```
- 프로젝트 클론 및 Python3 virtual environment 와 의존성 libs 업데이트
```bash
git clone https://github.sec.samsung.net/emotive-kim/K8s-in-PRD.git
cd K8s-in-PRD/cdk-src

# https://docs.aws.amazon.com/cdk/latest/guide/getting_started.html
# create virtual env
python3 -m venv .env
source .env/bin/activate

# Updating dependencies
pip install --upgrade aws-cdk.core

pip install -r requirements.txt

```
- Stack 작성(ex. app-test.py): 기존 vpc 에 2개의 AZ에 걸친 subnets 를 생성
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
- cdk-cli 실행
```bash
[.../K8s-in-PRD/cdk-src]$ cdk --app "python3 app-test.py" list
kip-net-ops
[.../K8s-in-PRD/cdk-src]$ cdk --app "python3 app-test.py" synth
#cdk.out 폴더에 kip-net-ops.template.json 파일(Cloudformation Template)이 생성됨
```