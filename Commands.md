[p] means your prefix
Companies are per-server

[p]company create <name> <ticker> creates a company eg company create discord DISC (hiring price once a company opens is $10 the company starts with $50)<br>
[p]company delete <ticker> deletes a company if you own it or are the owner of the bot<br>
[p]company view <ticker> views a company's stats (name, ticker, workers, money, owner)<br>
[p]company hire <ticker> <amount> hires workers for a company if you own it or are the owner of the bot (each worker makes the hiring price increase multiply by 1.5 so if you buy 1 worker and the hiring price was $500 it would be $750) (each worker every second makes $0.5, 3 workers per second makes $1.5, note you can't fire workers after hired)<br>
[p]company list (shows you all the companies on the server, ordered in money. company with highest money is 1st)<br>
<br>
# SETTINGS PER SERVER, SERVER OWNER AND BOT OWNER ONLY<br>
[p]setcompany incrhire <decimal number> (this is default 1.5) eg [p]setcompany incrhire 3 will increase the hiring price 2x faster than usual<br>
[p]setcompany companylimit <integer> (this is default 3, to let people have infinite companies on that server set integer to 0)<br>
[p]setcompany companymoney <ticker> <decimal number> (eg [p]setcompany companymoney DISC 100.5 will give the company using the DISC ticker to have $100.5)<br>
[p]setcompany workerpersec <decimal number> (this is default to 0.5, eg [p]setcompany workerpersec 1 will make workers make $1.0 per second)<br>