Here are the some list and settings that I generally use and like. 

## Curated Packages

 * [Alignment](https://sublime.wbond.net/packages/Alignment)
 * [BracketHighligter]( https://sublime.wbond.net/packages/BracketHighlighter )
 * [DocBlockr](https://sublime.wbond.net/packages/DocBlockr)
 * [LiveReload](https://sublime.wbond.net/packages/LiveReload)
 * [Markdown Preview](https://sublime.wbond.net/packages/Markdown%20Preview)
 * [TrailingSpaces](https://sublime.wbond.net/packages/TrailingSpaces)
 * [Git](https://sublime.wbond.net/packages/Git)
 * [Emmet](https://sublime.wbond.net/packages/Emmet)
 * [SideBarEnhancements](https://sublime.wbond.net/packages/SideBarEnhancements)
 * [jQuery]( https://sublime.wbond.net/packages/jQuery)
 * [HTML5](https://sublime.wbond.net/packages/HTML5)
 * [Color Highligter](https://sublime.wbond.net/packages/Color%20Highlighter)
 * [Color Picker](https://github.com/weslly/ColorPicker)
 * [Pretty JSON](https://sublime.wbond.net/packages/Pretty%20JSON)
 * [PHPUNIT Completions](https://github.com/tkowalewski/phpunit-sublime-completions)  
 * [HTMLBeautify](https://sublime.wbond.net/packages/HTMLBeautify)
 * [HTML-CSS-JS-Prettify](https://sublime.wbond.net/packages/HTML-CSS-JS%20Prettify)
 * [Markdown Preview](https://sublime.wbond.net/packages/Markdown%20Preview)
 * [Bootstrap 3](https://sublime.wbond.net/packages/Bootstrap%203%20Snippets)
 * [SublimeLinter](https://sublime.wbond.net/packages/SublimeLinter)
 * [SublimeLinter-jshint](https://sublime.wbond.net/packages/SublimeLinter-jshint)
 * [SublimeLinter-php](https://sublime.wbond.net/packages/SublimeLinter-php)
 * [SublimeLinter-csslint](https://sublime.wbond.net/packages/SublimeLinter-csslint)
 * [Theme Soda](https://sublime.wbond.net/packages/Theme%20-%20Soda)
 * [Laravel Blade Highlighter](https://sublime.wbond.net/packages/Laravel%20Blade%20Highlighter)
 * [Laravel 4 Snippets](https://sublime.wbond.net/packages/Laravel%204%20Snippets)
 * [Laravel 4 Artisan](https://sublime.wbond.net/packages/Laravel%204%20Artisan)
 * [Pretty Yaml](https://sublime.wbond.net/packages/Pretty%20YAML)
 * [Sass](https://packagecontrol.io/packages/Sass)
 * [Sass Snippets](https://sublime.wbond.net/packages/SASS%20Snippets)
 * [SassBeautify](https://sublime.wbond.net/packages/SassBeautify)

## Macro


	1. Create a line such as alert('hello') and leave the cursor right after letter 'o'.
	2. Then go to Tools > Record a Macro to start recording.
	3. Press `End` to go to the end of line.
	4. Press `;` and hit Enter
	5. Stop recording the macro by going to Tools > Stop Recording Macro
	6. You can now test your macro by Tools > Playback Macro (optional)
	7. Save your macro by going to Tools > Save Macro (ex: EndOfLine.sublime-macro)



## Settings - User

    {
	"color_scheme": "Packages/User/SublimeLinter/Monokai (SL).tmTheme",
	"font_size": 11,
	"highlight_line": false,
	"highlight_modified_tabs": true,
	"ignored_packages":
	[
		"Vintage"
	],
	"rulers":
	[
		80,
		120
	],
	"soda_classic_tabs": true,
	"soda_folder_icons": true,
	"theme": "Soda Dark 3.sublime-theme",
	"translate_tabs_to_spaces": true,
	"trim_trailing_white_space_on_save": true,
	"highlight_modified_tabs": true,
	"word_wrap": false
    }



## Key Bindings - User

    [

        { "keys": ["ctrl+tab"], "command": "next_view" },
        { "keys": ["ctrl+shift+tab"], "command": "prev_view" },
        { "keys": ["ctrl+shift+enter"], "command": "run_macro_file", "args": {"file": "Packages/User/EndOfLine.sublime-macro"} },
        { "keys": ["ctrl+alt+p"], "command": "prompt_select_workspace"},
        { "keys": ["ctrl+alt+shift+a"], "command": "alignment" }

    ]



