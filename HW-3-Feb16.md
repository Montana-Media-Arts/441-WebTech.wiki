_Due February 16th, 2017 before class starts_


# Choose Your Own Adventure

You are to write a "choose your own adventure" type story. In case you do not know, this is where the story "forks" at multiple points, allowing the "reader" to choose their own path through the story. If you have questions, do a google search.

### Reading

In addition to the coding part of the assignment, please also read the following article as a way of refreshing yourself on "choose your own" stories and their possibilities with audiences.

[Khatchadourian, Raffi. "Alternate Endings" _The New Yorker_. January 30th, 2017.](http://www.newyorker.com/magazine/2017/01/30/alternate-endings)

### Specs

- Create a single web page (i.e. 1 url that does not change or reload)
- You can use html, css, and javascript. However, the majority of the work should be completed through js coding.
- You can use HTML to create the basic structure of the webpage, and the first "level" of the story.
- You can use CSS to define style and layout for the elements pre-populating the index.html, as well as elements that may be created and added to the DOM via JS.
- For each choice made by the "reader", their should be code, written in JS that will add to the story. This can be done below the existing story, or can replace elements on the page.
- Visually, your page should dynamically change based on the choices made by the "reader". In addition to the prose that appear/disappear, this will likely include;
    - Color of the text, background, and elements.
    - The actually layout of elements.
    - Pictures/images.
- You should leverage the `setTimeout()` function to create a couple changing elements after the "reader" selects a path.
- Your page does not necessarily need to be responsive. You are welcome to specify at the top of the page the "ideal device for viewing".
- You will likely need to use css pseudo-methods.
- Finally, one of the characters names should be set by the reader at the begining of the story.


In addition to the specs listed above, you will be marked down for sloppy code. This means that;

- Your code should be organized into logical and concise functions. If this is confusing to you, please review the _eloquent javascript_ book.
- You should include comments for you and I. This means that your comments are clear, well written, and inform me as to what each function does in the code and with regard to the story.
- In addition to copy-editing the prose for you story, you should save time to double check if refactoring your code into more manageable modules is necessary or appropriate.


You will want to review functions and methods that;

- Allow you to inject HTML to an elements. -> `.innerHTML = ""`
- Allow you to select HTML elements. -> `document.getElementsByTagName('');` & `document.getElementById('')`
- Allow you to register "event listeners". -> `button.addEventListener("click", function() {});`, `addEventListener("keydown", function(event) {})`, & `<button onclick="jsCode()">`
- Allow you to create nodes. -> `document.createTextNode("")`
- You should probably just check out the [JS Node class](https://developer.mozilla.org/en-US/docs/Web/API/Node).


# SUBMISSIONS
- Cheyanne Flickinger: [Assignment](https://cefstudio.github.io/441-work/Adventure), [README Response](https://github.com/CEFSTUDIO/441-work/blob/master/HW-3-README.md)
- kyle gustafson: [Assignment](https://sn0wh0use.github.io/441-web-design/cyoa.html), [README Response](https://github.com/SN0WH0USE/441-web-design/blob/master/CYOAREADME.md)
- Nic Goodrich: [Assignment](https://goodrichnic.github.io/441-Coursework/Choose%20Your%20Own%20Adventure/chooseYourAdventure.html), [README Response](https://github.com/goodrichnic/goodrichnic.github.io/tree/master/441-Coursework/Choose%20Your%20Own%20Adventure)
- Brandon Rolquin: [Assignment](https://Br0210.github.io/441-work/HW-3/adventure.html), [README](https://github.com/Br0210/441-work/tree/master/HW-3)
- Mariah Forbes: [Asignment](https://mf217126.github.io/441work/HW3_response/story.html), [README] (https://github.com/mf217126/441work/blob/master/HW3_response/README.md)
- Colby Lorch: [Assignment](https://colbyjackl.github.io/441/chooseYourAdventure/chooseYourAdventure.html), [README] (https://github.com/ColbyJackL/441/blob/master/chooseYourAdventure/readme.md)