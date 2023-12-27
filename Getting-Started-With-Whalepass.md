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



## Enrolling A Player for your game

Request:
```http
POST https://api.whalepass.gg/enrollments
{
  "playerId": "string", 
  "gameId": "string" 
}
```
Expected Response:
```http
{
  "id": "string",
  "externalPlayerId": "string",
  "gameId": "string",
  "userId": "string",
  "accountConnected": true,
  "createdAt": "2023-12-26T13:05:17.428Z",
  "updatedAt": "2023-12-26T13:05:17.428Z"
}
```

# Incrementing A Player's Experience Points

This endpoint doesn't accept battlepassId in the request body anymore.
It will work for the ACTIVE Battlepass of the game in the request body.

To test specific DRAFT Battlepass, add X-Battlepass-Id header to request

Request:
```http
POST https://api.whalepass.gg/players/{playerId}/progress/exp
{
  "gameId": "string",
  "additionalExp": 0
}
```

> Expected response: 200 OK

# Completing A Challenge For A Player

This endpoint doesn't accept battlepassId in the request body anymore.
It will work for the ACTIVE Battlepass of the game in the request body.

To test specific DRAFT Battlepass, add X-Battlepass-Id header to request

Request:
```http
POST https://api.whalepass.gg/players/{playerId}/progress/challenge
{
  "gameId": "string",
  "challengeId": "string"
}
```

> Expected response: 200 OK

# Completing a Game Action For A Player

Called when player completes a specific game action to update experience point
To test specific DRAFT Battlepass, add X-Battlepass-Id header to request

Request:
```http
POST https://api.whalepass.gg/players/{playerId}/progress/action
{
  "gameId": "string",
  "actionId": "string"
}
```

Expected Response:
```http
{
  "playerBattlepassProgress": {
    "id": "string",
    "playerId": "string",
    "battlepassId": "string",
    "currentExp": 0,
    "lastCompletedLevel": 0,
    "completedLevels": [
      0
    ],
    "completedChallenges": [
      "string"
    ],
    "createdAt": "2023-12-27T09:53:34.155Z",
    "updatedAt": "2023-12-27T09:53:34.155Z"
  },
  "completedLevels": [
    {
      "id": "string",
      "battlepassId": "string",
      "level": 0,
      "expRequired": 0,
      "status": true,
      "freeTierRewards": [
        {
          "id": "string",
          "gameId": "string",
          "battlepassId": "string",
          "tokenId": "string",
          "amount": 0,
          "amountInDecimal": 0,
          "createdAt": "2023-12-27T09:53:34.155Z",
          "updatedAt": "2023-12-27T09:53:34.155Z"
        }
      ],
      "premiumTierRewards": [
        {
          "id": "string",
          "gameId": "string",
          "battlepassId": "string",
          "tokenId": "string",
          "amount": 0,
          "amountInDecimal": 0,
          "createdAt": "2023-12-27T09:53:34.155Z",
          "updatedAt": "2023-12-27T09:53:34.155Z"
        }
      ]
    }
  ]
}
```

# Getting Player's Progress

Request:
```http
GET https://api.whalepass.gg/players/{playerId}/progress?battlepassId={battlepassId}
```

Expected Response:
```http
{
  "player": {
    "id": "string",
    "externalPlayerId": "string",
    "gameId": "string",
    "createdAt": "2023-10-11T18:05:29.609Z",
    "updatedAt": "2023-10-11T18:05:29.610Z"
  },
  "battlepassProgress": [
    {
      "battlepassId": "string",
      "currentExp": 0,
      "lastCompletedLevel": 0,
      "levels": [
        {
          "id": "string",
          "battlepassId": "string",
          "level": 0,
          "expRequired": 0,
          "status": true,
          "freeTierRewards": [
            {
              "id": "string",
              "gameId": "string",
              "battlepassId": "string",
              "tokenId": "string",
              "amount": 0,
              "amountInDecimal": 0,
              "createdAt": "2023-10-11T18:05:29.610Z",
              "updatedAt": "2023-10-11T18:05:29.610Z"
            }
          ],
          "premiumTierRewards": [
            {
              "id": "string",
              "gameId": "string",
              "battlepassId": "string",
              "tokenId": "string",
              "amount": 0,
              "amountInDecimal": 0,
              "createdAt": "2023-10-11T18:05:29.610Z",
              "updatedAt": "2023-10-11T18:05:29.610Z"
            }
          ],
          "completed": true
        }
      ],
      "challenges": [
        {
          "id": "string",
          "battlepassId": "string",
          "name": "string",
          "startDate": "2023-10-11T18:05:29.610Z",
          "endDate": "2023-10-11T18:05:29.610Z",
          "status": true,
          "premium": true,
          "rewards": [
            {
              "id": "string",
              "gameId": "string",
              "battlepassId": "string",
              "tokenId": "string",
              "amount": 0,
              "amountInDecimal": 0,
              "createdAt": "2023-10-11T18:05:29.610Z",
              "updatedAt": "2023-10-11T18:05:29.610Z"
            }
          ],
          "completed": true
        }
      ]
    }
  ]
}
```

# Getting Player Progress by Player Ids Search

Request:
```http
GET https://api.whalepass.gg/players/progress
{
  "playerIds": ["string"],
  "battlepassId": "string"
}
```

Expected Response:
```http
{
  "progressList": [
    {
      "player": {
        "id": "string",
        "externalPlayerId": "string",
        "gameId": "string",
        "createdAt": "2023-10-17T16:33:28.271Z",
        "updatedAt": "2023-10-17T16:33:28.271Z"
      },
      "battlepassProgress": [
        {
          "battlepassId": "string",
          "currentExp": 0,
          "lastCompletedLevel": 0,
          "levels": [
            {
              "id": "string",
              "battlepassId": "string",
              "level": 0,
              "expRequired": 0,
              "active": true,
              "freeTierRewards": [
                {
                  "id": "string",
                  "gameId": "string",
                  "battlepassId": "string",
                  "tokenId": "string",
                  "amount": 0,
                  "amountInDecimal": 0,
                  "createdAt": "2023-10-17T16:33:28.271Z",
                  "updatedAt": "2023-10-17T16:33:28.271Z"
                }
              ],
              "premiumTierRewards": [
                {
                  "id": "string",
                  "gameId": "string",
                  "battlepassId": "string",
                  "tokenId": "string",
                  "amount": 0,
                  "amountInDecimal": 0,
                  "createdAt": "2023-10-17T16:33:28.271Z",
                  "updatedAt": "2023-10-17T16:33:28.271Z"
                }
              ],
              "completed": true
            }
          ],
          "challenges": [
            {
              "id": "string",
              "battlepassId": "string",
              "name": "string",
              "startDate": "2023-10-17T16:33:28.271Z",
              "endDate": "2023-10-17T16:33:28.271Z",
              "active": true,
              "premium": true,
              "rewards": [
                {
                  "id": "string",
                  "gameId": "string",
                  "battlepassId": "string",
                  "tokenId": "string",
                  "amount": 0,
                  "amountInDecimal": 0,
                  "createdAt": "2023-10-17T16:33:28.271Z",
                  "updatedAt": "2023-10-17T16:33:28.271Z"
                }
              ],
              "completed": true
            }
          ]
        }
      ]
    }
  ]
}
```

# Getting A Battlepass with Levels, Challenges and Rewards

Request:
```http
GET https://api.whalepass.gg/battlepass/{battlepassId}?includeLevels=true&includeChallenges=true
```

Request Parameters:
```http
includeLevels: default false
includeChallenges: default false
```

Expected Response:
```http
{
  "id": "string",
  "gameId": "string",
  "organizationId": "string",
  "name": "string",
  "noTimeLimit": true,
  "premiumPrice": 0,
  "startDate": "2023-10-26T09:33:23.970Z",
  "endDate": "2023-10-26T09:33:23.970Z",
  "challenges": [
    {
      "id": "string",
      "battlepassId": "string",
      "name": "string",
      "startDate": "2023-10-26T09:33:23.970Z",
      "endDate": "2023-10-26T09:33:23.970Z",
      "active": true,
      "premium": true,
      "rewards": [
        {
          "id": "string",
          "gameId": "string",
          "battlepassId": "string",
          "name": "string",
          "amount": 0,
          "amountInDecimal": 0
        }
      ]
    }
  ],
  "levels": [
    {
      "id": "string",
      "battlepassId": "string",
      "level": 0,
      "expRequired": 0,
      "active": true,
      "freeTierRewards": [
        {
          "id": "string",
          "gameId": "string",
          "battlepassId": "string",
          "name": "string",
          "amount": 0,
          "amountInDecimal": 0
        }
      ],
      "premiumTierRewards": [
        {
          "id": "string",
          "gameId": "string",
          "battlepassId": "string",
          "name": "string",
          "amount": 0,
          "amountInDecimal": 0
        }
      ]
    }
  ]
}
```

# Getting A Redirection Link for Player Whalepass Account Connection

Request:
```http
GET https://api.whalepass.gg/players/{playerId}/redirect?battlepassId={battlepassId}
```

Expected Response:
```http
{
  "redirectionLink": "string"
}
```