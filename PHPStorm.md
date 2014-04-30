PHP IDE that goes beyond the language.


### Plugins

Here are some of the plugins that I do like personally. 

- Symfony 2 
- NodeJS 
- Markdown 
- Handlebards/Mustache 
- PHPUnit code coverage 
- RegexxpTester 
- Grep Console 
- Dummy TextEditor 
- Live Edit
- JSTestDriver
- Key Promoter
- Spell Checker



### Project Settings

- `Code Style`
  - Manage > Save as ... > Fig Standards 
  - `General`
    - Line separator (for new files): Unix and OS X(\n) 
    - Right margin (column): 120
    - Tab size: 4
  - `PHP` 
    - Default > Set from ... > Predefined Style > PSR1/PSR2
    - Other
       - (check) Align key-value pairs
       - (check) Align consecutive assignments
    - PHPDoc
       - (check) Blank lines around parameters
       - (check) Blank line before the first tag
- `Command Line Tool Support`
    - Add > Choose Tool > Composer > Global 
- `Deployment` 
    - Options > Upload changed filed files automatically to the default server: On explicit save action (Ctrl+s)
- `File Encoding` 
    - IDE Encoding: UTF-8
    - Project Encoding: UTF-8
- `Inspections`
    - `PHP` 
      - `PHPDoc` 
        - (check) Missing @return tag
        - (check) Missing @throws tag(s)
        - (check) Missing PHPDoc comment
        - (check) PHPDoc comment matches function/method signature
- `Javascript`
  - `Code Quality Tools`
    - `JSlint`
      - (check) Enable
    - `JSHint`
      - (uncheck) Enable
- `Phing`
    - Path to Phing executable: C:\BIN\phing-latest.phar
- `PHP`
  - PHP language level: 5.4
  - Interpreter: Wamp (5.4.3)
  - `Servers`
      - Name: Wamp, Host: 127.0.0.1, Port: 80, Debugger: XDebug
  - `Composer`
      - Path to composer.phar: C:\BIN\composer.phar
  - `PHPUnit`
      - Path to phpunit.phar: C:\BIN\phpunit.phar
   
- `SSH Terminal`
  - Deployment server: Sandbox (Server to be configured)
- `Symonyfony 2 Plugin`
  - (check) Enable plugin for this project



### IDE Settings

- `Appearance` 
  - (check) Show tool window bars

- `Editor`
  - Strip trailing spaces on Save: All
  - `Colors & Fonts` 
    - Scheme: Monakai Edited
        - `Font`
            - Size: 16
        - `General`
            - Background (#000B28)
            - Search result (#2050D0)
            - Search result (write access) (#2050D0)
            - Identifier under caret (#2050D0)
            - Identifier under caret (write) (#2050D0)
            - Text search result (#2050D0)
            - Unknown symbol (#2050D0)
       

  - `Editor Tabs`
    - Placement: top
    - (check) Mark modified tabs with asterisk
    - (check) Show tabs in single row
    - Tab limit: 10

- `Updates`
  - (uncheck) Check for updates in channel 
- `Usage Statistics` 
  - (uncheck) Allow to send usages statistics to JetBrains s.r.o



### Custom Shortcuts Keymap
- Main menu > Window > Editor tabs > Close : `Ctrl`+`W`
- Main menu > View > Tool Window > Structure : `Alt`+`2`
- Main menu > View > Tool Window > Favorites : `Alt`+`3`
- Main menu > View > Tool Window > Terminal: `Alt`+`4`
- Main menu > Window > Editor Tabs > Select Next Tab : `Ctrl`+`Tab`
- Main menu > Window > Editor Tabs > Select Previous Tab : `Ctrl`+`Shift`+`Tab`



### Tips and Tricks

- Access All Shortcuts : `Ctrl`+`Shift`+`A`
- Access Settings : `Ctrl`+`S`
- Bookmarks : `F11`
- Browse Bookmarks : `Shift`+`F11`
- Navigate a project or file : `Ctrl`+`N` 
- Close a window : `Ctrl`+`F4`
- Code Suggestion/Information : `Alt`+`Enter`
- Switching between tabs : `Alt`+`Arrow`
- Switching between tabs and other windows : `Ctrl`+`Tab`
- Code Refactor : `Ctrl`+`Alt`+`M`
- Surround With : `Ctrl`+`T`
- Optimize Imports : `Ctrl`+`Alt`+`O`
- Conditional Debug : `Ctrl`+`Shift`+`F8`
- Comment lines: `Ctrl` + `/`