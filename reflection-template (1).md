# Assignment 3 - Individual Reflection

**Name:** __camilo_ gomez___ **Team:** _3_____ **GitHub username:** _juancamilojimenezviby9-sudo___

**Rules:**
- **Max 1 page.** Send it separately to your teacher; do not put it in the repo.
- Answer with examples from **your own** code and git history, and link to commits or PRs.

**How it is graded:**
- **G:** correct answers with an example.
- **VG:** you explain **why**. Connect the concepts, justify your choices, and say what would happen otherwise.

---

### Git & workflow

**1. Concepts.** Using something you actually did in this project, explain how a change moves through the **working tree → develop/staging area → commit**, and what a **branch** are.
*(VG: also explain what a **tag** is and, if you made one, link it.)*


**1. PR = add header-footer-sidebar- #15
In my groupeprject, I worked in the CSS and HTML files to make the first version of the website leyout. These changes were first in the working tree, where I made the header-footer-sidebar and just played with the styling to see what the team liked.

When we agreed what changes we wanted to keep, I used git add to move the files that I wanted to save. After that, I used git commit -m "add header-footer-sidebar" to add the changes to github history.

A branch is like a copy of the project that you can workon or experiment on without risking to change the main project, and when the work on the branch is done, you make a pull request to see of your changes is approved by the team.

tag is a lable that you give to a commit, that marks a version of that commit. for exemple if i made a header and footer with a tag and then updated the header and footer, I would the call the new commit tag 1.1 or 2.0
so tags marks commits in what order they came in.

**2. Workflow.** Describe the steps you took from starting a feature to having it live on GitHub Pages. Link to **your PR** and to **one PR you reviewed**. Why does the team not commit directly to `main`?

**2. PR = add header-footer-sidebar- #15
  pr reviewed = Added header links and styled them according to figma sketch, linked …- #30

  we decided to work with tickets and only make the branches from those tickets for simplisity and easy to understand with the ticket name. Afetr the work was done we send a pull request to the team, so we commited our branch and pshed it and the created a Pr in Github.

  The meaning of doing this and not to push directly to main is to give the team time to reviwe the code before mergin it and not risking to braking the code and the team can work on different parts of the project at the same time. for exemple in my review of my teamate code the whole team had time to review his code and suggest some changes if we feelt like, I approved it because I did not see any problems with his code.

 when the team is approves your code then they merge your changes to the main branch and the ticket that you took the branch from is now done, so you can go back and tack an other ticket undtil the project is finished.

when the project is finished and the project is ready to be send live, all this can be done in Github.
Github builds your website and give you a url adress so that you can find it online when it is finished

**3. (VG) Merge conflict.** Link to the PR or commit where you resolved your conflict.
- What caused it?
- What did the conflict markers show?
- What did you keep and why?
- How did you check that the site still worked?

**3. implement common js- #86

we were implementing a common js file for the logic of the website and I and a teammate were working in the same file, the puzzle.html file form line 7 to 9 was changed and I was was a step behind and had some extra files that we did not need. so when I try to push my branch I got merge conflict.

when I commited the merge conflict apear in github with an X on the merge button. and it showed the lines I have in mine and the changes that was made with the text conflit must be resolved before merging

we keeped the changes that was implemented by my teammate, because it was made corectly and mine hade som extra files that was not needed

I checked locally by copy and paste her changes locally and it worked.

**4. CI/CD (short).** In 2–3 sentences, what are CI and CD, and how does merging to `main` relate to deploying your site?
*(VG: suggest one simple automatic check you would add to this project's pipeline, and when it should run.)*

**4. CI and CD is a process when working on a project makes the development go forward by testing and implementing new changes. continuous testing wit CI would be like making pull requests and revewing others code and the CD would be approving the code and merging the branch to main so that the code would be implemented in the new main.


---

### JavaScript: datatypes & conditional logic

**5. Datatypes.** Name the datatypes you worked with in *your* code (e.g. string, number, boolean, array, object, `null`). Give one code example. 
*(VG)*: say how you handled `null`, an empty array or a boolean on the page.

**6. Conditionals.** Show one `if/else`, `switch` or ternary from *your* code.
- What does it decide?
- *(VG)* Why did you choose that structure over the alternatives?
- *(VG)* Why did you use `===`, and where do truthy/falsy values matter in your code?


**6. pr = js logic and text- #69

I made a if / else withe a toggle function on the button to each game so that I could display one game at the time and then display difault main if nune is selected.

why I chose to use this method was because I thought it was going to be the easest way to display and disapear the games with one cklick also I was going to display all info and image in the same div so I did not see why I needed other method.
now there are better ways to do this but at the time this was the best and easiest way for me to do it.....haha

I used === in each games if statment to determin if the game I pressed was displayed or not and if the game was displayed then no other game could be desplayed at the same time. and the same was If the game was not displayed then it would go back to the defult main content.