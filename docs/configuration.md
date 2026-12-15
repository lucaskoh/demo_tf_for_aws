# Configuration

This page is the reference. If you are new, start with the [team guide](team-guide.md), which walks through one change from start to finish.

Configuration comes from three places:

1. **`envs/<environment>/values.yaml`** is the **platform file**: identity (`common`), the two VPCs (`network`) and the EKS settings (`compute`). Every layer reads it with `yamldecode(file(...))` in its `values.tf`.
2. **The files under `envs/<environment>/apps/`** are the **app files**: what runs and how traffic reaches it (`workloads`, `instances`, `backends`). Teams own these. See [App files](#app-files).
3. **Variables** hold the values that come from outside the repository: set them in `terraform.tfvars` inside the layer folder (see the `terraform.tfvars.example` files); in CI they come from GitHub repository variables and secrets.

Terraform checks the content with preconditions when the network layer is planned (for example the name format, valid and non-overlapping CIDRs, and the workloads, instances and backends: targets, paths, ports and IPs). A new environment is a new folder.

**The files are checked against a schema** (`schemas/values.schema.json` for the platform file, `schemas/apps.schema.json` for the app files) before anything is planned, and the validator also checks across the files of an environment (duplicate names, files that would be ignored, at least one backend): unknown or misspelled keys (for example `replica` instead of `replicas`), wrong types, values out of range, missing required fields, and a backend without exactly one target are reported with the file and line, for example `envs/demo/apps/demo.yaml:5: workloads.web: unknown key 'replica' - did you mean 'replicas'?`. This runs

- locally: `make validate-values` (needs `python3 -m pip install -r scripts/requirements.txt`),
- in CI, where each error shows up as an annotation on the pull request, and
- in the editor: both YAML files start with a `# yaml-language-server: $schema=...` line, so the [YAML extension for VS Code](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) offers completion, shows the description of each field and underlines mistakes while you type. Keep that line when you copy an environment.

The schema only checks the shape. What needs other data (a backend points to an existing workload or instance, paths, NodePorts, IPs and priorities are unique, the EC2 template exists) is checked by Terraform when the network layer is planned. When a field is added to the platform, the schema changes in the same pull request.

The layers use a partial S3 backend. `scripts/tf.sh` passes the bucket, region and state key to `terraform init` with `-backend-config`, taking the bucket and region from `common.state_bucket` and `common.region`, so `values.yaml` is the only place that has them. These two keys must be written as `key: value` on one line directly under `common:`, because `scripts/common-value.sh` reads them with `awk` instead of a YAML parser (so no extra tool is needed). `make validate-values` compares that reader with a real YAML parser and fails if they disagree.

**Platform file (`values.yaml`)**

| Key | Required | Description |
|---|---|---|
| `common.name` | yes | Name prefix for resources (1-20 chars: lowercase letters, digits, hyphens). `demo`: `demo` |
| `common.region` | yes | AWS region. `demo`: `ap-northeast-1` |
| `common.state_bucket` | yes | State bucket (the Terraform backend of every layer) |
| `common.tags` | yes | Tags on every resource (`default_tags`); each layer adds a `Layer` tag. `demo`: Project, Environment, ManagedBy |
| `common.http_port` | yes | Port of the NLB and ALB listeners, and of Nginx on the EC2 instances. `demo`: `80` |
| `common.platform_version`, `common.platform_source` | no | Pin the platform code to a release, or run it from a git URL. See [Platform versions](#platform-versions) and [Environment repository](#environment-repository) |
| `common.allowed_images`, `common.image_proxies` | no | Where workload images may come from, and the proxy registry they are pulled through. See [Allowed images](#allowed-images) |
| `network.vpc_a_cidr` | yes | CIDR of VPC-A. `demo`: `10.0.0.0/16` |
| `network.vpc_b_cidr` | yes | CIDR of VPC-B (must not overlap VPC-A). `demo`: `10.1.0.0/16` |
| `compute.ec2_instance_type` | yes | Default instance type of the instances (an instance can override it). `demo`: `t3.micro` |
| `compute.eks` | yes | Node group: `instance_types`, `capacity_type` (`SPOT` or `ON_DEMAND`), `desired_size`, `min_size`, `max_size`, all required. `demo`: Spot `t3.small`/`t3a.small`, 1 node (max 2). Optional `public_access_cidrs`: who may reach the Kubernetes API endpoint, default `0.0.0.0/0` (see [Limitations](architecture.md#limitations)) |
| `compute.kubernetes_version` | yes | EKS version, quoted (for example `"1.33"`). `null` = the EKS default for new clusters |

A key marked *yes* has no default: the schema rejects a `values.yaml` that leaves it out. The values in the descriptions are the ones in `envs/demo/values.yaml`.

## App files

```
envs/demo/
  values.yaml            platform settings (the platform team)
  apps/
    demo.yaml            workloads, instances and backends
    team-a/              any number of files, also in sub-folders, for example one folder per team
      web.yaml
      routes.yaml
```

- A file declares any of `workloads:`, `instances:` and `backends:`. `common`, `network` and `compute` are **not** allowed there, and the three app sections are not allowed in `values.yaml` (the validator and Terraform say where the section should go).
- Only files that end in `.yaml` are read. A `.yml` or `.yaml.bak` would be ignored, so it is reported as an error instead.
- The files are **merged as a union**, in sorted order. A workload, an instance or a backend name may be defined **once in the whole environment**; a name that two files define is an error that names both files, for example `workload 'web' is defined in apps/a.yaml and apps/b.yaml`. Nothing is overridden, so it is always clear which file decides.
- One namespace per environment: a backend in one file may point to a workload or instance that another file defines. Paths, NodePorts and priorities are checked after the merge, so they cannot collide between teams either.
- The environment needs at least one backend.
- To add a team: add a file (or a folder) under `apps/`. The first line of an app file is the editor schema hint, `# yaml-language-server: $schema=<relative path>/schemas/apps.schema.json`; the path depends on the depth of the file (`../../../schemas/apps.schema.json` from `envs/demo/apps/`, one more `../` from a sub-folder).
- Only the network layer reads the app files. It resolves them once and the other layers read the result from SSM, so adding a file does not touch their code.

## Workloads, instances and backends

The app files separate *what runs* from *how traffic reaches it*:

- `workloads:` are Deployments on the EKS cluster (image, replicas, ports).
- `instances:` are Nginx instances in VPC-B (instance type, IP).
- `backends:` are pure routes: a path on the ALB that leads to one workload or one instance. Nothing else.

The platform creates the pods or instances, the target groups, the routes and the security group rules. Nobody writes a security group rule or picks a NodePort.

```yaml
workloads:
  web:                      # no image: the built-in Nginx demo page is served
    replicas: 2
  api:
    image: hashicorp/http-echo:1.0
    container_port: 5678
    health_check_path: /api
  worker:                   # no backend routes to it: a ClusterIP Service, no NodePort, no rules
    image: busybox:1.36

instances:
  legacy:
    template: nginx-demo    # required: an EC2 image template
  reports:
    template: nginx-demo
    instance_type: t3.small

backends:
  home:    { path: home,    workload: web }
  landing: { path: landing, workload: web }       # a second path to the same workload
  api:     { path: api,     workload: api }
  legacy:  { path: legacy,  instance: legacy }
  reports: { path: reports, instance: reports }
```

Names are lowercase letters, digits and hyphens. `<common.name>-<backend name>-tg` must fit in 32 characters (target group name limit).

**Workload fields** (all optional)

| Field | Default | Description |
|---|---|---|
| `image` | none | Container image. Without it the built-in Nginx demo page is served at every path that routes to the workload |
| `container_port` | `80` | Port the container listens on (the demo page needs `80`) |
| `replicas` | `1` | Number of pods |
| `health_check_path` | `/` | Readiness probe. For a custom image it is also the default ALB health check |
| `node_port` | derived from the name | NodePort (30000-32767). Only workloads that a backend routes to get one |
| `page_title`, `page_heading` | from the name | Texts of the demo page (no `<`, `>`, `"` or line breaks) |

**Instance fields**: `template` (required, an [EC2 image template](#ec2-image-templates)); optional `instance_type` (default `compute.ec2_instance_type`), `private_ip` (default: AWS picks a free address of the VPC-B subnet; if you set one it must be inside the subnet and unique), `page_title`, `page_heading`.

**Backend fields**: `path` (required, one URL segment without slashes) and exactly one of `workload` or `instance` (required); optional `health_check_path` (ALB health check; default `/<path>/index.html` for the demo page) and `priority` (ALB rule priority 1-50000, derived from the name). The ALB forwards `/<path>` and `/<path>/*` without rewriting, so a custom image must serve under that prefix.

The NodePort and the priority are derived from the name with a hash, so adding or removing something never changes the numbers of the others. **Renaming is different:** a new name is a new hash, which is the same as removing the old entry and adding a new one. The NodePort or the priority change, the resources are replaced, and the traffic to them is interrupted while that happens. To keep a number, set `node_port` or `priority` explicitly (the resources are still replaced, because their names change).

If two entries get the same NodePort or priority (by chance, or because you set the same one twice), `plan` fails and tells you which entry to change and offers a free value, for example `workload 'beta': node_port: 30683`. It does not move a number by itself, because that would change a service that is already running. The chance is small: at most 10 workloads can be routed, which is about 1.6% for a collision among 10, and about 0.1% for 10 backends among 50000 priorities.

**The private IP of an instance is not derived.** By default AWS picks a free address of the VPC-B subnet when the instance is created, so two instances cannot collide however many there are (a hash over the 240 usable addresses collides with a 17% chance already at 10 instances). The edge layer reads the real address that the compute layer publishes after the instance exists. Two things follow: the address is only known after `apply`, and **if an instance is replaced it gets a new address**, so the edge layer has to be applied again. `make apply LAYER=compute` and the Apply workflow both continue with the layers after it, so this happens by itself; only `make apply LAYER=compute ONLY=1` leaves it out. Set `private_ip` only when you need a fixed address. The network layer resolves everything once and publishes it as its `workloads`, `instances` and `backends` outputs; the other layers read those.

**Limit on backends that point to workloads:** every such backend gets its own target group on the Auto Scaling group of the EKS node group, and an Auto Scaling group can be attached to 10 target groups by default (AWS Service Quotas). So at most 10 backends can point to workloads, and two backends that point to the same workload count twice. `plan` fails with a clear message when there are more, instead of the apply failing in AWS. If you have raised the quota, raise `max_asg_target_groups` in `layers/network/backends.tf`.

**Where the rules live.** The network layer calls `modules/env-resolver`, which reads and merges the app files, fills in the defaults, derives the numbers and checks everything. It has no resources and never fails by itself: the rules are in `modules/env-resolver/checks.tf` (each one a condition with its message, side by side), the failing ones are listed in the `problems` output, and one precondition in `layers/network/main.tf` turns them into a single error that lists all the problems at once. The module is tested with `terraform test` (`make test-modules`, also part of `make validate` and the CI `validate` job): `tests/resolve.tftest.hcl` pins the defaults and the derived numbers (a change that would move the NodePort or priority of a running service fails there), `tests/merge.tftest.hcl` reads real folders, `tests/checks.tftest.hcl` has one case per rule and `tests/images.tftest.hcl` covers the image allowlist and the proxy rewrite. `modules/k8s-app/tests/node_port.tftest.hcl` checks that a Service is a NodePort only when a `node_port` is set. To add a rule, add an entry to `local.rules` in `checks.tf` and a case to `checks.tftest.hcl`. The JSON Schemas and the Python validator stay: they give file and line feedback and editor support, while the rules check meaning.

## Allowed images

By default a workload may use any container image. The platform owner can restrict that in the platform file, so a change needs the platform owner's review (see `.github/CODEOWNERS`):

```yaml
common:
  allowed_images:
    - nginx                 # exactly this repository, any tag or digest (nginx:1.27, nginx@sha256:...)
    - ghcr.io/your-org/     # everything beneath this path (ends with /)
```

- The check looks at the repository of the image: the tag and the `@sha256:` digest are removed, and the `:port` of a registry (`localhost:5000/app`) is not taken for a tag. An entry without a trailing `/` must match the whole repository (`nginx` does not allow `nginxevil/x` or `nginx/unit`), an entry with one must match the start of it (`ghcr.io/your-org/` does not allow `ghcr.io/your-org-evil/x`). Docker Hub shorthand is not expanded: `nginx` and `docker.io/library/nginx` are different entries.
- Without `allowed_images` any image is allowed. Workloads without `image` (the built-in demo page) are not affected. Workloads that no backend routes to are checked too.
- A workload with an image that is not allowed makes `plan` fail with the workload name, the image and the allowed list. The rule is in `modules/env-resolver/checks.tf` (tested in `tests/checks.tftest.hcl`); the schema (`schemas/values.schema.json`) checks the shape of the entries.
- The allowlist limits where an image comes from, not what it contains or whether the tag is the one you reviewed. Pinning a digest and scanning images are separate controls, see [From demo to production](ci-cd.md#from-demo-to-production-the-apply-role).

### Proxy registry (Harbor and similar)

Many companies run their own registry that caches the public ones (for example Harbor "proxy cache" projects), because the cluster cannot or should not pull from the internet. `common.image_proxies` maps each upstream registry to the proxy project that serves it:

```yaml
common:
  image_proxies:
    docker.io: harbor.example.com/dockerhub
    ghcr.io: harbor.example.com/ghcr
```

- Teams keep writing the image as usual (`nginx:1.27`, `someone/app:1`, `ghcr.io/your-org/app:2.0`). The platform resolves what is pulled into the `pull_image` of the workload: `harbor.example.com/dockerhub/library/nginx:1.27`, `harbor.example.com/dockerhub/someone/app:1`, `harbor.example.com/ghcr/your-org/app:2.0`. The tag or digest is kept. `workloads[*].image` keeps what was written (`null` still means the built-in demo page), and the Deployment uses `pull_image`.
- A name without a registry is on Docker Hub (`docker.io`); an official image without `/` goes under `library/`, the path a Harbor proxy expects. The first path segment is a registry when it contains a `.` or a `:` or is `localhost` (the Docker rule); the port belongs to the registry (`localhost:5000`).
- **Strict:** once `image_proxies` is set, an image from a registry that is not listed makes `plan` fail and names the workload and the registry. That includes the built-in demo page, which is `nginx:1.27-alpine` from Docker Hub, so `docker.io` needs an entry too.
- `allowed_images` is checked against the image **as written**, before the rewrite. So the allowlist and the teams talk about the original names, and the platform owner can change the proxy without touching them. An image written with the proxy address itself (`harbor.example.com/dockerhub/...`) is a different repository for the allowlist.
- Both settings are optional and independent: the allowlist says which images may run, the proxy says where they are pulled from. The proxy is not created by this repository; the cluster nodes need network access to it, and a private proxy project needs pull credentials (an `imagePullSecret`), which this demo does not configure.

## EC2 image templates

An instance cannot choose its own AMI or boot script. It must name an image template that the platform team provides in `templates/ec2/templates.yaml`:

```yaml
nginx-demo:
  description: Amazon Linux 2023 with Nginx serving the demo page
  ami_name_pattern: al2023-ami-2023.*-x86_64
  ami_owners: [amazon]
  user_data_file: nginx-demo.sh.tftpl     # next to templates.yaml
  root_volume_size: 8
  root_volume_type: gp3
```

A template says which image to start from (the most recent AMI that matches) and what to run at boot. The user data file is a `templatefile()` template and receives `http_port`, `paths` (the URL paths routed to the instance) and `page_html`. The generic `ec2-instance` module requires an `image_template`; it does not know what runs on the instance. `plan` fails when an instance has no `template` or names one that does not exist.

To add a template, the platform team adds an entry to `templates.yaml` and the user data file; no Terraform change is needed unless the template needs variables other than the three above.

**Variables**

| Layer | Variable | Default | Description |
|---|---|---|---|
| `compute` | `eks_admin_principal_arns` | `[]` | IAM users/roles with cluster-admin on EKS for local runs (the CI apply role is added automatically) |
| `compute` | `ci_plan_role_arn` | `""` | CI plan role (read-only EKS access). Set by CI from the `AWS_PLAN_ROLE_ARN` secret |
| `compute` | `ci_apply_role_arn` | `""` | CI apply role (EKS admin). Set by CI from the `AWS_APPLY_ROLE_ARN` secret |
| `edge` | `domain_name` | `""` | Existing public Route 53 hosted zone, e.g. `example.com`. Empty = no DNS record; use the NLB DNS name |
| `edge` | `record_name` | `demo` | Subdomain for the demo (`demo.example.com`). Only used when `domain_name` is set |

`domain_name` is optional. Set it to create the Route 53 alias record; leave it empty to skip DNS.

## Environments

The Terraform code of the layers lives once, in `layers/`. An environment is a folder under `envs/` that contains a `values.yaml` and its app files, and no Terraform code. The repository has two: `demo` (`10.0.0.0/16` and `10.1.0.0/16`) and `staging` (`10.2.0.0/16` and `10.3.0.0/16`). `staging` declares what `demo` does not: a custom image with its own health check, a workload that no backend routes to (ClusterIP only) and a second EC2 instance.

A new environment is a copy of an existing one:

```bash
cp -r envs/demo envs/<new-environment>        # then edit envs/<new-environment>/values.yaml and the files in envs/<new-environment>/apps/
make plan ENV=<new-environment> LAYER=network
make apply-all ENV=<new-environment>
```

Change at least `common.name`, the VPC CIDRs and the `Environment` tag; the state bucket can stay the same, because the state key contains the environment name. `scripts/tf.sh <environment> <layer> <terraform args>` is the single entry point (the Makefile and the workflows use it): it sets `TF_VAR_environment`, passes the backend settings on `init`, and keeps one `.terraform` directory per environment and layer in `.terraform-data/`, so switching environments never reuses the wrong backend.

In CI, `terraform-plan.yml` plans every folder under `envs/`, and apply and destroy take the environment name as an input.

### Platform versions

By default every environment runs the code of the commit it is planned from, so a change to `layers/` or `modules/` reaches all environments at once. An environment can instead **pin a released version** of the code:

```yaml
common:
  platform_version: v1.2.0     # a git tag; "main" (or leaving it out) follows the commit
```

- What is pinned: the code Terraform reads (`layers/`, `modules/`, `templates/`, `assets/`). What is not: the tooling that runs it (`scripts/`, the `Makefile`, `.github/`) and the schemas, which always come from the commit. The values and the app files of the environment always come from the commit too, so what is planned is the environment you are looking at, run with the code of that release.
- `scripts/tf.sh` does it for everything (`make`, the workflows, running by hand): `scripts/prepare-platform.sh` takes the code of the tag with `git archive` into `.terraform-data/<environment>/platform/<commit>/` and Terraform runs there. It prints `platform code: v1.2.0 (<commit>)`. The tag must exist locally (`git fetch --tags`; the workflows check out the whole history).
- **Rolling out a change:** let `demo` follow `main`, pin the environment that matters to a release, and promote by a pull request that changes the pin. The pull request's plan shows what the upgrade would do, because it plans the new version against the real state. A pull request that only changes `layers/` shows no change for a pinned environment: that is the point.
- **Schemas are not pinned,** so a pinned environment must stay valid for the current schema (`make validate-values` checks every environment against it). Make schema changes additive; for a breaking one, migrate the environments first.
- **An older version does not know newer fields.** A pin must be at least the first release that has the settings your files use: a version that does not know a field ignores it silently (for example `allowed_images` or `image_proxies` need a release that contains them). The schema rejects unknown keys in the files, but it is the current schema, not the pinned one.
- Releases are git tags (see [Releases](ci-cd.md#releases)). `make test-scripts` tests the pinning with a fake `terraform` and a throwaway repository.

### Environment repository

Like a Helm chart plus a values file: the platform is this repository at a version tag, and an **environment repository** holds only the environments and says which platform to run. Nothing of the Terraform code is copied.

```
env-repo/
├── platform                 # the bootstrapper: a copy of scripts/platform.sh (small, stable)
├── .gitignore               # .platform/  .terraform-data/
└── envs/<environment>/
    ├── values.yaml          # common.platform_source, common.platform_version + the platform settings
    └── apps/**/*.yaml       # what the teams declare
```

```yaml
common:
  platform_source: github.com/your-org/platform   # a git URL, or the shorthand github.com/owner/repo
  platform_version: v1.1.0                        # a tag; main is not allowed with a source
```

```bash
cp <platform checkout>/scripts/platform.sh platform && chmod +x platform     # once
./platform demo validate                  # the files against the schemas of that version
./platform demo network plan              # like scripts/tf.sh <environment> <layer> <terraform args>
./platform demo compute apply
```

- `./platform` reads the two settings, resolves the tag to a commit with `git ls-remote`, fetches that version once into `.platform/<version>-<commit>/` and runs **the `tf.sh` of that version** with `PLATFORM_ENVS_DIR` pointing at this repository's `envs/`. So the scripts and the code always match, and the commit is printed (`platform: github.com/your-org/platform v1.1.0 (abc1234567)`). A tag that is moved afterwards is fetched again into another folder, so protect the tags (see [Releases](ci-cd.md#releases)).
- `tf.sh` copies `layers/`, `modules/`, `templates/` and `assets/` of that checkout and `envs/<environment>` of the environment repository into `.terraform-data/<environment>/external/<commit>/` and runs Terraform there (copies, because the layers read `../../envs/<environment>`). The state is the same as before: the state key contains the environment name and the bucket comes from `common.state_bucket`. The data directories and the plugin cache are in `.terraform-data/` of the environment repository (`PLATFORM_DATA_DIR`), so they survive a version change.
- Needs `bash` and `git` (and Python with `scripts/requirements.txt` for `validate`). The environment repository needs a platform version that has this feature (`v1.1.0` or later): an older one does not know `platform_source`. Values that come from outside (`TF_VAR_eks_admin_principal_arns`, `TF_VAR_domain_name`, ...) are environment variables, as in CI; there is no `terraform.tfvars` to copy.
- **Trust:** the platform code runs with your AWS credentials, so only use a source you trust and protect its version tags. A private platform repository needs credentials for `git` (SSH key, or a token in the URL in CI).
- **Missing:** CI for an environment repository. It needs reusable workflows in the platform repository (`uses: <owner>/<platform>/.github/workflows/...@v1.x`), a second GitHub repository with its secrets and `production` environment, and AWS roles that trust that repository (`bootstrap/` trusts only this repository today). Until then an environment repository is run from a workstation.
- Tested by `make test-scripts` (`scripts/test-external-envs.sh`: throwaway repositories and a fake `terraform`).
