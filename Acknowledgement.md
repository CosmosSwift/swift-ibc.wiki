# Acknowledgement

``` swift
public struct Acknowledgement: Codable
```

## Inheritance

`Codable`

## Initializers

### `init(result:)`

``` swift
init(result data: Data)
```

### `init(error:)`

``` swift
init(error: String)
```

## Properties

### `data`

``` swift
var data: Data
```

### `response`

``` swift
let response: AcknowledgementResponse
```

## Methods

### `validateBasic()`

``` swift
func validateBasic() throws
```
