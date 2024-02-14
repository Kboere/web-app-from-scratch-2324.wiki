# Project Evaluation

**Project Title:** WAFS project

**Project Owner:** Kevin Boere

**Date of Evaluation:** 14 Februari 2024

---

### I. Project Overview

1. **Brief Description of Project:**
   
    The project I have been working on for the past 2 weeks was based around a "Web App From Scratch" (WAFS). For this project, we as a team, decided that the project should be based around the characters we got in our gift box. That doesn't mean everything has to be duck based, just the data that suits our duck. So make everything you want but with a little duck data so it all fits together. 

    I wanted to create a portfolio page with some interactive elements. For starters I wanted a parallex effect I had once seen and also had the idea to make the duck in 3D. In a portfolio website there should be a "projects" section and I thought about having a timeline in which I wanted to show what kind of experiences I had. And all of the texts images etc. will be based around the "duck" subject.

2. **Project Objectives:**
   
| Features | 
| ----------- | 
| Parallex effect on "mousemove" | 
| Smooth fade-in effects with observer (has been changed!) |
| Flip-over-cards effect on click |
| 3D modelling met Spline |

---

### III. Strengths and Weaknesses

1. **Strengths:**

   Here are some points I think that are interesting in the personal page I made:
   - the parallex effect on mousmove or touchmove for mobile
   - the timeline scroll effects for the items 
      - these were first made with JS but now have been optimized with CSS
   - The section appear after scrolling 100px into screen (with CSS: view())
   - Random images loading with API into projects with the ALT attribute in the IMG tag
   - 3D model made with spline
   - A swimming duck animation made with CSS animation
 

2. **Weaknesses:**
   
   Working on this project I had some crazy ideas on what I wanted, but not all ideas work out:
   - Touchmove for mobile doen't always work as you want
   - The 3D model in spline doesn't work as great as it does on desktop version
   - The CSS view() animation doesn't work on all browsers
   - The Unsplash API can only fetch 50 images in 1 hour, with an non-developer account

---

### IV. Recommendations

1. **Areas for Improvement:**
   
   I could improve on:
   - Making the parallex effect on mobile static, instead of the animation (better experience)
   - A back-up for the CSS view() animation when it's not working in a specific browser (Safari for example)
   - Making the 3D model with Three.JS for better controls
   - An API that doesn't have a limit or get the developer account
   - The floating duck at the footer following the waves (like tracking the border of the waves with JS?)
   
   Also for in the future I could set up a node server for Client_id's or secret keys that have to be secret. Those I could get secret in a .ENV file. Also for dynamically loading data I could use EJS so I have to write less JS and can use  ```${dynamic_data}``` for displaying the data

---

### VI. Conclusion

I did learn a few new things during these past 2 weeks. For example the CSS animations with scroll() and view(). But also the parallex effect and working with blender and spline was something I hadn't really done before. I know I could improve on the things I mentioned but then again, a project is never done the say right?

Thanks for reading the evaluation! I am Exited for wat is coming next!

