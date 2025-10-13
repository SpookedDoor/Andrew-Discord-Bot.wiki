As of September 4th, we now use PostgreSQL for the Andrew database. Whereas we just stored the message database in a mere ``messageDatabase.js`` file prior.

While it was more convenient before, this method is better overall. Plus it even stores messages from the real Andrew automatically! (You could even switch the user to someone you'd prefer.)

But yeah, we currently use [Neon](console.neon.tech) for the database. You could use something else, like [BeeKeeper Studio](https://www.beekeeperstudio.io/), which is a local database, but I'll focus on Neon for this guide.

Setting up Neon
---

I'd recommend you read the Neon docs for extra understanding, but for now: