How do I change the route from within my application? There has been a lot of [conversation](https://github.com/yoshuawuyts/choo/issues/85) around this and the `4.0` release of choo will provide a consistent approach. In the meantime, you can use these methods:

#### hash routing
If you use [hash routing](https://github.com/yoshuawuyts/choo#tree--appstartrootid-opts) you can change the route by simply using:
```javascript
window.location.hash = 'foo'
```
This will automatically trigger choo's built-in [`setLocation`](https://github.com/yoshuawuyts/choo/blob/master/index.js#L152) reducer.

#### browser history routing (default)
The default routing in choo uses HTML5's browser history API. There's no way for JavaScript to observe when a new state has been pushed via `.pushState()`, so it's a two-command process.
```javascript
send('location:setLocation', { location: 'foo' })
window.history.pushState({}, null, 'foo')
```