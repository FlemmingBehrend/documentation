```mermaid
flowchart TB

AWS_API[AWS Service APIs]
AWS_ACCOUNT[AWS Account]

subgraph CDK[AWS CDK]
  CDK_LANG[Code<br/>TS JS Python Java C# Go]
  CDK_SYNTH[Synthesize template<br/>JSON or YAML]
  CFN_ENGINE[CloudFormation Engine]
  CDK_NOTE[Rollback model<br/>Automatic stack rollback<br/>best effort]
  CDK_LANG --> CDK_SYNTH --> CFN_ENGINE --> AWS_API
  CDK_NOTE --> CFN_ENGINE
end

subgraph TF[Terraform or OpenTofu]
  TF_LANG[Config<br/>HCL or JSON]
  TF_ENGINE[Plan and Apply engine]
  TF_PROVIDER[Provider plugins]
  TF_STATE[State backend<br/>local or remote]
  TF_NOTE[Failure model<br/>Partial apply possible<br/>converge on next run]
  TF_LANG --> TF_ENGINE --> TF_PROVIDER --> AWS_API
  TF_ENGINE <--> TF_STATE
  TF_NOTE --> TF_ENGINE
end

subgraph PULUMI[Pulumi]
  PU_LANG[Program<br/>TS JS Python Go C# Java<br/>or Pulumi YAML]
  PU_ENGINE[Pulumi engine]
  PU_PROVIDER[Provider plugins]
  PU_STATE[State backend<br/>Pulumi Cloud or self-managed]
  PU_NOTE[Failure model<br/>Partial update possible<br/>reconcile on next run]
  PU_LANG --> PU_ENGINE --> PU_PROVIDER --> AWS_API
  PU_ENGINE <--> PU_STATE
  PU_NOTE --> PU_ENGINE
end

AWS_API --> AWS_ACCOUNT
COMMON[Common<br/>All approaches call AWS <br/>APIs with IAM permissions]
COMMON --- AWS_API
```
