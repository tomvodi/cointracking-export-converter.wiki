# Set the correct timezone of your CoinTracking export files

Transactions are made at one specific point in time. At this point in time, your local daytime depends on where you live. So when exporting transactions from CoinTracking and importing it into Blockpit, the timestamp of the transactions must match, so you don't end up having a time offset in the blockpit transactions.
Unfortunately, CoinTracking exports the timestamps in your local settings and therefore you have to change the timezone setting according to the setting in Cointracking.

On the first start, a message will be shown that directs you to the Settings page.

![first-timezone-note](https://github.com/tomvodi/cointracking-export-converter/assets/883361/5e37696d-3a71-4a02-a9f5-80c24312f2fb)


On the settings page you can set the same timezone as in CoinTracking.

![309289797-9f7e610e-1749-461f-83e5-4728220101c1](https://github.com/tomvodi/cointracking-export-converter/assets/883361/dd616246-33c9-4f48-95d5-63c3595cc559)

You can find the CoinTracking setting under **Account Settings** > **Your time zone**.

# Set Swap-Transaction handling
CoinTracking does have a transaction type called **Swap non taxable** this type is used for tokens that are verry similar. An example would be a swap from BTC to wBTC or from wBTC to AAVEETHWBTC when you provide collateral to aave. 
Blockpit on the other hand doesn't have that kind of transaction type. So you can choose what to do with transactions from CoinTracking that have the  **Swap non taxable** type.

![swap-handling-settings](https://github.com/tomvodi/cointracking-export-converter/assets/883361/44303c78-f1c3-41e6-ae21-bb7ead849e33)


1. Handle it also as non taxable
In this case, the cointracking-exporter-tool will create blockpit "Expense non-taxable" and an "Income non-taxable" transaction for every **swap** transaction from CoinTracking

2. Handle it as taxable transaction
In this case, the cointracking-exporter-tool simply assigns the transaction the **Trade** type which makes it an taxable event.

# Set mapping for transaction types if necessary

CoinTracking has many transaction types that have no counterpart on the blockpit side. On the settings page, there is a table with mappings from CoinTracking types to Blockpit types. It is recommended to that you at least take a look on the mappings if they suit your needs. If not, you can change them as you like.

# Set CoinTracking to a supporte language

CoinTracking exports the transactions in your language. Currently, the cointracking-export-converter tool only supports **english** and **german** as an export language.