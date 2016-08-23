Once the extension is installed, simply use it in your code by  :

```php
...

$quoteCartManagement = new QuoteCartManagement;

$quoteCartManagement->setScenario(QuoteCartManagement::SCENARIO_CUSTOMERS_CARTS);
$quoteCartManagement->customer_id = 4;

if ($quoteCartManagement->validate() && $result = $quoteCartManagement->post()) {
    print_r($result);
}

...
```