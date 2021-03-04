# Auctions UI Developer Guide

Github Repo: [https://github.com/makerdao/auctions-ui](https://github.com/makerdao/auctions-ui)

The production domain is: [https://auctions.makerdao.com](https://auctions.makerdao.com) 

It is deployed with Vercel from: [https://vercel.com/mkr-js-prod/auction-helper](https://vercel.com/mkr-js-prod/auction-helper)

Automatic deployment is configured with Vercel. There is only one environment: prod. To deploy prod, push to the master branch. Feature branches will also be deployed, see the Vercel page for the branch URL.

## Flap Auctions (Surplus Auctions)

The Surplus Auctions can be accessed at: [https://auctions.makerdao.com/flap](https://auctions.makerdao.com/flap)

**Fetching Auctions**

The auctions are retrieved from the Flap Auctions API. For more details on the flap API, see [here](https://github.com/grandizzy/flap-auctions-api).  Auction events are fetched from the `/events` endpoint in the plugin, defaulting to fetching activity from the last 15 days. Methods are available from the plugin to fetch all flap auctions, fetch by ID or by an array of IDs.

In the store, the auction events are first transformed (grouped by auction ID), then added to the store. On the flap page, the auctions are read from the store and displayed, with the newest on top by default, but they can be sorted and filtered by a number of selectors. The auction events are displayed within the auction block, with the latest event on top.

**Contract Approvals**

In order to bid on auctions, users must enable 3 permissions. The first is to approve the flapper contract to transfer MKR from the user's wallet to itself. The next is to approve the join dai adapter contract to transfer dai from the vat. The last is to approve the join dai adapter to transfer DAI to the user's wallet in the event they win the auction.

**Ongoing Auctions**

For ongoing auctions, there are two options, "instant bid", and "custom bid." Instant bid automatically adds the `beg`, or minimum bid increase, to the current bid for convenience. The custom bid option allows the user to enter a bid manually, however this value must be larger than the current bid by the `beg` amount. If a user attempts to enter a value with a price deviation of more than 10% of the current bid, the bid price is displayed in red as a warning to the user.

Each auction event inside an auction block has several informative values displayed. The "Bid Amount" shows the number of MKR offered for the lot. The "Lot Size" is a fixed amount of Dai that is being auctioned off. The "MKR Price" is the value in Dai of the MKR that is being bid. To put it simply, it is `price = lot / bid`. As bids grow higher, the MKR Price for this auction will become lower. 

**Completed Auctions**

For completed auctions with a winner, the option to `deal`, or settle the auction is available. Anybody can call this function, and the Dai lot will be transferred to the winner. If there was no winner, the auction is eligible to be restarted, but this functionality is not available in the UI. See the [flapper](https://docs.makerdao.com/smart-contract-modules/system-stabilizer-module/flap-detailed-documentation) documentation for more.

## Flip Auctions (Collateral Auctions)

**Custom Bid Page**

Custom bid page: [https://auctions.makerdao.com/flip/custom](https://auctions.makerdao.com/flip/custom?show-flip-ui=true)

NOTE: To navigate to the custom bid form page, you must enable the feature with a query param, `?show-flip-ui=true`.  The full URL  is: [https://auctions.makerdao.com/flip/custom?show-flip-ui=true](https://auctions.makerdao.com/flip/custom?show-flip-ui=true)

Flip auctions have two phases, `tend`,  bidding with higher amounts of Dai, and `dent` bidding with lower amounts of collateral. The custom auctions form is designed to place bids during the `tend` phase of a flip auction only, and is intended for helping to prevent "0 bid" auctions from winning in the case of an emergency.

**Steps to bid on flip auctions with the custom bid form in the Auctions UI**

1. First you must enable permissions for Dai, and give the adapter `hope` (permission on the `vat`), by clicking "unlock Dai in your Wallet" and "unlock Dai in the adapter". 
2. Next you must deposit Dai in the adapter to use for bidding. Click "Deposit Dai to the adapter", enter the amount of Dai you wish to deposit and click "Deposit."
3. You must enable `hope` (allowance in the vat) for each collateral type you wish to bid on. Click the dropdown and select the collateral you want, and then click the unlock button.
4. Now you are ready to place bids on an auction. You must know the the auction ID, the lot size, and the correct bid amount.  

For more information on these values, see the detailed documentation for Flipper auctions [here](https://www.notion.so/makerdao/Flipper-Collateral-Auction-Detailed-Documentation-b2105605d27d4bf19aea88bcbf813845#b0c65b400cdd4df0866cc2db28d09393)

See below for some commands you can copy and paste into the console to get these values.
5. Use the dropdown to select the desired collateral type, make sure the collateral is unlocked, enter the correct values in the form and click "Submit".

NOTE: If you're using MetaMask, you may see an alert warning you that the transaction will fail. This can mean one of your parameters are incorrect, or the correct permissions weren't set. Doublecheck your values &  permissions before sending.

**Convenience functions:**

These can be copy and pasted into the browser dev console.

NOTE: a `wad` value must be shifted to the left 18 decimal places. A `rad` value must be shifted to the left 45 decimal places.

Get the lot size (in Wad):

`(await maker.service('validator')._flipEthAdapter().bids(38)).lot.toString();`

Get the tab (amount of Dai needed. In Rad)

`(await maker.service('validator')._flipEthAdapter().bids(38)).tab.toString();`