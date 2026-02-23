# Build a Voice Proxy with PHP and Vonage

This is a sample application that shows how to build a voice proxy using PHP and the [Vonage Voice API](https://developer.vonage.com/voice/voice-api/overview).

## Prerequisites
* [PHP8+](https://www.php.net/)  
* [Composer](https://getcomposer.org/)  
* A Vonage API Account

## Getting Started

First: install dependencies `composer install`

Then: in your Terminal run: `ngrok http 8080`

Next: Create a voice-enabled Vonage Application in your [Vonage dashboard](http://dashboard.vonage.com) with a virtual number linked to it. Fill in the `Answer URL` and `Event URL` fields as follows:

![](./voice-enabled-voice-app-with-webhooks.png)
 "Voice-enabled Vonage application configuration panel showing the Capabilities section with Voice capability enabled, displaying Answer URL, Event URL, and Fallback URL webhook fields populated with example endpoints, and a Region dropdown set to Europe - West"

Then: copy `example.env` to `.env`. Edit the variables to be:
- `FROM_NUMBER`: Your Vonage virtual number
- `TO_NUMBER`: A landline or mobile number you can use for testing. This should differ from the number you will use to make the initial call

Finally: change into the `public/` directory and start the webserver with `php -S localhost:8080`.

Call your Vonage virtual number to test it out!