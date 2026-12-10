# RefillPanel SMM API Starter Examples

Simple REST API request examples for developers and resellers integrating [RefillPanel](https://refillpanel.com) into custom dashboards, Telegram bots, or automated order workflows.

## Supported Endpoints

- `services` — Fetch available social media services, rates, and minimum/maximum limits
- `add` — Submit a new order programmatically
- `status` — Check real-time order progress and start counts
- `refill` — Trigger a refill request on eligible services
- `balance` — Retrieve current account balance

## Quick PHP Example

```php
<?php
$apiUrl = '[https://refillpanel.com/api/v2](https://refillpanel.com/api/v2)';
$postData = [
    'key' => 'YOUR_API_KEY',
    'action' => 'balance'
];

$ch = curl_init($apiUrl);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_POSTFIELDS, http_build_query($postData));
$response = curl_exec($ch);
curl_close($ch);

echo $response;
```

## Documentation & Dashboard

Visit [RefillPanel](https://refillpanel.com) to generate your API key, view live service IDs, or launch a white-label child panel.