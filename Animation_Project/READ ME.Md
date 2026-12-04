[Mocap_Quizshow]
Author: [Lily Meadows]
Course: [AME 551: Designing Extended-Reality Exp]
Date: [December 2, 2026]
Project overview
[Mocap Quiz Show is a quiz game that combines Animation and Motion Capture into one browser. Three-3D VRM models are shown on the screen. Two of them are controlled with keyboards and the remaining model becomes the host which can use Motion Capture to move around. In this project, the body is the input a person's life motion drives a character inside an interactive experience that other players play at the same time. Once you’re ready to play the game, you are tasked to answer 10 questions in 25 seconds. All you have to do to win is answer the questions correctly before time runs out. Want to play again? All you have to do is refresh the page and the game will reset back to the selection screen. The quiz game does not require a game engine or an install; it is free to play using a URL link.]


[Main project](https://lilbunnie-iz.github.io/GAME551-Fall2026/Animation_Project/Mocap_Quizshow.html)
Demonstration video [[<video controls src="Demonstration_Videomp4.mp4" title="Animation_Project/Demonstration_Video.m4a"></video> **[View the source](Animation_Project/index.html)**]]

What you need
[[Computer/Laptop]]

Steps
[Computer/Laptop with a keyboard. Both players use the same keyboard
Current version of Chrome or Edge (the three models are about 23MB so the start of the game will take a moment to load.)  
WebGL2 is required, and the speech synthesis voices vary by browser.  
(Optional) a Webcam]



Examples and results
![alt text](<Answer keys-1.png>)
[The keys shown here are the controls to play the game. Instead of just using ‘ABCD’ as the keys, I wanted the keys to be separated to make it easier for others to get to. The ones boxed in red are optional keys, you can use your mouse to achieve this as well.]

![alt text](<Blaze&Anna.png>)
[This is the design I used for Blaze and Anna. The design was specifically for Blaze but due to me cutting one of the designs, I changed the gender of one of the models to create Anna which is why she and Blaze look similar to eachother.]

![alt text](<Rex.png>)
[This is the design I used for Rex, other than being unable to match the eyes, this one was more manageable and the model was closer to him then how it was when Blaze and Anna.
]

![alt text](<2D to Character Models.png>)
[These are what the models ended up looking like. I gave Blaze a backpack and changed the color of the shirt, for Anna, I added a bow and found patterned clothing. Rex looked the most accurate to my character design, there weren't many changes with his model other than giving him a shirt instead of a sweater. The two chosen models don't have the motion capture function because the whole idea was for them to answer the questions and react depending on whether or not they got questions right or wrong. 
]

![alt text](<Motion Control Hand Movement.png>)
[The movement of the motion capture is a bit finicky, but they still work. I'm able to move the hands and head of the model.
]

![alt text](<Face Reconition.png>)
[The motion capture is also able to capture face recognition to allow mouth movement and blinking to work as well. 
]


Process and design decisions
[Mocap Quiz Show is designed to educate beginners of Web Designers and Development. The topics for the questions are themed after topics from the course (HTML,CSS,Javascript, the preliminary materials and other tech questions). However, this format can also work for any educational topics as well.

    
The first thing I focused on was setting up the quiz show in JavaScript. I was inspired by the setups of game shows such as Family Feud, and Jeopardy as well as the TV Time Segment from Deltarune. I had the setting look as if it could be a show for either a morning show or a late night one. Then I moved into adding the character models in JavaScript. This part was extremely important because without them, the website would not work at all. Once I had those done, I looked into information I learned from the course and a few other websites to think about the questions and write them individually from a document to Visual Studio Code. Something I did include was the use of keyboards in our computer. If there were two people that have only one computer, using the mouse would've most likely made things unfair for the second player. I figured I would take a more fun approach and select four keys from my computer and choose one set for player 1 and another for player 2. I also kept in mind how frustrating it would be to have the keys on the same row, which is why player 2’s keys are further away from the ones for player 1.]


Challenges and limitations
[Although I had a lot of ideas on how I wanted to approach this project, I had a ton of issues when it came to setting things up. With me still not very experienced with JavaScript, there was still a lot I still needed to learn.  The first thing I struggled with was getting the models to match my designs. When I finished drawing the character designs, I was told to put them into portrait.webcli to create 3D Mocap Models, but they didn't quite match the designs. It got so bad to the point I had to cut one of my designs due to the limited customization of the models. From being unable to change the length of hair and changing skin color, I was frustrated with not being able to get the designs accurate. Although I could not replicate the designs, I tried to add accessories to have each model stand out. The next one was getting the models into Visual Studio Code. When I uploaded one of the models there, the website said that the model was not found. The immediate assumption I had was that the model I put in there was the one it wasn't reading. Out of curiosity, I put the rest of them in VSC and I was shocked that it worked, making my worries about the failure of adding the models fade away. The last major one was during the show, some answer options were not appearing. After I filled out the questions in a document and put them in JavaScript, I did a practice run to see what the Quiz Game looked like. But when I tested it, some answer options were blank. I checked the questions and figured out that all the questions that were blank all had the ‘< >’ symbols. When I decided to remove them, the questions that were once missing, appeared again. I'm glad I managed to fix the issue, I'm now curious as to why the ‘< >’ symbols didn't work while other symbols did. One other issue I came across was one of the keys for Player 2 wasn't working. This was due to the game having a ‘Mirror’ option sharing the same key ‘m’. The ‘Mirror’ option doesn't do anything, I ended up replacing it with a ‘Pause’ button that can function by pressing’p’ or just clicking it with your mouse.]


What I learned
[Despite the many challenges I've faced when making this project, I learned about how unexpected topics can surprise you with an idea. I was surprised with how much fun the project turned out to be. It made me open my eyes and think about what type of careers that can benefit from this project, one I learned about recently was for Education Teachers. One thing I want to improve on is programming in JavaScript and giving myself less than two months to think of an idea before it's due. If given more time, I would figure out how the models work and see if there's a way for the motion capture of the model to be smoother in movement.]


Files and folders
`READ ME.md`: Project overview and instructions.
`docs/`: Supporting documentation.

`images/`: Screenshots and other images.
![alt text](<Answer keys-1.png>)
![alt text](<Blaze&Anna.png>)
![alt text](<Rex.png>)
![alt text](<2D to Character Models.png>)
![alt text](<Motion Control Hand Movement.png>)
![alt text](<Face Reconition.png>)

[Adjust this list to match your actual project.]
Credits and sources
[JavaScript, Adobe Animate, pixabay.com, w3schools,mocap-webCLI and portrait.webcli]
Check every link and make sure the instructor has permission to access the repository and linked materials.
Remove template prompts and update the README to match the version you submit.
