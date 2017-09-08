[![Status](https://img.shields.io/badge/status-update%20required!-D0021B.svg)](https://github.com/blockstack/blockstack-browser/issues/738)
[![Version](https://img.shields.io/badge/version-v3.0.0-4A90E2.svg)]()

From GitHub issue [#490: Status Bar Documentation v3](https://github.com/blockstack/blockstack-browser/issues/490)


#### Version Highlights - [From GitHub issue #490](https://github.com/blockstack/blockstack-browser/issues/490)
- New layout feels more app-like
- Needed to incorporate more content
  - Progress bar
  - Wallet balance
  - Default profile image



***



## Status Bar

The reasoning behind the Blockstack portal status bar is to provide users with an intuitive way to navigate back to their home screen and possibly other useful information.

What we have discovered in building these new decentralized applications was that, if the developer is left with creating their own home screen button they will place it in a consistent position than it's application peers.

The other secondary objective of the Blockstack portal status bar is to provide developers with a quick and easy way to implement this global standard. It is imperative that developers can quickly and easily grab a small snippet of code, paste it into their application and deploy.

### Positioning & sizing
The Blockstack portal status bar is a appears along the upper edge of the screen with a full width. `width: 100%;`. And height of `height: 68px;`. 

Although the developer may choose to utilize either the `status-bar-light`, `status-bar status-bar-dark`, `status-bar status-bar-transparent-light` or `status-bar status-bar-transparent-dark` status bar, we highly recommend leaving the top 68px the space required for future information that may appear in the status bar.

### Fonts
Size: Status Bar font size is 14px `font-size: 14px;`. The font is small as some elements are placed in the highest real estate regions of the Document Object Model (DOM).
Font-family: other than symbols, the font-family for the status bar is 
```
font-family: "Lato", Helvetica, Arial, sans-serif;
font-weight: 400;
```

### Symbols
The status bar utilizes symbols from the [Font Awesome](http://fontawesome.io/) desktop/web font.

#### Current symbols

| Symbol  | Class Name  | Cheat Sheet Visual  |
| ------------- | ------------- | ------------- |
| **Home screen arrow**  | `fa-angle-left [&#xf104;]`  | <img width="164" alt="screenshot 2017-03-17 16 08 25" src="https://cloud.githubusercontent.com/assets/1711854/24061005/16a01ad2-0b2c-11e7-87ea-969558bf2f5c.png">  |

Reference: 
- http://fontawesome.io/cheatsheet/

### Best practices
We highly recommend utilizing one of the 4 status bar options to choose from;
`status-bar status-bar-light`
`status-bar status-bar-dark`
`status-bar status-bar-transparent-light`
`status-bar status-bar-transparent-dark`

<img width="1513" alt="screenshot 2017-05-20 14 55 43" src="https://cloud.githubusercontent.com/assets/1711854/26278593/69a162f0-3d6c-11e7-8a0b-e8036abbd74e.png">


