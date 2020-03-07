# Audio Bible

## Description of the music and audio style

### Music Style
Music will be not energetic and calmed while navigating through the map, we will use an ambient music depending on the zone the player is. 
Closer to a city: Sounds of city movement, workers, construction, voices.
In the middle of the map: Sound of the wind, birds, an ambient music.
Closer to the sea: Sounds of sea waves along with the ambient sounds.
Music will intensify and get more energetic when we get into battle.Depending on the religion the player is facing the song will be different. For example, if he is into battle against the vikings we will be playing a song that feels like viking battle and remains the player to the vikings.
There will be three different songs for battle: 
	·Catholic battle.
·Greek battle.
·Vikings battle. 
We will take the music from Open sources online, or we can extract it from an RTS BSO that fits.
Implementation: Music will be a cross-fade parameter. We can add some ambient sound and fx combined with music in certain situations.

### Sound design
The game sound will be medieval because is the style that fits better in our game. Taking as a reference games such as Age of Empires or Age of Mythology.

### Interaction
For different actions in the game there will be fx. For example, if the player starts constructing, with his interaction with the UI, obtaining different points.

### Enemies
The different music between a battle and another will be depending on what religion is facing the player. For example, if he is fighting the viking, viking battle music will be sounding. The music will be playing along different FX sounding during the battle of the different troops that are in it.

### Sound FX
There will be many different sound FX, depending on what the player is doing or what he is interacting with.
In our case the player will have no sound, only if he is going to battle his troops will have the sound of moving and fighting.

The game will not have dynamic sound, since it is an RTS there will be transitions of music between calmed situations and battles or the player moving through different parts of the map.

## Technical and management parametres

###Technology

In our case since we’re not making the music,so we won’t be using any music production program ,the important thing is to use the same format and names. Format will be “.ogg” for the music and “.wav” FX.
The name we will use is for music is music_situation.ogg, according to the situation the player is in. For example: music_BattleGreeks.ogg, music_OpenField.ogg.
For fx will be fx_situation.wav. For example: fx_ChaoticPoints.wav, fx_BuildingChurch.wav, fx_MynotaurAttack.wav.
For the UI we will make a different nomenclature to not have the in-game sounds mixed with it.We will use fxUI_SaveButton.wav, fxUI_ClosingMenu.wav.

### Audio Channels

For now we won’t need more than 5 layers for the audio since our game won’t be very dynamic.

Layer 0 Ambient sound/Music: In this layer we will work on the transition between different parts of the map and the battles situations. Playing and stopping each music for the differents situations/ubications. When the player travels the first track will fade out while a new track fades in.

Layer 1 Sound traveling: If possible, when the player is moving across the map we will try to recreate the sound of a 3D environment using the song of the place the player is in, and in this layer the song of the place he is close to in a lower volume to recreate this sensation.The sound can travel through a four-speaker system, complete with a parameter list defining each sound’s path and travelling speed.

Layer 2 FX: The FX’s and sounds that will complement the ambient sound. Such as building, obtaining points...

Layer 3 Player actions and NPC’s: Tracks related to the troops, civilians, monsters and combat. Including UI and destruction sounds.

Layer 4 Game Events: Music that plays when there’s a combat or an special event.

### Implementation

We will not produce the audio and we will implement it directly to the code to control when every FX/Music plays.

## Design production Checklist

### Personal Continuity/Quality:There will be one Audio director in the group. Working with the designers to implement correctly the audio in every part of the game, the code members to implement it in the code and the UI manager to get the correct audio sounds for the UI system

