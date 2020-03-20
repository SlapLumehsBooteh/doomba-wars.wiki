# **03/03/20/20**

## **VERSION CHOICE:**
- Final version choice from 2019.2.13f1 to **2019.2.21f1**.

## **PROBLEMS & SOLUTIONS:**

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

## **PROBLEMS & SOLUTIONS:**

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
  - I think we could have had everything done on time but as long is it is all done by the end of Tuesdays lesson for a 
    full 
    week of testing while working on extras then I will be happy.

# **10/03/20/20**

## **PROBLEMS & SOLUTIONS:**

**Brody, Daniel and Kent**
- GitHub Issues.
  - We are all working on the master branch (since day 1 this was decided) which isn't optimal in my opinion as we have 
    had a lot of issues so far but we are all working on different scenes.
  - Merging scenes between Kent and I while trying to test things such as the rotation and fov with the new control system 
    was either crashing or throwing a tonne of errors including deleting the fov prefab TWICE leading me to remake it 
    and setting it up.

**Brody & Daniel**
  - Pulling from the repository or trying to merge was leading to a loss of scenes and assets on the computer working on.
    - Brody went through and made a backup copy in case there was a major flaw with GitHub.

**Brody & Kent**
- Have been having trouble with the control inputs not working after coming back from the weekend of it working.
  - Tried fixing what we had to be set up like the Friday session but the project reckons there was no differences and that 
    it should have worked.
  - Gareth showed us his SAE Arcade Machine input GitHub repository (v1) which is on the Google Site.
  - We changed our controller system to be based on his.
  - It works for us after some tinkering from Kent and guidance from Gareth.
- FOV & Rotation
  - Field of View screwed up multiple times with merging but in all current versions on Brody 2 scene it works as well as 
    Kent's scene.
  - Had to change the values to get the FOV to fit the scale of the game when the first merge broke the prefab.
  - Rotation of the player was set up on the original movement scripts towards the start of class.
    - Change of the new player control system meant that I had to come up with a totally new way of getting the player to 
      rotate.
    - You can see the testing done by Gareth and I for the rotation in the GameManager_Test1 script.
    - It now works thank god. There is the problem of it snapping back when the stick is not in use but this will be 
      changed before the final build.

# **13/03/20/20**

## **PROBLEMS & SOLUTIONS:**

**Brody & Daniel**
- Pushing Daniel's game for UI.
  - His game has repeatedly deleted files on his end and won't push the project from any computer he tries to push it 
    from.
  - Decision-making time came when Kent and I couldn't fix whatever was happening on his end. Gareth was also at a loos 
    why he was having so many problems.
    - Decided to make a quick backup of his current version and then delete the original so it was removed from the repo.
    - From there I gave him my version of the project that has all the updated scenes and nothing missing that we needed 
      to keep.
    - It had about 50% of his work apparently but he managed to pull some from his other project.
  - Crisis overall averted.

**Brody**
- Tested on the arcade machine.
  - The rotation was working smoothly even though we went with the smooth rotation system rather than snapping.
  - Players 2,3 & 4 were not working at the time as they hadn't been set up to move, rotate or collect. Pretty big 
    oversite.
  - Trash models.
    - Rolling around the floor non-stop.
      - Changed to kinematic and mesh collider to stop the rolling.
    - Falling through the floor in some instances.
      - Above fix also fixed this project.
    - Scaling of the trash seemed too large for the level.
      - Once Mike implemented the final level design for the manor I went through and scaled it to fit the screen, as well 
        as the Roombas and trash, were fit to scale. This took an hour or two of testing with a friend at home that night 
        but I think it works well now.

# **14/03/20/20**

## **PROBLEMS & SOLUTIONS:**
**Brody, Daniel, Kent & Mike**
- FOV stopped working.
 - Had to re-implement from the prefab and everything worked fine.
- Knife added but the import failed halfway through and then the textures failed to import as well.
  - Exported the knife again and it seemed to work.
  - Fixed textures on the knife by changing back to Lambert Shaders rather than Arnold Shaders.
  - Imported into Unity and the model looks good now but needs to be attached to the player.
- Lighting on the newly scaled room needs adjusting to fit the size.

# **17/03/20/20 - 19/03/20**

## **PROBLEMS & SOLUTIONS:**
**Brody**
- FOV still works but Mesh Collider has changed shape to a rectangle making it have two dead areas that interact with the 
  trash.
  - No fixes been found.
  - Tried remaking the prefab.
  - Tried remaking the mesh collider.
  - Tried making new colliders.
  - Tried making a collider in the script but my scripting wasn't working.
- Rotation snapping still going after about a week of fixing.
  - Had help from Josh McCormick, Gareth, Kent and Glen but I haven't been able to find a solution.
  - All problem solving should be commented out on the script itself to show work.

# **20/03/20/20 - 19/03/20**

## **PROBLEMS & SOLUTIONS:**
**Brody & Mike**
- In-game UI.
 - Mike went and added a timer to the game as originally intended.
 - Had trouble showing the numbers but managed to get it down with no decimal place and so it wasn't displaying on the screen.
 - I (Brody) setup the scoring UI. No real issues there apart from remembering after the fact that I should have done it 
   in TMP.
  - Not as flashy as we wanted it but it works for a prototype.
**Daniel**
- Managed to push through all of his UI to us but the scoreboard at the end isn't connected.
  - Currently 4:12 pm and if we don't get it attached it is no big deal, at least we have shown the concept of wanting one in.
**Brody**
- UI needed some aesthetic changes and scaling as it was built for what I can assume to be free aspect which made it look 
  pretty small on normal screens.