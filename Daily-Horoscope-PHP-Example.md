To fetch Daily Horoscope Prediction 

### PHP

Download [`client.php`](https://raw.githubusercontent.com/prokerala/astrology-api-client-example/refs/heads/master/php/client.php) from PHP Client directory.

```php
<?php

include __DIR__ . '/client.php';

$client = new Prokerala\Api\Sample\ApiClient('YOUR_CLIENT_ID', 'YOUR_CLIENT_SECRET');

$datetime = new \DateTimeImmutable('midnight', new \DateTimeZone('America/New_York'));
$data = $client->get('v2/horoscope/daily/advanced', [
    'datetime' => $datetime->format('c'),
    'sign' => 'aries,taurus', // Use 'all' to return all sign predictions
    'type' => 'health,love', // Use 'all' to return all prediction types
]);


print_r($data);

```