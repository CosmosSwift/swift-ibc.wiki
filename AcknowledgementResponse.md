# AcknowledgementResponse

``` swift
public enum AcknowledgementResponse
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
case result(: Data)
```

### `error`

``` swift
case error(: String)
```

## Properties

### `data`

``` swift
var data: Data
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
