
# Overview

This extension supports [**SponsorBlock**](https://sponsor.ajay.app/) starting from version 251213.  

Using SponsorBlock's chapter feature, you can skip sponsors and other segment types, such as *intro* or *outro*, in YouTube videos.  
These chapters are contributed by viewers through SponsorBlock-enabled browsers or other compatible applications.  
(If a video has no submitted chapters, this method of skipping is not available for that video.)  

These sponsored or promotional segments are part of the original video content.  
If a video already contains its own chapters, they will be partially overwritten by SponsorBlock chapters.  

SponsorBlock provides various categories in addition to *sponsor*.  
Below is a complex chapter example ([page](https://www.youtube.com/watch?v=4Y4w5OspCDs#requiredSegment=8b288d470b4f8229e478825c2d21070e6bbdb9bc0f03d8ec12879b86d512a7b67)):  

![2025-12-21_04h15_00](https://github.com/user-attachments/assets/b07802a9-6f30-4604-85da-c9271b311eef)

SponsorBlock chapters have the prefix "<SB" in their titles, which is added by this yt-dlp extension.  

# Categories

Available categories (See [the SponsorBlock Guidelines](https://wiki.sponsor.ajay.app/w/Guidelines)) :
|Category (SponsorBlock)|Category (`yt-dlp`)|Chapter Title (`yt-dlp Extension`)|
| ---- | ---- | ---- |
|[`Highlight`](https://wiki.sponsor.ajay.app/w/Highlight)|**`poi_highlight`**|`<SB-Highlight>`|
|[`Sponsor`](https://wiki.sponsor.ajay.app/w/Sponsor)|**`sponsor`**|`<SB/Sponsor>`|
|[`Interaction Reminder (Subscribe)`](https://wiki.sponsor.ajay.app/w/Interaction_Reminder_(Subscribe))|**`interaction`**|`<SB/Interaction Reminder>`|
|[`Unpaid/Self Promotion`](https://wiki.sponsor.ajay.app/w/Unpaid/Self_Promotion)|**`selfpromo`**|`<SB/Unpaid/Self Promotion>`|
|[`Tangents/Jokes`](https://wiki.sponsor.ajay.app/w/Tangents/Jokes)|**`filler`**|`<SB/Filler Tangent>`|
|[`Hook/Greetings`](https://wiki.sponsor.ajay.app/w/Hook/Greetings)|**`hook`**|`<SB/Hook/Greetings>`|
|[`Preview/Recap`](https://wiki.sponsor.ajay.app/w/Preview/Recap)|**`preview`**|`<SB/Preview/Recap>`|
|[`Intermission/Intro Animation`](https://wiki.sponsor.ajay.app/w/Intermission/Intro_Animation)|**`intro`**|`<SB/Intermission/Intro Animation>`|
|[`Endcards/Credits`](https://wiki.sponsor.ajay.app/w/Endcards/Credits)|**`outro`**|`<SB/Endcards/Credits>`|
|[`Music: Non-Music Section`](https://wiki.sponsor.ajay.app/w/Music:_Non-Music_Section)|**`music_offtopic`**|`<SB/Non-Music Section>`|

Most of the category names in SponsorBlock differ from those used by yt-dlp due to changes across versions.  

Each category has a priority in this yt-dlp extension.  
**Categories listed higher in the table have higher priority.**  

To enable SponsorBlock in the yt-dlp extension, set the desired yt-dlp categories using the ***sponsor_block*** setting in the [YOUTUBE] section of the configuration file:  
```
sponsor_block=sponsor, interaction, selfpromo, music_offtopic
```
To use all categories, use ***all*** :  
```
sponsor_block=all
```
To exclude specific categories, prefix them with a minus sign (-) :  
```
sponsor_block=all, -preview, -filler
```

>Be careful with category priorities when configuring this setting.  
>For example, ***music_offtopic*** chapters in music videos often cover relatively large areas of the video and may overlap with other categories.  
>As a result, they may be overwritten by higher-priority chapters (such as *intro* or *outro*) and become invisible when using *all* as categories.  

>Unlike other categories, ***poi_highlight*** acts as just a marker for navigation, not for auto-skipping.  
>In PotPlayer, it is displayed as a very short one-second chapter.  

# Skip feature in PotPlayer

In PotPlayer, any chapter can be skipped using the following commands.  
- ***Next Bookmark/Chapter*** : Shift+PgDn (default key, configurable)  
- ***Prev Bookmark/Chapter*** : Shift+PgUp (default key, configurable)  

In addition, PotPlayer provides an **auto-skip feature** that automatically skips chapters/bookmarks with specified titles.  
This is especially useful for SponsorBlock chapters.  

To configure auto-skip, open the *Skip Setup* dialog:  
> PotPlayer's main menu (right click the main window) > Playback > Skip > Skip Setup

![2025-12-21_03h28_13](https://github.com/user-attachments/assets/9158989e-a395-49af-960a-bb6394396e1c)

Then configure the following settings:  
1. *Enable skip feature* > On  
2. *Chapter title* > On  
3. Enter target strings in the chapter field  

The specified strings must appear in the chapter titles you want to skip.  
Multiple strings can be separated by semicolons (;).  
Note that **a space after the semicolon is not allowed here**.  

Example:  

```
SB/Sponsor;SB/Unpaid;SB/Interaction
```

To match all SponsorBlock chapters at once (except for *poi_highlight*):  

```
<SB/
```

This matching is case-insensitive.  

