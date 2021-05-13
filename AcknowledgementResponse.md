# AcknowledgementResponse

``` swift
public enum AcknowledgementResponse: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Enumeration Cases

### `result`

``` swift
case result(Data)
```

### `error`

``` swift
case error(String)
```

## Properties

### `data`

``` swift
public var data: Data 
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
