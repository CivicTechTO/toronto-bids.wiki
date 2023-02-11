# Technical Risks

## Scraping

### Changes in webpage design

Web scraping is notoriously fragile since front-end components (class IDs/divs/spans etc) can change either inadvertently (new features/developers changing the template etc) or deliberately to thwart scraping ([anecdotal evidence](https://news.ycombinator.com/item?id=4893922))

List of possible mitigations:

* TODO

### Blocking suspicious traffic

Website owners can use various services to monitor for non-human traffic. For instance, CDNs can use a number of signals (IP address, mean rate of requests, mouse movements etc) to throttle or completely block traffic.

Another approach websites use is a challenge-response test like CAPTCHA to crack down on bots.

List of possible mitigations:

* TODO 
