# Fix File via keybinding

If you would prefer to bind the Fix File command to a keybinding, this can be accomplished by adding the following to your Keymap file:

```cson
'atom-text-editor:not([mini])':
  'ctrl-alt-[': 'linter-eslint:fix-file'
```

# Fix File via Command Palette
Fix the current file by opening the Command Palette, and typing `eslint fix`


# Toggle Fix On Save

If you want the ability to quickly toggle Fix On Save on and off, you can add the following to your Atom `init` script:

```coffeescript
atom.commands.add 'atom-text-editor', 'custom:toggle-linter-eslint-fixOnSave', ->
    fixOnSaveValue = atom.config.get('linter-eslint.fixOnSave')
    atom.config.set('linter-eslint.fixOnSave', !fixOnSaveValue)
```

And then add the custom command to your keybinds:

```cson
'atom-text-editor:not([mini])':
    'ctrl-alt-o': 'custom:toggle-linter-eslint-fixOnSave'
```