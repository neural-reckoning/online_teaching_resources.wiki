# Ben Vincent’s workflow

Ben can be found on Twitter [@inferencelab](https://twitter.com/inferencelab). Feel free to ask questions at [this tweet here](https://twitter.com/inferencelab/status/1313411253998682112?s=20).

## Quick summary
- Convert existing lectures into online written materials, interspersed with short videos (5-15 mins).
- Flip the classroom: students go through online materials before the class which focusses on questions and spaced practice.
- Get it done live (max 3 takes) with no post-production.
- Software: OBS, Keynote, Chrome
- Hardware: Nikon D7500 SLR, Elgato 4k capture card, Samson Q2U microphone + boom arm, iPad.

Example video: [Cognitive Maps in rats](https://www.youtube.com/watch?v=2VDa48QlGjE)

## General approach
I soon realised that online teaching breaks down into two categories: a) offline recording for course material, b) realtime interaction via Teams, Blackboard Collaborate, etc. Here, I’ll focus on the former.

I’m taking the opportunity of the pandemic to ‘flip the classroom’ for my undergraduate Cognition course. So students will progress through online materials (I provide written notes, readings, and my own videos) before the scheduled class. So students get something that looks like this on Blackboard:
![](https://github.com/neural-reckoning/online_teaching_resources/blob/main/bv_online_view.png)

During the synchronous class time (we use Blackboard Collaborate) I go over course housekeeping, use [spaced practice questions](https://www.learningscientists.org/blog/2016/7/21-1), and answer questions from the students. I aim to keep doing this after the pandemic is over, so this time and effort will not be a one time deal.

## Recording software: OBS
I quickly found that [OBS](https://obsproject.com) is the go to software to use here. It's free and basically allows you to bring together various audio and video sources and combine them together into _scenes_. This is a pretty cool feature, espectially as you can quickly switch between scenes live while you are recording. This means I can show just the camera view to focus on what I'm saying, or I can show slides + camera view, or I can also add input from my iPad if I want to do some live sketching. Here are some screenshots that show the various scenes, taken from my [video on cognitive maps in rats](https://www.youtube.com/watch?v=2VDa48QlGjE)

A scene to focus on addressing the audience:
![](https://github.com/neural-reckoning/online_teaching_resources/blob/main/bv_obs_face.png)

A scene to explain concepts by drawing on the iPad.
![](https://github.com/neural-reckoning/online_teaching_resources/blob/main/bv_obs_ipad.png)

A scene to focus on slides:
![](https://github.com/neural-reckoning/online_teaching_resources/blob/main/bv_obs_keynote.png)

And a variant with smaller slides from one of my [Is the brain a computer](https://www.youtube.com/watch?v=m3-mGbXOhVY) videos
![](https://github.com/neural-reckoning/online_teaching_resources/blob/main/bv_obs_keynote2.png)

## Audio
I figured that getting good audio was really key. I was initially going to get a Blue Yeti because it seemed to be the go-to mic. But there are a [ton of reasons](https://www.echorivera.com/blog/dont-buy-a-yeti) why this might not work for you. Basically, this is an example of a condensing microphone, and these are typically very sensitive. This means that unless you have a sound-treated room, they will pick up echo bouncing off the walls and extraneous sound from outside.

Instead, I opted to go for a Dynamic microphone - these have different properties in that their sensitivity rapidly falls off with physical distance from the microphone. This means that it inherently attenuates external noise, and so you don’t have to cover your entire room with acoustic foam.

I opted for the [Samson Q2U](http://www.samsontech.com/samson/products/microphones/usb-microphones/q2u/) because: a) it’s very reasonably priced, b) [had good reviews](https://www.youtube.com/watch?v=uzv7QDg-pck&t=98s), c) has both USB and XLR outputs, d) has a 3.5mm headphone jack for direct audio monitoring. The XLR output can be good to have in case you ever want to upgrade and use an audio mixer or audio interface. But I just plug it into my iMac via USB. I also bought a boom arm so that it’s easy to position it. A possible downside of this approach is that you do need to be pretty close to the mic - so if you don’t want it in the video then you might be better off with some other form of mic (e.g. lapel, or shotgun mic, etc).

This makes a massive difference compared to my inbuilt iMac microphone. It’s not necessarily that the mic is inherently terrible, but it is bad _in my regular non-sound treated study_.

## Video
You could easily get away with using your inbuild webcam for a no cost solution here. I had a DSLR anyway, so I wanted to use that to improve the quality. I had a Nikon D7500, but I had to buy a few bits to get it working:
- external 'fake' battery to avoid having to keep recharging the battery, and avoid it running out during recording.
- micro HDMI to HDMI cable
- HDMI capture card.

### HDMI capture card
I started off buying a cheap HDMI capture card (£25) which was allegedly 1080p. But I was pretty unhappy with this, and I was only able to get 720p output, which I judged as too blurry. So I bit the bullet and opted for the [Elgato CamLink 4k](https://www.elgato.com/en/gaming/cam-link-4k). This was more costly (around £100), but it does the job really well. I only capture in 1080p and am very happy with the resolution and color reproduction.

### DSLR
If you use a DSLR, you will have to look into using the appropriate settings - you want it on full manual mode so you'll have to think about a bunch of stuff there. It's not hard, but it's camera dependent.

I don't recommend the Nikon D7500 as a video camera. Nikon's basically have non-existent auto-focus (mine literally doesn't work) so you have to use manual focus on your lens. It is also not great as a 'webcam' because there's a rediculously massive lag for video processing time. I don't have another camera to compare to, but I have figured out that there's a ~375ms video processing lag. In terms of recording, you have to set up an appropriate AV sync lag so that your audio and video inputs are synchronised. This took some experimentation - I basically ran a psychophysical staircase procedure on myself and ended up with a best guess of a 375ms video processing lag.

### Lighting
If you have good (and reliable) natural lighting then I'd just go with that. But I live in Scotland so...

I perhaps went a bit over the top here, but for lighting gear, the [Andoer Travor FL-3060A](https://www.amazon.co.uk/gp/product/B01MT4JEFI) is pretty optimal. It's a compact LED panel that you can roll up for transport or storage. You get a remote with it that lets you change not only the brightness, but also the colour temperature.

If I knew about it at the time, I may have tried the cheaper (but excellent) [RALENO LED Video Light](https://www.amazon.co.uk/dp/B07TYLGFD5). It is a bit smaller, but I think it would be very effective lower budget option. I am seriously impressed with this product.

## Physical setup
The overall setup looks a bit like this. It's all mounted on a VESA system which I basically copied from [this video](https://www.youtube.com/watch?v=WedG8LKO6ks) by [DSLR Video Shooter](https://www.youtube.com/channel/UCMmA0XxraDP7ZVbv4eY3Omg). Excuse the messy desk.
![](https://github.com/neural-reckoning/online_teaching_resources/blob/main/bv_setup.png)

The speakers here can be ignored - they are just for audio listening pleasure when I work from home and are not part of the online teaching setup.

Full parts list:
- DSLR (Nikon D7500, already owned).
- External power supply for DSLR (~£30).
- HDMI cable (~£5).
- Elgato CamLink 4k capture card (~£100).
- VESA mounting system (£110 all in). See [this video](https://www.youtube.com/watch?v=WedG8LKO6ks) for details.
- LED light panel (£150).
- Samson Q2U (£60).
- Microphone boom arm (£30).
- iPad Pro + pencil (already owned).