# Euchre Project — EECS 280 Project 3

Play Euchre, the Midwest's favorite trick-taking card game, right in your terminal, with any mix of human and computer players.

Euchre is a four-player game played in two teams of two. Each hand, one suit becomes **trump**, and teams compete to win the most of five tricks. The first team to 10 points wins. The full rules are under [How to Play](#how-to-play).

## Table of Contents

- [Quickstart Guide](#quickstart-guide)
  - [Requirements](#requirements)
  - [Building the Project](#building-the-project)
  - [Running the Project](#running-the-project)
- [Usage Examples](#usage-examples)
- [How to Play](#how-to-play)
  - [Euchre Basics](#euchre-basics)
  - [Playing a Turn as a Human](#playing-a-turn-as-a-human)
- [Feature Highlight: Automated Players](#feature-highlight-automated-players)
- [Architecture](#architecture)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Why Does This Project Exist?](#why-does-this-project-exist)

## Quickstart Guide

### Requirements

Before building the project, make sure you have:

- A C++ compiler (such as `g++`)
- `make`
- Git
- A terminal or command-line environment

### Building the Project

Clone the repository and change into the newly created directory:

```bash
git clone https://github.com/ammarateya/p3-euchre
cd p3-euchre
```

Build the project using the included Makefile:

```bash
make clean
make
```

### Running the Project

The program takes the pack file, shuffle setting, winning score, and each player's name and type:

```bash
./euchre.exe [pack] [shuffle] [points] \
  [p1] [p1_type] \
  [p2] [p2_type] \
  [p3] [p3_type] \
  [p4] [p4_type]
```

#### Arguments

- **`[pack]`**: The deck file to use. `pack.in`, included in the repository, lists the 24 cards in order.
- **`[shuffle]`**: `shuffle` to shuffle the deck, or `noshuffle` to deal in file order
- **`[points]`**: The number of points needed to win (10 is standard)
- **`[p1]` through `[p4]`**: Each player's in-game name
- **`[p1_type]` through `[p4_type]`**: Each player's type, either `Human` or `Simple` (a bot)

Players 1 and 3 are teammates, and players 2 and 4 are teammates.

## Usage Examples

### One Human Player and Three Bots

Start a game with one human player named Jack and three `Simple` bots:

```bash
./euchre.exe pack.in shuffle 10 \
  Jack Human \
  Luke Simple \
  John Simple \
  James Simple
```

### Four Human Players

Start a game with four human players sharing one terminal:

```bash
./euchre.exe pack.in shuffle 10 \
  Jack Human \
  Luke Human \
  John Human \
  James Human
```

## How to Play

### Euchre Basics

**The deck.** Euchre uses 24 cards: the 9, 10, J, Q, K, and A of each suit. Each player is dealt five cards.

**Choosing trump.** After the deal, the top card of the remaining deck is turned face up. This card is the **upcard**.

- **Round 1:** Going around the table, each player either *orders up* the upcard's suit as trump or passes. If someone orders up, the dealer adds the upcard to their hand and discards one card.
- **Round 2:** If everyone passes, players may name any *other* suit as trump, or pass. If it gets back to the dealer, the dealer must pick a suit (this is called "stick the dealer").

**Card ranking.** Trump cards beat every non-trump card. Within trump, the order is:

1. **Right bower:** the jack of the trump suit
2. **Left bower:** the jack of the other suit of the same color, which counts as a trump card
3. A, K, Q, 10, 9 of trump

**Playing tricks.** The player to the dealer's left leads the first trick, and the winner of each trick leads the next one. You must follow the led suit if you can. If you can't, you may play any card. The highest trump wins the trick. If no trump was played, the highest card of the led suit wins.

**Scoring.** The team that chose trump needs to win at least 3 of the 5 tricks:

| Result | Points |
| --- | --- |
| Trump-calling team wins 3 or 4 tricks | 1 point |
| Trump-calling team wins all 5 tricks (a "march") | 2 points |
| Other team wins 3 or more tricks (the callers are "euchred") | 2 points to the other team |

### Playing a Turn as a Human

The game prints every play to the terminal. When it is your turn, it lists your hand with an index in brackets, then asks you to type one:

- **Discarding (as dealer):** Type a card's index to discard it, or `-1` to discard the upcard itself.
- **Playing a card:** Type the index of the card you want to play. Remember to follow the led suit if you can.
- **Calling trump:** Type the name of a suit to call it as trump, or `pass`.

Bot plays appear automatically, such as `King of Clubs led by Luke`.

<img src="gameplay.gif" alt="Terminal session: Jack deals and the Nine of Hearts is turned up. Luke orders up Hearts. Jack's hand is listed as indexes 0 to 4, and Jack types 0 to discard the Ten of Diamonds. The three bots then play King, Ace, and Ten of Clubs, and the game asks Jack to select a card." width="900" />

*A human turn: Jack discards as dealer, then is asked to play to the first trick.*

## Feature Highlight: Automated Players

The `Simple` player is a computer-controlled player that can fill any seat at the table. Bots let you practice alone, fill out a short-handed group, or watch four bots play each other to learn the game.

A `Simple` player makes four decisions using fixed rules, shown in Figure 1: calling trump, discarding, leading, and following. In every rule, the bot counts the left bower as trump rather than as its printed suit, so it never fails to follow trump when it holds the left bower.

<img src="simple_player_logic.png" alt="Decision trees for the Simple player. Call trump: in round 1, order up the upcard suit if holding 2 or more face cards of it, otherwise pass; in round 2, the dealer orders up the next suit, and other players order it up if holding 1 or more face cards of it, otherwise pass. Discard: add the upcard, then discard the lowest card. Lead: lead the highest non-trump card, or the highest trump if every card is trump. Follow: play the highest card of the led suit if possible, otherwise the lowest card in hand." width="100%" />

*Figure 1: How the `Simple` player makes each decision. Click the image to view it full size.*

## Architecture

<img src="architecture_diagram.png" alt="Architecture diagram: main() creates Game. Game shuffles and deals from Pack, creates four Players, and compares Cards to score tricks. Pack holds 24 Cards, each Player holds up to 5 Cards, and HumanPlayer and SimplePlayer are subclasses of Player." width="100%" />

*Figure 2: How the project's classes relate.*

### Where to Make Changes

| If you want to change… | Look in |
| --- | --- |
| Command-line arguments or game setup | `main()` in `euchre.cpp` |
| Turn order, dealer rotation, scoring, or when the game ends | `Game` in `euchre.cpp` |
| How cards are read from the deck file, shuffled, or dealt | `Pack.cpp` |
| Card ranking, trump, or bower rules | `Card.cpp` |
| Bot strategy | `SimplePlayer` in `Player.cpp` |
| What a human sees or types | `HumanPlayer` in `Player.cpp` |

## Frequently Asked Questions

### What do I type on my turn?

The index of a card in your hand, shown in brackets, such as `[2] Jack of Clubs`. When discarding as dealer, you can also type `-1` to discard the upcard. When calling trump, type a suit name or `pass`. See [Playing a Turn as a Human](#playing-a-turn-as-a-human).

### Do I need four human players to play?

No. You can use any combination of human and `Simple` players, including:

- Four human players
- One human player and three bots
- Two human players and two bots
- Four bots

A four-bot game is useful for reading through a full game's history to learn the rules.

### Where does `pack.in` come from?

It is included in the repository. It lists the 24 cards in the order they are dealt when shuffling is off. You can edit it, or make your own deck file, to set up specific hands.

### What is the purpose of the shuffle argument?

`noshuffle` deals the cards in the order they appear in the pack file. Developers use it while debugging so that every run deals the same hands, which makes behavior easy to reproduce and trace.

### Why does the program accept an input deck?

A custom deck lets developers set up specific game states. For example, you can test:

- Trump selection
- Bower behavior
- Following suit
- Trick resolution
- Scoring
- Dealer rotation

## Why Does This Project Exist?

This program is the third of five projects in **EECS 280: Programming and Introductory Data Structures**. It provides a fun, interactive way to play Euchre without physical cards while demonstrating object-oriented programming, polymorphism, and data abstraction in C++.
