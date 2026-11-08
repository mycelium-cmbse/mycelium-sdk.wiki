# Code generation naming conventions

`Mycelium.SDK.CodeGenerator` turns names from the UML model into C# and PostgreSQL names. Generation is deterministic: the same model always produces the same names. Never edit generated files; change the model, template or helper and regenerate.

The SQL rules below take effect with the SDK release that ships the packaged schema (`Mycelium.SDK.Sql.schema.sql`).

## General rules

- Modelled names are the source; generation never renames model elements.
- Names never contain XMI identifiers, timestamps or other non-deterministic parts.
- If two names become the same after conversion, generation stops with an error naming both model elements. For example, `HTTPConnection` and `HttpConnection` both become `http_connection`. The modeller renames one of them; the generator never adds a silent suffix.

## C#

| Element | Convention | Example |
|---|---|---|
| DTO class / interface | Model class name / `I` + name, namespace `Mycelium.SDK.DTO` | `ProjectMember`, `IProjectMember` |
| POCO class / interface | Model class name / `I` + name, namespace `Mycelium.SDK.POCO` | `ProjectMember`, `IProjectMember` |
| Enumeration | Model name, namespace `Mycelium.SDK` | `ReviewStatus` |
| Enumeration literal | Exact XMI spelling and casing | `ChangesRequested` |
| Property | Model name with first letter capitalised (PascalCase) | `isPartOf` → `IsPartOf` |
| C# keyword | Escaped with `@` | `class` → `@class` |

- An abstract model class produces an interface only.
- Generated classes and interfaces are `partial`, so you can extend them in handwritten files outside the `AutoGen*` folders.
- A derived POCO property `Foo` is implemented by a handwritten `private … ComputeFoo()` in `Mycelium.SDK/Poco/`.

## PostgreSQL

All identifiers are unquoted lowercase `snake_case` in the `fabric` schema. Reserved words get the `model_` prefix (`User` → `model_user`). Characters outside `a–z`, `0–9` and `_` become `_`.

### Tables and columns

| Element | Convention | Example |
|---|---|---|
| Root table | `thing` with `id`, `class_kind`, `data` | `thing` |
| Class table | Class name | `functional_project` |
| Reference column | Property name | `belongs_to` |
| Link table | `<owner>_<property>`, never the target type | `functional_project_branch_rules` |
| Link columns | `source_id` (owner's `id`), `target_id` (target's `id`) | `source_id`, `target_id` |

Inheritance is single: each class table has one foreign key on `id` to its parent table.

### Constraints and indexes

Names use only the table they belong to, its own columns and PostgreSQL's suffix. They never include the referenced table or an XMI id.

| Object | Name | Example |
|---|---|---|
| Primary key | `<table>_pkey` | `auditable_thing_pkey` |
| Foreign key | `<table>_<columns>_fkey` | `functional_project_branch_rules_target_id_fkey` |
| Unique | `<table>_<columns>_key` | `functional_project_policy_key` |
| Index | `<table>_<columns>_idx` | `review_reviewers_target_id_idx` |
| Check | `<table>_<column>_check` | `thing_class_kind_check`, `thing_data_check` |

Several columns are joined with `_` in declaration order (`<table>_source_id_target_id_key`).

### Triggers

Trigger names have no table prefix, because a trigger belongs to one table. They start with `t` and an order number, because PostgreSQL runs triggers on the same event in name order:

| Order | Trigger name | Purpose |
|---|---|---|
| 10 | `t10_track_ownership` | Records a part detached from its owner |
| 20 | `t20_delete_root` | Deletes the object's root row when a class row is deleted |
| 30 | `t30_serialize_object` | Locks the object so concurrent writers wait |
| 80 | `t80_validate_ownership` | At commit: one owner per part, removes orphans |
| 90 | `t90_validate_inheritance` | At commit: class rows match `class_kind` |

Ownership triggers for a relationship stored in a column of a class table always end with that column, e.g. `t10_track_ownership_is_part_of` on `project_member`, or `_belongs_to` and `_policy` on `functional_project`. A link table holds only one relationship, so its triggers have no suffix (`t10_track_ownership`). Adding a relationship never renames an existing trigger.

### Long names

PostgreSQL allows names of at most 63 bytes. A longer name is cut short and ends with `_` plus an 8-character hash of the full name, e.g. `…_3f9a1c2e`. Anyone can recompute the hash from the full name. The current model has no such names.