# OpenClaw on Amazon Bedrock AgentCore — Workshop 操作文档

> 原始项目地址: https://github.com/aws-samples/sample-host-openclaw-on-amazon-bedrock-agentcore

---

## 步骤总览

| 阶段 | 内容 | 预计耗时 |
|------|------|----------|
| Part 1 | 前置条件清单 | — |
| Part 2 | 环境安装与验证 | ~10 分钟 |
| Part 3 | 部署 OpenClaw | ~30 分钟 |
| Part 4 | 配置消息渠道（飞书/Telegram） | ~10 分钟 |
| 清理 | 销毁资源 | ~5 分钟 |

---

## ⚠️ 开始前：设置环境变量

> 每次打开新终端都需要重新执行以下命令。

```bash
export TARGET_REGION=us-west-2  # ===== 修改为你的目标区域 =====
export CDK_DEFAULT_REGION=$TARGET_REGION
export CDK_DEFAULT_ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export PATH="$HOME/.local/bin:$PATH"
```

---

## Part 1：前置条件清单

Workshop 环境已预装以下工具，无需手动安装：

| # | 工具 | 最低版本 | 用途 |
|---|------|----------|------|
| 1 | AWS CLI v2 | v2 | 凭证管理、CDK 部署、Secrets Manager 操作 |
| 2 | AWS 凭证 | — | 账户需有 Bedrock 访问权限 |
| 3 | Node.js | >= 18 | CDK CLI 运行时 |
| 4 | Python | >= 3.11 | CDK 应用代码 |
| 5 | Docker | — | 构建 ARM64 桥接容器镜像 |
| 6 | AWS CDK v2 | v2 | 基础设施部署 |
| 7 | AgentCore Starter Toolkit | — | `agentcore` CLI，用于 Runtime 部署（Phase 2） |

---

## Part 2：环境安装与验证

### 2.1 安装系统依赖

```bash
sudo dnf update -y
sudo dnf install -y python3-pip
```

### 2.2 验证 Bedrock 模型访问

```bash
aws bedrock list-foundation-models \
  --region $TARGET_REGION \
  --query "modelSummaries[?contains(modelId,'claude')].[modelId]" \
  --output table
```


### 2.3 安装 Node.js >= 18

```bash
sudo dnf install -y nodejs20
```

验证：
```bash
node --version   # >= v18
npm --version
```

### 2.4 安装 Docker

```bash
sudo dnf install -y docker
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
newgrp docker
```

验证：
```bash
docker run --rm hello-world
```

### 2.5 安装 AWS CDK v2

```bash
sudo npm install -g aws-cdk
```

验证：
```bash
cdk --version
```

### 2.6 安装 AgentCore Starter Toolkit（agentcore CLI）

```bash
pip install bedrock-agentcore-starter-toolkit --break-system-packages
```

确保 CLI 在 PATH 中：
```bash
export PATH="$HOME/.local/bin:$PATH"
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

验证：
```bash
agentcore --help
```

### 2.7 一键验证脚本

```bash
#!/bin/bash
echo "===== OpenClaw Workshop 环境验证 ====="
PASS=0; FAIL=0

check() {
  if eval "$2" &>/dev/null; then echo "✅ $1"; ((PASS++)); else echo "❌ $1"; ((FAIL++)); fi
}

check "AWS CLI v2"        "aws --version 2>&1 | grep -q 'aws-cli/2'"
check "AWS 凭证"          "aws sts get-caller-identity"
check "Node.js >= 18"     "node -e 'var v=parseInt(process.version.slice(1));process.exit(v>=18?0:1)'"
check "Python >= 3.11"    "python3 -c 'import sys; exit(0 if sys.version_info >= (3,11) else 1)'"
check "Docker"            "docker version"
check "AWS CDK v2"        "cdk --version 2>&1 | grep -q '^2'"
check "agentcore CLI"     "agentcore --help"

echo ""
echo "通过: $PASS / 失败: $FAIL"
[ $FAIL -eq 0 ] && echo "🎉 环境就绪！" || echo "⚠️ 请修复上述失败项"
```

---

## Part 3：部署 OpenClaw

### 3.1 克隆项目

```bash
git clone https://github.com/aws-samples/sample-host-openclaw-on-amazon-bedrock-agentcore.git
cd sample-host-openclaw-on-amazon-bedrock-agentcore
```

### 3.2 设置 Region 并创建虚拟环境

将 `cdk.json` 中的 region 设置为目标区域：

```bash
sed -i "s/\"region\": \"ap-southeast-2\"/\"region\": \"${TARGET_REGION}\"/" cdk.json
```

> `account` 留空即可，会自动从环境变量 `CDK_DEFAULT_ACCOUNT` 读取。

### 3.3 安装 Python 依赖

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3.4 CDK Bootstrap（首次部署必须）

```bash
cdk bootstrap aws://$CDK_DEFAULT_ACCOUNT/$CDK_DEFAULT_REGION
```

### 3.5 验证 CDK 合成

```bash
cdk synth
```

这会运行 cdk-nag 安全检查，确保无错误。

### 3.6 代码修复（部署前必须执行）

以下修复解决项目代码中的已知问题，所有修复均为必须。

#### 3.6.0 禁用 BrowserCustom（避免 HandlerInternalFailure）

> `AWS::BedrockAgentCore::BrowserCustom` 在部分账号下会报内部错误，通过写入 `cdk.json` 提前禁用。

```bash
sed -i 's/"context": {/"context": {\n    "enable_browser": false,/' cdk.json
```

#### 3.6.1 修复 VPC 可用区兼容性

> 代码中使用 `max_azs=2`，CDK 会自动选择前两个 AZ。但 AgentCore Runtime 并非所有 AZ 都支持，如果自动选中的 AZ 不支持 AgentCore，部署会失败。需要替换为当前区域中确认可用的 AZ。

```bash
# 查询当前区域可用的 AZ，取前两个
SUPPORTED_AZS=$(aws ec2 describe-availability-zones \
  --region $CDK_DEFAULT_REGION \
  --query 'AvailabilityZones[?State==`available`].ZoneName' \
  --output text | tr '\t' '\n' | sort | head -2)

AZ1=$(echo "$SUPPORTED_AZS" | sed -n '1p')
AZ2=$(echo "$SUPPORTED_AZS" | sed -n '2p')

echo "当前账户 ($CDK_DEFAULT_REGION) 使用的 AZ: $AZ1, $AZ2"

# 将 max_azs=2 替换为指定的 AZ
sed -i "s/max_azs=2,/availability_zones=[\"${AZ1}\", \"${AZ2}\"],/" stacks/vpc_stack.py
```

#### 3.6.2 修复 Marketplace IAM 权限

> Claude Sonnet 4.6 等较新模型通过 AWS Marketplace 提供，AgentCore 执行角色需要额外权限，否则调用 Bedrock 会报 502。

```bash
sed -i '/# --- S3 Bucket for Per-User File Storage/i\        # AWS Marketplace — required for Bedrock model access verification\n        self.execution_role.add_to_policy(\n            iam.PolicyStatement(\n                actions=[\n                    "aws-marketplace:ViewSubscriptions",\n                    "aws-marketplace:Subscribe",\n                ],\n                resources=["*"],\n            )\n        )\n' stacks/agentcore_stack.py
```

#### 3.6.3 修复飞书加密 Challenge 验证

> 飞书配置了 Encrypt Key 后，webhook URL 验证请求体是加密的，需要先解密才能处理 challenge。

```bash
sed -i '/elif path.endswith("\/webhook\/feishu"):/,/event_data = json.loads(body) if isinstance(body, str) else body/{
  /event_data = json.loads(body) if isinstance(body, str) else body/a\
            # Decrypt if encrypted (Encrypt Key enabled)\
            if "encrypt" in event_data and "header" not in event_data:\
                decrypted = _decrypt_feishu_event(event_data)\
                if decrypted:\
                    event_data = json.loads(decrypted)
}' lambda/router/index.py
```

#### 3.6.4 修复 CloudWatch Dashboard 名称冲突

> CloudWatch Dashboard 是全局资源（ARN 中无 region），同名 dashboard 在不同区域部署会冲突。需要在名称中加上 region 后缀。

```bash
sed -i 's/dashboard_name="OpenClaw-Operations"/dashboard_name=f"OpenClaw-Operations-{region}"/' stacks/observability_stack.py
sed -i 's/dashboard_name="OpenClaw-Token-Analytics"/dashboard_name=f"OpenClaw-Token-Analytics-{self.region}"/' stacks/token_monitoring_stack.py
```

### 3.7 部署

```bash
chmod +x ./scripts/deploy.sh
./scripts/deploy.sh
```

| 阶段 | 内容 | 说明 |
|------|------|------|
| Phase 1 | CDK 基础设施 | VPC、Security、AgentCore base、Observability、Guardrails |
| Phase 2 | Starter Toolkit | 读取 CDK 输出，自动生成 `.bedrock_agentcore.yaml`，构建 ARM64 容器镜像，部署 AgentCore Runtime |
| Phase 3 | CDK 依赖栈 | Router、Cron、TokenMonitoring（依赖 Phase 2 的 Runtime ID） |

> `deploy.sh` 会做 preflight 检查（AWS 凭证、CDK CLI、Docker、agentcore CLI、venv），任何缺失都会报错提示。

---

## Part 4：配置消息渠道

部署完成后，选择至少一个渠道接入。

### 选项 A：飞书（推荐）

#### A.1 飞书开发者后台配置

在 [open.feishu.cn/app](https://open.feishu.cn/app) 操作：

1. 创建自建应用，添加「机器人」能力
2. 左侧面板选择「权限管理」→ 点击「批量导入/导出权限」→ 导入以下 JSON：

   ```json
   {
     "scopes": {
       "tenant": [
         "cardkit:card:write",
         "contact:contact.base:readonly",
         "contact:user.base:readonly",
         "im:chat:read",
         "im:chat:update",
         "im:message",
         "im:message.group_at_msg:readonly",
         "im:message.p2p_msg:readonly",
         "im:message.pins:read",
         "im:message.pins:write_only",
         "im:message.reactions:read",
         "im:message.reactions:write_only",
         "im:message:readonly",
         "im:message:recall",
         "im:message:send_as_bot",
         "im:message:send_multi_users",
         "im:message:send_sys_msg",
         "im:message:update",
         "im:resource"
       ],
       "user": [
         "contact:contact.base:readonly",
         "contact:user.employee_id:readonly"
       ]
     }
   }
   ```

#### A.2 运行配置脚本

```bash
chmod +x ./scripts/setup-feishu.sh
./scripts/setup-feishu.sh
```

脚本会：
1. 显示 Webhook URL
2. 提示输入 App ID、App Secret、Verification Token、Encrypt Key → 存入 Secrets Manager
3. 提示输入你的飞书 open_id → 加入白名单

#### A.3 配置事件订阅

回到飞书开发者后台：
1. 事件与回调 → 请求地址 → 填入脚本输出的 Webhook URL
2. 添加事件：`im.message.receive_v1`（必须）
3. 发布应用

#### A.4 验证

在飞书中给机器人发一条消息，首次冷启动约 1-2 分钟。

> 获取 open_id：直接给机器人发消息，拒绝回复中会显示你的 ID（格式：`ou_xxxx`）。

---

### 选项 B：Telegram

#### B.1 创建 Bot

在 Telegram 中找 [@BotFather](https://t.me/BotFather)，执行 `/newbot` 创建 Bot，获取 Token。

#### B.2 存储 Token

```bash
aws secretsmanager update-secret \
  --secret-id openclaw/channels/telegram \
  --secret-string '<YOUR_TELEGRAM_BOT_TOKEN>' \
  --region $TARGET_REGION
```

#### B.3 运行配置脚本

```bash
chmod +x ./scripts/setup-telegram.sh
./scripts/setup-telegram.sh
```

脚本会：
1. 注册 Telegram Webhook 到 API Gateway
2. 提示输入你的 Telegram User ID（可通过 [@userinfobot](https://t.me/userinfobot) 获取）
3. 将你加入白名单

#### B.4 验证

在 Telegram 中给 Bot 发一条消息，首次冷启动约 1-2 分钟。

---

## 清理资源

```bash
cdk destroy --all
```

> KMS 密钥和 Cognito User Pool 设置了 `RETAIN` 策略，不会自动删除，需手动清理。
