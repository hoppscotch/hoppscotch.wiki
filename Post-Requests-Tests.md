> β Experimental Feature

A section named `Tests` is available to assert expected values of a response. This section runs JavaScript code.

## Getting Started

A special `pw` object contains various methods for creating tests and is made available globally. It can be referenced by name to access methods such as `pw.test` and `pw.expect`.

```javascript
pw.expect(1).toBe(1);
pw.expect({foo: 'bar'}).not.toHaveProperty('unexpected');
```

`pw.expect` can be used directly for quick and convenient testing. Or, if preferred, `pw.test` can be used to better organize test code.

```javascript
pw.test('Arithmetic on number types', () => {
   pw.expect(1+1).toBe(2);
   pw.expect(2+2).toBe(2*2);
});
```

## Accessing response data.

It's desirable to write tests against a response. This is done by accessing the `pw.response` object.

```javascript
pw.test('Response is ok', () => {
    pw.expect(pw.response.status).toBe(200);
    pw.expect(pw.response.body).not.toHaveProperty('errors');
})
```

### Currently supported response values

* `status`: -number- The status code as an integer.
* `headers`: -object- The response headers.
* `body`: -object- the data in the response. In many requests, this is the JSON sent by the server.

## `pw` API

Coming Soon.


