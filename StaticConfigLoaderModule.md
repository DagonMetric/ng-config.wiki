The `NGMODULE` for providing `StaticConfigLoader`.

```typescript
export class StaticConfigLoaderModule {
  static withSettings(settings: JsonObject): ModuleWithProvider
}
```

### Example

```typescript
import { ConfigModule } from '@dagonmetric/ng-config';
import { StaticConfigLoaderModule } from '@dagonmetric/ng-config/static-loader';

@NgModule({
  imports: [
    // Other module imports

    // ng-config
    ConfigModule,
    StaticConfigLoaderModule.withSettings({
      applicationName: 'ng-config',
      defaultLang: 'en'
    })
  ]
})
export class AppModule { }
```

See [StaticConfigLoaderModule](https://github.com/DagonMetric/ng-config/blob/master/modules/ng-config/static-loader/src/static-config-loader.module.ts) source file to learn more about implementation.
