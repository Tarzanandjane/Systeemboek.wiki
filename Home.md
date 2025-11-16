Welcome to the Systeemboek wiki!


# Symmetric Relay Structuur

| Bod  | Betekenis                  |
|------|----------------------------|
| 3♠   | Vraagt naar controles      |
| 3NT  | 3+ controles               |
| 4♣   | 4 controles (Super Positive) |
| 4♦   | 5+ controles               |



# Symmetric Relay System Rules

## Principles
1. All relays are symmetric; both players use the same bid meanings.
2. Relay bids are forcing and do not show a suit.
3. Responses show hand shape or strength relative to the relay.

## Example Sequence
| Bid | Meaning |
|-----|---------|
| 1♣  | Opening, any shape |
| 1♦  | Relay bid, asking for majors |
| 1♥  | Responder shows 5+ hearts |
| 2♣  | Next relay for further shape clarification |

## Notes
- System is symmetric: either partner can initiate relays.
- Avoids miscommunication through fixed bid meanings.



# Symmetric Relay Bridge Bidding System

This repository documents a symmetric relay bidding system for contract bridge.

## Overview
- Symmetric relay: Partners use a structured sequence of bids to show hand features.
- Each bid has a defined meaning; the system is designed to avoid ambiguity.
- The system works for both opener and responder, maintaining symmetry.

## Contents
- Detailed bidding rules (`docs/bidding-system.md`)
- Example hands and sequences (`docs/examples.md`)
- Optional Python simulation (`src/`)
- Flowcharts (`diagrams/`)

## Example





| 1♣  | Opening, any shape |
| 1♦  | Relay bid, asking for majors |
| 1♥  | Responder shows 5+ hearts |
| 2♣  | Next relay for further shape clarification |


## Verder na 1♣-1♦
1♥    &nbsp;&nbsp;&nbsp;&nbsp;Relay (19+ HCP)<br>
&nbsp;&nbsp;&nbsp;&nbsp;1♠


| Sequence | Meaning |
|----------|---------|
| 1♣ – 1♦  | Negative response |
| 1NT – 2♣ | Stayman |
| 1♥ – 3♥  | Invitational raise |

| Opener | Responder | Opener | Responder | Meaning                   |
|--------|-----------|--------|-----------|---------------------------|
| 1NT    | 2♣        | 2♦     | —         | Stayman                   |
| 1NT    | 2♦        | 2♥     | —         | Transfer to ♥             |
| 1NT    | 2♥        | 2♠     | —         | Transfer to ♠             |