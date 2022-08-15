# Vampire Villager Game Wiki!

- No auth needed.
- User can only join one active game at a time.

# Entities
- All entities should have `createdAt` & `updatedAt` fields

## Game
- id: string
- name: string
- pin?: number
- config
  - villagers: number
  - vampires: number
- admin: string (User)
- users: string[] (User)
- doctor: string (User)
- vampires: string (User)
- villagers: string (User)
- status: pending | started | ended

## Turn
- id: string
- day: string (DayTurn)
- night: string (NightTurn)
- status: started | ended

## DayTurn
- id: string
- votes: { [key: string]: string } (User -> User)
- kill: string (User)
- status: started | ended

## NightTurn
- id: string
- kill: string (User)
- save: string (User)
- status: started | ended

## User
- id: string
- name: string
- games: string[] (Game)
- score:
  - win: number
  - lose: number

# Endpoints

## POST /game
- create a game

## GET /games 
- list games

## POST /game/:gameId/kick/:userId 
- admin kicks user from pending game

## POST /game/:id/endTurn 
- End turn for admins

## GET /game/:id 
- get game details

## POST /game/:id/save 
- night turn vampire save

## POST /game/:id/join 
- user joins game

## POST /game/:id/vote 
- day turn vote

## POST /game/:id/kill 
- night turn vampire kill