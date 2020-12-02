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

* [`.expect(value)`](https://github.com/hoppscotch/hoppscotch/wiki/Post-Requests-Tests#expectvalue)
* [`.not`](https://github.com/hoppscotch/hoppscotch/wiki/Post-Requests-Tests#not)
* [`.toBe(expectation)`](https://github.com/hoppscotch/hoppscotch/wiki/Post-Requests-Tests#tobeexpectation)
* [`.toBeLevel2xx()`](https://github.com/hoppscotch/hoppscotch/wiki/Post-Requests-Tests#tobelevelxxx)
* [`.toBeLevel3xx()`](https://github.com/hoppscotch/hoppscotch/wiki/Post-Requests-Tests#tobelevelxxx)
* [`.toBeLevel4xx()`](https://github.com/hoppscotch/hoppscotch/wiki/Post-Requests-Tests#tobelevelxxx)
* [`.toBeLevel5xx()`](https://github.com/hoppscotch/hoppscotch/wiki/Post-Requests-Tests#tobelevelxxx)
* [`.toBeType(type)`](https://github.com/hoppscotch/hoppscotch/wiki/Post-Requests-Tests#tobetypetype)
* [`.toHaveLength(number)`](https://github.com/hoppscotch/hoppscotch/wiki/Post-Requests-Tests#toHaveLength)
* [`.test(name, fn)`](https://github.com/hoppscotch/hoppscotch/wiki/Post-Requests-Tests#testname-fn)

#### `.expect(value)`

The method always used to start testing a value. Value passed will be used to test an expectation, in most cases equality or inequality.

```javascript
pw.expect(value).toBe(anotherValue);
```

For testing other properties, such as a range, use standard JavaScript operators to convert to a boolean.

```javascript
pw.expect(numberValue > 100 && numberValue <=150).toBe(true);
```

#### `.not`

Test inequality. Use directly after `.expect` to make to make following methods pass when they would fail, and fail when they would pass.

```
pw.expect(true).not.toBe(false);
pw.expect(200).not.toBeLevel3xx();
```

#### `.toBe(expectation)`

Test equality. Fails if the preceding expect value does not equal the expectation value.

```
pw.expect('hello').toBe('hello');
```

`.toBe` uses strict equality and is recommended for primitive data types.

```javascript
// All of the following statements would fail.
pw.expect(5).toBe('5');
pw.expect('hello').toBe('Hello');
pw.expect([]).toBe([]);
```

#### `.toBeLevelxxx()`

Four different methods exist, one for each http status code level (2-5). Tests that a given status code is of the appropriate level. An appropriate level is defined being within range such that the digit in the 100s place is the given number. In other words, given the number 2 (as `.toBeLevel2xx`), the value must be within `200` and `299` inclusive.

This _will_ parse non numeric values using the `parseInt` global, so numbers as strings (eg `"200"`) are acceptable.

```javascript
// Both examples would pass.
pw.expect(200).toBeLevel2xx();
pw.expect('404').toBeLevel4xx();
```

#### `.toBeType(type)`

Use `.toBeType(type)` to check data type of a variable. `type` can be one among `"string", "boolean", "number", "object", "undefined", "bigint", "symbol" or "function"`

```javascript
pw.expect(5).toBeType("number");
pw.expect("hello").toBeType("string");
```

#### `.toHaveLength(number)`

Use `.toHaveLength(number)` to check that an object has a `.length` property and it is set to a certain numeric value.

```javascript
pw.expect('variable').toHaveLength(8);
```

#### `.test(name, fn)`

Create a group of tests, with the `name` as a string and `fn` as a callback function to write tests associated with the group. The test results will include the given `name` for better organization.

You cannot nest `.test` within a `.test` callback function.

```javascript
pw.test('a group of tests', () => {
   pw.expect(10).toBe(10);
   // more tests here
});
```

#### `.response`

Coming soon.

**Example: tests using post-request scripts**

![Tests](https://i.imgur.com/pxdTcDH.png)
