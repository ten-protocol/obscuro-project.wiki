Key 0:   0x9A3694203997a240B4ba201C5B564782c7b29a60
Key 1:   0xeC8ACa65D892890546952FA0dE42fCD571281Bd8

genesis.json file

`
{
  "config": {
    "chainId": 15,
    "homesteadBlock": 0,
    "eip150Block": 0,
    "eip155Block": 0,
    "eip158Block": 0,
    "byzantiumBlock": 0,
    "constantinopleBlock": 0,
    "petersburgBlock": 0,
    "clique": {
      "period": 5,
      "epoch": 30000
    }
  },
  "difficulty": "1",
  "gasLimit": "8000000",
  "extradata": "0x00000000000000000000000000000000000000000000000000000000000000009A3694203997a240B4ba201C5B564782c7b29a60eC8ACa65D892890546952FA0dE42fCD571281Bd80000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  "alloc": {
    "9A3694203997a240B4ba201C5B564782c7b29a60": { "balance": "300000" },
    "eC8ACa65D892890546952FA0dE42fCD571281Bd8": { "balance": "400000" }
  }
}
`

geth --nodiscover --port 30303 --datadir data-0 --rpc --rpcaddr 0.0.0.0 --rpcport 8001 --rpccorsdomain "*" --rpcapi "personal,db,eth,net,web3,txpool,miner" --networkid 0 --allow-insecure-unlock --unlock 0 --password <(echo -n "password") --verbosity 5 --mine --miner.threads 1 --miner.etherbase 9A3694203997a240B4ba201C5B564782c7b29a60 --syncmode full console

geth --nodiscover --port 30304 --datadir data-1 --rpc --rpcaddr 0.0.0.0 --rpcport 8002 --rpccorsdomain "*" --rpcapi "personal,db,eth,net,web3,txpool,miner" --networkid 0 --allow-insecure-unlock --unlock 1 --password <(echo -n "password") --verbosity 5 --mine --miner.threads 1 --miner.etherbase eC8ACa65D892890546952FA0dE42fCD571281Bd8 --syncmode full console