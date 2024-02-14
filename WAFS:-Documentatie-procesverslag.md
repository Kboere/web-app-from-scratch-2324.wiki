# Documentation proces
In the text below you wil read and see the stuff I have been making these past 2 weeks. From things that went really easy to some struggles i had with code or an API call. Day by day, there is a little description of what I had done and what I struggled with.

| Day 1 | Day 2 | Day 3 | Day 4 | Day 5 | Day 6 | Day 7 | Day 8 |
|-------|-------|-------|-------|-------|-------|-------|-------|
| [Monday 5 Feb. 2024](#content1) | [Tuesday 6 Feb. 2024](#content2) | [Wednesday 7 Feb. 2024](#content3) | [Thursday 8 Feb. 2024](#content4) | [Friday 9 Feb. 2024](#content5) | [Monday 12 Feb. 2024](#content6) | [Tuesday 13 Feb. 2024](#content7) | [Wednesday 14 Feb. 2024](#content8) |


***


## Monday 5 Feb. 2024 <a name="content1"></a>
Today was the start of the minor, so we got an introduction and a small gift box which had some fun things inside. The main object in the box was a small themed duck which we later decided on being the projects subject for the coming 2 weeks. Once we heard what the assignment was and teams were made, I started making some little sketches of how I wanted my "personal page" to look like. I already had seen some great examples for creating a parallex-like effect so that was definitely something I wanted to do.

### What did I do:
- Decided on what theme I went for
- researched some parallex effects on YT
- made the concept on paper and XD
- Started with the base-template of WAFS (Forked)

### What did I Struggle with:
- nothing yet

### Image of concept
<img src="https://github.com/Kboere/web-app-from-scratch-2324/assets/112857604/64c576f9-62c1-4f16-809e-cc397747addc" alt="concept" width="80%">


***


## Tuesday 6 Feb. 2024 <a name="content2"></a>
Started with Photoshop and searching for images I wanted to use for the parallex effect. After all images were downloaded, I started to remove all of the background I didn't need in any of the pictures. This took a long time since I hadn't used photoshop a whole lot this passed year. When I was done I searched for a parallex effect and re-made it for my project. Which took some time. Around 13:30 I had to leave for work, which meant I missed a workshop but my teammates informed be about what it was so that i was all up-to-date.

### What did I do:
- removing backgrounds in photoshop
- making the parallex effect
- Also brainstormed for the team-part of these 2 weeks

### What did I Struggle with:
- Mostly removing and modifying the pictures I wanted to use

### Image of Photoshoped parallex idea
<img src="https://github.com/Kboere/web-app-from-scratch-2324/assets/112857604/bbc28eda-52fd-4c63-a072-a5d4210be2bd" alt="photoshop" height="300px">


***


## Wednesday 7 Feb. 2024 <a name="content3"></a>
Wednesday is started with creating all 0f the HTML part for whole of my project. This way, I knew where I wanted to focus on which parts neede some more attention. Starting with the parallex effect which was pretty much done and after that came the timeline, I had no idea how i wanted to creat it yet but based on the concept I had, I put semantic tags an classes where needed. For the other sections I did the same. When the whole HTML was done, i started with the footer because that was the easiest part to begin with. After that i started with the timeline section which gave me small headaches. Around 16:00 we had a "weekly-nerd" college.

### What did I do:
- Creating all HTML tags
- Finished footer part
- Started on Timeline section
- writing helpful notes from the weekly-nerd college

### What did I Struggle with:
- How to get timeline items to fade-in from the side (now fixed with CSS insetad of JS (see image))

| From | To |
|-------|-------|
| <img src="https://github.com/Kboere/web-app-from-scratch-2324/assets/112857604/540c32b1-41d8-47ef-a51f-5539626bdee7" alt="image of JS" width="50%"> <img src="https://github.com/Kboere/web-app-from-scratch-2324/assets/112857604/5e04da28-354a-437a-bbb3-84686cef7175" alt="image of JS" width="50%"> | <img src="https://github.com/Kboere/web-app-from-scratch-2324/assets/112857604/74376895-ebd3-4d9a-9ab6-e02a200abe79" alt="image of CSS" width="100%"> |


***

## Thursday 8 Feb. 2024 <a name="content4"></a>
Today I wanted to finish all CSS and JS code for this project. We had set a deadline, as a group on Friday for having our "personal projects" done. Starting with the "projects section" I searched for a random duck API (see sources) which could help me load some random images for the front-face of a flip-box. After I had found the API I started to put the CSS for this section in so that all 6 items would be in rows of 3. After that I searched in the documentation on how to implement the API. The documentation isn'y that well documented as in that there isn't a lot of info. So with the knowledge I had a started to code the fetch function, but hadn't thought of how I wanted to get a random image in each "project box" so that is where I asked Chat GPT on how to do that with a foreach, because I knew I wanted to use that. That also were som troubles begin because I got a CORS error... after a while I decided to change from API source and start using "Unsplash" which had way better documentation and also didn't got the CORS error. One tiny disadvantage is that I had to use a "Client ID" which isn't set in a .ENV file because I dont use a Node server. So for future improvements I could do that.


### What did I do:
- Searching a duck API
- Finishing CSS and JS for this project
- Searching for documentation

### What did I Struggle with:
- With the first API I used, I was struggeling with the CORS error (Fixed by using a different API)
- How to get the source url of a random duck image in the src of an img tag
- not a real struggle, but learnt a flip-box could be done with CSS instead of JS

## error which i didn't know how to fix:
```JS
Access to fetch at 'https://random-d.uk/api/v2/randomimg' from origin 'http://localhost:5500' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no-cors' to fetch the resource with CORS disabled.
```

***

## Friday 9 Feb. 2024 <a name="content5"></a>
Today was the deadline for our "personal page". So I started refactoring the code and checked with W3C on how semanticly correct my code was. I resolved the errors I had and thought about what extra's i could add to the site to make it a bit more interactive. Since we had the duck as our main character is thought about having a 3D-model of the duck, which you could interact with. So searching the interwebs, I found that Spline was the quickest and best option to use for now. In the future this could hopefully be done with Three.JS which Spline is also build up on. I did need to make my duck in 3D by using blender, but that is a task for another day!

### What did I do:
- Refactoring code + adding explanation
- Searching for a appropriate 3d viewer
- Writing the code documentation etc.

### What did I Struggle with:
- finding the best way to display a 3D model


***


## Monday 12 Feb. 2024 <a name="content6"></a>
Monday we started with the team on our project. We had made some little sketches, but I decided to make a little design to give more of a feeling to it. After that I made a start of the project by creating all the files we needed and made a template so the other ones only had to play with CSS animation. The fetching part was something Quinten would do, but everything else was done

### What did I do:
- Making a little design
- Making a template
- Making the darkmode button

### What did I Struggle with:
- The CSS animation we wanted to make was quit easy but positioning was a bit of struggle since I had a overlapping issue with other DOM elements. Together with Quiten we resolved the problem


***


## Tuesday 13 Feb. 2024 <a name="content7"></a>
Today is started with cleaning up all the browser tabs I had open and writing all of my sources done that I had used as far. Also Realised after seeing some CSS animations that part of my JS code could be removed and so I did. Instead of 60 extra lines of JS i only had 6 more CSS lines, so a HUUGEE improvement! Also helped with the team-part of the project. made some changes in the repo so that others could clone the right repo and could made their own branch. Also fixed the documentation of the last 3 days I had worked on the project. In the evening I thought about the duck I still had to make 3D so that's what I did. This took some time but was really fun to do!

### What did I do:
- Writing documentation
- cleaning up and adding some CSS animations
- Making my duck in blender

### What did I Struggle with:
- Nothing really, most of all of the work was pretty much done
- exporting blender model to spline
