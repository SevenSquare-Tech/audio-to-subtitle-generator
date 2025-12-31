# Laravel Transcription

A Laravel package providing transcription features for audio files.
It helps convert speech to text using audio processing and cloud-based transcription services.

[Complete Guide to Build a Language Learning App in Flutter from Scratch.](https://www.sevensquaretech.com/audio-to-subtitle-generator-php-laravel-with-github-code/)

---

## 📦 Package Information

- **Name:** laravel-transcription
- **Type:** Laravel Library
- **License:** MIT
- **PHP Version:** >= 8.1

### Keywords

Laravel, Transcription, Speech to Text, Audio Processing

---

## 🚀 Features

- Audio to text transcription
- Audio processing using FFmpeg
- AWS SDK integration (for services like Amazon Transcribe)
- Laravel-friendly service provider & configuration
- Database support for storing transcription results
- Easily extendable and testable

---

## 📥 Installation

Install the package via Composer:

```
composer require laravel-transcription
```

---

## 🔧 Requirements

- PHP >= 8.1
- Laravel 8 or 9
- FFmpeg installed on the system

### Composer Dependencies

- aws/aws-sdk-php
- guzzlehttp/guzzle
- illuminate/database
- php-ffmpeg/php-ffmpeg

---

## ⚙️ Configuration

The service provider is auto-discovered by Laravel:

```
Transcription\TranscriptionServiceProvider
```

Publish configuration (if applicable):

```
php artisan vendor:publish
```

---

## 🛠 Usage (Example)

```php
use Transcription\Services\TranscriptionService;

$transcription = app(TranscriptionService: :class)
    ->transcribe(storage_path('audio/sample.mp3'));
```

---

## 🧪 Testing

Run the test suite:

```
composer test
```

Watch tests:

```
composer test:watch
```

---

## 📊 Code Quality Tools

- PHPStan / Larastan
- PHP Insights
- PHP CodeSniffer (PSR-2)
- Rector
- PHPMD

Examples:

```
composer insights
composer psr2check
composer rector
```

---

## 🧩 Autoloading

PSR-4 namespaces:

```
Transcription\ -> src/
Transcription\Database\Factories\ -> database/factories
```
