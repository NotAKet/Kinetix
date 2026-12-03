# Kinetix

I've added:
Voice channels

Core: Core has a new Voice category with #lounge, #gaming-room and #chill-room.
Your own: you can add voice channels to any server with the 🔊 button next to a category or in the channel list. Imported Discord templates now bring their voice channels too.
Joining: click a voice channel to join. The people inside are listed under it, with a green ring around whoever is talking.
Controls: a bar above your name shows Mute, Deafen and Leave. You can keep chatting in text channels while connected.
Capacity: up to 8 people per voice channel.

Calls

Open a direct message and press 📞 to ring that person. They get an Accept/Decline card, and either side hears a ringtone.
Calls time out after 45 seconds with "No answer". They also report "Declined" and "On another call".

Online statuses

Everyone shows as Online, Away, Do not disturb or Offline, live, with a colored dot on avatars, in the member list, in Friends and in your direct messages.
Click your own avatar at the bottom of the channel list to switch status. You can also use the profile editor, where "Idle" is now called Away.
You go Away automatically after 5 minutes of no activity or a minute in a background tab.
Invisible shows you as offline to everyone else.
Do not disturb hides message and friend-request pop-ups and mutes incoming ringtones.

Limits and risks

Audio: it connects directly between people. I only used Google's free connection helpers, so people behind strict networks (some school, work or mobile connections) may not be able to connect. Fixing that needs a paid relay service.
Not tested: the call setup runs through Supabase's private Realtime channels, which I couldn't test here. If voice or statuses do nothing, tell me and I'll check what Supabase reports.
Privacy: only server members can see who's in a voice channel, and call signals only go to the person being called. I checked how this behaves for blocked and banned users in the rules, not in practice.
Voice needs https and mic permission: the browser will ask the first time.
Android: I updated the Android build so the mic works there too. Re-host the updated file, and re-push the Android repo.
