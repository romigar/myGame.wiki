// Add a submodule
git add -b next git@github.com:romigar/countryGuess.git

// It add a submodule repository and a file .gitmodules
cat .gitmodules

// Change a submodule branch
git config --file=.gitmodules countryGuess dev

// Pull modification in submodule
git fetch
git merge origin/dev

ou 

git submodule update --remote

// Config to get submodule summary in git status
git config status.submodulesummary 1


