The BitPOS API allows you to integrate your service with the BitPOS platform to get the current Bitcoin exchange rate and to raise and manage orders.

Upon creation of the order, BitPOS will return either a URL for and iFrame, or a URL to redirect to. This iframe / redirection is to enable the order to be presented to the customer, who will then proceed to pay with their bitcoins.

Upon successful payment BitPOS will redirect you to the "success" callback URL provided in the order creation. 

Likewise, if the order payment is unsuccessful, BitPOS will redirect you to the URL provided for a failed payment. 

BitPOS provides a full test environment for you to test with. The test environment is configured to use the Bitcoin Testnet environment, which is a staging area provided by the Bitcoin network for testing purposes. To move from the test platform to production, remove the word "**test**" from all example URLs.
