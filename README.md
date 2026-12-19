# ComfyUI-2-or-3-Step-AceStep_YuE2
A 2-Step / 3 Step dual workflow for Music Generation with both AceStep and YuE2
## A 2-Step / 3 Step dual workflow for Music Generation with both AceStep and YuE2 with high variance, and high quality
## Recommended to have at least 16GB VRAM for this workflow

I have done much experimenting with both AceStep and Yue2 models, and found that each had a quality the other lacked. To fix this, i created this workflow.

AceStep provides the initial melody and base track, as it seems to have a more dynamic range when generating

As AceStep tends to have a much more compressed sound, the song then goes through either 1 or 2 YuE2 passes to increase the quality of the final output

The only consequence is that this takes this takes (at least on a 4060Ti 16GB) about 1.5-2 minutes for every minute of audio in the final output

## All of the below notes are also included in a text-node in the workflow
## There is also a simplified guide in purple for those unsure of what to tweak when starting out

# Three-Step Music Generator
## AceStep v1.5 XL SFT BF16 -> YuE2 Cover -> YuE2 Cover



# Green Nodes - Prompts

## - **AceStep Lyrics**
 - descriptors can optionally be used in section titles, eg. "[Chorus - harsh vocals, distorted guitar, fast drums]" in this first Ace Step. Keep in mind this may increase the number of tries to get a good output. Otherwise, use the same lyrics as the YuE2 prompt.

Recommended would be to use the same lyrics as YuE2, without the descriptors, and copy and paste, but I left the option open for different prompts per model for lyrics.

## - **YuE2 Lyrics**
 - Use the same lyrics, but without descriptors in the section titles, eg. "[Chorus]".

## - **Style**
 - same will be used for all steps.

## - **SongTitle** - adds a title to the end of the filename

# Blue Nodes - Melody & Pace

## - **TextEncode**
**Main settings to change**
 - **bpm** - song pacing/speed
 - **timesignature** - beats per bar
 - **language** - this should match the language of the lyrics
 - **keyscale** - the musical key the song will be in

**Typically leave alone**
 - **generate_audio_codes** - default value is true
 - **cfg_scale** - default value is **5.0**
 - **temperature** - default value is **0.9**
 - **top_p** - default value is **1**
 - **top_k** - default value is **0**
 - **min_p** - default value is **0**

## - **Song Duration**
 - **value** - song length in seconds - recommended max is approx 330 seconds (5½ minutes) for 16GB VRAM

This will be the main influence on song length, you can leave the YuE2 models set to 600 seconds max to avoid cutting the song off

It will work when at higher values, but generation time increases massively due to offloading to regular RAM

## - **Seed**
 - Typically this will be randomise for easy multi-generation, or fixed when testing variations

## - **Save Audio**
 - **Filename** - Recommended to keep the minimum here to %Seed.Value% %SongTitle.value%

# Red Nodes - Models & Sampler/Scheduler

## **Settings to consider tweaking if you are experienced**
 - **cfg** - default is **5**
 - **sampler** - default is **er_sde**
 - **scheduler** - default is **linear_quadratic**

Euler+Simple can also be used, but I have found this to be more likely to sing the section descriptors

# Yellow Nodes - Intermediary Audio Output
 - Typically bypassed. This can be enabled if you want to generate an audio file to check the composition of the AceStep pass as it generates, or to get a preview before the final result - keep in mind this is typically much lower quality than the final output

# TLDR:
## Edit Green Nodes with your Lyrics, Style and Title.
## Optionally, Edit Blue Nodes to change bpm, key, time sig, song duration, language. Leave the rest alone unless you know what it means.
## Leave Red Nodes alone unless you know what everything means.
