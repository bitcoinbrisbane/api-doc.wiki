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

### 8.1.2 REST
```Ruby
require 'rest_client'
require 'json'
base_url = “https://rest.test.bitpos.me”
payment_base_url = https://payment.test.bitpos.me
api_key = “example_api_key_5452435432543”
api_key_password = “password”
jdata = JSON.generate(
{
"currency" => "AUD",
"amount" => 250,
"reference" => "TEST2",
"description" => "Desc",
"successURL" => "http://www.example.com/success",
"failureURL" => "http://www.example.com/failure",
})
resource = RestClient::Resource.new( base_url + '
/services/webpay/order/create', api_key, api_key_password )
response = resource.post jdata, {:content_type => :json}
respHash = JSON.parse(response.to_str)
print "Created order with amount (satoshis): " +
respHash["satoshis"].to_s + "\n\n"
orderId = respHash["encodedOrderId"]
print "Web order URL is: “ + payment_base_url +
“/payment.jsp?orderId=" + orderId + "\n\n"
#Getting status..
resource = RestClient::Resource.new( base_url + '
/services/webpay/order/status/' + orderId, api_key,
api_key_password )
response = resource.get( {:content_type => :json} )
respHash2 = JSON.parse(response.to_str)
print "Status is: " + respHash2["status"] + "\n"
```

## 8.2 Perl
### 8.2.1 REST
```Perl
use LWP::Simple;
use JSON qw( decode_json ); # From CPAN
my $api_key = “example_api_key_5452435432543”;
my $api_key_password = “password”;
my $base_url = https://rest.test.bitpos.me;
my $url = $base_url . ‘/services/webpay/order/create';
#Note - turn on SSL check for production
my $browser = LWP::UserAgent->new(
ssl_opts => { verify_hostname => 0 },
);
my $req = HTTP::Request->new('POST', $url);
$req->header( 'Content-Type' => 'application/json' );
$req->authorization_basic($api_key, $api_key_password );
#Create order
my $json = ' {
"currency" : "AUD",
"amount" : 250,
"reference" : "TEST2",
"description" : "Desc",
"successURL" : "http://www.example.com/success",
"failureURL" : "http://www.example.com/failure"
}';
$req->content($json);
my $response = $browser->request($req);
print $response->as_string;
die 'Error getting $url' unless $response->is_success;
print 'Content type is ', $response->content_type;
print 'Content is:';
print $response->content;
print "\n\n";
my $decoded = decode_json($response->content);
print "Order URL:
http://payment.test.bitpos.me/payment.jsp?orderId=$decoded-
>{'encodedOrderId'}&frame=1\n\n";
################################
#Get order status
my $statusURL =
"https://rest.test.bitpos.me/services/webpay/order/status/$decoded
->{'encodedOrderId'}";
print "URL for order status: $statusURL\n\n";
my $statusRequest = HTTP::Request->new('GET', $statusURL);
$statusRequest->header( 'Content-Type' => 'application/json' );
$statusRequest->authorization_basic( $api_key, $api_key_password
);
my $statusResponse = $browser->request($statusRequest);
print 'Content type is ', $statusResponse->content_type;
print 'Content is:';
print $statusResponse->content;
print "\n\n";
$decoded = decode_json($statusResponse->content);
print "Current order status is: $decoded->{'status'}\n\n";
```

## 8.4 c#
## 8.4.1 REST
```csharp
            var httpWebRequest = (HttpWebRequest)WebRequest.Create("https://rest.bitpos.me/services/webpay/order/create");
            httpWebRequest.ContentType = "text/json";
            httpWebRequest.Method = "POST";
            httpWebRequest.Credentials = new NetworkCredential("apikey", "password");

            Order o = new Order() { amount = 200, currency = "AUD", reference = "TEST" };

            using (var streamWriter = new StreamWriter(httpWebRequest.GetRequestStream()))
            {
                //string json = "{\"user\":\"test\"," +
                //              "\"password\":\"bla\"}";

                string json = JsonConvert.SerializeObject(o);
                Console.WriteLine(json);

                streamWriter.Write(json);
                streamWriter.Flush();
                streamWriter.Close();
            }

            var httpResponse = (HttpWebResponse)httpWebRequest.GetResponse();
            using (var streamReader = new StreamReader(httpResponse.GetResponseStream()))
            {
                var result = streamReader.ReadToEnd();
            }