### Why do you use Docker?
Portability, flexibility, fancy?

### Why don't you run the PHP app natively on Raspberry or even Synology?
I don't like such a mess. I like to keep things separate and every one of them is designated to do one thing well at once - [KISS](https://en.wikipedia.org/wiki/KISS_principle) principle.

### Using a database in such a simple project? You could use X, Y, X...
Yes, I could do that, but from my perspective, it's work as planned. Fun fact - adding a simple DB like Sleep was less complex than writing your own file-based state controller (yes, I tried that too).

### You overdone with the complexity of this project
I'm aware of it. For me, it was just fun, an opportunity to learn something new.
As someone once said, "The simple things are often the hardest".

### Cron inside the container? Why don't you use the scheduler available at Synology to start the docker container via script? 
Managing passwords in bash scripts is challenging.

### Cron in the container? What if the container just crashes?
Nothing bad happens, it's not the critical app. Blackout won't happen...

### What was your exact Hardware setup?
In my case, it was:
- Synology (DS920+, but any nas that supports containers will be fine too)
- Raspberry Pi 4 B (+ USB->SATA adapter, external SSD drive)

### Why don't you use Home Assistant?
Don't get me wrong, the Home Assistant is perfect for someone who wants to control everything in his house or for more complex scenarios with Node-Red or just host everything in their own environment off the internet.

I'm perfectly satisfied with some external IoT services combined with Google Home. But running a whole platform like HA to do only one simple thing?

### Did you know that Ubiquity offers a service to host the controller externally?
Yes, I did. The downside of this approach is a monthly fee - unnecessary costs.

I'm fine with keeping some things outside of my home network. For example, relays were configured this way with Supla Cloud from the beginning. But at the same time, I can't imagine some things like the WiFi controller (more critical from my perspective) hosted externally.

### Step-by-step guide for Unifi API, Supla?
Too much time it took me to write down all that stuff up to this point but someday maybe I add something like that here. But if you have enough knowledge to run this project up, I'm almost sure that you make it with easy.