https://github.com/icssc/AntAlmanac/pull/411

![spent too much time making this. Used Google Docs, inserted gif and recorded on ScreenToGif](https://user-images.githubusercontent.com/48658337/179673704-2e9f82ea-ef99-4fd7-96af-36ce5bd82306.gif)

- First thing I did was follow the Create-React-App tutorial for installing TypeScript on our project: https://create-react-app.dev/docs/adding-typescript/

> Why TypeScript? - It makes the developer experience easier. With TypeScript, we get to know exactly what to pass as parameters to a function or what fields an object has with IDE autocomplete, and you get compiler errors for messing anything up instead of it silently failing until it shows up as a runtime error, which is a big problem for us because we don't have unit tests to automatically catch those.

- Ran the local dev server to see if everything compiled. It did locally but not on our staging environment because of a peer dependency conflict between the TypeScript version in our package and the one that `react-scripts` depends on, so I updated `react-scripts` and luckily it fixed it.

- Renamed a single file to `.tsx` and fixed the resulting compile errors. Making changes one at a time like this will temporarily mess up the git history, but once we squash and merge it will be reduced to one commit. We can add that commit to our `.git-blame-ignore-revs`, which tells `git blame` what commits to ignore, so we can ignore that one commit.

> the difference between the `.ts` and `.tsx` files is the presence of the embedded HTML-in-JS snippets like <AppBar> and such, which are called Components in React.

- Realized the huge scope of this task and split it up into 4 smaller tasks to complete, each for rewriting a different section of the codebase. This will still end up fine because we can merge them into the parent PR and then squash&merge that one, making the whole rewrite only 1 commit that we can ignore on git blame.