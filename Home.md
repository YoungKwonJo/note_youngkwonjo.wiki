# Note(React)
## React router
* Router
```
// App.js
import { Router, Route, hashHistory } from 'react-router'
import Repos from './modules/Repos'

render((
  <Router history={hashHistory}>
    <Route path="/" component={App}/>
    <Route path="/repos" component={Repos}/>
  </Router>
), document.getElementById('app'))
```
```js
// modules/Repos.js
import React from 'react'

export default React.createClass({
  render() {
    return <div>Repos</div>
  }
})
```

* Link/CSS
```
import { Link } from 'react-router'
:
<li><Link to="/about" activeStyle={{ color: 'red' }}>About</Link></li>
:
{this.props.children}

// case : activeClassName
<li><Link to="/about" activeClassName="active">About</Link></li>
// index.css
.active {
  color: green;
}
```

* params
```
// modules/Repo.js
        <h2>{this.props.params.repoName}</h2>
// index.js
      <Route path="/repos/:userName/:repoName" component={Repo}/>
// modules/Repos.js
    <li><Link to="/repos/reactjs/react-router">React Router</Link></li>
```

* Index Routes
```
import { Router, Route, hashHistory, IndexRoute } from 'react-router'
:
      <IndexRoute component={Home}/>
:
```
* Index Links
```
import { IndexLink } from 'react-router'
:
<li><IndexLink to="/" activeClassName="active">Home</IndexLink></li>
```
* Cleaned URL
```
import { Router, Route, browserHistory, IndexRoute } from 'react-router'
:
  <Router history={browserHistory}>
// package.json
    "start": "webpack-dev-server --inline --content-base . --history-api-fallback"
//index.html
<link rel="stylesheet" href="/index.css">
<script src="/bundle.js"></script>
```
* Prouductionish-server
```
// package.json
"scripts": {
  "start": "if-env NODE_ENV=production && npm run start:prod || npm run start:dev",
  "start:dev": "webpack-dev-server --inline --content-base . --history-api-fallback",
  "start:prod": "webpack && node server.js"
},
// webpack.config.js
  output: {
    path: 'public',
    filename: 'bundle.js',
    publicPath: '/'
  },
:
:
```
* ref : https://github.com/reactjs/react-router-tutorial/tree/master/lessons/14-whats-next
