---
name: account-map
description: How to list everything NovaPay has in the AWS account (read only), sort it into "in the tool" (owned by the novapay CloudFormation stack) vs "made by hand", price each item per month, and draw it as a diagram. Use for any inventory, "what do we have?", "what is in code?" or "what does it cost?" question.
---

# Mapping an AWS account: what exists, who made it, what it costs

Everything here is **read only**. If you find a problem, prove it and recommend a fix. Do not change it.

## 1. Who am I, where am I

```bash
aws sts get-caller-identity --query '[Account,Arn]' --output text
echo "$AWS_DEFAULT_REGION"     # must be us-east-1
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
```

## 2. Everything tagged NovaPay, in one call

```bash
aws resourcegroupstaggingapi get-resources --tag-filters Key=project,Values=novapay \
  --query 'ResourceTagMappingList[].{arn:ResourceARN,managedBy:Tags[?Key==`managed-by`]|[0].Value}' \
  --output table
```
The `managed-by` tag says who made it: `platform` (the Launch Stack) or `hand` (someone in the console).
Tags are what people *said*. Check them against step 3.

## 3. What the platform tool really owns

```bash
aws cloudformation list-stack-resources --stack-name novapay \
  --query 'StackResourceSummaries[].[ResourceType,LogicalResourceId,PhysicalResourceId]' --output table
aws cloudformation describe-stacks --stack-name novapay --query 'Stacks[0].Outputs' --output table
```
A resource is **"in the tool"** when it is in this list. Anything NovaPay that is **not** in this list was made some
other way: by hand. Read the stack; never update or delete it.

## 4. Service by service (catch what tags miss)

Some things are not tagged, or the tagging call does not list them. Look service by service:

```bash
# Website delivery (CloudFront)
aws cloudfront list-distributions --query 'DistributionList.Items[].[Id,DomainName,Comment]' --output table
# Buckets (S3), and whether one is public
aws s3api list-buckets --query 'Buckets[?starts_with(Name, `novapay`)].Name' --output text
aws s3api get-public-access-block --bucket <name>
aws s3api get-bucket-policy-status --bucket <name>
# The API front desk (API Gateway)
aws apigatewayv2 get-apis --query 'Items[].[Name,ApiEndpoint]' --output table
# Functions (Lambda)
aws lambda list-functions --query 'Functions[?starts_with(FunctionName, `novapay`)].[FunctionName,Runtime,MemorySize]' --output table
# Tables (DynamoDB)
aws dynamodb list-tables
# Event bus and schedules (EventBridge)
aws events list-event-buses
aws events list-rules --event-bus-name novapay
aws scheduler list-schedules
# Alarms and logs (CloudWatch)
aws cloudwatch describe-alarms --query 'MetricAlarms[].[AlarmName,StateValue]' --output table
aws logs describe-log-groups --query 'logGroups[].[logGroupName,retentionInDays,storedBytes]' --output table
# Servers, disks, firewalls, snapshots, addresses (EC2)
aws ec2 describe-instances --query 'Reservations[].Instances[].[InstanceId,InstanceType,State.Name,Tags[?Key==`Name`]|[0].Value]' --output table
aws ec2 describe-volumes --query 'Volumes[].[VolumeId,Size,State,Attachments[0].InstanceId]' --output table
aws ec2 describe-security-groups --query 'SecurityGroups[].[GroupId,GroupName]' --output table
aws ec2 describe-snapshots --owner-ids self --query 'Snapshots[].[SnapshotId,VolumeSize,StartTime]' --output table
aws ec2 describe-addresses
```

For each item ask three questions: **Is it NovaPay's? Who made it? Is it used?**

The old payouts server stops itself when idle, so it may show `stopped`. That is normal; it still exists and its
disk still costs money.

## 5. Price it (dollars per month)

- Use AWS's public prices for `us-east-1`. The Price List API answers exact questions. For example, the price of a
  gp3 disk per GB-month:
  ```bash
  aws pricing get-products --region us-east-1 --service-code AmazonEC2 --max-results 1 \
    --filters Type=TERM_MATCH,Field=volumeApiName,Value=gp3 \
              Type=TERM_MATCH,Field=location,Value="US East (N. Virginia)" \
    --query 'PriceList[0]' --output text > /tmp/price.json
  grep -o '"USD": "[0-9.]*"' /tmp/price.json
  ```
  Then multiply: size in GB x price per GB-month.
- Serverless pieces (Lambda, API Gateway, DynamoDB on demand, S3 at this size) cost about $0 at NovaPay's traffic:
  say so, and say why (you pay per use, and there is very little use).
- What you can see today: `novapay status` prints the cost so far today.
- Write **estimates as estimates** ("about $0.80/month") and say what they are based on.

## 6. Draw it

Write the diagram as code in Mermaid, so GitHub shows it as a picture with no extra tools:

- `infra/diagram/README.md` with a fenced ` ```mermaid ` block, `flowchart LR`, and under it one plain sentence per
  service.
- Two colours with a legend: **green** for "in the stack" (`classDef stack fill:#2e7d32,color:#fff`), **orange** for
  "made by hand" (`classDef hand fill:#ef6c00,color:#fff`). One `subgraph` for each group.
- Show the path a customer takes: phone → CloudFront → pages / API → function → tables, plus the old server, its
  firewall and its disks.
- Render the PNG for the evidence: copy the Mermaid text into `infra/diagram/novapay.mmd`, then
  `npx -y @mermaid-js/mermaid-cli -i infra/diagram/novapay.mmd -o infra/diagram/novapay.png`.
  If it cannot render on this computer, say so: the Mermaid block on GitHub is enough.

## 7. Write it down

`infra/INVENTORY.md`:
1. One table: resource · type · in the tool or made by hand · used? · $/month · notes.
2. The total per month.
3. **The surprises:** each with its proof (the command and the lines that show it) and a recommendation.
4. What you could not check, and why.

The same method works on Azure, Google Cloud and Oracle Cloud: list by tag, compare with what the deployment tool
owns, price from the public price list.
