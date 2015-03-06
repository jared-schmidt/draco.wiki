First Create this. This is the call for the command:

```
"commandName":{
        "active":true,  // If the command is active
        "hidden":false, // Hidden from commond/help call
        "what":"",      // description of command
        "extra":"",     // Values that can be passed into the function
	"createdby":""  // Who created the command
  }
```

Then create a javascript object like this:

```
commandName = {
    start:function(slack){
        return "Hello World";
    }
}
```

Anything returned is a message that will be printed in the text that only the user who sent the command can see. 

The start function should contain all the code to run your command. It takes in one parameter that contains:

* slack_id
* slack_token
* slack_name
* trigger
* channel_id
* text
* command

There are some helper functions:

* outgoing_bot - Sends a message to slack from Draco (ghost). Takes a string for a message and the channel id
* get_call - got a GET request
Takes a URL
* get_person_name - Parses out the next command in the text
* get_slack_users - Returns a list of all slack users
* q_string - Converts a string to use as a query string in a URL
* validateEmail - Checks if string is valid email address




Example:

File1
```
"gif":{
    "active":true,
    "hidden":false,
    "what":"Returns gif based on text",
    "extra": "text"
}
```
____________________________________

File2

```
gif = {
    start:function(slack){
        var offset = Math.floor((Math.random() * 10) + 1); //random number between 1 and 10
        var url = 'http://api.giphy.com/v1/gifs/translate?'+q_string({'s':slack['text']})+'&api_key=dc6zaTOxFJmzC&limit=1&offset='+offset
        var j_data = get_call(url);
        try{
            var url = j_data['data']['images']['original']['url'];
            outgoing_bot('called by: '+ slack['slack_name'] + " Searched: " + slack['text'] +" " + url, slack['channel_id']);
            message = "Sent";
        } catch(err){
            message = 'failed to find image.';
        }
        return message;
    }
}
```


_________________________________
