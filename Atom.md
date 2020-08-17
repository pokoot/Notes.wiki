## Packages
 
    file-icons
    ide-php
    laravel 
    minimap
    language-blade
    docblockr
    highlight-selected
    jshint
    atom-alignment    
    pigments
    emmet
    autoclose-html
    goto-definition

 
    
## Settings - tabs

    Untick - Enable MRU Tab Switching

## Auto Semicolon shortcut

    File > Config ...
    
    atom.commands.add 'atom-workspace', 'custom:semicolonize', ->
      editor = atom.workspace.getActiveTextEditor()
      editor.moveToEndOfLine()
      editor.insertText(";")
      editor.insertNewline()

    File > Keymap ...

    'atom-workspace atom-text-editor:not([mini])': 'shift-ctrl-enter': 'custom:semicolonize'


    

 
