# Infrastructure As Code

Infrastructure as code (IaC) means describing servers, networks and other cloud objects in text files, and letting a tool make reality match them. The files are reviewed, versioned and reused like any other code.

## Detailed lessons

- [Build a toy planner](01-build-a-toy-planner.md): a fake cloud, dependency graph, plan and apply, state, drift, modules and immutable replacement, all runnable

The rest of this page is the concept overview and quick reference.

## 1. The idea

Think of a thermostat. You set 21 degrees. You do not say "heat for ten minutes". It compares what you asked for with what it measures and acts on the difference.

| Style | You write | Run twice |
|-------|-----------|-----------|
| **Imperative** (script) | the steps: "create a server" | may create two servers |
| **Declarative** (IaC) | the result: "one server named web" | second run does nothing |

Clicking in a web console is the third style. It is fine for exploring, but it leaves no record of what was done or why.

## 2. Desired state and reconciliation

The whole idea is one comparison:

```python
desired = {"web": "small", "db": "large"}
actual = {"web": "tiny", "old-job": "small"}

print("create:", sorted(desired.keys() - actual.keys()))
# create: ['db']
print("delete:", sorted(actual.keys() - desired.keys()))
# delete: ['old-job']
print("change:", sorted(n for n in desired.keys() & actual.keys() if desired[n] != actual[n]))
# change: ['web']
```

Making reality match the description is called **reconciliation**. An operation that can be repeated without further effect is **idempotent**.

## 3. The dependency graph

A subnet lives inside a network, and a server inside a subnet. When one resource refers to another, the tool draws an edge, then creates in [topological order](../../02-data-structures/graphs/02-graph-algorithms.md). Deletion runs in the reverse order.

```python
from graphlib import TopologicalSorter

needs = {"server": ["subnet"], "subnet": ["network"], "bucket": []}
created = list(TopologicalSorter(needs).static_order())
print(created.index("network") < created.index("subnet") < created.index("server"))
# True
```

Resources with no path between them can be handled in parallel. A cycle has no valid order and is rejected.

## 4. Plan, then apply

| Step | Changes anything? | Purpose |
|------|-------------------|---------|
| **Plan** | no | show what would be created, updated, replaced or deleted |
| **Review** | no | a person or a policy check says yes or no |
| **Apply** | yes | make the calls, in order, recording each result |

Some properties can be edited in place. Others force a **replacement**: the old object is destroyed and a new one made. Terraform destroys first by default, and its `create_before_destroy` setting reverses the order. Replacement lines deserve the most attention, because destroying a disk or database destroys its data.

A plan is usually read by its symbols. These are the ones Terraform-style tools commonly print:

| Symbol | Meaning | Ask yourself |
|--------|---------|--------------|
| `+` | create | is it a duplicate of something that exists? |
| `~` | update in place | does the update interrupt service? |
| `-/+` | replace | what data or address is lost? |
| `-` | delete | did I mean to remove it? |

```python
changes = [("~", "web"), ("-/+", "database"), ("+", "queue")]
print([name for symbol, name in changes if "-" in symbol])
# ['database']
```

Apply is not a transaction. If it fails half way, the objects already made stay, and the next run continues from there.

## 5. State

The **state** is the tool's memory: which real object belongs to which name in your files.

- Keep it in shared storage with a **lock**, so two applies cannot run together.
- Protect it: it can contain secret values.
- Split it by environment and by system, to limit how much one mistake can reach.
- Do not edit it by hand unless you know the tool's supported way to do so.

## 6. Drift

**Drift** means reality no longer matches the record, usually after a manual change. A plan that refreshes from the cloud reveals it. Then choose: apply to undo the change, or edit the files to keep it. Running a plan on a schedule finds drift before it surprises you. Objects created entirely by hand are invisible to the tool.

## 7. Modules

A **module** is a function for infrastructure: inputs go in, a group of resources comes out. One `web_service` module can serve test and production with different sizes.

```python
def web_service(env, replicas):
    return [f"{env}-web-{n}" for n in range(1, replicas + 1)] + [f"{env}-balancer"]

print(web_service("test", 1))
# ['test-web-1', 'test-balancer']
print(web_service("prod", 3))
# ['prod-web-1', 'prod-web-2', 'prod-web-3', 'prod-balancer']
```

Pin the version of a shared module so that a change upstream does not alter your plan unannounced.

## 8. Immutable infrastructure

| | Mutable | Immutable |
|--|---------|-----------|
| To upgrade | log in and patch | build a new image, replace the servers |
| Servers over time | drift apart | identical copies of one image |
| Rollback | undo the patch, if you can | start the previous image again |
| Needs | little tooling | image builds, and data kept outside the server |

It trades longer build time for predictability. It does not suit data, which must be kept, migrated or restored. See [containers](../../06-operating-systems/containers/README.md) for the same idea at a smaller scale.

## 9. In real systems and common mistakes

Terraform and OpenTofu use their own configuration language; CloudFormation uses YAML or JSON templates; Pulumi uses general programming languages. Details differ, so check the documentation of the one you use.

- Applying without reading the plan.
- Fixing things by hand and never updating the files.
- Committing state or passwords to Git.
- Renaming a resource and being surprised by a delete and a create.
- Copying files per environment instead of using one module with inputs.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is infrastructure as code? | Cloud objects described in versioned files and created by a tool |
| Declarative or imperative? | Declarative says what should exist; imperative says what to do |
| How is the order decided? | References form a graph; create in topological order, delete in reverse |
| What is a plan? | A preview of the changes that modifies nothing |
| What is state? | The record linking names in files to real objects |
| What is drift? | Reality differing from the record, often from manual edits |
| When is a resource replaced? | When a property that cannot be edited in place changes |
| What is a module? | A reusable group of resources with inputs |
| What is immutable infrastructure? | Replacing servers with new images instead of patching them |

## Sources

- [Terraform tutorial: apply configuration](https://developer.hashicorp.com/terraform/tutorials/cli/apply): the -/+ symbol means destroy then create
- [Terraform: resource block](https://developer.hashicorp.com/terraform/language/block/resource): create_before_destroy
- [Terraform: apply behaviour](https://developer.hashicorp.com/terraform/language/resources): create, destroy, update in place or re-create
- [Terraform: plan command](https://developer.hashicorp.com/terraform/cli/commands/plan): previewing and saved plans
- [Terraform: purpose of state](https://developer.hashicorp.com/terraform/language/state/purpose): state maps configuration to real objects
- [Terraform: state locking](https://developer.hashicorp.com/terraform/language/state/locking): locking
- [Terraform: sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data): secrets in state
- [Terraform tutorial: resource drift](https://developer.hashicorp.com/terraform/tutorials/state/resource-drift): drift and refresh
- [Terraform: moved block](https://developer.hashicorp.com/terraform/language/block/moved): renaming without destroy
- [Terraform: modules](https://developer.hashicorp.com/terraform/language/modules): modules and versions
- [OpenTofu](https://opentofu.org/): replacement for Terraform with the same workflow
- [AWS CloudFormation: how it works](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-overview.html): YAML or JSON templates
- [Pulumi concepts](https://www.pulumi.com/docs/iac/concepts/): general programming languages
- [Martin Fowler: ImmutableServer](https://martinfowler.com/bliki/ImmutableServer.html): immutable servers
- [Python: graphlib](https://docs.python.org/3/library/graphlib.html): topological sorting and cycles

Back to the [part overview](../README.md).
