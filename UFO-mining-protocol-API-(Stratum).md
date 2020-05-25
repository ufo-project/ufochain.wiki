# UFO mining protocol API (Stratum)

The protocol is based on JSON RPC and uses Long Polling to have a conversation between Miner and Node. It describes only mining behavior without payouts at the moment.

## Miner to Node

### Login

Miner subscribes to the node to receive jobs.

`api_key` - miner registration key.
```
{
    "method" : "login", 
    "api_key": "skjdb7343636gucgjdjgd",
    "id":"login",
    "jsonrpc":"2.0" 
}
```

### Solution
Miner sends a solution to the node.

`nonce` - matched nonce for given solution.

`output` - Equhash solition for current difficulty.
```
{
"id":"212",
"jsonrpc":"2.0",
"method":"solution",
"nonce":"0bb11009afc29dbe"
}
```

## Node to Miner

### Job

UFO node will send new job automatically to connected miners.
`id` - is a job index

`input` - block header data hash (with current difficulty) as an input parameter for Equihash.

`nbits` - Next block nbits.

`height` - Next block height.

`prev` - Hash of prve block.

```
{
"height":2843,
"id":"2844",
"input":"671fa57f424680cbceff49ab4ffebc421ca4cd6fd44c07cd371c35592f7447a8",
"jsonrpc":"2.0",
"method":"job",
"nbits":504365055,
"prev":"abdbbe35b65d992568628ea663a92b2ed2ff0906d34149275d0bfa4ae5000000"
}
```

### Result

his is what server will return to `login` or `solution` requests, identified by id string of message has been sent from the miner to the node.

Example 1 (login failed):

```
{
    "code":-32003,
    "description":"Login failed",
    "id":"login",
    "jsonrpc":"2.0",
    "method":"result"
}
```
Example 2 (solution accepted):

```
{
    "code":1,
    "description":"accepted",
    "id":"212",
    "jsonrpc":"2.0",
    "method":"result"
}
```

