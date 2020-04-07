Several packages include support for a lightweight, configurable logging mechanism (based on the [`ILogger` interface](https://github.com/thi-ng/umbrella/blob/develop/packages/api/src/api/logger.ts#L18)), which by default is merely using a dummy implementation (aka [`NULL_LOGGER`](https://github.com/thi-ng/umbrella/blob/develop/packages/api/src/logger.ts#L4)), not producing **any** outputs.

### Configuration

The snippet below shows how to configure the logger for the [@thi.ng/webgl](https://github.com/thi-ng/umbrella/blob/develop/packages/webgl) package to use a [`ConsoleLogger`](https://github.com/thi-ng/umbrella/blob/develop/packages/api/src/logger.ts#L13) (aka `console.log`)...

```ts
import { ConsoleLogger, LogLevel } from "@thi.ng/api";
import { setLogger } from "@thi.ng/webgl";

setLogger(new ConsoleLogger("webgl", LogLevel.DEBUG));
```

Since the mechanism is interface based, other implementations can be used. For more advanced logging setups, I'd recommend using the logger provided by the [@thi.ng/rstream-log]() package, which supports:

- nested loggers
- structured log messages
- transducer based transformations of log messages
- multiple output targets (incl. support for [workers](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream/src/subs/post-worker.ts) and [file output](https://github.com/thi-ng/umbrella/tree/develop/packages/rstream-log-file))

```ts
import { LogLevel } from "@thi.ng/api";
import { Logger, formatString, writeConsole } from "@thi.ng/rstream-log";
import { setLogger } from "@thi.ng/webgl";

const logger = new Logger("webgl", LogLevel.DEBUG);
logger.subscribe(writeConsole(), formatString());
setLogger(logger);
```

### Supported packages

The following packages all support the above-mentioned pattern, each using their own, package specific `setLogger()` implementation...

- defmulti
- ecs
- interceptors
- pointfree-lang
- rstream
- rstream-csp
- rstream-query
- vector-pools
- webgl
