# react-d3-network &middot; [![Build Status](https://travis-ci.org/happydream999/react-d3-network.svg?branch=master&style=flat-square)](https://travis-ci.org/happydream999/react-d3-network)

[![npm version](https://img.shields.io/badge/npm-v1.0.1-blue.svg?longCache=true&style=flat-square)](https://www.npmjs.com/package/react-d3-network) [![npm stats](https://img.shields.io/badge/downloads-2k-brightgreen.svg?longCache=true&style=flat-square)](https://npm-stat.com/charts.html?package=react-d3-network&from=2017-04-25&to=2018-02-11) [![probot enabled](https://img.shields.io/badge/probot:stale-enabled-yellow.svg?longCache=true&style=flat-square)](https://probot.github.io/) [![trello](https://img.shields.io/badge/trello-board-blue.svg?longCache=true&style=flat-square)](https://trello.com/b/KrnmFXha/react-d3-network)
[![code style: prettier](https://img.shields.io/badge/code_style-prettier-ff69b4.svg?style=flat-square)](https://github.com/prettier/prettier)

:book: [1.0.1](https://happydream999.github.io/react-d3-network/docs/index.html) | [1.0.0](https://happydream999.github.io/react-d3-network/docs/1.0.0.html) | [0.4.0](https://happydream999.github.io/react-d3-network/docs/0.4.0.html) | [0.3.0](https://happydream999.github.io/react-d3-network/docs/0.3.0.html)

### _Interactive and configurable graphs with react and d3 effortlessly_

[![react-d3-network gif sample](https://github.com/happydream999/react-d3-network/blob/master/sandbox/rd3g_v2.gif?raw=true)](https://happydream999.github.io/react-d3-network/sandbox/index.html)

## Playground

[Here a live playground](https://happydream999.github.io/react-d3-network/sandbox/index.html) page where you can interactively config your own graph, and generate a ready to use configuration! :sunglasses:

## Documentation :book:

Full documentation [here](https://happydream999.github.io/react-d3-network/docs/index.html).

## Install

[![https://nodei.co/npm/YOUR-MODULE-NAME.png?downloads=true&downloadRank=true&stars=true](https://nodei.co/npm/react-d3-network.png?downloads=true&downloadRank=true&stars=true)](https://www.npmjs.com/package/react-d3-network)

```bash
npm install react-d3-network // using npm
yarn add react-d3-network // using yarn
```

## Usage sample

Graph component is the main component for react-d3-network components, its interface allows its user to build the graph once the user provides the data, configuration (optional) and callback interactions (also optional).
The code for the [live example](https://happydream999.github.io/react-d3-network/sandbox/index.html) can be consulted [here](https://github.com/happydream999/react-d3-network/blob/master/sandbox/Sandbox.jsxx).

```javascript
import { Graph } from 'react-d3-network';

// graph payload (with minimalist structure)
const data = {
  nodes: [{ id: 'Harry' }, { id: 'Sally' }, { id: 'Alice' }],
  links: [{ source: 'Harry', target: 'Sally' }, { source: 'Harry', target: 'Alice' }]
};

// the graph configuration, you only need to pass down properties
// that you want to override, otherwise default ones will be used
const myConfig = {
  nodeHighlightBehavior: true,
  node: {
    color: 'lightgreen',
    size: 120,
    highlightStrokeColor: 'blue'
  },
  link: {
    highlightColor: 'lightblue'
  }
};

// graph event callbacks
const onClickNode = function(nodeId) {
  window.alert('Clicked node ${nodeId}');
};

const onMouseOverNode = function(nodeId) {
  window.alert(`Mouse over node ${nodeId}`);
};

const onMouseOutNode = function(nodeId) {
  window.alert(`Mouse out node ${nodeId}`);
};

const onClickLink = function(source, target) {
  window.alert(`Clicked link between ${source} and ${target}`);
};

const onMouseOverLink = function(source, target) {
  window.alert(`Mouse over in link between ${source} and ${target}`);
};

const onMouseOutLink = function(source, target) {
  window.alert(`Mouse out link between ${source} and ${target}`);
};

<Graph
  id="graph-id" // id is mandatory, if no id is defined rd3g will throw an error
  data={data}
  config={myConfig}
  onClickNode={onClickNode}
  onClickLink={onClickLink}
  onMouseOverNode={onMouseOverNode}
  onMouseOutNode={onMouseOutNode}
  onMouseOverLink={onMouseOverLink}
  onMouseOutLink={onMouseOutLink}
/>;
```

## Roadmap :railway_track:

Want to know what's ahead for react-d3-network? Or simply curious on what comes next and stuff that is under development?
Check [this trello board](https://trello.com/b/KrnmFXha/react-d3-network) where everything related to react-d3-network is managed.

## Contributions

Contributions are welcome fell free to submit new ideas/features, just open an issue or send me an email or something. If you are more a _hands on_ person, just submit a pull request.
