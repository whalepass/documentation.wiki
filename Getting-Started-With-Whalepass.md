# Getting Started With Whalepass

![Whalepass.gg](https://i.imgur.com/zwUqWaS.png)


The Whalepass API is designed with a RESTful architecture, featuring resource-oriented URLs that are predictable, accepting JSON requests and delivering JSON responses, while also utilizing standard HTTP response codes, authentication mechanisms, and verbs.

If you have any questions, comments or feedback the following avenues are available:
- Joining the community discussion: [Here](https://github.com/orgs/whalepass/discussions)
- Joining our Discord server: [Here](https://discord.gg/8pSp26Pu9j)
- Reaching out via email: info@whalepass.gg
- Reaching out via our contact page (Intercom): [Here](https://www.whalepass.gg/contact.html)

## Prerequisites

Log in to your Whalepass developer dashboard and setup the leveling system and challenges for your game. Fill out any rewards using the rewards page first so you can easily assign them for each level.

## API Key & Authentication

Your API key can easily be found in your developer dashboard inside the API Key page.

Must be added as a header `X-API-KEY`

| ⚠️ Warning                                                         |
|--------------------------------------------------------------------|
| Please be sure to only use this API key in the backend of your game|



## Subscribing A Player

Request:
```http
POST https://api.whalepass.gg/subscription
{
  "playerId": "string", 
  "battlepassId": "string" 
}
```
Response:
```http
{
  "id": "string",
  "externalPlayerId": "string", 
  "gameId": "string",
  "createdAt": "2023-10-10T16:45:33.757Z",
  "updatedAt": "2023-10-10T16:45:33.757Z"
}
```

# Incrementing A Player's Experience Points

```http
POST https://api.whalepass.gg/players/{playerId}/progress/exp
{
  "playerId": "string",
  "battlepassId": "string",
  "currentExp": 0
}
```