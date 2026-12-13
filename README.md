# Christmas Feud

A survey-style party game for two teams, made for a church small-group Christmas party.

## Setting up: TV and phone
The game uses two screens. The TV shows only the game board, and the host runs everything from a phone. There are two ways to run it.

### Option A: GitHub Pages (no Claude needed)
One-time setup: in this repository on GitHub, go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, and click **Save**. After a minute or two the game is live at:

**https://kyle-b-frazier.github.io/Family-Fued---Christmas-Party/**

1. **On the TV:** open that link on the computer connected to the TV, choose **This is the TV**, and click **Start the show ♪** to turn on sound and go full screen. The Christmas Feud title screen comes up with the theme music playing on a loop. The TV shows a 4-letter **game code** and a QR code.
2. **On the host's phone:** scan the QR code with the phone's camera. Or open the same link, choose **This is the host's phone**, and type the game code. The top bar turns green and says **TV … connected**.

The phone connects to the TV directly through the free [PeerJS](https://peerjs.com) service. Both devices need internet, but they don't need to be on the same Wi-Fi. It's quickest when the phone and the TV computer are on the **same Wi-Fi**: then they talk to each other directly instead of through a relay server. The TV keeps its game code if the page is reloaded, and the phone reconnects on its own. The code also stays in the corner of the board in case you need to reconnect a phone mid-game.

### Option B: the Claude link
Open the game's Claude artifact link on both screens and choose **This is the TV** or **This is the host's phone**. Both screens need to be signed in to Claude with the game owner's account. No code is needed.

The home page (the link with nothing after it) plays the theme music on a loop too, and it keeps playing on the TV's waiting screen until the host's phone connects and round 1 starts. Browsers only allow sound after a tap, so if it's silent, tap anywhere on the page (or click **Start the show ♪** on the TV).

**On either option:** double-click the TV board to leave or re-enter full screen. The phone sees every answer, and the TV only gets an answer when the host reveals it.

## How to play (host)
1. A new game opens on the **title screen**: the TV shows the Christmas Feud logo and loops the theme music (a "We Wish You a Merry Christmas" arrangement). Type the two team names in the **Name the teams** boxes right above **Start round 1** on your phone, and they show up on the TV title screen ("Shepherds vs Wise Men"). You can change them anytime in the **Teams** section. When everyone's ready, tap **Start round 1**. The music stops, and the TV announces the round with a short version of the theme while contestants come up. The short version plays at the start of every round. (**Title screen on TV** in **Game settings** brings the title screen back anytime; tapping anything in the game hides it again.)
2. **Face-off:** read the question and let the two players answer, using your own buzzers. The phone guides you through it:
   - Each time a player gives an answer that's on the board, tap it in the list. It flips open on the TV and the points go into the bank. If an answer isn't on the board, tap **Not on the board (X)**: a single X shows on the TV, but it doesn't count as a strike.
   - Only two face-off answers count, one per player. After the second (a hit or a **Not on the board**), the answer list locks and the phone asks **Who won the face-off?** You can't open more answers until you pick the winner and they choose Play or Pass. Undo unlocks it if you tapped the wrong answer.
   - When you've decided who won the face-off, tap **[team] won**. You can do this after just one answer, too, if the first player hits the top answer. The phone asks whether that team wants to **Play** or **Pass**, and then sets the playing team.
   - You can always tap **Playing** under **Teams** to set it by hand.
   - The playing team's box on the TV glows green with a **PLAYING** tag, and the phone shows "▶ [team] is playing" under the top bar.
3. When a group gives an answer on the board, tap it in the list. It flips open on the TV and the points go into the bank.
4. For a wrong answer, tap **Wrong answer (X)**. A big X shows on the TV. After three, the other group gets one guess to steal. The TV flashes **Steal!** with that group's name, and their box turns red with a **STEAL!** tag. The phone shows a red "STEAL! [team] is going for the steal" bar. If their answer is on the board, tap it and they take the bank. If not, tap **Steal missed (X)** and the playing group keeps it.
5. The phone gives out the points by itself: to the playing group when they clear the board or the steal misses, and to the other group when the steal hits. (Under **Game settings** you can still award the bank by hand.)
6. Tap **Reveal the rest** if you like: it opens the remaining answers one at a time, a couple of seconds apart, so the room can shout guesses (tap **Stop revealing** to pause). Then tap **Next question**. The TV shows the next round's screen.
7. A game is **4 rounds**: rounds 1–2 are face value, round 3 is double and round 4 (the final round) is triple. If it's tied after round 4, there's a triple-point tiebreaker. Like the TV show, the game goes straight from the last round into the lightning round, by itself, a few seconds after the points are given out. After the lightning round, **Start a new game** resets the scores and opens a new game on the title screen, with new questions. You can change the points under **Game settings**.

The **undo arrow** in the top-right corner of the phone takes back the last thing you did, and the message under the answers says what was undone, such as "Undid: revealed “Gingerbread”." Tap it again to go back further. Under **Game settings** you can also hide the question from the TV, jump to any question, edit questions, or start a new game (tap twice).

### Lightning round

The lightning round starts by itself after round 4 (or the tiebreaker). Once round 4's points are given out, the phone counts down 10 seconds (tap **Reveal the rest** first if you want the board opened), then the TV announces "[team] wins! On to the lightning round". Tap the countdown button to go right away. The winning team sends up two players, and 200 points between them wins.

1. **Player 1:** send Player 2 out of the room and tap **Start Player 1's clock** (30 seconds). The first question pops up on the TV in a big box above the answer board, and on your phone with its answers as big buttons.
2. Read the question, and tap the answer the player gives. The next question comes up right away, on the TV and the phone. Tap **Not on the board** for a miss, or **Pass** to skip: passed questions come back at the end if there's time left.
3. When all 5 are answered or the clock runs out, the TV reveals Player 1's answers one at a time, showing each question again above the board as its answer opens, with a ding for each hit and a buzzer for a miss. Nothing to tap.
4. **Player 2:** bring them back in (Player 1's answers are covered on the TV) and tap **Start Player 2's clock** (37 seconds). Same thing. If they repeat one of Player 1's answers, tap the red **Duplicate! Same as Player 1** button (or the answer itself, marked "Player 1"): the TV plays a different "try again" buzzer, flashes **Duplicate!**, and they answer again.
5. When Player 2 is done, Player 1's answers come back, Player 2's are revealed, and the **final result** goes up on the TV by itself.
6. Tap **Start a new game**. The TV goes back to the title screen with the theme music, ready for new team names and round 1.

**Pause** stops the clock if something goes wrong, and **Finish this player** ends a turn early. Undo works here too: it takes back the last answer you tapped. **Quit to a new game** at the bottom bails out of the lightning round.

### Commercial breaks

Three goofy one-minute "paid programming" ads play on the TV in every game: after rounds 2 and 4 (a few seconds after the points are given out, or as soon as you tap **Next question**), and once more about 8 seconds after the lightning round result shows. The ads take turns, with the three Drip ads spread evenly among the others: Drip (Wake up!), Joshuwa Clare Real Estate, Bethany Francis Ultrasound, Drip (Holiday drinks), Nate Schlichter Landscaping, Chloë's Critter Care, Drip (The coffee crawl), Adam Wise (Architect), then back to the start. The order carries on into the next game.

Just want to watch the commercials? Tap **Just here for the commercials?** at the bottom of the start screen (or add `#ads` to the address). That plays them on one phone or computer, one at a time or all in a row, with no second screen and no game. After round 4 the lightning round waits for the ad to finish.

Use the **Commercial break** section on the phone (between rounds and on the title screen) to play any ad yourself, or tap **Stop the ad** to cut one short. Each ad has its own narrator (a different voice, pitch and speed), using the TV computer's built-in voices (Chrome on Windows or Mac works best), and captions show what is said. The ad photos are in the `ads` folder.

In the lightning round, if a player missed a question or gave an answer that isn't on the board, the reveal shows the start of that question (✗ for not on the board, ⏱ for no answer).

Once the host's phone connects, the TV stops showing the game code at the bottom of the screen.

### How the game saves
Every tap on the phone is saved on the phone right away, so reloading the page or closing the browser picks up where you left off. The TV is only a display: it shows whatever the phone last sent, and it catches up after a reload. Each saved state is time-stamped, so the TV ignores old states sent by a forgotten tab or a second phone. If the host page is open in two tabs on the same phone, both follow the newest state. A quick double tap on **Next question** counts only once, so the round number can't skip ahead. Use a single phone as host.

## Questions
There are 47 built-in questions: 27 about Christmas and 20 that aren't, alternating so the game switches back and forth. They all have answers you can guess and argue about: the most-hated Christmas song, when the tree comes down, the one utensil you'd keep for life, the food you can't stand. Yes/no and "how much do you agree" questions were left out because they don't play well. Every answer and point value comes from a real, published US poll:
- **YouGov** (2017–2025): what makes a Christmas movie, favorite and most disliked Christmas songs, favorite Christmas movie, movies people have seen, favorite holiday drink, Christmas trees (when they go up and come down, toppers), when presents get opened, Christmas music on the radio, gifts wanted, holiday party etiquette, gift etiquette, the holiday meal, unwanted gifts, New Year's resolutions, favorite day of the year
- **YouGov** (2018–2026), the non-Christmas questions: pizza topping, the one utensil you'd keep, irritating sounds, ice cream, email sign-offs, least favorite chore, foods people can't stand, dinosaurs, potatoes, least favorite day and month, Sesame Street characters, cake, the best decade for music, hot dog toppings, boxed chocolates, Girl Scout cookies, favorite state, Thanksgiving pie, favorite season
- **Monmouth University Poll** (2017, 2022 and 2023): favorite Christmas cookie, favorite carol, favorite animated TV special
- **Pew Research Center** (2013): what people look forward to and like least, family traditions growing up
- **Lifeway Research** (2023): church Christmas events churchgoers enjoy, churches' highest-attendance day
- **American Psychological Association / Harris Poll** (November 2023): holiday stress

On polls where people could pick several answers, or where many people had no answer, the percentages were scaled so the board adds up to about 100. Sources aren't shown in the game. Each question's poll, link and original percentages are kept in `index.html`, in the `DEF` list.

Click **Edit questions** to change them. Put each question on its own line, then one answer per line as `answer | points`, with a blank line between questions. A line starting with `Source:` is kept as a note and isn't shown. Your edits are saved in that browser.

## Credits

The wrong-answer buzzer is "buzzer.wav" by guitarguy1985 (https://freesound.org/s/54047/) and the answer-reveal chime is "chime.wav" by hypocore (https://freesound.org/s/164088/), both on Freesound and released into the public domain under CC0. The other sounds are made in the browser, including the intro, which is an original arrangement of the public-domain carol "We Wish You a Merry Christmas."
