
## Basic example

```gsp
    <cmeditor:tabs name="book" options="[defaultContent:'Lorem ipsum sit dolor']" ajax="[getURL:createLink(action: 'ajaxGet')+'?name=']">
      <label for="author"> <g:message code="myLibrary.author.label" default="Author" /></label>
      <g:textField name="author" class="cmeditor-field" /> <br />

      <label for="title"><g:message code="myLibrary.title.label" default="Title" /></label>
      <g:textField name="title" class="cmeditor-field" />
  </cmeditor:tabs>
```

## Available attributes
Configure the CMEditor using the attributes of the `<cmeditor:tabs`-tag. None of them is mandatory, all have sensible default values. These attributes can be set:

  * `ajax`: paths for the editor to communicate with your controller; all information has to be json encoded
    * `listURL`: GET, list of available filenames; `default`: 'ajaxList',
    * `getURL`: GET, object representing the mapped document: `default`: 'ajaxGet',
    * `updateURL`: POST, location to call to save a document; it's passed the document's id; `default`: 'ajaxUpdate',
    * `deleteURL`: POST, location to call to delete a document; it's passed the document's id; `default`: 'ajaxDelete',
  * `availableModes`: List of Strings, all the modes (CodeMirror lingo for filetypes) the editor should make available. For a list see https://codemirror.net/mode/
  * `availableThemes`: List of Strings, all the themes the editor should make available. For a list see https://codemirror.net/demo/theme.html
  * `binding`: the initial key-binding of the editor (e.g. vim)
  * `mapping`: a collection defining the mapping for your document model (respectively the generated json):
    * `content`: the file content's variable name; `default`: content
    * `idField`: String, the variable name of the mapped document to use as id; `default`: id
    * `mode`: the content's mode's variable name; `default`: mode
    * `name`: the filename's variable name; `default`: name
  * `options`: a collection defining additional options:
    * `binding`: String, overrides the `binding`-attribute
    * `defaultContent`: String, the default content of a new file; `default`: '' (empty string)
    * `defaultDiffBeforeSave`: Boolean, whether to display a diff before saving; `default`: true
    * `defaultMode`: the default mode for new files, preferably as MIME-Type (e.g. text/x-groovy)
    * `defaultReadOnly`: Boolean, whether to open files read only; `default`: false
    * `menu`: Boolean, whether to display a menu bar or not; `default`: true
    * `menuFile`: Boolean, whether to display a file menu or not; `default`: false
    * `menuView`: Boolean, whether to display a view menu or not; `default`: true
    * `overlayDefinitionsVar`: String, a js-variable name in which you can define additional CodeMirror overlays
    * `preloadModules`: Boolean, whether the editor should load all themes and modes on document load; `default`: false
    * `readOnly`: Boolean, whether to make the whole editor readOnly; `default`: false
    * `theme`: String, overrides the `theme`-attribute
    * `useSession`: Boolean, whether to save editor state in the user's browser; `default`: true
  * `theme`:   the initial theme to use