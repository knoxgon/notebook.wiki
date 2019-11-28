# Quire JavaScript Documentation

## ***Array*** Notes

An array that contains all our notes


## ***class*** Note
```js
class Note {
    constructor({title: String, content: Object, dateOfCreation: Number, lastChanged: Number, isFavorite: Boolean}: Object);
    setContent(content: Object);
    setFavorite();
}
```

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

Add a note to the **Notes** list

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| note | Note | | A note object |



## ***function*** removeBasedOnIndex


```js
function removeBasedOnIndex(index: Number) : void
```

Removes a given note from the **Notes** list

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| index | Number | | The note position in the array that you want to remove. |



## ***function*** removeFirstFoundBasedOnTitle


```js
function removeFirstFoundBasedOnTitle(title: String) : void
```

Removes the first note it finds with a given title

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| title | String | | The title of a Note |



## ***function*** getNote


```js
function getNote(index: Number) : Note
```

Retrieve a note based on a given index

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| index | Number | | Index of a given note |



## ***function*** getAllNotes


```js
function getAllNotes() : Array
```

Retrieve all notes



## ***function*** setPredefinedNotes


```js
function setPredefinedNotes(notes: Array)
```

Set predefined notes

Retrieve a note based on a given index

| Param | Type | Default | Description |
| :-------------: | :-------------: |:-------------:| :-----:|
| notes | Array | |  |
