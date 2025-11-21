## Usage

### Build

```shell
$ forge build
```

### Test

```shell
$ forge test
```

### Format

```shell
$ forge fmt
```

### Anvil

```shell
$ anvil
```

### Deploy

```shell
$ source .env
$ forge script script/Counter.s.sol:CounterScript --rpc-url local --private-key $OWNER_PRIVATE_KEY --broadcast
```

### Cast

```shell
// simulation
$ cast call 0xCf7Ed3AccA5a467e9e704C703E8D87F634fB0Fc9 "setNumber(uint256)" 42 --rpc-url local
$ cast send 0xCf7Ed3AccA5a467e9e704C703E8D87F634fB0Fc9 "setNumber(uint256)" 42 --rpc-url local --private-key $OWNER_PRIVATE_KEY
$ cast call 0xCf7Ed3AccA5a467e9e704C703E8D87F634fB0Fc9 "number()(uint256)" --rpc-url local
```
