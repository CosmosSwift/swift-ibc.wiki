# ClientParams

``` swift
public struct ClientParams: Codable 
```

## Inheritance

`Codable`

## Properties

### `` `default` ``

/ ParamKeyTable type declaration for parameters
/ NewParams creates a new parameter configuration for the ibc transfer module

``` swift
public static let `default` 
```

## Methods

### `validate()`

``` swift
public func validate() throws 
```

### `isAllowed(client:)`

/ ParamSetPairs implements params.ParamSet

``` swift
public func isAllowed(client clientType: String) -> Bool 
```
