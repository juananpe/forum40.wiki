# Google Play

```google_play_1   | (node:40) UnhandledPromiseRejectionWarning: FetchError: request to http://backend:5050/db/auth/login/google-play-service/82ezBM9uyMWPMm5LiUsc9P6AKCCnBne5 failed, reason: connect ECONNREFUSED 172.18.0.6:5050
google_play_1   |     at ClientRequest.<anonymous> (/app/node_modules/node-fetch/lib/index.js:1461:11)
google_play_1   |     at ClientRequest.emit (events.js:400:28)
google_play_1   |     at Socket.socketErrorListener (_http_client.js:475:9)
google_play_1   |     at Socket.emit (events.js:400:28)
google_play_1   |     at emitErrorNT (internal/streams/destroy.js:106:8)
google_play_1   |     at emitErrorCloseNT (internal/streams/destroy.js:74:3)
google_play_1   |     at processTicksAndRejections (internal/process/task_queues.js:82:21)
google_play_1   | (Use `node --trace-warnings ...` to show where the warning was created)
google_play_1   | (node:40) UnhandledPromiseRejectionWarning: Unhandled promise rejection. This error originated either by throwing inside of an async function without a catch block, or by rejecting a promise which was not handled with .catch(). To terminate the node process on unhandled promise rejection, use the CLI flag `--unhandled-rejections=strict` (see https://nodejs.org/api/cli.html#cli_unhandled_rejections_mode). (rejection id: 1)
google_play_1   | (node:40) [DEP0018] DeprecationWarning: Unhandled promise rejections are deprecated. In the future, promise rejections that are not handled will terminate the Node.js process with a non-zero exit code.
```

# Frontend

```frontend_1      | Module Warning (from ./node_modules/eslint-loader/index.js):
frontend_1      | error: 'comment' is defined but never used (no-unused-vars) at src/components/commentdetails/DocumentPosition.vue:69:21:
frontend_1      |   67 |     comment: {
frontend_1      |   68 |       immediate: true,
frontend_1      | > 69 |       async handler(comment) {
frontend_1      |      |                     ^
frontend_1      |   70 |         this.document = null;
frontend_1      |   71 |         const { data: doc } = await Service.getCommentDocument(this.comment.id);
frontend_1      |   72 |         this.document = {
frontend_1      |
frontend_1      |
frontend_1      | 1 error found.
frontend_1      |
frontend_1      | Module Warning (from ./node_modules/eslint-loader/index.js):
frontend_1      | error: 'value' is defined but never used (no-unused-vars) at src/components/DataSelector.vue:141:19:
frontend_1      |   139 |       this.newSeed = "";
frontend_1      |   140 |     },
frontend_1      | > 141 |     sourceChanged(value) {
frontend_1      |       |                   ^
frontend_1      |   142 |       this.selection = [];
frontend_1      |   143 |       this.fetchLabels();
frontend_1      |   144 |     }
frontend_1      | 
```

# Certificate error

![certificate error](https://i.ibb.co/9qcQ1DD/certificate-error.png)
