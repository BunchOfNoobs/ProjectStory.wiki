Storytelling based game

Name : ????

The rough workflow how the game is going to work



.1 - Loading Screen (LoadingPage.java)
        - A picture of the app
        - Using the splash screen code to fully utilize how the way loading works (https://www.youtube.com/watch?v=ND6a4V-xdjI)

.2 - Home Page (Home.java)
        - New Game Button
              - Proceed to the .3
              - It will be automatically save
        - Continue Button
              - If there is no save state this button cannot be press
              - It will prompt you to the page where you left off previously 
        - Option Button
              - Change the audio

.3 - New Game Page (NewGame.java)
        - It will show the back story of the game
        - It will have a text box to input your name so it will be use for the story
        - It will have a button that shall continue to .4 

.4 - Story (page1.java)
        - It will tell the starting of the story
        - It will have a button to continue to .5 (I can try improve it which cancel out the button and use swipe instead)

.5 - Question (page2.java)
        - There will be two choices for the person to pick
        - There will be a button for them to proceed to the next page after they pick an answer
        - The understanding of the coding for this page (the choices)
              - If user pick choice 1
                 {
                     Direct to page .6 
                 }
                else if user pick choice 2
                {
                     Direct to page .7
                }

.6 - Story (page3-1.java)
        - It will show the two of the people talking (I will try to create some delay so that the text will come out fluidly)
        - It will have a button that can continue to .7 (I can try improve it which cancel out the button and use swipe instead)

.7 - Story (page4.java)
        - It will show you the story
        - It will have a button that can continue to .8 (I can try improve it which cancel out the button and use swipe instead)

.8 - Story (page5.java)
        - A picture of the senario of "Opens the shop menu for the village"
        - Using a splash screen and it will proceed to .9

.9 - Story (page6.java)
        - It will continue on the story
        - It will have a button that can continue to .10 (I can try improve it which cancel out the button and use swipe instead)

.10 - Question (page7.java)
        - It will show you the conversation of the two characters
        - There will be 3 choices for the person to pick
        - There will be a button for them to proceed to the next page after they pick an answer
        - The understanding of the coding for this page (the choices)
              - If user pick choice 1
                {
                      Direct to .11
                }
                else if user pick choice 2
                {
                      Direct to .12
                }
                else if user pick choice 3
                {
                      Direct to .13
                }

.11 - Answer (page7-1.java)
        - It will show you the reply that is given when you pick choice 1 .10
        - It will have a button that can continue to .14 (I can try improve it which cancel out the button and use swipe instead)

.12 - Answer (page7-2.java)
        - It will show you the reply that is given when you pick choice 2 on .10
        - It will have a button that can continue to .14 (I can try improve it which cancel out the button and use swipe instead)

.13 - Answer (page7-3.java)
        - It till show you rhe reply that is given when you pick choice 3 on .10
        - It will have a button that can continue to .14 (I can try improve it which cancel out the button and use swipe instead)

.14 - Story (page8.java)
        - It will continue on the story
        - It will have a button that can continue to .15

.15 - Question (page9.java)
        - It will show you some buttons (Pictures) to choose where to stand
        - Once the button is click it will prompt you to the next page
        - The understanding of the coding for this page (the choices)
              - If user pick choice 1
                {
                      Direct to .16S
                }
                else if user pick choice 2
                {
                      Direct to .16A
                }
                else if user pick choice 3
                {
                      Direct to .16D
                }

------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 School Route Choice (the naming will have a "S" behind it )

.16S - Question (page9S.java)
         - It will show you the question 
         - It will have to choices that you can pick but it will still lead you to the same page
         - There will be a button for you procceed to .17S after you pick your choice

.17S - Story (page10S.java)        
         - It will continue on the story
         - It will have a button that can continue to .18S (I can try improve it which cancel out the button and use swipe instead)

.18S - Question (page11S.java)
         - It will show you a short story
         - There will be 2 choices for the person to pick
         - There will be a button for them to proceed to the next page after they pick an answer
         - The understanding of the coding for this page (the choices)
               - If user pick choice 1
                 {
                       Direct to .19S
                 }
                 else if user pick choice 2
                 {
                       Direct to .20S
                 }

.19S - Question (page12S.java)
          - It will prompt a picture
          - It will have 2 buttons (using picture)
          - The understanding of the coding for this page
               - If user pick button 1 (explore the town)
                 {
                       Direct to .20S
                 }
                 else if user pick choice 2 (go to Sweaty Bar)
                 {
                       Direct to .??
                 }

.20S - Question (page13S.java)
         - It will show you a short story
         - There will be 2 choices for the person to pick
         - There will be a button for them to proceed to the next page after they pick an answer
         - The understanding of the coding for this page (the choices)
               - If user pick choice A
                 {
                       Direct to .21S
                 }
                 else if user pick choice B
                 {
                       Direct to .28S
                 }

.21S - Question (page14S.java)
         - It will show you a short story
         - There will be 2 choices for the person to pick
         - There will be a button for them to proceed to the next page after they pick an answer
         - The understanding of the coding for this page (the choices)
               - If user pick choice A
                 {
                       Direct to .22S
                 }
                 else if user pick choice B
                 {
                       Direct to .28S
                 }

.22S - Question (page15S.java)
         - It will show you a short story
         - There will be 2 choices for the person to pick
         - There will be a button for them to proceed to the next page after they pick an answer
         - The understanding of the coding for this page (the choices)
               - If user pick choice A
                 {
                       Direct to .23S
                 }
                 else if user pick choice B
                 {
                       Direct to .28S
                 }

.23S - Story (page16S-1.java)
        - It will show you a short story
        - It will have a button that can continue to .24S (I can try improve it which cancel out the button and use swipe instead)

.24S - Story (page16S-2.java)
        - There will be a picture of the guy facing the tiger
        - Using a splash screen and it will proceed to .25S

.25S - Story (page16S-3.java)
        - There will be a picture of the guy lying on the floor with a pool of blood
        - Using a splash screen and it will proceed to .26S

.26S - Story (page16S-4.java)
        - There will be a short story
        - It will have a button that can continue to .27S (I can try improve it which cancel out the button and use swipe instead)

.27S - Story (page16S-5.java) ******* It can be improve using only one page for the death *******
        - It will show you that you have died
        - It will have a button called restart which will lead to .3

.28S - Story (page17.java)
        - It will show you a short story
        - It will have a button that can continue to .29S (I can try improve it which cancel out the button and use swipe instead)

.29S - Story TO BE CONTINUED
        
