# Overview
This page lists current problems by data (starting at the creation of this page). I'll keep old problems (if we ever get to that point).
# August 9, 2017
These are problems I think we have currently with the code:
* Rules for straight are too difficult to learn. Might need better rules.
* New rules I made in the hopes of learning the pairs/3-of-a-kind/etc are too specific (i.e., how many times is this specific number in the hand?). Need to maybe generalize somehow.
* It's hard to learn the classes with lots of data entries with our current fitness function. Maybe it should be tailored to learning them?
* Maybe we should hack something by limiting what our algorithm can do, e.g., force default class to 0, and don't generate any rules for class 0 (class 0 is the "Nothing" hand)
* Understand distribution of our test dataset. One thing I might want to do is for someone to write code that will correctly label our test dataset so we can get more info from it, and get a better idea of what we are doing wrong. 
* Maybe try and see which classes our classifier is getting confused with
* Try and find problems with our current rules, and ways to fix them (maybe investigate classifier.py for this)