- Started the project on Jun 1st
- Chat GPT, Stack overflow, [Receiptify's source code](https://github.com/michellexliu/receiptify), [Shreyas Jaganmohan's Spotify Flask Authentication Example](https://github.com/drshrey/spotify-flask-auth-example), [Tony Teaches Tech](https://www.youtube.com/@TonyTeachesTech), [NetworkChuck](https://www.youtube.com/@NetworkChuck), and [Tech With Tim](https://www.youtube.com/watch?v=4nzI4RKwb5I) were all huge helps in learning and understanding this.
### Spotipy
- Started by using the spotipy library
    - Struggled to read the Spotipy documentation at first
    - Struggled with understanding Spotify's API documentation
        - Learning and understanding the different auth flows and which was best for me
        - Learning how API keys, tokens, requests, etc. work with Spotify
        - Learned the basics of API security (e.g., the use of client secrets and client keys)
- At the time, I thought the Spotipy library would be enough for the program and all that was left was to figure out how to host the website
    - Learned that this was not the case.
    - The program I had at the time would require the users to use their own client id and secret.
    - I knew nothing about server hosting or how to properly get the program working remotely. Part of the problem was that I felt like Spotipy wasn't flexible enough with what I wanted to do(?) so I decided to ditch it and manually authenticate the users myself

### Manual auth
- Learned about Flask
- Followed Spotify's authentication documentation. This was hard because it was all in JavaScript which I didn't understand and was trying to write it in Python.
- Learned about GET and POST requests
- Learned basic HTML and how Flask works with it.
- Learned about cookies and sessions and how info is stored from users 
- Eventually, got the program working locally on my laptop.
    - Next was figuring out how/where to host it for others. 

### Hosting
- The decision to host from a cloud service or to host from a locally device changed **a lot** during this time. 
- My first plan was to host it via GitHub Pages. 
- Spent a lot of time trying to figure it out and although I didn't end up using it, I learned quite a bit from it:
    - What GitHub Pages is and what it can do
    - Jekyll and what it is used for
    - Static vs. Dynamic HTML pages
- Next, tried Ras Pi. Couldn't get it to update. Did learn about what port forwarding is.
- Went on and looked into various cloud hosting services like AWS, firebase, supabase, Google Cloud, etc.
    - None of them seem to have what I was looking for or were too advanced for what I was doing.
- Decided to go back to my Rpi and give it another try. Wiped the old software and replaced it with the latest version. Started to learn about local hosting and how to do it. Learned about Apache, Ubuntu, Wordpress, and XAMPP. 2 issues: 1) With a lot of the tutorials, they kept talking about database management which turned me away because I didn't think I needed that at the time (I ended up being right). 2) My rpi is from 2017 and has 1 GB of ram. This resulted in the 60% of the pi's ram usage going towards running the OS and doing anything else was very slow and not really possible.
- Went back and looked into cloud hosting again- finally settled on using supabase. It was also at this time that I had the thought that I would need a place to store user data such as their username, access token and refresh token. Started to learn how to use supabase and it's built-in Postgres database. Got to a point where the database was too confusing for me to understand and use so I decided to go back to locally hosting the website, but instead on my laptop this time. 
- I started watching tutorials on how to use MySQL with Python so that I could host the database from my laptop as well. A bit into these tutorials is when I realized that I don't need a database for user info because Spotify stores that data for me and checks it when GET and POST requests are made. 
- Looked into how to port forward to my website. 
- After confusion because of how our WIFI is setup, got the port forwarding to work. However, learned about static vs. dynamic ip addresses and that since our WIFI has a dynamic ip, I have to set up a DDNS service for the website. 
- After researching about SSL/TLS certificates I realized that first I should deploy my website through a WSGI server just as the terminal warns me to every time I run my app.py file. I looked into various ways of doing this like using Guinicorn and NGINX and mod_wsgi and Apache.
- Realized that Windows' command-line is PowerShell and that it isn't as compatible as something like Linux, Bash or Zsh.
- New plan is to host the website from either my Mac or a virtual environment and use Guinicorn and NGINX until I get a ras pi with enough ram to function.
    - I'll probably choose the latter since understanding how to use a virtual env will be very good.
- Managed to purchase a new Raspberry PI 4 so I'll use that to host the website once it comes in. Now that I've learned more about virtual environments, I'm going to set up my PI so that it is headless and control it from my mac. On my PI, i'm going to install a Ubuntu (probably) virtual environment to host the website from. 
- Considered using Docker rather than a venv, but decided against it because there is a larger learning curve for it that I don't want to face right now. Since it's designed for more advanced applications, using it probably wouldn't have any major differences compared to a venv for my project.
- There aren't very many type-2 hypervisors that have support for the Raspberry PI os (e.g., virtualbox) so I was planning to just not use a virtual environment at all. Then I learned that Python has its own module named "venv" that can be used to create virtual environments for Python apps which I plan to use.
- The rasp pi 4 came in today (6/26). I set it up and can ssh into it from my mac. I downloaded the OS version that includes a GUI. 
- Finally got the website working locally on my pi through a venv. an issue i've run into is that sometimes the pi connects directly to the xfinity gateway and sometimes it connects to the eero instead. This completely messed up my ability to ssh into the pi. 
- Learned that venv doesn't have root privileges so I need to set up nginx to be able to port forward the app. 
- After an annoying amount of time, i finally got Gunicorn and nginx properly configured (6/29). Only works locally because I don't have DDNS set up yet. Will Have to re-config when I set up SSL certification.
- Finally got the website working and accessible for anyone even if they aren't on my network. It took a lot of debugging, but the issue I was having was that the tutorials I was following used a Unix socket to connect nginx and gunicorn to each other to communicate. This way of communication is direct via the socket file instead of using IP address or network ports. This is typically prioritized over other forms of communication, but it was preventing outside devices not connected to my network. Instead, this is the setup I have: gunicorn is running off of my private ip through port 5000. nginx is serving as a reverse proxy which basically means it receives any incoming requests through port 80 which has been set up to port forward my private ip. it reads them and forwards the request to nginx which is running my flask app. Once a response is generated from gunicorn, it is sent back to nginx and nginx forwards it to the original person who made the request.
- Got SSL cert set up and HTTPS is now enabled for the website. For some reason though, some devices aren't able to connect to the website while others have no problem doing it. 

### Front-end Dev
- Started working on cleaning up the page. Changed the background color, text color, text size, text location, and added a login button.
- Added a Bootstrap navbar that will be on every page (e.g., home page, about page, etc.) via template inheritance with HTML.
- Worked on displaying the selected album. The website is now only loading on devices that aren't connected to my Wi-Fi (i.e., my phone).
- Cleaned up the way to display the user's selected album. I also realized that connection issues to the website were only occurring on devices that are connected directly to my Wi-Fi. While trying to figure out why devices connected to my Wi-Fi weren't loading the website, but devices with an external connection (e.g., a cellular connection) could, I tried activating a VPN on my laptop. When I tried to load the page, it worked! I don't have a definitive answer as to why this occurs, but my current best guess is devices that are connected to the same Wi-Fi my PI is connected to have some link between their IP address and my ISP. When the device attempts to connect and make a request via port forwarding through the same router that the PI is connected to, it doesn't work because my ISP blocks it as a security measure or for some other reason.
- The main component of the website is done. When an album is selected, an embedded preview of the album is shown and a button that opens the album in the Spotify app has been added.  
- Added about and remove access page.