```
 ``app.yaml`` describes the routes for the apps.  The yaml structure is

```yaml
routes:
  '/,index.html'/:
    function: hello
    methods: [get]
```

is equivalent to

```python
@app.route( '/', methods=['GET'])
@app.route( '/index.html', methods=['GET'])
def hello():
  return "hello"
```
