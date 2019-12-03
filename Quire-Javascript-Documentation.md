## Members

<dl>
<dt><a href="#sortFromNewest">sortFromNewest</a> : <code>Boolean</code></dt>
<dd></dd>
<dt><a href="#sortByFavoriteActive">sortByFavoriteActive</a> : <code>Boolean</code></dt>
<dd></dd>
</dl>

## Constants

<dl>
<dt><a href="#editor">editor</a></dt>
<dd><p>Quill Editor</p>
</dd>
<dt><a href="#Notes">Notes</a> : <code>Array&lt;Note&gt;</code></dt>
<dd><p>A list to store our notes in</p>
</dd>
<dt><a href="#options">options</a></dt>
<dd><p>Options to apply for Quill</p>
</dd>
<dt><a href="#STATES">STATES</a></dt>
<dd><p>User settings</p>
</dd>
<dt><a href="#localSettings">localSettings</a></dt>
<dd><p>Load settings from localstorage if it&#39;s saved.</p>
</dd>
<dt><a href="#save_checkbox">save_checkbox</a></dt>
<dd><p>Save Checkbox Element in the DOM</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#main">main()</a></dt>
<dd><p>The main function that loads all available components</p>
</dd>
<dt><a href="#initializeLocalStorage">initializeLocalStorage()</a></dt>
<dd><p>Initialize localStorage keys before usage.</p>
</dd>
<dt><a href="#saveEditID">saveEditID(id)</a></dt>
<dd><p>Save edit-id key to localStorage</p>
</dd>
<dt><a href="#loadEditID">loadEditID()</a><code>Number</code></dt>
<dd><p>Load the edit-id key from localStorage</p>
</dd>
<dt><a href="#saveEventAnimation">saveEventAnimation()</a></dt>
<dd><p>Save animation</p>
</dd>
<dt><a href="#clearAllChildren">clearAllChildren(node)</a></dt>
<dd><p>Removes all children nodes from a given HTML Node</p>
</dd>
<dt><a href="#editorLoad">editorLoad(editor)</a></dt>
<dd><p>Load content into the Quill editor</p>
</dd>
<dt><a href="#clearContents">clearContents(editor)</a></dt>
<dd><p>Clears Quill editor content</p>
</dd>
<dt><a href="#storeContent">storeContent()</a></dt>
<dd><p>Store available notes to localStorage</p>
</dd>
<dt><a href="#resetEditor">resetEditor(editor)</a></dt>
<dd><p>Reset edit id, clear editor content, and its title</p>
</dd>
<dt><a href="#populateEditor">populateEditor(editor, noteId)</a></dt>
<dd><p>Setting content into editor from a selected Note</p>
</dd>
<dt><a href="#displayLatestNoteList">displayLatestNoteList()</a></dt>
<dd><p>Display maximum of 3 of the last changed notes</p>
</dd>
<dt><a href="#editOpenedNoteButton">editOpenedNoteButton(editor)</a></dt>
<dd><p>Opens last opened note from the landing page</p>
</dd>
<dt><a href="#makeAndStoreContent">makeAndStoreContent(editor)</a></dt>
<dd><p>Creates a note if it doesn&#39;t exist otherwise updates the current Note, and finally displays</p>
</dd>
<dt><a href="#hideEditorOptions">hideEditorOptions()</a></dt>
<dd><p>Upon calling, hides editor-related menu and displays the edit button</p>
</dd>
<dt><a href="#showEditorOptions">showEditorOptions()</a></dt>
<dd><p>Upon calling, displays editor-related menu and hides the edit button</p>
</dd>
<dt><a href="#addNote">addNote(note)</a></dt>
<dd><p>Add a note to the Notes list</p>
</dd>
<dt><a href="#removeBasedOnIndex">removeBasedOnIndex(index)</a></dt>
<dd><p>Remove a note from a given index</p>
</dd>
<dt><a href="#getNote">getNote(index)</a><code>Note</code></dt>
<dd><p>Retrieve a note based on a given index</p>
</dd>
<dt><a href="#getFavorites">getFavorites()</a><code>Array&lt;Note&gt;</code></dt>
<dd><p>Returns favorite notes</p>
</dd>
<dt><a href="#getNotesFromNewestToOldest">getNotesFromNewestToOldest()</a><code>Array&lt;Note&gt;</code></dt>
<dd><p>Returns sorted note array by newest</p>
</dd>
<dt><a href="#getNotesFromOldestToNewest">getNotesFromOldestToNewest()</a><code>Array&lt;Note&gt;</code></dt>
<dd><p>Returns sorted note array by oldest</p>
</dd>
<dt><a href="#getPreviewTextFromNote">getPreviewTextFromNote(note, from, to)</a><code>String</code></dt>
<dd><p>Returns preview text from a note</p>
</dd>
<dt><a href="#getAllNotes">getAllNotes()</a><code>Array&lt;Note&gt;</code></dt>
<dd><p>Retrieve all notes</p>
</dd>
<dt><a href="#setPredefinedNotes">setPredefinedNotes(notes)</a></dt>
<dd><p>Setting predefined notes</p>
</dd>
<dt><a href="#dateHowLongAgo">dateHowLongAgo(created, edited)</a><code>String</code></dt>
<dd><p>Translates date into a readable time format</p>
</dd>
<dt><a href="#getTextFromContent">getTextFromContent(content)</a><code>String</code></dt>
<dd><p>Separate the text from Note content</p>
</dd>
<dt><a href="#searchText">searchText(text, word)</a></dt>
<dd><p>Search a given word in a text</p>
</dd>
<dt><a href="#toggleFavorite">toggleFavorite()</a><code>Boolean</code></dt>
<dd><p>Toggles a note as favorite</p>
</dd>
<dt><a href="#setContent">setContent(Object)</a></dt>
<dd></dd>
<dt><a href="#removeNoteEventHandler">removeNoteEventHandler(event, editor)</a></dt>
<dd><p>Event handler for mouse click to remove a Note</p>
</dd>
<dt><a href="#setFavoriteNoteEventHandler">setFavoriteNoteEventHandler(event)</a></dt>
<dd><p>Event handler to favorite selected note</p>
</dd>
<dt><a href="#button3DotEventHandler">button3DotEventHandler(event)</a></dt>
<dd><p>Event handler for showing and hiding list member buttons</p>
</dd>
<dt><a href="#sortEventHandler">sortEventHandler()</a></dt>
<dd><p>Event handler for sorting a list of Notes</p>
</dd>
<dt><a href="#favoriteEventHandler">favoriteEventHandler()</a></dt>
<dd><p>Event handler for toggling list of favorite Notes</p>
</dd>
<dt><a href="#searchEventHandler">searchEventHandler()</a></dt>
<dd><p>Event handler for search input</p>
</dd>
<dt><a href="#printEventHandler">printEventHandler()</a></dt>
<dd><p>Event handler for print</p>
</dd>
<dt><a href="#noteOnClickEventHandler">noteOnClickEventHandler(event, editor)</a></dt>
<dd><p>Event handler for editing selected note</p>
</dd>
<dt><a href="#mobileToolbarExtensionEventHandler">mobileToolbarExtensionEventHandler()</a></dt>
<dd><p>Event handler for toggling the collapse of the toolbar on mobile view</p>
</dd>
<dt><a href="#searchIconEventHandler">searchIconEventHandler()</a></dt>
<dd><p>Event handler for clicking the search image on note list view</p>
</dd>
<dt><a href="#newNoteButtonEventHandler">newNoteButtonEventHandler(event, editor)</a></dt>
<dd><p>Event handler to create and show a fresh editor</p>
</dd>
<dt><a href="#quireLogoEventHandler">quireLogoEventHandler(event, editor)</a></dt>
<dd><p>Event handler to switch to landing page upon clicking Q symbol</p>
</dd>
<dt><a href="#mainPageClickEventHandler">mainPageClickEventHandler(event)</a></dt>
<dd><p>Event handler to close the sidebar upon clicking outside the sidebar</p>
</dd>
<dt><a href="#saveButtonEventHandler">saveButtonEventHandler(event, editor)</a></dt>
<dd><p>Event handler to animate save, and save content from the editor</p>
</dd>
<dt><a href="#createNewNote">createNewNote(event, editor)</a></dt>
<dd><p>Resets the editor and points the current state to &#39;EDITOR&#39;</p>
</dd>
<dt><a href="#addEventListeners">addEventListeners(editor)</a></dt>
<dd><p>Attaches available event listeners</p>
</dd>
<dt><a href="#displayNotes">displayNotes(notes)</a></dt>
<dd><p>Displays notes in the landing page</p>
</dd>
<dt><a href="#displayListNotes">displayListNotes(notes)</a></dt>
<dd><p>Displays notes in the sidebar</p>
</dd>
<dt><a href="#showEditButton">showEditButton(eventHandler)</a></dt>
<dd><p>Shows edit button</p>
</dd>
<dt><a href="#showEditor">showEditor(animateDelay)</a></dt>
<dd><p>Add animation to slide landing page away. Add display none to landingpage section and finally show the editor</p>
</dd>
<dt><a href="#showLandingPage">showLandingPage(eventHandler)</a></dt>
<dd><p>Show landing page</p>
</dd>
<dt><a href="#noteListSlide">noteListSlide()</a></dt>
<dd><p>Animation for the sidebar</p>
</dd>
<dt><a href="#noNotesTemplate">noNotesTemplate()</a><code>String</code></dt>
<dd><p>Template when there are no notes to be loaded</p>
</dd>
<dt><a href="#notesTemplate">notesTemplate(param0)</a><code>String</code></dt>
<dd><p>Template for a note in the landing page</p>
</dd>
<dt><a href="#listNoteTemplate">listNoteTemplate(param0)</a><code>String</code></dt>
<dd><p>Template for a note in the sidebar</p>
</dd>
<dt><a href="#saveUserSettings">saveUserSettings()</a></dt>
<dd><p>Saves user settings to localStorage</p>
</dd>
<dt><a href="#setTheme">setTheme(theme)</a></dt>
<dd><p>Set the current theme</p>
</dd>
<dt><a href="#setState">setState(state)</a></dt>
<dd><p>Sets state</p>
</dd>
<dt><a href="#isCurrentState">isCurrentState(state)</a><code>Boolean</code></dt>
<dd><p>Check the current state</p>
</dd>
<dt><a href="#getCurrentState">getCurrentState()</a><code><a href="#STATES">STATES</a></code></dt>
<dd><p>Get the current state</p>
</dd>
<dt><a href="#resetFontStatus">resetFontStatus()</a></dt>
<dd><p>Resets the font status color and text in the sidebar</p>
</dd>
<dt><a href="#setFont">setFont(font)</a></dt>
<dd><p>Set the current font</p>
</dd>
</dl>

<a name="sortFromNewest"></a>

## sortFromNewest : <code>Boolean</code>
**Kind**: global variable  
<a name="sortByFavoriteActive"></a>

## sortByFavoriteActive : <code>Boolean</code>
**Kind**: global variable  
<a name="editor"></a>

## editor
Quill Editor

**Kind**: global constant  
<a name="Notes"></a>

## Notes : <code>Array&lt;Note&gt;</code>
A list to store our notes in

**Kind**: global constant  
<a name="options"></a>

## options
Options to apply for Quill

**Kind**: global constant  
<a name="STATES"></a>

## STATES
Enum Object that contains the different states

**Kind**: global constant  
<a name="localSettings"></a>

## localSettings
Load settings from localstorage if it's saved.

**Kind**: global constant  
<a name="save_checkbox"></a>

## save\_checkbox
Save Checkbox Element in the DOM

**Kind**: global constant  
<a name="main"></a>

## main()
The main function that loads all available components

**Kind**: global function  
<a name="initializeLocalStorage"></a>

## initializeLocalStorage()
Initialize localStorage keys before usage.

**Kind**: global function  
<a name="saveEditID"></a>

## saveEditID(id)
Save edit-id key to localStorage

**Kind**: global function  

| Param | Type |
| --- | --- |
| id | <code>Number</code> | 

<a name="loadEditID"></a>

## loadEditID()<code>Number</code>
Load the edit-id key from localStorage

**Kind**: global function  
<a name="saveEventAnimation"></a>

## saveEventAnimation()
Save animation

**Kind**: global function  
<a name="clearAllChildren"></a>

## clearAllChildren(node)
Removes all children nodes from a given HTML Node

**Kind**: global function  

| Param | Type |
| --- | --- |
| node | <code>Node</code> | 

<a name="editorLoad"></a>

## editorLoad(editor)
Load content into the Quill editor

**Kind**: global function  

| Param | Type |
| --- | --- |
| editor | <code>Quill</code> | 

<a name="clearContents"></a>

## clearContents(editor)
Clears Quill editor content

**Kind**: global function  

| Param | Type |
| --- | --- |
| editor | <code>Quill</code> | 

<a name="storeContent"></a>

## storeContent()
Store available notes to localStorage

**Kind**: global function  
<a name="resetEditor"></a>

## resetEditor(editor)
Reset edit id, clear editor content, and its title

**Kind**: global function  

| Param | Type |
| --- | --- |
| editor | <code>Quill</code> | 

<a name="populateEditor"></a>

## populateEditor(editor, noteId)
Setting content into editor from a selected Note

**Kind**: global function  

| Param | Type |
| --- | --- |
| editor | <code>Quill</code> | 
| noteId | <code>Number</code> | 

<a name="displayLatestNoteList"></a>

## displayLatestNoteList()
Display maximum of 3 of the last changed notes

**Kind**: global function  
<a name="editOpenedNoteButton"></a>

## editOpenedNoteButton(editor)
Opens last opened note from the landing page

**Kind**: global function  

| Param | Type |
| --- | --- |
| editor | <code>Quill</code> | 

<a name="makeAndStoreContent"></a>

## makeAndStoreContent(editor)
Creates a note if it doesn't exist otherwise updates the current Note, and finally displays

**Kind**: global function  

| Param | Type |
| --- | --- |
| editor | <code>Quill</code> | 

<a name="hideEditorOptions"></a>

## hideEditorOptions()
Upon calling, hides editor-related menu and displays the edit button

**Kind**: global function  
<a name="showEditorOptions"></a>

## showEditorOptions()
Upon calling, displays editor-related menu and hides the edit button

**Kind**: global function  
<a name="addNote"></a>

## addNote(note)
Add a note to the Notes list

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| note | <code>Note</code> | accepts a Note object |

<a name="removeBasedOnIndex"></a>

## removeBasedOnIndex(index)
Remove a note from a given index

**Kind**: global function  

| Param | Type |
| --- | --- |
| index | <code>number</code> | 

<a name="getNote"></a>

## getNote(index)<code>Note</code>
Retrieve a note based on a given index

**Kind**: global function  

| Param | Type |
| --- | --- |
| index | <code>number</code> | 

<a name="getFavorites"></a>

## getFavorites()<code>Array&lt;Note&gt;</code>
Returns favorite notes

**Kind**: global function  
<a name="getNotesFromNewestToOldest"></a>

## getNotesFromNewestToOldest()<code>Array&lt;Note&gt;</code>
Returns sorted note array by newest

**Kind**: global function  
<a name="getNotesFromOldestToNewest"></a>

## getNotesFromOldestToNewest()<code>Array&lt;Note&gt;</code>
Returns sorted note array by oldest

**Kind**: global function  
<a name="getPreviewTextFromNote"></a>

## getPreviewTextFromNote(note, from, to)<code>String</code>
Returns preview text from a note

**Kind**: global function  

| Param | Type |
| --- | --- |
| note | <code>Note</code> | 
| from | <code>number</code> | 
| to | <code>number</code> | 

<a name="getAllNotes"></a>

## getAllNotes()<code>Array&lt;Note&gt;</code>
Retrieve all notes

**Kind**: global function  
<a name="setPredefinedNotes"></a>

## setPredefinedNotes(notes)
Setting predefined notes

**Kind**: global function  

| Param | Type |
| --- | --- |
| notes | <code>Array&lt;Note&gt;</code> | 

<a name="dateHowLongAgo"></a>

## dateHowLongAgo(created, edited)<code>String</code>
Translates date into a readable time format

**Kind**: global function  

| Param | Type |
| --- | --- |
| created | <code>number</code> | 
| edited | <code>number</code> | 

<a name="getTextFromContent"></a>

## getTextFromContent(content)<code>String</code>
Separate the text from Note content

**Kind**: global function  

| Param | Type |
| --- | --- |
| content | <code>Object</code> | 

<a name="searchText"></a>

## searchText(text, word)
Search a given word in a text

**Kind**: global function  

| Param | Type |
| --- | --- |
| text | <code>string</code> | 
| word | <code>string</code> | 

<a name="toggleFavorite"></a>

## toggleFavorite()<code>Boolean</code>
Toggles a note as favorite

**Kind**: global function  
<a name="setContent"></a>

## setContent(Object)
**Kind**: global function  

| Param | Type |
| --- | --- |
| Object | <code>Object</code> \| <code>String</code> | 

<a name="removeNoteEventHandler"></a>

## removeNoteEventHandler(event, editor)
Event handler for mouse click to remove a Note

**Kind**: global function  

| Param | Type |
| --- | --- |
| event | <code>MouseEvent</code> | 
| editor | <code>Quill</code> | 

<a name="setFavoriteNoteEventHandler"></a>

## setFavoriteNoteEventHandler(event)
Event handler to favorite selected note

**Kind**: global function  

| Param | Type |
| --- | --- |
| event | <code>MouseEvent</code> | 

<a name="button3DotEventHandler"></a>

## button3DotEventHandler(event)
Event handler for showing and hiding list member buttons

**Kind**: global function  

| Param | Type |
| --- | --- |
| event | <code>MouseEvent</code> | 

<a name="sortEventHandler"></a>

## sortEventHandler()
Event handler for sorting a list of Notes

**Kind**: global function  
<a name="favoriteEventHandler"></a>

## favoriteEventHandler()
Event handler for toggling list of favorite Notes

**Kind**: global function  
<a name="searchEventHandler"></a>

## searchEventHandler()
Event handler for search input

**Kind**: global function  
<a name="printEventHandler"></a>

## printEventHandler()
Event handler for print

**Kind**: global function  
<a name="noteOnClickEventHandler"></a>

## noteOnClickEventHandler(event, editor)
Event handler for editing selected note

**Kind**: global function  

| Param | Type |
| --- | --- |
| event | <code>MouseEvent</code> | 
| editor | <code>Quill</code> | 

<a name="mobileToolbarExtensionEventHandler"></a>

## mobileToolbarExtensionEventHandler()
Event handler for toggling the collapse of the toolbar on mobile view

**Kind**: global function  
<a name="searchIconEventHandler"></a>

## searchIconEventHandler()
Event handler for clicking the search image on note list view

**Kind**: global function  
<a name="newNoteButtonEventHandler"></a>

## newNoteButtonEventHandler(event, editor)
Event handler to create and show a fresh editor

**Kind**: global function  

| Param | Type |
| --- | --- |
| event | <code>MouseEvent</code> | 
| editor | <code>Quill</code> | 

<a name="quireLogoEventHandler"></a>

## quireLogoEventHandler(event, editor)
Event handler to switch to landing page upon clicking Q symbol

**Kind**: global function  

| Param | Type |
| --- | --- |
| event | <code>MouseEvent</code> | 
| editor | <code>Quill</code> | 

<a name="mainPageClickEventHandler"></a>

## mainPageClickEventHandler(event)
Event handler to close the sidebar upon clicking outside the sidebar

**Kind**: global function  

| Param | Type |
| --- | --- |
| event | <code>MouseEvent</code> | 

<a name="saveButtonEventHandler"></a>

## saveButtonEventHandler(event, editor)
Event handler to animate save, and save content from the editor

**Kind**: global function  

| Param | Type |
| --- | --- |
| event | <code>MouseEvent</code> | 
| editor | <code>Quill</code> | 

<a name="createNewNote"></a>

## createNewNote(event, editor)
Resets the editor and points the current state to 'EDITOR'

**Kind**: global function  

| Param | Type |
| --- | --- |
| event | <code>MouseEvent</code> | 
| editor | <code>Quill</code> | 

<a name="addEventListeners"></a>

## addEventListeners(editor)
Attaches available event listeners

**Kind**: global function  

| Param | Type |
| --- | --- |
| editor | <code>Quill</code> | 

<a name="displayNotes"></a>

## displayNotes(notes)
Displays notes in the landing page

**Kind**: global function  

| Param | Type |
| --- | --- |
| notes | <code>Array&lt;Note&gt;</code> | 

<a name="displayListNotes"></a>

## displayListNotes(notes)
Displays notes in the sidebar

**Kind**: global function  

| Param | Type |
| --- | --- |
| notes | <code>Array&lt;Note&gt;</code> | 

<a name="showEditButton"></a>

## showEditButton(eventHandler)
Shows edit button

**Kind**: global function  

| Param | Type |
| --- | --- |
| eventHandler | <code>function</code> | 

<a name="showEditor"></a>

## showEditor(animateDelay)
Add animation to slide landing page away. Add display none to landingpage section and finally show the editor

**Kind**: global function  

| Param | Type |
| --- | --- |
| animateDelay | <code>Boolean</code> | 

<a name="showLandingPage"></a>

## showLandingPage(eventHandler)
Show landing page

**Kind**: global function  

| Param | Type |
| --- | --- |
| eventHandler | <code>function</code> | 

<a name="noteListSlide"></a>

## noteListSlide()
Animation for the sidebar

**Kind**: global function  
<a name="noNotesTemplate"></a>

## noNotesTemplate()<code>String</code>
Template when there are no notes to be loaded

**Kind**: global function  
<a name="notesTemplate"></a>

## notesTemplate(param0)<code>String</code>
Template for a note in the landing page

**Kind**: global function  

| Param | Type |
| --- | --- |
| param0 | <code>Object</code> | 
| param0.title | <code>String</code> | 
| param0.content | <code>Object</code> | 
| param0.lastChanged | <code>Number</code> | 
| param0.dateOfCreation | <code>Number</code> | 

<a name="listNoteTemplate"></a>

## listNoteTemplate(param0)<code>String</code>
Template for a note in the sidebar

**Kind**: global function  

| Param | Type |
| --- | --- |
| param0 | <code>Object</code> | 
| param0.title | <code>String</code> | 
| param0.content | <code>Object</code> | 
| param0.lastChanged | <code>Number</code> | 
| param0.dateOfCreation | <code>Number</code> | 
| param0.isFavorite | <code>Boolean</code> | 

<a name="saveUserSettings"></a>

## saveUserSettings()
Saves user settings to localStorage

**Kind**: global function  
<a name="setTheme"></a>

## setTheme(theme)
Set the current theme

**Kind**: global function  

| Param | Type |
| --- | --- |
| theme | <code>String</code> | 

<a name="setState"></a>

## setState(state)
Sets state

**Kind**: global function  

| Param | Type |
| --- | --- |
| state | [<code>STATES</code>](#STATES) | 

<a name="isCurrentState"></a>

## isCurrentState(state)<code>Boolean</code>
Check the current state

**Kind**: global function  

| Param | Type |
| --- | --- |
| state | [<code>STATES</code>](#STATES) | 

<a name="getCurrentState"></a>

## getCurrentState()[<code>STATES</code>](#STATES)
Get the current state

**Kind**: global function  
<a name="resetFontStatus"></a>

## resetFontStatus()
Resets the font status color and text in the sidebar

**Kind**: global function  
<a name="setFont"></a>

## setFont(font)
Set the current font

**Kind**: global function  

| Param | Type |
| --- | --- |
| font | <code>String</code> | 

