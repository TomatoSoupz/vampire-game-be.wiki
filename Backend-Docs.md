# Vampire Villager Game Wiki!

-   No auth needed.
-   User can only join one active game at a time.

# Entities

-   All entities should have `createdAt` & `updatedAt` fields

## Game

-   id: string
-   name: string
-   pin?: number
-   config
    -   villagers: number
    -   vampires: number
-   admin: string (User)
-   users: string[] (User)
-   doctor: string (User)
-   vampires: string (User)
-   villagers: string (User)
-   status: pending | started | ended

## Turn

-   id: string
-   day: string (DayTurn)
-   night: string (NightTurn)
-   status: started | ended

## DayTurn

-   id: string
-   votes: { [key: string]: string } (User -> User)
-   kill: string (User)
-   status: started | ended

## NightTurn

-   id: string
-   kill: string (User)
-   save: string (User)
-   status: started | ended

## User

-   id: string
-   name: string
-   games: string[] (Game)
-   score:
    -   win: number
    -   lose: number

# Endpoints

## POST /game

-   Create a game
-   Body
    `{ name: string; villagers: number; vampires: number pin?: number }`
-   Response
    `{ game: Game }`

## GET /games

-   list games
-   Query
    `{ sort?: "asc" | "desc" }`
-   Response
    `{ games: Game[] }`

## POST /game/:gameId/kick/:userId

-   admin kicks user from pending game
-   Body
    `{ message?: string }`
-   Response
    `{ success: boolean }`

## POST /game/:gameId/endTurn

-   End turn for admins
-   Body
    `{}`
-   Response
    `{ success: boolean }`

## GET /game/:gameId

-   get game details
-   Body
    `{}`
-   Response
    `{ success: boolean }`

## POST /game/:gameId/save/:userId

-   night turn vampire save
-   Body
    `{}`
-   Response
    `{ success: boolean }`

## POST /game/:gameId/join

-   user joins game
-   Body
    `{}`
-   Response
    `{ success: boolean }`

## POST /game/:gameId/vote/:userId

-   day turn vote
-   Body
    `{}`
-   Response
    `{ success: boolean }`

## POST /game/:gameId/kill/:userId

-   night turn vampire kill
-   Body
    `{}`
-   Response
    `{ success: boolean }`
