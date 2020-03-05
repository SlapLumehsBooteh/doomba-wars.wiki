# **03/03/20/20**

## **VERSION CHOICE:**
- Final version choice from 2019.2.13f1 to **2019.2.21f1**.

## **PROBLEMS:**
- Added gitignore scripts and deleted library files.
- Merging problems for all four of us due to working on one branch.
- Group decided instead of branching and merging that everyone will work on separate scenes.
- Controller setup was done by Kent.
  - Problems with the controller setup as Unity as input problems.
  - Solved with research and Gareth's/Glenn's help.
- Mesh colliers with the players weren't working.
  - This was because the player movement script was setup without being physics-based.
  - Glenn, Mike and Brody fixed by adding objects to work as solo colliders.
  - Mike went onto fix the rest of the collider problems.

# **05/03/20/20**

## **PROBLEMS:**
- Spent a long time on the tutorial for getting the FOV script setup but it does work.
  - There are things inside of the script (commented on) that I would like to try and add after version 1.
- Character rotation Quaternion is on a separate script on my HD that I am experimenting with and it does seem to work.
  - Problem is that I am having a hard time knowing which script to put it in and how to get it to properly linked with 
    the controller script as I am not sure how it is setup.
  - Got to make sure that Kent and I talk about that so I know what is going on.
- I have code from Code Monkey's tutorial that I think will work to make the FOV mesh bend around objects such as walls 
  and players but not around rubbish.
  - The code I acquired use RayCast2D and Physics 2D but we are working in a 3D space. I tried for a couple of hours to 
    get this to work but no luck might have to talk to Gareth or Glenn.