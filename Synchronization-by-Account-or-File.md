The script allows you to export and import its settings to a file or to the cloud.

## Affected Data:

* **General Settings**: How you format the website and which features you keep active.
* **Editor Settings**: Your stored colors, icon collections, the last message if autosave is active, and whether autosave is active.
* **Watchbar**: General settings, the list of threads you watch, their filter settings, and your last reading position.

## Format:

All data is saved as JSON data in plain text. You can directly manipulate the files or transfer data, as there are failsafes, but I don't recommend doing so.

## File Export/Import

<img src="https://github.com/user-attachments/assets/08e26856-dfbf-41b8-9053-de757fd17780" align="right">
The export/import feature is meant for backups, but it is also useful for synchronizing devices by using a JSON file.

Click on the 💾 button in the settings dialog at the top right to create a JSON file, or click the 📁 button to load a JSON file.

## Cloud Storage

### Interface
![grafik](https://github.com/user-attachments/assets/d8989d54-8a09-4563-b118-8c3753cb13eb)
![grafik](https://github.com/user-attachments/assets/527b0a36-8c03-4c2c-b75c-4e3f154c7b1b)

Use the "Synchronize Webserver" section to upload and download your settings.

You will need to fill in your username and password from the website or register a new account to use this feature.

Once logged in, you can use the "Upload" and "Download" buttons to transfer data. A timestamp will show you the last time data was uploaded to the server. The format and timezone will be adapted to your respective location.

The script does not communicate with the webserver except when you press "Login," "Upload," or "Download."

### Webserver and Accounts

I use my own webserver rented from [www.php-friends.de](https://www.php-friends.de) (located in Germany) to store the data.

You will need an account to log in and synchronize the data. You can fill out a form here: [https://phi.pf-control.de/tgchan/reg.php](https://phi.pf-control.de/tgchan/reg.php).

The account will also enable you to synchronize with the Android app at [https://github.com/Dediggefedde/Questden_Blick_Reader](https://github.com/Dediggefedde/Questden_Blick_Reader).

You can also find company information and the privacy policy there. In short, only the data listed above and a synchronization timestamp are stored. The account system will store your given username, email, and a hash of your password. I am not able to see your password. You can request the deletion of your account at any point in time, either by contacting me or using the form on the website. Cookies or IP addresses are not used by me in any way. I use Google's reCAPTCHA technology for bot protection.
