## 8.1 Ruby
### 8.1.1 SOAP
```Ruby
require 'rubygems'
require 'savon'
require 'pp'
base_url = “https://api.test.bitpos.me”
payment_base_url = https://payment.test.bitpos.me
api_key = “example_api_key_5452435432543”
api_key_password = “password”
client = Savon.client(wsdl: base_url +
“/BitPOSWs/OrderService/OrderServiceEndPoint?wsdl", basic_auth:
[api_key, api_key_password]) do
ssl_verify_mode :none
end
print "Operations:"
print client.operations
response = client.call(:create_order, message: {
currency: "AUD",
amount: 100,
reference: "TICKET15924",
description: "A Concert Ticket",
successURL: "http://example.com.au/orders/success/15924",
failureURL: "http://example.com.au/orders/failure/15924" },
soap_action: "")
#Get response values, and check order status
respHash = response.to_hash
print "Order id: " + respHash[:order][:order_id] + "\n"
print "Value in bitcoin satoshis: " + respHash[:order][:satoshis]
+ "\n\n"
print "URL For Order (iframe): " + payment_base_url +
“/payment.jsp?orderId=" + respHash[:order][:order_id] + "\n\n"
#Now get the order status...
response = client.call(:get_order_status, message:
respHash[:order][:order_id], soap_action: "")
respHash2 = response.to_hash
print "Order status is currently: " +
respHash2[:order_detail][:status] + "\n"
```