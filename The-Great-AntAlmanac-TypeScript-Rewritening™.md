https://github.com/icssc/AntAlmanac/pull/411

![I spent too much time making this. Arranged the gif and text with Docs and recorded it with ScreenToGif](https://user-images.githubusercontent.com/48658337/179673704-2e9f82ea-ef99-4fd7-96af-36ce5bd82306.gif "If you don't know, this is the Jetstream Sam Thinking meme template. The original caption that made it viral was 'I should dip my balls in sulfuric acid', and usually the captions follow along similarly self-destructive and absurd lines, so the implication is that the TypeScript rewrite will be painful, but by using a meme we're posing the commentary about the difficulty in a joking way instead of a whiny way. Thank you for coming to my TED talk.")

This is a dev log about rewriting our project in TypeScript. So far the only author is @EricPedley.
# Getting Started
- First thing I did was follow the Create-React-App tutorial for installing TypeScript on our project: https://create-react-app.dev/docs/adding-typescript/

> Why TypeScript? - It makes the developer experience easier. With TypeScript, we get to know exactly what to pass as parameters to a function or what fields an object has with IDE autocomplete, and you get compiler errors for messing anything up instead of it silently failing until it shows up as a runtime error, which is a big problem for us because we don't have unit tests to automatically catch those.

- Ran the local dev server to see if everything compiled. It did locally but not on our staging environment because of a peer dependency conflict between the TypeScript version in our package and the one that `react-scripts` depends on, so I updated `react-scripts` and luckily it fixed it.

- Renamed a single file to `.tsx` and fixed the resulting compile errors. Making changes one at a time like this will temporarily mess up the git history, but once we squash and merge it will be reduced to one commit. We can add that commit to our `.git-blame-ignore-revs`, which tells `git blame` what commits to ignore, so we can ignore that one commit.

> the difference between the `.ts` and `.tsx` files is the presence of the embedded HTML-in-JS snippets like <AppBar> and such, which are called Components in React.

- Realized the huge scope of this task and split it up into 4 smaller tasks to complete, each for rewriting a different section of the codebase. This will still end up fine because we can merge them into the parent PR and then squash&merge that one, making the whole rewrite only 1 commit that we can ignore on git blame.

# Getting into the weeds
> Getting involved with more complicated details.

## Breaking down a TypeScript compiler error 🤓
- Just had a tough time rewriting the ConditionalWrapper component in TS, hoping to use this example to illustrate how to read TS error messages. Read it and then read on.
![image](https://user-images.githubusercontent.com/48658337/179870749-8887f0d8-3f00-4841-90b2-7eb714845491.png)
The error message looks intimidating but when you break it down is actually makes a lot of sense when we break it down.
> The | (pipe) character between types, like `Element | ReactElement` is a type union, meaning that either Element or ReactElement are valid. In a parameter type annotation, it means you can pass either as args and it will work. In a return type annotation, it means that you can safely assume the function will return one or the other of those types.
- First line: The part I underlined in red is just the type structure of the arrow function we're passing as an argument to forwardRef. The part underlined in green is the type that forwardRef expects as its parameter.
![image](https://user-images.githubusercontent.com/48658337/179871151-c77ee9dc-1c98-4bda-9e91-a24e671eb0a5.png)

- Second line: This is explaining _why_ the red and green types are incompatible. Their return types are different. The blue box and underline are the return type of the function we passed, and the yellow underline is the expected return type of the function we pass to forwardRef.
![image](https://user-images.githubusercontent.com/48658337/179871384-8e8b04e6-b665-489c-a24c-0642849b5c42.png)

- Third line: This explains why the function return types differ. The blue one has `Element` in the union, while the second one doesn't. This means that our function might return an Element, which is somehow incompatible with ReactElement. If we hover over `wrapper(children)`, it tells us exactly why they're incompatible (underlined in pink):
![image](https://user-images.githubusercontent.com/48658337/179871823-000a3463-5674-4c02-a015-779e545fe041.png)
  ReactElement has some properties Element doesn't such as `props`. So, if forwardRef's code calls our function and tries to access the `props` value of the returned object, it might be undefined, so it doesn't let us possible pass a value like that.
So, the fix? Change the type of children to ReactElement to guarantee it has all the right properties.

  ![image](https://user-images.githubusercontent.com/48658337/179871994-73d01bbb-902c-4706-baa3-b70545ddd4b1.png)

## More tough compiler errors 🙃

- This is harder than I thought it would be. I'm having trouble rewriting the News component because its state has two properties that are initialized to null, and later in functions it has checks for if those properties are non-falsy and their length is not zero, but the problem is that since they're intiialized to undefined, the compiler thinks that the second part that checks the length is unreachable, so it assigns the length property the 'never' type since it thinks that it won't be able to get it because that state value is undefined, even though it is updated in another function to be not undefined. Using null gives the same problem. Might have to resort to posting on StackOverflow for this one because I'm not finding existing answers, or rewrite the component as a functional component instead of a class component.

- I just type-annotated state directly on the line it was initialized and it fixed the problem. I was already passing in an interface for state as a parameter to PureComponent but I guess the type system didn't infer that `state` was of that type, so I just needed to explicitly say it. Another problem I spent a lot of time on was where ConditionalWrapper wasn't letting me pass an array of elements into it as a child, and I was confused because the specific array I was passing also contained ConditionalWrappers so I didn't see that the error was coming from the parent conditional wrapper. Once I read that, the error made sense that I was passing an array of elements, not a single one, so it couldn't cast right. I fixed it by just wrapping the list in a fragment.

## Extremely slick object unpacking 🥵
Before:
![image](https://user-images.githubusercontent.com/48658337/180634187-843c5efc-3a7e-459f-a97f-4002be32c208.png)
After:
![image](https://user-images.githubusercontent.com/48658337/180634200-0d8fe534-3771-464f-b9c0-a7d78eb445d4.png)
And all the references to state worked without any further code changes (except renaming `eventName` to `title` for consistency) 😎

## Epic TypeScript Win 🙌
![image](https://user-images.githubusercontent.com/48658337/181152178-6e1fec85-ed16-4649-b513-eee97a8e7c77.png)

Can you tell what's wrong with this code? It's not immediately clear anything is wrong, until we add *TYPESCRIPT*

![image](https://user-images.githubusercontent.com/48658337/181152612-be1224bd-2114-4a22-ad83-4f2f6f044171.png)

The string for the action is being passed to the label prop instead of the action prop like it should be. With TS, it's an easy catch. I wonder who wrote this buggy code in the first place ... 😳

![image](https://user-images.githubusercontent.com/48658337/181152897-d465358d-4d22-42e3-a34f-4f5ae105693e.png)

Edit: after scrolling through this again I spotted a mistake: when I was resetting the code back to JS for the first screenshot I even mistyped `label` as `line`, and that didn't give me any errors since the file was in JS. I probably would've caught it manually testing with the console open but catching it sooner is always better.

## Prop Drilling with functions 😵
> Picture this: a deeply nested child component needs access to some variable in an ancestor component. Let's say we have a structure like A -> B -> C -> D where A is the parent of B, and so on. The easy way, prop drilling, is for A to pass the variable as a prop to B, and B to C, and C to D. This can get confusing sometimes, so prop drilling is generally considered bad practice. If you google the term, most articles are about how to avoid it.

So, our site has a button to screenshot your schedule from the calendar view.

That component is nested like so (the box colors are referring to the annotated screenshot below):
- ScheduleCalendar (red box)
  - CalendarPaneToolbar (yellow box)
    - ScreenshotButton (green box)
![image](https://user-images.githubusercontent.com/48658337/181154168-d9ee5a75-c982-4926-a1f1-b2792058dbf8.png)

Now, the ScreenshotButton is kinda normal, it just has an onClick prop for the Button element inside itself. But looking closely you see it's pretty convoluted:

![image](https://user-images.githubusercontent.com/48658337/181154540-5dbc77c5-8112-474d-8e3e-60b49c2afcd8.png)

handleClick is a function defined in ScreenshotButton that actually creates the png and downloads it. But, that's passed to a function that it receives via props from CalendarPaneToolbar:

![image](https://user-images.githubusercontent.com/48658337/181154627-20ab07a1-52f4-4a5f-a760-8ab0d9b1cf4c.png)

And onTakeScreenshot is both the name of ScreenshotButton's parameter we're passing this arrow function to, as well as the name of a prop being passed to CalendarPaneToolbar. Basically, all this arrow function does is call logAnalytics and then pass handleClick up to a handler in its parent function:
![image](https://user-images.githubusercontent.com/48658337/181155282-37b74539-be01-4141-8cb4-25fc64166eb6.png)

This function takes the screenshot function as a parameter. It edits the canvas temporarily and then actually takes the screenshot, then resets the canvas to its original state. Basically I'm trying to say this was a pain in the ass to figure out and should probably be refactored at some point.

## The easy way to figure out function types 😎
This error (screenshot below) came up while working on converting ScheduleNameDialog to ts. Didn't take long for me but I can see how this could block someone if they don't know what dev tools to use.

![image](https://user-images.githubusercontent.com/48658337/181163912-6b5eb987-fcf5-4abf-a0ca-e5aaae4d2352.png)

The first thing I try for these is a `ctrl-f` for the function name to see where it's being used for hints. I then hover over the prop it's being passed to to see if the prop type tells me what kind of function it's expecting. In this case, no such luck because the parameter is `any` type (see below). If it isn't clear, my mouse is hovered over the word `onClick` for that dialog to pop up in VSCode.

![image](https://user-images.githubusercontent.com/48658337/181164055-d2b41133-b9a3-49bd-b983-3aa1c8b5b1e7.png)

Next, I use this crazy hack to coerce IntelliSense into telling me what the function type is:

![image](https://user-images.githubusercontent.com/48658337/181164647-b7b6e1fe-67db-4fda-a7b2-03e21ab37561.png)

Putting the function inline for some reason makes it work, and it tells me the function type. Then I just copy/paste that to the definition in our class, and it fixes the error. In my case, I also removed one of the types from the union because I knew it would be a TextArea specifically.

![image](https://user-images.githubusercontent.com/48658337/181164449-81d89f37-bd39-4ee4-bf01-b65c5132213d.png)

Bam, compiler error fixed!

## Duplicate Interface Names 🤦‍♂️
While writing the CourseDetailView component in TS I tried to use my editor autocomplete to auto-import the CustomEvent type I had defined earlier and I realized I had defined it in two places, one where the start and end times were strings, and one where they were `Date` objects. Uh-oh! The problem is that custom events only ever show the date visually, so it's using string, while the course events actually use the properties of a date object.

Ahh, it gets worse! To keep track of what day of the week the event is on, one CustomEvent uses a boolean array, while the other one just adds multiple instances for each day of the week the event is on.

The biggest problem here is that one CustomEvent takes its start and end time from an `<input type=time ...>` element and the other one gets it from who-knows-where but I did some sophisticated investigation (console.log) and found out it is indeed using `Date` objects. I'm just going to do the lazy solution and rename one of the CustomEvents and add comments on both clarifying their properties.

## Why Node server-side is awesome 
The PeterPortal API is also written in TypeScript, so I can just steal their types for the API responses. I just straight-up copypasted their type files into AntAlmanac and it just works (with minor modifications since we do some processing on the API response).
![image](https://user-images.githubusercontent.com/48658337/187598762-c9731b07-2a71-4e82-8c9a-65724dd67294.png)
![image](https://user-images.githubusercontent.com/48658337/187598861-7d5b77dd-c1bd-42a6-8d56-18907b2a8aa1.png)
![image](https://user-images.githubusercontent.com/48658337/187598790-55e7a966-6279-46ba-8ddc-0ceb825e6fd5.png)



***
Congrats on reaching the bottom! If you were curious about the background images in the code screenshots, they're frames from the movie _5 Centimeters per Second_ displayed with the [VSCode background-cover extension](https://github.com/AShujiao/vscode-background-cover).
