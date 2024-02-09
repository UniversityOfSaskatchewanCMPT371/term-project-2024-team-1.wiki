Speaker/Host: Thai

Attendees: Kurt, Narek, Devam, Leo, Aaryan Patel, Evander, Princess

# Structure

```typescript
describe("Class/Component-level (UserRepository)", () => {
	describe("Class/Component method (UserRepository.get())", () => {
		it("Test case for method", () => {
			... code to do stuff ...
			const results = ... return boolean ...
			expect(results).toBeTrue();
		})
	})
})
```

The first `describe` tells us what class/component we're testing. So for example, you can put `UserRepository` there.

The second `describe` tells us the method we're testing. So `get()` for example.

The `it` tells us what test case we're testing.
- Very import you follow convention for naming an `it` test case
	- "should \<resulting> when \<condition>"
	- `it(should decrease balance when withdrawing an amount <= to total balance)`

```typescript
beforeEach(() => {
	...set up your variables here...
});

afterEach(() => {
	...clean up here...
});
```

`beforeEach` lets you initialize common aspects/features across test cases each time a test case executes.
`afterEach` cleans up after each test case has been executed.

Similarly, there is a `beforeAll` and `afterAll`.
- `beforeAll` will only be called ONCE, **before all** the test cases start running.
- `afterAll` will only be called ONCE, **after all** the test cases are done running.

These can all be scoped in different levels of `describe`

### Targeting tests

Prefix `it` or `describe` with `f`, so `fit` or `fdescribe`.
Can also use `.only`

# Matchers - checking your results

Matchers are how you compare your results.
They're in the form of `expect(result).<matcher>`.

### Booleans
- `toBeTrue()` - expects result to be true. 
- `toBeTruthy()` - expects results to be truthy. Truthy values are anything evaluated to be true.
	- For example, 1 is truthy.
- `toBeNull()` - matches only null.
- `toBeUndefined()` - matches only `undefined`

### Numbers
- `toBeGreaterThan()`
- `toBeGreaterThanOrEqual()`
- and so on for the less than methods.
- You also have `toEqual()` and `toBe()`
	- These also work for non-number matchers too

### Strings
- Can use regex
	- `toMatch(<regex>)`
```typescript
test("there is no I in team", () => {  
	expect('team').not.toMatch(/I/);  
});
```

### Negation
- You can apply a negation by using the `not`
- So `expect().not.toEqual()`

Go check the docs for more

# Async tests

**YOU MUST EITHER `return` OR `await` YOUR ASYNC TESTS!**
### Promises

If your function returns a Promise. Simply follow promise conventions for the test case
```typescript
test('the data is peanut butter', () => {  
	return fetchData().then(data => {  
		expect(data).toBe('peanut butter');  
	});  
});
```
- You can see we `return` a promise here and use a `expect` and matcher when resolving the promise

You can explicitly test if a promise resolves or rejects and what it matches

```typescript
test('the data is peanut butter', () => {
  return expect(fetchData()).resolves.toBe('peanut butter');
});

test('the fetch fails with an error', () => {
  return expect(fetchData()).rejects.toMatch('error');
});
```


### Explicit async/awaits

Must wrap your test case in `async` in this case:
```typescript
test('the data is peanut butter', async () => {
	const data = await fetchData();
	expect(data).toBe('peanut butter');
});

test('the fetch fails with an error', async () => {
	expect.assertions(1);
	try {
		await fetchData();
	} catch (error) {
		expect(error).toMatch('error');
	}
});
```


So in general, there are basically 3 ways to handle async test cases
1) `return` and `expect()` inside the promise resolution/rejection
2) `return` and `expect()` the promise
3) `await` and `expect()` the async

For example, suppose we're testing an API request
```typescript
import request from './request';

export function getUserName(userID) {
  return request(`/users/${userID}`).then(user => user.name);
}
```

Method 1)
```typescript
// The assertion for a promise must be returned.  
it('works with promises', () => {  
	expect.assertions(1);  
	return user.getUserName(4).then(data => expect(data).toBe('Mark'));  
});
```

Method 2)
```typescript
it('works with resolves', () => {
	expect.assertions(1);
	return expect(user.getUserName(5)).resolves.toBe('Paul');
});
```

Method 3)
```typescript
it('works with async/await', async () => {
	expect.assertions(1);
	const data = await user.getUserName(4);
	expect(data).toBe('Mark');
});

// async/await can also be used with `.resolves`.
it('works with async/await and resolves', async () => {
	expect.assertions(1);
	await expect(user.getUserName(5)).resolves.toBe('Paul');
});
```

The `getUserName` method is of course mocked.

`expect.assertions` are a MUST when testing async code.
- Ensures number of assertions is met
- `expect.assertions(2)` means it must have two `expect()` calls.
- Test WILL fail if you `n` assertions are not called if you have `expect.assertions(n)`

### Testing errors

Test async error handling in very much the same way.
Be sure to have those `expect.assertions` and `expect()` in the `catch` code.

```typescript
// Testing for async errors using Promise.catch.
it('tests error with promises', () => {
  expect.assertions(1);
  return user.getUserName(2).catch(error =>
    expect(error).toEqual({
      error: 'User with 2 not found.',
    }),
  );
});

// Or using async/await.
it('tests error with async/await', async () => {
  expect.assertions(1);
  try {
    await user.getUserName(1);
  } catch (error) {
    expect(error).toEqual({
      error: 'User with 1 not found.',
    });
  }
});

// Testing for async errors using `.rejects`.
it('tests error with rejects', () => {
  expect.assertions(1);
  return expect(user.getUserName(3)).rejects.toEqual({
    error: 'User with 3 not found.',
  });
});

// Or using async/await with `.rejects`.
it('tests error with async/await and rejects', async () => {
  expect.assertions(1);
  await expect(user.getUserName(3)).rejects.toEqual({
    error: 'User with 3 not found.',
  });
});
```

### Testing callbacks

Must use `done` argument and function in your tests
```typescript
test('the data is peanut butter', done => {
  function callback(error, data) {
    if (error) {
      done(error);
      return;
    }
    try {
      expect(data).toBe('peanut butter');
      done();
    } catch (error) {
      done(error);
    }
  }

  fetchData(callback);
});
```

If you don't use `done`, the test will finish as soon as the parent function finishes. Callback never executes.
If you don't use `done()` properly, test case will stall and timeout.
- Use `done()` at exit points of your callback


