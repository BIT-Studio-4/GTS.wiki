<details>
  <summary>Sprint 1 (June 3 - June 16)</summary>

  <h2>Priorities</h2>
  <h3>Done</h3>
  <ul>
    <li>Interaction detection system</li>
    <li>API and Database creation</li>
    <li>Unity Smart Merge setup</li>
    <li>Make character controller</li>
    <li>Set up branch protection</li>
  </ul>

  <h3>In Progress</h3>
  <ul>
    <li>Create coding standards</li>
    <li>Set up wiki</li>
    <li>Concept art</li>
    <li>Brainstorm game ideas</li>
  </ul>

  <h3>Not Started</h3>
  <ul>
    <li>Create Game Manager object</li>
    <li>Create README</li>
  </ul>
  
  <h2>Development</h2>
  <h3>What went well</h3>
  <ul>
    <li>Setting up Unity Smart Merge</li>
    <li>Setting up the API and Database went smoothly</li>
  </ul>
  <h3>Problems</h3>
  <ul>
    <li>
      assuming two different owners of repos could link to the same project on a free account<br>
      ~ solved by making two repos on one account 
    </li>
    <li>Input System did not work on install, needed an update (from default install version) to work</li>
    <li>Getting the character controller to move relative to local rotation, not using world axis</li>
  </ul>

  <h2>New Priorities</h2>
  <ul>
    <li>API tables to represent the game</li>
    <li>Start developing CRUD for tables</li>
    <li>Greybox a scene to play in</li>
    <li>Make prototype 3D models</li>
  </ul>

</details>

<details>
  <summary>Sprint 2 (June 17 - June 30)</summary>

  <h2>Priorities</h2>
  <h3>Done</h3>
  <ul>
    <li>Prototype 3D models</li>
    <li>User table and endpoints in API</li>
    <li>Greyboxed scene outline</li>
    <li>Definition of done</li>
    <li>Concept art</li>
    <li>Set up wiki</li>
    <li>Create README</li>
  </ul>

  <h3>In Progress</h3>
  <ul>
    <li>Create coding standards</li>
    <li>Brainstorm game ideas</li>
  </ul>

  <h3>Not Started</h3>
  <ul>
    <li>Create Game Manager object</li>
  </ul>
  
  <h2>Development</h2>
  <h3>What went well</h3>
  <ul>
    <li>Developing the User table and it's endpoints was easy</li>
    <li>Using the concept art to greybox the scene was very straightforward and smooth.</li>
    <li>Creating low poly 3D models, simple</li>
    <li>Cherry picking cool features from several 3rd party READMEs</li>
  </ul>
  <h3>Problems</h3>
  <ul>
    <li>Accidentally merged a PR to main, requiring a second PR to fix</li>
    <li>Used wrong naming conventions mixed with sometimes using correct ones</li>
    <li>Pushed commits onto wrong branch, recommiting changes on the correct branch</li>
  </ul>

  <h2>New Priorities</h2>
  <ol>
    <li>Finish brainstorming general game ideas</li>
    <li>Create user stories for game ideas</li>
    <li>Early feature brainstorming</li>
    <li>Start delegating and developing game features</li>
    <li>API tables to represent the game and it's features</li>
    <li>Start developing CRUD for game tables</li>
  </ol>

</details>

<details>
  <summary>Sprint 3 (July 1 - July 14)</summary>

  <h2>Priorities</h2>
  <h3>Done</h3>
  <ul>
    <li>Brainstorm game ideas</li>
    <li>Create coding standards</li>
    <li>Create game manager object</li>
    <li>Create object prefabs</li>
    <li>Add collider to shelf object</li>
    <li>Add action input to user interaction</li>
    <li>Create inventory system</li>
    <li>Create place item feature</li>
    <li>Create stock shopping system</li>
    <li>Add crouch ability</li>
    <li>Link inventory to place item feature</li>
    <li>Create random buying of stock</li>
    <li>Connect example user from API to Unity</li>
  </ul>

  <h3>In Progress</h3>
  <i>Everything assigned was completed this sprint!</i>

  <h3>Not Started</h3>
  <i>Everything assigned was completed this sprint!</i>
  
  <h2>Development</h2>
  <h3>What went well</h3>
  <ul>
    <li>Prefabs and random item selling were simple</li>
    <li>Colliders were easy to set up and apply</li>
    <li>Crouch fundamentals were straightforward</li>
  </ul>
  <h3>Problems</h3>
  <ul>
    <li>Discovering end solution for crouch animation was tricky</li>
    <li>UI was difficult to get working correctly when scaling</li>
    <li>Connecting to the API is troublesome due to waiting for the API to start up</li>
  </ul>

  <h2>New Priorities</h2>
  <ul>
    <li>HUD for menus and money</li>
    <li>Player jump and sprint (with animations?)</li>
    <li>More items/structures to purchase and place</li>
    <li>Update API upon user actions</li>
    <li>Develop CRUD handlers for API interactions</li>
  </ul>

</details>

<details>
  <summary>Sprint 4 (July 26 - August 8)</summary>

  <h2>Priorities</h2>
  <h3>Done</h3>
  <ul>
    <li>HUD for menu controls and money</li>
    <li>Stop player moving in UI</li>
    <li>Fix mouse sensitivity</li>
    <li>Make UI manager</li>
    <li>Restrict API to authorized users</li>
    <li>Make customers that buy stock</li>
    <li>Show price too high feedback</li>
    <li>Make items only placeable on shelves</li>
    <li>Deploy new API</li>
  </ul>

  <h3>Not Started</h3>
  <ul>
    <li>Show sale price of items</li>
  </ul>
  
  <h2>Development</h2>
  <h3>What went well</h3>
  <ul>
    <li>Copying old work to get API authorization</li>
    <li>Working with UI Toolkit, benefiting from knowledge of web development</li>
    <li>Making UI manager was smooth</li>
    <li>Working with UI manager to stop player from moving when menu is open</li>
  </ul>
  <h3>Problems</h3>
  <ul>
    <li>Did not get to implement any CI or QA features</li>
    <li>Getting two types of price feedback to work together took lots of debugging to figure out</li>
    <li>Needed lots of research, solved by doing research</li>
    <li>Merging features at the end of sprint </li>
  </ul>

  <h2>New Priorities</h2>
  <ul>
    <li>Player jump and sprint (with animations?)</li>
    <li>Create playtesting form</li>
    <li>Automate build process</li>
    <li>Add files to gitignore</li>
    <li>Stop player from being able to softlock by buying the perfectly wrong amount</li>
    <li>Connect game information to API</li>
  </ul>
</details>

<details>
  <summary>Sprint 5 (August 9 - August 22)</summary>

  <h2>Priorities</h2>
  <h3>Done</h3>
  <ul>
    <li>Create playtesting form</li>
    <li>Automate build process</li>
    <li>Show sale price of items in inventory</li>
    <li>Create ghost object to show where item is being placed</li>
    <li>Limit specific user requests to accept only id</li>
  </ul>

  <h3>Not Finished</h3>
    <li>Connect game information to API</li>

  <h3>Not Started</h3>
  <ul>
    <li>Add files to gitignore (no longer planned)</li>
    <li>Stop player from being able to softlock by buying the perfectly wrong amount</li>
  </ul>
  
  <h2>Development</h2>
  <h3>What went well</h3>
  <ul>
    <li>Automatic build process was easy to implement</li>
    <li>Limiting API user requests was smooth</li>
  </ul>
  <h3>Problems</h3>
  <ul>
    <li>GitHub pull request bug where new reviews were stale, fixed by closing and reopening the pull request</li>
    <li>Documentation for external services lack information</li>
    <li>Making changes after fixing merge conflicts caused more conflicts, required manual resolution</li>
  </ul>

  <h2>New Priorities</h2>
  <ul>
    <li>Tell player not to place shelves on walls</li>
    <li>Teach player how to play</li>
    <li>Prevent softlocking</li>
    <li>Show players why they are playing (storytelling/worldbuilding)</li>
    <li>Give players a goal</li>
  </ul>
</details>

<details>
  <summary>Sprint 6 (August 23 - September 5)</summary>
  
  ## Priorities
  ### Done
  - Prevent softlocking when player tries to spend all money on shelves
  - Tell player not to place shelves on walls
  - Customers walk around outside
  - Run and jump ability
  - Prevent shelves being placed on shelves
  - Deploy API with Azure and Docker
  - Update API whenever player stats change

  ### Not Started
  - Give players a goal
  - Teach player how to play
  - Bulk buy stock
  
  ## Development
  ### What went well
  - Some priorities got done
  - Run and jump is a very simple task so it was smooth
  - Accidentally implemented only being able to place objects inside store
  - Error pop ups was easy
  - Discovered cool method to get fields/properties from any type of object

  ### Problems
  - Not everything got done
  - Scope creep
  - Docker is very hard to work with, too many extra steps

  ### New Priorities
  - Give players a goal (earning money)
  - Teach player how to play (tutorial)
  - Bulk buy stock
  - Grid assisted placement
  - Automatic builds on hotfix branches
  - Fix database connection to API
  - Show version in game
  - Automatic testing for API
  
</details>

<details>
  <summary>Sprint 7 (September 6 - September 19)</summary>
  
  ## Priorities
  ### Done
  - Version number shows in game
  - Tutorial text at start of game
  - Bulk buy stock
  - Pause menu and quit button
  - Grid assisted structure placement
  - Automatic API testing
  - Total cost in Store updates colour when money updates
  
  ## Development
  ### What went well
  - All features/tasks got done
  - Total cost money color update, and auto build in hotfix branch was easy
  - API testing mostly straightforward
  - Displaying version number was easy

  ### Problems
  - Figuring out how to make a grid based building system that isn't global, solved by finding the grid component
  - Figuring out how to check player progress to automatically update tutorial, did not solve
  - Writing code in a system written by someone else is a challenge 

  ### New Priorities
  - Controller support for GUI
  - Being able to walk slower
  - Tutorial/goal updates automatically
  - Show what tab is actively open
  - Multiplier button UX
  - Validation for user input in API
  - Show all controls in pause menu
  
</details>

<details>
  <summary>Sprint 8 (September 20 - September 27)</summary>
  
  ## Priorities
  ### Done
  - Controller support for GUI
  - Being able to walk slower
  - Show what tab is actively open
  - Validation for user input in API

  ### Not finished
  - Tutorial/goal updates automatically

  ### Not started
  - Multiplier button UX
  - Show all controls in pause menu
  
  ## Development
  ### What went well
  - Validation for user input in API simple

  ### Problems
  - Regex error statements are less than optimal

  ### New Priorities
  - Add sound to game
  - Add checkout to game
  - Fix material bug
  
</details>

<details>
  <summary>Sprint 9 (October 15 - October 28)</summary>
  
  ## Priorities
  ### Done
  - Fix controller support
  - Fix material bug
  - Save states

  ### Not finished
  - UI UX
  - Unit tests

  ### Not started
  - Reactive tutorial
  
  ## Development
  ### What went well
  - Hotfixing was efficient and effective
  - Request methods for API saving was a lot smoother than expected
  - Making models use one material was easy (fixing ghost object)

  ### Problems
  - Went out of scope, large issue (save system)
  - Pushing unrelated changes to branches, solved by manually undoing

  ### New Priorities
  - Make load system
  - UI menu unlock/lock mouse system
  - Dev cheat console
  
</details>