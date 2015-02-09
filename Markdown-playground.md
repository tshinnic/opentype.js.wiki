### Character code mapping
#### font.mapping {}

When character mapping data is found in a font file, a synopsis of the mapping information is saved within this object.
It should be the case that all information needed by callers is available through APIs rather than direct access to these tables.

Property  |Notes
------------- |:------------
.minCharCode   | starting code value of entire character code range covered by the active mapping;
.maxCharCode   | ending value for range; 
.numCharCodes  | total count of defined character codes; note that this need not be equal to max-min, as there will likely be gaps in the range where no glyphs are defined for a character code;


#### Character Code Mapping API

These APIs are mixed into the Font object:

##### .getGIDFromCode(charCode)

Given a character code with the active mapping, return the glyph index (GID) for the glyph for that code.
Returns zero (0) if there isn't a mapping for that code.  (GID 0 is the `.notdef` glyph)

##### .getFirstCode()
##### .getNextCode(prevCharCode)

These allow the caller to scan through the list of all character codes that are 
defined by the active mapping.

Begin the scan by calling `font.getFirstCode()`. This should return the same character code value as seen in `font.minCharCode`.
Continue the scan by calling `font.getNextCode(prevCode)`.  This will return the next defined character code that follows the previously returned code value.  When all character codes have been returned then
`font.getNextCode()` will return `undefined`.

Both of these APIs actually return two values enclosed as an array.  The first value is the character code.  The second value is the glyph index (GID) for that code.
Often both these values are needed by callers and so both are returned here.

```javascript
  next = font.getFirstCode();
  while( next ) {
    charCode = next[0];
    gid      = next[1];
    var glyphName = font.getNameFromGID(gid);
    ...&middot;.
    next = font.getNextCode(next[0]);
  }

```

As a convenience you can use `font.getNextCode(next)` and the enclosed character code will be used.


##### .getGlyphFromGID()

##### .setCharMapSelect()
##### .getCharMapInfo()
##### .setActiveMapping

##### .getGlyphFromGID()

##### .setCharMapSelect()
##### .getCharMapInfo()
##### .setActiveMapping





```javascript
  a = 'abc';
```


# Junk

  - .minCharCode   - starting value of entire code range covered by the active mapping
  - .maxCharCode   - ending value 
  - .numCharCodes  - total count of defined character codes; note that this need not be equal to max-min, as there might be (will likely be) gaps in the range where no glyphs are defined for a character code

