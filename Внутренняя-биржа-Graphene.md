
## Как узнать балансы пользователя

#### JavaScript

```js
import { Apis } from 'bitsharesjs-ws' // эта библиотека входит в bitsharesjs
import { ChainStore, FetchChain } from 'bitsharesjs'

function assertEq(x, y, msg = '') {
    if (x !== y)
        throw new Error(x + '!==' + y + ' ' + msg)
}

class GphAsset {
    constructor(amount, assetData) {
        this.assetData = assetData
        this.amountFloat = amount || 0
        if (this.amountFloat) {
            this.amountFloat = this.amountFloat / Math.pow(10, this.assetData.precision)
        }
    }

    assetData() {
        return this.assetData
    }

    toFloat() {
        return this.amountFloat
    }

    toString() {
        return this.amountFloat.toFixed(this.assetData.precision) + ' ' + this.assetData.symbol
    }

    static fromString(str, assetData) {
        const [ amountStr, symbol ] = str.split(' ')
        const precision = amountStr.length - (amountStr.indexOf('.') + 1)
        assertEq(assetData.precision, precision, 'assetData неверная, не соответствует этому токену')
        assertEq(assetData.symbol, symbol, 'assetData неверная, не соответствует этому токену')

        return new GphAsset(
            parseInt(amountStr.replace('.', '')),
            assetData
        )
    }

    toObject() {
        return {
            amount: parseInt(this.amountFloat.toFixed(this.assetData.precision).replace('.', '')),
            asset_id: this.assetData.id
        }
    }
}

async function getAssetsData(syms) {
    let res = {}
    for (let i in syms) {
        res[syms[i]] = (await FetchChain('getAsset', syms[i])).toJS()
    }
    return res
}

async function main() {
    console.log('Connecting...') 
    await Apis.instance('wss://gph.lexai.host/', true).init_promise

    console.log('Initializing chainstore...')
    await ChainStore.init(false)

    console.log('Done. Processing...')

    const assets = await getAssetsData(['GPH', 'RUDEX.GOLOS'])

    // упадет, если такого аккаунта нет
    // но не упадет, если нет балансов. Будут просто 0
    const balances = await Apis.instance().db_api()
        .exec("get_account_balances", ['test1', [
            assets['GPH'].id,
            assets['RUDEX.GOLOS'].id
        ]])

    let gphBal = new GphAsset(balances[0].amount, assets['GPH'])
    console.log(gphBal.toFloat())
    console.log(gphBal.toString())

    let golosBal = new GphAsset(balances[1].amount, assets['RUDEX.GOLOS'])
    console.log(golosBal.toFloat())
    console.log(golosBal.toString())

    process.exit(0)
}

main()
```

#### Python

```python
#!/usr/bin/env python3
from bitshares import BitShares
from bitshares.account import Account

print('Connecting...')

bs = BitShares(
    'wss://gph.lexai.host/',
    nobroadcast=True,
    bundle=True,
)

print('Processing...')

account = Account('alice') # если аккаунта нет, то эта строка упадет с ошибкой
print(account.balance('GPH')) # если аккаунт есть, а баланса нет, то ничего не упадет, а будет 0
print(account.balance('RUDEX.GOLOS')) 
```

## Создание ордера

#### JavaScript

```js
...
import { ChainStore, FetchChain, PrivateKey, TransactionBuilder } from 'bitsharesjs'
...

const assets = await getAssetsData(['GPH', 'RUDEX.GOLOS'])

const fee = GphAsset.fromString('10.500 RUDEX.GOLOS', assets['RUDEX.GOLOS'])
const amountToSell = GphAsset.fromString('1.500 RUDEX.GOLOS', assets['RUDEX.GOLOS'])
const minToReceive = GphAsset.fromString('1.00001 GPH', assets['GPH'])

const seller = (await FetchChain('getAccount', 'test1')).toJS()

let expiration = new Date()
expiration.setHours(expiration.getHours() + 1)
expiration = expiration.toISOString().substr(0, 19) // получается формат вида 2022-01-18T11:33:00

let tr = new TransactionBuilder()
tr.add_type_operation('limit_order_create', {
    fee: fee.toObject(),
    seller: seller.id,
    amount_to_sell: amountToSell.toObject(),
    min_to_receive: minToReceive.toObject(),
    expiration,
    fill_or_kill: false,
})

await tr.set_required_fees()

const pKey = PrivateKey.fromWif('5K...')

tr.add_signer(pKey, pKey.toPublicKey().toPublicKeyString())

tr.broadcast()
```

**В этом примере:**

- 1.500 RUDEX.GOLOS продаем. Они спишутся с баланса в момент создания ордера
- 1.00001 GPH покупаем за 1.500 RUDEX.GOLOS
- fill_or_kill: false означает, что не следует использовать Immediate-Or-Cancel, то есть если нет подходящего ордера для сделки, то ордер будет висеть до момента expiration. Если заменить false на true, то при создании ордера сработает IOC и если нет подходящего ордера, то созданный ордер сразу самоуничтожится.
- expiration - сколько времени висеть ордеру (в данном случае 1 час)

#### Python
```python
#!/usr/bin/env python3
...
from bitshares.market import Market
...
# при первом запуске нужно создать кошелек с ключами
# bs.wallet.create('mypassword') # замените на рандомную строку
# bs.wallet.addPrivateKey('5K...')

market = Market('RUDEX.GOLOS:GPH')
market.bitshares.wallet.unlock('mypassword')
print(market.sell(1.500, 1.00001, account='test1'))
```

**В этом примере:**

- 1.500 RUDEX.GOLOS продаем
- 1.00001 GPH покупаем за 1.500 RUDEX.GOLOS
- fill_or_kill будет false. Это означает, что не следует использовать Immediate-Or-Cancel, то есть если нет подходящего ордера для сделки, то ордер будет висеть до момента expiration. Если сделать так: `market.sell(1.500, 1.00001, killfill=False, account='test1')`, то при создании ордера сработает IOC и если нет подходящего ордера, то созданный ордер сразу самоуничтожится.
- expiration (сколько времени висеть ордеру) будет 7 дней. Если это не подходит, то можно задать параметр `expiration`.

## Отмена ордера

Аккаунт может отменить созданный им ордер, если по нему еще не прошли сделки.

#### JavaScript

```js
const fee = GphAsset.fromString('10.500 RUDEX.GOLOS', assets['RUDEX.GOLOS'])

const seller = (await FetchChain('getAccount', 'test1')).toJS()

let tr = new TransactionBuilder()
tr.add_type_operation('limit_order_cancel', {
    fee: fee.toObject(),
    order: '1466539',
    fee_paying_account: seller.id,
})

await tr.set_required_fees()

const pKey = PrivateKey.fromWif('5K...')

tr.add_signer(pKey, pKey.toPublicKey().toPublicKeyString())

tr.broadcast()
```

#### Python

```python
#!/usr/bin/env python3
...
from bitshares.account import Account
from bitshares.market import Market
...

account = Account('test1')

market = Market('RUDEX.GOLOS:GPH')
market.bitshares.wallet.unlock('mypassword')
print(market.cancel(account.openorders[0]['id'], account='test1'))
```