https://github.com/icssc/AntAlmanac/pull/411

![spent too much time making this. Used Google Docs, inserted gif and recorded on ScreenToGif](https://user-images.githubusercontent.com/48658337/179673704-2e9f82ea-ef99-4fd7-96af-36ce5bd82306.gif)

- First thing I did was follow the Create-React-App tutorial for installing TypeScript on our project: https://create-react-app.dev/docs/adding-typescript/

> Why TypeScript? - It makes the new-developer experience easier. With TypeScript, we get to know exactly what to pass as parameters to a function or what fields an object has with IDE autocomplete, and you get compiler errors for messing anything up instead of it silently failing until it shows up as a runtime error, which is a big problem for us because we don't have unit tests to automatically catch those.

- Ran the local dev server to see if everything compiled. It did locally but not on our staging environment because of a peer dependency conflict between the TypeScript version in our package and the one that `react-scripts` depends on, so I updated `react-scripts` and luckily it fixed it.

- Renamed a single file to `.tsx` and fixed the resulting compile errors. Repeated another time before realizing this was going to make untangling the git history hard. So, now I'm renaming every single file to `.ts` or `.tsx` and pushing it as one commit, then adding that commit to our `.git-blame-ignore-revs`, which tells `git blame` what commits to ignore, so we can ignore the 'rename to ts` commit. One problem I had was trying to compile with all the files only renamed without modifying code. There are lots of compile errors and I don't know how to run the compiler with strict checking off since it's layered behind the `react-scripts build` script, so I can't just pass arguments directly.

> the difference between the `.ts` and `.tsx` files is the presence of the embedded HTML-in-JS snippets like <AppBar> and such, which are called Components in React.
