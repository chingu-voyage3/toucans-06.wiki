# Overall Goal
Create a responsive, pixel perfect, and functionally complete copy of the agency website front page.

- We'll attempt to copy the design and function of the page to the best of our abilities.
- If there's some function we can't copy, we'll leave a placeholder.
- Also, we can add to or modify the design if we feel we can do better. 

## Vision
Work together, support one another, and learn from one another to finish our project.

## Schedule
- [Voyage3 Remote Dev Schedule](https://medium.com/chingu/the-voyage-3-remote-developer-project-process-2eda5aea2d51)

|            |       |       |       |           |       |       |       | Goal          |
| ------     | :---: | :---: | :---: | :---:     | :---: | :---: | :---: | ------------- |
| **Week 1** | 12/6  | 12/7  | 12/8  | 12/9      | 12/10 | 12/11 | 12/12 |               |
| **Week 2** | 12/13 | 12/14 | 12/15 | 12/16     | 12/17 | 12/18 | 12/19 |               |
| **Week 3** | 12/20 | 12/21 | 12/22 | 12/23     | 12/24 | 12/25 | 12/26 |               |
| **Week 4** | 12/27 | 12/28 | 12/29 | 12/30     | 12/31 | 1/1   | 1/2   |               |
| **Week 5** | 1/3   | 1/4   | 1/5   | 1/6       | 1/7   | 1/8   | 1/9   |               |
| **Week 6** | 1/10  | 1/11  | 1/12  | 1/13      | 1/14  | 1/15  | 1/16  |               |
| **Week 7** | 1/17  | 1/18  | 1/19  | **1/20**  | 1/21  | 1/22  | 1/23  | MVP Due       |

## Process (Work in Progress - WIP)

- [Build-to-Learn (B2L) Process](https://medium.com/chingu/voyage-build-2-learn-roadmap-ba4e25dda59e)

### Standups
Daily Slack "standups" answering these three questions:
  - What I did today?
  - What I’m working on tomorrow?
  - Is there anything blocking my path? (ex. I need to lear x, I don’t understand y)

**or**

Slack "standups" every three (3) days answering these questions:
  - What I did in the last 3 days?
  - What I’m working on in the next 3 days?
  - Is there anything blocking my path? (ex. I need to lear x, I don’t understand y) 

### GitHub Issues and Project Board
We'll start out with at least the following 

## Our Stack
- HTML5
- CSS3
  + Flexbox
  + Grid
  + Bootstrap (if needed)
- JavaScript
  + jQuery (if needed)

## Git and GitHub Process
We will host the site from the `master` branch. All pull requests will be merged into the `staging` branch and once it's determined that the changes are successful, with no additional bugs (through manual testing), the project manager will merge from the `staging` branch to the `master` branch for publication.

Each person's work will be done in their own fork and in a separate branch. Here are some helpful links regarding a similar Git process:

- https://github.com/freeCodeCamp/freeCodeCamp/blob/staging/CONTRIBUTING.md#forking-the-project
- https://github.com/freeCodeCamp/freeCodeCamp/blob/staging/CONTRIBUTING.md#create-a-branch
- https://github.com/freeCodeCamp/freeCodeCamp/blob/staging/CONTRIBUTING.md#creating-a-pull-request
- https://github.com/freeCodeCamp/freeCodeCamp/blob/staging/CONTRIBUTING.md#common-steps

## Coding Standards
### HTML
- Large sections are separated with a comment formatted like this: `<!--SECTION NAME, BUILT BY NAME-->`
- Small chunks of code within sections are separated with a comment formatted like this: `<!--short name-->`
- Id names are simple and short. Long id names are formatted like this: `<div id="long-id-name"></div>`
- Class names are simple and short. Long class names are formatted like this: `<div class="long-class-name"></div>`
- All styles must be in the CSS file. No inline styles or `<style>` tag in the HTML file.
- All JS must be in the JS file. No scripts in the HTML file.

### CSS
- Id selectors are only used for JS. Never use an id selector for CSS styles.
- Class selectors are used for CSS styles.

### JavaScript
- Don't Repeat Yourself (DRY) code as often as possible
- Variable, Function, Class, etc... names should be as semantic as possible.
  - DON'T DO: `for (let i=...) {};` or `let s=...`
  - DO: `for (let styleIndex=...){};` or `let styleFinder=...`