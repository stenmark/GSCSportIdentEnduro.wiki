This is an attempt to explain how the current solution of the GUI updating works. And why i have problems with it.

I use The SectionPageAdapter and Fragments to create "swishable" tabs with different information views. This is supposedly the way to work according to current best practice for Android GUI. At lest thats what i found when googling it.

So lets start wit the first issue.
When the MainActivity is started the sectionPageAdapter is created by the OnCreate call. I have some template code that creates the sectionPager and the Fragments assoicated with it.
The problem is that i have found no good way of letting the MainActivity and the fragments know about it each other. The current solution is Statics in the "MainApplication" class. Which sucks!

This flowcharts tries to explain it.
[Full res image](https://raw.githubusercontent.com/stenmark/GSCSportIdentEnduro/master/doc/application_creation.JPG)
![](https://github.com/stenmark/GSCSportIdentEnduro/blob/master/doc/application_creation.JPG)
So what seems to happen, is that sometimes fragments and/or MainActivity goes out of scope and is then created again by the system (By i.e. orientation change, application minimized, fragment is "swished" out of view, or what ever reason Android decides to deallocate stuff). 
And here comes the problems, sometimes the MainActivity is deallocated, but not the fragment and vice versa. Which means that this sync of handles can fail -> total breakdown of the app.