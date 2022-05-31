# UI Design

When designing the UI of Notipie, I tried to maximize usability, and minimize
complexity of the interface.

## Inspirations

My main inspirations for the interface were [Apple Human Interface
Guidelines]<!-- [^1] --> and [Google's Material Design]<!-- [^1] -->, but by far
the most inspiration was taken from [Github Primer]<!-- [^1] -->.

I tried to break down what is useful, what is unnecessary in my project, and
extract only the essentials for my design.

[Apple Human Interface Guidelines]: https://developer.apple.com/design/human-interface-guidelines/
[Google's Material Design]: https://material.io
[Github Primer]: https://primer.style

## Final design

### The card

The card is a building block for the entire user interface. It provides the
most interaction in the whole application, therefore it had to be designed with
clearly laid out information and intuitive controls.

<img src="./img/card_labeled.png" width="360px" alt="The card with labeled elements" title="The card with labeled elements" />

The card itself consists of several elements:

1. logo, it can be an image or automatically generated SVG from the first two
   letters of the app's name,
2. indicator, whether the notification has been seen or not,
3. title of the notification,
4. subtitle,
5. body, that collapses after it reaches a certain length, so that an ellipsis
   appears (`[...]`),
6. information about what app sent the notification and when it happened,
7. controls to archive, mark as read, or go to external site connected with the
   notification, like a certain build on Jenkins, or the notification page on Github.

<img src="./img/card_guides.png" width="360px" alt="The card with guides" title="The card with guides" />

The card was also designed with aesthetics in mind. All elements were carefully
positioned and aligned, so they are not only pleasant to look at, but also have
some features important for visual communication:

- the rounded corners take the focus away from the card frame, and provide a
  natural, neutral enclosure for the notification,
- the inner padding is of equal size in each direction to provide optical
  stability,
- the distance between the logo and title – subtitle combo is the same size as
  the padding, making the logo appear centered,
- the title – subtitle combo itself is centered vertically relative to the logo,
- the distances between the logo, notification body, and app name – timestamp
  combo are shorter in order to make the inner section more connected,
- the controls are centered relative to the app name – timestamp combo,
- the _unread_ indicator is unobtrusive enough not to steal all the focus from
  the card's content,
- finally, the _unread_ indicator is positioned slightly outside the inner
  section, so that it belongs to the card itself, not its content, therefore
  it is easier to spot at a glance.

# UI component library

When choosing the library for the UI components, I considered:

- [React]<!-- [^1] -->,
- [Vue.js]<!-- [^1] -->,
- and [Angular]<!-- [^1] -->.

All those libraries are very popular, so I chose React, because I had the most
experience with it in my professional work.

[React]: https://reactjs.org/
[Vue.js]: https://vuejs.org/
[Angular]: https://angular.io/

# UI networking

The nature of notifications required me to use both REST data fetching and
asynchronous data pushes from the backend. For the latter, I decided to use
WebSockets, a standard defined in [RFC6455]<!-- [^1] -->, and [RxJS]<!-- [^1] -->, 
an implementation of [ReactiveX library]<!-- [^1] -->.

[RxJS]: https://rxjs.dev/
[RFC6455]: https://www.rfc-editor.org/rfc/rfc6455.html
[ReactiveX library]: https://reactivex.io/

## REST data fetching

I used simple REST requests for fetching the notifications that are already on
the backend server. The standard [Fetch browser API]<!-- [^1] --> was sufficient
for the task.

[Fetch browser API]: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API

## Reactive Raven

This project was an experiment on using RxJS for all real-time data fetching,
enabling the separation of concerns in the code, and decoupling the state
management implementation from the networking implementation.

More of the reasons for making such an experiment are in
[this section](https://github.com/blazejsewera/reactive-raven#the-why).

This separation of concerns enabled me to migrate from Redux to Zustand as my
_store_ implementation, as described in the next section.

# State management in UI

To simplify the frontend code, I needed to use a single source of truth for the
data. I used both [Redux]<!-- [^1] -->, and [Zustand]<!-- [^1] --> for this task
as _store_ implementations, and Zustand came on top as a simpler solution for my
application.

[Redux]: https://redux.js.org/
[Zustand]: https://github.com/pmndrs/zustand

## Redux

Redux is great for big applications with lots of components. Being one of the
most popular state management libraries for React, it was my first choice.

Unfortunately, it required me to write a lot of boilerplate code, and thus was
not easily maintainable for a smaller project like Notipie.

## Zustand

Zustand is a lot simpler than Redux, requires a lot less boilerplate code, and
was sufficient for my application. I migrated to it in [commit `7677d13`], and
it reduced the lines of code by over 200. I did not however give up the
connected components, as they provide better testability and separation of
concerns, which is worth a bit extra code for that.

[commit `7677d13`]: https://github.com/blazejsewera/notipie/commit/7677d1335d23994d3563d7672982b5aaf72fbbca

# TypeScript in UI

I decided to use TypeScript in my project for the frontend part because of its
type checking tools, huge popularity, and a growing demand for in on the job
market.

## Choosing the language

When choosing which language to use in the UI, I considered a couple of options:

- plain JavaScript,
- TypeScript,
- Elm, and
- CoffeeScript.

I immediately discarded the last two, due to their smaller popularity compared
to JavaScript or TypeScript.

The featureset of the language was also very important to me. JavaScript is by
far the most popular, but it lacks type annotations or pre-runtime type
checking. TypeScript and Elm turned out to be winners in the type checking
toolchain.

TypeScript also has a big advantage of being very similar to plain JavaScript,
so the transpiled code is very readable.

A big factor was general trend of language's popularity growth. TypeScript was a
clear winner in this scenario, being third most loved language and second most
wanted language in the [Stack Overflow Developer Survey 2021]<!-- [^1] -->.
It was only beaten by Rust and Clojure in the _Most Loved_ section, both of
which are non-frontend languages, and Python in the _Most Wanted_ section, which
is also not a frontend language.

Another report confirming the growing popularity of TypeScript is
[Github Octoverse Report 2021]<!-- [^1] -->. Since 2017 it beat Ruby, C, C++,
C#, Shell, and PHP and is, as of 2021, fourth top language on Github.

[Stack Overflow Developer Survey 2021]: https://insights.stackoverflow.com/survey/2021#most-loved-dreaded-and-wanted-language-want
[Github Octoverse Report 2021]: https://octoverse.github.com/#top-languages-over-the-years

## Working with TypeScript

Starting with TypeScript was fairly easy, the toolchain was included in the
project creation scripts. Most dependencies had good TypeScript annotations, or
they were completely written in TypeScript, which was very helpful for
maintaining type safety.

Learning the language was also very easy. I was already familiar with
JavaScript, so I only needed to learn the type annotations, which were very
intuitive to use.

# Build system

For the build and bundle software, I wanted to use something modern, with hot
module reloading, easy to use setup scripts, customizable development server,
and short bundle times.

## Snowpack and Vite

I started with [Snowpack]<!-- [^1] --> and used it until I decided to move to
[Vite]<!-- [^1] --> in [commit `c11bc35`].

Snowpack offered both hot module reloading and short bundle times, however,
there were some minor problems from time to time, the project had a slow
development, and the alternative, Vite did not seem to have those problems.

I tried Vite in my other project, [Reactive Raven], and the integration with
React, TypeScript, Tailwind CSS, and other tools I used was seamless, therefore
I decided to migrate to it in Notipie as well.

On April 20th, 2022, Snowpack's maintainer stated in the
[project's Readme document (commit `45456aa`)] that they would no longer
maintain the project and mentioned Vite as a good alternative for it.

[Snowpack]: https://www.snowpack.dev
[Vite]: https://vitejs.dev
[commit `c11bc35`]: https://github.com/blazejsewera/notipie/commit/c11bc35370f512f35d522a55fcd216c1c80ea75a
[Reactive Raven]: https://github.com/blazejsewera/reactive-raven
[project's Readme document (commit `45456aa`)]: https://github.com/FredKSchott/snowpack/blob/45456aa14978460afcb5ce20f7296556d22c7595/README.md

<!-- [^1]: Retreived on 2022-05-12 -->
