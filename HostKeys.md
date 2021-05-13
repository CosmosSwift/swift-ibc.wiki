# HostKeys

``` swift
public enum HostKeys 
```

## Properties

### `moduleName`

``` swift
public static let moduleName = "ibc"
```

## Methods

### `channelCapabilityPath(portId:channelId:)`

/ FullClientPath returns the full path of a specific client path in the format:​
/ "clients/{clientID}/{path}" as a string.
/ FullClientKey returns the full path of specific client path in the format:​
/ "clients/{clientID}/{path}" as a byte array.
/ ICS02
/ The following paths are the keys to the store as defined in https:​//github.com/cosmos/ics/tree/master/spec/ics-002-client-semantics\#path-space
/ FullClientStatePath takes a client identifier and returns a Path under which to store a
/ particular client state
/ FullClientStateKey takes a client identifier and returns a Key under which to store a
/ particular client state.
/ ClientStateKey returns a store key under which a particular client state is stored
/ in a client prefixed store
/ FullConsensusStatePath takes a client identifier and returns a Path under which to
/ store the consensus state of a client.
/ FullConsensusStateKey returns the store key for the consensus state of a particular
/ client.
/ ConsensusStatePath returns the suffix store key for the consensus state at a
/ particular height stored in a client prefixed store.
/ ConsensusStateKey returns the store key for a the consensus state of a particular
/ client stored in a client prefixed store.
/ ICS03
/ The following paths are the keys to the store as defined in https:​//github.com/cosmos/ics/tree/master/spec/ics-003-connection-semantics\#store-paths
/ ClientConnectionsPath defines a reverse mapping from clients to a set of connections
/ ClientConnectionsKey returns the store key for the connections of a given client
/ ConnectionPath defines the path under which connection paths are stored
/ ConnectionKey returns the store key for a particular connection
/ ChannelKey returns the store key for a particular channel

``` swift
public static func channelCapabilityPath(portId: String, channelId: String) -> String 
```

### `portPath(portId:)`

``` swift
public static func portPath(portId: String) -> String 
```

### `parse(identifier:prefix:)`

``` swift
public static func parse(identifier: String, prefix: String) throws -> UInt64 
```
