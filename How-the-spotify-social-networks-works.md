# How the spotify social networks works
Spotify provides a basic set of social networking features. One can follow accounts, be followed by other users, see profiles and playlists of other users, and also see who they follow and are followed by.

Spotify's social features can be regarded as an afterthought in the Spotify feature catalog. No real functionality requires that users can follow each other or artists, and no real benefit (apart from the recently added direct messaging) is gained from following users, asides from being able to see their playlist, but this interface is relatively hidden and cumbersome to reach in the Spotify UI, especially on mobile.
## The distinction between artists and users
For some reason Spotify clearly separates User accounts and Artists accounts. Both can be followed by users, and both appear in the "Following" tab, but in a clear order: Artists first, and regular users second. Therefore i suspect that Artists accounts on Spotify are different to users accounts.
## How can we scrape it
We try to adhere to the principle of only scraping publicly available, login free content.
Publicly reachable without a login is only one part of the Social Network, namely the followers tab. This is practical in the sense that we do not have to concern ourselves with distinguishing between artists and users. There is also no sign that artists can follow users with their accounts. We use this to snowball the network from a known user.