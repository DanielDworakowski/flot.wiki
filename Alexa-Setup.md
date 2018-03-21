1. Set up Alexa skill with the corresponding intents
    * ShowIntent (shows image)
    * NameIntent (name image)
    * TwitterIntent (upload to Twitter)
    * GreetingIntent (say hi)
    * UsernameIntent (remember user's name)
    * SelfieIntent (take image)
    * AboutIntent (about Fibi)

2. Set up localhost tunnelling service for port 5000
   
   ```Bash
   cd ~/flot/workspace/Flask-Ask
   ./ngrok http 5000
   ```
3. Copy and save endpoint within Alexa skill builder, and build model

4. Run the flask-ask application that will handle the intent requests and perform actions from them
   ```Bash
   # Assuming default python is 2.7; else use server36.py
   python ~/flot/workspace/Flask-Ask/server.py
   ```
5. Run `python runAgent.py --sendImages`; use the `--sendImages` flag to do HTTP POST requests to local Flask server for image streaming

6. Test out skill through the online Test feature, or with a Alexa-enabled device linked to the developer account.