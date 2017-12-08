# Throw if constructor is malformed 

```typescript
	it('should throw if constructor malformed', () => {
		assert.throws(() => {
			instance = new RebuildHandler(void 0, indexCustomerHandler, indexProductHandler);
		}, /<wampStream> required/);

		assert.throws(() => {
			instance = new RebuildHandler(wampStream, void 0, indexProductHandler);
		}, /<indexCustomerHandler> required/);

		assert.throws(() => {
			instance = new RebuildHandler(wampStream, indexCustomerHandler, void 0);
		}, /<indexProductHandler> required/);
	});
```

# Change the timeout for tests

The timeout for tests can be changed using `timeout()` as follows : 

```typescript
	it.only('should start a cron job', (done) => {
		let handled = false;

		const job = instance.start();

		unactionedLeaveHandler.handle = () => new Promise((resolve) => {
			handled = true;
			resolve(true);
		});

		logger.debug = (message: string) => {
			assert.equal(message, 'Cron finished.', 'should be the message');
			assert(handled, 'should have handled');
			job.stop();
			done();
		};

		setTimeout(() => {
			console.log(`I've had enough of waiting...`);

			// job.stop();
			// done();
		}, 4500);
	}).timeout(5000);
```