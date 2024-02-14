# Documentation of code
In this part of the documentation for this project, I describe and explain the functions that I wrote for interactions you can do in my website. 

## Function 1: Avatar duck data
With this feature i wanted to show the corresponding duck data that suits my avatar

<table>
<tr>
<td>

<img src="https://github.com/Kboere/web-app-from-scratch-2324/assets/112857604/3cd335f9-e0ea-429d-a294-2bec58fd5e3b" alt="datalist" width="300">

</td>
</tr>
<tr>
<td>

```js
// -----------------------------------------------------------------------
// Function to fetch data from "eigenschappen.json" and display them in a list
// -----------------------------------------------------------------------

// Async functie to fetch JSON
async function loadJSON() {
    try {
        const response = await fetch('https://kboere.github.io/web-app-from-scratch-2324/data/eigenschappen.json');
        if (!response.ok) {
            throw new Error('Network response was not ok');
        }
        return await response.json();
    } catch (error) {
        console.error('Error fetching data:', error);
    }
}

// Async function to create a list from fetched data
// First GET data from loadjson function
// Then define and create all items that should be clickable
// also define the "eend" object as that is where al the properties are getting fetched from
// Now define a different name for every property so it readable using the "const propertyMapping"
async function showDataList() {
    try {
        const data = await loadJSON();
        const outputList = document.getElementById('duckData'); 
        const duck = data.eend; // Access the "eend" object

        const duckData = document.getElementById('duckData');
        const clickableDuck = document.querySelector(".duck");
        const menuContainer = document.createElement('ul');

        // Define a mapping object for custom property names
        const propertyMapping = {
            "naam": "Naam",
            "leeftijd": "Leeftijd in eendenjaren",
            "eendenNaam": "Eenden naam",
            "karakter": "Karakter van eend",
            "woonVijver": "Mijn woonvijver",
            "favorieteBrood": "Favoriete brood",
            "kwikKwekKwak": "Ik ben een kwik, kwek of kwakker",
            "favorieteDoelwit": "Mijn favoriete poepdoelwit",
        };
       
        // add a class for styling purposes
        menuContainer.classList.add('menu-container');

        // Loop through all properties of the "eend" object
        for (const key in duck) {
            if (duck.hasOwnProperty(key)) {
                const customPropertyName = propertyMapping[key] || key; // Use custom name if exists, otherwise use original property name
                let propertyValue = duck[key];

                // If the property is "favorieteDoelwit", handle it separately
                // Sort the favorite targets by their values (ascending order)
                if (key === 'favorieteDoelwit') {
                    propertyValue = ''; // Reset propertyValue to an empty string
                    const favoriteTargets = duck[key]; // Get the object containing favorite targets

                    const sortedTargets = Object.entries(favoriteTargets).sort((a, b) => a[1].localeCompare(b[1]));

                    // Take the top 3 favorite targets
                    const top3Targets = sortedTargets.slice(0, 3);

                    // Loop through each favorite target
                    top3Targets.forEach((target, index) => {
                        propertyValue += `${index + 1}. ${target[1]}<br>`; // Concatenate each target with its rank
                    });
                }

                // create listItems for every property and its value
                const listItem = document.createElement('li');
                listItem.innerHTML = `<span class="property">${customPropertyName}:</span> ${propertyValue}`; // Add custom property name and value to the list item
                menuContainer.appendChild(listItem);
            }
        }

        // Hide the menu initially
        menuContainer.style.display = 'none';

        // Append the menu container to the output list
        outputList.appendChild(menuContainer);

        // Add click event listener to "duckData" element to toggle menu visibility
        duckData.addEventListener('click', function () {
            menuContainer.classList.toggle('active');
            menuContainer.style.display = (menuContainer.style.display === 'none') ? 'block' : 'none';
        });

        clickableDuck.addEventListener('click', function () {
            menuContainer.classList.toggle('active');
            menuContainer.style.display = (menuContainer.style.display === 'none') ? 'block' : 'none';
        });
    } catch (error) {
        console.error('Error fetching data:', error);
    }
}

// call the showDataList function and execute
showDataList();
```
  
</td>
</tr>
</table>

***

## Function 2: Parallex effect
When loading the website for the first time, you get to experience a parallex-like/3D effect where you can interact with the multiple layers inside this section. The duck is clickable and shows a list of data that is being loaded in... 

<table>
<tr>
<td>

![parallex](https://github.com/Kboere/web-app-from-scratch-2324/assets/112857604/5241172e-c418-4a9c-a8a8-f27a53701839)

</td>
</tr>
<tr>
<td>

```js
// -----------------------------------------------------------------------
// Function for moving the different layers with a "mousemove" and using Intersection Observer for a 3D/parallex effect
// -----------------------------------------------------------------------

// Parallex element variables
const parallaxElements = document.querySelectorAll(".para-class");
const section = document.querySelector('#parallex');
let xValue = 0;
let yValue = 0;

// Create a new Intersection Observer function
// Then for every movenment with "mousemove" or "touchmove" (mobile), execute the function "handleMove"
// Also if the section is only 80% visible remove the eventlistener so the handleMove wont work
const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.intersectionRatio >= 0.80) {
            window.addEventListener("mousemove", handleMove);
            window.addEventListener("touchmove", handleMove);
        } else {
            window.removeEventListener("mousemove", handleMove);
            window.removeEventListener("touchmove", handleMove);
        }
    });
}, { threshold: 0.80 });

observer.observe(section);

// on a "event" (e) calculate the amount of px the Y and X-axis should move 
// this should be calculated from the middle of the screen
function handleMove(e) {
    let xValue, yValue;
    if (e.type === "mousemove") {
        xValue = e.clientX - window.innerWidth / 2;
        yValue = e.clientY - window.innerHeight / 2;
    } else if (e.type === "touchmove") {
        xValue = e.touches[0].clientX - window.innerWidth / 2;
        yValue = e.touches[0].clientY - window.innerHeight / 2;
    }

    // limit the movement for the mouse or touch for a better experience
    const maxXValue = 200;
    const maxYValue = 200;
    xValue = Math.max(-maxXValue, Math.min(maxXValue, xValue));
    yValue = Math.max(-maxYValue, Math.min(maxYValue, yValue));

    console.log(xValue, yValue);

    // Now loop over every layer
    // Then read the elements data-attributes for the Y and X-axis given in the html and put it in a variable
    // Then transform every element with "transform: translate()' which calculates how much the layer should move
    parallaxElements.forEach((el) => {
        let speedX = el.dataset.speedx;
        let speedY = el.dataset.speedy;

        el.style.transform = `translateX(calc(-50% + ${-xValue * speedX}px)) translateY(calc(-50% + ${yValue * speedY}px))`;
    });
}
```
  
</td>
</tr>
</table>

***

## Function 3: Fade-in effect
To experience a better time scrolling down the page i wrote a function that animates articles into the window when exceede a amount of pixels. So now they will slide-in.

<table>
<tr>
<td>

![career](https://github.com/Kboere/web-app-from-scratch-2324/assets/112857604/469c0c39-bcf6-4907-bd34-83337981ed7b)

</td>
</tr>
<tr>
<td>

```CSS
/* ----------------------------------------------------------------------- */
/* Function to show timeline articles when the appear in the window */
/* ----------------------------------------------------------------------- */

/* article items  */
.career .timeline article:nth-child(odd) {
    left: 80%;
    opacity: 0;
    margin-left: 60px;

    /* add the animation*/
    /* add "animation-timeline" instead of the JS function for when visible in viewport */
    animation: timelineItems linear forwards;
    animation-timeline: view();
    animation-range: 100px 400px;
}

/* create a animation where it has to stop at */
@keyframes timelineItems {
    to {
        opacity: 1;
        left: 50%;
    }
}
.career .timeline article:nth-child(even) {
    left: 20%;
    opacity: 0;
    transform: translateX(calc(-100% - 110px));
    margin-left: 60px;

    /* add the animation*/
    /* add "animation-timeline" instead of the JS function for when visible in viewport */
    animation: timelineItems linear forwards;
    animation-timeline: view();
    animation-range: 100px 400px;
    }
```
  
</td>
</tr>
</table>

***

## Function 4: Random duck API
In this section I wanted to load rondom duck images for projects there have been done

<table>
<tr>
<td>

![projects](https://github.com/Kboere/web-app-from-scratch-2324/assets/112857604/c4911746-af47-492c-ba8f-64c923be46dc)

</td>
</tr>
<tr>
<td>

```js
// -----------------------------------------------------------------------
// Function to random GET duck images and display then in flipboxes
// -----------------------------------------------------------------------

// Flipbox elementen variabelen
const duckImages = document.querySelectorAll('.flip-box-front img');

// Function to show loading state
function showLoadingState() {
    const loadingStateImages = document.querySelectorAll('.loading-state');
    loadingStateImages.forEach(image => {
        image.style.display = 'block'; // Hide loading state image
    });
}

// Function to hide loading state
function hideLoadingState() {
    const loadingStateImages = document.querySelectorAll('.loading-state');
    loadingStateImages.forEach(image => {
        image.style.display = 'none'; // Hide loading state image
    });
}

// Async Function to fetch random duck images
// only fetch 3 (count=3) else the amount of fetch-able images will be exceeded to quick and no images will be fetched. there is how ever a back-up image
async function fetchDuckImages() {
    try {
        const response = await fetch('https://api.unsplash.com/photos/random?query=duck&count=3&client_id=${Client_ID}');
        const data = await response.json();
        return data;
    } catch (error) {
        console.error('Error fetching duck images:', error);
    }
}

// async Function to update duck images
// Store random duck images in a variable
// Then for every random image (3), put them in a ".duck-image" dom element (img) with the correct src an alt attribute or put "duck image if there is no description. and set display on block
async function updateDuckImages() {
    try {
        // Show loading state
        showLoadingState();

        const imagesData = await fetchDuckImages();
        const duckImages = document.querySelectorAll('.duck-image');

        imagesData.forEach((imageData, index) => {
            duckImages[index].src = imageData.urls.regular;
            duckImages[index].alt = imageData.alt_description || 'Duck Image';
            duckImages[index].style.display = 'block'; // Display duck image
        });

        // Hide loading state after images are loaded
        hideLoadingState();
    } catch (error) {
        console.error('Error updating duck images:', error);
        // Show loading state in case of error
        showLoadingState();
        
        // Hide duck images in case of error
        const duckImages = document.querySelectorAll('.duck-image');
        duckImages.forEach(image => {
            image.style.display = 'none';
        });
    }
}

// Initial load of duck images
updateDuckImages();
```
  
</td>
</tr>
</table>

***

## Function 5: swmimming duck
This is a CSS animation of a swimming duck.

<table>
<tr>
<td>

![floating](https://github.com/Kboere/web-app-from-scratch-2324/assets/112857604/c1ef59fd-7daf-44a7-981b-e9b5d21f6ba4)

</td>
</tr>
<tr>
<td>

```CSS
/* ----------------------------------------------------------------------- */
/* Important part of the code for animating the swimming duck */
/* ----------------------------------------------------------------------- */

section.river img:nth-child(2) {
    width: 6vw;
    height: auto;
    animation: floating 20s linear infinite;
}

/* set keyframes for when the duck should go up or down */
@keyframes floating {
    0% {
        left: 0;
        transform: translateY(-2vw);
    }
    3% {
        transform: translateY(-7vw);
    }
    10% {
        transform: translateY(-2vw);
    }
    15% {
        transform: translateY(-7vw);
    }
    20% {
        transform: translateY(-2vw);
    }
    33% {
        transform: translateY(-7vw);
    }
    36% {
        transform: translateY(-2vw);
    }
    39% {
        transform: translateY(-9vw);
    }
    42% {
        transform: translateY(-9vw);
    }
    46% {
        transform: translateY(-2vw);
    }
    49% {
        transform: translateY(-2vw);
    }
    50% {
        left: calc(100% - 6vw);
        transform: translateY(-2vw);
    }
    51% {
        transform: translateY(-2vw);
    }
    54% {
        transform: translateY(-2vw);
    }
    58% {
        transform: translateY(-7vw);
    }
    61% {
        transform: translateY(-7vw);
    }
    64% {
        transform: translateY(-2vw);
    }
    67% {
        transform: translateY(-7vw);
    }
    80% {
        transform: translateY(-2vw);
    }
    85% {
        transform: translateY(-6vw);
    }
    90% {
        transform: translateY(-2vw);
    }
    97% {
        transform: translateY(-7vw);
    }
    100% {
        left: 0;
        transform: translateY(-2vw);
    }
  }
```
  
</td>
</tr>
</table>