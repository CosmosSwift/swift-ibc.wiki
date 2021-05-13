# Host

``` swift
public enum Host 
```

## Methods

### `clientIdentifierValidator(id:)`

``` swift
public static func clientIdentifierValidator(id: String) throws 
```

### `channelIdentifierValidator(id:)`

/ ConnectionIdentifierValidator is the default validator function for Connection identifiers.
/ A valid Identifier must be between 10-64 characters and only contain alphanumeric and some allowed
/ special characters (see IsValidID).

``` swift
public static func channelIdentifierValidator(id: String) throws 
```

### `portIdentifierValidator(id:)`

``` swift
public static func portIdentifierValidator(id: String) throws 
```
