# Setting up your account
To add new collaborators for this project, they first need to [sign-up](https://github.com/join) for their own GitHub account.  Their username should be provided to an admin to provide edit access to this repo.

# Issues
New features, bugs, or any other work that's worth doing is tracked as an issue.  Creating issues provides transparency and enables us to track work that we feel is necessary so that it doesn't get lost.  Knowing what everybody is working on allows folks to effectively pair on common solutions, or divide and conquer for bigger problems.  Having a running list of tasks also allows each individual to self-organize by taking on new issues or creating tasks for others without waiting on coaches or mentors to dictate what needs done.

To create a new issue, simply click on the "[Issues](https://github.com/CSE-WestHS/FRC/issues)" tab at the top of the page, then click the green `New Issue` button at the top right.

<img width="1548" alt="image" src="https://user-images.githubusercontent.com/55799997/164556955-551bec3d-b5ff-4af7-893e-b8dddff4a6bd.png">

A template has been added to the repo to guide you through filling out a new issue, but don't feel obligated to use each section or feel restricted to just the fields provided.

# Feature Branches
When working on a new issue, it is a bad idea to edit the `main` branch directly.  We want to trust that the `main` branch always contains a working, tested version of the robot code.  The way we experiment and add new features -- and can therefore safely break things -- is in a new branch.

Creating a new branch is simple.  In VSCode, you can click the branch name in the bottom-left of the application, or click on the "Source Control" icon on the left hand side, click the "..." next to the source control heading, then "Checkout to..." which will allow you to select between existing branches, or to create a new one.

<img width="1145" alt="image" src="https://user-images.githubusercontent.com/55799997/164558376-d09bf7e2-e721-4101-b122-0975d7eb36de.png">

There's no standard for naming a new branch, but our recommendation would be the issue number for the feature/bug you're working on (ex: [FRC-140](https://github.com/CSE-WestHS/FRC/issues/140) for issue #140 on the FRC repo)

While working on your branch, you can deploy to the robot and test similar to how you would from main.  

**`******KEEP CHANGES SMALL!****** If it becomes too large, you may need to split your work.`**

# Pull Requests (PRs)
When you feel that your code is ready to move from your computer to our stable `main` branch, it should be submitted to GitHub as a "Pull Request".

In VSCode, make sure you've committed all of your changes to your feature branch in the "Source Control" tab.  As a best practice, you should commit often to avoid losing your work and provide a point to rollback to if everything suddenly breaks after some really good tests.  To commit, simply enter a message, and click the checkmark.

<img width="307" alt="image" src="https://user-images.githubusercontent.com/55799997/164559264-2b142231-7472-4519-a69a-e70889ce96a0.png">

When you're ready to push, you should see a blue button asking you to push to remote, or you can use the menu to push and pull.  If there are multiple people working on the same branch, you may want to pull first, address any merge conflicts, and then push the latest version to GitHub.

<img width="605" alt="image" src="https://user-images.githubusercontent.com/55799997/164559740-1cdeeecf-c29a-4cd9-be8e-5619e2df2200.png">

When you return to the homepage of this repo in GitHub, you should see a banner at the top that says a new branch has been added, and suggesting to open a PR.  You can also click on the "[Pull Request](https://github.com/CSE-WestHS/FRC/pulls)" then click the green "New pull request" button.  This allows you to compare and select the branch you want to merge into `main`.

<img width="1546" alt="image" src="https://user-images.githubusercontent.com/55799997/164560148-98672924-bc57-4d4c-a96d-f3f9edd020b0.png">

A template has been created to help guide in writing up your PR -- again, do not feel like you need to fill out everything or cannot add anything not asked for.  Your goal is to make sure the reviewers understand what your request does, how you came to your solution, and anything they may not understand just by looking at your code.

When you're done with your write-up, assign reviewers in the top-right.  Your new PR needs 2 approvals before it can be merged.

# Reviews
Doing a review is an important responsibility.  Things can be missed, code can be ugly, and unless multiple people understand it, it can become unmanageable.  Ideally, we want new folks who look at the codebase to be able to dive in, understand it, and help us update it.

- Ensure that everybody understands it.  
  - If you don't know what a variable is for, what a function does, or why we're importing a library, then ask about it.  If there's an easier way to represent it, suggest it.  If there's a simpler way to execute a function, then point that out to the submitter.
- Enforce best practices.  
  - Rather than naming the variable `private int x = 3.5;` or a function `public void do(int x){...}`, make sure are descriptive (ex: `public void adjustWheels(int distance){...}`).
  - Follow [naming conventions](https://en.wikipedia.org/wiki/Naming_convention_(programming)#Java).  Class names use CamelCase.  Methods are verbs and along with variables should be in lowerCamelCase.  Constants are UPPER_CASE separated by underscores.  Don't use digits as the first character, or special characters like !@#$%^&*() in your names.
  - Use formatting -- every time.  (in VSCode, press `Ctrl+Shift+P` then type "Format Document")
  - [Sort imports](https://geosoft.no/javastyle.html).  First list built-ins, then third-party (like `edu.wpi.first.wpilibj`), then first-party (ours, like `frc.robot.subsystem`).
  - There's tons more, but not listed here.  Help your peers, point out practices or reasoning with online resources!
- Leave comments.
  - Even if it's just to say how impressed you are with the awesome code created by the submitter, say something.
  - Highlight and comment on sections that you want to point out, suggest improvements on, or question.

Clicking on the "Files" tab is where all the action is.  The little blue square on the side is what you use to drag over a section for highlighting and comment.
<img width="1461" alt="image" src="https://user-images.githubusercontent.com/55799997/164564800-961b109f-7b67-4df1-b80c-0c652ec627a6.png">


# Testing
Prior to merging, your code needs to be tested.  Even if you only made a minor tweak since it was last tested, you need to test it again.
- Identify your testing plan.  Make sure it encompasses all of the parts that were changed in your PR.
- Make sure somebody else can test your changes.  Ideally, the person who wrote the code changes isn't the one testing.

# Merging to Main
Once you have two approvals, and have had a successful test on the robot, you can click the "Merge" button at the bottom of the PR.  Don't forget to delete your feature branch to clean-up after yourself.

If you linked your issue to your PR, then the issue will close as well.  If the issue is linked on the project board, then it will advance automatically, too.  If they were not linked, then don't forget to do some manual housekeeping on those items.