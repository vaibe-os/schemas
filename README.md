# vAIbe OS manifest schemas

[`vaibe.schema.yaml`](vaibe.schema.yaml) is a JSON Schema Draft 7 definition
written in YAML. It selects the structure of each `vaibe.yaml` through
`schema.kind`. Supported kinds are `Instance`, `Package`, `Rule`, `Skill`,
`Agent`, `MCP`, `Command`, `Project`, `Task`, `Member`, `Guard`, and `MessageType`.

## VS Code and Cursor

Install the Red Hat YAML extension. If your multi-root workspace includes this
repository under the name `schemas`, add this to its settings:

```json
{
  "yaml.schemas": {
    "schemas/vaibe.schema.yaml": ["vaibe.yaml", "**/vaibe.yaml"]
  }
}
```

For a single-folder workspace, use the local path from that workspace to
`vaibe.schema.yaml`. You can also associate an individual manifest with a
schema using a comment. The path in this example is relative to the manifest:

```yaml
# yaml-language-server: $schema=../schemas/vaibe.schema.yaml
schema:
  kind: Instance
  version: 1.0
name: example
```

Set `schema.kind` first to get suggestions for that manifest kind.

See the [Red Hat YAML schema association guide](https://github.com/redhat-developer/vscode-yaml#associating-schemas).
