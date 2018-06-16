# API #

## API Helix v6 ##

* Récupérer les donneurs de Bits pour une chaîne (Bearer). On peut avoir le userId, son rank (qui a donné le plus ?), son nombre de bits donné. https://dev.twitch.tv/docs/api/reference/#get-bits-leaderboard
* Créer un clip pour une chaîne (broadcaster_id). On récupère id et url du clip. https://dev.twitch.tv/docs/api/reference/#create-clip
* Récupérer les infos des clips d'une chaîne (broadcaster_id) et d'un jeu (game_id) et de clips précis (id). https://dev.twitch.tv/docs/api/reference/#get-clips
* Récupérer les infos des jeux. https://dev.twitch.tv/docs/api/reference/#get-games
* Récupérer les infos des streams. https://dev.twitch.tv/docs/api/reference/#get-streams
* Récupérer les infos des users. https://dev.twitch.tv/docs/api/reference/#get-users
* Récupérer les follows d'un user depuis un user. https://dev.twitch.tv/docs/api/reference/#get-users-follows
* Mettre à jour la description de soi-même (Bearer). https://dev.twitch.tv/docs/api/reference/#update-user

## API Kraken v5 ##

* MAJ chaîne (channelID). status, game, delay. https://dev.twitch.tv/docs/v5/reference/channels/#update-channel
* Récupérer les follows d'une chaîne (channelID) paginé à 100. https://dev.twitch.tv/docs/v5/reference/channels/#get-channel-followers
* Récupérer les subs d'une chaîne (channelID) paginé à 100. https://dev.twitch.tv/docs/v5/reference/channels/#get-channel-subscribers
* Savoir si un user est sub à une chaîne. https://dev.twitch.tv/docs/v5/reference/channels/#check-channel-subscription-by-user
* Récupérer les infos des rooms d'une chaîne. https://dev.twitch.tv/docs/v5/reference/chat/#get-chat-rooms-by-channel
* Savoir si un user est follow à une chaîne. https://dev.twitch.tv/docs/v5/reference/users/#check-user-follows-by-channel

# Webhooks #

* Quand un user follow. https://dev.twitch.tv/docs/api/webhooks-reference/#topic-user-follows
* Quand le stream commence ou termine. https://dev.twitch.tv/docs/api/webhooks-reference/#topic-stream-updown
* Quand un utilisateur a changé son profil. https://dev.twitch.tv/docs/api/webhooks-reference/#topic-user-changed

# IRC Events #

* Quand on fait un don de bits. https://docs.tmijs.org/v1.2.1/Events.html#cheer
* Quand on sub. https://docs.tmijs.org/v1.2.1/Events.html#subscription
* Quand on resub. https://docs.tmijs.org/v1.2.1/Events.html#resub
* Quand on join le tchat. https://docs.tmijs.org/v1.2.1/Events.html#join
* Quand le tchat host un stream. https://docs.tmijs.org/v1.2.1/Events.html#hosting
* Quand le tchat ne host plus. https://docs.tmijs.org/v1.2.1/Events.html#unhost

