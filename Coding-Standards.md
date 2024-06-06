# Back End
## shit will be written here soon
you just have to wait

<br/><br/><br/>

# Front End
## Code Structure
- Use methods/functions that already exist, instead of coding your own, eg. use any of the [Mathf](https://docs.unity3d.com/ScriptReference/Mathf.html) functions before making your own
- Order of code parts. From the top down; 
  - Variables (including accessors, classes as variables, instances)
  - [Monobehaviour Methods](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) (including Awake, Start, Update)
  - Other methods (you have coded these, they potentially get called in the Monobehaviour Methods)
- Use blank-space for code readability. Make sure code is indented (tabbed) correctly and give each chunk of code an empty line around it, <br/>
eg. anything that needs a code comment should have a gap around it
- Allow for modularity with inheritance, polymorphism, abstraction and method overloading. This also makes the code more dry and less spaghetti

## Variable Usage
- Don't hard-code values if they could be changed in Unity Editor later. Instead make them private serialised variables with `[SerializeField] private
- Anything that could change should be a variable, eg. pathfinding weights should always be 10 straight and 14 diagonal, <br/>
but they should be variables so if there is ever a need to bug test with the weights, we can change them easily
- Name variables effectively. Be specific to the thing you're naming, eg. `Player` instead of `Object`. <br/> 
But don't remove flexibility by naming the variable what it's value is, eg. `primaryColour = rgb(0, 0, 255)` instead of `blue = rgb(0, 0, 255)`
- Any variable that is needed in another script should have a public accessor, eg. player's spawn location
- ***[SerializeField] private VS public: use public for unimportant variables. we need to discuss this cause i dont know exactly when we should be using each, unless its only public accessors and everything else is serialised private (including references to other classes)***

## Code Commenting
- At the top of each class a brief summary of what the class is for and the main functions is has (if any)
- Each method should have a short sentence explaining what it does (especially for the larger methods)
- Large chunks of code within methods that might be confusing should have a comment explaining it
- Code that looks repeated, but has small differences should have comments explaining the differences, eg. checking nodes NESW of the current node

## Unused, Unneeded and/or Dead Code
- Don't leave random bits of code commented out, methods made but never called and classes just sitting taking up space.
- Please delete these lines of code, and if its a whole script, talk to the team first.
- If it needs to be saved somewhere but not used now, commit it, delete the code, then recommit. It will be in github's versions to find later.

<br/><br/><br/>

# Naming Conventions
## C#
- Classes: PascalCase
- Methods: PascalCase
- Variables: camelCase
- Constants: SCREAMING_SNAKE_CASE
- Class Instance: PascalCase
- Accessor: PascalCase
## Unity
- Objects: Plain Text
- Scripts: PascalCase
## Github
- Branches: kebab-case

<br/><br/><br/>

# Resources
The above standards use these rubrics as inspiration: 
- [ID623001 Introduction to Algorithmic Problem Solving](https://github.com/JosiahHunt/ID623001-introduction-to-algorithmic-problem-solving/blob/main/resources/rubrics/portfolio-rubric.docx)
- [Introductory Application Development Concepts](https://github.com/otago-polytechnic-bit-courses/ID607001-intro-app-dev-concepts/blob/s1-24/assessments/practical/practical-marking-rubric.md)