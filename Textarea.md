You can substitute a `<g:textArea name=""/>` with `<cmeditor:textArea name=""/>`.

Available options here are:
  * _availableModes_: List of Strings, all the modes (CodeMirror lingo for filetypes) the editor should make available. For a list see https://codemirror.net/mode/
  * _availableThemes_: List of Strings, all the themes the editor should make available. For a list see https://codemirror.net/demo/theme.html
  * _binding_: the initial key-binding of the editor (e.g. vim)
  * _mode_:    the default mode for the editor to use (e.g. text/x-groovy)
  * _readOnly_: Boolean, whether to make the textArea readOnly; _default_: false
  * _options_: a collection defining additional options:
    * _binding_: String, overrides the _binding_-attribute
    * _menu_: Boolean, whether to display a menu bar or not; _default_: true
    * _menuFile_: Boolean, whether to display a file menu or not; _default_: false
    * _menuView_: Boolean, whether to display a view menu or not; _default_: true
    * _mode_: String, overrides the _mode_-attribute
    * _overlayDefinitionsVar_: String, a js-variable name in which you can define additional CodeMirror overlays
    * _preloadModules_: Boolean, whether the editor should load all themes and modes on document load; _default_: false
    * _readOnly_: Boolean, overrides the _readOnly_-attribute
    * _theme_: String, overrides the _theme_-attribute
    * _useSession_: Boolean, whether to save editor state in the user's browser; _default_: true
  * _theme_:   the initial theme to use
  * _value_: The initial value to put in the text area

So for example use: `<g:textArea name="foobar" binding="vim" options="[readOnly: true"] />`