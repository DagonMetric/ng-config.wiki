The core service for loading configuration from loaders and getting setting value from cached settings.

### Public Methods

#### load

```typescript
load(reLoad?: boolean): Observable<JsonObject>
```

The method to load and cache config data.

#### getValue

```typescript
getValue<T>(key: string, defaultValue?: T): T
```

### Public Properties

#### loaderNames

```typescript
get loaderNames(): string[]
```

The property to get the loader names.

### Example

```typescript
import { Component } from '@angular/core';

import { ConfigService } from '@dagonmetric/ng-config';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html'
})
export class AppComponent {
  constructor(private readonly _configService: ConfigService) {
    const configValue = this._configService.getValue<string>('key1'));
  }
}
```

See [ConfigService](https://github.com/DagonMetric/ng-config/blob/master/modules/ng-config/src/config.service.ts) source file to learn more about implementation.
