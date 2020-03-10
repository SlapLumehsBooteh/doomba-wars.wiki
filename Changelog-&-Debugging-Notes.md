# **03/03/20/20**

## **VERSION CHOICE:**
- Final version choice from 2019.2.13f1 to **2019.2.21f1**.

## **PROBLEMS:**

**Brody**
- Added gitignore scripts and deleted library files.
- Merging problems for all four of us due to working on one branch.
- Group decided instead of branching and merging that everyone will work on separate scenes.
**Kent**
- Controller setup was done.
  - Problems with the controller setup as Unity as input problems.
  - Solved with research and Gareth's/Glenn's help.

**Brody & Mike**
- Mesh colliers with the players weren't working.
  - This was because the player movement script was setup without being physics-based.
  - Glenn, Mike and Brody fixed by adding objects to work as solo colliders.
  - Mike went onto fix the rest of the collider problems.

# **05/03/20/20**

## **PROBLEMS:**

**Brody**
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

# **07/03/20/20**

## **PROBLEMS:**

**Brody, Daniel, Kent & Mike**
- Not a lot of work was done this lesson.
  - Didn't meet the first deadline I set for the project.
  - I think we could of had everything done on time but as long is it is all done by the end of Tuesdays lesson for a full 
    week of testing while working on extras then I will be happy.

# **10/03/20/20**

## **PROBLEMS:**

**Brody, Daniel and Kent**
- GitHub Issues.
  - We are all working on the master branch (since day 1 this was decided) which isn't optimal in my opinion as we have 
    had a lot of issues so far but we are all working on different scenes.
  - Merging scenes between Kent and I while trying to test things such as the rotation and fov with the new control system 
    was either crashing or throwing a tonne of errors including deleting the fov prefab TWICE leading me to remaking it 
    and setting it up.

**Brody & Daniel**
  - Pulling from the repository or trying to merge was leading to a loss of scenes and assets on the computer working on.
    - Brody went through and made a backup copy incase there was a major flaw with GitHub.

**Brody & Kent**
- Have been having trouble with the control inputs not working after coming back from the weekend of it working.
  - Tried fixing what we had to be setup like the Friday session but the project reckons there was no differences and that 
    it should of worked.
  - Gareth showed us his SAE Arcade Machine input GitHub repository (v1) which is on the Google Site.
  - We changed our controller system to be based off of his.
  - It works for us after some tinkering from Kent and guidance from Gareth.
- FOV & Rotation
  - Field of View screwed up multiple times with merging but in all current versions on Brody 2 scene it works as well as 
    Kent's scene.
  - Had to change the values to get the FOV to fit the scale of the game when the first merge broke the prefab.
  - Rotation of the player was setup on the original movement scripts towards the start of class.
    - Change of the new player control system meant that I had to come up with a totally new way of getting the player to 
      rotate.
    - You can see the testing done by Gareth and I for the rotation in the GameManager_Test1 script.
    - It now works thank god. There is the problem of it snapping back when the stick is not in use but this will be 
      changed before the final build.