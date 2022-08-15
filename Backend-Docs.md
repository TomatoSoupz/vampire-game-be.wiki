# Vampire Villager Game Wiki!

- No auth needed.
- User can only join one active game at a time.

# Entities

## Game
- id: string
- name: string
- admin: string (User)
- users: string[] (User)
- doctor: string (User)
- vampires: string (User)
- villagers: string (User)
- status: pending | started | ended
- turns: string[] (Turn)

## Turn
- id: string
- day: string (DayTurn)
- night: string (NightTurn)

## DayTurn
- id: string
- votes: {[key: string]: string} (User -> User)
- kill: string (User)

## NightTurn
- id: string
- kill: string (User)
- save: string (User)

## User
- id: string
- name: string
- games: string[] (Game)
- score:
  - win: number
  - lose: number

