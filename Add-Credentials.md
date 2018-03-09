# Register 
type: `!register`

TraderPlan will create your private automation room for you.

# Enter Credentials for exchange 
Once inside your private automation room, it will prompt you to enter your exchange credentials with the !credentials command.

!credentials exchangeName apiKey apiSecret

Example `!credentials bittrex ef7a2e0fedcc4581a85359d000692904 d12b9c4a0d994ce7aa776fd178988939`


You can now start setting up your strategy's

don't forget to type !start or !resume to once you are done setting everything up, to start your automation.

# How to Get Exchange API Keys 

## Bittrex 
To set up your API Key on <em>Bittrex</em> log into your Bittrex account at https://bittrex.com/account/login. When you are logged in and on the main page click on the <em>Settings</em> tab on the top right. Then click on the <em>API Keys</em> tab on the left side of the page. Now you are going to want to <em>Add</em> a new key by clicking on the blue <em>”+ Add New Key”</em> button. Turn on <em>Read Info</em>, <em>Trade Limit</em>, and Trade Market options. Do Not turn on the Withdraw option. To add the new key you will have to enter the six digit code provided to you by your authenticator app and then click on the blue <em>”Update Keys”</em> box. Take a picture and copy the Key and Secret hex addresses down on paper for safe keeping. You will use these to set up your TraderPlan automation.

## Kraken 
To set up your API Key on <em>Kraken</em> log onto your Kraken account at https://www.kraken.com/en-us/login. Once you have logged in you will need to click on the drop-down menu near your account name in the upper- right corner and select <em>Settings</em> in the drop down menu. When the Settings page comes up you will see a menu banner along the top of the page. Click on the <em>”API”</em> option. On the next page you will click the blue <em>”Generate New Key”</em> button. A number of checkboxes will appear that affect the API rights of the key you will create. In order to utilize all of the features of TraderPlan allow <em>Query Funds</em> under the Funds section, <em>Query Open Orders and Trades</em>, <em>Query Closed Orders and Trades</em>, <em>Modify Orders</em>,<em>Cancel/Close Orders</em> under the Orders & Trades section,  and <em>Query Ledger Entries</em> under the Ledger section. Once these options are enabled you can generate the new key. Again be sure to copy your API Key and Private Key down in order to enter it into the TraderPlan setup.

## HitBTC 
To set up your API Key on <em>Hitbtc</em> go to https://hitbtc.com/ and log into your account. Click on the <em>Cog Wheel</em> on the upper right of the main exchange screen. Click on the <em>API Keys</em> tab and then click on the blue <em>”New API Key”</em> box. You will now be able to see your API Key and Secret Key. Copy both of these numbers down so that you can enter it into the TraderPlan setup. Make sure the API is turned On and under <em>Access Rights</em> make sure <em>Order book, History, Trading balance</em>, <em>Place/cancel orders</em>, and <em>Payment information</em> is checked. In order for <em>Place/cancel orders</em> to be checked you will have to verify it via an email link. Once verified the message <em>Permissions for api key was successfully updated</em> will appear at the top of the screen.

## BTCMarkets
To set up your API Key on <em>BTCMarkets</em> go to https://www.btcmarkets.net/login and log into your account.  Click on the API Key link on the top right of the screen. On the next page click on the green <em>”Generate API Key”</em> button. This will show you your <em>Public API Key</em> and then click on the green <em>Display</em> link below your Public API Key to show your <em>Private (secret) API Key</em>.  Make a copy of your Public API Key and Private (secret) key so that you can enter it into the TraderPlan setup.

## Binance 
To set up your API Key on <em>Binance</em> go to https://www.binance.com/ and log into your account. After logging in it will take you directly to the <em>Settings</em> and <em>Securities</em> page.  This page can also be accessed by clicking on the <em>Account</em> icon on top right of the page. When the account page has loaded click on the yellow <em>“API Settings”</em> box. On the next page create a API Key label or name. I chose TraderPlan but you can label it whatever you like. Click on the yellow <em>”Create New Key”</em> button. Type in your 2FA Authenticator Code and hit the yellow <em>”Submit”</em> button. This will create a new page that will display your QR Code, Key, and Secret. Leave the boxes checked that are marked by default. DO NOT check the Withdraw box. Copy your Key and Secret down so that you can set up your TraderPlan credentials. Click on the yellow <em>”Save”</em> box and enter your 2FA Authenticator code to enable the API Key.