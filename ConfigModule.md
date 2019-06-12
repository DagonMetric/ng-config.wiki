The `NGMODULE` for providing `ConfigService` and `ConfigPipe`. Call `init` method to load configuration with `APP_INITIALIZER` factory.

```typescript
export class ConfigModule {
  static init(options: ConfigOptions): ModuleWithProviders
}
```

### Example

```typescript
import { ConfigModule } from '@dagonmetric/ng-config';
import { HttpConfigLoaderModule } from '@dagonmetric/ng-config/http-loader';

@NgModule({
  imports: [
    // Other module imports

    // ng-config module
    ConfigModule.init({ trace: true })
  ]
})
export class AppModule { }
```

See [ConfigModule](https://github.com/DagonMetric/ng-config/blob/master/modules/ng-config/src/config.module.ts) source file to learn more about implementation.
