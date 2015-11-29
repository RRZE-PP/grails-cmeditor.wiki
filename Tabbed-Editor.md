
Available options are:
  * `ajax`: paths for the editor to communicate with your controller; all information has to be json encoded
    * `listURL`: GET, list of available filenames; `default`: 'ajaxList',
    * `getURL`: GET, object representing the mapped document: `default`: 'ajaxGet?label=',
    * `updateURL`: POST, location to call to save a document; it's passed the document's id; `default`: 'ajaxUpdate',
    * `deleteURL`: POST, location to call to delete a document; it's passed the document's id; `default`: 'ajaxDelete',
  * `availableModes`: List of Strings, all the modes (CodeMirror lingo for filetypes) the editor should make available. For a list see https://codemirror.net/mode/
  * `availableThemes`: List of Strings, all the themes the editor should make available. For a list see https://codemirror.net/demo/theme.html
  * `binding`: the initial key-binding of the editor (e.g. vim)
  * `mapping`: a collection defining the mapping for your document model (respectively the generated json):
    * `content`: the file content's variable name
    * `idField`: String, the variable name of the mapped document to use as id; `default`: id
    * `mode`: the content's mode's variable name
    * `name`: the filename's variable name
  * `mode`:    the default mode for the editor to use (e.g. htmlmixed)
  * `options`: a collection defining additional options:
    * `binding`: String, overrides the `binding`-attribute
    * `defaultContent`: String, the default content of a new file; `default`: '' (empty string)
    * `defaultDiffBeforeSave`: Boolean, whether to display a diff before saving; `default`: true
    * `defaultMode`: the default mode for the editor to use (e.g. htmlmixed)
    * `defaultReadOnly`: Boolean, whether to open files read only; `default`: false
    * `menu`: Boolean, whether to display a menu bar or not; `default`: true
    * `menuFile`: Boolean, whether to display a file menu or not; `default`: false
    * `menuView`: Boolean, whether to display a view menu or not; `default`: true
    * `mode`: String, overrides the `mode`-attribute (not yet supported)
    * `overlayDefinitionsVar`: String, a js-variable name in which you can define additional CodeMirror overlays
    * `preloadModules`: Boolean, whether the editor should load all themes and modes on document load; `default`: false
    * `readOnly`: Boolean, whether to make the whole editor readOnly; `default`: false
    * `theme`: String, overrides the `theme`-attribute
    * `useSession`: Boolean, whether to save editor state in the user's browser; `default`: true
  * `theme`:   the initial theme to use