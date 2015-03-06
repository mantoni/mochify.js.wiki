Below you will find an example of how to test a React component using mochify. 

### Node Package Directory Structure

This example shows the contents of the following files:

- lib/hello-react.js
- test/hello-react-test.js
- package.json


### React Component

The React component below has been simplified for demonstration purposes (it actually makes no sense). It expects a property and sets a state using `onClick`. These are the things that you will probably want to test.

        /** @jsx React.DOM */
        'use strict';

        var React = require('react');

        var HelloReact = React.createClass({
          propTypes: {
            name: React.PropTypes.string.isRequired,
          },
          getInitialState: function () {
            return {
              sayHello: false
            };
          },
          render: function () {
            var helloReact;

            if (this.state.sayHello) {
              helloReact = <div className="message">Hello {this.props.name}</div>;
            }

            return (
              <div className="hello-react">
                <button onClick={this._sayHello}>Say Hello</button>
                {helloReact}
              </div>
            );
          },
          _sayHello: function () {
            this.setState({
              sayHello: true
            });
          }

        });

        module.exports = HelloReact;


### Test case

The tests show how to test whether an element is present, has the correct contents and it also shows how to use the [React.addons](http://facebook.github.io/react/docs/addons.html), specifically the [TestUtils](http://facebook.github.io/react/docs/test-utils.html) to simulate user interactions such as clicks.

        'use strict';

        var React = require('react/addons');
        var TestUtils = React.addons.TestUtils;
        var assert = require('assert');
        var helloReact = require('../lib/hello-react');

        describe('component', function(){

          var div;
          var comp;

          function render(name) {
            comp = React.render(React.createElement(helloReact, {
              name: name
            }), div);
          }

          beforeEach(function () {
            div = document.createElement("div");
          });

          afterEach(function () {
            if (div) {
              React.unmountComponentAtNode(div);
              comp = null;
            }
          });

          it('renders container with button', function(){
            render('Mr Foo');

            assert(div.querySelector('div.hello-react'));
            assert(div.querySelector('button'));
          });

          it('shows hello message after clicking on button', function(){
            render('Mr Foo');
            var button = div.querySelector('button');

            TestUtils.SimulateNative.click(button);

            assert.equal(div.querySelector('div.message').textContent, 
              'Hello Mr Foo');
          });

        });


### package.json

The package.json shows the **required dependencies** to make the tests for this example work. I have checked that the versions are up to date as of writing.

        {
          "name": "hello-react",
          "description": "React and Mochify example",
          "version": "1.0.0",
          "main": "./lib/hello-react",
          "browserify": {
            "transform": [
              "reactify"
            ]    
          },
          "scripts": {
            "dev-browser": "mochify --watch",
            "test": "mochify",
          },
          "dependencies": {
            "react": "^0.12"
          },
          "devDependencies": {
            "browserify": "^9.0",
            "mocha": "^2.0",
            "mochify": "^2.5",
            "react-tools": "0.12.0",
            "reactify": "1.0"
          }
        }



