# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge


- The challenge for me was the resizing of the image so that it can feel the same size as the desktop design.
- For the mobile design I am proud to say I am on a great journey.
- Ofcourse I would love some help with the standard image design.
- If any developer with a perspective on how to go about in designing images.
- Oh yeah the other challange was lengthing my words. 
- For the item icon the words were a tad bit tall in the design.

### Screenshot

![](./Solutions_Screenshot/Desktop-design.png)


### Links

- Solution URL: [My Github page](https://github.com/kamogelo-29/Product-view-card)
- Live Site URL: [Add live site URL here](https://kamogelo-29.github.io/Product-view-card/)

## My process

My process was very interesting.
I started with the structure.
Placing everything inside a container.
This would now allow me to controll the overall layout of the project.
I followd with the image. 
Kindly noting that the image was at the top in the mobile design
And on the left in the desktop version
I then created another container that will store the item/product details.
This process allowed me to see that the two items in the parent container can be used as flex items.
That woould be the image and the product details.
From there onwards I placed the item category in a p element.
Followed by the item name in an h2 element.
The item description was placed inside a p element.
the 2 item prices were given their own container element.
This allowsed me to place these items side by side using flex box.
I placed each item price in a p element.
After the item price container I place the cart icon inside a button element.
Then I followed the the cart icon with the text 'Add to cart'

### Built with

- Semantic HTML5 markup
- Then I began with mobile first design.

**Note: These are just examples. Delete this note and replace the list above with your own choices**

### What I learned

Well the use of responsive images using html element picture and image attribute source set.
I had  decided to go with the picture element on this project. 
It is a wrapper element, which allows me to include multiple resources in my web page.
I have full control of which screen will the resource be rendered for.
The nice part is I have to place the default fallback img element for older 

Sure the image srcset attribute does the same thing.
I chose picture element due to it being easy for me to currently implement.

```html
 <picture>
   <source src="./images/image-product-mobile.jpg">
   <source src="./images/image-product-desktop.jpg" media=("min-width: 400px" and "orientation:landscape") >
 </picture>
```
I found out that using source set would have been a great idea.
Well for one if I had multiple images I was working with.
There is more to working with srcset attribute that makes it more valueble 
than working with picture element.




### Continued development

I have learnt a way to use developers tool to my advantage when I want to clamp the font sizes.
I need to refine my design process and stop being all over the place.
I would need to work extra on my responsive image use. especially on html
I tried to stay away from too much design and work on semantics first.
I still need to work on my responsive design process.

### Useful resources

- [Example resource 1](https://web.dev/) - web dev gave me a full insight on responsive images.
I realized that the html tags for responsive images were created to really cator for different devices and user of all kinds. Those with low or even high bandwidth. To really use the responsive image tags you will need the help of the ui/ux designer. Thier inputs are very important in the matter of making a decision of which responsive image element to use.


### AI Collaboration

Thanks to chatgpt, the information that I got at web.dev had me asking myself a lot of ui/ux questions where I was supposed to just use a simple element like the picture element to make my image responive. Chat managed to be my thinking buddy and help me narrow down my decisions.



## Acknowledgments

I acknowledg that when developing a project working with other developers relieves the load from your shoulder. If I had a programming buddy with me I would have been able to narrow down some of my choices while my mind bombards me with questions.

