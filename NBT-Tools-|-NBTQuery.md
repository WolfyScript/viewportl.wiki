The NBTQuery makes it possible to fetch specific data from NBT.

The way it works is that the NBTQuery constructs a NBTComound, of the values it was specified to fetch, and then returns it.
That compound can be then used for anything, like merging it with other items NBT Tags (See CustomCraftings' NBTMergeAdapter).

The query is written in JSON and provides options to filter elements by value, index in lists, and child NBT nodes.
To build the query and describe the desired output, you can use the following settings.

## General Settings
> Can be used for all types of NBT Tags (including primitive, compound, lists, etc.)  

By using a boolean value, you can either not include a Tag in a result (`false` **default**), or include it (`true`).  
When used for Compounds, it includes the whole Compound with all child tags!  
For List Tags, it includes the whole list.

Example:  
```json
"<tag_key>": true
```

## Primitive Settings
Includes the tag if it matches the specified value.

### String
```json
"<tag_key>": "<value>"
```
### Byte
```json5
"<tag_key>": "<value>b",
// or
"<tag_key>": "<value>B"
```
### Short
```json5
"<tag_key>": "<value>s",
// or
"<tag_key>": "<value>S"
```
### Integer
```json5
"<tag_key>": "<value>i",
// or
"<tag_key>": "<value>I",
// or
"<tag_key>": <value>
```
### Long
```json5
"<tag_key>": "<value>l",
// or
"<tag_key>": "<value>L"
```
### Double
```json5
"<tag_key>": "<value>d",
// or
"<tag_key>": "<value>D",
// or
"<tag_key>": <value>
```
### Float
```json5
"<tag_key>": "<value>f",
// or
"<tag_key>": "<value>F"
```

## Compound
Includes the Compound Tag with all the children that match the inclusion settings.