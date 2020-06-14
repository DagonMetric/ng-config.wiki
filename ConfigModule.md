The `NGMODULE` for providing `ConfigService`. Call `configure` method to provide options for `ConfigService`.

### Module Class Overview

```typescript
export class ConfigModule {
  /**
   * Call this method in root module to provide options for `ConfigService`.
   * @param loadOnStartUp If `true`, configuration values are loaded at app starts.
   *  Default value is `true`.
   * @param options Option object for `ConfigService`.
   */
  static configure(loadOnStartUp: boolean = true, options: ConfigOptions = {}): ModuleWithProviders<ConfigModule>;
}
```

### Example

```typescript
import { ConfigModule } from '@dagonmetric/ng-config';

@NgModule({
  imports: [
    // Other module imports

    // ng-config modules
    ConfigModule.configure(true, {
      debug: true,
      optionsSuffix: 'Options'
    })
  ]
})
export class AppModule { }
```

See [ConfigModule](https://github.com/DagonMetric/ng-config/blob/master/modules/ng-config/src/config.module.ts) source file to learn more about implementation.
