The core service for loading and getting configuration from configuration providers.

### Public Methods

#### load

```typescript
load(reload?: boolean): Observable<ConfigSection>
```

The method to load and cache config data from config providers.

#### getValue

```typescript
getValue(key: string): ConfigValue
```

The method to get config value from loaded config.

#### map

```typescript
map<T>(optionsClass: new () => T): T
```

The method to map the loaded config to options class.

### Public Properties

#### providers

```typescript
providers(): ConfigProvider[]
```

Use this property to get the providers collection.

#### valueChanges

```typescript
valueChanges: Observable<ConfigSection>
```

Use this property to subscribe the config value changes event.

### Example

```typescript
import { Component } from '@angular/core';

import { ConfigService } from '@dagonmetric/ng-config';

export class IdentityOptions {
  popupRedirectUri = ';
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
      console.log('Provider name: ', provider.name);
    }

    // Get with key
    const configValue = this.configService.getValue('key1'));
    console.log('configValue: ', configValue);

    // Get with options class
    const identityOptions = this.configService.map(IdentityOptions));
    console.log('identityOptions: ', identityOptions);

    // Change detection
    this.configService.valueChanges.subscribe(()=> {
      const lastestOptions = this.configService.map(IdentityOptions));
      console.log('lastestOptions: ', lastestOptions);
    });

    // Reload the config
    this.configService.load(true).subscribe(()=> {
      console.log('Reloaded');
    });
  }
}
```

See [ConfigService](https://github.com/DagonMetric/ng-config/blob/master/modules/ng-config/src/config.service.ts) source file to learn more about implementation.
