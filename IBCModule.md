# IBCModule

``` swift
public protocol IBCModule 
```

## Requirements

### onChannelOpenInit(request:​ordering:​connectionHops:​portId:​channelId:​channelCapability:​counterparty:​version:​)

``` swift
func onChannelOpenInit(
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

### onChannelOpenTry(request:​ordering:​connectionHops:​portId:​channelId:​channelCapability:​counterparty:​version:​counterpartyVersion:​)

``` swift
func onChannelOpenTry(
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

### onChannelOpenAcknowledgement(request:​portId:​channelId:​counterpartyVersion:​)

``` swift
func onChannelOpenAcknowledgement(
		request: Request,
		portId: String,
		channelId: String,
		counterpartyVersion: String
	) throws
```

### onChannelOpenConfirm(request:​portId:​channelId:​)

``` swift
func onChannelOpenConfirm(
		request: Request,
		portId: String,
		channelId: String
	) throws
```

### onChannelCloseInit(request:​portId:​channelId:​)

``` swift
func onChannelCloseInit(
		request: Request,
		portId: String,
		channelId: String
	) throws
```

### onChannelCloseConfirm(request:​portId:​channelId:​)

``` swift
func onChannelCloseConfirm(
		request: Request,
		portId: String,
		channelId: String
	) throws
```

### onReceivePacket(request:​packet:​)

``` swift
func onReceivePacket(
		request: Request,
		packet: Packet
	) throws -> (Result, Data)
```

### onAcknowledgementPacket(request:​packet:​acknowledgement:​)

``` swift
func onAcknowledgementPacket(
		request: Request,
		packet: Packet,
		acknowledgement: Data
	) throws -> Result
```

### onTimeoutPacket(request:​packet:​)

``` swift
func onTimeoutPacket(
		request: Request,
		packet: Packet
	) throws -> Result
```
