Before doing this, you should read [about how YAML works](https://www.redhat.com/en/topics/automation/what-is-yaml) and its syntax
You should also use Visual Studio Code to edit YAML files, with the yaml extension

So, what is the options.yaml (located in /cli/options.yaml) file? Well, it is made so you can customise the bot, and chose what videos to watch, how much to watch, etc.

How does the file look like? Well, this in an example:

```yaml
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

debug - true | false - Do not set it on 
headless - true | false - If the browser will be invisible, may use less resouces
browserPath - path to your browser, change every \ with \\, only chrome and chromium supported

concurrency - How many browsers to run at the same time
concurrencyInterval - every x seconds launch a new brower, x being concurrencyInterval

proxyTimeout - after how many seconds to declare that the proxy is unusable, max 30

videos - You can put as many videos as you want, but you already know this since you read the link I said to read, right?



id: the id of the video (for example, for https://www.youtube.com/watch?v=dQw4w9WgXcQ?t=50 the id is "dQw4w9WgXcQ")

