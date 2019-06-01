# Welcome to the JB-bot wiki!

## Getting Started
First, you will need to download Python. **The bot is written right now in version 2.7.XX and will not work without modification to the code with version 3.XX**
You can download it at this website: https://www.python.org/downloads/

After the installation, write somewhere the directory of the python folder, you will need it to download some additional packages.

First, open the CMD.  (Press 'WIN' key + R and type "cmd") And type the following lines:

* `cd {folder location}\python27\`
* `python Lib\site-packages\pip install python-telegram-bot`
* `python Lib\site-packages\pip install google-api-python-client`
* `python Lib\site-packages\pip install httplib2`
* `python Lib\site-packages\pip install unicodecsv`
* `python Lib\site-packages\pip install difflib`
* `python Lib\site-packages\pip install oauth2client`
* `python Lib\site-packages\pip install requests`

## Having the correct files
Now you can download the files from the project page and place them all under the same directory with 'bot.py':
* bot.py
* helpers.py
* bot_init.py
* JBer.py
* client_secret.json
* client_secrets.json
* quickstart_drv.py
* quickstart_cal.py
* JBbot-175e03ef959f.json
* JB.csv

**MAKE SURE THE CSV FILE IS SAVED AS UTF8!**
To do this, open the file using notepad. Click 'Save As…', change the coding to 'UTF-8' and save the file
(P.S. it is ok to overwrite the file)
