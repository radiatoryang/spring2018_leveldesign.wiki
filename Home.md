Class Slack: https://spring2018leveldesign.slack.com

- we will use this to communicate instead of e-mail
- click the "signup" link at the bottom of the page, use your @nyu.edu email address
- use your preferred first name / last name
- highly recommended to get the Windows / OSX desktop app: https://slack.com/downloads/

***
HOMEWORK GOES BELOW HERE
***

## week 3, pacing / gameplay, due Feb 12
![](http://www.worldofleveldesign.com/categories/wold-members-tutorials/peteellis/images/pacing-gameplay-beats-part1-02-large.jpg)
- read: GDC 2012, on Pacing (see PDF in Slack) ... if you don't remember the "White Forest Inn" part in Half-Life 2: Episode Two, you might want to watch [this 5 min let's play](https://www.youtube.com/watch?v=p5cyIu01YF4)
- optional: read this [Uncharted 2 pacing analysis](http://www.worldofleveldesign.com/categories/wold-members-tutorials/peteellis/level-design-pacing-gameplay-beats-part3.php)
- in lab: sketch a NEW level with item placement, show me for approval before grayboxing it
	- must be a short 3-5 minute linear-ish first person level about collecting things
	- design 2 distinct areas that vary the pacing, using layout / item placement (see the reading)
	- place at least 30 things to collect
	- your sketch must have a critical path + collectible item locations + a pacing graph (see the reading)
- graybox it in UE4, iterate / test, and be ready to demo it in-class next week
- submit 3 images for documentation: 1 image of your complete sketch, and 2 images of your graybox rooms (and items) with critical path drawn on the top (use photoshop or MSpaint to draw over an editor screenshot)

***

## week 2, grayboxing and intro to Unreal, due Feb 5
![](http://3.bp.blogspot.com/-r3ggD0u0ud4/UF-fX4yyc4I/AAAAAAAAAK4/huesMV0nRo0/s1600/dbrowne_greybox_beauty1.jpg)
- first, read http://www.blog.radiator.debacle.us/2017/09/how-to-graybox-blockout-3d-video-game.html for an overview of the whole process, and how it would fit into a level design workflow
- then, follow the same process in Unreal... iterate on your layout sketch (or make a new sketch), and then attempt to graybox 3-5 rooms or areas in Unreal
     - make a new blank Unreal project with no starter content
     - add a floor plane, and start building... but do NOT use BSP / "Geometry" in UE4, it's slow and difficult to work with, and rarely used by most UE4 devs... instead, use the basic Cube / Sphere / etc. static mesh shapes
     - as you build, make sure to keep adding new human placeholders for every room... [FBX is available here](https://github.com/radiatoryang/spring2018_leveldesign/blob/master/SM_HumanPlaceholder.fbx)
     - when you're done, take 1-2 screenshots of your work (press F9 in the Unreal editor) and upload images to the #homework_week2 channel
     - note: when you Play in Editor (PIE), it will use a debug player control that can fly, unless you do the lab below...
- complete the "how to make a first person controller in Blueprint" lab handout from class (9 pages)

***

## week 1, layout, due 29 Jan 2018 (Monday)
![](http://www.worldofleveldesign.com/categories/csgo-tutorials/images/016-csgo-drawing-top-down-layout-11.jpg)
- first, read through the GDC China 2012 layout theory talk (check Slack for the PDF)
- next, think of an experience design goal, and then sketch two layouts, one good and one bad... spend 10-20 minutes on each sketch, don't just scribble something
     - example: "goal: the player should confidently / comfortably move fast"... bad sketch: maze of corridors with heavy fog... good sketch: start at the top of a mountain, then descend downwards along a clear path
     - imagine a standard single player 3D first person / third person game
     - the sketch can be done in photoshop etc, or you can draw on whiteboard / paper and take a photo of it with your phone
     - either way, submit your sketches via Slack, in the channel "#homework_week1"... we will discuss each others work on Jan 29
- download and install Unreal Engine 4.18 at www.unrealengine.com
     - you will need 10+ GB of space
     - you don't need to install any of the optional modules or target platforms, unless you want to
     - try running it once, and see if your computer dies or not
     - we will start working in Unreal next week, bring your laptop from now on

