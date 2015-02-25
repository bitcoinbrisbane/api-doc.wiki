A BitPOS _Order_ represents a purchase that your customer wants to make, stored in the BitPOS platform for payment.

## 6.1 Creating an Order

#### 6.1.1 Order confirmation

### 6.2 Parameters
| Parameter     | Definition          |
| ------------- |:-------------:|
| currency     | Lorem ipsum dolor sit amet |
| amount      | Lorem ipsum dolor sit amet     |
| reference | Lorem ipsum dolor sit amet      |
| description| Lorem ipsum dolor sit amet     |
| successURL | Lorem ipsum dolor sit amet     |
| failureURL | Lorem ipsum dolor sit amet     |

## 6.3 Example Order (JSON)
The below is the JSON structure to create an order in Australian dollars for $2.50
```
{
"currency" => "AUD",
"amount" => 250,
"reference" => "123456-ab",
"description" => "Widgets - Large",
"successURL" => "http://www.example.com/success",
"failureURL" => "http://www.example.com/failure",
}
```