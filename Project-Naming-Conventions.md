# Naming structure

## The format

```plaintext
  module_name-client_name-environment_name[-version_number]
```

### 3 parts (or 4 if including version number)

1. **module_name**. Examples: `admission`, `discharge`, `drug_db`, etc
2. **client_name** (or `generic` if not specific to any client). Examples: `jbfh`, `rrmch`, `generic`, etc
3. **environment_name**. Examples: `dev`, `stg`, `prd`
4. **version_number** [OPTIONAL] with a `v`. Examples: `v1`, `v2_5`, `v9`

### Each part separated by hyphens (kebab-case)

### Each word inside a part separated by underscores (snake_case)  

## Examples

```plaintext
admission-jbfh-dev
```

```plaintext
discharge-rrmch-prd-v4
```

```plaintext
drug_db-generic-stg
```

```plaintext
drug_db-generic-prd-v3_9
```
