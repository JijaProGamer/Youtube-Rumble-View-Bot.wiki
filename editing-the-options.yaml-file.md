Before doing this, you should read [about how YAML works](https://www.redhat.com/en/topics/automation/what-is-yaml) and its syntax
You should also use Visual Studio Code to edit YAML files, with the yaml extension

So, what is the options.yaml file? Well, it is made so you can customise the bot, and chose what videos to watch, how much to watch, etc.

How does the file look like? Well, this in an example:

```yaml
close_server_on_finish: true
server_port: 8955

debug: false
headless: false
browserPath: "C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe"

concurrency: 3
concurrencyInterval: 10

proxyTimeout: 30

videos:
      - id: id1
        watchTime: 60%-75%
        is_live: true
        guest_views: 10
        style:
              - direct
              - search
              - subscriptions

        proxies:
              - direct://

        accounts:
              - email: test@email.com
                password: CoolPassword_123

                cookies: "[{name: 'secure_stuff', value: 'something'},{name: 'another_cookie', value: 'yes'}]"
                like: true
                dislike: false
                comment: "This is a cool video"
                likeAfter: 50%-75%
                dislikeAfter: 0%-50%
                commentAfter: 0%-50%
              - email: test_222@email.com
                password: EvenBetterPassword_123
                dislike: true
      - id: id2
        watchTime: 100%
        guest_views: 4
        style: "search"
        proxies:
              - direct://
```

Well, this for sure looks long, boring and hard to understand!

lets explain every argument from it!

close_server_on_finish - true | false - if it should close the internal webserver on finish

server_port - the port the server listens to, default 8955

debug - true | false - Do not set it on unless you are modifying the bot

headless - true | false - If the browser will be invisible, may use less resouces

browserPath - path to your browser, change every \ with \\\ , only chrome and chromium supported

concurrency - How many browsers to run at the same time

concurrencyInterval - every x seconds launch a new brower, x being concurrencyInterval

proxyTimeout - after how many seconds to declare that the proxy is unusable, max 30

# videos - You can put as many videos as you want, but you already know this since you read the link I said to read, right?



id - the id of the video (for example, for https://www.youtube.com/watch?v=dQw4w9WgXcQ?t=50 the id is "dQw4w9WgXcQ")

is_live - true | false - if the video is live, if not specified and it is live the bot will error

watchTime - percent or seconds - how much to watch the video for before closing the page

style - available styles to watch the video

proxies - list of proxies to use to watch the video

guest_views - how many views to make logged out, these are going to be used before logging into accounts


## accounts - array of accounts, put as many as you want (optional)

email - email of the account, if you use cookies its optional

password - password of the account, if you use cookies its optional

cookies - the cookies of the account. Get them using Cookie Editor plugin for google chrome and make it into a straight line by pasting the cookies into the google search bar and then copy-pasting it into the options file (optional)

like - if it should like the video (optional)

dislike - if it should dislike the video (optional)

comment - If it should make a comment and what to comment (optional)

likeAfter - at what moment of the video to like (optional, if not present then it likes right after load)

dislikeAfter - at what moment of the video to dislike (optional, if not present then it dislikes right after load)

commentAfter - at what moment of the video to comment (optional, if not present then it comments right after load)
