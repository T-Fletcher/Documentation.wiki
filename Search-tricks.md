## Find if a Paragraph type is being referenced in another field or Paragraph Type

Search `/config/` for (including indents):

```
target_bundles:
      <paragraph_machine_name>
```

If it's being used, it will appear something like this:

```
settings:
  handler: 'default:paragraph'
  handler_settings:
    negate: 0
    target_bundles:
      <target_paragraph>: <target_paragraph>
```