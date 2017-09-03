## API

* [NullXlsx](#NullXlsx) - Minimal xlsx file generator
    * [new NullXlsx(filename, options)](#new_NullXlsx_new)
    * [.addSheetFromData(data, name)](#NullXlsx+addSheetFromData) ⇒ [<code>NullXlsx</code>](#NullXlsx)
    * [.generate()](#NullXlsx+generate) ⇒ <code>ArrayBuffer</code>
    * [.createDownloadUrl()](#NullXlsx+createDownloadUrl) ⇒ <code>string</code>
    * [.createDownloadLink(linkText)](#NullXlsx+createDownloadLink) ⇒ <code>Element</code>
* [NullZipArchive](#NullZipArchive) - A non-compressing zip archive
    * [new NullZipArchive(filename, [createFolderEntries])](#new_NullZipArchive_new)
    * [.addFileFromString(filename, content)](#NullZipArchive+addFileFromString) ⇒ [<code>NullZipArchive</code>](#NullZipArchive)
    * [.addFileFromUint8Array(filename, binaryContent)](#NullZipArchive+addFileFromUint8Array) ⇒ [<code>NullZipArchive</code>](#NullZipArchive)
    * [.generate()](#NullZipArchive+generate) ⇒ <code>ArrayBuffer</code>
    * [.createDownloadUrl()](#NullZipArchive+createDownloadUrl) ⇒ <code>string</code>
    * [.createDownloadLink(linkText)](#NullZipArchive+createDownloadLink) ⇒ <code>Element</code>
	
<a name="NullXlsx"></a>

## NullXlsx
Minimal javascript library to create xlsx files


<a name="new_NullXlsx_new"></a>

### new NullXlsx(filename, options)
Creates a new xlsx file


| Param | Type | Description |
| --- | --- | --- |
| filename | <code>string</code> | Name of file once generated |
| options | <code>Object</code> | Settings |

<a name="NullXlsx+addSheetFromData"></a>

### nullXlsx.addSheetFromData(data, name) ⇒ [<code>NullXlsx</code>](#NullXlsx)
Create a spreadsheet from an array of arrays of data


**Returns**: [<code>NullXlsx</code>](#NullXlsx) - Returns itself for method chaining  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>Array.&lt;Array.&lt;\*&gt;&gt;</code> | Cell values |
| name | <code>string</code> | Name of sheet |

<a name="NullXlsx+generate"></a>

### nullXlsx.generate() ⇒ <code>ArrayBuffer</code>
Generates the xlsx file


**Returns**: <code>ArrayBuffer</code> - Array buffer containing the xlsx  
<a name="NullXlsx+createDownloadUrl"></a>

### nullXlsx.createDownloadUrl() ⇒ <code>string</code>
Creates an ObjectURL blob containing the generated xlsx


**Returns**: <code>string</code> - ObjectURL to xlsx  
<a name="NullXlsx+createDownloadLink"></a>

### nullXlsx.createDownloadLink(linkText) ⇒ <code>Element</code>
Create download <a> (or update existing)


**Returns**: <code>Element</code> - Link object  

| Param | Type | Description |
| --- | --- | --- |
| linkText | <code>string</code> \| <code>Element</code> | Existing link object or text to set on new link |


### NullZipArchive

A minimal non-compressing zip archive

#### new NullZipArchive(filename, [createFolderEntries])
Creates a new non-compressing zip archive


| Param | Type | Description |
| --- | --- | --- |
| filename | <code>string</code> | File names. Must be ASCII |
| [createFolderEntries] | <code>boolean</code> | If true a zip entry is made for each folder (subfolders should work without this) |

<a name="module_add-two-values..NullZipArchive+addFileFromString"></a>

#### nullZipArchive.addFileFromString(filename, content) ⇒ <code>NullZipArchive</code>
Add a text file to the archive, specifying the text


**Returns**: <code>NullZipArchive</code> - Returns itself for method chaining  

| Param | Type | Description |
| --- | --- | --- |
| filename | <code>string</code> | File name, including directory path (e.g. subdir/text.txt) |
| content | <code>string</code> | File contents |

<a name="module_add-two-values..NullZipArchive+addFileFromUint8Array"></a>

#### nullZipArchive.addFileFromUint8Array(filename, binaryContent) ⇒ <code>NullZipArchive</code>
Add a file to the archive, using an array buffer as source data


**Returns**: <code>NullZipArchive</code> - Returns itself for method chaining  

| Param | Type | Description |
| --- | --- | --- |
| filename | <code>string</code> | File name, including directory path (e.g. subdir/text.txt) |
| binaryContent | <code>Uint8Array</code> | Array buffer |

<a name="module_add-two-values..NullZipArchive+generate"></a>

#### nullZipArchive.generate() ⇒ <code>ArrayBuffer</code>
Generate a zip archive


**Returns**: <code>ArrayBuffer</code> - Array buffer containing the zip archive  
<a name="module_add-two-values..NullZipArchive+createDownloadUrl"></a>

#### nullZipArchive.createDownloadUrl() ⇒ <code>string</code>
Creates an ObjectURL blob containing the generated xlsx


**Returns**: <code>string</code> - ObjectURL to xlsx  
<a name="module_add-two-values..NullZipArchive+createDownloadLink"></a>

#### nullZipArchive.createDownloadLink(linkText) ⇒ <code>Element</code>
Create download link object (or update existing)


**Returns**: <code>Element</code> - Link object  

| Param | Type | Description |
| --- | --- | --- |
| linkText | <code>string</code> \| <code>HTMLAnchorElement</code> | Existing link object or text to set on new link |
