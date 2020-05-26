# UFO Node Explorer API

The Node Explorer provides information about current chain state and blocks.

## How to use
Find `explorer-node` binary in the release directory and run with the following arguments:
```
Node explorer options:
  -h [ --help ]                      list of all options
  --peer arg                         peer address
  --port arg (=10000)                port to start the local node on
  --api_port arg (=8081)             port to start the local api server on
  --key_owner arg                    owner viewer key
  --pass arg                         password for owner key
  --ip_whitelist arg                 IP whitelist
  --log_cleanup_days arg (=5)        old logfiles cleanup period(days)
```

For example:

`./explorer-node --peer=mainnet-node01.ufo.link:20015,mainnet-node02.ufo.link:20015,mainnet-node03.ufo.link:20015 --api_port=20020`

## API

### status

`GET http://x.x.x.x:port/status`

_Description: Gets current blockchain status._

_Response:_

```
{
  "chainwork":"0x1304daa4e",
  "hash":"abdbbe35b65d992568628ea663a92b2ed2ff0906d34149275d0bfa4ae5000000",
  "height":2842,
  "low_horizon":0,
  "peers_count":1,
  "timestamp":1590389629
}
```

### block

`GET http://x.x.x.x:port/block?height={height}`

or

`GET http://x.x.x.x:port/block?hash={hash}`

or

`GET http://x.x.x.x:port/block?kernel={kernel}`

_Description: Gets block info for specified height, hash or kernel._

_Response:_

```
{
  "chainwork":"0x59c8fe66",
  "difficulty":0.79567529503181,
  "found":true,
  "hash":"145d14d0eb002abb8ed2eee08de962463b8c6ce69e1ca9b4dc3041df18000000",
  "height":100,
  "inputs":[],
  "kernels":[
    {
      "excess":"0x721795b1f5be24cae4f03c82e88534be67cbebe250699221f95d8af3829cd9d8",
      "fee":0,
      "id":"6dc39a97abd256d68d4deff8c999f84d54a6bdfaaa8b77f623f63b149f7f77ec",
      "maxHeight":18446744073709551615,
      "minHeight":100
    }
  ],
  "outputs":[
    {
      "coinbase":true,
      "commitment":"0xd72155366e7b4e39b614e479a7042815b5a2777f58a19746abba6b7f7cddac9e",
      "incubation":0,
      "maturity":340
    }
  ],
  "prev":"e7723728eea8d328faa513070096ac617c9974f2286bd6462591f7de18000000",
  "subsidy":500000000,
  "timestamp":1590129894
}
```

### blocks

`GET http://x.x.x.x:port/blocks?height={start}&n={count}`

_Description: Gets blocks info for specified range, where count should be <= 1500._

_Response:_

```
[
  {
    "chainwork":"0x5a4d4ae8",
    "difficulty":0.5167845567883419,
    "found":true,
    "hash":"2f5681d6ba667950564efb148f5cf6543c52a908afc16b882ed767541a000000",
    "height":101,
    "inputs":[],
    "kernels":[
      {
        "excess":"0xc7d401d1f80d11d79b48c7e34355eb9dc0b1805bbea1ea6d77b5738efe324109",
        "fee":0,
        "id":"c522e1a76351bc4586291b3ad74c9fda27d15914d067d3ff8405511c8aee05dc",
        "maxHeight":18446744073709551615,
        "minHeight":101
      }
    ],
    "outputs":[
      {
        "coinbase":true,
        "commitment":"0xfee16769a9ee6d28c510998584039e55a9fbc3519d03550bcdefb5be37908b9c",
        "incubation":0,
        "maturity":341
      }
    ],
    "prev":"145d14d0eb002abb8ed2eee08de962463b8c6ce69e1ca9b4dc3041df18000000",
    "subsidy":500000000,
    "timestamp":1590129984},
  {
    "chainwork":"0x59c8fe66",
    "difficulty":0.79567529503181,
    "found":true,
    "hash":"145d14d0eb002abb8ed2eee08de962463b8c6ce69e1ca9b4dc3041df18000000",
    "height":100,
    "inputs":[],
    "kernels":[
      {
        "excess":"0x721795b1f5be24cae4f03c82e88534be67cbebe250699221f95d8af3829cd9d8",
        "fee":0,
        "id":"6dc39a97abd256d68d4deff8c999f84d54a6bdfaaa8b77f623f63b149f7f77ec",
        "maxHeight":18446744073709551615,
        "minHeight":100
      }
    ],
    "outputs":[
      {
        "coinbase":true,
        "commitment":"0xd72155366e7b4e39b614e479a7042815b5a2777f58a19746abba6b7f7cddac9e",
        "incubation":0,
        "maturity":340
      }
    ],
    "prev":"e7723728eea8d328faa513070096ac617c9974f2286bd6462591f7de18000000",
    "subsidy":500000000,
    "timestamp":1590129894
  }
]
```
