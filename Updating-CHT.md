Proof by construction.

## Generate CHT:
1. Clone https://github.com/ethereum/go-ethereum
2. Change `log.Trace` to `log.Error` in https://github.com/ethereum/go-ethereum/blob/bf1e2631281e1e439533f2abcf1e99a7b2f9552a/les/server.go#L403
3. Run `make`
4. Run full node: `build/bin/geth --testnet --syncmode "full" --lightserv 90 --cache 512 console`
5. Wait until it synchronises and find error messages like "Generated CHT" with the needed values

## Update CHT:
1. Update https://github.com/status-im/status-go/blob/9463d3843aa237d5ddc79f3cc2187a422d4065b3/static/config/cht.json with the new values
2. Run `make generate` to include the new static file to `bindata.go`
3. Update `geth/params/config_test.go` and `geth/params/testdata/config.*.json` with the new values
4. Run `make`
5. Run `build/bin/statusd --networkid 3 les` on all available networks and ensure block synchronisation starts from block number `number * 4096`
6. Commit and file a PR

If anyone knows a better way, we'd be extremely grateful if you shared it.

## How to avoid running full sync on you localhost?

1. Go to machine called `miner1`,
2. Run `service stop geth` to stop currently running geth,
3. Run a container: 

```
docker run -d --name full-geth -i -p 30303:30303 -v /mnt/ethereum/custom-full:/root/.ethereum ethereum/client-go:v1.7.2 --testnet --syncmode "full" --cache 512 --verbosity 5 --lightserv 90
```

`/mnt/ethereum/custom-full` directory has previously downloaded chain-data files,

4. Grep for CHT logs: `docker logs --since=30s -f full-geth 2>&1 | grep -e "INFO\|CHT"`,
5. When you get the newest CHT number, stop `full-geth` container and remove it,
6. Bring back the stopped geth service: `service start geth`.