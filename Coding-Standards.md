# Front End (Unity and C#)
## Naming Conventions
### C#
- Classes: PascalCase
- Methods: PascalCase
- Variables: camelCase
- Constants: SCREAMING_SNAKE_CASE
- Class Instance: PascalCase
- Accessor: PascalCase
### Unity
- Objects: Plain Text
- Scripts: PascalCase
<br/>

## Code Structure
- Use methods/functions that already exist, instead of coding your own, <br/> 
eg. use any of the [Mathf](https://docs.unity3d.com/ScriptReference/Mathf.html) functions before making your own
- Order of code parts. From the top down; 
  - Variables (including accessors, classes as variables, instances)
  - [Monobehaviour Methods](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) (including Awake, Start, Update)
  - Other methods (you have coded these, they potentially get called in the Monobehaviour Methods)
- Use blank-space for code readability. <br/>
Make sure code is indented (tabbed) correctly and give each chunk of code an empty line around it, <br/>
eg. anything that needs a code comment should have a gap around it
- Allow for modularity with inheritance, polymorphism, abstraction and method overloading. <br/> 
This also makes the code more dry and less spaghetti
<br/>

## Variable Usage
- Don't hard-code values if they could be changed in Unity Editor later. <br/>
Instead make them private serialised variables with `[SerializeField] private ...`
- Anything that could change should be a variable, eg. pathfinding weights should always be 10 straight and 14 diagonal, <br/>
but they should be variables so if there is ever a need to bug test with the weights, we can change them easily
- Name variables effectively. Be specific to the thing you're naming, eg. `Player` instead of `Object`. <br/> 
But don't remove flexibility by naming the variable what it's value is, eg. don't code `blue = rgb(0, 0, 255)`
- Any variable that is needed in another script should have a public accessor, eg. player's spawn location
- ***[SerializeField] private VS public: use public for unimportant variables. we need to discuss this cause i dont know exactly when we should be using each, unless its only public accessors and everything else is serialised private (including references to other classes)***
<br/>

## Code Commenting
- At the top of each class a brief summary of what the class is for and the main functions is has (if any)
- Each method should have a short sentence explaining what it does (especially for the larger methods)
- Large chunks of code within methods that might be confusing should have a comment explaining it
- Code that looks repeated, but has small differences should have comments explaining the differences, <br/> eg. checking nodes NESW of the current node
<br/>

## Unused, Unneeded and/or Dead Code
- Don't leave random bits of code commented out and methods coded but never called.
- Please delete these lines of code, and if its a whole script, talk to the team first.
- If it needs to be saved somewhere but not used now, commit it, delete the code, then recommit. <br/>
It will be in github's versions to find later.

<br/><br/><br/>


# Back End (API Javascript, Prisma)
## Naming and style conventions
* Names that illustrate a file, variable or function's purpose.
* camelCase for all names.
* All lines should end with `;`.
* Functions should be arrow functions over traditionally declared functions.
```js 
// Correct
const exampleFunction = () => {
  // ...
};

// Incorrect
function exampleFunction() {
  // ...
}
```
* Files should follow the module style over the older commonjs.
```js
// Correct
import exampleMethod from "exampleLibrary";

// Incorrect
const exampleMethod = require("exampleLibrary");
```
<br/>

## Using least complex or convoluted approach to solutions
* If there is a built in method that does what you're intending, use that instead.
* Don't over complicate solutions and use the minimum viable solution.
<br/>

## Modularity
* Every file or method should only have one specific role (separation of concerns). E.g., controllers in one file and routes in another. Even though these will link together they accomplish different roles and should be separated.
* Keep the code DRY (don't repeat yourself).
<br/>

## Validation in CRUD methods
* Use correct [HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for each response.
* If the response requires JSON information, use the following keys:
  * "msg" for a description of the response, e.g., `"Successfully created new user!"`.
  * "data" for the JSON data requested, e.g., `{ "data": newUser }`.
* Check the request contains the correct JSON `Content-Type` header.
```js
const createUser = async (req, res) => {
  try {
    contentType = req.headers["content-type"];
    if (!contentType || contentType !== "application/json") return res.status(400).json({ "msg": "Invalid Content-Type. Expected 'application/json'." });

    // ...

  } catch (err) {

    // ...

  }
};
```
* Every request handler dealing with specific records should check it exists before continuing, even during creation.
```js
const createUser = async (req, res) => {
  try {

    // ...
    
    const user = await prisma.user.findUnique({
      "where": { "username": String(req.body.username) },
    });
    
    if (user) return res.status(403).json({ "msg": `Username: ${req.body.username} is already taken.` });

    // ...

  } catch (err) {

    // ...

  }
};
```
<br/>

## Routes
* If the route is nested within another route, add a reference to the new route within the existing routes file instead of creating a new route for that specific case. 
```js 
// Correct
// Inside of api/my/index.js
router.use("/user", userRoutes);
// Inside of api/index.js
router.use("/users", usersRoutes);

// Incorrect
// Inside of api/index.js
router.post("/my/user", createUser);
router.get("/users", getUsers);
router.get("/my/user", getUser);
router.update("/my/user", updateUser);
router.delete("/my/user", deleteUser);
```
<br/>

## Documentation
* If there is a method that is potentially confusing or does something weird, document it. This makes it easier to understand intent later.
<br/>

## Unused code
* All code created must be intended for immediate use when created. E.g., don't create a method that may help in future if it isn't actively being used now.

<br/><br/><br/>


# Github

## Naming Conventions
- Branches: kebab-case
- Wiki Pages: Capitalise Each Word
<br/>

## Cool Markdown Doc Features 
(please note that using some of the html code may make other non-plain text parts malfunction) <br/><br/><br/>

### Hide text/code with a heading and drop-down arrow 
If you want the contents to be automatically hidden: `<details>` <br/>
If you want the contents to be visible, but the option of hiding: `<details open>`
```html
<details>
  <summary> Heading of hidden things </summary> 
  [hidden things go here] 
</details>
```
<details> <summary> Heading of hidden things </summary> [hidden things go here] </details>
<br/>

### Unordered lists
```
- list item
  - sub list item
    - sub sub list item
- list item
```
* list item
  - sub list item
    * sub sub list item
* list item
<br/>

### Checkboxes
```
- [ ] is unchecked
- [x] is checked
```
- [ ] is unchecked
- [x] is checked
<br/>

### Quoting code (inline quotes and code blocks)
```
`this is an inline code quote`
```
`this is an inline code quote`

languages that work include `c#`, `js` and `bash`
````
```c#
[codeHere]
```
````
```c#
int num = 0;
if (num == 1)
{
  num = 0;
}
```
<br/><br/><br/>

# Resources
The above standards use these rubrics as inspiration: 
- [ID623001 Introduction to Algorithmic Problem Solving](https://github.com/JosiahHunt/ID623001-introduction-to-algorithmic-problem-solving/blob/main/resources/rubrics/portfolio-rubric.docx)
- [ID607001 Introductory Application Development Concepts](https://github.com/otago-polytechnic-bit-courses/ID607001-intro-app-dev-concepts/blob/s1-24/assessments/practical/practical-marking-rubric.md)