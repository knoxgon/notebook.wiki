# Quire JavaScript Documentation

## ***Array*** Notes

An array that contains all our notes.


## ***class*** Note
```js
class Note {
    constructor({title: String, content: Object, dateOfCreation: Number, lastChanged: Number, isFavorite: Boolean}: Object);
    setContent(content: Object);
    setFavorite();
}
```

#### constructor

```js
constructor({title, content, dateOfCreation, lastChanged, isFavorite}) : void;
```

| Param | Type | Default | Description |
| :------------- | :-------------: |:-------------:| :-----:|
| param.title | String | Untitled | The title of the **Note** |
| param.content | Object | { } | A JSON parsed object that contains the **ops** from Quill content |
| param.dateOfCreation | Number | Date.Now | The date that the **note** was created |
| param.lastChanged | Number | Date.Now | The date that the note was last edited |
| param.isFavorite | Boolean | false |  |



#### ***method*** setContent

```js
(method) setContent(content: Object) : void;
```

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| content | Object | | A JSON parsed object that contains the **ops** from Quill content |


## ***function*** addNote

```js
function addNote(note: Note) : void
```

Add a note to the **Notes** list.

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| note | Note | | A note object |



## ***function*** removeBasedOnIndex


```js
function removeBasedOnIndex(index: Number) : void
```

Removes a given note from the **Notes** list.

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| index | Number | | The note position in the array that you want to remove. |



## ***function*** removeFirstFoundBasedOnTitle


```js
function removeFirstFoundBasedOnTitle(title: String) : void
```

Removes the first note it finds with a given title.

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| title | String | | The title of a Note |



## ***function*** getNote


```js
function getNote(index: Number) : Note
```

Retrieve a note based on a given index.

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| index | Number | | Index of a given note |



## ***function*** getAllNotes


```js
function getAllNotes() : Note[]
```

Retrieve all notes.



## ***function*** setPredefinedNotes


```js
function setPredefinedNotes(notes: Note[])
```

Set predefined notes.


| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| notes | Note | | An array of notes that will populate the global Notes array |


## ***function*** getFavorites


```js
function getFavorites() : Note[]
```

Retrieve notes that are marked as favorite


## ***function*** getNotesFromNewestToOldest


```js
function getNotesFromNewestToOldest() : Note[]
```

Retrieve a sorted array of notes based on when they were last edited / created. Newest to oldest.


## ***function*** getNotesFromOldestToNewest


```js
function getNotesFromOldestToNewest() : Note[]
```

Retrieve a sorted array of notes based on when they were last edited / created. Oldest to newest.


## ***function*** getPreviewTextFromNote


```js
function getPreviewTextFromNote(note: Note, from: Number, to: Number) : String
```

Get a part of a notes text based on start and the end.

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| note | Note | | The note object that you want to get the text from |
| from | Number | | The start position |
| to | Number | | The end position |



## ***function*** dateHowLongAgo


```js
function dateHowLongAgo(created: Number, edited: Number) : String
```

Get a string that shows when a note last was created and edited.

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| created | Number | | The date a note was created |
| edited | Number | | The date a note was edited |



## ***function*** getTextFromContent


```js
function getTextFromContent(content: Object) : String
```

Splits apart the content of a note and returns the text part, ignores anything not a text and formatting.

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| content | Object | | The content of a Note |


## ***function*** hideEditorOptions


```js
function hideEditorOptions() : void
```

Hides the editor, the toolbar and makes the document readonly.


## ***function*** showEditorOptions


```js
function showEditorOptions() : void
```

Shows the editor, the toolbar and makes the document writeable.


## ***function*** notesTemplate


```js
function notesTemplate(note: Note) : String
```

Returns a template of a note in HTML format, used for the landing page "latest notes".

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| note | Note | | A note object that you want to get a template for |


## ***function*** displayNotes


```js
function displayNotes(notes: Note[]) : String
```

Displays the latest notes in the landing page.

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| notes | Note[] | | The notes that you want to have shown in the landing page |



## ***function*** listNoteTemplate


```js
function listNoteTemplate(note: Note) : 
```

Returns a template of a note in HTML format, used for the list in the Sidebar menu.

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| note | Note | | A note object that you want to get a template for |


## ***function*** displayListNotes


```js
function displayListNotes(notes: Note[]) : String
```

Displays the latest notes in the sidebar menu.

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| notes | Note[] | | The notes that you want to have shown in the Sidebar menu |
