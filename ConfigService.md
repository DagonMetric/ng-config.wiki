The core service for loading and getting configuration value from configuration providers.

### ConfigService Class Overview

```typescript
@Injectable({
  providedIn: 'root'
})
export class ConfigService {
  /**
   * Use this property to subscribe the configuration value changes event.
   */
  readonly valueChanges: Observable<ConfigSection>;

  /**
   * Call this method if set `loadOnStartUp` to 'false' in `ConfigModule` for ensuring configurations are fetched and activated.
   */
  ensureInitialized(): Observable<boolean>;

  /**
   * Call this method to reload fresh configuration values from config providers.
   */
  reload(): Observable<void>;

  /**
   * Call this method t get loaded config value with a given string key.
   * @param key The string key for configuration.
   */
  getValue(key: string): ConfigValue;

  /**
   *  Call thi method to map loaded configuration values to the options object.
   * @param key The string key.
   * @param optionsObj The options object to be mapped with configuration values.
   */
  mapObject<T>(key: string, optionsObj: T): T;

  /**
   * Call thi method to map loaded configuration values to the instance of options class type.
   * @param optionsClass The options class type to be mapped.
   */
  mapType<T>(optionsClass: new () => T): T;
}
```

### Example

```typescript
import { Component } from '@angular/core';

import { ConfigService } from '@dagonmetric/ng-config';

export class IdentityOptions {
  popupRedirectUri = '';
  automaticSilentRenew = true;
}

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html'
})
export class AppComponent {
  constructor(private readonly configService: ConfigService) {
    // Get registered providers
    for(const provider of this.configService.providers) {
      console.log('provider name: ', provider.name);
    }

    // Get with string key
    const configValue = this.configService.getValue('key1'));
    console.log('config value: ', configValue);

    // Get with options class type
    const identityOptions = this.configService.mapType(IdentityOptions);
    console.log('identity options: ', identityOptions);

    // Change detection
    this.configService.valueChanges.subscribe(() => {
      const lastestOptions = this.configService.mapType(IdentityOptions);
      console.log('lastest options: ', lastestOptions);
    });

    // Reload the config
    this.configService.reload().subscribe(() => {
      console.log('Reloaded');
    });
  }
}
```

See [ConfigService](https://github.com/DagonMetric/ng-config/blob/master/modules/ng-config/src/config.service.ts) source file to learn more about implementation.
