# Bots and their detection
It is evident that our social graphs are littered with bots, that presumably work in a similar way to our scraper, in that they snowball through user graphs. some of them have < 100k users they follow. Why do they exist? What use is a bot on Spotify, when most of these dont even have vastly followed playlists or any other meaningful influence?

## What indicates a bot on Spotify
I assume that most accounts with over 100 followers are bots on Spotify. (For general understanding of this, please refer to [How the Spotify Social Network works](https://github.com/lorenzprattes/spotify-friends/wiki/How-the-spotify-social-networks-works)) Even well known accounts like [David Byrnes](https://open.spotify.com/user/hr5qs2k20kxvv4x149n5crxva?si=dd4d018b9a9c4214) have only about 15k followers, but more importantly, I know of no private person that actually has more than that amount of followers (__please inform me/edit in case you have any contradicting knowledge__). 
Weirdly enough, it is also often "stylized" usernames, with emojis etc. Idk, these accounts are weird. But there are a lot of them.

## How do we filter bots?
I guess we could actually filter all accounts that have more than 200 or something followers? And then regard the leftover network as one consisting of mostly real users? Very coarse, but might work.
