# ClientKeys

``` swift
public enum ClientKeys 
```

## Methods

### `formatClientIdentifier(clientType:sequence:)`

``` swift
public static func formatClientIdentifier(clientType: String, sequence: UInt64) -> String 
```

### `isValid(clientId:)`

``` swift
public static func isValid(clientId: String) -> Bool 
```

### `parse(clientIdentifier:)`

``` swift
static public func parse(clientIdentifier clientId: String) throws -> (String, UInt64) 
```
