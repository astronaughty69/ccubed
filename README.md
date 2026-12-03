# C³

> A personal command center, built in a day. Your whole day at a glance, including on Meta smart glasses.

C³ (Command Center) is a dashboard PWA I built in a single day. It pulls the things you actually check into one calm screen: event countdowns, world clocks across time zones, a running event log, and spoken readouts so you can hear what's coming without looking. I wired it to Meta smart glasses too, so a quick glance gives you the next thing on your plate, hands free.

It's retired now, but it was a joy to build and it taught me something I still carry into every project.

## The lesson that stuck

I was told the sign-in was locked down. So I did what I always do, I checked. I opened the page source and found the sign-in was client side only, which meant the data behind it was readable by anyone who cared to look. The real fix lived on the server, not in the browser.

That's the habit I bring to everything now. Don't trust that a system works because someone says it does. Verify it.

## Built with

Plain HTML, CSS, and JavaScript in a single installable PWA. Meta smart-glasses integration. Shipped in a day.

---

More of my work: [lanaestjohn.com](https://lanaestjohn.com) · [github.com/astronaughty69](https://github.com/astronaughty69)
