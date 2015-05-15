# Arguments

**aSignature** : Four letter name of the record such as WEAP, ARMO, ARMA

**aName** : Elements name in the form of a string contained in single quotes 'Emittance'

**aMembers** : ?? Indicating the const being used with the function or procedure.  Such as IwbRecordMemberDef, IwbValueDef.

**aAllowUnordered** : Boolean value indicating whether or not the order of Records is ignored.  The default is False.

**aAddInfoCallback** : ?? Callback default is nil.

**aPriority** : The priority considered when detecting conflicts.  Default is cpNormal.

 Name | Info
-------|-------
cpIgnore |
cpBenignIfAdded |
cpBenign |
cpTranslate |
cpNormal |
cpCritical |
cpFormID |

**aRequired** : Indicates whether or not the record is required.  Boolean value default is False.

**aAfterLoad** : ?? Callback default is nil.

**aAfterSet** : ?? Callback default is nil.

**aSize** : ?? Refers to strings.  Integer value default is 0.

**aDontShow** : Callback routine used to hide the element so it does not show.  Used mostly to hide information that is not accessible in the GECK or CK.

**aDecider** : Indicates the callback routine for the Union Decider.  The decider references an element in the record.  An example would an element with the name 'Type'.  The callback returns an integer. The integer from the callback (counting from 0) indicates which element will be used. The element can be basic like wbInteger, or it can be en entire wbStruct.  Default is nil.

**aSizeMatch** : ?? Boolean value indicates whether or not the size matches.  Default value is False.

**aCountCallback** : Callback used to manage the count of fields or elements present.  Used with things such as Keywords or Leveled lists.

**aIntType**

 xEdit | Type | Size/Bits | Info
-------|-------|-------|-------
itU8 | Unsigned | 8 |
itS8 | Signed | 8 |
itU16 | Unsigned | 16 |
itS16 | Signed | 16 |
itU32 | Unsigned | 32 |
itS32 | Signed | 32 |
itU64 | Unsigned | 64 |
itS64 | Signed | 64 |
itU24 | Unsigned | 24 |
itU6to30 | Unsigned | ?? | ??

**aNames** : used with `wbEnum` and indicates the value starting with 0.

**aSparseNames** : used with `wbEnum` allowing you to specifiy sparce values such as $22, $33 that may not be in any kind of incremental order.

**aFormater** : ??

**aDefault** : Default value assigned to the function of procedure.

**aToStr** : Callback to convert the integer to a string.

**aToInt** : Callback to convert the string to an integer.

**aNormalizer** : ?? Callback to normalize floating point values.

**aOptionalFromElement** : The number of elements indicated by the value are optional and could be missing. Imagine a struct of 10 elements as shown below in the struct CRVA, 'Crime Values'.  A value of "7" means that fields starting from 7th (counted from 0) are optional.  The last three, starting from 'Steal Multiplier', would be optional.  Default value is '-1'.
```pascal
wbStruct(CRVA, 'Crime Values', [
      {01} wbInteger('Arrest', itU8, wbEnum(['False', 'True'])),
      {02} wbInteger('Attack On Sight', itU8, wbEnum(['False', 'True'])),
      {02} wbInteger('Murder', itU16),
      {02} wbInteger('Assault', itU16),
      {02} wbInteger('Trespass', itU16),
      {02} wbInteger('Pickpocket', itU16),
      {02} wbInteger('Unknown', itU16),
      {02} wbFloat('Steal Multiplier'),
      {02} wbInteger('Escape', itU16),
      {02} wbInteger('Werewolf', itU16)
      ], cpNormal, False, nil, 7),
```

# Functions

### Simple Functions:

- **wbInteger (aSignature, aName, aIntType, aToStr, aToInt, aPriority, aRequired, aDontShow, aAfterSet, aDefault, aGetCP)** uses ``aIntType`` to define what type of integer ``aName`` is.
- **wbFloat** does not use ``aIntType`` and assumes it is a 32 bit float.
- **wbString**
- **wbByteArray** uses ``aSize`` to define the number of bytes in place of using ``aIntType``.  It's very flexible in that is can be any value 1, 2, 8, 24, 160.  When 0 is used that is treated in a special way.  It means to read all the bytes until the end of the current structure. It is useful for defining undecoded or unused data, including alignment bytes.
- **wbUnknown** is similar to wbByteArray but does not require ``aSize``.  It is used for undecoded data and will read all the bytes until the end of the current structure.

### Special Functions:

- **wbFormID** an unsigned 32 bit integer that holds a FormID.
- **wbFormIDCK** a derivative used for the purpose of error checking.  If the expected FormID is not found it will return an error when ``Check For Errors`` is run in xEdit.
- **wbFlags**
- **wbEnum** A sequential list starting at zero.  It is different from wbFlags because it's used to apply stings to numeric values.
- **wbStringMGEFcode** holds a magic Effect code Name.
- **wbLString** Is used with localized strings for Skyrim only so far.  This is either a 4 byte integer or a string.
- **wbLenString** which starts with a prefix containing the length of a string (pascal type string).

### Complex Functions:

- **wbStruct**
- **wbArray**
- **wbUnion** Defines alternatives for the same field.  The field used depends on the result from the ``aDecider`` callback.
- **wbEmpty** used for alternatives when there is nothing.
- **wbRecord** A wbRecord associates a prefix containing a signature and a length with another type.  They are implemented as: wbSubRecord, wbSubRecordArray, wbSubRecordStruct, wbSubrecordUnion and wbMainRecord.  wbMainRecord is the mandatory first record of any Form in a game. It contains the form header.

### wbR Complex Functions:

- **wbRStruct**
- **wbRArray**
- **wbRUnion** Used when there is more than one possible record for this field.

### Functions Suffixes:
One or two letter suffix are used to denote sorting or special handling for the type.

**S** = Sorted, **SK** = Sorted Key (The key is made of a predetermined list of field), **LC** = LowerCase, **KC** = KeepCase for comparison.

#### Suffixes specific to save game structures
**C** = Chapters. (Used in saves for structures that are not records, ie they don't have signatures).  **T** = Terminated (used by saves in FO3 and FNV, not in the active version yet).