The `NGMODULE` for providing `HttpConfigProvider`.

### Module Class Overview

```typescript
export class HttpConfigProviderModule {
  /**
   * Call this method to provide options for configuring the `HttpConfigProvider`.
   * @param options An option object for `HttpConfigProvider`.
   */
  static configure(options: HttpConfigProviderOptions): ModuleWithProviders<HttpConfigProviderModule>;
}
```

### Module Setup

```typescript
import { ConfigModule } from '@dagonmetric/ng-config';
import { HttpConfigProviderModule } from '@dagonmetric/ng-config/http-config';

@NgModule({
  imports: [
    // Other module imports

    // ng-config modules
    ConfigModule.configure(),
    HttpConfigProviderModule.configure({
        endpoint: '/api/v1/configuration'
    })
  ]
})
export class AppModule { }
```

See [HttpConfigProviderModule](https://github.com/DagonMetric/ng-config/blob/master/modules/ng-config/http-config/src/http-config-provider.module.ts) source file to learn more about implementation.
