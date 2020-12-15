___

## Emits in Child:

(ThirdElement.js) - child of MainElement.js

```javascript
  methods = {
    // emit method to parent, emitName should be like emit event in parent
    doEmit: () => this.emit(emitName, emitData) 
  }
```

___


## Handle Emits on Parent:

(MainElement.js) - parent of ThirdElement.js

```javascript
  childList = [
    {
      component: ThirdApp,
      props: {
        msg: () => this.data.childProp,
      },
      emitEvents: {
        newEmit: emitData => {
          this.changeData({ // update state from child by emit event
            text: emitData,
          })
        },
      },
    },
  ]
```

___


## Emit Data as Prop:

(ThirdElement.js) - child of MainElement.js

```javascript
  methods = {
    doEmit: () => {
      this.emit('newEmit', `from data: ${this.data.emitMsg}, from props: ${this.props.msg}`)
    },
  }
```

___
