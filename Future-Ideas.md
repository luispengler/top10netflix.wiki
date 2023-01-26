Welcome to the top10netflix wiki!

In the future I want to:

* Display the list without opening the trailers, but prompting you to do so. I am already implementing this, but there are still some bugs. See an example below:
```
luispengler in ~ λ top10 
The top 10 are the following: 
Dog Gone 
The Pale Blue Eye 
Glass Onion: A Knives Out Mystery 
The Hatchet Wielding Hitchhiker 
Sing 
Roald Dahl's Matilda The Musical 
Puss in Boots 
A Quiet Place Part II 
Trolls 
Disconnect: The Wedding Planner 
 :: Would you like to see the trailers? [Y\n] n 
You answered no, exiting... 
```
If you answered yes, then it would try to load the trailers. So far, it already does, but when I exit mpv with "q" it still prompts me if I want to watch the trailers.

* Another cool thing is passing opions to the "top10" command for specific outputs. If you wanted to display uniquely top 10 movies (sometimes a movie has already been on the top 10 last week and you already watched it, or you are not interested in it) you could have an option to do so. For instance, this could be done with this command: "top 10 -u"