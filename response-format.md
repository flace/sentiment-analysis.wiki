## json

### Error
```javascript
{
  error: true, 
  data: {
    message: "Shit happens"
  }
}
```
### OK
```javascript
{
  error: false, 
  data: {
    donut: [
      {
        key: 'Positive',
        y: 50
      },
      {
        key: 'Neutral',
        y: 45
      },
      {
        key: 'Negative',
        y: 5
      }
    ],
    line: [{
      values: [
        {x: '2015-07-19', y: '4'},
        {x: '2015-07-20', y: '-1'},
        ... 
      ],
      key: 'Worldwide',
      color: '#ff7f0e'
    }]
  }    
}
```