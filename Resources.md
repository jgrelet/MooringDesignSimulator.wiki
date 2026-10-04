# Using Icons and Resources

French version: [Icônes et ressources](Resources-fr).

The project uses the Qt resource system to embed icons and images into the application.

## Resource collection file

Resources are declared in:

- `mooring/resources/resources.qrc`

Generated Python modules in the repository include:

- `mooring/resources/qrc_resources.py`

## Rebuild resources

The preferred command is:

```bash
task res
```

If you rebuild manually, use the Qt6/PySide6-compatible resource compiler available in your environment.

## Notes

- legacy icon assets from the original application have been restored and reused in the current V2 UI
- the packaged executable also embeds the restored application icon
