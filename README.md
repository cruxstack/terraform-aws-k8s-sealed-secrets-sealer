# terraform-aws-k8s-sealed-secrets-sealer

Terraform module to deploy the control plane of
[k8s-sealed-secrets-sealer](https://github.com/cruxstack/k8s-sealed-secrets-sealer)
on AWS Lambda behind an API Gateway REST API, with a DynamoDB table per env.

## Features

- Runs a published release, checked against its checksums, not a source build
- Serves several envs on one URL, or one env per deployment for isolation
- Creates its own GitHub App from a setup page, or uses one you made by hand
- A table per env, with point-in-time recovery and deletion protection
- Secrets in SSM Parameter Store, generated when not given, or yours by ARN
- A function role limited to the calls the app makes
- TLS 1.3 with hybrid post-quantum key exchange by default
- Optional custom domain, with its Route 53 record

## Usage

```hcl
module "sealer" {
  source = "github.com/cruxstack/terraform-aws-k8s-sealed-secrets-sealer?ref=v0.x.x"

  name = "sealer"

  envs = {
    prod = {
      kms_transit_key_arn = "arn:aws:kms:us-east-2:333333333333:key/mrk-0123456789abcdef0123456789abcdef"
      registry            = file("${path.module}/registries/prod.yaml")
    }
  }

  # the control plane creates its GitHub App from its setup page
  github_app_config = {
    org = "acme"
  }

  domain_config = {
    enabled         = true
    domain_name     = "sealer.example.com"
    certificate_arn = var.certificate_arn
    route53_zone_id = var.route53_zone_id
  }
}
```

The machine running Terraform needs Docker or another BuildKit endpoint, and
HTTPS to github.com, to fetch the release. The region's API Gateway account
settings must name a CloudWatch Logs role, or creating the stage fails; see
[Permissions for CloudWatch logging](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html#set-up-access-logging-permissions).

Then have an owner of the org open `/setup` at `url` to create the GitHub App,
allow `lambda_role_arn` on each env's transit key, and install the agents with
the app's Helm charts, `controlPlane.url` set to `url`. Each env's transit and
escrow keys belong in the env's own account. See
[`examples/complete`](examples/complete) for two envs on one URL, with an App
created by hand.

## Inputs

This module also accepts the [`cloudposse/label/null`](https://registry.terraform.io/modules/cloudposse/label/null/latest) context inputs, such as `name`, `tags` and `context`.

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| `envs` | Envs to serve, by name: `kms_transit_key_arn`, `registry` or `registry_parameter_arn`, and optionally `dynamodb_table`, `allowed_teams`, `admin_teams`, `admin_token_key_changes`, `env_annotation`, `region_annotation`, `discovery_file_globs` and `key_renew_period`. See Envs in the README. | `map(object)` | n/a | yes |
| `github_app_config` | The GitHub App that reads repositories, opens pull requests and signs people in, in `org`. Give `app_id`, `private_key`, `client_id` and `client_secret` (the key and secret may be SSM parameter ARNs), or leave all four out to create the App from the setup page, which stores them in `parameter_arn` (default `<parameter_prefix>github-app`). `url` and `api_url` are for GitHub Enterprise Server. | `object` | n/a | yes |
| `control_plane_config` | Settings every env shares: `allowed_teams`, `admin_teams`, `user_session_ttl`, `public_url`, `agent_audience`, `aws_sts_hosts`, `env_annotation`, `region_annotation`, `discovery_file_globs` and `key_renew_period`. See Shared Settings in the README. | `object` | `{}` | no |
| `domain_config` | A custom domain for the REST API: `domain_name`, an ACM `certificate_arn` in this region, and optionally a `route53_zone_id` for its record. With a domain, the API's execute-api endpoint is off. | `object` | `{}` | no |
| `api_gateway_config` | `throttling_burst_limit` and `throttling_rate_limit` of the API, and the TLS `security_policy` and `endpoint_access_mode` of the REST API and its custom domain. The default policy negotiates post-quantum key exchange; the access mode applies only to `SecurityPolicy_*` policies. | `object` | `{}` | no |
| `dynamodb_config` | `kms_key_arn` for the tables the module creates (default: a new key), and `deletion_protection_enabled`. The tables hold escrowed keys; turn protection off only to destroy an env. | `object` | `{}` | no |
| `ssm_config` | `parameter_prefix` of the module's parameters (default `/<id>/`), and `kms_key_arn` for its secrets (default `aws/ssm`). | `object` | `{}` | no |
| `session_keys_config` | `agent_session_key` and `user_session_key`: at least 32 bytes, or SSM parameter ARNs. Generated when empty. | `object` | `{}` | no |
| `admin_token_config` | Admin API tokens: a shared one when `enabled`, and envs' own in `env_tokens`. Each is at least 32 bytes or an SSM parameter ARN, and generated when empty. | `object` | `{}` | no |
| `tick_config` | The tick schedule that runs reseal schedules. Its rate, 1 to 10 minutes, is also the app's tick interval. | `object` | `{}` | no |
| `app_version` | Release of k8s-sealed-secrets-sealer to deploy. | `string` | `"v0.21.0"` | no |
| `lambda_config` | `memory_size`, `timeout`, `architecture` and `reserved_concurrent_executions`. The timeout must be at least 35 seconds: polls hold 25, and ticks stop 10 before it. | `object` | `{}` | no |
| `lambda_log_retention_days` | Days to keep the function's and the API's logs. | `number` | `30` | no |
| `vpc_config` | `subnet_ids` and `security_group_ids` to run the function in a VPC, which needs a route to GitHub, STS, KMS, SSM and DynamoDB. | `object` | `null` | no |
| `log_level` | Log level: `debug`, `info`, `warn` or `error`. | `string` | `"info"` | no |
| `http_api_enabled` | Keep the HTTP API of earlier versions, without its custom domain, beside the REST API while agents and people move to the REST API's URL. Turn it off once they have. | `bool` | `false` | no |

See the [registry](https://registry.terraform.io/modules/cruxstack/k8s-sealed-secrets-sealer/aws/latest?tab=inputs)
for every input.

## Outputs

| Name | Description |
| --- | --- |
| `admin_token` | Shared admin API token, unless given as a parameter ARN |
| `agent_audience` | Audience the agents' `identity.audience` must equal |
| `api_gateway_domain_target` | Alias target of the custom domain's DNS record |
| `api_gateway_endpoint` | URL of the REST API: the custom domain's, or else its stage's invoke URL |
| `api_gateway_id` | ID of the REST API |
| `dynamodb_kms_key_arn` | ARN of the KMS key of the tables the module creates |
| `dynamodb_tables` | Each env's table name and ARN, by env |
| `env_admin_tokens` | Envs' own admin API tokens, by env, except those given as parameter ARNs |
| `github_app_parameter_arn` | ARN of the parameter the setup page writes the GitHub App's credentials to, when they are not given |
| `http_api_endpoint` | Endpoint of the HTTP API kept by `http_api_enabled` |
| `lambda_function_arn` | ARN of the Lambda function |
| `lambda_function_name` | Name of the Lambda function |
| `lambda_log_group_name` | Name of the function's log group |
| `lambda_role_arn` | ARN of the function's role, for the transit key policies |
| `lambda_role_name` | Name of the function's role |
| `oauth_callback_url` | Callback URL for the GitHub App's settings |
| `scheduler_schedule_arn` | ARN of the tick schedule |
| `ssm_parameter_arns` | ARNs of the module's SSM parameters, by name under the prefix |
| `url` | Public URL, for people and the agents' `controlPlane.url` |

## Architecture

```text
  people                         agents, one per cluster
     |                                    |
     | HTTPS                              | HTTPS, opened by the agent
     v                                    v
+----+------------------------------------+----+
|  API Gateway REST API, every path            |
+----------------------+-----------------------+
                       |
                       v               {"sealer": "tick"}
+----------------------+------+     +----------------------+
|  Lambda: control plane      | <---+  EventBridge         |
|  web UI, user and agent API |     |  Scheduler           |
+--+------------+---------+---+     +----------------------+
   |            |         |
   v            v         v
DynamoDB       SSM       KMS transit key of each env
one table      secrets,  (GenerateDataKey only,
per env        registries in the env's account)
```

The tick schedule runs reseal schedules; without it, they never start.

## One URL or one deployment per env

Each env has its own registry, table, transit key and agents either way.

- One URL: list several envs in `envs`. People sign in once and switch envs at
  `/<env>/...`. The envs reach the app as `APP_ENVS`, in an SSM parameter.
  Every env shares the function and its role.
- One deployment per env: use the module once per env, each with one env and
  its own domain. Whoever can deploy dev then cannot touch prod.

Going from one env to several makes agents log in again once. Agents must be
v0.6.0 or later, with `env` set, before a second env is added.

## URL and TLS

With `domain_config`, the API answers only at the domain; its execute-api
endpoint is off. Without a domain, the URL is the stage's invoke URL,
`https://<id>.execute-api.<region>.amazonaws.com/default`. Agents work there,
but the web UI must be at the root of its URL, so give people a domain or a
proxy in front (see [Behind a proxy](#behind-a-proxy)).

The API and its domain use `api_gateway_config.security_policy`,
`SecurityPolicy_TLS13_1_2_PFS_PQ_2025_09` by default, with access mode `BASIC`.
Agents built with Go 1.24 or later and current browsers then agree on
post-quantum key exchange; older clients still connect with TLS 1.2 or 1.3 and
forward secrecy. `STRICT` access mode also rejects requests whose TLS server
name does not match the host they ask for. See
[security policies](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-security-policies.html).

## The GitHub App

One GitHub App reads repositories, opens pull requests and signs people in.
Give only `org` in `github_app_config`, and the control plane creates it from
its setup page:

1. Apply the module. Until the App exists, every page redirects to `/setup`
   and nobody can sign in; agents check in as usual.
2. An owner of the org opens `/setup` and creates the App on GitHub, where they
   can rename it.
3. The control plane checks that the org owns the App, writes its ID, private
   key, client ID and secret to an SSM `SecureString` parameter, and sends the
   owner on to install it on the repositories people seal in.

The parameter is `<parameter_prefix>github-app` (`/<id>/github-app` by default)
or your own `parameter_arn`, in the function's account; the
`github_app_parameter_arn` output names it. The function may read and write
only that parameter, which uses the account's `aws/ssm` key whatever
`ssm_config.kms_key_arn` is. It is written once and Terraform does not manage
it, so it outlives a destroy. To replace the App, delete it on GitHub and the
parameter in SSM, and set it up again.

To create the App by hand instead, give `app_id`, `private_key`, `client_id`
and `client_secret`, the key and secret as values or parameter ARNs:

- Homepage URL: the `url` output.
- Callback URL: the `oauth_callback_url` output,
  `https://<domain>/api/v1/auth/callback`.
- Webhook: off.
- Repository permissions: Contents (read and write), Metadata (read), Pull
  requests (read and write).
- Organization permissions: Members (read).

Install it on the organization, on the repositories people seal in.

## Transit keys

A transit key may be single-Region or multi-Region, in any region; the control
plane calls it in the region its ARN names. A multi-Region key with a replica in
each region the control plane may run in keeps working when one region is lost:
set `kms_transit_key_arn` to the replica in the module's region. A replica can
only be made while its primary's region is up.

Each env's transit key policy must allow the `lambda_role_arn` output, on the
primary key and on every replica. Apply the module first: a key policy cannot
name a role that does not exist yet.

```json
{
  "Sid": "ControlPlaneEncryptsForProd",
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::111111111111:role/sealer" },
  "Action": "kms:GenerateDataKey",
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:EncryptionContext:env": "prod",
      "kms:EncryptionContext:purpose": "seal"
    }
  }
}
```

To allow a control plane that does not exist yet, such as one rebuilt in
another region, name its account and match its role's ARN instead. Here each
region's deployment is labelled by `environment`, so the roles are
`use1-sealer` and `use2-sealer`:

```json
{
  "Sid": "ControlPlanesEncryptForProd",
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::111111111111:root" },
  "Action": "kms:GenerateDataKey",
  "Resource": "*",
  "Condition": {
    "ArnLike": { "aws:PrincipalArn": "arn:aws:iam::111111111111:role/*-sealer" },
    "StringEquals": {
      "kms:EncryptionContext:env": "prod",
      "kms:EncryptionContext:purpose": "seal"
    }
  }
}
```

Whoever can create a role matching the pattern in that account can then call
the key as the control plane does, so guard `iam:CreateRole` there.

The agents' statements are in the app's
[deployment guide](https://github.com/cruxstack/k8s-sealed-secrets-sealer/blob/main/docs/deployment.md#1-keys-in-each-envs-account).

## Agent registry

Each env's registry lists its agents and how each logs in. The module stores
`registry` in an SSM parameter, or reads yours from `registry_parameter_arn`.
The function reads it again every minute, so adding an agent needs no deploy.

```yaml
issuers: []
agents:
  - id: prod-use1-blue
    cluster: prod-use1-blue
    region: use1
    capabilities: [seal, keys, renewal, cleanup, reseal]
    identity:
      aws:
        roleArn: arn:aws:iam::333333333333:role/sealer-agent-prod-use1-blue
```

An agent logs in with `identity.aws` (`roleArn`) or `identity.k8s` (`issuer`
and `subject`, with the issuer under `issuers`). A parameter holds about 40
agents. See the app's
[registry format](https://github.com/cruxstack/k8s-sealed-secrets-sealer/blob/main/docs/deployment.md#3-a-registry-per-env).

## Envs

| Field | Holds |
| --- | --- |
| `kms_transit_key_arn` | The env's own transit key ARN (required); the replica in this region, if multi-Region |
| `registry` | The agent registry as YAML; or |
| `registry_parameter_arn` | The ARN of a parameter holding it |
| `dynamodb_table` | `name` and `kms_key_arn` of an existing table in this region |
| `allowed_teams` | Team slugs that may use the env, replacing the shared ones |
| `admin_teams` | Team slugs of the env's admins, replacing the shared ones |
| `admin_token_key_changes` | Lets the env's admin token revoke, reinstate and delete keys |
| `env_annotation` | Annotation key that places a document in an env |
| `region_annotation` | Annotation key that places a document in a region |
| `discovery_file_globs` | Globs of the files searched for SealedSecrets |
| `key_renew_period` | How often a controller renews its key when no cluster does (`720h`) |

Env names are DNS labels other than the UI's own paths (`api`, `secrets`,
`fleet` and so on). Teams given for an env replace the shared ones even when
empty.

## Shared settings

`control_plane_config` takes `allowed_teams` (empty: any org member),
`admin_teams` (empty: nobody), `user_session_ttl` (default `8h`), `public_url`
(default: the domain's or the API's), `agent_audience` (default: the public
URL), `aws_sts_hosts`, and defaults for the env settings above.

## Secrets and backups

The session keys, the admin tokens, and a GitHub App's private key and client
secret given as values are `SecureString` parameters under `/<id>/`. The
function gets their ARNs, not their values. Set any of them to the ARN of your
own parameter to keep it out of Terraform. The admin API is off until
`admin_token_config` enables the shared token or lists an env in `env_tokens`.

Each env's table holds its escrowed sealing keys and revocations, which nothing
else can rebuild. Deletion protection and point-in-time recovery are on. Add the
tables to an AWS Backup plan with copies in another region; they carry the
module's tags. To use a restored table, set the env's `dynamodb_table` to it and
its KMS key, which must be in the module's region.

## Region failover

The control plane can be rebuilt in another region, such as `us-east-2` when
`us-east-1` is down. Prepare these while both regions are up:

- Keys: clusters rebuilt there get the env's sealing keys only by decrypting
  escrow, so each env's escrow key must still be usable: a replica there, or a
  single-Region key in a region that stays up. The transit key can be either,
  or a new key made during the failover, since what it protects lasts only
  minutes. See [Transit keys](#transit-keys).
- Tables: the AWS Backup plan copies them to that region. Copies across regions
  need DynamoDB's advanced backup features turned on.
- Domain: an ACM certificate for the domain in that region.
- Parameters: copies there of any secret or registry given as a parameter ARN,
  and a key there for `ssm_config.kms_key_arn` if you set it. Copy the GitHub
  App's parameter too and name the copy in `parameter_arn`; otherwise the setup
  page asks for a new App.

Then, in that region:

1. Restore each env's table from its copy, with a KMS key in that region.
2. Apply the module with its own label, such as `environment = "use2"`: IAM role
   names are global, and the old deployment's roles still exist. Set each env's
   `kms_transit_key_arn` to a transit key that is up and `dynamodb_table` to the
   restored table and its key. Keep `domain_name` with the new certificate, and
   leave `route53_zone_id` empty, since the old record still exists. Point that
   record at the `api_gateway_domain_target` output.
3. Allow the new `lambda_role_arn` on each transit key it uses, unless a pattern
   there already matches it.
4. Finish each restore as the app's
   [runbook](https://github.com/cruxstack/k8s-sealed-secrets-sealer/blob/main/docs/operations.md#restoring-the-table)
   says: TTL, point-in-time recovery, the backup plan, and the revocations made
   since the backup.
5. Install the agents in the new clusters, each listed in its env's registry,
   with `kms.transitKeyId` and `kms.escrowKeyId` set to keys that are up. Each
   restores the env's keys from escrow.

With the same domain, the agents' `controlPlane.url` and audience and the GitHub
App's callback URL stay as they were. Generated session keys and admin tokens
are new, so people and agents sign in again.

## Behind a proxy

A proxy in front, such as CloudFront, must pass cookies and the
`Sec-Fetch-Site` or `X-Requested-With` header, and cache nothing under `/api` or
`/agent`. Set `control_plane_config.public_url` to its URL. Without a custom
domain, its origin is the API's execute-api host, with the origin path
`/default`.

## Upgrading

Set `app_version` to a newer release; the next apply deploys it. Read the
release notes of every version you cross, and upgrade the control plane before
the agents, within one minor version. Keep each env's table.

### From the HTTP API to the REST API

Earlier versions served the control plane from an API Gateway HTTP API, whose
only TLS policy has no post-quantum key exchange. This version uses a REST API,
whose events (payload format 1.0) only app releases v0.21.0 and later accept:
set `app_version` to one. Before applying, give the region's API Gateway
account a CloudWatch Logs role if it has none.

With a custom domain, the URL stays the same, but the HTTP API's domain must be
deleted before the REST API's can take its name. A single apply can fail by
creating the new domain before the old one is gone, so apply twice. Requests
fail between the two applies, until the new domain answers and DNS moves to it.
Expect about 15 minutes; the new domain alone takes about 10 to become
available.

1. Delete only the old domain and its mapping, here for a module named
   `sealer`:

   ```sh
   terraform apply \
     -target='module.sealer.aws_apigatewayv2_api_mapping.this' \
     -target='module.sealer.aws_apigatewayv2_domain_name.this'
   ```

2. Apply fully. This creates the REST API with its domain, points the Route 53
   record at it, and deletes the HTTP API. Without `route53_zone_id`, point
   your record at the new `api_gateway_domain_target`.

Without a custom domain, the URL changes to the stage's invoke URL (see
[URL and TLS](#url-and-tls)), and the public URL, the agents' audience and the
OAuth callback with it. To move without downtime, set `http_api_enabled` to
keep the HTTP API, and `control_plane_config.public_url` and `agent_audience`
to its endpoint, the `http_api_endpoint` output. Then move people and agents to
a domain or a proxy, and remove all three.

## License

Apache-2.0. See [LICENSE](LICENSE).
