## Steps to use the Brown-bag API with DracoBot

1. Connect to the Brown-bag API with: ``` /draco brownbag connect {email} ```

2. Then log-in to http://brown-bag.meteor.com/

3. Go To Settings (The gear in the left-side menu)

4. Click "Confirm"

5. You should now be able to use the Brown-bag API inside Draco.

6. Test if connection is work with: ``` /draco brownbag hello ```

7. It should give you a message with your name inside it.

Other commands are:


* To return a list of correct places with votes: ```/draco brownbag votes``` (Admin Only)
* To get all orders placed: ``` /draco brownbag orders ``` (Admin Only)
* To get the current winning place: ``` /draco brownbag winning ``` (Admin Only)
* To place order: ``` /draco brownbag order {food} ```
