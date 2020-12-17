Today (December 10th, 2020) I had 3 individuals playtest my map (which, at the time of testing, was fully greyboxed and had all planned entities in place) in order to find out what kinds of changes would be good to make before moving on to the final steps of the project, texturing and lighting.

On this page, I will first present the results of each of the 3 playtests, and then I will summarize my thoughts on what needs to change based on the feedback I received from each.

(Note: For privacy purposes, I've censored the names of each of my playtesters.)

# Playtest 1
![playtest form 1](https://github.com/CharAznable1138/Outpost-Zeta-A-Quake-Singleplayer-Map/blob/main/images/playtest%20form%201.PNG?raw=true)

# Playtest 2
![playtest form 2](https://github.com/CharAznable1138/Outpost-Zeta-A-Quake-Singleplayer-Map/blob/main/images/playtest%20form%202.PNG?raw=true)

# Playtest 3
![playtest form 3](https://github.com/CharAznable1138/Outpost-Zeta-A-Quake-Singleplayer-Map/blob/main/images/playtest%20form%203.PNG?raw=true)

# Summary

As you can see, the common theme among all of my playtesters seems to be that, while they found the design of my level interesting, they didn't care for the high difficulty, and each of them cited a lack of item pickups as a major contributing factor to this high difficulty.

As such, an obvious takeaway would be to add more pickups, particularly in the realm of health (though I'd still like to be cautious of adding too many, as I don't want to go to the opposite extreme and make the level too easy).

Another less obvious, but I think still important, takeaway is that my first major secret area, the Warden's Office, may be a little *too* secret. Not one of my playtesters discovered the hidden shootable wall just before the elevator, which reveals a button which opens the door to the Warden's Office.

As retrieving the Silver Key from this secret area is the only way to access my second major secret area, the Observatory (Ground Floor), I think it would be worth while to make this secret stand out more so it will be easier to find (though, as in the previous takeaway, I wouldn't want to go too far in the opposite direction and make it stand out like a sore thumb).

# Takeaways

* Add more item pickups, especially health pickups.
* Make the method of entry to the Warden's Office stand out more, as accessing this area is the only way to access the second major secret area
* Add sounds to the cardboard box doors in the opening Storage area

---

As I write this page, it is December 17th, 2020, and I've just conducted a 2nd playtesting session, this time with my map fully lit & textured and with 4 playtesters instead of 3. 

As with last session, I've once again censored all playtesters' names for privacy purposes, though I'll let you know that 3 of them are the same 3 from last session.

Also as with last session, I will once again be first showing the raw survey results, then summarizing the feedback overall, then finally laying out my main takeaways for what needs to be iterated on next.

# Playtest 1
![playtest form 1 (session 2)](https://github.com/CharAznable1138/Outpost-Zeta-A-Quake-Singleplayer-Map/blob/main/images/playtest%20form%201%20(session%202).PNG?raw=true)

# Playtest 2
![playtest form 2 (session 2)](https://github.com/CharAznable1138/Outpost-Zeta-A-Quake-Singleplayer-Map/blob/main/images/playtest%20form%202%20(session%202).PNG?raw=true)

# Playtest 3
![playtest form 3 (session 2)](https://github.com/CharAznable1138/Outpost-Zeta-A-Quake-Singleplayer-Map/blob/main/images/playtest%20form%203%20(session%202).PNG?raw=true)

# Playtest 4
![playtest form 4 (session 2)](https://github.com/CharAznable1138/Outpost-Zeta-A-Quake-Singleplayer-Map/blob/main/images/playtest%20form%204%20(session%202).PNG?raw=true)

# Summary

Results were overwhelmingly positive, moreso than I expected. All 4 respondees gave full-star ratings (10/10, 5/5) across the board and the only thing even approaching a criticism I got was that one of the playtesters still felt there weren't quite as many ammo pickups as there should've been.

In addition, the problem of the secret area I was having during the last playtest session seems to have been resolved. I had hoped the secret's location would be more apparent due to two factors, and it seems they worked. Firstly, I added a trigger_multiple to the secret doorway that says "This door opens nearby...", cluing the player in that it is indeed a secret door and not just a broken door or a wall. Secondly, I made sure the wall that hides the secret button that opens the door is a slightly different texture from its surrounding walls to make it stand out more (though hopefully not like a sore thumb).

One more issue worth nothing, although it wasn't noted in the written responses, is that one my playtesters verbalized that the map seemed too dark, and I know exactly why: it's because the map was lit in gamma 0.7 (Brightness bar about 3 ticks above the default) when I should've lit it in gamma 1 (Brightness bar at default setting). I previously thought I was going to have to leave the map in this regrettable state due to time constraints, but new circumstances have arisen which suggest I may have more time to keep iterating on this map after all. As such, I will definitely be fixing the lighting before final release.

# Takeaway(s)

* Add more ammo pickups. Health pickups seem to be okay now, this time the main problem was ammo. Also don't go too crazy with adding more, since only one playtester had a problem with it it's probably okay to only add a few more.
* Fix the lights so that they achieve the intended lighting level at gamma 1 rather than gamma 0.7