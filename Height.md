# Height

``` swift
public struct Height: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(_:)`

``` swift
init(_ height: Ibc_Core_Client_V1_Height) 
```

## Properties

### `isZero`

/ IsRevisionFormat checks if a chainID is in the format required for parsing revisions
/ The chainID must be in the form:​ \`{chainID}-{revision}
/ 24-host may enforce stricter checks on chainID
/ ZeroHeight is a helper function which returns an uninitialized height.
/ NewHeight is a constructor for the IBC height type
/ GetRevisionNumber returns the revision-number of the height
/ GetRevisionHeight returns the revision-height of the height
/ Compare implements a method to compare two heights. When comparing two heights a, b
/ we can call a.Compare(b) which will return
/ -1 if a \< b
/ 0  if a = b
/ 1  if a \> b
/
/ It first compares based on revision numbers, whichever has the higher revision number is the higher height
/ If revision number is the same, then the revision height is compared
/ LT Helper comparison function returns true if h \< other
/ LTE Helper comparison function returns true if h \<= other
/ GT Helper comparison function returns true if h \> other
/ GTE Helper comparison function returns true if h \>= other
/ EQ Helper comparison function returns true if h == other
/ String returns a string representation of Height
/ Decrement will return a new height with the RevisionHeight decremented
/ If the RevisionHeight is already at lowest value (1), then false success flag is returend
/ Increment will return a height with the same revision number but an
/ incremented revision height

``` swift
public var isZero: Bool 
```

## Default Implementations

### `init(_:)`

``` swift
init(_ height: Ibc_Core_Client_V1_Height) 
```

### `isZero`

/ IsRevisionFormat checks if a chainID is in the format required for parsing revisions
/ The chainID must be in the form:​ \`{chainID}-{revision}
/ 24-host may enforce stricter checks on chainID
/ ZeroHeight is a helper function which returns an uninitialized height.
/ NewHeight is a constructor for the IBC height type
/ GetRevisionNumber returns the revision-number of the height
/ GetRevisionHeight returns the revision-height of the height
/ Compare implements a method to compare two heights. When comparing two heights a, b
/ we can call a.Compare(b) which will return
/ -1 if a \< b
/ 0  if a = b
/ 1  if a \> b
/
/ It first compares based on revision numbers, whichever has the higher revision number is the higher height
/ If revision number is the same, then the revision height is compared
/ LT Helper comparison function returns true if h \< other
/ LTE Helper comparison function returns true if h \<= other
/ GT Helper comparison function returns true if h \> other
/ GTE Helper comparison function returns true if h \>= other
/ EQ Helper comparison function returns true if h == other
/ String returns a string representation of Height
/ Decrement will return a new height with the RevisionHeight decremented
/ If the RevisionHeight is already at lowest value (1), then false success flag is returend
/ Increment will return a height with the same revision number but an
/ incremented revision height

``` swift
public var isZero: Bool 
```
