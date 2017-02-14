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

* Link
```
import { Link } from 'react-router'
:
<li><Link to="/about" activeStyle={{ color: 'red' }}>About</Link></li>
:
{this.props.children}

```

* CSS
```
<li><Link to="/about" activeClassName="active">About</Link></li>
// style.css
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
// Repos.js
    <li><Link to="/repos/reactjs/react-router">React Router</Link></li>
```
