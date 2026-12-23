![SharpAPI GitHub cover](https://sharpapi.com/sharpapi-github-laravel-bg.jpg "SharpAPI PHP Client")

# Content Spam Detector API for PHP

## 📝 Detect spam content using AI - identifies spam with confidence score

[![Latest Version on Packagist](https://img.shields.io/packagist/v/sharpapi/php-content-spam-detector.svg?style=flat-square)](https://packagist.org/packages/sharpapi/php-content-spam-detector)
[![Total Downloads](https://img.shields.io/packagist/dt/sharpapi/php-content-spam-detector.svg?style=flat-square)](https://packagist.org/packages/sharpapi/php-content-spam-detector)

Check the full documentation on the [Content Spam Detector API for PHP API](https://sharpapi.com/en/catalog/ai/content-marketing-automation/spam-detector) page.

---

## Quick Links

| Resource | Link |
|----------|------|
| **Main API Documentation** | [Authorization, Webhooks, Polling & More](https://documenter.getpostman.com/view/31106842/2s9Ye8faUp) |
| **Postman Documentation** | [View Docs](https://documenter.getpostman.com/view/31106842/2sBXVeGsVk) |
| **Product Details** | [SharpAPI.com](https://sharpapi.com/en/catalog/ai/content-marketing-automation/spam-detector) |
| **SDK Libraries** | [GitHub - SharpAPI SDKs](https://github.com/sharpapi) |

---

## Requirements

- PHP >= 8.0

---

## Installation

### Step 1. Install the package via Composer:

```bash
composer require sharpapi/php-content-spam-detector
```

### Step 2. Visit [SharpAPI](https://sharpapi.com/) to get your API key.

---
## Laravel Integration

Building a Laravel application? Check the Laravel package version for better integration.

---

## What it does

Detect spam content using AI - identifies spam with confidence score

---

## Usage
```php
<?php

require __DIR__ . '/vendor/autoload.php';

use SharpAPI\ContentSpam\SpamDetectorClient;
use GuzzleHttp\Exception\GuzzleException;

$apiKey = 'your_api_key_here';
$client = new SpamDetectorClient(apiKey: $apiKey);

try {
    $statusUrl = $client->detectSpam(
        content: 'Your text content here',
        language: 'English'
    );

    // Optional: Configure polling
    $client->setApiJobStatusPollingInterval(10);
    $client->setApiJobStatusPollingWait(180);

    // Fetch results (polls automatically)
    $result = $client->fetchResults($statusUrl);
    $resultData = $result->getResultJson();

    echo $resultData;
} catch (GuzzleException $e) {
    echo "API error: " . $e->getMessage();
}
```

---

## Example Response
```json

{
    "data": {
        "type": "api_job_result",
        "id": "f7d3eec2-7ba6-4104-9f30-ff418428de2c",
        "attributes": {
            "status": "success",
            "type": "content_detect_spam",
            "result": {
                "pass": false,
                "score": 85,
                "reason": "The message appears to be a solicitation for financial services, which is a common characteristic of spam."
            }
        }
    }
}

```
---

## Links

Learn more about the [Spam Detector API](https://sharpapi.com/en/catalog/ai/content-marketing-automation/spam-detector) on SharpAPI.com.

Related APIs on SharpAPI.com:

- [AI Content Detector API](https://sharpapi.com/en/catalog/ai/content-marketing-automation/ai-content-detector)
- [Address Detector API](https://sharpapi.com/en/catalog/ai/content-marketing-automation/address-detector)
- [Proofread & Grammar Checker API](https://sharpapi.com/en/catalog/ai/content-marketing-automation/proofread-grammar-checker)

SharpAPI is a product of [A2Z WEB PTE. LTD.](https://a2zweb.co/).

---

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

---

## Credits

- [A2Z WEB LTD](https://github.com/a2zwebltd)
- [Dawid Makowski](https://github.com/makowskid)
- Boost your [PHP AI](https://sharpapi.com/) capabilities!

---

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.

---

## Social Media

🚀 For the latest news, tutorials, and case studies, don't forget to follow us on:
- [SharpAPI X (formerly Twitter)](https://x.com/SharpAPI)
- [SharpAPI YouTube](https://www.youtube.com/@SharpAPI)
- [SharpAPI Vimeo](https://vimeo.com/SharpAPI)
- [SharpAPI LinkedIn](https://www.linkedin.com/products/a2z-web-ltd-sharpapicom-automate-with-aipowered-api/)
- [SharpAPI Facebook](https://www.facebook.com/profile.php?id=61554115896974)
