## RssFeed
- [ ] Create common of RssFeed squid to be used by child squids

### fsdata

Feed: https://status.fsdata.se/feed/

Goal: Show disruptions notices from fsdata

- [x] Proxy for cors (cors-everywhere.herokuapp)
- [x] Map data (date handling)
- [x] Present data nicely
- [x] Reload feed every 30 minute
- [x] Red border when current disruptions available

- [ ] SSL certificate error on fsdata/feed (they can be attacked https://weakdh.org/)

- [ ] Reload in... label
- [ ] Settings for max disruptions
- [ ] Set danger mode when current disruptions available

### Bible word of today
Feed: https://old.bibeln.se/rss/dagens-bibelord.xml

### Advent of code 2019
Feed: https://adventofcode.com/2019/leaderboard/private/view/629785.json

- [ ] Log in (to which account?)
- [ ] Add session cookie (cors does not allow cookies)

### Placeholder JSON API
Feed: https://jsonplaceholder.typicode.com/

## Cert check
Check validation date of myabilia.com cert

- [x] Setup server to run open_ssl comman (shell2http)
- [x] Configure nginx to act as proxy for shell2http
- [x] Set danger mode 3 days before expiration date

## buildserver
### Check diskspace
### Jenkinsjobs

## Monitoring
### Google Analytics
### New Relic
### Papertrail
### Teams

## Viewer
Iframe?

## Misc
### sonos
What is played on the office sonos

### Pierre
Can we connect Pierre to internet - he wants to become an IoT (: