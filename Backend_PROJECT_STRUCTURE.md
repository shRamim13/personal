# RoBenDevs Backend — Project Structure Reference

## 1. What this is

This is the architecture reference for the **RoBenDevs Node + Express + TypeScript backend boilerplate**, using `roben-crm-be/codes/src` as the canonical instance. It is a single deployable package that runs as **two kinds of processes from one Express `app`**: an **HTTP API server** (`build/src/index.js`) and a **cron/worker container** (`build/src/cronjob.js <name>`); RabbitMQ consumers are wired into the same `app` (started at import time in `app.ts`). The stack is **Node.js 22 + Express 4 + TypeScript**, persisted with **TypeORM 0.3 over PostgreSQL** (a primary write DataSource plus a read replica), asynchronous work over **RabbitMQ** (`@robendevs/rabbitmq`), caching and Socket.IO scaling over **Redis** (`ioredis` + `@socket.io/redis-adapter`), real-time updates over **Socket.IO**, translations via **i18n** (`en`/`uk`), scheduled work via **node-cron** (and Kubernetes CronJobs that curl API endpoints), observability via **Sentry** (Elastic APM present but dormant), structured JSON logging via **winston**, env validation via **Joi**, and a production build compiled with **SWC** to `build/` (dev runs through `tsx watch`, no transpile). A sibling service, `commission-be`, is a trimmed fork of the same skeleton.

A developer reading this should be able to scaffold a *new* service with the same architecture, or navigate the existing one.

---

## 2. Tech stack

| Concern | Library / Tool |
|---|---|
| Runtime | Node.js 22 (`node:22-slim`) |
| Language | TypeScript (CommonJS, decorators on) — `tsc` type-checks at `es6` target, but `.swcrc` emits the build at `es2022` |
| HTTP framework | Express 4 |
| ORM / DB | TypeORM 0.3.17 + `typeorm-extension` (seeding) / PostgreSQL |
| Env validation | Joi + dotenv |
| Validation (request) | `express-validator` |
| Async messaging | `@robendevs/rabbitmq` (Consumer / Publisher / RabbitMQConnection) over RabbitMQ |
| Cache / Pub-Sub | `ioredis`, `@socket.io/redis-adapter` |
| Real-time | `socket.io` |
| Scheduling | `node-cron` (in-process) + Kubernetes CronJobs |
| i18n | `i18n` (locales `en`, `uk`) |
| HTTP client (integrations) | `axios` + `form-data` (wrapped in `ApiClient`) |
| Logging | `winston` + `winston-daily-rotate-file` |
| Error monitoring | `@sentry/node` (Elastic APM `elastic-apm-node` present but unwired) |
| File uploads | `express-fileupload` |
| Security headers / CORS | `helmet`, `cors` |
| HTTP status codes | `http-status` |
| Email | `nodemailer` + HTML templates |
| SMS / Telephony | `twilio` |
| Storage | `@aws-sdk/client-s3` + `s3-request-presigner` |
| E-signature | `docusign-esign`, Dropbox Sign |
| Dates | `date-fns`, `date-fns-tz` |
| Dev runtime | `tsx` (watch) |
| Build | `@swc/cli` + `@swc/core` (gated by `tsc --noEmit`) |
| Migration/seed CLI | `ts-node` + `tsconfig-paths/register` |
| Tests | Mocha 11 + Chai 4 + Sinon + `ts-sinon` + `@faker-js/faker` |
| Lint / Format | ESLint 8 (airbnb-typescript) + Prettier 2 |
| Git hooks | Husky 8 |
| Package manager | Yarn 1.22.22 (pinned via `packageManager`) |
| Deploy | Docker multi-stage → AWS ECR → EKS, driven by Bitbucket Pipelines |

---

## 3. Repository layout

### Top-level repo

```
roben-crm-be/
├── codes/                     # the Node service package root
│   ├── package.json           # scripts, deps, packageManager pin (yarn@1.22.22)
│   ├── tsconfig.json          # baseUrl ./src/, @-path aliases, decorators
│   ├── tsconfig.eslint.json   # widens include for type-aware lint
│   ├── .swcrc                 # SWC build config — re-declares the @-aliases
│   ├── .eslintrc.js           # airbnb-base + airbnb-typescript + prettier
│   ├── .prettierrc            # 4-space, single-quote, 100 cols, semi
│   ├── .npmrc                 # @robendevs scoped GitHub Packages registry
│   ├── .husky/                # git hooks (pre-commit, prepare-commit-msg, pre-push)
│   ├── __tests/               # Mocha/Chai/Sinon specs mirroring src/services
│   └── src/                   # application source (see tree below)
├── docker/
│   ├── Dockerfile             # multi-stage build → node build/src/index.js
│   ├── docker-compose.yml     # dev service `res-crm` (yarn start:dev)
│   └── .envs/app.example.env  # committed env template (app.env is gitignored)
├── eks/
│   ├── deployment.yml         # prod Deployment + HPA + Service + liveness probe
│   ├── deployment-stage.yml / deployment-stage-cf.yml / deployment-stage-cron.yml  # Staging manifests (master branch)
│   ├── deployment-pre-prod.yml / deployment-pre-prod-cron.yml  # Preprod manifests (pre-release branch)
│   ├── deployment-prod-cron.yml  # k8s CronJobs that curl /api/v1/... endpoints
│   └── app.env / app.npmrc    # envsubst templates rendered in the pipeline
├── bitbucket-pipelines.yml    # branch-driven CI/CD (master→stage, release→prod)
└── README.md
```

### `codes/src/` — annotated tree

```
src/
├── index.ts                 # MAIN API entry: scheduleCronJobs() → http.createServer(app) → createSocketServer → listen → gracefullyShutdown
├── app.ts                   # Assembles Express app; runs DB connect + RabbitMQ register/connect as IMPORT-TIME side effects
├── consumer-index.ts        # Alternate socket-only entry (consume() loop commented out; relies on app.ts side effects)
├── cronjob.ts               # One-shot cron container entry: runCronjob(process.argv[2])
├── cronJobList.ts           # Registry of externally-triggered cron functions keyed by name (runCronjob)
├── cronJobFunctions.ts      # scheduleCronJobs(): in-process node-cron jobs (run only by index.ts)
├── consumerRegister.ts      # Array of instantiated RabbitMQ consumers handed to RabbitMQConnection
├── gracefullyShutdown.ts    # SIGTERM handler (production only): server.close() then redisClient.quit()
├── apm.ts                   # Elastic APM bootstrap — NOT imported anywhere (dormant/dead)
│
├── configs/                 # Centralized config, DataSources, Redis, Socket.IO, i18n, constants
│   ├── config.ts            # Joi-validated env → typed nested `config` object (single source of truth)
│   ├── constant.ts          # IGNORE_URLS, SOCKET_EVENTS, REDIS_TYPES, CONSUMER_QUEUES, domain IDs
│   ├── messages.ts          # i18n message-key constants (messages.GROUP.KEY)
│   ├── dataSource.ts        # Primary write DataSource (AppDataSource), pool max 50
│   ├── dataSourceRead.ts    # Read-replica DataSource (AppDataSourceReadReplica), pool max 10
│   ├── redisClient.ts       # App-wide ioredis client (single/sentinel) + status handlers
│   ├── redisAdapter.ts      # pub/sub pair → socketRedisAdapter for Socket.IO scaling
│   ├── socketServer.ts      # createSocketServer(server): real Socket.IO + redis adapter
│   ├── rootSocket.ts        # connection handler: join rooms on GLOBAL_REFRESH / WORKFLOW_UPDATE
│   ├── i18n.config.ts       # i18n instance (locales en/uk, dir ./src/locales)
│   └── ...                  # workflow.ts, paymentGatewayPriority.ts, tokens.ts, taxAnalysis.ts, etc.
│
├── routes/
│   ├── routes.ts            # Root router mounted at /api: /test health + mounts v1 at /v1
│   └── v1/
│       ├── index.ts         # v1 aggregator: defaultRoutes [{path, route}] → v1Router.use(...)
│       ├── contactRoute.ts  # one Express Router per feature (canonical handler chain)
│       └── ...Route.ts      # one file per feature/resource
│
├── controllers/
│   └── v1/                  # thin HTTP adapters (plain classes, arrow-fn methods, try/catch)
│       ├── ContactController.ts
│       └── ...Controller.ts
│
├── middlewares/             # cross-cutting Express middleware (registered in a fixed order)
│   ├── globalMiddlewares.ts # loadAllGlobalMiddlewares + loadApiGlobalMiddlewares (404 + errorConverter)
│   ├── reqResLoggerMiddleware.ts # captures res body, times request, logs on 'finish'
│   ├── sentryMiddlewares.ts # loadSentryMiddleware (request/tracing/error handlers, env-gated)
│   ├── error.ts             # errorConverter → errorHandler
│   └── setLocaleMiddleware.ts # per-route i18n.setLocale from accept-language
│
├── validators/              # express-validator rule factories, grouped by feature folder
│   ├── Contact/
│   │   └── addContactValidator.ts
│   └── <Feature>/...
│
├── services/                # business logic
│   ├── BaseService.ts       # trivial base — constructor calls responseBuilder.reset()
│   ├── AircallSyncDataService.ts  # a few top-level services
│   └── implementations/     # ~51 domain services (one class per business area)
│       ├── ClientTypeService.ts
│       ├── ContactService.ts
│       ├── helpers/         # service-scoped helpers (contacts.mapping, dropdown.decorator, ...)
│       ├── Aircall/  compliance/  workflow/
│       └── esignature/      # interface + abstract base + strategies + factory + context
│
├── builders/                # classes that assemble structured artifacts (SQL fragments)
│   └── ContactFilterBuilder.ts  # workflow-style filters → parameterized WHERE {clauses, params}
│
├── helpers/                 # stateless utilities, lookup maps, ApiError
│   ├── ApiError.ts          # Error subclass (statusCode + isOperational)
│   ├── DtoHelper.ts         # DTOTransform<T>(DTOClass, payload)
│   ├── dataHelper.ts  utilityHelper.ts  timeHelper.ts  phoneNumberHelper.ts
│   ├── retryOperation.ts    # generic async retry
│   ├── dropdown.decorator.ts# @Dropdown() decorator for entity columns
│   ├── payment/             # authorizeNet.helper.ts (code→meaning lookup)
│   └── workflow/            # ActionProcessor, WorkflowResponseBuilder, *.mapping.ts, SQL snippet builders
│
├── interfaces/              # ambient *.d.ts shared interfaces (I-prefixed)
│   ├── workflow.d.ts  workflowActions.d.ts  paymentSchedule.d.ts  common.d.ts
│   └── bulkEmail.d.ts  bulkSms.d.ts  contactView.d.ts
│
├── enums/                   # domain enums + const option/dropdown objects (one file per domain)
│   ├── Order.ts  Contact.ts  Call.ts  ContactView.ts  BatchEmail.ts ...
│
├── types/                   # shared type aliases / response & payload shapes (mostly *.d.ts)
│   ├── apiServiceResponse.d.ts  # ApiServiceResponse {status,code,message,data?,meta?,errors?}
│   ├── commission.d.ts
│   └── express/index.d.ts   # augments Express Request (validatedAttributes) / Response (contentBody)
│
├── consumers/               # RabbitMQ queue consumers (one class per queue)
│   ├── ProcessPaymentConsumer.ts  DocuSignWebhookConsumer.ts ...
│   ├── contactFiltering/    # BatchEmailJobConsumer, SendSmsResponseConsumer, ...
│   └── workflow/            # WorkflowConsumer, WorkflowNodeConsumer
│
├── publishers/              # RabbitMQ producers (thin Publisher subclasses, mirror consumers)
│   ├── ProcessPaymentPublisher.ts  SendEmailPublisherV2.ts ...
│   ├── contactFiltering.ts/ # NOTE: directory name literally ends in ".ts"
│   └── workflow/
│
├── tasks/                   # use-case / orchestration layer (NOT queue infra)
│   ├── common/              # MailTask, SlackTask, NotificationTask
│   ├── sms/                 # TwilioTask
│   ├── workflow/            # WorkflowExecutionTask, WorkflowNodeExecutionTask, tools/ (registry + actions)
│   └── agreement/ billing/ commission/ compliance/ contact/ contact-filtering/ interview/ note/ payment-account/
│
├── listeners/               # Socket.IO emit helpers (global.io.in(room).emit(...))
│   ├── refreshClientPage.ts
│   └── workflowUpdate.listener.ts
│
├── microservices/           # HTTP clients for sibling services (extend BaseMicroService)
│   ├── BaseMicroService.ts  # holds an ApiClient seeded from config.microServices.*.baseUrl
│   ├── NotificationMicroService.ts  CommissionMicroService.ts  RootMicroService.ts
│   └── ChatMicroService.ts  EtlMicroService.ts  ShortenUrlMicroService.ts
│
├── libraries/               # cross-cutting utilities
│   ├── ApiClient.ts         # axios wrapper (get/post/patch/put/delete/postFormData)
│   ├── Encryption.ts        # encryption helpers
│   ├── validate.ts          # the express-validator terminator (HTTP 422 on failure)
│   ├── logger/LoggerBuilder.ts  # winston JSON logger (writeLogInfo/Error/Warn/Debug)
│   ├── paginations/PageOptionsDto.ts  # query-param → SQL pagination + result shaping
│   ├── response/ResponseBuilder.ts    # chainable ApiServiceResponse builder
│   └── csv/ContactViewCsvExport.ts    # CSV export helpers
│
├── database/                # TypeORM persistence layer
│   ├── entities/<domain>/   # plain decorated entity classes (no shared BaseEntity)
│   ├── repositories/        # BaseRepository.ts + repositories/<domain>/<Entity>Repository.ts
│   ├── queries/<topic>.ts   # centralized raw SQL string constants (UPPER_SNAKE)
│   ├── migrations/          # timestamp-prefixed MigrationInterface classes (~276 files)
│   ├── seeds/               # typeorm-extension Seeder classes (static reference data)
│   ├── subscribers/<domain>/# TypeORM EntitySubscriberInterface (lifecycle hooks)
│   └── caches/BaseCacheRepository.ts  # Redis-backed cache (NOT TypeORM)
│
├── locales/                 # en.json, uk.json (i18n strings, keyed by English source)
└── templates/               # *.html email templates (copied to build/ by copy-templates)
```

> **Note:** `builders/`, `publishers/`, `interfaces/`, and the *subfoldered* `tasks/` tree are roben-specific extensions. The minimal shared skeleton (also present in `commission-be`) is everything else.

---

## 4. The two processes & the request lifecycle

### API server — `index.ts` → `app.ts` boot sequence

`index.ts` (entry for `node build/src/index.js`):

1. `scheduleCronJobs()` — registers in-process node-cron jobs.
2. `http.createServer(app)`.
3. `createSocketServer(server)` — attaches Socket.IO with the Redis adapter, sets `globalThis.io`, runs `rootSocket(io)`.
4. `server.listen(config.port)`.
5. `gracefullyShutdown(server)` — SIGTERM handling (production only).

> **Critical:** `import { app } from './app'` triggers `app.ts`'s **import-time side effects** *before* `index.ts` runs. There is no `start()` gate.

`app.ts` assembles the app and fires infra init at module load (no `await`):

```ts
process.env.PWD = process.cwd();
export const app: Express = express();

loadAllGlobalMiddlewares(app);   // 1. cors → helmet → fileUpload → static → urlencoded → json
app.use(reqResMiddleware);       // 2. request/response logging
app.use('/api', routes);         // 3. all API routes (→ /api/v1/*)
app.use('/', ...);               // 4. '/' health: 'Congratulations!RBD Server is working!'
if (config.makeError) { ... }    // 5. optional /make-error
loadSentryMiddleware(app);       // 6. Sentry request+tracing+error handlers (env-gated)
loadApiGlobalMiddlewares(app);   // 7. LAST: 404 ApiError catch-all → errorConverter

connectWithRetry();              // DB: init AppDataSource + replica, retry every 5s on failure
initRabbitMQ();                  // registerConsumers(consumerRegister) → connect(rabbitMqConnectionUrl)
```

> **Exact middleware order matters.** The 404 + `errorConverter` pair in `loadApiGlobalMiddlewares` must always run **last**.

### Consumer / worker

- **RabbitMQ consumers** are *not* a separate listening process in roben: `app.ts`'s `initRabbitMQ()` calls `RabbitMQConnection.registerConsumers(consumerRegister)` then `connect(...)`, which starts the consume loops. So any process that imports `app` (the API itself) also runs the consumers.
- **`consumer-index.ts`** is an alternate socket-only entry; its `consume()` loop is commented out and it does **not** call `server.listen` — it relies on `app.ts` side effects.
- **`cronjob.ts`** (entry for `node build/src/cronjob.js <name>`) builds an http server + Socket.IO, listens, then `runCronjob(process.argv[2])` dispatches a named function from `cronJobList.ts` and the container is expected to exit/be killed.

### Request lifecycle (numbered flow)

```
HTTP request
  1. Global middlewares      cors → helmet → fileUpload → static → urlencoded → json
  2. reqResMiddleware        wraps res.send, starts timer
  3. /api → /v1 → feature router
  4. setLocaleMiddleware     i18n.setLocale(accept-language)
  5. validator rules         express-validator chains  →  validate terminator
        └─ on failure: HTTP 422 {success,code,message,errors:[{field,message[]}]}  (short-circuits)
        └─ may stash entities on req.validatedAttributes
  6. controller.method       try/catch → await service(req) → res.status(response.code).send(response)
  7. service                 reads req.body / req.validatedAttributes / getUserInfoFromRequest(req)
  8. repository              read methods → replica; writes → primary
  9. entity                  TypeORM decorated class (uuid PK, snake_case columns)
 10. response               responseBuilder.code().status().message().data().build()  →  ApiServiceResponse
  (errors that escape → 404 catch-all / errorConverter → errorHandler; reqResMiddleware logs on 'finish')
```

> **Identity is header-based.** There is **no auth middleware** in this service. `getUserInfoFromRequest(req)` reads `x-org-id` / `x-user-id` / `x-roles`, injected by an upstream gateway. Treat headers and query params as untrusted.

---

## 5. Layer-by-layer deep dive

### 5.1 Config / Bootstrap

**Responsibility:** validate env once and expose a typed `config` object; define DataSources, Redis, Socket.IO. **Never read `process.env` directly in feature code.**

`config.ts` validates the whole env with Joi at import and **throws** on failure (`Config validation error: ...`), then maps env into a nested, domain-grouped object:

```ts
import 'dotenv/config';
const envVarsSchema = Joi.object({ NODE_ENV: Joi.string().valid('development','production','local'), PORT: Joi.number().default(3000), /* DB_*, DB_READ_*, REDIS_*, ... */ }).unknown();
const { value: envVar, error } = envVarsSchema.validate(process.env);
if (error) throw new Error(`Config validation error: ${error.message}`);
export const config = {
  port: envVar.PORT,
  nodeEnv: envVar.NODE_ENV,
  microServices: { notification: { baseUrl: envVar.NOTIFICATION_SERVICE_BASE_URL, apiPaths: { /* ... */ } } },
  redis: { /* ... */ }, /* mail, twilio, s3, sentry, socket, ... */
};
```

> `.unknown()` lets unmapped keys pass — several referenced keys bypass validation and are `undefined` if unset (a footgun).

Two DataSources (`dataSource.ts` write pool 50 / `dataSourceRead.ts` read pool 10) share the same entity globs; `synchronize:false` (schema changes only via migrations).

### 5.2 Routes

**Responsibility:** declare endpoints; aggregated by hand, versioned under `/api/v1`. One `Router` per feature file (`<feature>Route.ts`).

```ts
// routes/v1/index.ts — hand-maintained aggregator
const defaultRoutes = [
  { path: '/health-check', route: healthCheckRoute },
  { path: '/contacts', route: contactRoute },
  // ...
];
defaultRoutes.forEach((r) => v1Router.use(r.path, r.route));
```

```ts
// routes/v1/contactRoute.ts — canonical handler chain
const controller = new ContactController();
router.post('/', setLocaleMiddleware, addContactValidatorRules(), controller.addContact);
router.use('', noteRoute); // sub-routers mounted with '' — endpoints can live in another file
```

> Handler order is fixed: **setLocaleMiddleware → validatorRules() → controller.method**.

### 5.3 Controllers

**Responsibility:** thin HTTP adapters. Plain classes (no `BaseController`); each method is an **arrow-function property** (preserves `this`) wrapped in its own try/catch.

```ts
export default class ClientTypeController {
  private clientTypeService: ClientTypeService;
  constructor() { this.clientTypeService = new ClientTypeService(); }

  getClientTypesWithStatuses = async (req: Request, res: Response) => {
    try {
      const response: ApiServiceResponse = await this.clientTypeService.getClientTypesWithStatus();
      res.status(response.code).send(response);
    } catch (e) {
      writeLogError({ ...getExceptionEntries(e), ...getReqInfoEntries(req), action: 'ClientTypeController.getClientTypesWithStatuses' });
      res.status(httpStatus.BAD_GATEWAY).send(e); // controllers send 502 on escape
    }
  };
}
```

### 5.4 Middlewares

`loadAllGlobalMiddlewares(app)` registers cors → helmet → express-fileupload → static `/public` → urlencoded → json. `loadApiGlobalMiddlewares(app)` registers the **404 catch-all** (`next(new ApiError(NOT_FOUND))`) then `errorConverter`, and must run last.

```ts
// error.ts
export const errorConverter = (err, req, res, next) => {
  const error = err instanceof ApiError ? err : new ApiError(err.statusCode ?? 500, err.message, false);
  errorHandler(error, req, res);
};
// errorHandler masks non-operational errors as 500 in production, builds body via responseBuilder, stack only outside prod.
```

`setLocaleMiddleware` is applied **per-route** (not globally) — routes that omit it inherit process-global i18n state.

### 5.5 Validators

**Responsibility:** `express-validator` rule factories (no Joi for request validation). One file per action under `validators/<Feature>/`, exporting a factory that returns the chains array ending in the shared `validate` terminator.

```ts
export const addContactValidatorRules = () => {
  const checker = buildCheckFunction(['body', 'params']);
  const rules = [];
  rules.push(checker('email').exists().withMessage(i18n.__(messages.CONTACT.EMAIL_REQUIRED)).bail().notEmpty());
  rules.push(checker('contact_id').custom(async (id, { req }) => {
    const contact = await new ContactRepository().findOneByWhere({ contact_id: id });
    if (!contact) throw new Error(i18n.__(messages.CONTACT.NOT_FOUND));
    req.validatedAttributes = { ...req.validatedAttributes, contact }; // enrich for the service
  }));
  rules.push(validate);  // ALWAYS last — runs validationResult, returns 422 on failure
  return rules;
};
```

> The 422 failure body is `{success, code, message, errors:[{field,message[]}]}` — a **different shape** than the normal `{status, code, message, data}`.

### 5.6 Services

**Responsibility:** business logic; return `Promise<ApiServiceResponse>`. Extend `BaseService` (whose constructor only resets the shared `responseBuilder`); dependencies are hard-wired with `new` (no DI container).

```ts
export default class ClientTypeService extends BaseService {
  private clientTypeRepository = new ClientTypeRepository();
  private slackTask = new SlackTask();
  constructor() { super(); }

  async changeClientType(req: Request): Promise<ApiServiceResponse> {
    try {
      const { contact } = req.validatedAttributes;           // reuse entity loaded by validator
      const { orgId } = getUserInfoFromRequest(req);
      await this.applyClientTypeChange(contact, req.body);   // pure apply* split out
      return responseBuilder.code(httpStatus.OK).status(true).message(i18n.__(messages.CONTACT.CLIENT_TYPE_CHANGED)).data(contact).build();
    } catch (e) {
      writeLogError({ ...getExceptionEntries(e), ...getReqInfoEntries(req), action: 'ClientTypeService.changeClientType' });
      return responseBuilder.code(httpStatus.INTERNAL_SERVER_ERROR).status(false).message(i18n.__(messages.COMMON.SOMETHING_WENT_WRONG)).build();
    }
  }
}
```

**The one place with interface + abstract + strategy + factory + context** is `services/implementations/esignature/`:

- `IESignService` (interface) ← `BaseESignService` (abstract, shared `logError`) ← `DocuSignService` / `DropboxSignService` (strategies)
- `ESignServiceFactory.createService(provider)` selects by enum; `ESignContext` wraps the chosen strategy and is what callers consume.

Side-effects (Slack, invites, notifications, email) are delegated to **Tasks** (`@tasks/*`), never inlined. Services touch the DB **only** through repositories.

### 5.7 Builders

**Responsibility:** assemble structured artifacts (currently SQL fragments) so query logic stays out of services. PascalCase `<Thing>Builder.ts` with a `build()` method.

`ContactFilterBuilder` derives `CONTACT_FILTER_CONFIG` once at module load from TypeORM metadata (`getMetadataArgsStorage`), validates/normalizes workflow-style filter inputs, and emits parameterized clauses:

```ts
build(filters: FilterInput[]): { clauses: string[]; params: any[] } { /* per-operator $-param generation (eq, in, between, is_null, in_last/in_next...) */ }
```

### 5.8 Helpers

**Responsibility:** stateless utilities, lookup maps, and `ApiError`. Named exports, camelCase `*Helper.ts` (e.g. `dataHelper`, `utilityHelper`, `timeHelper`, `phoneNumberHelper`); `ApiError` is the PascalCase default-exported exception class. `helpers/workflow/` and `helpers/payment/` hold domain-grouped helpers and lookup tables.

```ts
export default class ApiError extends Error {
  statusCode: number; isOperational: boolean;
  constructor(statusCode: number, message: string, isOperational = true) { super(message); this.statusCode = statusCode; this.isOperational = isOperational; }
}
```

### 5.9 Database

Plain decorated entities (no shared `BaseEntity`/ActiveRecord). PK is `@PrimaryGeneratedColumn('uuid')` named `<entity>_id`; columns snake_case via `name:`; most `nullable:true`.

```ts
@Entity('contacts')
export class Contact {
  @PrimaryGeneratedColumn('uuid') contact_id: string;
  @Column({ type: 'varchar', name: 'email', nullable: true }) email: string;
  @Column({ type: 'jsonb', name: 'custom_fields', nullable: true }) custom_fields: object;
  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP', name: 'created_at' }) created_at: Date;
}
```

> Two timestamp styles: legacy manual `@Column(... CURRENT_TIMESTAMP)` vs newer `@CreateDateColumn`/`@UpdateDateColumn`. **Soft delete is convention-only** (manual `deleted_at` + `softDeleteByWhere` + manual `deleted_at IS NULL` filters; no `@DeleteDateColumn`).

**Repositories** extend a single generic `BaseRepository` (reads → replica, writes → primary), instantiated with `new`:

```ts
export class BaseRepository<Entity> {
  protected repository: any;      // AppDataSource (write)
  protected readRepository: any;  // AppDataSourceReadReplica (read)
  constructor(Model: EntityTarget<ObjectLiteral>) {
    this.repository = AppDataSource.getRepository(Model);
    this.readRepository = AppDataSourceReadReplica.getRepository(Model);
  }
  // findAll/findByWhere/findOneByWhere → readRepository; create/save/updateWhere/upsert/bulk* → repository
}

export class InvoiceRepository extends BaseRepository<Invoice> {
  constructor() { super(Invoice); }
  async getByContact(id: string) { return this.repository.query(GET_INVOICES_BY_CONTACT, [id]); }
}
```

**Queries** are centralized raw SQL constants run via `repository.query(SQL, params)`:

```ts
export const CONTACT_LIST_QUERY = /* sql */ `SELECT ... FROM contacts WHERE org_id = $1 AND deleted_at IS NULL`;
```

**Migrations** are timestamp-prefixed `MigrationInterface` classes with raw-SQL `up()`/`down()` (`CreateContactTable1696916882952`). **Seeds** are `typeorm-extension` `Seeder` classes for static reference data. **Subscribers** implement `EntitySubscriberInterface` (`listenTo()` + `beforeInsert`/`beforeUpdate` for normalization, `afterUpdate` for side-effects) and auto-register via the primary DataSource glob. `caches/BaseCacheRepository` is **Redis**, unrelated to TypeORM.

### 5.10 Consumers / Publishers (RabbitMQ)

Queue names live in `CONSUMER_QUEUES` (env-prefixed, e.g. `` `${config.appEnv}_process_payment` ``), never as literals.

```ts
// Consumer
export class ProcessPaymentConsumer extends Consumer {
  constructor() { super(CONSUMER_QUEUES.PROCESS_PAYMENT); }
  async execute<T extends object>(message: T): Promise<void> {
    writeLogInfo({ action: 'ProcessPayment.Queue.execute.received', metrics: { timestamp: Date.now() } });
    await new BillingService().processPayment(message as PaymentSchedule, true);
  }
}
// Publisher
export class ProcessPaymentPublisher extends Publisher {
  constructor() { super(CONSUMER_QUEUES.PROCESS_PAYMENT); }
  async publish<T>(message: T) { try { await this.rabbitMQClient.publish(this.queueName, message); } catch (e) { console.error(e); } }
}
```

Consumers are instantiated in `consumerRegister.ts` (started automatically by `app.ts`). Re-throw in `execute()` to nack/dead-letter; most publishers swallow errors (so a failed publish can silently drop a message).

### 5.11 Tasks

The use-case/orchestration layer between consumers/cron and repositories/integrations. `tasks/<domain>/<Name>Task.ts`, PascalCase ending in `Task`. `MailTask` exposes both synchronous HTTP (`send`/`sendV2` POST to the notification microservice) and async-queue (`publishEmailInRmq(V2)`) paths. Workflow node actions are pluggable via `workflowToolRegistry[nodeType][actionType]`, each implementing `IWorkflowNodeExecution.execute(params)` returning `workflowResponseBuilder.dataIn().dataOut().logs().build()`.

### 5.12 Cron jobs

Two mechanisms — **don't conflate them**:

- `cronJobFunctions.ts` → `scheduleCronJobs()`: real `node-cron` jobs (`cron.schedule('0 13 * * *', async () => { await new BillingTask().run(); })`), started only by `index.ts`.
- `cronjob.ts` + `cronJobList.ts`: a `process.argv`-dispatched one-shot runner (`runCronjob('testCronJob')`) for the EKS cron container.
- In production, most scheduling is **Kubernetes CronJobs** that `curl` internal `/api/v1/...` endpoints.

### 5.13 Listeners (Socket.IO / Redis)

Plain exported functions that emit room-scoped events via `global.io`:

```ts
export const refreshClientPage = (userId, path, message, data) => {
  const room = `${SOCKET_EVENTS.GLOBAL_REFRESH}_${userId}_${path}`;
  global.io.in(room).emit(SOCKET_EVENTS.GLOBAL_REFRESH, { status: true, message: i18n.__(message), data });
};
```

> Depends on `globalThis.io` being set by `createSocketServer`/`rootSocket`; emitting before the socket server initializes throws.

### 5.14 Microservices / integrations

HTTP clients for sibling backends extend `BaseMicroService` (holds an `ApiClient` from `config.microServices.*.baseUrl`):

```ts
export default class CommissionMicroService extends BaseMicroService {
  constructor() { super(config.microServices.commission.baseUrl); }
  async getCommission(params) {
    this.apiClient.setHeaders({ 'Content-Type': 'application/json' });
    const response = await this.apiClient.get(config.microServices.commission.apiPaths.GET, params);
    return response.status ? response.data : null; // unwrap ApiServiceResponse
  }
}
```

> Error handling is **inconsistent**: `CommissionMicroService` swallows and returns `null`/`[]`; `NotificationMicroService` re-throws. `ApiClient.post()` re-throws `error.response.data` while `get/patch/put/delete` return `false` on error.

### 5.15 Libraries (response / pagination / logger / csv)

**ResponseBuilder** — chainable, default `{status:true, code:200, message:'Successful'}`; `build()` returns and resets. The exported `responseBuilder` is **one shared instance** (the singleton cache is commented out; `getInstance()` returns a new instance, but the module-level export is created once).

```ts
responseBuilder.code(httpStatus.OK).status(true).message(i18n.__(messages.X)).data(payload).build();
```

**PageOptionsDto** — query-param-driven SQL pagination:

```ts
const pagination = new PageOptionsDto(req, 'contacts', `org_id:eq:${orgId},`, selectRawQuery, groupBy, rawFilter);
const { rowsSql, countSql } = pagination.generateSQL();
const result = await repo.runPaginationQuery({ rowsSql, countSql });
return responseBuilder.data(pagination.getPaginationData(result)).build();
// → { total_items, data, total_pages, current_page }
```

> **SQL-injection footgun:** filter/order/fields and interpolated `orgId`/search go into raw SQL strings — not parameterized.

**Logger** — winston JSON via `writeLogInfo/Error/Warn/Debug` with an `action: 'Class.method'` tag plus `getExceptionEntries(e)` / `getReqInfoEntries(req)`. **CSV** — `ContactViewCsvExport` (`formatCsvCellValue`, `mapRowsToCsvRecords`, `buildCsvFilename`).

### 5.16 Enums / Interfaces / Types

- `enums/<Domain>.ts` — a mix of real TS `enum`s (`Order.ASC`), `as const` literal-union objects, and `SCREAMING_SNAKE_CASE` option/dropdown constants.
- `interfaces/*.d.ts` — ambient, `I`-prefixed interfaces (`IWorkflowCondition`), domain-named.
- `types/*.d.ts` — response/payload type aliases; `apiServiceResponse.d.ts` defines the universal service return type:

```ts
export type ApiServiceResponse = { status: boolean; code: number; message: string; data?: unknown; meta?: unknown; errors?: unknown };
```

> `interfaces/` vs `types/` and `enum` vs const-object are conventions, not enforced.

### 5.17 Locales / Templates

`locales/{en,uk}.json` keyed by the English source string, used via `i18n.__(messages.GROUP.KEY)`. `templates/*.html` rendered via `getHtmlTemplate('file.html', vars)`; the `copy-templates` script ships them into `build/src/templates` (SWC does not compile HTML).

---

## 6. Conventions & rules cheat-sheet

**Path aliases** (`tsconfig.json`, mirrored in `.swcrc` — keep both in sync; `.swcrc` omits `@subscribers`):

| Alias | Maps to |
|---|---|
| `@configs/*` | `configs/*` |
| `@helpers/*` | `helpers/*` |
| `@controllers/*` | `controllers/*` |
| `@consumers/*` | `consumers/*` |
| `@publishers/*` | `publishers/*` |
| `@caches/*` | `database/caches/*` |
| `@routes/*` | `routes/*` |
| `@middlewares/*` | `middlewares/*` |
| `@services/*` | `services/*` |
| `@microservices/*` | `microservices/*` |
| `@entities/*` | `database/entities/*` |
| `@queries/*` | `database/queries/*` |
| `@repositories/*` | `database/repositories/*` |
| `@subscribers/*` | `database/subscribers/*` |
| `@validators/*` | `validators/*` |
| `@dtos/*` | `dtos/*` ⚠️ declared but unbacked — `src/dtos/` does not exist; create the dir before use |
| `@types/*` | `types/*` |
| `@libraries/*` | `libraries/*` |
| `@tasks/*` | `tasks/*` |
| `@enums/*` | `enums/*` |
| `@interfaces/*` | `interfaces/*` |
| `@utils/*` | `utils/*` ⚠️ declared but unbacked — `src/utils/` does not exist; create the dir before use |
| `@emailtemplates/*` | `emailtemplates/*` ⚠️ declared but unbacked — `src/emailtemplates/` does not exist; create the dir before use |

**File naming**

| Layer | Pattern |
|---|---|
| Route | `routes/v1/<feature>Route.ts` (default-export Router) |
| Controller | `controllers/v1/<Feature>Controller.ts` (default-export class, arrow-fn methods) |
| Service | `services/implementations/<Feature>Service.ts` (`export default class … extends BaseService`) |
| Validator | `validators/<Feature>/<action>Validator.ts` (factory returning chains) |
| Entity | `database/entities/<domain>/<Entity>.ts` (`@Entity('<snake_plural>')`) |
| Repository | `database/repositories/<domain>/<Entity>Repository.ts` (`extends BaseRepository<Entity>`) |
| Migration | `database/migrations/<unixMillis>-PascalCaseName.ts` |
| Consumer / Publisher | `consumers/*Consumer.ts` / `publishers/*Publisher.ts` |
| Task | `tasks/<domain>/<Name>Task.ts` |
| Test | `__tests/services/<domain>/<Name>Service.spec.ts` |

**Where new code goes:** logic → service; DB access → repository; dynamic SQL → builder/queries; side-effects → task; reusable pure functions → helper; shared shapes → interfaces/types/enums.

**Response contract:** every service returns `ApiServiceResponse` built via `responseBuilder`; controllers do `res.status(response.code).send(response)`. Validation failures return HTTP **422** with a different shape.

**Error handling:** throw `ApiError(statusCode, message)`; controllers send **502** on escape; services return **500**; the trailing `errorConverter`/`errorHandler` mainly covers the 404 catch-all and errors escaping per-handler try/catch.

**Other rules:** use `config` (never `process.env`); use `i18n.__(messages.*)` (never hardcoded strings); use `httpStatus.*` constants; log via `writeLog*` with an `action` tag (not `console.*`, except entry-point banners).

---

## 7. How to add a new feature end-to-end

1. **Entity** — create `database/entities/<domain>/<Entity>.ts` with `@Entity('table')`, uuid PK, snake_case columns, prefer `@CreateDateColumn`/`@UpdateDateColumn`, add `deleted_at` if soft delete is needed.
2. **Migration** — `yarn migration:generate src/database/migrations/<Name>`, review the raw SQL, then `yarn migration:run` (`synchronize` is false).
3. **Repository** — `database/repositories/<domain>/<Entity>Repository.ts` extending `BaseRepository<Entity>` with `super(<Entity>)`; add methods (inherited CRUD or raw SQL via `queries/<topic>.ts`).
4. **Enums / interfaces / types** — add `enums/<Domain>.ts`, `interfaces/*.d.ts` (`I`-prefixed), and payload/response aliases in `types/`.
5. **Validator** — `validators/<Feature>/<action>Validator.ts` (factory of express-validator chains, push `validate` last; optionally stash entities on `req.validatedAttributes`).
6. **Messages** — add keys to `configs/messages.ts` and locale strings to `locales/{en,uk}.json`.
7. **Service** — `services/implementations/<Feature>Service.ts` extending `BaseService`; `new` repositories/tasks in the constructor; methods take `req`, return `Promise<ApiServiceResponse>` built via `responseBuilder`; lists use `PageOptionsDto`. (Use the esignature interface+factory pattern for pluggable external providers.)
8. **Controller** — `controllers/v1/<Feature>Controller.ts`, `new <Feature>Service()`, arrow-fn methods that try/catch → call service → `res.status(response.code).send(response)`.
9. **Route** — `routes/v1/<feature>Route.ts` with `router.<verb>(path, setLocaleMiddleware, <action>ValidatorRules(), controller.method)`.
10. **Register** — import the route in `routes/v1/index.ts` and add `{ path: '/<feature>', route: <feature>Route }` to `defaultRoutes`. Verify the path is `/api/v1/<feature>/...`.
11. **Tests** — `__tests/services/<domain>/<Name>Service.spec.ts` stubbing repository/task prototypes with sinon and asserting the `ApiServiceResponse` with `chai`.
12. **(Optional) async / scheduled** — add `CONSUMER_QUEUES.<NAME>` + a Publisher + a Consumer (register it in `consumerRegister.ts`, put logic in a Task); or a `cron.schedule(...)` in `cronJobFunctions.ts`; or a k8s CronJob in `eks/deployment-*-cron.yml`. For real-time UI, add a `listeners/` emit helper + a `SOCKET_EVENTS` entry handled in `rootSocket.ts`. For new env vars, add to the Joi schema + `config` object **and** to `docker/.envs/app.example.env` and `eks/app.env`.

---

## 8. Environment variables (keys only, grouped)

> Validated by the Joi schema in `configs/config.ts`; `.unknown()` lets extras pass un-validated.

- **Core / process:** `NODE_ENV`, `APP_ENV`, `PORT`, `PWD`
- **Logging / debug:** `LOG_RESPONSE`, `LOG_*`, `MAKE_ERROR`
- **Primary DB:** `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`, `DB_SSL`
- **Read replica:** `DB_READ_HOST`, `DB_READ_PORT`, `DB_READ_USERNAME`, `DB_READ_PASSWORD`, `DB_READ_NAME`
- **Redis:** `REDIS_TYPE`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_DB`, `REDIS_KEY_PREFIX`, `REDIS_PASSWORD`, `REDIS_SENTINEL_NAME`, `REDIS_SENTINEL_PASSWORD`
- **RabbitMQ:** `RABBITMQ_CONNECTION_URL`
- **Socket.IO:** `SOCKET_ALLOWED_ORIGINS`
- **Microservices (per service: base URL + key):** `ROOT_SERVICE_BASE_URL`, `ROOT_SERVICE_KEY`, `NOTIFICATION_SERVICE_BASE_URL`, `NOTIFICATION_SERVICE_API_KEY`, `NOTIFICATION_SERVICE_APP_ID`, `NOTIFICATION_SERVICE_VAPID_KEY`, `CHAT_SERVICE_BASE_URL`, `ETL_SERVICE_BASE_URL`, `SHORTEN_URL_SERVICE_BASE_URL`, `COMMISSION_SERVICE_BASE_URL`
- **Mail:** `MAIL_*` / SMTP settings
- **Twilio / SMS:** `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_SEND_FROM`, `TWILIO_SEND_FROM_MULTIPLE`
- **Payment gateways:** Authorize.Net / Paysafe credentials (`paymentGateway.<provider>.*`)
- **S3 / storage:** `S3_BUCKET`, `S3_REGION`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_ENDPOINT`
- **DocuSign / e-sign:** DocuSign + Dropbox Sign credentials
- **OpenAI:** `OPENAI_*`
- **Observability:** `SENTRY_DSN`, `SENTRY_ALLOWED_ENVIRONMENTS`, APM server URL
- **Misc / un-validated extras:** `CONTACT_FILTERING`, `TTK_PIXEL_URL`

---

## 9. NPM scripts reference

| Script | Command | Purpose |
|---|---|---|
| `start:dev` | `tsx watch src/index.ts` | Dev runtime, no transpile, hot reload |
| `start:dev:nodemon` | `nodemon … tsx watch src/index.ts` | Dev with nodemon watcher |
| `build` | `npm run check && rimraf ./build && swc ./src -d build --source-maps && npm run copy-templates` | Type-gate, then SWC compile to `build/`, then copy templates |
| `check` | `tsc --noEmit` | Type-only check (SWC does **not** type-check) |
| `copy-templates` | `cp -r src/templates build/src/templates` | Ship HTML email templates into build |
| `lint` / `lint:fix` | `eslint --ext .ts src [--fix]` | Lint / autofix |
| `test` / `test:mocha` | `node --import tsx ./node_modules/.bin/mocha './__tests/**/*.spec.ts'` | Run Mocha specs via tsx |
| `test:watch` | `nodemon --watch ./build --exec npm run test:mocha` | Watch-run tests |
| `migration:generate` | `ts-node -r tsconfig-paths/register …/typeorm/cli.js migration:generate -d src/configs/dataSource.ts` | Generate migration from entity diff |
| `migration:run` | `ts-node -r tsconfig-paths/register …/typeorm/cli.js migration:run -d src/configs/dataSource.ts` | Apply pending migrations |
| `migration:revert` | `yarn typeorm migration:revert -d src/configs/dataSource.ts` | Roll back the last migration |
| `seed:run` | `yarn ts-node -r tsconfig-paths/register …/typeorm-extension/bin/cli.cjs seed:run -d src/configs/dataSource.ts` | Run seeders |
| `typeorm` | `typeorm-ts-node-commonjs` | TypeORM CLI base |
| `prepare` | `cd .. && husky install codes/.husky` | Install git hooks |

---

## 10. Build, test & deploy notes

- **Dev:** `tsx watch` runs TypeScript directly (no build artifacts). Path aliases resolve via `tsconfig.json`.
- **Build:** `npm run build` runs `tsc --noEmit` (the type gate) **then** SWC compiles `src/` → `build/`, then copies templates. **SWC does not type-check** — only `check` catches type errors. Note the target split: `tsconfig` type-checks at `es6`, but `.swcrc` emits at `es2022`. Output keeps the `src/` prefix: artifacts are at **`build/src/index.js`** (despite `package.json` `main` saying `build/index.js`); runtime is `node build/src/index.js`, cron is `node build/src/cronjob.js <name>`. `.swcrc` must mirror the `tsconfig` aliases (it omits `@subscribers`).
- **Tests:** Mocha + Chai + Sinon under `__tests/`, one spec per service mirroring `src/services/<domain>/`. Pattern: `new Service()` in `beforeEach`, `sinon.stub(Repository.prototype, 'method')`, assert the `ApiServiceResponse` with `expect(...).to.deep.equal(...)`, `sinon.restore()` + `responseBuilder.reset()` in `afterEach`; `@faker-js/faker` for fixtures.
- **Git hooks (Husky):** `pre-commit` runs `lint:fix` (inside the `res-crm` container if up, else locally) + `git add -u`; `prepare-commit-msg` injects the JIRA ticket from the branch name; `pre-push` is currently a commented-out no-op — **CI is the real gate**.
- **Docker:** multi-stage `node:22-slim` — builder runs `yarn install --frozen-lockfile && yarn build`; runtime copies `build/`, `node_modules`, etc. and runs `node build/src/index.js`. Dev `docker-compose.yml` runs the `res-crm` service with live `tsx`.
- **EKS:** prod `Deployment` + HPA (2–3 replicas, 60% CPU) + NodePort Service, RollingUpdate `maxUnavailable: 0`, liveness probe on `/api/v1/health-check/liveness`. `deployment-*-cron.yml` defines k8s CronJobs that `curl` internal endpoints.
- **CI/CD (Bitbucket Pipelines, high level):** branch-driven — `master`→Staging, `pre-release/*`→Preprod, `release/*`→Prod. Each pipeline: Unit Test → Build Image (push to ECR) → Deploy to EKS → Deploy CronJob → Run DB Migration (kubectl exec `yarn migration:run`). Secrets are pulled from AWS Secrets Manager into `.env`/`.npmrc` at pipeline time; manifests rendered with `envsubst`.

> **Security note:** the committed `codes/.npmrc` contains a hardcoded GitHub Packages token; in CI it is regenerated from Secrets Manager, so the committed token should be treated as leaked and rotated.
