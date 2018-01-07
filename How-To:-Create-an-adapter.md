# Creating an adapter

An adapter is some external application from where you want to tipp. It's remarkably easy to integrate your app.

## Setup

Create a class `YourAdapter` that should look like this:

```js
class YourAdapter extends EventEmitter {

  constructor (config) {
    super(config)
    
    // this is how your adapter is referenced throughout the app
    // if users wanna deposit they must do so with a memo id of adapter/somethinguniqueforexampletheusername
    this.name = 'adapter'
    
    // Do something to get incoming tipps (listen to api events, set up an http server, whatever ...
    myApi.on('somethingThatTriggersTip', (something) => {
        if (somethingContainsTip(something) {
            this.receivePotentialTip({
                adapter: ADAPTER,
                sourceId: something.uniqueUserIdEgUsername,
                amount: something.paymentAsString,
                targetId: something.uniqueUserIdEgUsername
                somethingYouWantToHaveAvailableInTheHooks: something
            })
        }
    })

    // Do something to get incoming withdrawal requests
    myApi.on('somethingThatTriggersWithdrawals', (something) => {
        this.receiveWithdrawalRequest({
             adapter: ADAPTER,
             uniqueId: something.uniqueUserIdEgUsername,
             amount: '12.12',
             address: something.aStellarPublicKey,
             hash: something.somethingUniquePerWithdrawalMayBeAUUID4
        })
    })

    // Do something to get incoming balance requests
    myApi.on('somethingThatTriggerBalanceRequest', async (something) => {
        const balance = await this.requestBalance(ADAPTER, uniqueUserIdEgUsername)
        // report balance to user ...
    })
  }

  async onTransfer (sourceAccount, targetAccount, amount) {
    // This function will be called when an account (see `src/models/account`) transfers money to someone else 
  }

  async onDeposit (sourceAccount, amount) {
    // This function will be called when an account (see `src/models/account`) deposits money
  }

  async onTipWithInsufficientBalance (potentialTip, amount) {
    // Someone wanted to tip but did not have the sufficient amount.
    // Potential tip is the object you pushed into the `receivePotentialTip` function.
  }

  async onTipTransferFailed (potentialTip, amount) {
    // This is the fallback function when an unknown error occured on a tip.
  }

  async onTipReferenceError (potentialTip, amount) {
    // Called when someone tips herself.
  }

  async onTip (potentialTip, amount) {
    // A tip has taken place.
  }

  // *** +++ Withdrawael Hook Functions +

  async onWithdrawalInvalidAddress (uniqueId, address ,amount, hash) {
    // Someone has given an invalid withdrawal address
  }

  async onWithdrawalReferenceError (uniqueId, extractAddress, amount, hash) {
    // Someone wanted to donate to the deposit address
  }

  async onWithdrawalDestinationAccountDoesNotExist (uniqueId, extractAddress, amount, hash) {
    // Foreign account didn't exist.
  }

  async onWithdrawalFailedWithInsufficientBalance (uniqueId, extractAddress, amount, hash) {
    // Someone wanted to withdraw more then she got.
  }

  async onWithdrawalSubmissionFailed (uniqueId, extractAddress, amount, hash) {
    // Withdrawal failed for unknown reason (e.g. horizon is down)
  }

  async onWithdrawal (uniqueId, extractAddress, amount, hash) {
    // A withdrawal has taken place.
  }
}
```

That's basically all that you need. You need to create a few listeners and forward it to the Adapter Interface and do something on the callback hooks.

Note: If you prefer events instead of hooks, you are free to do so. Every hook emits an event by default:

```js
this.on('withdrawalSubmissionFailed', (uniqueId, extractAddress, amount, hash) => {

})
```

Now open `app.js` and add a fresh instance of your adapter to the adapter array.

You're done.