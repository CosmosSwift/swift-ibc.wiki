# ConsensusState

``` swift
public class ConsensusState: SwiftProtobuf.Message 
```

## Inheritance

`SwiftProtobuf.Message`

## Initializers

### `init()`

``` swift
public required init() 
```

## Properties

### `protoMessageName`

``` swift
public static var protoMessageName: String = ""
```

### `unknownFields`

``` swift
public var unknownFields: UnknownStorage 
```

### `clientType`

``` swift
public let clientType: String = ""
```

## Methods

### `decodeMessage(decoder:)`

``` swift
public func decodeMessage<D>(decoder: inout D) throws where D : Decoder 
```

### `traverse(visitor:)`

``` swift
public func traverse<V>(visitor: inout V) throws where V : Visitor 
```

### `isEqualTo(message:)`

``` swift
public func isEqualTo(message: SwiftProtobuf.Message) -> Bool 
```

### `validateBasic()`

``` swift
public func validateBasic() throws 
```
