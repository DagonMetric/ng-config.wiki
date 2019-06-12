The `NGMODULE` for providing `HttpConfigLoader`.

```typescript
export class HttpConfigLoaderModule {
  static withOptions(options: HttpConfigLoaderOptions): ModuleWithProviders
}
```

### Example

```typescript
import { ConfigModule } from '@dagonmetric/ng-config';
import { HttpConfigLoaderModule } from '@dagonmetric/ng-config/http-loader';

@NgModule({
  imports: [
    // Other module imports

    // ng-config
    ConfigModule,
    HttpConfigLoaderModule.withOptions({
      endpoint: '/appsettings.json'
    })
  ]
})
export class AppModule { }
```

See [HttpConfigLoaderModule](https://github.com/DagonMetric/ng-config/blob/master/modules/ng-config/http-loader/src/http-config-loader.module.ts) source file to learn more about implementation.
