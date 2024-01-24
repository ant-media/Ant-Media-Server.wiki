Good news! Our documentation has moved to <a href="https://antmedia.io/docs?utm_source=github&utm_medium=wiki">antmedia.io/docs</a>.

# Git Branching
We try to have simple and easily maintainable branching structure 

<img src="images/git_branching.png" />

Here are the design considerations
- Keep the Master branch up to date. So that all branches are merged into the master. 
- Create Release Branch to isolate it from some futures features/fixes in the release plan.
- No need to have development branch. It just creates overhead for us at this stage
