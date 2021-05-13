# TransferAppModule

``` swift
public final class TransferAppModule: TransferAppModuleBasic, AppModule, IBCModule 
```

## Inheritance

[`TransferAppModuleBasic`](./TransferAppModuleBasic), `AppModule`, [`IBCModule`](./IBCModule)

## Initializers

### `init(keeper:)`

``` swift
public init(keeper: TransferKeeper) 
```

## Properties

### `route`

``` swift
public var route: String 
```

### `querierRoute`

``` swift
public var querierRoute: String 
```

### `consensusVersion`

``` swift
public var consensusVersion: UInt64 
```

## Methods

### `initGenesis(request:json:)`

``` swift
public func initGenesis(request: Request, json: JSON) -> [ValidatorUpdate] 
```

### `exportGenesis(request:)`

``` swift
public func exportGenesis(request: Request) -> JSON 
```

### `beginBlock(request:beginBlockRequest:)`

``` swift
public func beginBlock(request: Request, beginBlockRequest: RequestBeginBlock) 
```

### `endBlock(request:endBlockRequest:)`

``` swift
public func endBlock(request: Request, endBlockRequest: RequestEndBlock) -> [ValidatorUpdate] 
```

### `onChannelOpenInit(request:ordering:connectionHops:portId:channelId:channelCapability:counterparty:version:)`

``` swift
public func onChannelOpenInit(
		request: Request,
		ordering: Ordering,
		connectionHops: [String],
		portId: String,
		channelId: String,
		channelCapability: Capability,
        counterparty: ChannelCounterparty,
		version: String
	) throws 
```

### `onChannelOpenTry(request:ordering:connectionHops:portId:channelId:channelCapability:counterparty:version:counterpartyVersion:)`

``` swift
public func onChannelOpenTry(
		request: Request,
		ordering: Ordering,
		connectionHops: [String],
        portId: String,
        channelId: String,
		channelCapability: Capability,
		counterparty: ChannelCounterparty,
		version: String,
		counterpartyVersion: String
	) throws 
```

### `onChannelOpenAcknowledgement(request:portId:channelId:counterpartyVersion:)`

``` swift
public func onChannelOpenAcknowledgement(
		request: Request,
		portId: String,
		channelId: String,
		counterpartyVersion: String
	) throws 
```

### `onChannelOpenConfirm(request:portId:channelId:)`

``` swift
public func onChannelOpenConfirm(
		request: Request,
		portId: String,
		channelId: String
	) throws 
```

### `onChannelCloseInit(request:portId:channelId:)`

``` swift
public func onChannelCloseInit(
		request: Request,
		portId: String,
		channelId: String
	) throws 
```

### `onChannelCloseConfirm(request:portId:channelId:)`

``` swift
public func onChannelCloseConfirm(
		request: Request,
		portId: String,
		channelId: String
	) throws 
```

### `onReceivePacket(request:packet:)`

``` swift
public func onReceivePacket(
		request: Request,
		packet: Packet
	) throws -> (Result, Data) 
```

### `onAcknowledgementPacket(request:packet:acknowledgement:)`

``` swift
public func onAcknowledgementPacket(
		request: Request,
		packet: Packet,
		acknowledgement data: Data
	) throws -> Result 
```

### `onTimeoutPacket(request:packet:)`

``` swift
public func onTimeoutPacket(
		request: Request,
		packet: Packet
	) throws -> Result 
```
