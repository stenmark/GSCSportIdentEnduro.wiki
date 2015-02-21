## INTRODUCTION
This is an attempt to explain how the current solution of the GUI updating works. And why i have problems with it.

I use The SectionPageAdapter and Fragments to create "swishable" tabs with different information views. This is supposedly the way to work according to current best practice for Android GUI. At lest thats what i found when googling it.

This articale explains how its done for the "CompManagementFragment" but it essentially works the same for all fragments.

***


## APPLICATION CREATION AND HANDLE FRAGMENT/ACTIVITY REFERENCE HANDLE HANDSAHKE
So lets start wit the first issue.
When the MainActivity is started the sectionPageAdapter is created by the OnCreate call. I have some template code that creates the sectionPager and the Fragments assoicated with it.
The problem is that i have found no good way of letting the MainActivity and the fragments know about it each other. The current solution is Statics in the "MainApplication" class. Which sucks!

This flowcharts tries to explain it.
[Full res image](https://raw.githubusercontent.com/stenmark/GSCSportIdentEnduro/master/doc/application_creation.JPG)
![](https://github.com/stenmark/GSCSportIdentEnduro/blob/master/doc/application_creation.JPG)
So what seems to happen, is that sometimes fragments and/or MainActivity goes out of scope and is then created again by the system (By i.e. orientation change, application minimized, fragment is "swished" out of view, or what ever reason Android decides to deallocate stuff). 
And here comes the problems, sometimes the MainActivity is deallocated, but not the fragment and vice versa. Which means that this sync of handles can fail -> total breakdown of the app.



***
## UPDATING THE COMPETITION MANAGEMENT GUI
So here is my solution to updating the GUI. It sucks and is complicated.
I have yet not understood how to ensure that a fragment is always updated correctly.

I have three main scenarios. 
1. Either the fragment knows that it need to be updated because some event occurred internally in the fragment (i.e. button pushed in this fragment).
2. Or some external object has been updated which affects this fragment. Either from the MainActivty or from an other fragment. (i.e. an SI card was read by the MainActivity and new card data shall be added)
3. The fragment comes in view and need to be drawn.

So here is the problem. It seems like the fragment cannot allways be updated from an external part. So when for example the Activity calls the listCompetitors for GUI update, its not sure that the acctual GUI components are available to write to. 
My solution, create boolean called "inView" that keeps track of the GUI, if the GUI is writable, then it will update it right now. If not, nothing happens to the GUI only the underlaying variables (e.g. Competition object) is updated. The GUI is updated when the fragment comes into view the next time.

This approach is very difficult to overview. I have found it problematic to make sure that the GUI is always updated correctly.

### The fragment comes into view
Here is an attempt to explain "3" from above, the GUI comes into view.
[Full res image](https://raw.githubusercontent.com/stenmark/GSCSportIdentEnduro/master/doc/update_fragment_when_it_comes_inView.JPG)
![](https://github.com/stenmark/GSCSportIdentEnduro/blob/master/doc/update_fragment_when_it_comes_inView.JPG)

### The GUI is updated by an external object
Here is an attempt to explain "2" from above, an external object calls listCompetitors() to order an update of the GUI.
[Full res image](https://raw.githubusercontent.com/stenmark/GSCSportIdentEnduro/master/doc/update_fragment_from_external.JPG)
![](https://github.com/stenmark/GSCSportIdentEnduro/blob/master/doc/update_fragment_from_external.JPG)
