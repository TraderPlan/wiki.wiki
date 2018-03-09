## Account Registration
Aliases:

^register

Description:

Register as a new user.

Usage:

Type !register
This command will register you for TraderPlan, creating your automation room.

## Credentials setup
[[Credentials|See credentials page]]

## Add credentials
^credentials

Description:

Adds or modifies exchange credentials.

Usage:

^credentials <Exchange> <APIkey> <SecretKey>
―
^credentials Bittrex 5rst076rbh8a765f1stnt780kstrs665 tr567udtxb90087267bg789lm9077cysrrz43
―
Example shows registration of credentials using API and Secret keys on Bittrex exchange.
―
DO NOT ENABLE WITHDRAW FOR ANY API KEYS

## Delete credentials
Aliases:

^deletecredentials

Description:

Deletes your exchange credentials.

Usage:

Type ^deletecredentials <Exchange>
^deletecredentials Bittrex
―
Example above deletes credentials on Bittrex exchange.

## Create Invoice
Aliases:

^invoice, ^inv, ^invoicing

Description:

View and update an existing invoice; Activate menu to generate a new invoice.

Usage:

Type ^invoice [new] into the message field.
―
Type ^inv <enter> into the message field; Any existing invoice will be displayed and updated.
―
Type ^invoicing new <enter> into the message field to create a new invoice.
Type the desired package: [1,2,3] <enter>
Type the desired payment method:[btc/ltc/eth] <enter>
Your newly generated invoice will be displayed, along with payment instructions
―
These examples show how to view an existing invoice, and how to generate a new one on TraderPlan.

## Check subscription
^subscribe, ^sub, ^subscription

Description:

Manages your TraderPlan subscription.

Usage:

Type ^subscribe in the message field.
―
This command displays your current TraderPlan subscription status.

## Resume TraderPlan
Aliases:

^resume, ^start

Description:

This command allows the user to start TraderPlan or resume from TraderPlan from a paused state.

Usage:

^start
^resume
―
This example will start or resume TraderPlan from a paused state.

## Switch Exchange
^exchange, ^exchanges, ^ex

Description:

Shows or sets the default exchange.

Usage:

Type ^exchange <ExchangeName> into the messagefield.
―
^exchange Bittrex
―
^ex HitBTC
―
^exchanges Kraken
―
These examples will set TraderPlan's default exchange.

## Set report
^setreport

Description:

Set the TraderPlan report channel. Leave blank to use the current room we are in.

Usage:

^setreport
―
^setreport [ChannelName]
―
This command directs TraderPlan report output to your current channel, or a channel that you specify.