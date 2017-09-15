Proof by construction.

Generate CHT:
1. Clone https://github.com/ethereum/go-ethereum
2. Change `log.Trace` to `log.Error` in https://github.com/ethereum/go-ethereum/blob/bf1e2631281e1e439533f2abcf1e99a7b2f9552a/les/server.go#L403
3. Run `make`
4. Run full node: `build/bin/geth --testnet --syncmode "full" --lightserv 90 --cache 512 console`
5. Wait until it synchronises and find error messages like "Generated CHT" with the needed values

Update CHT:
1. Update https://github.com/status-im/status-go/blob/9463d3843aa237d5ddc79f3cc2187a422d4065b3/static/config/cht.json with the new values
2. Run `make generate` to include the new static file to `bindata.go`
3. Update `geth/params/config_test.go` and `geth/params/testdata/config.*.json` with the new values
4. Run `make`
5. Run `build/bin/statusd --networkid 3 les` on all available networks and ensure block synchronisation starts from block number `number * 4096`
6. Commit and file a PR

If anyone knows a better way, we'd be extremely grateful if you shared it.