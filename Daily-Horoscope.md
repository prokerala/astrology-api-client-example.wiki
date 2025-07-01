# Daily Horoscope API: Example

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


### Python

Install dependencies with

```
pip install prokerala-api pytz
```

```python
#!/usr/bin/env python

from datetime import datetime
from prokerala_api import ApiClient
import json
import pytz

date = datetime.now()
timezone = pytz.timezone('America/New_York')
date = timezone.localize(date)

client = ApiClient('YOUR_CLIENT_ID', 'YOUR_CLIENT_SECRET')

result = client.get('v2/horoscope/daily/advanced', {
    'datetime': date.isoformat(),
    'sign': 'aries,taurus', # Use 'all' to return all signs
    'type': 'love,career'
})
print(json.dumps(result, indent=4))


