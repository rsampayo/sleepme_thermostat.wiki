Welcome to the SleepMe Thermostat Integration Wiki

Overview

Welcome! The SleepMe Thermostat Integration is here to help you take full control of your Chilisleep Dock Pro Bed Cooling System right from your Home Assistant setup. With this integration, you can automate your sleep environment to ensure it’s always just right.

Getting Started

Ready to get started? Here’s a quick guide to help you set up and start using the SleepMe Thermostat Integration.

Installation

You’ve got two options to install this integration:

	1.	Manual Installation
	•	First, download the repository.
	•	Then, copy the sleepme_thermostat folder into your Home Assistant’s custom_components directory.
	•	Restart Home Assistant.
	•	Head over to the Integrations page in Home Assistant, and you should see the SleepMe Thermostat ready to add.
	2.	HACS Installation (Coming Soon)
	•	Add the repository to HACS as a custom repository.
	•	Install the integration directly through HACS for a smoother experience.

Uploading Files to Home Assistant

If you’ve chosen manual installation, here’s how you can upload the files to your Home Assistant instance:

1. Installing the File Editor Add-on

	•	Open Home Assistant: Log in to your Home Assistant instance.
	•	Navigate to the Add-on Store: Go to Settings > Add-ons > Add-on Store.
	•	Search for “File Editor”: In the Add-on Store, search for “File Editor.”
	•	Install the Add-on: Click on the File Editor add-on, then click the Install button. Once installed, click Start to launch it.
	•	Access the File Editor: Click Open Web UI to access the File Editor interface.

2. Uploading Files

The File Editor allows you to manage files but doesn’t support direct file uploads. You can upload files using one of these methods:

	•	Option 1: Samba Share Add-on
	•	Install the Samba Share add-on from the Add-on Store.
	•	Use it to access your Home Assistant files from your computer’s file explorer.
	•	Drag and drop your files into the appropriate directory (e.g., /config/custom_components/sleepme_thermostat/).
	•	Option 2: SSH & Web Terminal Add-on
	•	Install the SSH & Web Terminal add-on.
	•	Use SCP (Secure Copy Protocol) to transfer files from your computer to Home Assistant.

Once your files are uploaded, you can use the File Editor to tweak and manage them directly within Home Assistant. Don’t forget to restart Home Assistant after making changes!

Configuration

Setting up the SleepMe Thermostat Integration is easy and guided, so you won’t get lost along the way. Here’s how it works:

Step 1: Enter Your API Token

	•	What You’ll See: You’ll be prompted with a title that says, “Add SleepMe Docker PRO.”
	•	What to Do: Just enter the API token provided by SleepMe into the field labeled “API Token.” This token is what connects your Home Assistant to your SleepMe devices.
	•	Help Along the Way:
	•	If you accidentally enter the wrong token, you’ll see a message that says, “Invalid API token, please try again.”
	•	If Home Assistant can’t connect to the SleepMe API for some reason, it’ll let you know with a message saying, “Failed to connect to the SleepMe API.”

Step 2: Select Your Device

	•	What You’ll See: Next, you’ll be asked to select your device with a title that says, “Select SleepMe Device.”
	•	What to Do: You’ll see a list of devices associated with your API token. Just pick the Docker PRO device you want to add.
	•	Help Along the Way:
	•	If no devices show up, Home Assistant will let you know with a message saying, “No devices found for this API token.”
	•	If there’s an issue fetching details about your device, you’ll see a message that says, “Unable to fetch device information.”

What Happens Next

	•	After you’ve selected your device, Home Assistant will finish the setup. Your Dock Pro device will be fully integrated, and you’ll see it in Home Assistant, ready for you to control and monitor.

Already Configured?

	•	If you try to add a device that’s already been set up, you’ll see a friendly reminder that “This device is already configured.”

Features

Here’s what you can do with the SleepMe Thermostat Integration:

	•	Temperature Control: Easily automate and adjust the temperature settings of your Dock Pro system right from Home Assistant.
	•	Water Level Monitoring: Keep an eye on your device’s water level with real-time updates and notifications.
	•	Easy Setup: With just your Sleep.me API token, you can quickly get your Dock Pro integrated and ready to go.

Rate Limiting and Potential UI Lag

When using the SleepMe Thermostat Integration, you might notice occasional lag or delays in the updates shown on your Home Assistant UI. This is due to a rate-limiting policy enforced by the SleepMe API to ensure the stability of their system.

	•	Request Limits: The SleepMe API restricts the number of requests that can be made from a single user account to 10 requests per minute. This means that if too many requests are made within a short period, further requests may be temporarily blocked.
	•	API Response: If the limit is exceeded, the API will return a 429 status code, indicating that the request has been rate-limited.
	•	UI Lag: Because of this rate limiting, the integration might not be able to update the status of your Dock Pro device in real-time, especially if multiple requests are made in quick succession. This could result in delays in seeing temperature changes, water level updates, or other real-time data in your Home Assistant dashboard.
	•	Retry Mechanism: The integration includes mechanisms to handle this gracefully by retrying failed requests. However, the retry process follows an exponential backoff schedule, meaning the system waits longer between retries if the rate limit is repeatedly exceeded.

FAQ

Q: Why am I seeing delays or lag in the UI?

	•	A: The SleepMe API has a rate-limiting policy that restricts the number of requests to 10 per minute. If you exceed this limit, you might experience delays in updates to your Dock Pro device’s status.

Q: How can I avoid hitting the rate limit?

	•	A: To minimize the chances of hitting the rate limit, avoid making multiple requests or refreshing the UI too frequently. If you do encounter rate limiting, the integration will automatically retry the requests, but with increasing wait times between retries.

Q: Can I contribute to this integration?

	•	A: Absolutely! We welcome contributions. You can fork the repository, make your changes, and submit a pull request.

Q: What should I do if I encounter an issue or have a feature request?

	•	A: You can open an issue in the [Issues](https://github.com/rsampayo/sleepme_thermostat/issues) tab on GitHub. Please label it as either an “Issue” or a “Feature Request” based on what you’re reporting.

Feature Requests

Have an idea to make this integration even better? We’d love to hear it! Just open an issue in the [Issues](https://github.com/rsampayo/sleepme_thermostat/issues) tab and label it as a “Feature Request.”

Contributing

We welcome contributions! Here’s how you can help:

	1.	Fork the repository.
	2.	Create a new branch for your feature or fix.
	3.	Make your changes and commit them.
	4.	Open a pull request with a detailed description of your changes.

License

This project is licensed under the MIT License. You can check out the [LICENSE](https://github.com/rsampayo/sleepme_thermostat/blob/main/LICENSE) file for details.

Acknowledgments

A big thank you to the Home Assistant community for all the support and contributions that make projects like this possible!

This version of the Wiki has the specified FAQ question removed while maintaining all other essential information.
