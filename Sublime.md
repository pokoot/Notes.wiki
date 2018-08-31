## Popular packages.

https://packagecontrol.io/browse/popular
 

## Settings - User

    {
	"color_scheme": "Packages/Color Scheme - Default/Monokai.sublime-color-scheme",
	"font_size": 13,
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

## Macro


	1. Create a line such as alert('hello') and leave the cursor right after letter 'o'.
	2. Then go to Tools > Record a Macro to start recording.
	3. Press `End` to go to the end of line.
	4. Press `;` and hit Enter
	5. Stop recording the macro by going to Tools > Stop Recording Macro
	6. You can now test your macro by Tools > Playback Macro (optional)
	7. Save your macro by going to Tools > Save Macro (ex: EndOfLine.sublime-macro)




