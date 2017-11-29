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