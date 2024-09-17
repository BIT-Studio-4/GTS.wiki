## Sprint timeline
### Week 1
Friday~ Sprint plan <br/>
### Week 2
Friday~ Code deadline (before class) - start code reviews <br/>
Monday~ Code reviewed & merged deadline - do hotfixes <br/>
Tuesday~ Sprint Review, Deploy and Retrospective <br/>

## Sprint complexity and velocity
### Complexity values
* Small - 1
* Medium - 2
* Large - 4
### Calculating velocity
A sprint's velocity is the combined complexity of a given sprint. The formula for calculating velocity is simple, e.g., a sprint with 5 small issues, 3 medium issues and a large issue would be: `(5 x 1) + (3 x 2) + (1 x 4) = 15`.

## End of Sprint Tasks
### Hotfix
- Change version number in Project Settings reflect the completion of each sprint
- Ensure all features work and don't conflict in weird ways
- Small resource improvements (reduce console spam, delete unused files, etc)
### Deployment
- Any API changes need to be updated on the Azure server
- Make release in main repo with auto build files 
  - if you rename the exe file, rename the data folder too eg. `game.exe` must be paired with `game_Data` folder