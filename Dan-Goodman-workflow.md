# Dan Goodman's workflow

I experimented with a bunch of options (I'll mention some issues at the end), but this is what worked best for me in the end.

## Quick summary (details and discussion below)

* Break lectures into small (ideally under 6m) chunks.
* Record in a single take. Use post-production to remove mistakes.
* Hardware: generic HD webcam, Blue Yeti microphone, Microsoft Surface tablet and pen, desktop with two monitors (one is possible, three would be better)
* Software: PowerPoint, OneNote, TeamViewer, OBS, DaVinci Resolve
* Output is a single combined view (see below).

## What students see

This is what the final output looks like:

<kbd>
<img src="https://raw.githubusercontent.com/neural-reckoning/online_teaching_resources/main/dan_goodman_output.png">
</kbd>

The slides at the top left change as I go through, and I write some maths and do some drawings on the right to illustrate what I'm saying (which in my pre-online experience seems to work better than just showing slides).

## How I get set up to record each session

Firstly, I get everything set up in a comfy place on my desk. Next, Surface goes on and I create a new, empty page in a OneNote notebook. Any drawing app could be used for this, but I like OneNote and it means I can easily save the results and share with the students after.

Next, I connect my desktop machine via TeamViewer to the tablet. The reason for this is that I just want a window open on my desktop with the display of the Surface so I can easily record it using OBS (see below). The window mustn't be minimised (or TeamViewer stops updating the connection), but it doesn't actually have to be visible, other windows can be on top (see below on OBS).

Then I open up OBS, select my saved scene and hit Record. More on this below.

Then I open PowerPoint, start the presentation and go. Throughout, if I fluff a bit I don't restart I just edit it out afterwards. It might be just as quick to redo from scratch though - not sure.

## OBS

Here's what OBS looks like:

<kbd><img src="https://raw.githubusercontent.com/neural-reckoning/online_teaching_resources/main/dan_goodman_obs.png"></kbd>

The main part here is a preview of what will be recorded. The way it works is that you can combine multiple video sources into a single output that gets recorded. I'm using 3 different types of video source and one type of audio source here.

The first video source is simply the output from the webcam. Under sources, click + and choose "Video capture device" and select your webcam. In my case, my cheapo webcam had terrible contrast and colours, so I added a "Colour Correction" filter by right clicking on the source and choosing "Filters" and then adding the Colour Correction.

By default, this will create a red box covering the whole screen. You can move and scale this by using the control points at the corners and edges. Note, you can also crop. If you hold down the Alt key as you move, it will switch to cropping instead of transforming. So, if you have a very wide angle camera and you only want to use a small portion around your head, you might want to do this. I didn't because I like to gesticulate a lot!

Next I added a Screen Capture source to get the output from Powerpoint. What I did here was to capture the screen showing the Presenter View, and then crop just to the bit that shows your presentation (using Alt in OBS, see above). Why not just use the Projection view? Slightly complicated. I want to look at the presenter view because I like to see what's coming up in the next slide and my slide notes, so my webcam is on top of the screen with the presenter view so that I'm looking more or less toward the camera when I'm talking (which seems like a good idea). I also want the viewer to be able to see my mouse so I can point at things on the screen. Normally I'd use the laser pointer for this, but for whatever reason, OBS doesn't seem to record the laser pointer, but does record the mouse pointer.

Finally, I added a "Window Capture" source for TeamViewer. I couldn't use Screen Capture for this because PowerPoint projects on top, but Window Capture is fine. Again, I crop the output so that the students only see the area where I'm drawing and not all the window borders etc.

Lastly, I add an "Audio Capture" source for the microphone, and mute all other audio sources. I added the RNNoise Noise Suppression filter to this to remove some of the background noise. It does a surprisingly good job! I tried rustling some paper right next to the microphone and it completely eliminated it. Keyboard and mouse clicking still comes through a little bit unfortunately.

## Post-production

Finally, I load up the video in DaVinci Resolve, which is an extraordinary bit of software used in professional video editing that amazingly has been made entirely free. I think it's a way of getting people to buy their hardware to go with it. Whatever - I'm happy. This software has a bit of a learning curve but is incredibly powerful. It might be overkill for this. Shotcut might be a better alternative (also free). I won't go into details of how to do this, but there are loads of great videos online about this.

## Other things I tried and wasn't happy with

I tried using multiple sources combined together afterwards. This actually works really well, is higher quality than the OBS method, and gives you more options in post production. Resolve has an automatic method (multicam clip) to sync multiple audio/video sources using the audio track. Unfortunately for me, I'm doing all this on very old computers, and they don't have enough GPU RAM to run Resolve properly with multiple sources. If you have a beast of a computer, this is definitely an option to consider.

When I was doing multi source, I used my mirrorless camera which is much better picture quality. Another option you could try here is DroidCam which lets you convert your phone into a webcam. For people with a high end Android or iPhone this will probably give you better quality than any webcam you're likely to get, and the app only costs £5. I actually got it and used it a bit, but to be honest it was just overkill so I didn't bother in the end. If you're a perfectionist you might like this approach though.