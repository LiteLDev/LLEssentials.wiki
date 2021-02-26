## LLMoney
### Description
File Name: `LLMoney.dll`  
Language Pack: `landpack/money.json`  
Config File: `config/money.json`  
Database(sqlite): `data/money.db` 

### Functions
economy plugin with turnover function, storage by sqlite, support multipe server sync

### Commands
`/money query/hist [player]`  
`query` query own balance or others  
`hist` query own turnover or others  
such as:`/money query`  
`/money hist steve`

`pay/set/add/reduce`
`/money pay <player> <count>` pay for a player  
`/money set <player> <count>` set up player's balance(only OP)  
`/money add <player> <count>` add player's balance(only OP)  
`/money reduce <player> <count>` reduce player's balance(only op)  

<u>playername case insensitive</u>  

`/money_op purge [seconds]` clear turnover a few seconds ago, if not specified all turnover will be cleared  
`/money_op pay/set/add/reduce`

<u>`/money_op reduce` can be used in commands block</u>

### Config File
```
{
"def_money":0, //balance by default
"pay_tax":0.0 //pay tax, tax=count*pay_tax
}
```