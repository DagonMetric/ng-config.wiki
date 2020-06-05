The `NGMODULE` for providing `HttpConfigProvider`.

```typescript
export class HttpConfigProviderModule {
  static withOptions(options: HttpConfigProviderOptions): ModuleWithProviders
}
```

### Module Setup

```typescript
import { ConfigModule } from '@dagonmetric/ng-config';
import { HttpConfigProviderModule } from '@dagonmetric/ng-config/http-config-provider';

@NgModule({
  imports: [
    // Other module imports

    // ng-config
    ConfigModule.init(),
    HttpConfigProviderModule.withOptions({
      endpoint: '/appsettings.json'
    })
  ]
})
export class AppModule { }
```

See [HttpConfigProviderModule](https://github.com/DagonMetric/ng-config/blob/master/modules/ng-config/http-config-provider/src/http-config-provider.module.ts) source file to learn more about implementation.
